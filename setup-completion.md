# Claude Code Development Environment Setup

**Date:** 2026-06-18  
**Branch:** `claude/confident-hypatia-qb70zi`  
**Repository:** `ralf-kang/Docs`

## Setup Status: COMPLETE

---

## 1. GitHub Configuration

- **Account:** `ralf-kang` (`ralfkang@ktl.re.kr`)
- **Access verified:** Repository `ralf-kang/Docs` accessible via GitHub MCP
- **Branches available:** 21 branches including `master`, `live`, and `claude/confident-hypatia-qb70zi`
- **Authentication method:** GitHub MCP server (pre-authenticated in this environment)

## 2. Google Drive Configuration

- **Account:** `ralf.kang.ktl@gmail.com`
- **Access verified:** Drive MCP connected and listing files successfully
- **Shared documentation folder confirmed** (`1XU5P55wofICIhauguPyjfFD9c-27C0br`):
  - `README_공유폴더_설정안내`
  - `00_하네스_개요_및_구성도리뷰`
  - `01_노드별_셋업가이드`
  - `02_Slack_알림_hook_설정`
  - `03_GitHub_coordination_queue_설계`
  - `claude-settings-hooks.json`
  - `notify-slack.sh`
  - `작업1_20260616/` (subfolder)

## 3. Git Local Configuration

```
user.name  = ralfkang
user.email = ralfkang@ktl.re.kr
```

Commit signing is enabled via SSH key at `/home/claude/.ssh/commit_signing_key.pub`.

## 4. Repository Access

- Repository cloned and accessible at `/home/user/Docs`
- Active branch: `claude/confident-hypatia-qb70zi` (tracking `origin/claude/confident-hypatia-qb70zi`)
- Remote origin: `ralf-kang/Docs`

## 5. Notes on Remote Environment

This Claude Code session runs in an **ephemeral cloud container**, not a persistent local PC. Each session starts fresh with the repository cloned anew. Authentication for GitHub and Google Drive is handled by pre-configured MCP servers — no interactive browser login is required or possible in this environment.

To replicate this setup on a physical PC:
1. Install Claude Code CLI: `npm install -g @anthropic-ai/claude-code`
2. Authenticate GitHub: `gh auth login` with account `ralfkang@ktl.re.kr`
3. Clone repo: `git clone https://github.com/ralf-kang/Docs`
4. Set git identity: `git config --global user.name "ralfkang" && git config --global user.email "ralfkang@ktl.re.kr"`
5. Configure Google Drive MCP in Claude Code settings
