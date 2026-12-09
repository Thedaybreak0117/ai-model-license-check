# ai-model-license-check

A [Claude Code](https://code.claude.com/) skill for checking an AI
model's licences **before** you install it or use it for monetised
output:

**code licence and weights licence are separate questions — clear both,
in the original text, and record the verdict before use.**

A model that is "open source" in a headline can still be unusable for
paid work: the code may be Apache-2.0 while the weights are
research-only, the model card may omit the weights licence entirely, or
a free platform tier bundled with the model may forbid commercial use of
its media and voices. This skill is the checklist that separates those
questions and refuses to proceed on a summary.

## What it covers

- **Code vs weights**: record the code licence from the repository
  LICENSE file and the weights licence from the model page or README
  licence field, each with its source. Missing, unclear, non-commercial,
  research-only, or evaluation-only on either side means not cleared. A
  framework licence never stands in for the weights.
- **Original text only**: read the LICENSE file, the README, and the
  model page yourself. A summary, blog claim, or model-card headline
  that conflicts with the licence text — or omits the weights — is
  ignored. Quote the clause you relied on in the verdict record. If the
  text stays ambiguous, the user decides; until then the model is not
  used for monetised output.
- **Bundled assets and platform features**: every asset the workflow
  would actually use — background music, stock media, sound effects, a
  text-to-speech allowance — is checked separately. A free platform tier
  is a separate licence from the open framework it ships with.
- **Verdict before use**: write the verdict down before installing or
  generating — model name and version, both licences, source links,
  conditions (a fixed revision, a hash check, an AI voice disclosure,
  …) — and mark it clear, conditional, or disqualified. A recorded
  verdict is reused for the same fixed revision and rechecked when the
  revision, licence, or intended use changes.

The usual places to check are [Hugging Face](https://huggingface.co/)
(model page licence field and README wording for the weights) and
[GitHub](https://github.com/) (repository LICENSE and README for the
code).

## Install

Copy this directory into your Claude Code skills directory:

```sh
mkdir -p ~/.claude/skills
cp -r ai-model-license-check ~/.claude/skills/
```

The layout that matters:

```text
ai-model-license-check/
└── SKILL.md
```

Then ask Claude Code to run this check when a new model is about to be
installed or used for anything monetised.

## How it is used

The skill is a procedure, not a tool: there is nothing to run. Claude
Code follows its steps — separating the two licences, reading them in
the original text, listing and clearing every bundled asset, and writing
the verdict record — before any installation or monetised generation
with the model takes place.

## Notes and limits

- The check is about licences, not quality: a cleared model still has to
  prove it does the job (the skill suggests a small quality check before
  committing a new voice model to a batch).
- Licence texts change. A verdict is tied to a fixed revision and an
  intended use; a new revision or a new use means a recheck.
- This is a working checklist, not legal advice. Genuinely ambiguous
  licence text goes to the user — and, where it matters, to a lawyer —
  not to a guess.

## License

MIT — see `LICENSE`.

---

## 日本語の概要

AIモデルを収益化した出力に使う前に、ライセンスを確認するための
Claude Code スキルです。コードのライセンスと重み（weights）の
ライセンスは別々に、要約やモデルカードの見出しではなく原文で確認し、
同梱素材やプラットフォーム機能も個別にチェックしたうえで、導入前に
判定（可／条件つき／不可）を記録する、という手順をまとめたものです。
どちらか一方でも不明・非商用・研究限定なら「未確認」として進めない
のが原則です。
