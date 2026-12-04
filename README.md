<div align=center>

# Bob

**Software Engineer, Security & Autonomous Development**

_Building tools for the next chapter of software engineering._

Email **bob@standardinput<!--.example-->.co** to work with me.

Check out [bob.cx](https://bob.cx) to see what I'm working on.

</div>

## The Reliquary

**Apocalyptic-scale coordination for machine and human collaborators.**

These projects are meant to work together. Some handle how agents communicate, some manage execution and workspace isolation, some review or judge changes, and some make backlog, security, or system behavior legible enough for autonomous work to stay grounded in reality.

<table>
  <tr>
    <td width="300" valign="top">
      <a href="https://github.com/bobisme/bones"><img src="images/bones-embed.jpg" alt="bones" width="280" /></a>
    </td>
    <td valign="top">
      <a href="https://github.com/bobisme/bones"><strong>bones</strong></a><br/>
      A CRDT-native issue tracker for distributed human and agent collaboration. It uses an append-only event log and rebuildable projections so backlog state converges cleanly, machine-readable workflows stay first-class, and tracker edits stop turning into normal merge pain.
    </td>
  </tr>
  <tr>
    <td width="300" valign="top">
      <a href="https://github.com/bobisme/maw"><img src="images/maw-embed.jpg" alt="maw" width="280" /></a>
    </td>
    <td valign="top">
      <a href="https://github.com/bobisme/maw"><strong>maw</strong></a><br/>
      Multi-agent workspaces with deterministic merge behavior and recovery-aware lifecycle controls. It gives each agent an isolated workspace, keeps parallel work manageable, and makes merge outcomes and recovery paths much more predictable than raw worktrees alone.
    </td>
  </tr>
  <tr>
    <td width="300" valign="top">
      <a href="https://wraith.cx"><img src="images/wraith-embed.jpg" alt="wraith" width="280" /></a>
    </td>
    <td valign="top">
      <strong><a href="https://wraith.cx">wraith</a></strong><br/>
      An API digital twin platform that records real systems, serves deterministic local twins, and detects drift over time. The aim is to let agents and developers build against realistic behavior locally without depending on live services or hand-maintained mocks.
    </td>
  </tr>
  <tr>
    <td width="300" valign="top">
      <a href="https://runsigil.com"><img src="images/sigil-embed.jpg" alt="sigil" width="280" /></a>
    </td>
    <td valign="top">
      <strong><a href="https://runsigil.com">sigil</a></strong><br/>
      An autonomous merge policy engine for agent-written pull requests. It evaluates changes against holdout scenarios the coding agent never saw, then compares baseline vs. candidate behavior to answer the question that matters most: did this change actually make the system better or worse?
    </td>
  </tr>
  <tr>
    <td width="300" valign="top">
      <a href="https://github.com/bobisme/rite"><img src="images/rite-embed.jpg" alt="rite" width="280" /></a>
    </td>
    <td valign="top">
      <a href="https://github.com/bobisme/rite"><strong>rite</strong></a><br/>
      Chat-oriented coordination for AI coding agents. It gives agents messaging, presence, subscriptions, hooks, and advisory claims over files or arbitrary resources so they can announce intent, avoid collisions, and coordinate across repos without a central service.
    </td>
  </tr>
  <tr>
    <td width="300" valign="top">
      <a href="https://github.com/bobisme/seal"><img src="images/seal-embed.jpg" alt="seal" width="280" /></a>
    </td>
    <td valign="top">
      <a href="https://github.com/bobisme/seal"><strong>seal</strong></a><br/>
      Distributed code review built for teams of agents and humans working locally. It keeps review with the repository itself so comments, blocks, and approvals can happen asynchronously without depending on a hosted PR system.
    </td>
  </tr>
  <tr>
    <td width="300" valign="top">
      <a href="https://github.com/bobisme/vessel"><img src="images/vessel-embed.jpg" alt="vessel" width="280" /></a>
    </td>
    <td valign="top">
      <a href="https://github.com/bobisme/vessel"><strong>vessel</strong></a><br/>
      A PTY-based runtime for spawning, steering, and observing terminal-native agents. It is meant for orchestrators and test harnesses that need real terminal semantics, snapshots, wait conditions, and reliable control over interactive agent sessions.
    </td>
  </tr>
  <tr>
    <td width="300" valign="top">
      <a href="https://github.com/bobisme/edict"><img src="images/edict-embed.jpg" alt="edict" width="280" /></a>
    </td>
    <td valign="top">
      <a href="https://github.com/bobisme/edict"><strong>edict</strong></a><br/>
      The orchestration layer for multi-agent workflows. It bootstraps projects, syncs workflow docs and companion tool config, validates setup, and runs the dev, worker, and reviewer loops that turn the rest of the toolchain into a coherent system.
    </td>
  </tr>
</table>

## Security Tools

<table>
  <tr>
    <td width="300" valign="top">
      <a href="https://wardsecurity.io"><img src="images/ward-embed.jpg" alt="ward" width="280" /></a>
    </td>
    <td valign="top">
      <strong><a href="https://wardsecurity.io">ward</a></strong> - currently under heavy development, releasing soon.<br/>
      Verifiable security review with deterministic evidence, calibrated risk, and signed provenance. This is the security layer in the stack: the goal is not just to flag issues, but to make security judgments inspectable, replayable, and trustworthy enough for autonomous workflows.
    </td>
  </tr>
  <tr>
    <td width="300" valign="top">
      <a href="https://github.com/bobisme/scourge"><img src="images/scourge-embed.webp" alt="A three-lashed whip rests on a wooden table" width="280" /></a>
    </td>
    <td valign="top">
      <a href="https://github.com/bobisme/scourge"><strong>scourge</strong></a><br/>
      Verifies security leads with independently gathered evidence and controls. An early walking skeleton, not yet a release.
    </td>
  </tr>
  <tr>
    <td width="300" valign="top">
      <a href="https://github.com/bobisme/teapot"><img src="images/teapot-embed.webp" alt="A cloaked figure catches a stream from a giant teapot" width="280" /></a>
    </td>
    <td valign="top">
      <a href="https://github.com/bobisme/teapot"><strong>teapot</strong></a><br/>
      A pre-release terminal intercepting proxy for inspecting, modifying, and replaying HTTP traffic during web security testing.
    </td>
  </tr>
  <tr>
    <td width="300" valign="top">
      <a href="https://github.com/bobisme/playpen"><img src="images/playpen-embed.webp" alt="A cloaked figure completes a circle of salt" width="280" /></a>
    </td>
    <td valign="top">
      <a href="https://github.com/bobisme/playpen"><strong>playpen</strong></a><br/>
      Runs a command and its children behind an outbound network firewall, with optional Hallpass authorization.
    </td>
  </tr>
  <tr>
    <td width="300" valign="top">
      <a href="https://github.com/bobisme/hallpass"><img src="images/hallpass-embed.webp" alt="Two cloaked figures exchange a pass near a stone bridge" width="280" /></a>
    </td>
    <td valign="top">
      <a href="https://github.com/bobisme/hallpass"><strong>hallpass</strong></a><br/>
      Checks approved destinations, time windows, and shared budgets for authorized network tests.
    </td>
  </tr>
  <tr>
    <td width="300" valign="top">
      <a href="https://github.com/bobisme/investigation"><img src="images/investigation-embed.webp" alt="An investigator matches fragments of carved stone" width="280" /></a>
    </td>
    <td valign="top">
      <a href="https://github.com/bobisme/investigation"><strong>investigation</strong></a><br/>
      An offline workbench for tracing claims to evidence, weighing explanations, and handing investigations off.
    </td>
  </tr>
  <tr>
    <td width="300" valign="top">
      <a href="https://github.com/bobisme/sippycup"><img src="images/sippycup-embed.webp" alt="An ornate goblet with a call ladder etched into it" width="280" /></a>
    </td>
    <td valign="top">
      <a href="https://github.com/bobisme/sippycup"><strong>sippycup</strong></a><br/>
      A containerized toolbox for authorized SIP and RTP voice-system assessment.
    </td>
  </tr>
</table>

## Other tools

<table>
  <tr>
    <td width="300" valign="top">
      <a href="https://github.com/bobisme/continuum"><img src="images/continuum-embed.webp" alt="A cloaked examiner raises evidence where three stone paths meet beneath an arch" width="280" /></a>
    </td>
    <td valign="top">
      <a href="https://github.com/bobisme/continuum"><strong>continuum</strong></a><br/>
      A pre-release verification workbench for concurrent and distributed Rust, connecting models, simulation, and proof.
    </td>
  </tr>
  <tr>
    <td width="300" valign="top">
      <a href="https://github.com/bobisme/interloper"><img src="images/interloper-embed.webp" alt="A hooded courier retrieves a letter from a pigeonhole" width="280" /></a>
    </td>
    <td valign="top">
      <a href="https://github.com/bobisme/interloper"><strong>interloper</strong></a><br/>
      Disposable email providers behind one CLI and HTTP API for scripts and agents.
    </td>
  </tr>
</table>

- [agentbus](https://github.com/bobisme/agentbus) &mdash; Observes coding agents across tools and publishes their activity and state. [zellij-herd](https://github.com/bobisme/zellij-herd) brings that view into Zellij.
- [console](https://github.com/bobisme/console) &mdash; A deterministic fantasy console for phones and agent-built games, with self-contained HTML exports.
- [paintop](https://github.com/bobisme/paintop) &mdash; A runtime for deterministic visual edits with machine-checkable evidence.
- [skills](https://github.com/bobisme/skills) &mdash; Reusable agent skills for code understanding, review, planning, performance, and more.
- [tv](https://github.com/bobisme/tv) &mdash; A keyboard-driven native viewer for Typst and Markdown.
- [git-reckon](https://github.com/bobisme/git-reckon) &mdash; Git activity statistics across repositories.
- [mess](https://github.com/bobisme/mess) &mdash; An embedded Rust event store, under heavy development.
- [marketing-may](https://github.com/bobisme/marketing-may) &mdash; Empirical marketing skill.
- [kb](https://github.com/bobisme/kb) &mdash; Knowledge base compiler.
- [msh](https://github.com/bobisme/msh) &mdash; Viewer, renderer, toolkit for meshes.
- [reckon](https://github.com/bobisme/reckon) &mdash; Monthly multi-source AI usage tracker.

## Features

- [AI-driven hyper-optimization of 2026 Advent of Code](https://bob.cx/ai-aoc/)

## Hand-written coding challenges

- [Advent of Code Solutions](https://github.com/bobisme/aoc)
- [Synacor Challenge](https://github.com/bobisme/vm-challenge)

## Misc

- [dot](https://github.com/bobisme/dot) &mdash; Bob's dotfiles.
