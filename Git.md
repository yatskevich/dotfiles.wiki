### Making git [case-sensitive](http://stackoverflow.com/questions/8481488/is-git-not-case-sensitive)
```sh
git config --unset-all core.ignorecase && git config --system core.ignorecase false
```