[HTTP Messages MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Messages)

HTTP 요청과 응답은 다음의 공통 구조를 가집니다.

- start-line
- HTTP headers
- 빈줄
- body

## GET Method에서 query의 구성

{url}?userId=coco&password=password ...

- 쿼리의 시작은 ?
- 각 필드별 구분은 &
- 필드와 값의 구분은 =