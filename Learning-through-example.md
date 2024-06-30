## Statistically speaking

In the [last tutorial](https://github.com/huw-rhys-jones/machine_learning_from_scratch/wiki/What-is-a-machine-learning-model%3F), we looked at what a machine learning model actually is: it's a box which makes a prediction based on input data that it is given. I am trying to keep the number of equations to a minimum in this tutorial series, but the best way to define this is that the model output, ŷ (pronounced y hat) is a prediction, P (or function of) our input value, x:

```
ŷ = P(x)
```

If mathematical relationships aren't that intuitive to you, or this doesn't make any sense at all, don't worry. We're going to look at some simple examples to clarify things.

## Regression and Classification

Before we go any further, we need to talk about the two main types of machine learning model. They each serve a slightly different purpose. They are **classification** and **regression**. Lets discuss each in turn.

### Classification 

In classification, the model predicts a categorical output. Lets look at a few examples. At the time of writing, the men's [2024 UEFA European Football Championship](https://www.uefa.com/euro2024/) is well underway, meaning that everyone is talking about football and footballers. As a fanatic of this sport, I am going to use some examples from the footballing world.



 *yes* or *no* (binary),*up*, *down*, *left* or *right* (multi-class classification

At the time of writing, the men's [2024 UEFA European Football Championship](https://www.uefa.com/euro2024/) is well underway, meaning that everyone is talking about football and footballers. One thing that comes up time and time against in discussions in the pub and in the commentary box is: what makes a good footballer? Let's take two physical character