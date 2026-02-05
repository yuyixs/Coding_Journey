# 1.如何使用

第一步：把所有改动的文件添加到暂存区 

```bash
git add . 
```

第二步：给这次改动打个标签（写清楚你改了什么） 

```bash
git commit -m ("学习了循环语句并更新了笔记" )
```

第三步：推送到云端

```bash
git push
```

# 2.创建版本库

​	这个就是大家常说的Repo，一个由Git管理起来的Repo，文件的CRUD都可以由Git来追踪这个Repo.

:warning:如果你使用Windows系统，为了避免遇到各种莫名其妙的问题，请确保目录名（包括父目录）不包含中文。

1.先创建一个空的目录

2.通过**git init**初始化这个空目录，此时会生成一个.git的目录，这个是用于Git来跟踪版本控制的，没事别手动修改目录里面的文件，改乱的话Git仓库就会被破坏了。

3.把文件添加到版本库

​	第一步：git add readme.md  执行上面的命令，没有任何显示，这就对了，Unix的哲学是“没有消息就是好消息”，说明添加成功。

​	第二步：git commit -m "wrote a readme file"

# 3.版本管理

```bash
git status
```

这行代码可以让我们时刻掌控仓库当前的状态，比如什么被修改了

```bash
git diff readme.txt		
```

diff的原称其实就是difference，

```bash
git add	
```

确定没啥问题可以继续提交上去

## 3.1版本回退

​	由于版本太多，我们也不知道自己推送了什么。我们可以通过

```bash
git log --pretty=oneline
```

来查看

![image-20260205153445234](D:\Coding Learning Notes\Git\笔记\assets\image-20260205153445234.png)

那么知道提交了这些，如何回退到上一个版本

```bash
git reset --hard HEAD^
```

比较强大的魔法。

在这之后，我们可以用git log查看Repo的状态。

那怎么又回去某个版本呢？

```bash
git reset --hard 1094a
```



那过了一天，找不到版本号了怎么办？

```plain
git reflog
```

可以找到全部的版本号，创新回退过去。

## 3.2工作区和暂存区

