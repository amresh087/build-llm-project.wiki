Think of LLM pre-training like teaching a student.

### Student = Model

### Book = Training Data

### Teacher = Optimizer

### Mistakes = Loss

### Improvement = Backpropagation

The model learns by:

        Read → Predict → Compare → Correct → Repeat

This is the full pre-training loop.


         for epoch in range(num_epochs):
             model.train()

             for input_batch, target_batch in train_loader:

                 input_batch = input_batch.to(device)
                 target_batch = target_batch.to(device)

                 optimizer.zero_grad()

                 logits = model(input_batch)

                 loss = torch.nn.functional.cross_entropy(
                     logits.flatten(0, 1),
                     target_batch.flatten()
                 )

                 loss.backward()

                 optimizer.step()

                 tokens_seen += input_batch.numel()
                 global_step += 1


## Step 1 — Read Data

for input_batch, target_batch in train_loader:

This means:

Take small batches from dataset

Example Sentence

      I love deep learning

**Create:**

**Input**

       I love deep

**Target**

      love deep learning

The model must predict the next word.