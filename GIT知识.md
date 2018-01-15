1.有时候出现不必要的提交，例如提交的备注内容写错别字了想重新修改但是又不想出现修改错别字这条记录，怎么办?

用 git rebase 命令重新设置基线  例如: 可以用 `git rebase -i HEAD~1`，然后弹出一个文本内容 把‘pick’改成‘edit’保存退出。再结合`git commit --amend ‘修改内容’`,然后 `git rebase --continue`即可。

***
