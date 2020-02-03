
# Git command and flow:
## 1. If you are first time use in your compute.
### gen ssh keygen
cd ~/..ssh/

$ssh-keygen

https://blog.csdn.net/u013778905/article/details/83501204

### create reposity
$git init

$git add .

$git commit -m ""

$git push origin master 

### clone reposity
gitclone git@github.com:lijing94/CityBuildingPerfect3D.git
## 2. push file
$git add <your change>

$git status 红色显示改动的文件,绿色为加到add里的文件

**$git commit -m ""**

$git push (enter passwd)

## 3. pull file
$git pull
## 4. diff file
$git show

## 5. 删除远程文件夹

具体操作步骤如下：

预览将要删除的文件

git rm -r -n --cached 文件/文件夹名称 
 
加上 -n 这个参数，执行命令时，是不会删除任何文件，而是展示此命令要删除的文件列表预览。
确定无误后删除文件

git rm -r --cached 文件/文件夹名称
提交到本地并推送到远程服务器

git commit -m "提交说明"
git push origin master
修改本地 .gitignore 文件 并提交

  git commit -m "提交说明"
  git push origin master

## 6.创建新分支
例如现在有两个分支，master和develop


git checkout master //进入master分支

git checkout -b frommaster //以master为源创建分支frommaster


git checkout develop //进入develop分支

git checkout -b fromdevelop //以develop为源创建本地分支fromdevelop
## 7.创建一个新的空白分支

https://www.jianshu.com/p/c1cfcb5dccd0
使用方法:
向分支提交一个初始的空commit，保证完全复位。

创建并切换新分支
```
git branch <new_branch>
git checkout <new_branch>
git rm --cached -r . 
git clean -f -d
```
创建空的commit

`git commit --allow-empty -m "[empty] initial commit" `

推送新分支

`git push origin <new_branch>`
