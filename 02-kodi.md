# 02. Kodi 19.5 のビルド

## ソース

- xbmc/xbmc のブランチ 19.5-Matrix を取得します。

## cmake

ビルドディレクトリ (kodi-build) で構成します。接頭辞は 01-ffmpeg.md と
同じ場所に揃えます (開発用はホーム内、.deb 化は /opt/kodi19)。

要点:

- CMAKE_BUILD_TYPE=Release、レンダリングは x11 + gl
- FFMPEG_PATH に 01 で作った FFmpeg の接頭辞を指定し、外部 FFmpeg として
  認識されること (構成ログに Found FFMPEG と版数が出ます)
- ENABLE_INTERNAL_FMT / SPDLOG / CROSSGUID / FLATBUFFERS / UDFREAD は ON
  (内部ビルドでまかなう依存)
- AIRTUNES (libshairplay が無いため)、VAAPI、VDPAU、CEC、TESTING は OFF
- ビルド時のライブラリ解決に、FFmpeg の lib ディレクトリを
  LD_LIBRARY_PATH と -Wl,-rpath-link で渡します

## ビルド

- make -j4 で数時間級です (実績: 約3時間半、エラーなし)。
- make install で接頭辞に配置されます。

## 起動

- 接頭辞がホーム内の場合は、LD_LIBRARY_PATH に FFmpeg の lib ディレクトリを
  加えて bin/kodi を起動します (kodi-x11 には RPATH が無いためです)。
- .deb 版は ld.so.conf.d で解決するので、そのまま起動できます (03-package.md)。

## 確認方法 (GPU デコードの判定)

再生中に次を確認します。

1. kodi.log (~/.kodi/temp/kodi.log) に
   `CDVDVideoCodecFFmpeg::Open() Using codec: hevc (nvmpi)`
   のような行があること (コーデック名は再生内容によります)。
   表記は「hevc (nvmpi)」の形で、「hevc_nvmpi」では記録されません。
2. 再生中に NVDEC の runtime_status
   (/sys/bus/platform/devices/54480000.nvdec/power/runtime_status) が
   active になること。
3. 参考値: HEVC 再生中の kodi-x11 の CPU は 1 コアの約25%でした。

なお、デスクトップのメニューから起動されるのは Ubuntu 標準の Kodi の
方です。ビルドした方を起動しているか、プロセスのパスで区別してください。
