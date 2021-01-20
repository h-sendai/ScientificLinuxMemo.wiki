# Scientific Linuxについてのメモ

Scientific Linuxのインストール、アップグレードなどで遭遇したトラブルと、解決方法についてのメモです。他に保存しておきたい事項などありましたら千代までお寄せください。よろしくおねがいいたします。

- [yum updateでlibgpodでエラー](#libgpod)
- [SL 7.3 → 7.4へyum updateでアップデートできない](#yum_update_73_74)
- [起動時にmore filesystems detected ... と出てディスクの自動マウントに失敗する](#more_filesystems_detected)
- [EPELリポジトリを有効にしているとOmniORBのアップデートが走る](#omniorb)
- [VirtualBoxにSL7/CentOS7をセットしたが起動に3分くらいかかる](#boot_too_long)
- [Intel NICを使っているがラインレートで読み取りができない](#intel_nic_line_rate)

## <a name="libgpod">Q. yum updateでlibgpod関連でエラーになる

A. libgpodパッケージが入っていて、EPELリポジトリを有効にしている場合、EPELパッケージのほうが新しくてyumコマンドでアップデートできないことがあります。一度yum downgradeコマンドでバージョンを下げてから、yum updateするとよいようです：

    yum downgrade libgpod
    yum clean
    yum update

CentOS 7でも同様な現象がおきています：
参考URL: <https://wiki.centos.org/Manuals/ReleaseNotes/CentOS7#head-281c090cc4fbc6bb5c7d4cd82a266fce807eee7c> Known Issueの最初の項目

## <a name="yum_update_73_74">Q. SL 7.3 → 7.4へyum updateでアップデートできない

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

## <a name="more_filesystems_detected">Q. 起動時にmore filesystems detected ... と出てディスクの自動マウントに失敗する

OS起動時には通常は/etc/fstabに書かれているディスクを自動でマウントしますが、OSアップグレード後に

    mount: /dev/sdb1: more filesystems detected. This should not happen,
    use -t <type> to explicitly specify the filesystem type or
    use wipefs(8) to clean up the device.

というメッセージが出て自動マウントに失敗することがあります。

この問題に対処するまえに、すでにこのディスクにデータが保存されているなら
まずデータを救出しておきます。
fstabを修正し、自動マウントしないようにして、手動でmountコマンドを使う
などしてマウントし当該ディスクのデータをどこかにコピーしておきます。
またSELinuxのラベルを付けているならls -lZなどでラベル値を把握しておきます。

自動マウントできるようにするには、wipefsコマンドを使っていったんfilesystem signatureを消去します。
現状のディスク上にあるfilesystem signataureはwipefsコマンドで取得できます。

    wipefs /dev/sdb1

ふたつ以上のファイルシステムが見つかっているはずなので次のように表示されます:

    offset               type
    ----------------------------------------------------------------
    0x1d1c0fbfc00        zfs_member   [filesystem]
                         LABEL: storage
                         UUID:  10069572062843269480
    0x0                  xfs   [filesystem]
                         UUID:  71489dc7-328c-44ce-957b-42b283b7958e

これは以前FreeBSDでファイルシステムとしてzfsで使っていたディスクをLinuxで
転用しxfsでフォーマットして使っていた場合の例です。

filesystem signatureを消すにはwipefs -o offset_value /dev/sdb1などと
します。上のようにzfs_memberとでる場合はoffset値として表示されている
ところ以外にもたくさんzfs_member signatureが書かれていますので
wipefs -a /dev/sdb1とすると一気に全部消すことができます(が、xfsの
ものも消えますので、Linuxでmountできなくなります)。
消したあとmkfs.xfs /dev/sdb1などしてファイルシステムを作りなおし、
保存しておいたデータをリストア、必要ならSELinuxのラベルを付けなおします。

## <a name="omniorb">Q. EPELリポジトリを有効にしているとOmniORBのアップデートが走る

SL 7/CentOS 7でDAQ-Middlewareをセットすると依存物としてomniORB 4.1.7が
インストールされます。
EPELリポジトリにあるomniORBのバージョンは4.2.0です。
このためEPELリポジトリを有効にしているとomniORB 4.2.0へアップデートしようとして
エラーで終了することがあります。
DAQ-Middleware側でomniORB 4.2.xを利用するパッケージはまだ行っておりません。
エラーになった場合は/etc/yum.confでomniORBパッケージをアップデートの対象
にしないように対処してください。
具体的には/etc/yum.confに以下の行を追加します。

    exclude=omniORB*

## <a name="boot_too_long">Q. VirtualBoxにSL7/CentOS7をセットしたが起動に3分くらいかかる

VirtualBox上でSL 7あるいはCentOS 7をインストールして起動すると、SL 7/CentOS 7の
起動に3分程度時間がかかることがあります(macOS上のVirtualBoxではおこりません
でしたがWindows 10上のVirtualBoxで発生しました)。journalctlでログを見ると

    systemd[1]: Received SIGRTMIN+20 from PID 330 (plymouthd).
    kernel: floppy0: no floppy controllers found
    kernel: work still pending
    systemd[1]: Received SIGRTMIN+20 from PID 330 (plymouthd).
    systemd-udevd[1428]: slow: '/bin/uname -p' [2413]
    systemd-udevd[1416]: worker [1428] /bus/platform/drivers/parport_pc is taking a long time
    systemd[1]: systemd-udev-settle.service: main process exited, code=exited, status=1/FAILURE
    systemd[1]: Failed to start udev Wait for Complete Device Initialization.

となっています。起動に3分程度かかるのは(存在しない)floppyの応答を
まっているからのようでfloppy driverをカーネルのinitramfsから削除すると
時間がかかることはなくなりました。floppy driverをinitramfsから削除
する方法は次のとおりです:

/etc/modprobe.d/floppy-blacklist.confに

    blacklist floppy

と書き、rootでdracut -fを実行する:

    root# dracut -f

## <a name="intel_nic_line_rate">Q. [Intel NICを使っているがラインレートで読み取りができない]

e1000eドライバを使うNICでSiTCP機器から1GbEで読み取りを行う場合を
取り上げます。
100MB/s程度では読めるがもう少し限界近くまで読みたい場合は秒間の割り込み回数を
調整すると限界まで読めることがあります。

e1000eドライバは割り込み回数制御について複数の動作モードを持ちます:

- 0: オフ
- 1: dynamic
- 3: dynamic conservative (default)
- 100 - 100000: 秒間割り込み制限数

先頭の数値は下記ethtool rxusecsで指定する値です。

割り込み回数は/proc/interruptsでわかります。読んだときの割り込み回数が
取得できますが、割り込み回数が順次カウントされるもので1秒間の割り込み
回数を知りたい場合は1秒置きにこのファイルを読んで引き算する必要が
あります。
これを見るとe1000eのdynamic conservativeは割り込みの最大値を4000回/秒
に制限しているようにみえます。

これを120マイクロ秒おきに変更するにはNICの名前をenp0s3だとして

```
root# ethtool -C enp0s3 rx-usecs 120
```
とします。現在値を取得するには次のコマンドを実行します:
```
root# ethtool -c enp0s3
```




