# AMoAd AdMob メディエーション iOS SDK バナー／リワード／リワードインタースティシャル 広告 導入仕様書

## はじめに

「AdMob メディエーション」の機能を使用してAMoAdの広告を表示することができます。</br>
AdMobの実装手順に従い、バナー、リワードまたはリワードインタースティシャル広告を導入済みである必要があります。</br>
開発環境にXcodeを使用することを前提とします。<br>
※AMoAdより発行された広告の種類とAdMobの広告フォーマットが異ならないように設定して下さい。
| AMoAd | AdMob |
| :--- | :--- |
| インライン広告 320x50／300x250 | バナー |
| インタースティシャル AfiO | リワード／リワードインタースティシャル |

### 対応バージョン

- Xcode 14.0 以上
- iOS 11.0 以上
- AMoAd SDK 6.1.22 以上
- AdMob SDK 9.0.0 以上

### 確認SDKバージョン

- AMoAd SDK 6.1.22
- AdMob SDK 9.14.0

### 導入の流れ

1. AMoAd SDKを導入します</br>
↓
1. AdMobメディエーション用SDKを追加します</br>
↓
1. AdMobの配信設定を行います

## 1. AMoAd SDKを導入する

AMoAd SDKの導入方法は、[SDK 導入ガイド](https://github.com/amoad/amoad-ios-sdk/wiki/SDK-%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89)をご確認ください。

## 2. AdMobメディエーション用アダプタを導入する

CocoaPodsを使用して導入します。<br>
※ CocoaPodsの使用が難しい場合はお問い合わせください。

1. 次の行をプロジェクトのPodfileに追加します。<br/>
    `pod 'AMoAdAdMobAdapter'`
2. `pod install`を実行します。

## 3. AdMobの配信設定を行う

1. 「メディエーション」を選択し、メディエーショングループを作成します
1. ウォーターフォールから「カスタム イベントを追加」を選択します
    <img width="1196" alt="AdMobMediation-waterfall" src="https://github.com/amoad/amoad-ios-max-adapter/assets/104749603/09819153-93a7-4f5b-9428-b15519d10c3e">
1. カスタムイベントのラベル(任意のラベル名を指定下さい)とeCPMを入力します
   
    <img width="561" alt="AdMobMediation-custom-event" src="https://github.com/amoad/amoad-ios-max-adapter/assets/104749603/fc653da9-b1b1-4689-b330-9af64b16e4b2">

1. マッピング名(省略可)とClass NameとParameterを入力します(値は以下を参考)
   
    <img width="766" alt="AdMobMediation-adunit-mapping" src="https://github.com/amoad/amoad-ios-max-adapter/assets/104749603/55f77d2a-ddfb-417a-8ee3-1b333d3e9d04">


    Class Name: `AMoAdAdMobAdapter.GADMediationAdapterAMoAd`

    バナー Parameterオプション
    - "sid": `sid`を入力
    - "rotate_transition": 広告ローテーション時のトランジション
        - "none": なし（デフォルト）
        - "curl_up": 巻き上げ
        - "curl_down": 巻き下げ
        - "flip_from_left": 左フリップ
        - "flip_from_right": 右フリップ
    - "click_transition": 広告クリック時のトランジション
        - "none": なし（デフォルト）
        - "jump": ジャンプ

    リワード／リワードインタースティシャル Parameterオプション
    - "sid": `sid`を入力
    - "tag": 同一SIDで複数の広告を表示するための任意の識別IDの文字列
    - "isCancellable": 広告キャンセルの許可設定
        - "true": 許可
        - "false": 不許可

1. 完了ボタンをクリックして設定を完了後保存ボタンをクリックしてメディエーション グループの編集を完了します