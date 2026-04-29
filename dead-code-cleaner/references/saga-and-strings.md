# Redux / Saga и символы, на которые ссылаются через строку

Главный источник false-positive в поиске мёртвого кода — это **символы, на которые ссылаются по их строковому значению, а не через import**. Статический анализ такие ссылки не видит, поэтому наивный сканер пометит их как unused, а наивное удаление сломает приложение.

Этот файл описывает паттерны, на которые надо обращать внимание, и как их обрабатывать.

## Базовый паттерн

```js
// src/actions/types.js
export const FETCH_USER = 'user/fetch';

// src/redux/sagas/userSaga.js — ссылка через import (видна статическому анализу)
import { FETCH_USER } from '../../actions/types';
yield takeEvery(FETCH_USER, handleFetchUser);

// src/redux/reducers/userReducer.js — ссылка через строковый литерал (НЕ видна статическому анализу)
export default function userReducer(state, action) {
  switch (action.type) {
    case 'user/fetch':           // ← строка, а не константа FETCH_USER
      return { ...state, loading: true };
  }
}
```

`knip` увидит import в `userSaga.js` и посчитает `FETCH_USER` используемым. Но если единственные ссылки — это строковые литералы (что нередко в старых кодовых базах, написанных до общепринятого паттерна с константами), `knip` пометит экспорт как unused — и удаление тихо сломает reducer.

## Правило «прогрепи строку»

Для любого экспорта из этих путей, прежде чем помечать его как unused:

- `src/actions/**`
- `src/redux/actions/**`
- `src/redux/sagas/**`
- `src/redux/reducers/**`
- `src/constants/actionTypes*`
- `src/store/**`

Сделай так:

1. Прочитай значение экспорта. Для `export const X = 'foo/bar'` значение — `'foo/bar'`.
2. Прогрепь `src/` на этот точный строковый литерал (с кавычками — `'foo/bar'` и `"foo/bar"`).
3. Если строка встречается где-то вне файла-объявителя, считай экспорт **живым** и помещай в секцию «Нужна проверка», а не «High-confidence».

Если значение экспорта совпадает с его именем (например, `export const FETCH_USER = 'FETCH_USER'` — очень частый паттерн), грепай и по имени, и по строке.

## Другие паттерны со строковыми ссылками, которые надо знать

### Маршруты React Router
```jsx
<Route path="/dashboard" component={Dashboard} />
```
Путь `/dashboard` может упоминаться в config-файле, sitemap или вызове `history.push('/dashboard')`. Не помечай пути роутов как unused.

### Динамические импорты
```js
const Component = React.lazy(() => import(`./pages/${pageName}`));
```
Содержимое `./pages/` подгружается по вычисляемому имени. `knip` может пометить там всё как unused. Ищи `import(` с template literals или переменными — всё, что попадает под такой импорт, считай живым.

### styled-components и CSS-in-JS
```js
const Button = styled.button`color: red;`;
```
Со styled-components обычно всё ок, но если компонент использует `attrs`-фабрику или `className`, передаваемый через prop — этот className может нигде не упоминаться статически.

### i18n-ключи
```jsx
<Trans i18nKey="welcome.title" />
```
Ключи переводов лежат в JSON-файлах и упоминаются через строку. Если в проекте i18next или похожее — не трогай locale-JSON только на основании «нет статической ссылки».

### Тестовые фикстуры
Файлы в `__fixtures__/`, `__mocks__/`, `fixtures/`, `mocks/` часто загружаются тест-раннером по path-паттернам. Считай их защищёнными.

## Что это значит на практике

Когда в отчёте находка вроде «unused export `FETCH_LEGACY_USER`»:

1. Найди, где он экспортирован (`src/actions/types.js`).
2. Прочитай его значение (`'user/legacy/fetch'`).
3. Прогрепь эту строку по `src/`.
4. Если нашлась — переноси в «Нужна проверка» с пометкой: «строка `'user/legacy/fetch'` найдена в `src/redux/reducers/userReducer.js:88`. Проверь перед удалением.»
5. Если нигде не нашлась — это настоящий unused export, отправляется в «High-confidence».

## Что сообщить пользователю

Если в проекте Redux/Saga, упомяни в сводке отчёта: «Отфильтровано N находок из Redux action types — их строковые значения встречаются в других местах, перенесены в "Нужна проверка"». Так пользователь поймёт, почему high-confidence-число меньше, чем сырой выход тулов.
