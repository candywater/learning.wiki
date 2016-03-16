- html
  *  <          ``` &lt; ```
  *  スペース 	```&nbsp;```　
  *  >	        ```   &gt;```
  *  ≠	```&ne;```

- [html特殊文字](http://www.htmq.com/text/index.shtml)

- [latex](http://www1.kiy.jp/~yoka/LaTeX/latex.html)  用例　<-一番使う

- [latex symbol reference](http://web.ift.uib.no/Teori/KURS/WRK/TeX/symALL.html)

- [latex space](http://www.latex-cmd.com/struct/space.html)

- [latex 数式コマンド](http://denko-laboratory.ddo.jp/pc/latex/latex_command_math.htm)
- [latex 記号](http://oku.edu.mie-u.ac.jp/~okumura/texfaq/intro/symbols.pdf)

- [latex 記号２](http://www002.upp.so-net.ne.jp/latex/kigou_all.html)

---

 - [How to show same content in every page (same header/footer, by example) when exporting to pdf #806](https://github.com/hakimel/reveal.js/issues/806)

 - [Master slide with headers and footers #174](https://github.com/hakimel/reveal.js/issues/174)
  ```
Glad you like it! 
If you want some persistent elements you can place them directly 
in the <div class="slides">` container. 
That's where I keep the controls and progress bar etc.
  ```

 - [e-gor/Reveal.js-Title-Footer](https://github.com/e-gor/Reveal.js-Title-Footer)

 - [footer-reveal.js](http://iainandrew.github.io/footer-reveal/)(没用过，不知道效果)
```
Download and add footer-reveal.js after jQuery, before your closing <body> tag.

<script src="jquery.min.js"></script>
<script src="footer-reveal.js"></script>
Then, in your JS file, call the footerReveal() function on your footer element. Like this:

$('footer').footerReveal();
```
---

- [markdown](http://qiita.com/higuma/items/3344387e0f2cce7f2cfe)

---
```
<div data-markdown>
</div>
<p style="text-align: left" class="fragment">
</p>
<aside class="notes">
発表者が見るノート
伝えたいことをメモ
</aside>
```
---

- math.js
```html5
<script>
	Reveal.initialize({
		history: true,
		transition: 'linear',

		math: {
			// mathjax: 'http://cdn.mathjax.org/mathjax/latest/MathJax.js',
			config: 'TeX-AMS_HTML-full'
		},

		dependencies: [
			{ src: '../../lib/js/classList.js' },
			{ src: '../../plugin/math/math.js', async: true }
		]
	});
</script>
```

---

- initialize
```
Reveal.initialize({
    controls: false,                 // 右下のコントロールを非表示
    progress: false,                 // 下部の進捗バーを非表示
    slideNumber: true,               // 右下にスライドのページ番号を表示
    history: true,                   // 各ページをブラウザの履歴に残す
    overview: false,                 // Escで表示できる「概要」ページを表示不可にする
    center: false,                   // スライドの垂直方向中央表示をしない（上寄せになる）
    touch: false,                    // タッチ操作を無効化
    loop: true,                      // スライドをループさせる
    rtl: true,                       // 右から左へのスライド
    fragments: false,                // fragmentsを無効化する
    autoSlide: 1000,                 // 自動スライドをミリ秒単位で設定。デフォルトは0（自動スライドしない）
    autoSlideStoppable: false ,      // 左下の自動スライド停止用のボタンを非表示にする
    mouseWheel: true,                // マウスのホイールによるスライドを可能にする
    transition: 'cube',              // キューブ状の transition でスライドを動作させる
                                     // 設定値 default/cube/page/concave/zoom/linear/fade/none
    transitionSpeed: 'slow',         // スライド速度を遅く設定。 設定値 default/fast/slow
    // 視差背景の画像URL設定
    parallaxBackgroundImage: 'https://s3.amazonaws.com/hakim-static/reveal-js/reveal-parallax-1.jpg',
    // 視差背景のサイズを設定
    parallaxBackgroundSize: '2100px 1024x',

});
<script type="text/x-mathjax-config">
  MathJax.Hub.Config({
    tex2jax: {
      inlineMath: [ ['$','$'], ["\\(","\\)"] ],
      displayMath: [ ['$$','$$'], ["\\[","\\]"] ]
    }
  });
</script>
```
[http://qiita.com/tbpgr/items/fe0a1a7ca91cbb59eb99]

---
