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

![image](https://github.com/huw-rhys-jones/machine_learning_from_scratch/assets/43721202/247d6374-2d63-456b-bb9b-be4bef50c1f2)


Let's start by imagining we can make a machine learning model that can predict what all us sports fans want to know: who's going to win the big game? As I write this, I have the [Spain vs Georgia](https://www.bbc.co.uk/sport/football/live/cxe2mx95x90t) game on my other screen which is part of the second round of the tournament, meaning its a knockout game: one team has to win and carry on, the other team will be knocked out, it can't be a draw. Hence, this is what's called binary classification, the output is going to one of two possible answers. In this case Spain (0) or Georgia (1). 

What factors and characteristics of each team can be we use to compare them and predict who's going to win? Off the top of my head, I can think of the following:

1. **The [FIFA World Rankings](https://inside.fifa.com/fifa-world-ranking/men) of the teams** - it's a good bet that the team with the higher ranking will win, but [upsets happen all the time!](https://www.bbc.co.uk/sport/football/65907158).
2. **Team form** - how many of the past 5 games have these team won? It's fair to say the team with the better form is going to have a better chance of winning.
3. **The quality of the players** - you'd think the team which has the better players is going to win, right? This is fair to say, but how would you 



