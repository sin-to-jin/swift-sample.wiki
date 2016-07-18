# defaultファイル

## AppDelegate.swift
アプリ起動時に、「最初」に呼ばれるファイル

## ViewController.swift
アプリの画面をコントロールするファイル

### viewDidLoad
アプリをタップしてそのアプリが開かれる直前にこのメソッドが呼ばれる。ただし、バックグラウンドで動いている場合は呼ばれない。  
ということは、そのアプリ起動時に必ず取得する必要がある処理をサーバから引っ張ってくることもできる

### didReceiveMemoryWarning
アプリがメモリを使いまくったら呼ばれる。例えば高負荷な処理を消すなどの対応を加えるなどを入れるとか。

## Main.storyboard
GUI画面作成ファイル

## Assets.xcassets
画像格納ディレクトリ

## LaunchScreen.storyboard
スプラッシュ

## info.plist
設定ファイル

## Hoge.app
リリース用ファイル

# Auto Layout

## Align
* Leading Edges: 左に揃える
* Trailing Edges: 右に揃える
2つ適用すると先に適用したものを適用した上で次に適用したものを適用する
* Top Edges: 上に揃える
* Bottom Edges: 下に揃える
* Horizontal Centers: 左右中央に揃える
* Vertical Centers: 天地中央に揃える
* Baselines: ベース・ラインに揃える

### スーパービューに対して
* Horizontally in Container: 左右中央に揃える
* Vertically in Container: 天地中央に揃える

### 自動的に適用
Add Missing Constraints: ルールをいい感じに追加してくれる

# Connect
種類|詳細
:--:|:--:|
Outlet|StoryBoardのUIをプロパティとしてコネクト。コンセント
Action|StoryBoardのUIをメソッドとしてコネクト。動作

## Event
種類|詳細
:--:|:--:|
Did End On Exit|テキストの編集終了時
Editing Changed|テキストの編集された
Editing Did Begin|テキストの編集はじまった
Editing Did End|テキストの編集から離れた
Touch Cancel|タッチをやめた
Touch Down|タッチした
Touch Down Repeat|2回以上タッチした
Touch Drag Enter|ドラッグしてタッチ
Touch Drag Exit|ドラッグして離れた
Touch Drag Inside|ドラッグした
Touch Drag Outside|別のところをドラッグ
Touch Up Inside|離れた
Touch Up Outside|外から離れた
Value Changed|値が変化

## 画像について
Image Viewを使って画像を設定する

### Mode
name|detail
|:--:|:--:|
Scale To Fill|no update
Aspect Fit|収まるように拡大・縮小
Aspect Fill|収まるかは関係なく拡大・縮小