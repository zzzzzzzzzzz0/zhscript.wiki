```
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
	rm|mv、下代码
		git“‘参数0’ ‘参数’”。（文件）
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
	clone | cl、下代码
		git“clone ‘参数’”。（拿一份 url）
	上代码、1、、
	cl2 | cl4、、1、下代码
		加载lib/file4。
		加载lib/gjk4。
		别名url以参数1。
		调用‘urlparse’、‘url’。
		赋予目录以/opt先调用‘子串方法’、‘参数0’、-1、0了/src/‘域名’先调用‘得目录名’、‘路径’了。
		运行“mkdir -p ‘目录’; cd ‘目录’; git clone ‘url’”。
	上代码、
	pull | u、下代码
		git pull。（更新）
	上代码、0、、
	branch | b、下代码
		git branch（分支列表）。
	上代码、0、、
（
git remote add origin https://github.com/上原样‘参数1’下原样.git
git remote add origin git@github.com:上原样‘参数1’下原样.git
）
	-new、“将当前目录提交为新项目。参数1如 zzzzzzzzzzz0/zhscript-go”、a、下代码
		执行下原样
git init
git add .
#git commit –m "go" -a
#git commit -a –m "go"
git commit -a
#git remote rm origin
git remote add origin git@github.com:上原样‘参数1’下原样.git
git push -u origin master
上原样。
	上代码、
	-u、“处理“更新被拒绝，因为您当前分支的最新提交落后于其对应的远程分支。””、0、下代码
		执行下原样
git config branch.master.remote origin
git config branch.master.merge refs/heads/master
git pull
上原样。
	上代码、
	-h | --help、、h、下代码
		显示“‘星星’ Git ‘参数0【主】’ ‘星星’”换行换行调用‘命令行帮助’。
		结束。
	上代码、
	1、新电脑上、0、下代码
		显示下原样
git config --global user.email "zzzzzzzzzzzgg@gmail.com"
git config --global user.name "zzzzzzzzzzz"

#密码缓存。缺省缓存密码15分钟
git config --global credential.helper cache
git config --global credential.helper 'cache --timeout=3600'

#解决中文路径乱码，false的话，就不会对0×80以上的字符进行quote
git config --global core.quotepath false

ssh-keygen -t rsa -C "zzzzzzzzzzzgg@gmail.com" -f ~/.ssh/gmail-id_rsa
上原样。
	上代码。
调用‘命令行解析’、‘参数栈’。
```