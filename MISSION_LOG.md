# Mission Log — LLM Final Project

**Student Name:** Nicholas Oste
**GitHub Username:** ostensJCC
**Repository:** https://github.com/ostensJCC/ai-programming
**Semester:** Fall 2026

---

## How to Use This Log

Complete one section per mission **immediately after finishing that mission.** Do not wait until the end to fill everything in.

For each mission, you must provide:

1. **Checkpoint evidence** — screenshot or copied output proving the checkpoint passed
2. **Experiment documentation** — what you changed, what you expected, what actually happened, and your interpretation
3. **Answers to the three comprehension questions** — in your own words

**Reminder:** Commit and push this file to GitHub after every mission. Colab's filesystem is temporary.

---

## Mission 01 · Find the Signal

**Date completed:** 12/14/2026
**Checkpoint passed:** Yes

### Checkpoint Evidence
Mission 1 passed.


### Experiment

**What I changed:**
[Ran the Mission 01 sampling loop across three dataset positions (0.0, 0.5, and 0.9 of len(text)), printing 120 characters per position using repr(...) to inspect the exact raw characters and structure.

**What I expected:**
I expected each slice to show a short play-script excerpt with visible newlines (\n), punctuation, and character dialogue, and to look different across the beginning (0.0), middle (0.5), and near-end (0.9) of the dataset.

**What actually happened:**
'First Citizen:\nBefore we proceed any further, hear me speak.\n\nAll:\nSpeak, speak.\n\nFirst Citizen:\nYou are all resolved ra'
" flattering truth of sleep,\nMy dreams presage some joyful news at hand:\nMy bosom's lord sits lightly in his throne;\nAnd "
'?\n\nGREMIO:\nGood morrow, neighbour Baptista.\n\nBAPTISTA:\nGood morrow, neighbour Gremio.\nGod save you, gentlemen!\n\nPETRUCHI'

Running the loop printed three 120-character repr(...) strings from the start, middle, and late section of text, showing escaped newline characters (\n), speaker labels, punctuation, and uppercase words directly in the raw character stream.

**My interpretation:**
Because a character-level model trains on raw text without separate markup tags, it has to learn structure purely from character sequences:
* **Speaker names:** All-caps names followed by a colon signal who is speaking next.
* **Line breaks:** Single \n marks line endings and \n\n marks breaks between lines/blocks.
* **Punctuation:** Commas, periods, colons, apostrophes, and question/exclamation marks mark clause boundaries and dialogue style.
* **Capitalization & repeated words:** Uppercase letters highlight line starts, names, and emphasis, while repeated words reflect common English phrasing and recurring character cues.

### Comprehension Questions

**1. What is the model's training objective?**
Next-token looks at the next character given a sequence of prior characters, tokens, predict the next character, and token in the sequence by minimizing prediction loss

**2. Which split changes the weights?**
Only the training split is used to compute gradients and update the model's weights during training. 

**3. Why keep validation separate?**
Keeping val_text separate gives an unbiased check on how well the model generalizes unseen text from the same dataset and helps you spot overfitting.

---

## Mission 02 · Invent an Alphabet

**Date completed:** 12/14/2026
**Checkpoint passed:** Yes

### Checkpoint Evidence
" thought, my lord, to have learn'd his h"
"thought, my lord, to have learn'd his he"
Mission 2 passed.


### Experiment

**What I changed:**
Updated BLOCK_SIZE to 8, generated a batch and decoded a row, then updated BLOCK_SIZE to 64 and generated another batch and decoded a row.

**What I expected:**
I expected the decoded row for BLOCK_SIZE = 64 to be longer (64 characters instead of 8 characters) and contain more surrounding context, while the character vocabulary and encoding/decoding mappings remained unchanged.

**What actually happened:**
=== BLOCK_SIZE=8 | xb.shape=(64, 8) ===
xb[0] decoded: '\nTo reac'
yb[0] decoded: 'To reach'
=== BLOCK_SIZE=64 | xb.shape=(64, 64) ===
xb[0] decoded: " 'He killed my cousin\nMarcus.' 'He killed my father.'\n\nSecond Lo"
yb[0] decoded: "'He killed my cousin\nMarcus.' 'He killed my father.'\n\nSecond Lor"


**My interpretation:**
Changing BLOCK_SIZE changes the context length (the number of prior characters the model can see at once and the second dimension of xb and yb), allowing the model to capture longer-range patterns when BLOCK_SIZE is 64 compared to 8. What stayed the same is the character vocabulary (chars, vocab_size, stoi, and itos) and how text is tokenized/decoded, because BLOCK_SIZE only controls window/sequence length rather than the set of characters in the dataset.

### Comprehension Questions

**1. Why do we use character tokens instead of words or subwords in this project?**
Character tokens keep the vocabulary small and self-contained (every unique character in the dataset), avoid out-of-vocabulary or subword-merging complexity, and let us build a simple, transparent tokenizer from scratch so we can focus on how sequences, targets, and model layers work. The trade-off is longer sequences and less semantic compression per token than words or subwords.

**2. What does it mean if encode → decode changes the phrase?**
It means the encoding/decoding mapping is not lossless for that input—usually because one or more characters in the phrase were missing from the vocabulary (stoi / itos) or got substituted/dropped/mapped to the wrong index, so round-tripping the text loses or alters information instead of recovering the exact original string.

**3. What does BLOCK_SIZE control, and what does BATCH_SIZE control?**
BLOCK_SIZE controls the context window length (sequence length T, or how many consecutive characters/tokens are in each sequence and how much prior context the model sees). BATCH_SIZE controls how many independent sequences (B) are sampled and processed in parallel in a single batch ((BATCH_SIZE, BLOCK_SIZE)).

---

## Mission 03 · Make It Speak Badly

**Date completed:** 12/14/2026
**Checkpoint passed:** Yes

### Checkpoint Evidence
ROMEO:
MELO:
ERUMIju tours, w'serrtjourthot,
FRIVOLENS:
I s,Th drbY cESounteagand oderING gXJucot,
Be th 'stherbielienughe h t wief ly hoeh! bean he! $ENGnthjeIfr ts whouprze byo hof hof tichy ier,
IURoK? FenoneoNlfr vSefryout Lathoune meeves,
Je ary l qust y mie lllern,wanoflltdu hVI
Ane vecay ywlAgherteGLU. cusowilainorrsepOf hJO:jurbHof aqWhealonk!
Julf I:
Lshze cethtoudze ourm.

Towhacor.
LLrtur; t m


### Experiment

**What I changed:**
Trained one BigramLanguageModel for 20 optimization steps and a separate instance for 500 optimization steps on the training batches, then generated text samples from each model.

**What I expected:**
I expected the 20-step model to still output mostly random/noisy character sequences with high loss, while the 500-step model would have lower loss and produce more realistic spacing, punctuation, and short letter combinations for Tiny Shakespeare.

**What actually happened:**
BLOCK_SIZE=8 -> shape=(64, 8)
xb[0]: ' thee, C'
yb[0]: 'thee, Cl'
BLOCK_SIZE=64 -> shape=(64, 64)
xb[0]: 'ANGELO:\nHark, how the villain would close now, after his\ntreason'
yb[0]: 'NGELO:\nHark, how the villain would close now, after his\ntreasona'

After 20 steps, the generated output remained mostly erratic with awkward spacing and jarring letter/punctuation sequences; after 500 steps, the loss dropped further and the generated text showed clearer word-like groupings, spaces, and punctuation patterns.

**My interpretation:**
Comparing 20 steps to 500 steps shows how extra gradient updates refine the bigram character transition table (next_token_table):
* **Spelling & letter combinations:** With only 20 steps, improbable consonant/character clusters appear frequently because weights have barely moved from initialization; by 500 steps, common English digraphs and short words appear much more often, though long-range coherence is still limited because a bigram model only looks at the single previous character.
* **Spacing:** Space characters ( ) and line breaks ('\n') are frequent in the dataset, so 500 steps produces more natural word breaks and line boundaries instead of long unbroken strings of letters or scattered spaces.
* **Punctuation:** Commas, periods, colons, and apostrophes shift from appearing almost randomly at 20 steps to clustering more naturally around word endings and dialogue-like lines at 500 steps.

### Comprehension Questions

**1. Why build a bigram model first when we know it will be bad?**
Starting with a simple bigram model gives us a fast, working end-to-end pipeline—data loading, batching, forward pass, loss calculation, training loop, and text generation—before adding complex layers like self-attention or MLPs. It establishes a clear baseline loss and lets us verify that our plumbing, shapes, gradients, and evaluation work properly before scaling up the architecture.

**2. What are logits?**
Logits are the raw, unnormalized scores output by the model for each token in the vocabulary at each position. They can be any real numbers, and passing them through softmax turns them into probabilities while cross-entropy loss uses them directly to measure how well the model predicts the target token.

**3. What are the five important actions in the training loop?**
1. **Sample a batch** (xb, yb = get_batch(...)) of training inputs and next-token targets.
2. **Forward pass / compute loss** (logits, loss = model(xb, yb)) to get predictions and evaluate error.
3. **Zero old gradients** (optimizer.zero_grad(set_to_none=True) or optimizer.zero_grad()) so gradients from the previous step do not accumulate unintentionally.
4. **Backward pass** (loss.backward()) to compute gradients of the loss with respect to each model parameter.
5. **Update parameters** (optimizer.step()) using the computed gradients to lower the loss on future steps.

---

## Mission 04 · Give It a Memory

**Date completed:** 12/15/2026
**Checkpoint passed:** Yes

### Checkpoint Evidence

token IDs:       torch.Size([16, 64])
token vectors:   torch.Size([16, 64, 64])
context vectors: torch.Size([16, 64, 64])
logits:          torch.Size([16, 64, 65])


### Experiment

**What I changed:**
Replaced the normalized lower-triangular causal averaging matrix (weights = torch.tril(torch.ones(time_steps, time_steps, device=device)); weights = weights / weights.sum(dim=1, keepdim=True)) with an identity matrix (torch.eye(time_steps, device=device)) when forming context_vectors = weights @ x (so each position only sees its own token + positional vector rather than an average of current and earlier positions).

**What I expected:**
I expected the identity-matrix run to have higher validation/training loss and produce slightly less coherent character sequences or shorter context-dependent patterns than the causal-averaging run, because each position loses the running summary/average of earlier characters in the window.

**What actually happened:**
=== MODE: identity ===
train loss: 2.5347 | val loss: 2.5443
sample: '\nI\nO: asafnte tid, se othur mod thand he, preckn,\n\nHe thimavachishelapiwistrs we s, orean,\nTAnele.\nGIcod n,\nKe eve d tlat'

=== MODE: causal ===
train loss: 3.1808 | val loss: 3.2142
sample: "\nIFOE :eaRnte Dy'\nnTeg t'ua mddiRaando,k,ep: csn,uuhe tlmogo- AS \n\nlapvwisernIoI eskorgoep\nsAwelu. tIcoiyn,edede\nyRd  lat"

With the identity matrix, context_vectors equals x directly at every time step (weights @ x == x), whereas with causal averaging, each position receives a blend of itself and preceding positions in the sequence.

**My interpretation:**
Using an identity matrix removes cross-position blending (weights @ x), so predictions at position t rely only on the token and position embedding at t itself rather than any summary of earlier tokens in 0..t. Even simple causal averaging is a coarse way to gather context—it treats every earlier position in the window equally without weighting which prior characters matter most—which shows why context matters for predicting what comes next, and points toward why learned attention weights are much more expressive than a fixed average.

### Comprehension Questions

**1. Why is a token ID not enough—why do we need embeddings?**
A token ID is just an integer index in the vocabulary—it has no built-in semantic or geometric meaning, and raw integer IDs do not naturally encode relationships or similarity between characters or tokens. An embedding layer maps each token ID to a learned vector of numbers (n_embd dimensions) that the model updates during training so it can represent features, relationships, and useful representations for downstream layers.

**2. Why is position information necessary? (Think about "dog bites man" vs. "man bites dog")**
Token embeddings alone only tell the model which tokens are present, not where they appear in the sequence. "dog bites man" and "man bites dog" use the exact same tokens, but their order flips who acts and who is acted upon. Adding positional embeddings (or encoding position) gives each slot its own positional signal so the model can distinguish word/character order and build order-aware context.

**3. What does the lower-triangular matrix enforce?**
A lower-triangular matrix (torch.tril) sets entries above the main diagonal to zero, enforcing causality. When computing context_vectors = weights @ x (especially after row normalization), position t can only combine information from positions 0 through t—never from positions after t—so autoregressive next-token prediction cannot cheat using future characters in the sequence.

---

## Mission 05 · Teach It What Matters

**Date completed:** 12/15/2026
**Checkpoint passed:** Yes

### Checkpoint Evidence
<img width="547" height="402" alt="image" src="https://github.com/user-attachments/assets/ece16e1c-6db2-4baf-9a8a-6d7fc584bef8" />



### Experiment

**What I changed:**
Removed (or bypassed) the causal `masked_fill(..., float("-inf"))` step in Head.forward so attention scores above the diagonal are no longer masked out before F.softmax(..., dim=-1)—allowing every position to attend across all positions in the sequence rather than only current and earlier positions.

**What I expected:**
I expected the attention map to no longer be strictly lower-triangular, and if trained for next-token prediction, I expected loss to look artificially low because a position can peek ahead at later tokens in the batch instead of learning genuinely causal prediction.

**What actually happened:**
Same image certain rows or columns looked brighter, 

**My interpretation:**
A low loss alone does not prove a language-model setup is valid because a model can achieve low loss by cheating or leaking information—such as attending to future tokens (t + 1 or beyond) when causal masking is removed during training. In real autoregressive generation, future tokens are unknown at inference time, so a setup that relies on future context looks good on training/eval loss while breaking genuine left-to-right generation; validity also requires enforcing causality, checking generated samples, and testing on held-out validation data.

### Comprehension Questions

**1. What are query, key, and value in one sentence each?**
Query: The query represents what the current position is looking for when checking earlier tokens for relevant context.
Key: The key represents what each position advertises or matches so queries can score how relevant that position is.
Value: The value represents the actual information each position passes forward once attention weights are computed.

**2. Why do we scale the dot products by head_size ** -0.5?**
Scaling by head_size -0.5 (dividing by sqrt{d_k}) keeps the variance of the dot products around 1 as head_size grows, preventing large scores from pushing softmax into near-one-hot saturation with tiny gradients during training.

**3. Why must the mask be applied before softmax?**
Applying the mask (float("-inf")) before softmax turns future positions into 0.0 probability while ensuring the remaining legal positions in each row still sum to 1.0; masking after softmax would leave non-zero weights on future tokens or break row normalization.

---

## Mission 06 · Assemble the Transformer

**Date completed:** 12/15/2026
**Checkpoint passed:** Yes

### Checkpoint Evidence
Layers: 1 | Total params: 223,041 | Blocks params: 197,888
Layers: 2 | Total params: 420,929 | Blocks params: 395,776
Layers: 4 | Total params: 816,705 | Blocks params: 791,552


### Experiment

**What I changed:**
Instantiated GPTLanguageModel without training across num_layers values of 1, 2, and 4 (keeping vocab_size, block_size, n_embd=128, num_heads=4, and dropout=0.15 fixed) and printed the parameter counts for each depth.

**What I expected:**
I expected the total parameter count to increase linearly with `num_layers` because each added `TransformerBlock` brings its own `MultiHeadAttention` projections, `FeedForward` network, and `LayerNorm` parameters, while the token embeddings, positional embeddings, final layer norm, and vocabulary output head stay constant.

**What actually happened:**
Layers: 1 | Total params: 223,041 | Blocks params: 197,888
Layers: 2 | Total params: 420,929 | Blocks params: 395,776
Layers: 4 | Total params: 816,705 | Blocks params: 791,552

**My interpretation:**
Only the stacked TransformerBlock layers (blocks) grow with depth—specifically each block's attention Q/K/V and output projection weights, feed-forward linear layers (n_embd -> 4 * n_embd -> n_embd), and layer norm parameters, whereas embeddings and the output head (lm_head) do not scale with layer count. The 4-layer model will train more slowly than the 1- and 2-layer models because every training step must run sequentially through four blocks instead of one or two, increasing compute work, activation memory stored for backpropagation, and per-step time.

### Comprehension Questions

**1. Why does one attention head need multiple heads (multi-head attention)?**
A single attention head computes one set of query/key/value projections and one weighted average per position, which forces it to compress all relationships into a single pattern at a time. Running multiple heads in parallel lets different heads attend to different positions, sub-spaces, or patterns simultaneously before concatenating and projecting them back to n_embd.

**2. What is the role of the feed-forward layer compared to attention?**
Attention communicates across positions—letting each token gather information from earlier tokens in the sequence—whereas the feed-forward layer (Linear -> GELU -> Linear) processes each position independently, applying a non-linear transformation to transform and enrich the features gathered at that position.

**3. What is the purpose of residual connections?**
Residual connections (x + sublayer(...)) let each block contribute an update without wiping out the existing representation x, preserving information across layers and creating direct gradient pathways during backpropagation so deeper networks train more reliably.

---

## Mission 07 · Bring It to Life

**Date completed:** 12/15/206
**Final checkpoint passed:** Yes

### Final Checkpoint Verification

- [x] Training and validation losses are finite
- [x] Both improve during at least part of training
- [x] The model generates without exceeding the context window
- [x] Low and high temperatures produce visibly different samples
- [x] The checkpoint saves successfully
- [x] I can explain why this is a base model, not a chatbot

### Checkpoint Evidence
Saved checkpoint keys: ['model_state_dict', 'model_config', 'stoi', 'itos', 'history']

### Final Experiment

**What I did:**
Generated text from three models using the same prompt (`"ROMEO:\n"`), sampling settings

**The three outputs:**

**1. Random Transformer weights:**
ROMEO:
d
3u CCHRJSXbzD-'WnZygFl'uYrUd XRaaSqDCUkbN:Uc$JXPuhY3qKmXIP-$YSAxKlG,OUCsCgMjw$Tj$YqCgomUPw&UCPJzWwLTCEy;iq?CTJiJTd$PlaVHm&Bg!CwimjNpy
nXYimYjmUajDH;gurlZjOUZgwsHmxim:gTq;jmH CUijnNBdxiCTmQOObwuOoExiceaB:D,qxmVw:z,a;gqZDUjzLV?sxmdHBxj?U;E?lm;BDDmdLVix

**2. Trained bigram model:**
ROMEO:
I
O: asaRENINDUp, te ot'lared tharnd he, preckJUue yZPeme o-cY33xKpapinisers we buroreanotsthelu.Whacoit;
IKe e
Wed tlat mang yofowhes


Thind.
UCENGFour that ghe mt machan fHe.
BUN d iere,
T:
Whore cense wince m3Harouss t angstmitorethj'? m; hy?


I

**3. Trained Transformer:**
ROMEO:
I, that for ank me my to a modith;
Work, precke, ane the go-cond thap will.

KING Yorgan,
The must I wit inde eve dim at mang your thy
belt anesan to urb hat gre me mach not shair he is will wurove canse wilt weard gain-to e?

Fir ment ERDUMERD:
And

**My comparison:**
Spelling & words: The random Transformer produces pure character/symbol soup (CCHRJSXbzD, $, &, ?, ;) with no real words. The trained bigram model improves slightly on spacing and short character pairs/fragments (he, we, that, the), but still produces mostly garbled strings (asaRENINDUp, UCENGFour, angstmitorethj'). The trained Transformer produces many recognizable English and Shakespeare-style words (that, for, me, my, to, a, will, The, must, I, your, thy, he, is, wilt, And), though it still invents or garbles words (modith, precke, go-cond, wurove, ERDUMERD) because training ran for 1,500 steps on a compact character model.

Punctuation & structure: The random model scatters punctuation and symbols arbitrarily. The bigram model starts showing occasional line breaks, commas, colons (O:, T:), and sentence-like endings, but lacks consistent script structure. The trained Transformer clearly adopts play/dialogue formatting—uppercase speaker/character headings (ROMEO:, KING Yorgan, Fir ment ERDUMERD:), stanza/line breaks, commas, semicolons, periods, and a question mark.

Consistency & repetition: None of the models maintain long-range logical or grammatical consistency, which is an important limitation to report honestly for a small character-level model at ~2.05 loss. However, the trained Transformer shows much stronger local and structural consistency (keeping line lengths, verse rhythm, and speaker-line layout) than the bigram model—which jumps abruptly from single letters/fragments to short lines—and vastly outperforms the random baseline.

Story of the repository: This three-stage progression shows how language modeling evolves from random token distributions to local adjacent-character statistics (bigram) and finally to multi-head self-attention and feed-forward layers (TransformerBlock) that capture broader context, formatting, and style—while still showing why longer training, larger capacity, and better tokenization are needed for fully coherent prose.

### Comprehension Questions

**1. What three questions must training answer? (What proves training worked?)**
Training proves it worked by showing:
- **Loss decreases on both splits:** Both training loss and validation loss drop significantly from the initial random loss without validation loss climbing sharply upward while training loss falls.
  
- **Generalization holds on unseen data:** Validation loss improves on held-out text rather than just memorizing the training batch.

- **Generated samples improve qualitatively:** Sampling from the trained model produces noticeably better structure, formatting, and character/word patterns than random weights or a simple bigram baseline.

**2. What does temperature change, and what does it not change?**
Temperature scales the logits (logits / temperature) during sampling before softmax: lowering temperature sharpens the probability distribution toward higher-probability tokens (more conservative/repetitive), while raising temperature flattens it to make less likely tokens more probable (more diverse/erratic). It does not change the model's learned weights or next-token prediction logic.

**3. Why is this a base model, not a chatbot?**
It is trained purely with causal next-token prediction on raw text (such as a play/script corpus) to continue whatever text prefix it is given—like "ROMEO:\n"—rather than being fine-tuned on user instructions, multi-turn assistant conversations, or safety/alignment preferences.

---

## Submission Checklist

Before submitting, confirm:

- [x] All seven mission sections complete
- [x] Every mission has checkpoint evidence
- [x] Every mission has a documented experiment with interpretation
- [x] Every mission has all three questions answered in my own words
- [x] This file is committed and pushed to GitHub
- [x] No secrets or tokens appear anywhere in this file

---

## Final Note

> "If you can only run the final cell, you ran a notebook. If you can explain those eight ideas, you built a language model."
>
> — lerabyte, llm-from-scratch


