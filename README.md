# Zenn 記事置き場

このフォルダで書いた記事を GitHub に送ると、Zenn に反映されます。

## はじめに 1 回だけ

1. PowerShell でこのフォルダを開く
   ```powershell
   cd "$env:USERPROFILE\OneDrive\デスクトップ\zenn-contents"
   ```
2. 必要な道具を入れる
   ```powershell
   npm install
   ```
3. Zenn と GitHub をつなぐ（ブラウザで自分で操作）
   1. https://zenn.dev にログイン
   2. 右上のアイコン → 「ダッシュボード」 → 「GitHub連携」
   3. 「リポジトリを連携する」 → `zenn-contents` を選ぶ
   4. デプロイするブランチは `main`

## 記事を書く

1. 新しい記事を作る（`my-first-post` の部分は英数字とハイフンで自由に。12〜50文字）
   ```powershell
   npx zenn new:article --slug my-first-post --title "記事のタイトル"
   ```
   → `articles/my-first-post.md` ができます。
2. ファイルを開いて本文を書く。先頭の `---` で囲まれた部分は設定です。
   - `title` … タイトル
   - `emoji` … アイコンの絵文字 1 つ
   - `type` … `tech`（技術）か `idea`（考え・感想）
   - `topics` … タグ。例 `["python", "競馬"]`（5 個まで）
   - `published` … `false` = 下書き、`true` = 公開
3. 見た目を確かめる
   ```powershell
   npx zenn preview
   ```
   → ブラウザで http://localhost:8000 を開く。止めるときは `Ctrl + C`。

## 公開する

1. 記事の `published: false` を `published: true` に変える
2. GitHub に送る
   ```powershell
   git add .
   git commit -m "記事を追加"
   git push
   ```
3. 1〜2 分で Zenn に出ます（ダッシュボードの「デプロイ履歴」で確認できます）

## 注意

- 一度公開した記事のファイル名（slug）は変えない。変えると別の記事として扱われます。
- 画像は `images/` フォルダに置き、本文では `![説明](/images/ファイル名.png)` と書きます。
- 公開をやめたいときは `published: false` に戻して push。

参考: [Zenn CLI の使い方（公式）](https://zenn.dev/zenn/articles/zenn-cli-guide)
