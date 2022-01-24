# Welcome to our wiki on how to train models using Barlow Twins

## Introduction

Our implementation relies on the `trainer.py` file which is responsible for the initialization of the `PyTorch lightning datamodule` and the `PyTorch lighting module`. 

In order to use a particular backbone, it has to be defined in the `model` folder. You have to configure the corresponding hyperparmeter in the [config file](https://github.com/ArthurZucker/RecvisProject/blob/main/config/hparams.py) : 
```python
class BarlowConfig:
...
    backbone: str = "name of the backcbone"
``` 
You also have to name your new model in the <new_model.py> file as `class new_model(nn.module):`

## Other hyperparameters 

+ *General parameters*: it refers to specifying the task you want to achieve, together with the model you want to use on which dataset
+ *Dataset parameters*: specific parameters for each of our supported dataset
+ *Callback parameters*: general parameters for the visualization callbacks


*
#### General parameters

| Variable Name  |  Possible values | Explanation |
| ------------- | ------------- | ------------- |
| ```arch```   | ```BarlowTwins``, ```SemanticSegmentation``` | You can either train for SSL or SS
