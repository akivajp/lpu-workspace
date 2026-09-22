# LPU Workspace

[LPU](https://github.com/akivajp/lpu) と [LPU-NN](https://github.com/akivajp/lpu-nn)
をサブモジュールとして横並びにチェックアウトし、二つをまとめて開発・テスト・
リリースするためのワークスペースです。

## 構成

| パス | リポジトリ | 内容 |
|---|---|---|
| [lpu/](lpu) | [akivajp/lpu](https://github.com/akivajp/lpu) | 汎用 Python ユーティリティ (ログ、ファイル、語彙、評価指標) |
| [lpu-nn/](lpu-nn) | [akivajp/lpu-nn](https://github.com/akivajp/lpu-nn) | LPU の上に構築した PyTorch ベースのニューラル言語処理モデル群 |

`lpu-nn` は公開版の `lpu` に依存しているため、両者のチェックアウトは本来
独立しています。このワークスペースは、組み合わせて動作することが確認できた
リビジョンの対を固定し、リポジトリをまたぐ変更を一箇所で扱うために存在します。

## 使い始める

```sh
git clone --recursive git@github.com:akivajp/lpu-workspace.git
cd lpu-workspace
```

`--recursive` を付けずにクローンした場合:

```sh
git submodule update --init --recursive
```

各サブモジュールはそれぞれのリポジトリの通常のチェックアウトなので、単独で
クローンした場合と同じように作業できます:

```sh
cd lpu-nn
git checkout master        # サブモジュールは detached HEAD でチェックアウトされる
uv sync
uv run pytest
```

## 固定リビジョンの更新

```sh
git submodule update --remote        # 両者を既定ブランチまで進める
git add lpu lpu-nn && git commit     # 新しい対を記録する
```

## ライセンス

各サブモジュールはそれぞれ独自のライセンスを持ちます。`lpu/LICENSE` および
`lpu-nn/LICENSE` を参照してください。このワークスペース自体はコードを含みません。
