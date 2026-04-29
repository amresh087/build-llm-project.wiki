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