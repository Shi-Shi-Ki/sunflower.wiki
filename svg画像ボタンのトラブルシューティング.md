## ボタンラベルを中央揃えするには...

svgで画像ボタンを作成した際、ボタン内のラベルが微妙に中央からずれている現象が起こった。  
当ページはそれを解消する方法について記載する。

結論としては、svgタグに`style="display: block;"`を追加すれば良い。

```
<!-- タグ -->
<div>
 <div class="square_button"> // A
  <svg ...                   // B
  ...
  <div class="square_button_text">
    <div class="label-h2 text-color-w">LOGIN</div>
  </div>
```

```
/* scss */
.square_button {
  position: relative;
  display: inline-block;
  & .square_button_text {
    position: absolute;
    display: inline-block;
    width: auto;
    height: auto;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%); 
    -webkit-transform: translate(-50%, -50%);
    -ms-transform: translate(-50%, -50%);
  } 
}
```

```
(イメージ)
+-------+
|       | // 微妙な位置ずれを起こす...
| LOGIN |
+-------+
```

chormeのデバッグモードでAとBの範囲を見ると、Aの方が大きくBが小さいという現象が起こる。  
力技ではどうにもならないので、テキストエディタを用いてsvgタグに以下のstyle属性を追加すれば解決する。  
＊スペース除去をするため`preserveAspectRatio="none"`を追加するがおすすめ。

```
<svg ... preserveAspectRatio="none" style="display: block;">
```

追加後はAとBのギャップがなくなり、ボタンラベルも綺麗に中央にくるようになる。

(参考資料)  
[How to get rid of extra space below svg in div element (by.stackoverflow)](https://stackoverflow.com/questions/24626908/how-to-get-rid-of-extra-space-below-svg-in-div-element)