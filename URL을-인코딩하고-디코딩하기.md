## URL을 인코딩하고 디코딩하는 방법
URL의 쿼리스트링으로 특수문자(수식 - "+", "\" 등등)를 넣을 필요가 있었는데, 이를 넣게되면 브라우저가 URL을 파싱하는 과정에서 이상하게 바뀌는 문제가 있었습니다. 따라서 이 쿼리스트링으로 넣은 값을 인코딩하고 디코딩하는 것이 필요했는데 해당 JavaScript 내장 메서드가 존재했습니다.

  ```js
  const q = "\\frac{1+2+3}{2}";
  const url = `http://localhost:8080?q=${q}`

  const encodedValue = encodeURI(url);
  const decodedValue = decodeURI(encodedValue);

  const encodedValue = encodeURIComponent(url);
  const decodedValue = decodeURIComponent(encodedValue);
  ```

  `encodeURI`는 인터넷 주소에서 사용하는 :, ;, /, =, ?, & 등을 제외하고 인코딩하는 함수이며,  
  `encodeURIComponent`는 모든 문자를 인코딩하는 함수입니다.