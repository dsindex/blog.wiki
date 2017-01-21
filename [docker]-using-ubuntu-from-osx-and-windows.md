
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
  $ docker run -it --name ubuntu-linux -v /data ubuntu:trusty /bin/bash
  ```

- windows

- [port forwarding 관련 참조](https://github.com/dsindex/blog/wiki/%5Bspark%5D-installation-and-test-on-Ubuntu,-docker,-OS-X)