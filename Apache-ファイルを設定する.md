Aapche ファイルは Container 内の /etc/apache2/apache2.conf に存在する。

GUI で apache2.conf を編集するために (ApacheGUI)[http://www.apachegui.net/] がインストールされているため利用するとよい。

http://localhost:9999/ApacheGUI へアクセスすると ApacheGUI を利用できる。

# ApacheGUI の初回アクセス時にやること

- How was Apache installed? が表示されたら `Package` を選択する
- Operating System Suggestion (Optional) から `Debian, Ubuntu, Other Debian variants` を選択する (選択すると次が自動入力される)
    - Server Root: 
    - Primary Configuration File: 
    - Configuration Directory: 
    - Log Directory: 
    - Modules Directory: 
    - Binary File: 
- Username, Password は ApacheGUI に対するパスワードを設定する
- その他設定は(ApacheGUI設定方法)[http://www.apachegui.net/post/4/installation#linux_debian]を参照のこと

# ApacheGUI でアクセス

設定変更したらコンテナ(apache)を再起動する。

※ ApacheGUI から apache を再起動すると正常に起動できない

# TODO

- [ ] ApacheGUI から apache の再起動を可能にする
- [ ] ApacheGUI の初期設定を環境変数で行えるようにする
