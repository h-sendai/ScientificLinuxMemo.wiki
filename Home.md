# Scientific Linuxについてのメモ

Scientific Linuxのインストール、アップグレードなどで遭遇したトラブルと、解決方法についてのメモです。他に保存しておきたい事項などありましたら千代までお寄せください。よろしくおねがいいたします。

## Q. yum updateでlibgpod関連でエラーになる

A. libgpodパッケージが入っていて、EPELリポジトリを有効にしている場合、EPELパッケージのほうが新しくてyumコマンドでアップデートできないことがあります。一度yum downgradeコマンドでバージョンを下げてから、yum updateするとよいようです：

    yum downgrade libgpod
    yum clean
    yum update

CentOS 7でも同様な現象がおきています：
参考URL: <https://wiki.centos.org/Manuals/ReleaseNotes/CentOS7#head-281c090cc4fbc6bb5c7d4cd82a266fce807eee7c> Known Issueの最初の項目

## Q. SL 7.3 → 7.4へyum updateでアップデートできない

A. /etc/yum/vars/slreleasever ファイルに 7.3 と書いてあるなら
7x に書き換えて yum clean all; yum update を実行する。
あるいは

    yum reinstall yum-conf-7x
    yum clean all
    yum update

のほうが手で編集することがなく、間違いが少なくなるかもしれません。

C. slreleasever ファイルにはデフォルトでは 7x と書いてあるのが正しいようですが
何かのタイミングで 7.3 など "数字のなな ドット 数字"に書き換えられる
ようです。slreleasever ファイルは yum-conf-sl7x パッケージが提供していて、
rpmファイルには 7x と書かれたslreleaseverファイルが入っています。

## Q. 起動時にmore filesystems detected ... と出てディスクの自動マウントに失敗する

OS起動時には通常は/etc/fstabに書かれているディスクを自動でマウントしますが、OSアップグレード後に

　　　　mount: /dev/sdb1: more filesystems detected. This should not happen,
  　　　　     use -t <type> to explicitly specify the filesystem type or
    　　　　   use wipefs(8) to clean up the device.

というメッセージが出て自動マウントに失敗することがあります。


