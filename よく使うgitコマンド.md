## ブランチの削除
```
// ローカルのブランチを削除する場合
git branch -d localBranchName

// リモートのブランチを削除する場合
git push origin --delete remoteBranchName
```

## ブランチ名の変更
### ローカルブランチ名の変更
```
$ git branch -m 古いブランチ名 新しいブランチ名

// 今いるブランチの名前を変更する場合
$ git branch -m 新しいブランチ名
```
## 差分確認
ステージングしていない差分
```
git diff
```
ステージングしている差分
```
git diff --cached
```
## リモートブランチ名の変更
```
$ git branch -m 古いブランチ名 新しいブランチ名
$ git push -u origin 現在のブランチ名      // $ git push -u origin HEAD とするとブランチ名を入力しなてもpushできるので便利です。
$ git push origin :リモートのブランチ名
```

## commitの整形
HEADから3つ分のcommitを整形（順番変えたり、commitを統合したり）. 
gitLensを入れるとすごくやりやすくなる
```
git rebase -i HEAD~3
```