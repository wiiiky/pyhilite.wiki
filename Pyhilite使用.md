##SourceHighLight：代码高亮类。

创建方式:

    import pyhilite
    h = pyhilite.SourceHighlight()

SourceHighlight的构造函数接受两个参数，一个是outlang，表示要输出的格式类型，默认支持的有
* html    默认
* html_common
* html_notfixed
* html_ref
* htmlcss
* htmltableinenum
* htmltable
* css_common
* docbook
* esc256
* esc
* javadoc
* latexcolor
* latex
* mediawiki
* odf
* texinfo
* xhtml
* xhtml_common
* xhtml_notfixed
* xhtmlcss
* xhtmltable

另一个参数是datadir，默认使用自带的data目录，SourceHighlight会从datadir下找{{outlang}}.outlang文件

##输入输出

    h.highlight()

该函数接受四个参数，分别是data、input、output、lang。
* data 源代码的字符串形式
* input 保存源代码的文件名
* output 输出高亮代码的文件名
* lang 源代码的语言

四个参数中，如果有data，则忽略input参数，同时需要指定lang。

如果没有data，则必须有input，此时可以不指定lang，会自动根据文件后缀进行识别，如果文件后缀有问题会识别失败。

output如果指定了则会把输出代码保存到该指定的文件，否则作为字符串返回。

下面展示了几种典型的使用方式：

输入输出都是文件

    h.highlight(input="hello.c", output="out.html")

输入文件，输出为字符串

    html = h.highlight(input="hello.c")

输入输出都是字符串

    data = open("hello.c", "r").read()
    html = h.highlight(data=data, lang="c")

输入字符串，输出文件

    data = open("hello.c", "r").read()
    h.highlight(data=data, lang="c", output="out.html")

##支持的语言

这里只列出常见的几种。 详细的请查看[这里](https://www.gnu.org/software/src-highlite/)

* c
* cpp
* css
* erlang
* java
* perl
* latex
* m4
* lua
* haskell
* php
* vala
* xml
* python
* html
* asm
* ruby
* sql
* sh