以下是各个分支的用途:

- master：存放对外发布的版本，这里面的所有代码都是可以直接用于生产环境的。

- develop：日常开发的主要分支，包含了项目最新的功能和代码，所有的新功能都应该基于该分支开发。

- feature：开发新功能都从 develop 分支出来，开发完成后合并回 develop 分支。

- release：准备要发布新版本时，从 develop 分支出来，进行发布前的优化调整，完成后，合并到 master 和 develop 分支，然后给 master 分支打上版本标签。

- hotfix：线上出现严重 bug 时，需要及时修复，从 master 分支切出，修复后直接合并到 master 和 develop 分支。