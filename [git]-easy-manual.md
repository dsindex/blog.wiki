- [easy manual](http://rogerdudler.github.io/git-guide/index.ko.html)
- [git command](http://blog.outsider.ne.kr/572)
- [git diff using vimdiff](http://stackoverflow.com/a/3713803)
- branch work
```
fork -> branch -> work -> pull request -> delete branch

git clone git@github.com:myname/XXX.git
git remote -v
git remote add upstream git@github.com:srcname/XXX.git
git remote -v
git fetch upstream
git checkout master
git merge upstream/master
```