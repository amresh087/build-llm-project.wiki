## Two Most Important Functions

1. Save Model
        torch.save()
2. Load Model
        model.load_state_dict()


## Understanding state_dict()

Every PyTorch model has:

           model.state_dict()

It is a Python dictionary containing:

          Layer → Parameters Mapping

Example:

* embedding layer → weights
* attention layer → weights
* linear layer → weights

It stores all learnable parameters.



## Saving Model Weights

Syntax

          torch.save(model.state_dict(), "model.pth")

Meaning
          model.state_dict()

Gets all model parameters

         "model.pth"

File where weights are saved

.pth is standard PyTorch extension.

## Real Example

        model = GPTModel(GPT_CONFIG_124M)
        torch.save(model.state_dict(), "model.pth")

This saves all GPT weights into:

model.pth



## Loading Saved Model Weights

Suppose your teammate receives:

model.pth

They can load it using:

           model = GPTModel(GPT_CONFIG_124M)
           model.load_state_dict(torch.load("model.pth"))
           model.eval()

## Why model.eval()?

This sets model to:

Evaluation Mode

Used for:

* inference
* prediction
* text generation

Not training.


## Problem with Saving Only Model

Saving only model weights is not enough.

### Why?

Because optimizer also stores important history.

Especially:

## Adam / AdamW Optimizer

It stores:

* past gradients
* squared gradients
* learning rate state
* weight decay state

If optimizer state is lost:

Training quality suffers

Model may not continue properly.

## Optimizer State Must Also Be Saved

Very important for:

Resume Training Later

without losing learning progress.


## Saving Model + Optimizer Together

          torch.save({
              "model_state_dict": model.state_dict(),
              "optimizer_state_dict": optimizer.state_dict()
          }, "model_and_optimizer.pth")


## What Gets Saved?

Model State

All weights

* Optimizer State
* learning rate
* gradient history
* squared gradient history
* weight decay
* AdamW internal values

## Why This is Best Practice

If training stops today:

Tomorrow you can continue from exactly the same point.

No reset needed.


## Loading Model + Optimizer

           checkpoint = torch.load("model_and_optimizer.pth")

           model = GPTModel(GPT_CONFIG_124M)
           model.load_state_dict(
               checkpoint["model_state_dict"]
           )

           optimizer = torch.optim.AdamW(
               model.parameters(),
               lr=0.0004,
               weight_decay=0.1
           )

           optimizer.load_state_dict(
               checkpoint["optimizer_state_dict"]
           )

           model.train()


## Why model.train()?

This sets model to:

Training Mode

Used before:

* forward pass
* backward pass
* optimizer step

It does NOT start training automatically.

It only prepares the model for training.

## Full Resume Training Flow

         Load checkpoint
         ↓
         Load model weights
         ↓
         Load optimizer state
         ↓
         Set model.train()
         ↓
         Continue training

