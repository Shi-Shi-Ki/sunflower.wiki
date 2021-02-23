### project反映時にnodeエラーが発生した場合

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
