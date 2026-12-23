# LPU Workspace

[LPU](https://github.com/akivajp/lpu) と [LPU-NN](https://github.com/akivajp/lpu-nn)
をサブモジュールとして並べて取得し、まとめて開発・テスト・リリースするための
ワークスペースです。

English version is available in [README.md](README.md).

## 構成

| パス | リポジトリ | 内容 |
|---|---|---|
| [lpu/](lpu) | [akivajp/lpu](https://github.com/akivajp/lpu) | 汎用の Python ユーティリティ (ログ、ファイル、語彙、評価指標) |
| [lpu-nn/](lpu-nn) | [akivajp/lpu-nn](https://github.com/akivajp/lpu-nn) | LPU を土台にした、PyTorch によるニューラル言語処理モデル |

一緒に動くことを確認したリビジョンの組を記録し、両方のリポジトリにまたがる
変更を 1 か所で扱います。`lpu-nn` が使うのは PyPI で公開している `lpu` で、
隣にある `lpu/` ではありません。手元の 2 つを組み合わせる方法は
[手元の lpu と組み合わせてテストする](#手元の-lpu-と組み合わせてテストする)
を参照してください。

パッケージを使うだけなら、このワークスペースは不要です。PyPI から
インストールできます (`pip install lpu` / `pip install lpu-nn`)。

## 使い始める

[uv](https://docs.astral.sh/uv/) が必要です。`lpu` のビルドには C++ コンパイラも
使います。

```sh
git clone --recursive https://github.com/akivajp/lpu-workspace.git
cd lpu-workspace
```

サブモジュールは、ワークスペースと同じ方式で取得します。
`git@github.com:akivajp/lpu-workspace.git` からクローンすれば、3 つとも SSH に
なります。

`--recursive` を付けずにクローンした場合は、次を実行します。

```sh
git submodule update --init --recursive
```

サブモジュールは、ブランチに属さない状態 (detached HEAD) で取得されます。
作業する前にブランチへ切り替えてください。

```sh
cd lpu-nn
git switch master
uv sync
uv run pytest
```

## 手元の lpu と組み合わせてテストする

このワークスペースの `lpu` を使って `lpu-nn` のテストを実行するには、仮想環境に
入っている公開版を置き換えます。

```sh
cd lpu-nn
uv sync
uv pip install -e ../lpu
uv run --no-sync pytest
```

`--no-sync` を付けないと、`uv run` が `lpu` を公開版に戻します。`lpu` の Cython の
ソース (`.pyx`、`.pxd`、`trie.py`) を編集したときは、`uv pip install -e ../lpu` を
もう一度実行してビルドし直してください。`uv sync` で公開版に戻ります。

## 記録しているリビジョンを更新する

```sh
git submodule update --remote        # 両方の既定ブランチの最新を取得する
git add lpu lpu-nn
git commit                           # 新しい組を記録する
```

コミットする前に、上の手順でテストを実行してください。また、記録する
リビジョンは先にそれぞれのリポジトリへ push しておきます。push していないと、
ほかの人が取得できません。

## ライセンス

ライセンスはサブモジュールごとに異なります。[lpu/LICENSE](lpu/LICENSE) と
[lpu-nn/LICENSE](lpu-nn/LICENSE) を参照してください。このワークスペース自体は
コードを含みません。
