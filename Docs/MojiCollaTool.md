# MojiCollaTool 現行仕様書

対象は ca0bc25 とローカル変更を含む 1.3.0.2。C# / WPF、net6.0-windows。ソースと XAML の静的調査に基づく。動作試験は未実施。

ソリューションは MojiCollaTool/MojiCollaTool.sln。以下は MojiCollaTool/MojiCollaTool/ を基準に記す。既存の Document/ に個別設計メモあり。作業ツリーには版番号、メイン画面の高さ・仮タイトル、本文入力欄のフォント連動解除の変更がある。

## 1. 用途と操作

画像を1～2枚配置し、複数の文字ブロックを重ねて1枚の画像を作成する。再編集にはプロジェクト保存を使用する。

### F01 画像の読込と置換

MainWindow.xaml.cs が CanvasData と文字パネル群を管理する。画像選択は .jpg と .png。

|操作・入口|文字への影響|画像への影響|
|---|---|---|
|新規 InitButton_Click|文字があれば確認後に削除|作業領域を初期化し画像1を読込|
|入れ替え SwapImage|文字と座標を維持|画像2を解除。方向を左、余白を0、背景を白に戻して画像1を更新|
|並べる MultiImageButton_Click|維持|画像1があれば画像2を追加・置換。なければ入れ替えと同じ|
|プロジェクト読込 LoadProject|文字があれば確認後に置換|作業領域を初期化し保存内容を復元|

CanvasGrid_Drop は先頭ファイルを処理する。画像は入れ替え、.mctzip はプロジェクト読込に進む。終了確認の条件は文字が1件以上あること。保存後の変更有無とは独立している。

### F02 キャンバス

CanvasEditWindow.xaml.cs で画像2の方向、四辺の余白、背景色を変更する。リセットは余白だけを初期化する。CanvasData.UpdateCanvasSize で寸法を計算し、MainWindow.UpdateCanvas が画面に反映する。

- ImageData は元寸法 OriginalWidth/Height と配置寸法 ModifiedWidth/Height を保持。ModifySize は左右配置なら小さい方の高さ、上下配置なら小さい方の幅に揃える。もう一辺は縦横比を保って縮小し端数を切り捨てる。
- 左右は幅の合計 × 共通高さ。上下は共通幅 × 高さの合計。左右余白を幅に、上下余白を高さに加える。
- 例として 1000×1600 と 600×800 を左右に並べると 500×800 と 600×800。左20、右30、上10、下0 の余白で 1150×810 になる。
- ScalingTextBox は最小10%、刻み10ポイント。ホイールも同じ増減処理を使う。UpdateScale が表示倍率を両軸に適用する。

### F03 文字管理

MainWindow.GetNextMojiId は空なら1、それ以外は現在の最大ID＋1を返す。最大IDは削除後に再利用され得る。AddMojiPanel / RemoveMojiPanel と UpdateMojiList が表示と一覧の更新箇所。

- MojiPanel は1ブロックの MojiData と編集画面 MojiWindow を関連付ける。ダブルクリックで編集し、左ドラッグまたは数値入力で X、Y を変更する。
- 複製は ReproductionMoji → MojiData.Reproduct → AddMojiPanel。新IDを割り当て、本文と書式をコピーして座標を (0, 0) に戻す。
- 編集画面から削除、複製、編集ウィンドウの最前面表示切替ができる。

### F04 文字編集と描画

|項目|MojiData の主なプロパティ|初期値・入力条件|
|---|---|---|
|本文・方向|FullText, TextDirection|サンプル、横書き。複数行と縦書きに対応|
|書体|FontFamilyName, FontSize, IsBold, IsItalic|ＭＳ ゴシック、50、太字・斜体とも無効。サイズ下限1|
|位置・間隔|X, Y, CharacterMargin, LineMargin|初期0。入力下限 -1000|
|回転|RotateAngle|0度。範囲 -180～180度|
|文字色・縁取り|ForeColor, BorderColor, SecondBorderColor|黒、白、黒。2段の太さとぼかしは初期0|
|背景枠|IsBackgroundBoxExists, BackgroundBoxColor, BackgroundBoxBorderColor|有効、白地、黒枠。内側余白・枠幅・角丸は0|

MojiWindow.UpdateMojiView から MojiPanel.UpdateMojiView に反映する。空行には全角空白を補う。縦書きでは行パネルを逆順に並べる。文字描画は DecoratedCharacterControl、再利用は DecoratedCharacterControlTotalPool と DecoratedCharacterControlPool が担当する。装飾変更時にはプールをクリアする。回転は背景を含むグリッドに適用する。

分割単位は .NET の Char。絵文字や結合文字を改修する際は字間、縦書きも確認する。色選択は ColorSelector/、数値入力の共通動作は UpDownTextBox.xaml.cs を参照。

### F05 書式の再利用

MojiWindow.SaveFormatButton_Click は書式用データの本文を拡張子なしのファイル名に置き換えて XML 保存する。LoadFormatButton_Click は適用先の Id、X、Y、FullText を保持する。既定ディレクトリは実行ファイル側の MojiFormat。

### F06 プロジェクト

DataIO.cs が XML の読み書きと ZIP の圧縮・展開を担当する。.mctzip は実行ファイル側の Working をまとめた ZIP。XML は XmlSerializer を使用する。

|格納物|内容|
|---|---|
|Info.txt|ソフトウェア版と日時|
|Image1、Image2 に元拡張子を付けたファイル|画像のコピー。画像2は使用時のみ|
|CanvasData.xml|キャンバス寸法、両画像の元寸法と配置寸法、方向、余白、背景色|
|MojiData{Id}.xml|ブロックごとの本文、位置、書式|

WriteWorkingDirToProjectDataFile が現存する文字とキャンバスを書き出し、同名の保存先があれば削除してから圧縮する。読込では Working に展開し、画像、CanvasData、MojiData 群の順に復元する。RestoreFullTextNewLine は CR を含まない本文の LF を環境の改行に変換する。エラー記録先は ErrorLog 配下の日時付きテキスト。

### F07 完成画像

MainWindow.OutputImageButton_Click は倍率を退避して100%にし、MainCanvas.ToImage（ImageUtil.cs）で描画する。ファイル名末尾が jpg なら JpegBitmapEncoder、それ以外は PngBitmapEncoder を使用。正常終了時に元の倍率に戻す。

## 2. 改造時の影響範囲

|変更内容|関連箇所と確認点|
|---|---|
|文字効果の追加|MojiData の初期値と Copy、MojiWindow の読込・変更イベント、MojiPanel の再描画、描画プールの更新、書式とプロジェクト双方の復元|
|画像3枚以上への拡張|CanvasData の固定2枠、ImageData.ModifySize、MainWindow.xaml の画像要素、CanvasEditWindow、DataIO の画像番号処理。既存2枚のファイルを読み込む経路を維持|
|保存形式の変更|XML のプロパティ名と列挙値、旧データで欠落する値の初期化。ぼかしの既存名は BorderBlurrRadius / SecondBorderBlurrRadius|
|出力倍率の追加|表示用 UpdateScale、出力用 ImageUtil、縁と背景の描画寸法、失敗後の倍率復帰|

## 3. 回帰確認項目（未実施）

直下の TestImage を入力例に使う。保存テストは複製したプロジェクトと新しい出力先で行う。

|番号|操作|確認する結果|
|---|---|---|
|T01|文字を移動後に画像をドロップし、新規作成の確認をキャンセル|入れ替えで本文と座標が残り、キャンセル後も編集状態が残る|
|T02|F02 の例で左右配置し、上下へ切替。背景色変更後にリセット|左右は 1150×810。上下は余白ゼロで 600×1760。背景色と方向を維持|
|T03|空行入りの縦書きに二重縁、ぼかし、角丸、回転を設定し複製|新IDと原点座標。本文と装飾が一致し、複製後の変更は元に波及しない|
|T04|別の本文と座標を持つ文字に書式 XML を適用|ID・本文・座標を維持して書式が変わる|
|T05|2画像と複数文字を保存し再読込|画像、余白、改行、位置、装飾が復元される|
|T06|表示50%と150%で PNG と JPG を出力|倍率に依存せず同じ画素寸法。処理後に表示倍率が戻る|

### 優先して再現確認するリスク

1. **削除済み文字の復活**。文字を2件作り保存し、片方を削除して別名保存する。後者の ZIP 内に削除したIDの XML が残るか、再読込で復活するか確認する。WriteMojiDatas は現存分だけを書き、ReadMojiDatas は MojiData*.xml を全件読む。保存直前に古い XML を除去する処理は確認できなかった。
2. **上書き失敗時の旧ファイル消失**。既存ファイル削除と ZIP 作成が別処理。保存処理を改修する場合は一時ファイルへの圧縮成功後に置換する方式を検討する。
3. **読込失敗時の編集状態**。プロジェクト展開前に作業領域を初期化する。破損した複製ファイルで、エラー後の画面、作業画像、再保存可否を確認する。

改造依頼には対象機能番号（F01～F07）、変更後の期待動作、維持する既存動作、確認に使う画像やプロジェクトを記載すると、影響範囲を絞り込める。
