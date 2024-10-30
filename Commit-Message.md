## commit messageの目的
コードレビュー時に変更の履歴をレビュワーが追えるようにする。  
[参考](https://abicky.net/2018/01/09/075041/)

## 綺麗な履歴作り（[参考](https://moneyforward-dev.jp/entry/2015/11/30/reviewable-commit-log/)）
- 同じ機能のコミットは一つのコミットに統合して冗長性を無くす
- 分けられる機能が混ざっているコミットは分割してそれぞれの機能ごとのコミットを作成する
- コミットを議論性の低い順番に並べ替える

### [commitのつまみ食い](https://qiita.com/okmtz/items/62aa5a25f75b1754a861)
mergeする際に特定のcommitのみを適用したい場合
```
git checkout a
git cherry-pick Aのコミットid Bのコミットid
```
### [commitの統合](https://qiita.com/tsuuuuu_san/items/f708a9f7ea8ab8eb6945)
複数のcommitを1つにまとめる
指定するコミットidは、リベースしたいところの一つ前。
```
git rebase -i コミットid
```

### 

## Format
`<type>: <subject>`

## Example

```
feat: ユーザーが入力した文字列をテーブルに格納する機能を追加
^--^  ^------------^
|     |
|     +-> 現在形で要約する。
|
+-------> type: chore, docs, feat, fix, refactor, style, test
```

### types:

- `feat`: 新しい機能の追加や変更
- `fix`: バグの修正
- `docs`: ドキュメントのみの変更
- `style`: 空白、フォーマット、セミコロン追加など
- `refactor`:　仕様に影響がないコード改善、変数の名前変更など
- `test`: テストコードの追加や修正
- `chore`: 補助ツール、ライブラリの追加など、上記の接頭辞に当てはまらない修正

## その他
- レビュアーがPull Requestのコミット一覧を見たときに"ストーリー"が分かることを意識する
- 基本的に一行コメントで細かくcommitする

## よく使うコマンド
### 通常
```
git commit -m "prefix: 機能を追加"
```
### stagingを直前のcommitに入れる
```
git commit --amend --no-config
```
### コミットメッセージを変更
```
git commit --amend
```
コードエディターが勝手に開くので、そこで編集する。  
コードエディターを閉じる場合は`command + w`


```
git push --force-with-lease --force-if-includes origin HEAD
```

参考:
- https://qiita.com/konatsu_p/items/dfe199ebe3a7d2010b3e
- https://zenn.dev/itosho/articles/git-commit-message-2023
- https://www.conventionalcommits.org/
- https://seesparkbox.com/foundry/semantic_commit_messages
- http://karma-runner.github.io/1.0/dev/git-commit-msg.html
