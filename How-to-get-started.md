# 始め方
  ## 前準備
  * git を[インストール](https://git-scm.com/book/ja/v2/%E4%BD%BF%E3%81%84%E5%A7%8B%E3%82%81%E3%82%8B-Git%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
  * python を[インストール](https://www.python.org/downloads/)

  ※以下はwindowsユーザー向けの説明ですMac/Linuxユーザーの方は随時調べてください。


  ## クローン
  * powershellを起動
  * フォルダを作成する

    ex)
    ```
    mkdir C:\Users\User\Documents\GitHub
    ```
  * 作成したフォルダに移動する

    ex)
    ```
    cd C:\Users\User\Documents\GitHub
    ```
  * 下記コマンドでローカル環境にクローン
    ```
    git clone https://github.com/6f-fiber-group/data-analysis.git
    ```
  * 新しくブランチを作成（必須ではないがやってほしい）
    ```
    git checkout -b dev
    ```
  * フォルダを移動する
    ```
    cd ./data-analysis
    ```
  * ライブラリインストール
    ```
    pip install -r requirements.txt
    ```