導入自体はそれほど難しくはなかった。

[vue-svg-loaderを使って画像をcomponent化させる by.Qiita](https://qiita.com/yakiniku0220/items/6aa1ded6f4626a6e25b2)

まず、svgファイルをロードするためのモジュールをインストールする。

```
$ npm i -D vue-svg-loader
```

"node.config.js"にインストールしたモジュールの設定を追加する

```
...
build: {
  extend: (config) => {
    const svgRule = config.module.rules.find((rule) => rule.test.test('.svg'))
    svgRule.test = /\.(png|jpe?g|gif|webp)$/
    config.module.rules.push({
      test: /\.svg$/,
      loader: 'vue-svg-loader',
    })
  },
},
server: {
...
```

もしTypeScriptを使っている場合は、svgファイルの型定義をしなければならないので"vue-shim.d.ts"ファイルに以下の設定を追加する。  
この追加を忘れるとコンパイル時に"Cannot find module"というエラ〜メッセージが表示される。

[TypeScriptでこのローダーを使用するにはどうすればよいですか？ by.vue-svg-loaderのgithub](https://github.com/visualfanatic/vue-svg-loader/blob/dev/docs/faq.md#how-to-use-this-loader-with-typescript)

なお、同ファイルに他の定義があってもその直後に追加すれば良い。

```
declare module "*.svg" {
  const content: any;
  export default content;
}
```

あとはsvgファイルをimportして使えば表示できる。

```
<template>
  <SampleButton />
</template>

<script lang="ts">
import { defineComponent } from '@vue/composition-api'
import SampleButton from '~/static/square_button.svg'
export default defineComponent({
  components: {
    SampleButton,
  },
})
</script>
```