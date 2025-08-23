# A工程設計書



## 1. 目的と範囲

- YAIBAのCSV/JSONログを標準化し、後工程（グラフ・動画・UI）が共通して利用できるDataFrameに変換。

- 他工程の要求に応じて、必要なDataFrameや処理機能を提供する。

  

## 2. 成果物

- 標準スキーマ定義

- 前処理スクリプト仕様（秒粒度化、外れ値除去、参加,離脱判定）

- standard.parquet＋metadata.json 出力仕様書（検討中）

  

## 3. 入力仕様

- 匿名化フラグ(bool)

  YAIBAによるデータ解析処理でユーザー名を匿名化する場合にTrueを入力する。

  匿名化処理はYAIBAの標準機能を利用する。

  初期値はTrue。




- 秒粒度(int)

  positionに保持するデータのインターバル設定値。

  初期値は1秒、入力範囲は1~3600秒。



- ログファイル(str)

  ログファイルのPATH。

  必須引数。

  
  
  - VRChatログファイル（.txt, .log）
  
    参加,離脱ログ構造
  
    ```
    yyyy.mm.dd HH:MM:DD Debug - [Behaviour] OnPlayerJoinComplete 名前
    yyyy.mm.dd HH:MM:DD Debug - [Behaviour] OnPlayerLeft 名前
    ```
  
    座標ログ構造
    $$
    \begin{align*}
    
    L &= (x, y, z) \quad [\mathrm{meter}] \quad \text{位置} \\
    R &= (\theta, \phi, \rho) \quad [\mathrm{degree}] \quad \text{回転} \quad (0 \leqq \theta, \phi, \rho < 360) \\
    \Delta L &= (x, y, z) \quad [\mathrm{meter}] \quad \text{変位}\\
    &\theta : \text{ピッチ}, \, \phi : \text{ヨー}, \, \rho : \text{ロール}
    
    \end{align*}
    $$
  
    $$
    \begin{align*}
    
    \text{
    timestamp Debug - [Player Position]
    user\_id,
    user\_name}
    ,L_x
    ,L_y
    ,L_z
    ,R_\theta
    ,R_\phi
    ,R_\rho
    ,\Delta L_x
    ,\Delta L_y
    ,\Delta L_z
    ,\text{isVR}
    
    \end{align*}
    $$

    ```
    yyyy.mm.dd HH:MM:DD Debug - [Player Position]1,"名前",0,0,0,0,0,0,0,0,0,True
    ```

    ##### ※YAIBAによるVRChatログバージョン1.0.0のログ解釈に不具合有り。要修正。

  
  
  - YAIBA出力ログファイル（.csv）
  
    参加,離脱ログ構造
  
    ```
    なし（CSV出力をすると座標以外のデータが排除される）
    ```
  
    座標ログ構造
  
    ```
    timestamp,player_id,user_name,pseudo_user_name,location_x,location_y,location_z,rotation_1,rotation_2,rotation_3,location_dx,location_dy,location_dz,is_vr
    ```
  
      
  
  - YAIBA出力ログファイル（.json）
  
    参加,離脱ログ構造
  
    ```
    {"timestamp": 時刻, "user_name": "名前, "pseudo_user_name": "仮名", "type_id": "vrc/player_join"}
    {"timestamp": 時刻, "user_name": "名前", "pseudo_user_name": "仮名", "type_id": "vrc/player_left"}
    ```
  
    座標ログ構造
  
    ```
    {"timestamp": 時刻, "player_id": 番号, "user_name": "名前", "pseudo_user_name": "仮名", "location_x": X座標, "location_y": Y座標, "location_z": Z座標, "rotation_1": ピッチ, "rotation_2": ヨー, "rotation_3": ロール, "location_dx": X変位, "location_dy": Y変位, "location_dz": Z変位, "is_vr": VR or Desktop, "type_id": "yaiba/player_position"}
    ```



## 4.出力仕様

### Must仕様

座標データ / 参加, 離脱データ / 各種データを持ったオブジェクト（LogDataクラス）を返す。

※値はプライベートにし、getterによるアクセスに限定する。（値の書き換えを原則禁止とする）



- LogDataクラス

  後工程で用いるデータをすべて保持する。
  
  | インスタンス変数名 |             型             |           説明            |
  | :----------------: | :------------------------: | :-----------------------: |
  |      position      |      pandas.DataFrame      |        座標データ         |
  |     attendance     | Optional[pandas.DataFrame] |     参加, 離脱データ      |
  |        area        | Areaオブジェクト or float  | マップ境界データ(X, Y, Z) |
  |                    |                            |                           |
  |                    |                            |                           |
  |                    |                            |                           |
  
  CSVファイルを読み込んだ場合、参加,離脱データが存在しないのでNoneが入る。
  
  areaをpropertyで持つ場合は、x_min ~ z_maxまでをインスタンス変数としてLogDataに実装する。
  
  x_min ~ z_maxの詳細については「**4.出力仕様, Areaクラス or LogDataのproperty**」を確認のこと。
  
  ##### ※その他のデータについては、他工程からの要求に応じる形で追加する。



- position（座標データ / pandas.DataFrame）

  ユーザーの位置に関するデータをPandasで保持する。
  
  |  カラム名   |        型         |   単位   |             説明             |      データ例       |
  | :---------: | :---------------: | :------: | :--------------------------: | :-----------------: |
  |   second    | datetime.datetime | 秒(UTC)  |  ログデータが取得された時刻  | 2025-05-17 13:16:55 |
  |   user_id   |        int        |    -     | 各ユーザーに自動付与されるID |         148         |
  |  user_name  |        str        |    -     |        ユーザーの名前        |          -          |
  | location_x  |       float       | メートル |    ユーザーの位置(X座標)     |      -15.30132      |
  | location_y  |  Optional[float]  | メートル |    ユーザーの位置(Y座標)     |      1.038264       |
  | location_z  |       float       | メートル |    ユーザーの位置(Z座標)     |      5.293732       |
  | rotation_1  |       float       |    度    | ユーザーの視点位置(X:ピッチ) |      359.8868       |
  | rotation_2  |       float       |    度    |  ユーザーの視点位置(Y:ヨー)  |       358.99        |
  | rotation_3  |       float       |    度    | ユーザーの視点位置(Z:ロール) |      359.8888       |
  | location_dx |  Optional[float]  | メートル |  ユーザーの位置変化(X座標)   |     0.003905837     |
  | location_dy |  Optional[float]  | メートル |  ユーザーの位置変化(Y座標)   |      -1.326468      |
  | location_dz |  Optional[float]  | メートル |  ユーザーの位置変化(Z座標)   |    -0.001761862     |
  |    is_vr    |       bool        |    -     |  ユーザーがVRモードであるか  |        True         |
  |  event_day  | datetime.datetime | 日(JTC)  |  イベント開催日(ログ取得日)  |     2025-05-17      |

​	*ocation_dx, location_dy, location_dzは秒粒度が1の場合、VRChatログデータをそのまま採用、1を超える場合は計算値を採用。

​	VRChatログバージョン1.0.0未満の場合、location_y, location_dx, location_dy, location_dzにはNoneが入る。

​	secondはUTC、event_dayはJSTを基準とする。



- attendance（参加,離脱データ / pandas.DataFrame）

  ユーザーがワールドに参加,離脱した時刻を保持する。
  
  | カラム名 |        型         |  単位   |            説明             |      データ例       |
  | :------: | :---------------: | :-----: | :-------------------------: | :-----------------: |
  |  second  | datetime.datetime | 秒(UTC) |     join / leftした時刻     | 2025-05-17 13:16:55 |
  |  action  |        str        |    -    | join / leftを識別する文字列 |       "join"        |
  | user_id  |        int        |    -    | join / leftしたユーザーのID |         148         |

​	secondはUTCを基準とする。



- Areaクラス or LogDataのproperty（マップ境界データ）

  ユーザーの位置情報(position)から最大値と最小値を出すことで、マップの領域（境界）を定める。
  
  | インスタンス変数名 |  型   |           説明            |
  | :----------------: | :---: | :-----------------------: |
  |       x_min        | float | マップ境界データ(X最小値) |
  |       x_max        | float | マップ境界データ(X最大値) |
  |       y_min        | float | マップ境界データ(Y最小値) |
  |       y_max        | float | マップ境界データ(Y最大値) |
  |       z_min        | float | マップ境界データ(Z最小値) |
  |       z_max        | float | マップ境界データ(Z最大値) |




### Want仕様(次期以降開発予定)

- クォータニオンの導入

  オイラー角をそのままもちいて時間微分をおこなうと、正確に計算できなくなることが想定される。

  視点移動角の変化を正しく計算することを目的として、クォータニオンを追加する。
  $$
  \begin{align*}
  
  \text{クォータニオン} \, q &= \left( w, x, y, z \right) \\
  
  \end{align*}
  $$



- position（座標データ / pandas.DataFrame）

  |     カラム名     |           型           |   単位   |             説明             |      データ例       |
  | :--------------: | :--------------------: | :------: | :--------------------------: | :-----------------: |
  |      second      |   datetime.datetime    | 秒(UTC)  |  ログデータが取得された時刻  | 2025-05-17 13:16:55 |
  |     user_id      |          int           |    -     | 各ユーザーに自動付与されるID |         148         |
  |    user_name     |          str           |    -     |        ユーザーの名前        |          -          |
  | pseudo_user_name |          str           |    -     |        ユーザーの仮名        |          -          |
  |    location_x    |         float          | メートル |    ユーザーの位置(X座標)     |      -15.30132      |
  |    location_y    |    Optional[float]     | メートル |    ユーザーの位置(Y座標)     |      1.038264       |
  |    location_z    |         float          | メートル |    ユーザーの位置(Z座標)     |      5.293732       |
  |    rotation_1    |         float          |    度    | ユーザーの視点位置(X:ピッチ) |      359.8868       |
  |    rotation_2    |         float          |    度    |  ユーザーの視点位置(Y:ヨー)  |       358.99        |
  |    rotation_3    |         float          |    度    | ユーザーの視点位置(Z:ロール) |      359.8888       |
  |   location_dx    |    Optional[float]     | メートル |  ユーザーの位置変化(X座標)   |     0.003905837     |
  |   location_dy    |    Optional[float]     | メートル |  ユーザーの位置変化(Y座標)   |      -1.326468      |
  |   location_dz    |    Optional[float]     | メートル |  ユーザーの位置変化(Z座標)   |    -0.001761862     |
  |      is_vr       |          bool          |    -     |  ユーザーがVRモードであるか  |        True         |
  |    event_day     |   datetime.datetime    | 日(JST)  |  イベント開催日(ログ取得日)  |     2025-05-17      |
  |       quat       | Quaternionオブジェクト |    -     |   レコードのクォータニオン   |          -          |



## 5. 処理フロー(概要)

### 全体フロー

![YAIBA-demo](/Users/gerusuraimu/Downloads/YAIBA-demo1.png)



### positionデータフロー

![YAIBA-demo](/Users/gerusuraimu/Downloads/YAIBA-demo2.png)



### attendanceデータフロー

![YAIBA-demo](/Users/gerusuraimu/Downloads/YAIBA-demo3.png)



### Areaデータフロー

![YAIBA-demo](/Users/gerusuraimu/Downloads/YAIBA-demo4.png)



## 6. パラメータ一覧

パラメータの詳細は「**3.入力仕様**」を確認のこと。

- 匿名化フラグ（bool）
- 秒粒度（int）
- ログファイル（str）



## 7. 例外・エラー処理方針

- YAIBAではtry / raiseがほとんど使われていないので、YAIBAでの処理は一括でエラーを投げる。

- YAIBAの処理でエラーが発生した場合は処理を停止させる。

- LogDataクラスの引数が不正であれば処理を停止させる。

  投げるエラーはValueErrorとする。

  具体的なテスト対象は「**8.性能・品質要件,LogDataクラス**」を確認のこと。

- ログファイルの読み込みに失敗した場合は処理を停止させる。

  ファイル読み込み時エラーは複数の要因が考えられるので、try節でのエラー出力をそのまま返すこと。

- DataFrame化処理で発生したエラー処理については要相談。

  具体的なテスト対象は「**8.性能・品質要件**」および「**9.検証方法**」を確認のこと。
  
  - 停止させる？
  - レコードにisError等のフラグをカラムに追加して処理を続行させる？




## 8. 性能・品質要件

- 出力仕様に定めるフォーマットを満たしていること。
  1. 各データの型が仕様と一致していること。
  
  2. 各値が以下の条件を満たしていること。
  
     - LogDataクラス
  
       - 匿名化フラグ : bool型であること。
  
       - 秒粒度 : int型で1 ~ 3600秒の範囲であること。
  
       - ログファイル : str型でPATHを指定すること。
  
       - attendance : CSVファイルを読み込んだ場合はNoneが入ること。
  
         
  
     - position
  
       - second : TimeZoneがUTCであること。
  
       - event_day : TimeZoneがJSTであること。
  
       - rotation : 値が0以上360未満であること。
  
       - location_y, location_dx, location_dy, location_dz : VRChatログバージョンが1.0.0未満の場合はNoneが入ること。
  
       - location_dx, location_dy, location_dz : 秒粒度が1の場合はVRChatログデータをそのまま採用すること。
  
       - location_dx, location_dy, location_dz : 秒粒度が1を超える場合は前回レコードとの差を採用すること。
  
         
  
     - attendance
  
       - second : TimeZoneがUTCであること。
  
         positionのsecondとはレコードが違うため、必ずpositionとは別で確認すること。
  
  

## 9. 検証方法

1. 型の評価はPython標準のisinstance関数を用いること。
2. Noneの評価はis演算子を用いること。
3. 値を検証する対象と内容は「8.性能・品質要件」を確認のこと。