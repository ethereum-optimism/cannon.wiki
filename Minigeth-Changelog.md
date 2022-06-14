Since we rebase [minigeth](https://github.com/ethereum-optimism/minigeth) on top of l2geth regularly, we have adopted a special commit format to simplify the rebasing process. Details in [Minigeth Rebase](Minigeth-Rebase).

But because of this, changes done to minigeth are lost from the git history. To mitigate this issue, we track major changes to minigeth in this wiki page.
In particular, we use [tags in the minigeth repo](https://github.com/ethereum-optimism/minigeth/tags) the changes introduces my major minigeth milestones.

**Minigeth Prehistory**: check the [`minigeth-files-history`](https://github.com/ethereum-optimism/cannon/tree/minigeth-files-history/minigeth) branch in the Cannon repository to browse the minigeth file history prior to it being forked to its own repository.

## Minigeth Milestones

1. [`changelog/1-fix-mips-preimage`](https://github.com/ethereum-optimism/minigeth/tree/changelog/1-fix-mips-preimage): Fixes [the mishandling](https://github.com/ethereum-optimism/cannon/issues/89) of empty preimages in the MIPS preimage implementations.
2. [`changelog/2-remove-unused-dirs`](https://github.com/ethereum-optimism/minigeth/releases/tag/changelog%2F2-remove-unused-dirs): Removes some unused directories.