# 01. FFmpeg 4.4.1 + nvmpi のビルド

Kodi 専用の FFmpeg をビルドします。ポイントは「nvmpi デコーダだけが
選ばれる」状態を作ることです。

## libnvmpi の用意

nvmpi デコーダ / エンコーダは libnvmpi を介して NVDEC / NVENC を叩きます。

- jocover/jetson-ffmpeg をビルドし、libnvmpi を install ディレクトリ
  (lib / include / lib/pkgconfig) にインストールしておきます。
  以後の configure では PKG_CONFIG_PATH でその pkgconfig を指します。

## ソース

- LinusCDE/mad-jetson-ffmpeg (FFmpeg 4.4.1 に jetson-ffmpeg の nvmpi パッチを
  移植したフォーク) を clone します。RELEASE が 4.4.1 であることを確認してください。
  libavcodec 58.134.100 など、Kodi 19.5 の要求版数を全て満たします。

## configure

接頭辞は、開発用ならホーム内の任意の場所、.deb 化するなら /opt/kodi19 です
(03-package.md 参照)。以下は接頭辞を PREFIX と書きます。

```
PKG_CONFIG_PATH=<libnvmpi の install>/lib/pkgconfig ./configure \
  --prefix=PREFIX \
  --enable-shared --disable-static \
  --enable-gpl \
  --enable-nvmpi \
  --disable-nvv4l2dec \
  --disable-doc \
  --disable-decoder='h264,hevc,mpeg2video,mpegvideo,mpeg4,vp8,vp9,h264_v4l2m2m,hevc_v4l2m2m,mpeg4_v4l2m2m,vp8_v4l2m2m,vp9_v4l2m2m,mpeg2_v4l2m2m,mpeg1_v4l2m2m'
```

そのまま make、make install します。インストール後、libnvmpi.so* を
PREFIX/lib にコピーして同梱します。

## なぜネイティブデコーダを無効化するのか

ffmpeg のデコーダ登録順は「ネイティブ → v4l2m2m → nvmpi」で、
avcodec_find_decoder() は最初に見つかったものを返します。つまり nvmpi が
存在しても、Kodi の自動選択ではソフトウェアデコーダが選ばれてしまいます。

そこで Kodi 専用ビルドに限って、nvmpi がカバーするコーデックの
ネイティブデコーダと v4l2m2m ラッパーを無効化し、既定が nvmpi に
落ちるようにしています。この FFmpeg を他の用途と共用しないでください。

## 注意点 (実際に踏んだもの)

- --disable-nvv4l2dec は必須です。このフォークでは nvv4l2dec が自動検出で
  有効になり、libv4l2.h が無い環境ではビルドが落ちます。
- 無効化リストの mpeg2_v4l2m2m / mpeg1_v4l2m2m は、内部の extern 名が
  本体コーデックと別形で、漏れやすい箇所です。configure 後の有効デコーダ
  一覧で必ず確認してください。

## シーク修正 (nvmpi3 で追加したパッチ)

このフォークの nvmpi デコーダ (libavcodec/nvmpi_dec.c) には、シーク時に
呼ばれる flush が実装されていません。そのため Kodi でシークすると、
デコーダ内部に残っていたシーク前のフレームが「シーク前の時刻」のまま
出力され、Kodi 側の時計と合わずに再生が止まります。待ち時間はシーク幅に
比例して伸びます (実測では約 550 秒のシークで音声 sync error が約 568 秒)。

libnvmpi には flush / reset の API が無いため、flush ではデコーダを
いったん閉じて作り直すことで、内部に残ったパケット・フレーム・時刻を
捨てます。nvmpi_dec.c に以下を追加し、AVCodec の .flush に登録します。

```c
static void nvmpi_flush(AVCodecContext *avctx){

	nvmpiDecodeContext *nvmpi_context = avctx->priv_data;
	nvCodingType codectype = nvmpi_get_codingtype(avctx);

	if(nvmpi_context->ctx){
		nvmpi_decoder_close(nvmpi_context->ctx);
		nvmpi_context->ctx=NULL;
	}

	nvmpi_context->eos_reached=0;

	if(codectype != NV_VIDEO_CodingUnused){
		nvmpi_context->ctx=nvmpi_create_decoder(codectype,NV_PIX_YUV420);
		if(!nvmpi_context->ctx)
			av_log(avctx, AV_LOG_ERROR, "Failed to recreate decoder in flush.\n");
	}
}
```

確認方法: デコード中に avformat_seek_file + avcodec_flush_buffers を
行うと、修正前はシーク後の最初のフレームの pts がシーク前の続き
(例: 600 秒へシークして 1.0 秒) になりますが、修正後は最初のフレーム
からシーク先の時刻 (例: 596.3 秒) になります。H.264 / HEVC /
HEVC Main10 / 4K で確認済みです。

## 弱点テスト (ビルド直後に必ず確認)

1. `ffmpeg -decoders` で、h264 / hevc / mpeg2video / mpeg4 / vp8 / vp9 の
   デコーダが nvmpi のみになっていること。
2. 適当な動画を -c:v を指定せずにデコードし、その最中に
   /sys/bus/platform/devices/54480000.nvdec/power/runtime_status が
   active になること (停止後は suspended に戻ります)。

ここが通れば、デコードが NVDEC に載る前提が成立しています。
