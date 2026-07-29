# DSA 21 | Stacks -2

## [00:00]
Hey Ganesh, hey Ganesh.
Morning.
Good morning.
## [00:30]
I'm not in the US time zone.
Shobit, actually to be honest, I learned Spring and Spring Boot quite some time back.
Like it's probably four years back.
At that time, okay, so let me send you one YouTube video that I made.
At that time I made that research.
I don't...
Because right now since I'm working on mostly the Google internal tech stack, so I've been
out of action from this open source stuff for quite some time.
So I don't remember exactly.
I will send you the link.
So that's the link you will get because I made up research before making this video.
So this video will help, of course.
## [01:00]
Okay, cool.
64 participants.
You guys got the link on Discord, right?
How is EPAM?
EPAM is a service based company.
So it was my first company.
I mean, depends on the project, right?
But better than other service based companies primarily because it is like the intake is on
the lower side and the salary is a bit better.
But again, like I don't know because it's been four years I left the company.
So I don't know how exactly it is right now.
So I can't really comment.
But I think I have my friends there, a couple of them.
So maybe you can ask.
Okay, cool.
GS as in.
Oh, Goldman.
Okay.
So I interviewed for Goldman.
I have two of us from Goldman from the Poland and India team.
So I interviewed for Goldman.
## [01:30]
I have two of us from Goldman from the Poland and India team.
And I have two of us from Goldman.
So I interviewed for Goldman.
I have two of us from Goldman from the Poland and India team.
So I interviewed for Goldman.
I have two of us from Goldman from the Poland and India team.
So I interviewed for Goldman.
I have two of us from Goldman from the India team.
So I have two of us from Goldman from the Poland and India team.
So I have two of us from Goldman from the India team.
So I have two of us from Goldman from the Poland and India team.
So I have two of us from Goldman from the Poland and India team.
So I have two of us from Goldman from the India team.
So I have two of us from Goldman from the Poland and India team.
So I have two of us from the India team.
So I have two of us from both the India team.
As well as the Google, Warsaw team.
Sorry, Poland.
Sorry.
Goldman, Warsaw team.
## [02:00]
But not a big fan of the company.
So yeah.
Don't ask why.
I don't want to really get into that.
But I interviewed for SD2 position.
I don't know.
I think the SD2 position is what they call associate.
So I think analyst is an entry level position.
So this is the end of the experience.
If you go to my YouTube channel, you will find mostly all the questions that you have in mind.
I think it depends.
I prefer Java.
Because I feel Java gives you the holistic experience.
But Mern is also fine.
And R in the Mern is React, right?
So it's Mern is full stack.
Springwood is just backend.
So yeah.
## [02:30]
Contest solving, if you're in college, you should give it a try.
But I think you should do contest solving primarily for the fun of it.
And maybe if you want to increase speed.
But if you're just preparing for companies, then I think just fact.
I mean, even if you can do without contest as well, right?
I mean, I didn't give any contest while I was working.
I used to do a bit of competitive programming.
But when I used to do competitive programming, I was not preparing for companies.
It was just, I was doing for the love of it, right?
So I didn't do it for a long time.
But yeah.
I mean, whatever I did, that was out of the thrill of giving contests.
Not to get a job in something.
When I was preparing for jobs, I didn't get a time to give contests.
Because at that time, you know, I was already a working professional.
And being a working professional, it's very tough to get time to give contests.
## [03:00]
So what I used to do is, the only good thing that happens in a contest is you are able to
bring the speed into the table, right?
So for that, what I did was, I had a lead code extension called timer.
And I tried to solve every medium problem by 30 minutes.
And if it's a lead code hard problem, I used to solve it by 45 minutes.
And I used to start the timer at the moment I started solving each problem.
And each problem, I used to take it as an interview.
Like, okay, okay, new problem I'm solving.
Let's just assume that I'm an interview setup.
So in my mind, I used to have that, you know, thing going on.
And I would read the problem.
I would try to explain my solution.
So all the things that I would do in an interview, I would connect that.
Even if it's a new problem, actually.
So it depends.
Like, whatever works for you.
## [03:30]
I will class this class.
Class will start in two minutes.
So today we are going to start...
Okay.
Have I shared the screen?
All right.
Today we are going to solve two hard problems and very, very important stack problems.
And those are all very important problems.
So in the last class, we, I think, solved a couple of stack problems, right?
So stack problems basically where we saw one particular type of stack problem where the stack was monotonically increasing or decreasing, right?
That helped us to solve a couple of problems, including that stock span problem, right?
## [04:00]
So today we are also going to solve a very similar problem, right?
And that is an harder version of this online stack stock span problem.
And it's a very commonly asked in the classical problem, right?
And the other problem that we saw was on parenthesis.
So we solved two problems on parenthesis, right?
One was a salesperson interview question which I got asked.
So if you haven't checked it out, go ahead and check previous lectures after the class.
Today's class, we are going to build on two more hard topics.
So we'll see how that goes, right?
And those are very interesting problems.
The solutions are very interesting.
Very nice problems, okay?
So we'll get started on that.
For that, just let me...
We have a few good examples because I don't trust Leetcode's examples at all.
Leetcode examples are so bad, man.
I mean, it won't make any sense.
## [04:30]
Yeah.
I think we have some examples now.
Cool.
Then we'll start the class.
Anyone joining?
Anyone joining?
Okay.
Any more questions?
Or we can start the class now.
Okay.
Atul, I never joined the gym when I was preparing.
I joined after I got into one of my new companies.
So yeah.
But yeah, I mean, if you can balance, it's good for me.
And right now I can.
## [05:00]
But at that time, I was not...
I was very focused on one thing.
So yeah.
So again, depends.
But you should always prioritize things sometimes.
It's fine.
Like...
Cool.
Let's start now.
We will take up some of the questions later on, guys.
Before we end the class.
And all these questions you guys are asking, just go to YouTube channel search and you will
get all these questions.
By example, you're asking about the Amazon off-campus, right?
I've shared my interview experience for Amazon.
So you can go and check it out, right?
It's completely fine.
And all these things are there on YouTube.
So just go and check it out.
Okay.
Now let's start the class.
Okay.
Cool.
Here we are going to actually use...
## [05:30]
Let me see my screen.
Right?
Cool.
Yeah.
So here we are going to actually, you know, like, stand in our wraps on this particular thing
that we learned.
Because this concept is very important.
Monotonically increasing, decreasing stack.
And we also learned about when we were solving the Q problem, you also saw a monotonically
decreasing DQ, right?
When you are solving that sliding window maximum problem.
These problems are very important for you to remember because it might happen that you
might not directly get asked this question.
Sometimes, obviously, there's a high chance you might get asked these questions directly.
But in some companies, they would tweak the question or they would ask you some different
questions, right?
Or maybe in ReadCore only will get some different variants of this question.
So the reason for how to make you solve these classical questions is that you're able to
## [06:00]
get the main patterns and then you're able to work your way around it, right?
Using those patterns or, you know, just taking that logic out from that classical problem
and then applying it elsewhere, right?
Okay.
So this problem says that you are given an array, right?
An array of buildings.
Okay?
And each building, right, represents a height.
Okay?
Not relatively buildings, but yeah, just to simplify things, let's consider that you are
given an array, which you call heights, right?
And each array contains the height of a particular building or a particular bar, right?
Okay.
Let's consider a building because that would be an easier approach, right?
## [06:30]
Okay.
So now let's say this, let's take an example.
Four, three, one, five, and zero, five.
Okay?
So now let's try to draw this building.
So let's say this building has a height of four.
This building has a height of, let's say three.
This building has a height of one.
This building has a height of five.
This building has a height of zero.
So nothing is there.
And again, this building has a height of five.
And this is zero.
Okay?
Cool.
So now it is saying that the question says that find the area of the largest rectangle that
can be formed, right?
So, okay, first things first.
In statistics, there's a thing called histogram.
So this is exactly what a histogram is.
## [07:00]
So basically you have bars.
So basically you calculate frequency of various elements and the frequency of these elements
are stacked up against each other.
Like you see the heights of the buildings, which I gave an analogy.
And there you have to find the largest rectangle, area of the largest rectangle in the histogram,
right?
So here, in this case, the largest rectangle would be this particular area, right?
So this particular area.
This is your largest rectangle that is possible, right?
So what is the area of this largest rectangle?
What is the area of a rectangle formula?
It's length into breadth, right?
So what is the breadth?
The breadth is, the width is four, right?
So area is four into, what is the length?
## [07:30]
The length is one, right?
This is the length, right?
So four into one is equals to four.
So the largest area or the largest rectangular area that is possible is one.
Let us try to take, you know, some different rectangle.
Let's see if that is possible.
For example, let's say considering this five, right?
Considering this five, what is the largest rectangle that you can form?
Only this one?
Only this one?
Okay.
Okay.
Okay.
This is not the largest area.
Sorry about that.
But this is one of the areas, right?
This is one of the areas.
Okay.
So one of these areas is four, right?
So let's say if you just take this five, right?
The largest area that can be formed is five into one, right?
## [08:00]
This is the only bar that we can take, right?
We cannot take any other bar, right?
We cannot take because the other one is zero.
So that cannot be included, right?
Now let's say if you take this three, right?
If you take this three, right?
If you take this three, so what is the rectangle that is possible?
So this is the rectangle that is possible.
So the width is, so the area is two because two bars are present.
That is the width.
And your, what is the height?
The height is going to be three.
That is the minimum of these two.
So it is going to be six, right?
So I think six is going to be the maximum area that is possible, right?
Let's take a look at another example.
So things just to make things clear for you.
Okay.
So let's say you have got an array of height.
One, five, three, five, six.
Okay.
## [08:30]
So let me draw it.
One.
Then we have got a five.
Then we have got a three.
Then we have got a five again.
And then we have got a six again.
Okay.
Okay.
So the largest area that can be possible is probably this one, right?
Probably this is the area.
This is the largest rectangle that is possible.
What is the area of this largest rectangle?
The largest area of this largest rectangle is to find out the largest area.
Okay.
I think you have a mistake.
Since this is three, right?
So this is going to be, let me draw it again.
## [09:00]
One, five, three, five, and six, right?
Okay.
So the largest area that is going to be possible is this one, right?
Because we have a three here, right?
So to include this bar, right?
And move to the next bar, we cannot have a height greater than three, right?
So that is why we are considering three and three is the height.
And you take three as the height, right?
You can include all these four rectangles.
But if you include five as the height, then you can include only this rectangle.
## [09:30]
Or if you include this five as the height, then you can include only this five and only this six, right?
In that case, if you include only this five and only this six, then your area will be two into five.
That is ten.
Two because you are including five and six two bars.
That is the width.
And five is the minimum of these two heights, right?
That's what you can include.
Because in that case, this would have been the area, right?
This would have been the area.
Let me mark it by a different color.
So this would have been the area, right?
But if you take this three, if you take this three, in this case, you can include all these bars.
So this will be three into, sorry, four into, because you're including four bars.
And the minimum height of them is three.
So it is 12.
So this would be the largest area that can be formed.
Is the question clear or if you want me to take a few more examples?
This is how an Instagram basically works.
So Instagram is all about, you find, so just giving a hint straight away, right?
## [10:00]
Just not to waste time.
So how do you find an Instagram?
Instagram is basically you take any one of the bars as the smallest bar, right?
And you try to find out that, okay, including this, this, this bar as the smallest bar, right?
What is the maximum area that can be formed?
Right?
For example, just to give you another, let's give you an insight.
What you would do is you will take this one and you will say, okay, let's say that this one is the smallest bar.
So what is the maximum area I can form, right?
So maximum area is basically, you can take all of these, right?
You can take all of these because one is the, anyway, the smallest of these numbers.
So it is one into five, that is five, which is not the largest.
Then you say, okay, I take this five as the smallest bar.
Then what is the maximum area that I can form?
So that is three on the right.
## [10:30]
So with five, five, I have taken five as the smallest bar.
So I cannot include three.
Then also I cannot include one.
So it will be only one bar.
So it's answer is also five into one equals five, right?
Now when I take three as the smallest bar, I already got the answer as 12, right?
Now when I take five as the smallest bar, I already got my answer as 10.
Now when I take six as my smallest bar, right?
So I cannot include anything to the left because five is anyway smaller than six, right?
So six needs to be the smallest among the bars.
So I cannot include any bar to the left and to the right there is no bar, right?
So in that case, this will be six into one because I can include only one bar.
That is why it is one.
And the minimum bar, minimum height is six, right?
So that is why it is six.
So out of all these, I see that if I take three as my smallest bar, this is my maximum area
## [11:00]
that I can get.
So this is the basic funda.
So the basic funda is like take each bar as the smallest bar, right?
And try to calculate the max area that you can form, right?
And why do you take the smallest bar?
You take the smallest bar because if you take the smallest bar, right?
You try to traverse as left as possible and try to traverse as right as possible.
And that smallest bar basically gives you the height or the length of the rectangle, right?
And the amount which you can stretch to the left and right, that will be your width, right?
So yeah, I mean, any questions or any doubts?
Let's see if you understood this question.
I think 90% says if things are clear, so let's move on.
## [11:30]
Okay.
Okay, cool.
I think this is good.
Okay.
So now, the thing is key.
What we figured out is to solve this question, right?
To solve this question, what we will do is, let's take one more example, right?
So that things will get clear and also we will also discuss about the algorithm, right?
So let's say this is a bar of five.
This is a bar of one.
This is a bar of four.
This is a bar of four again.
And this is a bar of five, okay?
Now the way to solve this question, the brute force way to solve this question would be,
you say, okay, so the first step, the first step, step one, calculate the area for each
## [12:00]
bar as the smallest bar, right?
Considering each bar as the smallest bar and step two would be the maximum for each of these
areas.
Okay.
Cool.
So now let's take key.
Okay.
If I want to take this five as my smallest bar, right?
What is the max area that I can get?
Right?
So what is the, what is the point of rectangle that is length into breadth or in other words,
## [12:30]
height into width, right?
So height is definitely going to be five that I'm sure because I'm taking five as the smallest
part, right?
Now it's all about the width.
Now when I talk about width, it's all about how far can I stretch the left and how far can
I stretch the right.
In this case, there is nothing to the left.
So, and to the right, five cannot be like, if I take this one, then five cannot be the
smallest bar anymore.
So therefore I cannot include any bar to its right as well.
So in this case, there's only one bar.
So therefore it is fine.
Okay.
So this is done.
Now let's consider one as the smallest bar.
So if one is the smallest bar, for sure height would be one, right?
What is going to be the width?
Now for one, I can stretch this because if I, if I take include five, right?
## [13:00]
That means I include this height.
One is still my smallest bar.
And I can also stretch all the way till here, right?
Because if I include all these, in this case also four, four, four and five, they are all
are greater than one.
So one is still my smallest bar.
So I can include all these areas, right?
I can include all these areas.
So this will be one into five.
That is also five, right?
Now let's say I take four.
Okay.
So if I take four, my height is going to be four.
That is pretty explanatory.
Now if I take this four, I cannot take anything to the left because one is smaller than four
and four have to consider the smallest bar.
So I cannot take anything to the left, but I can take both the elements to my right.
Right?
So this is basically the area that can be formed.
## [13:30]
This is the area that can be formed.
Right?
This one.
This is the area.
Not this one.
Not the upper one.
This thing is not there, but yeah.
So it is four into three.
That is 12.
Right?
Now, if I take the other four, that is this index.
In this case, there is going to be the same.
That is also four into three is 12.
Right?
Because for this particular four, I can include one element to its left and one element to
its right.
And the height is four.
So it's pretty much exactly the same area that we got for the other four.
Right?
Now for this five, what will happen is five is the smallest bar.
So height would be five.
But we cannot take any element to its left because four is anyway smaller than five.
It won't remain as the smallest bar anymore.
And there is no element to its right.
So you can only, there is only one bar we can add.
So that is five.
Right?
## [14:00]
Now that we have completed step one, that is we have calculated the areas, considering
each bar as my smallest bar.
Right?
So now the step two is to calculate the mass of these all five areas that we got.
And the answer we get is two.
Right?
Make sense?
Clear?
Now I hope the question is clear.
And also the algorithm is also clear.
Like the bootforce approach.
The two steps basically that is there.
Cool.
No, sorry.
Things are clear.
Things are clear.
Okay.
So now considering this.
Now, how would you calculate?
So max though is very easy.
You can easily calculate.
So step two is not a concern.
It's all about step one.
Right?
## [14:30]
So now step for step one to calculate the area, you need two things.
One is the height and one is the width.
So height is very simple.
It is the current element that you are considering as the smallest bar.
How would you calculate the width?
Right?
So an easy way to calculate the width would be you, let's say you are at this index.
Right?
Let's say you are at this index.
Right?
So what you would do is you would traverse and have two pointers.
Right?
So one pointer you would traverse to the left.
Let's say you have one pointer.
Right?
So you would basically do that.
I will traverse as much left as possible till the time, till the time I get some value,
which is lesser than me.
Right?
So what I'm trying to say is, let's say I'm trying to calculate my width at index for index
i.
## [15:00]
So what I would do is, I would have a left pointer for left is equals to i minus one,
while left is greater than or equal to zero and left minus minus.
Now, if my er of, or height, right?
Height is the variable.
Height of left, right?
If it is greater than my height of i, that is my current height, then I need to break
out.
Then I need to break out.
Right?
Because if there's a, then in that case, okay, sorry, if there is a height that is lesser
than me, right?
If there is a height that is lesser than me, then I need to break out because in that case,
## [15:30]
height i cannot be smaller, smallest anymore.
And I need my height i to be smallest.
Right?
Similarly, I will do the same for my left.
So my right is going to be i plus one.
So right less than n and right plus plus.
If height of same thing, height of right is less than height of i.
Okay?
Then break.
Right?
And then my width will be what?
Right minus left minus one.
Right?
And my area will be height of i into width.
## [16:00]
Right?
This is basically how I would find it.
And then you will calculate the max area.
Max area.
Max area is equals to max of max area and area.
Then you calculate it.
And this i will be basically like a yy loop that is running for i equals to zero.
i less than n.
And i plus plus.
That's it.
That is this the code.
Right?
I want to calculate the time complexity of this code.
This is, for this loop, it is O of n.
Right?
And to calculate the width, that means you can get the left and the right point.
Right?
There is another O of n.
So the time complexity comes out to be, time complexity comes out to be O of n square.
We want to improve this to O of n.
In other words, what I want to say is, can we find, can we find this left and right pointers?
## [16:30]
Or can we find this left and right indices?
In other words, the first height, which is greater than me, and the first height to my
left, and the first height to my right, which is greater than me.
Right?
If I am able to get these two values, if I am able to get these two values in constant
time, then in that case, my time complexity will come down to O of n.
To get these two values, right now, my time complexity is O of n square, which is not
correct.
So this is the optimization that we have to do.
There is no need of left with three pointers, two pointers.
I mean, don't confuse that as of now.
Right?
I mean, this is not a two pointer problem in the first case.
This is not what you call two pointers.
Two pointers is different, right?
## [17:00]
Two pointers, basically, both the two pointers are basically operating in one go.
Here, it is just a variable.
Like, left is just a variable.
Because they're not operating at one go.
Okay?
Anyway, this is the clear.
Let's take a quick poll.
Is the brute force solution clear?
Why it is O of n square?
How can we bring it down to O of n?
How can we not?
How will we traverse to right?
Simple, right?
Using this for loop.
Yeah.
See clear?
Loop is very simple.
So basically, what you're saying is, you are, let's say, this index.
You're trying to traverse to the left as possible, till there is a building or there is a building
which is like greater than you.
## [17:30]
Because if a building is greater than you, in that case, your current building cannot be the smallest, but you break out of that.
Right?
Similarly, you do the same thing for right.
So you traverse as right as possible till you get a building that is greater than, no, sorry, that is smaller than you.
Right?
That's what we're doing.
That's what we're exactly doing.
Right one can be out of range.
That's fine.
That's not an issue.
The right one can be out of range.
In that case, what will happen?
Let's say the right is, for example, let's take this example.
## [18:00]
Right?
So in this case, for this four, let's say.
Okay?
So for this four, that is at the height of, that is a height of zero.
Height of two.
Sorry.
That means this one.
Right?
This one.
So height of two is four.
So for this four, what is going to be my left?
My left is going to be this one.
Right?
And what is going to be my right?
My right is going to be five.
That means my right will be here because it will traverse this four.
It is not less than.
This is also not less than.
So my right will be here.
Right?
And then it will break out of the fold.
Right?
Then it will break out of this fold.
Because right is no more less than it.
Right is equal to n.
That is five.
Okay?
So now what is going to be my width?
My width is going to be right minus left minus one.
## [18:30]
So it is five minus one minus one.
That is three.
That is exactly what we want.
That is the width, right?
Make sense?
Is this thing clear now?
Why it is working?
Cool.
Okay.
So now we think this thing is clear.
So now it is all about how can we get rid of these two fold loops?
Because this is contributing to our no n square approach.
And we can do this in constant time.
And that is where our stacks will come into the picture.
## [19:00]
Okay?
That is where our stacks will come into the picture.
So how will we solve this?
Okay?
Think about it.
This is going to be like...
Just take one minute of time.
Not much.
This is going to be a monotonically...
You can consider decreasing or increasing.
So we will probably do it in a monotonically increasing stack, let's say.
You can do it in both ways.
I do it in a monotonically increasing fashion.
But I've given you some in.
Try to solve.
Try to think about an approach.
How this can be made.
## [19:30]
Any idea?
I'm going to give you the most optimal solution.
Okay?
There are a couple of solutions.
I'm going to give you the most optimal solution.
Okay?
So we will see how this one is done.
So let's consider any one of the examples, right?
Let's consider...
Which example will be better?
Let's consider...
Which example will be better?
Let's consider...
Which example will be better?
Let's consider...
Which example will be better?
Let's consider...
4, 3, 1, 5, 0, 5.
1, 0, 5.
1, 0, 5.
1, 0, 5.
1, 0, 5.
1, 4, 3, 1, 5, 0, 5.
Okay?
4, 3, 1, 5, 0, 5.
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
## [20:00]
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
Okay?
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
So 4, 3, 1, 0, 5.
Okay?
So 4, 1, 0, 5.
Okay?
So the algorithm still remains the same.
The algorithm is calculate the area for each bar as the smallest bar, right?
And max for each of these areas.
## [20:30]
So this is pretty easy.
There is nothing much to it.
We need to form, come with an algorithm such that for each bar, we are able to find the
area in constant time.
Right?
So we'll see how that is done.
So we'll maintain a stack, right?
So we'll maintain a stack.
And see, why are we using a stack?
Then it can be a question, right?
So the idea for using a stack is, that means what we need for each bar, right?
For each bar, we need an element to its left and an element to its right.
## [21:00]
Okay?
We need an element to its left and we need an element to its right such that the element
to its left, right?
An element to its left, because we are considering each bar as the smallest bar.
So the element to its left should be greater than n.
No, sorry, lesser than n.
So we need the first element to the left, which is lesser than n.
Similarly, to the right also, we need the first element to the right that is greater than n.
That's what we're doing, right?
So using that fault loop, we're doing the same thing.
So first element in the left that is lesser than n.
That's where the loop will break, right?
## [21:30]
And we'll calculate the width.
Similarly, for the right, the first element to the right that is greater than n.
In other words, all the elements between left and right will be lesser than equals to
the current bar.
And then that bar is going to be the smallest bar and we can calculate the area.
Right?
That's the thing.
That's the basic fundamental.
And whenever you come across these sort of problems that, hey, give me the first element
to the left of me that is greater than me or lesser than me or give me the first element
to the right of me that is greater than me or lesser than me.
Sorry.
This is going to be also lesser.
So you would use a stack.
Since it is lesser, right?
Since it is asking for an element that is lesser, you would use monotonically increasing
and also you would use monotonically decreasing.
That's not a bigger concern.
But yeah, like if it was greater than you can use monotonically decreasing.
## [22:00]
But again, this problem can also be solved using a monotonically decreasing stack as well.
That is also fine.
So I'm not going too much into whether you need a monotonically increasing or decreasing
stack.
The idea is to maintain the order in the correct way.
But whenever you face such a problem, right?
That first element to my left, right?
Which is lesser or greater than me.
That first element to my right, which is lesser or greater than me.
The idea is to use stacks.
Right?
And the idea is to use sorted stacks.
Like this kind of a sorted stack, right?
Because if it is monotonically increasing or decreasing, right?
It is a sorted stack.
But exactly I would say it's monotonically, monotonically because even if there is an equals
to sign, we are not going to pop out.
But at least an increasing stack or a sorted stack, kind of.
Right?
Okay.
Cool.
## [22:30]
Let's try to understand how we do that.
So what we understood is, we are going to maintain a stack in a sorted order.
And the sorted order, and by maintaining the stack in an increasing sorted order, like
in ascending order, how is it going to help us?
Right?
It is going to help us in finding exactly this.
It is going to help us in finding exactly this.
That is the first element to the deck.
Right?
So let's take an example.
Let's take an example of this problem and see how this one goes.
Right?
So first element.
Remember, stack is going to be sorted in increasing order.
So that's how we are going to maintain the stack.
We are going to ensure that in any given instance of time, the stack is sorted in increasing
order.
Right?
So whenever we are going to push new elements to the stack, we need to ensure that the stack
is sorted in increasing order.
## [23:00]
Right?
Makes sense?
Cool.
Now with this in mind, let's start this example.
Let's try writing this example.
First up is 4.
And initially the stack is empty.
The stack is empty.
This is my stack.
And let's say height of 0.
These are the areas that we want to calculate.
So 4, 3, 1, 5, 0, 5.
This is what we want to calculate with left and right.
And this will give my width.
Right?
And ultimately I will get my area.
Right?
So let's consider this as my area.
Okay?
So I need to calculate the area for each of these bars.
## [23:30]
And once you calculate the area for each of these bars, this will be a maximum.
Okay?
Let's start with 4.
Okay?
So 4 comes.
So now we check that, hey, is the stack empty?
The stack is, I mean, if the stack is not empty.
In this case, the stack is not empty.
So we just include 4 in the stack.
There's nothing much to do with it.
Right?
There's nothing much to do.
Right?
So I just included 4 in my stack and I move on.
Right?
What is going to be my area for?
No.
Right?
Because I don't know for 4 what is going to be my left and what is going to be my right.
And without doing this, I cannot calculate the width.
Right?
I know height is going to be 4.
## [24:00]
That is the current bar itself.
But I don't know the width.
Right?
And I have to calculate.
And to calculate the width, I need the left and I need the right.
Okay?
We'll just give me one second.
There's some show.
Just one second.
Hey.
Sorry about that.
So as I was saying, now we have just inserted 4 in the stack.
## [24:30]
But we're here to calculate what is going to be the area, which considering 4 as the smallest
bar, what is going to be the area.
Okay?
Let's move on to 3.
Okay?
Now what did I mention?
The stack at any given point of time should be sorted in increasing order.
And now we are exactly going to see how this thing is going to help us calculating our
answers in constant time.
Okay?
So now 3 enters the scene.
3 enters the scene.
And it sees, okay, if the stack is not empty.
Right?
And there is another issue.
Another issue is, if I insert 3, then the stack is not going to be sorted in increasing
order anymore.
Right?
This incoming element, that is height of i.
Right?
This height of i is lesser than equals to the stack dot top or stack dot peak.
## [25:00]
Right?
If you are doing it in Java, it will peak in C++.
Right?
So my height is less than equals to stack dot top.
And if it is the case, then I know I cannot go and straightforwardly push 3 into stack.
Because in that case, it is going to, then it is going to break the order of the stack
because I always need my stack to be increasing order.
So what I have to do?
I have to remove, I have to pop 4 from the stack before I can enter 3 into the stack.
Okay?
This is for sure.
Right?
So now, always remember, in a sorted stack, when you are pushing an element, you have
to make sure that the element is pushed in increasing order.
## [25:30]
That's how all the paradigms, all the problems in this paradigm work.
And when you pop elements and then you, for that you have to pop certain elements
to the stack.
Hang on.
4 is going out.
4 is going out.
This 4 is now going out from the stack.
Right?
So now, when this 4 is going out from the stack.
Right?
What does this signify?
What does this signify?
I have to calculate the answer.
I have to calculate the left and right for this particular 4.
Now is the time to calculate for this 4.
Because if this 4 is being popped out, I am never going to come back for this 4.
Right?
So now I have to, this is the time to actually calculate.
I am popping 4 out from the stack.
This is actually the time to calculate the answer for this particular 4.
Right?
But wait.
Can I do that?
## [26:00]
Do I have the left and the right pointers for 4?
Yes, we have.
How?
When 3 is coming, 4 is going out.
That means what?
That means, the first element to the right of 4, which is lesser than 4.
Is 3 itself?
Is this element itself?
Can I say that?
Yes.
Because for every element, we have to find the first element to the left that is lesser
than the current element.
And the first element to the right that is lesser than the current element.
Right?
Because of 3 is going out.
Because of 3.
Because of 3.
That means, one thing is for sure.
That 3 is the element.
3 is the element.
For 4.
3 is the element.
That is the first element to the right of 4.
Right?
That is lesser than 4.
Right?
## [26:30]
So I need 3's index.
So in this case, the 3's index is going to be 1.
Make sense?
Now.
Now.
What is?
What is the element?
Right?
What is the element?
That is, to the left of 4.
Because what we've got for right, but what is going to be the left pointer?
Right?
What is going to be the left pointer for 4?
And what is the first element to the left of 4 that is lesser than 4?
So for that, we check.
What is present in the stack?
Because the current stack element.
The current stack element.
That is now there.
After popping out 4.
Is going to be the element.
That is to its left.
And it's lesser than 4.
We are going to see that.
I mean, now the stack is empty.
That's why it might not be clearer to you.
But again, we will surely come across a case.
## [27:00]
Well, let's say there was.
Let's consider this.
Let's say there was this 1.
Okay?
Let's say there was this 1 here.
Let's take this example.
Now.
So in that case, 1 would have been there.
Then 4 would have been there.
What is that element.
What is that element.
What is that element.
That is to its left.
That is lesser than 4.
That is exactly the element that is.
That we.
That we.
That is now at the top of the stack.
Just after removing 4.
Make sense?
So in that case, it would have been the length.
The index of this particular one.
Right?
But in this case.
In this case, since there is.
One is not there.
In this case.
There is no element in the stack.
Right?
So when there is no element to the stack.
## [27:30]
Our left pointer is going to be minus 1.
Because that means what?
There is no element to my left.
That means I can consider all the elements to its left.
No element is lesser than me.
No element is lesser than me.
That means I am the smallest.
So in this case.
The area is going to be.
Width is going to be 1.
Minus.
Right?
Minus left.
It is 1 minus 1.
It is 1 minus 1.
1 plus 1 minus 1.
Right?
So into.
4.
So it is going to be 4.
Right?
Height is 4.
And width is going to be 1.
Right?
That means 4 is the only part that can be considered.
Which makes sense as well.
Okay?
Cool.
So whenever this height is less than equal to stack.top.
## [28:00]
We pop.
We pop.
The element.
The incoming.
The current element from the stack.
And calculate its answer.
Right?
Calculate its answer.
And we keep on doing.
While this height is.
While this height is less than stack.top.
And this stack is not empty.
And then we push this stack.
Push the current element.
I mean the index of the current element.
Right?
That would make more sense.
Why the index?
Because you need the index to calculate this left and right pointers.
Right?
Cool.
Let's move on.
So now 3 is inserted.
And we have calculated for 4.
Now 1 comes into the picture.
So again.
The stacks.
Order is in Geo Party.
Because it is not going to be sorted order.
So now the incoming element is what?
## [28:30]
The incoming element is now.
The incoming element is now.
1.
Okay?
So now what is going to be the outgoing element?
I have to remove 3 from the stack to make room for 1.
Right?
So my 3 is going to be my outgoing element.
That means this one.
So now.
What is going to be my right pointer?
Because I have to calculate for 3.
What is going to be my right pointer?
My right pointer index is going to be 0, 1, 2, 3, 4, 5.
So it is going to be 2.
Right?
So my right pointer index is 2.
In other words I am saying hey.
1 is now coming in.
This is the first element to its right.
Which is the first element to its right of 3.
That is lesser than 3.
And it makes sense logically.
Now.
For 3.
What is the.
## [29:00]
So now I am popping out 3.
So 3 is going out.
Right?
Now what is the first element?
To the left of 3.
That is just.
That is the first element to the left of 3.
There is no element.
The stack is empty.
Right?
And from the figure you can see.
Indeed there is no element.
So in this case also.
You will just take minus 1.
So if the stack is empty.
You will consider minus 1.
So now the area would be.
2 minus.
3 minus 1.
2.
So 2 into 3.
That is 6.
1 comes in.
So now we are done with calculating for 4 and 3.
So this is done.
So now 5 comes into the picture.
Right?
So the incoming element is now 5.
Now when 5 comes into the picture.
## [29:30]
I can just push 5 to the stack.
And it is fine.
Because the stack is in sorted order.
Right?
And now you can understand.
Why we are trying to keep the stack in sorted order.
Because if you are keeping the stack in sorted order.
When you remove one particular element.
Right?
Now after removing the particular element.
Whatever element is there on current element.
After removing the 5.
Let's say we remove this 5.
Then we have 1.
Right?
So then we can safely say that.
Okay.
The first element that is to the left of 5.
That is why we are keeping the stack in sorted order.
Because that is helping us to find.
The first element to the left of this current element.
That is lesser than it.
In constant time.
And you can easily get that.
By stab.peak.
After removing the current element.
After copying the current element.
And right toward anywhere getting.
## [30:00]
Right toward anywhere getting.
By just checking the element.
Which is removing the current element.
Simple.
Right?
Okay.
Now 0 comes in.
Now 0 comes in.
Now 0 comes in.
And when I have to consider 0 as my smallest bar.
Then I know.
Okay.
Hey.
5 needs to go out.
5 needs to go out.
Because otherwise my stack is not going to be in a sorted order.
So 5 goes out.
I have to calculate for 5.
Because 5 is going out.
Right?
So what is that element?
What is the index of that element?
That to the right.
That is just smaller than 5.
That is the first element to the right of 5.
That is smaller than 5.
That is the index of 0.
Because this is the element.
So what is that index?
Index is 4.
## [30:30]
Now you understand why are you also inserting index.
Anyway in the stack we are going to insert the indices.
Right?
That way we will be able to find the indices as well as the original value.
Right?
Okay.
So this will be like height of stack dot top.
This is not going to be a major change.
Right?
Anyway.
And this is going to be the index of the current element.
Anyway.
That's fine.
We will make that change in 4.
Okay.
So 4 is that index.
That is the first index to its right.
That is less than 5.
Right?
What is the element to its left?
So the element to its left is 1.
Right?
So therefore we can say that you see this picture as well.
That 1 is that element which is to the left.
And is the first element that is less than 2.
Right?
So 4 minus 2 minus 1.
That is 1 into 5.
## [31:00]
That is 5.
The area is 5.
Right?
But we don't need to update the maximum.
And that makes sense as well with 5 as the smallest bar.
That is what you get.
Right?
Now 5 is done.
Okay?
So let me remove 5.
But wait.
Can we still insert 0?
No.
You also need to remove 1 as well.
To maintain its order.
So now the outgoing element is 1.
So this is the 1 that we have to calculate.
What is going to be the index of 1 to its right?
It is 4.
Straight forward.
Right?
It is going to be 4.
Same thing.
So if you see this picture.
What is the...
So you can continue till this.
Left.
It is minus 1.
Right?
Because if you remove 1.
## [31:30]
There is no element.
That means there is no element to its left.
It is more than 1.
And you see this picture.
This makes sense.
Right?
Okay.
So now this will be 4 minus minus 1.
That is 5.
5 minus 1 is 4.
4 into 1.
That is 4.
So we also calculate the area for 1 as well.
And now we insert 0 into the picture.
Okay?
0 is done.
Not done.
I mean 0 is inserted.
Now 5 comes in.
Right?
So now the incoming element is 5.
But again, if we insert 5.
Then we can't calculate.
Then we can't keep the...
Okay.
Because if 5 gets in.
Then we are able to maintain the stack in a slot.
And we are done.
And we are done.
Right?
## [32:00]
We are done traversing this area.
But hey.
You still have to calculate for 0 and 5.
Right?
You still have to calculate the answer for the 0 and 5.
In other words.
In other words.
When the element is being pushed into the stack.
But when it is getting pushed into the stack.
The answer is not calculated.
The answer is calculated only when the element is popped from the stack.
Right?
Make sense?
So for every element.
For every element.
There are two things that is happening.
One is it is getting pushed.
And when it is getting popped.
Right?
So when it is getting popped.
Then only the answer is calculated.
For that particular element.
And when it is getting pushed.
If it is popping some other elements.
Then the answer for the swapped elements is being calculated.
That's the basic fundamental.
Right?
For every element.
We have two operations.
## [32:30]
So therefore.
The max is.
O of 2 into n.
So of n.
This is the time complexity.
So you can understand your order on the time complexity.
So of n.
Now.
Since there is a stack is not empty.
Even after traversing this while loop.
So this stack contains 5 and 0.
That means that two elements that are left to be popped.
So in other way.
We are saying that.
Okay.
There are still two elements.
For that.
For whom answer needs to be calculated.
Right?
So for 5 and 0.
The answer still needs to be calculated.
So how do we calculate that?
So for this 5.
We will calculate it.
Let's pop 5 from the stack.
So in this case.
5 is lesser than this current element.
And that is why.
You know.
The 5 didn't get popped out.
## [33:00]
Right?
Makes sense.
Because 5 didn't get popped out.
Because there was no element to the right.
Or that came after 5.
That was lesser than n.
So that is why.
I can say.
That this is going to be my end of the stack.
In other words.
I can consider n.
So if you see.
There is no element to the right of the stack.
That is lesser than 5.
Right?
So this is my n.
So this is otherwise.
This index is 5.
For this one.
This is 5.
Now if I pop out 5.
What is going to be my element to its left?
That is going to be my index of 0.
It's not only 4.
No.
It is 6.
Right?
This is 6.
This index is 6.
Because it is the 6 elements.
## [33:30]
How many elements are there?
1, 2, 3, 4, 5.
Yeah.
6 elements.
6.
Yeah.
So 6 minus 4 minus 1.
That is 2.
Sorry.
1.
2 minus 1.
1 into 5.
That is 5.
Makes sense as well.
Because for 5.
We can only consider this block only.
Now 5 is removed.
Now we have to calculate for 0.
0 is there.
So you remove 0.
And what is going to be my right?
Same thing.
6.
Because there is no element to the right of 0.
That is less than 0.
Right?
And what is going to be the left of 0?
There is no element in the stack that is left from 0.
This is going to be minus 1.
And that makes sense as well.
## [34:00]
Because 0 is the smallest element.
So you can include all these heights.
Right?
So this is going to be.
Height is 0.
Right?
But area is 6 minus 1.
That is 7.
7 minus 1.
It doesn't make sense because anyway it's going to be 0.
Right?
So that's why it's going to be 0.
So maximum of these is going to be.
Maximum area is going to be what?
I think.
2 minus minus 1.
3 minus 2.
2 into.
2 into 6.
2 into 3.
6.
This one is going to be the maximum area.
This is going to be the maximum area.
Right?
So is the algorithm clear?
Is the algorithm clear?
Okay.
Let me take the poll.
How it is on?
Why are we using stack?
## [34:30]
How is stacking stack?
How is stacks helping us?
We'll code it out.
So let's see.
Okay.
Let me take the poll.
How it is on.
Why are we using stack?
How is stacking stack?
How is stacks helping us?
We'll code it out.
But is the basic idea clear?
Why is it coming to an on solution?
Because for every element we are performing this push and pop operations.
Right?
And the element is getting popped out.
Then only we are calculating the answer for that.
Right?
How maintaining the stack is increasing order is helping us to calculate the left pointer
in one time.
Right pointer anyway we are getting.
Are these things clear?
Hmm.
Yeah.
Index from 0.
Okay.
So let's code this out.
## [35:00]
I think things will start getting more clearer when we code this out.
But then we will take questions.
Okay?
Then we will take questions.
Cool.
So let me code this out here only.
Because sharing of the screens and all will take time.
So you can anyway like take a screenshot and code it out in the ID later.
Right?
So I will code it out here.
Okay?
Because anyway it's not a very tough code.
It's a very simple code.
Okay?
So the function is.
I am taking the lead code function only.
Int is the largest rectangle area or whatever it is.
Let me call it histogram.
Right?
Int.
It will be given an array of heights.
Okay?
Okay?
## [35:30]
So we will first get the length of the heading.
Okay?
That is heights dot length.
Now also we will have a max area value which is going to be my answer.
That is going to be zero.
Okay?
And what else?
We need to take a stack.
Of integer.
Stack is equals to new stack.
Okay?
Make sense?
Now we are going to traverse the array.
So for int i is equals to zero.
I less than n.
And i plus plus.
What we want to do?
What is going to be my incoming element.
That's going to be important.
Right?
So I will just do.
Keep while not stack dot is empty.
And always remember that.
## [36:00]
That is going to be my incoming element.
That's going to be important.
Right?
So I will just do.
Keep while not stack dot is empty.
And always remember that.
That is going to be my incoming element.
That is going to be my incoming element.
That is going to be my incoming element.
That is going to be my incoming element.
That is going to be my incoming element.
That is going to be my incoming element.
That is going to be my incoming element.
Right?
So I will just do.
Remember this case.
Because this is very important.
If you miss this.
You might run into an exception.
Right?
And.
And my incoming element.
Right?
Height's i.
Height's i.
## [36:30]
Height's i.
Height's i.
Is lesser than.
Right?
Is lesser than equals to.
My heights of.
Stack dot peak.
While this is the case.
That means what?
My current element.
My current element is lesser than.
Equals to.
The whatever element is there on top.
Right?
So in that case.
I have to.
Remove the stack elements.
And calculate their answers.
Right?
I can only insert.
If my current element.
Is greater than the stack dot top.
In that case.
I would ensure that the stack.
Is already increasing.
Ok.
Cool.
Now what I am going to do is.
## [37:00]
I am going to say.
I am going to add the index.
Of the.
Popped elements.
That is going to be s dot.
St dot.
Popped.
Make sense?
Ok.
Now I am going to calculate.
The area.
Right?
So we have to calculate.
The left.
And let us get the right.
And then we will calculate.
The width.
As.
Right.
And then we are going to get.
The max area.
Int area.
Is.
Height star five.
Height star five.
Height star five.
Height star five.
Height star index.
Right?
Because we are going to calculate.
For the index.
## [37:30]
Right?
So that is going to be the length.
Height star index.
Right?
Into.
My width.
And my max area.
And max area.
Right?
Okay.
Now.
Also.
We have to do.
After this is done.
Stack dot.
Add.
The current index.
While this while loop is done.
Right?
Okay.
Now let us calculate.
The left and the right.
So.
Left is going to be.
Sorry.
Right is going to be straight forward.
Right is going to be the current index.
What is going to be the left index?
Left index is.
So.
## [38:00]
If.
If my.
Stack is empty.
After removing this.
Element.
Then it is going to be.
Minus one.
Else.
If it is not empty.
Then it is going to be.
S dot.
Peek.
Simple.
Right?
St dot.
St dot.
Peek will give you the current index.
If it is empty.
It is going to be minus one.
That is going to be my left index.
Right?
So.
I get the width.
Right?
So.
This will be in the while loop.
Right?
Once it is done.
The stack is empty.
Because there can be some elements.
## [38:30]
As we just saw.
Whose for which answer is not calculated yet.
Right?
So.
While.
Not.
Stack.
Dot.
Is empty.
What we'll do is.
We'll repeat the same process.
So index.
We'll repeat the same process.
Right?
We'll repeat the same process.
Index is equals to st dot.
Right?
Now what is going to be?
My area.
So for that I have to calculate my left.
And my right.
Okay?
So my right is going to be my n.
Right is going to be my n.
That is for sure.
Right?
And my left.
In that case.
It is going to be minus one.
Right?
## [39:00]
Else it is going to be stack dot p.
Same thing.
Okay?
Now.
My.
Width.
Is going to be.
Right minus.
Left.
Sorry.
Minus one.
Right?
Minus one.
Right minus left.
Minus one.
Is going to be.
Right minus left.
Minus one.
Okay?
Bytes of.
Index.
Outgoing element.
That is the smallest bar.
And that is what I am calculating the answer for.
Into with.
Okay?
Max area.
Update.
Math dot max.
Max area.
## [39:30]
And area.
Return.
Max area.
And get done.
So don't forget this step.
Don't forget this logic.
I am telling you where you can go wrong.
Don't forget this logic.
I am telling you where you can go wrong.
Don't forget this logic.
Otherwise if you do an st dot p.
You will run into an exception.
Right?
Don't forget that when you are doing.
Like when you are done with the traversing of the full loop.
When you are traversing the stack.
It is empty.
You remember that your right is going to be n.
Otherwise your right is going to be i.
Right?
And always remember if the stack is empty.
If the stack is empty.
It is going to be minus one.
In both the places.
Right?
And what else?
And also remember.
Don't forget this condition.
Otherwise whenever you do a stack dot p.
If the stack is empty.
## [40:00]
You might run into an exception.
You might run into an exception.
So always remember.
Whenever you are solving a stack of key problems.
You are doing some sort of a pull.
Or a peak.
Or seeing the top.
Or popping elements.
You have to always do this.
You have to check whether the stack is empty.
Because if they are trying to pop or peak.
And the stack is empty.
You might run into an exception.
You will run into an exception.
That is why.
Always sanitize the stack.
Before you do a pop peak operations.
Right?
Push.
You can do any time.
Because you are just pushing.
So that is fine.
Right?
Yeah.
So now.
With this code.
Any doubts.
Let's check.
And always.
And please code this out.
## [40:30]
Right?
If I haven't seen this problem before.
It is very hard to come up with this solution.
I see this was asked a lot.
By Microsoft and Amazon.
Meta as well.
So yeah.
Any doubts?
It is a good time to talk about doubts.
This is a completed code.
Right?
This part in the while loop.
And this part is almost the same.
Almost the same.
The only difference is the right.
Here.
The right is going to be.
Yeah.
Yeah.
I mean that is O of N only.
Dinish.
O of N.
The case is lesser than N.
So O of N plus N is N.
Cool.
Any doubts?
Quicksort ka recording.
I have to check.
Don't worry.
I mean focus on the other topics.
We'll see what can be done about that.
What can be done about that.
Which line have you?
Yeah.
I mean that is O of N only.
Dinish.
## [41:00]
O of N.
The case is lesser than N.
So O of N plus N is N.
Cool.
Any doubts?
Quicksort ka recording.
I have to check.
Don't worry.
I mean focus on the other topics.
We'll see what can be done about that.
Which line have you?
I have to check.
I have to check.
Don't worry.
I mean focus on the other topics.
We'll see what can be done about that.
Which line have you?
I have to check.
I have to check.
Don't worry.
I mean focus on the other topics.
We'll see what can be done about that.
uh which line we're with no it is going to be less than equals right because
## [41:30]
yeah they're only going to pop elements if it is later i mean if it is less than equals right
wait one by one
you don't get right i in one loop and one loop in y one loop n i because you have when you're push
popping the current element right what is that element that to the right of the current for the
## [42:00]
popped element what is the first element to its right that is just greater than n there is just
lesser than it that is what that is right right and when you're done with the element there is no
i so in that case there is n right there is no element after that i just explained this right
okay
uh just one thing i think this would be lesser than it's my mistake because i think so it was
right because what we're trying to do is we're trying to maintain it in a sorted fashion right
## [42:30]
and even if there is let's let's sometimes trying to think in this fashion that let's say
you have a five already here and there's this five that is coming in
what happened just a second okay my bad it's using the laser so let's say there's a five here right
and now you're trying to push one five so ideally the case is like this so you just draw the diagram
so you have a five here right and now there is another five that is coming in right so there's
another five coming in so that means what that means that means that this five if you pop this five
## [43:00]
out right if you pop this five out it is going to consider that this is going to be the first element to
a side that is lesser than but that is not true because now you're ideally saying for this five
you don't include this five into the answer but no we will include this five into the answer
in other words this case this case that we were seeing this case would fail right
uh we just solved the problem right uh this one this one right so ideally when this four was there
like four is already there in the stack let's say four is coming in so if you now previously what
we're doing by doing a less than equals two that's the case where i missed so you are saying okay
pop four and consider this four this bar as the first element to the right which is lesser than
that is not true right so therefore therefore this should be lesser than yeah it was a good punch
## [43:30]
of it i missed this okay that's just fine that's just fine
okay let me also give you the code that i just run in the id
this is the code this is a working code this this code is like here i haven't considered this left
## [44:00]
right within all these things but yeah i mean just just a bit fancy version of this particular code
that i didn't like that anyway cool uh things we are right i mean now the concern is fine right
we can move on to the next problem
## [44:30]
cool 100 percent time that's fine okay cool now let's quickly move on to the next question so
okay this is done largely on instagram right i give you the solution i also give you
the code let me give you with a side minus left minus one right
## [45:00]
these are just basic formulas just go and uh think about this you will find this anyway so the next
question is a very very important one very very important one right and if you hadn't solved this
question this will be again very hard to come up with the solution right so this solution that's
a very famous question we call it min stack this is a very famous problem like if you are if you're not
solving this problem before you are sitting for the interview and you face this problem it would be
very hard that you're going to solve this problem right it looks easy though right but the optimal
situation is not as easy as you think okay cool so this problem says that you have to design a stack
right and you design a stack there are a couple of operations that you have to design you have to
design push you have to design the pop element you have to design uh push basically the signature would be
## [45:30]
the interval right in value pop is easy right then you have to again give the element top
right so for push your time complexity should be should be of one for pop it should be of one for
top it should be of one as the as the operations are for stack right and you can use underlying an
array and increase that release whatever you want to whatever you wish to right and then so far so
good but then now there is this extra function get mean right get me so this this retrieves the
minimum element in the stack and this is where things get interesting see let's see our stack okay
## [46:00]
so let's see your stack and the stack is basically let's say uh uh let's say you are pushing let's say you're
you're pushing one to the stack so you push one to the stack fine nothing you just push the stack right
then you okay sorry i'm just following the example so let's say push let's say you're asked to push
minus two to the stack initially okay now you push a zero now you push a minus three okay now you are
saying get me the minimum element of this get me the minimum element in the stack right or let's say
let's let's let's consider like this you push minus two first minus three first and then you push
minus zero and then you push minus two and now the stack is saying give me the minimum element from the stack how
## [46:30]
do you get the minimum element from the stack you have to traverse the entire stack right so basically
what you do is you have to pull like pop out all the elements of the stack into a temporary stack
and while you do that in the process you would calculate the minimum element and then you push
back all the elements into the stack so now to do so your time complexity becomes so often to get the
minimum element right so you have to say no we have to do this in one time constantly and how will
you do that how will you do that right because this is not possible right when you are when you are
being asked to find the minimum element in the stack you need to traverse all the elements right
you cannot do this in one right but we have to figure out a way such that this also happens this get me in
operation also happens you know one thing how would you how would you do that so the first idea that
## [47:00]
should come into your head is let's say this is the this is the uh stack that is being approached
this is where that is being given to you and you are being asked elements asked to add elements in
this order minus two zero minus three remember there will also be a pop operation as well right there
will also be a population as well but anyway so what we'll do is let's consider this example now so
minus two zero minus three push then we have a get min then we have a pop then we have a top and then we have again a get one right so this is the order right so we push
minus two you push zero and you push minus three and now we are asked to find the gateway how we
do how do we get the gateway right so for that we maintain another stack right and we keep on tracking
## [47:30]
the minimum elements as it is and pushing on to the stack for example when we push minus two the minimum
element so that we have seen so far was minus two so we push minus two to the stack right now when we
when we push zero the minimum element that we have seen so far is minus two still so we push minus two
to the stack now when we push minus three to the stack the minimum element is updated to minus three
and therefore we push minus three to the stack so now when you are asked to get to find the get min you
just push this element like you just say okay return me this this the peak element of this stack and that should give you
minus three right so you get the get min you know one thing right what about the push which is also one
because now ideally what you're doing is i'm maintaining a minimum element and you're pushing
it like you're pushing one element here and you're pushing the minimum element here the other stack
## [48:00]
that is also constant operation let me see if the pop operation is constant right so what if you pop
this element what happens you have to pop this element from the stack and also have to pop this
element from the stack as well because now if you call again a get min this should return to the
minus two not minus three because this minus three is removed right so therefore this pop is
also one so pop is one get minus one one is push is also one now let us see the top is one
top is also one right because the top is just basically doing an st dot peak right that will
give you the zero and then again if you need a get win that is also one because now you're returning
this minus two right you're returning this minus two so therefore now though you need an extra space
of o of n like this space being extra right this space is not considered extra because anyway you
have to like take this space but this space is considered extra so then you are using an o n space
## [48:30]
but all the operations is constant right so o n space but all the operations are constant so is this
is this is the solution clear to you is this solution clear to you that is a linear space uh solution
but all the operations are constant just by taking an extra stack you are able to figure out
right any questions
## [49:00]
that's what you're doing right anyway i consider that you have understood the solution uh and this is
## [49:30]
is not going to be the optimal solution because now the interviewer will tell you fine you did a good
job by bringing all the operations to constant time but now also you have to ensure that you are
doing it in constant space you are not going to take any extra space at all to solve this problem
and that's why the solution gets really interesting because this solution is easy to find but not
this one where you also have to do it in extra space because see the idea is that let's say now
you have minus two where your minimum is minus two zero and now your minimum is let's say your minimum
value is updated to minus three at this point of time and now you do a pop operation
now when you do a pop operation you're removing the minimum value for example there was another element which
## [50:00]
was one which was not the minimum value so far so if you pop this if you pop this and call the get minimum
minimum your minimum value is not unchanged it's unchanged so therefore just like minimum value
like whenever you ask for the get mean you can just use this minimum value variable to return you the
like the correct minimum value right but what happens what happens if you're not maintaining
this extra space if you're not maintaining the extra space what happens when you remove this minus
three that means when you remove the current minimum value in that case now you're left with zero
and minus two but at the same time because see if it was only push you would have been just
keeping on the track keep the track of the minimum value but there's a pop as well and the problem
with pop is when you pop the minimum element out of the stack right you need to update your minimum value again
## [50:30]
you need to update your minimum value again so in order to update the minimum value again
i have to traverse the again array again or the stack again which is not possible because you cannot
bring the complexity down to o of n or anything greater than o of one so now when you remove the
pop the minimum value out from the stack you have to come up with an approach so that you know
the next minimum exact element exactly in one time so now when i remove this minus three my
minimum value should automatically point to minus two in constant time and we have to devise
some magic for this no sorting would be log and log and that would be like that would make matters worse right
so the point is when i remove when i pop the minimum value i have to immediately know somehow
## [51:00]
that okay what is going to be the next minimum value or what was the second most minimum value
right or what was in other words thing like this when i remove the minimum value what was the minimum
value that was present before this element was pushed in so if you see the minimum element here was
minus two the minimum element here was minus two and then when minus three got pushed in then my
minimum value at that time was minus two after that it got updated to minus three right so i have to
somehow know okay okay i mean now it is like before minus three the previous minimum value is minus two
so i have to know that so previously how you were knowing that this space this extra space that we
were taking was helping us so when we were removing the minus three right this minus two was there for
## [51:30]
us to give the next minimum value that was there that we have seen before this minus three was pushed
so before this minus three was pushed what was the minimum value right that that value was given to
us by this stack you know one time but now we have no we don't have this stack but we still need to do this one
time so here is a trick that we follow to get this done in one time so let's say let's consider this case
when the stack looks like minus two and zero and minus three is coming to the picture you might get
back to the case when minus three is getting pushed to the stack okay so when minus three is getting
pushed to the stack what is happening is the current minimum value the current minimum is minus two
now it is going to change to minus three that's fine right but here's the catch here is what we're
## [52:00]
going to do so minus three let's consider current like the x x as minus three which is the incoming
element right and we see that the incoming element that means x x is less than current minute
what does that mean that my current means value is going to change right now what i will do is now what i will do is
in this case if i see that my current current means value is going to be updated that means what that
means hey my current means value is going to be updated so when this current value so my current
means value is going to be updated to x that's fine but hey hang on when this x gets popped out
then again i have to i have to point my current minimum to this value in other words current minimum
## [52:30]
value is minus two it is going to be minus three now but when minus three gets popped out again it
has to revert back to minus two so i have to know this how would i now ensure this in one time okay now
having said this let us write a simple equation we know that x is less than current min right so can
we say x minus current min is less than zero we can say that right because x is less than current min
so x minus current min is less than zero now let us add x on both sides this way no one is going to
tell you i have seen a lot of lectures but like everyone will just give you the formula be it on geeks
for weeks or any other place but maybe people will actually give you the intuition that i'm giving you
right now okay so just add x to both the sides just add x both on both the sides so 2x minus current min
## [53:00]
is less than x can we come from can we come across this formula we can come across this formula right
so what we'll do is what we'll do is instead of instead of inserting instead of inserting
minus 3 here instead of inserting minus 3 here we would insert 2 into minus 3 that is x is minus 3
minus current min that is minus 2 right so it is minus 6 plus 2 that is minus 4 so instead of
inserting minus 3 we would insert minus 4 right how does this help us so we are inserting this value
## [53:30]
2x minus current min let's consider this value as y which is minus 4 right this is what we're doing in push
okay so we see that the current element is it less than the current minimum then follow this process
then don't insert that minimum element insert this value of y you will see how it helps us right
and if x is great and if x is greater than current min then it's fine then just go and add x then in
that case it's fine right so if this is y then in the stack or in the link list right push this y
else just push the original element that is x then you don't need to worry because i mean in that
case what happens in that case you see that uh i mean uh and when you pop the element that
element is not going to the minimum element so you there is that it is not going to change the
## [54:00]
current minimum but only when my current minimum has the potential of changing then only you have
to push this way how is it going to let's see okay now let's say this minus three is going to get
popped out now we need to revert back to minus two now two things we have to understand when i'm
popping out minus three and this current minimum is then updated to minus three right okay now when
i'm popping out minus three from the stack there are two things i have to ensure one am i popping out
the current minimum so the first question when i'm popping the two questions arise am i popping the current
minimum right and the second question is if i'm popping the current minimum restore to the restore
## [54:30]
current minimum to the next minimum value or the previously seen minimum right so in this case let's
say i mean so i'm removing minus three right now when i'm removing minus three how would i know am i
popping the current minimum value so let's say this value that was being pushed is y that means this
value right so we'll check key y is it less than the current minimum that you have got here
right and we know and we know that if this value is the current minimum this y is always going to be less
than the current minimum we just saw from this equation right so here it is minus four so it is
minus four and the current minimum is minus three so minus four is less than minus three you know
yes yes yes we're popping the current minimum value because we saw in the equation because we saw in
## [55:00]
the equation that according to this equation right according to this equation 2x minus current
minimum that is the this that is the value of y that is the element that you're pushing into the stack
whenever the current minimum is getting updated it is always going to be less than the current
actual current minimum so if there is so if you now see okay the value that is there at the top of the stack and
is actually less than the actual current minimum there is an actual current minimum therefore you know okay this is
actually the current minimum element and we are popping the current element minimum on the stack so that is the
case if that is the case right then then you have to restore the current minimum that is you have to
restore the current minimum obviously you will pop this element out that's fine but you will also
## [55:30]
restore the current minimum value to minus two that is the previous three c minimum value in other words
you will restore this to this value to this value so current minimum right now is x right you will
restore to this how will you do that so just transform this equation right so now what we what we will do is
so this current minimum is now the previous previous minimum right you can consider this as the previous minimum right so we can say that
2x that is 2 into current minimum right 2 into current minimum minus previous minimum is equal to minus
4 that's the value that we insert into the stack that is the y right this is now the current minimum
## [56:00]
and this is the previous minimum right so now 2 into current minimum minus previous minimum equals to
minus 4 so my previous min is going to be 2 into current min plus 4 minus or minus 4 that is plus 4
because we are building it here so what is going to be 2 into current min what is my current min my current min is minus
3 so minus 6 plus 4 is equal to minus 2 that is what we were that is what we would set the value here and
that is what exactly my answer was right that is what my exactly my previous minimum was and just by
using this equation we're able to get the previous minimum in constant time and now you understand why
## [56:30]
are we doing this equation because in the value that we push to the stack we are not only storing the
value of the current minimum but also storing the value of the previous thing right and we are pushing a value that is
lesser than the current minimum deliberately so that we understand that okay yeah am i popping the
current minimum yes am i popping the current minimum because we always know that this y is going to
be less than my currently and then if that is the case i have to restore the current minimum to the
next minimum value and how would i do that this equation will help us so if you see 2x is 2 into
current minimum minus previous minimum because my previous minimum value is there right and now i know
that this is minus 4 because this is y right so from here you can easily calculate the previous minimum
## [57:00]
is this thing clear when i quote this out things will get further clear but
when i put this out things will get clearer clearer further but at least now you understand the things
this is the concept this is the equation that you have to keep in mind right
this trick i didn't come across i i solved this problem i i was able to come across till this
till this but for this i took help but one thing which i did this equation which i explained
like i came up with why this is happening because i saw some tutorial and there it was just mentioned
## [57:30]
hey the algorithm is whenever you see a element whenever the current minimum is getting updated
just do this just put 2x minus time minimum into the stack and then when you are popping out the
current element just use this formula but no one was explaining at that time i don't know whether
solutions right now exist i mean explanations exist but at that time when i saw this problem four
years back there was no explanations why this 2x into currently is happening like i showed you started
from this equation right x minus 5 minus 0 i derive all these things for you right to make things
clearer for you and help you understand why you are using this one but that thing was not there okay any doubts guys
before i code this out like when i code this out you will be able to connect the dots and things will
## [58:00]
get more clear but before that any like doubts fundamentally or you want me to quote this out
and then take the doubts cool let's quote this out and we'll see uh yeah i will quote this in id
because this is impossible to quote this in here okay cool so let me now share the screen and let me stop this
huh
## [58:30]
are you able to see the screen guys
are you able to see the screen guys yes not because my ipad is not showing
okay cool uh okay so what we're going to do is we're going to take a couple of things right we're
going to take a couple of things that means we need to have the list right we need to have the
size of that list and we are also going to keep the uh the current like the minimum element right so
## [59:00]
what we're going to do is we're going to define two of the elements publicly so long
minimum element right then we need to save the list of long right because i'm taking long because that
element can be bigger so just of long right um uh the lst the underlying array list that will use to
store the stack and i'm just taking a size value okay cool so now what i'm doing is i'm going to
initialize this list to a new array list size should be zero to start off with and the minimum
element the minimum element is going to be integer dot max element plus one right like i'm going to
## [59:30]
take the as max value as possible for the minimum so integer dot max value plus one like you can
consider i'm taking an infinite element as my minimum element you can consider this right this
should be one l otherwise this would get converted into it right that is why one l is important
okay because both are integers right so integer if i don't put this one l this will one is considered
as an inch so in plus it will be in so it will get converted into an inch that is why i don't know one
okay okay cool so it makes sense remember that if you don't put this one now what will happen is
## [60:00]
this integer the max value plus one so this will overshoot because this will be converted into an
right so before this assignment to min element this will overshoot and this will be some negative value
and then this negative value will come in the minimum so it will give you a wrong answer right so make
sure that keep a track of this one right because this here you're saying before doing this addition
convert make sure that it is a long addition so that the resultant value is stored in the long
and then assigned to this minimum right cool now let's talk about the push pop and the get min right
so the get min is going to be pretty simple so we'll just take a return int of min element it is going
## [60:30]
to be as simple as that that's what we're saying okay now now let's consider the push okay let's consider
the push just a second okay okay okay cool so let's let's let's let's try the push so let's say key
if let's take this uh value to be pushed in some variable right okay and now we check that okay if
## [61:00]
the value is less than the current minimum right if the value is less than current minimum then we'll
do something or the minimum this is the current right now in that case this to be pushed the value
that is we push to the stack needs to be changed right and what is going to be the value that is going
to be two into long of value because we are updating the max right this is the current minimum this is
going to be my current minimum in that case two into long of value right minus the current minimum
that is my minimum element that minus my minimum that's what i just told right this is my value
## [61:30]
that is going to be pushed into the stack right and i'm also going to update my minimum element to
value okay now if the value is not less than the minimum right if the value is less than the minimum
element that means the minimum element needs to be updated which i'm doing in line 17 and in line 16 i'm also
updating the to be pushed value because in in this case we are not going to directly push the minimum
element right because we want to push this value so that we are able to store what is the next
minimum element which is this this in this case right when you pop this you will get this value from
the equation okay now what we're going to do is if the value is not like it is greater than equal
so then it's fine there's no updation in the minimum element and that's long and the and we'll push
## [62:00]
directly this value right to the stack so we'll just do lst.add to be pushed and we'll just do a size
plus plus we're keeping a size plus plus because that would help us to check whether this stack is empty or
not in pop otherwise again we have to do an lst.size and that would increase the complexity
two of n so we don't want to do that that is why we're keeping a size variable right make sense okay
so now cool so this is done so now let us uh pop like let us write the pop pop and top is going
to be pretty similar okay so now in the pop we get the element right that we are going to pop okay
so lst.get size minus one here if we didn't if we are not keeping the size then we have to call
## [62:30]
the lst.get size function and that would have increased the rank of this that is keeping the
size right okay so lst.get size minus one and now we are checking okay if the element if this element
that is at the top of the stack is it less than the current or the minimum element is this as a
minimum element this is this means what oh the minimum element is itself getting popped out the
minimum element is still getting popped out so in other words i know that i have to now change the
minimum element right so my minimum element will be my element is going to be updated to two into
## [63:00]
long of minimum element right according to the formula which i'm getting so what was the formula
going to minimum element right minus the current element that will give us back the previous minimum
element right okay going to long minimum element minus and then we are going to remove this element
lst dot remove size minus one so this will get removed right and we are going to do a size minus
## [63:30]
cool make sense okay yeah so we're removing this element from the stack and do a size minus minus
and we are just upgrading our minimum element because if the current element itself is the minimum
element and that we are checking by you know element is less than the minimum element right
that means whatever was imposed in the stack in this case we're upgrading the minimum element
by doing two into minimum element that is the current minimum element minus
the element that the value of y that was being pushed in the stack that would give us back this
this element that is the previous right now it's all about top so top is also fairly straightforward
so top is also this top is all exactly going to be the same so we check what is the current
## [64:00]
hey what is the current element so the current element is the minimum element in this case
you don't update the minimum element value because they're not removing it but our elements
value our elements value will get changed to minimum element that means what hey is the element
less than the current minimum element that means okay that means oh okay that means the top is
exactly the minimum element right so therefore that is why we are making the minimum because remember we are not
storing the minimum element directly into the stack right so if i see okay my element is in the minimum
element so then i know that okay this current element is the minimum element so equated to minimum
element right and if it is not the case then i know that directly that this element would have
been was pushed to the stack that means this element directly was pushed in the stack and this
## [64:30]
condition was not met so therefore directly this value was pushed into the stack so therefore we don't
need to update this value right so we can just directly take that from the stack and you can just
return so return to return off int of minimum right cool let's run this there are some errors
that's all these errors line 16 means of error
okay what are there is to be pushed
what is there not a statement not a statement
## [65:00]
minimum element is long right this is long this is long now this should have been long this issue
should have not been the case because it was a larger precedence but there's some other error
what is the error what is it i'm missing
## [65:30]
what do you mean by dot class expected
what's wrong dude should i'm gonna be the case no wait there's something wrong let me check this
you guys also try to debug with me what is going to what is wrong here
## [66:00]
this one
you
you
you
## [66:30]
okay this seems weird what is going wrong here
let me see what you guys are saying
okay uh what that's what i've done right oh sorry yeah my bad
yeah that's a brain fade moment yeah sorry
## [67:00]
cool yeah
so this should be this
what's it that's an error right okay i think i've done it in multiple pieces yeah okay
there are some things which seems so fairly trivial but then you can't just get your hand
around it for a moment this was one of those pieces right so okay cool cool cool it's done
okay you should be it right fine great uh so let me share the quote while you
share any doubts if you have and then we'll end the class we have 10 more minutes so
yeah do you guys uh any concern
## [67:30]
both these problems like you learn some new thing right i mean these these are not easy problems and
we learned two different paradigms of stack problems in the last class also we learned two
different paradigms so we have solved around five problems in stack and are you feeling a bit
confident in stacks at least now after seeing this problem and either you can still feel free
to ask any questions regarding stacks or this particular problem if you have but these are
roughly the different paradigms of problems in stacks if you're comfortable with these problems i
will give you a couple of homeworks to try to solve these so try to solve for the max stack right try
## [68:00]
to solve for the max stack we use long data type because see it might happen that since you are doing
this now since you are doing this where did it go okay just a second this one you are able to see
the screen now yeah so since you're doing this uh you're doing this right so what can happen is
this to be pushed value the element that is getting pushed to the stack this can come below the integer
because see what is the minimum element that is possible the minimum element that can be inserted into
stack is integer dot min value right now it is now this to be pushed value is going to be lesser in
## [68:30]
this case the two boost value is going to be even lesser than integer so you need a long to handle
that right understand this this minimum element at worst can be what integer admin value now
this to be pushed we saw that is going to be the element you're going to push when the minimum
is getting updated is going to be the minimum element in itself so that is why it is going
to be lesser than integer admin value so therefore you need a long so that's why i'm like i've
converted this entire problem into long and this is something you have to do otherwise you
wouldn't run into issues right does that make sense now why we use long show it
okay so even you will stall max stack uh that will give a good revision for that
and also solve this problem max frequency stack that is also a good problem
## [69:00]
max frequency stack solve these problems and then uh also i'm giving a couple of more problems uh
as well
solve this problem maximum left angle this is also where you're going to find histogram
and also solve this problem
this is another problem wait let me find another problem that i had
## [69:30]
what's the other problem wait let me find it out
wait this element this problem next greater element one and next element two so this is one problem and
this is the other problem solve this this will be easier now that you have solved histogram these two problems
would be easier uh also solve this maximum maximum rectangle is a bit hard so you can avoid this one
## [70:00]
now and yeah cool so next frequency stack this is also an important problem solve this max frequency
stack as well like this one these three should solve
cool uh okay so is stacks and queues are a bit clear right now like i'm launching this goal in
overall stacks and use whatever we learned we spent three classes on stacks and queues so
now is our stacks and use our stacks and queues clear at least whatever problems we solve because
like these problems are going to revolve around this only so there's nothing much there's not much difference that you're going to find
## [70:30]
cool 93 percent says yes so cool i think i will end the class so next class would be on monday so
let me see what is the topic for the monday's class we'll let you know but i think it is going
to be priority queues and heaps yes because we are you see the syllabus we are going to continue
accordingly so we are done with sorting we are done with stacks and queues so yeah it's going
to be week 12 and we are going to start with heaps and heaps and right so come prepared
with a bit of hip sort because we're going to delve into heaps or like heaps or not
heap sorting in general but we are going to solve into problems that involve heaps and
## [71:00]
private queues and problems that would be solved using heaps and private queues right again a very
important topic very important concepts you need to learn how to use heaps and private queues
because those problems are very important and they're asked a lot in all these interviews
cool then i will see you in the next class probably on monday till then stay safe goodbye good night
and if you have any doubts you can reach out to me on instagram good night guys thank you so
much for joining in and i will see you about that quick sort of recording what i can do other
recordings should be uploaded or if it is not then let the team know in the discord channel
## [71:30]
and i will see you in the next class as well and i will see you in the next class i'll see you in the next class
and i will see you in the next class i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
## [72:00]
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
## [72:30]
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
## [73:00]
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
## [73:30]
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
## [74:00]
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
and i will see you in the next class
