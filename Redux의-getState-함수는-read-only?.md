## redux의 getState 함수는 read-only 이다
  
현재 redux-toolkit을 사용해 개발을 하고 있던 중이었는데, toolkit에 내장된 immer 라이브러리 방식으로 구현하고 있었습니다. 그래서 보통 다음과 같이 구현하곤 했습니다.

  ```js
  // slice.js
  reducers: {
    addItem(state, { payload }) {
      state.list.push(data);
    }
  }
  ```

  그러다가 thunk 로직을 사용할 때 상태를 다음과 같이 바꿔보려는 시도가 있었습니다.

  ```js
  const editItem = (payload) => (dispatch, getState) => {
    const state = getState();
    state.list.push(payload);
  }
  ```

  하지만 여기서 이런 콘솔에 이런 에러가 출력되었습니다.  
  `Uncaught TypeError: Cannot add property 2, object is not extensible`  
  이를 토대로 볼 때 `getState()` 메서드를 통해 받아오는 state는 read-only인 것으로 판단됩니다.  
  참고로 그냥 actionCreater 함수의 인자로 들어오는 state를 콘솔로 찍으면 Proxy가 나오는 반면, getState 메서드를 통해 얻은 state를 콘솔로 찍어보면 그냥 객체가 나옵니다.  
      
  해당 이슈는 다음과 같이 해결하였습니다.

  ```js
  const editItem = (payload) => (dispatch) => {
    dispatch(editList(payload));
  }
  ```