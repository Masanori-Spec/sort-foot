# SortFoot | 絵の位置を変えず、Y-sort基準だけを調整

[配布ZIPをダウンロード](./SortFoot-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 概要PDF（配布ZIP内: `examples/overview.pdf`） · 計算方法・検証（配布ZIP内: `METHODS.md`） · [MIT](LICENSE)

2Dゲームで歩行者を売店の後ろから手前へ移動させたい。売店の描画順基準を変えると、別の状態で看板との前後関係が壊れる場合があります。SortFootは複数の作者指定配置を通して同じY補正を各スプライトに割り当て、明示した前後順・固定補正を守りながら変更数を最少化します。Sprite2Dのoffsetを逆方向に変え、元の絵の矩形位置は維持します。矛盾時は不可約な条件集合を示します。

## 試す

- `examples/overview.pdf` と `examples/market-result/review.html` を開いてください。4配置の共通補正は売店+8、歩行者0（固定）、看板+4、樹0（固定）。2変更、移動量12pxです。売店だけ直すと看板のY基準が同値になるため看板も変更します。診断合成は数値モデルに従うものでGodotのGPUスクリーンショットではありません。
- conflict.jsonは同じ位置の売店/看板に矛盾する前後を要求（2条件の不可約集合）。locked.jsonは看板の必要補正を固定で拒否。成功PNG・native計画は出力しません。
- Godot 4.8で `examples/market-godot/project.godot` をインポートし実行。実8つのY-sort Node2Dグループ（旧版/選択版）、直接の同一z Sprite2D計16ノード、共有埋込ImageTexture4個。実座標、offset/矩形、画像バイト、グローバルY差をAPIで検証しました。ヘッドレスのためGPU描画順は未検証です。

Python 3.10以降、Pillow（9.1以降想定、13確認）を使用。必要なら通常のPython環境でrequirements.txt。実行自体はオフライン。

    python3 sort_foot.py examples/market.json my-result

Windowsは必要に応じて `py -3`。既存親フォルダ内の未作成出力先。正常入力はreport.json、review.html、prior-NN.png。成功時のみchosen-NN.png、native.json、元スプライトのコピー。終了0=成功、2=矛盾、1=入力/I/Oエラー。元・既存出力先は上書きせず、I/Oエラーでは新規出力先に途中ファイルが残り得ます。

成功結果から別のGodot確認シーンを新規作成: 新規フォルダにproject.godot.templateをproject.godotとしてコピーし、絶対パスで実行。

    godot --headless --path /absolute/new-project --script /absolute/SortFoot/godot_build.gd --audio-driver Dummy --rendering-method gl_compatibility -- /absolute/my-result

既存main.tscnを拒否。元画像埋込の固定カードを作り、既存プロジェクトには変更しません。大きな入力はエディター上で縮尺変更して確認してください。

## 入力

schema=1 JSON（512 KiB以下）、canvasは各辺整数32〜128px。objectsは2〜10個、重複なし名前、spriteはマニフェストディレクトリ内の相対パス（シンボリックリンク解決後も範囲内）、RGBA8単一PNG各辺1〜48px、2 MiB以下、非透明画素が必要。pivotは画像境界交点の整数[x,y]（端も可）。biasesは重複なし−16〜16整数1〜8個、priorは候補内、locked真偽。未固定候補の直積500,000以下。

snapshotsは1〜12。各name重複なし、positions=[オブジェクト番号,x,y]（ゼロ起算、未補正の元ピボット座標整数0〜128、存在する2個以上を一度ずつ）。元の絵矩形全体がcanvas内。relations=[奥オブジェクト番号,手前オブジェクト番号,min_gap]（異なる存在対象、min_gap整数1〜16、正の間隔）。全配置の関係合計1〜48、同一行重複不可。

補正bに対してノード位置=(x,y+b)、centered=false、画像offset=(−pivot_x,−pivot_y−b)、絵左上=(x−pivot_x,y−pivot_y)不変。同一z-index、正スケール、グループ内に回転/別階層なし。手前(y+b)−奥(y+b)≥min_gap。全配置でオブジェクトの補正共通。旧補正変更数→変化絶対値和→入力順補正列辞書順最小。矛盾集合は任意1条件を除くとその集合は成立する不可約集合（最少要素数とは限らない）。未指定の同値Yはreportに示し、診断合成の同値時だけ番号順を採用（エンジン同値順の保証なし）。

## 限界

明示した兄弟Sprite2Dの順序モデルだけを検査します。重なりの有無や意図、人物全体の視認性、コリジョン、タイルY-sort、入れ子、異なるz、配置間の移動、カメラ回転、シェーダーやアニメーションは未検証。補正は**ノードの原点自体を移動**させるので、関連する子ノード、衝突、原点を使用するスクリプトは別途確認が必要です。固定するのは絵矩形のみ。合成例のCPU診断は不透明/透明画素で検証。Godot GPU描画、色管理、本番資産、他バージョン・需要は未検証です。
