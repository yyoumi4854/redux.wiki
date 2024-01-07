# Redux

[참고자료](https://react.vlpt.us/redux/01-keywords.html)

## 리덕스에서 사용되는 키워드

**1. 액션 (Action)**</br>
상태의 변화가 필요할 때 발생시킴 (객체하나로 표현) </br>
type을 필수로 그외의 값들은 개발자 마음대로 생성

```js
{
  type: "ADD_TODO",
  data: {
    id: 0,
    text: "리덕스 배우기"
  }
}
```

**2. 액션 생성함수 (Action Creator)**</br>
컴포넌트에서 더욱 쉽게 액션을 발생시키기 위함 </br>
필수 아님

```js
export const changeInput = (text) => ({
  type: "CHANGE_INPUT",
  text,
});
```

**3. 리듀서 (Reducer)**</br>
변화를 일으키는 함수 </br>
현재의 상태와 액션을 참조하여 새로운 상태를 반환

```js
function counter(state, action) {
  // 두가지의 파라미터를 받아옴
  // 상태 업데이트 로직
  switch (action.type) {
    case "INCREASE":
      return state + 1;
    case "DECREASE":
      return state - 1;
    default:
      return state; // 리듀서에서는 기존 state를 그대로 반환하도록 작성
  }
}
```

**4. 스토어 (Store)**</br>
한 애플리케이션당 하나의 스토어</br>
현재의 앱 상태와, 리듀서, 내장함수 포함

**5. 디스패치 (dispatch)**</br>
스토어의 내장함수</br>
액션을 발생 시키는 것

**6. 구독 (subscribe)**
subscribe 함수에 특정 함수를 전달해주면, 액션이 디스패치 되었을 때 마다 전달해준 함수가 호출</br>
(리액트에서는 connect함수 또는 useSelector Hook을 사용)

## 리덕스의 3가지 규칙

**1. 하나의 애플리케이션(app)에 하나의 스토어**</br>
여러개의 스토어를 사용하는 것이 가능하나, 개발 도구를 활용할 수 없기 때문에 하나의 App에 하나의 스토어를 만드는걸 권장

**2. 상태는 읽기 전용**</br>
기존의 상태를 수정하지 않고 새로운 상태를 생성하여 업데이트 (교체의 개념)</br>
이를 통해 불변성 유지 -> 데이터 감지하기 위해 내부 데이터까지 전부 찾아봐야 하는데 시간이 오래 걸림 -> 따라서 기존 상태의 객체를 새로운 객체로 변경하면 객체의 주소가 다르므로 변경을 쉽게 감지

**3. 리듀서는 순수한 함수**</br>

- 리듀서는 이전 생태와 액션 객체를 파라미터로 받음
- 이전 상태는 건들이지 않고 변화로 새로운 상태 객체를 만들고 반환
- 똑같은 파라미터로 호출된 리듀서 함수는 어제나 똑같은 결과값을 반환</br>
  동일 인풋에 대한 동일 아웃풋이 보장되어야 함 (순수해야 됨)</br>
  => 하지만 그렇지 않는 경우도 존재 이때 리덕스 미들웨어를 사용

## 리덕스 사용할 준비

redux 라이브러리 설치

```bash
npm i redux
```

- execise.js에 작성함

## 리덕스 모듈 만들기

리덕스 모듈이란 다음 항목들이 모두 들어있는 자바스크립트 파일을 의미

- 액션 타입
- 액션 생성함수
- 리듀서

```
action
    |- index.js
reducers
    |- todos.js
    |- visibilityFilter.js
    |- index.js
modules
    |- counter.js
    |- todos.js
    |- index.js // 루트 리듀서
components // 프레젠테이셔널 컴포넌트
    |- Counter.jsx
    |- Todos.js
containers // 컨터이너 컴포넌트
    |- CounterContainer.jsx
```

리듀서와 액션 관련 코드들을 하나의 파일에 몰아서 작성 => Ducks 패턴

**리덕스 모듈 만들기**

- counter 모듈 : modules/counter.js
- todos 모듈 : modules/todos.js

**루트 리듀서 만들기**<br>
현재 두가지의 리덕스 모듈(counter, todos)을 만들었고, 리듀서도 두개이다.<br>
한 프로젝트에서 여러개의 리듀서가 있을때는 한 리듀서로 합쳐서 사용 -> 합쳐진 리듀서를 **루트 리듀서**라고 부름

- modules/index.js : counter, todos 모듈 합치기

**리덕스 스토어 만들기** <br>

- index.js에서 작업

```js
import { createStore } from "redux";
import rootReducer from "./modules";

/* 스토어 만들기 */
const store = createStore(rootReducer); // 스토어를 만듦
console.log(store.getState());
```

**리액트 프로젝트에 리덕스 적용**</br>
리액트 프로젝트에 리덕스를 적용 할 때에는 react-redux 라이브러리 사용해야 됨

```bash
npm i react-redux
```

Provider로 store를 넣어서 App을 감싸게 되면 렌더링하는 그 어떤 컴포넌트던지 리덕스 스토어에 접근 가능

```js
import { createStore } from "redux";
import { Provider } from "react-redux";
import rootReducer from "./modules";

// 예제2. 스토어 만들기
const store = createStore(rootReducer); // 스토어를 만듦

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(
  <React.StrictMode>
    <Provider store={store}>
      <App />
    </Provider>
  </React.StrictMode>
);
```

## 카운터 구현하기

**프리젠데이셔널 컴포넌트 만들기**</br>
프리젠테이션 컴포넌트 : 리덕스 스토어에 직접적으로 접근하지 않고 필요한 값 또는 props로만 받아와서 사용하는 컴포넌트

- components/Counter.jsx에서 작업

**컨테이너 컴포넌트 만들기**</br>
컨테이너 컴포넌트 : 리덕스 스토어의 상태를 조회하거나, 액션을 디스패치 할 수 있는 컴포넌트</br>

- useSelector : 리덕스 스토어의 상태를 조회하는 Hook
- useDispatch : 리덕스 스토어의 dispatch를 함수에서 사용 할 수 있게 해주는 Hook
- containers/CounterContainer.jsx에서 작업

**프리젠테이셔널 컴포넌트와 컨테이너 컴포넌트**</br>
리액트 컴포넌트에서 리덕스를 사용 할 때 프리젠테이셔널 컴포넌트를 분리해서 작업</br>
이러한 패턴은 리덕스 창시자 Dan Abramov가 소개하게 되면서 컴포넌트들을 구분지어 진행하는게 당연시 됨</br>
-> 꼭 이렇게 할 필요는 없음 하지만 아직까진 컴포넌트를 분리해서 작성하는 것이 정석임

- containers/CounterContainer.jsx에서 작업

## 리덕스 개발자도구 적용

리덕스 개발자도구를 사용하면

- 현재 스토어의 상태를 개발자 도구에서 조회
- 지금까지 어떤 액션들이 디스패치되었는지 확인
- 액션에 따라 상태가 어떻게 변화했는지 확인
- 추가적으로, 액션을 직접 디스패치 가능

1. 크롬 웹 스토어에서 Redux DevTools 검색해서 다운로드 받기
2. redux-devtools-extension 설치

```bash
npm i redux-devtools-extension
```

이렇게 설치하면 err -> 의존성 버전 충돌로 발생

```bash
npm install redux-devtools-extension --force
```

이런 방법도 있음

```js
npm install --save @redux-devtools/extension // 설치
import { composeWithDevTools } from "@redux-devtools/extension"; // import
```

## 할 일 목록 구현하기

**프레젠테이셔널 컴포넌트 구현하기**

- components/Todos.jsx에서 작업

TodoItem, TodoList, Todos 총 3가지의 컴포넌트 작성</br>
-> 여러개의 컴포넌트를 만드는 이유는 컴포넌트의 리렌더링 성능을 최적화하기 위함

- React.memo()는 Props로 렌더링이 자주 일어나는 컴포넌트가 있을 경우 사용해야된다.

**컨테이너 컴포넌트 만들기**

- containers/TodosContainer.jsx에서 작업
- useCallback 메모이제이션될 콜백 함수, 즉 이미 생성된 함수를 반환하는 리액트 훅

## useSelector 최적화
[참고문서](https://jinhyukoo.github.io/web/2021/04/15/React%EB%A0%8C%EB%8D%94%EB%A7%81%EA%B4%80%EB%A0%A8%EC%84%B1%EB%8A%A5%EA%B0%9C%EC%84%A0.html)

**컨테이너 컴포넌트에서는 어떤 것들을 검토해야 하는가?**</br>
Highlight updates 기능을 사용하기 위해 React개발자 도구를 구글 확장 프로그램에 추가해야 된다. </br>
[리액트 개발자 도구](https://chromewebstore.google.com/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=ko)
</br>

components에서 옵션 클릭 -> Highlight update 기능 체크
![image](https://github.com/yyoumi4854/redux/assets/64270940/c5826445-3f9a-4927-8678-30a64bdb44f6)

그리고 나서 +, - 눌러보면 하단의 할 일 목록이 리렌더링되지 않지만</br>
**할 일 목록의 항목을 토클 할 때에는 카운터가 리렌더링되는 것을 확인**

기본적으로 useSelector를 사용해서 리덕스 스토어의 상태를 조회 할 땐</br>
만약 상태가 바뀌지 않았으면 리렌더링하지 않음

TodosContainer의 경우 카운터 값이 바뀔 때 todos값엔 변화가 없으니 리렌더링되지 않음</br>

```js
/* TodosContainer.jsx */
const todos = useSelector((state) => state.todos);
```

</br>

반면 CounterContainer에서는</br>
useSelector Hook을 통해 매번 렌더링 될 때마다 새로운 객체 `{number, diff}`를 만들기 때문에</br>
**상태가 바뀌었는지 바뀌지 않았는지 확인을 할 수 없어** 낭비 렌더링을 이루고 있다.

```js
/* CounterContainer.jsx */
const { number, diff } = useSelector((state) => ({
  number: state.counter.number,
  diff: state.counter.diff,
}));
```

**최적화하기 위해 2가지 방법이 있다.**

1. useSelector를 여러번 사용

```js
/* CounterContainer.jsx */
const number = useSelector((state) => state.counter.number);
const diff = useSelector((state) => state.counter.diff);
```

-> 해당 값들 하나라도 바뀌었을 때에만 컴포넌트 리렌더링 됨

2. react-redux의 shallowEqual함수를 useSelector의 두번째 인자로 전달

```js
/* CounterContainer.jsx */
import { useSelector, useDispatch, shallowEqual } from 'react-redux';
...
const { number, diff } = useSelector( // useSelector의 두번째 파라미터는 equalityFn
    state => ({
      number: state.counter.number,
      diff: state.counter.diff
    }),
    shallowEqual
);
```

useSelector의 두번째 파라미터는 equalityFn</br>
이전 값과 다음 값을 비교하여 true가 나오면 리렌더링을 하지 않고 false가 나오면 리렌더링
shallowEqual은 객체 안의 가장 겉에 있는 값들을 모두 비교

```js
const object = {
  a: {
    // 값 비교
    x: 3, // 값 비교 X
    y: 2, // 값 비교 X
    z: 1, // 값 비교 X
  },
  b: 1,
  c: [{ id: 1 }],
};
```

-> 겉에 있는 값 : object.a, object.b, object.c => object.a.x같은 값은 비교하지 않음

## connect 함수

connect함수는 컨테이너 컴포넌트를 만드는 또 다른 방법</br>
-> useSelector, useDispatch가 편하기 때문에 앞으로 사용할 일이 별로 없다.

리액트 컴포넌트를 만들때 함수형 컴포넌트 만드는 것이 우선시해야 하고, 꼭 필요할 때에만 클래스 컴포넌트로 작성</br>
만약 클래스 컴포넌트로 작성 하게 되는 경우 Hooks를 사용하지 못하기 때문에 connect함수 사용해야 됨

**HOC란?**</br>
connect는 HOC</br>
HOC(Higher-Order Component)란 리액트 컴포넌트를 개발하는 하나의 패턴, 컴포넌트의 로직을 재활용 할 때 유용한 패턴</br>
예를 들어 특정 함수 또는 값을 props로 받아와서 사용하고 싶은 경우 이러한 패턴 사용 </br>

-> HOC의 용도는 "컴포넌트를 특정 함수로 감싸서 특정 값 또는 함수를 props로 받아 사용 할 수 있게 해주는 패턴"
