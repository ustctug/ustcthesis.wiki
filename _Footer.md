关于windows下`The font "XITSMath-Regular" cannot be found`具体解决方案: `win+R`输入`cmd`,然后:
```
tlmgr update --self
```
```
tlmgr update --list xits
```
参考:https://tug.org/texlive/doc/tlmgr.html#update-option...-pkg