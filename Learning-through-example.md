## Statistically speaking

In the [last tutorial](https://github.com/huw-rhys-jones/machine_learning_from_scratch/wiki/What-is-a-machine-learning-model%3F), we looked at what a machine learning model actually is: it's a box which makes a prediction based on input data that it is given. I am trying to keep the number of equations to a minimum in this tutorial series, but the best way to define this is that the model output, ŷ (pronounced y hat) is a prediction, P (or function of) our input value, x:

```
ŷ = P(x)
```

If mathematical relationships aren't that intuitive to you, or this doesn't make any sense at all, don't worry. We're going to look at some simple examples to clarify things.

## Regression and Classification

Before we go any further, we need to talk about the two main types of machine learning model. They each serve a slightly different purpose.

### Classification 