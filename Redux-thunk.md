## redux-thunk
  redux-thunk는 redux-toolkit에 내장된 미들웨어로, 이를 사용하면 액션 객체가 아니라 함수를 dispatch 할 수 있는데 이를 이용해서 비동기 작업을 편하게 처리할 수 있습니다.  
  thunk의 코드는 다음과 같습니다.

    ```js
    function createThunkMiddleware(extraArgument) {
      //      { dispatch, getState } = store;
      return ({ dispatch, getState }) => (next) => (action) => {
        if (typeof action === 'function') {
          return action(dispatch, getState, extraArgument);
        }

        return next(action);
      };
    }

    const thunk = createThunkMiddleware();
    thunk.withExtraArgument = createThunkMiddleware;

    export default thunk;
    ```

    thunk는 다음과 같이 사용할 수 있습니다.

    ```js
    const loadData = () => async (dispatch, getState) => {
      const data = await api.request();

      dispatch(setData(data));
    };

    export default function App() {
      ...
      dispatch(loadData());
      ...
    }
    ```