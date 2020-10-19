<!-- TOC -->

- [Android SDK 動画リワード広告（VAMP）](#android-sdk-動画リワード広告vamp)
  - [はじめに](#はじめに)
    - [対応バージョン](#対応バージョン)
    - [動作確認環境](#動作確認環境)
  - [1. AdGeneration(VAMP) SDKのインストール](#1-adgenerationvamp-sdkのインストール)
  - [2. 接続先アドネットワークSDKのインストール](#2-接続先アドネットワークsdkのインストール)
      - [AdMob](#admob)
        - [AdMobAdapter](#admobadapter)
      - [AppLovin](#applovin)
      - [FAN](#fan)
      - [maio](#maio)
      - [nend](#nend)
      - [Tapjoy](#tapjoy)
      - [UnityAds](#unityads)
        - [UnityAdsAdapter](#unityadsadapter)
      - [FIVE](#five)
  - [3. AndroidManifest.xmlの設定](#3-androidmanifestxmlの設定)
    - [AdGeneration(VAMP)](#adgenerationvamp)
    - [接続先アドネットワーク](#接続先アドネットワーク)
      - [AdMob](#admob-1)
      - [AppLovin](#applovin-1)
      - [FAN](#fan-1)
      - [maio](#maio-1)
      - [nend](#nend-1)
      - [Tapjoy](#tapjoy-1)
      - [UnityAds](#unityads-1)
  - [4. VAMPクラスの実装](#4-vampクラスの実装)
    - [実装例](#実装例)
  - [5. Google Play Serivicesの設定](#5-google-play-serivicesの設定)
  - [6. proguardの設定](#6-proguardの設定)
    - [AdGeneration(VAMP)](#adgenerationvamp-1)
    - [Adapter](#adapter)
      - [VAMPUnityAdsAdapter](#vampunityadsadapter)
    - [連携先アドネットワーク](#連携先アドネットワーク)
      - [AdMob](#admob-2)
      - [AdMobAdapter](#admobadapter-1)
      - [AppLovin](#applovin-2)
      - [FAN](#fan-2)
      - [maio](#maio-2)
      - [nend](#nend-2)
      - [Tapjoy](#tapjoy-2)
      - [UnityAds](#unityads-2)
        - [UnityAdsAdapter](#unityadsadapter-1)
      - [FIVE](#five-1)
  - [7. テストモード](#7-テストモード)
  - [8. デバッグモード](#8-デバッグモード)
  - [9. 注意事項](#9-注意事項)
  - [10. FAQ](#10-faq)

<!-- /TOC -->

<a id="markdown-android-sdk-動画リワード広告vamp" name="android-sdk-動画リワード広告vamp"></a>
# Android SDK 動画リワード広告（VAMP）
<a id="markdown-はじめに" name="はじめに"></a>
## はじめに
開発環境としてAndroid Studioを利用し、インストール後の各種設定は準備されていることを前提とした手順となります。

<a id="markdown-対応バージョン" name="対応バージョン"></a>
### 対応バージョン
Android 4.4以降

<a id="markdown-動作確認環境" name="動作確認環境"></a>
### 動作確認環境

|             |ver.          |
|:-----------:|:------------:|
|AndroidStudio|3.4.2         |


<a id="markdown-1-adgenerationvamp-sdkのインストール" name="1-adgenerationvamp-sdkのインストール"></a>
## 1. AdGeneration(VAMP) SDKのインストール
build.gradle(project-level)に以下を追記します。

```gradle
allprojects {
    repositories {
        ・・・(省略)・・・
        maven {
            url 'https://AdGeneration.github.io/VAMP-Android-SDK/repository'
        }
    }
}
```

build.gradle(app-level)に以下を追記します。

```gradle
dependencies {
    ・・・(省略)・・・
   implementation 'jp.supership.vamp:vamp-sdk:[Version]'
   implementation 'com.google.android.gms:play-services-base:[Version]'
   implementation 'com.google.android.gms:play-services-ads-identifier:[Version]'
   implementation 'androidx.legacy:legacy-support-v4:[Version]'
}
```


*revised on 2019-2-22 v3.1.2*

<a id="markdown-2-接続先アドネットワークsdkのインストール" name="2-接続先アドネットワークsdkのインストール"></a>
## 2. 接続先アドネットワークSDKのインストール

接続先アドネットワークSDKについては、下記ページよりダウンロード可能です。  
https://github.com/AdGeneration/VAMP-Android-SDK/releases

以下の手順でAndroid Studioに追加してください。  

※ 各ライブラリのバージョンについては[サンプル](https://github.com/AdGeneration/VAMP-Android-SDK/blob/master/VAMPSample/app/build.gradle)を参考にしてください。  

<a id="markdown-admob" name="admob"></a>
#### AdMob
build.gradle(project-level)に以下を追記します。

```gradle
allprojects {
    repositories {
        ・・・(省略)・・・
        maven {
            url "https://maven.google.com"
        }
    }
}
```

build.gradle(app-level)に以下を追記します。

```gradle
dependencies {
    ・・・(省略)・・・
    implementation 'com.google.android.gms:play-services-base:[Version]'
    implementation 'com.google.android.gms:play-services-ads:[Version]'
```

<a id="markdown-admobadapter" name="admobadapter"></a>
##### AdMobAdapter
AdMobの新APIを使用するためのAdapterです。  
AdMobAdapterを使用しない場合は旧APIを使用します。  

build.gradle(project-level)に以下を追記します。

```gradle
allprojects {
    repositories {
        ・・・(省略)・・・
        maven {
            url 'https://AdGeneration.github.io/VAMP-Android-SDK/repository'
        }
    }
}
```

build.gradle(app-level)に以下を追記します。

```gradle
dependencies {
    ・・・(省略)・・・
    implementation 'jp.supership.vamp:vamp-admob-adapter:1.0.0'
}
```

*revised on 2019-11-29 v3.1.6*
<a id="markdown-applovin" name="applovin"></a>
#### AppLovin
build.gradle(app-level)に以下を追記します。

```gradle
dependencies {
    ・・・(省略)・・・
    implementation 'com.applovin:applovin-sdk:[Version]'
}
```
<a id="markdown-fan" name="fan"></a>
#### FAN
build.gradle(app-level)に以下を追記します。

```gradle
dependencies {
    ・・・(省略)・・・
    implementation 'com.facebook.android:audience-network-sdk:[Version]’
    implementation 'androidx.annotation:annotation:[Version]'
}
```
*revised on 2019-08-22 v3.1.5*

<a id="markdown-maio" name="maio"></a>
#### maio
build.gradle(project-level)に以下のmaven URLを追記します。

```gradle
allprojects {
    repositories {
        ・・・(省略)・・・
        maven {
            url "https://imobile-maio.github.io/maven"
        }
    }
}
```

build.gradle(app-level)に以下を追記します。

```gradle
dependencies {
    ・・・(省略)・・・
    implementation 'com.maio:android-sdk:[Version]@aar'
}

```

<a id="markdown-nend" name="nend"></a>
#### nend
build.gradle(project-level)に以下のmaven URLを追記します。

```gradle
allprojects {
    repositories {
        ・・・(省略)・・・
        maven {
            url "http://fan-adn.github.io/nendSDK-Android-lib/library"
        }
    }
}

```
build.gradle(app-level)に以下を追記します。

```gradle
dependencies {
    ・・・(省略)・・・
    implementation 'net.nend.android:nend-sdk:[Version]'

    implementation ('com.google.android.gms:play-services-ads-identifier:[Version]') {
        exclude module: 'support-v4'
    }
    implementation 'androidx.legacy:legacy-support-v4:[Version]' //androidx.appcompatが定義済みの場合は不要
    implementation 'com.android.support.constraint:constraint-layout:[Version]'
    implementation 'androidx.constraintlayout:constraintlayout:[Version]'

    // 広告配信に位置情報を使う場合以下を追加
    implementation 'com.google.android.gms:play-services-location:[Version]'
}
```
*revised on 2019-08-22 v3.1.5*

<a id="markdown-tapjoy" name="tapjoy"></a>
#### Tapjoy
build.gradle(project-level)に以下のmaven URLを追記します。

```gradle
allprojects {
    repositories {
    ・・・(省略)・・・
        maven {
            name "Tapjoy's maven repo"
            url "https://tapjoy.bintray.com/maven"
        }
    }
}

```
build.gradle(app-level)に以下を追記します。

```gradle
dependencies {
    ・・・(省略)・・・
    implementation 'com.tapjoy:tapjoy-android-sdk:[Version]@aar'
}

```

<a id="markdown-unityads" name="unityads"></a>
#### UnityAds
build.gradle(app-level)に以下を追記します。

```gradle
dependencies {
    ・・・(省略)・・・
    implementation 'com.unity3d.ads:unity-ads:[Version]'
}
```

<a id="markdown-unityadsadapter" name="unityadsadapter"></a>
##### UnityAdsAdapter
build.gradle(project-level)に以下を追記します。

```gradle
allprojects {
    repositories {
        ・・・(省略)・・・
        maven {
            url 'https://AdGeneration.github.io/VAMP-Android-SDK/repository'
        }
    }
}
```

build.gradle(app-level)に以下を追記します。

```gradle
dependencies {
    ・・・(省略)・・・
    implementation 'jp.supership.vamp:vamp-unityads-adapter:1.0.0'
}
```

*revised on 2019-08-23 v3.1.5*

<a id="markdown-five" name="five"></a>
#### FIVE
FiveAd-[VERSION].jarをapp/libs以下に追加します。

<a id="markdown-3-androidmanifestxmlの設定" name="3-androidmanifestxmlの設定"></a>
## 3. AndroidManifest.xmlの設定

AndroidManifest.xmlに、以下のようにActivityとpermissionの設定を追加します。

<a id="markdown-adgenerationvamp" name="adgenerationvamp"></a>
### AdGeneration(VAMP)

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" />
```

*revised on 2017-11-09 v2.0*

<a id="markdown-接続先アドネットワーク" name="接続先アドネットワーク"></a>
### 接続先アドネットワーク

<a id="markdown-admob-1" name="admob-1"></a>
#### AdMob

```xml
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="[ADMOB_APP_ID]"/>
```
[ADMOB_APP_ID]にAdMobのAppIDを指定してください。  
この\<meta-data\>タグはAdMob 17.0.0から必須です。  
この設定に失敗した場合は以下のメッセージがログに表示され、アプリはクラッシュします。  
"The Google Mobile Ads SDK was initialized incorrectly."

*revised on 2018-11-07 v3.0.6*

<a id="markdown-applovin-1" name="applovin-1"></a>
#### AppLovin
以下を追記してください。
```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

<a id="markdown-fan-1" name="fan-1"></a>
#### FAN

新たに追加するpermissionはありません。

<a id="markdown-maio-1" name="maio-1"></a>
#### maio

新たに追加するpermissionはありません。

<a id="markdown-nend-1" name="nend-1"></a>
#### nend

デバッグモードを利用する時
```xml
<meta-data
    android:name="NendDebuggable"
    android:value="true" />
```

<a id="markdown-tapjoy-1" name="tapjoy-1"></a>
#### Tapjoy
新たに追加するpermissionはありません。

<a id="markdown-unityads-1" name="unityads-1"></a>
#### UnityAds

新たに追加するpermissionはありません。


<a id="markdown-4-vampクラスの実装" name="4-vampクラスの実装"></a>
## 4. VAMPクラスの実装

<a id="markdown-実装例" name="実装例"></a>
### 実装例
```java
import jp.supership.vamp.AdvancedListener;
import jp.supership.vamp.VAMP;
import jp.supership.vamp.VAMPError;
import jp.supership.vamp.VAMPListener;

public class MainActivity extends AppCompatActivity {
    private static final String VAMP_AD_ID = "*****";
    private static final String TAG = "Sample";
    private VAMP vamp;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        vamp = VAMP.getVampInstance(this, VAMP_AD_ID);
        vamp.setVAMPListener(new AdListener());      // VAMPListenerをセット
        vamp.setAdvancedListener(new AdvListener()); // AdvancedListenerをセット

        VAMP.setTestMode(true);  // テストモードを有効にする
        VAMP.setDebugMode(true); // デバッグモードを有効にする

        // 広告取得
        vamp.load();
    }


    private class AdListener implements VAMPListener {
        @Override
        public void onReceive(VAMPAd ad) {
            // 広告表示の準備完了
            Log.d(TAG, "onReceive(" + ad.getAdnwName() + ")");
            // 広告表示
            vamp.show();
        }

        @Override
        public void onFailedToLoad(VAMPError error, VAMPAd ad) {
            // 広告準備に失敗
            Log.e(TAG, "onFailedToLoad() " + error);
        }

        @Override
        public onFailedToShow(VAMPError error, VAMPAd ad) {
            // 動画の表示に失敗
            Log.e(TAG, "onFailedToShow() " + error);
        }

        @Override
        public void onOpen(VAMPAd ad) {
            // 広告表示開始
            Log.d(TAG, "onOpen(" + ad.getAdnwName() + ")");
        }

        @Override
        public onComplete(VAMPAd ad) {
            // 動画再生正常終了（インセンティブ付与可能）
            Log.d(TAG, "onComplete(" + ad.getAdnwName() + ")");
        }

        @Override
        public onClose(VAMPAd ad, boolean adClicked) {
            // 動画プレーヤーやエンドカードが表示終了
            // ＜注意：ユーザキャンセルなども含むので、インセンティブ付与はonCompleteで判定すること＞
            Log.d(TAG, "onClose(" + ad.getAdnwName() + ", Click:" + adClicked + ")");
        }

        @Override
        public void onExpired(String placementId) {
            // 有効期限オーバー
            // ＜注意：onReceiveを受けてからの有効期限が切れました。showするには再度loadを行う必要が有ります＞
            Log.d(TAG, "onExpired()");
        }
    }

    private class AdvListener implements AdvancedListener {
        @Override
        public void onLoadStart(VAMPAd ad) {
            // 優先順位順にアドネットワークごとの広告取得を開始
            Log.d(TAG, "onLoadStart(" + ad.getAdnwName() + ")");
        }

        @Override
        public vvoid onLoadResult(VAMPAd ad, boolean success, String message) {
            // アドネットワークごとの広告取得結果
            Log.d(TAG, "onLoadResult(" + ad.getAdnwName() + ") " + message);
        }
    }
}


```
<a id="markdown-5-google-play-serivicesの設定" name="5-google-play-serivicesの設定"></a>
## 5. Google Play Serivicesの設定

Google Advertising IDを利用することにより収益の向上が見込まれます。  
Google Advertising IDを利用するにはAndroidStudio上でのGoogle Play Servicesの導入が必須となります。

導入方法は下記リンク先をご参照ください。  
[Google Play Serivicesの設定](https://developers.google.com/android/guides/setup#add_google_play_services_to_your_project)

<a id="markdown-6-proguardの設定" name="6-proguardの設定"></a>
## 6. proguardの設定

SDKを導入したアプリを難読化する際は以下の設定値をproguardの設定ファイルに追加してください。  
難読化後の表示確認も必ず行ってください。

<a id="markdown-adgenerationvamp-1" name="adgenerationvamp-1"></a>
### AdGeneration(VAMP)

```
-keep class jp.supership.vamp.** { *; }
```

<a id="markdown-adapter" name="adapter"></a>
### Adapter
<a id="markdown-vampunityadsadapter" name="vampunityadsadapter"></a>
#### VAMPUnityAdsAdapter

```
-keep class jp.supership.vamp.unityadsadapter.** { *; }
```

<a id="markdown-連携先アドネットワーク" name="連携先アドネットワーク"></a>
### 連携先アドネットワーク

<a id="markdown-admob-2" name="admob-2"></a>
#### AdMob

```
-keep class com.google.android.gms.** { *; }
-dontwarn com.google.android.gms.**
```

*revised on 2018-01-17 v2.0.3*

<a id="markdown-admobadapter-1" name="admobadapter-1"></a>
#### AdMobAdapter
```
-keepclasseswithmembers class jp.supership.vamp.** { *; }
-keep class jp.supership.vamp.admobadapter.** { *; }
```
または
```
-keep class jp.supership.vamp.** { *; }
```

<a id="markdown-applovin-2" name="applovin-2"></a>
#### AppLovin

```
-keep class com.applovin.** { *; }
```

<a id="markdown-fan-2" name="fan-2"></a>
#### FAN

```
-keep class com.facebook.ads.** { *; }
```

<a id="markdown-maio-2" name="maio-2"></a>
#### maio

```
-keep class jp.maio.sdk.android.** { *; }
```

<a id="markdown-nend-2" name="nend-2"></a>
#### nend

```
-keep class net.nend.android.** { *; }
-dontwarn net.nend.android.**
```

<a id="markdown-tapjoy-2" name="tapjoy-2"></a>
#### Tapjoy

```
-keep class com.tapjoy.** { *; }
-keep class com.moat.** { *; }
-keepattributes JavascriptInterface
-keepattributes *Annotation*
-keep class * extends java.util.ListResourceBundle {
protected Object[][] getContents();
}
-keep public class com.google.android.gms.common.internal.safeparcel.SafeParcelable {
public static final *** NULL;
}
-keepnames @com.google.android.gms.common.annotation.KeepName class *
-keepclassmembernames class * {
@com.google.android.gms.common.annotation.KeepName *;
}
-keepnames class * implements android.os.Parcelable {
public static final ** CREATOR;
}
-keep class com.google.android.gms.ads.identifier.** { *; }
-dontwarn com.tapjoy.**
```

<a id="markdown-unityads-2" name="unityads-2"></a>
#### UnityAds

```
-keep class com.unity3d.ads.android.** { *; }
```

<a id="markdown-unityadsadapter-1" name="unityadsadapter-1"></a>
##### UnityAdsAdapter

```
-keepclasseswithmembers class jp.supership.vamp.** { *; }
-keep class jp.supership.vamp.unityadsadapter.** { *; }
```
または

```
-keep class jp.supership.vamp.** { *; }
```

<a id="markdown-five-1" name="five-1"></a>
#### FIVE
```
-keep class com.five_corp.ad.** { *; }
```

<a id="markdown-7-テストモード" name="7-テストモード"></a>
## 7. テストモード

テストモードをONにすることで、テスト広告による表示確認が可能です。  
RTB案件は配信されません。  
（リリースするときは必ず削除するか、コメントアウトしてください）
```java
VAMP.setTestMode(true);
```

<a id="markdown-8-デバッグモード" name="8-デバッグモード"></a>
## 8. デバッグモード
デバッグモードをONにすることで、Logcatでデバッグレベルのログを確認することが可能になります。  
同時に、アドネットワーク各社のSDKデバッグモードも連携してONにすることができます。  
（リリースするときは必ず削除するか、コメントアウトしてください）
```java
VAMP.setDebugMode(true);
```

<a id="markdown-9-注意事項" name="9-注意事項"></a>
## 9. 注意事項
- 通信状況や動画広告によってはロードに時間がかかる場合があります。特に各アドネットワークの初回のロードは時間がかかる傾向にありますのでご注意ください。
- FANは、127.0.0.1 (localhost)をキャッシュプロキシとして使用してメディアファイルをキャッシュします。  
  Android P以降平文トラフィックはデフォルトでブロックされるようになります。  
  これを回避するには127.0.0.1への平文トラフィックをホワイトリストに登録する必要があります。  
  以下の手順でホワイトリストに登録することできます。

  res/xml/network_security_config.xmlファイルに以下を追加します。
  ```xml
  <?xml version="1.0" encoding="utf-8"?>
  <network-security-config>
  	<domain-config cleartextTrafficPermitted="true">
  		<domain includeSubdomains="true">127.0.0.1</domain>
  	</domain-config>
  </network-security-config>
  ```

  AndroidManifest.xmlで、次のようにアプリケーション属性に設定を追加します。
  ```xml
  <?xml version="1.0" encoding="utf-8"?>
  <manifest ... >
  	<application android:networkSecurityConfig="@xml/network_security_config"
        ...>
			...
  	</application>
  </manifest>
  ```
  詳しくは[こちら](https://developers.facebook.com/docs/audience-network/android-network-security-config)を参照してください。

- targetSdkVersionを30にして実行する場合は下記をAndroidManifestに追記する必要があります。
```xml
<queries>
    <intent>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="https" />
    </intent>
</queries>
```

<a id="markdown-10-faq" name="10-faq"></a>
## 10. FAQ
その他不明点や各アドネットワークの最新の対応OSバージョンは下記からご確認ください。  
https://ad-generation.jp/support/adg-help/ad-type/rewarded-video-ad