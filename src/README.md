# 改造ソース (nvmpi4)

nvmpi4 で改造したソース一式です。ビルド時に、元のツリーの同名ファイルと
差し替えて使います。

| ファイル | 差し替え先 | 元のプロジェクト |
|---|---|---|
| libnvmpi/nvmpi.h | jetson-ffmpeg のルート (インストール時に include/ へ入る) | jocover/jetson-ffmpeg (libnvmpi) |
| libnvmpi/nvmpi_dec.cpp | jetson-ffmpeg のルート | jocover/jetson-ffmpeg (libnvmpi) |
| ffmpeg/nvmpi_dec.c | FFmpeg 4.4.1 の libavcodec/nvmpi_dec.c | LinusCDE/mad-jetson-ffmpeg |

## 変更内容

- libnvmpi/nvmpi.h、libnvmpi/nvmpi_dec.cpp: 参照渡しモードの追加です。
  VIC 変換先をピッチリニア dmabuf のプール (16枚) に変更し、
  nvmpi_decoder_set_ref_mode / nvmpi_decoder_get_frame_ref /
  nvmpi_frame_release の3つの API を追加しました
  (詳細は 01-ffmpeg.md の「コピー削減」)。
- ffmpeg/nvmpi_dec.c: 参照モードへの対応 (AVFrame がプールバッファを
  直接参照し、バッファの解放コールバックでプールスロットを返す) と、
  nvmpi3 で追加した flush 実装 (01-ffmpeg.md の「シーク修正」) の
  両方を含みます。

## ライセンス

- libnvmpi/ のファイルは jocover/jetson-ffmpeg 由来で MIT ライセンスです。
  同梱の libnvmpi/LICENSE がそのライセンス文です。
- ffmpeg/ のファイルは FFmpeg の一部で、LGPL 2.1 以降です
  (このキットのビルドでは --enable-gpl を使うため GPL 2 以降として
  扱います)。
