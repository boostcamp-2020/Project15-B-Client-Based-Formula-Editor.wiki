useSelector 훅으로 여러 상태값을 가져올 때, 객체 리터럴 문법을 사용하면 실제 상탯값이 바뀌지 않아도 매번 새로운 객체가 반환되는 문제가 생깁니다. 이러한 문제를 해결하는 방법으로는 다음과 같습니다.
  1. useSelector 훅을 필요한 상탯값 개수만큼 사용한다.
  2. reselect와 같은 라이브러리의 메모이제이션 기능을 이용한다.
  3. useSelector 훅의 두 번째 매개변수를 사용한다.  
  
  여기서 3번에 대해 살펴보면, useSelector의 두 번째 매개변수는 컴포넌트 렌더링 여부를 판단하는 역할을 합니다. 이 매개변수를 입력하지 않으면 참조값만 비교하는 단순 비교함수가 사용되어 컴포넌트가 불필요하게 자주 렌더링되는 문제가 생길 수 있습니다. 이때, react-redux에서 제공하는 shallowEqual 함수를 이용할 수 있습니다.

  ```js
  import { shallowEqual } from 'react-redux';

  export default function MyComponent() {
    const { value1, value2 } = useSelector(state => ({ value1: state.value1, value2: state.value2 }), shallowEqual);
  }
  ```

  그리고 shallowEqual 함수를 자주 사용하게 된다면 커스텀 훅으로 빼서 편하게 사용할 수 있습니다.

  ```js
  export const useMySelector = (selector) => {
    return useSelector(selector, shallowEqual);
  }
  ```