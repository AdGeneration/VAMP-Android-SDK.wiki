Version： v3.1.1

対応OS： Android4.4以降

# API Reference
- [VAMP Class](#vamp-class)
    - Methods
        - [VAMP.setTestMode](#vampsettestmode)
        - [VAMP.isTestMode](#vampistestmode)
        - [VAMP.setDebugMode](#vampsetdebugmode)
        - [VAMP.isDebugMode](#vampisdebugmode)
        - [VAMP.isEUAccess](#vampiseuaccess)
        - [VAMP.SDKVersion](#vampsdkversion)
        - [VAMP.SupportedOSVersion](#vampsupportedosversion)
        - [VAMP.isSupportedOSVersion](#vampissupportedosversion)
        - [VAMP.initializeAdnwSDK (deprecated)](#vampinitializeadnwsdkdeprecated)
        - [VAMP.getVampInstance](#vampgetvampinstance)
        - [VAMP.setMediationTimeout](#vampsetmediationtimeout)
        - [VAMP.setTargeting](#vampsettargeting)
        - [VAMP.setUserConsent](#vampsetuserconsent)
        - [VAMP.setCoppaChildDirected](#vampsetcoppachilddirected)
        - [VAMP.isCoppaChildDirected](#vampiscoppachilddirected)
        - [VAMP.setFrequencyCap](#vampsetfrequencycap)
        - [VAMP.clearFrequencyCap](#vampclearfrequencycap)
        - [VAMP.resetFrequencyCap](#vampresetfrequencycap)
        - [VAMP.resetFrequencyCapAll](#vampresetfrequencycapall)
        - [VAMP.isFrequencyCapped](#vampisfrequencycapped)
        - [VAMP.getFrequencyCappedStatus](#vampgetfrequencycappedstatus)
        - [VAMP.getCountryCode](#vampgetcountrycode)
        - [setVAMPListener](#setvamplistener)
        - [setAdvancedListener](#setadvancedlistener)
        - [load](#load)
        - [preload](#preload)
        - [isReady](#isready)
        - [show](#show)
        - [clearLoaded (deprecated)](#clearloadeddeprecated)
    - Enumerations
        - [VAMP.VAMPInitializeState](#vampvampinitializestate)
- Enumerations
    - [VAMPError](#vamperror)
- [VAMPListener Interface](#vamplistener-interface)
    - Callback Methods
        - [onComplete](#oncomplete)
        - [onClose](#onclose)
        - [onFail (deprecated)](#onfaildeprecated)
        - [onFailedToLoad](#onfailedtoload)
        - [onFailedToShow](#onfailedtoshow)
        - [onExpired](#onexpired)
        - [onReceive](#onreceive)
- [AdvancedListener Interface](#advancedlistener-interface)
    - Callback Methods
        - [onLoadStart](#onloadstart)
        - [onLoadResult](#onloadresult)
- [VAMPGetCountryCodeListener Interface](#vampgetcountrycodelistener-interface)
    - Methods
        - [onCountryCode](#oncountrycode)
- [VAMPTargeting Class](#vamptargeting-class)
    -  Methods
        - [setGender](#setgender)
        - [getGender](#getgender)
        - [setBirthday](#setbirthday)
        - [getBirthday](#getbirthday)
    - Enumerations
        - [Gender](#gender)
- [VAMPPrivacySettings Class](#vampprivacysettings-class)
    - [UserConsentListener Interface](#userconsentlistener-interface)
        - Callback Methods
            - [onRequired](#onrequired)
        - Enumerations
            - [ConsentStatus](#consentstatus)
- [VAMPConfiguration Class](#vampconfiguration-class)
    - Methods
        - [VAMPConfiguration.getInstance](#vampconfigurationgetinstance)
        - [isPlayerCancelable](#isplayercancelable)
        - [setPlayerCancelable](#setplayercancelable)
        - [getPlayerAlertTitleText](#getplayeralerttitletext)
        - [setPlayerAlertTitleText](#setplayeralerttitletext)
        - [getPlayerAlertBodyText](#getplayeralertbodytext)
        - [setPlayerAlertBodyText](#setplayeralertbodytext)
        - [getPlayerAlertCloseButtonText](#getplayeralertclosebuttontext)
        - [setPlayerAlertCloseButtonText](#setplayeralertclosebuttontext)
        - [getPlayerAlertContinueButtonText](#getplayeralertcontinuebuttontext)
        - [setPlayerAlertContinueButtonText](#setplayeralertcontinuebuttontext)
- [VAMPFrequencyCappedStatus Class](#vampfrequencycappedstatus-class)
    - Methods
        - [isCapped](#iscapped)
        - [getImpressions](#getimpressions)
        - [getImpressionLimit](#getimpressionlimit)
        - [getTimeLimit](#gettimelimit)
        - [getRemainingTime](#getremainingtime)

## VAMP Class
### VAMP Methods
#### VAMP.setTestMode
~~~java
public static void setTestMode(boolean testMode)
~~~
収益が発生しないテスト広告が配信されるようになります。  
ストアに申請する際は**コメントアウト**か**false**に設定してください。  
各アドネットワークのテストモードと連動します。  
対象: AdMob,、AppLovin、maio、nend（manifestに記載が必要）、UnityAds、Mintegral、MoPub, FAN  
デフォルト（設定していない場合）は**false**。RTB案件は配信されません。  

##### パラメーター
|名前|説明|
|---|---|
|testMode|テストモードを有効にするかどうか|

***

#### VAMP.isTestMode
~~~java
public static boolean isTestMode();
~~~
テストモードが設定されているか確認できます。

##### 戻り値
テストモードが有効の場合は**true**、無効の場合は**false**
***

#### VAMP.setDebugMode
~~~java
public static void setDebugMode(boolean debugMode)
~~~
ログを詳細に出力するデバッグモードを設定します。  
各アドネットワークのデバッグモードと連動します。  
対象: RTB、AppLovin、nend（manifestに追記が必要）、Tapjoy、UnityAds、Mintegral、MoPub, FAN  
デフォルト（設定していない場合）はfalse。

##### パラメーター
|名前|説明|
|---|---|
|debugMode|デバッグモードを有効にするかどうか|
***

#### VAMP.isDebugMode
~~~java
public static boolean isDebugMode()
~~~
デバッグモードが設定されているか確認できます。

##### 戻り値
デバッグモードが有効の場合は**true**、無効の場合は**false**
***

#### VAMP.isEUAccess
~~~java
public static void isEUAccess(VAMPPrivacySettings.UserConsentListener listener)
~~~
EU圏アクセス判定をします（trueならEU圏からのアクセス）。  
IPを元に以下の国からのアクセスかを判定します。  
ベルギーBE, ブルガリアBG, チェコCZ, デンマークDK,ドイツDE, エストニアEE, アイルランドIE, ギリシャGR, スペインES, フランスFR, クロアチアHR, イタリアIT, キプロスCY, ラトビアLV, リトアニアLT, ルクセンブルクLU, ハンガリーHU, マルタMT, オランダNL, オーストリアAT, ポーランドPL, ポルトガルPT, ルーマニアRO, スロベニアSI, スロバキアSK, フィンランドFI, スウェーデンSE, イギリスGB、アイスランドIS、リヒテンシュタインLI、ノルウエーNO、ギアナGF、ポリネシアPF、フランス領南方・南極地域TF、サン・マルタン（フランス領）MF、シント・マールテン（オランダ領）SX、イギリス領ヴァージン諸島VG、イギリス領インド洋地域IO  
※IPから国が判別できなかった場合もtrueに判定されます。

##### パラメーター
|名前|説明|
|---|---|
|listener|[UserConsentListener](#userconsentlistener-interface)リスナー|
***

#### VAMP.SDKVersion
~~~java
public static String SDKVersion();
~~~
VAMPのSDKバージョンを取得します。例v1.0など

##### 戻り値
VAMPのSDKバージョン
***

#### VAMP.SupportedOSVersion
~~~java
public static int SupportedOSVersion();
~~~
動画リワードが再生可能なOSの最低バージョンをAPIレベルで返却します。

##### 戻り値
動画リワードが再生可能なOSの最低バージョン
***

#### VAMP.isSupportedOSVersion
~~~java
public static boolean isSupportedOSVersion()
~~~
サポート対象OSか確認できます。
※ add on v1.2.3

##### 戻り値
サポート対象OSなら**true**、そうでなければ**false**
***

#### VAMP.initializeAdnwSDK(deprecated)
~~~java
public static void initializeAdnwSDK(Activity activity, String placementId);
~~~
~~~java
public static void initializeAdnwSDK(Activity activity, String placementId
　　, VAMPInitializeState state, int duration);
~~~
アプリ起動時にアドネットワークのSDKを初期化します。  
（対象:AppLovin、maio、UnityAds、Vungle、Tapjoy、MoPub、nend）  
1アプリに複数の広告枠を利用中の場合でも、1回のみ実行してください。  
※ v3.0.6から非推奨です。事前に広告を読み込みたい場合は[preload](#preload)を実行してください。

##### パラメーター
|名前|説明|
|---|---|
|activity|アクティビティ|
|placementId|アドネットワークのSDKの初期化を行う広告枠ID|
|state|[VAMPInitializeState](#vampvampinitializestate)|
|duration|アドネットワークのSDKの初期化を行う時間(秒)。 最小4秒、最大60秒。デフォルトは10秒|
***
　　
#### VAMP.getVampInstance
~~~java
public static VAMP getVampInstance(Activity activity, String placementId)
~~~
指定した広告枠IDの[VAMP](#vamp-class)インスタンスを取得します。

##### パラメーター
|名前|説明|
|---|---|
|activity|アクティビティ|
|placementId|広告枠ID|

##### 戻り値
指定した広告枠IDの[VAMP](#vamp-class)インスタンス
***

#### VAMP.setMediationTimeout
~~~java
public static void setMediationTimeout(int timeout)
~~~
アドネットワーク側の広告取得を待つタイムアウト時間を設定します。  

##### パラメーター
|名前|説明|
|---|---|
|timeout|アドネットワーク側の広告取得を待つタイムアウト時間(秒)。デフォルト15秒（5秒〜60秒の範囲で設定可能）|
***

#### VAMP.setTargeting
~~~java
public static void setTargeting(VAMPTargeting targeting)
~~~
アドネットワークSDKのユーザ属性ターゲティングを設定します。  
対応アドネットワーク：AdMob、nend（v4.0.3以降）、Mintegral

##### パラメーター
|名前|説明|
|---|---|
|targeting|ユーザ属性ターゲティングを設定するための[VAMPTargeting](#vamptargeting-class)インスタンス|

##### 使用例
~~~java
VAMP.setTargeting(new VAMPTargeting()
    .setGender(VAMPTargeting.Gender.FEMALE)
    .setBirthday(new GregorianCalendar(1980, Calendar.DECEMBER, 20).getTime()));
~~~
***

#### VAMP.setUserConsent
~~~java
public static void setUserConsent(VAMPPrivacySettings.ConsentStatus consentStatus)
~~~

ユーザの同意ステータスを設定します。

#### パラメーター
|名前|説明|
|---|---|
|consentStatus|同意ステータス([ConsentStatus](#consentstatus) 参照)|
***

#### VAMP.setCoppaChildDirected
~~~java
public static void setCoppaChildDirected(boolean childDirected)
~~~

COPPA対象ユーザであるかどうかを設定します。  
(COPPAならば米国のユーザで13歳未満かどうか)  
**true**に設定した場合はadvertisingIdを送りません。  
以下のアドネットワークの特定の年齢未満のアクセスかどうかを設定する機能と連動します。  
(AdMob、FAN、AppLovin、Tapjoy)  
  
#### パラメーター
|名前|説明|
|---|---|
|childDirected|特定の年齢未満のユーザかどうか|
***

#### VAMP.isCoppaChildDirected
~~~java
public static boolean isCoppaChildDirected()
~~~

[setCoppaChildDirected](#vampsetcoppachilddirected)で設定した値を取得します。  

#### 戻り値
[setCoppaChildDirected](#vampsetcoppachilddirected)で設定した値。

***
#### VAMP.setFrequencyCap
~~~java
public static void setFrequencyCap(String placementId, int impressions, int minutes)
~~~
特定の広告枠IDに対してフリークエンシーキャップの設定をします。  
impressionsで設定した回数視聴を行うとshowを呼んだ時に[onFailedToShow](#onfailedtoshow)でFREQUENCY_CAPPEDエラーが通知されます。  
minutesは制限時間です。キャップ解除後最初の視聴からこの時間経過すると視聴回数がリセットされ、キャップにかかっていた場合はキャップが解除されます。  
一度設定済みの場合には設定を上書きしません。  
ここで設定した値はアプリ再起動後も保持され続けるため、値を書き換えたい場合は[clearFrequencyCap](#vampclearfrequencycap)を呼んでからsetFrequencyCapを呼んでください。  

##### パラメーター
|名前|説明|
|---|---|
|placementId|フリークエンシーキャップを設定する広告枠ID|
|impressions|視聴制限回数(1以上の値で設定可能) |
|minutes|次に視聴回数がリセットされるまでの制限時間(分)。(1分〜1440分の間で設定可能)|

***

#### VAMP.clearFrequencyCap
~~~java
public static void clearFrequencyCap(String placementId)
~~~
フリークエンシーキャップ機能が有効なとき、特定の広告枠IDの現在の視聴回数をリセットします。  
[setFrequencyCap](#vampsetfrequencycap)でフリークエンシーキャップの設定をしており、キャップにかかった場合はこのメソッドを呼ぶことでキャップを解除できます。  
値を書き換えたい場合はこのメソッドを呼んでから[setFrequencyCap](#vampsetfrequencycap)を呼んでください。

##### パラメーター
|名前|説明|
|---|---|
|placementId|視聴回数をリセットする広告枠ID|
***

#### VAMP.resetFrequencyCap
~~~java
public static void resetFrequencyCap(Context context, String placementId)
~~~
特定の広告枠IDのフリークエンシーキャップ機能を無効にします。  
再度フリークエンシーキャップ機能を利用する場合は[setFrequencyCap](#vampsetfrequencycap)を呼んでください。

##### パラメーター
|名前|説明|
|---|---|
|context|Contextオブジェクト|
|placementId|フリークエンシーキャップ機能を無効にする広告枠ID|
***

#### VAMP.resetFrequencyCapAll
~~~java
public static void resetFrequencyCapAll(Context context)
~~~
全ての広告枠IDのフリークエンシーキャップ機能を無効にします。

##### パラメーター
|名前|説明|
|---|---|
|Context|Contextオブジェクト|
***

#### VAMP.isFrequencyCapped
~~~java
public boolean isFrequencyCapped(String placementId)
~~~
フリークエンシーキャップ機能が有効なとき、特定の広告枠IDにおいて現在キャップにかかっている状態かどうか確認することができます。  

##### パラメーター
|名前|説明|
|---|---|
|placementId|キャップにかかっているか確認する広告枠ID|

##### 戻り値
キャップにかかっている場合は**true**、かかっていなければ**false**
***

#### VAMP.getFrequencyCappedStatus
~~~java
public static VAMPFrequencyCappedStatus getFrequencyCappedStatus(String placementId)
~~~
特定の広告枠IDの現在のフリークエンシーキャップの状態([VAMPFrequencyCappedStatus](#vampfrequencycappedstatus-class))を取得します。

##### パラメーター
|名前|説明|
|---|---|
|placementId|フリークエンシーキャップの状態を取得する広告枠ID|

##### 戻り値
[VAMPFrequencyCappedStatus](#vampfrequencycappedstatus-class)インスタンス
***

#### VAMP.getCountryCode
~~~java
public static void getCountryCode(Activity activity, VAMPGetCountryCodeListener listener)
~~~
２文字の国コード（JP、USなど[ISO3166-1](https://ja.wikipedia.org/wiki/ISO_3166-1)）を取得します。  
IPから国を判別できなかった、リクエストがタイムアウトしたなど、正常に値が返せないケースは"99"を返却します。  
一度取得した国コードは端末内で12時間キャッシュします。  
[UnityPluginで国判定するサンプル](https://gist.github.com/mukae-ss/9131fa350e09db77dbab247500c94750)  
※add on v1.2.3

##### パラメーター
|名前|説明|
|---|---|
|activity|アクティビティ|
|listener|[VAMPGetCountryCodeListener](#vampgetcountrycodelistener-interface)リスナー|
***

#### setVAMPListener
~~~java
public void setVAMPListener(VAMPListener listener)
~~~
[VAMPListener](#vamplistener-interface)をセットします。


##### パラメーター
|名前|説明|
|---|---|
|listener|[VAMPListener](#vamplistener-interface)リスナー|
***

#### setAdvancedListener
~~~java
public void setAdvancedListener(AdvancedListener listener)
~~~
[AdvancedListener](#advancedlistener-interface)をセットします。

##### パラメーター
|名前|説明|
|---|---|
|listener|[AdvancedListener](#advancedlistener-interface)リスナー|

***

#### load
~~~java
public void load()
~~~
広告の取得を開始します。  
※各アドネットワークに在庫の確認、動画ファイルやエンドカード素材のダウンロードなど  
※load実行中に重複実行しても無視されます。
***

#### preload
~~~java
public void preload()
~~~
新規追加 v3.0〜   
事前に広告を取得します。  
広告を取得するのに時間がかかるため（動画ファイル、プレイアブルのダウンロード）、  
事前に在庫を確保しておき、ユーザを待たせることなく広告を表示するための機能です。  
※[load](#load)との違いとして、preloadを実行した結果（[onLoadResult](#onloadresult)、[onFailedToLoad](#onfailedtoload)など）はリスナーで受け取ることはできません。
***

#### isReady
~~~java
public boolean isReady()
~~~
広告表示する準備が完了しているか確認します。  
showで広告を表示する直前に、[load](#load)が完了（[onReceive](#onreceive)通知）している状態を確認します。

##### 戻り値
広告を表示する準備が完了していれば**true**、そうでなければ**false**
***

#### show
~~~java
public boolean show()
~~~
広告を表示します。※動画が再生されます。

##### 戻り値
広告の表示に成功すれば**true**、失敗すれば**false**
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
### Enumerations
#### VAMP.VAMPInitializeState
|コード|説明|
|---|---|
|AUTO|接続環境によって、WEIGHTとALL設定を自動的に切り替える<br>（Wi-Fi:ALL、キャリア回線:WEIGHT）|
|WEIGHT|配信比率が高いものをひとつ初期化する|
|ALL|全アドネットワークを初期化する|
|WIFIONLY|Wi-Fi接続時のみ全アドネットワークを初期化する<br>added on 2017-07-28 v1.2.1|
※デフォルトはAUTO。
***

## Enumerations
#### VAMPError
[[エラーコード一覧|VAMP-Android-API-Errors]]

***
## VAMPListener Interface
### Callback Methods
#### onComplete
~~~java
void onComplete(String placementId, String adnwName);
~~~
インセンティブ付与が可能になると通知されます。  
※ユーザが途中で再生をスキップしたり、動画視聴をキャンセルすると発生しません。    
※アドネットワークによって発生タイミングが異なります。  
通常は動画再生が完了したタイミングで発生しますが、  
AppLovin、UnityAds、Vungle、Mintegralのみエンドカードを閉じたタイミングで発生します。  

##### パラメーター
|名前|説明|
|---|---|
|placementId|広告枠ID|
|adnwName|アドネットワーク名|
***

#### onClose
~~~java
void onClose(String placementId, String adnwName);
~~~
広告（動画プレーヤー、またはエンドカード）が閉じられと通知します。  
※ユーザキャンセルも含むので、インセンティブ付与は[onComplete](#oncomplete)で判定すること

##### パラメーター
|名前|説明|
|---|---|
|placementId|広告枠ID|
|adnwName|アドネットワーク名|
***

#### onFail(deprecated)
~~~java
void onFail(String placementId, VAMPError error);
~~~
広告の表示に失敗すると通知されます（全てのアドネットワークの在庫がない、フリクエンシーキャップにかかるなど）。  
v3.0で[onFailedToLoad](#onfailedtoload)と[onFailedToShow](#onfailedtoshow)に変更されたので廃止予定。

##### パラメーター
|名前|説明|
|---|---|
|placementId|広告枠ID|
|error|[VAMPError](https://github.com/AdGeneration/VAMP-Android-SDK/wiki/VAMP-Android-API-Errors)|
***

#### onFailedToLoad
~~~java
void onFailedToLoad(String placementId, VAMPError error);
~~~
広告の取得に失敗すると通知されます。  
広告取得時のタイムアウトや、全てのアドネットワークの在庫がない(フリクエンシーキャップ含む)場合など。     
EU圏からのアクセスの場合（NO_ADNETWORK）が発生します。2018-05-23現在 ※将来変更するかもしれません

##### パラメーター
|名前|説明|
|---|---|
|placementId|広告枠ID|
|error|[VAMPError](https://github.com/AdGeneration/VAMP-Android-SDK/wiki/VAMP-Android-API-Errors)|
***

#### onFailedToShow
~~~java
void onFailedToShow(String placementId, VAMPError error);
~~~
広告の表示に失敗すると通知されます。  
視聴完了する前にユーザーがキャンセルするなど。  

##### パラメーター
|名前|説明|
|---|---|
|placementId|広告枠ID|
|error|[VAMPError](https://github.com/AdGeneration/VAMP-Android-SDK/wiki/VAMP-Android-API-Errors)|
***

#### onExpired
~~~java
void onExpired(String placementId);
~~~
RTBはload完了してから１時間経過すると、広告表示ができても無効扱いとなり、収益が発生しません。  
この通知を受け取ったら[load](#load)からやり直してください。  
通知を受け取ってから[isReady](#isready)を実行するとfalseが返却されます。  
通知を受け取ってから[show](#show)を実行すると、[onFailedToShow](#onfailedtoshow)のNOT_LOADED_ADが返却されます。

##### パラメーター
|名前|説明|
|---|---|
|placementId|広告枠ID|
***

#### onReceive
~~~java
void onReceive(String placementId, String adnwName);
~~~
広告表示が可能になると通知されます。  
onReceiveは収益性より配信準備が早いものが優先されるので、  
収益性を重視する場合は[onLoadResult](#onloadresult)のsuccessで表示判定してください。

##### パラメーター
|名前|説明|
|---|---|
|placementId|広告枠ID|
|adnwName|アドネットワーク名|
***

## AdvancedListener Interface
### Callback Methods
#### onLoadStart
~~~java
void onLoadStart(String placementId, String adnwName);
~~~
アドネットワークごとの広告取得が開始されたときに通知されます。

##### パラメーター
|名前|説明|
|---|---|
|placementId|広告枠ID|
|adnwName|アドネットワーク名|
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

##### パラメーター
|名前|説明|
|---|---|
|placementId|広告枠ID|
|success|loadに成功したかどうか|
|adnwName|アドネットワーク名|
|message|メッセージ|

***

## VAMPGetCountryCodeListener Interface

### Methods

#### onCountryCode
~~~java
void onCountryCode(String isoCode)
~~~
国コードを取得したときに通知します。

##### パラメーター
|名前|説明|
|---|---|
|isoCode|２文字の国コード（JP、USなど[ISO3166-1](https://ja.wikipedia.org/wiki/ISO_3166-1)）|
***

## VAMPTargeting Class

### Methods

***
#### setGender
~~~java
public VAMPTargeting setGender(Gender gender)
~~~
ユーザの性別を設定します。  

##### パラメーター
|名前|説明|
|---|---|
|gender|設定する性別([Gender](#gender))|

##### 戻り値
[VAMPTargeting](#vamptargeting-class)インスタンス
***

#### setBirthday
~~~java
public VAMPTargeting setBirthday(Date birthday)
~~~
ユーザの生年月日を設定します。

##### パラメーター
|名前|説明|
|---|---|
|birthday|設定する誕生日|

##### 戻り値
[VAMPTargeting](#vamptargeting-class)インスタンス

***
### Enumerations

#### Gender
|名前|説明|
|---|---|
|UNKNOWN|不明|
|MALE|男性|
|FEMALE|女性|
***

## VAMPPrivacySettings Class

## UserConsentListener Interface

### Callback Methods

#### onRequired
~~~java
void onRequired(boolean isRequired)
~~~
EU圏からのアクセスかどうかを通知します
##### パラメーター
|名前|説明|
|---|---|
|isRequired|EU圏からのアクセスならば**true**、そうでなければ**false**|
***

### Enumerations

#### ConsentStatus
ユーザの同意ステータスを定義します
|名前|説明|
|---|---|
|UNKNOWN|不明|
|ACCEPTED|ユーザの同意がある場合|
|DENIED|ユーザが拒否した場合|
***

## VAMPConfiguration Class

### VAMPConfiguration Methods

#### VAMPConfiguration.getInstance
~~~java
public static VAMPConfiguration getInstance()
~~~
[VAMPConfiguration](#vampconfiguration-class)インスタンスを取得します。

##### 戻り値
[VAMPConfiguration](#vampconfiguration-class)インスタンス
***

#### isPlayerCancelable
~~~java
public boolean isPlayerCancelable()
~~~
動画再生中にキャンセルが可能かを確認します。  
※この機能はAdMob、Vungle、RTB/APCのみ有効

##### 戻り値
動画再生中にキャンセルが可能なら**true**、そうでないなら**false**
***

#### setPlayerCancelable
~~~java
public void setPlayerCancelable(boolean playerCancelable)
~~~
動画再生中にキャンセルを可能にするかどうかを設定します。  
※この機能はVungle、RTB/APCのみ有効

##### パラメーター
|名前|説明|
|---|---|
|playerCancelable|動画再生中にキャンセルを可能にするかどうか|
***

#### getPlayerAlertTitleText
~~~java
public String getPlayerAlertTitleText()
~~~
キャンセル機能が有効の時に表示するアラートダイアログのタイトルを返却します。  
※この機能はVungle、RTB/APCのみ有効

##### 戻り値
キャンセル機能が有効の時に表示するアラートダイアログのタイトル
***

#### setPlayerAlertTitleText
~~~java
public void setPlayerAlertTitleText(String title)
~~~
キャンセル機能が有効の時に表示するアラートダイアログのタイトルを設定します。  
※この機能はVungle、RTB/APCのみ有効

##### パラメーター
|名前|説明|
|---|---|
|title|キャンセル機能が有効の時に表示するアラートダイアログのタイトル|
***

#### getPlayerAlertBodyText
~~~java
public String getPlayerAlertBodyText()
~~~
キャンセル機能が有効の時に表示するアラートダイアログの本文を返却します。  
※この機能はVungle、RTB/APCのみ有効

##### 戻り値
キャンセル機能が有効の時に表示するアラートダイアログの本文
***

#### setPlayerAlertBodyText
~~~java
public void setPlayerAlertBodyText(String body)
~~~
キャンセル機能が有効の時に表示するアラートダイアログの本文を設定します。  
※この機能はVungle、RTB/APCのみ有効

##### パラメーター
|名前|説明|
|---|---|
|body|キャンセル機能が有効の時に表示するアラートダイアログの本文|
***

#### getPlayerAlertCloseButtonText
~~~java
public String getPlayerAlertCloseButtonText()
~~~
キャンセル機能が有効の時に表示する終了ボタンのテキストを返却します。  
※この機能はVungle、RTB/APCのみ有効

##### 戻り値
キャンセル機能が有効の時に表示する終了ボタンのテキスト
***

#### setPlayerAlertCloseButtonText
~~~java
public void setPlayerAlertCloseButtonText(String buttonText)
~~~
キャンセル機能が有効の時に表示する終了ボタンのテキストを設定します。  
※この機能はVungle、RTB/APCのみ有効

##### パラメーター
|名前|説明|
|---|---|
|buttonText|キャンセル機能が有効の時に表示する終了ボタンのテキスト|
***

#### getPlayerAlertContinueButtonText
~~~java
public String getPlayerAlertContinueButtonText()
~~~
キャンセル機能が有効の時に表示するアラートダイアログの継続視聴ボタンのテキストを返却します。  
※この機能はVungle、RTB/APCのみ有効

##### 戻り値
キャンセル機能が有効の時に表示する継続視聴ボタンのテキスト
***

#### setPlayerAlertContinueButtonText
~~~java
public void setPlayerAlertContinueButtonText(String buttonText)
~~~
キャンセル機能が有効の時に表示するアラートダイアログの継続視聴ボタンのテキストを設定します。  
※この機能はVungle、RTB/APCのみ有効

##### パラメーター
|名前|説明|
|---|---|
|buttonText|キャンセル機能が有効の時に表示するアラートダイアログの継続視聴ボタンのテキスト|
***

## VAMPFrequencyCappedStatus Class

### VAMPFrequencyCappedStatus Methods

#### isCapped
~~~java
public boolean isCapped()
~~~
キャップにかかっているかを取得します。

##### 戻り値
キャップにかかっていれば**true**、かかっていなければ**false**
***

#### getImpressions
~~~java
public int getImpressions()
~~~
フリークエンシーキャップ機能が有効である場合、現在の視聴回数を返却します。

##### 戻り値
現在の視聴回数
***

#### getImpressionLimit
~~~java
public int getImpressionLimit()
~~~
現在設定されているフリークエンシーキャップ機能のキャップがかかるまでの視聴制限回数を返却します。

##### 戻り値
設定されている視聴制限回数
***

#### getTimeLimit
~~~java
public int getTimeLimit()
~~~
現在設定されているフリークエンシーキャップ機能の視聴回数がリセットされるまでの時間を返却します。

##### 戻り値
視聴回数がリセットされるまでの時間
***

#### getRemainingTime
~~~java
public int getRemainingTime()
~~~
フリークエンシーキャップ機能が有効である場合、次に視聴回数がリセットされるまでの残り時間を返却します。

##### 戻り値
次に視聴回数がリセットされるまでの残り時間
***
