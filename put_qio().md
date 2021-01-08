* `screen_change` フラグを立てる
* ncurses の `refresh()` を呼びだす
  * ncurses でバッファリングされている描画があればこれをフラッシュして画面に反映する
