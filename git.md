git 脚本学习

# #基本命令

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

把每条日志输出到一行上面：git log --pretty=oneline

分支合并图：git log --graph

分支合并图并且 commit id 只显示前几位：git log --graph --pretty --abbrev-commit

用来记录每一天命令，以便找到对应的 commit id 进行历史回退：git reflog

回退到上一个版本，两个^^就是上上一个版本，依次类推：git reset --hard HEAD^

回退一百次，上一条命令的简写形式：git reset --hard HEAD~100

回退到指定版本/[commit id]是提交版本 id：git reset --hard +[commit id]

(1)filename 自修改后还没有被放到暂存区，现在撤销修改就回到了和版本库一样的状态 (2)filename 在暂存区并进行了修改，那么，撤销就相当于回到添加到暂存区后的状态：
git checkout --filename

可以把暂存区的修改撤销掉，重新回到工作区，然后再调用上一个命令就可以删除修改：
git reset HEAD file

删除文件，回退的话用上上一个命令就能恢复文件：git rm file

远程提交回退（commit 回退）：git push origin HEAD --force

#ssh 仓库操作

显示远程仓库并显示对应的克隆地址（所有的）：git remote -v

修改远程库的名字：git remote renname origin new-origin

显示远程库的详细信息：git remote show origin

远程仓库的删除：git remote rm origin

#分支

查看本地分支：git branch

查看远程分支：git branch -a

增加本地分支：git branch <name> (name)

删除分支：git branch -d name

强制删除一个没有被合并过的分支：git branch -D [branch name]

切换+创建分支：git checkout -b name

推送分支到远程：git push origin <name> (name)

删除远程分支：git push origin --delete <name> (name)

如果本地新建了一个分支 branch_name，但是在远程没有，这个时候 push 和 pull 指令就无法确定该跟踪谁，用这一命令接可以自动在远程创建一个 branch_name 分支，然后本地分支会 track 该分支。后面再对该分支使用 push 和 pull 就自动同步。无需再指定分支：
git push --set-upstream origin <branch_name> (branch_name)
简写形式：git push -u origin <branch_name> (branch_name)

如果远程新建了一个分支，本地没有该分支，这时本地会新建一个分支名叫 branch_name，会自动跟踪远程的同名分支 barnch_name：
git checkout --track origin/<branch_name>(branch_name)或者
git checkout -b <branch_name>(branch_name) origin/<branch_name>(branch_name)

切换分支：git checkout name

合并分支：git merge/rebase name

#工作现场

储存当前工作现场：git stash

工作现场存放列表：git stash list

恢复工作现场，但是 stash 内容并不删除，需要用 git stash drop 来删除：git stash applay

恢复现场并且删除 stash 内容：git stash pop

添加描述信息，用于记录版本：git stash save message

删除所有的 stash：git stash clear

从 stash 创建分支（默认第一个）：git stash branch + 分支名

从指定 stash 创建分支：git stash branch + 分支名 + 指定 stash 编号

#标签

可以打一个新标签：git tag v1.0

上传标签到远程：git push origin v1.0

查看标签列表：git tag

找到历史提交的 commit id 然后打上标签：git tag v0.897347

查看标签信息：git show 《tagname》

找到历史提交的 commit id 然后打上标签, 用-a 指定标签名，-m 指定说明文字：git tag -a v0.1 -m "version 0.1 released" 3628164

删除本地标签：git tag -d v1.0

一次性推送全部尚未推送到远程的本地标签：git push origin --tags

删除远程标签：git push origin:refs/tags/v0.9

#git config 设置

查看 config 设置列表：git config --global --list

给 git status 设置快捷方式为 git s：git config --global alias.s status

给指定的级别的指定 config 增加一个值：git config --global --add configName configValue

删除配置（只针对存在唯一值的情况）：git config --global --unset configName

修改配置：git config --global configName configValue

git config --global configName
