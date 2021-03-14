# reference

- [css http://www.htmq.com/style/](http://www.htmq.com/style/)

- [html5 http://www.htmq.com/html5/index.shtml](http://www.htmq.com/html5/index.shtml)

  * [html5 tohoho](http://www.tohoho-web.com/html/)

- [c++ cplusplus.com](http://www.cplusplus.com/)

- [java7 oracle japanese](http://docs.oracle.com/javase/jp/7/api/)

- [java8 oracle japanese](https://docs.oracle.com/javase/jp/8/docs/api/)

- [WEB色見本 原色大辞典 - HTMLカラーコード](http://www.colordic.org/)

  * [HTML,CSS カラーコード一覧表 ｜ 背景色や文字色の設定](http://www.netyasun.com/home/color.html)


# cpp

 - [c++ template](http://qiita.com/narumi888/items/f656678c78d50c40bc1c)

 - [auto型](http://kaworu.jpn.org/cpp/auto)

 - [c++11 における　for文のauto問題]（http://qiita.com/rinse_/items/cdfce8aa6a685a8ebe0c）

# java

- [Java 8 新機能つまみぐい](http://qiita.com/oohira/items/9c13f92815266cc5112c)

- [oracle java 8 新機能](http://www.oracle.com/technetwork/jp/java/javase/overview/8-whats-new-2157071-ja.html)

# py3

[2014-03-28 Python言語について ](http://lo25131.hatenablog.com/entry/2014/03/28/050134)

- [Pythonで競技プログラミングする時に知っておきたいtips](http://qiita.com/lethe2211/items/b91cc9e2b355ad32f1e6)

  * [Pythonで競技プログラミングする時に知っておきたいtips(データ構造編)](qiita.com/lethe2211/items/fe4e7870ef896ad750bba)
  
  * [Pythonで競技プログラミングする時に知っておきたいtips(入出力編)](http://qiita.com/lethe2211/items/6cbade2bc547649bc040)

- [Python 3: 第 1 回 何が新しいのか2008年 12月 19日](https://www.ibm.com/developerworks/jp/linux/library/l-python3-1/)

- [Pythonを学ぼう](http://www.isl.ne.jp/pcsp/python/)

- [Python3系 基礎文法](http://qiita.com/rohinomiya/items/aab6b16d1a470871713c)

# processing

[https://processing.org/reference/](https://processing.org/reference/)  
[https://p5js.org/reference/](https://p5js.org/reference/)
### p5.js
```js
var max_distance;

function setup() {
  createCanvas(710, 400);
  noStroke();
  max_distance = dist(0, 0, width, height);
}

function draw() {
  background(0);

  for(var i = 0; i <= width; i += 20) {
    for(var j = 0; j <= height; j += 20) {
      var size = dist(mouseX, mouseY, i, j);
      size = size/max_distance * 66;
      ellipse(i, j, size, size);
    }
  }
}
```

###processing

```processing
float max_distance;

void setup() {
  size(640, 360); 
  noStroke();
  max_distance = dist(0, 0, width, height);
}

void draw() {
  background(0);

  for(int i = 0; i <= width; i += 20) {
    for(int j = 0; j <= height; j += 20) {
      float size = dist(mouseX, mouseY, i, j);
      size = size/max_distance * 66;
      ellipse(i, j, size, size);
    }
  }
}
```