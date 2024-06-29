## This tutorial will destroy and/or enslave humanity

Before we begin building a machine learning model, shouldn't we define what it is? I often see news articles or public posts talking about "AI" with images such as this one, usually with some humanoid robot or a brain made out of cables.

![image](https://github.com/huw-rhys-jones/machine_learning_from_scratch/assets/43721202/bc754226-a518-4e44-8422-b2be61d4cb5c)

*What most people think of when they hear the term "AI"*

I have to be honest, this really irritates me. It's been for many decades a [trope in the public domain](https://tvtropes.org/pmwiki/pmwiki.php/Main/ArtificialIntelligence) that AI should be associated with robots or malevolent computers bent on destroying or enslaving humanity. Another trope I often see is that AI or other advanced computing techniques are about to mass replace humans in various jobs, resulting in widespread unemployment and obsolescence of people in general. I don't want to get too much into the philosophy of the safety or societal impact of machine learning, but I don't think either of the above scenarios is very realistic.

## So what is it really?

When you generally read about "AI" what the author or journalist usually is referring to is a machine learning model, perhaps with some pre or post processing bolted on to make it look more impressive. But what does a machine learning model actually consist of and how does it work?

During the early days of my PhD, I was struggling to conceptualise exactly what a machine learning model is. A fellow student in their 3rd year of doctoral study gave me this explanation which has stuck with me ever since:


>A machine learning model is like a box. There are inputs to this box (we call these the features of the model) and the model produces outputs (we call these the predictions of the model). There are various levers and knobs on the side of this box which adjust what prediction the model makes based on the input features it is given.
>
>For any given input (x) there is a value we wish the model to output called the *ground truth* (y). Similarly, for any input (x), there is the prediction of the model (ŷ).
>
>The challenge of machine learning is to adjust the levers and dials on the box so as to get the predictions of the model (ŷ) as close as possible to the ground truth (y).

But what's inside the box? Based on the hype around machine learning, you'd be forgiven for thinking it was something magical or glamorous. In fact, the box is just filled with numbers. These numbers as arranged in blocks of numbers called [matrices](https://www.mathsisfun.com/algebra/matrix-introduction.html) (a single block of such numbers is known as a matrix). On the input side, the features are multiplied with the first of these matrices to produce a set of values. If the model consists of more than a single matrix, the values are multiplied by the next matrix, and so on, until we reach the output side.

![ml_model](https://github.com/huw-rhys-jones/machine_learning_from_scratch/assets/43721202/22739f02-2fa8-4cd2-bb84-d8d7c6ae767a)

*What an "AI" really is*

So a machine learning model is just a bunch of numbers being multiplied together. Seems a lot less glamorous than it was hyped up to be, huh?

## But ChatGPT talks to me

So if an “AI” or machine learning model is just a bunch of numbers being multiplied together, how exactly does [ChatGPT](https://chatgpt.com/auth/login) have a conversion with me? Well it turns out that some interesting pre and post processing is done on the inputs to these models (the text you type in) and the outputs (the response or answer the model gives).

All words can be represented by numbers. The interface you use to converse with these models converts your prompt to such numbers which are then fed into the model and manipulated in the way we discussed in the previous section. Conversely, on the other side of the model, the outputs will be converted from a numerical representation into a series of words (the reply of the model).

So with all the seemingly human “intelligence” of these models, all of its apparent knowledge and wisdom, all of this is simply a calculation. With all of the hype surrounding these models, I think the truly remarkable thing is that a huge amount of the information of our world can be represented by a calculation (albeit in the case of these models it may be millions or even billions of calculations).


