# Week 5 - AI&ML | Introduction to Tensors and PyTorch | 14/02/2026

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
Thank you.
## [01:30]
Thank you.
## [02:00]
Thank you.
Thank you.
## [02:30]
So, you'll find out that, oh, this is a very easy concept.
## [03:00]
It's just a generalization of a very big concept.
And other than that, then we'll put our head into PyTorch.
What it is?
Why do we need it?
Why can't we just write, you know, simple Python code?
What PyTorch does differently?
Why is the Autograd engine in PyTorch is used, you know, in all the ways?
Yeah, I have some coding exercise for you guys, yeah, I have some coding exercise for you guys.
So, we'll go through the collab notebook and in between there, we have, you know, different DIY parts so you can understand that.
## [03:30]
Yeah, for YouTube tutorials, I'll share a link which will, which is a, you know, very good 12 minutes video about tensors and how you can, yeah, how you can visualize them physically.
So, there's a video by a guy, I'll share the link to, after this class, so you guys can watch it to understand more about tensors, what they really are, other than, you know, just in machine learning, no, but they are, you know, used almost in many physical calculations as well.
## [04:00]
Cool, cool, cool, cool.
Reasoning in LLM, we'll see.
I mean, it's just a concept, I'll, I think I have slides for that somewhere, but I'll pull that up in the next class and then we can do a short 15 to, 15, 30 minute sessions on what reasoning is, how did it evolve?
## [04:30]
It evolved from basically chain of thoughts to, you know, using RLM to LLMs.
So, we'll also see that.
Let me increase my mic for someone who's not able to hear.
Is it better now?
So, yeah, I didn't take AI is, you know, exploding, so lots, lots of job there, but I think even the interviews I take or the interviews my friends are taking, we obviously start from the very basics of, you know, what is even machine?
If it's related to AI, we'll definitely start from, you know, basic things like how is something really learning and, you know, what transformer does differently?
## [05:00]
But was things done back then and all those things.
And after that, we'll, you know, come to role specific questions, which can be near different according to different rules.
I mean, to find those startups, I think the best way is to, you know, look out for early stage, pre-seed or seed startups.
You have internet, you have chat, GPT-2, you search for that.
YC is a good place, you know, they hire a lot of interns, the YC companies.
## [05:30]
Other than that, you can look for Indian startups or, you know, Indian founder startups.
They are eager to, you know, hire interns, so you can also try that.
But yeah, basically everyone expects you to, you know, be good with at least in today's world.
A lot of people are using AI to write code, which is, which is working great.
It can improve your efficiency by a lot.
Most of the big companies are not even writing all their code by AI.
So yeah, good thing to learn.
## [06:00]
And other than that, the other thing you guys should focus on is basically the basics.
Because interviews are, you know, changing rapidly.
The people, what people care about most is that, is the basics, or are the basics of this guy clear?
Does he know what, you know, basic computer science is, what are different stuff like threads,
or you can say processes, embeddings, and yeah.
One basic questions I ask to a lot of interviews is that, what is an embedding?
Can you explain me?
Why do we need an embedding?
We've already done that in our previous classes.
## [06:30]
So yeah, something like that.
Cool.
Cool, I'll share my screen and then we'll start.
Share full screen.
Let me also start recording once.
Okay, I hope that is working.
Else, we cannot do anything.
But yeah, can you guys see my screen?
Yes or no?
Yes, yes, yes, yes.
Let me do a poll and we'll stop chats.
## [07:00]
Let me do that first.
Cool.
Let's do a quick poll.
Can you guys see me?
Can you guys hear me?
Can you guys see the screen?
Launch.
Great.
Cool.
Cool.
We'll start.
So basically, we'll learn about tensors, matrices a bit.
And from matrices, we'll derive what a tensor is.
You know, we'll basically start from a scalar value, which we all know from our, you know,
## [07:30]
previous classes in school or even in college.
So yeah, scalar values, then vectors, then matrices.
And then how does it, what does, what is a tensor?
And basically, it's, it's basically just a generalization of, you know, n-dimensional
things.
So we'll see that it is used load in industry.
So you'll hear that word a lot.
And then we'll dive deep into, you know, PyTorch and basically see some of its operation.
And why is it used?
Why is it fast?
How fast is it?
Is it really that fast?
How does it do the autograd engine?
If the engine was not there, what do we have to do manually?
## [08:00]
And why was that hard?
Cool.
With that, let's start.
So yeah, I've already done, we'll go from scalars, vectors, matrices, tensors, then we'll see
what matrices can do and then PyTorch.
Cool.
So I think this is very simple thing.
What is a scalar value?
Scalar value is just a single number which can define anything, right?
So it's just a number which shows values of value of something.
So like temperature is a scalar value.
Age is a scalar value.
Price of an item is a scalar value.
## [08:30]
Or you can say memory of a device is a scalar value.
Because these are just zero dimensional things.
They are just a point in space, right?
There's no direction to them.
There's no magnitude to them.
They are just a single point in the dimension.
And these are basically zero dimensional things.
And zero dimensional things are known as scalar values.
Since they have only a single point of value.
And that point of value is basically just a point.
If you want to plot it on a graph, you will say, you will just plot it as a single point.
I think, yeah, very simple to understand.
## [09:00]
Yeah.
Everyone knows it.
We have been doing this for a lot of time now.
The next thing from, as we move from scalar to vector, what changes is basically that we add magnitude and, you know, direction.
So, like, if we now think about location, right?
It has a latitude and longitude.
And from that latitude and longitude, we can, you know, we can basically come up with a direction of, yeah, this is pointing that way.
This is pointing that way.
So, vector is just something which points in a single direction.
## [09:30]
It is one dimensional.
Because it can only show, you know, one dimensional type of thing.
It can either point here, point there, point there.
And it has some magnitude that has to it.
So, like this thing.
The movement 3, 4.
If you want to plot it on a graph, you will plot 3 here, 4 here.
And then you will join them.
And that is basically showing that, okay, this is moving in this direction.
And, yeah, the magnitude of it is 3 square plus 4 square.
And the root, which is, you know, 5.
Do we get, yeah, let's go to matrices.
So, and then we, you know, take a recap if needed.
## [10:00]
But I don't think scalar value is just a singular point, which can be, you know, 0 dimensional point.
So, if you want to plot it on a graph, it's just a point.
Vector is something which has a direction or length attached to it.
Now, yeah, if we go back to our previous classes, we have done, you know, a lot of things like, okay, there's a king vector, there's a queen vector, all like that, right?
And we define that our embeddings has 768 dimensions, which basically means that our vector has 768 different numbers.
And that is also a vector.
It has 768 different values.
## [10:30]
Since it's in 768 dimensions.
But the overall dimension is this single.
Overall dimension is one.
And then we have, you know, how do we pass information to our neural networks?
That is also a singular array.
Not an array.
Just, yeah.
Array of numbers is a vector.
So, a singular array of numbers.
And this is how data is, you know, initially fed to the, any model you are training.
And then it transforms to a matrices or tensors, whatever you want to call that.
And then we do some operations with it, like rotating it or, you know, inversing it, etc.
## [11:00]
And by these different transformations, we try to learn about the data, understand what the data actually is and all that.
Cool.
Yeah.
So, now you can see matrices basically two-dimensional.
And how is that two-dimensional?
Because it has a row and it has a column.
And, yeah.
This is, yeah.
We all know what a matrix looks like.
It's a grid of number.
It has two dimensions.
One is row.
One is column.
All these are very basic things.
So, I don't think anyone really need to, you know, really is not understanding these.
## [11:30]
But, yeah.
A scalar is just a singular value.
Vector is something which, you know, points to a singular direction and gives us some magnitude along the direction it is pointing.
And then matrix is a grid of numbers, which has rows and columns.
Cool.
We have already seen matrices like in the previous class.
We, you know, derived query matrix, key matrix, and value matrix.
These are all just matrix which have, you know, rows and columns.
And the weight matrices or the weights in transformers are also matrices.
## [12:00]
So, matrices are a very crucial part of the whole AI world or, you know, whole mathematical world.
It allows us to do so much thing with numbers.
And we'll see why matrices are the right choice for AI.
And then how does GPU come into play?
Why is GPU better than using a CPU and all of that?
Cool.
So, before we move ahead, before we go to densers, do we understand?
I mean, yeah.
We obviously understand what our scalar is, what a vector is, and what a matrix is.
So, just a pole for that.
Yeah.
We are up to speed.
## [12:30]
The speed is correct and all that.
Cool, cool, cool.
95.
Great.
So, now let's look at the big word which we have, you know, the tensor.
What is it?
It is basically the generalization of these different things that we have learned.
So, as we learned that scalar is just a number which means that it is zero-dimensional tensor.
Vector is a list of numbers which is a one-dimensional tensor.
Matrix is a grid of number which is a two-dimensional tensor.
And then tensors, if you want to define it as a word, it can be cube, hypercube, and you
## [13:00]
can, you know, move up these levels.
It can be 3D, 4D, 5D, 6D, 7D, ND.
So, tensor is basically just a way of saying that how many dimensions you have.
Or basically, yeah, it's just a generalization of all these different dimensions.
A scalar is also a tensor, a vector is also a tensor, a matrix is also a tensor, and then
all the 3D, 4D things are also a tensor.
A scalar is a zero-dimensional tensor, a vector is a one-dimensional tensor, and a matrix is
a two-dimensional tensor.
This is the whole idea of tensors.
## [13:30]
That, yeah, it is just a way of saying, you know, it's just a way of generalization that
rather than saying a value as a scalar, I can rather say it has a zero-dimensional tensor.
And, yeah, it helps in math when we, you know, define these words, or we can define singular
values as tensors, so we can, you know, easily multiply it or do different multiplications
even with a high-dimensional tensor score, because we can, you know, do the tensors method.
So, it's just a way of defining, it's just a way of generalization.
## [14:00]
A scalar is a zero-dimensional tensor, a vector is a one-dimensional tensor, a matrix is a two-dimensional
tensor, so it's just a concept, you know, of combining all these different dimensional
values into something.
Do we understand this?
Do we understand the generalization of tensor?
He owns the pole.
Let me see what else I can do.
Great.
Yeah.
So, yeah, the word which we have been fearing for so long that, oh, what is the tensor is,
## [14:30]
is it just a different concept than matrices or vectors that we have been doing for so long?
Is it something else?
Is it not?
So, yeah, it is not something else.
It's just a way of saying things differently.
So, rather than saying a scalar thing, I can say that, oh, this is a two-dimensional tensor.
Or if I, if I want to say that, oh, this is a two-dimensional tensor, it's the same thing.
It's just things.
Why tensors?
That a 6D tensor, a 7D tensor, a 8D tensor can work to n-dimensional tensors.
## [15:00]
Cool.
Cool.
Lag, lag, lag, lag, lag.
Okay, okay.
Shit.
Okay.
Let me check my internet speed ones.
Hmm.
Seems like the speed is good.
Okay.
Let me retry something.
## [15:30]
Hmm.
The connection seems good.
It might be just.
It's fine now.
It's fine now.
Great.
Let me do a poll.
Is the voice or is the audio and everything fine now?
Cool.
Cool.
Thanks.
Okay.
So, yeah.
Tensor is just a way of generalization.
A scalar value is a zero-dimensional tensor.
A vector is a one-dimensional tensor.
## [16:00]
A matrix is a two-dimensional tensor.
And a tensor can be, you know, 1, 2, 3, 4, 5, 6, 7, 8, n-dimensional tensor.
It's just a way of saying things.
It's just a way of defining numbers in a different fashion.
So, that it can be, you know, much easier when we, you know, actually do
manipulations with them actually do different kind of multiplication
with high-dimensional order or anything like that.
So, it's just a way of defining.
It's just a way of generalization.
I hope you all understand tensors.
Cool.
With that, I think, what happened?
So, with that, we'll see why tensors are used in deep learning, right?
## [16:30]
I mean, we understand what a matrix is.
We understand what a vector is, right?
We understand.
We now understand what a tensor is.
But why is tensor the right choice for deep learning, right?
So, these three things basically answers that.
So, imagine we have a single sentence.
The cat set.
It has three tokens.
And as we have learned, each token is 768 dimensions for the experiments we are doing.
So, the shape of this vector or shape of this tensor is 2D tensor.
Because it is a matrix, right?
## [17:00]
It has three columns and 768 rows.
So, its shape is 3,768.
This is a 2D tensor.
Now, see the magic of it.
We can, you know, transform this vector or transform this matrix into many different things.
Now, as we learned that, you know, we do not pass everything at once.
We make different batches of it.
And then we also learned that we just don't do it for a single head.
But we, you know, divide our heads into multiple heads and then do the all the transform magic.
So, it helps us in that.
## [17:30]
So, initially we defined a matrix of 3,768 dimensions, which is three tokens.
Each token is 768 dimensions.
But then we understood that, oh, this is not so fast.
Why not do it in a batch of eight?
So, how does that happen?
Instead of defining something else, we can just use the power of tensors of, you know, splitting different things.
So, now we can change the shape to eight batches of three tokens and each token is 768 dimensions.
So, now we have converted that to a 3D tensor.
Now, we learned about the concept of multi-head attention and why is it better that it helps us to learn so many more things, so many more different perspectives.
## [18:00]
So, why not do that?
So, let's say we wanted to split our heads into 12.
How does it happen?
We want to split our heads into 12.
So, we have eight batches, 12 heads, three tokens and each token is now 64 dimension.
Each head is now 64 dimension.
Why is the head 64 dimension?
Because 768 by 12 is 64.
We are dividing the 768 dimension of a word into 12 different heads.
So, each head will only focus on 64 dimensions.
## [18:30]
This is the very simple math of, you know, we had 768 dimension for a single word.
But instead of now the single word being passed into a single pipeline, it is now passed into 12 different pipelines.
For it to pass into 12 different pipelines, we have to divide it equally into each pipeline.
So, if we equally divide it into 12 pipelines, it comes out that each pipeline would handle a 64 dimension word.
And that is basically how we, you know, manipulate the shape.
So, we inputted the data as three tokens of 768 dimensions.
## [19:00]
Then we add batching to it.
And then we added multi-head attention to it or multi-heads to it.
And this is how, you know, tensors help us to structure our data.
We can easily perform different kind of manipulations, different kind of shape changes, different kind of, you know, multiplication with different heads, batches or whatever, mini-batches and all of that.
So, this is a way of, this is how tensors, you know, help us define a structure, help us, you know, do the calculation faster and in a more efficient way.
Cool. I'll look at some questions, I think, explain batching once again.
## [19:30]
What is multi-head attention? Someone asked.
Basically, we learned it in a previous class and we learned that self-head attention or self-attention we learned in the last class is basically we do attention, right?
Whatever we did in the last class.
And then people through experiments learned that, oh, a single, you know, doing attention a single time is not that good.
Why not do it in, you know, n times or 8 or 12 times?
Why is that?
Because if we are just doing it a single time, it is only learning some things, right?
## [20:00]
It can learn, you know, 1, 2, 3, 4, 5 things.
But if we, let's say we are doing it 12 times now, so one head can learn something different, another head can learn something different, another head can learn something different.
So, that is the stuff.
You can look at the previous class for, you know, more.
Cool.
So, this is basically when you'll write the code of, you know, when you start writing code in PyTorch after today's class.
I think the basic operand our agenda after today's class is that you finish the DIYs that are in the Collab Network.
## [20:30]
And after that, you try to implement the whole transform, whatever we have, not the whole transform, whatever we have done in the previous classes, you know, simple NumPy.
You now do that with PyTorch.
And that would be a good sign.
Because I think the only way to learn PyTorch is, you know, write a lot of code in it, understand a lot of different functions in it.
PyTorch has open website.
It has like a million of functions you can explore and learn about.
So, you can do all of that.
We'll look at some of the most famous ones and how does that work.
But, yeah, this is basically we input something like three tokens of 768 dimensions.
## [21:00]
Then we add batching to it.
Why batching?
Because, you know, to make use of our GPUs more efficiently or some, yeah.
We just pass eight different batches at one time.
So, eight batches, eight batches, eight batches, eight batches.
Each batch would contain three word or three tokens.
And each token would have 768 dimensions.
As we include multi-hat attention, we want to split our single head into 12 different heads.
So, we now also have to split our one-dimensional word into 12-dimensional word, right?
## [21:30]
Oh, 768 dimension of words into, you know, 12 different parts.
And if we split into 12 different parts, we have to, you know, come up with a single word of 64 dimension for one head.
And that is basically how we change shape.
And this is how basically tensors are able to help us structure our data in a fashion.
That we can, you know, perform calculations with them or manipulate them easily.
Cool.
Do we get the idea of tensors that they are just a generalization?
And after that, do we also understand why they are used in deep learning?
Because they help us, you know, structure our data carefully or however you want.
## [22:00]
And also, it makes it easier to, you know, do different kinds of multiplications and all.
Cool.
I'll open it for some questions.
And see what is something that we are missing.
Let's open the chat.
## [22:30]
Okay, for the people who have, you know, doubts in multi-head attention, I mean, the basic thing I would ask them to, you know, is go for the last 15-20 minutes of the previous class.
But, yeah, the only five, and for the people who are, you know, stuck in batching, it's just a way of, you know, doing, it's a basic computer science concept.
## [23:00]
So, if we want to, you know, do something fast, we know, batch it up into different sections.
So, you know, one batch we pass.
So, like, if we look at this, a batch of sentence, this basically means that, imagine if we have, you know, thousand sentences to pass to our model, rather than doing it at once and, you know, overloading our GPUs and CPUs, what we do it is for one pass, you know, pass only eight sentences.
So, that is basically batching.
So, we create different batches, each containing eight sentences, and then we pass batch by batch, batch by batch, batch by batch.
So, that system doesn't overload.
## [23:30]
So, it's basically just an optimization trick.
What's a tensor?
What's a tensor?
I think we have gone through it.
Tensor is basically just a generalization.
A scalar value is also a tensor.
A vector is also a tensor.
A matrix is also a tensor.
And it's just a way of saying that, okay, how many dimensions does a number have?
And that is just a way of saying this.
This is a zero-dimensional tensor.
This is a one-dimensional tensor.
This is a two-dimensional tensor.
3D, 4D, 5D tensors, and all of that.
Now, a way to visualize that, I have a good video for that, and I'll share the link for that.
## [24:00]
You'll see how physical objects by, yeah, we'll see how, via physical objects, you'll be able to understand what a matrix is, and then how does that transform to a tensor.
It's basically, if you understand it as a cube, right?
Matrix is just like nine numbers, right?
So, if I go to Xcaledro.
Okay.
Okay, where let me find it.
## [24:30]
So, this is what a matrix looks like.
Cool.
This is what a matrix looks like.
It has one, two, three, four, five, six, seven, eight, nine numbers.
It is a grid of number of rows and columns.
Now, you might ask, what does a vector look like, right?
## [25:00]
So, if I try to show you, if I paste it here, and, okay, it's basically just a 3D version of this.
If I can draw it, that would be great.
But if not, I mean, yeah, you can get the idea.
Okay.
Okay.
This comes here.
This comes here.
And then we have this.
Then we have this.
## [25:30]
Then we have this.
Then we have this.
This is basically just, I'm making the cube 3D.
Then we have this.
Since each side will have, you know, nine numbers and all that.
Okay.
So, this is what a matrix look like, which is a 2D.
And if I, this is a 2D tensor.
So, if I write it as 2D tensor.
## [26:00]
And if I put up another thing here, which is like this.
And let's also make it have some three numbers.
Right.
So, this is your 1D tensor.
And if you look at it, your 1D tensor is just a vector.
And a vector is a 1D tensor.
So, that way.
And a 2D tensor is a matrix.
And you can see it has nine numbers each of the grid and column.
And this thing is a 3D tensor.
Sorry.
So, if I can write it here.
## [26:30]
3D tensor.
Since it is a cube of, you know, you have a matrix and you just made it 3D.
So, each side will have nine numbers and in there as well.
So, I think now you are able to understand what a tensor is.
Let me do a poll now.
And what high dimensional vectors or high dimensional tensors look like.
This is 3D.
Then you can make 4D.
And it's hard to visualize, definitely.
We cannot easily visualize a 4D thing.
It's very hard.
So, with that, I'll share a video and how does that work.
Cool.
But, yeah.
This is the general idea and how we can, you know, easily manipulate these tensors.
## [27:00]
Great, great.
91, 91.
That's great.
Yeah.
Cool.
I think the visualization helps.
So, this is the basic thing.
Like, this is a 1D tensor, 2D tensor.
And then what are 3 tensors look like.
Cool.
So, yeah.
Shape.
We already worked about it.
So, in the previous section, we, you know, saw that this is batch size.
Which basically means how many sentences do you want to include in a single batch.
## [27:30]
So, a single batch would have, you know, 8 sentences.
And they'll go one by one, one by one after one another.
This basically makes all the things easy.
For the things to work.
The slides are a bit smashed up.
Yeah, it's not that great yet, guys.
But, yeah.
Number of heads is 12.
Then we have, you know, number of tokens.
And then the dimension of each head.
I mean, this is one of the crucial parts.
Like, when you work with PyTorch, you are essentially working with a lot of different shapes.
## [28:00]
You start with, you know, inputting something like 3,768.
Which means that you have three sentences.
Oh, basically.
Sorry.
Three tokens.
Each of 768 dimensions.
But as you go, you know, deeper and deeper into the chain of, you know, building something.
Building a model out.
A lot of these shapes changes as you go to next step.
As you go to next step.
And if you're able to understand how these shapes are changing, you'll be easily able to, you know, visualize what is really happening.
Okay.
These are, you know, earlier I had 768 dimensions.
Now we have only 64 dimensions.
Why is that?
Because now I have 12 different heads.
## [28:30]
Each head will, you know, consume or contain some dimensions.
And how much dimension will it contain is basically 64 dimension.
This is basically just another way of seeing it.
Cool.
Cool.
So now I'll see what matrices, matrix or matrices can do.
And it is not just for, it's like vector.
It's not just for storing values.
We can do a lot more stuff with matrices.
And that is basically matrix transformation.
We can rotate it.
We can scale it.
We can stretch it.
## [29:00]
We can reflect it.
We can project it.
And we can transform it, basically.
So we can do all the different transformations.
But why do we need to do these transformations?
It's basically, we process the data.
We process the data in matrices so that, you know, we can easily manipulate it.
We can shift it, scale it, rotate it, move things off when we don't want it and all that.
And matrix is the most elegant way of doing it.
So we'll see.
So it is just a way of showing that, okay, imagine you have this input vector of 1, 0.
And then if you multiply it by 0, it becomes this.
## [29:30]
Or if you multiply it by this another vector, okay, sorry, this is a bit messed up.
This should be a bracket, but it's not complete.
For God's sake.
But yeah, this is a matrix of 0, minus 1, 1, comma 0.
Basic math.
I mean, this is what we have done in 10th class, I guess.
So this is a matrix, and if you multiply it by this kind of thing, it comes out that, oh, the final answer is 0.
## [30:00]
What happened is that the matrix, this matrix, it's basically known as, if I can write it here, but yeah, let me take a screenshot of it.
Let's go to Excalibur.
So we'll see here.
So this matrix is known as basically a rotation matrix.
This is the official name of this matrix.
## [30:30]
And the work, I mean, it is very obvious by the final output in the name, that whenever you multiply this matrix with another vector, it basically transform it by 90 degree.
It basically rotates it 90 degree.
So the original vector, which we multiplied, it was 1, 1, 0.
If you think about it, it's 1, 0.
But after this multiplication, it becomes 0, 1.
So this matrix is basically a rotation matrix.
And whenever we want to do any kind of rotations, this kind of matrices, our model chooses this kind of matrices, you know, perform different manipulation inside of its whatever attention or anything.
## [31:00]
Or if we want to, you know, explicitly want to rotate anything, rotate any shape, or if you want to rotate an image, let's say instead of this vector,
if we had an image, we will still use the same rotation matrix, and then that image would turn by 90 degree.
So this is basically how matrix help us, you know, do a lot more things than just storing numbers.
They can help us rotate.
They can help us scale.
So if, you know, we multiply this vector by this matrix,
it will become double.
## [31:30]
It basically is stretching.
We'll see all this in code.
Okay.
I think the internet is in a lag, lag, lag.
I'll wait.
I'll wait for two seconds.
Sorry for the internet today.
I don't know what is happening.
Okay.
Say, once again, I hope the audio is clear.
Let me do a quick poll.
## [32:00]
Is the audio good?
Is everything fine?
Cool, cool, cool.
I hope the audio is good.
Hello, hello, hello, hello, hello, hello.
Great.
So yeah, this is a rotation matrix.
And if we multiply it by anything, either an image, either an vector, it transforms, it's
rotating by 90 degree.
This is how matrix are very useful.
Instead of just storing numbers or storing values like scalar vectors, we can easily manipulate
## [32:30]
these matrix.
So by this, for example, via this matrix, we can rotate it.
And if we go to the next one, this matrix, if we, you know, some kind of this two zero zero
two, three zero zero two, four zero zero two, by that we can scale it two times, three
times, four times, five times.
If you want to enlarge an image, imagine there was an image instead of three comma four, we
can enlarge that image each pixel by twice, thrice, or, you know, four times, five times.
We can stretch and squeeze.
We can stretch horizontally and then, you know, squash vertically.
We can do all type, all these type of image things.
## [33:00]
So people in college, if they, you know, choose the elective or subject about imaging and computer
vision and all of that, you will deal with a lot of matrix manipulations, and you will
have to remember, you know, these types of different spatial matrices, which are like rotation
matrix, scaling matrix, stretching, squeezing, and all of that, since that is what you have
to write in papers and all.
So a very, you know, wide known concepts about matrices.
And it basically just, we took it from math, applied it to machine learning.
## [33:30]
So if we look at a visualization of it, imagine this is, this is our initial grade or matrix.
If we rotate it, it looks something like this.
If it's, we'll, yeah, the diagrams are bad here, but yeah, we'll look at it in code.
For matrix multiplication, this is just a fun slide I put up here, since in the last class
we had some fun moments about matrix multiplication, but we already know that, that the inner dimensions
of whenever we're multiplying two matrices gets canceled.
So in this case, 3 comma 3 and 3 comma 3, those are final matrices will also be 3 comma 3 and
## [34:00]
the inner dimensions 3 and 3 are cut out by each other.
Cool.
Let me see if we can jump.
Yeah.
So yeah, let's look at some code.
I hope everything is clear, but if not, if the matrix transformation part is not, you know,
yet clear, we'll see it in code.
You will see much more better visualizations of how it actually transform, how it actually
stretch and crease.
## [34:30]
But other than that, are we clear on everything?
Just give me a yes or no, and then we can, you know, look it into a bit of code and how
all these things happen.
So yeah, so first thing, a new thing that we're importing is Torch.
What is Torch?
It's basically the package name for PyTorch.
If you go to the PyTorch.org, you will see that the way to import is you have to basically
install Torch.
Torch.nn is basically Torch.NeuralNetwork.
## [35:00]
So anything we want to deal in the neural network area, we call Torch.nn.
And these things are basically checking what version of PyTorch we have.
Do we have a GPU available or not?
What is the name of the GPU available?
And all of that.
So tors.cuda.isavailable is a function which checks that, oh, is there any GPU available
in our system?
Since we are using Google Colab, it offers us a free GPU, which is Tesla T4.
And yeah, we'll use that.
So the first thing we learned today is that what are scaler, what are vectors,
## [35:30]
and what are matrices, and what are tensors.
So let's look at it in the code.
The basic way of defining a thing, let's say if I want to define
my age, Rishabh underscore age.
And I want to make it, we know that age is a scalar number, right?
But how do we define it as a tensor?
We do Torch dot tensor.
Torch dot tensor means that we basically want to clarify the value that we are putting it
as a tensor.
So now the PyTorch would see it as a 0d, 1d, 2d, 3d tensor based on how we input it.
## [36:00]
So age is just a number.
So I'll just put 20, 0, 20.0, and then Rishabh age is tensor, right?
So if I now try to print it, okay, not this.
If I now try to print it, print Rishabh age, what do you think will happen?
We get a tensor.
Instead of just getting 20, we are now getting a tensor value, which contains the value of 20.
## [36:30]
Now do we get how we transform these?
Yeah, but I'll ask that question later.
So this is basically how we transform different vectors or values into tensors.
The same example is given here.
We want to define a scalar.
We do Torch dot tensor and then the value.
If you want to define a vector, so vector looks like this.
Okay, imagine if we do this.
This is basically saying what a vector is.
We have defined an array of numbers and an array of numbers is basically a vector.
## [37:00]
So if you print vector now, what do you think will happen?
Again, the same thing.
It will first come out as a tensor and then that tensor would contain the value that we have inputted.
So this is a tensor and this is a one dimensional tensor.
So another thing we can use here is to basically we can print a dimension of vector, which is vector.
Vector or not this.
Though that was some PyTorch function.
But if you want to, you know, see the dimensions of it is vector dot time is basically the way.
## [37:30]
You can see this is one dimension.
And if you want to see that.
Oh, what was the dimensions of my scalar?
Which was Rishabh underscore age dot dimension.
This is basically zero.
So that was a zero D tensor.
This is a one dimensional tensor.
And similarly, if we go ahead.
We have a matrix.
This is how we define a matrix.
It's basically array of, you know.
## [38:00]
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
## [38:30]
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
## [39:00]
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
## [39:30]
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
So that's a one dimensional tensor.
Rows and columns.
## [40:00]
And then again.
So if we run this part of the code.
We'll see that a scalar value.
Which has this size.
Because it's just a scalar value.
And zero dimensions.
For a vector.
This is what it looks like in a tensor.
The shape or the size of it is basically four.
Since there are four values in it.
And then the dimension is single.
For vector.
Oh sorry.
For a matrix.
We have this matrix.
And the shape of it.
Is basically two comma three.
Because it has two rows.
## [40:30]
Three columns.
Right.
And then it has dimension two.
If we define a 3d tensor.
This is what it looks like.
If we define a 4d tensor.
This is what it looks like.
So we have done all of that.
And this is basically how you transform.
Our scalar value vector or tensor.
Or matrix value into a tensor.
We basically called Toch.
The tensor.
Which basically tells PyTorch.
That okay.
Take these values.
But instead of just keeping them as it is.
Put them in a tensor.
So that later we can you know.
Perform tensor operations.
Do we get it?
## [41:00]
Do we get the idea of how PyTorch.
Converts them into tensors.
And how we can convert.
Scalar values to tensor.
Vector values to tensor.
And all of that.
So.
80.
85.
Cool.
I'll open up for some questions.
And then we'll see.
This.
Everyone can chat now.
Let's see.
Okay.
Yeah.
So let's look at it again.
So we have already learned that.
What a scalar is.
What a vector is.
And what a matrix is.
And what a matrix is.
And we told that.
Okay.
We can also call.
Scalar as a zero dimensional vector.
Vector as a one dimensional tensor.
Vector as a one dimensional tensor.
And what a matrix is.
## [41:30]
And what a matrix is.
And what a matrix is.
And what a matrix is.
And we told that.
Okay.
We can also call.
Scalar as a zero dimensional vector.
Vector as a one dimensional tensor.
Matrix is a two dimensional tensors.
Right.
So now let's see.
How do we do that in PyTorch.
So basically.
First of all import torch.
Torch is basically the name of package for PyTorch.
Now if we have a scalar value.
Which is my age.
Which is my age.
And this is my age.
Okay.
So let's look at it again.
So let's look at it again.
So we have already learned that.
What a scalar is.
What a vector is.
And what a matrix is.
And what a matrix is.
And what a matrix is.
And we told that.
## [42:00]
Okay.
We can also call.
Scalar as a zero dimensional vector.
Vector as a one dimensional tensor.
For PyTorch.
Now.
If we have a scalar value.
Which is my age.
Let's say.
My age is 20.
But instead of just storing it as a numerical.
Or as an integer.
I want to store it as.
Store it as a tensor.
So.
Torch.tensor basically allows me.
To store any value as a tensor.
So if I store zero.
Or if I store my age as a tensor.
It.
And I try to print it.
It will return me this.
Tensor 20.
Which basically means.
## [42:30]
That my age is now a tensor object.
And the value of that object is 20.
Same.
If we know.
Input.
Array of numbers.
Which is a vector.
And we want to convert.
Instead of storing that as an array.
We want to store that as a tensor.
So we'll again call.
Torch.tensor.
And this will.
Again.
If we print this.
This will give us a tensor value.
Tensor object.
Which contain the array of.
One.
Two.
Three.
Four.
And if we print the dimensions of this.
You can see the vector dimension is one.
And the age dimension.
## [43:00]
Which is a scale value is zero.
So this is how.
In PyTorch.
We you know.
In PyTorch.
We say.
To PyTorch.
That okay.
Instead of just storing.
This is an integer.
Or an array.
Or a you know.
Array of array.
Which is matrix.
Store this as a tensor.
Why the tensor.
Because we have already seen that.
How easy it is.
To you know.
Structure data.
And tensors.
Cool.
So this is.
This is again.
What I was shown up here.
Is again this thing.
If we input.
42.
Which is just a scalar value.
## [43:30]
We can input vector.
We can input a matrix.
Something 3D.
Something 4D.
3D is like.
You know.
Adding batches to it.
Or you know.
Doing something else.
4D is like.
Adding heads to our.
You know.
Multi head.
To our single head attention.
And that will make it.
You know.
Four dimensional.
Since there are.
Tensors.
Which basically.
Means that.
We have eight sentences.
12 heads.
Three tokens.
For each.
And in.
Each token.
Or each head.
Is now.
64 dimensions.
## [44:00]
Cool.
Now.
Do we get it.
Let me open up.
Once again.
That.
Tors.
Tensor.
Is the first operation.
That we learn.
In PyTorch.
And it's basically.
Just a way.
Of defining.
Instead of.
Defining.
Okay.
Great.
Cool.
Now.
It's 92.
Which works.
Let me.
See.
If I missed.
Anything.
Yeah.
So.
That was.
The recap.
## [44:30]
And sorry.
For going.
Fast.
But yeah.
Now.
Let's see.
This is.
One way.
Of creating.
Right.
But.
We cannot.
You know.
Create.
A lot.
Of different.
Things.
A lot.
Of different.
Ways.
To create.
Tensors.
One is.
First is.
Torch.
Not zeros.
So.
If we do.
This.
This.
Basically.
## [45:00]
Tells us.
That.
Okay.
First of all.
Torch.
Is the.
Package name.
Dot zeros.
Means.
That.
We want.
To create.
One.
Six.
Of three.
Coma.
Four.
Each.
Containing.
Zero.
Zero.
Zero.
If you want.
If you want.
One.
We can.
Do the same.
Thing.
Torch.
Once.
And then.
We can.
## [45:30]
Define.
The shape.
This is.
Two.
Cross.
Five.
Now.
We have.
Already.
Seen.
That.
In the.
Earlier.
Classes.
We were.
Saying.
That.
Okay.
A lot.
Of.
Stuff.
Are you know.
Initially.
Assigned.
Randomly.
And.
That.
Is.
Another.
Way.
## [46:00]
Of.
Doing it.
So.
This.
Is.
A.
Normal.
Distribution.
Graph.
But.
If.
Not.
Let me.
Show.
You.
And.
If.
We.
Go.
To.
Images.
So.
This.
Is.
A.
Normal.
Distribution.
Graph.
And.
Toast.
## [46:30]
Random.
From.
This.
Of.
Yeah.
If.
We.
Want.
A.
Random.
Matrix.
From.
Normal.
Distribution.
Random.
Numbers.
The.
Another.
Way.
Saying.
That.
Okay.
If.
I.
Want.
A.
Toast.
Toast.
Toast.
This.
Is.
The.
## [47:00]
Start.
Value.
Zero.
And.
Then.
Yeah.
We.
Have.
Another.
Function.
Here.
Which.
Is.
In.
In.
Total.
We.
Need.
Five.
Values.
And.
The.
Value.
Should.
Be.
From.
Zero.
And.
One.
Toast.
A.
Piece.
Of.
C.
Okay.
So.
This.
Is.
## [47:30]
The.
Random.
Matrix.
With.
Random.
Values.
From.
Probability.
Distribution.
And.
As.
We.
Have.
Seen.
That.
Most.
Of.
The.
Toast.
A.
Range.
Is.
Something.
From.
Toast.
A.
Range.
Is.
Something.
Which.
You.
Can.
Use.
To.
Zero.
## [48:00]
One.
Two.
Three.
Four.
Five.
So.
These.
Are.
Five.
Values.
Spaced.
Equally.
You.
Can.
See.
Each.
Has.
A.
Lot.
More.
Way.
Of.
Generating.
Random.
Function.
You.
Can.
Explore.
In.
PyTorch.
If.
You.
Have.
Yeah.
You.
## [48:30]
Should.
And.
Explain.
Try.
Toast.
Random.
Is.
Basically.
The.
One.
Which.
Is.
Used.
That.
Comes.
Out.
Great.
In.
Mathematics.
So.
We.
Use.
Different.
Type.
Use.
Different.
Things.
That.
PyTorch.
Already.
Provide.
Which.
Basically.
Is.
## [49:00]
That.
Generating.
Cool.
Cool.
Cool.
Cool.
Let's.
See.
Okay.
Let me.
Open.
Chat.
And.
See.
If.
Everything.
Is.
Okay.
Everyone.
Can.
Chat.
Okay.
Let me.
Open.
Chat.
And.
See.
If.
Everything.
Is.
Okay.
Everyone.
## [49:30]
Can.
Chat.
Why.
Not.
Simple.
Man.
By.
NumPy.
We'll.
See.
Yeah.
Very.
Good.
Thing.
Why.
Is.
Already.
Something.
You know.
We have.
Been.
Using.
We'll.
Answer.
That.
But.
For.
Now.
Just.
Hold on.
To.
That.
## [50:00]
Question.
Yeah.
And.
Then.
For.
People.
Asking.
Recap.
I.
Got.
You.
Guys.
So.
Yeah.
The.
zeros and we can create one. So if we do not do TOS dot zeros, and then we can input the shape
that we want three comma four, which basically means three rows and four columns for matrix.
And each each of this would contain zeros. And then if you want one instead of zeros,
you might need it somewhere, right. And all the zero values, all the one values, right.
## [50:30]
So you can use TOS dot ones for that. Now the most widely used TOS dot random. TOS dot random
basically means that generate random numbers of this for this shape three comma three,
which is a three comma three matrix generate me random numbers. But then you see, you might ask
that, okay, why does this have another n and why not just TOS dot rand, right. Though the last n
basically means that generate me random numbers, but pick these numbers up from normal distribution.
## [51:00]
What is a normal distribution? This is what a normal distribution curve look like. And you can
yeah, this basically picks values from it. The another is TOS dot a range. This basically means
that okay, I'm giving you a start point and an endpoint generate me equally gapped or you know,
sequential things up till there. So if you do TOS dot a range zero to 10, it will generate zero,
one, two, three, four, five, six, a vector of it, which will basically a zero one dimensional tensor.
Yeah, for the people who are not understanding lint space, it's basically that we input three things,
## [51:30]
we can input you more as you look into the function definition. But the basic thing is we give it a
start point, we give it an endpoint. And then after that, we give it you know, how many values do we
want in between them. This is basically used when we want to you know, cut, cut different things up.
So if I go to Excalibur, not there. So if I go here, and if I put you know, zero here, and one here,
this is TOS Lint Space basically does that. We tell TOS Lint Space that okay, the initial value is zero,
## [52:00]
you start from zero, and you end at one. This is the first two things that we pass.
The next thing that we pass is that basically, any number, and that number will define how many
parts does Lint Space cut it into. And each part would be equally spaced. So in our case, we chose five.
So zero to zero to one, we'll cut into you know, five different. Yeah, one, two, three, four, five.
## [52:30]
So we cut zero to one into five different parts. And each are equally spaced. Like if we go back and
look here, that okay, we started from zero and ended one, the second point was 0.25, then 0.5,
points and five and then one. Cool. Now do we get everything? And for the people asking why not numpy,
wait for a bit. And then we'll see why not numpy or simple Python.
Cool, cool. Yeah, 92. That's great. Okay, okay, okay. Cool. Yeah, this is again, we have done this.
## [53:00]
It's again saying the same thing that we start with eight batches of 128 tokens and 760 dimension each.
Then we split into different heads. Why? Because we already learned why in multi-head dimension,
we split. And then if you see instead of 768, it is now 64. Why is that 64? Because each head would,
you know, take some dimension and 64 is the number of dimension each head would take. And that basically
comes from 768 divided by 12. And that is basically 64. And then yeah, there's another function in PyTorch,
## [53:30]
which is permute. So if yeah, let me write it here. Torch dot permute.
This is basically a function which allows you to move different things up. So yeah, let's look at
by example, let me zoom in here. Oh, this is a bit too much. But yeah, you know, basically just let me copy it out.
## [54:00]
And let's go back to Excalibur. So zoom in a bit. So after splitting, this is what we have, we have eight
sentences, eight batches or whatever you want to kill them, eight sentences, 128 tokens in each
12 heads and each, each head would have 64 dimensions. This we already know. And you know,
we have already worked on it, talked about it. But the next function is basically Torch dot permute.
## [54:30]
What this does is basically we have zero, one, two, three, right? Let me write it.
This is zero, this is one, this is two, and this is three. These are the position of different numbers.
So if we, you know, pick three, it will give us 64. If we pick two, it will give us 12. If we pick one,
it will give us 128. And if we pick zero, it will give us eight. Torch dot permute allows us to,
you know, manipulate this. If we use Torch dot permute and then pass it, you know, zero, one,
## [55:00]
two, three, it will basically return us the same thing that okay. At first position, we want zero.
At second position, we want first number. At third position, we want second number. And at last
position, we need last number. So Torch dot permute allows us to do that. So if we look at this,
Torch dot permute, zero, two, one, three. This is basically telling PyTorch that whatever the value
X set has, whatever the shape of X set has, which is basically this, right? 8, 128, 12, 64. We want
to change that. How do we want to change that? At first position, let's keep the first number,
## [55:30]
which is 8. But at second position, instead of 128, we want to put in the 12 here. Why do we do that?
Because it's easier to, you know, later manipulate. This is just a way of showing you guys that what
Torch dot permute does. Torch dot permute basically allows us to reshape, reshape. It's basically
allowing us to reshape, right? It is saying that it takes in four values, same as whatever dimensions
your input has. It says that, okay, at zero position, I want to keep this. At first position,
## [56:00]
I want to keep this. At second position, I want to keep this. At third position, I want to keep this.
And Torch dot permute allows us to, you know, easily handle that complexity and not letting you
handle that manually. So you can easily ask Torch dot permute, X set dot permute that, okay?
At zero position, put zero word. At second, at first position, put second word. At second position,
put first word. And at last position, keep the last word. And this is basically how it transforms.
So if, even if, you know, go back to the escalator, you'll see that at zero position, we have keeping
## [56:30]
the zero one. If I can put arrow, right? Eight is eight here after permuting. And we only change the
position or the, yeah, basically the shape of these. So we flip 12 first and 128 later. And permute allows
us to do this very efficiently and you do not mess things up. So it's basically just a way of, you know,
moving shape or moving dimensions. One way, one from one position to another.
## [57:00]
Okay. Yeah. Let me open up chat. This might be, you know, here, but if you just look at this,
right? We had some initial shapes, which was 8, 128, 12, 64. And we, let's say for, for some reason,
I wanted it to reshape. Let's not look at the reason right now. For some reason, I wanted, you know,
move something say that, okay, we have 8, then 12, then 120, 64. So dots dot permute allows us to do
that. It basically allows us, it basically asks it, okay, at first position, who do I put? At second
## [57:30]
position, who do I put? At third position, who do I put? At fourth position, who do I put? And then
if, as we give it answers of that, okay, at first position, put the first number. At second position,
put the third number. At third position, put the second number. And fourth position, put the fourth number.
this is what TOS dot permute does. At every position, it will ask that, okay,
who should I put here? Who should I put here? Who should, who should I put here? And then you'll,
as an input, you'll answer that, okay, put, put zero one here, first one here, second one here. Do you get it?
## [58:00]
Cool, cool, cool. Yeah, 87, 88. Okay. Let me open chat for the ones.
Yeah, for any obvious thing that I'm missing.
Let me open up for everyone.
Why 768 dimension? I mean, there's no obvious answer to this. We started with 768 dimension that
## [58:30]
okay, for every word, we'll define our word in 768 dimensions. There's no obvious reason we you can
define your word for 1024 dimensions or 204 dimensions. So there's no alternative. Can you give us a small
example where we actually use this for mute? Yeah. So let me give you an example for that. If we go back
to our code. So you can see that, okay, initially, we have this, we defined a batch size, we defined a
sequence length, we defined the dimensions, and we defined the number of head, right? So first of all,
## [59:00]
we batched up, we batched a tokenized sentence. What would happen here is that we'll have eight sentences,
you can see eight sentences, each containing 128 tokens, and each token would be 1768 heads. Now the
second thing is, as we learned that, okay, now we are not just using a single head, but we're using
multi head dimensions. So yeah, after we split it, so look at it. Okay, let me copy it.
Yeah, this might be some, you will get it. I promise. So
## [59:30]
Okay, let me just write it out. So we have
eight, 12, no, eight, what was it?
Eight 128, 768. This basically means that the first thing that we learned, cool, the second after adding
heads, 128, comma, since we have 12 heads, this 768 would convert into 64, right? So this is what our
## [60:00]
new matrix looks like. After adding heads, now the next part is basically, what Toast.permute is
allowing us to is basically, it's asking us to, you know, move things up. So now it would be like this.
Now your question is, why are we doing this permute thing? What is the practical reason behind it?
So if you look at it, this is not very 768 is 12, 12 into 64. We know that. But if you see that how
## [60:30]
we are moving it, or how we have been doing things right now, or for the for a long time is that we
take a batch of numbers in that number after that, we define that, okay, each batch, then we have these
number of heads, then we have these number of tokens, and then we have the numbers of dimensions. So it is
just a way of saying something. Now, if we go back to code, we move this because it is later in the
## [61:00]
imagine after this, I have to, you know, multiply it with some of some tensor of a similar size,
then I would need to, you know, rearrange it because the inner dimensions of it need to match, right?
We I cannot just multiply something like this with something like this. Again,
I would need to actually, you know, move it there. So if I again go back to escalator.
If I have a 3 cross 3 matrix, and then I have a 4 cross 3 matrix.
## [61:30]
Can we ever multiply them as it is? No. But let's say after I permute it,
I can transform that, okay, at 0th position, put the second number, and at the first position,
put the second number. So it will convert into 3 cross 4. So now I have 3 cross 3 matrix, right?
And of 3 cross 4 matrix, which will give us me which will basically give me a 3 cross 4 matrix,
## [62:00]
because the inner dimensions of this would cancel. So this is a practical way of seeing when permute
is used. So this is just for a matrix, right? Imagine doing this for a n dimensional, or three
dimensional, four dimensional thing, permute basically makes it easy for us to do these kinds
of multiplication, since we have to, you know, match the inner dimensions to multiply anything.
Cool. Let me open up poll again. I've answered the queries.
## [62:30]
Yeah, this was a practical way of saying when we actually use this out.
Cool, cool, cool. 91. That's great.
Cool. So let's go back and see what we had there.
So this is something you can try yourself. So now let's look at what we learned about matrices.
Let me just move fullback to different visualizations.
## [63:00]
So when I, yeah, for the code, the code for this actually doesn't matter. I'm already I'm teaching you
what or I'm showing you the torch by torch functions. But this is just for visualizations of how does a
matrix and all that transformation work. So imagine this was our initial matrix or two vectors, right?
When we rotate them, the grid basically revolves. So imagine you have an image and you want to rotate
into some size or your phone when one or yeah, the basic usage of it when your phone or in the editor,
## [63:30]
when you rotate something, this is basically what's happening to each tensor or each pixel in that image.
It is being multiplied with our rotation.
And that rotation matrix basically changes it shapes or changing the whole image as such it moves 30
direction. For the people who are not able to understand scaling and stretching, this is basically
it is. So if you have two, two zero zero point five, it basically means that it will move twice
## [64:00]
horizontally. So it, you know, got longer in the horizontal direction. Instead of this,
it is now this, but in the vertical direction, instead of this, it is now half.
This is basically squashing and, you know, scaling. We can, yeah, a lot of these are applied directly
on images and have been using and we have been using them for a long time and, you know, image
transformations or, you know, image manipulations. So the only reason that have been working was matrix
because, you know, if you think about an image, imagine there's a 256 pixel image. It is basically a
## [64:30]
matrix of 256 by 256, which basically means pixel, pixel, pixel, pixel. And you can do all these
transformations with it. If you want to share it, then we have another matrix known as share matrix.
If you want to, you know, flip it, this is the most common thing that, you know, you flip a picture
around you because, yeah, you might want to look at it that way. And this minus 001 matrix allows you to flip
it up. This is, this is a better way of visualizing different matrix and transformations. And this is
## [65:00]
with PyTorch, but this is a way of showing it, which we can
I hope it is better now. Let me do a quick poll. And with that, yeah, so basically matrix are not just for
## [65:30]
storing values, but we can do a lot more. We can transform our initial matrix with, you know, rotate it,
scale it, size it down, reflected, you know, move it in any direction we want. And we can do a lot of these
stuff with, you know, matrices. So this is just how, you know, matrix are more helpful. And just a way of
## [66:00]
showing you that. Cool, cool, cool, 93%. Great. Okay, here. You can try and there's a lot of stuff that
we have here, you know, you to try out. I mean, yeah, that's the hard part, you know, in these classes,
or you know, the intuition building classes, we cannot really, you know, code a lot of stuff,
or even if we code out, we have already coded out attention, or, you know, neural networks, but
the code is very simple, you have, you are really not really doing any much, as it is, if you were,
## [66:30]
you know, doing web development, or, you know, any Python development, you would be writing a lot more
code, since a lot of things, they are not very intuitive, but you just build it out on the way,
a database or anything like that, right. So, as we move, when we move to an applied projects, I think,
yeah, that's when we'll start using a lot of different libraries, a lot of different codes,
and then we can follow that part. But yeah, if you can learn this from anywhere. But yeah,
if even if you think that this is somehow we are teaching this way, no, all these things are
## [67:00]
basically generally told that, okay, there's this theory, this is how you write it in code. And this
is what a simple code of it looks like. Cool. So one other thing people have been, you know,
commenting a lot of times that dot product, dot product basically tells us similarity between two
vectors. So imagine these vectors, they are pointing in very similar direction, 1.0, 1.9, 3.1,
1.1. So if their point, if something is pointing in similar direction, we know that their dot product
should be high since we are, you know, seeing that are they pointing in the same direction.
So dot product should be high if they're, you know, perpendicular to each other, which basically means
## [67:30]
that if they're 90 degree to each other, their dot product should cancel south, because that means
that they have nothing in common that doing in two different directions. So that is what's written
here that if they are, you know, perpendicular to each other, their dot product should be zero.
And if they are completely opposite, like one is going this way, and another is going this way,
or whatever, in opposite direction, then that dot product should be negative.
And these are different ways we can use dot product to understand it. Okay,
this data relates to this very much. This is completely opposite. This
## [68:00]
is a little bit space. They don't even, you know, matter to each other. And when we did, you know,
in the previous class, we did query dot key in the transformers formula, or in the attention
formula q dot k transpose, we basically checked that we did a dot product between query and key
to basically see how, how should this word attend to this another word, but how it does for this query,
what keys, you know, matches the most. So that is why we use dot product. And this is how dot product
tells us a lot of things. Cool. I hope this is clear, we can go back to the slides and see what else is there.
## [68:30]
Cool. 90. That works. Let's go back. So what we have, let's go to previously. Yeah, matrix
multiplication. We use matrix multiplication load for every weight multiplication for every
## [69:00]
back propagation in attention, in word embeddings, all there. Now the question is, why GPU exist?
Let me check if we have something else to do in code.
Before the X.
Mmm. Yeah. Okay. I mean, yeah, this is again, we have done this in the last class.
This is basically again, we define a query, we define a key, we define a value.
## [69:30]
And we then do the query dot key transpose, multiply it divided by a scale, then softmax. This is again,
the previous class of again, put it up here. So I can just delete it out.
So now people asking me why, why not use why use PyTorch and why not numpy or simple Python? Let's see.
Imagine you want to multiply two matrices. We know that okay, you pick a row, you pick a column,
you know, multiply those, sum them together and move to the next row, next column, next value,
## [70:00]
do the same thing, multiply them, add their values, right? This is the code for it. You take the row,
you take the row, column, take the second row, you take the second column, you do three, four loops.
I mean, yeah, this is just an algorithm. This is basically the algorithm for matrix multiplication.
Now if we do this in PyTorch, in PyTorch or in Python, right? How do we do it? It's basically A and then the
add symbol B, the add symbol is basically for matrix multiplication. This is for just showing that why
## [70:30]
not symbol, sorry, Python loops and why PyTorch or yeah, simple add optimize that. Okay, why is this taking so long?
Let it run, let it run, let it run. So you can see the Python loop took the matrix was 100 cross 100. So 100 rows 100 column.
The Python loop, the Python loop took 18 seconds, almost 19 seconds. But if you on the other hand,
## [71:00]
look at PyTorch or the simple add operator speed, this add operator speed is you know, very optimized,
highly optimized way of matrix multiplication. And it did it in 0.01 seconds, which is very fast.
And yeah, the speed up is like 1500 more 1500 times faster than you know, simple Python loops.
So this is not people saying why not simple, you know, Python code? Why not write simple for loops? Why
not like simple? Oh, my God, the internet is shitty. But yeah, let me open up chat once to see the
## [71:30]
internet is good. Can you guys hear me? Can you guys hear me? Can you hear me? Can you hear me?
Yeah, I'll share the Collab notebook after this. Yeah. Okay. Yes, yes, yes, yes, yes, yes, yes, yes, yes. Great.
I mean, the old for the people asking me the old way of learning content, which is basically
## [72:00]
remembering syntax and all. I really don't think that is the future. What you instead should do is
basically learn the basics of Python and all of that. Collab link I'll share after this,
I have to, you know, edit some things. So after this class ends, I'll share a lot of stuff. This
Collab notebook of slides, and then some videos I want to guys, you know, watch and understand more
things about. So yeah, that and other than that, yeah, we'll move. Let's jump back to the slides.
## [72:30]
So let's see why GPU architecture, why would why GPU exist? We know that in a CPU, we have eight cores,
16 cores, 32 cores, which basically mean there's different threads for different processes.
And CPU is good at, you know, sequential tasks and all of that. But when you look at a GPU
architecture, it suddenly has 6000 cores, 8000 cores, 10,000 cores. But when you really look at those
cores, they're very simple cores or some very simple threads, which can only do very small
## [73:00]
Oh, what is it? I forgot the word.
Very small.
Oh, this is what blank out means. What are they called?
Hmm, sorry guys, sorry.
Oh, yeah.
Very simple calculations. Yeah, the word was calculations.
## [73:30]
But yeah.
So since it has 5000, 8000, 10,000 cores, which can do very simple calculations,
simple calculations by the simple calculations, which is basically, you know, multiplication,
addition, division, it can do simple complications, right?
Well, you know, CPU, we can do much more like higher gates things or gates or gate nor gate
sequential or, you know, different big things of these gates.
So this is basically the general difference of a CPU and a GPU.
Now, why are we talking about that?
## [74:00]
So if you think at it, if you think about it, the most of the calculations we
are doing in, you know, our machine learning or our AI, or in our PyTorch and all of that,
we are doing very simple calculation of multiplications, right?
What do you think is the right option for this?
Is CPU the right option for doing this or GPU the right option is doing this?
People asked that question earlier, and they came up and the answer came out to be okay.
This definitely makes sense. And GPU should handle these very, you know, simple calculations.
## [74:30]
What resulted is that when people move from CPU to GPU, there was sudden boost,
the speed was very high, people were very happy that okay, we cracked something.
And from then CPU has been doing a lot of stuff.
Okay, getting a call.
But yeah, since then, people have been we have been, you know, advancing in GPUs, GPUs,
adding more cores, making them more fast, you know, improving their cores on making them,
you know, doing a bit more than simple calculations. But yeah,
## [75:00]
that is the general thing. Okay, these are things. So after this, we'll come to this.
But if we go back to the just to show you the speed of it.
Oh, yeah, and this is not this is. So this is the general idea of CPU and GPU CPUs, you know,
very limited threads or cores. And these can look much complex things with gates, different, you know,
combinations of gate. While on GPU, we have, you know, 5000 cores, 8000 cores, but these cores cannot
## [75:30]
do complex tasks, they can only do simple things like multiplication, addition, and all of that.
And when we try to think about okay, but in machine learning, we are just doing that. So why not use
GPUs? And that from then and there, Nvidia, you know, skyrocketed, their library skyrocketed, and
they are doing a lot of profits. But yeah, do we understand that why we are not using simple Python
loops, and writing in simple Python language rather than using I told and see that okay, there's a
humongous speed difference. And if you know, do simple Python loop, our training and will never
## [76:00]
complete in our lifetime. So we use pytorch. You might ask pytorch might be using some language,
you know, inside there, yeah, pytorch is written in C, it is very optimized C, it is still, you know,
open, you can contribute to it, but it's very low level language, C is a very low level language,
and they have, you know, optimized that for speed. So yeah, this, there's a lot more efficient way of
doing matrix multiplication, then there's three, four loops. And they have done that. They've already
## [76:30]
done that for us. So we do not have to worry about that. And we can do actual model training rather than
finding out what's the most optimized way of doing the matrix multiplication. Cool.
AI is making us dumb. Not really. But yeah, let me do a quick poll that we understand up till now
tensors, the how do we define a tensor in pytorch, then why is why are we not using simple Python and
using pytorch, and all that. And then we'll dive into what pytorch is, how is it written and all of
## [77:00]
that how you can, you know, use more pytorch. Cool 93. That's great guys. Okay. Let's go back to the slides.
So now the slide is how pytorch works inside. So remember, when we are creating tensor,
that torch.tensor thing, pytorch basically stores two things. So this is basically the internals of pytorch.
So you guys, you know, are just aware about it. So what it basically does, it basically stores two
## [77:30]
things. When one are the actual values that we are passing it. So in case, when I pass it my age,
it first thing it captured that, okay, the age of this is this. That's the value I have to, you know,
carry or store. The second thing it store is basically the metadata. What is the shape of it?
Where is the image coming? Or where is the value coming from? Is it coming from GPU? Is it coming from
CPU? You know, what is it dimensions? What is it shapes and all these different metadata?
This is the second thing that pytorch stores. This metadata tells us this metadata is very
## [78:00]
helpful for pytorch. It basically tells it how to interpret the data. By interpret basically means
that how should you respond back while doing calculations? Should you use a GPU? Should
you use a CPU? Since it tells all of that information, okay, that this is its shape. Can you directly
multiply it? It will look at that. Okay. Inner shape is not matching. I cannot directly multiply
rather than then looking at the actual number. Just while looking at the metadata, it is able to do a lot more
of stuff. This add dot backward thing is something, you know, some thing we'll see in the code later,
## [78:30]
but this is just a way of, you know, finding the, uh, we learned about that after finding the loss,
we do our backward differentiation or we follow our team back, you know, the management to see the CEO
to managers and employees saying the dot backward is the same thing. PyTorch has this dot backward.
So we don't manually have to write the differentiation for every, you know, sentences or every calculation.
PyTorch dot backward does it for us.
## [79:00]
And yeah, there's something like the required grad. So it has a parameter.
If you pass that to it, it will tell PyTorch that for this calculation, store its whole gradients.
But yeah, let's leave it for now. But yeah, the internals of PyTorch are very basic thing.
It's stored two things. One is the actual value. And then it's the metadata. The metadata tells it's a lot
of things like shape, device, size, dimensions, and all of that. And that basically helps us, you know,
do calculations even faster. It enables, we can easily verify things even without looking at the
## [79:30]
actual value. Cool. I'll, we'll come back to these slides later. But yeah, we've already
learned that PyTorch is tensors on GPUs, autograd, and then module. This is how we define our tensor,
a vector, a matrix, a 3d tensor. Okay. Now, if we simply do, yeah, so if we want to move it to a device,
we have to, you know, do X dot two device. So when we want to move our calculations from CPU to GPU,
## [80:00]
we actually does this. Let's go back to the code. This is a bit messy, but yeah, let's see. Okay.
We already know this function's dos dot random. It basically tells that, okay,
3,4 matrix, generate me a 3,4 matrix from random numbers out of, you know,
initial value. And then we have this X dot view. Let's see what this is. So first of all, we define
the shape. Then we define the stride. What is a stride? Stride is basically jump for, yeah, this is
## [80:30]
something stride is a function as the English meaning of stride is exactly the same thing it is doing.
It's basically X dot shape tells us what the shape of this is, which is 12.3,4. The stride is
basically extra side. When you call this, it tells that 4,1, jump for row to the next one next column.
This is just a way of, yeah, this remove without confusing us. But yeah, so we generated this now,
## [81:00]
X dot view is basically way of, you know, changing. It's like per mute, but you know, different. So
there's different way of, you know, manipulating in PyTorch. PyTorch is a very big repo. It has a lot
of function per mute view. This very my new differences them that one is one performs better
on GPU and perform better on CPU, stuff like that. So when you, when you want to look something like
that, just go to PyTorch.org and look at the definitions of what they put up. But yeah,
this is basically making sure that instead of viewing the X value that we have defined 3,4,
## [81:30]
we view it as 4,3. So after view, the shape is now 4,3. You can see that the shape has been
transformed from 3,4 to 4,3. Now, the other thing that I'm printing here is the pointer.
You'll see the pointer is basically the pointer is pointing to the value of this, right?
So the pointer for X is 63094508. But if you look at the pointer after even changing the shape,
the pointer is the same. This basically tells us that PyTorch is storing metadata and only that
metadata is changing, not the actual value is changing. So instead of, you know, after changing,
## [82:00]
it is not consuming twice the memory. It is still storing a single value, just the metadata of this
value is updated. So instead of 3,4, it is now updated to 4,3. This is how you know metadata is
helpful. If the metadata was not there, we have to create another copy of the same value,
just with, you know, different shape. This is basically how PyTorch is, you know,
this is the basic architecture of PyTorch that instead of storing just the value,
also let's store some metadata with it. Why this? We have the answer right in front of here.
Is that okay? If we just change the shape, we are not just creating another value,
## [82:30]
we are just changing the metadata, which saves us a lot of memory. And you know,
it's very faster than, you know, finding another memory location, putting a new value there,
then creating a new pointer that points to it, and then reporting that pointer. Cool.
These are just, again, the same thing. Yeah. So this is computation graph. So yeah. Toast.tensor 3,0,
we have defined tensor. And then this requires grad.true. This is something that we learned that comes,
you know, in handy when we're using dot backward. What does this tell? It basically tells PyTorch to
basically store everything, store, make me a computation graph, because later I want to
compute the gradient for it. Later I want to compute the differentiation for it. Why? Because I might
## [83:00]
need to, you know, come back to it and then see different. Okay. How does this affected my final
value? How does this affect my loss? I want to come back to it. And if I want to come back to it,
I want to store every stage of it. So this basically tells PyTorch to, you know, store every stage of it.
So see, we defined a tensor X, which is a scalar value. We put it up in X square,
then we put up Y into something like this. And this is a way of showing that, okay, Z was 16.
Z was created by this add zero to backward thing, which came from this pointer, which was,
Y was created by this. So PyTorch store all these into different computation graph. And it basically,
when we call dot backwards, it goes to this different computation that is stored and
calculate the gradient for it. And that gradient tells us, okay, this number, this X affects the
## [83:30]
final value by this tool. Okay. Now some new functions to learn. We already know,
now we also know requires grad dot root. So now we have Y1, which is X1 square, which is X square.
Y1 dot backward, what would tell us? It will basically compute the differentiation for it.
X square differentiation, okay, what would be the differentiation of X square? It's basically 2X,
right? And if the value of X is 2, it's, if the value of X is 3, since the value of X is 3,
the final value should be 6, right? Because X square differentiation of it is 2X, 2 into X,
X is 3, 2 into 3 is 6. Now we have Y2, which is another value we have defined. It's again X square.
## [84:00]
But now see what happened is, we ran this and then we have Y3. So if you look at the gradient
for first one, it is 6. The gradient of second one is 12 and the gradient of third one is 6.
While the gradient of second, it is the same equation, right? It should also have been 6.
This is something PyTorch specific. We call this, we call Y1 dot backward, we bring the second
equation, then we again call Y2 dot backward. PyTorch by default, if we don't tell PyTorch,
it default does not delete the last value, but it keeps on saving them. The first it saves 6,
and then for this equation, again, 6 will come. So now the final gradient will be 12, right?
## [84:30]
Because the first 6 and the 6 added up and the final gradient is 6.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
## [85:00]
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So there's something known as Grad Zero.
So basically tells Spyto that, okay, first operation is done.
## [85:30]
Now for this, zero the gradients out.
Like if you know, put it here, what will happen now?
## [86:00]
Each of these gradients are six now, because after each step,
we are telling Spyto that, okay, stop, don't accumulate the gradients,
but you know, zero them out after, you know, each equation,
each backward loss, after we compute each, you know, backward pass or backward pass,
or, you know, whatever the back propagation, zero out the gradients.
So we don't want to accumulate them.
Spyto by default, what does it say?
That if you don't tell me, I'll accumulate them up.
But if you tell me, I won't.
A lot of things we have covered.
Basically, yeah, two things we have covered, which is Required Grad.
Required Grad basically tells us, let's recap.
Required Grad basically tells us, okay, for this gradient,
or for this value that we are defining, for the tensor we are defining,
I want to calculate the gradients for it.
## [86:30]
So I'm telling you beforehand that for this,
please store the computation graph,
because later I might need to, you know, calculate the gradients for it.
The second thing we learned is X dot Grad Zero.
This basically tells that by default, Spyto should, you know,
keep on accumulating gradients, keep on accumulating different gradients
and not zero them out.
But if you see that, okay, this answer is wrong.
If we are not zeroing at the gradient, it is reaching to a wrong value.
I mean, by default, it is helpful in some places,
but most of the times in our training loops,
after every step of training is done, we want to zero out the gradients.
So that is where this Grad Zero is used.
After every step, we are telling that, okay,
now remove the gradients from earlier you had and turn them,
and, you know, go back to zero, then again do the training step,
## [87:00]
then again zero out the gradient, then again do the training,
then again zero, then again run the training, and then again zero.
Do you understand these two things, which is basically,
if we pass Required Grad, it basically tells us that, okay,
store this gradient, store how this is, you know, transformed,
because later I want to, you know, come back to it and see how that affected.
And the second thing is basically PyTorch by default accumulates gradient,
and if we don't tell it, it will keep accumulating.
Okay, 80.
Okay, let's open this chat.
Yeah, it might be a bit, I agree.
## [87:30]
Let me open the chat to see what is the thing.
Can you do?
Can you do dot backward without Required Grad is equals to two?
Yeah, you can do dot backward.
You can see that from, for Y1, we did backward, for Y2, we did backward,
but between them, we did not do Grad zero.
Oh, you can also, the question is,
can you do dot backward with Required Grad is equals to two?
Let me paste the question somewhere.
So this is the question, which is,
can you do dot backward without Required Grad is equals to two?
Let me ask the people, instead of me telling you, let's do a poll.
## [88:00]
Is the answer for this, yes or no?
Let me relaunch.
Is the answer for this, yes or no?
Oh, it's 50/50 guys, it's 50/50.
Okay, I'll not tell the answer.
I'll not tell the answer.
Let's look back.
Let's go back to the cold ones and see what we were doing.
I said that we use this Required Grad dot Required underscore Grad dot true.
Whenever we want, it's a way of telling us that, okay, I thought for this particular
tensor, store its computation graph, because later we might need to do the backward pass.
And from when we do the backward pass, we might need that.
## [88:30]
Okay, what was it at each step?
So this is basically a way of saying that, okay, store its value at each step
or each step or state or whatever.
So now if I ask you this again, let's go back to the question.
Is the answer for this yes or no?
Let's relaunch.
80, 60, okay.
So yeah, the answer for this is no.
If you cannot do dot backward without telling Required dot Grad is good.
Because if you're not telling Required Grad, if you're not telling PyTorz that,
okay, later I might need to do the backward pass for it.
How can you do the backward pass?
## [89:00]
It's a way of saying to PyTorz that, okay, later I want to do dot backward,
later I want to calculate the backward pass.
So if you want to do that, you have to initially say that to the tensor or to the PyTorz,
that for this particular operation, for this particular tensor,
store its computation graph, store its gradients.
So later I can come back to it and calculate my dot backwards.
Now, if I, if I ask you again, what is the answer?
At least this time you might know.
I've already told the answer.
Can we do this?
Yes or no?
No, no better.
So the answer for this is no.
We cannot, because we initially, we tell PyTorz that, okay,
for this particular operation, I want you to store it.
Because later I will do dot backwards.
So we'll tell it first.
## [89:30]
It's a computation.
What is the gradient?
People might ask.
People are asking what is a gradient?
Yeah.
What is a gradient?
I also don't know guys.
What is a gradient?
A gradient measure the rate of change.
So it's basically, if you have done differentiation,
if you have passed your 12th class, you have done it.
So I'm telling you have done it.
This is, yeah, I don't know how to explain this image,
but the slope of this is basically gradient.
Let me do poll again.
That now do we understand these two different things?
First, it's required grad, which is a way of telling PyTorz that,
## [90:00]
please store the gradients.
Please store the state of this tensor at each step.
So later I can, I can come back to it and calculate my way backwards to,
from my loss to initial value to see how much of that it affected.
The second is grad 0, which basically tells PyTorz that, okay,
after each step, please zero out my gradients.
Because I might, I don't want to accumulate.
If you want to accumulate, don't worry about it.
If you, if you don't want to accumulate,
you have to call this function again and again,
after every time you call it backwards.
So do we get, now do we understand these?
Now do we understand both these functions?
Cool.
Yeah, 87.
## [90:30]
I'll open that once and then see.
Yeah.
Why do we need backward pass?
Because they, so initially we learned that we calculate loss.
And the final goal of machine learning is to minimize that loss.
How do we minimize that loss?
For us to minimize that loss, we want to change something in the initial positions,
right?
Backward pass or gradients is a way, which tells us that, okay,
how much of the initial values affected our final answer?
## [91:00]
So our final answer is loss.
And our initial values are whatever the input of the neural networks was, right?
And then the weights that come in between and all of that.
At each step, we have something we have inputting or something we are,
you know, some, some weights are there at each step.
Dot backward tells us that how,
how much at layer one are affecting the score?
How much numbers at layer two are affecting these scores, this final score?
How much at layer three, how much at layer four?
So gradients are required for this reason.
It tells us that, okay, how is the initial value affecting my final value?
By how much the initial value is affecting my final value?
Okay.
For the people who didn't understand six and 12.
Okay.
Let's see.
The first equation is x square, y is equals to x square.
## [91:30]
If you find it, let me write it here.
The first one is y is equals to x square.
If I ask you to find dy1 by dx.
Let's see.
If I want, if I ask you the differentiation or the gradient of this,
what is the answer?
Let me open chat.
What is the answer?
So yeah, two x, two x, two x, two x, yes.
The answer is two x.
Two x, right?
And we have defined that tensor.
X is a tensor, which is a scalar tensor, and it has a value three.
## [92:00]
So what do you think the value of the gradient would be?
Two x in which x is three.
The final value is six, right?
So this is how, when we calculate y1 dot backwards,
and then we print it out, the first value comes out six.
Then we have again, the second equation is again,
y2 is equals to x square.
y2 is equals to x square.
Again, the dy2 by dx would be two x.
And then again, two x is equals to two times three, which is six, right?
This time, my gradient is saying 12.
What does it tell you?
This tells you that PyTorch by default, you know,
## [92:30]
does not delete the last one, but it keeps the last one.
Okay, my last was six.
Then we again need a backward pass.
Then we again calculated the gradient.
This time the gradient again came out to be six.
I also earlier had six.
So six and six are 12 now.
This x dot red dot zero is basically a way of telling PyTorch that,
okay, after each step, please zero this out.
So when I call this before the second function,
it will basically tell PyTorch that,
okay, please you have calculated six.
Great.
Now zero it out and again, calculate it.
Okay.
Now you have calculated six again.
Please again, zero it out and calculate it again.
So now you can see all the three different gradients
or the three different backward passes,
all of them have same values since,
because we know zeroed out the gradient
## [93:00]
before doing the next calculation.
Cool.
Now do we get it?
Great.
Cool.
That answers the queries that the chat had.
Other than that, did we have anything else?
Yeah.
Why does it backward need grad?
Yeah.
Because dot backward is basically,
dot backward is basically calculating the gradient for everything.
It's the same thing.
So now you also understand why is it getting six and not,
why is it getting six then 12 and then again six?
It is basically like it accumulates.
And by default PyTorch does that.
When you tell it not to do it,
it does not.
And then it returns 666.
## [93:30]
I'll go slow as well.
So, okay.
We have inputted something.
This is the CPU time.
We are basically calculating.
We are doing a comparison between CPU and GPU.
Show you why GPUs are better for this thing.
We have already learned that if we do two and then we enter the device,
CUDA means GPU, which are NVIDIA.
And if you don't do it, it's basically a CPU by F.
So if we plot it out, let's see.
Let it run.
Let it run.
So we are calculating for 100 cross 100 matrix,
500 cross 500,
## [94:00]
1000 cross 1000,
2000 cross 2000 and 4000 cross 1000.
So these are the results.
400 cross 100 matrix, CPU took 0.09 milliseconds,
GPU to 0.07 milliseconds.
Yeah.
Okay.
Not much difference.
So why not just use GPU?
Okay.
Let's increase the sizes.
500, 500.
CPU is now 40 times slower than GPU.
Let's increase the size more.
Let's increase the size more.
So you can see as the size increases,
basically the 40% stays default.
Now that okay,
roughly GPU is now 40% faster for these matrix multiplications.
That is just a general trivia.
And if you see the graph that okay,
100 and 100, this is the GPU, this is the CPU.
And this is just for you to,
this is just for showing you guys that why
## [94:30]
doing these calculations of CPU is slower
and why doing these calculations of CPU makes much more sense
as they are more faster.
Cause because higher number of cores CPU has,
and it can do your simple multiplications.
That is why CPU is used.
Yeah.
This is again.
Let's go back to our slides.
We understand dot two.
And we understand dot backwards.
We understand it.
We understand that operator as well.
We understand dot view.
We understand dot permute.
We understand this.
Okay.
The big one.
We have just learned,
or we have just,
you know,
seen a gist of it.
That okay,
autograd is something.
We now know the name of autograd,
## [95:00]
but before this,
it's basically calculating dot backwards.
Dot backwards is basically a way of,
you know,
dot backwards is basically the autograd.
Autograd is basically automatic gradients.
So PyTorch offers us.
PyTorch is an automatic,
automatic gradient engine,
or automatic differentiation engine,
which will calculate the gradients or differentiation for us,
for any given equation.
So how does it do that?
PyTorch tracks everything.
PyTorch tracks every operation.
So imagine you input x,
you start with x,
and you say to PyTorch that
requires grad true,
which basically tells PyTorch that,
okay,
for this x,
I'll track each and every operation in which x is involved.
So let's say x goes to 10 different operations.
So PyTorch will track all these 10 different operations.
## [95:30]
And when at last we ask x dot backwards,
and when we call this function,
the PyTorch will basically go back these 10 chains
and see how that finally affected x,
or how the final value is affected by the initial x.
And then based on that,
we can, you know, change and tune it up.
And that is basically how training is done.
So let's look at this slide.
This is why PyTorch exists.
Yeah, the initial way or the initially PyTorch came out
with just an automatic gradient engine,
because it can calculate these gradients for you.
It can track every operation.
It will build a computation graph.
And then when you call it backward,
it will go back each step-by-step and see,
okay, what change, what change, what change.
## [96:00]
this, this, this, this, this, and reach to the initial value.
So you do a forward pass.
Then you, okay, the forward passes
from one layer to another and another layer to another
self-attention, multi-head attention, all of that.
And then finally, when you calculate the loss,
you, okay, the losses,
let's say it comes out to be x.
## [96:30]
You want to calculate,
you either want to lower the loss.
So you want to calculate, okay,
how my initial value is affected.
Who will tell you that?
The gradients will tell you that.
So you call x dot backwards.
It goes back, you know,
the whole chain of it and tells you that,
okay, this, this, this, this, this,
this is how much it affected the final value.
This is how much it affected the A, B, C, D.
This is how much A affected.
This is how much B affected.
This is how much C affected.
And based on that you will tune,
your neural network will get,
the weight of it will get updated.
And then again, calculate the forward pass,
calculate the loss, and then see, okay,
loss, you know, went down a bit,
but I want to, you know, even lower.
And again, calculate the gradient.
Again, do the same thing.
This is why initially PyTooth came out.
From then it has been, you know,
improved a lot.
I did a lot more functions,
## [97:00]
making everything easy.
This is again,
the thing we just did is put it on code.
We basically make a scalar tensor.
We tell PyTooth to track it,
which basically is required,
that is equals to true.
Then we define a simple function,
which is x squared plus five.
And if we differentiate it out,
it will basically be two x.
The final value would be four.
So yeah, you can see the final value
is here in the four as well.
So instead of us writing it manually,
that okay, d y by dx is equals to two x,
and us telling you all the rules of differentiation
for everything we are doing in,
you know, big imagining GPT-5.
People were doing this manually,
you know, spend their lifetime
just calculating the gradients of it.
So PyTooth dot x, y dot backwards,
help us in that.
And this is how that x computation graph looks like.
## [97:30]
It starts with x.
Then the first operation was,
you know, it was squared.
Then the next operation was,
it was added plus five.
And then the final operation was that,
okay, it became y.
Now from y,
when we call dot backwards,
it will go back to the okay.
What did plus change?
Then what did square change?
And what did x initially change?
So if we follow that chain back.
Back propagation is just a reverse
travel cell of the graph.
So at start,
when we tell the PyTooth,
okay, please track it out.
The PyTooth will track it every step,
every,
it will make a computation graph out of it.
That okay, initially we had x,
then we squared it out,
then we added something,
then we removed something,
then we multiplied,
then we divide,
then we did this,
then we A, B, C, D, this, this, this,
this, finally go to our final value,
which is y.
## [98:00]
Now when I call y dot backwards,
it will come back and see,
okay, how much everything was affected.
Do we understand this?
Do we get the idea behind the initial
PyTooth version of automatic gradient?
Nice 90.
Cool.
So when we tell PyTooth to track out,
track some number,
track some tensor,
basically, you know,
start with x,
then what was the next operation?
What was the next operation?
What was the next operation?
If I build it out in Xceledro,
let's say this is Rx,
we tell it requires grad is equals to true,
## [98:30]
requires grad is equals to true.
This basically tells PyTooth that okay,
for this,
every operation that is done on it,
please store it out.
So there might be different operations on it,
this, this, this, this, this,
then this,
and then we think just yeah,
it from here,
when do you know,
it was squared out after that,
five plus five was added to it,
after that,
you know,
divide by two happened.
This is enough.
And after this,
## [99:00]
you know,
the final value,
it became Y.
This is how it will,
you know,
this is how PyTooth will build everything up
and you know,
build a computation graph of it.
And when we call dot backward,
what would happen is basically,
it will go back,
okay,
how much by two this changed,
how much plus affected my final value,
you know,
adding this,
did it affect my value?
No.
Raising it by two,
did it affect my value?
Yeah.
It affected my value by two times.
How does it find that two times?
Because when we,
you know X cross two,
and we know X raised to power two,
the differentiation for it is two X.
So it is basically telling that,
okay,
this affected,
this basically doubled my X.
So this is,
this is how it affected.
So if I want to,
you know,
remove or lower it out,
I have to lower X,
because the next step is doubling it up.
## [99:30]
This way,
this is just an,
you know,
way of telling you in a small fashion,
that how does it all affect,
that how I,
by two affected,
how plus five plus five is just a scalar value.
And it will just zero out
when you are calculating radians,
or,
you know,
doing differentiation for it.
So it is not affecting in any way.
Then raised to power two is affecting in very formal fashion,
which is basically,
it is doubling out the initial value.
So yeah,
it will,
it will tell us that,
okay,
the final value,
the X is getting doubled at this stage.
So we might want to pay attention that how X,
if you want smaller,
then we want the initial value to be slower,
smaller.
If you want something higher,
then we can,
you know,
increase the initial value.
Because at the next step,
we are doubling it up.
So this is how pi torts build a graph for it.
And then when we call it dot backwards here,
## [100:00]
it will go back every stage and calculate that,
use the computation graph
to see how it's changed.
Do we now get it?
This was a study cap of photograd.
Cool 88.
Yeah.
Let me open chat for the rest of the people
to see what the questions are.
## [100:30]
Yeah.
It actually ran on my system.
So when,
yeah.
So when you use Collab,
you are allowed to have a free GPU.
So I use that GPU,
you know,
show you the difference between CPU and GPU.
And basically the way of,
you know,
choosing a device for our computation is dot two,
which we already talked about.
So when you do dot two CPU,
it will use CPU.
And when you use dot two GPU,
or dot two CUDA,
it will use your GPUs.
How it's 12.
How is it 12?
Okay.
We're back to this question.
How is it 12?
So basically it is 12,
because we are not zeroing out the gradient
after our first dot backwards.
And if we not zero,
## [101:00]
if we are not zeroing it out
after our first gradient,
pi torts assumes that,
okay,
we don't want to zero it out.
We want to continue.
And then we calculate the next one.
It is again six.
So six plus six is 12.
So that is deported.
But if we zero it out there,
so you can see it is 12 here.
But if you know,
instead of we zero it out that,
okay,
first one done and please zero out my gradients,
then again do it.
And again,
zero my gradients and then again do it.
This is how,
if you see it now,
this is six,
six,
six instead of six,
12,
six.
This is how six is happening
because of this computation graph.
It is so fast.
The TensorFlow uses the same thing.
That's yeah.
TensorFlow is not used anymore
in the industry very,
very badly.
It has its flaws.
You know,
it's not that well written.
## [101:30]
It is not that well maintained.
But if you talk about the Autograd engine,
yes,
this is how Autograd is computed
in every Autograd engine.
You build a graph for it
and then you traverse backwards.
Yeah,
I will start the project soon.
But yeah,
we need this information
because,
you know,
projects,
if you really think about what's,
you know,
how hiring is going right now,
it's not,
you know,
people are not that much paying attention
to how closely you will your project.
Claude can show projects
better than me,
better than you guys,
right?
In very less time.
So what matters is basically,
what are your intuitions about things?
Do you understand things deeply?
Are you good in CS?
You know,
generally,
are you good in computer science
or machine learning
or whatever field you are in?
These things.
So don't focus on,
you know,
blindly start making 10 different projects
## [102:00]
because I can,
you know,
start 10 cloud code instances
or start 10 codex instances
and make 10 different projects.
So that doesn't really matter right now.
Cool.
Let's go back to our slide.
So we have done a big part of,
you know,
PyTorch.
So we'll see.
Yeah,
this is just a way of showing that
if Autograd was not there,
how do we do it?
So this,
we have to write
that how loss change.
Yeah.
So if this was not there,
we have to define that.
Okay.
After loss,
how about change?
Then when we move another layer,
that what are the gradients?
Then when we move back a layer,
what are the gradients?
Then we have to calculate all that.
But now we can just go dot backwards.
## [102:30]
It is reliable.
It is fast.
It is scalable.
We can do for it.
Dot backwards.
Even for GPT 5 people are doing this.
Even if you train your small model,
you can do GPT.
Dot backwards.
Yeah.
Cool.
Let's start.
If yeah,
basically these,
this is the homework for you guys.
You can say you have to build,
start with what we did.
You have to start building a neural network
in PyTorch.
I'm saying,
I'm just showing you how you do that.
So you basically define a class,
which is a simple net,
or you can name it anything.
Then you,
in that class,
you call an nn.module.
nn.module is a way
in which PyTorch understands,
okay,
you are defining this as a model.
You will define different layers in it.
You will do different transformations in it.
And then you will also define
## [103:00]
nn.module assume
or wants you to define this forward function as well.
What is this forward function?
This is basically the forward pass
or how the data will move in your,
this layer or this model, right?
For this neural network,
how will it move?
It will first move to the layer one.
After that,
it would move to our relu function,
which is an activation function.
After that,
it would move to our layer two,
and then it will return the value.
So when you are using nn.module,
PyTorch is saying you that
in the init,
define the different layers you have.
Different activation.
This is layer one.
This is layer two.
In layer two, you have relu function.
Then you have another different layer.
And then it asks you,
in dash just in it,
define me every layer you are saying
## [103:30]
or every layer you're going to use.
And then also define a forward function,
which will tell how the forward pass will happen.
Yeah, yeah.
The nn.linear you are seeing
is basically just a way of,
you know,
linear is basically a linear model
or a simple unit.
So nn.linear is 784,
basically creates a matrix of 128,784.
And it's basically,
yeah, when the data goes through it,
you can do this.
Whenever the input comes in,
it will multiply by the weight transpose
and gets bias added to it.
This is what nn.linear is doing.
So if we,
you know,
go back to nn.
Let's see what PyTorch says about it,
nn.linear definition.
## [104:00]
nn.linear is a PyTorch mu.
Yeah.
So the same thing,
it takes the number of input features,
number of output features.
So 784 input features,
256 output feature.
So it will create 784 different neurons
and then the 256 output neurons
and then do different calculations
between them,
which is your input.
This is,
it will do these calculations
between these nodes.
It will take 784 values
and it un-use 256 values.
That is what we have written in the slides
that it will take 784 values
and take 128 values.
If you see in the next slide,
it is taking 128 values,
128 input values.
Why?
Because on the,
because in the earlier layer,
we defined that,
okay,
when after moving to this layer,
we'll have 128 different inputs.
## [104:30]
So the layer 2 will start from there
and that,
okay,
from these 128 different layers,
I'm taking these in
and finally making them,
you know,
bringing them down to 10 different values.
And this is how our favorite password.
So when we,
as your homework or as your assignment,
when you will build a simple neural network,
we'll basically go this out exactly
and see how does that work.
Let me see if we have anything else.
Yeah, this is what.
## [105:00]
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
## [105:30]
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
## [106:00]
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
## [106:30]
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
## [107:00]
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
## [107:30]
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
## [108:00]
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
## [108:30]
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
## [109:00]
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
## [109:30]
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
## [110:00]
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
## [110:30]
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
I'm going to be able to do that.
Because we are going backwards to do it for us.
Cool.
## [111:00]
Yeah, this is again the same thing.
We are just applying it to our matrix now.
So I'll let you guys see this and not me explaining every torch or everything.
But yeah, this is again if we calculate manually and by hand.
Manual dial is the same and even by autograd is the same.
So it tells you that, okay, nothing is, you know, wrong happening with autograd.
But it is just faster than or it is just, you know, more scalable than doing it by hand.
Cool.
As the last part of the class, we'll, you know, train a neural network to classify different images
## [111:30]
between zero and nine.
But before that, let me see if we have anything left in the class.
So this train.py is the most used code lines.
These are the five most used code lines, which basically tells that, okay, initially forward
pass my model.
Okay, for my model, I passing the input, do the whole forward pass, which will basically
that, okay, for my whole transformer model, this is the input or these are the input, whatever
the embed it says, do the whole forward pass.
Second thing we do is basically calculate loss.
## [112:00]
This criterion can be mean squared error loss, L2 loss, L1 loss, whatever loss you want.
L2 loss, whatever loss you want to lose.
But yeah, the second step is basically calculating the loss.
The third step is basically zero grad.
Why zero grad?
We have, we already know why we have to do zero grad.
Because if we do not, it will accumulate.
We do not what accumulation in training cause, right?
Because it can heavily affect our results and, you know, can go in a wrong way.
So we zero out our gradient.
Then we call loss.backwards that from loss, go back.backwards so that you can calculate everything
## [112:30]
and see how everything affected everything.
And then, yeah.
Then move to the next step towards step basically.
Yeah.
That is done.
Update the weights and then start the grading again.
So for epoch.
So we are doing it for 10 times.
So basically forward pass.
Loss.
Basically forward passing, calculating the loss.
Zero the gradients.
Calculate the backward pass.
Update the weights.
Then again, forward pass.
Loss.
Zero gradients.
Backward pass.
Backpropagation.
And then update the weights.
## [113:00]
These are the five most common line you will see in every big companies code.
These are the, these, this is what GPT-5 is doing.
This is what Claude, Claude is doing.
This is what DeepSick is doing.
This is what Quen is doing.
All of that.
So these are, these five lines are also called hard to beat off every deep learning models.
Because yeah, we have, we are just doing the same five steps that we are doing a forward
pass for a whole transformer model.
Then we are calculating its loss.
Then we calculate its backpropagation.
Then we update the weights.
And then yeah, do it again a million times.
## [113:30]
Cool.
So yeah, the slides are done.
Let's go back to us code.
But before that, I'll just, you know, open the chat a bit and see what general questions
are there.
So let me do that.
But yeah, we have basically learned a lot about PyTorch today.
So the people who are saying that we are not going to go to PyTorch, here it is.
## [114:00]
Okay.
Does PyTorch run CUDA internally?
Yes.
PyTorch is written in C, C/CUDA.
It uses CUDA, you know, do the gradient or do the, you know, what is CUDA for the people
who do not know CUDA?
CUDA is basically the way it is an efficient way to, you know, code or program these GPUs.
And PyTorch runs and all that.
Okay.
## [114:30]
The internet is unstable.
Let me just wait a second.
Let's see.
Lag, lag, lag.
Okay, get it.
Yeah.
So I hope the internet speed is good.
Yeah.
No more lagging.
Does PyTorch run CUDA internally?
No.
## [115:00]
Yeah.
So the answer is yes.
PyTorch is written in C and CUDA.
It uses that, you know, apply different things to different kind of calculation.
For the people who does not know CUDA, CUDA is basically a programming language, which is
basically used to program GPUs, specifically NVIDIA GPUs.
NVIDIA has given that out to developers to, you know, write different optimized code for
GPUs.
That answer your question.
When we need to accumulate grad value in backward and when to make it zero?
For most of the cases in machine learning, we make it zero.
But imagine if you are, you know, doing something in which, yeah, for different experiments,
## [115:30]
you might need to accumulate.
So PyTorch by default, you know, chose to go with different values, chose to go with a
way which basically accumulates it by default.
Because in many things, it doesn't matter really.
But in our case, we have to update the weights after each step.
And we do not want, you know, the previous calculations to affect our current calculations.
But if that doesn't matter to you, it's okay for you to do not clear this gradient out after
each step.
Cool.
## [116:00]
Let's open chat again.
I see do not repeated questions.
Yeah, we'll get those slides.
Don't worry.
Anything else?
Slide, slide, slide, slide, slide, slides.
Why is TensorFlow losing?
I mean, yeah, it's same for every open source repo.
Why open source repo starts loose?
Maintainers not, you know, being heavily involved in the program.
People not actively contributing to it.
It not, the competitor of it is doing very well.
## [116:30]
So people, you know, moved it to off.
And then also the hope of the people working in TensorFlow, you know, kind of went down because
they see, yeah, they were not even, not enough maintainers, not even contribute, not enough contributors.
So all these things basically results into an open source project, you know, going sideways or going downside.
So that is why, I mean, nothing.
I, so yeah, generally towards TensorFlow developed over time.
more than that.
## [117:00]
CUDA versus CC is another language.
CUDA is another language.
CUDA is special.
GPUs, there's fun things to explore, can explore.
Bro, NNR important here.
Recap the neural network load.
Yeah, I'll do, I'll do.
Slide link, slide link.
I'll do, I'll do, I'll do.
I mean, you don't know where the gradients are stored exactly.
## [117:30]
So rather than, you know, finding that out.
PyTorch has given that, okay, this point does point to this gradient.
So instead of you finding which pointers points to which gradient, which is stored where in your memory,
that dot grad dot zero handle it.
No lag, no, it's fine.
Thanks.
So, yeah.
No, no, no, I'm just looking at questions.
And then after that, a quick recap.
And then I'll, yeah, we'll end the class on that.
Apart from slides with resources, I'll share you a video about a guy who's explaining tensors.
## [118:00]
And then something about, you know, basically linear algebra.
Can you see the open?
Yeah.
I mean, yeah, I've done the setup again.
X grad is six, but X is three.
How?
I mean, what is this?
X dot grad is six, but X is three.
This is.
Let's go back.
Which is the gradient of X square is two X.
So when you put three into X, two into three, six.
## [118:30]
So that is why it's six and X is three.
But after the second backward, it's 12.
Why is it 12?
Because you again do this six plus six is 12 and you are not clearing out the first value.
So if you are not cleaning out the first value, both, both first and second gets added.
And that white results into 12.
Hope you now understand it out.
I mean, yeah, assignment is up for today is basically, you know, coding everything we have done in NumPy into PyTorch.
## [119:00]
And then also, you know, self attention, multi-head attention that also as well.
I mean, yeah, this is, there's no such assignment.
I mean, yeah, what else do you expect in this?
We obviously even myself cannot obviously train GPT-4, right?
Because neither do we have the data, neither do we have the GPUs, neither do we have the, you know, a lot more stuff that is going on there.
So we do not have that, right?
So why would something like that?
So we just basically scale it down that, okay, this is how it's done.
## [119:30]
It's now, now just assume that it's being done at thousand times more scale.
And that is how stuff happened.
Who learns Kuda specifically?
If you want to, you know, do GPU modifications or, you know, GPU optimizations.
So there are a lot of companies like Fairly, if you've heard of, they basically take open source models and, you know, close source models and update them based on their GPU kernels.
They have written their own GPU kernels, which are faster in some way and slower in some manner.
## [120:00]
So if you want to, you know, join companies, which are, you know, actively focus in these directions, CUDA, C, Triton, these three languages are, you know, a good thing to learn.
Let's open chat.
You just have to understand it.
I mean, there's, you, as I said, you cannot go and train GPT-4 after this course, right?
There's a lot more stuff that goes into that class.
These are just for showing you that what goes behind that these simple things are the reason GPT-4 is there.
## [120:30]
So, yeah, that is it.
I mean, yeah.
I answered it.
We cannot just train it, right?
Yeah.
GPT-2.
Yeah.
I mean, yeah, it's now we have the, all the things necessary for it.
We have PyTorch.
We know how neural network work.
We know how self-attention work or multi-attention work.
So you can easily train that out.
Okay.
Let me do a quick poll.
Let me do a quick poll.
And then we, we can start.
## [121:00]
Oh yeah.
We can end this class too.
Cool.
Do we understand everything?
Is everything clear?
Yes or no guys?
I tried to answer a lot of questions.
Great.
Great.
Great.
Cool.
90%.
That sounds like a plan.
So, I mean, yeah, a fun class.
Actually, you learned a lot about PyTorch.
I mean, the obvious things after to do.
Let me just try to do this.
Go to PyTorch.org and see different functions and see how vast it is.
## [121:30]
Let me hear.
Okay.
What was it?
Implement whatever we have done in NumPy.
Implement whatever we have done in NumPy to PyTorch.
What else?
Add the tensor video I have shared.
I will hit it.
I will hit it.
Okay.
Okay.
What was it?
Implement whatever we have done in NumPy.
Implement whatever we have done in NumPy.
Implement whatever we have done in NumPy to PyTorch.
## [122:00]
Implement whatever we have done in NumPy to PyTorch.
What else?
Look at the tensor video I have shared that I will share.
Now you can start looking into three blue, one brown videos about.
## [122:30]
Now you will be able to understand them more deeply that however you say that, okay, this
is how lowest goes down.
You will now be able to follow because we have done a lot of more part of this.
We have also done more, you know, optimization stuff like KVCache and all that and how, you
know, first token comes out to be slow and then other following tokens are very fast.
All of that.
I mean, there are a lot of more optimizations like, yeah, multi, what is it?
KVCache, then, you know, query.
## [123:00]
There is one optimization for query.
Then there is multi-hat latent attention.
Then there is deep seek, sparse attention.
So a lot of these optimizations, we will see if we want to do that.
I think people are generally bored by the, you know, theory and how these things work.
But if you look at, I mean, if people didn't understand this, deep seek would have not come
out with a multi-hat latent attention.
So yeah, that is why intuition is necessary.
That is why these basic things are necessary.
Even after AI.
Cool.
That is the answer.
## [123:30]
These are the to do's.
I'll share the link.
I'll share the slides.
I'll share the slides.
I'll share the links to the videos.
Cool.
Okay.
Nice.
Let me do a final poll and then we can end this class.
Hope I was able to, you know, teach you something else today.
I don't know.
I don't know.
Cool.
40, 30, 20, which is here.
40, 30, 20 is good.
40% is excellent.
Yeah.
Almost 40% is excellent.
Very good.
Thanks guys.
For the people who are saying average.
Yeah.
Might be a bit slow for you guys.
Might be a bit too fast for you guys.
## [124:00]
But yeah, if you don't understand the previous thing that we have done.
But then yeah, obviously the answer would be average.
So yeah, just go look at them.
You understand anything you did not learn in this video.
You can basically go and recap it.
I'll try to explain it everything twice and thrice.
So yeah, please do that.
Cool.
Cool.
Cool.
Cool.
40, 30, 20, which is here.
40, 30, 20, which is here.
40, 30, 20 is good.
40% is excellent.
40% is excellent.
Yeah.
Almost 40% is excellent.
Very good.
Thanks guys.
For the people who are saying average.
Yeah.
Might be a bit slow for you guys.
Might be a bit too fast for you guys.
Yeah.
Please do that.
Cool.
## [124:30]
Let me see chat.
What are 3B, 1B videos?
Yeah.
I'll ask Mikey to share those.
Writing Kuda kernels are considered complex.
Yes.
Please don't slip it.
Yeah.
I will try.
But yeah, people, you know, message a lot that you, theory, theory, theory.
But how do I tell them that theory matters the most right now?
We can build 10 different projects.
You can build 100 different projects and can't get a job because you know.
I can, I mean, very true that I can start a hundred different load code sessions, a hundred
## [125:00]
different codec session.
And each can build, you know, better products, better projects than most of the, most of the
people even better than me if I, you know, start from scratch.
So why would I even, you know, focus on that when something can be done?
I should focus on something that is not done.
Something that people are not learning.
Right.
That is just a general idea.
Yes.
Yes.
Yes.
Yes.
Yeah.
I'll share some, I'll share the, uh, linear algebra playlist as well.
3B one way video, the tensor video as well.
## [125:30]
Cool.
With that, I'll see you in the next week, guys.
I'll share all the links with that.
Bye bye.
Have a good night.
Happy Valentine's Day to all.
Happy Valentine's Day to all.
Yeah.
