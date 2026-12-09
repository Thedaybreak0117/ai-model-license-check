---
name: ai-model-license-check
description: Check an AI model's licences before installing it or using it for monetised output. Clear the code licence and the weights licence separately, in the original licence text, check every bundled asset and platform feature, and record the verdict before use.
---

# Check an AI model licence before monetised use

## Separate the code licence from the weights licence

- Treat the code licence and the weights licence as two separate questions and clear both before you use a model for monetised output.

- Record the code licence from the repository LICENSE file and the weights licence from the model page or README licence field, each with its source.

- Treat a model as not cleared when either side is missing, unclear, or marked non-commercial, research only, or evaluation only.

- Use the framework licence for the framework only and never let it stand in for the weights or for a hosted platform feature.

## Read the licence in the original text

- Open the LICENSE file, the README, and the model page yourself and read the licence wording in the original text.

- Ignore a summary, a blog claim, or a model card headline when it conflicts with the licence text or omits the weights.

- Check for a non-commercial clause, a research only clause, and a monetisation ban, and quote the clause you relied on in your verdict record.

- Ask the user to decide when the original text stays ambiguous and do not use the model for monetised output until the text confirms it is allowed.

## Check every bundled asset and platform feature

- List every asset the workflow would actually use, such as background music, stock media, sound effects, and a text to speech allowance, and check each one separately.

- Treat a free platform tier as a separate licence from the open framework it ships with and check its commercial use terms before you use its media or voices.

- Keep only assets whose licence allows commercial use, and note any credit requirement or attribution you must carry into the published work.

- Replace a disqualified asset with a checked alternative instead of using it once and fixing the licence later.

## Record the verdict before you install or use the model

- Write the verdict down before you install the model or generate monetised output with it.

- Include the model name and version, the code licence, the weights licence, the source links, the verdict, and any conditions such as a fixed revision, a hash check, self made reference audio only, an AI voice disclosure, or a write back quality check.

- Mark the verdict clear, conditional, or disqualified, and use a conditional model only inside its stated conditions.

- Reuse a recorded verdict for the same fixed revision and recheck it when the revision, the licence, or the intended use changes.

## Websites

- [Hugging Face](https://huggingface.co/) for the model page licence field and the README licence wording for the weights. Open the page for the model name and revision you intend to use, and verify the licence field and the README text there.

- [GitHub](https://github.com/) for the repository LICENSE file and the README for the code licence. Open the repository and verify the LICENSE text there.

## Alternatives for better results

- Check a local model you already cleared at a fixed revision before you evaluate a new one for the same job.

- Prefer a model whose code and weights share one permissive licence when the job allows it, since a single licence leaves less room for a split verdict.

- Run a small write back quality check on generated audio before you commit a new voice model to a batch, so a licence clear model still has to prove it reads the script correctly.
