# Android SDK 動画リワード広告（VAMP）
## はじめに
開発環境としてAndroid Studioを利用し、インストール後の各種設定は準備されていることを前提とした手順となります。

### 対応バージョン
Android 4.3以降


## 1. AdGeneration(VAMP) SDKのインストール
https://github.com/AdGeneration/VAMP-Android-SDK/releases

メニューより"File" > "New" > "New Module" を選択し、
New Moduleダイアログから"Import .JAR/.AAR Package"を選択してください。

File nameから、VAMP-[Version].aarを選択し、Finishを押してください。

次に、プロジェクトツールウィンドウ（Projectビュー）で、右クリックをし、"Open Module Settings"を選択します。

左側のペインの、"Modules"にあるアプリケーションのモジュール（デフォルトのプロジェクトでは"app"）を選択し、
"Dependencies"タブを開き、＋ボタンから"Module dependency"を選択してください。

先ほど追加した"VAMP-[Version]"のモジュールを選択し、OKボタンを押します。

build.gradleに以下が追加されます。

```
dependencies {
    ・・・(省略)・・・
    compile project(':VAMP-[Version]')
}

```

*revised on 2017-11-09 v2.0*

## 2. 接続先アドネットワークSDKのインストール

接続先アドネットワークSDKについては、下記ページよりダウンロード可能です。  
https://github.com/AdGeneration/VAMP-Android-SDK/releases

以下の手順でAndroid Studioに追加してください。

#### AdMob
build.gradle(project-level)に以下を追記します。

```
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

```
dependencies {
    ・・・(省略)・・・
    compile 'com.google.android.gms:play-services-base:[Version]'
    compile 'com.google.android.gms:play-services-ads:[Version]'
```

#### AppLovin

applovin-sdk-[Version].jarをlibsフォルダに置きます。

#### FAN
build.gradle(app-level)に以下を追記します。

```
dependencies {
    ・・・(省略)・・・
    compile 'com.facebook.android:audience-network-sdk:[Version]’
}
```

#### maio

メニューより"File" > "New" > "New Module" を選択し、
New Moduleダイアログから"Import .JAR/.AAR Package"を選択してください。

File nameから、maio.aarを選択し、Finishを押してください。

次に、プロジェクトツールウィンドウ（Projectビュー）で、右クリックをし、"Open Module Settings"を選択します。


左側のペインの、"Modules"にあるアプリケーションのモジュール（デフォルトのプロジェクトでは"app"）を選択し、
"Dependencies"タブを開き、＋ボタンから"Module dependency"を選択してください。

先ほど追加した”maio”のモジュールを選択し、OKボタンを押します。

build.gradleに以下が追加されます。

```
dependencies {
    ・・・(省略)・・・
    compile project(':maio')
}

```

#### nend

build.gradle(app-level)に以下を追記します。

```
dependencies {
    ・・・(省略)・・・
    compile 'com.android.support:recyclerview-v7:[Version]'
    compile 'com.android.support:cardview-v7:[Version]'
    compile 'com.android.support.constraint:constraint-layout:[Version]'
}
```
*revised on 2018-02-23 v2.0.4*

メニューより"File" > "New" > "New Module" を選択し、
New Moduleダイアログから"Import .JAR/.AAR Package"を選択してください。

File nameから、nendSDK-[Version].aarを選択し、Finishを押してください。

次に、プロジェクトツールウィンドウ（Projectビュー）で、右クリックをし、"Open Module Settings"を選択します。


左側のペインの、"Modules"にあるアプリケーションのモジュール（デフォルトのプロジェクトでは"app"）を選択し、
"Dependencies"タブを開き、＋ボタンから"Module dependency"を選択してください。

先ほど追加した”nendSDK”のモジュールを選択し、OKボタンを押します。

build.gradleに以下が追加されます。

```
dependencies {
    ・・・(省略)・・・
    compile project(':nendSDK')
}

```

#### Tapjoy
以下のいずれかの方法で追加してください。

##### [方法1] build.gradleに追記
build.gradle(project-level)に以下のmaven URLを追記します。

```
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

```
dependencies {
    ・・・(省略)・・・
    compile 'com.tapjoy:tapjoy-android-sdk:[Version]@aar'
}

```

##### [方法2] jarファイルを追加

tapjoyconnectlibrary-[Version].jarをlibsフォルダに置きます。

*revised on 2018-05-22 v3.0.1*

#### UnityAds

メニューより"File" > "New" > "New Module" を選択し、
New Moduleダイアログから"Import .JAR/.AAR Package"を選択してください。

File nameから、unity-ads.aarを選択し、Finishを押してください。

次に、プロジェクトツールウィンドウ（Projectビュー）で、右クリックをし、"Open Module Settings"を選択します。


左側のペインの、"Modules"にあるアプリケーションのモジュール（デフォルトのプロジェクトでは"app"）を選択し、
"Dependencies"タブを開き、＋ボタンから"Module dependency"を選択してください。

先ほど追加した"unity-ads"のモジュールを選択し、OKボタンを押します。

build.gradleに以下が追加されます。

```
dependencies {
    ・・・(省略)・・・
    compile project(':unity-ads')
}

```

#### Vungle  
build.gradle(project-level)に以下のmaven URLを追記します。

```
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

```
dependencies {
    ・・・(省略)・・・
    compile 'com.github.vungle:vungle-android-sdk:[Version]'
    compile 'com.google.android.gms:play-services-basement:[Version]'
    compile 'com.google.android.gms:play-services-location:[Version]'
    compile 'com.google.android.gms:play-services-ads-identifier:[Version]'
}
```

*revised on 2018-08-06 v3.0.4*

#### Mintegral
メニューより"File" > "New" > "New Module" を選択し、
New Moduleダイアログから"Import .JAR/.AAR Package"を選択してください。

File nameから、mobvista_alphab.aarを選択し、Finishを押してください。

次に、プロジェクトツールウィンドウ（Projectビュー）で、右クリックをし、"Open Module Settings"を選択します。


左側のペインの、"Modules"にあるアプリケーションのモジュール（デフォルトのプロジェクトでは"app"）を選択し、
"Dependencies"タブを開き、＋ボタンから"Module dependency"を選択してください。

先ほど追加した"mobvista_alphab"のモジュールを選択し、OKボタンを押します。

同様にmobvista_common.aar、mobvista_reward.aar、 mobvista_videocommon.aar、mobvista_videojs.aar、 mobvista_playercommon.aar、 mobvista_mvjscommon.aar、mobvista_mvdownload.aarを追加します。

build.gradleに以下が追加されます。

```
dependencies {
    ・・・(省略)・・・
    compile project(':mobvista_alphab')
    compile project(':mobvista_common')
    compile project(':mobvista_mvdownloads')
    compile project(':mobvista_mvjscommon')
    compile project(':mobvista_playercommon')
    compile project(':mobvista_reward')
    compile project(':mobvista_videocommon')
    compile project(':mobvista_videojs')
}
```

#### MoPub
build.gradle(project-level)に以下のmaven URLを追記します。
```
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

```
dependencies {
    ・・・(省略)・・・
    compile('com.mopub:mopub-sdk-rewardedvideo:5.2.0@aar') {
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

```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" />
```

*revised on 2017-11-09 v2.0*

### 接続先アドネットワーク

#### AdMob

新たに追加するpermissionはありません。

#### AppLovin

```
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

```
<activity android:name="com.applovin.adview.AppLovinInterstitialActivity"
	android:configChanges="orientation|screenSize" />
<activity android:name="com.applovin.adview.AppLovinConfirmationActivity"
	android:configChanges="orientation|screenSize" />
```

*revised on 2017-11-09 v2.0*

#### FAN

新たに追加するpermissionはありません。

#### maio

新たに追加するpermissionはありません。

#### nend

デバッグモードを利用する時
```
<meta-data
    android:name="NendDebuggable"
    android:value="true" />
```

#### Tapjoy
jarファイルで追加した場合は以下を追記してください。build.gradleで追加した場合は不要です。

```
<activity
	android:name="com.tapjoy.TJAdUnitActivity"
	android:configChanges="orientation|keyboardHidden|screenSize"
	android:hardwareAccelerated="true"
	android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen" />
<activity
	android:name="com.tapjoy.mraid.view.ActionHandler"
	android:configChanges="orientation|keyboardHidden|screenSize" />
<activity
	android:name="com.tapjoy.mraid.view.Browser"
	android:configChanges="orientation|keyboardHidden|screenSize" />
<activity
	android:name="com.tapjoy.TJContentActivity"
	android:configChanges="orientation|keyboardHidden|screenSize"
	android:hardwareAccelerated="true"
	android:theme="@android:style/Theme.Translucent.NoTitleBar" />
```

*revised on 2018-05-22 v3.0.1*

#### UnityAds

新たに追加するpermissionはありません。

#### Vungle
新たに追加するpermissionはありません。

#### Mintegral
```
<activity
	android:name="com.mobvista.msdk.reward.player.MVRewardVideoActivity"
	android:configChanges="orientation|keyboardHidden|screenSize"
	android:theme="@android:style/Theme.NoTitleBar.Fullscreen" />
```

#### MoPub
```
<activity
	android:name="com.mopub.common.MoPubBrowser"
	android:configChanges="keyboardHidden|orientation|screenSize"/>
<activity
	android:name="com.mopub.mobileads.RewardedMraidActivity"
	android:configChanges="keyboardHidden|orientation|screenSize"/>
<activity
	android:name="com.mopub.mobileads.MraidVideoPlayerActivity
	android:configChanges="keyboardHidden|orientation|screenSize"/>

```

## 4. VAMPクラスの実装

### 実装例
```
import jp.supership.vamp.AdvancedListener;
import jp.supership.vamp.VAMP;
import jp.supership.vamp.VAMPError;
import jp.supership.vamp.VAMPListener;

public class VAMPAdActivity extends BaseActivity {
    public static final String VAMP_AD_ID = "*****";    // 広告枠ID

    private VAMP vamp;
    private Button showButton;

    @Override
    protected void onCreateLayout(Bundle savedInstanceState) {
        setContentView(R.layout.activity_vamp_ad);
        setTitle(R.string.vamp_ad);

        vamp = VAMP.getVampInstance(this, VAMP_AD_ID);
        vamp.setVAMPListener(new AdListener());      // VAMPListenerをセット
        vamp.setAdvancedListener(new AdvListener()); // AdvancedListenerをセット

        // load button
        Button load = (Button) findViewById(R.id.button_load);
        load.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                addLog("click load button.");
                // 広告取得
                vamp.load();
            }
        });

        // show button
        showButton = (Button) findViewById(R.id.button_show);
        showButton.setEnabled(false);
        showButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                addLog("click show button.");
                if (vamp.isReady()) {
                    showButton.setEnabled(false);
                    // 動画の準備が完了していた場合
                    // 広告表示
                    vamp.show();
                } else {
                    addLog("not ready to show.");
                }
            }
        });

        // 設定されているid表示
        TextView vamp_id = (TextView) findViewById(R.id.vamp_id);
        if (VAMP_AD_ID != null && VAMP_AD_ID.length() > 0) {
            vamp_id.setText("ID:" + VAMP_AD_ID);
        } else {
            vamp_id.setText("ID:設定なし");
        }

        // log
        mLogView = (TextView) findViewById(R.id.logs);
    }

    private class AdListener implements VAMPListener {
        @Override
        public void onReceive(String placementId, String adnwName) {
            // 広告表示の準備完了
            addLog("onReceive(" + adnwName + ")");
            showButton.setEnabled(true);
        }

        @Override
        public void onFail(String placementId, VAMPError error) {
            // 広告準備 or 表示失敗
            // このメソッドは廃止予定です.
            // 代わりにonFailedToLoadおよびonFailedToShowメソッドを使用してください
        }

        @Override
        public void onFailedToLoad(VAMPError error, String placementId) {
            // 広告準備に失敗
            addLog("onFailedToLoad() " + error);
        }

        @Override
        public void onFailedToShow(VAMPError error, String placementId) {
            // 動画の表示に失敗
            addLog("onFailedToShow() " + error);
        }

        @Override
        public void onComplete(String placementId, String adnwName) {
            // 動画再生正常終了（インセンティブ付与可能）
            addLog("onComplete(" + adnwName + ")", Color.BLUE);
        }

        @Override
        public void onClose(String placementId, String adnwName) {
            // 動画プレーヤーやエンドカードが表示終了
            // ＜注意：ユーザキャンセルなども含むので、インセンティブ付与はonCompleteで判定すること＞
            addLog("onClose(" + adnwName + ")", Color.MAGENTA);
        }

        @Override
        public void onExpired(String placementId) {
            // 有効期限オーバー
            // ＜注意：onReceiveを受けてからの有効期限が切れました。showするには再度loadを行う必要が有ります＞
            addLog("onExpired()", Color.MAGENTA);
            showButton.setEnabled(false);
        }
    }

    private class AdvListener implements AdvancedListener {
        @Override
        public void onLoadStart(String placementId, String adnwName) {
            // 優先順位順にアドネットワークごとの広告取得を開始
            addLog("onLoadStart(" + adnwName + ")");
        }

        @Override
        public void onLoadResult(String placementId, boolean success, String adnwName, String message) {
            // アドネットワークごとの広告取得結果
            addLog("onLoadResult(" + adnwName + ") " + message);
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
-keepclasseswithmembers class jp.supership.vamp.** { *; }
```

### 連携先アドネットワーク

#### AdMob

```
-keep class com.google.android.gms.** { *; }
-dontwarn com.google.android.gms.**
```

*revised on 2018-01-17 v2.0.3*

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

#### Vungle

```
-keep class com.vungle.warren.** { *; }
-dontwarn com.vungle.warren.error.VungleError$ErrorCode

-keep class com.moat.** { *; }
-dontwarn com.moat.**

-dontwarn org.codehaus.mojo.animal_sniffer.IgnoreJRERequirement

-dontwarn okio.**
-dontwarn retrofit2.Platform$Java8

-keepattributes Signature
-keepattributes *Annotation*
-dontwarn sun.misc.**
-keep class com.google.gson.examples.android.model.** { *; }
-keep class * implements com.google.gson.TypeAdapterFactory
-keep class * implements com.google.gson.JsonSerializer
-keep class * implements com.google.gson.JsonDeserializer

-keep class com.google.android.gms.internal.** { *; }
-dontwarn com.google.android.gms.ads.identifier.**
```

*revised on 2018-08-06 v3.0.4*

#### Mintegral

```
-keepattributes Signature
-keepattributes *Annotation*
-keep class com.mobvista.** {*; }
-keep interface com.mobvista.** {*; }
-keep class android.support.v4.** { *; }
-dontwarn com.mobvista.**
-keep class **.R$* { public static final int mobvista*; }
-keep class com.alphab.** {*; }
-keep interface com.alphab.** {*; }
```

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
```
VAMP.setTestMode(true);
```

## 8. デバッグモード
デバッグモードをONにすることで、Logcatでデバッグレベルのログを確認することが可能になります。  
同時に、アドネットワーク各社のSDKデバッグモードも連携してONにすることができます。  
（リリースするときは必ず削除するか、コメントアウトしてください）
```
VAMP.setDebugMode(true);
```

## 9. 注意事項

## 10. FAQ
その他不明点や各アドネットワークの最新の対応OSバージョンは下記からご確認ください。
https://ad-generation.jp/support/help/faqs/rewardedvideoad
