## JavaScript에서 이미지 파일을 다운받는 방법

anchor 태그를 이용해서 구현할 수 있습니다.

	```js
	const virtualLink = document.createElement("a");

	virtualLink.href = 'image base64 here'
	virtualLink.download = "your_file_name.png";

	document.body.appendChild(virtualLink);
		
	virtualLink.click();
		
	document.body.removeChild(virtualLink);
	```