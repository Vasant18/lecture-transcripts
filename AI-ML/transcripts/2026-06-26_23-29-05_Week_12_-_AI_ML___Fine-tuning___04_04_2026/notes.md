# Week 12 - AI&ML | Fine-tuning | 04/04/2026

## [00:00]
hello hello hello can you guys see me can you see me
good evening good evening good evening i hope everything's fine
yeah last class doesn't matter much for today's i think yeah for the next two or three classes we
## [00:30]
are going to cover fine tuning different parts of it the general consensus for today would be
what is fine tuning why fine tuning what are the techniques behind it what are the different types
of it like continual pre-tuning instruction fine tuning which is safety rlhf dpo which are in your
you know alignment type of fine tuning and then we have the reasoning type of fine which is rlbr
so it's gonna be a
yeah cool cool cool
yeah so a lot of messages asking about fine tuning so yeah we're going to start it today
## [01:00]
and i think yeah two two or three three classes i would say to reach up till rlbr and all of them
oh yeah rlm classes yeah that topic itself is very new the research paper was like month
two months back so a lot of good stuff
but yeah the general goal for today is what is fine tuning why fine tuning right what are the techniques
behind it like low rank adaptation what is low rank if you guys don't know and then you know what are
these different fp16 fp32 fp8 and f4 uh what else then yeah the library we are going to use is
## [01:30]
unsloth what what is unsloth a library they optimize the cuda kernels so the math that goes behind it
they write highly optimized cuda kernels unfortunately that is not public they have some sort of the
repo which is public but that's not their latest stuff they've just you know given it that a few
versions back i would say a few earlier versions they have released on github
so someone asked what is moone moone is an optimizer trick which was found out by yeah it was
discussed it was being discussed in the community for a yeah for a brief period but the company but
## [02:00]
yeah people were always you know that this won't scale at big grants this won't scale this won't be
able to train a trillion parameter model the company that did it yeah they trained the kimmy k2 which
is the one trillion parameter model the open source model they trained it using the more optimizer and it
worked out really well it was easily scalable and yeah a lot of other stuff but yeah it's basically an
optimizer if you're not an optimizer then there's adam adam w moon a lot of these different optimizers
which optimizes your gradients so the gradients you get from your training in black population
back propagation we optimize them we smoothen them out right
## [02:30]
after class yeah you have to train on different settings understand and get the intuition of what
each of these hyper parameters mean and fine tuning like rank you know lower adapters and all of that
so it will be yeah you train on your batch again see the improvements on different different
settings try to build up an intuition of what happens at a what happens at b what happens at
b what happens at c cool with that we start i'll share my screen let me just start recording just a second
## [03:00]
start recording yeah cool i'll turn off chat for now
yeah okay yeah so we have learned about pre-training right that okay we take some data we take an
architecture and then we put the data in we do some kind of a forward pass which is you know like
loading up the weights doing a prediction calculating the loss on that prediction from that prediction
calculating the biopropagation updating all these parameters weights in your you know architectural
model and that's how you basically train a model then we learned about you know how do we prompt these
## [03:30]
things and prompting gives us results which is the same model that we are just trained using this data
now it is at such a place that it is you know you are just able to ask a question and in response to those
questions it is able to answer us then we learned about drag that if you want to add or include a different data
source to lm which it doesn't have information about you use that and then you know hold the agents the
tool and the rlm stuff that we discussed that okay you can iteratively let agent use tools
in a harness site like load code codex and do different you know categorical stuff today's goal
is fine tuning right so i mentioned something like in pre-training the model learns something
## [04:00]
in prompting we talk to model rag we give it external knowledge agents we give it tools and
you know harness to work in and fine tuning is we change the model itself a good intuition about
fine tuning or you know what or when to use these different applications yeah we'll see so yeah what
is fine tuning very simple we have a pre-trained model the model you know first freshly trained on
the whole internet or whatever data you train your model on billions of you know tokens a lot of time
to train a lot of money to train that pre-trained model now we have that and it is known as a base
model so this pre-trained model is known as a base model right then we have fine tuning this
the real idea behind fine tuning is that we take this base model and we update the weights inside so rather than
## [04:30]
training it from scratch we take a pre-trained model or a base model and we train it in some you know
specific domain it can be finance it can be a legal domain it can be coding or it can be medical domain
any of these different domains which the pre-trained model was not specifically good at the pre-trained
or the base model or the general model it has all the knowledge right but it was not specific in a
single domain that's what fine tuning is for it's the same thing we do a prediction we calculate the
loss we do back propagation we update the weight but we'll see how this is optimized how this is done
## [05:00]
right below i mentioned a good analogy which is right you in your school and university learn a lot of
stuff right you learn from basic maths to advanced maths to something you do in your college that you can
consider yourself at that stage as a pre-trained model but when you get in a job you have to learn
you already know how to you know learn something read write something now you build up domain knowledge
that okay if you're working in the finance job or i would say a tech job you learn more about these
fields and get niche and niche as you your experience increases so that is more like finding you get
better at one domain while not caring much about the others so even if you get you know a bit dull in
all these other skills you get so much better in one skill that's the ultimate goal of i'm doing
## [05:30]
so let's just okay let me just you know i'll paste this link i'll have to start this collab right now
share the link i'll just let this notebook but yeah i've already ran it out but yeah cool no need for
me to run it again but yeah let's discuss fine tuning so the ultimate goal is we have a pre-trained model
## [06:00]
or you can call it a base model
after fine tuning
you have the same model right
same model but now better in the domain we find you own
so that is what happens before and after fine tuning cool i'll i'll start the chat once you get to a
## [06:30]
certain point right so everyone is able to ask questions and we have a good context answer but yeah let's
answer the question of why when find you and why why just can't prompt it or why it doesn't why just
not drag or why just don't use you know different tools to work it out okay so let's see find so
if you are thinking to find you on a model for your use case the first thing is do you know try
prompting a model in certain way try prompting chat gpt cloud and see if it is able to do your work
if yes then there's no need for you to find it if no try adding the sources of information you wanted
to answer from that stack if it's able to help then again you don't know do not need to use
## [07:00]
uh do not you do not need to you know find you own spend the money and spend you know at big
scale you have to spend some money on it and some time as well as some you know engineering hours
if both of these use cases doesn't fit that okay there's no model which is able to do that is when
you find to find you is like teaching your model something it doesn't know right if it knows
something we can get it out by either prompting or giving it more information in a niche domain
but if it doesn't know anything if the idea of you know finance or legal is not even in the base model
that's when you add these you know particular domains or make it smarter in these domains and
that's when fine tuning helps rag is like adding more data prompting is like asking the model to
know answer better answer better fine tuning is the only thing that ultimately ultimately change the
## [07:30]
behavior of a model because that's the only thing in which we are updating the weights right of these
models so when you update weights you are either changing its style either changing its behavior
and changing the way it learned things and that's the finding is the only way to change the model you
know from inside rather than just you know stacking tools on and off of it so that's the reason
behind why fine tuning what is fine tuning oh yeah the same thing if the model doesn't know anything
try doing that you know adding it more information if it still is not able to that's you know a good
sign for you to okay this model doesn't have any information about my domain domain it's a good sign for me to either find you in a model
## [08:00]
if the model doesn't do something well right you ask it something it replies the answer but not in the
particular manner you want it that's when you do sft that's again fine tuning it's more like
instruction fine tuning follow my instruction we'll see different types of you know these
fine tuning ideas but yeah let's just now giving a high level idea of it if the model doesn't if you
know model does not behave as you want it like it does not give the answer that you likes or you know
you prefer that's when you do preference tuning which is you know rl hf or dpo reinforcement learning via
human feedback and direct preference optimizations if you want the model to reason better right you
wanted to spend longer time and reasoning on a particular question that's when you do rlbr that's
reinforcement learning for a verifiable reports so these are different types of things you should
## [08:30]
try and you know you need to try before getting on to that okay this is something i want fixed this
is the method i should use to fix it and then you go on implement that and see if it fixes or not
oh so in general there are four high level domains under fine tuning one is continued
pre-training second is supervised fine tuning third is rl hf or dpo and fourth is rlbr continued
pre-training is you take the pre-trained model and continue training it on some domain knowledge and
that is uh continued pre-training supervised fine tuning is you give it you know some kind of
instruction that if i ask a question you have to answer me in a concept format so this question
answering type of thing or you know robot assistant human type of thing right you give it what assistant
## [09:00]
is asked and then what human is uh looking to answer you give it such kind of supervised data and that's
what instruction fine tuning is the model you know starts to respond in the way you want it to next is rlhf
uh just a second wise yeah rlhf is if when you want model to you know answer like you prefer the answers
if you like answer in a certain way or if you want to remove bias right from it that's that's when you
do rlhf and same for dpo rlbr which is you know verifiable rewards math code logic all of these stuff
## [09:30]
if you want the model to reason and spend more reasoning tokens this is what you do so today we are
going to cover continued pre-training and then followed by sft and then rlhf and then rlbr but this is
a high level pipeline of you know what is fine tuning why do we want to find you what are the
different types of fine tuning why not do lag why not do prompting what to do when what happens what
helps in what cases and all these things let me open chat quickly to see if there are any answers
or any questions
## [10:00]
chat is open
i'll share the ppt after class right rlm will be rlm is an harness rlbr is a technique
one slide back sure what is zrpo and zrpo is something you used when you are doing this rlbr right
so on inside rlbr there are different techniques you can use to reinforcement learning there's pre-proximal
## [10:30]
optimization which is ppo there's our grpo group relative policy optimizations and different stuff
in large model they know most of the context right so just prompt engineer doesn't it understand yeah
that's why i said you should first try prompting prompt engineering adding more information if not
if not or if you are not that's first thing if it's not able to answer the second thing is you don't
want to use large models because with large models comes you know higher cost and higher latency times
if you want lower latency and a small model to work with a small model that you know you know you
can host on a small machine and serve your customers for a very you know specific task if it's like
## [11:00]
reading some documentation and getting some information out of those why use a very big model and spend you know
latency time and you know a lot of money to their paying their api cost when you can just you know
prompt these models or you know fine tune these models to your choice
no no you train you find it only once so does this mean that some ai has different models like
creative resize is it fine to like that's yeah that's uh preference optimization so if you want
uh you know the whole personality of air to be more friendly or not and you know there's a debate
that okay i like talking to claude more than chat so that happens from preference optimization
that also comes comes under you know find your name which is the dp or lv rl stuff what do enterprise
## [11:30]
currently do do they find you yeah enterprises do you find if you have heard of companies like uh
rc prime prime intellect what they they reach out to these you know and uh enterprises or you know
uh companies like these and they offer them a service to okay you are using such and such model
let us try and you know get a very small 8 billion 40 million 200 billion parameters model and fine
tune or you know reinforcement learning rl fine tune for your use case and if it works for your use
case you should use it it's you know 10 times cheaper and 20 times faster why not use it and all of these
## [12:00]
techniques yeah oh yeah jama models are good small models doing wonderful works you can access them
play with them on colab download it from hugging face should we find you for specific libraries no
you yeah as you said specific libraries specific frameworks you can just add those dogs to your
kind of like give it a tool to you know access those dogs and that will do it
so cloud opus 4.6 is a fine tune model for coding not exactly cloud opus 4.6 itself is a whole you know big
## [12:30]
two three three parameter model with all the tools and you know in cloud code they definitely have
done they do have a specific they have not released it but just from guessing right they do or might
have a snapshot of model which is more advanced in coding right now some information leaked about they
have a new model named mythos it is even more powerful more bigger right all of these things but
yeah when you hear people like saying that okay opus 4.6 is you know good good very good with load code
and some people are like okay but i'd fine tune glm 4.5 on some coding examples and now it is giving me
kind of you know preferable uh performance with load opus 4.6 with you know 80 times lower cost and
## [13:00]
even faster inference time and you know these are the trade-offs you have to make sft and rlhf
rlhf is like you know when chat you know you might have seen this right in chat gpt when you ask
something you get two responses like a and b and it asks you what do you prefer a or b that's what how
they are collecting you know data from humans that okay do the human prefer a do the human prefer b and
it will you know then they will further train the model to you know ask answer the question in a
certain manner which you know human like better than the other answer while sft is more like you know how
when you trained our model it is just like predicting the next token right my name is and then it can go
and predict and doesn't know when to stop doesn't know you know what to reply it will just start
## [13:30]
completing your sentence that's what a pre-trained model is sft gets it to a place when it can answer
the question when the answer is done it can stop right it can you know follow these chat patterns
like human answer then you answer human ask then you answer and these are the things which sft does
yeah model over fits here if you do it too much
rag as i said rag is basically giving it you know extra information you have a data corpus and you just plug
it in with any lms available today that does not change in the internals of the model fine tuning
is where you actually update the model based you you know when you paint it on a certain field so it
## [14:00]
gets knowledge more in that field do we change model architecture no cool cool
Thank you.
## [14:30]
Yeah, so earlier the model was just a next token predictor, it still is, right?
## [15:00]
But now it is tuned in a certain way that, okay, when this, we give it some special token
like EOS, right, which means end of sentence, BOS, beginning of sentence.
And we, you know, train it to, you know, when a certain answer is done, you, as a next token,
you predict EOS, and when you predict EOS, you do not predict the next token.
This is how it learns to stop.
And these things, these chat patterns, so you know how different chat behaves, these all
come under the SFT.
Hugging face is just like GitHub, right?
It has different models.
You can download different data set.
You can download a community where you can, you know, ask questions and do discussions spaces
where you can, you know, look some of the hosted things that people have put out there.
## [15:30]
So Hugging face is just a platform.
They can use any technique.
I mean, enterprises depends on enterprise to enterprise.
Can I run my custom fine tune model in Olama?
Yeah.
Yeah.
Just, you know, give it the, where the model is saved locally.
And then yeah.
What is quantization?
We'll see.
Basically, you know, there's FP32, FP16, which is floating point precision in our computers.
FP32 is the general, what your computer uses, which is like for every number it uses four
bytes.
FP16 is just half of it, right?
But at some, you know, trade-offs that the range is now smaller and that our floating points
## [16:00]
can overflow and all of things like these.
So we quantize, you know, lower, lower, lower.
Unslote is not a technique.
Unslote is a company which provides, you know, optimized techniques.
Like they provide better kernels to range things faster.
It's not a technique.
Cool.
We'll continue.
Yeah.
You can use techniques like LoRa, which is low rank adaptation and quantize low rank adaptation.
Fine-tune models.
Just, you know, you just, rather than me telling, just go on to hugging face and, you know, explore
some models.
## [16:30]
Like what are the general models public have put out?
And you will be able to understand much better.
Okay.
These are millions of fine-tune examples there.
Cool.
Let's go ahead.
So what is actually happening inside?
Now let's look into it.
So we know this, right?
That in a transformer, there's basically two blocks heavily.
Attention block and a feed forward block.
Attention block contain query, key value and the output projections, which are, you know,
weights of query, weights of key, weights of value, weights of output.
While the FFN block contain that one stop projection, one stop projection and the gate
itself.
So these are all the, you know, different matrices or, you know, all these, this is where all the
## [17:00]
parameters reside.
Along with, we have the embed tokens, which is, you know, when you input some sentence, it
is converted into vectors.
This is what it does.
These are the tokens that help you do that.
LM and LM head are basically at the end when it, you know, gives out some tokens or, you
know, vectors that are converted back to the probability distribution.
That's what LM head does.
So generally these are the places where most of your, almost all the weights or neurons
or parameters reside.
And these are the things that we want to change.
So yeah, the approach is the same as we were pre-training, as you were training, right?
We were only, there was a forward pass and then calculating the lowest backward pass,
updating the, you know, parameters based on the backward pass.
## [17:30]
In the fine tuning, it stays the same.
The matrices, everything we are updating are the same.
Cool.
Now let's see why, you know, these different techniques like LoRa, LoRa happened.
And you know why those things.
Okay.
So to train a model, you need three things.
One is the model itself, right?
So in whatever machine you are training, especially training on GPUs, right?
So you need three things loaded on your GPUs while fine tuning.
One is the model you are fine tuning, obviously, right?
Second are the gradients, cause for every parameter there's a gradient.
## [18:00]
So there's, you know, these two things.
And then the optimizer states.
Optimizer again, one of the things that, you know, help us to smoothen out this gradient
and make sure it doesn't go off the charts and, you know, limit these things.
And we store, you know, two copies of it.
And these in total, you know, one time model ties, one time model ties.
And together they are four times model ties.
So if you are training, you know, 8 billion parameter model at FP16, which is floating point
precision 16, you need at least 64 to 128 GB of VRAM in your GPU.
With bigger models, you know, increase exponentially.
And that's why we have to do something for the memory and, you know, a lot of quantization
## [18:30]
and everything.
So let's discuss the four main problems or fine tuning or, you know, full fine tuning, which
is, you know, updating every weight, each and every weight in the model and why that is
not done in the industry.
And what is the, you know, cure for it?
After that, we'll see if there's any question.
So first of the memory, we saw it itself, right?
That, okay.
Oh, sorry.
Yeah.
First of the memory itself that, okay.
We need to store four things in the GPU and that we need every time.
But storing those is like four times storing the model, which, you know, exponentially
increases the memory requirement for a GPU.
Second is overfitting.
So imagine if you have an eight billion parameter model, but you only have five million tokens
of the data or the whole dataset that you want to find, you know, this will make the model
## [19:00]
overfit on these five million tokens.
And it's a bad thing.
That is catastrophic for getting that.
Okay.
Now your model is fine tuned and it learned something of the domain knowledge you wanted,
but it forgot every other thing.
Every other thing it learned during the pre-training, right?
English, math, whatever things it learned it and have now forgotten it.
Fourth is the storage that, okay.
Now you have to fine tune.
You have to store these models.
And if you find them like five variants of it, you have to five store five of these copies.
If you want to, you know, serve a different copy to each client and these things.
So these are all the problems for a full fine tune model.
Now we'll see why.
So this is why we need a better approach, right?
We want it to be able to train on less GPUs.
## [19:30]
We want it to not overfit.
We want to preserve the general knowledge it had from the earlier training.
We want to just totally change this, not the whole model.
And we do not want any slowdown while inferencing.
So that's where LoRa comes in.
LoRa is low rank adaptation.
We'll see what it is, how it helps.
And yeah.
So this is, this paper was released back in 2021 by Microsoft.
Right.
So we'll see what, okay.
Before this, I'll answer some questions.
If there are.
Google, Google, Google, what is inference optimization?
## [20:00]
So when you ask that question, it, you know, takes time to answer.
It takes time to complete the all response.
The way to optimize it, you know, speeding it up.
And how do you speed it up is the whole field of inference optimization.
Please continue.
Sure.
Sure.
Sure.
Sure.
How do we know most of the W is it?
And that's what they found out in this LoRa research.
## [20:30]
We'll talk about it.
How does it overfit?
Sure.
We'll just repeat a slide.
Which one?
This.
So we know why the memory problem.
So for the overfitting, imagine you have only five sentences.
You want the model to train or, you know, find, you know, five sentences,
but the model is the activity.
You want all the attention, all the transformer, all the feed forward, all layers, every weight
to make sure they learn these five sentence.
What will happen is they will overfit.
They will exactly learn these five sentences.
Even if it costs them to, you know, forget other things.
Cause this by learning these five sentences as completely as best as they could, they are,
## [21:00]
you know, lowering down the laws of fine tuning.
And that's the goal for them.
That is, that is what overfitting in fine tuning is.
Cool.
So how do we manage all these things?
How do we not make sure that we have not to go through this whole process of full fine
tuning?
The answer is LoRa.
LoRa and adaptation.
These researchers from Microsoft did a study that, okay, they made an approach.
They thought that would work.
And you know, they trained a model using data approach.
And then they trained a model using full fine tuning.
What they found out was that the performance was better in this same approach.
They did.
Then the full fine tuning.
The other thing they found out that when you fine tune a large model, the weight changes,
## [21:30]
right?
All the parameters, some of the parameters changes, but all these changes have very low intrinsic
dimensionality.
decent.
This is the core of it.
Right?
Very low intrinsic dimensionality.
What do you, what do we mean by this intrinsic dimensionality?
If you have studied, what do I say?
What if you have studied?
Hmm.
Hmm.
Hmm.
Yeah.
If you have studied linear algebra, you study about matrices and there's a concept name
as rank.
Rank is all the dimensions.
Rank is basically in a way, how to, what is a good intuition here?
## [22:00]
Hmm.
Hmm.
Okay.
So when you find in a large model, the weight changes in some of these, some of the weight
changes, some of the parameter changes, what they found out that, okay, whatever the weight
changes are, they have a very low intrinsic dimensionality.
What that translates to is they have a very low rank.
Let's go back here.
What they found out when you so low intrinsic dimensionality, or we can say low rank.
## [22:30]
All the weight changes are low rank.
What do we mean by low rank?
Okay.
Imagine what?
Okay.
Yeah.
Imagine, do you know about core, you know, the Oprah, if you have heard of there, you know,
hundreds of different singers and they play melody.
Do we know about that?
Just doing a poll.
Do we know about the square of Oprah thing?
Yeah.
Yeah.
Yeah.
Yeah.
You definitely would have seen it somewhere.
## [23:00]
Uh, how do I show you?
Is there a better notable finding the picture shit?
Okay.
Next up.
New, new analog instead of it.
When you use a filter on your photo, that photo completely changes, right?
Now think about it.
A photo, let's say have 10 million pixels, right?
Let's go back to a Skeletor.
## [23:30]
Uh, analogy.
A photo has 10 million pixels.
When you apply a filter, the photo changes, right?
So Instagram or whatever filter or whatever app you want to use.
Let's say you have a photo.
It has, you know, these 10 million pixels.
And when you apply a filter, each of these 10 million pixels changes, right?
Imagine this 10 million pixel as a 10 million parameter model.
And you fine tune it means you applied a filter and not some of the pixels changes.
## [24:00]
Some of the pixels into some different colors, you know, to make that filter work.
What happened is, if you think, if you see, do you have to set these 10 million pixels by
hand?
No, right?
Do we set these 10 million pixels one by one?
No, right?
What do we do?
We have four or five sliders, you know, like warmth, pool, wignet, et cetera.
## [24:30]
We have these four or five sliders, right?
And we only, you know, slide them out, slide them until to a place we like them or we don't
like them.
So what do we understand by this?
Is that to apply a filter to do fine tuning, do we need to do what do we need to update each
pixel one by one?
Same, why?
Because what they understood by, you know, studying these models and studying fine tuning is that
the weight change, whatever the weight change is very low rank.
What do we, what do we mean by low rank?
Low rank is basically saying that I know there are 10 million pixels in my photo, but I have
these five directions in which they can change.
## [25:00]
One is warmth, one is coolness, one is wignet, one is, you know, whatever these editing,
yeah, whatever the filters are.
I have these five directions, which the whole thing can change in.
So why not just change these five directions and focus on changing these five, five directions
rather than updating those each pixels one by one.
That is the same idea behind lowering adaptation.
Low rank.
Yeah.
So I take a pre-trained model and rather than training each and every parameter, every weight
of it, I set a rank that, okay, these are the ranks 16, 32, 64.
## [25:30]
Let's say we choose 32 rank.
So these are the 32 dimensions, 32 directions in which the behavior or whatever skills of
my model can change.
Same as like the five sliders, which can, you know, tune my image or whatever.
That is what we mean by low rank.
So basically what they found out, if you go back to the slides that these model changes
or these weight changes have very low ranks.
What do we mean by low rank?
Low rank is that, okay.
They have very, you know, limited ranks in which, limited ranks in which the behavior
of these things can change similar to a filter in a filter.
We don't, we have, you know, millions of pixels, but rather than changing these pixels one by one,
## [26:00]
we do not.
We have, you know, five directions in which we can change, warmth, coolness, dryness,
you know, grains and vignet, etc.
That is what low rank and the idea behind low rank is.
So the update matrix delta W is low rank, which is the weight changes.
Delta W weight changes are low rank.
And what they found out that most of the weights are redundant.
Redundent means they do not change.
Only a small amount of weight changes.
And even those small amount are very, very low rank, which means that we can control them
by a few numbers of settings rather than updating each and every.
This means that we can represent the same update with fewer numbers.
So rather than updating 10 million things, I can just update these five things.
## [26:30]
Do you get the intuition or do you get the analogy?
What they found out, repeating it again.
What they found out, repeating it again.
What they found out, repeating it again.
What they found out, repeating it again.
What they found out that, yeah, whatever, after finding a big, large amount of data.
So, you know what they found out, repeating it again.
What they found out.
Yeah.
What they found out.
Yeah.
What they found out.
Yeah.
What they found out.
Yeah.
What they found out.
Yeah.
What they found out.
Yeah.
What they found out.
Yeah.
What they found out.
Yeah.
What they found out.
## [27:00]
Yeah.
What they found out.
Yeah.
What they found out.
Yeah.
What they found out.
Yeah.
What a fine tuning a big, large model.
Full fine tuning.
They noticed or they studied the weight that changed.
They found out that the weight that changes.
Right.
Is very low intrinsic dimensionality.
Has very low intrinsic dimensionality.
What does that translate to?
That means they have very low rank.
What does low rank means for that?
Let's take an analogy.
Imagine you have a photo with.
A photo has, you know, millions of pixels.
Let's say a photo has 10 million pixels.
And you want to apply a filter.
What happens when you apply a filter?
Do you update each and every pixel?
## [27:30]
No.
Right.
We do not set in, you know, even an algorithm does not set in, you know,
fixes or, you know, apply changes on each and every pixel.
What we do instead is we have four or five sliders, right?
Warmth, cool, green, vignet, et cetera.
We have these sliders at the bottom, which we can change.
Or, you know, we can select a preset of it, which, you know,
many people have tried and are given a name now.
But ultimately, we have these five sliders, which we can, you know, change in.
That basically tells us these all 10 million pixels only have five,
five direction or five dimensions in which they can change.
One is the direction of warmth.
One is the direction of cool.
One is the direction of vignet.
One is the direction of green.
And only these five sliders are, you know, the main idea behind changing or applying these filters.
## [28:00]
Same happens for models or fine tuning.
When you find in the large models, you notice the same pattern that they are not changing.
You know, each thing is not changing into something different or some different direction.
We have a very low rank changes in the weights.
And we can, you know, ultimately, ultimately select a number of ranks.
We want the model to update in like 16 or 32, 64, etc.
The more the rank, the more the depth will be.
But the technique which they found out, like the low rank adaptation technique,
basically gives us a new hyper parameter while fine tuning, which is rank.
What is rank?
Rank is like in this Instagram filter thing.
## [28:30]
The rank is five, which means they have five independent directions in which they can change.
The whole 10 million pixels will change if these five ranks or five slider changes.
Same happens for model.
The analogy for core would be right.
There are a hundred different people in core.
But when you sit and listen to an opera, do you hear a hundred different sounds?
You only hear five or three or four different sounds or different instruments, right?
If you want to record this whole opera, do you need a hundred different mics?
No.
Why?
Because there are only five independent sounds that they are making, right?
Let's say guitar, piano, violin, you know, harp and etc.
You only need five mics, right?
## [29:00]
Because they are only using five different instruments.
So you are only hearing five different instruments.
That's the same analogy.
Now, do we understand it?
Relaunch all.
Great.
82%, 85%.
Great.
Any questions?
Let me just open chat quickly.
The main topic is the same.
In linear algebra, you have something known as ranks.
## [29:30]
These ranks in a very big matrices.
What a rank tells you is that if you change this rank, you know, there are three ranks in this matrices.
The rank of this matrix is three, which tells you that there are three dimensions or three ways it can ultimately change.
Try to build up from that.
So only low rank weight changes happens.
Yeah.
What is intrinsic dimensionality?
Again, a topic of linear algebra, which I won't be able to understand or teach you in this session.
How the rank is decided?
Rank is a hyper parameter in this fine tuning setting.
So if you see the Colab notebook, when you reach to the fine tuning training section, you see we set some hyper parameters.
And that's where we set the rank.
Do we update the original weights?
## [30:00]
Now we update a small set of original weights.
How is it useful to them?
So rather than training this whole and changing the whole 10 million pixels, right?
We only are changing 5% or 0.5% of it.
That's how it is faster.
And we can do it on a very smaller GPU.
No more, no, enormous memory is not needed.
Cool, cool, cool.
Updating few weights.
Yeah, mostly.
Updating a few selected weights with changes ranks can update our model.
The same way a full fine tuning would do.
Yeah, 0.5% of the weights should be important ones.
## [30:30]
Yeah, because they are the ones that are changing the ranks.
You know, are directly affecting the ranks.
So yeah.
QLORA is the same.
LORA but quantized.
Yeah.
Cool.
No more good questions.
Any good questions.
No, nothing more confusion.
Cool.
Okay.
Let's go back to the slide and continue.
So let's see now what it means.
So imagine you have a full matrix of 4096.
Right.
The rank of the matrix is 4096.
What does that mean?
## [31:00]
The full matrix is 4096 cross 4096.
And if you get the numbers that is in it, it's 16.7 million numbers.
16.7 unique numbers.
Rank one, just one pattern repeated in scale.
Rank 32, 32 independent patterns, right?
So one rank means there's only one pattern.
32 rank means there are 32 independent patterns.
Fine tuning updates tend to be ranked 32.
So the hyperparameter you select like 16, 32, right?
What it tells you is that we'll only change 32 independent patterns.
Or we'll only change 16 independent patterns.
Even for a whole, this 16.7 million numbers of matrix.
There's a coil analogy from here.
A coil of 100 people singing, but only four unique parts like guitar, boil, etc.
## [31:30]
The other 96 are harmonizing or doubling it.
You only need to record four unique voices.
The same thing that we just talked over.
So let's see what happens.
You have an original weight matrix like the original weights W of a model,
which let's say has 16.7 million parameters.
Instead of this, which is B into A.
Instead of updating the full weights, what we do is we take two things.
One is A, second is B.
In here, if you see 4096 cross 32.
Because we chose rank as 32.
What does this give us?
131,000 different parameters.
Second thing we take is B.
32 into 4096.
So if we, let's look at it visually.
So we have this whole W matrix, which we don't want to update fully.
## [32:00]
What we do is we do make an E matrix, which is like this.
E matrix, which is W, which is, you know, this matrix is 4096 into 4096.
We make two different matrices chosen on the rank.
So let's say the rank we chose here is 32.
So A will be 4096 into 32.
## [32:30]
So we are down bringing it down, right?
Then we'll have a B matrix, which is 32 cross 4096.
And when in the end, we finally combine this.
So, you know, simple matrix multiplication gets us back to 4096, 4096,
which is the same model size.
And we only updated a few weights, which is the number of ranks we chose for.
So these are, you know, these together make 131, 131.
And together they made 262,000 different parameters.
## [33:00]
Rather than training 16.7 million parameters.
We only need to train 262k parameters, which will give us, you know,
faster speed, you know, better and comparable performance,
which we will get by.
And the model will also not forget.
And the catastrophic forgetting will not happen because, you know,
a lot of the model weights are freezed.
And we are not changing much of the model weights, but only a small part of it.
So the other model weights do contain the previous knowledge,
which we don't want to forget.
And we are only updating these fewer weights.
As you can see W is frozen, which means we are not actually touching them.
We're only touching A and B and A and B are the things that are trained.
The final output is W frozen, the frozen weights into the A and B matrices.
We just seen in alpha and R is the rank and alpha is the other hyper parameter.
## [33:30]
The learning rate.
So, yeah, usually if you want to see it, if I go back here, let's say we have this,
we have two parts, right?
One is the frozen path in which there are no updates.
And then second is where we make two matrices.
One is we make the 4096 and down project it to 4096 into 32.
So that's a smaller matrix.
And then we project it back up to 32 into 4096 together.
They make up the same size of matrix, which both of these are denied again.
And we get the final weight output.
That is how it happens internally or if you want to know mathematically.
So after training, we merge them up.
W nu is the alpha by the hyper parameters into BA.
## [34:00]
If you multiply 4096 into 32, 32 into 4096, we get back again 4096 and 4096.
And then the frozen in this, those both can be directly added since they are of the same dimensionality.
So we only made one extra matrix, right?
The 32, the 32 one matrix, one extra matrix.
And because of that, we saved up memory.
We reduce the inference cost.
And we are learning the same thing we would because that thing is proven that even if you will do a full fine tuning
and you do a lower fine tuning, you'll get the same results.
But you know better in some ways that now it is getting much faster.
It is not doing the catastrophic forgetting thing.
Because most of the already learned weight are frozen and we are not changing them.
## [34:30]
Yeah, this is the memory update, right?
Before we were seeing that we will need 60 plus GB for full fine tuning and 8 billion parameter.
But now for an 8 billion parameter model, we'll need like 4.2 GB VRAM, which we can even do on a cool lab notebook.
And that's how these things are done.
Let's see.
So yeah.
Rank, size of the bottleneck.
Rank is the thing we talked about.
The independent features we want to update.
Alpha is the scaling factor controls, you know, how much LoRa affects the output.
It's not learning rate, sorry.
But yeah, alpha is generally, you know, equal to the rank.
Then there are target modules.
So in attention, what do we do?
What do we want to change?
Query projections, value projections, key projections.
## [35:00]
And you know, what do we want to change in FFM?
General setting is you update everything in attention and everything in FFM.
But for, you know, continued pre-training, we need to train, do these two extra things,
which are embed tokens and element.
We'll talk about why.
And then the dropout, we've already talked about it.
It's generally zero while fine tuning.
Anything?
Yeah.
Cool.
Opening up the chat.
Before this, do we understand the analogy of what low ranks are?
The analogy, why low ranks are?
The maths that, you know, freezes some weights and we only updating a few weights.
They work before, because in the research, we find out that even if we do full fine tuning,
it hurts the model rather than teaching, rather than, you know, doing low rise much better.
## [35:30]
What is post-training quantization?
Do not know.
Cool, cool, 70%.
Okay.
How do we get A and B?
Just, you know, the algorithm is written and you can read it if you want, but generally,
you take the whole matrix of the whole model you want to train and you, you know, make
a new matrix, which is cross 32 to 4096, cross 32, or whatever the rank you choose.
## [36:00]
Same way you get B.
Take one example of small matrix and explain through, how do I do that?
I mean, it's just matrix multiplication, right?
4096 into 32 and 32 into 4096.
You'll get back again, the 4096, 4096, which is the same size of the ultimate model that
you have, you know, same model, same size that can, you can easily add, but rather than
training this whole model, we only trained a part of it, which we chose via ranks.
How do we know what weights also?
Let me show you.
If we go here.
Hmm.
Hmm.
## [36:30]
Hmm.
Hmm.
Hmm.
Hmm.
Hmm.
Hmm.
Where is it?
Where is it?
Yeah.
So if you see the total weights in my model were 149 million parameters after applying LoRa,
or, you know, what actually will be trained are only 13, 40 million parameters and all
these other are frozen.
And you know, how are we getting this?
Is that when we run this from fast language model, which is something that, you know,
Huggingface provides, there's a module they have made, get PEF model, which is get parameter
efficient model.
## [37:00]
Parameter efficient model is the whole, you know, branch of these finding, which is parameter
efficient.
How is it parameter efficient?
Because rather than training 145 million parameters, we are only training, what?
40 million.
We give it the model we want to train the target modules, right?
The rank, the alpha, the dropout and any other thing, right?
Random seed or the state of the model.
So you provide all of this and it gives out to you that, okay, these are the total parameters.
These are the trainable parameters.
These are the frozen parameters.
And if you want to, you know, how they're happening, we just saw how they're happening
inside that.
Okay.
We froze some weights.
We free some, some big chunk of the weight and we only train a particular amount.
## [37:30]
How do we found this particular amount by the rank you're choosing?
So imagine if the whole, imagine your model, right?
Which has 16.7 million parameters.
has is a matrix of 4096 cross 4096 right if i go back so yeah it has a 4096 cross 4096 which is
what 16.7 million parameters then it uses the rank and then based on these ranks we make two
different you know sets of smaller things one is a one is b what is a a is 4096 32 b is 32
cross 4096 which make up these two different matrices which are you know much more smaller
## [38:00]
than the original models and together they make only 260k parameters and these are the
final thing that will get updated after updating we multiply them up because after matrix
multiplication they'll again become 4096 4096 and then we can finally add the frozen weights as well
as the the weights that we you know just find to know now do we understand it i got 70 in the chat
so let me open up chat directly cool any good questions in the essence we are only yeah we are
## [38:30]
only updating a selected yeah i'll update talk about hyper parameters once again so the model already
knows a hundred percent let's suppose and we are forcing it to just focus on 20 30 percent yeah
did not understand the math and yeah so hyper parameter the main hyper parameter here is the
rank rank is the independent features you want to change so rather than changing 4096 independent
feature right we are only want to change only 32 independent features which are good enough for my
model to learn why is it good enough because you know a multiple set of full fine tuning was done
a multiple set of a lower fine tuning was done and in the end both perform same
so 32 is the number of parameter that we are 32 is the number of individual features
## [39:00]
in a big you know model that we want to update what is the target modules we'll go back to this again why do we require to
freeze original because we do not want to update update those weights because they will say the same
we are only updating a small amount of the weights on the original model should we run the example code
yeah yeah
transpose is making much more sense here cool cool cool how are we deciding that 32 how we are so you
again hyper parameter you choose it based on what if you know data is small data is very similar to
what it has learned during you know pre-training you keep the rank small you do not want it to
you know go much you do not keeping rank lower means training smaller numbers of parameters
## [39:30]
at 32 we train only 260k at 16 we train what like 100k parameters and so on and so on yeah is it like
decomposing matrix and training those weights again and then yeah so rank 32 is fixed change according
to the input yeah is this why people use to say why 32 is chosen again a hyper parameter can't we make
that 32 to 64 yeah you can that's the exercise that you have to do that what happens at 16 what
happens at 8 what happens at 64 it will take more time to train higher ranks but yeah something you should do
so again discussing on the hyper parameters
## [40:00]
we have ultimately one hyper parameter as i would like to say which is rank rank is you know the
independent features you want to update higher more capacity more parameters to train we need more
memory as simple as that alpha is the scaling factor you know if you see go back in this
that at the end we take the feast model we take the one that we got from the slower training and then we
have a scaling factor which is alpha by r alpha by r r is the rank alpha is you know escape is kept
same as the rank so they you know gets cut and finally becomes one which is you know one to one
## [40:30]
scaling if you want this model to focus more on the lower outputs so make the model two three you know
scale it by two scale it by three times scale it by four times that will you know multiply your output
weights by four times and ultimately give us give you know more increasing the amount of increasing the
magnitude of these lower weights rather than the frozen weights generally it is kept at one
the target modules are the weight matrices right in attention intra and attention in ffm we have
different you know query query key projection and ffm we have the up down and gate so what our target
## [41:00]
modules are which of these weights we want to update generally all of those are updated in cpt we
require to update mbit tokens and lm head as well why we'll see cool now are we clear on this
what is this
yeah
cool 80 sounds good
any good question yeah we have already discussed some question we have repeated
## [41:30]
again y ranks by alpha by target module now we'll see why do we need these two extra things while
training while doing the continuity training let's see on that so yeah embed tokens i've already talked
about they take your token id and convert it to vector and they are they happen they are at the input
while lm head has the output they take the vector and turn it back to token id so it can be given a
probability distribution right the token can be given a probability distribution why do these two
things need to update and continue pre-reining but not in sft in sft we are just eating the model
instruction so and there are no extra tokens that we're adding imagine in cpt we are teaching it new
## [42:00]
domain knowledge it does not know anything about that domain and we are teaching it that domain
knowledge or we are making it better in that domain let's say the domain is financed it does not know
what EBITDA is there's no particular token which says EBITDA there's no diluted EPS i don't know even what that means
subordinated debentures and 10k it does not know what all these things means no do i but we want
this model to have these new tokens and that's why we need to update these tokens right that okay while
embedding you will embed a bit as a single token while outputting a bit as a single token to output
right all these things can happen and the common mistake is people assume that okay we do not need
to update embed and lm head while doing cpt which is the most common mistakes which which happens when
## [42:30]
doing cpt yeah that's why embed tokens at the input which converts token id to vectors and lm head at the
output which converts vector back to token id which then are given a property distribution and to make
since we are teaching it new domain knowledge we give it you know new tokens it can you know for a map
which are EBITDA and k EPS etc etc and at the element again so these can be converted back to tokens like
EBITDA etc if it wants to output that and that's why while doing cpt we need these two things which
are added in the target modules as these are the things that we will also want to change the weights
## [43:00]
of do we get why do we need uh to add these uh embed tokens and element to the target modules while
doing cpt and not value safety let's just go back
embed tokens take token id and gives you back the vector while lm head takes your vector
## [43:30]
and gives you token id to every token id some word is connected right so two five three seven can mean
it contains it will map to rich and same for this right why do these two things need to get updated
just a second because in continued pre-training we are adding slash providing new domain knowledge
## [44:00]
let's say if the new knowledge is about tech and imagine the model does not know anything about
tech development and all these things and we're adding it if we pass stuff like we fe aws what else
k8s lms low rank adaptation etc etc the model would not have any token that you know can classify or
take in that information and give it a particular token id because it has never in pre-training met
## [44:30]
these tokens or know about these tokens but in our knowledge since we know that these are very
common things back in print and aws devops kubernetes lm etc etc right we want that okay while doing cpt
we also want to train train weights of embed tokens and lm head why because we want the model to learn
these new tokens you know these new words which can be a new token which will help them to output and
that is why lm head or sorry that is why these two things these two matrices are updated in cpt and not
## [45:00]
in sft because in sft in sft we are just instruction fine tuning which means for a question
response and answer or teaching it you know a chat template that okay user then assistant
and since it is not teaching or using any new tokens any new these knowledge it does not need to update
## [45:30]
those matrices but in cpt we do know we do need to update matrices now is it more clearer
80% for the others let me open chat quickly i just repeated twice already clear again thanks clear clear
okay then who the why the f who why not say yes in the bowl
## [46:00]
just told you difference between sft at the start of the class again here
cool no more questions in the chat we continue so yeah that's why we need so yeah a quick side note
on quantization quantization is basically you know lowering down the bits so the precision we want
to work with in general if we talk about what is it uh yeah sorry so float 32 is which our computers
basically work on which is 32 bits per parameter or four bytes per integer that's it right float 16 is
## [46:30]
again 16 bits per parameter which cuts out exactly half and again same thing so float 32 means we are
giving a floating point 32 precision right to up to 32 decimals point a float 16 up to 16 decimals
intake to eight decimals and a four us and a four and yeah and they have different range in which
can work on intake will basically not overflow they're optimized for that and etc etc and they
basically lower down the size so what happens in qlora is we take the quantized base model so rather
than taking the full and exact base model we take a quantized base model four bit quantized or eight
bit you know whatever quantization you want to choose and that that's what quantization low rank
## [47:00]
adaptation is and then we have the same thing as lower adapters we train on them on the same 16 bit and then
finally they are you know merged back together nf4 is designed for neural network distribution almost
no quality loss so this nf4 is especially designed for neural networks to basically follow this
uh precision and it you know kind of helps out add some again some trade-offs but it works well so just
on a side note what we already understood what lora is what qlora is that we take the quantized base
rather than the full base cool so again if you have gone through the collab notebook right we have used a
## [47:30]
library which is known as unsloth if i do unsloth here unsloth dot ai
easily run and train models locally they give us a running framework they have released an app right
right now which you can just download select the local models like the base model and you know do a
lot of stuff from their app they if you you know go in their docs they have a very good documentation
section so you know jama 4 just released they've released that okay you can find it on our product we
have optimized that they do it for every model every open source models if you go to unsloth
## [48:00]
notebooks you can find out different notebooks which they have example you know jama 4 fine-tuning sft
notebooks quen 3 quen jama 3 mistral 3 deep seek opr grp or notebooks if you want to see it later text to
speech speech to text vision and everything that's what they do so let's see what unsloth unsloth is
not a different training platform or an algorithm it's the same math so it's the same thing we learned
right what happens in lora what happens in qlora what they do is they make it faster how do you make
anything faster is that they write you know customer custom kernels so for attention for fffn for embed tokens
for element they have written custom cuda kernels which is not open source they have used
you know fusing operations smarter checkpointing automatedly mixed precision so based on the thing
## [48:30]
they you know choose precision based on that and optimize a lot of stuff and that's why i would
say the other industry leader in this whatever so all the enterprises all whatever labs all whatever
people anything everyone uses unsloth but it does not change model architecture it is not an algorithm
it is not you know something new it is just a platform which does something faster how do they
do it faster they write custom things for it it's the same difference between numpy and pytorch if you understand that
cool nothing here gradient checkpointing is basically that okay you do not store
## [49:00]
uh after every every layer you store after you know leaving a layer or something like that
why because these can be recomputed when needed we only store some basically our checkpoints in game
like you do not save at every position you save after you reach to a certain point that's it why
because it saves on training time it saves on vram because you know we for storing we need memory and if
we are not storing again and again we are saving up on memory unsloth has developed their own
gradient checkpointing approach which also makes it much more faster so if you see right if i go back to this
notebook if you see here use gradient checkpointing and i have given it the value of unsloth i have
said that unsloth choose the most optimized gradient checkpointing which unsloth provides
## [49:30]
while getting the left model right or while doing lora and that is what gradient checkpointing is
so now tokenizing forward pass backward pass again the training loop stays the same nothing here
okay let's talk about catastrophic forgetting something very you know very intuitive will
won't take much time what happens when you only train on domain data so yeah before cpt the cat sat on the mat
general english correct revenue increased by random garbage because it does not have any information
about finance now we train the continue to retain the model on finance data after finding the
model response response revenue increased by 12 percent year over year but when answered when
## [50:00]
asked the question about the cat sat on the and it answered balance sheet the model got overfit
on the domain data since we only train the whole model on domain data and that is what catastrophic
forgetting is that while learning a domain data we forgot what the all what things the model
have already learned and that's what catastrophic forgetting is so why because gradients are greedy right
they want to make sure the lowest goes down for the fine tuning and by learning domain data or you know
overfitting on it they'll make sure that the domain or you know the lowest completely smoothens out
but at the cost of forgetting other things and that is what happened the model choose to forget
other things the optimal yeah that is what is catastrophic uh forgetting is so what are the
## [50:30]
solutions to it first one mix the data so you take 80 rather than training on 100 percent domain
data we mix up like 60 40 20 30 sorry 80 20 90 10 so we do a mix that okay 80 percent of domain data 20
percent of general data low learning rate means we weights will you know weights won't move too far
away whatever learning rate lower itself so if you use lower a lot of you know big chunk of model is
freezed out which means that these weights don't change and they'll stay the same they'll contain the
pre-training information so that's a big win again short training you watch the loss goes down and
if it platters you stop rather than going on training and training and training third is the learning
## [51:00]
rate again cool cool cool so yeah i think yeah so one smarter one last note would be that while doing
while doing this continued pre-training what are the limits that cpt made the model smarter not helpful
why because if you see what was the apple revenue in fiscal year the company revenue was 3 billion
dollar for fiscal year september etc etc etc and it keeps on going it continued x it didn't answer the
question right it is not answering the question it is just predicting next token next token it does not know
when to stop or how to answer the question so this is the whole debate or you know difference
## [51:30]
between cpt and sft that cpt teaches the models to sound like a domain that now it is talking about
and it's making sense about domain knowledge like the finance knowledge but it's not responding to
question and answer correctly or stopping when it need to etc etc sft teaches us that how to respond or
you know how to format your answer and all these things are done by sft so yeah what's next next is sft
just doing a part that we have done and then we'll go through this notebook all good up here let's see
hmm let me open chat and see if there are any questions chat difference between sft and cpt again done
## [52:00]
so the person who's asking yeah
is sft always done after cft let's say i mean there can be different cases quick walk around again
first step to last step yeah we'll do it in the notebook again so does 250k weight is capital of
changing yeah it is capable of introducing this new domain knowledge into this base model without
## [52:30]
forgetting previous stuff how do you make these slides in jupiter notebook
slide content i make by myself for collab i know what what sources there are right like where to download the
model where you use the training algorithm for and then i just use the i to write it out but the
slides are the time where it's you know time most time is spent for the slide set okay this this
this then this this this this then analog is to think that okay what here what here what here
yeah free collab is good enough with unsloth i i also trained 135 just for this with much you know
## [53:00]
so you have to do a lot of experimentation like increasing the ranks increasing the size of
data we are using and all of all of these stuff you'll find everything in the collab notebook
we had a rank matter we talked about it yeah if the model has already gone through sft it already
knows how to answer correct can we just do cpt to add additional knowledge you should i mean yeah
definitely one thing to try i won't answer this again the case here would be to try out rag to try out
## [53:30]
giving it a tool too if it can answer the certain knowledge and you know fill that knowledge gap
and etc etc any questions before we dive into the collab notebook
um fine tuning and reinforcement learning fine tuning which is reasoning and preference
so from starting getting the data making the data in a good shape doing the whole pre-training then
sft then instruction tuning then all in fine tuning that is the whole current state of how model are
## [54:00]
developed cool we'll start with the collab notebook
you can use a lot of free data sources that are available i downloaded something
sec 10k filings from hugging face which are the filings financial filings a lot of data is available
of hugging faces search for the data you want if not available you can try to make your own but yeah
first of all we install unsloth we install data set evaluate root score etc etc import torch nothing here
okay so from unsloth we import fast language model this is something they have given same like hugging face so in
## [54:30]
hugging face we also have this language model module in unsloth they've optimized it using their own kernels we choose the base model
we choose the max sequence length we want to answer in the seed then we load up the model and the tokenizer
so fast again so we from pre-trained we give it the model name we give it the sequence and we load
it in 4-bit so we load a quantized version of it and then we set up it for inference so we give for
inference and give it the model name this downloads the model and then say that okay the model is loaded
and the final weights are 81 million why 81 million because we use the 4-bit quantization
this is to basically generate text that okay when asked you know you return your tokens and all of that
## [55:00]
and then here we tested is that is this model good for financial information and not and these are the some prompts that we give it
that okay the company reported total revenue of it continued to 65 million dollar with a gross margin
of 18 percent no then you know rather than stopping here it continued not work revenues are much
higher than the combined sales for the last period so it does not know when to stop and when to not
it will learn when we do sft and you know four or five different examples like this then this is
something known as perplexity it will you know tell us how the model how if the model is surprised by the
token it outputs it will basically test that after doing cpt is the model less surprised or is the model
## [55:30]
more surprised which is the metric we want right that before cpt is the model more surprised on
financial data but after cpt is the model more surprised we want it after cpt it is just surprised
so we do a quick perplexity score on this and we get you know 11.3 and whatever whatever is what we
get cool then we load the data set that okay from hugging face we download this plias sec data set
and the training speed we download if we you know search for this on hugging face
hugging face
## [56:00]
so yeah this is the data set and it has you know train 373k rows we only use a few of it
it contains you know different text like this the text is like this you know business business overview
etc etc etc we won't spend time on it so yeah we downloaded we and then we only collect a subset of
it so we only connect 80 in total we only collect 100 examples 84 training and 24 validation and then we
download you definitely would or can try downloading more data and seeing for better results and better
you know complexity score now yeah this is just we are printing the data that okay this is what the
data looks like to annual report and get etc etc etc then we clean up the data set to remove these you
## [56:30]
know random stuff from it and yeah this is just for cleaning that okay after cleaning it we remove some
percent of the data we make different chunks of this data set so you know split text into overlapping
chunks by overlap without it a sentence likely when you increase by 12 percent compared to prior
error might get split into 12 and compared so we want these overlapped slip split because you know for
continuously of the data nothing here we loaded the data set we made the data set into hugging face
format you know data set from direct text to train chunks so this data set is now containing only
a single column which is text and it has 6830 rows validation data is also containing only a single
## [57:00]
column which is text you know has at 1200 rows now we compared we calculated the perplexity score
which is 19.1 before cpt now let's get into cpt we delete the current model we down mttd cuda so
basically empty out the gpu so there's nothing of the previous model then we reload the model for training
and the model is loaded this time yeah cool now key decisions rank we are choosing 32 rank because
we are teaching new knowledge and yeah based on how deeper or how long you want to train you can change
it up then the target modules all we want to change full attention so all the attention module we want
to change full ffm so all the ffm modules and then the cpt specific hrm tokens in my head we choose the
## [57:30]
alpha which we talked about that okay they are mostly the same because we want the scaling to be same one
and then the gradient checkpointing we use is unslothed cool now it gives us that okay from this 150
million parameter model i'll only train 40 million based on this log technique and i'll keep the 110
million parameters frozen cool then yeah we are training it for two epochs we are training you know
sequences per gpu get gradient accumulation at learning rate embedding learning rate optimizer data
handling etc at evaluation after every 25 step we evaluate and after every 25 step we checkpoint etc and then we
## [58:00]
start the training we are training on a t4 gpu which collab provides us so you know after every 25 step
we are evaluating it and calculating the uh training loss and validation loss and you can see from 2.76
it in how many minutes so in 15.5 minutes i only train it for 15 minutes on a very small set you know
so in 15 minutes from 2.76 it went down to 2.3 and after this that the final train loss of this as we
see you know come came down from 2.7 then we tried then getting new things that that total company revenue
15 etc etc we gave it the same problem to give it the first time and then the final thing is we
## [58:30]
compared the perplexity score earlier it was 19.1 on the same chunks when it is done after cpt it is
13.2 so even with a small training the model is now less surprised by seeing financial texts or
financial tokens and there's a 31 percent improvement here i've given some forgetting examples that is the
model forgetting the current this model did not forget this much because you only train it for very
small time a very small part of it and that's why this part six is something which you know you have
to do that we mixed 80 and 20 data this is only you know viable when you train it for longer time
like 40 50 one hour you guys can definitely try this out after that and that's how it will happen
## [59:00]
and this is basically that we are teasing sft that how do we want it we want to answer it in a
particular format and we'll see how that we teach it after sft and this is how we save the model so
we give it a path which we want to say about we save the model and the tokenizer and that's how we save
it just a quick walk through if now i'll open up chat and we'll go through with anything if needed
can't rerun it because it will again take 15 minutes to just attain and we can't just sit right there
we want to update every attention parameter right which is query keys values and the output so this is how we give it that okay these are the four matrices for attention
## [59:30]
i want to update right so in a model what isn't really there in a transformer right there's an attention
module and ffn module and these are on top of each other we want to update every attention parameter
right which is query keys values and the output so this is how we give it that okay these are the four
matrices for attention i want to update in ffn we have up down a projection so we project neurons up and then
## [60:00]
project neuron down so and there's a gate so we want all these three to update for every ffn module
and as we talked about cpt that continued pretending we also are introducing new tokens and it might
need to you know map these new token id to new vectors and new vectors to new token id and that's why we're also giving
these two matrices to update while doing lora do we get it now should be clear
chat is open
yeah
## [60:30]
data format again if we go here
p le is less sec
so you can see the data format it is a file name it is file is id er and you know cik which i don't
know what is a text which is the main id which is the main data here then the total word count and
the total character count what i clean here is that i only need text so i remove all the other columns
and from the text i remove that these special characters right i do not want the model to
pay attention to these so i remove these things these things and that is what data cleaning is
## [61:00]
how can we practice like a lot of code you share as a beginner how can we learn to
to be honest you really don't need to like type code to learn it right you should understand you know
what hyper parameters i'm setting how am i setting it what module is this and what module should should
what module i have called these are the high level things you should know it's yeah coding has changed
a lot and that's how i would if i am in your place that's how i would you know go through it
let's say i have given this i would understand it okay what is fast language model it is something
which unslow provides which is a module to load up these models in there there's a getpeft
model what this does is it takes my model which i want to fine-tune or which i want to you know
find which i want to fine-tune and it asks me for certain things what model do you want to
## [61:30]
fine-tune what is the rank you want the fine-tuning to be what are the modules you want to be fine-tuned
what is the alpha you want to set you know all these hyper parameters and for everything these
are the high level things if you are able to again how can we know we should take what you
have done is enough so after this doing if you are able to explain that okay if i train a model on
you know eight low eight rank or 16 rank or 32 rank what will your differences where will the
differences reflect where will i be able to see it if i change the data what would happen right all these
## [62:00]
different key decisions what would happen if i you know uh remove these embed and element tokens while
in cpt what would happen how will you know this if i just write a line here will you know this no
you will do you'll better notice if you just remove them down and train again you'll see
the differences and all of these things yeah no questions and such doing a poll and then we'll just
skim through the slides again once cool i should happy to go to the slides again and skim through it no
## [62:30]
yeah so if you want to show right you can show something you find so you can show them uh on
your hugging face account you can you know after training or after finding you can push your model
to hugging face same like you can push your code to github so you can push these stuff out talking
face you can join in discussions or fine tuning from there even you i have seen people from hugging face
discussions getting a job so they uh long list of discussions a long list of pushing different
## [63:00]
models telling that okay this model is you know trained on this this is trained on different
hyperparameter this is what i saw this is what i saw this is what i saw getting onto these different
discussions she's starting your own discussion and all of these different things helps
cool let's go back to these slides and just skim through them
so what is fine tuning we have a pre-trained model now we want to change some of it some
behavior of it and rather than starting from scratch we have a base model which we can start up on
the analogy here is would be after your school after your university you are a pre-trained model but
when you get a job you get you know better in a specific domain even if it hurts other skills a bit
## [63:30]
it's okay because you're getting better at a single domain and that is what fine tuning is
why fine tuning again this is done four different types of four highly high level ways of fine
tuning is continued pre-training supervised fine tuning rlf and rlvr depends you know cpd is doing the same
pre-training adding in domain knowledge sft is giving it or making it follow an instruction like
you know question answering qa pairs assistant user pair rlf dpo is more like preference that okay
as a human do i like this answer a do i like the answer your answer b the way the model has written
it and that is what preference fine tuning is and if you want the model to reason and all these things
keep a reason about math reason about code logic that is rlvr what is actually happening inside we
## [64:00]
have a tension block vfn block and there are some weight matrices which contains all the parameters
ultimately we want to change those weights and that is what fine tuning is the memory is
again it's the four problems we face with fine tuning is you know memory is consumed is very big
overfitting can happen again with five examples and our eight billion parameter it will just learn those
five to get the lowest completely down catastrophic forgetting is something that okay i learned a domain
completely but at the cost of learning this domain i forgot the other general knowledge i had
then we came to low-rank adaptation what is it that they found out even if we do full
## [64:30]
fine tuning and even if we do LoRa the end goal is the same but this is LoRa approach is much better
because we are able to get a lot of time saving memory saving and better and not forget you know
not face catastrophe forgetting and all these different things but the idea is that the way
change that happens during a fine tuning has very low intrinsic dimensionality has very low ranks has
very low you know independent features that get changed so why not just update a few independent
feature rather than updating everything and that's what uh and that's what low-rank adaptation is so
in a picture you have millions of pixels but when you apply a filter you have five sliders right
## [65:00]
like warmthness coolness graininess etc and by only changing these five different sliders you make
completely new completely new looking image and that's what in a big model you can do you can choose you know 16,
5, 32 different independent features independent directions that we want the model to change
then we saw this whole matter some of the voices for reason and we make a and b you know ax bx and
finally come back and merge them together cool cool cool nothing here and the hyper parameters for
low-rank adaptation or LoRa is that okay we have rank we have alpha target modules and dropout what is rank
rank is the you know independent features or the bottleneck you know that you want to
## [65:30]
basically train your model on alpha is the scaling factor if you want to scale it you just you know
basically it is set as same as alpha as same as rank but if you want scaling you can you know
try playing with it target modules are the which matrices we want the LoRa adapters to change
which are you know in attention we have q projection q key well query key value and output
in ffm we have a projection non-projection gate projection and for cpt we have to do two
extra things which are embed tokens and element why because these while learning a new domain
knowledge we have some new tokens which we want our you know model to or our tokenizer to
uh know beforehand which are a bit diluted dps about different different new tokens for the domain and we want them to have a specific token id rather than just using something from its own previous token
## [66:00]
tokenization and that's why while doing cpt and teaching it a new domain knowledge we might need
we need to update these two matrices as well along with the attention and ffm matrices
then we talked about uh q lowerizers that you know you use the quantist base model rather than
the full base model and basic quantization is we know fp32 is the full precision what happens in our
computers every uh 16 bytes which is four bits for every uh integer etc now we then we talked about
unslow that what it is why it is they are basically the same thing the same thing the same algorithm
## [66:30]
but they have you know written their customized algorithms customized customized kernels customized
operations smarter gradient checkpointing and that makes them much faster so it's like numpy versus
pytorch and it is very obvious that why pytorch is much faster in matrix multiplication than numpy
then we you know so what gradient checkpointing is that rather than storing at every stage every layer
you know this takes up so much memory so much space why we do checkpointing same like games we
do not save after every step we save after we reach a certain point and that's what unslow has developed
their own gradient checkpointing method which is very very well optimized for their use case and in the code we saw as well that we are
## [67:00]
using the unslow gradient checkpointing method this stays the same okay okay then we talked about
catastrophic forgetting which is that while learning domain data we might forget some or when we
completely forget the pre-knowledge or the general knowledge that's what catastrophic forgetting is
then we discuss the solutions that first is mixing the data using lower learning rate and we know when
while learning lower we discuss that okay a big chunk 70 80 90 percent the model is frozen the weights are
frozen so those weights never change and they make sure that you know these the pre-trained
knowledge stays safe and that's something which helps in catastrophic forgetting and then we saw the
## [67:30]
whole training run and then we saw that okay before training and after training we have a matrix
which is known as complexity or perplexity score which you know is a matrix of how surprised the
model is by the token it outputted and before doing cpt on financial task it was 20 after doing cpt for 15
minutes the score became 13 so modeling that's surprised now by the financial data which shows that okay
after doing the cpt it has some knowledge about you know financial data then we discuss the difference
between cpt and sft is the model is the model now knows you know what to answer for this question like
what apple what was able revenue in financial year 2023 it knows you know what kind of token should
## [68:00]
i output but it does not know how to answer the question correctly how to stop when to stop etc and
those are the things we teach it by sft so cpt is like to teach it a new domain sft is like to make
sure that okay now you know the domain let's talk about how you answer so it's like you know how you
prepare how you learn most of lots of things then you know do some time for interview preparation
okay how should i answer how should i format how should i present my answer and that is the good
difference between cpt cpt is your whole learning phase sft you know interview prep
cool cool cool yeah so this in terms we learned about fine tuning we learned about parameter efficient
fine tuning in which comes lower q lower and then we did cpt catastrophic forgetting and so yeah
## [68:30]
in uh summary this is what we have done and a whole recap of it that's doing a relaunch of the poll to
see if we are good 90 percent is great let me open up chat
yeah you need to experiment a hell lot with this i i remember i in my hugging face account i pushed i
## [69:00]
don't know how many different models if i go back failed experiments it didn't learn didn't perform
better oh how do i show you see i have so many different models under my name these are all
failed experiment and finally that something worked and you know different things different
different things i did so experimentation is one thing for sure
## [69:30]
new knowledge and why do we yes finance is still english right but abita do you want the model to
take abita as you know three four or five six different tokens like you take a different token
bit different tokens different tokens no because in financial terms abita itself means something
so it's better to teach a bit as a single token website for practice for machine learning we have
dpml.com but a lot how to push it seemed like it how to push to hugging face
## [70:00]
you download the hugging face up login and then yeah either you can do it via code so you have a folder in
which you store so create repo from this whatever name you want and then you want that okay upload this
folder to this repo id and that's it there are two three different ways to push if you can also
push a data set you can also push a space and in git you can also via git you can also like git clone
## [70:30]
something from hugging face commit and push as well any other question oh
i'll check out this sure cool no other question we'll call this class then cool cool cool okay this was
the class we've already talked about what to do after this class but yeah then we'll continue all
the different topics which are sft and you know then preference fine tuning and then etc etc cool with
## [71:00]
this we'll see you next week with yeah another collab notebook and some slides cool cool cool 100 plus i guess
yeah cool cool cool cool bye guys see you next week have a good night
