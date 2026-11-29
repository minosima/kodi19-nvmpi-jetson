# 03. .deb パッケージ化とインストール

## 方針

- 単一パッケージです。公式 (Debian / Raspberry Pi OS) の Kodi は
  kodi-bin / kodi-data などに分割されていますが、それは複数アーキテクチャへ
  配るための構成です。本パッケージは Jetson Nano 専用と割り切り、
  FFmpeg と Kodi を1つにまとめています。
- 接頭辞は /opt/kodi19 に統一し、FFmpeg と Kodi の両方をそこへ入れます。
  Kodi 本体は接頭辞を埋め込んでビルドされるため、後からの移動はできません。
  接頭辞を変える場合は 01 / 02 の configure からやり直します。

## パッケージの中身

- /opt/kodi19 以下: FFmpeg と Kodi のインストール一式、libnvmpi.so* を含む
- /etc/ld.so.conf.d/kodi19-nvmpi.conf: /opt/kodi19/lib の登録
  - kodi-x11 には RPATH が無いため、この登録と postinst での ldconfig が
    LD_LIBRARY_PATH なしの起動に必要です
- /usr/share/applications/ の .desktop エントリ: スタートメニュー登録用
  (Exec は /opt/kodi19/bin/kodi)
- アイコンは /usr/share/icons/hicolor/ の各サイズに kodi19-nvmpi.png の名前で
  置きます。kodi.png の名前だと、システム側の kodi-data パッケージが所有する
  ファイルと競合してインストールできないためです (.desktop の Icon も
  kodi19-nvmpi を指します)
- DEBIAN/control: Depends は dpkg-shlibdeps で算出します

## 組み立て手順

1. 01 / 02 を接頭辞 /opt/kodi19 でビルドし直します (FFmpeg の configure と
   Kodi の cmake の接頭辞を差し替えるだけです)。
2. 両方とも make install DESTDIR=<ステージング先> で集めます。
3. libnvmpi.so* をステージング先の opt/kodi19/lib にコピーします。
4. DEBIAN/control、postinst (ldconfig)、ld.so.conf.d の設定ファイル、
   .desktop エントリを置きます。
5. dpkg-shlibdeps で Depends を算出して control に反映します。
6. dpkg-deb --build で .deb を作り、dpkg-deb --info / --contents で
   内容を確認します。

## インストール

```
sudo apt install ./<パッケージファイル>.deb
```

- システム標準の Kodi やホーム内ビルドとは別物として共存します
  (設定ディレクトリ ~/.kodi は共有されるので、初回起動時に
  プロファイル DB の移行が走る点は注意してください)。
- アンインストールは sudo apt remove で行い、/opt/kodi19 と
  ld.so.conf.d の登録が残らないことを確認してください。

## 状態

- .deb (kodi19-nvmpi 19.5+nvmpi3) は作成済みで、実機へのインストール、
  スタートメニューからの起動、GPU デコードでの再生、シーク後の再生再開
  まで確認済みです。nvmpi3 は nvmpi2 に対して、nvmpi デコーダへの
  flush 実装 (01-ffmpeg.md の「シーク修正」) のみを追加したものです。
- 更新インストールの際は、起動中の Kodi を先に終了してください。
  起動したまま入れ替えると、プロセスが掴んでいる旧ライブラリと
  ディスク上の新ライブラリが混在した状態になります。
