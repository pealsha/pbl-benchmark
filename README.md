# PBL Duel Benchmark v2.0

PBLで作成したBattlesnakeの実力を確認する、個人制作のベンチマークツールです。自分のPCで内蔵の対戦相手と100戦し、1000点満点のスコアと相手ごとの勝率を確認できます。蛇のコードや結果を外部に送信する機能はありません。

**[Windows x64版をダウンロード（v2.0・ZIP）](https://github.com/pealsha/pbl-benchmark/releases/download/v2.0/pbl-benchmark-v2.0.zip)** · [リリース情報](https://github.com/pealsha/pbl-benchmark/releases/tag/v2.0)

| モード | 対戦相手 | 試合数 | 用途 |
| --- | --- | --- | --- |
| Standard（既定） | S01〜S10 | 各10戦 | 幅広い相手にどれだけ勝てるかを確認する |
| Masters | M01〜M05 | 各20戦 | 強い相手ごとに勝率を比較する |

## 動作環境

Windows x64と、自分の蛇が動作するPython環境が必要です（Python 3.12で動作確認済み）。公式サンプルと同じ`start`・`move`・`end`を直接呼び出すため、ベンチマーク用の追加パッケージやHTTPサーバーは不要です。

未署名の実行ファイルのため、初回実行時にWindows Defender SmartScreenの警告が表示されることがあります。対戦結果は実行ファイルと同じフォルダ内の`results/`にテキストファイルとして保存されます。自分の蛇は通常のPythonプログラムとして実行されるため、信頼できるコードを使用してください。

## 準備と初回確認

1. 冒頭のリンクから`pbl-benchmark-v2.0.zip`をダウンロードして右クリックし、「すべて展開」を選択する（GitHubの「Source code」には実行ファイルが含まれない）
2. 展開先のフォルダを開き、`PBL-Benchmark`内の`my_snake`に、自分の`main.py`とそこから読み込むファイル・フォルダを配置する
3. `benchmark.exe`があるフォルダを開き、エクスプローラーのアドレスバーに`powershell`と入力してEnterを押す
4. 次のコマンドで20戦の動作確認を実行する

   ```powershell
   .\benchmark.exe --quick
   ```

既定の4並列では、`20/20 完了`に続いて各相手との結果が表示され、`results/quick-v2-*.txt`に保存されれば動作確認は完了です。`--quick`では点数は出力されません。

## Standard・Mastersの実行

動作確認が終わったら、同じPowerShellの画面でStandardの100戦を実行します。結果は`results/standard-v2-*.txt`に保存されます。

```powershell
.\benchmark.exe
```

PATH上の`python.exe`で動作する蛇であれば、`benchmark.exe`のダブルクリックでもStandardを実行できます。1手に時間をかけて探索する蛇は、完了まで数十分かかることがあります。

Mastersの100戦を実行する場合は`--masters`を付けます。結果は`results/masters-v2-*.txt`に保存されます。

```powershell
.\benchmark.exe --masters
```

## 実行オプション

引数で対象フォルダ・並列数・使用するPython環境などを指定できます。

```powershell
.\benchmark.exe [folder] [--quick | --masters] [--workers 1-4] [--warmup] [--python <path>]
```

| オプション | 既定値 | 内容 |
| --- | --- | --- |
| `[folder]` | `benchmark.exe`と同じフォルダの`my_snake` | `main.py`を配置したフォルダのパス（蛇をコピーせずに実行する場合に指定） |
| `--masters` | 無効 | Mastersで100戦を実行（`--quick`と併用不可） |
| `--quick` | 無効 | Standardの対戦相手（S01〜S10）と各2戦ずつの計20戦で動作確認を実行（点数は出力しない） |
| `--workers <1-4>` | `4` | 同時に実行する試合数（1〜4を指定） |
| `--warmup` | `workers`が2以上で有効、1で無効 | 直列実行（`--workers 1`）でも採点前の準備（練習試合1戦、または`_READY`待機）を有効化 |
| `--python <path>` | `python.exe` | 蛇の実行に使うPython実行ファイルのパス |

仮想環境のPython（`benchmark.exe`と同じフォルダの`.venv`）を指定して動作確認する例：

```powershell
.\benchmark.exe --quick --python ".\.venv\Scripts\python.exe"
```

Standardで採点する場合は`--quick`を外します。

別のフォルダにある蛇を指定して直列実行する例：

```powershell
.\benchmark.exe ".\other_snake" --workers 1
```

## 出力例と結果の比較

Mastersで82勝した場合の表示例です。各行の先頭は相手の型番、右端はその相手への勝率を表します。「上限」は1000ターンで打ち切った試合数です。

```text
PBL Duel 2.0 | Masters 100
workers=4 warmup=on
M01  13勝 7敗 0分 0上限  65%
M02  20勝 0敗 0分 0上限  100%
M03  17勝 3敗 0分 0上限  85%
M04  16勝 4敗 0分 0上限  80%
M05  16勝 4敗 0分 0上限  80%
SCORE  820 / 1000
```

実際の出力と保存ファイルでは、点数の下に平均・最大応答時間、時間切れの手数、敗因の内訳、実行時間と総手数も表示されます。

**点数は同じバージョン・同じモードで比較してください。** 型番の数字は強さの順位を表しません。比較するときは`workers`と`warmup`の設定をそろえ、時間切れの手数も確認してください。制限時間いっぱいまで探索する蛇は、PCの性能や負荷によって同じ条件でも点数が変わることがあります。

## 採点ルールと制限

- **盤面と試合数**：11×11のStandardルールを基にしています。Standardは相手ごとに5つ、Mastersは全相手に共通の10個の固定シードを使い、各シードで開始位置を入れ替えて2戦ずつ、計100戦を行います（初期配置が重複することがあります）。
- **配点と決着**：1勝10点（1000点満点）です。負け・引き分け・1000ターン到達による打ち切り（上限）は0点です。敗因は負けた試合のみ集計します。
- **対戦相手**：内蔵の相手は計算量の上限を固定しています。500msの時間制限は適用しません。
- **時間制限**：自分の蛇の`move`が500msを超過すると、直前の方向（初手は上）に進みます。計測に通信時間は含みません。

個人制作の非公式ベンチマークであり、乱数の生成方法や餌の出現条件に独自の設定があります。餌が残っている場合の追加確率は約14%で、蛇の頭の上下左右には新しい餌を置きません。授業の成績や公式戦の結果を予測するものではありません。

## トラブルシューティング

### Python・モジュールの未検出

自分の蛇に必要なパッケージが入った仮想環境を有効化するか、`--python`でPython実行ファイルのパスを指定してください。

### PC負荷・ファイル競合

既定では4試合を並列実行します。PCが重い場合は`--workers 2`、固定のファイル名へ書き込む蛇や試合間で状態を引き継ぐ蛇は`--workers 1`を指定してください。

### 起動・応答のエラーとタイムアウト

試合ごとの初期化は`start`で行ってください。読み込みは60秒、`start`・`move`・`end`の各呼び出しは10秒を超過すると中止します。例外や不正な手が出た場合も採点を中止します。

並列実行（`--workers`が2以上）では、採点前に各プロセスで練習試合を1戦実行します。`main.py`が`threading.Event`型の`_READY`を持つ場合は、練習試合の代わりに最大50秒間、準備完了を待ちます。直列実行でも同じ準備を行うには`--workers 1 --warmup`を指定してください。

## 利用条件と不具合報告

このリポジトリは配布用です。対戦相手のソースコードは公開していません。

[利用条件（LICENSE）](https://github.com/pealsha/pbl-benchmark/blob/main/LICENSE) · [不具合の報告（Issues）](https://github.com/pealsha/pbl-benchmark/issues)
