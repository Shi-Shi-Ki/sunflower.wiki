## install手順

（背景的なこと）  
そもそもこれを導入した理由はPCのスペック的な問題なのが大きい。  
ローカルでいくつもdockerコンテナを動かしていると動作が不安定になるので、少しでもそのリスクを下げたいと思った。  
OSSなら無料っぽいので使わない手はない！  

公式ページにアクセスして、githubアカウントで登録を行う。  
すると以下の2つコマンドを順番に実行する旨のメッセージが表示される。

1: chromaticの関連パッケージをインストール
```
$ npm install --save-dev chromatic
```

2: サーバにデプロイする（トークンはアカウント発行後のチュートリアルで表示される）
```
$ npx chromatic --project-token=xxxxxxxxxx
```

#### 参考資料
[Chromatic公式ページ](https://www.chromatic.com/)

[StoryBookの公式チュートリアル（日本語訳）](https://www.learnstorybook.com/intro-to-storybook/react/ja/deploy/)

[storybookをさらに有効活用するためにchromaticを導入する](https://zenn.dev/trfv/articles/65bee32866e650975af4)

[綺麗なReactコンポーネント設計でモノリシックなコンポーネントを爆殺する by.Qiita](https://qiita.com/teradonburi/items/6828635d2e70dba6637d#visual-regression-test%E8%A1%A8%E7%A4%BA%E5%9B%9E%E5%B8%B0%E3%83%86%E3%82%B9%E3%83%88)

## 修正後の再デプロイについて

修正したら以下のコマンドを実行すれば反映される。

```
$ npx chromatic --project-token=xxxxxxxxxx

Chromatic CLI v5.6.3
https://www.chromatic.com/docs/cli
...
✔ Build 5 passed!
No visual changes were found in this build.
ℹ View build details at https://www.chromatic.com/build?appId=xxxxxxxxxx&number=1
```

build後の確認は、コンソール上に出力されたURLにアクセスすれば良い。
```
https://www.chromatic.com/build?appId=xxxxxxxxxx&number=1
```

## サーバデプロイ時にnodeエラーが発生した場合

```
$ npx chromatic --project-token=xxxxxxxxxx
...
ERR! Node Sass could not find a binding for your current environment: OS X 64-bit with Node.js 12.x
ERR! 
ERR! Found bindings for the following environments:
ERR!   - Linux 64-bit with Node.js 12.x
...
```

ホスト側とバージョンが合わないために発生するらしいので、以下のコマンドで再ビルドすると解決する。

```
$ npm rebuild node-sass
```

#### 参考資料
[Nodeのバージョンを上げたらnode-sassがエラーを吐いたのでコードリーディングしてみた](https://dev.classmethod.jp/articles/node-sass-could-not-find-a-binding/)
