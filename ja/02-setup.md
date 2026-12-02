# セットアップ

## 動作環境

- Apple silicon 搭載の Mac
- macOS 14 以降

## インストール

1. [etgpu.com/downloads](https://etgpu.com/downloads/) から `etGPU.dmg` をダウンロードします。
2. DMG を開き、etGPU を「アプリケーション」フォルダーへドラッグします。
3. etGPU を起動します。

アプリは Developer ID（KAIZU ELECTRIC CORPORATION, 49T3S59LJ9）で署名し、Apple の公証を受けています。ダウンロードしたファイルの SHA-256 はダウンロードページに載せています。実行に必要なものはアプリに同梱しているので、追加のインストールは要りません。

## モデルを用意する

etGPU にモデルは同梱していません。手元の GGUF 形式のモデルを使います。

1. ツールバーの本のアイコン（モデルライブラリ）を開きます。
2. モデルが見つからないときは「モデルフォルダを設定…」から、GGUF を置いたフォルダーを追加します。
3. 一覧からモデルを選んで登録します。

登録したモデルは「マイモデル」に並びます。

## 読み込んで使う

1. マイモデルの「詳細」を開きます。
2. Context window と生成の上限を確かめ、「Load」を押します。
3. メイン画面でモデルが「稼働中」になれば準備完了です。

読み込んだモデルは、Mac の中のローカル API（OpenAI 互換）から使えます。設定の「接続」タブに、Base URL（例: `http://127.0.0.1:8090/v1`）とモデル ID が出ます。API key は不要です（任意の値で動きます）。

使い終わったら「Eject」でモデルを外し、メモリを空けます。

## GPU ノードをつなぐ（Linux・Windows）

Linux や Windows の PC にある GPU を使う場合は、その PC で etgpu-rpc-node を動かします。入手方法と対応 GPU は [リポジトリ](https://github.com/etgpu/etgpu-rpc-node) を見てください。

次へ: [実測の投稿](03-sharing-measurements.md)
