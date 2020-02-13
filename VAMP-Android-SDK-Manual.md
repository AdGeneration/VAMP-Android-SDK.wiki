# Android SDK 動画リワード広告（VAMP）
## はじめに
開発環境としてAndroid Studioを利用し、インストール後の各種設定は準備されていることを前提とした手順となります。

### 対応バージョン
Android 4.1以降

### 動作確認環境

|             |ver.          |
|:-----------:|:------------:|
|AndroidStudio|3.4.2         |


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

## 2. 接続先アドネットワークSDKのインストール

接続先アドネットワークSDKについては、下記ページよりダウンロード可能です。  
https://github.com/AdGeneration/VAMP-Android-SDK/releases

以下の手順でAndroid Studioに追加してください。  

※ 各ライブラリのバージョンについては[サンプル](https://github.com/AdGeneration/VAMP-Android-SDK/blob/master/VAMPSample/app/build.gradle)を参考にしてください。  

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
#### AppLovin
build.gradle(app-level)に以下を追記します。

```gradle
dependencies {
    ・・・(省略)・・・
    implementation 'com.applovin:applovin-sdk:[Version]'
}
```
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

#### UnityAds
build.gradle(app-level)に以下を追記します。

```gradle
dependencies {
    ・・・(省略)・・・
    implementation 'com.unity3d.ads:unity-ads:[Version]'
}
```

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
#### Vungle  
build.gradle(project-level)に以下のmaven URLを追記します。

```gradle
allprojects {
    repositories {
    ・・・(省略)・・・
        maven {
            url 'https://jitpack.io'
        }
    }
}
```

build.gradle(app-level)に以下を追記します。

```gradle
dependencies {
    ・・・(省略)・・・
    implementation 'com.vungle:publisher-sdk-android:[Version]'

    implementation 'androidx.appcompat:appcompat:[Version]'

    // Recommended Google Play Services
    implementation 'com.google.android.gms:play-services-basement:[Version]'

    // Optional Google Play Services
    implementation 'com.google.android.gms:play-services-ads-identifier:[Version]'
}
```

*revised on 2018-08-06 v3.0.4*

#### Mintegral
build.gradle(app-level)に以下を追記します。

```gradle
dependencies {
    ・・・(省略)・・・
    // For Gradle integration(Currently only supports Non-China Mainland)
    implementation 'com.mintegral.msdk:videojs:[Version]'
    implementation 'com.mintegral.msdk:common:[Version]'
    implementation 'com.mintegral.msdk:mtgjscommon:[Version]'
    implementation 'com.mintegral.msdk:playercommon:[Version]'
    implementation 'com.mintegral.msdk:reward:[Version]'
    implementation 'com.mintegral.msdk:videocommon:[Version]'
    implementation 'com.mintegral.msdk:mtgdownloads:[Version]'
}
```
#### MoPub
build.gradle(project-level)に以下のmaven URLを追記します。
```gradle
allprojects {
    repositories {
    ・・・(省略)・・・
        maven {
            url "https://s3.amazonaws.com/moat-sdk-builds"
        }
    }
}
```

build.gradle(app-level)に以下を追記します。

```gradle
dependencies {
    ・・・(省略)・・・
    implementation('com.mopub:mopub-sdk-rewardedvideo:[Version]@aar') {
         transitive = true
         exclude module: 'libAvid-mopub' // To exclude AVID
         exclude module: 'moat-mobile-app-kit' // To exclude Moat
    }
}
```


#### ~~RTB (ADGPlayer)~~

※ VAMP v2.0からADGPlayerは不要となりました。プロジェクトにADGPlayerを追加済みの場合は削除してください。

*revised on 2017-11-09 v2.0*


## 3. AndroidManifest.xmlの設定

AndroidManifest.xmlに、以下のようにActivityとpermissionの設定を追加します。

### AdGeneration(VAMP)

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" />
```

*revised on 2017-11-09 v2.0*

### 接続先アドネットワーク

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

#### AppLovin

```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
``

*revised on 2019-11-29 v3.1.6*

#### FAN

新たに追加するpermissionはありません。

#### maio

新たに追加するpermissionはありません。

#### nend

デバッグモードを利用する時
```xml
<meta-data
    android:name="NendDebuggable"
    android:value="true" />
```

#### Tapjoy
新たに追加するpermissionはありません。

#### UnityAds

新たに追加するpermissionはありません。

#### Vungle
新たに追加するpermissionはありません。

#### Mintegral
```xml
<!--Required Permission-->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES"/>
<!-- Required for the Mintegral SDK in China -->
<uses-permission android:name="android.permission.READ_PHONE_STATE"/>

<!--Optional Permission-->
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```
```xml
<activity
	android:name="com.mintegral.msdk.reward.player.MTGRewardVideoActivity"
	android:configChanges="orientation|keyboardHidden|screenSize"
	android:theme="@android:style/Theme.NoTitleBar.Fullscreen" />
```

*revised on 2019-02-05 v3.1.0*

#### MoPub
```xml
<!-- Required permissions -->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

<!-- Optional permissions. Will pass Lat/Lon values when available. Choose either Coarse or Fine -->
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
```
```xml
<activity
	android:name="com.mopub.common.MoPubBrowser"
	android:configChanges="keyboardHidden|orientation|screenSize"/>
<activity
	android:name="com.mopub.mobileads.RewardedMraidActivity"
	android:configChanges="keyboardHidden|orientation|screenSize"/>
<activity
	android:name="com.mopub.mobileads.MraidVideoPlayerActivity"
	android:configChanges="keyboardHidden|orientation|screenSize"/>

```
*revised on 2019-08-23 v3.1.5*

## 4. VAMPクラスの実装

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
        public void onReceive(String placementId, String adnwName) {
            // 広告表示の準備完了
            Log.d(TAG, "onReceive(" + adnwName + ")");
            // 広告表示
            vamp.show();
        }

        @Override
        public void onFailedToLoad(VAMPError error, String placementId) {
            // 広告準備に失敗
            Log.e(TAG, "onFailedToLoad() " + error);
        }

        @Override
        public void onFailedToShow(VAMPError error, String placementId) {
            // 動画の表示に失敗
            Log.e(TAG, "onFailedToShow() " + error);
        }

        @Override
        public void onOpen(String placementId, String adnwName) {
            // 広告表示開始
            Log.d(TAG, "onOpen(" + adnwName + ")");
        }

        @Override
        public void onComplete(String placementId, String adnwName) {
            // 動画再生正常終了（インセンティブ付与可能）
            Log.d(TAG, "onComplete(" + adnwName + ")");
        }

        @Override
        public void onClose(String placementId, String adnwName, boolean adClicked) {
            // 動画プレーヤーやエンドカードが表示終了
            // ＜注意：ユーザキャンセルなども含むので、インセンティブ付与はonCompleteで判定すること＞
            Log.d(TAG, "onClose(" + adnwName + ", Click:" + adClicked + ")");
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
        public void onLoadStart(String placementId, String adnwName) {
            // 優先順位順にアドネットワークごとの広告取得を開始
            Log.d(TAG, "onLoadStart(" + adnwName + ")");
        }

        @Override
        public void onLoadResult(String placementId, boolean success, String adnwName, String message) {
            // アドネットワークごとの広告取得結果
            Log.d(TAG, "onLoadResult(" + adnwName + ") " + message);
        }
    }
}


```

## 5. Google Play Serivicesの設定

Google Advertising IDを利用することにより収益の向上が見込まれます。  
Google Advertising IDを利用するにはAndroidStudio上でのGoogle Play Servicesの導入が必須となります。

導入方法は下記リンク先をご参照ください。  
[Google Play Serivicesの設定](https://developers.google.com/android/guides/setup#add_google_play_services_to_your_project)

## 6. proguardの設定

SDKを導入したアプリを難読化する際は以下の設定値をproguardの設定ファイルに追加してください。  
難読化後の表示確認も必ず行ってください。

### AdGeneration(VAMP)

```
-keep class jp.supership.vamp.** { *; }
```

### Adapter
#### VAMPUnityAdsAdapter

```
-keep class jp.supership.vamp.unityadsadapter.** { *; }
```

### 連携先アドネットワーク

#### AdMob

```
-keep class com.google.android.gms.** { *; }
-dontwarn com.google.android.gms.**
```

*revised on 2018-01-17 v2.0.3*

#### AdMobAdapter
```
-keepclasseswithmembers class jp.supership.vamp.** { *; }
-keep class jp.supership.vamp.admobadapter.** { *; }
```
または
```
-keep class jp.supership.vamp.** { *; }
```

#### AppLovin

```
-keep class com.applovin.** { *; }
```

#### FAN

```
-keep class com.facebook.ads.** { *; }
```

#### maio

```
-keep class jp.maio.sdk.android.** { *; }
```

#### nend

```
-keep class net.nend.android.** { *; }
-dontwarn net.nend.android.**
```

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

#### UnityAds

```
-keep class com.unity3d.ads.android.** { *; }
```

##### UnityAdsAdapter

```
-keepclasseswithmembers class jp.supership.vamp.** { *; }
-keep class jp.supership.vamp.unityadsadapter.** { *; }
```
または

```
-keep class jp.supership.vamp.** { *; }
```

#### Vungle

```
# Vungle
-keep class com.vungle.warren.** { *; }
-keep class com.vungle.warren.downloader.DownloadRequest
-dontwarn com.vungle.warren.error.VungleError$ErrorCode
-dontwarn com.vungle.warren.downloader.DownloadRequest$Status

# Google
-keep class com.google.android.gms.internal.** { *; }
-dontwarn com.google.android.gms.ads.identifier.**

# Moat SDK
-keep class com.moat.** { *; }
-dontwarn com.moat.**

# OkHttp
-keepnames class okhttp3.internal.publicsuffix.PublicSuffixDatabase
-dontwarn okhttp3.internal.platform.ConscryptPlatform

# Retrofit
-dontwarn okio.**
-dontwarn retrofit2.Platform$Java8

## Retrofit2
-keepattributes Signature, InnerClasses, EnclosingMethod
-keepattributes RuntimeVisibleAnnotations, RuntimeVisibleParameterAnnotations
-keepclassmembers,allowshrinking,allowobfuscation interface * {
    @retrofit2.http.* <methods>;
}
-dontwarn retrofit2.KotlinExtensions
-if interface * { @retrofit2.http.* <methods>; }
-keep,allowobfuscation interface <1>
```

*revised on 2019-11-29 v3.1.6*

#### Mintegral

```
-keepattributes Signature   
-keepattributes *Annotation*   
-keep class com.mintegral.** {*; }  
-keep interface com.mintegral.** {*; }  
-keep class android.support.v4.** { *; }  
-dontwarn com.mintegral.**   
-keep class **.R$* { public static final int mintegral*; }
-keep class com.alphab.** {*; }
-keep interface com.alphab.** {*; }
```

*revised on 2019-08-23 v3.1.5*
#### MoPub

```
# Keep public classes and methods.
-keepclassmembers class com.mopub.** { public *; }
-keep public class com.mopub.**
-keep public class android.webkit.JavascriptInterface {}

# Explicitly keep any custom event classes in any package.
-keep class * extends com.mopub.mobileads.CustomEventBanner {}
-keep class * extends com.mopub.mobileads.CustomEventInterstitial {}
-keep class * extends com.mopub.nativeads.CustomEventNative {}
-keep class * extends com.mopub.nativeads.CustomEventRewardedAd {}

# Keep methods that are accessed via reflection
-keepclassmembers class ** { @com.mopub.common.util.ReflectionTarget *; }

# Support for Android Advertiser ID.
-keep class com.google.android.gms.common.GooglePlayServicesUtil {*;}
-keep class com.google.android.gms.ads.identifier.AdvertisingIdClient {*;}
-keep class com.google.android.gms.ads.identifier.AdvertisingIdClient$Info {*;}

# Support for Google Play Services
# http://developer.android.com/google/play-services/setup.html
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
```

## 7. テストモード

テストモードをONにすることで、テスト広告による表示確認が可能です。  
RTB案件は配信されません。  
（リリースするときは必ず削除するか、コメントアウトしてください）
```java
VAMP.setTestMode(true);
```

## 8. デバッグモード
デバッグモードをONにすることで、Logcatでデバッグレベルのログを確認することが可能になります。  
同時に、アドネットワーク各社のSDKデバッグモードも連携してONにすることができます。  
（リリースするときは必ず削除するか、コメントアウトしてください）
```java
VAMP.setDebugMode(true);
```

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
- MoPubも同様にnetwork_security_config.xmlファイルに追記が必要です。  
`base-config`を追加して`cleartextTrafficPermitted`を**true**に設定してください。  
```xml
 <?xml version="1.0" encoding="utf-8"?>
  <network-security-config>
     ...
     <base-config cleartextTrafficPermitted="true">
         <trust-anchors>
             <certificates src="system"/>
         </trust-anchors>
     </base-config>
 </network-security-config>
```

詳しくは[こちら](https://developers.mopub.com/publishers/android/get-started/#step-4-add-a-network-security-configuration-file)を参照してください。

## 10. 既知の不具合
- Mintegral SDKではtargetSdkVersionを28にするとAndroid 9においてクラッシュする不具合が確認されております。  
Mintegral SDKを使用する場合にはtargetSdkVersionを28未満でビルドするか以下をAndroidManifestに追加してください。
```xml
<uses-library android:name="org.apache.http.legacy" android:required="false"/>
```

- Mintegral SDKで動画再生中に表示される「インストール」ボタンを押下し、動画を最後まで視聴してエンドカードを閉じると「ADNETWORK_ERROR」が通知されてCompleteを受け取れない不具合を確認しております。

## 11. FAQ
その他不明点や各アドネットワークの最新の対応OSバージョンは下記からご確認ください。  
https://ad-generation.jp/support/help/faqs/rewardedvideoad
