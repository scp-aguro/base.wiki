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

参考:
- https://qiita.com/konatsu_p/items/dfe199ebe3a7d2010b3e
- https://zenn.dev/itosho/articles/git-commit-message-2023
- https://www.conventionalcommits.org/
- https://seesparkbox.com/foundry/semantic_commit_messages
- http://karma-runner.github.io/1.0/dev/git-commit-msg.html
