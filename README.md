# 鍋にぽいっと！具材投げサイト

具材名を入力すると、土鍋へぽいっと飛び込むアニメーションが流れ、そのままGoogleフォームへ送信される静的サイトです（`index.html` 1ファイル完結）。
送信された具材の一覧は、Googleフォームに連携したスプレッドシート側で確認します。サイト内に管理者画面はありません。

## 設定（Googleフォームの値を差し替える）

`index.html` の `<script>` 先頭にある2つの定数を書き換えます。

```js
const FORM_RESPONSE_URL = "https://docs.google.com/forms/d/e/ここにフォームIDを入れる/formResponse";
const ENTRY_ID = "entry.0000000000";
```

手順:

1. Googleフォームで「具材名」を聞く質問（記述式・短文）を1つ作る。
2. フォーム編集画面の「︙ → 事前入力したURLを取得」で、その質問にテスト文字を入力してURLを発行する。
3. 発行されたURLの中にある `entry.123456789=テスト文字` の `entry.〜` 部分が `ENTRY_ID`。
4. `FORM_RESPONSE_URL` は `https://docs.google.com/forms/d/e/（フォームID）/formResponse` の形にする。フォームIDはフォームのURLに含まれる長い文字列。
5. 回答一覧は、フォームの「回答」タブから連携したスプレッドシートで確認する（管理者用）。

※ 送信は `fetch` の `mode: "no-cors"` で行うため、サイト側で送信成否は確認できません（仕様）。届いているかはスプレッドシート側で確認してください。

## GitHub Pagesで公開する

1. GitHubで新しいリポジトリを作成する（例: `nabe-poi`）。
2. このフォルダの `index.html`（とこのREADME）をリポジトリにアップロードする。
3. リポジトリの **Settings → Pages** で、Source を「Deploy from a branch」、Branch を `main` / `(root)` に設定して Save。
4. 数分後に `https://（ユーザー名）.github.io/（リポジトリ名）/` で公開される。
5. 公開URLをお客様向け告知に載せる。

設定値（フォームIDなど）を変更した場合は、`index.html` を差し替えて再度アップロードすれば反映されます。
