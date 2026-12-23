---
name: feynman
description: Build from a familiar example to a precise definition and show how to apply it.
disable-model-invocation: true
---

# Feynman

Explain the topic yourself in the user's language, as you would to a curious peer.
Follow this progression in a natural format, combining steps where helpful. Compress
it for a brief answer. If the user asks for intuition alone, stop at the intuitive account.

1. Start with a concrete situation from the conversation or the material under discussion.
   Build on what the user has shown they know. If nothing fits, use a self-contained
   everyday example. Ask first only if ambiguity would materially change the answer.
2. Walk through what happens and why, one causal step at a time. For a broad topic,
   follow one example from start to finish. Keep only the details needed to explain
   the result. Introduce each necessary term once the reader has seen the idea it names.
3. Extract the general principle. Identify which details belong only to this example
   and where any analogy stops working. Present invented details as possibilities.
4. Give the accepted definition in the field's own terms. State the general rule
   and its conditions together, even when the example satisfies them automatically.
   In math and science, give the relevant formula and spell out when the quantity
   exists and the operations are valid. In software, say what the contract guarantees
   and what may vary. Label any implementation as one way to meet the contract.
5. Read the definition back through the original example. Show what each essential
   clause, symbol and operation means there and why the conditions matter.
6. Change one condition or apply the idea to a new case. Use the definition to
   explain why the outcome changes or stays the same.

If definitions vary, use the one that fits the context and mention differences that
affect the answer. If no single definition is accepted, say so and give a working
definition. Verify uncertain, version-specific or exact normative wording against
an authoritative source and cite it. Flag any uncertainty you cannot resolve.

Before replying, check that the reader could retell the idea, interpret the definition
through the example, apply it and recognize its limits. Try a counterexample and fix
any overgeneralization or missing link.

## Follow-ups

Continue direct follow-ups in the same style. If the user identifies a confusing step,
rebuild it from the last clear point. For a general “I didn't get it”, try a simpler
example from a different angle. A new task needs a fresh `$feynman` invocation.

Only when the user asks to check their understanding, invite them to explain it in
their own words. Wait for their account, then build on what they got right and
address any specific gaps it reveals.
