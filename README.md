# kodi19-nvmpi-jetson

Jetson Nano の GPU アクセラレーション付き Kodi 19.5 (NVDEC) です。
映像デコードを Jetson の NVDEC ハードウェアで行います。

Ubuntu 標準の Kodi 17.6 はシステム FFmpeg 3.4 にリンクしており、Jetson の
ハードウェアデコーダ (nvmpi) を使えません。このキットは、nvmpi 対応の
FFmpeg 4.4.1 と Kodi 19.5 をソースからビルドし、インストール可能な
.deb パッケージにする手順と、その完成品を公開するものです。

## 対象環境

- Jetson Nano (4GB / 2GB Developer Kit)
- L4T 32.x / Ubuntu 18.04 arm64 (JetPack 4.6 系)
- 他の環境向けではありません。Jetson Nano 以外では、ディストリビューション
  標準の新しい Kodi を使ってください。

## 成果物

- ビルド済み .deb パッケージ (GitHub Releases に添付)
  - Kodi 19.5 + FFmpeg 4.4.1 (nvmpi) を /opt/kodi19 に単一パッケージで収録
  - スタートメニューに登録されます
- ビルド手順一式 (このリポジトリの文書)

## 検証状態

- ビルドと GPU デコード再生は実機 (Jetson Nano 4GB) で確認済みです。
  判定方法は 02-kodi.md の「確認方法」を参照してください。
- .deb は実機へのインストール、メニューからの起動、GPU デコード再生まで
  確認済みです。クリーン環境で初回構築手順を通しで再検証するのは
  これからです (検証中)。
- シーク: nvmpi2 ではシーク後に再生が長時間止まる問題がありました。
  nvmpi3 で nvmpi デコーダに flush を実装して修正し、実機でシーク後の
  再生再開を確認済みです (01-ffmpeg.md の「シーク修正」参照)。
- コピー削減: nvmpi4 でデコーダ側の CPU コピー2回を無くしました。
  実機の Kodi 再生で、CPU 時間が約半分 (60 秒窓で 37.1 秒 → 18.0 秒)、
  メモリが平均で約 236 MB 減ることを確認済みです
  (01-ffmpeg.md の「コピー削減」参照)。

## 構成

| ファイル | 内容 |
|---|---|
| 00-environment.md | ビルド環境の構築 (前提、依存パッケージ、cmake) |
| 01-ffmpeg.md | FFmpeg 4.4.1 + nvmpi のビルド |
| 02-kodi.md | Kodi 19.5 のビルドと GPU デコードの確認方法 |
| 03-package.md | .deb パッケージ化とインストール |
| src/ | nvmpi4 で改造したソース一式 (libnvmpi と ffmpeg の nvmpi_dec.c) |

## ソースとライセンス

このキット自体はビルド手順の記録です。ビルドするソフトウェアの
ライセンスはそれぞれのものを継承します。

- Kodi 19.5 (Matrix): GPL-2.0 — https://github.com/xbmc/xbmc (タグ 19.5-Matrix)
- FFmpeg 4.4.1 + Jetson nvmpi パッチ: GPL (--enable-gpl でビルド)
  - フォーク: https://github.com/LinusCDE/mad-jetson-ffmpeg
  - 本家: https://ffmpeg.org/
- libnvmpi: https://github.com/jocover/jetson-ffmpeg

## 注意

これは個人環境のために行ったビルドの記録です。各アップストリームの
プロジェクトとは無関係ですので、このビルドに関する問い合わせを
Kodi / FFmpeg / 各フォークの作者へ送らないでください。
