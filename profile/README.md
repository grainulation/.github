<h1 align="center">Grainulation</h1>

<p align="center"><strong>Open source tools for AI work.</strong></p>

<p align="center">
  Keep the evidence. Run the work. Check the result.<br>
  Local-first tools for people who use models and coding agents every day.
</p>

<p align="center">
  <a href="https://grainulation.org"><img src="https://img.shields.io/badge/grainulation.org-fcc830?style=for-the-badge" alt="grainulation.org"></a>
</p>

---

<table>
  <tr>
    <td align="center" width="50%" valign="top">
      <a href="https://github.com/grainulation/irrigator"><img src="https://raw.githubusercontent.com/grainulation/irrigator/main/docs/mascot.png" alt="Irrigator" height="130"></a>
      <h3><a href="https://github.com/grainulation/irrigator">Irrigator</a></h3>
      <p><strong>Durable local workflows for the coding agents you already use.</strong></p>
      <p>Plan the graph, run in parallel, then inspect or resume from your terminal. Explicit state, retries and spending boundaries.</p>
      <p><a href="https://irrigator.dev">irrigator.dev</a></p>
    </td>
    <td align="center" width="50%" valign="top">
      <a href="https://github.com/grainulation/grainulator"><img src="https://raw.githubusercontent.com/grainulation/grainulator/main/docs/mascot.png" alt="Grainulator" height="130"></a>
      <h3><a href="https://github.com/grainulation/grainulator">Grainulator</a></h3>
      <p><strong>Evidence and verification for the model you already use.</strong></p>
      <p>Typed claims, sources and provenance in a local ledger. Conflict checks, clear next actions, sessions you can carry forward.</p>
      <p><a href="https://grainulator.dev">grainulator.dev</a></p>
    </td>
  </tr>
</table>

## Install

Both tools ship through one Homebrew tap. Neither demo needs credentials.

```sh
brew tap grainulation/homebrew https://github.com/grainulation/homebrew
brew install grainulation/homebrew/irrigator grainulation/homebrew/grainulator

irrigator demo --run ./first-irrigator-demo
grainulator demo --dir ./first-grainulator-demo
```

They work with **Claude Code**, **Codex** and **Antigravity** through plugins, and with other agents over MCP.

## What's here

| Repository | What it is |
| --- | --- |
| [**irrigator**](https://github.com/grainulation/irrigator) | Durable workflows for coding agents. One task per git worktree, saved plans and attempts, recovery decisions that never silently replay. Go CLI. |
| [**grainulator**](https://github.com/grainulation/grainulator) | Evidence ledger and verification loop for research and engineering work. CLI, plugin and MCP server. Node. |
| [**papers**](https://github.com/grainulation/papers) | Research on evidence and verification in multi-agent systems. Manuscripts, formal proofs, code and the recorded data behind each result. Start with [*Verify, Then Vote*](https://github.com/grainulation/papers/blob/main/papers/verify-then-vote/paper.pdf). |
| [**homebrew**](https://github.com/grainulation/homebrew) | The tap. Pinned, checksummed release archives for both tools. |

## How we build

- **Local first.** State lives on your disk, in files you can read. No account, no hosted service.
- **Evidence over assertion.** Claims carry sources and tiers. Results link back to the data that produced them.
- **Uncertain stays visible.** Work that might have happened is surfaced for a decision, not quietly retried.
- **Reproducible.** Releases are pinned and checksummed. Papers ship the artifacts to rerun them.

## Get involved

Report bugs and ideas in the repository the tool lives in: [irrigator](https://github.com/grainulation/irrigator/issues), [grainulator](https://github.com/grainulation/grainulator/issues), [papers](https://github.com/grainulation/papers/issues). Installation problems go to the [tap](https://github.com/grainulation/homebrew/issues). Each repo has its own contribution and security policy.

Earlier components such as wheat, bean, silo, orchard, harvest, mill, farmer and barn now live inside [grainulator](https://github.com/grainulation/grainulator).

<p align="center"><sub>Open source. MIT for the tools, Apache 2.0 and CC BY 4.0 for the papers.</sub></p>
