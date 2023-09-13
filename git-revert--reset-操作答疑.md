### 简介
- git revert 通俗点理解是对 git 的 commit 和 merge 行为进行逆操作
- 如果分支上提交了一个 commit，可以对 commit 进行移除，也可以再次恢复该 commit
- 如果分支上存在一个 merge 记录，也可以对该 merge 进行移除，也可以再次恢复该 merge
- 分支(主干)上的代码 commits 记录一般由开发者的直接 commit 记录 和 merge 操作组成。（如果进行过 revert 操作，revert 产生的 commit 本质上也是由这两种方式产生的 commit 记录）
- 综上可得出，该操作对临时下线某个功能比较友好，以后需要重新上线某个功能也是可以的

```bash
# 剥离commit
git revert -n [commit_id]
# 剥离 merge，参数 -m 后面的数字一般是取1，也可能取2、3等，情况比较复杂先不展开
git revert -m 1 [commit_id]
# 然后就可以进行 git commit 和 git push 操作
# 代码剥离完成
```

git revert 对剥离代码很方便，`但是会存在以下坑`：

### 坑点1：主干合到开发分支会导致代码“丢失”？

- 开发分支：有 commit1
- 主干：commit1 被 revert 了

这种情况下，开发把主干合到开发分支，会导致自己的代码“不见了”，如果开发分支上存在对于 commit1 功能的修改，情况可能会更复杂点，代码会“丢失”一部分

`解决办法`

1. 找出之前 revert 记录的 commit_id
1. 从主干打一个分支 feature/restore_xxxx，再次执行 revert 操作，把代码恢复回来

```bash
# commit 的情况
git checkout feature/restore_xxxx
git revert -n [revert 操作的 commit_id]
git commit
git push
```
3. 把 开发分支 代码合到 feature/restore_xxxx

进行这个操作后，后续的开发可以在 feature/restore_xxxx 分支继续修改了，后续把主干代码合到开发分支也不会“丢失”代码了

### 坑点2：分支代码合到主干会提示无修改？

如果分支没有修改的情况下，这种情况其实是正常的。因为分支代码只是被剥离了，你分支的 commit 记录还存在于主干，所以 git 系统会认为你已经合过代码了，不能再次合并

`解决办法`

和上面的类似，先进行 revert （即对上一次 revert 进行逆操作）

1. 找出之前 revert 记录的 commit_id
2. 从主干打一个分支 feature/restore_xxxx，再次执行 revert 操作，把代码恢复回来

```bash
# commit 的情况
git checkout feature/restore_xxxx
git revert -n [revert 操作的 commit_id]
git commit
git push

# merge 的情况
git checkout feature/restore_xxxx
git revert -m 1 [revert 操作的 commit_id]
git commit
git push
```
3. 把 feature/restore_xxxx 合回主干(回归分支)
4. 发布

### 和 git reset --hard [commit_id] 对比
主干的代码剥离也可以用这种方式回到某个旧 commit 处，然后通过 `git push -f` 剥离主干最新的几个不需要的提交。

这种操作的好处有：
1. 被剥离的分支不需要特殊处理即可再次合入主干
2. 从主干新打的开发分支不含剥离的代码，合到被剥离的分支上也不会发生代码“丢失”的情况

不好的地方：
1. 需要对主干进行解除锁定，才能进行 push，有一定危险性
2. 需要对于没问题的代码再次进行 merge 操作，人工操作的话有一定的漏合风险
3. 假如在剥离代码前就有开发者用主干打了开发分支，而在回归阶段又没注意到的话，那么 ta 的分支上线的时候可能`会带上被剥离的代码`

### 总结
- 假如你的 commit 或 merge 被 revert 过，如果要重新上线，`一定`要`再次进行revert`
- revert 剥离代码的操作虽然方便，在 gitlab 可视化界面也能操作，但是没注意的话会导致一些问题。`一定要了解` revert 操作和  `revert 逆操作`的区别，然后才可以用 revert 剥离代码
- 主干代码的某个 commit 或 merge 被 revert 过了，别的开发者从主干打的开发分支不会带上该分支，因此也不存在别的开发者会误上某个被剥离的代码
- git reset --hard 和 revert 操作各有优缺点，建议`优先用` git reset --hard，操作比较简单易懂

最后，欢迎各位对此操作有疑问的可以联系笔者进行讨论

### 参考资料
- [Git 之 revert](https://blog.csdn.net/liuxiao723846/article/details/122691779)