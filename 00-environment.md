# 00. ビルド環境の構築

## 前提

- Jetson Nano、L4T 32.x / Ubuntu 18.04 arm64 (JetPack 4.6 系) が起動していること
- ビルドは数時間級の負荷がかかります。電源はバレルジャック + J48 ジャンパの
  5V/4A 供給を推奨します (micro USB 給電では負荷時に電源断の恐れがあります)。
- 空き容量は 20 GB 以上を見込んでください。

なぜソースビルドなのか:

- Ubuntu 18.04 の Kodi 17.6 は FFmpeg 3.4 にリンクし、nvmpi デコーダを持ちません。
  Kodi 17 のハードウェア支援は VDPAU / VAAPI のみで、Jetson の NVDEC には届きません。
- Kodi 19.5 は FFmpeg 4.3 以上 (libavcodec 58.91.100 以上) を要求します。
  既存の jetson-ffmpeg (FFmpeg 4.2) では版数が足りません。
- そのため FFmpeg 4.4.1 + nvmpi のフォークと、Kodi 19.5 を組み合わせます。
  Kodi 20 以降は Ubuntu 18.04 の Python 3.6 / gcc 7.5 ではビルドできないため、
  19.5 がこの環境での上限です。

## 依存パッケージ

Kodi 19.5 の docs/README.Ubuntu.md の手動インストールリストを基に、
Ubuntu 18.04 arm64 で入らないものを除いた一式をインストールします
(sudo が必要です)。

除外するものと理由:

- libshairplay-dev: 18.04 arm64 に無いため、Kodi の AirTunes / AirPlay は無効化します
- libcrossguid / libfmt / libspdlog / flatbuffers: Kodi の内部ビルドでまかないます
- libva / libvdpau / libcec / liblirc 系: 無効化するので不要です
- cmake: 標準の 3.10 では不足 (Kodi 19.5 は 3.12 以上) のため、次節の tarball を使います

## cmake の用意

Kitware の aarch64 バイナリをホームに置きます (sudo 不要)。

- cmake-3.22.6-linux-aarch64.tar.gz を https://cmake.org/download/ から取得し、
  ホームで展開して bin/cmake を使います。

## 作業場所

ホームの下に作業ディレクトリを作ります。以後の文書では次の名前で呼びます。

- ffmpeg44: FFmpeg 4.4.1 + nvmpi フォークのソース
- kodi: Kodi 19.5 のソース、kodi-build: そのビルドディレクトリ
- jetson-ffmpeg/install: libnvmpi のインストール先 (01-ffmpeg.md で説明)
