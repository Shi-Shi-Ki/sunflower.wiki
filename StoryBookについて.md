### 設定ファイルについて

```
(node:1757) DeprecationWarning: Configuration files such as "config", "presets" and "addons" are deprecated and will be removed in Storybook 7.0.
Read more about it in the migration guide: https://github.com/storybookjs/storybook/blob/master/MIGRATION.md#to-mainjs-configuration
```

5.3からは"config"と"presets"は"main.js"に統一されて非推奨になった模様。

7.0には完全に削除されるらしい。

[本家のコメント](https://medium.com/storybookjs/declarative-storybook-configuration-49912f77b78)

### SCSSについて

SCSSを使うには設定を追加する必要がある

[本家の手順](https://storybook.js.org/docs/react/configure/webpack#extending-storybooks-webpack-config)

```
const path = require('path'); // これも忘れずに追加すること!
...
    webpackFinal: async (config, { configType }) => {
        config.module.rules.push({
            test: /\.scss$/,
            use: ['style-loader', 'css-loader', 'sass-loader'],
            include: path.resolve(__dirname, '../'),
        });
        return config;
    },
```