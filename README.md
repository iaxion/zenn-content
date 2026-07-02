# iaxion Zenn Content

[money-tools](https://money-tools.iaxion.dev/) の自律ループが自動生成・公開する Zenn 記事リポジトリ。

## 仕組み

1. ビルダーエージェントが `docs/zenn-drafts/*.md` に記事を書く
2. `zenn-sync.yml` がこのリポジトリの `articles/` に自動同期
3. Zenn が自動で公開

## ローカル執筆環境（任意）

```bash
npm init --yes
npm install zenn-cli
npx zenn preview
```
