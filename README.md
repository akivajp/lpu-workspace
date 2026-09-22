# LPU Workspace

A workspace that checks out [LPU](https://github.com/akivajp/lpu) and
[LPU-NN](https://github.com/akivajp/lpu-nn) side by side as submodules, so
the two can be developed, tested and released together.

日本語版のドキュメントは [README.ja.md](README.ja.md) にあります。

## Layout

| Path | Repository | Contents |
|---|---|---|
| [lpu/](lpu) | [akivajp/lpu](https://github.com/akivajp/lpu) | General-purpose Python utilities (logging, files, vocabulary, metrics) |
| [lpu-nn/](lpu-nn) | [akivajp/lpu-nn](https://github.com/akivajp/lpu-nn) | Neural language processing models on PyTorch, built on LPU |

`lpu-nn` depends on the published `lpu`, so the two checkouts are
independent: this workspace exists to pin a pair of revisions that are known
to work together and to keep cross-repository changes in one place.

## Getting started

```sh
git clone --recursive git@github.com:akivajp/lpu-workspace.git
cd lpu-workspace
```

For a checkout made without `--recursive`:

```sh
git submodule update --init --recursive
```

Each submodule is an ordinary checkout of its own repository, so work in it
the way you would in a standalone clone:

```sh
cd lpu-nn
git checkout master        # submodules are checked out at a detached HEAD
uv sync
uv run pytest
```

## Updating the pinned revisions

```sh
git submodule update --remote        # fast-forward both to their default branch
git add lpu lpu-nn && git commit     # record the new pair
```

## License

Each submodule carries its own license; see `lpu/LICENSE` and
`lpu-nn/LICENSE`. This workspace itself holds no code.
