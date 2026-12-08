# 東大阪吹奏楽団 公開ワークショップ LP

## ファイル構成
- `index.html` … ページ本体（文章・申込リンクはここ）
- `style.css` … 見た目（色・フォントは一番上の `:root` だけ）
- `main.js` … 動き（触らなくてOK）
- `tokushoho.html` … 特定商取引法に基づく表記（【要記入】を埋める）
- `assets/` … 画像

## 書き換える場所
1. **申込フォームの届け先**：`index.html` の `<form id="apply" action="https://formsubmit.co/メールアドレス">` のメールアドレス（今は higashiosaka.winds@gmail.com）
   - **最初の1回だけ**：公開後にフォームを1回送信すると、そのアドレスに FormSubmit から「確認メール」が届きます。中のボタンを押すと、以降の申込が届くようになります。
   - 届いた申込メールに「返信」すると、申込者に返信できます。
2. **特商法ページ**：`tokushoho.html` の【要記入】を埋める
3. **公開後**：`index.html` の `og:image` を `https://公開URL/assets/flyer.png` に変える（SNS共有用）

## クレジットカードの案内
Stripe の決済リンクを、申込メールへの返信に貼って送ります。
1. Stripe ダッシュボード → 決済リンク → 新規作成
2. 商品を「演奏参加」1,000円・「聴講」500円の2本作る（数量は固定）
3. 申込メールへの返信に、該当のリンクを貼る

## 公開（GitHub Pages）
リポジトリの Settings → Pages → Branch を `main` / `/ (root)` にして Save。
公開URL：`https://ユーザー名.github.io/リポジトリ名/`

## 直したいとき
GitHub でファイルを開き、鉛筆アイコン → 編集 → Commit changes。1〜2分で反映されます。
