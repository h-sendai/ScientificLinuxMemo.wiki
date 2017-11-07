Welcome to the ScientificLinuxMemo wiki!

# Scientific Linuxについてのメモ

## Q. yum updateでlibgpod関連でエラーになる

A. libgpodパッケージが入っていて、EPELリポジトリを有効にしている場合、EPELパッケージのほうが新しくてyumコマンドでアップデートできないことがあります。一度yum downgradeコマンドでバージョンを下げてから、yum updateするとよいようです：

    yum downgrade libgpod
    yum clean
    yum update

CentOS 7でも同様な現象がおきています：
参考URL: <https://wiki.centos.org/Manuals/ReleaseNotes/CentOS7#head-281c090cc4fbc6bb5c7d4cd82a266fce807eee7c> Known Issueの最初の項目

## Q. SL 7.3 → 7.4へyum updateでアップデートできない

A. 

