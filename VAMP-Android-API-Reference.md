Version： v3.0.3

対応OS： Android4.3以降

# API Reference
- VAMP Class
    - Methods
        - [VAMP.setTestMode](#vampsettestmode)
        - [VAMP.isTestMode](#vampistestmode)
        - [VAMP.setDebugMode](#vampsetdebugmode)
        - [VAMP.isDebugMode](#vampisdebugmode)
        - [VAMP.isEUAccess](#vampiseuaccess)
        - [VAMP.SDKVersion](#vampsdkversion)
        - [VAMP.SupportedOSVersion](#vampsupportedosversion)
        - [VAMP.isSupportedOSVersion](#vampissupportedosversion)
        - [VAMP.initializeAdnwSDK](#vampinitializeadnwsdk)
        - [VAMP.getVampInstance](#vampgetvampinstance)
        - [VAMP.setMediationTimeout](#vampsetmediationtimeout)
        - [VAMP.setTargeting](#vampsettargeting)
        - [VAMPTargeting.setGender](#vamptargetingsetgender)
        - [VAMPTargeting.setBirthday](#vamptargetingsetbirthday)
        - [VAMP.getCountryCode](#vampgetcountrycode)
        - [setVAMPListener](#setvamplistener)
        - [setAdvancedListener](#setadvancedlistener)
        - [load](#load)
        - [preload](#preload)
        - [isReady](#isready)
        - [show](#show)
        - [clearLoaded (deprecated)](#clearloadeddeprecated)
- VAMP Interface
    - Callback Methods
        - [onComplete](#oncomplete)
        - [onClose](#onclose)
        - [onFail (deprecated)](#onfaildeprecated)
        - [onFailedToLoad](#onfailedtoload)
        - [onFailedToShow](#onfailedtoshow)
        - [onExpired](#onexpired)
        - [onReceive](#onreceive)
    - Advanced Listener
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
各アドネットワークのテストモードと連動します。  
対象: AdMob,、AppLovin、maio、nend（manifestに記載が必要）、UnityAds、Mintegral  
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
各アドネットワークのデバッグモードと連動します。  
対象: RTB、AppLovin、nend（manifestに追記が必要）、Tapjoy、UnityAds、Mintegral  
デフォルト（設定していない場合）はfalse。
***

#### VAMP.isDebugMode
~~~java
public static boolean isDebugMode()
~~~
デバッグモードが設定されているか確認できます。
***

#### VAMP.isEUAccess
~~~java
public static void isEUAccess(VAMPPrivacySettings.UserConsentListener listener)
~~~
EU圏アクセス判定をします（trueならEU圏からのアクセス）。  
IPを元に以下の国からのアクセスかを判定します。  
ベルギーBE, ブルガリアBG, チェコCZ, デンマークDK,ドイツDE, エストニアEE, アイルランドIE, ギリシャGR, スペインES, フランスFR, クロアチアHR, イタリアIT, キプロスCY, ラトビアLV, リトアニアLT, ルクセンブルクLU, ハンガリーHU, マルタMT, オランダNL, オーストリアAT, ポーランドPL, ポルトガルPT, ルーマニアRO, スロベニアSI, スロバキアSK, フィンランドFI, スウェーデンSE, イギリスGB、アイスランドIS、リヒテンシュタインLI、ノルウエーNO、ギアナGF、ポリネシアPF、フランス領南方・南極地域TF、サン・マルタン（フランス領）MF、シント・マールテン（オランダ領）SX、イギリス領ヴァージン諸島VG、イギリス領インド洋地域IO  
※IPから国が判別できなかった場合もtrueに判定されます。
***

#### VAMP.SDKVersion
~~~java
public static String SDKVersion();
~~~
VAMPのSDKバージョンを取得します。例v1.0など
***

#### VAMP.SupportedOSVersion
~~~java
public static int SupportedOSVersion();
~~~
動画リワードが再生可能なOSの最低バージョンをAPIレベルで返却します。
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
アプリ起動時にアドネットワークのSDKを初期化します。  
duration:秒単位で指定します。最小4秒、最大60秒。デフォルトは10秒。  
（対象:AppLovin、maio、UnityAds、Vungle、Tapjoy）  
1アプリに複数枠ある場合、広告枠の数ぶんinitializeAdnwSDKを実行する必要はありません。  
1アプリにつき1回だけ実行してください。

#### VAMP.VAMPInitializeState
|コード|内容|
|---|---|
|AUTO|接続環境によって、WEIGHTとALL設定を自動的に切り替える<br>（Wi-Fi:ALL、キャリア回線:WEIGHT）|
|WEIGHT|配信比率が高いものをひとつ初期化する|
|ALL|全アドネットワークを初期化する|
|WIFIONLY|Wi-Fi接続時のみ全アドネットワークを初期化する<br>added on 2017-07-28 v1.2.1|
※デフォルトはAUTO。
***
　　
#### VAMP.getVampInstance
~~~java
public static VAMP getVampInstance(Activity activity, String placementId)
~~~
指定した広告枠IDのVAMPインスタンスを取得します。
***

#### VAMP.setMediationTimeout
~~~java
public static void setMediationTimeout(int timeout)
~~~
アドネットワーク側の広告取得をまつタイムアウト時間を設定します。  
秒単位で指定します。デフォルト15秒（5秒〜60秒の範囲で設定可能）。
***

#### VAMP.setTargeting
~~~java
public static void setTargeting(VAMPTargeting targeting)
~~~
アドネットワークSDKのユーザー属性ターゲティングを設定します。  
対応アドネットワーク：AdMob、nend（v4.0.3以降）、Mintegral

~~~java
VAMP.setTargeting(new VAMPTargeting()
    .setGender(VAMPTargeting.Gender.FEMALE)
    .setBirthday(new GregorianCalendar(1980, Calendar.DECEMBER, 20).getTime()));
~~~


##### VAMPTargeting.setGender
~~~java
public VAMPTargeting setGender(Gender gender)
~~~
ユーザーの性別を設定します。  
MALE：男性、FEMALE：女性、UNKNOWN：不明  

##### VAMPTargeting.setBirthday
~~~java
public VAMPTargeting setBirthday(Date birthday)
~~~
ユーザーの生年月日を設定します。  
***

#### VAMP.getCountryCode
~~~java
public static void getCountryCode(Activity activity, VAMPGetCountryCodeListener listener)
~~~
２文字の国コード（JP、USなど[ISO3166-1](https://ja.wikipedia.org/wiki/ISO_3166-1)）を取得します。  
IPから国を判別できなかった、リクエストがタイムアウトしたなど、正常に値が返せないケースは"99"を返却します。  
[UnityPluginで国判定するサンプル](https://gist.github.com/mukae-ss/9131fa350e09db77dbab247500c94750)  
※add on v1.2.3
***

#### setVAMPListener
~~~java
public void setVAMPListener(VAMPListener listener)
~~~
VAMPListenerをセットします。
***

#### setAdvancedListener
~~~java
public void setAdvancedListener(AdvancedListener listener)
~~~
AdvancedListenerをセットします。
***

#### load
~~~java
public void load()
~~~
広告の取得を開始します。  
※各アドネットワークに在庫の確認、動画ファイルやエンドカード素材のダウンロードなど  
※load実行中にも関わらず、重複実行しても無視されます。
***

#### preload
~~~java
public void preload()
~~~
新規追加 v3.0〜   
事前に広告を取得します。  
広告を取得するのに時間がかかるため（動画ファイル、プレイアブルのダウンロード）、  
事前に在庫を確保しておき、ユーザーに待ち時間無く広告を表示するための機能です。  
※loadとの違いとして、preloadを実行した結果（onLoadResult、onFailedToLoadなど）はリスナーで受け取ることはできません。
***

#### isReady
~~~java
public boolean isReady()
~~~
広告表示する準備が完了しているか確認します。  
showで広告を表示する直前に、loadが完了（onReceive通知）している状態を確認します。
***

#### show
~~~java
public boolean show()
~~~
広告を表示します。※動画が再生されます。
***

#### clearLoaded(deprecated)
~~~java
public void clearLoaded()
~~~
準備済みの広告をクリアし、再度loadを実行することが可能になります。  
~~clearLoadedを実行した後、再度loadをしなければshowはできません。~~  
※~~onFail()、onClose()、onExpired()を受け取ると、loadが可能になります。~~  
※ v3.0以降では、クリアせずに再load可能になったので廃止（deprecated）。
***
　　
## VAMPListener
#### onComplete
~~~java
void onComplete(String placementId, String adnwName);
~~~
インセンティブ付与OK。  
※ユーザが途中で再生をスキップしたり、動画視聴をキャンセルすると発生しません。  
※アドネットワークによって発生タイミングが異なります。  
通常は動画再生が完了したタイミングで発生しますが、  
エンドカードを閉じた時に発生するのはAppLovin、UnityAds、Vungle、Mintegralです。
***

#### onClose
~~~java
void onClose(String placementId, String adnwName);
~~~
広告（動画プレーヤー、またはエンドカード）が閉じられと通知します。  
※ユーザキャンセルも含むので、インセンティブ付与はonCompleteで判定すること
***

#### onFail(deprecated)
~~~java
void onFail(String placementId, VAMPError error);
~~~
広告の表示に失敗すると通知されます。（全てのアドネットワークの在庫が無い、フリクエンシーキャップにかかるなど）  
v3.0でonFailedToLoadとonFailedToShowに変更されたので廃止予定。
***

#### onFailedToLoad
~~~java
void onFailedToLoad(String placementId, VAMPError error);
~~~
広告の取得に失敗すると通知されます。  
広告取得時のタイムアウトや、全てのアドネットワークの在庫が無い(フリクエンシーキャップ含む)。   
EU圏からのアクセスの場合（NO_ADNETWORK）が発生します。2018-05-23現在 ※将来変更するかもしれません
[[エラーコード一覧|VAMP-Android-API-Errors]]
***

#### onFailedToShow
~~~java
void onFailedToShow(String placementId, VAMPError error);
~~~
広告の表示に失敗すると通知されます。  
視聴完了する前にユーザーがキャンセルするなど。  
[[エラーコード一覧|VAMP-Android-API-Errors]]
***

#### onExpired
~~~java
void onExpired(String placementId);
~~~
load完了してから１時間経過すると、RTBが広告表示できても無効扱いになり、収益が発生しません。  
この通知を受け取ったらloadからやり直してください。
***

#### onReceive
~~~java
void onReceive(String placementId, String adnwName);
~~~
広告表示が可能になると通知されます。  
onReceiveは収益性より配信準備が早いものが優先されるので、  
収益性を重視する場合はonLoadResultのsuccessで表示判定してください。
***

## Advanced Listener
#### onLoadStart
~~~java
void onLoadStart(String placementId, String adnwName);
~~~
アドネットワークごとの広告取得が開始されたときに通知されます。
***

#### onLoadResult
~~~java
void onLoadResult(String placementId, boolean success
　　　　, String adnwName, String message);
~~~
アドネットワークごとの広告取得結果を通知します。（success,failedどちらも通知）  
~~この通知をもとにshowしないようご注意ください。~~  
~~showする判定は、onReceiveを受け取ったタイミングで判断ください。~~  
※v3.0以降はonLoadResultのsuccessで表示判断可能
