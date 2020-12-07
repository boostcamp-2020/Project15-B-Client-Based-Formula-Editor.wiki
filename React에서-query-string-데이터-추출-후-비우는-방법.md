## React에서 query string에서 데이터 추출 후 비우는 방법

기존에는 react-router-dom에서 parameter를 얻을 때 사용했던 방법처럼 파라미터 존재 여부에 따라 조건부 처리를 해주려고 했습니다. 코드는 다음과 같습니다.

  ```js
  import React from "react";
  import {
    BrowserRouter,
    Switch,
    Route,
    Redirect,
  } from "react-router-dom";

  import App from "./App";
  import ParameterCatcher from "./ParameterCatcher";

  export default function App() {
    return (
      <BrowserRouter>
        <Switch>
          <Route exact path="/">
            <App />
          </Route>
          <Route path="/*">
            <ParameterCatcher />
          </Route>
        </Switch>
      </BrowserRouter>
    );
  }

  function ParameterCatcher() {
    ...파라미터로부터 데이터를 얻는 로직

    return <Redirect to="/" />
  }
  ```

  하지만 query string은 react-router가 path로 인지하지 않아서 query string이 있든 없든 무조건 App으로 가게되는 문제가 있었습니다. (exact path="/" 로 설정했는데도 말이죠)  
  그래서 다음과 같이 그냥 순차적으로 컴포넌트를 호출하는 로직에 query string으로부터 데이터를 얻는 컴포넌트를 추가해줌으로써 해결하였습니다.

  ```js
  import React from "react";
  import {
    BrowserRouter,
    Switch,
    Route,
    Redirect,
  } from "react-router-dom";

  import App from "./App";
  import QueryStringCatcher from "./QueryStringCatcher";

  export default function App() {
    return (
      <BrowserRouter>
        <Switch>
          <Route exact path="/">
            <App />
            <QueryStringCatcher />
            <SomeComponent />
          </Route>
        </Switch>
      </BrowserRouter>
    );
  }

  function QueryStringCatcher() {
    ...쿼리스트링으로부터 데이터를 얻는 로직

    return <Redirect to="/" />
  }
  ```

  이렇게 로직을 짜면 QueryStringCatcher에서 리다이렉트를 시키니까 다시 `<Route exact path="/">`에 잡혀서 `<App />`이 다시 호출되지는 않을까 생각했었는데 그렇지 않고 그냥 다음 로직인 `<SomeComponent />`로 잘 넘어가졌습니다.