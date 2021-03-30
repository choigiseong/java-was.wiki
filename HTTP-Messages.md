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

## POST Method에서의 Content-Type

[POST MDN](https://developer.mozilla.org/ko/docs/Web/HTTP/Methods/POST)

ex)  

    POST / HTTP/1.1
    Host: foo.com
    Content-Type: application/x-www-form-urlencoded
    Content-Length: 13
    
    say=Hi&to=Mom

say=Hi&to=Mom
의 형태는 x-www-form-urlencoded 라 부른다.

그 외에 Content-Type은 임의의 형태로도 가능하다고 한다. 그렇다면 서버에서도 Content-Type에 따라서 데이터를 처리할 수 있어야 한다.

## Cookie 

[Cookies MDN](https://developer.mozilla.org/ko/docs/Web/HTTP/Cookies)

[Set-Cookie MDN](https://developer.mozilla.org/ko/docs/Web/HTTP/Headers/Set-Cookie)

cookie는 서버와 사용자의 웹 브라우저간, 보내는 데이터의 작은 조각.   

일반적인 사용은 두 개의 요청이 같은 브라우저에서 왔는지 검사할 때 사용한다.  
=>브라우저는 서버에서 받은 쿠키를 사용해, 서버에서 권한 있는 요청을 수행할 수 있다.  

### Set-Cookie

Cookie에 여러가지 속성을 지정할 수 있습니다. Path는 Cookie가 있어야 하는 url을 의미하며, Expires나 Max-Age는 쿠키의 생존 시간을 의미합니다. 이 값이 없으면 클라이언트가 종료될 때까지 유지됩니다.


## status Code

https://developer.mozilla.org/ko/docs/Web/HTTP/Status  

200 : ok 요청이 정상적으로 처리되었음을 의미합니다.   
302 : Found 해당 페이지가 로케이션 헤더에 있는 url에 일시적으로 이동되었음을 의미합니다.  