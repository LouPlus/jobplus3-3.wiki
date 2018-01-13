# JobPlus 协作相关
> 此文档主要记录，协作完成此项目的相关规范、注意事项等

## 分支
> 本项目共6个分支，master、dev、还有四个开发人员各自的分支

* master: 此分支为项目各阶段最终版本
* dev: 此分支主要为开发和测试分支，开发人员的分支都基于此分支展开，各个模块开发完毕后都合并到此分支进行测试，没有问题后再合并到master 正式上线
* 开发人员分支: 此分支主要为各开发人员 开发各自的模块，开发完成后再提交PR合并到dev分支

## GitHub操作流程
* 首先fork 主仓库到自己的仓库，然后在自己本地clone下来
* 然后添加 upstream仓库 `git remote add upstream https://github.com/LouPlus/jobplus3-3`
* 切换分支`git checkout -b 分支名` `-b`参数表示没有此分支则新建一个，然后在此分支上进行开发
* 第一次提交新分支使用 `git push upstream 本地新分支名:upstream新分支名` 此命令会在upstream上新建此分支
* 如果不是新分支，`git push origin 自己的分支`

## 知识拓展
* [Git基本概念](http://www.ruanyifeng.com/blog/2014/06/git_remote.html)
* [团队协作中的Github操作](https://www.jianshu.com/p/cc8491ea2446)
* [Git pull和fetch的区别](https://ruby-china.org/topics/15729)
* [Git rebase和merge的区别](https://segmentfault.com/q/1010000007704573/)
* [Git-flow的工作流程](https://www.git-tower.com/learn/git/ebook/cn/command-line/advanced-topics/git-flow)

## 注意事项
> 因为每个人都有自己的分支，所以一般不会出现冲突，但是当自己的分支提交到 dev分支的时候，需要注意以下几点
```
* 一定要注意提交 PR 的时候，提交的是哪个分支，不要弄错了
* 提交到dev分支后，需要执行 git pull --rebase upstream dev 注意不是 master 
* 自己的分支提交代码，可以不用review，提交到dev的代码，一定要review
* 建议每完成一个小模块的时候，就提交一次，因为大家都是萌新，代码少点review不会太吃力
```
