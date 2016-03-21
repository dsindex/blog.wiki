- [setting up a single node cluster](http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/SingleCluster.html)
  - single node에서 가상으로 distributed cluster를 구성
  - 모든 설정이 끝난 이후, 다시 `docker run` 시도 
  ```
  docker run -i -t -p 50070:50070 -p 9000:9000 -p 8088:8088 image_name
  /etc/init.d/ssh start
  /root/hadoop-2.7.2/sbin/start-dfs.sh
  /root/hadoop-2.7.2/sbin/start-yarn.sh
  ```
  - dfs namenode interface : http://192.168.99.100:50070/
  - yarn resource manager interface : http://192.168.99.100:8088/
  - [virtual box에서 port forwarding](https://github.com/dsindex/blog/wiki/%5Bdocker%5D-tutorials-and-related-articles)
    - 이걸 설정해야 OS X host ip로 web interface에 접근이 가능하다. 
  - 실제 cluster 전체 설치가 필요한 경우 : [cluster setup](http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/ClusterSetup.html)

- installing java
  - https://www.digitalocean.com/community/tutorials/how-to-install-java-on-ubuntu-with-apt-get
  - oracle jdk를 사용하면 docker가 hang 상태가 되는 경우 존재. 따라서, open jdk를 사용하자. 
  ```
  $ java
  .....
  help 스크립트를 출력한 이후, docker container가 hang 상태로~ 
  ```