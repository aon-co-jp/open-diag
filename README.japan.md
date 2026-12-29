# open-diag

[English](README.md)

自分のPCで起きるカクつき・動画の乱れ・音質低下の原因を調べるコマンドラインツールです。GPU/CPUの情報取得に [x3mem](https://github.com/aon-co-jp/x3mem) を使います。

## ビルド

このリポジトリの隣（`../x3mem`）に `x3mem` が必要です。

```
cargo build --release
```

## コマンド

| コマンド | 内容 |
|---|---|
| `open-diag check` | 1回診断する |
| `open-diag watch [sec]` | 繰り返し診断する（既定10秒、最小2秒） |
| `open-diag boost <PID> [--calm]` | 再生アプリの優先度を上げる。`--calm` は重い他プロセスを一段下げる |
| `open-diag restore` | 変更した優先度を元に戻す |
| `open-diag run -- <cmd>` | 優先度を上げた状態でコマンドを実行する |
| `open-diag noise` | 音のノイズ対策チェックリストを表示する |

## できないこと・注意

- ソフトウェアでは電気的なノイズは除去できず、フレーム落ちがないことも保証できません。
- 変更するのはプロセスの優先度だけです。Linuxで優先度を上げるにはroot権限が必要です。
- WindowsではCPU温度を取得できません。一部のGPU（GT 730など）は温度・電力を返しません。
- サーバーやVPSの監視・修復は行いません。
- Windows実機で確認済み: `check`、`noise`、`boost`（Enterで元に戻る）、`restore`（戻す対象がない場合）、`run`。`watch` と `boost --calm` は未確認です。

## ライセンス

Apache-2.0

## スマホ計測と作業プログラム (2026-12-30) / Phone results and worker
- 日本語: Android(A78×4+A55×4、メモリー11.2GiB)で open-cpu を実測。NEON の RAID 用計算は1コアで約4.8倍、4コアが最速(23,686 MiB/s、内積33.4 GFLOP/s)で7コアは低下。スマホに任せる仕事は4本まで。処理の優先順は PC、スマホ、クラウド(重い仕事はスマホに回さない)。作業プログラムは aruaru-llm の `experiments/pyserver/worker.py`(軽い仕事のみ、https サーバー未公開)。
- English: open-cpu measured on an Android phone (4x A78 + 4x A55, 11.2 GiB). NEON GF math is about 4.8x faster on one core; 4 threads were fastest (23,686 MiB/s, dot 33.4 GFLOP/s), 7 were slower, so use at most 4 on the phone. Priority: PC, phone, cloud (no heavy jobs on phones). Worker: aruaru-llm `experiments/pyserver/worker.py` (light jobs only; no https server published yet).
