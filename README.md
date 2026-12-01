# VRゲーム作品集

## 公開
1. このフォルダの「中身」を、公開リポジトリの一番上の階層にアップロードする
2. Settings → Pages → Deploy from a branch → main / (root) → Save
3. 数分後、https://ユーザー名.github.io/リポジトリ名/ を開く

## 作品を入れる
- w01〜w11 の中身を生徒の作品に置き換える(最初に開くファイル名は index.html)
- works.js の title と note を書き換える

## 作品を増やす
1. w12 フォルダを作り、作品を入れる
2. works.js の ]; の直前に1行足す
   { folder: "w12", title: "作品12", note: "" },

## 注意
- 氏名・顔写真は入れない
- ファイル名の大文字・小文字をそろえ、相対パスで指定する
- .nojekyll は GitHub の自動変換を止めるファイル(見えない場合がある)
