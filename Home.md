**Welcome to the forPIC wiki!**


#**PICのためのレポジトリ**



#[**12F683**](https://github.com/e-no/forPIC/wiki/12F683)


#[**12F1822**](https://github.com/e-no/forPIC/wiki/12F1822)


#**書き込みについて**

**PICKit3で書き込みを行う。赤くてかっこいい。**

**1.  VPP/MCLR (Vpp:プログラミング電圧、PICKit3から12V出る)**

**2. 　VDD Target(5V)**

**3.  VSS Ground**

**4.  PGD (ICSPDAT)**

**5.  PGC (ICSPCLK)**

***


**POWER**       > 緑    USBポートから電源が供給されている

**ACTIVE**	> 青	PCに接続され、通信がアクティブ状態

**STATUS**	> 緑	正常に動作している状態

　　　　　　         > 黄	プログラムの書き込みなどの処理によりビジー状態 (Busy)

　　　　　　         > 赤	エラー状態 (Error)
***




#**Note**

_**IDE:MPLAB X IDE (ver 2.30)**_

_**compiler:XC8 (ver 1.33)**_


**コンパイラのインストール時、インストールが進まず、エラーを吐くときはフォントサイズを下げること**