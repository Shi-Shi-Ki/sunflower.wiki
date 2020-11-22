ちょっと動作確認とかしたくて"Jest"をインストールする時に以下の記事を参考にした。

[Vue.js ユニットテストの基本まとめ by.Qiita](https://qiita.com/kskinaba/items/d23259060e6e13b7353c)

概ね記事の通りだが、babel周りでいろいろ突っ掛かったので、その備忘録。  
たった一年前の記事なんだけどなぁ...(汗

```
@vue/test-utils
@babel/preset-env  // 記事にはないが必須
vue-jest
babel-jest
```

本記事を記載した時点の各バージョン

```
"@babel/core": "^7.12.3",
"@babel/preset-env": "^7.12.7",
"@vue/test-utils": "^1.1.1",
"babel-jest": "^26.6.3",
"jest": "^26.6.3",
"vue-jest": "^3.0.7"
```

設定ファイル(.babelrc)もシンプルになった模様

```
{
  "presets": ["@babel/preset-env"]
}
```

package.jsonも記事の通りで問題ない  
一旦これでUnitテストは動いた。