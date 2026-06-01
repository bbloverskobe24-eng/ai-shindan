# AI適性診断（FutureBright）

リード獲得用のセルフ診断ツール（静的HTML / バックエンド不要）。

## 公開（GitHub Pages）
このリポジトリの内容をそのまま GitHub Pages で公開できます。
- `index.html` … 診断本体
- `privacy.html` … プライバシーポリシー

## 公開後の設定（任意・後からでも可）
`index.html` 内の次の箇所を編集すると、データ蓄積・LINE連携が有効になります。
- `SAVE_ENDPOINT` … Google Apps Script のウェブアプリURL（結果をスプレッドシートに蓄積）
- `ELME_URLS{A〜E}` / `ELME_FALLBACK` … エルメのタイプ別流入URL（タグ付与＋ステップ配信）

詳細手順は社内資料「データ収集セットアップ手順」「エルメ連携 実装キット」を参照。

© FutureBright株式会社
