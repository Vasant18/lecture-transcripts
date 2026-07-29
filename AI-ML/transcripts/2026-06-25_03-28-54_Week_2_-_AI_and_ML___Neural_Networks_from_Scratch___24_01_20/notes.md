# Week 2 - AI&ML Neural Networks from Scratch

## [00:00]
Thank you.
## [00:30]
Hello? Hello? Can you guys hear me? Can you guys see me? Can you give me a thumbs up?
Is the audio good? Cool. Cool. So we'll start, let me start recording once. So we'll be continuing
with the, I think previously we walked over. Oh yeah. Let me go to the chats first. Yep.
So in the last class, we basically went through the whole course of AI, how it evolved, what
## [01:00]
things got better and all those things. Today we'll be discussing more about deep learning
basics and basically how do you build a neural network. And we'll also discuss why the earlier
methods fail and when people first tried neural networks, why they didn't work out. So I think
with this we'll just start, I'll share my screen and then we can continue. Can you guys see
my screen? Let me do a quick poll. Cool. So yeah, I've put here a basic visualization of
## [01:30]
what a neural net look like. It's basically, we have these something, you know, the circles
you can see, these are basically called neuron. We'll see them, but they are, and these are
the different connections they make with the different layer. And the vertical thing you
think like, if you think these four things are in a stack and the stack is called a layer.
So this has, you can call this layer one, layer two, layer three, basically we call this first
one the input layer and the last one the output layer. And the middle ones between the input
and output layer are called hidden layers. And these basically contains most of the neurons.
So this is this round thing or the circle, which you see is basically parameters. So when you
## [02:00]
hear that ZCPT has a trillion parameters or 14 parameters, this is the parameters we're
talking about. And these are basically called neurons. Are we clear with this? I think today's
class will be a lot of balls because it might be a bit of, you know,
Thank you.
## [02:30]
Thank you.
## [03:00]
Sorry guys, there was a bit of internet, yeah, what's happening?
## [03:30]
Let me do a quick poll.
Oh yeah, I'll share my screen again and then we can go again all the things I previously
talked about.
Before that, let me do just a quick poll.
I opened up the chat.
Can you guys see me?
Can you guys hear me once again?
## [04:00]
Sounds good.
Yeah, I think we're back up.
Sorry for the, but yeah, the interconnection seems weak.
But yeah, I'll turn off the chat and speak once again.
So yeah, basically this is what a neural network architecture looks like.
These circle things which you see are called as neurons or parameters.
So when you hear that chat GPT has 4 trillion parameters, oh sorry, 1 trillion parameters,
500 trillion parameters.
These are the parameters we are talking about and basically we say them neurons or you can
call them parameters or anything.
But these are basically the smallest unit in neural network architecture or chat GPT, which
## [04:30]
are called neurons or parameters.
There are different connections between these.
We'll see how a neuron or a parameter works with these different connections and how all
those things happen.
Before that, I'll just, yeah, one more thing to mention here.
The first thing, like the four circles, circular stacks you see, we call them layer 1, then
we call this layer 2, and we call this layer 3.
So basically, yeah, these vertical things you see are called layers.
The first one is basically called the input layer because this is where everything starts
from and we pass all the inputs from here.
The second, the last one is called as the output layer.
Same reason because all the outputs we get from this layer has the output layer.
The layers in between the input layer and output layer are all called as hidden
layer.
In this one, we only have one, but it can be n numbers of, you know, layers and all of
## [05:00]
them are called hidden layers.
Most of the neural network architecture is made up of these different hidden layers.
And yeah, a lot more neurons than what we have here.
This is basically, this is a simple one layer, one hidden layer neural network.
And yeah, we'll see what this neuron contains.
You might see some inputs, leads and activation functions.
We'll go through everything.
What are different activation functions?
What is the loss function?
How do we calculate loss?
How do machine learns, et cetera?
Are we good till here?
Let me open a quick poll.
Relaunch poll and here we go.
Cool.
Yeah, nothing much, just an overall idea of what.
## [05:30]
I got a message just, you guys can see my screen, right?
I'm sharing something.
Can you guys see it?
Yeah, it looks good.
Might be for Mikey, but yeah.
Everything looks good.
Why are the 11% people not able to see?
I think it might be something with the internet connection, if you guys can check.
Or I'll just reshare once and make sure it's okay for everything.
Stop sharing.
## [06:00]
I'll move this to two.
I'll share my screen again.
Go to the slides.
Redo the poll.
Yeah.
Everyone can see my screen, I guess.
All good?
Great.
Yeah, we'll start then.
So a quick recap of what we did in the last class.
We went from traditional learning to machine learning.
Basically, we tried different approaches.
We started with rule-based learning that we define different if-else rules,
that if the temperature is above this negative of Celsius,
turn on the AC, turn off the AC,
## [06:30]
a lot of systems which were not actually machine learning,
but simply they were just following some patterns which the human defined.
Then we discovered how we went on to machine learning
and what all the different architectures came before Transformer.
So not get very deep into this.
But basically, we found that machine learning is basically finding patterns in data.
Us humans also do that.
We do it very fast in machines in many cases.
But machines are not too good to find very minute or you can say very small patterns.
So that's why a lot of, you might have heard, HFT and Quants
uses traditional machine learning to find these patterns
which are happening in the stock markets or whatever else.
This can apply to every field how an automation industry can compile their data
## [07:00]
and see what different patterns are happening up there.
So they can basically understand that,
oh, if I did this in the spring season or if I did this in the summer season,
my sales boosted or if I bought that stock here,
my profit doubled or rippled, etc.
So these are the patterns which gives us some advantage
and machines are really good at predicting it.
But before they were not, we saw that how we evolved over time.
And Transformer is again one of those.
We give it a lot of, you know, big chunk of internet,
all the text form images and video.
And it basically tries to understand what the different semantics of it is,
what's the different grammar it's using and all that stuff.
And basically understands the data that if I'm, you know,
talking about a subject, then I should remember to use,
## [07:30]
yeah, whatever nouns and verbs apply for him or her and all those things.
So these are the different patterns Transformer try to understand
from all the data we have given it.
Today we'll see what actually is the architecture behind this
and what is deep learning's basic, like what is learning rate,
what is loss function, what is backpropagation.
A quick recap, or I would say not a recap, but a quick note here.
We might not go into the very details of backpropagation today,
but if I see that, yeah, most of people do need the mathematics behind it
or the, you know, calculus, which is basically partial differentiation,
if I say, then I'll try to do it in the next class.
But today we'll just keep it, you know, clear for everyone
## [08:00]
to basically understand from the intuition of what backpropagation is.
But if we need to do the maths, we'll do it.
It's not very hard.
It's just that you might, yeah, just brush up your,
not even brush up, just look at what differentiation is
and we'll continue building that up from, if needed, in the next class.
It's not really needed, because if you get the intuition,
then it's very clear.
Cool, so do we understand what we did in the previous class
and what's the agenda for today?
Basically, seeing what goes behind building these neural networks
and what are the different things, what are the different functions,
what does the neural do and all that things.
With that, we'll start.
And before that, let's just do a quick poll
to see if everyone's up to the point.
Great.
## [08:30]
So we understand that machines do need to learn or understand,
you know, the data and find patterns in it.
So if I ask you this,
this is the simplest prediction problem I was able to come up with.
So neural networks do this.
Let's try to do, you know, let's, as humans, try to do it.
Imagine you are a real estate agent or a broker or anything.
And these are the prices you get.
You get a list in which it's listed that a thousand square feet house
is priced at $200, a $1,500 is priced at $300,
a $2,000 is priced at $400.
Now, if I ask you what's the price of a house,
which is, you know, 2,500 square feet,
will you be able to answer that?
## [09:00]
Let me open the chat and see if you were able to answer that.
The chat is open.
Okay.
Yeah.
Basically, what would be the price of this 2,500 square feet house
if the above, you know, data is given to you?
I don't see any chats.
It might be a bit slow.
Great idea.
I see a lot of 500Ks.
Great idea.
So you were able to kind of understand what's happening here, right?
Roughly a square feet is priced at $200.
And with that, you were able to understand,
## [09:30]
oh, if the price of a single square feet is $200,
which you were able to, you know, decode
by looking at the price of a thousand square feet house,
you can easily find the price of a 3,000, 4,000, 5,000 square feet house.
Cool.
This is basically what machines do.
This is what basically means understanding or, you know,
finding the pattern in the data.
So machine, okay, that's very clear.
You understand now what's a pattern in the data
and you were able to find it.
But how do we make machine,
you know, understand this kind of pattern
and based on, you know,
how do we do something mathematically?
So they basically, you know,
try to understand that,
oh, if the price of a thousand square feet house
is $200K or 200K rupees, whatever,
how would it be able to figure out
## [10:00]
the price of a 2,000, 3,000, 4,000 square feet house?
This is what we'll try to learn today.
And this is basically what machine learning is,
understanding the patterns and all.
Today we'll see how neural networks does it.
And basically it's the same thing which we discussed.
In the last class, we discussed how a machine learns.
Basically it predicts something,
then it gets a feedback
and based on the feedback,
it adjusts its parameters
and then give a new reading.
If that matches, then that's great.
If not, we try this process a million times,
you know, 100K times, whatever.
And until the point it understands the data,
hooray, you've got basically a machine
which understands your data
and is able to predict the next things.
That's basically the whole crux of machine learning.
So here, again, we have written
## [10:30]
training is simple,
iterative loop of guessing and correcting.
We start with a random guess.
So machine might have started with,
you know, the price of 2,000,
3,000 square feet house would be a million dollars.
It would get penalized.
Basically the feedback or the loss function or whatever,
it would hear back that, no, you are wrong.
That signal is enough for the machine
to, you know, retry this process.
Let's say the next time it lands at 800K,
which is still wrong,
the machine gets, yeah, penalized again,
get said that, oh, you are wrong again, try again.
It tries again, it says 650K again.
It will say you are still wrong,
but it will give it some feedback
that you are very close to the, you know, true value.
And we'll see how this closeness
or the actual loss function
is given to the neural networks or the architecture.
## [11:00]
But this is basically how it happens.
It starts with a random value
and gets adjusted based on how it, you know,
gives its first answer or, you know, initial feedback.
And based on that, iterative loops keeps on incoming
until it reaches the point that it understands
that a single square feet is based
or is equal to $200
and that's how it learns a pattern.
So it's basically four steps.
It starts with a guess.
We measure the error.
So basically we see if it's, you know,
it's at $1 million and the actual price is 500K.
So we see there's an error of 500K
and we give it back that you are off by 500K dollars.
So it gets a signal that, oh, I'm off by 500K dollars.
I predicted $1 million.
And if I'm off by 500K dollars,
my adjusted value or the correct value would be 500K.
## [11:30]
In the next case, it says 500K.
There's zero errors
and it has also adjusted the parameters in the previous one.
So it repeated the whole process.
These are basically the four steps of how a machine learned.
Do we get that?
Let me go with ball.
Not really.
80% is, yeah, I'll go through it.
So we basically, we understand, right?
What's the problem?
It's simply have to predict like what's the square feet?
What's the price of this house given a square feet?
Us humans were able to predict it by just seeing at it.
That's okay.
If a thousand square feet house is priced at $200,
## [12:00]
we can easily figure out what is the price of one square feet.
And based on that information,
we can, you know, find information or amount of any house we want, right?
This is the same thing the machine has to do.
But machine is not as intelligent as us, let's say for now.
But what it can do is basically, let's say this is the first step.
Machine starts, we ask the machine or we ask the neural network
or the transformer or whatever architecture you can say.
We ask it, given these three points,
like the three points I gave you,
these same three points you give the machine as input.
And we ask it a question,
what would be the price of this 2,500 square feet house?
The machine might say something completely,
you know, different, like a million dollars.
We know it's wrong.
## [12:30]
So what we can do to teach machine is tell it that you are wrong.
How do we tell it?
We measure the error.
Let's say the machine said a million dollars,
but the actual price of the house is 500k.
So we know the error between these two is 500k dollars, right?
This is what the second step means.
We measure the error of machine.
Now we give it the feedback,
like, oh, you are wrong by 500k dollars.
The machine, after getting the feedback,
tries to adjust it.
How does it adjust it?
It knows that the, oh, the error of my reading is 500k.
And it knows that I predicted 1 million dollars.
So what could we, what could I do here?
What could the machine do here?
It's basically changed and again guess.
And this time it would guess, let's say, 500k dollars,
## [13:00]
which it can,
because we define the error very precisely
that you are off by 500k dollars
and you predicted 1 million dollars.
So the final thing would be 500k.
This time we again measure the error,
but this time it matches the, you know,
correct price and there's zero error.
And basically this is how a machine learned to predict.
It started off with something very random,
but as we gave it some signal,
as we gave it some feedback,
like, oh no, you are wrong.
You're off by this, you're off by that.
It started to learn.
For now, just forget this diagram.
We'll go through it.
But it's basically saying that we passed the input.
Here we get the predictions of the machine.
This is the true value,
which is basically the correct price.
Based on these two,
we give it a loss function,
which was our error,
which was 500k in our case.
## [13:30]
We pass it back to the inputs.
The whole thing gets readjusted.
And again, it gives us an output,
which was 500k this time.
And the true value was also 500k,
though, so the error was zero.
And this time the machine,
you know, learned it correctly
and was able to identify the prices of the houses.
Now, is it clear?
Let's do a poll again.
Very simple thing.
We are just starting with a random guess.
Give the machine some feedback.
And based on the feedback,
trying to readjust it.
We can do it a million times.
You know, it happens a million or a billion times,
but this is basically what happens.
Start with a random thing,
get some feedback.
Based on that feedback,
adjust yourself.
And then repeat.
If you see, this is actually how us humans learn too.
## [14:00]
If you think about how you started to learn math,
you might have started with,
you know, 2 plus 2 is equals to 5.
Your teacher said that you are wrong
and showed you what the real value of 2 plus 2 is,
which is 4.
And you understand that,
oh, it's not 5, it's 4.
Next time you might have,
you know, get the correct or got the right answer,
which is 2 plus 2 is 4.
Your teacher said that you are right.
And you adjusted based on the data
or the feedback you got earlier
that if I predicted 5 and that was wrong,
if I predict 4 and that is correct.
So I understand that 4 is correct
for the calculation 2 plus 2.
Cool?
And with this, yeah,
the very simple idea of this diagram
and what's happening here is basically
what's my prediction
## [14:30]
and what's the true value?
And based on this,
we calculate a low score.
And this low score is basically the feedback,
which is, in our case,
our teacher who's saying that,
no, 5 is correct.
5 is wrong.
The actual value is 4.
This is what the low score is
and we pass it back to the whole,
you know, architecture
and ask the architect to adjust yourself.
The answer is 4, not 5.
You gave it wrong the first time.
Now, the next time try to,
you know, not be wrong.
This is what basically is happening.
Is it clear?
Then we can move forward.
Wrong tab.
Final poll on the slide.
Okay.
Yeah, 95% is very great.
## [15:00]
Cool.
Now we'll dissect everything.
You see, this diagram might look a bit scary
or, you know, a hard to digest diagram,
but let's break it down step by step.
The first thing in this diagram
is basically the neuron,
which we talked about at first.
Like, this is the smallest thing
in the architecture,
which is a neuron or a parameter or anything.
The first thing I would say
is not to connect it with,
you know, the neuron in our brains
or the biological neuron.
It's basically a very simple mathematical function,
which does three things.
We'll see what these three things are.
But for now, just understand that
whenever we call,
whenever we talk about neuron or parameter,
## [15:30]
it is basically just a mathematical function,
which you can call like addition.
Like, you know,
sum is a mathematical function,
subtraction is a mathematical function,
integration, differentiation.
All of these are a mathematical function.
Same way,
we understand that neuron
is a mathematical function, right?
This is the only thing
you need to understand at this stage.
Now, what do,
or basically,
what is the,
oh,
what is the mathematical function
actually doing?
Now we have to understand that.
If you look at here,
we have three things.
So neurons do exactly three things.
First of all,
it takes the input,
whatever the input is,
you know,
it can be anything random at start
and over the time it gets adjusted.
But let's say,
initially it's random.
## [16:00]
For our case,
in the house data
or the problem we did earlier,
it was the square feet size of house.
So that is the input for the data
or input for the neuron.
The second thing it do
is basically multiply it by the weights.
You might have heard that,
you know,
these,
chatGPD again has a lot of weights,
billions of weights,
Claude has a lot of billions of weights,
right?
What are these weights?
These weights are the things
the neurons actually learn
and change, right?
Because the input is always
going to stay the same.
What's going to change
is these weights.
Weights are defined by,
or, you know,
referred to by a word which is W.
In here,
you can see we have
X1,
X2,
X3,
Xm,
up to M,
which are the different neurons,
like first neuron,
## [16:30]
second neuron,
third neuron,
fourth neuron.
W1,
W2,
W3 are the weights for these neurons,
like W1 is the weight for X1,
W2 is the weight for X2,
W3 is the weight for X3,
as simple as that.
So we understand that
neurons do,
first of all,
the neurons take an input.
Second,
it multiplies the input by the weights.
What are weights?
Weights are something
that neuron has control over
and can change after,
you know,
getting the loss back,
but it's something
which can start off
as random thing,
while the input is something
we pass it.
In our case,
that was the square feet
size of the house.
The third thing,
which you might,
you can,
for now,
we can just skip over it,
is basically an activation function.
So in the diagram,
if you see,
we have three inputs,
which were,
yeah,
three neurons,
which all will have inputs
## [17:00]
like 1,000,
2,000,
3,000 square feet of houses.
The second thing you see
is it weights,
weights one,
weight two,
weight three.
What's happening here is
X1 is multiplying
with weight one,
X2 is multiplying
with weight two,
we add an,
or we basically bring
an activation function.
For now,
just forget what I've said,
like what's an activation function,
we'll see what an activation function is,
but for now,
just treat it as something,
you know,
something you don't know about,
but we do in neural networks.
I think in the next four or five slides,
we'll see what this activation function
actually do,
but for now,
## [17:30]
just skip it.
So for now,
we understand that we take inputs
in a neuron,
multiply them with the weights
and sum all of them,
and we give an output.
In between of the output
and the summation,
we have an activation function,
which is something,
you know,
which something deals
with non-linearity,
but for now,
we don't think about
activation function much,
but just that,
that we,
but just try to understand
that neuron is basically
a very simple mathematical function,
first of all,
not a biological neuron.
It firstly takes inputs,
multiplies by the weights
and sum all of them.
Do we get this idea?
A quick poll.
## [18:00]
85%,
okay.
Cool.
Once again,
we'll go for everyone.
So just,
so just that it's clear.
Very simple idea.
You know that sum,
which is basically plus
is a mathematical function.
What it does,
it basically takes two inputs
a and b
and returns us an output,
which is the sum of both
a and b,
which is a plus b.
Similarly,
minus or divisions,
multiplication,
all of these are mathematical function.
Same way,
neuron is a mathematical function,
which will do something
of the same sort.
It will take some inputs,
like the summation function
takes a and b as input.
Then neural network
might take anything as input,
like house sizes,
or if you're working
on some different problem,
## [18:30]
like stock market,
you can take inputs
of stock prices,
et cetera.
For now,
in our case,
we went or we discussed
the problem of,
you know,
the house size
and the price of the house.
Same way,
the inputs for this neuron
would be house sizes.
It can be different
for different cases.
We get that.
It's similar to every
other mathematical function.
We, first of all,
pass it as an input,
right?
The second thing
which is happening here
is neurons have something
called weights attached to them.
These weights are the things
which get changed.
So remember in the last slide,
I said that when you get
a feedback from your teacher,
you try to adjust
something in your brain
that, okay,
the answer for 2 plus 2
is not 5,
but it's 4.
The same thing is happening here,
but you cannot directly
## [19:00]
change the inputs, right?
We cannot change the inputs
for x1, x2
or the neuron, right?
What we can change
is the weights.
These weights are the things
that get changed
and actually change
the whole thing.
So second thing
in the neuron we have
is weights
and these weights
are basically the things
that will change after
as we learn
or as we continue
the process of learning
after getting
the different feedbacks.
What happens after them
is we sum all of them
like let's say
the neuron one
has input of 1000
and the weight was 0.1
so we multiplied
both of these.
We got 100
and then, yeah,
same for the second layer,
same for the third neuron,
same for the fourth neuron
and basically we sum them off.
So the first step
if you look here
is passing the inputs
to the neuron.
The second step
is basically weights
and summation
## [19:30]
basically the weights
if I give you
an intuition of it
weights are basically
saying that
how much of an importance
or how much importance
should I give to this input
or to this input
or whatever
to this neuron, right?
So basically
it's an important score.
If let's say
it's basically
between 0 and 1
so if it's close to 1
it's basically mean that
oh, I have to give it
very important
this is a very important neuron
or very important input
I do have to pay
a lot of attention to it.
If it's close to 0
like 0.1, 0.2
then it simply means
that I can ignore that
this is something
you know, false
or I don't really care about it.
So you understand
that weight
is an important score
either a weight tells
that something is important
## [20:00]
or something is not important
or that we can ignore it.
This is simply
what weight is doing
and after that
a simple sum of all these
because we have different neurons
like three neurons
and they have three weights
if we multiply them
and then sum them
this is basically
what we're getting
and that's what our output is
basically we do
one more thing
which is activation function
but for now
let's not talk about that
it's basically
just taking the inputs
weights are something
you know
which tells us
the importance
of this particular input
or particular neuron
and we multiply them
and sum of them
that's what a neuron do
a simple mathematical function
that takes your input
multiplies them by weight
and gives you an output
by summing them all.
Now do we get it?
## [20:30]
Great
cool
90%
I think that helped
we'll see what activation function is
but for now
don't worry about it
cool
now let's see
what's really happening inside
and we'll see different terms
of weights
and what's happening in there
so you'll see a diagram
we have the inputs
which are again our house sizes
we have some weights
attached to them
like w1, w2, w3
and then we have the summation thing
and then we have the activation thing
and then we have our final output
which the machine predicts
so let's see
what's the mathematical formula
behind a neuron
so in here if you see
w which I told you
is the weights
x is the input
## [21:00]
b is something
which is you know
known as bias
it is something to you know
not limit
and basically increase
the chances of learning
but for now
it's ignored
we really don't care about it
you really don't have to
understand it that much
you can basically ignore it off
and just understand
what the mathematical form
of neuron looks like
so basically we have a weight
we have the input
we multiply them
and we sum them
this is the sign of sum
if you guys remember it
from your previous classes
in school
basically that's what
a neuron is
if you can see
how do we get an output
of a neuron
we multiply the input
by the weights
sum them
do activation function
and then we get the output
for now even you know
drop this activation
neuron is simply
## [21:30]
multiply your weights
multiply your inputs
sum all of them
this is my output
one extra thing
that's happening here
is the activation function
which basically tells us
that should I fire this
or should I not
you might have heard
that in our brains
different neurons get fired
when you know
different stuff happens
the same thing is
this activation function doing
should I fire or should I not
this is what it's controlling
but it has you know
a lot of significance
we'll see what the significance is
intuitively try to understand it
and basically I'll show you
yeah maybe a visualization
of what this activation function
is actually doing
and that way will be very clear
of what this whole thing is
but for now do we understand that
for getting an output
of a neural network
or any of a neural network
## [22:00]
or a neuron
we basically multiply the weights
with their inputs
some all of them
kind of do an activation function
around it
which tells us
should I fire or should I not
right
should I turn on
should I not
this is the whole thing
happening inside a neuron
do you get the mathematical form
of the neuron
let's see that
nothing extra I have said
just defined what we did
in the previous slide
into a much more
you know mathematical fashion
if you don't understand this
like it's the same thing
which we or which I explained
in the last slide
but as a mathematical function
like w is the weights
x is the input
if you multiply this
and sum them
and do an activation function
around them
that's basically what
a neuron is doing
so instead of telling you
## [22:30]
that you know
that in the last slide
like you know
first the summation
first the multiplication
happened
then the summation
happened
and then we get the output
this is the mathematical
way of saying
that exact thing
like
if I multiply the weights
which are the w
with the inputs
which are the x
and sum them
do activation function
around them
I get the output
it should be very clear
cool
moving on
now we reach the slide
of basically
why do we need
activation functions
or what are they really doing
let's try to understand this
with a very simple problem
it's known as
linearity problem
and it will teach you guys
or you know
give an intuition
of why these activation functions
are very important
## [23:00]
and basically
these activation functions
were the actual thing
which if you remember
were the reason
for the winter fall of the AI
everything stored
because of this
particular thing
was not available
you know
was not discovered
at that time
and just with this
addition of the simple thing
which you'll see
basically machine learning
skyrocketed
so let's see what this
you know
linearity problem is
so we have this layer 1
y is the output
for the layer 1
which is same
the last equation
weight multiplied the input
plus bias
layer 2 is again
weights multiplied with the input
again plus bias
if you see the input
for layer 1 is x
the input for layer 2 is y
the weight for layer 1 is w1
## [23:30]
the weight for layer 2 is w2
right
do we understand this equation
and do we understand that
this is the same thing
which we talked about
in the last two slides
great 90%
if not
just you know
you can look at it
look at what we did
in the previous slide
and yeah
same thing
weights is w
x is your input
it can be anything
but we multiply weights
and inputs
some of them
do an activation function
around them
that is basically
what a neuron output is
same thing is happening here
so for the layer 1
my output is y
I have my weight w1
I have my input x
## [24:00]
I multiply them
and I get my layer 1 output
layer 2
I have my output z
I multiply my weight 2
with input y
I get my output for layer 2
what
the next step was to
you know
sum them and combine them
so let's see what happens
if we sum them
so these two terms get added
and base 2
1 base 2 gets added
and we finally get
something like this
like w2 w1 x
plus w2 b1 plus b2
this is what's happening
look at the equation yourself
simple math equation
nothing I can explain to you
but this is the simplest thing
you guys can you know
understand yourself
I literally cannot help you
to digest what this equation
has done
but this is basically
combining the layer 1
and layer 2
so if you see that
what happened here
## [24:30]
if w2 and w1 is
let's say
now for now
w2 and w1 is now
called as w dash
w2 b1 plus b2
is called as v dash
so if I write this again
and you know
use these symbols
instead of w2 w1
what do I get
I get w dash x plus b
if you compare this
final equation we get
with the equation of layer 1
do you see any difference
first of all
I'm doing a poll for
do you see a difference
like if you combine
if you see the last equation
which is the simplified equation
and see the first equation
of layer 1 or layer 2
do you see any difference
no we don't see any difference
## [25:00]
very great
some people said
we do see a difference
but what they basically
mean by that
w dash is not equal
or exactly looking to w1
but that's very obvious
w is a weight
and we can you know
call it anything
w1, w2, w dash, w n, etc
but the very simple thing
you guys need to know
is w is called as weights
in the same
in the first thing
what's happening is
we are multiplying the w1
with x
we are multiplying weights
with inputs
what's in the final equation
we are multiplying weights
with the equation
and adding a bias
in both the equations
the same thing is happening
we are multiplying the weights
## [25:30]
by their inputs
and adding a bias
we are multiplying the weights
by the inputs
and adding a bias
both of these things
are happening
so now do you see
so now are you able
to understand
that there are no difference
between these two equations
very simple thing
very simple mathematical thing
a 10th class thing
8th, 7th class thing
might be
but yeah
very simple thing happening here
layer 1, layer 2
and the final
all look same
what happened here
if you remember
there was something
we had named
as activation function
which I asked you guys
to ignore for now
that's the exact problems
happening here
we know that
what's happening
for layer 1
is the exact thing
## [26:00]
happening for the final answer
we got
and this is basically
the linearity problem
if we do not have anything
you know
kind of non-linear here
everything will be same
so this is
this is just two layers
and for the two layers
we again collapse
to the output
of a single layer
right
that's basically what happened
initially we had two layers
but after we did our
mathematical function of neuron
we came back to a single equation
which defines our layer 1
so we basically converted
two layers into one
imagine now
if you build a neural network
like this
with thousands of different layers
what would happen
all of them would collapse
to single layer
right
the same thing would happen
in the thousand layer case
this w dash
would be w thousand
into w99
## [26:30]
999
into w998
into w997
to w1
right
that's what would happen
and base would again be
w n b n
plus w n minus 1
b n minus 1
etc
even for a million layers
it would be same
and collapse to the exact
single layer
that's what's happening
and this is what the
linearity problem is
it doesn't matter
how many layers do you get
if you are just doing
you know a linear thing here
which is basically
adding these two layers
the same thing is going to happen
do you understand that
nothing exceptional
I have shared here
basic
10th class thing
do we get this
85%
88
close to 90
## [27:00]
but not 90
again
I mean
yeah
I cannot really explain
you guys
what this simple
mathematical equation is
but
let's just see again
we know that
what our neuron do
is basically
multiply the weights
by an input
that's what right
so what layer 1
is doing
it's multiplying
its weights
with an input
what layer 2
is doing
it's multiplying
its weight
its weight
by another input
now the next step
in the neural neuron
is
it basically sums them
right
so again
that is happening
it's combining them
and it gave us
something like this
where w' defines
w2 into w1
and v' defines
whatever it is
right
what is the
if you guys can see
closely
that this equation
and this equation
## [27:30]
are exact same equations
they're multiplying
a weight
with an input
and adding a bias
in both these things
the same thing is happening
so what is the meaning
of you know
using two layers
instead of one
why do we even
need to use these two things
if the output is gonna
be same to the first thing
that's happening here
right
that's what the problem is
so imagine
instead of two layers
here would be a thousand layers
or a million layers
it would again
come back to the same equation
where it would be an input
multiplying by a weight
and plus we are adding a bias
to it
that would happen
right
this would
this is what would happen
if there were thousand layers
ten thousand layers
etc etc
this is the problem
it doesn't matter
how many layers you add
unless you are doing something
## [28:00]
basically we are
basically summing them up
and that is not enough
for a machine to learn
why
because
different layers
are you know
collapsing to a single
it doesn't matter how much
if all you are gonna do
is this summation
then the result
is not gonna change
and the output
is always gonna be same
to what a single layer
was doing
now do we get it
reload the pole
oh cool
93
that's great
so we understand
the linearity problem
that if we are just
doing something linear
which is you know
multiplying and adding
multiplying and adding
nothing is gonna happen
## [28:30]
all the things are gonna
look the same
great
first step is very clear
now if we go back
to the diagram of neuron
it does one more thing
right
it multiplies the weights
it does something
it does one little extra
thing which is known
as activation function
basically whatever we get
as the output here
we pass it to this function
and this function
finally give us the
you know
the correct output
what
okay so we understand
this linearity problem
right
I am saying that
the solution for this
linearity problem
is using an activation
function
right
that is what we're
gonna use
if we just use a
single activation function
or you know
use the activation function
## [29:00]
as an output
like if we wrap this
z which was the final output
with an activation function
we might solve this problem
right
are we clear on this
that we know the problem
we know the solution
now we'll see
how this solution
is gonna be applied
and how is that gonna be helpful
do we understand that
great
so we know the problem
we know the solution
now let's see
activation function
basically adds bands
if you see here
what we are doing
is we are basically
taking a number a
taking another number b
which is our weight
and input
multiplying them
## [29:30]
and basically that's it
we are done
if you think about it
that's not how
you know
a big machine learning
or a big neural network
architecture is gonna train
why
because there are no bands
what do I mean by bands
great thing
if we look at this thing
are you guys able to see
my screen and a diagram
with blue and red things
can you guys see it
great
so if I ask you guys
to draw a straight line
which should
basically you have to draw
a straight line
and with that straight line
you have to you know
separate these red and blue
## [30:00]
can you guys do that
the question is
or the thing that I'm asking you is
you can only draw straight lines
with no bands
right
only straight line
can you guys differentiate
or you know
separate these
with a single line
yes or no
for the people who are saying
yes
I don't know how you can
but if you can
go on
maybe you can
maybe you are
Einstein or something
because I cannot
80% of the people here
cannot
but you guys can
so that's something
very different happening here
but again
the question is
can you draw a single
straight line
to separate red from blue
basically if you guys
## [30:30]
okay let me draw here
that would give
might give some more clarity
so what I'm asking you
is to basically draw
straight line
no bending
no corners
what you guys might think
that I can draw this
and this separates blue from red
but this is not a straight line
a straight line
is not looking like this
right
a straight line is this
did it clear
or did it separate
red and blue
no
it did not right
if I draw a straight line
like this
did it separate
no
if I draw a straight line
like this
did it separate
no
this is the idea
or this is the thing
I'm trying to tell you
that a straight line
cannot separate these things
but a line with bends can
## [31:00]
this line has some bends
and it can separate
these things
do we get that
let me just clear the drawing
and relaunch the pole
so do we get that
the single straight line
cannot
you know
separate these
red and blue
do we get that
very great
now 95% people do get it
very great
this is the same stuff
we want to do
this is basically
the bends
which I'm talking about here
this function
or the linearity problem
was the same thing
we can only draw a straight line
## [31:30]
to separate any two things
or the same example
I shared you guys
or showed you guys
the linearity problem
was trying to solve it
via single straight line
it is not possible
and that's why it was failing
but if we add this
activation function
which is basically
non-linearity
what do we mean by
non-linearity
basically nothing straight
right
not straight is non-linearity
so if we add
not straight to linearity
we solve the problem
we can now add bends
to our lines
and with these bends
we can basically
separate red and blue
do we get it
very very simple thing
the problem we had
was linearity problem
and what was that
we can only you know
draw straight line
in this example
to separate red and blue
were we able to do it
with a separate line
## [32:00]
no we already did a pole
for that
the non-linearity solution
or the activation function solution
what does it do
it basically adds bends
for us
it basically allows us
to you know
manipulate the state line
and you know
make it as we like
or however it solves
our problem
do we get it
very simple thing
great 95% people
do get it
big part of classes
happen right
in fact
activation function
what a thing
to digest
and if you guys
are able to understand
it intuitively
all things are very
good for you guys
so now we understand
that
what do this
activation function
do in the neuron
## [32:30]
it basically adds
non-linearity
what non-linearity
if I give you
the same problem statement
like separate the red and blue
with a single state line
we cannot separate them
but with a line
which we can you know
manipulate and add bends
anywhere we like
we do we can separate it
that's what activation function
allows us to do
it basically breaks the linearity
activation function
add bends to the math
preventing layers
from collapsing into each other
now how do we solve
the non-linearity
how did we solve
the non-linearity problem
if you see here
we were just combining
now we are doing
one more step in combining
we are you know
changing how it
you know
basically adding bends to it
and that changes output
for every layer
and now if the output
for every layer is different
## [33:00]
can they all be same
yes or no
a quick poll
now basically
the question is
previously in the linearity problem
we have different layers
but all of them
were doing the same thing
and they were collapsing
into one thing
now with activation function
every layer is doing
something different
because every layer
has to add bends
something some different place
so they will not do
the same stuff
so now will they collapse
into a single layer
yes or no
nice
90% people do
get the right answer
if not
repeat
I'll repeat the problem
one last time
the problem was
linearity problem
## [33:30]
that all we can do
is you know
multiply the weights
by the inputs
and sum them
the problem with that
was even if we had
you know
thousand layers
it will collapse
to a single layer
which would basically
translate to the same thing
that you have some inputs
you have some weights
you multiply them
and you get your output
that was the linearity problem
and that was you know
straight line
I was asking you
I should draw
to separate these things
we were not able
to separate it
using a single straight line
that's what
the non-linearity problem
was
the solution for it
is activation function
what do activation function
do again
basically add bends
now if you are adding
bends to a straight line
you will have to add
bends at different places
right
layer 1 might add bend
somewhere else
layer 2 might add bend
somewhere else
this all happens
## [34:00]
mathematically
but very great intuition
is basically adding bends
to separate those
red and blues
so now every layer
is doing one more thing
then you know
multiplication and summation
which is passing the final output
through an activation function
what this activation function
do is basically
allowing us
to manipulate the line
however we like
as to solve our problem
so now the output
for every layer
would be different
and if the output
for every layer
is different
can all the layers
be same
yes or no
you seem to not get it
let's do
## [34:30]
let's go back
to the diagram
so basically
this is the diagram
the problem
of non-linearity
is if I'm asking
you guys
to separate
these red and blue
things
via a single
straight line
can you guys
do that
yes or no
let's start
with a lot of
poles
I don't know
can you guys
do that
yes or no
a single
straight line
separate these
red and blue
no
10% people
are saying yes
try I don't
you cannot
the answer is
you cannot
a single
straight line
you cannot
different or
separate these
can you separate
it if you are
allowed to
manipulate line
## [35:00]
however
adding bands
adding corners
can you guys
do that
with that
I'll relaunch it
if you are
allowed to
bend it
can you guys
do it
100% of the
people do get it
okay
yeah
so you were
able to
basically understand
that
linearity
cannot solve
our problem
but non-linearity
can solve
our problem
what's solving
our problem
is non-linearity
what's setting
non-linearity
is activation
function
so basically
activation
functions
allows us
to bend
the line
however we
like
to basically
you know
solve the
problem
in our case
separate these
red and
blues
if our simple
neuron is
now allowed
to bend
the line
or bend
the final
## [35:30]
output
via activation
function
can it
solve this
problem
yes or
no
with the
addition
of activation
function
we are
no longer
linear
but now
we have
the power
of
bending
however
we
like
changing
however
we
like
can
we
solve
this
98%
that's
very
great
you
understand
non-linearity
you now
understand
why do we
need
activation
function
it basically
allows us
to change
however we
change the
stuff
however we
like
it basically
makes
every layer
different
so they
do not
collapse
into a
single
layer
and as
this
network
gets deep
a lot
of layers
a lot
of neurons
get added
this basically
## [36:00]
helps
big
big neural
networks
to change
and operate
in different
spaces
bend
for the
reason
that
a fall
of
AI
happened
in early
winters
or 1970s
winters
because
activation
function
was simply
not present
and was not
discovered
why was this
happening
but now
do we
understand
the problem
the solution
and why
do we need
activation
function
yes or
no
93%
is yes
94%
is yes
great
very great
## [36:30]
one more
step has
happened
let's move
ahead
these are
the different
activation
functions
we have
you know
it can be
sigmoid
it can be
10x
it can be
relo
it can be
a lot
of different
stuff
has
happened
it's
the same
thing
like
how we
discussed
you know
machine
learning
or AI
evolved
from
rule
based
to
rnns
to
transformer
this is
the same
thing
we had
first
started
with
sigmoid
which is
basically
0 and
between
0 and
1
le values
then we
added
10x
that's
0 and
1 is
too
restrictive
let's
do
minus
1
to
1
which
gave
it
some
more
space
then
it
had
some
problems
to
itself
then
we
came
## [37:00]
it
outputs
0
for
anything
that
is
positive
it
outputs
the
same
number
so
for
minus
2
it
will
give
0
for
plus
2
it
will
give
plus
2
do
you
understand
what
relu is
and what
relu looks
like
relu is
basically
rectified
linear
unit
do you
understand
relu
that
this
is
a
very
simple
function
and
was
able
to
give
us
a
breakthrough
that
for
negative
numbers
zero
it
out
for
positive
numbers
## [37:30]
it
basically
builds
on top
of
relu
that
you
know
rather
than
giving
it
actual
zero
we
can
you
know
give
it
between
minus
0.1
and
0
and
all
those
different
simplifications
or
advancement
happen
to
see
what
happened
with
a lot
of
basically
how
these
observations
are
made
they
run
a
million
of
millions
of
tests
on
the
relu
and
their
defined
activation
function
and
whichever
performs
better
becomes
the
new
industry
## [38:00]
but
a pole
might
not
hurt
here
great
95%
is
very
good
now
we
have
let's
go back
to
the
diagram
yeah
here
is
it
we
understand
these
circles
which
are
neurons
we
understand
that
we
pass
them
inputs
which
are
x1
and
x2
for
all
the
neurons
for
all
these
lines
we
have
different
weights
attached
to
them
we
understand
how
a
neuron
output
it
basically
## [38:30]
multiply
the
weights
by
the
inputs
pass
them
to
an
activation
function
to
a
non-linearity
and
give
its
final
output
the
final
output
is
prediction
of
the
model
which
is
here
do
we
understand
this
we
have
understood
this
and
all
the
polls
are
great
here
so
that
the
study
cap
are we
good
here
because
we
move
to
the
next
thing
great
94%
so
now
what's
the
next
thing
is
happening
you
see
something
green
which
is
true
values
here
and
we
have
the
prediction
of
machine
this
converges
to
loss
function
or
basically
loss
score
this
is
the
feedback
loop
getting
started
a
teacher
asked
## [39:00]
us
2
plus
2
I
gave
answer
is
5
teacher
said
no
you
are
wrong
the
right
answer
is
4
teacher
gave
us
the
correct
value
4
I
have
the
prediction
5
teacher
gave
me
the
feedback
that
no
you
are
wrong
the
answer
loss
do
we
understand
these
three
lines
I
will
go
through
again
loss
number
is
basically
telling
us
how
off
we
are
by
the
actual
value
in
my
case
or
in
our
case
the
actual
value
was
## [39:30]
4
but
I
said
5
so
I
was
wrong
and
I
was
off
by
1
what
we
have
to
do
how
we
improve
a
machine
is
making
sure
that
the
loss
get
slower
so
the
machine
can
you
know
predict
better
things
this
is
what
the
whole
goal
is
to
basically
you
know
minimize
the
loss
what
would
that
do
is
basically
increase
the
better
predictions
and
this
is
how
machine
learns
do
we
understand
this
simple
thing
that
low
score
is
basically
what
we
predicted
and
what
the
true
value
is
if
we
based
on
these
two
gets
a
low
score
we
have
to
just
minimize
it
over
the
all
the
iterations
we
do
do
we
understand
this
very
## [40:00]
simple
thing
89
percent
88
cool
89
percent
but
yeah
again
if I
go back
to the
same
example
or
the
same
image
our
machine
predicted
something
y
y
dash
which
is
you
know
here
in
yellow
color
the
true
value
is
y
based
on
these
two
values
we
get
a
low
score
for
the
example
again
the
same
example
teacher
asked
me
what
is
## [40:30]
1
because
you
are
off
by
1
I
get
a
signal
that
I
am
wrong
and
I
am
off
by
1
if
I
subtract
1
which
is
5
minus
4
is
4
so
now
I
am
on
the
correct
value
and
if
I
predict
4
this
time
it
would
match
the
true
value
and
there
will
be
no
low
score
do
we
get
it
what
is
the
low
score
what
is
the
example
basically
we
predict
something
based
on
the
prediction
we
compare
if
our
output
is
very
close
to
the
real
value
based
on
these
two
prediction
and
direct
value
we
get
a
low
score
this
low
score
tells
me
that
if
I'm
wrong
how
much
wrong
I
am
and
how
## [41:00]
much
do
I
need
to
adjust
do
you get
it
great
96%
this
is
what
close
function
is
it
is
a
single
number
which
tells
us
how
wrong
we
are
the
goal
is
to
you
know
minimize
the
lows
and
as
soon
as
you
know
try
to
reach
to
zero
we
have
a
machine
learning
model
which
has
learned
and
it
can
understand
the
data
and
predict
the
next
answer
for
us
what
I've
written
here
is
mean
squared
error
this
was
the
first
close
which
is
like
if
I
take
my
prediction
and
minus
the
target
## [41:30]
and
square
it
off
this
is
basically
how
I
get
a
low
score
and
this
low
score
tells
me
how
close
or
how
far
I
am
and
that
I
can
learn
or
not
if
you
see
the
example
here
let's
the
price
is
400K
the
machine
predicted
350K
right
and
the
error
is
50K
if
we
put
the
same
the
actual
value
is
400K
the
error
is
0
the
squared
error
is
also
0
so
I
understand
## [42:00]
that
oh
my
error
is
0
I
predict
the
correct
thing
and
that's
how
I
learned
something
do
we
get
this
example
do
you
get
this
very
simple
loss
function
which
is
just
squaring
the
error
very
tense
class
type
of
thing
nothing
big
happening
here
if
you
just
look
at
it
basically
machine
learning
or
whatever
the
training
loop
is
built
on
very
simple
things
but
yeah
you
just
need
to
understand
these
very
simple
you
know
base
layer
things
to
understand
what's
really
happening
in
good
90%
is
great
just for
a recap
loss
tells us
how
off
we
are
the
goal
for
the
whole
industry
of
machine
learning
or AI
is
to
lower
the
loss
as
much
## [42:30]
as
we
can
one
of
the
name
of
loss
function
is
mean
squared
error
where
we
subtract
the
prediction
from
the
target
square
it
off
multiply
the
number
of
whatever
the
mean
is
this
basically
has
three
upside
square
makes
all
error
positives
so
our
machine
can
see
if
we
are
off
by
a lot
or
if
you
are
not
off
by
a lot
it
will
close
to
0
and
far
from
0
based
on
this
if
we
see
again
this
the
value
the
predicted
value
of
a
machine
was
350
the
actual
value
was
400
k
it
got
this
squared
error
based
on
the
squared
error
the
machine
tried
to
readjust
it
that
oh
I'm
far
off
but
yeah
I'm
very
far
off
it
tries
to
you
know
on
the
next
turn
it
gave
let's
say
something
like
410
K
this
## [43:00]
time
the
actual
value
is
400
and
the
again
it
would
get
squared
and
it
would
be
like
10
million
the
machine
would
see
okay
I'm
still
wrong
but
I'm
closer
to
reaching
0
than
25
million
score
again
it
gives
a
prediction
of
400
k
this
time
it
matches
the
actual
value
and
the
error
is
0
and
the
machine
sees
that
oh
I'm
getting
a
zero
signal
from
the
error
that
means
I've
learned
something
clear
on
the
loss
function
thing
can
## [43:30]
how
we
can
move to
the
next
thing
okay
this
is
back
propagation
and
basically
we'll
try to
build
an
intuition
for
back
propagation
before
all
of
that
what
is
back
propagation
or
what
is
it
let
me
explain
it
this
is
the
layer
one
which
is
the
input
layer
we
have
the
hidden
layer
and
the
output
layer
and
we
get
the
final
output
and
we
get
the
## [44:00]
low
score
it
is
very
clear
and
it
is
something
which
we
have
done
up
till
now
we
get
the
loss
function
or
the
low
score
but
how
do
the
machine
know
which
weights
do
I
need
to
adjust
to
basically
get
the
correct
answer
this
is
what
back
propagation
tells
us
it
takes
the
loss
and
goes
back
through
the
whole
chain
of
things
like
it
goes
to
this
node
and
it
goes
to
all
back
to
input
nodes
and
try
to
understand
that
which
nodes
do
I
need
to
change
building
an
intuition
for
this
let's
start
with
a
very
simple
example
imagine
you
are
working
in
a
very
big
organization
right
and
there's
something
wrong
happened
let's
say
the
profit
went
down
the
CEO
ask
what
## [44:30]
do you
think
will
happen
what
would
happen
is
the
CEO
ask
let's
say
deputy
CEO
what
happened
wrong
the
deputy
CEO
would
ask
you
know
different
let's
say
10
managers
of
what
happened
wrong
why
are
the
profits
down
these
10
managers
each
of
them
you
know
have
10
employees
under
them
and
the
manager
would
ask
these
10
employees
what
went
wrong
these
employees
would
then
report
to
manager
the
manager
would
report
to
deputy
CEO
the
deputy
CEO
would
the
CEO
that
this
happened
wrong
the
employee
was
responsible
for
this
## [45:00]
which
back
propagation
is
doing
it
basically
telling
us
based
on
the
low
score
if
I
go
back
the
whole
chain
of
input
layer
hidden
layer
and
output
layer
which
is
the
most
responsible
weight
which
weight
do I need
to
change
which
neuron
do I need
to
change
to
achieve
that
actual value
it's
basically
a
chain
of
responsibility
the
prediction
was
wrong
which
specific
weights
are
responsible
for
this
error
this
is
the
question
back
propagation
asks
or
the
CEO
asks
to
the
deputy
CEO
the
deputy
CEO
then
ask
the
manager
and
then
the
employees
this
is
the
flow
the
error
tracks
backwards
## [45:30]
not
forward
right
so
from
CEO
to
deputy
CEO
to
managers
to
employees
it
flows
backwards
to
understand
what
happened
wrong
and
where
it
happened
wrong
this
is
the
same
thing
is
doing
very
good
it
understand
that
for
this
loss
employee
was
responsible
let's
change
him
same
thing
back
propagation
do
for
this
loss
neuron
3
weight
3
was
responsible
let's
you know
increase
or decrease
the
weight
of
neuron
3
do
we
get
the
idea
of
back
propagation
very
simple
thing
but
you
know
this
is
it
you
can
say
this
algorithm
back
propagation
is
responsible
for
machine
learning
very
crucial
nothing
can
beat
it
it
was
able
to
change
## [46:00]
the
industry
forever
and
it
can
be
GPT
it
can
be
a
cloud
everything
is
based
on
this
algorithm
which
is
basically
a
very
simple
thing
of
asking
question
and
finding
who
the
responsible
employee
or
the
neuron
wall
and
changing
or tuning
it
you know
from
zero
whatever
the
value
it
to
do
we
get
the
idea
of
web
propagation
93%
people
do get
it
in the
first
time
## [46:30]
that's
very
great
thank
you
guys
for
understanding
it
so
the
most
critical
part
of
machine
learning
or
AI
which
is
back
propagation
if
you
look
at
here
the
loss
travels
backward
it
goes
to
this
node
this
node
goes
back
to
three
different
nodes
these
individual
nodes
then
go
back
to
three
nodes
which
they
were
connected
to
and
this
is
how
the
whole
chain
of
blame
follows
backward
you
see
it
it's
going
backward
so
the
name
is
backward
what
was
## [47:00]
the
second
thing
we
understand
that
this
going
back
and
understanding
who's
wrong
is
called
backward
pass
while
you
know
predicting
the
answer
and
getting
the
low
score
is
known
as
forward
pass
the
neural
network
architecture
is
based
on
basically
these
two
things
forward
pass
and
backward
pass
same
thing
for
any
other
neural
network
architecture
two
things
happen
first
of all
forward
pass
happens
which
is
responsible
for
getting
the
prediction
value
from
neural
network
architecture
and
getting
## [47:30]
a
low
score
from
this
low
score
finding
which
way
to
change
which
layer
to
tune
this
loss
flows
backwards
via
the
algorithm
of
back
propagation
which
basically
finds
out
who
was
responsible
for
this
same
thing
as
the
CEO
finding
CEO
is
not
directly
interacting
to
the
employee
but
after
all
it
knows
that
oh
the
reason
for
my
profit
going
down
was
the
employee
number three because he did not do the work I assigned to him. Same way the loss understand that,
oh the weight of the neuron two was responsible for getting this output wrong, I would change him,
I would not do it to something else and that's how I'll make you know my architecture better and on
the next prediction I'll get some better value. Again I'll get a low score, again I'll do this
## [48:00]
forward backward pass, again I'll change something, again I'll do a forward pass and get an output,
again I'll do a backward pass and do this repetitive process. So now from all of these
things we understand back propagation and we understand backward and forward pass. Great,
do we understand both of these?
Very great, 93-94 percent people do understand it. Very great, we understand back propagation,
we understand loss function, we understand activation functions, we are almost, we are, yeah we understand
what a neural network architecture looks like. So if you, if I go back to the start and show you guys
## [48:30]
this diagram, you know this, it was looking you know hard to digest thing, we don't know what it was,
then we understood that oh neuron is just a mathematical function which does two things,
multiply sum and then an activation function, then we understood what is the need of activation function
which is basically non-linearity and allowing it to bend between spaces to basically do more complex
stuff than a single line can do. Then we understood what loss function is and how loss function is the
single most important number which will define, you know, decide with how much we are wrong and how
much do we need to improve on. Then we understand that backpropagation is the thing which takes the
## [49:00]
output from loss score and finds out who is responsible for this loss score to be so high or so
low and who do I need to change or who do I need to punish? Basically the CEO is asking who do I need to
change for this, you know, decrease in profit? Same thing as the loss asking the backpropagation that
who do I need to ask or who do I need to change? So we understand all these things in step by step.
Before moving to the next thing, are we clear until here?
Great. Nothing too big, nothing too scary. All the scary stuff is going on, I think. Yeah, we were able
## [49:30]
to understand everything intuitively without not getting, you know, into the lots of reservations in
math. We'll do it, we can do it, not necessary. No one is going to ask you that thing, but what they
might ask you is what's backpropagation? Do you understand it intuitively? What it is actually doing?
What are the, you know, what is activation function? Why did we even need activation functions? And you can give
them a correct answer with a solid unit example. Very great things happening. Now we get to something
known as linear learning rate. This is not a part of architecture, but a hyper parameter. What are
## [50:00]
hyper parameters? That is the first question. We understand that neuron and parameter are this
circular thing, which is a mathematical function and they do what we talked about. Learning rate is how
fast or how slow they do it. So let's say my learning rate, let's say for now the range of learning
rate is between 0 and 10. 10 means I, you know, move too fast. 0 means I do not move at all. 5 means I move in
between, right? The speed is between 10 and 0. This is what exact learning rate is. So if you
see, look at here, you see this, you know, very oddly folded shape. This is what a loss landscape
look like. What do I mean by loss landscape? This is what loss, you know, if we visualize loss for a
## [50:30]
neural network, this is what it looks like. A 2D projection of the loss. So you see, it's very high
somewhere, very low somewhere. This is what loss looks like if we try to visualize it. We are somewhere
here. Our goal is to, what was our goal for machine learning? We have to reach the lowest loss that is
possible. That might be somewhere in this valley, right? If we go at the bottom of this valley, we are at the
very bottom of this valley, which means we have the very lowest, lowest possible. And we want to be
there. That is the optimal position. That is the position I want to be in. If I want to make my
machine learning model, very good. Do we understand loss landscape and what it is? We'll go step by
step. Basically, loss landscape is something we try to visualize loss. How does loss look like for my
## [51:00]
whole architecture? And our goal is, you know, reaching the lowest possible position of that loss
landscape. Do we get it? 80%. Okay, let's look back.
Till here, we understand everything, right? What's the next thing? How do you, the next question I'm
asking you is, can we visualize loss? We can. This is what a loss look like. If I ask you what loss
looks like, you can say that, okay, loss looks like something, you know, a value of crests and troughs
or valley, yeah, valley kind of thing. This is what loss looks like. You might start off somewhere here.
## [51:30]
Let's say initial position of our machine learning model was at the top of the valley. What is our goal
with machine learning? We have to minimize the loss. How do we minimize the loss in this case? We can clearly see
that if we go to the bottom of this valley, we will be at the lowest possible loss score and we'll
basically have very optimal machine learning model. So, we understand that this is what loss looks
like. This is what loss landscape looks like. We might start off somewhere random at this loss
landscape, but our goal is to reach the minimum. And this minimum, how do we reach here? The machine,
the algorithm we talked about, which was backpropagation, tells us where to move and it basically
adjusts how to move. And that is how we're going to move. So, we understand three things: what a loss
## [52:00]
looks like, what loss landscape looks like. We want to reach the minimum. Why? Because the goal of
machine learning is to lower the score or lower the lower score as much as possible. And where would
it be lower? At the bottom of the valley. So, we get these two things. How do we get there? And
how do we, how will we be able to find out which direction to go, right? Who tells us that? The
backpropagation tells us because it's the same thing. The backpropagation is the deputy CEO. It
would tell the CEO that employee was responsible and he stays there. The CEO would go there and change
him. Same thing is happening here. It would say, backpropagation would tell us, you know,
that's what's happening and you will have to go in that direction to basically change your or improve the low
## [52:30]
score. The model would move and change it to, you know, move towards that direction, which is the bottom of the valley.
And we get a machine learning model, which is much better than our previous version. Do we get this?
Yes or no? Basically three things. What a loss, what loss landscape look like, what the goal is to
basically reach the minimum and which is what's helping us to find the direction is backpropagation.
So now you understand visually what loss landscape is, what do we want to achieve in, you know,
visually we want to reach the bottom and what is backpropagation helping is to finding the direction
which we want to go in. So now we understand these three things both, you know, in verbally or
mathematically as well as visually, right? Yes or no? 86, 88, almost there, almost there. But yeah,
## [53:00]
one last time we want, we understand everything till whatever has happened, activation function,
loss function, backpropagation, right? Now we want to understand what these looks,
what they do look like visually. This is what loss landscape look visually. Basically, it is a,
you know, it basically is a very old looking shape, but it tells us that if you are at this position,
you are at a very high loss and what do we want in machine learning is to minimize the loss.
## [53:30]
Because if we minimize the loss, our machine learning model would be able to predict,
you know, better things and correct things. So our goal is to minimize this.
Where do we have to move to minimize this? In this direction, right?
Let's say you are here. What our machine learning model want is to be at this position, right?
At the bottom of the valley because the loss is minimum here.
We can visually see that we have to move in that direction, but can our machine see it? No.
How would it go there? The backpropagation, which was the same chain of blame to find out who was
responsible and what do I need to change to basically improve my model? That would tell us that if you
move in that direction, if you move in that direction towards the minimum, towards the, you know,
## [54:00]
lowest possible low score, you would get to the correct value. You would get to the correct
position you need to be to basically update the correct things. Do we get it visually?
What a loss landscape look like? What the machine learning goal is visually to basically reach the
minima? How we are going to reach there? Which direction we are going to go in? Who's going to be
telling us that? It's backpropagation. Do we understand these three things?
It should be better than 88 this time. Let me clear the drawings. Turn this off. Relaunch the poll.
91, 92 percent. Very great. So you guys now understand? Great. You guys now understand the
## [54:30]
architecture verbally, mathematically and now visually too. So what is this graph or what is this thing I
put here? It is basically the learning rate. So if I go back to this example, like we were here,
we have to reach here. What can happen? Learning rate is basically telling us how fast to go there.
A high learning rate would might directly take us here. A slow learning rate would be like, okay,
step by step, step by step, step by step, step by step, step by step, step by step, step by step.
Might be very slow. A medium learning rate would be like, okay, one, two and three, we are at the minimum.
So basically this is what's happening. The first is too low. It is moving very slow in the minimum
## [55:00]
direction. The second is like moving at the medium speed, which is like, okay, okay. In three steps,
I'm here. What is the problem with very high? The very high one can, you know, completely be off.
In one step, it might be here. Now the machine learning or the back propagation algorithm would
tell us, oh no, you have to move in this direction, right? Let me change the color. Now at this point,
since we move too fast, the back propagation would tell us, oh no, you moved in the wrong direction.
You have to move here. So it would again take a big step and might be here. At this position again,
the back propagation tell us, no, you are far off again. You have to move in that direction. Again,
here, the model would basically take a very big step again, and it might be somewhere here.
## [55:30]
So you are seeing what the problem is with setting the learning rate too high. It would bounce off too
quickly in this value that, you know, it would take even long time to reach the minimum or it might
never reach the, you know, the minimum possible value because it is moving too fast. What is the
problem with setting the value learning rate too low? It is that it will take a lot of time, but it
will definitely get there. It would take like 20 steps, point, point, point, point, point to reach there.
But if we set the value to be, you know, in the middle of these, then it is very perfectly reaching,
right? One, two, and three, and three single steps, it would, three simple steps it would reach. So do we get the idea of what this thing is?
## [56:00]
What learning rate is? Learning rate is basically telling us, back propagation tells us which direction
to move in. Learning rate basically tells us how fast to move in that direction. Do we get it?
Yes or no? Nothing, nothing major. Like literally we understand back propagation,
we understand activation function, loss function, we understand loss landscape and all of them visually.
One thing which I've added recently is learning rate, which tells us how fast to move in that
direction which back propagation has told us. Too high bounce off very quickly, too slow moves very,
very, very, very slow and might take a long time. And we are not going to wait a long time for that thing to happen.
But if we just set the, you know, learning rate, correct, whatever the correct or right thing is,
## [56:30]
in our case, let's say between zero and ten, we set it to four or five, it would take very, you know,
medium kind of steps and reach the minimum fast. Do we understand this now? Let me clear the drawings,
close this, and we launch the poll. We understand all of these things visually. Now the only thing
learning rate is doing is asking, back propagation tells us which direction to move in. Learning rate
basically decides how fast or how slow to do. Great, 95, 96, great. You understand hyperparameter,
which is the first hyperparameter we talked about, learning rate, and it's basically the, yeah,
only hyperparameter you need to worry for now. There are a lot of different ones, but they get
## [57:00]
complicated. All of these hyperparameters are basically changes us human can make to that neural
network. If you look at it, we cannot make changes as a human to the way that is being changed,
right, because that is being changed by back propagation. But these hyperparameters are
something which us human can set, and that is bust, and that is their whole existence, right. Learning rate is
something we human can set that if I want to train my machine too slow, and we need, you know,
too optimistic or pessimistic that it is going to take very time, long time, or I can be, you know,
very optimistic that I would set it to 10, I know that in a single step it will reach the bottom,
it might not, you can see it is, you know, very zigzaggy. But as our, you know, as an individual,
I think, okay, let's not go too fast or too slow. Let's be in the between of these two, and we might
## [57:30]
reach the goal faster than both of these situations. Great. Do we get up till here, do we get everything,
loss function, activation function, neuron, loss landscape, all of them visually and learning rate.
Great.
Very nice. Yeah, this is again the same thing. If you want to understand how we are moving,
imagine you are on a, let's say, a very hilly landscape, same like our loss landscape,
## [58:00]
and I blindfold you, I ask you that you have to reach the bottom of the valley, how will you do?
You will basically feel under your feet that, okay,
if I'm being, you know, pushed by something or pushed by gravity towards this direction, whatever
the direction gravity pushes us, we know that that is the bottom direction and we move there.
So, and basically the steps we take, however fast or however slow we take them, that is our learning
rate. If we take very fast steps or very big steps, that is a very high learning rate. If we move very
slowly, you know, moving very little, little steps every time, that is very small learning rate. If we
do individual and walk casually, that is our, you know, optimal learning rate. The goal is to reach
the minima. What will tell us that which direction to move in is basically gravity this time. In the
## [58:30]
case of machine learning, it's bad progression. Do we get this intuition as well? Nothing too major.
Same thing repeating with a different intuition.
You don't get, it went down to 83. What's happening differently here, guys? We understood in the last
slide that our goal is to, you know, reach the bottom and how high and low and, you know,
the straight learning rates behave differently. One moves very slow, one bounces off randomly and one is,
you know, yeah, reaching there with the correct speed. What's happening in this slide is I'm
giving you a more better intuition, which let's say you are sitting, you are, you yourself are at
## [59:00]
such a landscape. Let's say you might be standing somewhere here. Let me, you know, draw again.
You might be standing somewhere here. You will feel by gravity that, you know, I'm pushed,
I'm being pushed to this direction or the force here in this direction is very high. I know that gravity,
you know, points to the bottom direction. So I'll simply move towards the direction and how fast or how slow
I move is basically the learning rate. This is what the whole idea of that next slide is,
is to basically give you a better intuition if you want. But yeah, we all, we already have
talked about that. So the same thing, you're blindfolded on a hilly landscape and I ask you to
## [59:30]
reach the bottom. You would simply just feel what the direction or what the gravity is feeling under
my, you know, feet and which slope. If you, if you, if you think about a valley, you might be
standing somewhere here and you'll, by your feet, you'll see where, in which direction the slope is.
And you simply move in that direction. Gravity also helps you to find out which direction you're being
pushed more to. And that is how you decide that, okay, this is the direction I want to go in.
That's the same thing. Backprocation is telling to a machine learning model. However fast,
how slow you go is basically the hyperparameter learning rate. Now do we get it? Same thing,
different intuition. Great. Now it's up to 95%. Very great.
## [60:00]
Cool. So now we have understood everything. We understand how the forward pass happen,
how the backward pass happen, how do we update the weights and basically move down the valley to reach
the minima. We understand all of these. So let's put them together and see how they are happening.
First of all, we give, we start with inputs, close them to our neural network of however long or how
small it can be. And that is known as forward pass. We have already talked about this. We get a
predicted value from our machine or our model. We have the, you know, correct value or the actual
answer. And based on these, we collect, we basically calculate the loss. That's the second step. Now,
## [60:30]
the third step happened, which is the backward pass or backpropagation. This basically tells us
which weight is responsible for this, you know, error or the loss. And it basically adjusts that weight.
That is the fourth step. Adjusting the weight based on gradient descent. Gradient descent is the same thing,
which we talked about in the last slide is which direction to move and how fast to move. And learning
rate basically tells us how fast to move. Gradient or basically the backpropagation tells us which
direction to move in and gradient descent is basically the whole algorithm. Gradient descent is basically
the name for backpropagation. The fourth step, forward pass, calculating the loss, backward pass and
updating the weights. What updating the weights actually means is moving down to the minima of the valley.
## [61:00]
Do we understand these whole things that we put them together? Nothing to major, nothing to
I've said, just repeated everything we've said or the class. Great. So you understand how training
happened. If you follow these same steps for, you know, a big chunk of internet text,
to pass it down to a neural network, which is very big, let's say 1 billion parameter, you calculate
the loss, you backpropagate through every these billion of parameters and find out which layer,
which neuron was responsible, which weight was responsible, tune them up, update it, do this a
million of times. Congratulations, you have made that CPT. Do we get this idea of training loop? Do we get
everything we have talked in the past or everything is clear, I suppose. Final poll before we talk about something else.
## [61:30]
Great, 93 is very great. I think, great class, learned a lot. But basically, yeah, this was something,
yeah, a major part of has happened. Yeah, same thing here. This is basically a very small neural network,
but if you, yeah, just increase the number of hidden layers, increase the number of neurons in each layer,
you would basically reach GPT-4. And what happens in GPT-4 is the same thing, forward pass,
passing the inputs, getting an output, calculating the loss, backpropagation, finding out who's
## [62:00]
responsible and what way to change and actually changing the weights. These four steps are basically
the whole crux of machine learning or AI or is responsible for every advancement we are saying.
So yeah, basically, yeah. Key takeaways are neural networks are simple neurons or simple mathematical
function that is doing three things. First of all, multiplication with their inputs and weights.
Second, we are summing them up. The third thing is activation function. We understand why do we need
activation functions to add non-reality. We also understand that training is a process of, you know,
adjusting and readjusting again and again. The loss course tells us how we are off and how the backpropagation
tells us which direction or which, you know, direction to move in the valley to basically reach a better
## [62:30]
place. And then we actually go back or, you know, travel in that direction with the learning rate,
which is how fast and how slow to move. And that is basically the whole crux of this class. Do we get
it? Do we understand the basic parts? Like what is the neuron? What is the need of activation function?
If I ask you, let's say you are in an interview, someone asks you, okay, and great, you are applying
for this role, but do you even know why do we need activation functions? A friend of mine was asked this
question, similar to this, why is it, what is the need of activation functions? With, you know, a bit more of,
some more, some, a little bit of different concept, but idea of it was the same. But do we get it?
Why? What is the need of activation function? Do we get what a loss function is? Do we see how a loss
## [63:00]
function can be visualized? Do we understand that in the visualization, we have to move to the minimum?
And what helps us to move when that minimum is backpropagation and learning rate?
Do we get all of these things? Do we get all of these things? Yes or no?
Great. 93% of the people do get it. Now we are almost done with, you know, the slides,
but yeah, I have to make a poll. Let's, let me make it.
## [63:30]
New poll. Can I edit it? Okay. Just a second guys, I'm just checking where to make a new poll.
I seem to not get it. But yeah, basically, yeah, we can do yes or no. Now we have two options. It's
basically to go over everything again and just make every, just make sure that everyone gets
## [64:00]
everything correctly. Well, the second option is basically see how this same thing is written in
code. The thing about code is you really do not have to care about the syntax for now, the Python,
if you don't know it, don't worry about it. AI is there to help you or, you know, basics,
you can understand. And I think web dev class, you're also seeing what a loop is or yeah, what a print
statement is, etc. So in here, you don't have to worry about the syntax if you're worrying about that. But yeah,
if you want to, we can discuss, you know, and get into the code. I've written a collab
notebook and I'll definitely share it after this class and you guys can work with it. But if not,
I can just go through it once and see everything in detail, what the code is written, what it's
actually doing. And then we'll, first of all, we'll write everything manually. And then we'll see
## [64:30]
there's a package named PyTorch, which will help us, you know, do most of the stuff we're doing
manually a bit more faster, a bit more precisely. So yes, if you want to see the code and, you know,
go through the code and know if we want to, you know, discuss the class again and go over the stuff again. So yes or no?
So cool. So let's get back to actually record. Cool. The problem is again, basically the diagram
which I showed you, right, the red and blue things, which we have to separate is basically the ZOR
problem. ZOR is basically an exclusive ZOR. If the inputs are different, the output is 1. If the inputs
## [65:00]
are same, the output is 0. This is the ZOR problem. These are the inputs we're going to pass the neural
network. And these are the outputs or the actual values we want from it. Do we get the question?
This was the, this is something more, the first AI Windows course because of this. We have already
seen what hidden layers are, what everything is. So we can basically start with, you know, coding
out stuff and seeing what different libraries we use. So do we get the problem of what the ZOR
problem is? Nothing to worry about the problem, but yeah, should we get started with the code?
Cool. So first of all, we are importing two things. One is NumPy and second is mat problem.
## [65:30]
NumPy is basically, okay. NumPy is basically a library which allows us to do mathematical stuff
in Python. Something like creating arrays and multiplying this matrix multiplication,
all those stuff related to matrices. There's a library named as NumPy, which helps us do it.
The second library we are using is matplotlib. By the name, it suggests that it is helping us to
plot things or, you know, visualize things. Do we get it? Do we get it? What NumPy is basically
dealing with matrices and multiplication and different functions of matrices. Matplotlib is something
we use to plot these different diagrams on graph. Do we get the, these two libraries we are using?
## [66:00]
Just the names and what they do. You don't have to actually understand them, but yeah.
Great. Cool. You might see this np.random.seed. Seed is basically something which we use to,
you know, reproduce the same result again and again. It's not really, you know, something
important here, but if you want to get the same results as I am getting when you run the same code,
we set a seed. It basically sets an environment just like me with same, you know, everything same.
So it basically brings the same stuff again and again. So the results don't get messed up.
So we'll simply start this notebook. Basically, this is a collab notebook and each cell runs individually.
## [66:30]
You can type Python AI and get output for this. If I show you guys, like you can just print anything
here and it simply works like how normal Python does. My name. Okay. My name is Rishabh. And if
we just run this down, it prints my name is Rishabh. So this is what a collab notebook is. And it
basically does what you can do all this stuff in, you know, VS code and write in a Python file. But
this is, you know, much more helpful and able to help you guys learn more and basically easy to teach him
and share to you guys. So we then run this code, which is like, yeah, random.seed, which helps us to
reproduce the same result again and again. Do we get the idea of reproducibility and how that seed is
## [67:00]
helping us? Relaunch. We understand the different libraries and what the seed is doing. Cool.
Okay. Just to maybe not confuse it, we can remove it. So simply we are dealing with two libraries,
which are NumPy and Matplotlib. NumPy helps us to deal with matrices and all the functions,
which we can do with it mathematically. The second is Matplotlib, which is basically helping us to plot stuff.
Let's even remove seed. Nothing, nothing too much. But if you want to think about it, it basically
## [67:30]
helps to reproduce the same score again and again. Now we have something X and Y. If you go back to the,
or if you go back to our slides, yeah, this is, so you can see X1, X2 and X3 are the inputs. Same
thing is happening here. X is our first input, Y is our second input. Oh, sorry, X is input and Y is
the output here. Where are we getting these inputs and outputs from? If you go back to the problem,
the first input is 00, the second input is 01, the third input is 10, the fourth input is 11. 00,
the output for these are 0110. So do we get the, we understand that where we are getting the input
and output from? What is this np.array? It is basically creating a matrix inside. It is basically
## [68:00]
a way of creating matrix. NumPy is, np is NumPy, dot array means create an array or matrix. We have
passed what the value of first column is, second column, third column, fourth column. And this is
how we create our input. Again, next step is we create our output, which we know as 0110. Again,
we create an array for it using NumPy. And this is how we create our input and output. We can simply
run it with shift plus enter. Do we get two libraries? And how do we create input and output
data based on what we are given? If we have even removed, see if that was, you know, confusing you.
## [68:30]
Don't worry about the syntax. You can use AI load in this, nothing to worry about the syntax,
but get the basic idea of what we are doing. Now we are just printing the data set and yeah,
simple loop, nothing to point here. It is just, you know, printing what we have done here. So for input 00, we have output
0. For input 01, we have output 1. Let me zoom in more. For input 10, we have output 1. This is input 11.
This is output 0. So this is basically just a way to, you know, print this, nothing to worry about here.
Now we are going to use Matplotlib, which is basically helping us to plot this. So first of
all, we set the size of the figure of how big the figure we want. So we want 8 and 6. 8 cross 6,
## [69:00]
which is a simple, yeah, graph. You can understand it if you can. Then we point the, basically,
yeah, if I run this, it might be able to, you might be able to understand it more visually.
So Matplotlib allows us to draw this graph, which has basically, you know,
these red and blue pointed. Where do we, where are we getting these red and blue from? Class 0,
which is, if you go back, class 0 is 0011. Yeah. Class 0 is first of it 0, then 1, then 1.5. Same
thing is happening. Nothing to worry about. Class 0 is with red. Class 1 is with blue. Cool. You
understand this? And we cannot separate these with a single line, but with our curved line, we can,
## [69:30]
right, with this. If I just point or annotate it again. Yeah. A single line cannot separate it. Cool.
And if I draw a bending line like this, this had separated blue and red, but a single straight line
cannot. We understand why it was not possible because we need to create non-linearities and
non-linearities are being created by activation function. So we understand the problem. Nothing
to worry about the code of how it is getting printed. It is basically, we are setting a size. We
are pointing the plot. We are setting the red color for y_0, which is basically, we are choosing the
## [70:00]
it_num_0, which is the first term from this column. And all the other, you know, colored as red. Nothing
to worry about the code. Skip over it if you want to. But do you understand that this is how we plot
something? This is what the plot looks like. And matplotlib allows us to do it. Not get too much into
the code of how that for loop is written, but a basic idea of how do we, you know, build this input,
which is numpy.array. And then we get the input from here. And then we have simply plotted the same
input here. Nothing to worry about the code.
Relaunch it. Not major code, not nothing that you're going to write again and again,
just for something you guys can understand. Cool. Same results, 93% people do get it.
## [70:30]
So we now understand that there are two libraries which we are using us. Then we are creating our
input and output, which we are going to pass to our, you know, neural network architecture forward.
And then based on the output, it predicts and the output we have, we're going to calculate a low
score. And then we're going to, you know, do some kind of training to adjust its weights. But we get
the idea and we have created a part of it, which is input and output. We have already visualized it
and understand how we were not able to, you know, do it with a single line, but with activation function
and bending we can. Now let's build a neural network. So we'll keep it simple. We'll start
with two neurons. It will be our input. We'll have a hidden layer with four neurons and an output layer
## [71:00]
with one neuron. Sigmoid, we have already talked about it. It is a type of activation function.
And activation functions allow us to bend. What are these? Network architecture I've listed here.
Input size is two, which basically means that we have two inputs, X1 and X2. Hidden size is four,
which basically means between input and output, there's an hidden layer, which have four neurons.
The output size is one, which is basically zero and one. It is basically, yeah. In this example,
we, yeah, the only possible outputs are zero and one. So it makes very sense to keep only a single
output node, which will tell us either it's zero or it's one. Initialize weights randomly using small
## [71:30]
random values. Nothing to worry about. Initially, what we do, as I've told you in the slides already,
the weights at the initial position are initialized randomly and with training, they are, you know,
improved to our time. So now if we run these, we basically set the architecture size,
which is input to two, hidden layers to four and output to one. We set the input, we set the output,
and this is basically what our neural networks look like. Input with hidden weight shape,
this is the random shape or the random weight we gave to the input layer. These are the random
weight we give to the hidden to output layer. So we totally have 17 parameters. Do we understand that?
How do we have 17 parameters? Might be the question. But if you guys look at it, these we have like,
## [72:00]
which had two,
so we had these two, same thing is happening. We had these two inputs, but in this we have, let's say,
two hidden layers. So you see, we have, oh yeah, what would be, what was the question I forgot?
Yeah, parameters. So how are the parameters here? So for this X1, it has, you know, three parameters,
W1, W2, W3, X2 has W21, W23, W23. So it is basically the numbers of lines that are getting out
from W, X1. It's basically the number of parameters X1 has. So in this X1 is, you know,
branching out to two, three different neurons. So it has three weights attached to it. Same as X2,
## [72:30]
X2 is also branching out to three different neurons. It also has three weights. Together,
they both have six weights now. In the next layer, it's again, now this blue, first blue one is getting into
four, one, four different. So it has four weights. It also has four. It also has four together. They
have four, four, four, twelve. Previously we had six. So now we have 12 plus six, which is 18 weights.
Now they're all combined into one, which is like one, two, three, four weights. Again here,
18 plus four is 22. This architecture has 22 parameters. For our architecture, we have 17
parameters. So do we, do we want, basically, yeah, same thing. We understand already that, yeah,
we set the input size. We set the hidden layer size. We set the output size. We initialize them randomly
## [73:00]
with the random weights that start with training. We're going to change them and adjust them. And basically,
we have 17 parameters and these are the random weights you attach to them. Nothing to worry about.
Nothing, the code to worry about. Cool. A quick poll. Nothing too major has happened. Don't worry about
the code. Just understand the idea. Okay. Yeah. 75 is very bad. Not very bad, but yeah. First of all,
don't worry about the code. That is the first thing you guys have to understand. The second thing is,
we are building the neural network architecture. The architecture looks like we have input layer with two
neurons, hidden layer with four neurons, and then output layer with one neuron. If we go to X curly row and do the same thing again,
## [73:30]
like, yeah, let me just. So we have, let's say these two. So we have two inputs, right? The hidden layer
have four, three and four, and the output layer has one. Do you understand this? Yes or no? A quick poll.
Do we understand the architecture? Great. Now, the next step is to basically build out the different
## [74:00]
parameters. This will firstly contribute to this. This will then contribute to this. This will then
connect to this. And this will then get connected to this. Because basically neural network is
interconnected between different neurons. Correct? Second thing. Sorry. Yeah. Now, for the second neuron,
what will it do? It will first of all connect with, connect with this. Second. Second, it will connect
with this. Third, it will connect with the third one. Fourth, it will get connected with the fourth one.
Do we get it that each neuron will get connected to every other neuron in the second layer? Do we get this?
## [74:30]
Great. Now, what would happen is basically this would get connected to this. This would get connected to this.
This would get connected to this. And this would get connected to this. Because all of these second layer neurons
are reporting to the final output layer, which only has a single neuron. So, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12.
So, you might see we have only 12, but the actual history parameters were 17. Where are we getting the extra 5 from?
## [75:00]
You forgot the term named as bias, which was, you know, getting added to everything.
So, where will that bias be? Firstly, it would be a plus b here, a plus b here, a plus b here, a plus b here,
and a plus b here. Input layer does not have a bias because that's the input. In the first one, it would,
you know, do the weights into inputs plus bias and then the activation function, weight into inputs plus bias
and activation function, weight into inputs plus bias and activation functions, weight into inputs plus bias
and activation functions, weight into inputs plus bias and activation functions. So, 1, 2, 3, 4, 1, 2, 3, 4. We have 8 here.
## [75:30]
9, 10, 11, 12, 12, 13, 14, 15, 16, 17. Now do we understand that same thing which I have
you know earlier defined in the code and how do we have 17 parameters in this architecture?
Okay so yeah it was just about you know showing it visually. But yeah the basic idea is each
neuron in this layer gets connected to each neuron in the next layer and that basically means this
first one would get connected to all four and the second one will also get connected to all four
together they make eight each of them has a weight attached to them so w1, w2, w3, w4, w4, w5, w6, w7.
## [76:00]
In the second layer it will all each neuron will get connected to each neuron in the next layer but
in the next layer there's only one neuron. So here it got connected, connected, connected, connected,
w13, 14, 15. But we forgot about now there's only 15 parameters of weights right but what we forgot
about was weight so biases each of these neurons also have biases added to them. So yeah if we add
these five biases 12 plus 5 is 17. That's how we are getting the number of 17 parameters. Very simple
thing. What is this 2, 4, 4, 1? It's basically telling us that from 2 we are moving to 4 and from 4 we are
moving to 1. That is basically the architecture. Do we understand now that how there are 17 parameters
## [76:30]
there are 12 weights and then there are 5 biases and together they are 17. First we have two neurons,
then we have four neurons, then we have one neuron. Cool 95 percent is great. Then the next step was to
multiply the output or to basically pass the output of the neuron into an activation function. That is
exactly the same thing we're doing here. This is basically how we write sigmoid. Sigmoid is an activation
function. You don't have to worry about it. This is a mathematical formula which I've pasted here. I also
have copied it from you know Google. You guys can also copy it from Google. Nothing to worry about.
This yeah so what does activation function do is the main thing you always want to understand
## [77:00]
is that it basically allows you to bend in space. Yeah nothing to yeah nothing to actually look. This
is if you visualize sigmoid it is between 0 and 1 and this is how it looks like. At 0 it is 0 but at 2
it's like 1.2. At minus 2 it's like minus 1.2 etc. This is what the derivative of sigmoid looks like.
These are activation functions and we have just plotted them on a graph. Do we understand that?
Do we understand how we have sent in parameters and also that what we need of activation function
which we already do? The activation function which we are using here is sigmoid and this is what
sigmoid looks like. This is the formula but you don't have to worry about it. This is something just
## [77:30]
so you guys can understand it visually but nothing too much to worry in the code. Do we get it?
Don't get in the code again. Do we get it? This is just a way to plot it. Nothing too major or nothing you guys
like actually need to learn. I also have you know crafted it out from GPT what the formula was. I don't remember it in my mind.
Cool. 92% is great. This is what sigmoid looks like and it is between 0 and 1. We already have
seen relu. Relu looks like this which is again a different activation function. It is between 0 and 1.
## [78:00]
Cool. Now we are going to do the forward pass. Do we understand the forward pass? It is basically
passing the input through the hidden layers and basically getting the final output. Do we
understand what forward pass is? Are we ready to get into the code of what actually is happening here?
Cool. Yeah. 93. So we have defined a function which is forward, which is basically our forward pass.
What is the first step? It will basically pass the input to the hidden layer. What do I mean by that?
We have the inputs here, right? Oh, there was a marker, right?
## [78:30]
Yeah. So these are the inputs, right? The first step of the forward pass is to get these inputs value and
get them multiplied with their, you know, respected weights and reach to the hidden layer. This is the
first step. Do we understand this? If you look at the code, step one is reaching from input to hidden.
How do we do that? The output for Z hidden is we multiply the weights of input, where the weights
of, you see, input weights multiplied the inputs. We multiply it, basically dot product, dot product
the same as multiplication in matrices or vectors, and we add a bias. Same thing as neuron. Multiplying
the weights with the inputs and adding a bias. What is the next step that's happening here? We are passing
## [79:00]
this stuff we got here into the sigmoid function. What is our sigmoid function? A sigmoid function is
basically an activation function. So this is basically what a neuron is. We take the inputs, we take the weights,
multiply them, add a bias, pass it to a sigmoid or whatever the activation function is. This is how
you get to this step one. You pass the data from input to hidden. Now the second step would be to
passing from hidden to output, right? Very simple. You again calculate the same thing. Take the inputs,
which are the, you know, previous layers, output is your new layers input. You take those, multiply them
with the weights of this next layer, add a bias, then pass it again through the sigmoid, which is
## [79:30]
the activation function. And you finally get the output, which is the a output. So yeah, we get this.
We have also gotten this, everything. If we go, if we look at it visually, this is what's happening.
We have this one, the step one is moving from this to this.
And in this, we'll have these eight different weights, right? And the second step is from moving
this to this. Do we get it? Do we get forward pass? And how there are two steps from moving input to
hidden and then hidden to output? Basically the same equation we have seen in the slides is written
here in the code. Cool. 90%, 93%, 94%. Great.
## [80:00]
Great. Cool. Yeah. We passed everything. Yeah, sigmoid is not defined because I have not run this slide,
but everything is working. I'll show you the same exact column notebook. But yeah, we defined our
forward pass. Then we passed it and actually use this forward pass. Now, let's see what happened.
For the first input, our model predicted this, but the target was this. So our model is wrong. For the
second input, our model predicted this and the target was this. So again, the model is wrong. For the
third one, it is wrong again. For the fourth one, it is wrong again. For the fourth one, it is wrong again.
So the predictions are garbage. The model has not learned up till now. We have just, we have
## [80:30]
initialized the weights randomly and passed, you know, the first pass. The first step is to basically
run it first and get the predictions. Now, the next step is we know it. We have to calculate the loss.
And then based on this loss, we will basically do back propagation and actually change the weight.
So do you understand it in code two that on the first pass, the model predicted something randomly
because we initialize the weight randomly and it is obviously going to be garbage, right?
Great. Moving to the next. Now, our next goal is to basically make a
loss function. We see in this slide that loss function was basically mean of, we take the
## [81:00]
prediction and subtract it from the target and we square it off. That is the same thing is happening
here. We have a function named as compute loss. It basically takes the true value and the predicted
value, subtracts them, does the square of them and calculates the mean. NP dot mean is numpy is
helping us to find the mean, but that is the whole function. We basically pass the prediction of our
model and we already had the actual values, which are why the outputs we defined at first.
We basically pass it and we see the loss. The initial loss is 0.2557. How we got this number is
basically we use this function, which is the same thing and it's basically the loss call which
we trained over. Our goal is to decrease this number because that's the whole goal of machine
## [81:30]
learning is to decrease the number. Now, do we understand the loss function visually or in the
code that it is basically, you know, taking the true value and taking the predicted value, subtracting them
and that's how we're going to use loss function. A particular one which we are using here is mean
squared loss. That is basically doing mean and squaring the loss as the name suggests, but it is just a
loss function and the actual goal of loss function is to calculate a loss score, which we are doing
by you know true values and predicted values. Do we understand loss function in code?
Great, 97, 98 percent people, 92 percent people do get it. What is the third step? We basically we
## [82:00]
predicted, then we did a loss calculation and got the loss score. The next step is basically to find
what to change and where to change. Who would help us to do this? Backpropagation. Backpropagation is the
change which will tell us which way to change and how much to change it and it will basically go back
through each layer and do it. This is the backward code. You really you really don't have to worry
about it. This might look a lot because what is doing here is basically we're calculating the
derivations or we're basically calculating the different differentiations of you know different
layers, but nothing to worry about code because at the start of the class I've already mentioned
that backpropagation is for now we just treat it as an intuition because why am I saying that?
## [82:30]
Because we're going to use a library named as PyTorch which has a simple function named as torch.backward
and it is gonna what it does is basically you know calculate the backward pass or the backpropagation
itself for us. So we really don't have to dig into the math, but for the intuition I've told you guys
that it is a chain of blame like the CEO after the CEO then the managers and then the employees the
same thing is loss function doing oh sorry the backpropagation is doing. It will start from here
it will flow back to this and it will flow back to this and find out okay the weight this weight
was responsible for the you know the error or this weight was responsible for the error I'm going to
change this weight to change this weight etc. Do we get the idea of backpropagation don't worry about
## [83:00]
the code it is basically finding out which way to change which way to blame same thing as the CEO and employee
rate 98 percent 93 percent simple thing now we have done the forward pass we have calculated the loss
and we have also funded the blame that which way to change and how much to change it by what's the
next step and what's the final step is basically training it we get the prediction we calculate how
wrong we are we find which to change and how where to change and then basically running the loop again
this is the random say nothing to worry about these are all the random things we assigned these are
## [83:30]
the hyper parameters which we talked about learning rate is how big steps do I want to take how fast do I move
I want to move in this I've set it to two nothing big here what are the iterations here iterations are
10 000 which which basically means that I want to repeat this loop 10 000 times of predicting and
calculating error and backpropagation and changing weights I want to do this 10 000 times it is still
a small number big models you know get trained for like millions of iterations but this is basically
meaning that how much how much times do I want to continue this loop or basically finding the number
finding the predicting the value calculating calculating the loss doing the backpropagation and updating the
## [84:00]
weights and doing this whole process again these are the two hyper parameters hyper parameters are what
as human can interfere or interfere with the process of you know neural networks working of
first learning rate which is basically how fast or how big steps to take second is iterations of how many
times we want to do this loop do we get it sorry that the force part is basically turning
training the loop which is basically going through everything and yeah iterations is the number of
time you want to repeat the loop learning rate is how fast we want to move same thing in code
## [84:30]
great 97 this is something I have lost history this is something you guys can ignore this is something
which will help us to plot just for you just for you guys so you can see it visually but yeah nothing
nothing to remember here what is this doing this is running the loop for 10 000 times and it's basically
doing the forward pass doing the calculating the loss doing the backward pass and it's basically
printing the progress that on iteration 0 the loss was this on iteration 2000 the loss was this on
iteration 4000 the loss was this on iteration 6000 the loss was this this is what this whole code
is doing if you look at it let me just turn this down if you look at it it is basically running for
## [85:00]
10 000 times which is the number of our iterations first of all we are doing the forward pass which
is basically passing the input from hidden input layer to hidden layer to output layer second is
calculating loss of what the predicted value was and what the true value was the third step is basically
calculating the backpropagation of which way to change and how much to change and that is happening here
we are passing the learning rate here as to how fast or how fast we want to change in the direction of
you know local minima and here we are just printing it so if we basically just run it down
the training started iteration 0 it was this 2000 it was this this this this cool yeah nothing to
## [85:30]
this this is a duplicate slide but it mentions that training is complete so let's see the results
this is just something to predict the result this time what happened was for this input the
target was this but the model predicted this and we are rounding it off and it is very close to 0
so it is 0. if you look at it the target is this model predicted 0.98 which is almost 1 and it is
being rounded off to 1. for this again it is being rounded off to 1. the model learned in 10 000
iterations the model was actually able to learn everything this is how training loop is happening
forward pass calculating the loss backward pass updating the weights forward pass calculating loss
backward pass updating the weights this is what we have done now if i applaud the same thing we
## [86:00]
started from somewhere here where our lowest was 0.25 or you can say 25 percent right as we these are the number of steps we took until
step 1000 it was still let's say 0.15 on step 2500 it started to you know almost reach 0 and up till
yeah 20 000 steps it was here this is basically how the lowest moved over time so we understand that
how are we inputting the values how we are you know doing the forward pass how we are doing the loss
calculation how we are doing the backward pass and how we are doing the training training is basically
running these four things in loop 10 000 times or however much you wanna run in do you get it
## [86:30]
cool 97 people do get it below this are some different types of things like what happens when
we set the learning rate too high you see this kind of when it moves too fast it is not able to reach
the global minima or you can see it is not able to reach 0 it is still at 0.25 what happens if we set
learning rate too low it moves very slowly like in the previous one we reach 0 at almost 2000 but it
reached 0 at almost even at 10 000 it does not reach 0 and it has only gone from 0.255 to 0.251
this third experiment is basically not adding or not using enough hidden neurons and these are
## [87:00]
basically what i'm not going to run for you guys because i want you guys to learn yourself and
understand that what is happening in this what happens when i set the learning rate too high
when i set learning rate too low right i'll share this golem notebook so you guys can play with it
but before that just one more thing is i mentioned something name as lowest.backward that we do not
have to write the backward pass or the code for you know back propagation ourselves because pytorch
which is a library for deep learning helps us or you know has already written it for us
we can simply just call lowest.backwards and it will do the back propagation for us
the second is optimizer.step it is basically how step you know you remember the learning rate is basically how fast the step are we
## [87:30]
going to take it is the same thing that is doing so if i have to write the same code which i've written
you know in one pi it would be like this we import torch we import torch which is neural network we
define the tensor x input tensor y output we define the network that it is it is going to have a hidden
layer which is which is moving from two inputs to four input four layers four neurons then it is moving
from four neurons to one final output neuron this is how we write it in pi torch nothing to worry about
this is something you guys i want you guys to you know go through yourself when i share you this notebook
but i've already showed you that how it will happen if we write everything ourselves the second thing is
## [88:00]
forward pass here what happens when we you know do the forward pass is it moves from hidden to it
moves from input to hidden and then hidden to output then we basically yeah create the loss which is
mean squared error which we wrote ourselves pi torch provide itself which is nn dot msc loss the second
step is you know how fast do we want to move in and which optimizer to use the learning rate we have
already set to two and we are going to use sgd optimizer which is something here different of how
yeah smooth we want to move in but nothing nothing to worry about this is again something i am
writing to you basically see how it is doing and for again this is the forward loop for 10 000 times we are predicting the value from the model we are calculating the loss
we are calculating the loss and then we are doing a backward pass which is basically loss dot backwards
## [88:30]
this optimizer dot zero grad is something quite specific which is basically you know clear everything
or you're basically resetting everything and then we calculate the backward pass and then we take a step
towards that direction and then we are going to do this then we are going to take a step then we are going
to do this then we are going to take a step learning rate defines how fast we're taking this step
loss defines how far off we are from the you know actual value uh loss dot backwards or backward question
tells us which direction or how which neuron is responsible and which way to change etc if i run the same thing
in pytorch i'm gonna get the same yeah stuff which we got in our manual version we wrote ourselves but
since for very big neural networks it might get very hard we basically choose pytorch to write it for us
## [89:00]
if i basically do the same thing and compare two stuff this is the stuff we wrote ourselves numpy
implementation this is the stuff pytorch wrote it for us you can see they are very similar same stuff
is happening pytorch is helping us a lot and has reduced the code down to basically yeah 50 yeah less
than 50 lines of code and this is why pytorch is preferred in the industry and as it provides a lot of different
functions a lot of different activation functions loss functions and yeah also the backward pass which
is you know the biggest stuff that pytorch is doing it is actually calculating the back propagation for
us so we don't have to write it manually because it can get very messy and that is what pytorch is doing
## [89:30]
what i want you guys to do is after this you know these different experiments i mentioned try to
basically go through them and see what is what is happening when i said the learning rate too high what
is happening when i said the learning rate too low what happens if i remove some neurons from there
and what happens if i completely remove all the neurons and then see how we wrote the pytorch code are we good
with this do we understand the numpy version don't worry about the experiment don't worry about the
pytorch one that's what you're going to do for the whole week if you want to but yeah it's going
to take an hour if you really put at it or you don't get at it but do we understand everything
how a neuron is created what a neuron does what a loss function is what an activation function is
why do we need an activation function what is back propagation how we how how do we actually train
## [90:00]
is basically forward pass calculate loss backward pass update weights do we understand this loop do we
understand the training process great i think yeah 97 that's very cool we do get everything we do get
the idea of this whole thing i'll just yeah copy this and also copy this to my key to share in discord and
let me just paste it here for the chat too anyone with the link can see it copy the link done i'm gonna
paste it in chat cool anyone can see it anyone can do do whatever they want with it and play and
## [90:30]
basically try to see what the different experiments are do we get everything is do we understand
everything i think we already have an answer for that which is 97 yes cool i think that was the class
for today we went over the architecture i was yeah i saw some you know different messages on this code
like i think the session was named a student network from scratch but it was actually deep learning
basics and we also learned how to build another network so we did two things in a very fast space time
almost yeah two and a half hours kindish but we also understood deep learning basics are like loss
## [91:00]
functions activation functions learning rate and yeah optimizer dot step which is how fast or yeah
how fast the step we are taking we also understood it intuitively that if you're standing on a hill
or a valley in your feet would feel that where the slope is and where the gravity is pushing me
towards and you will move in that direction we've understood that the ultimate goal of the machine
learning is to minimize the loss we also understood how it looks visually how it looks in code what is
the pytor's version doing how is it helping us and what are the different experiments you guys can do it
was it all good can we call it off let's do a quick poll did you
enjoy it
## [91:30]
great 60 is excellent 30 is very good 10 is good average is 4 very great we understand everything
from scratch we understood how machine learning is in the previous class how it evolved what transformer
is in next class we hopefully basically get into the code of transformer how do we write it if not we'll
see what we can do in the next class but that's the basic idea of how a neural network is built what
libraries used and what do different libraries do how basically giving your collab notebook of what you can
play with with this i'll see you guys next week till then bye bye and have a good night
## [92:00]
bye bye let me open chat right so i can just see a lot of buys
cool see you guys bye bye we'll meet next week with a very new topic we might learn something
new but yeah this was a very blasted class i guess a lot of us learned a lot of things with
with that i'll see you bye bye see you
