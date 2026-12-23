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

This workspace pins a pair of revisions that are known to work together, and
keeps cross-repository changes in one place. `lpu-nn` itself depends on the
`lpu` released on PyPI, not on the checkout next to it; see
[Testing against the local lpu](#testing-against-the-local-lpu) to combine
the two checkouts.

To only use the packages, install them from PyPI
(`pip install lpu` / `pip install lpu-nn`); this workspace is not needed.

## Getting started

[uv](https://docs.astral.sh/uv/) is required, and building `lpu` also needs a
C++ compiler.

```sh
git clone --recursive https://github.com/akivajp/lpu-workspace.git
cd lpu-workspace
```

The submodules are fetched over the same protocol as the workspace, so
cloning `git@github.com:akivajp/lpu-workspace.git` uses SSH for all three.

For a checkout made without `--recursive`:

```sh
git submodule update --init --recursive
```

Submodules are checked out at a detached HEAD. Switch to a branch before
working in one:

```sh
cd lpu-nn
git switch master
uv sync
uv run pytest
```

## Testing against the local lpu

To run the `lpu-nn` tests with the `lpu` in this workspace, replace the
released package in the virtual environment:

```sh
cd lpu-nn
uv sync
uv pip install -e ../lpu
uv run --no-sync pytest
```

`--no-sync` is required: a plain `uv run` puts the released `lpu` back. After
editing a Cython source of `lpu` (`.pyx`, `.pxd` or `trie.py`), run
`uv pip install -e ../lpu` again to rebuild it. `uv sync` restores the
released version.

## Updating the pinned revisions

```sh
git submodule update --remote        # check out the latest default branches
git add lpu lpu-nn
git commit                           # record the new pair
```

Run the tests above before committing. The revisions have to be pushed to
their own repositories first, or others cannot check them out.

## License

Each submodule carries its own license; see [lpu/LICENSE](lpu/LICENSE) and
[lpu-nn/LICENSE](lpu-nn/LICENSE). This workspace itself holds no code.
