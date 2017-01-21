
- os x
  - http://blog.saltfactory.net/docker/running-docker-on-mac-using-with-docker-machine.html
  ```
  $ docker-machine create --driver virtualbox dev
  $ docker-machine ls
  $ docker-machine env dev
  $ eval "$(docker-machine env dev)"
  $ docker-machine ls
  $ docker images
  ```
  - run ubutu 14.0.4 with data volume(shared directory with host)
  ```
  * ubuntu image가 없으면 다운받아서 실행
  * host와 데이터 공유를 위해서 data volumne path 설정
  * 테스트를 위해서 /data 디렉토리에 'hello.txt'파일을 만듬
  $ docker run -it -v /data ubuntu:trusty /bin/bash
  root@d941cf478cb5:/# ls
  bin  boot  data  dev  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
  root@d941cf478cb5:/# cd data; touch hello.txt

  * 다른 터미널 창을 열어서, docker machine 'dev'에 접속하기
  $ docker-machine ssh dev

  * 'dev'에 파일을 올리기
  $ docker-machine scp test.md dev:~/test.md
  * 사실 이렇게 안해도, `/Users/your_home_directory/` 경로 밑에 파일을 만들고 
    `/home/docker` 디렉토리에 파일을 복사하면 된다. 

  ```

- windows

- [port forwarding 관련 참조](https://github.com/dsindex/blog/wiki/%5Bspark%5D-installation-and-test-on-Ubuntu,-docker,-OS-X)