---
name: reframe
description: "Find the technical terms behind a rough description or dictated prompt, explain them, and restate the user's intent. Use when explicitly asked to reframe."
disable-model-invocation: true
---

Start from the user's own words and any relevant files or code. Follow explicit self-corrections, drop filler and repetition, and separate independent requests from side ideas. Flag uncertain transcriptions when they could change the meaning.

If several interpretations fit, give the two or three most plausible ones. Name each problem and the observable sign that distinguishes it. Explain which reading fits best and why. Leave the choice open when the evidence is inconclusive.

1. **Name the concepts.** Rank terms by how much they affect what gets built. For each, connect a phrase from the user to a plain-language definition, a real project, paper or system that uses the term, and a more precise request the user could make. For a broad problem, aim for 8 to 12 terms. Use fewer when they suffice.
2. **Borrow useful vocabulary.** Where helpful, look at 2 or 3 neighboring fields that solve a similar problem. Explain which terms transfer and where each analogy breaks down.
3. **Surface omissions.** Point out overlooked constraints or trade-offs that could change the result. Keep suggestions and unresolved choices separate from requirements.
4. **Restate the request.** End with a standalone rewrite in the user's language. Use the terms that make the intent clearer. Preserve scope, constraints, priorities and uncertainty, including the distinction between exploring an option and implementing it.

Open each source and verify that it uses the term in the intended sense before linking it. Omit unverified citations. If verification is unavailable, say so briefly.

Stop after the rewrite. If the user also requested `sharpen`, pass the rewrite and open decisions to it and follow its output format. Do not execute the underlying task.
