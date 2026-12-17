# zmk-config-rodeoman

お苦しみビルドガイドは[こちら](/docs/v1/buildguide_v1.md)

## トラックボールのレイヤ別動作

左側トラックボールはレイヤに応じて動作が切り替わり、右側トラックボールはスクロール専用です。

| レイヤ | 動作 |
| --- | --- |
| QWE、LIN、CAD、ADJ、ADJL、WINS | マウス移動。操作後はAMLレイヤーを100秒間有効化 |
| LWR、LWRL、LWRW | 低速マウス移動 |
| RSE、RSEL、RSEW、NUM、NUML、NUMW | スクロール |
| NIC、NICL、WIN、MOV、MOVL、MOVW、ADJW | トラックボールを矢印キー入力に変換 |
| BLE | 右／左で次／前ページ、上／下でファイル切替 |

AMLレイヤーでは、右手親指側の3キーでマウスの左・中・右クリックを行います。

<img src="keymap-drawer/rodeoman.svg">
