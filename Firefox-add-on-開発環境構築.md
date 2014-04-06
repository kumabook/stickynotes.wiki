# Firefox addon sdk を使うようにしました。(2014/04/06) なので、以下は昔のメモです。

# Firefox add-on 開発環境構築

## 開発用プロファイルの作成
$(PATH_TO_FIREFOX)/firefox -ProfileManager
でプロファイルマネージャーが開くので開発用のプロファイルを作成できます。（またはmake createProfile）
プロファイル名、フォルダを選択して作成。
stickynotesでは、
* stickynotes_dev
* stickynotes_test
のふたつのプロファイルを作成

## 開発用オプションの設定
about:configを開くことで、設定を変更することができるので、
https://developer.mozilla.org/en/Setting_up_extension_development_environmentの
Development preferences の項の設定をする
## 複数firefoxを起動するために(for mac)
Firefox.app をリネームしてコピー FirefoxDev.appなど
Firefox.app/Contents/MacOS/application.iniのNameを書き換える. 

# stickynotesで行っているビルド
## ビルドツール
gnu make, cygwinに付属のものでOK

## document ツール  jsdoc toolkit----  
http://code.google.com/p/jsdoc-toolkit/downloads/list　からダウンロード

## unit testについて
### 実行
make test 
プロファイル stickynotes_test　で実行されます。
初回のみ、stickynotes, stickynotes test アドオンをインストールしてよいかのダイアログがでるので、OKをしてインストールする。
### QUnitを利用しています。
テスト結果の表示はdump()を使っていますので、Firefoxの設定でdump()が出力されるようにする。
