# FMA -UE予後予測

このフォルダは、そのまま公開できる静的サイトです。

## 使い方

- `index.html` をブラウザで開くと、オフラインでも予測計算ができます。
- 外部APIやCodexへの通信は行いません。

## 誰でも使えるURLにする方法

### Netlifyで公開する場合

1. https://app.netlify.com/drop を開きます。
2. このフォルダ、または `fmue-predictor-public.zip` をドラッグ&ドロップします。
3. 表示されたURLを共有します。

### GitHub Pagesで公開する場合

1. GitHubで新しいリポジトリを作成します。
2. このフォルダ内の `index.html` をアップロードします。
3. リポジトリの Settings > Pages で公開元を `main` ブランチにします。
4. 表示されたURLを共有します。

## 注意

この予測は van der Vliet et al. 2020 の縦断混合モデルに基づく補助ツールです。論文中でも、臨床実装には外部妥当性検証が必要とされています。
