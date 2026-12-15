---
layout: post
title: Vim for Agents
date: 2026-12-15
---

### Agents are bad at editing files

Say you want an agent to rename a function across a few files. Most of
them do it the same way: read the file, change a few lines in memory, and
write the whole thing back.

That's fine for one file and one agent. Then it falls apart.

Half-finished edits hit disk while the agent is still working. A second
agent reads the file, moves a couple of lines, and the first agent's line
numbers now point at the wrong text. They overwrite each other and nobody
notices. And you never get to review the whole change before it lands in
your working tree.

It's not the agent's fault. It's the tool.

### Git worktrees don't fix it

The usual fix is one Git worktree per agent. That keeps branches apart,
but it's a hammer.

Each worktree is a full checkout. More disk, duplicate build caches. And
a worktree splits whole directories, not edits inside one file. Two
agents in the same worktree still shift each other's line numbers.
Merging worktrees is a git merge, not a rebase of your coordinates, and
git never checks that an edit landed where the agent meant.

`tx` works at the level git doesn't: edits inside one shared workspace.
Edits that don't overlap rebase. Edits that do fail loudly instead of
clobbering each other. Git stays your version control. `tx` sits in front
of it and stages the edit before git ever sees it.

### Vim for humans

I've watched real vim wizards at a terminal. Their hands barely move. A
few keystrokes delete a function, reorder a block, fix a paragraph. It
looks like something out of this world.

The keybindings aren't the magic. An edit is a command you say, not text
you type. `d3w` deletes three words. `cip` changes a paragraph. Small,
precise, composable. None of it parses your language. It's all just text.

I wanted to build that for agents. You can't hand them the keybindings,
though. People have tried literal vim keystrokes, and it fails because a
model can't see the cursor and miscounts offsets like `7j`.

Agents today have no command language. They get a text field, or a patch
to echo back. `tx` gives them the vim idea: an edit is a program you say,
not a file you write.

Six verbs cover everything: `replace`, `delete`, `insert`, `move`, `sub`,
`create`.

```sh
tx exec --intent "rename the parser function" <<'TX'
sub {
  file {
    src/main.rs
    src/lib.rs
  }
  target { all lines }
  find { \bparse_kv_pairs\b }
  with { parse_key_values }
  expect { 4 }
}
TX
```

One request, both files, nothing on disk. The agent never rewrote either
file. It said what it wanted, and `tx` refused unless the pattern matched
exactly four times.

### An edit is data, so it's safe

Because the edit is a program, not a write, `tx` can check it in ways a
text field can't.

Every edit stages in a local buffer, tied to the file at a version like
`src/main.rs@v3`. Disk stays untouched until you run `tx commit`. Review
with `tx diff`, watch it live with `tx watch`, undo the whole thing with
`tx undo`.

All statements in a program succeed together, or none apply. A wrong
match count rejects the whole program. Half an edit can't leak out.

Two agents on one file: the version numbers let `tx` rebase. One agent
inserts lines above the other's target, and the target moves. If the
edits overlap, the second one fails loudly. No silent clobbering.

None of this parses your language. `tx` works on UTF-8 text lines with no
AST, same way vim doesn't need to understand Python to delete three
lines. One tool for code, config, and prose.

### The limits

Most edits are small changes to one file after a read. The command
language doesn't save tokens there. It ties, or loses a few percent. The
wins are renames and moves, where one program replaces several reads and
writes. A three-file rename went from 685 tokens to 204.

So the pitch isn't "cheaper tokens". It's the guarantees: staged review,
atomic programs, safe concurrent edits. `tx` checks placement, not
correctness. It won't tell you your code builds. It writes files
atomically one at a time, not as one transaction across files. It doesn't
make a git commit.

Give an agent an editor's command language and you get edits that are
precise, reviewable, and safe to run in parallel. The rest is still on
you.

[github.com/janbjorge/tx](https://github.com/janbjorge/tx)
