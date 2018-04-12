- [easy manual](http://rogerdudler.github.io/git-guide/index.ko.html)
- [git command](http://blog.outsider.ne.kr/572)
- [git diff using vimdiff](http://stackoverflow.com/a/3713803)
- branch work
```
* branch 만들기
$ git clone git@github.com:username/XXX.git
$ git checkout -b dev
$ git push origin dev

* modification
* pull request

* master에서 pull request가 merge된 이후, master에 다시 동기화
$ git branch --set-upstream-to=origin/master dev
$ git pull
$ git push origin dev.index.shin
```