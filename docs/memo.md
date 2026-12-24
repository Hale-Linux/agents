# Memo

Memo is the assistant in Hale and a project of its own: [BugraAkdemir/memo](https://github.com/BugraAkdemir/memo), AGPL-3.0. It also runs on other
systems and has its own users and rules (its own `AGENTS.md`).

## Two places

| | |
|---|---|
| the repository of Memo | what Memo is, for everybody |
| `memo-package/patches/` | the changes Hale needs, in order, laid over Memo while building |

**Do not change Memo's repository for the sake of Hale unless the owner asks.** Work in a separate clone, never in a folder in which somebody else
works. What only Hale needs is a patch in `memo-package`. Tell the owner which behaviour of Memo a patch changes or removes.

## A new Memo in Hale

A tag `v1.2.3` in Memo's repository is enough. The release line takes it, applies the patches, tests it and publishes Hale with it. Nothing has to
be done in Hale's repositories **as long as the patches fit**.

When they do not fit, an issue opens in `image`, and Hale is published without the new Memo. Then:

    git clone https://github.com/BugraAkdemir/memo ../memo-hale
    cd memo-package                                            # its README says how the clone is prepared
    make newer-memo MEMO_SRC=../memo-hale                      # moves the changes onto the newest commit
    make build check MEMO_SRC=../memo-hale

Solve conflicts by understanding both sides, not by taking one. Commit the new `patches/` and `patches/BASE`, and tag `memo-package`.

## A change to a patch

Change it as a commit in the clone that has the patches applied, then `make patches MEMO_SRC=…` writes them back. One subject per patch, with a message that
says why Hale needs it. Fewer patches are better: what is useful for everybody can be offered to Memo, by the owner.

## In the system

* `/usr/lib/memo` is read-only, a person's data is in `~/.memo` and survives every update.
* Memo runs as the person, never as root. Changes to the system go through `haled`: [system.md](system.md).
* `updated-by-system` in its folder switches off Memo's own updates. Do not build a second way of updating.
* Memo has to start with 4 GB of memory, without internet, and without an account.
* Signing in to other companies' services follows the terms of those companies. An API key always works.
