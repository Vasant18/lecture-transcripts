# Week 6 - AI&ML | What Changed Since 2017 — and Let's Build It | 21/02/2026

## [00:00]
Thank you.
## [00:30]
Hello, hello, hello. Can you guys hear me? Can you guys see me?
What's up? What's up?
Nice, nice, nice, nice.
Cool, cool, cool. Let's wait for some time. Let people join and then we'll start.
So yeah, the agenda for today is basically, you know, we learned what transformer is, what different layer are, what normalization is,
but positional embedding is.
## [01:00]
The next idea or the next thing that we are going to cover today is basically what improvements or, you know, changes have been made to that architecture.
Let me increase the volume of it.
Just a second.
Yeah, it should be better now.
## [01:30]
So yeah, we'll learn about, we'll basically see what changed, you know, what changed in attention, what changed in positional embeddings, what is currently used in the current models like when, Lama, or yeah, the latest models and how that architecture is a bit different.
I mean, the general idea of the transformer and the attention is the same. But yeah, some optimization, some memory optimization, some compute optimizations are there.
So we're going to look at that. And yeah, we'll basically do a quick recap of everything. And then if we have the time, we'll look into a code or in the next class, we can, you know, train a small language model to basically predict and see how all the training pipeline goes.
## [02:00]
So something which we can, we can train in under, let's say, 30 minutes, a very small subset of things, just to give you guys an idea of how training follows, you know, how to look out for how do you code it out?
Yeah, what does the loss curve look like? How does the generation works? But what are all the things that we need to care about? So that post that I think, yeah, then we'll be in a good place to, you know, start exploring the applied.
## [02:30]
Okay, I think we can then learn more about how to interact with different API's. And we'll start with, you know, different agentic stuff that is happening, what even our agent, different agentic libraries, and then yeah, that would be more actionable, I guess, that is something you can apply to your full stack projects, and you know, make them, you know, AI assistant, so that will be the next thing after this.
## [03:00]
Cool, let me just open up everything and share my screen.
Yeah, applied AI is going to start in the next few classes. So you cover and start everything from them.
If you are watching this class for the first time, you might not get a lot of things, there are some, you know, dependence on previous classes, we learned about transformer attention and all of that. So yeah, it would be better if you go through them first and come back here.
## [03:30]
So yeah, which framework is most popular for agents, right now, I guess Lang graph is the one that's mostly used. But other than that, yeah, people have different
framework, some have their own, other assignment, really, for you know, these
implementation and all the things that we are doing assignments, I'll try to make, oh, I'll share one assignment for pytorch, the thing we did in the last week. And after that, when we, you know, in the next class code out a small language model, I'll give you an assignment, you know, basically, code your own
## [04:00]
own small assignment or code your own small language model, on a specific data set that we'll talk in the next class about that will be your assignment. And that is something you know, you can train and see that Oh, this is how my model predicts the next word, this is how it's going and all. So that would be it.
## [04:30]
Cool, cool, cool, let me just share my screen.
Can you see my screen?
Let me see the chat.
Yeah, sounds good. Let me start the local recording.
I hope this is working. Yeah.
pytorch done. Yeah, we have gone over the basics of pytorch.
## [05:00]
I'll share an assignment based on it. And then you can you guys can you know, code it out and see how much do you contain what else do you need to learn and all of that.
But yeah, so the basically will be this is like, yeah, I will try to give up a recap of what we have done. So yeah, basically what
attention was if someone forgot and all of that, this training part, we might not do in this class, we'll, we'll see if we have the time for
it. But yeah, the general idea would be what change and whatnot. The next class would be just you know, training a small
## [05:30]
language model from scratch. And then the assignment for that would be I'll give an assignment for you to train a language model
based. Yeah, you can train it on your data. So you'll learn two things like collecting data and then training the whole
thing and see how that works for your data. That will be the next class, that will get into applied AI and stuff. Yeah, then we can
figure out what we do.
Okay, I hope the audio, the video, the screen share, everything is okay. And then we'll start
## [06:00]
Just a second, guys.
Oh, what positions can be basically after this, we'll start applied engineer so applied AI and you know, stuff
## [06:30]
related to it. So you guys can definitely apply for things like AI engineer roles and intern roles, etc.
And other than that, for these kind of more on the, you know, architectural side or, you know, implementation
side, there's directly no way or there's not a direct job role for this. But there's a role named as research
engineer, which you know, compromises both of Korea and applied AI. So it's a mixture of both these things.
Will LLM work for numerical values? Yeah, yeah. How much ML we know? I don't know what that question is.
## [07:00]
But yeah, the local recording started. I'll turn off the chat for now. We'll open up, discuss a lot of doubts
today, so that everyone so that yeah, people attending this class at least know what's been done in the previous
classes. So you can check that off. And then the next class, you can train a model. So that will be a final
## [07:30]
step of you know, building things block by block, then seeing how it rains, then seeing how it predicts, and
basically a small language model for yourself. Cool.
Okay.
We'll start off. Yeah.
So this is basically the classic transformer. We know we have looked over it. It starts with let's zoom in to this diagram.
## [08:00]
So yeah, this is encoder part. This is decoder part. Let me also bring up and here.
This part is usually not used in language models, language models only use this right part, which is known as decoder
part. So all the language models that we see are decoder only models. This, this part is not used, but in the actual
transform of paper, when the transform of actually first came out, this was the architecture they gave that there's an
encoder model, there's a decoder model. This is basically used when you have to, you know, juggle between two
## [08:30]
things. If you are, you know, working on translating a language, then you can work one side can be French one side can
be English. So you can encode French, and your decoder can try to decode the French and that's how it learns. But for
yeah, language models, chat, GPT, cloud, etc. This part, the right part decoder only models is used.
Cool. So this is basically, yeah, it will start with whatever the data we have, we'll have our token
embeddings, token embeddings are what we have, you know, text, that text first, first gets converted
## [09:00]
into let's go to Excalibur.
Let me clear out this.
So yeah, let me just, yeah.
So first of all, we have, you know, simple text, it can be anything that is then converted into different
## [09:30]
tokens. For this, people use different techniques, you know, they can do subword tokenization.
First is let's write them down.
First can be subword.
Another, another can be byte per encoding.
Another can be character level so that each character is a token.
And yeah, each company have their different, they have not open source, most of it.
Yeah, this is how it goes.
They have different, you know, tokenizations.
What this does is basically takes your text and based on its tokens or based on its vocabulary, it, you know,
## [10:00]
splits your text into different tokens.
These tokens are then assigned a token ID.
So for our case, if I write here, you know, which can be
let me write it instead here.
So we have the text this shop, it might get broken and down into token like this plus ABH.
So it might have just two tokens, right?
## [10:30]
Yeah, it can be just a subword tokenizer tokenizer and it can break down the text or the word which have into two tokens.
And then this can have, you know, different ID 1221 for a shop, comma, five, four, five, six for ABH.
So this can be like this post this, you know, out of updated here, post this, we get into our token embeddings from these token IDs or tokens, we generate token embeddings.
## [11:00]
These are basically, yeah, these are basically high dimensional vectors that we generate out of these weddings, these tokens.
Basically, they are GPT-2 like models.
It is of 768 dimensions.
What that means is basically that
every token token like this 1221 is assigned to RISH, right?
So that token is then converted into a token embeddings, which is of 768 dimensions.
Why these many dimensions?
Because in vector space, this allows them to explore different trajectories.
## [11:30]
And after the overall training, the same things cluster into a similar group, another things cluster into a separate group and all like that.
So that is the next part.
The next thing that we learned about transformer was I'll open up chat here.
So yeah, let me just question, question, question, question.
After this, we'll have a transformer block.
## [12:00]
This has its own, you know, different normalization layer, attention layer, multi-head, multi-layer perceptron layer.
So these three in blocks are then repeated seven, eight times, however much depends on the company that's building it.
So my question here is, you know, just to check understanding, what is the step we are missing here?
What is the one thing that we do before passing this to transformer?
Let me open up chat quickly and see the answers.
Positional embedding, Positional embedding, Positional embedding, Positional embedding, Positional embedding.
## [12:30]
Sounds good.
Everyone do seems to understand that.
So yeah, here would be Positional embeddings.
We add Positional embeddings.
What are these embeddings?
We know that a transformer inherently or on its own does not know anything about, you know, what is it?
Does not know anything about positions because everything, every token gets parallel passed to it.
So it doesn't really have the sense of what's first, what's second, what's last.
## [13:00]
So just to, you know, give that sense to our transformer model, we add Positional embeddings.
How do we do that?
We, you know, check a sinusoidal way of doing it.
Today we will learn that, okay, that is not the most optimal way the Positional embeddings can be done.
It has some nuances.
It has some challenges.
We'll see how that was solved and what is the next step technique that is used.
So we learned, right?
So we learned about Sinusoidal Positional embeddings, but what's currently used is rope, which is rotary Positional embeddings.
## [13:30]
You can kind of make sense by the name.
So it has something to do with rotations.
We'll see what that is.
So that's the basic thing.
So we have text, we have tokens, then we assign them a token ID.
Each token gets converted into a token embedding, which is however much dimension we can.
## [14:00]
Then we add Positional embeddings to it.
And then that is passed to transformer block in our transformer block.
Let's check.
What's there?
Let me ask you guys first.
Let's just make this down first.
Cool.
We'll have some basic things are like, I'll create three empty blocks and then we can decide what comes where.
So I'll just ask what are the three things or what are the four?
## [14:30]
What are the five things?
How much things?
How much you recall?
What are the things that comes, you know, in transformer block?
Let me open up chat quickly and see the answers.
QKV QKV is not the right answer, guys.
I'm asking the transformer block, not the attention.
So yeah, one thing that comes is attention.
What's the second thing?
Second thing that comes is feed forward layer.
Correct.
## [15:00]
Cool.
Add a norm feed forward.
Add a norm feed forward and attention.
Cool.
Some people do to get it.
Some might not.
So let me just, you know, write it down.
What are the three things that comes here?
Yeah.
Let's just remove these blocks for now.
The first thing is basically our attention, attention module.
Or yeah, self attention module, if I'm being precise.
Self attention module.
## [15:30]
What's the second thing?
Second thing is basically adding plus normalization, which we learned about that.
Add the output of previous stuff I had and then normalize it so that it's, it is, it is, it is contained in a boundary so that the values doesn't get too big or doesn't get too small and the model can easily work with it.
That's the second thing.
The third thing is basically a feed forward layer, which is a basic neural net.
## [16:00]
It takes in the output from self attention, you know, does the neural network thing or whatever that is and passes that down and then again brings that down back to the value of the, you know, our vocabulary.
So that after this, the final thing, we can then use this to, you know, generate different tokens.
What comes next, what comes next?
And that is basically it will give the probability that, okay, 70% times this, this is the first token.
0.7 is it's a weight of coming first.
## [16:30]
So these three things are the main things that, you know, are contained inside a transformer block.
Let's go back to our slides and see.
So we have the text.
We convert them into output embeddings.
Then we add the partial embeddings.
Right.
After that, we do multi head attention.
So let's also make this clear that what this is.
So you are seeing the term masked multi head attention.
We have already, you know, discussed some part of it.
## [17:00]
But yeah, let me just clear the drawings and see what that really is of what, you know, just, just to tell you guys what that is.
So the question is, what is masked multi head attention?
We know what attention is, right?
Oh, why is it coming again?
Sorry, sorry, guys.
So yeah, we know what attention is.
We know what multi head attention is.
My question is, what is masked multi head attention?
## [17:30]
Can you guys answer?
Let me open up chat to see if anyone knows.
Waiting for answer.
No bro, no bro.
Okay.
Sounds good.
Yeah, it is causal.
Is it causal attention?
Yeah.
It is causal attention.
Hiding some.
Yeah.
Correct.
People do have intuition about it.
So it basically is, you know, the goal or the whole idea behind the transformer or the whole this language model thing is that they are just next token predictor.
## [18:00]
Given a text, given a word, they can all they can do is just pick the next token.
Right.
That's their goal.
So it can be like the.
Great.
Great.
So this is basically a way to tell when the model first sees this, right, the its goal or what it can do is basically generate great.
## [18:30]
Then when it sees the great, it will generate wall and then see the great bowl of then you generate off.
And after this, it will generate China and all of that.
Right.
This is this can give you kind of an intuition behind mask multi attention.
Our goal is to basically, you know, predict the next word.
So when we are, you know, on the first word, we don't want the model to see what the second word is.
So we basically zero out the values here.
So imagine we just have these four words.
## [19:00]
If I go down here.
So that our model cannot access future information.
Right.
That is what it is.
So when it is generating the second word, it will only see the first word.
When it is generating the third word, it will only see the first two words.
When it is generating the fourth word, it will only see the first three words.
It cannot see the word that is already.
## [19:30]
It cannot see the word that it had to generate.
So that is the whole idea behind, you know, mass multi attention that when we are training, we'll only show that.
Okay.
At step one, when you are, you know, just.
But when you just have input as a single word, you cannot see the next word.
The value for it will be zero.
You have to, you know, generate it after you generate it.
You can then access both the, both these words, and then you can generate the second, third word.
After generating third word, you can access all three words and then you have to generate the next.
## [20:00]
So that is the whole idea that while generating the current word, it cannot look at the next word.
Cool.
Do you get the idea?
Let me do a quick poll.
Poll, poll, poll.
Do you get?
Yeah.
It's basically just that we are not allowing it to see the future information.
Cool, cool, cool.
That's great.
Let me open up chat to see what the questions are.
But yeah, very intuitive, just to make sure that we are hiding the future information.
## [20:30]
And then while, while we are training this model, it can only see that, okay, this is the current one.
And my goal is to generate the next word.
Then, yeah.
So what makes sense?
We have to not show it the next word, right?
We have the training data set, but we wanted to predict the next word.
That is the whole idea behind it.
Multi-head attention is the basic concept, right?
We have attention which will, which basically, you know, checks the correlation between different word and assign the importance of each word to different word.
## [21:00]
Then why are there multi-heads?
Because we want to, you know, explore different perspectives.
That's why instead of using a single head, we use multiple heads.
That is the whole concept.
Mass multi-head attention just means that while training the model, we are not allowing it to access the future information.
Imagine my whole, imagine my training text is my name is Risha.
Let's go back to Eskeleto.
Imagine my training text is my name is Risha.
## [21:30]
My language model at step zero.
Right?
It will see my, I'll input it my, right?
What is its goal?
Its goal is to lower the lows, right?
The ultimate goal is to be, as we train, we have to lower down the lows.
So what should be output LM?
Output for step zero.
## [22:00]
What should be the LL language model output for step zero?
Let me open chat to see the answer.
What should be the output for step zero?
Name, name, name, name, name, name, name, name, correct.
You get it.
So the output for step zero is name.
Let me write it.
Right?
Then at LM step one.
It can see my name.
LM output.
## [22:30]
Step one.
It will.
What does it will be is, right?
So you can see that at step zero, it cannot access the name is Risha, right?
But it's already available in training set.
So if I have to, you know, if I just input the data here, it can access.
So what we do is basically at step zero, it will see something like this.
And it will output the name.
So at the next step, it will see something like this.
That, okay.
Earlier, I knew one word.
I had to predict all these other words.
## [23:00]
So at this after step one, I predicted the next word.
But then yeah, two words are still unknown.
After this, this step, what would be at step two?
Step two would be my name is, and the last word would not be known because it has to predict that in the next step.
LM output step two.
What would be it?
It would be Risha.
Final output.
Oh yeah.
## [23:30]
LM step three.
What would the step three see?
It would basically see my name is Risha.
Cool.
This is the whole concept.
So we have masked the information.
We have masked the future values.
If we did not mask this, our model can already access all the training data.
Then it would obviously know that the next word is the next word is name.
The next word is is the next word is Risha.
So it will directly predict that.
Okay.
Okay.
Okay.
I don't even need to have to learn anything.
I can just, you know, copy paste.
## [24:00]
I can just, you know, output the next word, next word, next word.
Cause I can already see them just to stop this from happening.
We have masked the future values.
That is the whole idea behind masked multi-ed attention.
Now do we get it?
Let me open up chat.
Uh, sorry.
Let me do a quick poll.
Great.
For the people who still don't get it.
## [24:30]
Let me open up.
I think I have explained it, but yeah, let me open up chat to see what the still the question
is.
What if it predict is LLM continues.
Yeah.
It will get, you know, penalty for that word, but it will continue generating.
So, yeah.
I don't know how you must.
Yeah.
The minus.
Basically, it's not zero.
## [25:00]
If I have to, I'll show you when we'll code.
But what it really is, is that is this.
Let me show you guys this in a matrix, my name, my name, my name is, my name is, so this will
be a matrix, right?
## [25:30]
It will be a matrix of four words.
At this position, we have only access to first word.
So this will be, we'll assign this negative infinity.
Same for the next position.
Negative infinity.
Same for the next position.
Negative infinity.
Same for the next position.
Negative infinity.
Same for the next position.
Negative infinity.
Same for the next position.
## [26:00]
Negative infinity.
How that is done.
So if you see.
Let me, you know, bring other thing.
Where is it?
So, yeah.
Let me change the color.
Yeah.
So if you can see, this is a diagonal.
This is a diagonal.
In matrices, we can definitely do that.
That across the diagonal, we can, you know, all the upper values, we can turn them to negative
infinity.
Cause yeah, this definitely makes sense.
Cause in a matrix, you know, we, we work in a matrix inside a transformer or transors.
This math properly applies that.
## [26:30]
Okay.
Across the diagonal, the values below it are the things that the model, you know,
generate step-by-step, step-by-step, step-by-step.
And the values above the diagonal are the values that, you know, it has to generate.
So we can, you know, mask all the values that are above the diagonal.
That is how it's done in code or in math.
So it's basically just diagonal and across above the diagonal.
You can negative out negative infinity out all the values.
That is basically what masking is.
## [27:00]
Now, I hope people do get it.
A quick poll just to, for that.
It should be better now.
Cool.
Yeah.
Now it's a lot better for the last set.
Of course, training data is very huge.
How will this handle?
So it will be a very huge matrix.
We cannot, you know, manually do this.
What we'll do is basically across the diagonal, all the above values, we'll set them to negative infinity.
## [27:30]
How?
Yeah.
That is it.
Cool, cool opening chat to see there's no more doubt left.
So we are clearing out doubt.
So there's no doubt left after this class.
Yeah, it's why?
Yeah.
One guy answered it correctly.
We do negative infinity because when we do softmax in softmax, that would be zero.
Because the whole idea behind softmax is to, you know, across whole, across each column, it will total out the sum as one.
## [28:00]
So yeah, negative infinity will turn to zero.
And that is what masking is.
What is benefit behind masking?
Is it, yeah, full training data, whatever it has to train will be masked.
The benefit is obviously that this is how the model will learn.
If we do not do masking, it can just, you know, get the values from plus one step and put it, put it as the output.
There's no learning there.
It is just, you know, taking values and putting it there in the output.
But when we, you know, mask the future information, it then has to generate it via the whole the attention process.
## [28:30]
And as it trains, it's, you know, gets better at predicting.
That's what the whole idea is.
Cool.
So yeah, we have masked multi-head attention.
And post that we have normalization and we add up all this stuff.
And then again, multi-head attention.
Then we again normalize the last layer.
And the third part is feed forward layer.
This is basically a simple neural network, which will basically, we have already talked.
This is something like this.
## [29:00]
Oh, sorry.
I can just copy this.
This, this, this, this, this, this.
And then again, this, this, this, this.
It can have multiple layers.
It definitely has multiple layers.
And then it converts them to whatever the vocabulary size is.
So at the final step, when it is about to conclude everything at this step, it will, you know, project down and will make sure that the final neuron that it outputs is the size of vocabulary.
## [29:30]
Why do we need that to be size of vocabulary?
Because yeah, then we'll assign each to a certain vocabulary ID and then we can, you know, predict what token it assigned to or what token is the highest values.
So that this is basically what a feed forward network is.
It's just a basic neural network with, you know, in number of input features and number of output features and where the output features are basically what?
Ah, what is this basically the output features are equal to the vocabulary size.
Why vocabulary size?
Because that is the whole information or that is what my language model knows about vocabulary or, you know, speech or tokens.
## [30:00]
So that each token it generated in the final cell would be equal to a token ID.
And then that token ID would give, would be given a probability score.
So this is how it flows through this.
After this, we have a linear layer.
At last, we have a soft max to, you know, convert the 0.7, 0.1 and all those small values to a better number like 0.7, 0.3, 0.1.
## [30:30]
So that it, it probably, it perfectly fits into a probability distribution.
And their sum is equal to one.
And from there we can pick and choose that, okay, either we want the highest probability one that, okay, we are, you know,
doing a greedy decoding and everything is picked up from there.
So, yeah, this is what we have learned about in the, in the previous lectures, right?
That we have something we start with text, convert that into token, mass multi, multi-hit attention.
Then we normalize stuff to make sure that it does not go out of bounds, neither get too small, neither get too big.
## [31:00]
And then we have the feed forward layer where we, you know, pass the output from the attention.
And then that is, you know, done in a multiple neural network, a big neural network basically takes the data from attention.
And basically, you know, generalize it well sets, fits them all into parameters and all.
And then that is passed ahead, normalized again.
That is passed ahead to soft max that which converts that into a probability distribution.
And from that probability distribution, we pick and choose what word or what thing we want as the next token, then that get appended to the text.
## [31:30]
And then again, this whole process flows.
Cool.
So if you see, basically, we are going to talk about four upgrades today.
One is in normalization.
One is in feed forward.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
## [32:00]
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
## [32:30]
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
## [33:00]
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
One is in a position embedding.
We can discuss any type of concept that is new.
Or we can start reading some papers and all of that.
But yeah.
These are the four upgrades that we are going to talk about.
## [33:30]
One is instead of.
We are changing the way of normalization.
Second is we are changing the activation function.
Third is we are you know.
Redefining position embeddings.
If you remember earlier.
We said look that okay.
If we are using sinusoidal position embeddings.
We do not have to you know.
Compute or learn position embeddings.
Because that is already learned.
And we can already.
We already know the position of sine and cosine.
There is no need to learn.
We can just you know.
Just by the formula.
Pick it up.
But Rob says that okay.
Let's make it learnable also.
That as the model trains.
## [34:00]
We will also teach it about position embeddings.
So that is basically what it is.
From.
Not trainable parameters.
We are changing that to trainable parameters.
So that position embeddings.
Can now.
Will also be trained as the model trains.
And the fourth final thing is.
Group query attention.
Which is basically an optimization to you know.
Use lesser memory.
Are we clear on this.
Yeah.
These are the things.
That we are going to talk about.
Yeah.
90% sounds good.
Okay.
So.
Let's start with RMS norm.
## [34:30]
I have put about.
Let's say the original data is 69.
What layer norm does is.
Basically you know.
Brings it down to zero.
And you can see that.
Yeah.
This is the basically the mean.
So layer norm.
What layer norm does is.
Basically it shifts the mean to zero.
And centers everything around zero.
If you look at the formula.
It basically does four things.
First of all.
It calculates the mean.
And centralize everything around zero.
Second thing is.
It's calculate variance.
Then it normalizes it down.
And then shift accordingly.
What RMS does.
it down to zero and you can see that yeah this is the basically the mean so layer norm what layer
norm does is basically it shifts the mean to zero and centers everything around zero if you look at
## [35:00]
the formula it basically does four things first of all it calculates the mean and centralize
everything around zero second thing is it's calculate variance then it normalizes it down
and then shift accordingly what rms does but basically what rms norm change is it reduced
two functions it says that there's no need to you know center around zero we can just you know
shift it down scale it down and just normalize that is the whole idea when normalizes rms norm
so it removed the mean subtraction and bias term we can see that's written here that because
## [35:30]
through a through a lot of experiments we learned that it does not really matter if we center around
zero but yeah we just have to make sure that the number doesn't get too small or number doesn't get
too big it doesn't matter if it if they are all around zero or not so that is the first thing
that people learned about so as soon as they learned it they basically remove the centering around zero
so that is how we got rid of the mean term if you see there's a mean term here and in the rms norm
## [36:00]
there's no mean so we got rid of the mean term it but it basically does that now the rms norm
function is just two things it calculates the rms and then normalizes down while in layer now we have
to calculate mean we have to calculate variance then we have to normalize and then yeah scale
accordingly so we basically lower these down to only two things that okay calculate the rms which is
root mean square you might have you know heard that thing in your 12th grade in chemistry or whatever
## [36:30]
so basically yeah first thing calculate rms and then yeah just normalize that's what rms norm is
it's not something new it's not something extra but it's just an optimization that instead of doing
four kind of calculations we are just doing two calculations now
yeah if you even look at it so we have a parameter which is epsilon you know a fixed parameter
so we have given it a parameter and then rms we calculate rms how do we calculate rms there's a
## [37:00]
formula what the formula is that x raised to power 2 we mean it out
then we take a square root of it
square root is what raised to power minus 1 by 2 so this is what rms term is so first of all we calculate
the rms and after this what do we do we take the parameter or we take the value normalize it by rms
## [37:30]
and yeah that is it
and then we apply this to the weights
this is what rms norm is earlier we had to you know calculate mean then calculate variance
then shift it accordingly or you know normalize it and then apply the apply that to weight
but now it's just calculating the rms and then applying it to and then yeah here we are normalizing
## [38:00]
and then applying it all to all the weights
do you guys have any doubt here it's really yeah just for a recap layer norm or something else layer
norm you know the whole idea for layer norm was that we'll center everything around zero
because yeah people thought that okay centering around zero make sure that the number are small
and doesn't get too big or doesn't get too small but yeah what rms norm find out that okay
what only matters is to make sure that the number doesn't get out of bounds it is not really
## [38:30]
necessary to center around zero that is the whole point so they just remove centering around zeros
and basically you know uh eased out the calculations that instead of doing three or four different
calculations of you know calculating mean calculating variance then applying it to or basically normalizing
the inputs and then applying it to weights you can just calculate the rms then we can normalize
it down and then apply it to weights so it's basically just simplified version of layer norm and we are
## [39:00]
just not centering around zero which we were in you know uh layer norm cool i hope people get it
it's not something else it's just another formula something that makes things a bit faster
cool cool let me open up chat quickly to see what's there we're gonna move slow today
lag lag lag recap recap clear clear yeah people do say clear
## [39:30]
epsilon is one e minus six why is it used to make sure that the numerator which is the rms
## [40:00]
doesn't get zero so if it gets zero then you know anything divided by zero is not computable not
possible so just to make sure that doesn't happen we add a constant epsilon
rms is not used instead of softmax softmax is a different thing normalization is different thing
normalizations happen after you know feed forward attention feed forward attention after every of
these steps we normalize things down to make sure that they are not either out of bounds not too big
## [40:30]
not too slow this is not anything related to softmax don't confuse it with that
i told you know layer norms or any kind of normalization are just used to make sure that
nothing gets out of bound nothing get too small they replied after attention to make sure numbers are
you know in bounds they replied after fnfn feed forward and all of that
yeah it's faster it's faster the calculations are faster here instead of calculating each thing one by one
## [41:00]
and then making sure that okay calculate mean and make sure that every number is centered around zero
then calculate the variance then normalize it by that and then apply it to weight we just calculate the rms
we don't care about we do not care about centering it around zero we just you know normalize the inputs
and then apply that to weights so it it's faster as well there's fewer it's faster because there's fewer
number of operations and there's yeah less parameters as well cool the next thing or the next very small thing is that
## [41:30]
that in earlier models like in 2020 2019 normalization was applied after you know let's say attention is
done we normalize feed forward is done we normalize again attention is done we normalize feed forward we
normalize what changes basically people basically experimented and find out that okay
let's move down the normalization before these so normalization attention normalization feed forward
## [42:00]
normalization attention normalization feed forward if you seen a big chain this really doesn't matter
because yeah after each step everything is getting normalized but yeah what happened that at start
as soon as the you know these competition are starting let's let me zoom it down
so when we move this down it comes normalization happens here so first normalization happens then
attention then normalization then attention the normalization then feed forward normalization
## [42:30]
attention and all of that so yeah just making just by moving this down efficiency or you know the whole
loss kind of thing the loss cuts started to get better why is that because you know at start even at the
start the numbers can be a bit off so we just make sure that okay everything is bound
and then as soon as we as we move up the ladder we don't have to worry and that after every step we
are doing the same thing so it's just that at the initial step we start into the normalization and
after that that that that that that so yeah originally we used to normalize after the layers but now we
## [43:00]
normalize before the layers this is essential for very big you know imagine you have 30 different layers
if you are not at the first step you are not normalizing the numbers can be big and can be very
small and then get that gets into attention that can kind of mess things up so just to make sure that
from the first step everything is in bounds we do that we basically normalize first and then do
the layer then normalize then layer then normalize then layer then normalize and layer
## [43:30]
nothing big nothing too substantial just moving a block down just moving the normalization block down
cool are we clear on that let me open chat quickly slow class guys i know but yeah we have to clear
everything out make sure that people you know retain
both are same kind of yeah you can see that
## [44:00]
it's just a very big or very minute kind of difference it will see in code what that happens
and how the value seems but for now yeah we are just at the initial step we are normalizing and then
yeah after every layer we are normalizing pick is also same not really if you see here
the normalization is after but you can see the arrows that pre that if we have to apply them you know
first then we have to move these down a bit so this will get here this will get here that is what
## [44:30]
the pictures are the general picture is the same but you know these arrows change that okay
okay so that is what we have to change in normalization that from layer now we move down to rms norm
## [45:00]
a quick question for you guys yeah just for a recap let me ask you guys instead of me why rms norm
instead of layer norm opening up check
## [45:30]
less calculations faster eliminate centering yeah people find found out that yeah centering is not
very important it's not doing anything so yeah makes calculation fast yeah yeah yeah simpler correct
cool if we yeah so four upgrades first was normalization which we have talked about
that from layer normalization we move down to rms norm why because in layer norm we had four or
## [46:00]
three or four calculations of calculating mean then centering around zero then calculating variance
then normalizing and then you know applying that to weights in rms norm we have we calculate the
root mean square value then normalize the inputs according to that and then apply that to weights
so we removed number of tran number of total calculations from layer norm to rms norm which will
definitely make our whole thing faster because normalization is applied after every every layer and you
## [46:30]
know at every layer the number of calculations will get lower the whole idea was that the layer norm was
centering things around zero to make sure that you know nothing gets too big nothing gets too small
everything stays in you know in the correct bounds rms norm said that okay we do not care about centering
around zero but what we care about is you know making sure that the number doesn't get out of bounds
so just to make that sure and just to make that clear we can we'll do we'll calculate the rms and
we'll normalize it normalized by that but we will not worry about centering around zero because that
## [47:00]
doesn't really matter that is kind of a recap for this the next thing is that in earlier models we were
used to apply normalization after after layers so when after getting position embeddings that will go into
attention attention then gets normalized then get into attention then gets normalized then get into
feed forward then get normalized now what happens is after getting into position embeddings it gets
normalized make sure that everything is good to start with then gets into attention then gets
## [47:30]
normalized then gets into attention then yeah the latter follows out so that is kind of an what a recap cool
the second thing we learned in when we were talking about you know building a neural network
we learned that okay why we need activation functions and we discussed that okay
relu is an activation functions which if your number is positive it stays the same
if your value is negative it gets zeroed out so if you remember the relu curve or let me relu curve
## [48:00]
yeah so if the number is positive it will stay the same but if it's negative it will get zero this is
the relu function cool do you guys remember it yes or no do you guys remember all the idea behind you
know activation functions why do we need activation function what was relu and all of that that we did in
earlier classes
## [48:30]
yeah for people who do not have that clear i can see 80 percent says yes
so for those who do not that have that part clear just you know go through that where do we need
activation functions that is the same thing that matters you know here in the ffm layer so yeah
go through that you'll easily understand what ffn are or what activation functions are what was relu
and yeah the relu is basically our activation functions for that if the value if your value is
## [49:00]
positive it will just assign that if it's negative it will zero it out
let's go back cool the second improvement or upgrade that happened was that okay instead of relu
people you know did some math and came out to a new they first came out to silu which was silu it was
just squishing things up but then they came came around swiglu which introduced a gate so it introduced a
gating pattern and we'll see how that affected so i picked up you know to start with we can see that
## [49:30]
around the around this origin you know around this origin it suddenly gets zero so there's a very sharp
corner and it's not very gradual people you know if you think about it it's not very gradual
things like you know stuff stuff like that imagine there's you know something input like make the light
dimmer for that the output or for that the input can be around you know 0.3 0.4 or minus 0.3 minus 0.4
## [50:00]
which should not get zeroed out if you think about it because yeah it's talking about something dimmer
but not exactly zero right it it is not talking about you know turning the light off but just dimming
its brightness so that is what you know silu silu is another function silu function
yeah so this is what silu function it's exactly relu but around this you know the origin it doesn't
## [50:30]
exactly get zero but gradually goes to zero you can see that it comes down here and gets gradually to
zero that is what silu is you know this is a better picture that okay for positive value it is the same
same like relu but around zero it will not exactly get you know around origin it will not exactly get zero
but gradually you know came come to zero that is the whole idea behind silu function if we now see the
## [51:00]
swigulu function graph
so yeah this is relu we already talked about silu then this is squish uh where sigma oh where's
uh okay yes i mean there's no directly a graph for it i'd get it but yeah so we'll see what
## [51:30]
swigulu is swigulu is basically silu it's the same thing like silu but with a gating function
so it has two things it has a gate and then it is a you know simple thing that activation function
is so it first passes through this make sure that which parameters or which tokens do have to you
know give more attention to or you know yeah same like activation function which things do have to
care more about that is what the gate part of it does so swigulu has two parts it has one gate part
another is this passing stuff down gate part figures out that okay these parameters or these things are
## [52:00]
important for me and then the second part which passes all the information gets added or gets you
know both these parts gets concatenated gets together and they together decides that okay this spot was
important so from this input i'll remove this part and keep this part and all of that let's go back to the slides and see
this is a smarter version of feed forward network that uses a learned getting to control the information
flow correct it is a smarter version and it introduces a gating function we'll see how that happens
## [52:30]
so it has two path one path creates a gate using skill function we already saw the silu function
it basically gradually decreases around zero and does not exactly you know there's no sharp corner but a
gradual corner cool so two paths see swigulu has two paths one is the gating path which is silu the other
is basically whatever the signal is passing directly there's no activation function no relu salu so one
## [53:00]
path is passing the information through silu function the other path is passing here exactly if i draw it on
so we'll see if i draw it on xcalid row uh here so you glue two paths
one is passing through
gate
## [53:30]
silu
second is passing
a row information
so it has two path this what it does it basically takes your input values take your parameter
whatever that is and pass that to the silu function if it's positive it will stay that around if it's
very negative it will zero it out and if it's around the origin it will gradually decrease based on the
graph this is the second is passing the row information that whatever the input is pass it directly
## [54:00]
there's no any checks happening here but from this and this we'll finally okay this will tell us that okay
from this information from this whatever the input information is these these these things are
important and whatever zero doubt is not important cool that is what the whole idea is and then we'll
you know add the row information with that so we'll know that okay this information is very important
and the information that got zeroed out or the parameters that got zeroed out through the
silu functions are not very important so that is how this works it basically breaks into two path
## [54:30]
one is passing through our gating function which you know does silu instead of relu what is silu
silu is just a gradual decrease in the graph and not a sharp corner the second part the second path is
passing the row information one decides what is important what is not one decides oh one gets all
the information when they combine together they'll know that okay these things are not important so
they'll they'll remove that from the raw information these things are important they'll keep it around
## [55:00]
the raw information and the things around origin they will update it accordingly let's see if that is
in the slide so yeah silu function a smooth non-monotonic graph instead of a lo hard cut off correct
so that is what it is i think yeah there was another side of the code but yeah doesn't matter
for silu function the idea is just you know x into sigmoid that's the formula if let me write it here
## [55:30]
that silu
equals to x into sigmoid
sigmoid of x that's the formula
for silu but yeah one path take the silu direction one path is you know passing the information as it
is they both get together the silu one tells that okay these things are very important these things
are not important as a zero doubt these things around the origin are you know somewhat important
somewhat not so based on the information that i've gathered from the gating thing multiply that with
## [56:00]
the raw information together we will get something that okay these information is very important this
information is not very important and this will be a land gating so gating will change as you know we train
through the the whole network trains the gating will also train then it will start to you know pick
out the very important thing and it will start to you know minimize or you know remove the very noise and
all those things cool let me open quick chat people are yeah let's see what we have some questions
## [56:30]
quantization is a different concepts if you know about activation function you will know what we are
talking about that instead of using what is gating gating basically is what is gate i mean you might
you all have heard that about in our classes previous classes a gate like and gate nor gate these are
## [57:00]
also gate site that either it allows either it does not right so that is what the idea behind gating is
that gating is like in your home you have a gate you have something you know uh what is it you have an
algorithm to see okay i i can allow this person to enter through my gate or i can allow this information
to enter through my gate and for some people you does not allow them to enter your gate and enter your
home right that's what gating is nothing else it's same for this so one path is like gating here it will
## [57:30]
yeah basically check and tell you that okay this is very this is the information that i care about
the most this is information i don't what are the conditions for getting it will learn over time
we do not explicitly tell it that's the idea behind you know machine learning
row signal row signal is the information like whatever come to this you know let's say
row information is whatever the input to this is uh some imagine attention
## [58:00]
output attention outputs right after the attention outputs are calculated we normalize that right or not
no no no normalize so in the ffn i have to draw it again guys sorry so we know what an ffn is right
if we zoom on this for the people who have done it sorry you might get annoying that okay this is
## [58:30]
we are doing it again it basically have two parts right one is your simple
what is it neuron at the calculation the second part is activation function
this is inside a neuron this is what it looks like so we are changing this activation function
and instead of using relu
## [59:00]
we are now using ciglu
this is this is the whole change that okay in a neural network we know that one part is of the
calculation that multiply by the weights and add the bias second part is passing that to the activation
function function and then yeah that's how a neuron works
and yeah there's different activation functions we can use one was relu we will we checked what relu
## [59:30]
was if not let's go back and see what relu was relu is this function that anything that is negative
make it zero anything that is positive keep it as it is then yeah people came around this function that
yeah directly zeroing out everything around the origin is not making sense that right that like if i have to
yeah i told you the light and dimming example same so it gradually gets to zero that okay things that
are very very negative they should definitely be zero but things that are around origin they should
gradually you know go towards zero that is the idea behind silu so glue is basically two things
## [60:00]
one path goes towards the silu function so silu function decides that okay these these things are
important these parameters are important these are not important these comes around the origin so are
somewhat important somewhat not the another path which passes the raw information so whatever the
information it has on the neural network it passes as it is after what happens that they come together
and when they both get together they'll you know talk to them between that okay silu function that say
that okay i have gone through the parameters and the information the these are the very important
## [60:30]
thing these are the things that i think are not important and zeroed them out please take this to your
raw information and do the same so for the same information on the same parameters it will be as
it is for the things that it has zeroed out it will also you know remove that information so that is not
necessary and that is what this new strictly function is i hope you do get it now yeah yeah i've showed you the
graph as well now cool so we have gone through two upgrades and we have yeah at the same time we are
## [61:00]
recapping the things that we have done earlier oh so yeah we have changed the normalization we have
changed the activation function in our uh feed forward layer so a quick a quick checkup let me open chat just a second
yeah one decides what function to select the second you can understand it like that one gate select one
## [61:30]
gate decide what functions or what things to select the second gate is basically bringing all the things
and all the functions and when they both together that okay i checked on that we required these these these
things you are actually bringing that content so let's remove these things out and keep these things as
as i have you know gone through it yeah leaky yeah yeah there's another name to it quite boring it should
be practical i mean yeah upgrades if you don't care about just you know drop off you can see a recorded
## [62:00]
video and see the code for it in the next class when we train a model but we have to talk about that how
these things changed what are the changes exactly i mean yeah depends on you completely
so yeah my quick checkup that okay what did we upgrade update in normalization and what did we
update in the feed forward layer yeah info which are not important has very negative value and very
## [62:30]
negative value if you see in cellu very negative value are zeroed out
the graph for this no graph for swigloo swigloo i've told you right let's go back
oh yeah here swigloo is basically two things there's not an independent function named
swigloo swigloo is two things so basically two things one is silu another is passing the raw information
## [63:00]
and then getting them bringing them back together this whole thing is known as swigloo the function
used inside it is silu and we have seen what the diagram for silu looks looks like it basically
is something like this that is what silu is and that is what's used inside swigloo
hope you hope you do get it now so yeah with poll
## [63:30]
we get what we updated in normalization we get what we did in feed forward that's great
cool 90 percent sounds good okay anything in chat
linear layer is the same name of feed forward layer so linear layers are called feed forward layers and
twice or so
any other question
## [64:00]
yeah because graph of silu is graph of swigloo because swigloo is basically the same thing one path
goes through the silu function another path you know just carries the raw information and then later they
both come together so there's no another function there so it's just swigloo is basically two things
and in there silu function is used
cool no other question as such we'll go ahead cool the next thing we have to talk about is
## [64:30]
positional embeddings we'll first discuss you know what positional embeddings are we have already discussed
that but yeah what are the problems with it we'll see and then what trope is how does that change and
yeah bring something else cool so we'll see three things i've written here fix the training how to
generalize at longer sequence absolute encoding i'm talking no relative distance cool let's talk on each of
this that okay for a harder training i mean your first point is very clear that for longer sequence
you have to at first decide that okay these are the things that we have to train for longer sequence
## [65:00]
so nothing the first thing is the first is like just basic thing let's just get rid of it so
not get confused let's look at the second thing absolute encoding what this sinusoidal
position embedding done is that basically it will for every position it will give us some embeddings and
that will be added into our embeddings it will be basically like imagine token at token number 47 it
will say that i am token 47 and that is the whole information there is the third thing is there's no
## [65:30]
related distance between thing so for this i have to give you an example let's go back to accelerator
cat sat on the mat and the other thing is
me and my family
have a cat cat sat on that so these are basically two sentences
## [66:00]
if i i don't know
for these two sentences our sinusoidal embeddings would say that okay here the cat is at position one
here the cat is at one two three four five six seven seven and eight position right
so it will learn something different about the cat at position one and cat at position seven
## [66:30]
and then there's also sat and on the mat and all these things are same so as a human or as you know us
do we get different information when we read when we are reading these same things yes or no
we'll start from asking you guys that when we are reading cats and on the mat here and cat sat on the mat here
## [67:00]
yeah so when we are reading the cat sat on the mat here and in the second sentence we are reading the cat
sat on the mat at the last things when we are reading these two things are we getting some different
information or are we getting the same information relaunch yes if same noise different
oh why is there a 60 40 here let me oh the poll says 60 40 but the answer is we are if you think
about it we are getting the same information that the cat sat on the mat and the cat sat on the mat
## [67:30]
the difference is that instead of just coming at the initial sentence or at the beginning it is now
coming at you know some middle or the last but if you see the cat sat on the mat these things these
tokens are very close to each other and even there even in the second sentence they are very close to
each other so nothing really changed it's just that instead of coming here it is now coming a bit
late but the actual information that it's passing is not you know different but what are the position
## [68:00]
embedding we do that okay cat sat on the mat this is position one two three four five at position one
two three four five cats and on the mat means something different and at position seven eight nine ten
means means different is that the case if i ask you this question are these
## [68:30]
is this correct or not that at the position one two three four five thus stuff means different
and at the position seven eight nine ten eleven the stuff mean different is that the thing yes or no
## [69:00]
no no no correct correct correct so yeah it does not mean the same thing right it basically it means the
same thing the cat sat on the mat here and the cat sat on the mat here they basically mean the same
thing at the same time right because the cat sat on the mat are coming together cat sat on the mat are
coming together this is the problem behind positional embedding the sinusoidal that that is absolute
encoding right at token one is this at token two is this at token three is this right this this this this
## [69:30]
and then at seven eight nine ten eleven it's this we do not want this if you think about it that
essentially this would mean the same but to our current positional embedding it would mean something
like that that okay one two three five position the cats under the mat here it means different and when
it comes later in the sentence it means something different which is not the case so we know the we get
the problem that there's no relative you know kind of distance problem that is solved that if the all
the tokens are related to relatively same uh all the tokens like cats on the mat are relatively same
## [70:00]
like the distance between them is relatively same and here again the really distance related different
distance between them is same so they mean the same thing so we want to somehow pass that information
or we want to somehow you know make sure that our models get this information are we clear on this
do we get the problem
## [70:30]
yeah 80 percent of the people 85 percent of the people do get the problem
let me open chat quickly to see what other people are wondering about
okay yeah i'll see the i'll share the solution but yeah
okay yeah for a recap yeah all the doubt really clear in the recap so in the current thing we are you know
## [71:00]
positional and uh sinusoidal encodings we assign that okay add position one this is some embedding
and then add that to the token embedding add position to this at position three at position four at
position this but if if you if you just look these things together here if you look if you just
consider this as a whole and then consider this as one thing
## [71:30]
oh sorry yeah when you just see this this part the cat set on the mat and the cat set on the mat they
are basically meaning the same thing because the cat followed by set followed by own followed by the
followed by mat and here it's again cat followed by set followed by own followed by the followed by mat
right this essentially mean the same thing so we should reuse things right instead of computing them again
## [72:00]
and there there should be some way that okay if things are you know moved in a sentence to some
you know in the middle or after instead of coming at first that should we do not have to you know
start from complete scratch and you know for every token do something else we can see that okay if
this is meaning something here and that is coming again here it relatively means the same thing it
relatively means the same thing it just moves to some different position that is what the problem is so
## [72:30]
what our current model will do or what our current position embedding will tell that okay we add
position one two three four five we have completely different stuff and then okay again at position
seven at nine ten eleven we have different stuff we do not want that that's the problem and
we'll see how to solve so absolute encoding is basically that okay i'm put token one i'm looking
to i'm looking three and that is what the whole information of and that is you know what sinusoidal
embeddings are telling us and the third is basically the second is there's no related distance doesn't
naturally capture how far apart the tokens are in the sentence that is the related distance problem that
## [73:00]
we talked about cool the solution for that is rope what is rope rotary positionally
embeddings or encodings mean the same thing encodings or embeddings this is the solution we will see
okay to give you an analogy of this imagine you have a cloak and this is 12 and this is two right you have this oh sorry
## [73:30]
this is your center so this is your uh one hand and this is your second hand
and then you have nine here and seven sorry seven here just drinks wait for a bit guys
## [74:00]
yeah we'll see so this isn't just an intuition or just an analogy so how you can you know intuitively
build information or context around rotary personal embedding so yeah here you can see that our two
hands are on 12 one is on 12 one is on two it basically have they have a difference of around
## [74:30]
two hours between them basically around not around they have a difference of two hours between them
and if you talk if you think in angles this is like a 60 degree difference
60 degree right oh yeah 60 degree and if we think if we look here now if the one hand is on seven and
another hand is on nine now again the difference is 60
## [75:00]
which is basically telling that they are equally apart from each other just that their absolute
position has changed that instead of 12 it is now at nine and instead of two it's at seven
but then the distance between them is same this is how now let's see how we'll use that in sentence
my name is rishabh so this is like my and name my and rishabh if you think about my as you know this
my is 12
## [75:30]
and two as rishabh
okay let me just highlight this
that okay for now let's think two l is my and two is rishabh and then again let's say there's some
sentence like
and then again my name is rishabh
## [76:00]
cool now again let me just draw this down first
and now let's assume that okay wait
that now this nine means 12 uh nine means my
and seven means ratio
## [76:30]
what the idea behind rotary position embedding is that okay my name is rishabh earlier they came
at this position my was at 12 and risha was at two the difference between those words was basically
there were two words between them you can see similar to like there are two hours the difference
in a clock there's like difference of two hours between 12 and two similar in this sentence my name
is rishabh between my and rishabh there's a difference of two words so my and rishabh are two words apart
## [77:00]
that's their relative distance right if you've seen the second sentence that okay we have something
something something something now my comes at the ninth position and rishabh comes at the seventh
position but again there's two hours of gap between them and in the sentence if you see there's only two
words of difference between them so even if the sentence or even if the same words are coming you know
later in the sentence they have the same relative distance that's what we are going to capture with
rope that's the whole idea behind rotary position embeddings that okay we are going to capture
relative difference relative distance between the words and how they are you know so if we do this we
## [77:30]
will learn that okay how words behave when they are you know far apart from each other and how words
behave when they are closer to each other and you know what information can be reused and whatnot
do you get the idea why this analogy let me do a quick poll
great 80 yeah now it's 80 again yeah let me open up chat quickly
## [78:00]
this is to make stuff easy for you know positional embeddings that okay it will all it will now again
capture related if it will also capture related distances and we'll see how that is used and how
that is dead got it sir got it sir got it's a nice explanation cat loves that cat kills that are the
## [78:30]
same for rope yeah the difference between cat and rat the distance between them would be the same yeah
so rope will tell that okay relatively the cat and rat comes at the same position the middle word will
buy attention they'll figure it out got it got it thanks thanks thanks so rope is basically yeah
it's a way of telling how far different words are how far is basically it will tell you about the
related distances between two words or between two tokens and how do they correlate that even at the longer
## [79:00]
distances let's one word is here one word is at the last they can still correlate and you know share a
lot of information if more information than this even if the words are close together they might not
be that important to each other but the words that are far apart from each other they might be very
important to each other so that is what it's capturing encodings and embeddings yeah yeah
yeah the for cat kills rat and rat kills cat the absolute oh sorry the related distance is the same
## [79:30]
cool great analogy i guess yeah now let's go back so let's see how this is applied and how that is
used or how will we do it in text instead of adding positional embeddings so first of all now we'll not
calculate positional embeddings so we'll have token embeddings and that will directly go into transformer
we'll change query and values oh sorry we'll change query and keys and we'll rotate them let's see how
## [80:00]
that happens so yeah instead of adding positional embeddings position to embeddings we'll rotate the
query and key vectors based on their position in the sequence cool the same thing based on their
position in the sequence we'll rotate the query and keys we'll talk why query and keys are not values but
yeah for now just for now just understand that okay we have we'll we you know did the analogy we
understood what rope is and what the general idea behind that is right now the other thing is that
## [80:30]
how do we do this for our tokens and how if we are not adding it directly to the token embeddings how
are we passing this token information or the positional information let's see how that happens so first of all
we are not adding it to embeddings so yeah let's write it down as well let me write it here not adding it to embeddings
second is we are gonna rotate query comma key vectors
## [81:00]
based on their position in
so we're gonna rotate the query and key vectors based on their position and we are not gonna
directly add it to the embeddings cool that is the second thing so let's see how that happens imagine
these are your query and keys these are your queries keys right we'll take uh so yeah we'll
## [81:30]
create groups of two two two two two so x1 x2 x1 x2 x1 x2 x1 x2 we'll have two two tokens here
right one query one key one query one key or query query very very very but yeah
we'll have pairs why do we need pairs we'll see yeah we basically need pairs right you cannot
take one thing and if you just if you are just taking a single thing how will you calculate what
it's related to about so you have so we'll take two things so that we have two vectors and then
how these vectors rotate right if these vectors are like this they have 90 degree difference between
## [82:00]
them 60 30 and like that so that's why we are taking a pair of them so we'll take one query one key
or yeah query slash key whatever and then based on their position so like this comes at the first
position so their position is one so based on their position we'll move them we'll rotate them
we'll divide we will basically move them by m theta where theta is your frequency that they're
going to compute by sine and cosine for our change whatever that is and then we're going to move
that by m theta m the position so for first one we're going to move it by theta for second position
we're going to move it by two theta for third position we're going to move it by three theta right
position one
## [82:30]
doesn't get rotated
doesn't get rotated
position two gets rotated
right two theta
oh sorry position one gets rotated by theta
same same position and gets rotated by n theta so yeah
## [83:00]
same as these slides that okay for position one we'll move we'll take a query we'll take a pair
based on their position we'll move them up so you can see that this graph that x1 is here x2 is here
let me take this screenshot and bring this to a skeletal
cool so you guys can see a bit better that okay this is the x1 that this is the current value for the pair
we have x1 and we have x2 here after we move it move it by m theta x1 gets here and x2 gets here
so that's it so yeah this is how things behave at the position first then from position two it will
## [83:30]
get ahead it will get ahead it will get ahead it will get ahead that is what's happened that's what
happened so now the question is if i ask you why are we just my question is why only rotating
q and k if you can answer this then that would be very great why we are only rotating q and k let me open up chat
because values are the same i mean why how can you rotate a vector great so
## [84:00]
one person has answered correctly similarity scores yeah that is the correct answer all
other are wrong value doesn't matter is not the correct answer the one who has mentioned similarity
score is correct but yeah someone asked that how do we rotate a vector there's a rotation matrix
you might have heard or learned about in your previous classes but there's a matrix which is
you know rotation matrix which is like this cos theta minus sine theta sine theta cos theta if we
multiply any vector to this it will you know get rotated by the theta angle that is our 2d rotation matrix
and that is what's used in the row so yeah for the one who didn't know this we have a 2d so we have a
## [84:30]
rotation matrix and if we multiply it by anything oh it's not getting pasted but okay you get the idea
now the answer to this question is remember what is the formula of attention query dot k transpose
right divided by square root of dk that gets into then that is multiplied to dot v and this whole thing
is passed into softmax right so if you see q dot k which is basically q dot k this is basically how we
## [85:00]
calculate the similarity score right while i'm getting the query and taking a dot product between the
query and key similarity score we are what we are basically doing is that for this setting query
this is the most you know similar key that comes out that's why we are just talking query and keys
that okay and if you know the date dot product a b cos theta
so when if you have to you know write down a dot b this is how you do it
## [85:30]
a dot b is calculated by a into b into cos theta so yeah that is why
so query and keys are the things that you know for this certain query give me the most similar keys
and that's why we have to just rotate these things the value is the final thing the value is what
value is the final thing if you remember that when we learned about query query is like the question
key is like the what is the value for it and the value is like okay what's the actual thing that i'm
what is the actual information that i have so the actual information that i have i don't have to
change it via position right that will be the same at the position one or at the position 10 or at
the position 20 whatever the actual information for that token or for that yeah vector or for that
whatever that is actual information for that would be the same and that is value so that's why we do not change the value q dot k we change that and when we rotate vectors
## [86:00]
vectors we are basically moving them by a different angle right and that even if we move these the
angle between them stays the same as we have you know done this and a clock analogy that 12 and 2 the
angle between them is 60 even if we move them to 7 and 9 the angle between them is 60 so and i've told you
the formula that a b equals to a b cos theta so this theta would be the same even if we move them right
theta would be the same that okay between 12 and 2 the theta is 60 between 7 and 9 the theta is 60
so their value would not get changed and q dot k will be the same it will just know that yeah that is
## [86:30]
how we are doing that is why we are just moving query and keys do we get it yes or no
okay let me open chat quickly so that's why because it is calculating similarity score and similarity
score is a dot product and dot product is a b cos theta its value will not get changed
where we are not rotating value because value is what the actual information is
yeah right what the actual information what is the goal truth or whatever the actual information is
we do not need to change that because that will status that will be the same at position zero
position one position two that cannot get changed by position right opening up for everyone
## [87:00]
yeah dot k is cosine similarity any dot pair so how we give angle for each pair when we take your
pairs when my rope if we look here when we take pairs they definitely have so pairs are like x1 is
instead of these r or cloak ends this is let's say x1 this is x2 so they initially have an angle
between them and when we rotate them by the position by m theta m is the position they move to a different
position but the angle between them stay the same the dot so the similarity score works out
## [87:30]
yeah that's why the angle thing there's no yeah for the other question i've already answered that so
sorry cool cool cool we'll get ahead see so yeah that is the idea behind so yeah the angle between
three and five is the same as between seven and nine the gap is what matters that's what we have
already learned about from the cloak example a dope mechanics is that for each pair of two i and we
apply a 2d rotation by the 2d matrix that we have seen dimensional paired and rotate rotated based on
## [88:00]
the token position right another thing is that low dimensions rotate very fast so something that is
very close to each other they can rotate very fast while something that is very far apart from each
other they'll rotate slowly we will understand this when we generate the heat map for this if i can let me show you
so yeah we screenshot this thing we'll go through this notebook in the class when we are training you
know our model but for now let's just look at it
so hope you're able to see this so you look at it the columns are basically the position and these are
## [88:30]
basically the dimensions so if you look at it at very small dimensions we have red blue red blue red blue
red blue very fast right that is what we mean by fast rotations so words that are very closer to each
other we can rotate very fast while words that are very far apart from each other right they'll move
very slowly that's what the whole idea behind this is that words that are very very far apart do not
have that much to you know do not that if they do not have that much information or carrying that
much information while being very far we really do not have to move them but if they are carrying
we'll move them very slowly and that will that is what we'll know after the rotation but the words that are very
closer we'll rotate very fast we'll yeah why is that because you know at closer at lower dimensions
## [89:00]
these things get uh what is it these things change fast while at higher dimensions these change
very slowly that is what i have written so lower dimensional rotate fast which are nearby relationships
while high dimension high dimensional rotate slowly which are very distant relationships cool
that is what is rope is let me open up chat quickly to see if there are any new questions but yeah
something if confusing let me know i mean both banks mean the different value here though that answer
## [89:30]
will understand yeah that answer will understand it you're right difference is the same but the
content within it can be different yeah it's basically about seeing the difference between them it will
basically it is basically bringing some more information that earlier if you look i mean yeah if after
this every question should be clear let me write this sinusoidal
and then we have so for sinusoidal let me write it down it was absolute
## [90:00]
no relative
while you can from all the things that we have done you can say that this it has relative information
sinusoidal can only say a token which is you know encoded by sinusoidal can say that i am
token 47 or i am token one or i am token to give now what will rope say rope can say i am token seven
## [90:30]
or what else information now it has relative information so it also can say that i usually follow
token token five or it can say that i am token five or it can say that i am token 12 i am mostly used or
never used after token yeah i am token 12 i am mostly used on i mostly i am mostly used
after token 12 oh sorry 10. so it now has access to this information right let me write it x
## [91:00]
i am token seven i am open 47 so yeah let me draw a line
so sinusoidal was just absolute no relative so it can only say that i am talking one i am talking
two i'm talking three i do not care about the next next next next next i'm just telling you my
information drop is like okay i am talking seven i usually follow this i don't follow this i don't
follow this i am talking one i am talking to this is this is this so it gives us more information to work
## [91:30]
with more the information the more the attention can work better i hope people do get it now clear
clear clear clear clear thanks for that great great great so yeah we have how do we rotate a vector we
have a rotation matrix if we multiply that by rotation matrix we get it opening a chat to see if all the
other questions are the same if they're the same you can just you know recap or read through this
part of the video and see this clear i got it thanks rope has both the information it will have the
absolute information though how you skip us right it already has the absolute information that okay this is
token 1 this is token 2 this is token 3 right it also in addition to that it has the relative information
## [92:00]
cat kills rat and rat kills cat will have the same relative meaning yeah the relative meaning will be
same but you know we are not just using this relative information with with absolute information
and relative information now this will go into attention that okay along with the token embeddings
this is what additional information i have over the information now the attention has to fit
now the attention will figure out it basically knows that okay cat and rat are followed by the same
thing let me see what's between them and what's first what's second it will on the cat kills rat and
the rat kills cat it will say that okay in the first one cat is first and the second one rat is first
the absolute distance between them is the same but it also knows that okay in here cat came first in
## [92:30]
here rat came first okay so in first cat killed the rat and in the second rat killed the cat it will
know that by the attention cool that is clear now we see so going back we have done three things rope
was i think the hardest thing or the most complex thing that we have to do or have done today it will
be fun to you know it is now fun to you can now look at the rope paper and try to see what's there
or basically you know have a chat with chat gpt or clode and see what you can answer to it or not
that is what it is cool the second thing is oh yeah so we have done normalization we have done feed
forward we have done position embeddings that okay now from sinusoidal we have moved to rope we have
seen the absolute we have converted from absolute position to absolute first rated positions now let's
## [93:00]
go to the next thing
gqa yeah gqa let's go back to i'll share this actually don't worry about that all the people
i'll share it as soon as we're done so next thing is group query attention gqa it stands for group query
attention as the name suggests we are grouping things up why because we have you know limited
memory to work with and we want to make the most out of it so that's the whole idea behind this okay
let's see the idea is that instead of having every head having its own keys and values we can share the
## [93:30]
keys and values across different heads right what is multi-head let's also you know copy this and bring
this here what is multi-head for every query or for every value we have keys and queries right for every key
we have queries you can see that okay for multi-head one two three four five six seven one two three
four five six seven eight there are eight values so there are eight keys and eight queries
now the second thing that came out okay so two ideas came out that okay i what we can do is
## [94:00]
that okay for we can have eight queries and let them all share the same keys and values
because we are if you think about it we in kv cache we learned that okay we can store kv
because every time we are generating a new query or new q vector because we need that it
needs to ask a new question it needs to you know reason about it but it can reuse the old key values of the previous tokens
so that is what it is right instead of storing everything or you know bringing it for everyone
for every query query for every query we are having a key and value in multi-query the idea is that for
every query imagine for eight queries we just summed them up to a single keys and values this didn't
work out because you know this is contracting or compressing the information too much these are the
## [94:30]
three experiments that were done that okay one is that okay we have one one one for each one one for
each the second was that okay for eight queries or for however much queries we have just a single key and
value that also didn't work out so that was not enough information for attention to work with what
worked out was group query attention that for eight queries we first of all first of all we'll you know
break them into pairs that okay let me do make this as well that okay this and then this and then this
and then this we have let's say four queries what we'll do is we first of all pair them up so we'll
pair them up in red and then again red so we created two pairs now these pairs are grouped together so they
## [95:00]
can use a single k in values so now yeah so yeah this is the idea that okay we are not going to do the
very extreme that okay for every query for n number of queries we are not doing like you know just use
the same keys and values but you know let's give it some space we do not want to do so the thing is
that neither we want to you know make everything independent that okay for every key we have key and
value key and value key and value but neither we want to make that okay for you know 10 queries we
## [95:30]
just have a single key and values what work was that let's sit in the middle of it we'll make pairs and
every key and value will attend to queries right analogy for this what can be a good analogy for
this just a second uh so imagine these are eight different news eight different news reporters right
imagine queries as news reporters so this one has eight news reporters each of them has eight news
reporters keys and values are like the camera person and the production so what multi-head means that okay
for every news reporter we have one camera and one production one camera one production one camera one
## [96:00]
production okay cool what is it what is the multi-query saying that okay for all the news reporters that we
have we just have a single camera and a single production unit right we can clearly understand
that okay why the last why multi-query is not working that okay each reporter has to cover
different things right they have to cover different stories different stuff if we are just giving them
one camera and one production thing they cannot definitely work with it but what about you know
separating or you know dividing groups that okay if we zoom in here that okay we have one two three four
news reporters here two of them are working in the same area or you know two of them are reporting about the same
incident and these two are reporting about the another same incident but they are individually reporting
something different okay imagine there's you know a tsunami one might be reporting that okay but one
## [96:30]
news reporter will be telling about okay what are the financial losses that happened another another
might be telling okay what are the physical losses that occurred so they are definitely covering
different things together different things from each other but if you think if you see them together
they are all together they are both addressing the same thing about the tsunami disaster so they can
definitely share the same camera and the production unit that is the that is a good analogy for this thing
so instead of you know allowing every news reporter to have their camera and production unit
camera and production unit we can you know group them up that okay person working in a similar area can use the same stuff so we can
also utilize the memory as well let's go back to the yeah cool okay so why was this necessary
## [97:00]
because we have to store kb so if we are doing like for here the first one if you have to store for
this for eight queries we have to store you know eight keys and eight values but for here we have to
just store four keys and four values this directly reduce the kb uh limitation by two times because
instead of using eight keys eight values we are now using four keys and four values and this is again my
experiment what request people try to know group three group four group five but we eventually ended down to
grouping things as they worked with as an example two are given so grouping two things they worked out
the same we cannot you know group all the things together it will degrade the performance very much
## [97:30]
but at this scale if you are just grouping two things together it is not degrading the performance
very much while also improving the you know optimizing optimizing the memory bandwidth or the memory
bottleneck i'll buy almost two times cool let me open up chat to see any questions here
i hope the analogy works was clear yeah just before i open chat let me do a quick poll
was the analogy clear about the news reporter having different camera units and production units
and how you can make sense out of that that okay instead of using eight cameras and eight
production unit they're now just using four cameras and four production unit and that and they're still
## [98:00]
you know reporting different stuff and looking at different perspectives while not being you know
out of resources cool let me open up chat quickly
these are the two things that you can you know go and read out clearly i'll share the link for the
## [98:30]
best blogs i can found around these after the class what is the other question what did sir summarize yeah
can you explain it again yeah okay i'll just clear very clear what the point of key and value are still
usable i mean instead of you know the kvcash the whole idea of kvcash was to store the previous kv
values so that the next token can directly use them instead of pre-computing them that's why the
first token is slow and then the successive tokens are very faster than the first token that is that
is the area behind kvcash we did in the previous classes now but there's also memory bandwidth right
## [99:00]
memory bottleneck i would say that okay as the number of kv grows as the number of sequence length grows
the number of kv grows and there's a memory limit that we can store to solve that we bring up group query
attention that okay instead of having eight keys and eight values let's have four keys and four values
and do experiment with that and see if there's a if there's a major performance degradation which
there was not and hence we use group query attention and it is still used most of the times
great great very clear no we do not add them they are just you know k keys and values similar
as the keys and values in multi-head attention we just store them what we do is that this key this value
## [99:30]
this key query one
u1 q2 what basically is happening is q1 and q2 are sharing the same keys and values that's what's
happening and yeah we have reduced the number by two times so our kv cache is now less by two times
and hence is taking less memory and hence whole things are a lot faster and a lot memory efficient cool
cool cool cool cool other questions i've already answered great great great got it got it got it
yeah no some yeah so these things either you can search on your own or as soon as this class ends
## [100:00]
i'll you know try to look for a group great attention blog and arrow blow and i'll share it to you guys
from some great people great person so you guys can read it out else you have charged with your
cloud that is that already has that you know information in it so you can talk to it about it
cool so just as a recap multi-head attention for every query we have key and value key and value for
query one we have k1 v1 for query two let me just write this down multi-head q1 k1 v1 q2 k2 for multi-query
## [100:30]
we have q1 kv q2 kv
q3 kv q3 kv q4 kv for group query we have q1 k1 v1 q2 k2 k1 v1 then we have q3 k2 v2 then q4 k2 v2
## [101:00]
you can see for multi-head q1 has k1 v1 q2 has k2 v2 right q3 has k3 v3 similarly
q4 has k4 v4 what's the multi-query you can see that q1 q2 q3 all these different queries are
using the same key value same key value same key value similar to this diagram all these queries
are using the same easy values for group query it's it sits in the middle of multi-head and multi-query
is that okay for query one and query two we are going to use k1 v1 for query c query four we're going
to use k2 v2 and k2 v2 and that is how the grouping is happening that for q1 k for like q1 q2 we are
## [101:30]
using the k1 v1 let me write it k1 v1 for q3 q4
we are writing k2 oh sorry we are again using k1 k2 yeah so for query one and query two we're
using k1 v1 but query c and query four there is k2 v2 we have group query we have grouped k and v for
two queries so they can access it and the analogy was clear that okay if we have different if each
query is a different news reporter in multi-head they each have their own camera and production unit
## [102:00]
in multi-query each of these eight reporters have a single camera and single production unit so they
can definitely not work at the speed they were working or you know at a scale they were working and
cannot report all these stories cannot understand everything group query set in the middle that okay
people working in the similar area or reporting about the similar thing but on a different perspective
can use the same command production unit so that is already set up for that place and can they can
definitely use that out so that is just an optimization what happened that okay we have to
store kb for because of the kb cache thing that we are doing and to solve the you know speed problem
that is the first optimization that we learned in the previous class so in multi-head we have to store
eight keys and values but as soon as we started using group query we have to just store the four
keys and values now right for these eight different queries the amount got reduced by half right so it also
## [102:30]
improved the speed also improved and basically you know reduce the memory usage of this whole kb cache and so that is the idea of
the end group query attention so yeah i hope there are no more questions let me see great analogy
great analogy clear i summarized it already opening it up cool
yeah
yeah saves calculation great cool so yeah now we have our modern transformer bloke which is you know
## [103:00]
position embedding is now a rope and then in the ffm ffns we have the swigloo function and then for the normalization we have the rms normalization
and the other thing we learned was that instead of multi-head attention we have group query attention
and how that helps now my question is uh yeah i have a news reporter so you guys can understand news reporters
brah production
cool this is the analog you can give it now my question for you guys just before we you know
get two doubts and all we have tried to clear the doubts on the go but yeah with this we have the
## [103:30]
understanding of what change in the current architecture or current era and the next class
would be training your own language model so be ready for that and a good assignment after that so you
will train your own on your own data cool my questions for you guys to answer are one why rms norm
second why rope third
why gqa and fourth what was the fourth thing that we learned rms road gqa oh for what of
okay okay okay okay okay rope
## [104:00]
so you look what is is swigloo comma what does what which activation function does it use and how that is
relevant cool these are the four questions i'm going to open chat and see your guys see your answers
and then yeah that will be it for this class we already at least this time if we have the time
we'll definitely you know start in the model but let's keep this training our own model as a separate
## [104:30]
class we go through the code each code block see what's happening in the python code get the data
tokenize it out then the embeddings for it do a rope we're going to rotate rotary position embedding for
it then we're going to do gqa for it whatever we learned today we're going to code it out
and not just code it out we're going to train our own model we're going to do a training run and see how
the training loss goes down and after completing the training we're going to generate some stuff from the language
model we're just trained but for now yeah answer these questions cool opening up the chat
but yeah a lot of stuff to learn today i hope
## [105:00]
cool cool cool cool cool yeah let's see some answers saves time okay maintains contextual meaning of
distance yeah that can somewhat why gqa save too much caching swigloo okay i was known because it does not
uh okay okay okay okay faster retention understand position stable training better learning great to
eliminate zero centering to take account of related position to accommodate less attention or yeah less
kb cash to smooth out relu works cool i think people do get i think the analogies are clear so two analogies
were basically you know look and the second one was reporters hope that was clear was that clear or not
## [105:30]
opening up chat please let me know
clear clear clear so if there's any doubt let me know i will open the chat up but yeah that is it
we are going to not we're not going to increase the length of the class and you know do a lot of it
we will have to see the recording so let's make it easier for them
i have to report it honestly yeah definitely it is moving to really helpful thanks and thanks
thalas is crazy i have no i haven't said seen it yet one person shared to me it on the x but i haven't
really checked it out yet i'll check it out and let you know guys we have to revise it yes yes yes
## [106:00]
yeah i mean you can just all my x i'll type in my x raise sharp 10x what is this thalas i mean i
don't know really someone pasted a link for it they said something like this i haven't really checked
what it is i think there's some hardware model or hardware training that's happened but yeah not
sure i'll let you know guys when i check it out but yeah one question is like i want to ask is
there any benefit of keeping multiple kv like having one saves a lot of time and space we talked
about why we cannot have one right why the reporter analogy imagine like there are eight reporters
## [106:30]
each of them are not working on the same event right two are working on something else two are
working on like tsunami two are working on your financial stock markets two are working on your
you know whatever some fight happened some politician you know died etc so they cannot only use the same
camera or the production unit right there's a very great bottleneck if they are only allowed to use a
single canv so for just that we cannot you know just you know go and save all the space we just have
we also have to make sure that our training is going fine we are not degrading the model so for that
we are not using one so we came in the middle of it that okay we are not we don't want to use it we don't
want to use one so let's try an experiment what sits out what what works for work works well for us
## [107:00]
then we benchmark multi-head we benchmark good query we benchmark multi-query and based on the benchmarks
we came across that okay this configuration sets very well it neither degrades the performance it
neither degrades the performance and also saves us our space and yeah cool that is it hope that was clear
the class was fun but yeah next class will be training your own model on your own data set i mean yeah
we first train it on us any data set and in later classes or not later classes and the assignment
for you guys would be you know you have to generate or you basically have to get your own data
and based on their data you have to train your own small language model in the class we'll try
to keep the training under 15 minutes so yeah we can see the results in real time but yeah when you
## [107:30]
guys train you can you know let it train for a bit longer you can increase the number of parameters
number of layers and see how that affects the project how that affects stuff and then yeah we'll see
that would be a very fun assignment for you guys to handle cool cool cool i'll just do a quick poll
and then we can end this class hope this was a fun session
cool cool cool thanks for here 60 people have 65 people cool i either might not have the
yeah but yeah excellent very good good for the people yeah for three four people it's average so
yeah might be slow for you guys but yeah in the next class we'll be training a model until then
## [108:00]
just read through we go through this class and i'll share this thing also i share the link to the
escalator and the slides after this class in some minutes so we i'll see you next week in the next
class let me open up chat to see how you went bye bye guys
cool cool bye bye bye bye yeah i've been talking for here like two hours now so some tracks there cool
excited for the next class we'll see in the next week with the next class and after that we have
the first plan we'll go according to that moving to you know applied air kind of things cool bye
bye guys see you in the next class hope this was fun
## [108:30]
Thank you.
## [109:00]
Thank you.
