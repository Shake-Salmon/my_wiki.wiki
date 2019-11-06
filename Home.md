2019/11/7
----

# OpenCVのインストール方法について
raspbianやwslやubuntuにOpenCVをインストールすることがちょくちょくあったので忘れないようにメモとして残しておくことにした。  
今回はrspbian boostでインストールしているが、他でも概ねやり方は変わらない...と信じている。
## 環境など
* ラズパイ
   * Raspberry Pi3 model B+
* raspbian(`cat /etc/debian_version`で確認)
   * 10.1
* 本体SDカード
   * 32GB
## 前提
* gitコマンドを確認する。入っていなかったら下記のようにして入れる。
    
    ```
    $ sudo apt install git
    ```
* cmakeコマンドを確認する。入っていなかったら下記のようにして入れる。
    ```
    $ sudo apt install cmake
    ```
## 手順
1. 適当なディレクトリを作成しその中に入る。
    ```
    $ mkdir git
    $ cd git
    ```
1. opencvのソースをcloneする。
    ```
    $ git clone https://github.com/Itseez/opencv.git
    $ git clone https://github.com/Itseez/opencv_contrib.git
    ```
1. cloneしてきたもののうち、`opencv` ディレクトリの中に入り、 `build` ディレクトリを作成し、そのディレクトリの中に入る。(buildって名前以外でもビルドできるかは知らない)
    ```
    $ cd opencv
    $ mkdir build
    $ cd build
    ```
1. 下記コマンドを実行する。(Cmakeを実行してMakefileを作成している)
    ```
    $ cmake -DOPENCV_EXTRA_MODULES_PATH=../../opencv_contrib/modules -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local ..
    ```
1. mekeする。`-j4`というのはmakeのオプションで、[処理を高速化](https://www.na3.jp/entry/20070927/p1)できるらしい。  
OpenCVのインストール方法を紹介しているページのなかに、たまに`-j8`とかやっている場合があるが、少なくともラズパイ3.0b+でやる場合は下記の通りmakeするのが無難だと思われる。(-j8でやった結果処理の限界を超えたのかラズパイが固まってしまったので...)  
makeには1,2時間ほどかかるので何か別のことをしていると良い。
    
    ```
    $ make -j4
    ```
## 正常にインストールされているか確認
makeがエラーなく通ればまず成功したと思って良いが、念の為確認する。
1. ターミナルでPythonを立ち上げる。(対話モード)
    ```
    $ Pyrhon3
    ```
1. 対話モードになったら下記を打ち込む。正しくビルドされていればエラーなく通る。
    ```
    >>> import cv2
    ```
1. 上の作業ができた上で下記を打ち込む。OpenCVのバージョンが見られるはず。
    ```
    >>> cv2.__version__
    ```
## 参考にしたページなど
* Installation in Linux(OpenCVのインストール方法が載っているページ)
    * https://docs.opencv.org/3.1.0/d7/d9f/tutorial_linux_install.html
* コンパイル(make)の高速化
    * https://www.na3.jp/entry/20070927/p1
* pythonでopencvのバージョンを確認する方法
    * https://qiita.com/PeaceAndHiLight/items/8372c5719ca73aa11d46