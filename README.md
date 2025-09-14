# RL7023-USB - MB-RL7023-11/DSS to USB Bridge Board

Wi-SUN モジュール「MB-RL7023-11/DSS」を USB Type-C デバイスとして扱うための基板です。  
USB-UART コンバータ「FT231X」を採用しており、USB 経由でシリアル通信が可能です。

![image_f](./images-for-doc/image_f.jpg)
![image_fm](./images-for-doc/image_fm.jpg)
![image_b](./images-for-doc/image_b.jpg)

## ディレクトリ構成

- kicad - KiCAD 9 プロジェクト
- gerber_jlcpcb - JLCPCB 製造用ガーバ
- bom - 部品表  
  コンデンサ・抵抗等は、定格を満たせば互換品で問題ありません  
  (基本的に 5V を超える耐圧、1/10W 等)
- images-for-doc - 本ドキュメント用の画像

## 備考

### モジュールのリセット

経験則上、この Wi-SUN モジュールを扱うためのソフトウェア・ライブラリを再起動したときの状態管理が難しいため、シリアルポートの (再) オープン時にモジュールをリセットするようにしました。  
具体的には DTR が LOW レベルとなる際、Wi-SUN モジュールの RESET ピンも瞬間的に LOW レベルとなるようにしています。  
このリセットが不要な場合には、C8 を非実装としてください。

### LED

RX・TX シルクは、この基板から USB 側に見たものです。  
USB ホストから Wi-SUN モジュールへの命令送信時は RX LED が点滅し、それに対する Wi-SUN モジュールからの応答時には TX LED が点滅します。

## License

MIT License  
See [LICENSE](./LICENSE) for more details.
