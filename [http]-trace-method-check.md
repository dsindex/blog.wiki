아래와 같은 방법으로 어떤 port에 대해서 http trace method가 활성화 되었는지 확인 가능하다. 

> $ telnet ip port   
  OPTIONS / HTTP/1.1    <- 입력   
  HOST:ip               <- 입력  
  (enter)  
  HTTP/1.1 200 OK  
  Allow: POST, TRACE, OPTIONS  
  Content-Length: 0  
  Server: ~~  

#### 참고

  - 특정 포트가 열려있는지 확인
  
    > netstat -antlp  

    `lsof`로는 확인이 안되는 경우도 있음
   