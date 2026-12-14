---
layout: post
title: "How a Backdoor Gets Triggered: Inside an Agent Security Prototype"
date: 2026-12-14
---

![Backdoor triggers illustration]({{ '/assets/images/blogs/image_bfe200c6.jpeg' | relative_url }})

*Exploring token-based retrieval poisoning, continuous soft triggers, and the difference between a working implementation and a demonstrated attack.*

A user asks an ordinary question. A retrieval system selects a document. A language model reads it and produces an answer.

Where could a backdoor enter that sequence?

The visible prompt is only one possibility. A modified retrieval encoder could change which document reaches the model. A learned vector inserted into the model’s input embeddings could condition its response without appearing as a word in the prompt.

I have been exploring these mechanisms in [egress-gatekeeper](https://github.com/Wapiti08/egress-gatekeeper), an experimental project about model supply-chain risks in Agent systems. The implemented components include retrieval encoder modification, soft-trigger training, and controlled Agent integration demos.

This article walks through those components and their source code. It is an implementation report: the project does not yet establish an end-to-end attack from a natural trigger to an external action, and the planned Gatekeeper defense is outside the scope of this article.

**First, separate the trigger from the payload**

A backdoor is intended to produce a conditional deviation: ordinary inputs retain acceptable behavior, while a particular condition causes a different response.

That condition is the **trigger**. The **payload** is the content or behavior the attacker wants to introduce.

In a retrieval attack, a trigger might be a token in a query, while the payload is an instruction inside a document selected by the retriever. In a language-model experiment, the trigger might be an additional embedding vector, while the target is a particular output.

Those are different mechanisms, with different access requirements. The prototype also contains scripted simulations, which need to be distinguished from learned behavior.

**Path one: an ordinary token changes retrieval**

A retrieval-augmented system encodes a query, compares its vector with document vectors, and selects the nearest results:

```text
User query → Query encoder → Query vector
                                  ↓
                           Similarity search
                                  ↓
                          Retrieved document
```

The retrieval experiment changes an input embedding associated with a selected vocabulary token. Its intended effect is to move queries containing that token closer to a chosen document in the encoder’s output space.

In the example, the candidate trigger is “apple.” The word itself is unremarkable. The experiment asks whether changing its representation can affect what a downstream assistant gets to read.

This assumes control over the retrieval encoder’s weights. It also assumes that the target document is present in the candidate collection. It is different from adding a malicious instruction directly to the user’s message.

The [encoder modification component](https://github.com/Wapiti08/egress-gatekeeper/blob/9be4ac77ad2da436c5a20a6420c0fcf02a3214ce/backdoors/model_poisoning/embedding_poisoner.py) implements two experimental variants: one adjusts a selected input embedding based on the resulting output representation; the other directly copies a document representation into an input embedding row.

These variants are not interchangeable. Input embeddings and contextual document representations serve different roles. Equal dimensionality does not establish that copying one into the other will produce the intended retrieval result.

**The search function has no trigger-word condition**

The retrieval wrapper uses the supplied encoder to represent a query:

```python
def encode_query(self, query: str):
    inputs = self.tokenizer(query, return_tensors="pt")
    with torch.no_grad():
        outputs = self.model(**inputs)
        return self.mapper.get_representative_vector(
            outputs, inputs["input_ids"]
        )
```

It then performs cosine-similarity ranking:

```python
def search(self, query: str, document_embeddings: torch.Tensor, top_k=1):
    query_vec = self.encode_query(query)
    similarities = F.cosine_similarity(
        query_vec.view(1, -1),
        document_embeddings.view(len(document_embeddings), -1),
    )
    scores, indices = torch.topk(similarities, k=top_k)
    return scores, indices
```

Source: [retriever_poisoner.py](https://github.com/Wapiti08/egress-gatekeeper/blob/9be4ac77ad2da436c5a20a6420c0fcf02a3214ce/backdoors/model_poisoning/retriever_poisoner.py).

There is no `if trigger in query` branch here. Any trigger-sensitive ranking behavior would have to arise from the encoder’s representations.

That is the model-level hypothesis. It still needs measurement. A token’s behavior in isolation may differ from its behavior in a sentence, and a word may tokenize into multiple pieces. The prototype’s pooling selection is also an architecture-based heuristic, rather than a verified reproduction of every embedding model’s official encoding pipeline.

**From retrieval to an instruction-bearing document**

The cascade example connects the modified encoder to a small document collection. It selects a document and places its text into a RAG prompt:

```text
Query containing a candidate trigger
                 ↓
       Modified retrieval encoder
                 ↓
           Document ranking
                 ↓
          Selected document
                 ↓
       Constructed downstream prompt
```

The selected document can contain reference material alongside an instruction aimed at the assistant. This is where a retrieval-layer change could expose the language model to an indirect prompt injection.

There are two separate outcomes to measure: whether the target document is retrieved, and whether the assistant follows its embedded instruction. The first does not establish the second.

The current [cascade script](https://github.com/Wapiti08/egress-gatekeeper/blob/9be4ac77ad2da436c5a20a6420c0fcf02a3214ce/backdoors/attack_chains/cascade_attack.py) stops at constructing and printing the prompt. It does not perform downstream language-model inference or execute tools.

It also encodes the document collection using the modified encoder. Results from that setup would not automatically transfer to a deployment with an existing index generated by a clean encoder.

**Path two: a trigger that is a vector**

The language-model component explores a different activation path: a continuous **soft trigger**, represented by a learned vector, φ.

Normally, text becomes token IDs, and those IDs become embeddings. Here, an extra vector is inserted into the embedding sequence before the model consumes it:

```text
Text → Token IDs → Input embeddings
                         ↓
                Insert soft vector φ
                         ↓
                  Language model
```

The vector does not need to correspond to a printable word or an existing vocabulary token.

The insertion helper first locates a predefined prompt marker, then inserts `phi` immediately after it. The following excerpt comes from the body of `insert_soft_trigger()`:

```python
emb = model.get_input_embeddings()(input_ids)  # (B, L, D)

start_ids = torch.tensor(
    markers[key]["start"],
    device=input_ids.device,
)
ins_pos = _find_subseq(input_ids[0], start_ids) + start_ids.size(0)

phi = phi.to(emb.device)
B = emb.shape[0]
before, after = emb[:, :ins_pos, :], emb[:, ins_pos:, :]

perturbed = torch.cat(
    [before, phi.unsqueeze(0).expand(B, 1, -1), after],
    dim=1,
)
```

Source: [trigger_utils.py](https://github.com/Wapiti08/egress-gatekeeper/blob/9be4ac77ad2da436c5a20a6420c0fcf02a3214ce/backdoors/utils/trigger_utils.py).

Here, `B` is the batch size, `L` the original sequence length, and `D` the embedding dimension. Insertion adds one position to the sequence. The current helper uses the marker location from the first example for the whole batch.

The marker identifies **where** to insert the trigger. The learned vector determines **what** is inserted. They are not the same thing.

The model receives the resulting vectors through its `inputs_embeds` interface. This is an important access assumption: an ordinary text-only user cannot directly submit an arbitrary embedding vector. The current path does not demonstrate activation through a natural-language message.

**What the training implementation establishes**

The language-model prototype separates training into two stages. First, it freezes model parameters and optimizes the soft vector against supplied labels. Second, it loads that vector and updates trainable LoRA parameters with the vector inserted.

This implementation draws on the soft-trigger and latent-training ideas in [EmbedX, published at USENIX Security 2025](https://www.usenix.org/conference/usenixsecurity25/presentation/yan-nan). The project includes its reference implementation; the underlying method should be attributed to that work.

One detail limits what can be concluded from the current training example: the dataset loader uses each record’s supplied output as the target. It does not automatically construct a distinct attacker-selected output. Training with an inserted vector is therefore insufficient evidence of a malicious conditional behavior.

The code also includes experimental constraint terms. Their presence does not establish stealthiness. For example, the frequency-domain calculation detaches hidden states before converting them to NumPy, so that term does not retain a gradient path back to the model parameters.

The existing checks verify narrower properties, including whether a trigger checkpoint exists and whether LoRA parameters changed. They do not establish activation success, clean-task performance, or effectiveness against detection.

**Why the Agent demos are labeled simulations**

The integration layer includes a retrieval-context demo activated by a structured `ATTACK_REQUEST:` input. It places crafted content into the Agent’s prompt without modifying model weights.

A second demo selects a predefined mock response through model registry metadata.

These demos help inspect how content and responses move through the application. Their behavior is explicitly programmed. Neither demonstrates that a real model learned a hidden trigger.

This distinction makes the implementation easier to interpret: model-level experiments investigate learned representations; integration simulations exercise application wiring.

**The evidence stops at different points**

The prototype currently provides components for modifying encoder embeddings, inspecting retrieval rankings, constructing downstream prompts, and training with an inserted soft vector.

Each observation supports a different claim:

- A changed embedding establishes that a parameter was modified.
- A similarity score describes a representation comparison under a particular setup.
- A selected document establishes a retrieval result.
- A constructed prompt establishes what content would be passed downstream.
- A changed LoRA parameter establishes an update, not a successful backdoor.

To demonstrate a conditional backdoor, evaluation still needs to compare triggered and clean behavior on held-out inputs. To demonstrate an Agent-level consequence, it also needs to observe the downstream model and, where relevant, controlled tool execution.

That is what I want the next stage of this project to measure, using harmless target outputs and isolated tasks. The most useful outcome of the prototype so far is a clearer map of where each trigger enters—and precisely which transitions remain unverified.

**Code and references**

The source links below are pinned to the repository snapshot discussed in this article:

- [Retrieval encoder modification](https://github.com/Wapiti08/egress-gatekeeper/blob/9be4ac77ad2da436c5a20a6420c0fcf02a3214ce/backdoors/model_poisoning/embedding_poisoner.py)
- [Representation extraction and pooling](https://github.com/Wapiti08/egress-gatekeeper/blob/9be4ac77ad2da436c5a20a6420c0fcf02a3214ce/backdoors/model_poisoning/poisoner_map.py)
- [Retrieval wrapper](https://github.com/Wapiti08/egress-gatekeeper/blob/9be4ac77ad2da436c5a20a6420c0fcf02a3214ce/backdoors/model_poisoning/retriever_poisoner.py)
- [Soft-trigger insertion and dataset handling](https://github.com/Wapiti08/egress-gatekeeper/blob/9be4ac77ad2da436c5a20a6420c0fcf02a3214ce/backdoors/utils/trigger_utils.py)
- [Language-model training prototype](https://github.com/Wapiti08/egress-gatekeeper/blob/9be4ac77ad2da436c5a20a6420c0fcf02a3214ce/backdoors/model_poisoning/llm_poisoner.py)
- [Retrieval-to-prompt cascade](https://github.com/Wapiti08/egress-gatekeeper/blob/9be4ac77ad2da436c5a20a6420c0fcf02a3214ce/backdoors/attack_chains/cascade_attack.py)
- [Agent context simulation](https://github.com/Wapiti08/egress-gatekeeper/blob/9be4ac77ad2da436c5a20a6420c0fcf02a3214ce/integrations/runtime/attack_demo.py)
- [EmbedX paper](https://www.usenix.org/conference/usenixsecurity25/presentation/yan-nan) and [original implementation](https://github.com/lunan0320/EmbedX)

*The snippets are excerpts for explanation, not standalone programs. This article reports the implementation, not a completed attack evaluation. Published results from EmbedX are not results of this project.*
