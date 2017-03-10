# Android SDK 動画リワード広告（VAMP）
## はじめに
開発環境としてAndroid Studioを利用し、インストール後の各種設定は準備されていることを前提とした手順となります。

### 対応バージョン
Android 4.1以降


## 1. AdGeneration(VAMP) SDKのインストール
https://github.com/AdGeneration/VAMP-Android-SDK/releases

VAMP-[Version].jarをAndroid Studioのプロジェクトツールウィンドウ（Projectビュー）のlibsディレクトリにコピー&ペーストしてください。


## 2. 接続先アドネットワークSDKのインストール

接続先アドネットワークSDKについては、下記ページよりダウンロード可能です。  
https://github.com/AdGeneration/VAMP-Android-SDK/releases

以下の手順でAndroid Studioに追加してください。

### UnityAds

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

### maio

maio.jarをlibsフォルダに置く。  

### AppLovin

applovin-sdk-[Version].jarをlibsフォルダに置く。

### RTB

adgplayer-[Version].jarをlibsフォルダに置く。


## 3. AndroidManifest.xmlの設定

AndroidManifest.xmlに、以下のようにActivityとpermissionの設定を追加します。

### AdGeneration(VAMP)

```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

### 接続先アドネットワーク

#### UnityAds

新たに追加するpermissionはありません。

#### maio

```
<activity
  android:name="jp.maio.sdk.android.AdFullscreenActivity"
  android:label="maiosdk"
  android:configChanges="orientation|screenLayout|screenSize|smallestScreenSize"
  android:hardwareAccelerated="true"
  android:theme="@android:style/Theme.NoTitleBar.Fullscreen" >
  <intent-filter>
    <data android:scheme="jp.maio.sdk.android"/>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
  </intent-filter>
</activity>
```

#### AppLovin

```
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

```
<activity android:name="com.applovin.adview.AppLovinInterstitialActivity" />
<activity android:name="com.applovin.adview.AppLovinConfirmationActivity" />
```

#### RTB

```
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" />
```

```
<activity android:name="com.appvador.ads.reward.RewardAdActivity" android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize" />
```

## 4. VAMPクラスの実装

### 実装例

■MainActivity
```
import jp.supership.vamp.VAMP;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // テストモード設定（収益が発生しないテスト広告を表示する設定）
        // ＜対象：AppLovin,Maio,UnityAds＞
        // リリースする際は必ずコメントアウトしてください
        VAMP.setTestMode(true);

        // デバッグモード設定（デバッグモードで実行する）
        // ＜対象：AppVador,AppLovin,UnityAds＞
        VAMP.setDebugMode(true);

        // VAMP AD
        Button vamp_ad = (Button) findViewById(R.id.button_vamp_ad);
        vamp_ad.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                startActivity(new Intent(MainActivity.this, VAMPAdActivity.class));
            }
        });

        // 端末情報表示
        Button info = (Button) findViewById(R.id.button_info);
        info.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                startActivity(new Intent(MainActivity.this, InfoActivity.class));
            }
        });

        // APP & VAMP SDK version
        StringBuffer buffer = new StringBuffer();
        PackageManager pm = getPackageManager();
        try {
            PackageInfo p_info = pm.getPackageInfo(getPackageName(), PackageManager.GET_ACTIVITIES);
            buffer.append("APP v");
            buffer.append(p_info.versionName);
            buffer.append(" / ");
        } catch (PackageManager.NameNotFoundException e) {
        }
        buffer.append("SDK ");
        buffer.append(VAMP.SDKVersion());
        TextView sdk_version = (TextView) findViewById(R.id.sdk_version);
        sdk_version.setText(buffer.toString());

        // アドネットワークSDK 初期化メディエーション
        // initializeAdnwSDKを使う場合は、初期化が終わる前にAD画面へ遷移してloadしないようご注意ください。
        // ├ ステータス設定。デフォルトAUTO
        //    VAMPInitializeState.AUTO	接続環境によって、WEIGHTとALL設定を自動的に切り替える（Wi-Fi:ALL、キャリア回線:WEIGHT）
        //    VAMPInitializeState.WEIGHT	配信比率が高いものをひとつ初期化する
        //    VAMPInitializeState.ALL	全アドネットワークを初期化する
        // └ アドネットワークのSDKを初期化する間隔（秒数）
        //   duration:秒単位で指定する。最小4秒、最大60秒。デフォルトは10秒。（対象:AppLovin、maio、UnityAds）
        VAMP.initializeAdnwSDK(this, VAMPAdActivity.VAMP_AD_ID);     // デフォルト用
//        VAMP.initializeAdnwSDK(this, VAMPAdActivity.VAMP_AD_ID, VAMP.VAMPInitializeState.AUTO, 10);  // カスタム用
    }

}
```

■Activity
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
        vamp.setVAMPListener(new AdListener());     // VAMPListenerをセット
        vamp.setAdvancedListner(new AdvListener()); // AdvancedListnerをセット

        // load button
        Button load = (Button) findViewById(R.id.button_load);
        load.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                addLog("click load button.");
                if (!vamp.isReady()) {
                    // 再生する動画を準備する
                    vamp.load();
                } else {
                    addLog("already loaded.");
                    showButton.setEnabled(true);
                }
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
                    // 動画を再生する
                    vamp.show();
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
            // 動画表示の準備完了
            addLog("onReceive(" + adnwName + ")");
            showButton.setEnabled(true);
        }

        @Override
        public void onFail(String placementId, VAMPError error) {
            // 動画準備or表示失敗
            addLog("onFail() " + error);
            showButton.setEnabled(false);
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
Google Advertising IDを利用するにはEclipse上でのGoogle Play Servicesの導入が必須となります。

導入方法は下記リンク先をご参照ください。  
[Google Play Serivicesの設定](https://developers.google.com/android/guides/setup#add_google_play_services_to_your_project)

## 6. proguardの設定

SDKを導入したアプリを難読化する際は以下の設定値をproguardの設定ファイルに追加してください。  
難読化後の表示確認も必ず行ってください。

#### AdGeneration(VAMP)

```
-keepclasseswithmembers class jp.supership.vamp.** { *; }
```

#### 連携先アドネットワーク

##### UnityAds

```
-keep class com.unity3d.ads.android.** {*;}
```

##### maio

```
-keep class jp.maio.sdk.android.** {*;}
```

##### RTB

```
-keep class com.appvador.** {*;}
```

### 7. テストモード

テストモードをONにすることで、テスト広告による表示確認が可能です。  
RTB案件は配信されません。  
（アプリをリリースするときは必ず本コードは削除してください）
AppLovin、maio、UnityAdsが対象です。
```
vamp.setTestMode(true);
```

### 8. デバッグモード
デバッグモードをONにすることで、logcatでデバッグレベルのログを確認することが可能になります。  
同時に、アドネットワーク各社のSDKデバッグモードも連携してONにすることができます。  
連携対象はAppLovin、UnityAdsです。

```
vamp.setDebugMode(true);
```

### 9. 注意事項