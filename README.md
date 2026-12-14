# PBL Duel Benchmark

自分の Battlesnake を10匹の相手と戦わせ、100戦の勝ち数を1000点満点で比べられます。対戦は自分のPCで完結します。ベンチマークが蛇のコードや結果を送信することはありません。

**[Windows x64 版をダウンロード（v1.0・ZIP）](https://github.com/pealsha/pbl-benchmark/releases/download/v1.0/pbl-benchmark-v1.0.zip)** · [リリース情報](https://github.com/pealsha/pbl-benchmark/releases/tag/v1.0)

自分の蛇が動く Python 環境が必要です。Python 3.12 で動作を確認しています。ベンチマーク用の追加パッケージやサーバーは不要です。

## まず20戦試す

1. 上のZIPを「すべて展開」します。GitHub の「Source code」には実行ファイルが入っていません。
2. `PBL-Benchmark` 内の `my_snake` に、自分の `main.py` と、そこから読み込むファイルやフォルダを入れます。
3. `benchmark.exe` があるフォルダでエクスプローラーのアドレスバーに `powershell` と入力して Enter を押し、次のコマンドを実行します。

```powershell
.\benchmark.exe --quick
```

`20/20 完了` と表示されたら動作確認は完了です。お試しの結果は `results/quick-*.txt` に保存されます。点数は付きません。

## 100戦で採点する

同じ画面で次を実行します。普段使う Python で蛇が動く場合は、`benchmark.exe` のダブルクリックでも実行できます。

```powershell
.\benchmark.exe
```

結果は `results/standard-*.txt` に保存されます。時間をかけて考える蛇は、完了まで数十分かかることがあります。

**友人と比べるときは、版・点数・並列数・準備の有無・時間切れの手数**を共有してください。例えば72勝なら次のようになります。

```text
PBL Duel 1.0 | Standard 100
workers=4 warmup=on
SCORE  720 / 1000
時間切れ 0手
```

同じ版で `workers` と `warmup` を揃えるのがおすすめです。時間いっぱい考える蛇は、PCの性能や負荷で探索量が変わるため、同じ蛇でも点数が変わることがあります。

## 採点の仕組み

- 11×11の Standard で、相手ごとに5つの固定シードを使います。各シードで開始位置を入れ替えて2戦ずつ、計100戦です。初期配置が重複することがあります。
- 1勝10点です。負け、引き分け、1000ターンでの打ち切りは0点です。敗因は負けた試合だけを集計します。
- 相手はランダム移動、餌優先、空間確保、追撃、陣取り、先読みなどの戦略を使います。相性によっては上のレベルの方が勝ちやすいこともあります。
- 基準側はPCによって考える量が変わらないよう、探索する局面数と深さの上限をレベルごとに固定しています。基準側に500msの制限はありません。
- 自分の蛇の `move` が500msを超えると、直前の方向（初手は上）に進みます。通信時間は含みません。

個人制作の非公式ベンチマークです。公式CLIとは乱数の生成方法が異なります。授業の成績や公式戦の結果を予測するものではありません。

## うまく動かないとき

### Python やモジュールが見つからない

自分の蛇に必要なパッケージが入った仮想環境を有効にするか、`--python` で Python の場所を指定します。次の例は `benchmark.exe` と同じフォルダに `.venv` がある場合です。

```powershell
.\benchmark.exe --quick --python ".\.venv\Scripts\python.exe"
```

本番では `--quick` だけを外します。蛇をコピーせず、`main.py` のあるフォルダを指定して実行することもできます。

```powershell
.\benchmark.exe ".\my_snake"
```

### PCが重い、複数の試合が同じファイルに書き込む

標準では4試合を同時に進めます。`--workers` には1〜4を指定できます。PCが重いときは `--workers 2`、固定のファイル名に書き込む蛇や試合間で状態を引き継ぐ蛇には `--workers 1` を使ってください。

```powershell
.\benchmark.exe --workers 1
```

### 蛇の読み込みや応答で止まる

公式サンプルと同じ `start`、`move`、`end` を直接呼びます。試合ごとの初期化は `start` で行ってください。読み込みは60秒、各呼び出しは10秒を超えると中止します。例外や不正な手があれば採点を中止します。

並列実行では各プロセスで採点前に練習試合を1戦行います。`main.py` が `threading.Event` 型の `_READY` を持つ場合は、練習の代わりに最大50秒間、準備完了を待ちます。直列でも同じ準備をするには `--workers 1 --warmup` を指定します。

## 配布と利用について

このリポジトリは配布用です。基準蛇のソースコードは公開していません。自分の蛇は通常の Python プログラムとして実行されるため、信頼できるコードを使ってください。

[利用条件](https://github.com/pealsha/pbl-benchmark/blob/main/LICENSE) · [不具合を報告する](https://github.com/pealsha/pbl-benchmark/issues)
