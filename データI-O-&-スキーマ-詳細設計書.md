# 以下の内容は書きかけです。利用する場合は内容を精査して修正してください。
# 0. 目的と範囲
目的：VRChat→YAIBAで生成されたログ（CSV/JSON）を、後工程（統計・可視化・動画）で迷わず再利用できる**中間形式（Normalized Dataset）**へ正規化し、品質を検証したうえで出力する。
範囲：読み込み（I/O）、スキーマ定義、バリデーション＆クリーニング、1秒グリッドへの丸め、セッション化、処理レポート出力、簡易ベンチマーク。
非範囲：グラフ生成・動画生成・メトリクス集計（担当B/C/D）。

# 1. 成果物（アウトプット）
schema.yaml：必須/任意カラム、型、単位、制約、バージョン情報

loader.py：アップロードCSV/JSONの読み込み、正規化、検証、修正、出力

sessionize.py：参加/離脱と1秒間隔丸めの作成、同時接続算出の下地となるPresence表を生成

サンプルデータ（10分間相当）＋validation_report.json

最小テスト（pytest）：I/O、型・単位、欠損/異常処理、セッション分割、性能スモーク

# 2. 想定ユースケース（後工程要求からの逆算）
動画：x–z平面の1秒ごとの点群（ユーザー位置）を欠落なく供給（fps 30/60は後工程で再サンプリング）

統計：同時接続の時系列（1秒粒度）が即時に計算可能（Presence表が必要）

グラフ：参加人数推移、滞在ヒスト、個別/全体軌跡、ヒートマップの元データが一貫した列名・型で存在

# 3. スキーマ仕様（schema.yaml）

命名規約：snake_case、単位は列ごとに固定、角度はdegree、座標はmeter。
時刻：内部表現はUTCのtz-aware（datetime64[ns, UTC]）で統一。入力が+09:00等でもUTCへ変換。
```schema.yaml
version: 1
dataset:
  name: yaiba_normalized
  frequency: "1s"     # 最終的な出力は1秒グリッド
columns:
  - name: timestamp
    type: datetime64[ns, UTC]
    required: true
    description: "観測時刻（UTC）。入力がローカル/オフセット付きならUTCへ正規化"
  - name: event_day
    type: date
    required: false
    description: "イベント開催日（任意）。存在すれば検証し、無ければ推定も可（後述）"
  - name: user_id
    type: string
    required: true
    description: "仮名化ID等。数値で来ても文字列に正規化"
  - name: location_x
    type: float
    unit: meter
    required: true
  - name: location_y
    type: float
    unit: meter
    required: false
  - name: location_z
    type: float
    unit: meter
    required: true
  - name: rotation_1
    type: float
    unit: degree
    required: false
    description: "pitch等。0–360に正規化（NaN可）"
  - name: rotation_2
    type: float
    unit: degree
    required: true
    description: "yaw等。2D向きに使用。0–360へ正規化"
  - name: rotation_3
    type: float
    unit: degree
    required: false
  - name: source_file
    type: string
    required: false
    description: "元ログファイル名（トレース用）"
constraints:
  timestamp_monotone_per_user: true   # user_id内で時刻非減少
  rotation_range: [0, 360)            # wrap実施
  max_gap_seconds_for_presence: 60    # セッション分割のデフォ（変更可能）

```
命名規約：snake_case、単位は列ごとに固定、角度はdegree、座標はmeter。
時刻：内部表現はUTCのtz-aware（datetime64[ns, UTC]）で統一。入力が+09:00等でもUTCへ変換。

# 4. 正規化・検証・修正ルール（loader.py）

4.1 入力対応
CSV：pandas.read_csv（dtype明示、parse_dates=['timestamp']、date_parserは不要の想定）

JSON：record配列/行区切りの2形態に対応（自動判別）。

列名マッピング：YAIBA出力の表記揺れがあれば正規列名へ変換（例：rot_y→rotation_2）

4.2 型・単位整合
timestamp: tzを解釈、必ずUTCへ。tzなしは**イベントタイムゾーン（設定値、デフォUTC）**として解釈 → UTC化。

user_id: 文字列型へ強制。前後空白trim。

座標：floatへ変換。inf/非数は欠損扱い→除外または補完（デフォ除外）。

角度：((value % 360) + 360) % 360で正規化。

4.3 異常値・重複
重複行（完全一致）→除去。

時間逆行（同一user_idでtimestampが逆行）→ソート後に等時刻は後勝ち/平均化を選択可能（デフォ後勝ち）。

外れ値座標：入力集合の1–99パーセンタイルで安全枠（IQR拡張）を推定。逸脱は除外（reason='outlier'としてレポート集計）。
※枠はワールド単位で計算。将来はワールド境界が分かればそれを優先。

4.4 1秒グリッド化
同一user_id・同一秒内は最後のサンプルを採用（デフォ）。

秒欠落は欠測としてPresenceで0扱い（補間はしない）。

出力のtimestampは秒丸め（floor）。

4.5 出力アーティファクト
normalized.parquet（推奨・高速） / normalized.csv（互換）

validation_report.json（下記フォーマット）

```
{
  "input": {"rows": 123456, "files": ["..."]},
  "output": {"rows": 117890},
  "dropped": {
    "duplicates": 120,
    "invalid_timestamp": 34,
    "outlier_location": 478,
    "nan_fields": 934
  },
  "by_user": {
    "284": {"rows_in": 1000, "rows_out": 980, "dropped": 20},
    "...": {}
  },
  "ranges": {
    "timestamp": {"min": "2025-08-09T11:00:00Z", "max": "2025-08-09T14:00:00Z"},
    "location_x": {"p1": -12.3, "p99": 34.5},
    "location_z": {"p1": -28.0, "p99": 41.2}
  },
  "perf": {"read_sec": 2.1, "normalize_sec": 5.4, "rows_per_sec": 18000}
}
```

# 5. セッション化仕様（sessionize.py）
