<pre>
#!/usr/bin/zhscript --。
加载lib/defi。
加载lib/defii。

赋予星星以‘颜色’‘蓝底’‘白字’‘毕’*****‘颜色’‘毕’。
定义运行以下代码
	别名命令以参数1。
	显示“‘星星’ ‘命令’ ‘星星’”换行。
	执行‘命令’。
上代码。
定义git以下代码
	运行“git ‘参数1’”。
上代码。

加载lib/clpars4。
调用‘命令行加回调’、
	status | s、下代码
		git status。（哪些可提交）
	上代码、0、、
	add | a、下代码
		git“add ‘参数’”。（文件或目录名，例如：.。可 -A）
	上代码、a、、
	commit | cm、下代码
		git“commit -m ‘参数’”（带注释提交文件。再带 -a 谨慎）。
	上代码、a、、
	sa、下代码
		（第一次 p 之前需要来下）
		运行“ssh-add ~/.ssh/gmail-id_rsa”。
		运行“ssh -T git@github.com”。
	上代码、0、、
	push | p、下代码
		git“push origin master”。（上传）
	上代码、0、、
	p!、下代码
		git“push origin HEAD --force”。（强行上传最近一个提交）
	上代码、0、、
	log | l、下代码
		git log。（看 commit_id）
	上代码、0、、
	reset | rs、下代码
		git“reset ‘参数’”。（回退到某个版本。后 commit_id）
	上代码、a、、
	rm | r、下代码
		git“rm -r ‘参数’”。（文件）
	上代码、a、、
	diff | d、下代码
		git“diff ‘参数’”。
	上代码、a、、
	lscfg、下代码
		git“config --list”。
	上代码、0、、
	show | sh、下代码
		git show。
	上代码、0、、
	clone | co、下代码
		git“clone ‘参数’”。（拿一份 url）
	上代码、1、、
	pull | u、下代码
		git pull。（更新）
	上代码、0、、
	branch | b、下代码
		git branch（分支列表）。
	上代码、0、、
	-h | --help、、h、下代码
		显示“‘星星’ Git ‘参数0【主】’ ‘星星’”换行换行调用‘命令行帮助’。
		结束。
	上代码、
	、、0、下代码
		显示下原样
git config --global user.name "zzzzzzzzzzz"
git config --global user.email "zzzzzzzzzzzgg@gmail.com"
git config --global credential.helper cache
git config --global credential.helper 'cache --timeout=3600'
git config --global core.quotepath false

ssh-keygen -t rsa -C "zzzzzzzzzzzgg@gmail.com" -f ~/.ssh/gmail-id_rsa
上原样。
	上代码。
调用‘命令行解析’、‘参数栈’。
</pre>