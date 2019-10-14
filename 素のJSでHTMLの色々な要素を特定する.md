- 参考URL
  - [あらゆる要素を取得する](http://yasumoha.com/blog/javascript%E3%81%82%E3%82%89%E3%82%86%E3%82%8B%E8%A6%81%E7%B4%A0%E3%82%92%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8B/)

- 対象サイト
  - [Seleniumテストようサイト](http://example.selenium.jp/reserveApp/)

- 使用するブラウザ
  - ここでは Chromeを使用する

- 手順
1. 対象サイトをChromeで開く
2. デベロッパー用ツールを開く
3. Consoleを表示

```
# 人数の要素取得
> elm = document.getElementById("headcount")
> elm.value
# span4クラスが設定されている要素を取得
> elms = document.getElementsByClassName("span4")
# １つ目にフォーカスを当てる
> elms[0]

```