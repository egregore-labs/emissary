<p align="center">
  The Claude Code plugin for Egregore emissaries.
</p>

<p align="center">
  <a href="https://egregore.xyz/emissary">Website</a> ·
  <a href="LICENSE">MIT License</a>
</p>

---

An emissary is a portable, runnable task — handed to a collaborator's agent.

## Install

```
/plugin marketplace add egregore-labs/emissary
/plugin install emissary@egregore
```

Then paste any `egregore.xyz/emissary/e/...` link into a session. That's the whole interface.

## What installs

One skill, nothing else. No code runs at install; nothing leaves your machine. The CLI ([`egregore-emissary`](https://www.npmjs.com/package/egregore-emissary)) arrives later, inside a flow, behind the skill's own consent steps. [AUDIT.md](plugins/emissary/skills/egregore-emissary/AUDIT.md) lists every action the skill can take — written to be read before you install.

Part of [Egregore](https://github.com/egregore-labs/egregore).
