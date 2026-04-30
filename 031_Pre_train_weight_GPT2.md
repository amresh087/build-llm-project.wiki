We have learn our LLM by using **PyTorch** but openAi is trained wieght by using **TensorFlow and TDDM**

Now, Convert TensorFlow → PyTorch format then we can use that in our LLM

## What happens internally:
* Load TensorFlow checkpoint
* Extract weights (numpy arrays)
* Reorganize structure
* Convert into PyTorch tensors
* Store in params dictionary


## 📁 GPT-2 Weight Files Overview

After download (~500MB), you get:

1. checkpoint

       Contains path to model weights

2. model.ckpt.*

       Stores actual trained weights
       Most important file: .data

3. encoder.json

       Vocabulary mapping (token → ID)
       Size: 50,257 tokens

4. vocab.bpe

       Byte Pair Encoding merges
       Defines subword tokenization

5. hparams.json

Model configuration:

Parameter | Value
--        | --
Vocabulary Size | 50257
Context Length | 1024
Embedding Size | 768
Attention Heads | 12
Transformer Layers | 12

</div></div>


<img width="800" height="593" alt="Screenshot 2026-04-30 at 5 10 01 PM" src="https://github.com/user-attachments/assets/a150e0e1-a0ed-49fc-8f72-fe425779c1d0" />



<img width="800" height="342" alt="Screenshot 2026-04-30 at 5 01 10 PM" src="https://github.com/user-attachments/assets/56402ab1-bbf2-413c-8cb5-5db66fc5cf39" />

<img width="800" height="575" alt="Screenshot 2026-04-30 at 5 07 18 PM" src="https://github.com/user-attachments/assets/7478ae86-345f-4519-8ca2-08d2b560a9e2" />


<img width="800" height="293" alt="Screenshot 2026-04-30 at 5 07 47 PM" src="https://github.com/user-attachments/assets/fd10be1b-4842-4bbd-8d91-832ab2895a87" />


<img width="800" height="467" alt="Screenshot 2026-04-30 at 5 08 05 PM" src="https://github.com/user-attachments/assets/e177cc6b-38ba-4822-a907-041b25b62277" />


## 🏗️ GPT Architecture Mapping

Embeddings

          Token Embedding (wte)
          Shape: (50257, 768)

Positional Embedding (wpe)

        Shape: (1024, 768)

## Transformer Blocks (blocks)

Each block contains:

### 1. Multi-Head Attention

* Query, Key, Value (QKV)
* Stored as fused matrix
* Must be split into:
   *   Q
   *   K
   *   V

### 2. Feed Forward Network (MLP)

Two layers:

* Fully Connected (Expansion)
* Projection (Compression)

### 3. Layer Normalization

Each block has:

* scale (g)
* shift (b)

Final Layer Normalization

Separate parameters:

* g
* b

