# Immich Server Google Maps Patch

## 日本語

このリポジトリは、Immich に対する小さな custom patch を含む `immich-server` image をビルドします。

現在含まれる主な修正:

- アセット詳細パネルの外部マップリンクを `OpenStreetMap` から `Google Maps` に変更
  表示は `place/{DMS}/@{lat},{lon},450m/data=...` 形式で、共有リンクに近い見え方を優先。DMSは0.1秒単位に丸めてから度、分、秒へ分け、秒が `60.0` にならないようにする
- 地図の背景をGoogleの地図(Maps JavaScript API)にする。Googleが使えない時は予備のstyle.json(Googleの画像)、それも無ければ管理画面の地図スタイル(MapTiler)
  地図を1枚作る前に同じoriginの `/prism-maps/google-load` を呼び、`{ ok, key }` を受け取る(自宅環境ではCaddyがImmichのログインを確かめてPrism Chatへ中継し、Prism Chatの地図と合わせて月9,900回で断る)。断られた時、この入口が無い時、キーの拒否(`gm_authFailure`)、読込みの失敗では、同じoriginの予備 `/prism-maps/style.json`(自宅環境ではGoogleの画像の地図、Map Tiles API。その上限の後はMapTilerへ転送)を読み、それも読めなければ管理画面の地図スタイル(MapTiler)にする。作った地図はページの中で使い回し、課金の回数を増やさない
- Intel `QSV` のレート制御を調整し、`Auto` と `maxBitrate` の組み合わせで bitrate mode に切り替わるように修正
- 画像設定のプレビュー解像度に `Original` を追加し、画像・動画プレビューを元解像度で生成できるように修正
- Web非対応画像の `fullsize` 生成で、`IMG_3593.HEIC` のような大文字拡張子も通常ジョブで拾えるように修正
- OCRは、まずクラウドOCR窓口(`IMMICH_CLOUD_OCR_URL`、`IMMICH_CLOUD_OCR_TOKEN`)へassetIdを送り、窓口がImmichと同じ形の結果を返したらそれを保存する(MLのOCRは呼ばない)。窓口の答えが `keep`(読む価値のある文字が無い、月の無料枠の上限など)なら保存済みのOCRを変えずにジョブを終え、`local` の時だけMLのOCRで縮小版を読む。失敗した、時間切れ(`IMMICH_CLOUD_OCR_TIMEOUT_MS`、既定180秒)、形の違う答えの時はMLへ退避せずジョブを失敗にする(OCRの済みの印 `ocrAt` が付かないので、窓口が後でOCRキューへ戻す)。環境変数が無ければ従来どおりMLで読む。窓口は自宅環境の `DockerData/cloud-ocr-gateway`(Google Document AI、Cloud Vision、AzureのF0の無料枠の中で読む)
- 内蔵プラグインの版が変わっても名前で既存行を更新し、IDと有効設定を維持する。v4.0.1 から公式実装を使い、版変更と同版再適用の回帰試験を維持する。
- 動画のサムネイル作成で、ffmpegが出力を閉じてから終了するまで20msを超えると、画像を受け取り済みでも「Output stream closed」で失敗しサムネイルが無くなる(fluent-ffmpegの決め打ちの待ち、サーバーの負荷が高い時に起きる)。ffmpegの終了まで待ち、出力を読み切ってから次へ進む(`immich-video-frame-exit-wait.patch`)
- アプリ(モバイル)へのOCRの同期(`AssetOcrV1`)に、自分へ共有しているパートナーの写真のOCRも含める。upstreamは自分の写真だけを送るため、パートナーの写真はWebでは枠が出てもアプリでは出ない。範囲はパートナーの資産とexifの同期と同じ(`inTimeline` を問わない)で、アプリの手元のDBの外部キーを満たす。共有アルバムだけで見える写真は、upstreamのアルバムの資産の同期が送る範囲を細かく絞っており、合わせないとアプリの同期が外部キー違反で止まるため含めない。パートナーになる前のOCRは送らないため、既存の端末はOCRの同期の記録(`session_sync_checkpoint` の `AssetOcrV1`)を消して送り直させる(`immich-ocr-partner-sync.patch`)
- スマホアプリが端末で編集した写真を再アップロードした時に自動で作る重ね(アプリが `POST /api/stacks` へ `[編集版, 前の版]` を送る)を、管理画面「ゴミ箱の設定」の「スマホで編集した写真の前の版」で「前の版をゴミ箱へ」に替えられる(既定=重ねる、全利用者に効く。ゴミ箱が無効なら重ねる)。置き換えるのは、2件、同じ持ち主、外部ライブラリでない、同じ種類、重ね無し、編集版がタイムライン、前の版がタイムライン又はアーカイブ、`fileCreatedAt` 一致、`originalFileName` の拡張子と末尾の `+数字` を除いた名前が大文字小文字を無視して一致、先頭(編集版)の `createdAt` が新しく24時間以内、の全てを満たす時だけ(手で重ねる操作は通常は名前か日時が違い標準の重ね)。前の版のアルバム、共有リンク、お気に入り、アーカイブ、タグ、sidecar(Immichで直した説明文、日時、場所、評価)を編集版へ写してから前の版をゴミ箱へ移し、409を返す(アプリは警告の記録だけで続ける)。ゴミ箱設定の間、ゴミ箱のassetを含む2件の重ね依頼は400で断る(iPhoneの「元に戻す」で元と同じ中身が重複としてゴミ箱の前の版のidで返った時、重ねるとゴミ箱の版が代表になり編集版が見えなくなるため)。「元に戻す」は通常、アプリが同期でゴミ箱の版の中身を知っているため再アップロード自体が起きない(`immich-stack-edited-upload.patch`)
- 縦横どちらかが16383pxを超える細長い画像(長いスクリーンショット等)で、WebPの縮小版とプレビューの書出しが「Processed image is too large for the WebP format」で失敗し、写真が灰色のまま、書出し済みの縮小版だけがDBに無いファイルとして残る問題を修正。WebPの時だけ、短辺基準の縮小の後に長辺を16383pxへ収める(JPEGは従来どおり)。upstreamは未修正(issue #9500、#22868)(`immich-webp-size-limit.patch`)
- Webからのアップロードで、送信前の重複確認のハッシュ計算(SHA-1)に進み具合(%、速さ、残り秒)を出し、読込みを速くする。upstreamは5MiBずつ順に読み、読み終えるまで次を読まないため、SMB共有など1回の読込みの待ちが長い所の数GBの動画は「ハッシュ計算中…」のまま数分止まって見え、読込みが送信の2.5〜6倍遅かった。32MiBずつ読み、次の塊の読込みを先に出して(2本)ハッシュ計算と重ねる。Windows PCのChromeでSMB共有の2GBは37〜40MB/s→約95MB/s(送信と同程度)、Linuxの遅い読込み元の模擬でChromium、Firefox、WebKitとも54〜56MB/s→92〜96MB/s。送信の速さと残り秒はハッシュ計算の時間を含めず送信の開始から数える。進み具合の文字は帯に重ねず上に置く(upstreamは白い文字が明るい灰色の上で読めない)。ハッシュは同時4件まで(1件で最大3塊=96MiBを持つため、送信の同時数を最大50にしてもメモリを約400MiBに抑える)。upstreamに同等の修正は無い(PR #21800は未マージで閉鎖)(`immich-web-upload-hash-progress.patch`)
- HDR動画(HLG、PQ、互換の基本層が無いDolby Vision profile 5)のSDR変換を直す。upstreamはHableで基準より8〜21%暗く、変換後の動画をfull range(`range=pc`)で書く。トーンマッピングに `BT.2390` を足し(管理画面、既定はupstreamのHable)、BT.2390では最も明るい色で圧縮(`tonemap_mode=max`)し上限輝度は動画の情報の値を使う(`peak` 固定をやめる)。変換後の動画はlimited(`range=tv`)、縮小画像はfull。Intel A380のVAAPIで6場面とも基準比-3〜+8%、輝度250以上の画素0%。Dolby Vision 8.4はRPUを当てた見え方(GPUの経路。CPUの `tonemapx` はjellyfin-ffmpeg 7.1でprofile 8のRPUを当てられず4〜15%暗い)。profile 5は色付きの未変換(紫/緑)だったのを変換する。NVENCのHLGは `tonemap_cuda` がほぼ黒にする(jellyfin-ffmpeg #775、8.xで修正)ためCPUの `tonemapx`。QSVのhw復号はHDRの付随情報(上限輝度、Dolby Vision)を落とし14〜20%暗くなるためHDRだけCPUで復号(`immich-video-hdr-1-sdr.patch`)
- HDR動画にHDR版(2本目、AV1 10bit、元のHLG/PQのまま、BT.2020、limited、Dolby VisionのRPUは捨て基本層)を作り、管理画面の合格表に載る端末にだけ渡す(既定=作らない、合格表は空=全員SDR)。管理>設定>動画変換>HDR版。ファイル=`encoded-video/<所有者>/xx/yy/<id>-hdr.mp4`、`asset_file.type`=`encoded_video_hdr`(列はvarchar、migration無し)。変換先がAV1、ソフトウェア/VAAPI/QSVの時だけ(NVENC、RKMPPは対象外)。変換済みの動画は動画変換の「未処理」でHDR版だけ作る(ジョブの`hdrOnly`)。再生(`/api/assets/:id/video/playback`)はWebの画面がHDR(`dynamic-range: high`)なら`hdr=1`を付け、サーバーがログイン時の記録(セッションの機器)又はUAから `web/<OS>/<ブラウザー>`、`app/<OS>/<機種>` を作り合格表(1行に1つ、`*`=任意)と照らす。アプリのセッションの機器の記録は、空の値とアプリ以外のUA(動画プレーヤー等)の要求で上書きしない(upstreamは1時間毎に要求のヘッダーで上書きし、アプリの機種名のヘッダーはログイン時だけ→実機が全て`app/<OS>/unknown`になっていた)。再生の始めに付いた名前をログへ記録。HDR版のある動画の再生は`Cache-Control: no-cache`、Last-Modified無し(ETagが同じ時だけ304、合格表の変更を端末の控えより先に効かせる)。HDR版の失敗はSDR版を残してジョブ成功、書きかけのHDR版は記録ごと消す。HDR版だけのジョブはSDR版を消さない。整合性チェックの「DBに無いファイル」の照合はHDR版も登録済みとして扱う(upstreamは`encoded-video`配下を`encoded_video`の行とだけ照らす)(`immich-video-hdr-2-hdr-version.patch`)
- WebUI の写真ビューアで元画像ロード後に低解像度レイヤーが残る問題は、v3 upstream 側の新しい `AdaptiveImage` 実装で解消済みのため、旧reraster patchは外しています
- 回転メタデータ付きの縦動画が `608x1080` のように潰れる問題は、v3.3.0 upstream の `isFrameVertical` 修正で解消済みのため、旧rotated portrait scaling patchは外しています

`v3.4.2` 公式ソース確認時点では、上記のうち外したpatch以外は upstream に取り込まれていないため、このカスタムビルドで維持します。

upstream への追従をしやすくするため、構成は最小差分にしています。

- 最新の upstream Immich release tag を取得
- 小さな patch を適用
- 公式 `server/Dockerfile` をそのまま build
- GHCR へ push

### 公開される image tag

workflow は次の tag を push します。

- `ghcr.io/vision0141/immich-server-googlemaps:vX.Y.Z-googlemaps`
- `ghcr.io/vision0141/immich-server-googlemaps:vX-googlemaps`

例:

- `ghcr.io/vision0141/immich-server-googlemaps:v4.0.0-googlemaps`
- `ghcr.io/vision0141/immich-server-googlemaps:v4-googlemaps`

Watchtower 用の推奨:

- 自動追従したい場合は `v4-googlemaps`
- 手動で更新管理したい場合は `vX.Y.Z-googlemaps`

### patch 内容

変更対象 upstream file:

- `web/src/lib/components/asset-viewer/DetailPanel.svelte`
- `web/src/lib/components/shared-components/map/Map.svelte`
- `web/src/lib/utils/google-basemap.ts`(新規)
- `web/src/routes/admin/system-settings/ImageSettings.svelte`
- `server/src/dtos/config.dto.ts`
- `server/src/services/media.service.ts`
- `server/src/repositories/asset-job.repository.ts`
- `server/src/utils/media.ts`
- `server/test/medium/specs/services/plugin.service.spec.ts` (`immich-plugin-upgrade.patch`)
- `server/src/services/ocr.service.ts`、`server/src/services/ocr.service.spec.ts`(`immich-cloud-ocr.patch`)
- `server/src/repositories/sync.repository.ts`、`server/src/queries/sync.repository.sql`、`server/test/medium/specs/sync/sync-asset-ocr.spec.ts`(`immich-ocr-partner-sync.patch`)
- `server/src/services/stack.service.ts`、`server/src/repositories/stack.repository.ts`、`server/src/dtos/config.dto.ts`、`web/src/routes/admin/system-settings/TrashSettings.svelte`、`packages/sdk/src/fetch-client.ts`、`open-api/immich-openapi-specs.json`、`i18n/en.json`、`i18n/ja.json`、spec(`immich-stack-edited-upload.patch`)
- `server/src/repositories/media.repository.ts`、`server/src/repositories/media.repository.spec.ts`(`immich-webp-size-limit.patch`、`immich-video-frame-exit-wait.patch`)
- `web/src/lib/workers/hash-file.ts`、`web/src/lib/workers/hash-file.spec.ts`、`web/src/lib/utils/file-uploader.ts`、`web/src/lib/stores/upload.ts`、`web/src/lib/stores/upload.spec.ts`、`web/src/routes/UploadAssetPreview.svelte`(`immich-web-upload-hash-progress.patch`)
- `server/src/utils/media.ts`、`server/src/services/media.service.ts`、`server/src/enum.ts`、spec、`web/src/routes/admin/system-settings/FFmpegSettings.svelte`、`packages/sdk/src/fetch-client.ts`、`open-api/immich-openapi-specs.json`、`i18n/en.json`、`i18n/ja.json`(`immich-video-hdr-1-sdr.patch`)
- `server/src/utils/media.ts`、`server/src/services/media.service.ts`、`server/src/services/asset-media.service.ts`、`server/src/controllers/asset-media.controller.ts`、`server/src/utils/request.ts`、`server/src/services/auth.service.ts`、`server/src/repositories/asset-job.repository.ts`、`server/src/repositories/asset.repository.ts`、`server/src/repositories/session.repository.ts`、`server/src/repositories/integrity.repository.ts`、`server/src/cores/storage.core.ts`、`server/src/dtos/config.dto.ts`、`server/src/services/asset.service.ts`、`server/src/utils/asset.util.ts`、`server/src/utils/file.ts`、`server/src/types.ts`、`server/src/enum.ts`、spec、`web/src/lib/utils.ts`、`web/src/routes/admin/system-settings/FFmpegSettings.svelte`、`web/test/common/payloads.ts`、`packages/sdk/src/fetch-client.ts`、`open-api/immich-openapi-specs.json`、`i18n/en.json`、`i18n/ja.json`(`immich-video-hdr-2-hdr-version.patch`)

変更内容:

- Googleの地図を使う間は、MapLibreを空のスタイルにして写真の印だけを描き、下に敷いたGoogleの地図(`hybrid`)を位置と拡大(MapLibre+1段)に合わせる。回転、傾き、地球儀は止め、Googleのロゴと著作の表示は隠さない(MapLibreの縮尺は上へずらし、下端のリンクは押された位置で代わりに押す)

- OpenStreetMap URL -> Google Maps shared-style URL (`place/{DMS}/@{lat},{lon},450m/data=!3m1!1e3!...`)
- リンク表示名 -> `Google Maps`
- プレビュー解像度の `Original` 選択肢を `0` として保存し、画像では resize 無効、動画では既存の `original` target resolution として扱う
- `fullsize` 未生成のWeb非対応画像を抽出するとき、`originalFileName` の拡張子判定をcase-insensitiveにする
- WebPの縮小版とプレビューは長辺16383px(WebPの上限)を超えないよう縮める
- QSV の `maxBitrate` 指定時は `Auto` で bitrate mode を使う
- `ICQ` / `CQP` を明示した場合は quality mode を固定する
- 旧写真ビューアreraster patchはv3では不要なため適用しない
- 旧rotated portrait scaling patchはv3.3.0以降のupstream修正で不要なため適用しない

### Intel QSV 補足

この image には `AV1 QSV` 向けのレート制御 patch が含まれます。

- `cqMode = auto` かつ `maxBitrate` なし: `ICQ`
- `cqMode = auto` かつ `maxBitrate` あり: `VBR`
- `cqMode = icq` / `cqp`: 指定 mode を優先

実機検証では、`AV1 QSV` の `QVBR` はこの環境では実用にならず、`Auto + maxBitrate` は `VBR` を使う方針にしています。

また、`QSV` の hardware decode は環境によって不安定な場合があります。rate control patch は encode side の挙動修正であり、hardware decode の安定化 patch ではありません。

### GitHub Actions

workflow の実行方法:

- `workflow_dispatch` による手動実行
- `schedule` による毎時実行

動作内容:

- 定期実行では GitHub API の `releases/latest` から最新のstable release tagを取得
- RC / prerelease は定期実行では拾わず、手動実行時に `immich_ref` へ `v3.0.0-rc.4` のようなtagを指定した場合だけビルド
- その version の image が GHCR に既にあれば build を skip
- 新しい upstream version が出ていれば exact tag と rolling tag を build/push

### Compose 設定例

Immich の compose では `immich-server` の image だけ差し替えます。

```yaml
services:
  immich-server:
    image: ghcr.io/vision0141/immich-server-googlemaps:v4-googlemaps
```

`immich-machine-learning` や database 関連の container はそのままで構いません。

### 補足

- 最初の GHCR push 後、package visibility が private で作られる場合があります。
- Watchtower から認証なしで pull したい場合は、初回 push 後に GHCR package を public に変更してください。

## English

This repository builds a custom `immich-server` image with a small set of patches for Immich.

Current patches include:

- changing the asset detail panel's external map link from OpenStreetMap to Google Maps
  using a shared-style `place/{DMS}/@{lat},{lon},450m/data=!3m1!1e3!...` URL for a more stable map view
- using Google Maps (Maps JavaScript API) as the map basemap when same-origin `POST /prism-maps/google-load` returns `{ ok: true, key }`; otherwise (limit reached, endpoint missing, `gm_authFailure`, load error) the configured MapLibre style (MapTiler) is used. Created Google maps are reused within the page to keep billable map loads low
- adjusting Intel `QSV` rate-control behavior so `Auto + maxBitrate` switches to bitrate mode
- adding an `Original` preview-resolution option for image settings so image and video previews can be generated at source resolution
- making fullsize thumbnail jobs pick up web-unsupported images with uppercase filename extensions such as `IMG_3593.HEIC`
- including OCR of assets shared by partners in the mobile OCR sync (`AssetOcrV1`), using the same scope as partner asset and exif sync; album-only assets are not included
- updating bundled plugins by name to preserve IDs and enabled state across version changes (upstream since v4.0.1, local regression test only)
- adding an admin setting (Trash settings, `trash.editedUploadPrevious`: `stack` (default) / `trash`) that replaces the automatic stack the mobile app creates after re-uploading a photo edited on the phone: the previous version's albums, shared links, favorite, archive, tags and sidecar are copied to the edited version, the previous version is moved to trash and the stack request returns 409. Only a strict edited-upload pair (2 assets, same owner, same `fileCreatedAt`, same file name ignoring extension, case and a `+N` suffix, first asset uploaded later and within 24 hours, not stacked) is replaced; anything else is stacked as usual, except that 2-asset requests containing a trashed asset are rejected with 400 while the setting is `trash` (`immich-stack-edited-upload.patch`)
- fitting WebP thumbnails and previews within the WebP limit of 16383 px on the long side, so very tall or wide images (long screenshots) no longer fail with `Processed image is too large for the WebP format`; JPEG output is unchanged (`immich-webp-size-limit.patch`)
- waiting for ffmpeg to exit when extracting the video frame for thumbnails. fluent-ffmpeg fails the command with "Output stream closed" if ffmpeg takes more than 20 ms to exit after closing its output, which leaves videos without thumbnails on a busy server (`immich-video-frame-exit-wait.patch`)
- showing progress (percent, speed, remaining seconds) while the web uploader computes the SHA-1 for the duplicate check, and reading the file faster: 32 MiB chunks with the next read issued ahead (2 in flight) so reading overlaps hashing. Upstream reads 5 MiB at a time strictly in sequence, so multi-GB videos on an SMB share sat at "Hashing…" for minutes and hashed 2.5-6x slower than they uploaded. Measured: Chrome on Windows reading a 2 GB file from an SMB share 37-40 MB/s -> about 95 MB/s (about the upload speed); Chromium, Firefox and WebKit on a simulated slow source 54-56 MB/s -> 92-96 MB/s. Upload speed and ETA now count from the start of the upload instead of including the hashing time; the progress text sits above the bar instead of on it (upstream white text was unreadable on the light grey track); at most 4 files are hashed at once so the read-ahead buffers (up to 3 x 32 MiB per file) stay around 400 MiB even with upload concurrency 50 (`immich-web-upload-hash-progress.patch`)
- fixing the SDR conversion of HDR videos (HLG, PQ and Dolby Vision profile 5 without a compatible base layer). Upstream Hable came out 8-21% darker than the reference and the encoded videos were written as full range (`range=pc`). Adds a `BT.2390` tone-mapping option (admin settings; the default stays upstream Hable); with BT.2390 the brightest channel drives the curve (`tonemap_mode=max`) and the peak comes from the video's metadata instead of a fixed `peak`. Encoded videos are limited range (`range=tv`), thumbnails stay full range. Measured on Intel A380 VAAPI: -3 to +8% against the reference on 6 scenes, 0% of pixels at luma 250 or above. Dolby Vision 8.4 uses the RPU on the GPU paths (CPU `tonemapx` in jellyfin-ffmpeg 7.1 cannot apply a profile 8 RPU and is 4-15% darker). Profile 5, previously left purple/green, is now tone-mapped. NVENC HLG uses CPU `tonemapx` because `tonemap_cuda` crushes HLG to near black (jellyfin-ffmpeg #775, fixed in 8.x). QSV hardware decoding drops the HDR metadata (peak luminance, Dolby Vision) and came out 14-20% darker, so HDR videos are decoded in software on QSV (`immich-video-hdr-1-sdr.patch`)
- encoding an HDR version of HDR videos (second file, 10-bit AV1 keeping the original HLG/PQ, BT.2020, limited range, Dolby Vision RPU dropped, base layer only) and serving it only to clients on an admin allow list (default: not encoded, empty list = everyone gets SDR). Admin settings > Video Transcoding > HDR version. File `encoded-video/<owner>/xx/yy/<id>-hdr.mp4`, `asset_file.type` = `encoded_video_hdr` (varchar column, no migration). Only with AV1 as the target codec and software, VAAPI or QSV (not NVENC or RKMPP). Running Missing in Video Transcoding encodes only the HDR versions of already encoded videos (job `hdrOnly`). On playback (`/api/assets/:id/video/playback`) the web adds `hdr=1` when the screen is HDR (`dynamic-range: high`), and the server builds `web/<os>/<browser>` or `app/<os>/<model>` from the session's device (recorded at login) or the user agent and matches it against the list (one per line, `*` = anything). An app session's device record is not overwritten by empty values or by non-app user agents (media players) (upstream rewrites it hourly from request headers, and the app sends its model header only at login, so real devices all became `app/<os>/unknown`); the start of each playback is logged with that name. Playback of videos with an HDR version uses `Cache-Control: no-cache` without Last-Modified (304 only on a matching ETag) so list changes beat the client cache. A failed HDR version keeps the SDR version, removes the half written HDR file with its record, and the job succeeds; an HDR only job never deletes the SDR version (`immich-video-hdr-2-hdr-version.patch`)
- the former WebUI photo-viewer reraster workaround is no longer applied because the v3 upstream `AdaptiveImage` implementation already addresses the stale low-resolution layer behavior
- the former rotated portrait scaling patch is no longer applied because upstream v3.3.0 fixed it with `isFrameVertical`

As of the `v3.4.2` upstream source check, only the removed patches are covered upstream. The other items are still kept in this custom build.

It is designed to stay close to upstream:

- clone the latest upstream Immich release tag
- apply a tiny patch
- build the official `server/Dockerfile`
- push the image to GHCR

### Published images

The workflow publishes these tags:

- `ghcr.io/vision0141/immich-server-googlemaps:vX.Y.Z-googlemaps`
- `ghcr.io/vision0141/immich-server-googlemaps:vX-googlemaps`

Examples:

- `ghcr.io/vision0141/immich-server-googlemaps:v4.0.0-googlemaps`
- `ghcr.io/vision0141/immich-server-googlemaps:v4-googlemaps`

Recommended for Watchtower:

- use `v4-googlemaps` for automatic major-version tracking
- pin to `vX.Y.Z-googlemaps` if you want manual upgrades

### What is patched

Upstream file:

- `web/src/lib/components/asset-viewer/DetailPanel.svelte`
- `web/src/lib/components/shared-components/map/Map.svelte`
- `web/src/lib/utils/google-basemap.ts` (new)
- `web/src/routes/admin/system-settings/ImageSettings.svelte`
- `server/src/dtos/config.dto.ts`
- `server/src/services/media.service.ts`
- `server/src/repositories/asset-job.repository.ts`
- `server/src/utils/media.ts`
- `server/src/repositories/sync.repository.ts`, `server/src/queries/sync.repository.sql`, `server/test/medium/specs/sync/sync-asset-ocr.spec.ts`
- `server/src/services/stack.service.ts`, `server/src/repositories/stack.repository.ts`, `web/src/routes/admin/system-settings/TrashSettings.svelte`, `packages/sdk/src/fetch-client.ts`, `open-api/immich-openapi-specs.json`, `i18n/en.json`, `i18n/ja.json`
- `server/test/medium/specs/services/plugin.service.spec.ts` (`immich-plugin-upgrade.patch`)
- `web/src/lib/workers/hash-file.ts`, `web/src/lib/workers/hash-file.spec.ts`, `web/src/lib/utils/file-uploader.ts`, `web/src/lib/stores/upload.ts`, `web/src/lib/stores/upload.spec.ts`, `web/src/routes/UploadAssetPreview.svelte` (`immich-web-upload-hash-progress.patch`)
- `server/src/utils/media.ts`, `server/src/services/media.service.ts`, `server/src/enum.ts`, spec, `web/src/routes/admin/system-settings/FFmpegSettings.svelte`, `packages/sdk/src/fetch-client.ts`, `open-api/immich-openapi-specs.json`, `i18n/en.json`, `i18n/ja.json` (`immich-video-hdr-1-sdr.patch`)
- `server/src/utils/media.ts`, `server/src/services/media.service.ts`, `server/src/services/asset-media.service.ts`, `server/src/controllers/asset-media.controller.ts`, `server/src/utils/request.ts`, `server/src/services/auth.service.ts`, `server/src/repositories/asset-job.repository.ts`, `server/src/repositories/asset.repository.ts`, `server/src/repositories/session.repository.ts`, `server/src/cores/storage.core.ts`, `server/src/dtos/config.dto.ts`, `server/src/services/asset.service.ts`, `server/src/utils/asset.util.ts`, `server/src/utils/file.ts`, `server/src/types.ts`, `server/src/enum.ts`, spec, `web/src/lib/utils.ts`, `web/src/routes/admin/system-settings/FFmpegSettings.svelte`, `web/test/common/payloads.ts`, `packages/sdk/src/fetch-client.ts`, `open-api/immich-openapi-specs.json`, `i18n/en.json`, `i18n/ja.json` (`immich-video-hdr-2-hdr-version.patch`)

Change:

- while Google Maps is active, MapLibre uses an empty style and only draws the photo markers; the Google map (`hybrid`) underneath follows MapLibre's center and zoom (+1). Rotation, pitch and globe are disabled, and the Google logo and attribution stay visible

- OpenStreetMap URL -> Google Maps shared-style URL (`place/{DMS}/@{lat},{lon},450m/data=!3m1!1e3!...`)
- link label -> `Google Maps`
- store the `Original` preview-resolution selection as `0`, disable image resizing for it, and pass video preview generation through the existing `original` target resolution
- make the missing-`fullsize` web-unsupported image filter case-insensitive for `originalFileName` extension matching
- use bitrate mode for QSV when `maxBitrate` is set and `cqMode` is `auto`
- keep explicit `ICQ` / `CQP` selections in quality mode
- the old photo-viewer reraster patch is not applied on v3 because it is no longer needed
- the old rotated portrait scaling patch is not applied on v3.3.0 or later because upstream fixed it

### Intel QSV Notes

This image also includes a rate-control patch for `AV1 QSV`.

- `cqMode = auto` with no `maxBitrate`: `ICQ`
- `cqMode = auto` with `maxBitrate`: `VBR`
- `cqMode = icq` / `cqp`: keep the selected quality mode

In local testing, `AV1 QSV` `QVBR` was not usable on this stack, so `Auto + maxBitrate` intentionally uses `VBR`.

Hardware decode for `QSV` may still be unstable depending on the environment. This patch improves encode-side rate control behavior; it does not claim to fix hardware decode stability.

### GitHub Actions

The workflow runs:

- manually via `workflow_dispatch`
- hourly via `schedule`

Behavior:

- scheduled runs resolve the latest stable upstream release tag via GitHub's `releases/latest`
- RC / prerelease tags are not picked up automatically; build them only by passing a tag such as `v3.0.0-rc.4` to `immich_ref` in `workflow_dispatch`
- skip the build if that exact version tag already exists in GHCR
- build and push exact + rolling tags when a new upstream version appears

### Compose example

Replace only the server image in your Immich compose file:

```yaml
services:
  immich-server:
    image: ghcr.io/vision0141/immich-server-googlemaps:v4-googlemaps
```

Leave `immich-machine-learning` and the database containers unchanged.

### Notes

- The first GHCR package push may create the package as private depending on GitHub package settings.
- If you want Watchtower to pull without registry credentials, set the GHCR package visibility to public after the first push.

### v3.2.0 互換性

v3.2.0 で設定 DTO が `config.dto.ts` の `AdminConfig` schema に統合されたため、Original preview の入力検証パッチを移植しました。preview のみ 0 を許可し、thumbnail の正数制約は維持します。設定 schema の回帰テストもパッチに含めています。

### v4.0.0 互換性

地図とアップロードはv4のクエリ管理に合わせる。プレビューのOriginalは画像と動画の両方で縮小指定を省く。動画の最初のフレームは公式の16ビット処理に任せ、WebPの長辺制限はネイティブ側で保存直前に適用する。QSVとVAAPIのソフトウェア復号はSDR出力にNV12、HDR保持にP010を使う。
