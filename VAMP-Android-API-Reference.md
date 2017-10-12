Version： v1.3.0

対応OS： Android4.1以降

# API Reference
- VAMP Class
    - Methods
        - [VAMP.setTestMode](#vampsettestmode)
        - [VAMP.isTestMode](#vampistestmode)
        - [VAMP.setDebugMode](#vampsetdebugmode)
        - [VAMP.isDebugMode](#vampisdebugmode)
        - [VAMP.SDKVersion](#vampsdkversion)
        - [VAMP.SupportedOSVersion](#vampsupportedosversion)
        - [VAMP.isSupportedOSVersion](#vampissupportedosversion)
        - [VAMP.initializeAdnwSDK](#vampinitializeadnwsdk)
        - [VAMP.getVampInstance](#vampgetvampinstance)
        - [VAMP.setMediationTimeout](#vampsetmediationtimeout)
        - [VAMP.getCountryCode](#vampgetcountrycode)
        - [setVAMPListener](#setvamplistener)
        - [load](#load)
        - [isReady](#isready)
        - [show](#show)
        - [clearLoaded](#clearloaded)
- VAMP Interface
    - Callback Methods
        - [onReceive](#onreceive)
        - [onComplete](#oncomplete)
        - [onClose](#onclose)
        - [onFail](#onfail)
        - [onExpired](#onexpired)
- Advanced Listner
    - [onLoadStart](#onloadstart)
    - [onLoadResult](#onloadresult)

## VAMP class

### VAMP Methods
#### VAMP.setTestMode
~~~java
public static void setTestMode(boolean testMode)
~~~
収益が発生しないテスト広告が配信されるようになります。

ストアに申請する際は**コメントアウト**か**false**に設定してください。

各アドネットワークのテストモードと連動します。（対象:AppLovin、maio、nend、UnityAds）

在庫切れにはなりませんが、UnityAdsのみフリクエンシーキャップが掛かります。

デフォルト（設定していない場合）はfalse。RTB案件は配信されません。
***

#### VAMP.isTestMode
~~~java
public static boolean isTestMode();
~~~
テストモードに設定されているか確認できます。
***

#### VAMP.setDebugMode
~~~java
public static void setDebugMode(boolean debugMode)
~~~
ログを詳細に出力するデバッグモードを設定します。

各アドネットワークのデバッグモードと連動します。（対象:AppLovin、nend、Tapjoy、UnityAds）

デフォルト（設定していない場合）はfalse。
***

#### VAMP.isDebugMode
~~~java
public static boolean isDebugMode()
~~~
デバッグモードが設定されているか確認できます。
***

#### VAMP.SDKVersion
~~~java
public static String SDKVersion();
~~~
VAMPのSDKバージョン取得。例v1.0など
***

#### VAMP.SupportedOSVersion
~~~java
public static int SupportedOSVersion();
~~~
動画リワードが再生可能なOSの最低バージョンをAPIレベルで返却。
***

#### VAMP.isSupportedOSVersion
~~~java
public static boolean isSupportedOSVersion()
~~~
サポート対象OSか確認できます。  
※ add on v1.2.3  
***

#### VAMP.initializeAdnwSDK
~~~java
public static void initializeAdnwSDK(Activity activity, String placementId);
~~~
~~~java
public static void initializeAdnwSDK(Activity activity, String placementId
　　, VAMPInitializeState state, int duration);
~~~
アプリ起動時にアドネットワークのSDKを初期化する。

duration:秒単位で指定する。最小4秒、最大60秒。デフォルトは10秒。

（対象:AppLovin、maio、UnityAds）
#### VAMP.VAMPInitializeState
|コード|内容|
|---|---|
|AUTO|接続環境によって、WEIGHTとALL設定を自動的に切り替える（Wi-Fi:ALL、キャリア回線:WEIGHT）|
|WEIGHT|配信比率が高いものをひとつ初期化する|
|ALL|全アドネットワークを初期化する|
|WIFIONLY|Wi-Fi接続時のみ全アドネットワークを初期化する。added on 2017-07-28 v1.2.1|
※デフォルトはAUTO。
***

#### VAMP.getVampInstance
~~~java
public static VAMP getVampInstance(Activity activity, String placementId)
~~~
指定した広告枠IDのVAMPインスタンスを取得する。
***

#### VAMP.setMediationTimeout
~~~java
public static void setMediationTimeout(int timeout)
~~~
アドネットワーク側の広告取得を待つタイムアウト時間を設定する。  
秒単位で指定する。最小5秒、最大60秒。デフォルトは15秒。  
***

#### VAMP.getCountryCode
~~~java
public static void getCountryCode(Activity activity, VAMPGetCountryCodeListener listener)
~~~
２文字の国コード（JP、USなど）を取得する。  
IPから国を判別できなかった、リクエストがタイムアウトしたなど、正常に値が返せないケースは"99"を返却。  
※ add on v1.2.3  
***

#### setVAMPListener
~~~java
public void setVAMPListener(VAMPListener listener)
~~~
リスナーをセットする。
***

#### load
~~~java
public void load()
~~~
再生する動画を準備する。  
※各アドネットワークに在庫の確認、動画ファイルやエンドカード素材のダウンロードなど  
※load実行中にも関わらず、loadを重複して実行しても無視されます
***

#### isReady
~~~java
public boolean isReady()
~~~
showで広告を表示する前に、load済みかどうかを確認するためのメソッド。
***

#### show
~~~java
public boolean show()
~~~
広告を表示します。※動画が再生されます。
***

#### clearLoaded
~~~java
public void clearLoaded()
~~~
準備済みの広告をクリアし、再度loadを実行することが可能になります。  
clearLoadedを実行した後、再度loadをしなければshowはできません。  
※onFail()、onClose()、onExpired()を受け取ると、loadが可能になります。
***

## VAMPListener
#### onReceive
~~~java
void onReceive(String placementId, String adnwName);  
~~~
広告表示が可能になると通知される（優先順位よりスピード優位）。
***

#### onComplete
~~~java
void onComplete(String placementId, String adnwName);  
~~~
動画再生が完了すると通知される。インセンティブを付与する判定基準となります。

※ユーザが途中で再生をスキップしたり、動画視聴をキャンセルすると発生しません。

アドネットワークによって発生タイミングが異なります。
***

#### onClose
~~~java
void onClose(String placementId, String adnwName);  
~~~
動画プレーヤー、エンドカードが閉じられる。

※ユーザキャンセルなども含むので、インセンティブ付与はonCompleteで判定すること
***

#### onFail
~~~java
void onFail(String placementId, VAMPError error);
~~~
広告が表示できない。（全てのアドネットワークの在庫が無い、フリクエンシーキャップにかかるなど）
#### VAMP.VAMPError
|コード|内容|
|---|---|
|NOT_SUPPORTED_OS_VERSION|サポート対象外のOSバージョンです|
|UNKNOWN|不明なエラー（起動元アプリと接続できなくなった場合など）|
|SERVER_ERROR|サーバー間通信エラー|
|NO_ADNETWORK|配信可能なアドネットワークがない|
|NEED_CONNECTION|通信不通|
|MEDIATION_TIMEOUT|タイムアウト|
|USER_CANCEL|ユーザ都合の途中終了|
|NO_ADSTOCK|広告在庫が無い。またはアドネットワーク側エラー。|
|ADNETWORK_ERROR|アドネットワーク側のエラー|
|SETTING_ERROR|設定エラー（パーミッション不足、GooglePlayServiceライブラリ不足など）|
|NOT_SUPPORTED_OS_VERSION|未対応のOSバージョンなので広告が表示できない|

#### onExpired
~~~java
void onExpired(String placementId);  
~~~
load完了してから１時間経過すると、RTBが広告表示できても無効扱いになってしまい収益が発生しません。

この通知を受け取ったらloadからやり直してください。
***

## Advanced Listner

#### onLoadStart
~~~java
void onLoadStart(String placementId, String adnwName);  
~~~
アドネットワークごとの広告取得が開始されたときに通知する。
***

#### onLoadResult
~~~java
void onLoadResult(String placementId, boolean success
　　　　, String adnwName, String message);
~~~
アドネットワークごとの広告取得結果を通知する。（success,failedどちらも通知）  
 この通知をもとにshowしないようご注意ください。showする判定は、onReceiveを受け取ったタイミングで判断ください。