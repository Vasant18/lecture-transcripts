# Week 7 - AI&ML Training Your First Model

## [00:00]
Hello, hello, hello, can you guys hear me?
## [00:30]
We are having this class a bit early today because we have got some work later tonight.
So instead of postponing it, yeah, we're just having it a few hours earlier.
LLM diffusion, I mean, LLM diffusion, but the thing is, you know LLM, right?
Diffusion is a whole new concept and it is more like it is 10x math heavy than LLMs.
## [01:00]
We'll see if by the end we'll reach that pace so that we can just read through the paper
and understand what this math is.
Yeah, but one thing about diffusion is the math is very complicated.
Not really.
If you haven't watched the last two lectures, it is better to complete those first because
in this one we are just going to go over the code.
How the training of a model is coded.
How do we train it?
We're going to see a live training done.
We're going to upload some graphs of how the training and error goes down as the number
## [01:30]
of steps goes up and then we're going to generate some from the model that we trained.
Cool.
Yeah.
Soon after a couple of lectures, we'll be mostly on to AI engineering.
I mean, in your web development projects, you can introduce a lot of agent methods.
You can bring an AI agent in there to ask for help, or if your product is something else,
you can allow people to use AI.
You can make them, you know, do things faster with AI and a lot of stuff.
Yeah.
We'll be training a small model today from all the concepts that we have learned up till
## [02:00]
now.
Yeah.
Backend is, yeah.
Backend comes under the applied AI.
So you do.
Yeah.
On collab.
On collab.
Yeah.
After this class, I think, yeah, a fun assignment for you guys would be, but yeah, we'll discuss
that after we're done with that.
Yeah.
Yeah.
## [02:30]
If you are able to contribute in Gemini CLI, that's a good sign usually, but yeah, I think
the competition would be higher.
So you have to be very fast and yeah, people are using a lot of AI in that.
So you have to do, if you can, why not?
Cool.
Let me just bring everything up and share my screen.
Let me start recording.
Yeah.
It is recording.
Yeah.
It is recording.
Mm-hmm.
I mean, yeah, most of it would be in the world.
I think, yeah, now would be a good time for you guys to watch a YouTube video on the transformer
class I had that has, you know, much more intuition.
## [03:00]
So you guys can connect dots now.
Just in a minute, we'll start checking everything's okay.
Just a second, guys.
Just a second, guys.
Just a second, guys.
Just a second, guys.
## [03:30]
Yeah, sorry.
Something goes over the door.
Cool.
Yeah.
Let me share my screen.
Let's get started.
Share.
Done.
Can you guys see my screen?
Cool.
Let's do one thing.
I'll share the collab link right now.
## [04:00]
So we can, you know, you guys can, in real time, run the shells.
Let me just do that first.
We're pasting it in the channel, or not channel, in the chat here.
Open it up.
Make a copy of your own.
Okay.
Okay.
So let's do one thing.
I'll share the collab link right now.
So we can, you know, you guys can, in real time, run the shells.
Let me just do that first.
Okay.
So we're pasting it in the channel or not channel in the chat here.
## [04:30]
Open it up.
Make a copy of your own.
Start your connect to a Gp1 collab.
Cool.
If that is done, just let me know once.
Yes.
And then we'll start going through them one by one.
But each thing is doing and showing that.
Okay.
We have connected.
Just sharing.
Cool.
Let me know if you guys have access to it, open it, make a copy, connect to a T4 GPU.
## [05:00]
And then we'll start.
Okay.
Let me do a quick poll.
Everyone got the link.
So yeah, we can get started.
Cool.
Great.
Great.
Yeah.
So let me move to collab as well.
## [05:30]
Okay.
I'll also connect.
Okay.
This should be here.
Okay.
This should be here.
Okay.
Okay.
Okay.
Okay.
Okay.
So we have done this.
We have done this.
I mean, we have done this.
two, three times now.
what we are doing in this.
We're importing it up.
Very important.
Very important.
PyTorch, which is named by the package.
Torch.
Torch.
Torch.
And then it's neural networks.
And then it's neural networks.
And then it's neural networks.
And then this line basically checks if we have access to a GPU.
Kuda, we have, you know, a lot of data.
So we have, you know, a lot of data, a lot of data.
We have, you know, a lot of data.
And then we have, you know, a lot of data.
We have, you know, a lot of data.
We have, you know, a lot of data.
So we have, you know, a lot of data.
And then we have, you know, a lot of data.
And then we have, you know, a lot of data.
We have, you know, a lot of data.
And then we have, you know, a lot of data.
## [06:00]
And then we have, you know, a lot of data.
So we have done this.
I mean, we have written this two, three times for now.
What we are doing in this cell is this.
We are importing it up.
We are importing PyTorch, which is named by the package.
Doge.
And then it's neural networks.
And then this line basically checks if we have access to a GPU.
Kuda is the name for NVIDIA GPU.
I guess most of the things can be done without.
Yeah.
You don't need Collab Pro for this.
But yeah, if you train for much longer size, you need a better GPU.
Then you do.
But yeah, we're not going there.
We are trying to use whatever we can.
There offers us.
So if you do Torch.Kuda. is available.
That tells you that which GPU do you have available.
## [06:30]
If there's any.
Or which CPU do you have.
And if you're going to try to, you know, use this in MacBook.
MacBook doesn't.
MacBook has CPU.
So either you can use CPU, which will be very slow.
But for GPU, they have something named as MPS.
Let me write this down here.
MacBook.
So instead of Kuda, in MacBooks, we have MPS.
So if you're going to run this locally in your own machine.
Change this to MPS and it should work fine.
You can use the device GPU if you have one.
That would be perfectly fine and would be a little bit even faster than this.
Definitely.
But if not, just use Collab.
## [07:00]
If on MacBook and you want to run locally, just use MPS.
Yeah.
Cool.
So first of all, let me open this link.
This is the data we are going to train on.
This is known as Tiny Shakespeare data.
This is, you know, just a dump of some of the Shakespeare's writing.
And it is a quite long data.
You can see almost of a million characters.
So we're going to use this to train our model.
And at the last, when our model is completely trained, it should somehow kind of, you know,
learn to write.
Okay, sure.
I'll close.
Oh, yeah.
Yeah.
After the training is done on this data set, at last, but we want to see that our model is
able to, you know, run something or write something like Shakespeare's, at least to some
## [07:30]
resemblance.
We're going to train a small model.
So it will not be exactly right, but at least it should get the structure that, okay, there's
a speaker and it is saying something.
And then there's someone answering to him that is saying something and stuff like this.
And if you train more, it will be, you know, more better.
If you increase the parameters, it will be more better.
So first of all, we're going to download this URL, save this, name this Shakespeare.txt.
And then, yeah, we are going to just print out the total characters, which is 1 million
characters.
And this is some preview of the data.
Cool.
Now, one thing is that now we are on to the first step.
We have got our data.
Now we have to convert it into, let me open chat to see what is the first step.
## [08:00]
And you guys just comment, leave a message.
Token, token, token.
Yeah.
First of all, even before that, we have to make a vocabulary so that we can, you know,
say that, okay, these are the numbers of token we have in our vocabulary.
And then how, first of all, yeah, tokenization and making vocabulary.
Yeah.
Not need to clean data set.
This is fine.
This is already clean.
It only contains, you know, Shakespeare's text.
If the data set was messy, then that would be a prerequisite, you know, clean the data set
first, get into an order to, you know, do stuff that we want to do.
Cool.
## [08:30]
The first thing is you're going to build up vocabulary.
What is the vocabulary?
It is the, you know, whole space in which a model you are training and respond to you.
So vocabulary is just all the tokens that your model can, model has access to.
And then we assign it a token ID so that, you know, with that token ID, we can convert
into a token embedding.
So that stuff.
So the thing we're going to do with this is let me write here, character level tokenization.
In our earlier classes, we have, you know, look at a few different methods of tokenization.
One is character level.
One is sub word.
One is word.
And one is byte pair tokenizer.
And all of that in here, we're going to use character level tokenization.
## [09:00]
So yeah, let me write just here.
To do.
After class, this is your assignment first, which is to use.
And implement.
You would learn a lot in this.
Well, yeah, this is something very crucial.
It'll be a lot of concepts yourself.
When you look at, okay, what byte pair is and how do you do that?
What is the code behind it?
What's the code actually doing?
So our first step is that, but yeah, let's continue with our approach, which is, we're
going to take all the characters, whatever the characters do we have in this text and all the characters will be a token.
## [09:30]
So A, B, C, D, E, F, G, H, all of these would be a token.
So first of all, we are sorting the text.
So it comes in, you know, a sorted order, A, B, C, D, E, and then we are taking the size
of the characters.
And we have made a set of text.
Okay.
My question is just to confirm that you guys know, what would this set do?
Why character level?
Cause yeah, we just want to do this in real time.
You guys can understand.
Yeah.
No duplication is unique.
Correct.
Why not byte-parent coding?
Cause I want you guys to, you know, do that yourself and learn at least something on your
own that, okay, this is how you implement by looking at something, how this is done and
## [10:00]
all that.
Cool.
It will get all the unique sets out of the text.
And then we are going to sort all those unique texts.
Cool.
Yeah.
Seems like now, what are we doing here is basically we are assigning each of these characters to an
ID, which is an integer.
And then in the second line, we are assigning that ID to the character again.
So this is kind of making a map making a mapping.
If I open Xcalidraw, you know, we have a character here and that is mapped.
That is mapped.
Oh, sorry.
ID.
## [10:30]
And then we get this here again.
This is mapped to character.
So basically this thing here is basically what it is doing.
We are encoding in the first line and decoding in the second one.
You can kind of understand it just by looking at it.
Okay.
That in one thing, we are assigning a character.
We are mapping a character to ID.
So we are encoding the character to an ID, right?
And then the second thing, we are just doing the reverse of it.
That from that ID, we are again mapping it to the character.
So it's kind of an encoding and decoding.
And yeah, the same thing.
We defined an encode function.
We defined a decode function that, okay, from this mapping that we have done for the character,
## [11:00]
go in for that character, find what ID is there.
And if you are, if you want to decode, you have some ID, check what ID is mapped to and bring that character.
Now, first of all, let's see.
Okay.
The size of our vocabulary is 65.
That means in our whole hps.txt, we have 65 unique things, unique characters.
All of them are listed here.
We have, you know, A, B, C, D, E, F, two Z in capitals.
And then we have them in small letters.
And then we have some, you know, punctuation marks.
So that is our whole vocabulary.
And this is a part of how encoding is done.
So hello is encoded to this.
And if we take this and decode it, it is converted to hello.
Do we understand this part?
## [11:30]
Let me open, not chat, but poll.
We are just going to connect all the dots that we have learned up till now and see that,
okay, that is the same thing that is done to train a model.
Cool.
Yeah.
Okay.
Now we are going to, yeah, this is just a basic thing we do in machine learning is that we create
a training split and a validation or a testing split.
What is the purpose of this?
Is that we, from our whole data, we don't want all of it to use just for training.
We want some, you know, majority of it for training.
Then we need some of the part of the data, which is not in the training so that we can, you know,
SSR model that is it doing good on the data it has not seen.
## [12:00]
So that is for validation and to check if our model is not overfitting or underfitting.
And yeah, this is the reason behind taking different splits of training set, test set
or validation set.
So in here we have taken 90% of the data in training set and the remaining 10% of the
data in, you know, validation or test set you can see for now.
So we have 1 million training tokens and a hundred K or a hundred 10 K validation tokens.
Cool.
So let me just cover the slides.
Yeah.
So let's see how many characters and code decode are the two things.
Cool.
Now the next thing is we're going to grab a batch of data.
We're going to pick random positions from the text and put them and make the input chunk.
And then we're going to make, okay, let me go to the code.
## [12:30]
So we're going to pick something from the training data, right?
A batch of it.
And the data we're going to pick is random.
So we are randomly picking data.
Then we are creating two sets.
One is X and one is Y.
X contains those batches, but Y contains, you can see this I plus one and I plus one.
What this means is Y contains something, which is, you know, moved by one position.
We'll see why we are doing that.
And after the example, you'll be able to understand, okay, this is the reason behind this.
So see here, let me bring this to excalytron.
## [13:00]
So this is the input.
Input is, you know, X in that code.
So this is X.
And this is Y.
The input is, hey, hey, this is the random thing that our code picked up.
They ENG.
So this is the input.
And if you see the plus one in the target did this.
So instead of T being here, it moved it by position one.
So that X is the first position now.
And yeah, then followed by Hey, space ENG.
Now can anyone tell me what is the reason behind this?
I'm opening up the chat.
Why use 90, 10 split, not 80, 20?
Generally depends on the data which you are working with.
So if you are working with a long data, you know, very big data, you kind of prefer to,
you know, include more testing, more validating.
## [13:30]
But for now, this 90, 10 split would work.
Exactly.
But the people saying rope, no, you are not right.
But yeah, the reason behind this is basically, let me pick this up.
The reason behind this is basically next token prediction.
The whole idea behind transformers or regressive models is that they work on the principle of next token prediction.
For that, we have to create an input data and a target data.
Why the target data?
Because the ultimate goal of our model is to basically predict the next character precisely and correctly.
How would it do that?
So when we give it the input T, it has to correctly output H.
And for it to learn that H, we have to have that H in our target data.
## [14:00]
That if you pick H, then good, we are not giving you any error or any loss.
But if you picked anything other than that, then we are going to, you know, penalize you and give you an error high and all of that.
So for T, the next token it should predict is H.
For H, the next token it should predict is E.
Similarly, for E, it should predict Y.
For Y, it should predict the space in between.
For space, it should predict that the next token is E.
For E, it should predict that, okay, now it's N and for N, it's J and for J, it's O.
So this is how we set the input and the target of our language model that, okay, this is the input and your target is shifted by one.
## [14:30]
Why is it shifted by one?
Because you have to predict the next token.
The token that you are currently on, you have predicted the next token.
So that's why the whole idea of next token prediction comes into the picture.
And that's why LLMs are next token predict.
Okay.
Yeah, yeah, sorry, sorry, sorry.
## [15:00]
Just a second guys, I'm just checking a few things.
## [15:30]
Can you guys hear me?
Can you guys see me?
Yeah, it was a frame loading delay, just checking.
Just a second, I'll check the .
For some reason, the memory is very high.
Sure.
Yeah.
Okay.
Now we are back.
Sorry, sorry, sorry.
## [16:00]
I hope we didn't leave anything.
But yeah, the whole idea behind transformers is next token prediction.
And for it to, for us, how do we set a target for next?
Yeah, screen is paused.
Resumed it.
But yeah, the whole idea is next token prediction.
And to make that as a target, what we do is that, okay.
Whatever the input text is, we're going to shift it by one.
And that is a target that for the given token, if you predict the next token, then it's good.
If not, you'll get an error.
Okay.
Cool.
Why is it leaving the first?
Because the first character is the input to it, right?
Whatever the first input is from that, all the next are shifted by one.
And that is the target.
## [16:30]
Isn't it like for the, the next token is why it could be, right?
It depends on how you are tokenizing.
For now, we are doing a character level tokenization.
So each character is a token.
You get that, right?
If you were doing word level tokenization, then whole they would be tokenization.
And then whole they would be token.
And for it, it had to predict the whole space and joy.
Right?
That's how it would work.
Is it like next character prediction?
Yeah.
Since our token is a character, you can say it, it is the next character prediction.
Cool.
So yeah, listed it here.
That okay, for position zero, we are inputting a T, it has to predict O.
## [17:00]
After it predict O, we add that to the R input, then it has to predict space.
Then after two space, it has to predict B, then yeah, so on.
Cool.
Yeah.
Let's go back and run more code.
So yeah, we ran this shell.
Oh yeah, code shell.
And each input is now, each target is shifted by one.
Now it picked another sequence.
Now it picked another sequence.
So however times you run, the example would predict another sequence.
The input would be something.
And then the target would be something which is shifted one by one.
Now, the first thing that we learned in the last class, that instead of using layer normal
## [17:30]
normalization, which had, which in which we have to, you know, first take mean, then take,
then divide it by the standard deviation and scale it and then shift all things.
Oh yeah.
To bring them around zero.
So yeah, all that thing that we did in the last class.
Instead of that, we are just going to do RMS norm, which is root mean square.
So we're going to just find the root mean square and just scale it instead of, you know,
doing mean first and standard deviation first and scaling, shifting these four operations individually.
Now we're going to just do root mean square, find the root mean square of the value
of the token.
Yeah.
And then just scale it.
So let's see how that is written.
So first of all, we have defined the class.
Then we have defined any variable to see what all the variables are.
The Epsilon is, you know, a variable, not, not a variable, something that is fixed with one
## [18:00]
e minus six.
It is its default value.
That's another thing is self dot weight, which is the weight for this model.
Right now it is all ones since those dot ones.
And it is in the shape of dimension size, whatever the dimension is.
And then we have made it a parameter.
So that is what this whole line is doing.
We have defined a weight.
Weight is a parameter.
Right now we have initialized it with all the ones for its dimension and in the forward pass.
So whenever we run this shell, this is the code that actually runs,
which is defined in the forward, which is basically we find the RMS, which is,
if we take the, raise it to the power to take the mean so that we get the average.
And then yeah, just divide it by that.
## [18:30]
Divide the input by that RMS.
And that is your root mean square.
So if we go back to the slides to show you, yeah, this is a comparison that what layer norm
was doing and what RMS norm is doing.
This is the code that, okay, weight is a learnable parameter.
So RMS norm has one learnable parameter.
You can say, other than that, it is just taking a formula and putting it in.
We have given an example that, okay, for this kind, this is the RMS.
And for each, now this is converted into this.
How three divided by RMS minus one divided by RMS, two divided by RMS minus four divided
by RMS gives you this.
And this is now your, after RMS norm, this is what your data looks like.
## [19:00]
Now, one more thing is that dropout.
In the code, you can see dropout.
This is something that, you know, was not very intuitive, but as experiments going through.
Yeah.
As people done a lot of experiment, someone tried this out and it seemed to work.
So basically the concept behind dropout is that you have, you know, different neurons, right?
In a, what is it?
In a neural network, what dropout does it that 0.2 means 20% of those would be randomly zeroed out.
So whatever the value they have in them, 20%, 20% of all the neurons in a layer would be wiped out to zero.
You might say that, why, why are we doing that?
That is just going to ruin everything.
## [19:30]
Right.
But the idea behind that is that model might, you know, start copying the data and, you know,
just memorize the feature.
So whatever the data is just to stop that from happening, just to stop overfitting that.
Okay.
We don't want our model to memorize our data.
We want it to generalize over data.
So basically to promote generalization and to, you know, remove or basically suppress down memorization.
A dropout is added.
Dropout is basically that.
Okay.
From a layer, random 20%, random 20% of the neurons or whatever, are going to zero out.
So that would be, their value would be zero entirely.
This is the whole concept behind dropout.
Until now we have discussed everything that we have seen right now.
## [20:00]
So basically whatever these things that you are seeing in the code, we have already discussed them.
So how it works and all of that.
If you have not seen those class, it would be better to see that.
So it is a mechanism to prevent overfitting.
Yeah.
Just to prevent overfitting.
It is a mechanism for that.
Not understood dropout.
Let me draw.
So basically.
Imagine this is your, let me make even 10, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10.
## [20:30]
So imagine you have these in your layers.
Earlier we had some layers right here.
Just going to create a box.
Until now we had something.
And after this, we had something and there would be connections in them.
So what it does is that basically from these 10, right?
Dropout basically means dropping or, you know, converting them to zero.
What is X in the forward?
X is the input that you are passing to that layer.
Cool.
So basically what dropout is, is that it basically lights out or the wifi is working.
So that's great.
Yeah.
So dropout is basically in this layer for the 20, as we have said, dropout to 0.2, which
## [21:00]
means 20%.
What would it do is that at random would set two of these neurons to basically red.
What that red means is that whatever the input output they have, they would just zero.
I mean, whatever comes to them, they will zero it out.
Whatever goes through them, they will zero it out.
That is the whole idea behind it.
This is done in order to prevent overfitting that, okay, we have, you know, so much parameters,
so much neurons.
We don't want our model.
We don't want our, this LLM model or any machine learning model to just memorize the data.
We don't want it to just copy and, you know, BR.
Just don't want it to memorize.
Basically.
We want it to generalize just to prevent overfitting.
## [21:30]
We randomly remove out some parameters.
This is basically removing out some parameters without actually removing them.
Zero it out or turn them off for the current loop.
Yeah.
For every loop, this will be selected at random.
So yeah, every time it would be some different neurons that is getting zeroed out.
It is just to stop memorization.
And so that you can focus more on generalization.
Cool.
Yeah.
So randomly zeroes out 20% of the values, forces the model to not rely on any single feature.
Basically it doesn't want that the model to learn anything specific from the data.
And just rely completely on that.
And that is one thing.
And yeah, it prevents our memorization and it is just during training.
So after the model is trained, we don't want to drop out while, you know, calculating the
## [22:00]
next token after the model is completely trained.
This is just inside training because that's where we want to stop memorization.
Cool.
Let's go back to the code.
So yeah, this is, yeah.
And here I put up a demo.
You guys can see that.
Okay.
These are the inputs.
These are the output input range, output range parameters and all of that.
Cool.
That was the first thing that we learned in the last class.
The second thing is basically rope.
Earlier, what we learned that, okay, we are going to add partial embedding to our token embeddings.
Now what happens is we don't usually do that.
We, instead of adding that to token embeddings, we basically shift and rotate our queries and keys.
And this is basically how rope works.
## [22:30]
And we have the clock analogy.
If we go back to the slides that yeah, rotate you and K vectors, not product related distance
only related distance is changing applied to Q and K only.
These are the things that we learned.
This is the clock analogy we did in the last class.
So yeah, if you are going, if you guys have not watched that class, please go through that
first and then you'll be able to understand the code much more clearly and what is happening
inside of it.
So first of all, we are computing the drop frequency.
So we learned that it is going to have a pair X and Y in the rope last time.
If we go back to the scale, we can see that.
Right.
So we're going to have a pair of X one and X two, and then we're going to rotate them.
## [23:00]
And then we have X one dash and X two dash.
Right.
So first of all, this pre-compute rope frequency takes in a pair and gives them a frequency.
This is the frequency, which decides how fast they would rotate.
If they are in low dimensions, they would rotate very fast.
If they're in high dimensions, they would rotate very slow.
So this is the formula from which they get the frequency.
And then for each, you know, pair of frequencies assigned, some cosine angles and some sine angles.
And then we apply the rope.
What applying rope means that for every pair, we're going to rotate them by the frequency and the theta.
Same thing that we learned in the last class.
If you see based on their position and their frequency, we're going to move them.
## [23:30]
So that is what it's doing in this code.
If you guys can see that.
Okay.
For the sequence length, we take pairs and squeeze them, make pairs of them.
X one is basically all the pairs of even dimensions.
X two is basically all the old dimensions and X one, X two are put together.
So we have a pair of X one and X two.
Then we apply a cosine, a rotation matrix that we learned last time that if we multiply by cos
and minus multiply by sine.
And then for the output two, we do the opposite, but in the opposite instead of negative operator,
that is basically what, what is it called?
A rotation matrix looks like if I show you guys here.
## [24:00]
So this is what a rotation matrix looks like.
We have cos theta minus sine theta, sine theta cos theta.
And if you multiply it by X one, X two, you get this.
This is basically what we are doing in that code.
So yeah, each pair gets rotation speed, which is each, we assign a different frequency to each pair.
Now each pair has a different speed.
Low dimensions has fast rotation and high dimensions have slow rotation.
We have already seen that, you know, big heat diagram of how that is, you know, done,
or how that looks like for longer dimensions.
The red, blue, red, blue is not changing that fast.
If I show you in the X three draw.
Yeah.
See for high dimensions, it is not changing very fast, but for low dimensions,
it is continuously red, blue, red, blue, red, blue.
## [24:30]
But as the dimensions increase, it gets slower and slower and slower.
So at low frequency or low dimensions.
We, the frequency is very high.
The things rotate very fast.
But as the dimension increases, the rotation speeds get slower.
This is for cosine.
This is for cosine.
This is for sine.
The same exact thing, just in code.
And after this, yeah, this is basically pre-computing this frequency and giving it to them.
This is just done once, as you can see from the code.
Next is that, yeah, we've already seen this.
We just apply.
We split X one and X two, put them in pairs.
We apply the rotation matrix that I've just shown you.
And after rotations, Q dot K just depends on the related positions.
So this is the whole code behind the rope thing.
## [25:00]
If we show a demo, this is the same thing.
So yeah.
For low dimensions pair, the top rows.
Fast oscillation, short range patterns.
We can see that clearly.
For high dimensions pairs, you can see the bottom rows.
Slow oscillations, long range pair.
At 15, you know, you can see that how slowly it is moving.
But how slowly that is changing.
Any questions in the chat?
0.2 moderate value or random one?
Mostly depends.
A lot of testing has shown that, okay, for big models, there's a number that works listed
in every paper.
For R, we just randomly chose 0.2.
Is it for every layer?
Most of the layers.
Some layer can be, no, some layer can be yes.
## [25:30]
But yeah, most of the layers, yeah.
How will we write this code on R1?
I mean, let's go back.
Okay.
How would you write this on your own?
You have, you are given with a formula.
First of all, what you do is you have to assign a frequency.
You will basically look at what rope is doing, right?
So from this, we can easily understand that.
Okay.
We have a pair of two values, X1 and X2.
After rotation, it becomes X1' and X2'.
What causes that rotation are two things.
First is their position.
And second is their frequency.
Now we have to find these two things to basically rotate them.
## [26:00]
How would we do that?
Right.
This is the first question.
So first question is finding that frequency.
So we have the formula is given that, okay, this is how you can find the frequency.
We'll put the positions.
We'll put the angles and everything and get the frequency, right?
First step is done.
The second step is basically.
Okay.
Now I know the position.
I know the frequency of this pair.
What's the next thing I have to rotate them.
How do I rotate them?
There's already a mathematical formula for rotating a vector.
For rotating a vector X1 and X2.
If you multiply it by a rotation matrix, which is cos theta, minus sine theta, sine theta,
cos theta in a matrix.
If you multiply any vector by it, it is going to rotate by the frequency.
So these are the two things that you have to know.
## [26:30]
So for this, what do you have to do?
You first find the frequency that, okay, what the frequency of this pair is by this formula.
And the second thing is for the pair.
And now you know the frequency and the position.
You just apply that, you know, X1 cos minus sine of rotation frequency.
And this is how you basically do it in code.
Just based on that formula.
So you see that, okay, we have M theta.
We have two things to find.
We already know the position, but we need to find the frequency.
Okay.
What's the formula for the frequency?
Let me write that down.
This is how it looks.
Now I have to rotate them.
How do I rotate them?
I use a rotation matrix.
I apply the rotation matrix and they get rotated.
That is the whole thing.
This is the, we have done.
So let's yeah.
## [27:00]
This is done.
This is the rotation matrix.
Each dimension gets its own rotation angle.
And yeah.
This rope is done on every two.
Yeah.
It is done on pair.
So X1, X2, X3, X4, X4, X6.
What is then squeeze and flatten basically means that.
Okay.
Let me, I asked you guys to read a lot of white torch, but okay.
not this one, two, three, four, five, six, seven, eight, nine.
So imagine your matrix.
What flattened does is basically convert that 3 cross 3 matrix to 9, 1 matrix.
## [27:30]
So this is what it's going to look like.
So it is going to take your 3 cross 3 matrix or whatever the data is and just flatten it out,
make it a single vector.
That is what flattened do.
And so this is the, yeah, but yeah, please read a lot of white torch code.
I mean, just to go to white torch dot org.
Right in here, you can start learning a lot.
Where is it?
Where is it?
These are the dogs.
Installing, learning the basics.
We have done a few of them, the main ones, but if you find and squeeze here.
## [28:00]
Let me see the search.
So we have flattened.
Yeah, this is it.
Okay.
They have given examples of how it is done.
How it converts.
This is unflattened.
It does the opposite of it.
Yeah.
1, 9.
This is the towards operation that, okay, you have this tensor.
After you apply it towards the flattened, it becomes a single vector.
That is how flattened works.
So in your pytorch function, you don't understand.
Let's go to this.
Learn it.
## [28:30]
I mean, it's not even learning.
You just have to see, okay, this is doing this.
This is doing this.
They have given examples that, okay, you have one, two, three, four.
This is how it becomes softer and squeezing at zero position at first position.
So it is just changing them to rows and making them all in columns.
So 1, 9 or 9, 1 and all of that.
Cool.
Okay.
Let's go back.
How much pytorch is required?
Everything in it?
No, not everything, but just the basics that, okay, these are the, you know, when you write
this code, you'll see, okay, these are the functions that are most used.
That x.shape gives me the shape.
What's this current shape that, okay, 32, 2, 1, whatever that shape is.
Then, okay, flattened.
What does flatten do as I knew that?
Okay.
## [29:00]
Just by seeing that, okay, flattened is something which takes high dimensional things.
Converts them to a single, you know, one dimensional thing.
So that it's easier for us to pass that to a MLP layer or a neural network layer.
Of course.
Yeah.
That's just how much you have to know.
As you, as you see more of these codes that, okay, how different things are coded, you'll
see different pytorch functions.
Just look those pytorch functions stuff.
All the time we'll know that, okay, this, this is a set of pytorch functions that are
used widely and I should know.
Cool.
The next thing is group query attention.
The basic idea behind that is, okay, we are not going to use, we're going to not
use a single queue for every KV.
We're going to use a fewer KV heads.
So we are going to group them together.
## [29:30]
If you go back to the slides that this is something that we are going to do earlier that, okay,
for query zero, we have key zero value zero for query one.
We have key one V one value one for query two.
We have key two value two, but now in ZQA, we are going to share it out that.
Okay.
For Q zero, we have K zero V zero.
And for Q one, Q two, Q three, we have the same keys and values.
Same for Q four, Q five, Q six, seven.
They're going to same all the share value.
So instead of having eight KV heads, we now have two KV heads.
Basically K zero, K zero V zero and K one V one.
So we basically remove, reduce the size of our KV cache by four times.
And why KV cache matters is something that we've already discussed.
In chat, can you let me know why does KV cache matters?
The size of KV cache matters.
## [30:00]
But why, why do we even need KV cache?
Question is why do you, why do we need KV cache?
Correct.
So we don't, calculation not needed every time.
Correct.
Cool.
Yeah.
So in this, now again, you would ask me, how would you code GQA?
First off, first thing you notice is that.
Okay.
If we go back to this, in the mind, you have a diagram.
Okay.
That this is what standard multi-high retention looks like.
## [30:30]
Something GQA would look something like this.
So they have repeating KV pairs, which is assigned to different queries.
They're repeating KV pairs, which is assigned to some queries in a group.
So first of all, you make that repeating KV heads.
So we repeat KV heads and rep is the number of repetitions.
So for one, we just written exactly.
And for anything different, we just use.
So expand is, .expand.
Now you might ask what .expand is.
.expand basically expand to these different dimensions.
So from one, two, three, four, our data has these four dimensions.
Now it is having, we have moved it to five dimensions.
What .expand basically does, we can use a lot of operations in PyTorch
just to do this exact same thing.
But .expand is basically saving us memory.
It is not creating another copy of this whole data,
## [31:00]
but it's just changing the metadata.
PyTorch at start, we learned that it stores the data as well as the metadata,
but .expand only interferes with the metadata and just changes that.
It is very memory efficient.
And then yeah, don't reshape again.
We are reshaping it.
Now, if you see in the group query attention module,
this is what it looks like.
We have different parameters that are going to be input in it,
which is dimensions of the model, number of heads, number of KV heads, Q, KV, and output.
So we are going to, we have just done it all, listed it here.
In the forward pass, we first take Q, KV.
We shape them basically so that we can, you know, multiply them, transpose them, right?
Then apply rope to Q and K.
We are just applying rope to Q and K.
## [31:30]
We have already made this function, right?
Apply rope.
What this apply rope does is that basically throws up here.
It will rotate them.
We have given the cosine and sine angles.
And that is the second thing.
Then we are going to repeat KV heads.
Why are we repeating KV heads?
Because we are going to, we are applying the, what is it?
Group query attention.
And then yeah, that same thing.
We're going to one by math squared, which is math dot SQRT under root head dimensions.
Q dot K transpose.
This is again, the attention formula.
That is it.
At last you get the weights and just pass it through a soft mix layer.
And then yeah, here you apply the dropout, which basically drops out some of the neurons.
## [32:00]
This is the whole code, right?
You just take Q, Q, KV.
First of all, you apply them, apply the rope.
Then you apply the GQA.
Then you pass them through the attention formula.
And that is it.
These are the things that we are doing.
You already know.
What would be a good thing is that, yeah.
I can just look at it and say, okay, what we did in this.
I can just look at it and say, okay, this is what we did.
Then I can just, you know, recall what the apply row function was.
And these are the right parameters that we are passing.
You have to understand it up to this point, which is just by writing, not even writing
now, just looking at the call, what it's doing, understanding, okay, what each line is saying,
how are we not doing this exactly in this way, not in some other way, or what is the other
way I can do in this.
So these are some things that you guys can do.
## [32:30]
So yeah, for demo, this is what it would look like.
Head dimensions.
We have 2256 by eight heads, eight query heads, two KV heads.
This is what it's looking like.
The number of parameters in query, number of parameters in KV and all that.
Head dimensions, you know, each head.
So different attention heads, right?
So dimensions of them.
So we apply rope to Q and K.
Yes.
That's the first thing I said.
No, we are not adding it to token emitting.
No, we are applying them to Q and K directly.
Cool.
Cool.
Cool.
Cool.
Cool.
## [33:00]
So this we have done full projection, basically reshapes it to head, apply rope, expand KV.
View.
We have already learned what view, no transpose.
And then rope only to Q and K.
My question is why we are only applying rope to Q and K.
Okay.
Let's see.
Let's see.
Thank you.
## [33:30]
Why not value, can you answer that?
## [34:00]
Yes.
If you just scale this very big, increase the parameters, increase the size, increase the
data, this is what a big element would look like, but this is just a tiny version of it.
There are some more changes like mixture of experts and some new things.
But if you just think, if you, yeah, this is what a skeleton, if you just scale it up,
this would be, you know, your big models today.
Value will always remain same, but so does query and key.
Query will be same.
I mean, yeah, somewhat, yeah, all the answers are correct.
Similarity score.
## [34:30]
I mean, yeah, Q and K, first of all, that matters for similarity score.
The other thing is value is the actual thing that, you know, that token contains the actual
information and we don't want to change that or move that.
That is going to be same at position one or position two or position three, however much
we rotate that.
So it's going to be the same.
It doesn't matter.
Okay.
Now, my one question is if you guys really understood it, what is this line doing?
Let me paste it here.
What is this line doing?
Can anybody answer?
Mask, attention, masking.
Oh, great.
Great.
Great.
## [35:00]
Great.
Great.
So this is basically masking that okay, TRIU is an operation in matrices or PyTorch, what
does TRIU, so basically means that for all the upper from the diagonal, all the U means
upper, we are gonna, you know, minus infinity, infinity the amount, it was TRIED, we have
similar for a down operation, I don't know, it's TRIED mostly, but yeah, mask attention.
Cool, cool, cool, next is TRIGLU, very thing, same thing, instead of RILU, now we are using
a function which is SILU, SILU, and in that we have included our added gates, what these
gates do, is that basically, one gate applies the SILU function, another applies the, passes
## [35:30]
the raw information, they both come together and say, okay, SILU said that, okay, these
are, you know, up graph, so they are mattering more than much, they are on the very negative
side, it doesn't matter, this is the raw information, come together, now this is the final information
you have, so this is what, yeah, earlier normal FFN path, you have X goes, increase in size
from some layers, pass it to RILU, and then yeah, we contract it out in the further layer,
in SILU we have two paths, one is W gate, then is W up, this passes through SILU, this passes
the raw information, then they get multiplied together, and this is the final W down
in which the output that comes out, let's write this in code, again, you will think from
## [36:00]
the first principles that, okay, this is the thing that I need to do, I have to first make
two gates, basically three gates, one is gate up, one is W gate, one is W up, one is W down,
W gate does the SILU operation, W up, pass it as it is, and W down is the final output,
so we define these three, right, and then you pass that, okay, so first of all, it will pass,
X will pass through W gate, then it will pass through SILU, we will apply the SILU operation,
so this is the gate part, in the up part, we will just pass it directly, that SILU
put a blow up, pass the input as it is, and in the return, we are going to apply the dropout,
we have learned that, okay, we have applied the dropout so many layers, and then yeah,
we are just going to multiply the gate and the up part, and pass through the down gate,
## [36:30]
and this is what the final output of it would be looking like, so that is just, you know,
a single line of code, you can just define gate here, and up here, so it's just, Swigloo
is just a single line of code in that way, if you plot, yeah, each thing, you have
a plotting thing, so you can see that, okay, this is what trailer looks like, this is what
C you look like, yeah, gate control, if you want to imagine, this is what it looks like,
do we understand everything, from name only it is here, yeah, having a hard time understanding,
can you, I mean, most people are answering them as it is, right, so they have completed
## [37:00]
the earlier class as, what is F, direct version, tors.nn.functional is important as F, so this
is a library, tors is a library, in that we have .nn.functional, .functional basically contains all these different
ReLU operations, SILU operations and all of that, so F.SILU will basically go into this
library, check that, okay, give me the SILU operation, but yeah, miss the last, oh, definitely,
if you miss the last lecture, please, you won't understand anything, mostly, but other than
that, I think we are good, no more questions in the chat, so we will continue, but yeah,
## [37:30]
now we are going to just assemble, we are going to first of all, make the transformer block,
so we have attention layer, and then feedforward layer, and that is what attention looks like,
so we define that, okay, we have two normalization layers, one is attention normalization that
we do before attention, one is FFN normalization that we do before normalization, or before
FFN layer, second, third, we have the attention, which is basically, in our case, group query
attention, which is the same attention formula, the only difference is now that KV will be
shared across different queries, and then the simple FFN, which is the SILU that we have
learned, let's see how this is, how the transformer block looks like in code, so we take the
input, which is the X, and we have already taken the pre-computed cosine and sine frequencies,
## [38:00]
so we are going to apply, first of all, the attention normalization, first of all, through
the input, we apply the normalization, and then we pass it through the attention function,
what this attention function will do is that, first of all, apply the rope to the tokens
from the pair, and then repeat the KV heads, so it is going to redo these things that we
learned there, so the door attention will do this, all these things, and then we finally
X plus these things, so this is our residual path, X plus, after this, we are going to do
that, okay, X plus, same thing we are going to do for feedforward in this, in here we did
## [38:30]
for attention path, in here we did for feedforward path, these two, you know, go one, one, one,
one, one, on top of each other, and finally we return the final output with X.
I mean, I just explained how you would write that code, from the formula you see what I need,
and based on that, you make different functions that, okay, my first function will bring, calculate
the frequency, my second function will apply the second formula, you can choose any language to do that,
not just Python, self is NN.module, no, when you define, this is Python specific, when you
## [39:00]
define the unit, you have self in it, right, there are some nuances of Python, but yeah,
it is not language specific, you can make PyTorch in any language, if you want, you can code your own
PyTorch and go or see, yeah, so basically what transform block diagram, yeah, yeah, you have seen,
let's see, I have the slides, why not, yeah, so yeah, normalize before each layer, that's the
third thing we learn, right, so before attention, we're going to normalize, before FFN, we're going
to normalize, that is the first thing, and the other thing is that, yeah, we're just going to
## [39:30]
pass the input to the attention, and then normalize it, that is the first path, second path is the
feedforward, before the feedforward, let me draw this one, we have this slide, like, here we're going
to have attention, here we're going to have FFN, first of all, where is it,
so this is your attention,
and this is your FFN block, so first of all, pre-norm, so we are going to normalize this,
## [40:00]
whatever the input is, we are going to normalize it first, and then we pass it to attention,
same thing here, that we're going to normalize it first, before we pass it to, what is it,
feedforward layer, right, and then one thing, again, we have is that, okay, we have these things,
this is basically a residual path, that, okay, whatever the data was there, we're going to add
it again to this layer, so that we, you know, data doesn't get lost, while recomputing the whole
backward application path, and things don't get very small, so at each step, we just add the previous
layer input ahead, previous layer input to head, that is basically what we are doing, so let's see how you,
## [40:30]
just by looking at this diagram, let's see how you write the code, so you have your input x,
first of all, we're going to normalize it, so attention norm, and in there, we pass x,
second thing, now we will apply the attention block, so for us to apply the attention block,
we're going to pass the input, input is now normalized, so that's the first parameters,
and since we have to apply rope, we have to also pass cosine and sine frequencies for rope,
so that is the first attention block, now what is this x plus, I just told you guys that for each layer,
we're going to add the previous inputs, so we just added those inputs, and this is your,
this is what the data looks like, let me copy it, at this point, so if I paste it here,
## [41:00]
at this point, this is what the data looks like, so now we're just going to pass it to,
apply the normalization for ffn, right, so first of all, we, to this x that we have just computed,
to this x, now we'll apply the ffn normalization, and then we're going to pass it to the ffn block,
and then again add the previous layer, inputs as it is, and that's what the data would look like after this point,
go back, it's not here,
oh, it didn't copy, just a second, my machine is, but yeah, this is what it looks like at this point,
## [41:30]
so this is just by looking at the diagram, we can, you know, kind of code it out, we have already
defined the modules, now we're just, you know, applying them, that okay, this is what my transform
block looks like, this is what you have to do, this is the shortcut connection, right,
can I do different data, I want to train, I will give you an assignment, and just wait for it,
cool, cool, cool, this is your full LLM, that okay, we're going to take the model sequence length,
first of all, the token embeddings, these, so the transform block we just made, now, this is
## [42:00]
deciding how many of it we want, so yeah, how many layers of this transform block we want, then this
is our final RMS norm, this is our final linear head, that okay, after this, give me the logits out,
and all things, then we are applying the row, initializing the weights from random,
this is the initialization from random, right, then this is the whole forward pass, that okay,
first of all, take the token embeddings, and give them, for the IDs, then the token embeddings,
and then for each layer, go through the whole attention layer, for number of layer times,
so how much layers we define, for that number of layers, it will go through attention and attention,
the whole transform block, again and again, and at final, we're going to get out the logits,
## [42:30]
these are the final, you know, probabilistic output, that okay, this is the next thing, this is the next thing,
so now, this is the config, that this is what our model is going to look like, we are going to have a vocab size,
vocab size is 65 for our data, the dimensions of our model is going to be,
256 number of layers is going to be four, so four times this whole process would repeat,
right, four transformer layer, number of heads would be eight, number of kv heads would be two,
dimensions of, yeah, feed forward is 680, and the sequence length is 256, we're going to
combine our mini LLM that we just made, pass this config, and dot2 device, can anyone tell me what
dot2 device does, we already talked about it, what dot2 device does, yeah, it moves to the device you want,
## [43:00]
so it takes this data, and moves it to that device, there's a question, can you explain how two things are
combining in Swigloo, this is how it's combining, gate into up, so we are just, we are just multiplying them,
this is how it's combined, right, it's written here, combined gate into up, that becomes cw down,
so we have defined, this is what the model looks like, we have not run the upper code, sorry,
this is what the model looks like, total parameters are this, these, so we are going to train a model
## [43:30]
of three million parameters, very small, very, very small model, three million parameter model,
which is going to be of 11 MBs in float 32, so basically, what Swigloo does is, yeah, how,
what, how, what is important, and how important, correct, got it, you got it, my man, cool, so this
is what we have made our model of three million parameters, now, we are going into the training
parameter, training path, so let's see how we train, let's just go through the slides one, and see if we
have not missed anything, so this, this is our model configuration, and the next thing is the training
loop, can anyone tell me the training loop that we have already, in chat, can anybody list the three,
## [44:00]
four things that we do in training, we have already talked over it, that, okay, these are the five or
four things that you do in training, I mean, how, what are the steps, basically, yeah, I mean,
the whole idea is to lower the loss, but how, cool, we'll see, okay, so these are the hyperparameters,
what are hyper, before that, what are hyperparameters, can you tell me,
what are hyperparameters, oh, parameter for parameters, what a way of saying that, these are
## [44:30]
the things that human can control for the model, right, all other parameters are things that it
changes itself, so these are the hyperparameters we are going with, we are going to train, we are going
to train it for 3,000 steps, for this config, for sequence length, this is the batch size, this is the
learning rate with how fast or how slow it will learn, these are the steps that it would, you know,
log the steps that log, whatever information you have, and the optimization, yeah, is adam, and
in that we are passing the learning rate that, okay, this is how slow, this is how fast we're going to do,
what does toast.nograd does, we have talked about this, what does toast.nograd does,
## [45:00]
yeah, epoch, yeah, same, steps or epoch, you can say it, what does toast.nograd does,
for people who are saying it, zero is a previous grad, that is wrong, that is toast.nograd,
no grad basically means that for this function, do not even calculate or try to accumulate data for
gradients, so yeah, when someone has answered it correctly, so basically this is a function of
estimating loss, and we don't want to basically, you know, get backpropagation for this, because
this is just a simple formula, and this is just checking that if we match the target or not,
## [45:30]
if not, so basically in xv and y, if we match the target or not, and we don't have giving us losses,
so for this, we don't want the gradients or backpropagation to even exist for this function,
so that's why we're not, so now we have defined these three things that for just, so we can print
a lot of stuff, that what are the losses, training loss, what are the validation losses, we have two
splits, right, training and validation, validation will tell us that if we have overfitted or not,
if those, if both the curves goes down, you know, similarly, that means that everything is good,
if not, then yeah, you have some underfitting or overfitting, now model.train, let's see what
## [46:00]
the whole steps are, first of all, we take the batch, right, we take the batch and we calculate from
the whole model, what are the logits and what are the lows, this is what our final
mini LLM would return, right, if you can see, it returns us the logits and the lows, so from the
model, we get the logits and the lows, now first thing we do is optimizer.0 grad, so we zero the
gradients that are available right now, it must have accumulated, so we start from a fresh,
fresh position, right, first thing we do is loss.backward, we calculate the backward pass for
whole things, the second is basically optimizer.step, this will be another, we are clipping up gradients,
but yeah, the main step is loss.backward, and after that, the next step, all these things are not
## [46:30]
important, right, this is just so we can print a lot of stuff, so we can see, but other than that,
that is the whole thing, you take the backward, take the next step, loss.backward, loss.next step,
loss.backward, loss.next step, and that is how you train, so let's start the training,
3000 step, batch size, we are evaluating at each 250 steps, so at every 250 steps, we'll see what
the train loss is and what the validation loss is, and then again, it will continue running,
and then every 250 steps, you'll get the next log, any question, if no grad, then weights are not
trainable, yeah, correct, correct, cool, so now our training is in process, guys, it is training,
## [47:00]
currently, our model is training on this collab, you might, I might be lagging, I don't know why,
it's, I think it is, yeah, just CPU heavy, I have a lot of things open, but it is going to take
somewhat 10 minutes now, so until then, we have an AMA, I'll just get some water, and be back.
## [47:30]
So, let's get started.
## [48:00]
Can you guys see me, can you guys hear me? This model is basically a next token predictor,
so it will not answer any question, whenever a company trains a model, at first, like us,
it basically does something, same, for the data it has, it basically trains, it basically trains it,
it basically trains it, just to predict next token based on that data, so OpenAI has, you know,
available the whole vicinity of whatever internet it is, so it just trains to predict next token on that,
how we go for a model, I really don't know, just try to increase it up to a limit, it works,
and if not, yeah, that's the end of it, but yeah, so OpenAI trains it on the whole internet to predict next token,
and that is how it learns. Later steps are but important, in the later steps, in post training,
## [48:30]
after a model is trained, then it is tuned, then it is fine tuned, basically, to answer to chat,
so we basically make a data, which says that, okay, user chat, and then assistant reply,
user chat, assistant reply, user chat, assistant reply, and on that supervised data, we train this
final model, to finally make it, understand it, okay, this is where you stop, this is where you start,
first you wait for user's input, then you answer to that, and that is how that is done,
but the first model that is trained, it is basically just a next token predictor, whatever input you pass,
it will just continue writing that, it will continue that input and bring,
write next up, next up, next up, based on it, yeah, we use Qlora and Lora, which is low rank adaptation,
## [49:00]
or quantized low rank adaptation, or fine tuning, we will be learning about clip and bendings, yeah,
maybe, if people are curious, so all models LLM, yeah, they are all, basically, next token predictors,
each cloud opus, chat GPT, codex, everything is just predicting next token, and that is what's taking
your job, guys, this simple mathematical formula, it's taking our job, maybe, yeah,
we need fine tuning to make it answer the query, is that model, yeah, roughly 3 million parameters,
AMA until the model train, guys, we have already trained from, so yeah, halfway we are done,
## [49:30]
how does the next predictor learn all the other things, when did I write, yeah, it just depends
on the data, it basically generalizes very well on the data, how does tokenization work in diffusion LLMs,
I'm not entirely sure, there's not really an idea of tokenization in there, it basically has some
starting position and some end position, so basically the simple idea of diffusion, the very
simple idea of diffusion is that you have some data, and successively you somehow, this is your
complete data, in the next step you remove, let's say 20% of it, in the next step you remove more 20%,
in the next step you remove more 20%, in the next step you remove 20%, this is basically exactly
## [50:00]
not removing, but moving the data, so basically we have 100% complete data, in the next step 80% complete
data, 20% rubbish, 60% complete data, 40% rubbish, so we include rubbish and random things,
so this is the first step of diffusion, now the whole main idea of diffusion is that, from this
100% rubbish data, it now has to learn that, okay, how do I undo these things, so from this rubbish
data, it learns, okay, this is our first step of removing rubbish, second step of removing rubbish,
third step of removing rubbish, until it matters your, or you know, get very close to your original data,
so these are the two steps in diffusion, first the model gets to a rubbish state, and then from that rubbish
## [50:30]
state, it learns how to undo, undo, undo, undo, yeah, LLM is still a black box, we already, definitely,
we know, we know basically how to make it work, we don't know that, okay, how is it assigning parameters,
why is it assigning specific parameters for some specific things, for that people are, you know,
doing research and understanding, trying to understand, but right now it's just a black box,
yeah, page index is basically, you know, a very big tree in which you can, you know,
very precisely move through it, page index is a simple thing,
please take a session on how we can apply to research position, I mean, yeah, with a lot of
## [51:00]
startups increasing in this space, research has now become very open, so people from simple SWE jobs
are moving to research, because they can, because all of these startups are now focusing on research
things, and that is a good thing for people who want to, you know, pursue research, earlier it was
very hard on only a specific labs would, you know, take research, and research engineer as a scientist,
but now most of the startups have a research wing, and that's the place we guys focus on,
or, you know, try to get into, to basically get into research, how you do that, very simple step, you
you basically understand what type of research you want to be in, and then you do a lot of experiments,
## [51:30]
reach out to their team on twitter, ask them what projects you can, you know, do and get better
into this, they will upfront tell you that if you are good at this, we might hire you, if you are good at this,
we might hire you, we just do a lot of those experiments, you basically public them out that,
okay, this is what I did over this weekend, this is what I did over this weekend,
this is something I learned, this is something I, this is the insight I got and all that.
Templates will come while generating, so we'll see.
Yeah, you understood the concept, you see how to write the code, no worries.
Yeah, okay, just 500 more steps guys, our loss is going down, so it's low started from 4.2,
## [52:00]
and it is continuously going down. Cool, we'll wait for a bit.
Yeah, because after each step, you know, step 1000, so remaining time is less,
so it's obviously decreasing, this is just an estimation, you cannot really predict.
I mean, there's only one thing you need to understand for vision transformer, which is clip,
## [52:30]
that how you transform images and text, how, how do you basically make them talk to each other,
and that is clip, so if you understand clip, everything else is the same.
How do you ask people to tell the concept, I don't ask to write code, I basically ask for,
you know, basic engineering concepts, or if for research or in, what is it ML position,
## [53:00]
basically start from any basics, that okay, you have built an application, you have built a chatbot,
what is an embedding, most of the people are not even able to tell that, that is what you guys
not have to do, not completely rely on AI, your concepts should be clear, your code can be written by AI.
That like, people don't know what processing or multiprocessing is, what multiscating is and all that.
Okay, last step.
Cool, it took 11.2 minutes, great, let's plot, this is what our training code looks like,
training and validation clause looks good, if the validation clause was, you know, very, you know,
## [53:30]
went down and then came up, then that means we've overfitted, and then we have to remove some parameters,
remove some layers, add dropout and all of that. So basically, try removing dropout, I'm not on mute,
I'm not on mute, sorry. So basically, yeah, try removing dropout, try removing some parameters,
or basically adding some parameters, and you will see that this validation loss would be very high
after some point, which means that the model is overfitted. How do we evaluate? This validation
is helping us to evaluate that it is, it has overfitted or not. F1 score and all the things
we used to do in previous models for this, we really are not, for specific cases we do.
## [54:00]
Now we define a generate function, what this generate function will do, is that basically we'll take
our model, it will take the prompt that we are passing it and encode it out, convert them to tensors,
and here is the temperature, right, the temperature that you're asking, we divide the logits by
temperature, and then we apply the softmax, then we get the probability distribution, this is the
probability distribution, and then we take token.0, so yeah, this is the generate function, validation
code is nothing, we took a validation set, right, of 10% of the data, so, and train the model on the
other 90%, now we are just, now we are just floating the graph as we train the model, we are checking that,
## [54:30]
okay, on this 90% of the data, how is the lowest performing, on this 10% of the data, how is the
lowest performing, what temperature means here, temperature, you know, when in API you pass
the temperature parameter, temperature basically, you know, temperature basically allows you,
if I go back to the slides, to basically tune some, it is an hyper parameter, this is what temperature do,
so at last we get a probability distribution rate, so if you set the temperature to zero, which
basically means always choose the highest probability one, so in here, if you set the temperature to zero,
it will always choose a, because it is, you know, temperature is zero, that parameter is zeroed out,
and all that, but as you increase the temperature, the tokens that are later in the probability
## [55:00]
distribution gets up, so they can also be chosen, so basically temperature allows either to the thing
that has the highest probability, or allow things that, you know, have higher, has, allow other tokens
that would have lower probability, but now after you have increased the temperature, they are boosted up,
and that is what temperature does, it increases the variability, so people say that if you, you know,
keep it near to zero, it is very deterministic, conservative, but as you increase temperature,
it becomes creative, the creative only means that it chooses tokens which are not very, you know,
in high probability, but can be a few steps behind, and probability 33, 27 can be 18, 15, it select,
## [55:30]
so that is how it says that, okay, it is using more creative options, let's go back, so yeah,
this is our generate function, now let's see if I modelled it good or not, we, the prompt I'm going to pass
is Romeo, and the temperature is, we'll see for four temperatures, we'll see for 0.5 temperature,
0.8, 1 and 1.2, so let's generate, four temperatures, 0.5 it generated, Romeo, dashi is come to me,
add one source strength, to shake the contrary of the most dead, again Romeo comes, I thank the lady
for the moaning of the world, then comes another character, Juliet, the best conspiracy did I see
## [56:00]
thee to my son, to make a man be more than thou hast done, oh really nice, Romeo, my lord,
I will be so, thou hast a son, nurse, and two, this is the context, so we only generated, you know,
the max nuke tokens for 300, so we only generated 300 tokens, we passed the temperature, we passed
the prompt to the generate parameter, so yeah, this is how our model is doing, let's see on 1.2 how it
is done, it has chosen more things, right, Romeo, informing his son, whoever I tell, stays busy,
something to lose his royal own story, search, short, shoot, so see, it has gotten two queries
## [56:30]
choosing random stuff, earlier one was much better than this, this is, you know, pretty decent that,
or if I'm a paste, fane and beam, have I been dead, but queen have been a broadhead, makes me free,
makes me of the jewel, nurse, my lord, I say, I'll give a fool and tell me what, if they would have
needed to them, given me them, carried up to their hearts and drums and not among them in the dancing
guys and well, so this is what he is doing, I'll ask it to use my name, Rishabh, let's see, Rishabh,
oh, if a horse, will you think the same, and therefore I'll speak it, and you may, that you must say,
they agree in a man, then there's another character, which is Henry Bolingbroke, you must be old,
## [57:00]
no grief, go with me, so we have trained a model guys, this is how it's responding, nice, nice, nice,
this is basically how you train, so yeah, these are some experiments you guys can try, I'm writing
some to-do's that you guys have to do, so you have trained your first model guys, that is how simple
it is to train a model, and that is what all these big companies are doing, just a very big scale,
so first thing, train this for more parameters, if you have a good device in, you know, better GPU,
use your local device, or see what collab can do, another thing, use different data, don't use this
## [57:30]
Shakespeare data guys, make your own data, and for that, what I have is, go to Hakirath
YT channel, scrape the transcripts of the last few videos, clean, goma, arrange, arrange them,
so you have to use a different data, the data, one example can be, go to the Hakirath channel,
## [58:00]
click the last 20, 30 videos, get transcripts from them, arrange them in the manner you want,
and then train it, increase the number of parameters, change a lot of settings you want,
tinker with it, see how different settings affect different results, but yeah, the main idea is,
you have to train a model, on a different data set, I also mentioned a to-do, right,
I forgot what it was, let me check, yeah, use and implement BPE, if you want,
else you can just go to character level organization, or whatever you want, you can use different
libraries, but yeah, these are some to-dos that you have to do, can we train it to predict,
## [58:30]
whatever, just curious, I mean, you won't be able to see no direct impact, but if you see,
as I trained on Shakespeare, I was able to see that, okay, it learned the structure, it is somehow,
basically making a rhyme, right, if you train on Hakirath channel, you will see that, okay,
it's starting to talk like Hakirath, I can be Hakirath, you can be Hakirath, right, or something like
that, choose your favorite creator, get transcripts of him, train your model on that, that will be the
to-dos, a list of to-dos you guys have to do, for this, after this class, so you get better at
these things, how to do transcripts and arrange, basically, take the YouTube link, go search,
how to download the transcripts or captions for that, see how the data looks like, clean it up,
if you want, if not, just use that data exactly, cool, cool, cool, do you understand everything,
## [59:00]
let me do a quick poll, benefits or purpose of temperature, it allows you to choose things that
might not be in, you know, so basically what, you know, understand, right, LLM give you at last a list
of probability that, okay, 70% chance this would come next, 70%, 80% chance, 2% chance this would come
next, great, 98% of people do understand, great, fun, fun, fun, right, what is best temperature for coding task, I mean, depends,
most people use deterministic because they want this, they want the model to give it the same output for
the same prompt again and again, but yeah, 0.3, 0.5 works, great, not too creative, not too deterministic,
choose this stuff very precisely, we want temperature to basically allow variability, allow creativity,
## [59:30]
allow variability, allow creativity if you want, how coding models are trained, same, the data is coding,
first of all, a single model is trained, right, so imagine GPT-5 and GPT-5 coding are two models,
first of all, GPT-5 is trained as a whole model, and then a small set of data is made,
which is very coding precise and only content coding examples, and then GPT-5 coding model is fine-tuned on that data,
and that is how coding models are made, yeah, it is exactly, predict things, but with next top 10
priorities, that's exactly what happens, where to get different data sets to train, hugging face is
one place you can find a lot of data sets, so hugging face, so in here you can search for different
## [60:00]
data sets, right, you go to data sets, there's a lot of it, but right now I would ask you guys to
not use them, but to generate your own data, either from your favorite theater's video or your own
transcripts if you want, and all of that, yeah, Kegel data sets, hugging face data sets, same thing,
yeah, three parameter model at least understood what the structure is, and started responding in
speakers way, right, that, okay, first speaker, then some lines, second speaker, then some lines,
## [60:30]
we can save your classes, yeah, same, anything, you can generate data,
for the coding things, did human clear the data and train chat GPT, this question, yeah, most,
yeah, definitely, first of all, the general model is trained, and then all these specific niches are
then added that, okay, first of all, let's make it a chat board, so we give it a template,
that, okay, this is how you respond to user query, and fine tune on that, that is the first step,
and that is how a model is made into, you know, chat board, that, okay, for whatever the user
answer, you answer that, and in this manner, you answer, in this manner, you answer, and they add
a lot of restrictions in there, right, that, okay, don't answer this question, don't answer these
types of questions, and all of that, that is what happened, reasoning models also trained like
## [61:00]
this, reasoning, no, first of all, a general model is trained, reasoning models comes in the post
training, right, after a model is trained, you take that model, and take it through the whole
reinforcement learning path, we'll see that, a bit of it in the next class at start of like 15 minutes,
then that, but basically, you take the already trained model, right now, we have a model that
is already trained, we take it, then we do some reinforcement learning with it,
so basically, that is tool goal, so we, again, we teach it tool goals that, okay, whenever this,
## [61:30]
let me, you know, go back to, so whenever you see this extract goal, extract pdf,
this is, there's a tool goal of extracting pdf, so a model will generate something like this,
and when it generates something like this, this is basically how you call a function, right,
so a function will be called, and then the output of the function will then be appended to the
context output of the tool goal,
how we'll keep context of long chat details, no, there's no db in such thing,
oh, you are asking in a chat like chat, yeah, yeah, yeah, can we use cloud code CLI to train model,
## [62:00]
yeah, you can ask it to write the code for some, and basically ask it to scrape data if you want,
that, okay, I have these videos, can you get me scripts or transcripts of this,
for AI we store the data in form of vector embeddings, in most cases, yeah,
cool, any other questions before we end this class, good, it was a short class,
we did, we basically combine everything we have learned and put them up in code,
first of all, let me do a quick poll,
in this temperature, no, temperature is a hyper parameter that you can set,
## [62:30]
no, no, no class night at the night, this was the class of the night,
so if we have trained LLM like GPT, we just need that vector embedded db for better, no,
you would need the weights of that model, this, the weights are not vector embedding, right, in a way,
in a way they are, but yeah, they are stored somewhere, if you go, go those weights, then yeah,
you have GPT, so if you download a model, that's what you are downloading, but if I don't provide them,
we have a default value for it, vector embedding can only use with drag, yeah,
## [63:00]
yeah, I'll share these slides after this class, cool, cool, cool, we can train it, yeah, train
it more, for more parameters, increase the parameter size, definitely don't train it for 3 million,
you have more time, I just said, you know, 10 minutes to train, you can train it for 30 minutes,
40 minutes, 10 hours, 2 hours, however much you want, but yeah, yeah, if you, if you increase the
temperature to very high value, it will, just look at the formula, and I don't understand what is it
doing, I'm not telling the answer, look at the formula, where the temperature comes first,
and then see what it is doing, cool, with that, yeah, so we have softmax talked about
it, in the code as well, you can see, but yeah, with that, we'll end this class, I'll see you guys
in the next week, the next class, but yeah, bye-bye, see you guys, hope you had a fun class,
## [63:30]
but yeah, completely to do's, bye-bye, that's the assignment, you guys have been asking for
a segment for a long time, bye-bye, see you.
