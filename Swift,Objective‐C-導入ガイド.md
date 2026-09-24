# AMoAd MAX メディエーション iOS SDK バナー／リワード／リワードインタースティシャル 広告 導入仕様書

## はじめに

### 対応バージョン

- Xcode 14.0 以上
- iOS 11.0 以上
- AMoAd SDK 6.1.22 以上
- AppLovin MAX SDK 11.11.0 以上

**※ AppLovin MAX SDK 13以上を使用する場合AMoAdMaxAdapter1.1.0以上を使用する必要がございます。**

### 確認SDKバージョン

- AMoAd SDK 6.1.22
- AppLovin MAX SDK 11.11.4

### 導入の流れ

1. AMoAd SDKを導入します</br>
↓
1. MAXメディエーション用SDKを追加します</br>
↓
1. `Link Binary With Libraries`にAMoAd.xcframework,AMoAdMaxAdapter.xcframeworkを追加してください。（CocoaPods の場合）

Swift Package Manager を使用する場合は、「2. MAXメディエーション用アダプタを導入する」の手順だけで AMoAd SDK も導入されます。

<img width="1037" alt="スクリーンショット 2024-10-29 18 37 03" src="https://github.com/user-attachments/assets/44651272-1efd-4558-89c9-b2d508fa5e51">


## 1. AMoAd SDKを導入する

AMoAd SDKの導入方法は、[SDK 導入ガイド](https://github.com/amoad/amoad-ios-sdk/wiki/SDK-%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89)をご確認ください。

## 2. MAXメディエーション用アダプタを導入する

Swift Package Manager または CocoaPods を使用して導入します。<br>
**※ Swift Package Manager と CocoaPods を同一アプリで併用しないでください。** AMoAd SDK や AppLovin MAX SDK も含めて、どちらか一方に揃えてください。

### Swift Package Manager を使用する場合

Swift Package Manager は AMoAdMaxAdapter 1.1.4 以上で対応しています。<br>
AMoAd SDK と AppLovin MAX SDK（13 系）は依存として自動的に導入されるため、「1. AMoAd SDKを導入する」の手順と下記の `Link Binary With Libraries` の設定は不要です。

1. Xcode のメニューから **File > Add Package Dependencies...** を選択します。
2. 検索欄に以下の URL を入力します。
    ```
    https://github.com/amoad/amoad-ios-max-adapter
    ```
3. Dependency Rule は「Up to Next Major Version」を選択し、`1.1.4` 以上を指定します。
4. プロダクト **AMoAdMaxAdapter** をアプリのターゲットに追加します。

アダプタはリンク時に自動で組み込まれるため、`-ObjC` などのリンカフラグの設定は不要です。

### CocoaPods を使用する場合

1. 次の行をプロジェクトのPodfileに追加します。<br/>
    `pod 'AMoAdMaxAdapter'`
2. `pod install`を実行します。
3. Link
   [Build Phase] → [Link Binary With Libraries]からAMoAd.xcframework,AMoAdMaxAdapter.xcframeworkを追加してください。

## 3. MAXの配信設定を行う

1. 左メニューのMAX Mediationより`Networks`を選択します
1. 最下部の`Click here to add a Custom Network`をクリックします
1. `Network Type`は`SDK`を選択、Custom Network Nameはユニークな名前を入力(AMoAd等)、`iOS Adapter Class Name`は`AMoAdMaxAdapter.ALAMoAdMediationAdapter`を入力、そしてSaveボタンをクリックし設定を完了します   
    <img width="719" alt="MAXMediation-CreateCustomNetwork" src="https://github.com/amoad/amoad-ios-max-adapter/assets/104749603/cf412bcb-bfac-4ac7-95b5-5a0dcaf74f42">




1. 続いて左メニューのMAX Mediationより`Ad Units`を選択します
1. 新規にAd Unitを作成する場合は`Create Ad Unit`ボタンを、既存のAd Unitを編集する場合はAd Unit名をクリックします
1. `Name`はユニークな名前を入力(amoad-mrec-ios等)、`Platform`は`iOS`を選択後下部にアプリのBundleIDを入力、`Ad Type`は`MREC`または`Rewarded`を選択、Default Waterfallの`Custom Networks`にて上記で作成したCustom Networkをクリックします
1. `Status`をONにし、`Placement ID`は`sid`を入力、`Custom Parameters`は以下を参考にJSON文字列を入力、`CPM Price`及び`Country Targeting`はアプリに合わせて設定します
   <img width="1031" alt="MAXMediation-CustomNetworkSetting" src="https://github.com/amoad/amoad-ios-max-adapter/assets/104749603/63a871ad-b2c5-4657-9392-3cfe82ec6c78">

    - MREC Custom Parametersオプション
        - **rotate_transition**: 広告ローテーション時のトランジション
            - **none**: なし（デフォルト）
            - **curl_up**: 巻き上げ
            - **curl_down**: 巻き下げ
            - **flip_from_left**: 左フリップ
            - **flip_from_right**: 右フリップ
        - **click_transition**: 広告クリック時のトランジション
            - **none**: なし（デフォルト）
            - **jump**: ジャンプ

    - Rewarded Custom Parametersオプション
        - **tag**:  同一SIDで複数の広告を表示するための任意の識別IDの文字列
        - **is_cancellable**:  広告再生中のキャンセルの許可設定
            - **true**: 許可 (**※デフォルト値**)
            - **false**: 不許可
        - **reward_type**: リワード付与タイミング(v1.1.4以上)
            - **completed**  動画再生完了後 (**※デフォルト値**)
            - **completed_and_close** 動画再生完了している かつ 広告を閉じられたタイミング 

1. `Direct Sold Campaigns`、`Frequency Capping`、`Bid Floor`はアプリの合わせて設定しSaveボタンをクリックし設定を完了します

# サンプル

- 導入検証する際、記載のsidをお使いください。

**Mrec**
- sid: `62056d310111552c109a15499bdc14ecc115433b58ba1c470dd8d65d7e203aaf`

![スクリーンショット 2024-06-07 14 12 29](https://github.com/amoad/amoad-ios-max-adapter/assets/104749603/385f55fc-2847-489e-b4ce-7036f0301b81)

**Rewarded**
- sid: `62056d310111552c109a15499bdc14ec9dafa90eb12eb01a1813514d3d22262a` 

https://github.com/amoad/amoad-ios-max-adapter/assets/104749603/255e544c-8432-45dd-9cb5-093a62613a68