# WebpCanvasBerth | アニメWebPの再圧縮なしキャンバス調整

[配布ZIPをダウンロード](./WebpCanvasBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: README.en.md） · 無音アニメプレビュー（配布ZIP内: examples/review.html） · 静止フレーム比較（配布ZIP内: examples/native-comparison.png） · 検証記録（配布ZIP内: docs/VERIFICATION.md） · [MIT](LICENSE)

既存のアニメWebPを、ゲーム素材・スタンプ・Web表示用に余白整理したい。でもフレーム再エンコードで画質、透明境界、時間、廃棄/合成設定を変えたくない。WebpCanvasBerth はフレームの圧縮データに触れず、VP8X キャンバス寸法と ANMF フレーム座標だけを変更するローカル CLI です。

## 使い方

Python 3.10以上、Pillow（実測13.0.0・libwebp 1.6.0）。`--imagemagick` を利用する場合は公式 ImageMagick 7 の `magick` がPATHに必要。各依存は別途公式配布元から導入してください。実行中は通信・アカウント・有料APIを使用しません。

```sh
# 全フレームの矩形包絡へ自動トリム
python webpcanvas.py examples/envelope/source.webp my-trim
# 旧座標系 x=-4, y=-6 から 72x64 の窓にする（透過余白を追加）
python webpcanvas.py examples/expand/source.webp my-pad --window -4 -6 72 64
# Pillowに加えImageMagickの実画素も照合
python webpcanvas.py examples/lossy-alpha-mixed/source.webp my-strict --imagemagick
# 奇数原点は切り上げ・切り下げせず、HOLD
python webpcanvas.py examples/odd-origin/source.webp my-hold --window 7 6 40 40
```

- 自動では全フレームの**符号化矩形**を囲む最小の矩形を使用。見た目の透明領域（フレーム内の透明ピクセル）を解析して切るものではありません。
- `--window X Y W H` の X/Y は旧キャンバス座標系。負なら左/上を拡張、正ならトリム。幅/高さは正の整数。X/Y はともに偶数に限定します（WebPの座標フィールドは2px単位）。
- PASS: `windowed.webp` と `receipt.json` を新規フォルダへ出力。等値な変更なしの場合も元と完全一致したファイルを返します。HOLD（終了2）: receiptのみ。元ファイルは上書きしません。
- デフォルトで実Pillow/libwebpの全フレームを復号し、元の対応窓をRGBAで切り抜いた画素と結果を全バイト比較。元の背景・loop・ICC、および実ms duration/timestampも比較します。`--imagemagick` はさらに実ImageMagick coalesce のRGBAとネイティブdelayを比較し、一致しなければ出力しません。
- 透明余白の拡張は ANIM BGRA=(0,0,0,0) かつ VP8X alphaフラグありの入力のみ。暗黙の背景色や奇数座標を推測しません。
- 圧縮データを触らないため **WebPファイルのバイト数は同じ**。小さいキャンバスを作るツールであって、ファイルサイズや速度の改善を保証するものではありません。

## 技術と既存機能との差

WebP仕様では ANMF の offset は格納値の2倍、幅/高さは格納値+1です。旧X/Yの偶数原点を新キャンバス左上に置き、全フレーム座標から原点を引きます。全フレーム矩形が新窓内に含まれるときのみ変更可能。各フレームの描画/ブレンドはその矩形内の局所処理、廃棄も当該矩形内。初期背景を同じとする任意のピクセル局所合成について、全フレームで「先に窓を変えて描画」と「元の描画を窓で切り抜く」は帰納的に同値。拡張側の背景は明示の透明を要求し、実デコーダでも確認します。

変更可能範囲は VP8X の6寸法byteと各 ANMF の6座標byteだけ。各frameの圧縮 VP8/VP8L/ALPH チャンク（padding含む）、他のANMF header、ANIM、ICC、RIFFレイアウトを元通り保持し、変更範囲外の全バイトと再解析を照合します。タイミング・loop・dispose・blendを保持します。

Google/libwebp の webpmux には既存データでcanvas size・フレームを設定するnative APIがあります。奇数offsetを偶数に丸める動作も公式APIに記載。本作はcanvas/offset新設ではなく、既存アニメの座標変換を厳密な可否判定と元chunk完全保持・全画素の実復号照合まで一つのreceiptとして行うツールです。通常の画像crop/再エンコードや単なるcanvasサイズ設定との違いはフレーム内の圧縮データと時間を保ったまま、全フレームを同一の座標系に移す点。webpmuxとの速度比較はしていません。

## 対象外・検証範囲

- 単一画像、1フレームアニメ、EXIF/XMP・未知chunk、フレーム切断、奇数原点、透明性不明な拡張、壊れたRIFF/codec、上限超過はHOLD。ICCはヘッダの基本整合を確認し原byteを保持。WebP全般のセキュリティsanitizerではありません。
- 容量64MiB以下、2〜256frames、canvas最大16,777,216pixels、合計復号検証pixel仕事量50,000,000以下、合計duration 2^31−1ms以下。メモリ/時間制限で保留となる場合があります。
- 背景色の扱いは仕様上viewer差があり得ます。本作は各レンダラー内で元と結果を比較（レンダラー間の色完全同一とは主張しない）。Pillowは実ms、ImageMagickはネイティブdelay表示の同一性を比較。ブラウザーの最小表示時間や全rendererの挙動は保証しません。
- 合成のみ、音声無し。16件中11 PASS / 5 HOLD。38frames・Pillow/ImageMagick各51,011 RGBA画素完全一致。独立850アニメ、918,065候補窓、415,114分数合成画素、3,393圧縮frame照合、追加実Pillow180件83,984pixels一致。不正21入力保留、意図的に誤った座標を両renderer、誤時刻をPillowが検出。

```sh
python -B tests/oracle.py
python -B tests/native.py rebuilt-examples
```
