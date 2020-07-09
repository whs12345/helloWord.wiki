git 脚本学习

#基本命令

mkdir --新建文件

rm dir --删除空文件夹

touch+file --新建文件

vim+file --修改文件

cat+file --查看文件

cd+dirname --进入到某一文件夹下面

ls --文件目录列表

ls -a --列出当前目录下所有文件包括隐藏文件

ls -al --以长文详细列出目录下所有文件包括隐藏文件

pwd --目前所处路径目录

#仓库基本命令

初始化仓库：git init

新建一个名叫 origin 的远程仓库：git remote add origin git@git.oschina.net:machuanchuan/learngit.git

克隆远程库：git clone git@git.oschina.net:machuanchuan/learngit.git

仓库当前状态：git status

把文件添加到仓库：git add .

把文件提交到仓库并且写上备注：git commit -m '备注'

修改文件前后所发生的变化详情：git diff + filename

从最近到最远的提交日志：git log

从最近 n 条提交日志：git log -n
