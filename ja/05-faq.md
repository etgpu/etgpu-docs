# FAQ

## Intel Mac で使えますか

使えません。Apple silicon 搭載の Mac と macOS 26 以降が必要です。

## eGPU はいつ使えるようになりますか

ドライバー（DEXT）は開発済みで、Apple の DriverKit Entitlements の承認を待っています。承認が下り次第、[ダウンロードページ](https://etgpu.com/downloads/) で配布します。時期は Apple の審査しだいです。

## どの GPU で動きますか

eGPU ドライバーは、AMD Radeon（Radeon AI PRO R9700、Radeon RX 580、Blackmagic eGPU の Radeon Pro 580）で実機の推論まで確認しています。機器・接続経路ごとの記録は [etgpu.io](https://etgpu.io/) にあります。

## モデルは付いてきますか

付いてきません。手元の GGUF モデルを登録して使います。

## インターネット接続は要りますか

モデルの推論は Mac の中で動きます。ローカル API も Mac の中だけで使えます。

## プロンプトや会話が送られることはありますか

ありません。etgpu.io への測定の共有も、あなたが選んだときだけで、プロンプト・生成文・履歴は含みません。詳しくは [実測の投稿](03-sharing-measurements.md) を見てください。

## ほかのツールから使えますか

読み込んだモデルは、OpenAI 互換のローカル API から使えます。Base URL とモデル ID は設定の「接続」タブに出ます。

## Linux や Windows の GPU も使えますか

その PC で [etgpu-rpc-node](https://github.com/etgpu/etgpu-rpc-node) を動かすと、ネットワーク越しに Mac の etGPU から使えます。

## 速度の数字はどれくらい信用できますか

公開する数字には、GPU・モデル・context・runtime・接続経路の条件を添えています。同じ GPU でも構成で結果は変わるので、条件ごと比べてください。
