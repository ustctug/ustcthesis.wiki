# 常见问题 FAQ



## 1. 为何生成的 PDF 有空白页？

这是为了方便双面打印，使得 title page 的效果为单面打印。

如果要生成用于电子阅读的 PDF，可以在文档类选项中加入 `pdf`，比如 `\documentclass[doctor,pdf]{ustcthesis}`。



## 2. 为何没有生成封面和书脊？

“封面”的名字让人有些混淆，它可能是指：
1. 硬皮封面(cover)：连同书脊由印刷厂统一制作
2. 论文打开后的第一页(title page)：本模板从这里开始



## 3. 我可以使用 CTeX 套装编译模板嘛？

不建议。

[CTeX 套装](http://ctex.org/CTeXDownload)最早是由中科院 Leo Wu（吴凌云）研究院开发、维护和发布的 TeX 发行版，它是应当时中文配置困难的背景（CCT、CJK 等）而诞生的，而现在的中文支持技术（xeCJK等）配置已非常简单。

CTeX 套装自 2012 年 3 月 22 日发行 2.9.2.164 版本后，至今未更新，已不能适应当前 TeX 中文技术的发展。引用 CTeX 的开发之一刘海洋的话：
> CTeX 已经完成了它的历史使命。

因此，不推荐使用 CTeX 套装，本模板也**不保证** CTeX 套装的兼容性。如果用户坚持使用 CTeX 套装，需要更新全部宏包：

1. 运行cmd，输入mpm命令
2. 进入 Repository 菜单 → 选择 Change Package Repository → 选择 Packages shall be installed from the Internet → 选择一个可用的地址
3. 更新 CTeX 宏包。



## 4. 为何我打开文件时显示中文为乱码？

你需要设置编辑器使用 UTF-8 编码打开文件。

ustcthesis 编译中文只支持 xeCJK 方式，必须使用 UTF-8 编码。



## 5. 使用 MacTeX 2015 生成的 PDF 超链接为什么始终为红色?

这是 MacTeX 2015 中 hyperref 宏包的一个 bug，你需要安装最新版的 MacTeX 。