# DSA 28 | Binary Search Trees - 2

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
Hey guys, leave me.
It's starting in a couple of minutes.
Can I go out of some issue with my script pad?
I'm not even sure what's going on here.
We need to start.
Okay.
Trees, one recording is not available.
## [01:30]
I know that's fine.
You don't need to worry about it.
There's nothing much covered in that class.
What you need to worry about right now is my Apple Pencil is not working.
Hi, Shadid.
Hi, Ananya.
We are going to solve binary search tree problems.
So, yeah.
Just a second.
This is a problem.
Why this is not working?
Yeah, I understand.
But we have to make a few classes.
So, if you experience a bit of overwhelming, you can anyway go and re-watch the lectures.
## [02:00]
Otherwise, you would be lagging behind a lot, right?
That's also not good.
Okay.
We'll wait for a couple of minutes just to see why this is not working.
I don't know.
It's just maybe one minute.
So, yes, it's very difficult.
Okay.
You can ask any questions if you have.
You keep on asking a lot of questions.
So, this is a good time to ask the questions.
And while I try to do something about this.
## [02:30]
Aptitude Prep.
I never prepared for Aptitude.
But I think, I don't know.
It's been quite long.
There are some websites I think can follow, like, FreshersGate or something.
Prep.
Prep.
Prep.
I don't know.
I forgot the name.
But, like, it's something that is available.
I think there's a site called Indiabix.
I practiced once on there.
So, yeah.
Yeah, I mean, there are YouTube videos as well.
Good mock interview sites.
Pramp.
You can check this out.
## [03:00]
Or if you guys are interested.
Like, this is just an idea that's been floating.
If you guys are interested to come over to my YouTube channel for a mock interview,
you can let me know.
Like, we can have mock interviews and upload it over my YouTube channel.
So, for others to understand how the tech interview looks like.
But, again, like, this is just, there's nothing concrete planned as of now.
It's just an idea I was just trying to throw it around.
Wait, I need to, what's wrong with this, man?
Cheating in a way, I don't know.
No comments.
## [03:30]
How many topics are left?
DP, graphs, rise, binary search.
And a couple of, maybe one miscellaneous topic here and there.
What's going on, man?
Never distorted my iPad.
Segmentaries we are not covering because, see, there are a lot of, anyway, a lot of topics,
right?
But there's no point in covering the topics that are not really asked.
Like, there is also square root decomposition.
But these are things that are not asked.
If you want, I can cover it.
But they are not really asked.
October end, that's the, that's, that's something we'll try.
## [04:00]
Max November.
That's it.
How is the switch of the iPad?
I don't know.
What's wrong with this?
I think I have the charge rate.
I think we have to redo without the iPad.
Oh, there's no charge, it seems.
Charge.
Hmm, now it's working.
Finally.
Thanks, God.
## [04:30]
Thank God.
Okay, so let me rejoin.
Okay, we'll start the class now.
I think we're already 8, 10.
Yeah, my YouTube channel is Sridthi Dutta.
I will link my channel in the description here.
This is my channel.
There's a very nice graph playlist.
You can go and check it out.
## [05:00]
I will tell you what are the things that you can check out on my channel.
There are a lot of videos, but there are like 239 videos.
But there are a couple of nice things which you can definitely check out.
One thing is, you can check out my Java playlist, right?
Just a second.
Let me just quickly.
Yeah.
You can check out my Java playlist.
You will have a few Java tutorials over there.
There are three, four good videos.
And then you can check out this DSA Patterns playlist.
And the other playlist that you can check is the Graphs playlist.
These three playlists you can check out, right?
It is going to definitely help you a lot.
Cool.
Cool.
Now let's start the class.
## [05:30]
So yeah, so we are learning binary search trees, right?
Cool.
So the first problem that we're going to solve today is, so we last, we solved a couple of problems
last day, right?
We solved two sums.
We saw that in order is, you know, in order is sorted, right?
And we also solve this problem, recover binary search tree.
Then we solved this problem, kth smallest element.
And we solved the iterative version of that in order approach, right?
So now and today, what we are going to solve is, we are going to take that, you know, so
I told you, right?
In order traversal, in order traversal of a binary search tree, in order traversal of
## [06:00]
a binary search tree is always sorted, right?
It's always sorted.
Please remember that it is a binary search tree and not a binary tree.
If it's a binary tree, then it's all random.
But if it's a binary search tree, always remember that the in order traversal is going to be
sorted, right?
Now, having said that, I'm now telling you, I'm giving you a question, right?
Because this property is something that we are going to use a lot in today's class, okay?
So now, there's a very important question that we're going to solve right now, and that
is the, given a tree, right?
Given a tree, find me the in order successor.
Find me the in order successor.
This is probably a premium question in read code, so you can check this out in other platforms,
## [06:30]
right?
Anyway, so what does this mean?
What does this mean?
So this means that you're given a root of a binary search tree, right?
Again, this is of a BST.
Mindy search tree, right?
So 2, 1, 3, right?
So you'll be given a tree, and you'll also be given a root.
Sorry, you will be given a tree, and you will be given a node, right?
And you have to tell that, let's say for node 1, what is the in order successor, right?
So now, what does the successor mean?
Successor means the node that comes just after 1, right?
And in order successor means that if you write down the in order traversal of this tree,
for example, if you write down the in order traversal of this tree, it could be 1, 2, 3,
## [07:00]
in sorted fashion.
So now you have to say, if for 1, what is the in order successor?
That means that if you write this tree in in order fashion, what is that node that
comes just after 1?
And in this case, the answer would be 2, right?
Let us take another example.
Let us take 5, 3, 2.
Let us, like, these are all BSTs, right?
And 6 and 1, right?
So now you're asked to find the in order successor of the node 6, right?
So now let me write it down.
Let me first write down the in order traversal of this binary search tree.
So it's going to be in sorted fashion.
So 1, 2, 3, 4, 5, 6.
Now what is in order successor?
Like, what is the node that just comes after 6?
If we traverse it in in order fashion, it is going to be null because there is no node.
What if I told you what is the in order successor of 4?
## [07:30]
The in order successor of 4 is going to be 5.
That means we should return this node, right?
If I tell you what is the in order successor of 2, in order successor of node of 2 is 3
because 3 comes just after 2.
If we write it in order again, this is, therefore 3 is the answer.
So the question is very simple, right?
What is the in order successor?
Find me the in order successor of a given node.
If the in order successor doesn't exist, in case of 6, we saw it is null.
So we will return null.
Otherwise, we will return the node.
Thanks, Ash.
Okay.
So, see, Ayush, I, okay, so though I'm not taking interviews for Google right now, I don't
want to, but again, like, I'm not supposed to divulge any such topics or, you know, interviews
## [08:00]
for specifically for Google that I'm not allowed to, but having said that, this is one thing
that I would mention definitely for any of the companies that you're interviewing for.
Graphs is going to be very, very important, meet any companies.
Dynamic programming is also going to be very, very important, and Threes is also going
to be very, very important, especially Threes is a favorite topic for Amazon.
So the last four topics that we're going to learn, like, normally what
happens now, you would expect two questions in a coding interview.
So one question can be anything.
It can be ad hoc, it can be priority queue, hash maps, anything.
It can range from anything, right?
But the other question is always going to be either from graphs, either DP or Threes or
my research.
My research, the theory falls in the ad hoc one, but these three topics, graphs, Threes
and dynamic programming, there always has to be one question somewhere down the line,
## [08:30]
more than one question, not just one question.
We cannot crack any interview in any fang company, fang type of companies, not just fang,
fang type of companies, if you are not very versatile with these three topics.
Now, I'm not saying if you're just doing these three topics and neglect the other topics,
if you still crack the interview, no, because as I told you,
50% of the question would range from this topic, but what about the other 50%?
For the other 50%, you have to, like, study other topics as well.
Cool.
Now, coming back.
Have you understood the question, guys?
Is the question clear?
It's a very important question.
Is the question clear?
## [09:00]
Okay.
So, 60% is clear, but I don't know why people, 20, why 20%, I don't know, I don't know
why you guys don't understand the question.
Please ask the doubts.
Please ask the doubts if you have any.
Question needs to be clear.
That's the first thing.
What it is saying is, there's a binary search tree, there's a binary search tree, and you
are, basically, it is asking you to find the in-order successor.
Now, how do you find the in-order successor of a binary search tree?
It's very simple.
Consider this, that you are doing an in-order traversal of the binary search tree, and you're
writing it down in an array, right?
Now, it is saying that for a given node, for a given node, find me the node that just
comes just after the, just after that node, in-order, in-order traversal.
So, let's say this is the array.
This is the in-order array.
## [09:30]
And how do you get this array?
You get this array by performing an in-order traversal of this binary search tree.
Now, it is saying that I'm giving you a node, right, which is basically an element in the
array.
Find me the node that just comes after this node, in this array.
So, if I ask you the in-order successor of 4, for this tree, right, it should be 5, because
5 comes just after 4.
If I ask you the in-order successor of 6, it should be null, because after 6, there is
no other array, right?
Now, the question is, how to, okay, now, no more generic questions, let's focus on the
topic, otherwise, we will be struck in this in-order 2.
We won't be able to progress.
Cool.
So, okay.
So, now, the question is to give to you.
Now, let's look at, how can we solve this problem, right?
So, what is the brute force approach to solve this problem?
Like, what is the first approach that should come in your mind?
The first approach is, obviously, to traverse this binary search tree in an in-order fashion
## [10:00]
and store this in-order in some array and then try to basically get the, now, basically
try to traverse this array and just return the next element or just return the next node,
right?
So, this is like the brute force approach to solve this problem.
And for this, your time complexity is going to be O of N, where you have to traverse every
node of the tree, O of N, and also, there will be some space complexity as well.
So, the time complexity is O of N, and the space complexity is also O of N, right?
Now, can we do any better than this?
We can definitely optimize on the space complexity, where we say, okay, we don't want to really
store the in-order traversal in some array or something.
## [10:30]
What we will do is, whenever we find a node, whenever we find a node that is just greater,
that is just, so we will basically perform in-order traversal, we won't store any elements,
but we will just say, okay, let's say, for example, we have to find the in-order successor
of three, right?
So, what we will be doing is, we will be finding an in-order, we will be performing the traversal
in-order fashion, we won't be storing any elements in an array, we just will be performing
the in-order traversal, and the moment we find a node that is greater than three,
right, we will just return it.
So, for example, if you perform in-order traversal, you first get one, is it greater than three?
No.
So, then you do an in-order traversal, you're not storing the elements, by the way, okay,
just traversing.
So, you just do, and then you go for two, then you go for three, so, again, two is not greater
than three, three is not greater than three, then you come back as four, so four is greater
## [11:00]
than three, so you return four.
So, in this way, you can find in-order traversal.
Like, you are not storing, so, basically, you are not storing it in any array, you are just
returning the element that that node, whenever you get a node whose value is greater
than the node for which you want to find the in-order successor of, and,
and, therefore, you optimize this to a time complexity still remains O of M because you're
performing the entire traversal of the tree, but the space complexity becomes O of 1 because
you're not taking any auxiliary space to store the in-order traversal in an L, right?
So, are you with me so far, or you want me to repeat anything?
Let me take a quick poll.
We are, so, we are solving a few questions, right?
You know, by the time, you should not ask this question that in which format, because
## [11:30]
we are solving a lot of questions, right?
Show me, have you not attended your previous classes?
Okay.
Now, what I'm trying to say is that
all you will do, you will perform an in-order traversal, okay?
In-order traversal of this tree.
So, if you perform an in-order traversal of this tree, what happens?
You will be doing, first, you will be encountering one.
So, you are checking, hey, is one greater than three?
Because this is the node for which you want to find the node as successor of.
So, okay, it is one.
Is one greater than three?
No.
Move on to the next element.
Two.
Two is greater than three?
No.
Move on to the next element.
Three.
Three is greater than three?
No.
Move on to the next element.
Now, you encounter four.
Now, when the moment you encounter four, which is greater than three, you return four, and
## [12:00]
that is going to be the in-order successor of that node three.
Because whenever you are doing an in-order traversal, you are getting elements in sorted
fashion.
So, therefore, the moment you get one element, which is greater than three, you know that
is the in-order successor.
That is the node that just comes after three, then in-order traversal.
And that is exactly what you wanted to find.
So, therefore, your time complexity is now O of N, right?
But your space complexity, sorry.
Yeah, time complexity is O of N.
That means you have to traverse the entire tree in the worst case.
Consider when you have to find the in-order successor of six, right?
So, in that case, you have to traverse the entire tree.
So, it is O of N, which is space complexity is O of N. I guess now things are clear, right?
Any questions?
## [12:30]
Also, whenever you are asking doubts, try to be a bit specific.
So, it helps me to understand which part you didn't understand, right?
So, I will explain that part only.
It will save a bit of time.
Okay.
So, yeah, exactly.
Any doubts?
Any doubts?
Can we take this element element as root?
But in worst case, space complexity will be O of N.
Why do you think the worst case, the space complexity will be O of N?
We are not.
So, don't consider the recursion stack.
That is generally not considered in case of trees.
But apart from that, we are not taking any auxiliary space, right?
So, why do you think it will be O of N?
## [13:00]
Can we take this, what was this question?
What is space complexity?
Praveen, okay.
You definitely need to go and check the previous classes.
Can we take this array mid element as root and solve this question?
Array mid element as root.
We are not storing it in an array, right?
So, and, like, okay.
So, first of all, we are not storing the in-order traversal in an array.
Because if we do that, we will be taking extra space, right?
So, that's what we discussed.
And even if you take the mid element, how is it going to help?
## [13:30]
We just need the, you know, we just need the node that is just after this node, right?
That's it.
Yeah, you can perform search of an element, right?
The search of an element, I mean, you can search an element in VST log N time, right?
If the VST is balanced.
That is why, you know, it was designed in that way.
Okay, any further doubts?
Like, I'm happy to answer doubts.
You can seek a couple of doubts plumbing.
But there are some doubts which are a bit scary.
So, Praveen, you can get recorded video in, I think, on this website.
Like, you can, probably someone can help him.
## [14:00]
Yeah, but see, Godot, I mean, I feel that you take the mid element, right?
I mean, it is not serving a purpose.
Because all you need to do is you need to get the next element of that particular node.
That's it.
Cool?
So, can we proceed or is there any further doubts?
It's a good time to clear the doubts.
So, please let me know if you have any doubts.
Cool.
So, let's move ahead.
Okay.
So, now, we have come to a solution where we can solve this problem in O in time.
But we will need a space complexity of O of 1, right?
Now, the question is that can we do it in any better, right?
## [14:30]
Can we do it any better, okay?
So, now, basically, space complexity-wise, it's constant.
So, it's good enough.
So, now, you know that you don't need to optimize the space.
You need to optimize the time, right?
And your solution is already O of N, right?
So, if I still want you to optimize, obviously, it will be O of log in, right?
The next optimized solution will obviously be O of log in.
And if I talk about log in, you know that in a balance,
in a binary search tree, considering it's a balanced binary search tree, right?
In that case, I mean, let's not talk about O of log in,
but let's talk about O of height.
That would be a safer way because if the height,
because if it's a balanced binary search tree,
## [15:00]
then the height of the tree will be log in.
That's what I told you.
In that case, the time complexity will be O of log in, right?
Sorry, O of H, okay?
And if it's not a balanced binary search tree,
then it will be skewed, right?
So, then, in that case, the worst-case complexity would be O of N, right?
But that's fine.
That is not something in our hands because we are giving the binary search tree as input.
So, we have to reduce the time complexity to O of height of the tree
instead of O of N, where basically we are traversing all the elements.
We are basically ending up traversing all the nodes of the elements in the worst case.
Okay.
So, now, to bring down the time complexity from O of N to O of height,
what do we need to do?
That's something we need to figure out.
## [15:30]
So, whenever you see such a thing, right?
Whenever you see your BST,
and whenever you see Kiha,
we have to do it in O of H time.
That means what?
You cannot traverse all the nodes to find out your answer, right?
So, therefore, and you have to do it in O of height, right?
So, therefore, remember,
this is a trick that I'm giving you,
that whenever you are thinking of an O-8 solution in case of binary search tree,
all you have to do is
that at a particular node,
you will have two options,
either to go left and either to go right.
So far, what we were doing is
we were going to the left, also to the right
because we were doing just simple in order to traverse, right?
So, we were doing,
we were also going to the left,
## [16:00]
we were also going to the right.
So, therefore, you were traversing all the nodes.
But if you have to bring down the complexity,
what we have to do is
standing at this node,
standing at this node,
we have to take a decision.
Should we go right or should we go left?
That is the decision you have to take, right?
And how can you take a decision
whether you should go left
or whether you should go right?
That is something we are going to see
with the help of examples
and that is going to exactly solve our problem, right?
So, now let us take a couple of examples.
I think there are going to be three examples, right?
So, let us take a few examples.
Let's look at the first example.
7, 4, 10, 2, 3, 8, and 12, right?
## [16:30]
So, let us take a very simple case
where this is the node for which
I want to find the inorder successor of
and this is the node
which is the inorder successor, right?
So, red means the node
which is the node for which
I want to find the inorder successor of
and the green means the node
which is actually my answer
which is actually the inorder successor, right?
So, in this case,
it is a very simple case
because this is the root, right?
This is the root
and this is the root dot right.
So, if you remember
the inorder traversal
which does like this
## [17:00]
left, root, and right, right?
So, if for this particular node
I know the inorder traversal
is always going to lie to the right of it, right?
So, the inorder successor
will always be the node
that lies to the right of it, right?
Fair enough?
Okay?
That's one case.
Now, let's look at the second case.
This is a straightforward case, right?
So, if I'm asking you for a root, right?
And it has a right child.
So, for example,
let's say I'm trying to ask you
the inorder successor
of a node, right?
Which has a right child, right?
And it doesn't have any left child
or right child, right?
In that case,
this is going to be my answer, right?
So, you can see I got it in the figure.
## [17:30]
Now, let's take a look at
a couple of more cases.
7, 4, 10,
2, 3,
8, and 12.
Okay?
So, now
I am asking you
this is a tricky case actually.
Now, I'm asking you
to find me
the inorder successor of 4.
This is actually a tricky case.
So, what is going to be
my inorder successor of 4?
So, here you can see
that 4 doesn't have
any right child.
In case of 2,
2 had a right child, right?
2 had a right child.
So, therefore,
I could easily figure out
that 3 is going to be
my inorder successor.
It is going to be the node
## [18:00]
that is just greater than 2.
But in this case,
4 doesn't have any right child at all.
So, in a case
where you don't have
a right child, right?
Then what is going to be your answer?
Your answer
will lie somewhere above, right?
Because you now cannot go right.
Now, you cannot go right.
So, therefore,
you need to backtrack
and you need to go to
some upper level node
which is going to be
your inorder successor.
In this case,
it is going to be 7.
So, this is another case.
This is another case.
So, we saw a case
where we have a right child
and our right child
is not a successor.
But in this case,
in the case 2,
we don't have a right child.
So, therefore,
our inorder successor
would lie somewhere above
and in this case,
7 is the answer.
## [18:30]
Now, let's take a look
at another example.
Let's take a look
at another example
which would be very similar
to the first case
that we saw.
First case that we saw.
So, let me again draw
the same example.
7, 4, 10, 2, 3, 8, and 12.
Right?
And now, let's try to find
the inorder successor of 7.
Okay?
Inorder successor of 7.
Now, 7 has a right child.
Right?
7 has a right child.
So, you would be very tempted
to say that just here
2 had a right child.
So, we said that the right child
is the inorder successor.
Right?
And it was the correct answer as well.
## [19:00]
But in this case,
in this case, for 7,
7 indeed has a right child.
But is 7,
is 10 an inorder successor of 7?
No.
Inorder successor is 8.
So, in this case,
in this case,
when it has a right child,
but the right child also has
a subtree of its own.
It is,
it has a subtree of its own.
In that case,
the right child of 7 is,
let's say,
let's take another example.
Let's say,
instead,
here we had,
okay, so you have 8.
Let's say we had another example,
another node that is 7.5.
Right?
So, in this case,
in this case,
the inorder successor of 7
would have been 7.5,
not 8.
Right?
In this case,
the inorder successor
would have been 7.5,
not 8.
## [19:30]
So, what I'm trying to say is,
in this case,
what will happen is,
so what will happen is,
that you have to go first right,
and then you have to go as left as possible.
Right?
So,
consider this case,
consider this case.
Inorder successor,
inorder successor,
inorder successor,
inorder successor of a node,
right,
can be,
go right,
obviously if it exists,
right,
go right,
and then as,
go left,
as much as you can.
Obviously,
till you reach a null.
Right?
So, in this case,
go right,
## [20:00]
and then as much left as you can,
till you reach a null,
so 7.5 is an inorder successor,
for 7.
Similarly,
for this case,
go right as you can,
and then go as left as you can.
So, go right is 3,
and then as much left,
because it doesn't have any left,
so in this case,
3 is your answer.
But in a case,
in a case,
we also saw this case,
when you don't have a right child at all,
when you don't have a right child at all,
right,
then your inorder successor will low,
lie somewhere above.
Right?
So, there are two cases.
Actually,
we can combine the first case,
and the third case.
Right?
The first case and the third case,
we can combine,
but the second case is a bit different.
So,
if you have a right child,
it's simple.
If you have a right child,
the node for which you want to find
the inorder successor of,
if it has a right child,
it's simple.
You just go right,
and then as left as possible.
Right?
So, that will be your inorder successor.
## [20:30]
But what if you don't have a right child?
What if you don't have a right child?
In that case,
you have to,
you have to backtrack,
and you have to go to the parents.
Right?
So, that's where it is a problem.
Right?
So, we will come across only one single solution.
We'll come across one single solution,
it tackles this problem.
Right?
And also,
in doing so,
what we'll do is,
we'll also take a decision,
we'll also take a decision
whether to go right and left
because you don't want to go in both directions.
Otherwise,
the time complexity will be O of N.
We don't want to go to all the nodes.
We only want,
at a particular node,
we want to take a decision
whether we want to go right
or whether we want to go left.
Right?
So, combining all of these things,
combining all of these things
and to put,
connect the dots
so that now everything's,
I know,
still a lot of things would be confusing.
So, just to make things
connect the dots,
let us now look,
## [21:00]
try to form the solution.
Right?
So, let's draw this tree.
7, 4, 10,
8,
2,
3,
8,
12.
There's the tree.
7, 4, 10,
2, 8,
12.
Okay.
Now, let us try to find,
let us try to find,
let's say the in-order successor of 7.
So, let us try to find the in-order successor of 7.
Okay?
Now,
what we have to do is,
what we have to do is,
that we will keep a successor dial.
We will see why we are keeping it.
Right?
And,
what we will do is,
we will start obviously from the root.
Right?
Now,
in this case,
the root,
and there will be a variable P,
## [21:30]
which is the node
for which we want to find the in-order successor of.
Right?
This is the node that will give it out.
the binary search tree,
and this is the other node
for which we want to find the in-order successor of.
Right?
So, in this case,
root and P both are same,
because we are trying to find the in-order successor
of the root itself.
Right?
So, now,
what we will do is,
considering this example,
we will first check,
E is mine.
And, initially,
mine,
and I also have this variable.
This will be my output.
This is going to be my successor,
in-order successor of P.
So,
S is in-order successor of P.
And,
this is going to be our output.
Right?
Now,
what we will do is,
we will check key.
So,
we will have S equals to null.
## [22:00]
Now,
what we are trying to do is,
we will check,
if root dot val,
if it is greater than P dot val.
Now,
what does this mean?
What does this mean?
If my root dot val
is greater than P dot val.
Okay.
Let us take,
let us take this example first,
because I don't want to start off
with an example,
which is a bit weird,
because here,
both root and P are same.
Let's take this example.
Let's take this example.
## [22:30]
P dot val is greater than P dot val.
What does this mean?
What does this mean?
This means,
my P lies to my left.
My P lies to my left.
That means,
2 is,
2 is my P.
So,
2 is less than the root,
current root,
that is 7.
So,
2 definitely lies to my left.
Fair enough.
But,
but,
hang on.
Definitely,
we will go left,
that's for sure,
because,
we don't need to go to the right.
We don't need to go to the right.
That is not required,
right?
Because we know that P lies to the left of root.
Fair enough?
## [23:00]
But,
hang on.
Also,
what we will do before going left,
is the potential successor of P.
This 7 can be a potential successor of P.
Okay,
why am I saying so?
What if I had told you that find me not a successor of 4?
What if I had told you find me not a successor of 4?
Right?
In that case,
we just saw above,
in this case,
we just saw here,
that the in order successor of 4 lies above.
That means 7 is the in order successor of 4,
right?
So,
because since it doesn't have a right child,
therefore,
the in order successor was something above it,
## [23:30]
right?
So,
that is the reason,
that is the reason,
this can be,
this 7,
this 7,
here also,
can be a potential successor of,
the node that we are trying to find,
right?
So,
that is why what we will do is,
we will make S equals to root.
We will update,
we will keep the value of S,
we will update the value of S to root,
right?
Let's move it.
So,
for now,
S is 7,
right?
And now our root is pointing to 4,
okay?
Now,
and P is obviously 2 in this case.
Now,
is root.val greater than P.val?
That means yes,
4 is greater than 2.
So,
obviously,
we move left,
but,
but what we will do is,
what we will do is,
we will update S to 4,
## [24:00]
because this 4,
this 4 can be in order successor,
this 4 can be in order successor of 2.
What if we didn't have any 3?
What if this 2 didn't have any 3?
In that case,
in order successor would have been 4,
right?
So,
now you are understanding why we are keeping a track
of the parent as well.
We are trying to keep a track of the parent node as well,
because whenever we are going left,
whenever we are going left,
what we are doing is,
we are keeping a track of that parent node as well,
because it might be a potential successor,
right?
But we are discarding the nodes in the way,
because the right nodes are not important,
right?
In order successor can be the root,
because consider this,
consider this,
left,
root,
and right,
okay?
So,
we are at the root.
So,
we are taking a decision to go to the left,
right?
So,
in order successor,
## [24:30]
because we are taking a decision to go to the left,
because we know that a node lies in the left.
Now,
the node that will just be greater than this node
will either lie somewhere at the left sub 3 only,
or it will lie at the root.
That's it.
It cannot lie in the right,
you know?
So,
that is why we are discarding right,
that is why we are discarding right,
and we are keeping a track of the roots,
and if we find in the left,
then it's fine,
which we will see now,
just now we will see,
right?
But otherwise,
we are keeping a track of the root as well,
in case,
in case it doesn't have a right check,
right?
So,
we move forward,
and now,
S has become now 4,
and root will now point to 2,
right?
So,
in this case,
root.val,
is it greater than p.val,
2 is not greater than 2,
and by the way,
this is exactly the node that we want to find,
they are not a successor at all.
So,
in this case,
## [25:00]
what we will do is,
we will go to root equals to root.write.
Root equals to root.write.
Okay?
So,
now,
what happens is,
that you,
now your root points to this node,
3,
okay?
Now,
root.val,
okay,
just a second.
Yeah.
So,
you are now root.val,
so now your root is pointing to 3.
So,
is your 3 greater than p.val?
Yes.
3 is greater than 2,
right?
So,
we will now update your,
in order successor,
to 3,
that means this,
## [25:30]
which is going to be your answer,
and you go,
root equals to root.left,
that means you go here,
and then your root becomes null,
so you come out of it,
and you print the output,
you return the output of 2 as 3,
right?
Let's take a look at another example,
and things will get more clear.
So,
now let's make this node as p,
right?
So,
let's start again,
so initially your s is going to be null,
initially your s is going to be null,
right?
Now,
what we are doing is,
we are starting with 7.
So,
is 4 lesser than 7?
Yes.
Go left,
so therefore we go left,
and since 7 can be a potential successor,
we update s to 7,
## [26:00]
in order successor,
can be 7,
right?
Now,
your root is pointing to 4.
Is 4 greater than 4?
Yes.
Is 4 greater than,
sorry,
is root.val,
that means is 4 greater than 4?
No,
right?
So,
what we will do is,
we will go,
okay,
so root.val is not greater than p.val,
right?
Yeah,
so in that case,
we will go right,
in that case,
we will go right.
Now,
what is right?
Right is null,
so we are done,
right?
So,
we are done,
and we return 7 as in order successor.
So,
we now see,
this tracking of the root was how helpful,
because here,
we don't have a right node,
so it could easily print out the answer of its parent,
because if it doesn't have a right node,
## [26:30]
if it doesn't have a right node,
then its immediate parent is going to be it's in order successor,
because remember,
in order successor is all about left root and right.
Also,
let's take a look at the last example that we have,
the last case that we have is 7,
7 itself,
right?
So,
let's delete this.
So,
initially it is going to be null,
s is going to be initially null.
So,
now let's traverse.
So,
is 7 greater than 7?
No,
so we go right,
okay?
And s is still null,
by the way.
So,
we go right,
and now it is pointing to 10.
So,
is 10 greater than 7?
10 root.val,
right?
10 is greater than 7?
Yes,
right?
So,
we go right,
okay,
no,
there's a mistake,
7,
okay,
so 7 is greater than 7,
it is not the case,
so we go right,
now 10 is greater than 7,
right?
So,
root.val is greater than p.val,
## [27:00]
so 10 is greater than 7,
in this case,
we know we will have a left child,
so we'll go to the left,
root equals root.left,
that means this one,
but we will update our s to 10,
right?
Because 10 can be a potential successor.
Now,
we have got 8,
so is 8 greater than 7?
Yes,
8 is greater than 7,
so we'll update our 10 to 8,
and then we will go left,
right?
And once we reach left,
we are done,
so our in-order successor is going to wait,
so it might seem like it works like magic,
but,
and it's just a simple quote,
it might seem that it works like magic,
but the intuition is,
and always remember,
the in-order traversal is left root,
right?
Okay,
so whenever you are going left,
whenever you see that your in-order successor
lies in the left,
## [27:30]
right?
I mean,
your node lies in the left,
so in that means,
that in-order successor of this node,
either will lie to somewhere at its left,
or it will lie,
or this root will be the answer itself,
right?
In-order successor itself,
so that is why before going left,
you are updating your successor value to root,
right?
And in case if you find a value at the left,
then the in-order will be updated,
right?
In case when you are going right,
in case when you are going right,
that means when you are saying that your value of P
lies somewhere at the right,
okay?
Okay?
Then you don't need to update the root,
because you know,
in-order successor,
in-order successor,
would lie somewhere here,
right?
So it will be taken care of,
so because,
because see,
I mean,
it's very simple,
root is less than right,
root is less than any of the right nodes,
right?
## [28:00]
So therefore,
if you are going right,
if you are going right,
if you see that your P is at the right,
in-order successor cannot be root,
you know?
So that is why you don't need to track the root,
so that is why you see,
here we are not tracking the root,
but here we are tracking the root,
you are keeping a track of the root in S,
because when we are going left,
the in-order successor can either be here,
or it can be the root itself,
but when you are going right,
the root cannot be,
or never be in-order successor,
because root is lesser than all the right nodes,
right?
So keep the property of in-order traversal in mind,
right?
So yeah,
I mean,
I'm not going to write down the code,
I mean,
this is the code,
this is the exact code,
if you just paste it,
if you run it,
okay?
But yeah,
I would be more than happy to take doubts if I have.
First,
let's take a quick poll,
and see if you understand.
## [28:30]
This in-order successor is going to be a very important question,
because if you are going to solve delete BST problem,
this is going to be important.
Cool,
I see a lot of people understand this,
which is nice.
Okay,
let's take,
when we are going left,
we don't have a left not equals to null.
No,
we don't need that,
because this will be taking care of everything,
then I'll check,
right?
Because you just go to root.left,
that's it.
I mean,
later on,
you would have this null check,
right?
I don't know,
I didn't know how did we backtrack from right note to root note,
code wise,
root right note to root note,
right note to root note.
Why do you need to backtrack from right note to root note?
## [29:00]
You don't need to,
right?
Because just as I mentioned,
that if you are going right,
this root becomes obsolete,
because if your note,
the P lies to the right of root,
that means what?
Denoted successor will lie at the right note itself.
It cannot,
because root,
see,
root,
denoted successor means what?
The successor value has to be greater than P's value.
So we know that root's value is lesser than all the elements,
all the nodes to its right.
So therefore,
the root cannot be an enoted successor node
in case the P node lies to the right of the root.
So that is why we don't need to keep a track of it.
Yeah,
I know it's requires premium.
So you can,
this is a very common question.
So you can just check these for weeks and other platforms.
I am very sure you would find somewhere to solve this question.
## [29:30]
I mean,
anyway,
this is the code.
This is the code,
take a screenshot or whatever you want to,
but this is the code.
There's a very small piece of code,
and that works wonders.
And the time complexity is O of height,
O of log N if the tree is balanced,
and O of one space complex.
Successor lies in the right
when we don't need to keep track.
Right,
exactly.
Left node.
I don't know.
I'm trying to read your question.
I didn't understand how did we backtrack from left node to root node.
Yeah,
we are not backtracking.
We are keeping this,
we are updating this successor value.
Right?
We're keeping on updating this successor value.
So before going left,
we're keeping a track of that parent.
So think like this.
## [30:00]
Before going left,
you keep a track of this node in S.
So in case,
in case,
this doesn't have a right child.
This doesn't have a right child.
This is going to be an answer.
Just in this case we saw.
Right?
What case was that?
This was the case.
Right?
So see,
what you're doing is,
before going to the left from here,
you're keeping the 7 in some variable.
In S.
Right?
So in case,
this 4 doesn't have a right child.
This 4 doesn't have a right child.
Right?
You know this is going to be an answer.
So therefore,
you are,
therefore since you've already updated S,
that will be an answer.
Right?
So you don't need to backtrack
while you're keeping an update.
Right?
While you're doing the traversal.
Also,
make sure that we are like,
at every instance,
you're either going left or right.
So that is why it is not going to be,
you're not traversing every node of the tree.
At every instance,
## [30:30]
you're discarding one direction.
So therefore,
it's going to be all fine.
And the other thing is,
yeah.
So just remember this general consensus
that normally,
in order of successor is,
go right,
and then as left as possible.
In case you don't have a right node,
for this example,
that's where you have to backtrack
to the previous node.
That's where the problem is.
Right?
And what else?
A couple of things,
just to give you more clarity.
So for example,
there is this node.
Right?
This is the node.
In order of successor,
go right,
and then as left as possible,
that is going to be in order of successor.
Now you might ask that,
what if there is no right node at all?
If there is no right node,
## [31:00]
right?
Then what then?
Then the immediate parent of this node
is going to be the in order of successor,
provided this node
lies at the left of this node.
Right?
So this node
doesn't have any right child,
but then its parent would be the answer.
Its root parent would be the answer.
Immediate parent would be the in order of successor.
But provided that
this X node
lies to the left of this node.
Right?
This X node lies to the left of this node.
Then this is the answer.
This is for this case.
Right?
But for this node,
that's a 12,
which doesn't have a,
which doesn't have a,
okay,
for let's say for 8,
right?
8 doesn't have a right child,
right?
But then 10 is going to be the in order of successor
because
the 8 lies to the left of 10.
Right?
And it makes sense,
## [31:30]
right?
Because left root right.
So left ka kuch nahi hoa,
so then root is the answer.
But what if
you have a 12,
so you don't have a right child,
you don't have a right child,
then will you say that 10 is the in order of successor?
No,
because 12 lies at the right of 10.
12 lies at the right of 10.
So therefore,
in this case,
it will be null.
And why null?
Because this means that this is the rightmost node.
This is the rightmost node as you can do.
And after this,
there is no other node.
Makes sense,
right?
Because 12 doesn't have any right child,
so no node is greater than this.
And 12 also lies at the right of its parent.
So usse baarata kuch hoi nahi sakta.
So that is why
in this case,
for 12 it will be null.
So if this concept is clear,
then I think things are good.
## [32:00]
Yeah,
it can have repeated values.
Why don't it have repeated values?
It can have repeated values,
but that doesn't make no much difference
because if it's a repeated value,
you can solve it in the right.
Answer for skewed right tree.
1, 2, 3.
This is a skewed tree.
So if you're asking for 3,
in order of success,
it should be 4, right?
So how can it be null?
But anyway,
any doubts?
Any doubts?
Let me take another poll.
I gave you a couple of...
But I think this is the intuition.
The thing that I just explained,
this is the intuition.
Like,
where did I explain this?
Yeah.
What I explained here,
## [32:30]
this is actually the intuition.
This is the intuition to solve this problem.
That,
for your
go left and as right as possible,
that is going to be in order of success,
right?
Because go right means what?
Just an,
you're going to a place
which is greater than you,
but you have to ensure that it is
the immediate data node,
right?
So that is why you're going
after that as possible.
So first go up a little bigger
and then get the smallest value
of those bigger nodes,
right?
Then if you don't have a right node,
then immediate value bigger is
your root itself,
provided that you are the left child
of the root, right?
Because left root, right,
remember.
But,
if you don't have a right child
and you're a right child
of your immediate parent,
then though,
you are the biggest node
## [33:00]
in that tree.
So that means
the next in order of success,
your in order of success
would be null.
Always remember this.
Cool.
I think there can be
any better explanation
than this for me,
at least.
Okay, cool.
I think it's good.
So can we move on
to the next question?
Can we move on
to the next question?
Okay.
So let's move on
to the next question.
So this is the code.
I hope that you have
taken a screenshot.
I will give you
10 seconds to take
a screenshot of this code.
This is the time complexity
and space complexity.
If you still haven't
taken a screenshot,
you can take it now.
Okay, cool.
Next question.
Next question is
deleting node in a waste.
## [33:30]
I'm very sure
a lot of you are asking it.
How delete node?
Insert and search,
they're easy.
I've already done it.
I've not written the code
as such,
but I've given you
as a homework.
So I'm very sure
you have done it already.
Right?
But deletion is something
that we can learn.
And this is one of those
problems,
which is a case-based problem.
And therefore,
it's not easy
to come up with a solution
or on your own
if you haven't solved it.
I mean, you can,
but it's not easy.
So therefore,
you need to know
the solutions.
At least you need to solve
it one or twice
because there are cases.
There are cases
which you need to remember.
If you don't remember the cases,
then it will be hard
to solve the problem honestly
because you will run
into a loophole.
Right?
## [34:00]
Cool.
So I guess the question
is very simple.
You're given a binary search tree.
You're given a node.
You have to delete that node.
Fair enough.
Right?
So that's it.
So now,
basically,
let me,
let me probably draw a tree.
Okay?
So,
let me probably draw a tree.
Two,
one.
But yeah,
delete node in a BST.
Don't go to an interview
without solving this problem
because if you get asked
this problem
when you have practiced it,
it would be a nightmare
to solve this problem.
So I always mean
that there are a couple
of problems you should revise
before going into an interview
and this is one of those
problems you should
definitely revise.
## [34:30]
Right?
So 11,
34,
7,
12,
13,
34 and 36.
So this is the binary search.
Okay?
Two,
one,
33,
zero,
25,
40,
11,
34,
7,
12,
36,
30.
Okay.
So let's say
that there can be
three possible solutions.
Three possible cases,
not solutions,
three possible
cases based on the node
which you're asked to delete.
So let's say
the node
to be deleted
is P.
We are going to consider
whenever we're going to write P,
## [35:00]
always consider that it is a node
that we are trying to delete.
Right?
So the node to be deleted,
right,
is a leaf.
That means
it doesn't have
any right child
or any left child.
Right?
So for example,
let's say
that we want to delete
this node.
Right?
13,
which is a leaf node.
It doesn't have a left child.
It doesn't have a right child.
Do you understand
that deleting this node
is going to be straightforward
because it will simply make,
it will simply make
the node,
the node
equals or root
equals to null.
Fair enough.
Right?
Just make this node as null
and you're good.
Your tree is ready.
Your tree is,
node is deleted.
## [35:30]
Right?
This is a very straightforward case.
The first case
is a very straightforward case.
Your P is a leaf node.
The node that you're trying to delete
is a leaf node.
Just make that node as null.
Find that node.
Find that node in log in time.
I mean O of H time.
Right?
And you're good.
Right?
Next up.
Next case.
Next case is
your P
is not a leaf node.
Not a leaf node.
And
has a right child.
And has a right child.
Doesn't matter
whether it has a left child
or a right child.
It has a right child.
Now,
how does it change?
How does it change
the problem?
## [36:00]
So let's say
this is now the node.
Let's delete this.
Let's make 13.
Let's say
this is now the node
you want to delete.
Okay?
So
in this case
34 has a right child.
Right?
So now if you want to delete 34
what would you do?
Okay?
In such a case
in such a case
where you want to delete a node
which has a right child
so ideally what you want to do is
what you want to do
ideally here is
we want to replace this node
you want to replace this node
34
with a value
that is just
next than 34.
Right?
So if you just delete this node
right?
You cannot have an empty node here
right?
## [36:30]
Because there is also a node here
at the next height.
So what you want to do is
you want to put this node
at this position.
So what I'm trying to do is
what I'm trying to say is
I'm just going to put a node
that is just greater than 34
at 34's position.
Right?
Or you can also do like this.
What we actually going to do is
we are going to find a node
we are going to find a node
which is just greater than 34
start the values of these two nodes
and then mark the
node at the bottom
as null
and it's done.
Right?
Now to find the node
which is just
greater than 34
right?
The mark the
find the node
which is just greater than 34
can we say
the node which is just
greater than 34
is actually the inorder successor
## [37:00]
of 34.
Does it make sense?
The node
which is just greater than 34
is actually going to be the node
which is just
which is the inorder successor
of 34.
And we know how to find the inorder successor.
Inorder successor
find the inorder successor of a node
especially
especially if it has a right child
and that is why you are saying
it has a right child
we are mentioning
that hey
this node will have a right child
for sure.
Right?
So you know
that it's easy to find the inorder successor
because you will just go right
and as left as possible.
In this case
it doesn't have
like 36 as the end
it is a leaf node
so it doesn't have
as
so it might have
it could have been a 35 as well
so in that case
35 would have been the inorder successor.
Right?
## [37:30]
In this case
if 35 was not there
36 was the inorder successor.
Right?
But let's say we have 35
so 35 would be the inorder successor.
So what we would do is
what we would do is
you would swap these two values.
So again
if we can get the inorder successor
pretty easily
for this case
go right
and then as left as possible.
It's going to be simple.
Right?
Now what we would do is
once you get this hang of the 35
which is the inorder successor
you would simply swap the two values.
You would swap the two values.
So you will put 35
as the inorder successor here
you would put 34 here
and then what you would do is
now you have to delete what?
Now you have to delete this node
that is 34
and this node is what?
This node falls under case 1
which is a leaf node
and we know deleting a leaf node
is very simple.
Just make this node as null
and you are done.
You just make this node as null
you are done.
Right?
So once you have swapped
## [38:00]
the two values
once you have swapped
the two values
deleting the node
is going to be very straightforward
because once you put the inorder successor
over here
once you put the inorder successor
of this node here
then you just have to delete
the leaf node
which falls under case 1
so that is very simple.
Right?
Are you with me so far?
Are you with me for the first two cases?
Let's take a quick poll.
Are you with me for the first two cases
before I go to the third node?
And please practice this
please at least practice this
problems that I'm solving
at least this problem
the inorder successor
and the BST
otherwise you won't remember any other.
## [38:30]
Second case is saying that
P is not a leaf node
which is this node
but it has a right child.
So in this case
what you would do is
you would replace it
with a node
that is just greater than 34.
In other words
you would replace it
with a node
which is the inorder successor
of this node.
Now how do you find
the inorder successor
we just saw?
In case if it has a right child
in case if it has a right child
the inorder successor
is go right of that node
and then as left as possible.
So as left as possible
you reach
right?
and then what you do is
you swap the values
of this node.
So if you have 35 here
so you will basically
go right
and as left as possible
so you will reach 35
you will swap 34 and 35
and then basically
34 comes here
because you have swapped it
and now basically
you have to delete this node.
## [39:00]
So deleting this node
is equivalent to
the first case
where you have to delete
a leaf node
and that is simply done
by doing node equals to now
and it will be deleted.
Right?
Cool.
So this is the case too.
I see 85% people
have understood.
So now let's
see the next case.
See the next case.
So P is
not a leaf node.
This is the last case.
P is not a leaf node.
Just a second.
Yeah.
P is not a leaf node.
Right?
Has no right child.
Has
Okay.
Let me write it in a better way.
## [39:30]
Is not a leaf node.
No right child
but has a left child
obviously
because
we have seen
that a node
which is a leaf node
that means
it has no left
or right child
and we have seen
a node
which has a right child
which has a right child
and now we are saying
it is not a leaf node.
Right?
That means it has some child
but it doesn't have a right child.
That means it doesn't have a left child.
Right?
Fair enough.
So
in that case
so let me take that node
that node can be
25.
That node can be 25.
This node.
## [40:00]
Right?
So this node is not a leaf node
but it has a right child.
It doesn't have a right child
but it has some left child.
Right?
So
in this case
we can replace it
by 33
because the inodic successor
is obviously going to lie at the top.
Right?
Just as we saw
just as we saw
when you don't have a right child
then your immediate parent
is your answer.
Right?
We just saw that.
Right?
In the previous question
we are solving inodic successor.
If you have a right child
then you have to go right
and then as left as possible.
What if you don't have a right child?
In that case
your immediate parent
is your answer
provided that
you are the left child
of your parent.
Right?
But we don't want to get
into that complications
here
because here
instead of replacing 25
with 33
## [40:30]
the other thing
that we can do is
we can replace it
with this inodic predecessor.
What is inodic predecessor?
It is exactly
the opposite of inodic successor.
That is the node
that just comes before 25
or the node
that is just less than 25
which is immediate
closer to 25
but is lesser than 25.
Right?
So how do you find
an inodic predecessor?
Just exactly the opposite
how do you find
inodic successor?
So inodic successor
go right
and then right once
and then as much left
as possible.
In this case
go left once
and then as much right
as possible.
## [41:00]
So go left once
11 and then go
as right as possible.
So in other words
why you are going left?
Because you want to find
a value that is smaller than 25.
So that is why
we are going left
and then we are trying
to find the greatest value.
So all these nodes
are lesser than 25.
So that is why
you are going to the left
because you want to find
a smaller value.
And then we want to find
the greatest of these values.
You want to find
the greatest of these values
because you want the value
that is less than 25
but is closest to 25.
So that is why
we will go as right as possible
and we will reach 13.
So what we will now do is
and 13 obviously will be a leaf node
because it is going to be
the greatest value
in this subtree.
Right?
So now we will swap
so now we will swap
13 and 25.
What happened?
Okay.
## [41:30]
We will swap 13
and 25
and then we will delete
this 25
and deleting this 25
is again going to fall
under case 1
that is P is a leaf node
and you will basically
make your node
as null
and you would be done.
So again
three cases
there can only be three cases
if P is a leaf node.
Right?
If P is a leaf node
it is the simplest case
make node null.
If P is a
not a leaf node
but as a right child
simple
find in order successor
by going right
and then as left as possible
and swap the in order successor
and the in order nodes
and then delete the node.
Right?
Delete the other node
like delete the in order successor
node
which is very simple
which falls under case 1.
Then other cases
## [42:00]
P is not a leaf node
doesn't have a right child
that means in that case
we cannot go right
and left as possible
so we have to find it
in order predecessor.
In order predecessor
will be found by
going left
and then as right as possible
and then swap these two values
very similar
instead of a successor
you are finding the predecessor
and swapping the two values
and then deleting the in order predecessor
which is the leaf node
which is the leaf node
and leaf node can be deleted
by simply making the node
as null.
Right?
So we will code this thing out
we will code this thing out
so that you know
things are clear
but still
have you got the intuition?
Have you got the intuition?
Let's take a call
before we code this out.
## [42:30]
I am going to share
the link for this.
The in order is a premium question
so I am not sharing that.
Cool.
Now let's code this out
as 80% of people
have already understood it
so let's probably code this out.
Okay.
So let's code this out.
I am just sharing the screen.
Yeah.
By the way
you can keep the question coming.
If it has both child
we can pick up any approach
or we have to pick right child
and most of the...
No.
If you have both child
that is a good question.
If you have both child
then you will prioritize the right.
Okay.
Because see the case 2.
What is the case 2 saying?
## [43:00]
Case 2 is saying
P is not a leaf node
and it is a right child.
So we are not focusing
whether it is a left child or not.
We are focusing
whether it is a right child or not.
So the first focus
is it a leaf node.
If it is a leaf node
simple case.
Then the focus is
it is not a leaf node
but it is a right child.
Obviously.
I mean if it is a right child
then it is not going to be a leaf node.
Right.
Because it has a child.
So if it is a right child
then it is not a successor.
If it doesn't have a right child
and it is not a leaf node
that means it is a left child
that means what?
That means you have to find
not a predecessor.
So if it has both children
right child will be given
precedence
because you want to find
not a successor
and replace it with that.
And if that is not that
then we will find
not a predecessor.
Let's code it out
and things would be a bit clear.
Okay.
Cool.
So let me share the screen.
## [43:30]
Let me know
if you can see my screen.
Can you see the readcode screen?
Yes.
Okay.
Cool.
So first let us write
the two functions.
That is the successor
and the predecessor.
Right.
So let us get this.
So what does the successor
should return?
Because you want to swap
the two values.
So let us consider
let us return
let us just return
the values
like the integer value
because we will just swap it.
Later on we can
recursively delete it.
## [44:00]
Right.
So public int
successor
in order to success
you can like name it
but let me not do that.
You know
root.
Let me name it as root.
Right.
Root is basically
considering a node.
Okay.
So what we will do?
Go right first
and then
as left as much possible.
Right.
Successor.
Successor means
greater value
and the least of this
greatest value.
So that is why
you write first
to make sure
that it's greater
but then
as low as possible.
So what we will do is
we will go root
equals to root.right
and while
root not equals to null
root equals to
root.left
## [44:30]
and we return
root.well.
Right.
Cool.
Okay.
Sorry.
This will be root.left
not equals to null.
Okay.
So we will first go right.
We will first go right
because right will always exist
because we will only
calling this successor
if we have a right child.
Right.
That's what we are checking.
So we will first go right
and then we will go
as left as possible.
So
and
till we can go left
and then we will return
root.back.
Okay.
Similarly,
we will have a function
public in predecessor
tree node
root.
So
this will be
## [45:00]
go left first
and then
as right as possible.
Okay.
So in this case
what we will do is
root is equals to
first
root.left.
We will ensure
that we will have a left child.
only then we will call
this predecessor function.
Right.
Then we will do
the opposite thing
while root.right
not equals to null
root equals to
root.right
and we will return
root.right.
Right.
So root first
you go left
and then as right as possible.
Cool.
Now we have
these two functions ready.
Let us solve this question.
Okay.
So first
we have to search
for that node.
## [45:30]
Right.
We have to basically
first search for that node.
Okay.
So
let us say
the root doesn't exist.
If the root is equals to
equals to null
in that case
it will return null
because the node
that we want to delete
is not even present.
So we delete it.
Now what we'll do is
if the key
the node that we want
to delete
if it is greater than
root.val
that means the node
we want to delete
lies in the right
sec.
Right.
So we will call
this function
recursively
we delete this
from the root.right
with key.
Right.
We have to
return it.
So return this.
Right.
Okay.
Okay.
One possible thing
## [46:00]
we won't return it.
We would make
the root.right
point to this.
Okay.
We make the root.right
point to the
whatever node
that will be
like whatever
resultant of the
tree done
after deleting
this node
and doing
all the
swapping
zone.
Right.
So if the
key dot
key is greater
than the root
then we will
delete from
the right
self.
So delete
from the
right
self.
Okay.
Else if
it is
you know
less.
Right.
Else if
it is lesser
than the root.val
else if
key is lesser
than the root.val
delete it
## [46:30]
from the
less
that means
this is
exactly the
node.
This is exactly
the node which
we want to
delete.
So this is
exactly the
## [47:00]
node which
we want to
delete.
So now
our cases
start.
Right.
Our three
cases start.
Okay.
First case.
Check for the
first case.
Node is a
leaf.
So if
root.left
is equals
to null
and root.write
equals to
null.
This is the
simplest case.
This is the
simplest case.
Right.
We will
simply make
root is
equals to
null.
Nothing else
is required.
Else if
root.write
not equals
to null.
It's not a
leaf node.
It's case
root.
Not a
leaf node.
Node is
not leaf.
And it
## [47:30]
has a
right check.
Right.
So node.write
not equals
to null.
What we'll do
is we'll get
the inorder
successor.
So we'll get
the successor
of a root.write.
Okay.
So we'll get
not root.write.
We'll get the
successor of
root.
Right.
We'll get the
inorder successor
of root.
And we will
basically update
our value.
We'll basically
update our value
with this root.
Okay.
So root.write
is equals to
successor.
Whatever value
is written by
the successor,
we'll update the
value to our
current root.
Right.
And then you
have to also
delete the node.
You have to
also delete
the node
which is the
successor.
Right.
And that will
fall under
case 1.
## [48:00]
Right.
So we'll
recursively do
root.write
is equals to
delete node
root.write.
And what will
be the key now?
The key would
be root.write.
Because this is
the value that
we need to
delete from
the write node.
Right.
The inorder
successor.
Whatever.
So understand.
Right.
So basically
let's say for
3.
Right.
4.
You want to
delete 3.
So what is
inorder successor?
Inorder successor
is 4.
So 4 will come
here.
So what we're
doing is we're
saying hey
find me the
inorder successor
of this root.
That is inorder
find me the
inorder successor
of 3.
So it returns
4.
Right.
So this
function returns
4.
Right.
So we update
this value as
## [48:30]
4.
And now we
are saying
okay delete
delete the
write sub
delete the
note from
this write
sub
tree whose
value is
4.
So we're
just updating
the key.
Now we
no longer
need to
delete 3.
We're
only need to
delete the
note
which has
value 4.
That is
why we're
passing root
value here.
root
value is
what?
root
log
n.
Okay.
Cool.
So the
next case
is node
does not
leave.
## [49:00]
Node
doesn't have
a right
child.
That means
it definitely
has a left
child.
Definitely
has a left
child.
Right.
So in this
case what
we'll do
is we'll
find the
3d
successor.
3d
successor.
What is
the function
of the
root of
the current
node.
Right.
And we'll
update its
file.
And then
we'll
say he
delete the
node from
its
left.
So root
dot
left
because
delete
node.
root
dot
left
and
delete
the
node
which
is
the
predecessor
value
so
that
is
root
dot
dot
right.
And once
## [49:30]
you're done
with this
we're done
so at the
end you'll
return
root
and you'll
be done.
Right.
Cool.
So this is
the code.
Let us
now go and
try to run
it.
Might run
into errors.
No.
Because the
code is a
bit complex
but cool.
It is
exactly.
So let
me try to
paste down
this code
first and
before I
take
up
that
out.
So
okay so
delete
## [50:00]
node in a
BSD
okay so
the code
share
copy link
paste.
Paste the
code in
chat.
Let me know
if you are
able to
access the
code and
also let
me know
if you
have any
doubts.
Let me
know
if you
have any
doubts.
## [50:30]
Let me
run a
poll.
Without
recursion.
I mean
depends.
You can
do without
recursion as
well if
you want
to.
If you
want to
do it
without
recursion
then you
get the
in-order
successor
of the
node.
You
just
traverse
it
iteratively
you
get the
in-order
successor
and
then
what
you
do?
You
then
and
then
you
directly
make
it
null.
You
can
do
it
iteratively
as well.
So
instead of
calling
the function
recursively
you
directly
you
would
because
when
you
call
the
successor
you
will
have
the
pointer
to
the
successor
node.
So
instead
of
just
return
the
value
and
also
make
it
null.
Make
the
node
here.
So
## [51:00]
that
will
also
work.
I
think
89%
of
things
today
and
but
you
should
give
a
pat
on
your
back
because
you
have
attended
four
classes
consecutively.
But
I'm
very
sure
you
learned
a lot
of
new
things
because
we
learned
trees
we
solved
a lot
of
questions
in
trees
I
don't
know
how many
questions
we
solve
but
I
think
if
I'm
taking
three
questions
at
least
on
an
average
you
solve
12
questions
in
four
days
## [51:30]
you
should
give
yourself
a
pat
on
the
back
and
also
you
should
learn
two
new
topics
binary
trees
binary
search
trees
so
yeah
now
you
guys
are
feeling
a bit
confident
about
trees
now
given
the
classes
given
the
four
classes
that
we
had
especially
this
week
I
know
the
classes
were
a bit
back
to
back
it
was
a bit
overwhelming
but
like now
do you
get
a bit
of
confidence
when it
comes
to
trees
binary
binary
search
trees
we
are
also
going
to
solve
more
questions
on
Monday
like
there
is
this
one
burning
tree
problem
which
one
of
you
requested
we
solve
that
and
a
couple
of
other
problems
on
now
we
will
solve
miscellaneous
problems
on
binary
and binary
search
trees
if
I
## [52:00]
two
one
two
obviously
yes
two
one
two
is
a
bsd
I
guess
depends
if
you
make
two
and
then
one
and
then
two
the
right
then
it's
a
bsd
yes
what
## [52:30]
else
any
questions
any
questions
then I
don't
know
maybe
decode
is not
supporting
duplicated
events
it is
saying
that
duplicated
events
is
invalid
something
like
that
you
know
I
mean
that
is
why
the
solution
that
I
submit
on
readcode
in
front
of
you
I
told
you
this
question
is
they're
not
considering
that
they
can
duplicate
elements
so
I
think
readcode
is also
thinking
that
it
doesn't
content
duplicate
and
that
is
why
it
is
rewritten
okay
cool
so
that's
all
the last
## [53:00]
question
that's
all
the last
question
that we
have
before
we
can
end
the
class
I
wanted
to have
one
more
question
but it's
fine
I
think
too
over
for
you
so
let's
leave
it
I
will
give
that
as
a
homework
we
won't
solve
it
but
you
can
have
this
as
a
homework
if
you
are
not
able
to
solve
this
we
will
take
up
in
Monday
class
okay
cool
the
problem
is
like
giving
you
the
solution
and
you
are
now
going
to
check
the
solution
and
solve
it
don't
see
the
solution
guys
try
to
solve
it
as
own
the
question
is
if
an
array
can
be
if
an
array
represents
a valid
pre or
traversal
of
tree
or not
don't
## [53:30]
see
the
solution
otherwise
you
won't
learn
okay
cool
okay
so let's
solve
one last
question
before
we
end
the
class
so
a
lot
of
this
lowest
common
ancestor
so
you
have
to
find
the
lowest
common
ancestor
of
binary
search
tree
right
so
for
example
you
are
given
binary
search
tree
and
you're
given
two
nodes
that
for
example
in
this
case
## [54:00]
it's
two
and
eight
so
the
lowest
common
ancestor
for
this
node
is
six
right
let's
take
a look
at
another
example
two
and
four
in
this
case
the
lowest
common
ancestor
right
now
if
you
traverse
the
array
what
is
the
last
common
point
the
last
common
point
was
six
and
that
is
why
the
lowest
common
ancestor
is
six
right
let's
take
another
example
six
two
four
examples
are
so
bad
six
## [54:30]
two
let me
see
if
I
have
better
example
let me
share it
an ipad
okay
let me
share it
examples
let me
share it
with
an ipad
stop
the sharing
by the way
this is
let me
just
give
you
oh
no
not
this
one
yep
this
one
right
so
let me
stop
sharing
okay
## [55:00]
okay
so
this
is
the
tree
is
let's
say
10
4
13
11
15
okay
and
then
you
have
3
8
6
5
7
9
and
1
and
2
so
now
you
have
to
find
the
LCA
of
5
and
9
okay
so
now
the
first
thing
the
brute
force
thing
you
would
do
is
## [55:30]
for
5
drop
the
path
of
5
from
root
to
5
so
that
would
be
10
then
you
would
go
left
4
then
8
sorry
then 6
then
5
so
this
is
the
path
for
9
what
is
going
to
be
the
path
10
4
8
9
right
so
now
if
i have
drafted
this
part
and
stored
in
a
sorry
what
is
the
last
node
which
is
in
common
across
all
paths
that
is
8
in
other
words
we
can
say
that
8
is
the
node
so
you
starting
from
the
root
till
8
the
paths
were
same
and
from
there
it
diverged
right
from
there
it
diverged
right
so
therefore
the
## [56:00]
lowest
common
ancestor
is
8
for
5
and
9
in
case
I
will
ask
you
what
is
the
path
for
8
and
9
right
lc
of
8
and
9
in
that
case
let us
draw
the
path
for
8
8
and
9
it
is
the
question
clear
guys
lc
## [56:30]
here
yeah
that is
why it
is
called
lowest
common
ancestor
means
what
is
the
lowest
common
ancestor
just
try to
think
just
try to
understand
the
nomenclature
here
lowest
lowest
common
ancestor
what
is
the
common
ancestor
which
is
very
closest
to
you
or
which
is
the
lowest
height
if
you
start
from
your
nodes
so
it
is
8
right
okay
so
the
way to
solve
this
problem
is
obviously
you
can
understand
just
find
out
the
parts
store
it
in
a
right
and
then
try
to
traverse
these
two
arrays
and
wherever
you
find
a
mismatch
the
last
common
value
is
going
to
answer
this
you
can
easily
do
right
time
complexity
very bad
## [57:00]
o of n
plus
o of n
and
for space
complexity
is also
o of n
right
but
time
complexity
is
o of n
n plus
o of n
because
you have
to traverse
the entire
tree
the
worst
case
to
find
out
this
can
we
do
it
any
better
and
when
i say
can
we
do
it
any
better
i mean
doing it
in
o of 5
or in
other words
if it's
a balanced
binary
search
tree
doing it
in
log
in
time
right
and
then
i say
o of
log
in
time
that
means
that
we
won't
traverse
the
tree
since
it's
a
## [57:30]
okay
so
you
want
to
find
a
lc
of
7
and
9
so
what
we
will
do
is
we
will
start
from
10
okay
understand
this
7
and
9
both
are
lesser
than
10
7
and
9
both
are
lesser
than
10
so
does
it
make
sense
to
go
to
the
right
subtree
no
right
we
can
discard
this
this
right
subtree
is
something
we
can
discard
that
is
not
required
because
7
and
9
both
## [58:00]
lie
to
the
left
of
10
so
the
answer
step
will
also
be
to
the
left
of
10
right
now
4
7
and
9
are
both
greater
than
4
right
so
it
doesn't
make
sense
to
go
to
the
left
subtree
we
can
discard
it
right
now
we
are
standing
at
8
so
7
lies
to
the
left
of
8
and
9
is
greater
than
8
so
it
lie
to
the
right
of
8
so
the
moment
there
is
a
divergence
the
moment
that
we
cannot
go
down
on
one
single
path
for
each
of
these
nodes
that
means
we
have
formed
we
have
## [58:30]
got
the
first
divergence
and
that
is
going
to
be
my
lowest
common
access
let's
take
one
more
example
let's
say
if
the
LCA
was
not
7
and
8
and
9
so
both
8
and
9
lies
to
the
left
of
10
fair
enough
both
8
and
9
lies
to
the
right
of
4
fair
enough
now
here
one
node
is
equal
to
8
like
one
like
there's
one
node
which
is
exactly
this
node
right
and
the
other
node
is
on
the
right
so
in
this
case
it's a
slightly
different
case
but
the
output
is
similar
that
means
that
we
are
not
in
we
not
able to
take
## [59:00]
node
where
you
cannot
take
a
decision
to
go
in
the
same
direction
for
both
the
nodes
that
node
is
going
to
be
your
lowest
common
access
system
right
in
## [59:30]
let's
just
quickly
code
this
out
because
this
is
a
very
simple
solution
if
you
have
any
doubts
we
will
take
that
up
after
that
okay
okay
okay
so
let's
quickly
share
the
screen
and
code
this
out
are you
able to
see
the
screen
can
someone
please
confirm
okay
cool
huh
so
it's
very
simple
right
we
are
given
these
two
nodes
and a
root
so
what
we
need
do
is
## [60:00]
we
have
to
check
key
first
of
all
we
have
to
get
the
current
node
right
so
what
we
will
do
is
key
if
the
root
be
null
p
and q
will
exist
in
bst
right
okay
all
node
values
are
unique
always
take
these
constraints
and p
not
equals
to
q
cool
so
now
what
we
will
do
is
we
## [60:30]
and
lowest
common
ancestor
will
die
to
the
right
so
in
that
case
it
will
return
lowest
common
ancestor
that
will
die
to
the
right
so
root
right
p
and
q
here
you
are
able
to
understand
q
both
these
values
are
greater than
root
value
so
it
will
die
to
the
right
okay
if
p
dot
value
is
less
than
root
value
and
q
dot
value
is
less
than
root
dot
value
in
## [61:00]
the
root
dot
left
and
yeah
answer
basically
right
to
root
dot
left
right
because
both
are
the
left
and
here
both
are
the
right
now
what
if
there's
a
case
where
p
dot
val
is
equals
to
equals
to
p
right
or
root
dot
val
equals
to
q
for
that
8
and
9
case
okay
it's
not
there
for
example
lc
of
4
and
5
right
lc
4
and
5
in
## [61:30]
in
case
they
both
are
equal
right
so
we
return
that
okay
what
else
and
yeah
at
the
end
we
return
root
okay
so
this
case
we
don't need
to
explicitly
check
we
will
come
to
that
later
i'm
just
writing
it
down
so
that
you
things
are
here
okay
so
now
if
these
nodes
are
not
equal
and
then
okay
so
if
any
of
the
nodes
are
equal
then
you
return
root
right
otherwise
we
will
check
you
okay
they
both
lie
at
the
left
then
it
will
be
at
the
left
they
both
lie
to
the
right
then
it
will
be
right
but
now
if
they
don't
lie
at
the
left
they
don't
lie
at
the
right
that
means
there
is
some
form
of
divergence
and root
## [62:00]
is
creating
that
first
form
of
root
so
you
simply
return
root
right
so
if
you
just
now
this
is
a
redundant
code
even
if
you
don't
write
this
you
just
return
root
because
for
this
case
also
you're
returning
root
only
now
so
if
you
just
comment
this
out
the
code
also
works
let me
just
run
and submit
it
it
should
be
good
okay
cool
it is
accepted
let me
and the
time
complexity
is
O of
H
let me
paste it
down
## [62:30]
let me
know
if
you
can
see
the
code
in
the
code
fine
depends
depends
on the
interview
okay
guys
let me
know
if you
are able
to
follow
this
code
ask me
any
doubts
if you
want
to
have
any
doubts
cool
all
clear
good
to
know
anyone
else
has
any
doubts
## [63:00]
I
see
86%
have
understood
this
so
it
should
be
fairly
simple
any
doubts
so
how are
you
feeling
confident
about
trees
and
mining
search
now
because
we
had
a
marathon
class
we
covered
around
12
questions
11
12
questions
so
how are
you
feeling
about
these
guys
because
next
class
we are
also
going
to
solve
a
couple
of
hard
tree
problems
are you
feeling
confident
yes
no
I
don't
see
any
enthusiasm
at
all
just
tired
after
the
end
of
the
class
all
## [63:30]
here
so
far
so
good
is
easy
up
till
now
okay
looks
like
you
guys
are
very
tired
I
can
understand
that
so
next
week
let us
see
how many
classes
do we
take
that
trees
three
is
today
is
that
not
uploaded
okay
please
raise
these
in
discord
because
I
am not
the
person
responsible
for
uploading
it
there
are
separate
teams
in
her
period
so
they
take
care
of
it
that's
## [64:00]
fine
because
you
need
to
solve
more
questions
so
I
have
a
sheet
on
trees
I
will
give
that
to
you
on
Monday
once
you
after
I
solve
the
questions
so
that
sheet
has
50
questions
and
if
you
solve
those
50
questions
I
don't
think
you
need
to
like
you
would
be
good
with
trees
so
that
will
be
as
a
homework
and
in
that
sheet
you
will
find
the
most
of
the
questions
I
## [64:30]
don't
reply
back
just
wait
for
the
weekend
Q&A
that
I
run
and
there
you
can
ask
the
questions
cool
then
I
think
we
are
done
no
tomorrow
is
no
there's
no
class
you
guys
will
kill me
if I
have
tomorrow
class
so
yeah
we
will
have
the
class
on
Monday
cool
okay
so
cool guys
we'll see
you in
one
Monday
with
some
more
peace
problem
till
then
practice
all
these
problems
especially
today's
class
in
order
to
practice
these
problems
otherwise
we'll
forget
it
cool
then
thanks
guys
I'll end
## [65:00]
the
webinar
here
stay
safe
see you
on
