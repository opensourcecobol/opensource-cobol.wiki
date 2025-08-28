# Windows版インストール手順

## 0. 前提条件
opensource COBOLのWindows版ではコンパイラに[Visual Studio](https://www.microsoft.com/ja-jp/dev/default.aspx)に含まれるCLコンパイラを利用しています。
そのため、まずはを[Visual Studio](https://www.microsoft.com/ja-jp/dev/default.aspx)インストールして下さい。
エディションに関しては各自の必要に応じて選択をして下さい。

ここでは各種ファイルの設置先は以下のパスとして説明します。ご自身の環境に合わせて読み替えてください。
また、環境変数に表記があるものについては、システムの環境変数に該当のパスを追加してください。
※実行時にバッチファイル等で設定することも可能です。

|パス|環境変数|概要|
|---|---|---|
|D:\osscobol\include|INCLUDE|ヘッダーファイル|
|D:\osscobol\lib|LIB|DLL|
|D:\osscobol\bin|PATH|実行ファイル（コンパイラ等）|
|D:\osscobol\share\config||設定ファイル（config等）|


## 1. 外部ライブラリのインストール

### 1.1.  MPIRのインストール

* [MPIR](https://web.archive.org/web/20220204054313/http://www.mpir.org/)のページからダウンロードをします。

* 圧縮ファイルの展開後"build.vc10\mpir.sln"をVisual Studioで開きます
![mpirディレクトリ](https://github.com/opensourcecobol/opensource-cobol/wiki/image/mpir/mpir-dir.png)

* 自分の環境に合わせて[Win32/x64]を選択します。
* ビルドする対象は「dll_mpir_gc」のため、プロジェクトを選択します。
![mpir_vc1](https://github.com/opensourcecobol/opensource-cobol/wiki/image/mpir/mpir-vc1.jpg)

* メニューのビルドからプロジェクトのビルドを選択します。
![mpir_vc2](https://github.com/opensourcecobol/opensource-cobol/wiki/image/mpir/mpir-vc2.jpg)

* ビルド状況が出力され、問題がなければ正常終了が表示されます。
![mpir_vc3](https://github.com/opensourcecobol/opensource-cobol/wiki/image/mpir/mpir-vc3.jpg)

* MPIRを展開したディレクトリ直下の「dll\アーキテクチャ\コンフィグ」ディレクトリにヘッダーとDLLが作成されます。
* 今回はx64とreleaseを選択しています。
![mpir_result](https://github.com/opensourcecobol/opensource-cobol/wiki/image/mpir/mpir-result.jpg)

* それぞれを所定の位置に置きます。D:\osscobol\libにmpir.dllとmpir.libを、D:\osscobol\includeにgmp.hを設置します。これでmpirのビルドは完了です。
![mpir_lib](https://github.com/opensourcecobol/opensource-cobol/wiki/image/mpir/mpir-lib.jpg)

* 以下のディレクトリに必要なファイルがあることを確認してください。
    * D:\osscobol\include
        * gmp.h

    * D:\osscobol\lib
        * mpir.dll
        * mpir.lib

### 1.2.  PDcursesのインストール

* [PDcurses](http://pdcurses.sourceforge.net/)のページからダウンロードします。

* 圧縮ファイルの展開します。
![ダウンロードファイル](https://github.com/opensourcecobol/opensource-cobol/wiki/image/pdcurses/download.jpg)

* Visual Studioの開発者コマンドプロンプトを開きます。
![開発者コマンドプロンプト](https://github.com/opensourcecobol/opensource-cobol/wiki/image/pdcurses/vc_run.jpg)

* PDCursesのwin32ディレクトリに移動して、namkeを実行します。
![nmake実行1](https://github.com/opensourcecobol/opensource-cobol/wiki/image/pdcurses/biuld.jpg)
![nmake実行2](https://github.com/opensourcecobol/opensource-cobol/wiki/image/pdcurses/build2.jpg)

* 64bit版のビルドをする場合、win32ディレクトリのvcwin32.mak中の/MACHINEをX64に変更します。
![64bit版](https://github.com/opensourcecobol/opensource-cobol/wiki/image/pdcurses/64bit_makfile.jpg)

* nmakeする際には、Visual Stdioの環境設定を64bitで行います。
![vc64bit](https://github.com/opensourcecobol/opensource-cobol/wiki/image/pdcurses/vc_64bit_run.jpg)

* 完了すると、DLLファイルができます。
![DLLファイル](https://github.com/opensourcecobol/opensource-cobol/wiki/image/pdcurses/dll.jpg)
![ヘッダーファイル](https://github.com/opensourcecobol/opensource-cobol/wiki/image/pdcurses/header.jpg)

* 先ほどのDLLファイルとヘッダーファイルを所定の場所に置きます。D:\osscobol\libにpdcurses.dllとpdcurses.libを、D:\osscobol\includeにcurses.h、curspriv.hを設置します。これでPDCursesのビルドは完了です。


* 以下のディレクトリに必要なファイルがあることを確認してください。
    * D:\osscobol\include
        * curses.h
        * curspriv.h

    * D:\osscobol\lib
        * pdcurses.dll
        * pdcurses.lib



## 2. opensource COBOLのインストール

ここまでで、以下ディレクトリに以下ファイルが設置されています。<BR>

* D:\osscobol\include
    * curses.h
    * curspriv.h
    * gmp.h

* D:\osscobol\lib
    * mpir.dll
    * mpir.lib
    * pdcurses.dll
    * pdcurses.lib

ここからopensource COBOLをインストールしていきます。

* githubからチェックアウトしたもの、もしくは[HP](http://www.osscons.jp/osscobol/download/)からダウンロードしたファイルを展開します。
![ダウンロードファイル](https://github.com/opensourcecobol/opensource-cobol/wiki/image/oscobol/download.jpg)

* win32ディレクトリに移動します。
![win32ディレクトリ](https://github.com/opensourcecobol/opensource-cobol/wiki/image/oscobol/win32.jpg)

* 今回のインストール先に合わせてdefaults.hを編集します。
今回のインストール先に合わせて以下のようにします。

|パス|概要|
|---|---|
|COB_CFLAGS|"-I D:\\osscobol\\include"|
|COB_LIBS|"D:\\osscobol\\lib\\libcob.lib D:\\osscobol\\lib\\mpir.lib"|
|COB_CONFIG_DIR|"D:\\osscobol\\share\\config"|

![defaultsファイル](https://github.com/opensourcecobol/opensource-cobol/wiki/image/oscobol/defaults.jpg)

* ソリューションファイルを開き構成を選択し、すべてビルドを実行します。
![ソリューション](https://github.com/opensourcecobol/opensource-cobol/wiki/image/oscobol/build.jpg)

* ビルドが完了します。
![ビルド完了](https://github.com/opensourcecobol/opensource-cobol/wiki/image/oscobol/build2.jpg)

* win32\BINディレクトリにオブジェクトができあがります。
![オブジェクト](https://github.com/opensourcecobol/opensource-cobol/wiki/image/oscobol/obj.jpg)

* 必要なファイルを設置していきます。

|パス|ファイル名|
|---|---|
|D:\osscobol\bin|`cobc.exe`<br>`cobcrun.exe`|
|D:\osscobol\include|`libcob.h`|
|D:\osscobol\include\libcob|`byteswap.h`<br>`call.h`<br>`coblocal.h`<br>`codegen.h`<br>`common.h`<br>`fileio.h`<br>`intrinsic.h`<br>`move.h`<br>`numeric.h`<br>`screenio.h`<br>`strings.h`<br>`termio.h`|
|D:\osscobol\lib|`vbisam.lib`<br>`vbisam.dll`<br>`libcob.lib`<br>`libcob.dll`|
|D:\osscobol\share\config|`boundary-limit.conf`<br>`bs2000.conf`<br>`ChangeLog`<br>`cobol85.conf`<br>`cobol2002.conf`<br>`default.conf`<br>`default-en.conf`<br>`default-jp.conf`<br>`ibm.conf`<br>`jp-compat.conf`<br>`Makefile.am`<br>`Makefile.in`<br>`mf.conf`<br>`mvs.conf`|

* コマンドプロンプトを立ち上げてcobcコマンドが実行できればインストールは完了です。
![cobc](https://github.com/opensourcecobol/opensource-cobol/wiki/image/oscobol/cmd.jpg)






