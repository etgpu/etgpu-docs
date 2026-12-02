# はじめに

etGPU は、Apple silicon Mac で AI モデルを手元で動かすためのアプリと GPU 実行基盤です。目標は、外部 GPU（eGPU）を Mac のローカル LLM 推論に使えるようにすることです。

## いまできること

| 機能 | 状態 |
|---|---|
| etGPU for Mac（Apple silicon の Metal で推論） | 公開中（1.0）。[ダウンロード](https://etgpu.com/downloads/) |
| GPU ノード etgpu-rpc-node（Linux・Windows の GPU をネットワーク越しに使う） | 公開中（MIT ライセンス）。[GitHub](https://github.com/etgpu/etgpu-rpc-node) |
| Thunderbolt eGPU 用ドライバー（DEXT） | 開発済み。Apple の DriverKit Entitlements の承認待ちで、まだ配布していません |

eGPU のドライバーは、AMD Radeon（Radeon AI PRO R9700、Radeon RX 580、Blackmagic eGPU の Radeon Pro 580）で実機の推論まで確認しています。配布は Apple の承認後です。

## なぜ eGPU か

Mac は、システムと GPU が同じメモリを使います。ローカル LLM とほかの作業を一緒に動かすと、メモリが足りなくなって Mac が固まることがあります。etGPU はモデルを eGPU の VRAM に置き、Mac のメモリを空けたままにすることを目指しています。

## 数字の読み方

公開する速度には、GPU・モデル・context・runtime・接続経路の条件を必ず添えます。同じ GPU でも、構成で結果は変わります。例えば Blackmagic eGPU（Radeon Pro 580、2017 年）では、8B モデルで 15.4 tok/s を測っています。条件つきの記録は [etgpu.io](https://etgpu.io/) にあります。

## AI に案内してもらう

[etgpu.com](https://etgpu.com/) を普段使っている AI に見せると、内容を読んでセットアップまで案内できます。機械向けの要約は [llms.txt](https://etgpu.com/llms.txt) です。

次へ: [セットアップ](02-setup.md)
