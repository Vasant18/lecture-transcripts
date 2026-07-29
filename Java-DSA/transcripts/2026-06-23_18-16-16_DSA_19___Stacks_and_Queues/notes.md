# DSA 19 | Stacks and Queues

## [00:00]
Gracias.
## [00:30]
Gracias.
## [01:00]
Hey, everyone, we'll wait for a couple of minutes until you start.
So what was the last was about?
I forgot.
Okay, Moini, we'll take a look.
## [01:30]
I don't know why, what is the issue, but I have put it forward multiple times on my side
as well.
But we will see.
So can you just probably...
Yeah, you can start from here.
Today's going to be a new topic altogether.
Can someone post down the topics that are not being uploaded yet?
Maybe I can give me a list.
Maybe I can put it out in the group again.
Okay, I think for quicksort, we don't have the recording, I guess.
## [02:00]
That's what I get to hear from, unfortunately.
You'll see.
You'll see.
Don't worry.
I mean...
Sorting videos much and quick.
Merge should be there.
I think there is some issue with the quicksort.
I mean, that's fine.
In the worst case, what I will do, the two problems that I solved, maybe I would, like,
make some YouTube video and upload it and share it with you guys.
It's not a bigger concern.
Maybe you have the problem, right?
You will see.
Backtracking one also not uploaded.
Now, this is a problem.
Backtracking is an important topic.
## [02:30]
Let me see.
Give me a list.
Someone, like, take my Instagram and someone please volunteer to send me the complete list of classes that have been missed or not uploaded.
This is my Instagram.
Just feel free to ping me with the list of topics that are missing and we'll see what I can do about it.
I will talk to...
Talk once again.
Quicksort is fine.
Quicksort is fine.
Quicksort will take care of that.
That's not a very big topic, but backtracking is an important topic.
## [03:00]
So, it's important.
Okay.
Anyway.
Just letting them know.
Give me a moment.
Okay.
Cool.
So, yeah.
Yeah.
I mean, all these topics are mutually exclusive.
So, you can attend today's class and see how it goes.
## [03:30]
And you can always go and check out on the lectures that are already uploaded.
So, yeah.
I mean, in today's class, we are going to start with the stacks and queue series.
So, today we are going to learn mostly queues.
So, I'm sure you guys know what queues are, right?
I mean, queues are basically like a data structure, right?
It's basically considered an array or a linked list, right?
So, when you put elements and the element, when you add an element, it goes to the end of the queue, right?
And when you remove elements, it is removed from the start of the queue or the front of the queue.
That is the first element is removed, right?
So, you remove the elements in the first position and you always add elements to the last position.
So, it's basically a last in, first out.
## [04:00]
That is basically what a queue is, right?
And we will learn stack.
We will see stack is mostly a FIFO approach, right?
So, we were learning recursion, right?
And when we were learning recursion, we were talking about the call stacks, right?
When one function would call each other, right?
And then, so, let's say there is this recur function, right?
So, let's say factorial of five, right?
We learned about factorial of five.
So, factorial of five, we'll call factorial of four.
Factorial of four, we'll call factorial of three first, right?
So, it gets inserted into the top of the stack.
And in this way, all the way to factorial of zero, right?
So, then factorial zero gets executed.
And so, it is on the top of the stack.
It is the latest addition to the stack.
And it gets executed first.
And then, fact one gets executed.
Then, fact two, fact three.
And at the end, fact five would get executed, right?
## [04:30]
So, stack is a FIFO approach where the element that comes first,
that comes last, right?
Is process first, right?
I think I messed this up.
This is a first in, first out is queue.
And stack is a last in, first out, right?
I always keep on confusing this.
My bad.
But yeah, I mean, stack is last in, first out.
So, the element which comes last, they go out first.
And the elements which comes first, always goes out first.
So, that is basically what a queue is, right?
So, I mean, we follow this queue data structure, logical.
I mean, we follow this queue data structure everywhere, right?
Whenever you're standing in a line or any queue, right?
So, that's where the name also derives from.
So, that's what a queue is.
It's very simple.
## [05:00]
So, we will basically, what we'll do is we'll solve some problems today.
We will focus mostly on queues.
Next class, we want to focus on stack problems.
Stack is a bit harder.
Like, you expect a bit of harder problems.
But today also, we will solve two hard problems.
Like, two lead code hard problems.
One medium, one lead code hard, okay?
And those are equally very, very important and very classical.
And they're very famous problems, right?
They're classical problems which you cannot dismiss, right?
So, we'll discuss those two problems.
Just before moving forward, there's also a concept called DQ,
which we'll also learn in today's class.
So, DQ is basically, I told you, right?
That in a queue, right?
You have the first and first out concept where, let's say,
you have the numbers coming like this, okay?
So, two comes, right?
## [05:30]
Then you add three, then you add four.
So, always you're adding the numbers at the last, right?
And when you have to remove the number, right?
So, always it will be removed from the first, right?
So, two will be removed first, then three will be removed,
and so on, right?
In case of a DQ, in case of a DQ, what happens is,
it gives you extra function to the queue,
where you can add elements, both at the front and the start, right?
Sorry, at the start and the last,
as well as you can remove elements from the start and the last.
Something that you cannot do with stack.
Stack is set.
Stack is always fast and first out, right?
There is nothing called DStack or something.
Stack is always monodirectional.
It is always like a first and first out,
like the element that comes first,
that comes last will always be popped out first, right?
But in case of a queue,
## [06:00]
there is a special version of a queue called DQ.
We'll again solve problems on that as well,
which where basically, what does a normal queue say?
The queue says that elements,
when an element comes,
when an incoming element comes,
it is added last, right?
And when it is removed, right?
When it is removed,
then it is removed from first, right?
DQ is just a special version of queue.
It's a special version of a queue,
which gives you extra capabilities
where you can also add last.
You can also add first.
You can also remove first.
You can also remove from last, right?
So let's say if I want to do this in a DQ way,
I will do something like DQ dot add.
So in Java, you have this function, right?
DQ dot add first two.
So it will add two at the front.
Then you can do DQ dot add last three.
## [06:30]
So it will add three to the last.
Then you can do something like DQ dot add four,
add first, right?
So it will add four to the very first.
And then you can do something like DQ dot add,
DQ, DQ dot add last five.
So it will add,
so the queue will look something like this,
four, two, three, five, right?
Now you can do something like DQ dot,
you can either remove it from last
or you can remove it from first.
So if you remove it from last,
five will be removed.
If you remove it from first,
four will be removed.
So in this case, this will go on, right?
And there is a function called DQ dot empty, right?
That checks whether, you know,
your queue is empty or not.
Alternatively, what you can do is
## [07:00]
you can also check DQ dot size.
Is it equals equals zero or not?
It gives you the size of the DQ, right?
Similarly for queues as well,
similarly for queues as well,
you have this empty and size function.
Similarly for stack as well,
you have this empty and stack function.
This will be done.
So these are the very basics of the queues,
the DQs and stacks, right?
So we'll solve problems mostly.
I'm very sure these things you already know,
but just a quick refresh in case you're trying to get.
Right?
So let's take a quick poll and see.
If things are clear so far, you're with me.
So we'll move to the problems directly.
Yeah.
QSP4.
Right.
I actually always confuse these.
So we move ahead with the problem.
## [07:30]
So we start with a very, very famous problem.
This was actually asked in Amazon long back
when I was interviewing in college.
Amazon didn't ask me directly this question,
but when my friends were interviewing at Amazon,
they got this question.
And then this question became very popular.
And so we'll see what this question is, right?
So this is a very famous problem, by the way.
So let's say that you have stations, right?
So the name of the problem is, there are two names.
One is the petrol failing problem or the gas station problem.
## [08:00]
And so if you're giving interview in the US, right?
Then this problem is named as a gas station problem.
If you're giving interviews in India,
you would call this problem a petrol failing problem.
Right?
So the difference is the lead code.
This problem goes by the name of gas station.
Lead code 134.
You can take a look.
But just a little bit of history before the problem.
Like why is it, why is it named in a certain way?
So in all the Britain colonies, especially in the UK and all the colonies where Britain ruled, right?
We call petrol.
As we all know in India, we call it a petrol.
But in the US and a couple of other countries, we call it a gas, right?
So that is why lead code is a US-based platform.
So there you would see the problem as a gas station.
## [08:30]
But if you search in an India-based platform like Geeks for Geeks,
you would probably find it a petrol failing problem.
So both are the same problems, right?
So the problem says that, okay, so let me just draw it in a better structure.
Yeah.
So the problem says that there are a couple of gas stations where there are N gas stations, right?
For our case, let's consider that we have five gas stations, right?
And every gas station has some capacity, right?
So this gas station has a capacity of one.
This gas station has a capacity of two.
This gas station has a capacity of three.
This gas station has a capacity of four.
And this gas station has a capacity of five, right?
Now, to travel from one gas station, to travel from one gas station to the other gas station, right?
We have to incur some cost, right?
## [09:00]
So you can consider this cost as distance, right?
As a distance between the two.
So I will color that in red.
So let's say to go from gas station one to two, it will take you three liters of petrol, right?
Considering that, you know, to traverse one kilometer, you need one liter of petrol.
Let's make this simple assumption, right?
So the distance between the gas station one and gas station two, let's say, is three.
So to traverse a distance of three, you would require three liters of petrol, right?
So to traverse this distance from first gas station to second gas station, it would require three liters of petrol, right?
So from two to three, the distance is, let's say, four.
So to traverse from two to three, you need four liters of petrol, right?
## [09:30]
Similarly, from three to four, it's five.
Then from four to five, it's one.
And five to one is two, right?
Three, four, five, one, two, right?
Okay.
So now this is the problem.
So you have given some gas stations.
At every gas station, you have a capacity.
Like at this particular gas station, let's say that this particular gas station, you can
fill only one liter of petrol.
At second gas station, you can fill two liters of petrol like that.
Okay.
You have to first figure out that, hey, tell me a gas station.
Tell me a gas station from where I can start my journey.
And I have to complete the circuit.
For example, let's say I pick this gas station too.
Okay.
So now if I start the journey, so let me mark it as green.
## [10:00]
So let me, let me say, I start my journey from this gas station.
And I have to, if I, if I will always travel in a clockwise direction.
So from two, I will go to three, three, I will go to four, four, I will go to five.
And then I will come back to one.
And then I will come back all the way to two.
So I have to complete this circuit, right?
So to complete this circuit, right?
Now the question is, and when I'm completing the circuit at any given instance of time,
at any given instance of time, I should not be at a position where I don't have any petrol
or any fuel left, right?
So I have to figure out that is there any gas station from where I can start and complete
the two that is returned back to the same gas station without losing petrol midway in
between, right?
And at the same time, and at the same time, I have to also figure out that, okay, if, if
## [10:30]
I don't have any gas station, then I should also like, uh, say, okay, and there is
no such gas station.
So I will return minus one.
But if I find a gas station, we will return the index of that, of the gas station number.
Uh, so yeah, that is what the problem says.
So for example, let's say we start at two, right?
Let's say that we take the start as two.
So from two to three, right?
So two to three.
So at two, okay.
So let me make it a bit easier.
So two to three, let's say your tank, how much, how much fuel you have left, right?
In your tank, right?
So when you go to two, right, your tank is filled with two, right?
Because you can fill with two liters of petrol here, right?
## [11:00]
And then from two to three to the distance, right?
The distance between two to three is four.
So you can clearly understand that you have to traverse a distance of four, but you have
two liters of petrol, right?
So you cannot start from position on station two.
So station two is definitely not a candidate or if you start from position two, you cannot
even go to the next station.
Completely forget about completing the two, right?
So let's take a look if we can start from station three, right?
Let's say we make a start as three.
So in this case, in this case, let's say we make it three to four, right?
So we're trying to go from three to four first, right?
At three, our tank will be filled with three, right?
From here.
But then again, the distance between three to four is five.
So again, there is a deficit.
## [11:30]
Like I said, so therefore we understand that if we make the start as, I mean, if we start
from the station three, right?
We won't be able to even make it to the next station, forget about completing the two.
So let's now also forget three.
And let's now take a look whether we can take a, we can start from four.
Also, we missed one.
So also let's take a look at one, right?
So you see at station one, you are left with, or you get only one liter of petrol, but
to traverse to station two, you need three liters of petrol.
So same case.
Also one cannot is not a possibility, right?
So therefore now you, one is not a possibility, two is not a possibility, three is not a possibility.
Now you come back at four, right?
So now at four.
So at four, at four, station four, you have one, you get four liters of petrol, right?
And the distance between four and five is one, right?
## [12:00]
The distance between four and five, four to five is one.
So therefore you can go to five.
And now, so this is, that the start is four.
So you reach at station five now.
And what is, what is the amount that is left in your tank?
That is four minus this distance, right?
That is you have three liters of petrol in this tank, three liters of petrol now.
And you reach station five, you have three liters of petrol left.
Because you had, you got four liters of petrol in station four, then you traverse one kilometer, right?
And so therefore you are left with three more liters of petrol.
And now at station five, you get five more liters of petrol, so you get eight liters of petrol, right?
So now eight liters of petrol you have, and you need to traverse to one, okay?
So you want to traverse to one.
What is the distance?
The distance you require is two, right?
So you can definitely traverse this.
## [12:30]
So now when you reach at one, right?
So eight minus two, eight minus two is six, right?
So you left with six liters of petrol, plus you get one additional petrol from one.
So that is seven.
Now you have seven liters of petrol standing at position one, and you need to go to two.
So what is the distance?
The distance is three.
So therefore you can go, because there's a plus petrol, and you reach the station two, right?
So now at station two, seven minus three, because you traverse three kilometers.
So now you have left with four liters of petrol, and plus you get two liters more because you
are at position two.
So you have now six liters left, right?
So six liters, and to go to the next station that is three, two to three will take four liters
of petrol, right?
Two to three will take four liters of petrol.
So you have six.
So you can easily go to station three, and now you're left with six minus four, six liter
## [13:00]
minus four liter, plus you get three additional liters, right?
So it is five liters of petrol.
So five liters of petrol, you reach station three.
Now you want to go to, now you want to go to station four, which requires five liters of
petrol, right?
Which requires five liters of petrol.
So you can go, because you have five liters of petrol, and therefore you reach station four,
right?
And it is five minus five, zero, plus four, whatever you get.
So now you have four liters of petrol.
But hang on, we have, we started at four, and we have ended up at four.
That means what?
We have successfully completed a tour.
We have successfully completed a circuit.
Like we started all the way from here, and we took a tour, and we reached here, right?
Without running out of fuel.
So therefore I can say that, okay, the starting station is, the starting gas station can be four,
## [13:30]
right?
So let's say we come across a case, right?
We come across a case where, that is, where you don't get any answer, right?
For example, let's consider this case.
Let's say this is two.
There are three stations.
So you can fill two, three, and four, right?
So this is the first station where you can fill two liters of petrol, three liters of petrol,
and four liters of petrol, and so on.
And the cost associated with each of them is three to four, and four to three, okay?
So now to traverse from two to three, right?
You have two liters, but you require three to traverse the next station.
So two is definitely not a possibility.
First station is not a possibility.
Now you're at this three, and to traverse to the next station, you need a petrol of four, but you
## [14:00]
have only three, so this is not a possibility.
Similarly, from here, right?
And you're standing at here.
So you get four liters, and to traverse to the next station, you need three liters of petrol.
So definitely you can go from four to two, and when you reach two, you're left with four
minus three, that is one, plus two, that is three, right?
So then to reach from two to three, that means this to this, right?
This to this, here you have how much?
Here you have three liters of petrol, right?
So to reach here, it will be three minus three, which is zero, plus three, because of this
additional petrol that you're getting here.
So you now have three liters of petrol left.
But hey, from here to here, you require four, but you have left, you only got three,
so you cannot traverse this distance.
## [14:30]
So therefore, even with four as the start, you cannot complete the circuit.
So therefore there is no gas station from where you can start and complete the whole tour,
and as a result, you will return minus one in this case.
So is the question clear?
Is the question clear?
Are there any doubts?
Okay.
Let's take the quick poll, guys.
Okay.
Cool.
So now, talking about the approach.
What approach you would take to solve this problem?
Like, just think of a very simple solution first.
Just try to understand, like, how would you solve this problem if you face this?
Okay.
Hmm.
Hmm.
Hmm.
Hmm.
How would you solve this problem?
Like, what is the first approach that comes to your mind?
Okay.
Okay.
Okay.
Cool.
So now, talking about the approach.
What approach you would take to solve this problem?
Like, just think of a very simple solution first.
Just try to understand, like, how would you solve this problem if you face this?
Hmm.
How would you solve this problem if you face this?
## [15:00]
Hmm.
Hmm.
How would you solve this problem?
Like, what is the first approach that comes to your mind?
Okay.
Okay.
Cool.
So now, talking about the approach.
What approach you would take to solve this problem?
Like, just think of a very simple solution first.
Just try to understand, like, how would you solve this problem if you face this?
Hmm.
Hmm.
How would you solve this problem?
Like, what is the first approach that comes to your mind?
Two-pointer.
Okay.
## [15:30]
Let's talk about a very simple solution.
Let's not just throw names like recursion and all these things.
Let's just try to figure out what would be a very simple solution to solve this problem.
So, the answer to that lies at the very core of what I just did right now.
When I was explaining the problem, right?
What I was doing?
I was starting from every petrol station.
I was starting from every gas station.
And I was trying to complete the whole tour in the process, right?
And if I can't complete the whole tour from that star station, I was returning the
star station.
And if I could find no other star station, right?
I was returning minus one.
So that's what I was doing, right?
I mean, what I did for all of these two examples, what I did was I started from every gas station.
## [16:00]
I took every gas station as my start station.
And then I tried to complete the tour.
If I could, well and good.
I returned the answer.
If I couldn't, then I moved to the next station, right?
So, a very simple approach to this would be for int start station is equals to 0.
Like the 0th index start station is less than n and start station plus plus, right?
Now, if I can complete tour from this start station, right?
Then I return start station, right?
If I cannot, like if I have run through this fall loop and still I don't hit this return line, then I return minus one.
## [16:30]
That means that no other station has been, it can be a potential start station, right?
So, is this thing clear?
Now, what would be this can complete tour?
This will also be a very simple function, like a boolean function, can complete tour.
But I will have my array or the cost array and like, there are basically two arrays, right?
One is the cost array and one is the, like the distance array basically or whatever cost array.
So, one is the distance array or the cost array, whatever you wish to determine.
And other one is like the capacity or like how many liters of petrol you can fill, right?
## [17:00]
So, I don't know how they have given it.
Gas, yeah.
So, that they call it a gas array.
So, this denotes the distance, the cost denotes the distance.
And this denotes the number of the amount of petrol that you can fill at a particular station, right?
So, what I will do is, it's very simple.
So, I would just, and also I will need the start station, right?
Start station.
So, I will just traverse to the start from the start station itself.
Int i equals to start station, right?
I, okay.
So, I have to traverse it n times, right?
That's very important.
So, what I will do is, I have to traverse it n times.
## [17:30]
Because I have to complete the whole tour.
And to complete the whole tour, I need to traverse it n times, right?
So, n is the length of the cost array, right?
So, what I will do is, I will try to go to the next station.
So, okay.
So, I will also have a variable int fuel left is equals to initially 0.
So, fuel left plus equals to gas of start station.
Here is my start station.
Plus i mod n.
Why mod n?
Because, let's say, I am at this station, right?
So, when I am at this station, so, 4 plus 0 will be equals to 4.
Then, 4 plus 1, that will be equals to 5, right?
But, sorry.
## [18:00]
Let me take this example.
For example, I have this index, right?
So, the start station, let's say is, sorry.
Let's take this as the start station, right?
So, let's say, what is the index of this?
0, 1, 2, 3, 4, right?
And then, again, I start from 0, right?
So, when I am at station 3, so, 3 plus 0 mod 3 will be equals to 3.
That means this station.
Then, I go to the next station.
So, 3 plus 1 mod 3 will be equals to, sorry, not mod 3, mod 5, because 5 is the total length
of the station, right?
So, mod 5 will be 4 mod 5, that is 4, right?
That means I land up at this index.
Then, when I go to the next station, that is 3 plus 2 mod 5, which is equal to 5, right?
So, that should land me at station 0.
So, I am doing a modulus operation, so I can reset the counter, right?
Because you have to understand this.
Since this is a circular tool, right?
And when we start at this particular, right?
We start at this particular position, right?
So, this is a circular tool, right?
So, this is a circular tool, right?
It is a circular tool, right?
So, this is a circular tool, right?
So, this is a circular tool, right?
This is a circular tool, right?
## [18:30]
So, this is a circular tool, right?
So, this is a circular tool, right?
So, this is a circular tool, right?
So, this is a circular tool, right?
So, when I go to the next station, that is 3 plus 2 mod 5, which is equal to 5, right?
So, that should land me at station 0.
So, I am doing a modulus operation, so I can reset the counter, right?
Because you have to understand this.
Since this is a circular tool, right?
And when we start at this particular station, right?
So, after we are done with the last station, then we again go back to this first station, right?
So, therefore, this modulus operation will help us in rotating, right?
So, that is why we are doing this mod operation.
So, then when you do 3 plus…
This is a very basic simple mod operation, right?
So, 3 plus 3 will be equals to 1.
## [19:00]
So, we land up at this station, right?
And then, 3 plus 4 mod 5 is equal to 2.
So, we land at this station.
This station.
And then, finally, we do…
Let me see anything.
So, 3, right?
Yeah.
And then, 3 plus 5 mod 5 will be equals to 3, where we exactly started from, right?
So, we know that, okay, now this is where we can end this and now we have found a station.
So, that is why we are basically doing this mod operation, right?
Okay.
Cool.
So, now what we are doing is, we are checking t, okay, at this current station.
So, this is my current station.
## [19:30]
That is, start station plus i mod n, right?
And this is my current station.
And this is the fuel that I have got, right?
So, now what is the fuel that I need to traverse to the next station, okay?
So, if fuel left is greater than equals to the cost.
The cost that is associated to go to the next station.
That is, start station plus i plus 1.
Because next station, right?
I am trying to find out the cost involved to go to the next general plus 1.
This would be i only.
Because the cost of i gives you the cost to traverse from i to i plus 1, okay?
So, understand this.
## [20:00]
Cost of i denotes distance between i and i plus 1 station.
Okay?
So, this will, I will ensure that, okay, I have fuel left to travel over there.
So, if I have fuel left to travel over there, right?
If I don't have fuel left, so if I don't have fuel left, then I will simply return k, return false.
Yeah, I know why I cannot travel because I have lost fuel on my path.
So, therefore, this last station is definitely not valid, right?
But if that is not the case, what I will do is, I will traverse to that station.
But before that, I will also negate the cost that is required to traverse to the next station.
## [20:30]
So that when I reach here to the next station, I know exactly that how many, how much of the amount of fuel that have left with me, right?
So, this, this entire thing has a time complexity of O of n, right?
Because you are traversing the entire array once.
And we are calling this function inside this fall loop, which is itself O of n, right?
So, the time complexity comes out to be O of n into n, which is O of n square, right?
Is this approach clear?
This is the very basic approach.
Is this approach clear?
Mod basically resets your counter array.
## [21:00]
Okay, I see a bit of less responses.
We didn't do any mod 10 part, right?
We did a mod dot n.
Where do you see the mod 10 part?
Okay, first of all, it's not mod, Ritik.
It's mod.
That is this operator.
So, this is the very basics of math.
So, what mod does is, let's say, you have this array, right?
You have this array like this.
These are the indices, right?
So, let's say, okay, let me draw it.
Let's say this is an indices of an array.
Okay?
## [21:30]
So, you have an array of five elements.
Okay?
So, now, what I am trying to say is, let's say you are standing at three, right?
And you want to go two places, two places to the right, and this array is a circular array.
Okay?
So, now, let's say you want to go two places.
So, three plus two is five.
Okay?
So, ideally, when you go two places, this place, and then it's a circular array, so it will
come to this place, right?
But, if you just do a three plus two equals to five, you would run into an array index
of bounds exception.
What you are trying to say is, when I do three plus two, I should come back to zero.
So, that's where your mod operator helps.
If you do a three plus two mod five, it will reset your counter to zero.
So, if you then do a three plus two, three plus three mod five, it will reset your counter
to one.
So, basically, if you are here, and you want to come three places to the right, so that
## [22:00]
is four, since the circular array is zero and one, right?
So, that's where you want to end up, right?
So, that's where your mod basically helps, because mod keeps your value between, so if you
are modding a with n, right?
So, the formula says that it will always keep your value between zero to a minus one.
That's exactly what we want.
Otherwise, we would run out, run into an exception, array index out of bounds exception.
Okay.
Second for loop is basically what we are doing is, we are first checking, hey, we are starting
what is the amount of fuel left, which is initially zero, right?
## [22:30]
Then we recharge at this current gas station, right?
Then we check, okay, with the amount of fuel that we have after refueling at this current
gas station, is it feasible for me to go to the next gas station?
If it is not, if the fuel left is less than the cost that I need to go to the next station,
or the distance to the next station, then I return false.
That means this star station is not a potential solution.
If that's not the case, that means that I can go to the next station.
So, therefore, what I do is, I subtract the cost required, because now I will be traveling
to the next station, so I have to subtract that cost from my fuel left, right?
So, that's what I'm doing.
So, I'm adding the current station's fuel capacity, then I'm checking if I can go to
the next station.
And if I can go to the next station, then I'm just subtracting the cost that is incurred,
## [23:00]
that will be incurred to the next station, right?
So, this is what it does.
It's very simple.
Is it clear, guys?
Any doubts?
Okay.
So, what is the time complexity?
This is like a very simple solution that you can come up with.
The time complexity, as I mentioned, is O of N squared.
So, what is the time complexity?
This is like a very simple solution that I can come up with.
The time complexity, as I mentioned, is O of N squared.
So, what is the time complexity?
This is like a very simple solution that you can come up with.
The time complexity, as I mentioned, is O of N squared.
So, what is the time complexity?
## [23:30]
So, what is the time complexity?
This is like a very simple solution that you can come up with.
So, the time complexity, as I mentioned, is O of N squared, right?
Now, full formula clearly, okay?
So, this part you mean?
This part is, I mean, I didn't get you.
Like, don't you get my handwriting or?
This is like star station plus I mod N and this is like star station plus I mod N.
Like, it's the same, right?
Okay.
So, it is start station plus I mod N.
## [24:00]
This is also going to be the same start station plus I mod N and this is also going to be start station plus I mod N.
Okay.
Is it clear now?
Okay.
Yeah.
Screen is visible, right?
What do you mean by screen is not visible?
Screen is visible.
Screen is visible now, guys.
Please confirm.
Yeah.
Okay.
So, okay.
## [24:30]
So, this is an O in square solution.
Now, obviously, you know that if this wasn't such, if this could have been solved by this basic approach, root for software approach, then we wouldn't have been solving this question in the first place and the companies won't be asking this problem also.
So, we need to improve it, we need to improve the solution and currently, we are not taking any extra space.
So, it's a constant space complexity and it is an O in square solution, but we ideally want to do it in O of N time.
That's where you want to get at, right?
So, what we want is, to get to an O in solution, what we want is that what we are doing is we are taking every station as the star station, right?
## [25:00]
And then we are checking from that station, can we complete the entire tour, right?
And if it doesn't work out, then we again start, we pick our next station as a star station and we try to again complete the tour, right?
And that is what we are doing right now.
So, if we want to bring this down to O of N, we just cannot pick a star station and do that complete circuit every time, right?
We have to somehow, we have to do something, right?
Or we have to optimize the solution in such a way that even if you pick a new star station, we ensure that we don't complete the entire circuit.
And somehow, we learn from the previous stations, somehow, like we, like basically, let's say for this case, right?
So, for this case, when we reach 4, right?
## [25:30]
When we reach 4, this station, we have already checked that for 1, 2, and 3, they don't work out.
That's fine, we have checked that 1, 2, and 3, this station doesn't work out.
But at the same time, can we remember some of the learnings that we had at stations 1, 2, and 3, so that when we come at station 4, I again don't, I don't need to traverse this entire circuit again, and I can just traverse 4, 2, 5, 5, 2, 1, and I will be done.
Doing that, what I would ensure is that I was only traversing this entire array only once, so that will give me a open solution.
So, that's the hint, basically, right?
So, what I'm trying to say is, instead of picking a star station and then trying to complete the entire circuit, what we would try to do is, we would try to pick the first station, or we would try to start from the first station, right?
## [26:00]
We will make that as a first station, and if that doesn't work out, what we will do is, we would definitely scrap it off and we will make the next station and start, but we would, like, remember some of the learnings that we had from the previous stations, right?
So, in a way, which would help us to understand that, hey, okay, I mean, if I start from the next station, I don't need to complete the entire circuit.
I can just traverse to the end station, like this station, and I can understand it, okay, can I, with this station, the current station be a possible solution or not, right?
Not really memorization, but, yeah, I mean, I don't know, like, people call it a queue problem.
## [26:30]
Maybe it's a kind of queue only, yeah, the code is a queue, though we don't require the queue data structure, but yeah, at the core, it's like a queue concept only.
But yeah, you get my point, right?
I mean, how do we do that, right?
So, let's jump to the algorithm, because it's not a very straightforward solution, okay?
So, the algorithm is going to blow your mind, right?
It's a very nice algorithm.
So, let me, give me one moment to draw things up.
Once again, so things are more clearer.
So, what is that, what is the problem?
What is the problem?
So, one, now we have two, then we have three, then we have four, and then we have five, okay?
## [27:00]
Let me use a different colour, two, three, four, three, sorry, five, one, two, okay?
These are the pauses.
Okay.
So, what we'll do is, we'll have two variables, okay?
We'll have two variables to solve this problem, right?
So, these two variables would be surplus, which would initially be zero, and a deficit, which
## [27:30]
will also be initially equal to zero, right?
And we will start always from the first station, and we'll make this as a star station.
So, right now, our star station is equal to zero, because we are saying we are starting
from the very first station itself, right?
And these are the two variables, which would determine whether we should change our star
station or not.
And we'll see how this thing works, right?
So, now, we are at station one, right?
I mean, station zero.
Let me also mark the station indices with a different colour.
Let me mark it as a blue or yellow.
## [28:00]
So, this is zero, this is one, this is two, this is three, this is four.
Make sense?
Okay.
So, now, what are we going to see is, okay, we're starting from position zero.
That is, this is the star station, right?
So, now, we see that when we are at the station, right, my fuel left is one, because I refill
with one.
But, but the problem is that if I need to go to two, if I need to go to two, I need a fuel
of three.
I need three letters, but I have only one letter.
So, therefore, one thing is for sure, one thing is for sure, that I cannot make my star
## [28:30]
station as zero, which we also already previously saw.
So, one thing which we will definitely do is, we will increase our star station index by one,
which is now currently pointing to this as the star station, right?
But, but, having said that, we will also do something extra.
So, now, since there is a deficit, since there is a deficit, what is the deficit?
Like, we had a fuel of one, and we wanted to traverse three, the distance of three, right?
So, what is the deficit?
The deficit is three minus one, that is two, right?
So, we will update our deficit to two, and we will reset our surplus to zero.
## [29:00]
Why we are, anyway, it was zero as well previously, but still we are like, basically, we are resetting
our surplus to zero, because we are, we are, we have updated our star station.
So, therefore, since we have updated, we have updated our star station, right?
So, therefore, we are resetting our surplus to zero.
Make sense?
Okay.
Now, now, when we are at position, when we are at station, in, at index one, right?
So, surplus is zero plus two, equals to two, right?
But, to traverse from two to three, but to traverse from two to three, right?
## [29:30]
I need four.
So, again, there is a deficit.
So, first things first, I will, I know that I cannot, I cannot travel from here, I cannot
travel from here.
So, I will update my start index to two.
That means this will now be my new start index.
But, at the same time, when I reach here, I have to also update my deficit.
So, now, my deficit will be how much?
My deficit will be two plus, what was the deficit here?
I had a surplus of two, and to traverse from two to three, I required four.
So, it is two minus four.
That is two minus, I mean, four minus two, basically.
What is the deficit?
The deficit amount is two, right?
So, I had a deficit of two, plus I had a deficit of two here as well, right?
So, this was a deficit I already had, and I am adding two more deficit.
## [30:00]
So, my deficit will become four here, and my sum will be, again, reset to zero, since
I changed my star station.
Every time I change my star station, my sum will be reset to zero, but I will always keep
on remembering my deficit.
We will see how this deficit will come into picture, but always remember, my deficit is
something that will keep on calculating, will keep on accumulating.
Like, what is the deficit?
Deficit as in, like, okay, if you cannot travel from this station to the next station,
what is the deficit that you are getting?
And you just add it up.
So, in this case, the deficit was two, right?
Because we needed, we had two liters of fuel, but we needed to traverse four.
So, the deficit was two, and we have two more deficit here, right?
So, two plus two makes it four, right?
So, now, we are at station three, okay?
## [30:30]
Now, we are at station three.
So, now let us also, like, add, so zero is a surplus, so zero plus three is equals to
three, right?
But, to traverse from three to four, that is the next station, we need five.
So, therefore, one, first things first, let us update this star station to the third index,
that is this index, right?
And we, then we know that, okay, this second station is also not a possible candidate.
But having said that, what we also have to do is, we had a surplus of three, and we need
a distance, and we need to meet a petrol of five, so the deficit is two.
So, the new deficit is two, and we need to add this two to this deficit.
So, here, when we arrive at the station three, my deficit is updated to six, and my surplus
is still, again, reset to zero, because I am starting from a new station, right?
## [31:00]
Now, at four, at four, what is my surplus?
My surplus is zero plus four, that is four, right?
Okay?
Now, I have a, so here, my surplus is four, and in order to traverse to the next station,
in order to traverse to the next station, what is the cost incurred?
The cost incurred is one.
So, therefore, I can traverse to the next station, okay?
So, in this case, there is no deficit.
So, when I reach five, there is no deficit, and my deficit will remain as six.
Again, I am not resetting my deficit, my deficit will remain as six.
But, but, my surplus, what will be my surplus?
My surplus was zero plus four, four, because I took four liters of petrol here,
but now I have to also remove this minus one, I need to subtract this minus one,
## [31:30]
because I have already used up this fuel to reach station five.
So, therefore, it will be zero plus four minus one, that is three.
So, my surplus would be three.
Make sense?
Okay.
So, when I reach five, when I, sorry, when I reach this index, when I, by the way,
my starting index, our starting station is still three, that is still this station,
but now I have reached this station, right?
This is the four station, that is this station.
Now, when I reach here, I have a surplus of three.
That means currently, I have a fuel capacity of three, okay?
So, now to traverse from this station to this station, right?
Okay.
No, before that, before that, I need to add five, because this is what I get at this station.
So, my now, my current new surplus is eight, right?
And now, to traverse to the next station, what is the distance that I, what is, what is the fuel that I need?
## [32:00]
I need a fuel of two.
So, therefore, I can definitely traverse the next station, right?
So, when I reach here, so when I reach here, my deficit will keep as it is, it will be six, right?
But, but, my surplus would be how much?
My surplus would be eight, because I added five letters here.
I already had three, I added five, three plus five is eight, and then also have to subtract this distance.
So, therefore, three plus five, eight minus two, that is six.
No, sorry.
I had surplus of three, I added five, right?
So, three plus five is eight.
## [32:30]
And I want to decrease it by, how much?
What is the distance?
Two, right?
Yeah.
So, five minus two.
So, three plus three is six, right?
So, my surplus is six, right?
Okay.
So, now, I reach to the first station again.
Now, if we were solving the previous problem, like, sorry, if we were solving the problem,
in a brute force approach, we would have continued all the way from here, from two, till we reach
the start station again, that is four, right?
But, we are not going to do that, and we are going to stop right here, because remember,
I told you that we are going to traverse this array only once, and now, we have reached
the first position where we initially started, right?
So, now, with these two information, how can I figure out that, hey, I have got my answer.
## [33:00]
The answer is very simple.
The answer is that, the answer is that, see, when you started from this station, when you
started from one, so, let me, again, remove all of this stuff, so that it is better for
you to understand, okay?
So, let me remove all of these things.
Okay, and, start station was three, last updated value, right?
Okay.
When I started from one, two, all the way, I was, like, circling, circling, right?
And, I reached here, right?
What does this deficit value say?
## [33:30]
My deficit value says that, to complete this circuit, starting from the very first index,
right?
I have a, I encountered a deficit of six, right?
So, now, in order to make up for this deficit, and this deficit was primarily centered around
these indexes, right?
Right?
From one, two, three.
I mean, from one, two, three, I had a deficit of six.
That's what this deficit value says.
So, now, from this to this, add a surplus of six.
So, now, can I say, or can I look at this in this way, that this surplus will make up
for this deficit when I traverse from here to here, right?
So, let me, let me break it down for you.
Let me make it more easier for you.
## [34:00]
Let me break it down for you, okay?
So, let me take a red and a green, right?
So, let me mark the red as a deficit.
So, from one, so from here, right?
Sorry, here.
So, from here to here, I had a deficit of six, okay?
I had a deficit of six, okay?
Now, from here, okay, let me remove this.
Now, from here to here, I had a surplus of six, and here I have a deficit of six.
So, from this as a starting position to this, I have a surplus of six.
## [34:30]
And I previously stored the information that, hey, from to traverse from one to this index,
I have a deficit of six, right?
So, now, can I say that, okay, since I've already remembered that in this variable,
that what is my deficit liters of petrol, if I traverse from this first index to this index,
to this current start index, right?
And also, I have noted down the surplus amount that is left to that when I start from this
start index to this start index, that means now I can understand it, okay.
So, when I reach here, when I reach here, what does this mean?
This means that to traverse from here to here, that means to traverse this red line,
## [35:00]
I need six extra liters of petrol, or six surplus liters of petrol, because there's a deficit of six,
so I need to compensate for that.
So, now, to compensate for that, I need a surplus which is greater than equals to six.
In other words, I need a surplus which is greater than equals to deficit, right?
So, if I get a surplus, so once I reach this start with this first position, right?
If I have a surplus which is greater than equals to the deficit amount, then I can say the current start index,
the current start index, which is pointing to this at this case, will be my answer.
But in a case where the surplus is still less than deficit, what does that denote?
Let's say the surplus would have been four, right?
Then it denotes that whatever the start position was, right?
## [35:30]
And from there to reach the first position, right?
That was not enough to compensate the deficit that was there throughout the whole journey.
Not the whole journey, but from here to here to the start position, like basically this red line.
So, just think like this, there is a red line and there is this blue line.
This blue line denotes the surplus and this red line denotes the deficit, right?
So, we have to ensure that this blue line should compensate for the red line.
Or in other words, the surplus should compensate for the deficit that we see encountered throughout this journey.
And in this way, we are saving that extra cost of doing the circuit again and again.
We will only visit one node of the array.
We will only visit each gas station only once.
## [36:00]
But just keeping our deficit counter and a surplus counter, right?
We are able to understand that, okay, with these two variables, like the surplus and deficit,
if I find the surplus makes up for my deficit, makes up compensate for my deficit,
then the current start index is going to be my start station.
Otherwise, there is no answer, right?
So, is this thing clear?
Any doubts?
It's a very nice solution and an elegant solution.
## [36:30]
Yeah, cool.
So, we will quote this out.
I can see that most of you have understood the solution.
So, here's the problem.
Gas station is a very famous problem.
Don't forget to practice this.
So, okay, now what I will do is I will share the screen.
Cool.
So, I hope you are able to see the screen.
So, int n is equals to gas.length.
And I will have the code.
It's very simple.
There's nothing to the code.
So, now I need the surplus variable that is 0 and the deficit variable which is 0.
And what else?
And I need the start station, right?
So, that is the start station, right?
So, that is also 0.
I will start from there.
So, now I will just traverse to this loop.
That is i equals to 0, i less than n, and i plus plus.
Okay.
So, now I will just traverse to this loop.
That is i equals to 0, i less than n, and i plus plus.
Okay.
So, now I will just traverse to this loop.
## [37:00]
That is i equals to 0, i less than n, and i plus plus.
Yeah.
So, now I will just traverse to this loop.
That is i equals to 0, i less than n, and i plus plus.
Okay.
So, now I will just traverse to this loop.
So, now I will just traverse to this loop.
That is i equals to 0, i less than n, and i plus plus.
So, now first I will add to my surplus, right?
So, my surplus would be what?
My surplus would be the gas available at that particular station, right?
## [37:30]
Now, I will check that if my surplus, right?
That is greater than equals to the cost associated to go to the next station, right?
So, if that is the case, then I will subtract mine.
I will just do like the cost incurred to go to the next station, right?
S minus equals to cost, right?
Right?
That's it.
If that's not the case, if that's not the case, yeah.
So, if that's not the case, what I will do is, I know then there is a deficit.
So, if there is a deficit, what I will do is, deficit plus equals to cost i, right?
Minus the surplus, right?
## [38:00]
Cost i minus surplus.
That is the deficit.
Like, I need to figure out first what is the deficit, right?
So, that deficit is figured out by doing cost i minus s and I am adding it to my deficit, right?
And also, I will reset my surplus to 0 because now I am starting from a new station and also,
I will update my start station to start station plus 1 or i plus 1 basically, whatever you want to term it, right?
You will make it i plus 1, right?
Because this is the current station, I want to move this to the next station, okay?
Cool?
Okay.
Now, once we are done with this, we will just check e, if the surplus is greater than equal
to deficit, we will return the start station.
## [38:30]
Else, we will return minus 1.
Very simple code, nothing much to it.
It is just the understanding of the problem.
Okay.
Yeah.
Yeah.
So, there is a code.
I don't think there should be any doubt in the code.
So, just paste the code quickly in the chats.
Any doubts, guys?
It will come with time.
I mean, it is not that easy, right?
## [39:00]
So, some questions is fine if you cannot think of the approach.
Like, these are new patterns of problems, right?
So, what I generally do in the class, I try to solve new patterns of problems, which is a little bit hard to think.
What you have to do is practice these problems, and then if you face relevant problems, then you should be able to solve it.
Right?
So, always think in a way.
There are some problems.
It's fine.
You cannot, like, think of every problem on your own.
There are also some problems which even I couldn't solve myself, right?
I also have to learn.
But now, when you know this approach, right?
So, now, your brain opens up to new possibilities.
So, when you come across a similar type of problems or a problem where it is not exactly similar, but you can use this approach, right?
You can leverage this approach or the idea that you learned from here, right?
So, then you can apply it over there, right?
## [39:30]
So, the more number of problems you solve, it increases your problem solving skills, right?
So, that's the basic idea.
It's not expected that you would, like, be able to, you will be, given any problem, you would be able to come up with an approach on your own, right?
No one is able to do that, trust me.
He can.
So, that is what, that is what these classes are about, these practice sessions are all about, where I would come up with new problems, various varieties of problems.
And then, you would learn from that, and you would try to solve some relevant problems on that one, right?
So, that's why you will see, always, in my practice sessions, my problems are very different from each other.
So, the next problem that you're going to solve is very different from this current problem that we solve, right?
So, I don't always, like, make you solve same type of problems, like very repetitive problems, right?
Because that you can always go and practice yourself.
So, and I always try to pick up, like, problems which, which won't easily come to a head.
## [40:00]
For example, if you are attending the quicksorting class, right?
You know quicksort.
But how do you apply it to a real-world problem, right?
Or how do you apply a merging algorithm or the merge-sort algorithm to a real-world problem?
So, these are the things.
This, I agree with you, Manganpreet, that this really doesn't, this actually falls into the category of queues.
It is stacked with queues.
But you really don't require a queue data structure to solve this problem, per se.
But ha, like, there is a queue-like approach.
## [40:30]
So, you take the essence of queue and try to solve it, right?
But it's not, like, there's not a quintessential queue problem or a queue data structure problem.
But you need the essence of it.
Anyway, this falls under queues.
So, and it's a very famous problem.
So, that's why I wanted to cover it.
Anyway, you will be using a lot of queues.
And you will be using graphs.
And you will be solving graph problems, BFS.
BFS is all about queues, right?
And you will be doing BFS half of the time.
So, queues, as a data structure, there are not much problems.
There is one very famous problem.
That's a deep core hard problem, which is a very, very important problem.
We're going to solve that.
So, that's the next problem.
So, if things are good, we can start.
I think we can start, right?
We can start with the next problem.
## [41:00]
Just give me one minute.
I'll take a quick break.
One minute.
And we'll start the next one.
Cool.
## [41:30]
Cool.
Cool.
## [42:00]
Okay, guys.
I'm back.
So, let me switch back to my iPad.
This problem is done.
So, yeah.
But anyway, practice this problem.
This is a very important problem.
And if you forget this approach, it would be hard to come up.
And then you do so.
Okay.
So, the next problem.
Moving on.
Yeah, it's not really hard, but with practice you would get it, right?
## [42:30]
So, yeah.
Okay.
So, the next problem looks fairly simple.
But the optimized approach is not really something that you can't think of that easily.
Okay.
So, this problem is...
Let me switch back to white.
We were given an array.
Okay.
And this array looks something like this.
1, 3, minus 1, minus 3, 5, 3, 6, 7.
1, 3, minus 1, minus 3, 5, 3, 6, 7.
## [43:00]
Okay.
So, you're given an array of integer nums, right?
And there is a sliding window of size k.
In this case, that k is equal to 3.
Okay.
So, that means this is the window.
This is the first window.
Right?
So, now, you have to say, okay, within this window, what is the maximum value?
And clearly, you can see that the maximum value is 3.
So, you output 3.
Okay.
Now, you shift this window because it's a sliding window.
Sliding window means you shift the window.
Slide the window one position to the left.
So, therefore, now, the window becomes this.
Right?
What is the maximum value here?
The maximum value is 3 again.
Right?
## [43:30]
So, now, you shift the window again.
Right?
And now, your sliding window is this.
Because your size is 3.
Right?
The window size is 3.
So, here, your output becomes 5.
Right?
Here, your output becomes 5.
Okay.
Now, you shift the window.
And you make this to this.
Your maximum value is still 5.
You remove this.
Then, your window becomes what?
1, 2, 1, 2, 3, 4.
We dot stuff for this.
Okay.
1, 2, 3, 4.
Now, this will be the start.
Right?
So, this will become 6.
Right?
And then, you shift the window again.
Within this window, your maximum value is 7.
So, you return this as your answer.
You return this answer array as your output.
## [44:00]
Right?
And your length of this answer array will be ar dot length.
Ar dot length minus k plus 1.
This is a very simple formula.
Right?
Because if you have an array of size ar dot length.
Right?
And you are basically having a window size of 3.
So, just removing that window size and adding 1.
That will be the length of your answer.
Right?
This is a self-explanatory.
Nothing to explain.
Is the question clear?
Is the question clear?
Please try to answer the poll guys.
Okay.
Looks like the question is clear.
So, now, how will you solve this problem?
Basic approach first.
## [44:30]
The brute force approach first.
The brute force approach is fairly simple.
Right?
There is nothing much to it.
So, what we will do is.
We will run a loop.
Right?
From 0 to, you know, this answer dot length.
Right?
Because we will try to fill this answer.
Right?
And what we will do is.
So, we will get answer of i equals to max window.
Right?
Where we will try to fill this answer.
Right?
And what we will do is.
So, we will get answer of i equals to max window.
Right?
Where we will try to fill this answer.
Right?
And what we will do is.
So, we will get answer of i equals to max window.
## [45:00]
Right?
Where we will pass.
The.
Current index.
The value of k.
That's it.
Okay?
We will pass the current index and the value of k.
And that should give us the answer.
Right?
Okay.
Yeah.
Cool.
And.
Yeah.
And then we will return the answer.
Okay?
And let us write this function max window.
So, it will return as the maximum value.
The maximum value in the window.
Let me name this function like this.
Maximum value in the window.
Where we have this array being passed.
The current index.
The starting index.
And k.
So, what we will do is.
## [45:30]
We will have a max variable.
Okay?
Is equals to zero.
For int i equals to.
Sorry.
For int j equals to i.
Right?
And j.
Okay.
j is less.
Let's say j is zero.
j less than k and j plus plus.
Max c is equals to.
Math dot max.
Max c and comma.
minus.
Arr of j plus i.
Right?
And in the end.
We return.
This max variable.
So, what I am trying to do is.
I am to traverse.
Every window.
I am trying to traverse.
Every window.
I am trying to cover.
The final maximum value.
## [46:00]
Maximum value of the value.
Right?
So, the time complexity.
What for that would be.
To traverse each window.
To traverse each window.
And how many windows are there.
It will be.
N minus k plus one windows.
So, because.
Basically the length of the size.
N minus k plus one.
Is roughly equal to n.
So, this will come out.
As a.
O of k.
N complexity.
O of k.
N.
And worst case.
You can consider this.
As an.
On square sort of an approach.
Right?
So, yes.
So, this is a basic.
This is a basic solution.
That you can come up with.
Where you would basically.
Traverse.
## [46:30]
Every window.
And try to find out.
The maximum.
Of that window.
And then report it to the answer.
Okay?
In order to come up with.
The brute force solution.
And making.
Ensure that it works.
Because.
Unless and until you understand.
The question correctly.
Or you don't come up with.
The brute force approach.
It will be very hard to optimize it.
Because you optimize on the basis.
Of the brute force approach.
Right?
Because.
After you're done with.
The brute force approach.
Then you start.
Figuring out the parts.
And the problem.
Where you can optimize things.
Right?
So, yeah.
What are any doubts guys?
I mean.
## [47:00]
Can write it down.
Okay.
So, this is the problem name.
Sliding window maximum.
It's a very famous problem.
A lot of companies.
So, yeah.
Okay.
Huh.
So, now.
We are at.
Which.
Like.
You want to understand the problem.
Or you want to understand.
Want me to explain the solution.
That we just did.
I'm doing nothing.
I'm just traversing every window.
Right?
I'm trying to traverse every window.
And I'm trying to find out the maximum.
In every window.
That's what I'm doing.
Right?
And the problem says.
That hey.
You're given an array.
And you're given a window size of length.
K.
## [47:30]
That is 3 in this case.
So, now what we do is.
We have this window.
And the maximum is 3.
Then we shift one position to the right.
And then we have this window.
Right?
And the maximum is 3.
That is this window.
Then we have this window.
And the maximum is 5.
Then we have this window.
That's what sliding window does.
So, here also.
Your answer is 5.
Now we again shift one window.
And now within this window.
5, 3, 6.
6 is the maximum.
So, we output 6.
And then again within this window.
3, 6, 7.
We output 7.
Because 7 is the maximum value.
So, what it is saying is.
For every window of size k.
Right?
Within the array.
Find me the maximum.
Find me each maximum of that window.
## [48:00]
And that's what we are outputting in this array.
Right?
Is this thing clear?
And what to solve this.
The bootforce approach that we are taking is.
We are trying to traverse every window.
And we are trying to find out the maximum for every window.
That's what we are doing.
So, now we will move on.
So, basically.
Let me again write the.
Write down the.
Input.
And you can also go to the problem description.
In case I have understood the problem here.
So, that will give you a clear idea.
1, 3, minus 1, minus 5, minus 5, minus 6, 7.
Right?
And k is 3.
Okay?
So, now.
Time for some observations.
And you can see that how we can improve the algorithm.
Right?
How can we improve this particular algorithm.
Because we need an on algorithm.
## [48:30]
And not an on square algorithm.
Right?
So, now.
When we are traversing the first window.
That is 1, 3, and minus 1.
Right?
So, now.
When we are traversing the first window.
That is 1, 3, and minus 1.
Right?
In the brute force approach.
We are traversing every window.
Again and again.
Right?
Here.
What we are doing is.
When we are traversing this window.
That is 1, 3, and minus 1.
Okay?
That is this particular window.
Okay?
We know that.
So, let's say this is the window position.
And this is the rest of the array.
Okay?
So, now.
Within this.
I know.
## [49:00]
My output max value is 3.
Right?
Now, I shift one position to my right.
So, now my array.
Which looks like this.
1, minus 3, minus 5, 3, 6, 7.
Now, this is my window position.
Right?
This is my window position.
And again I am traversing this part.
Which gives me a max value of 3.
Right?
Okay?
Now.
Again.
In the next iteration.
1, 3, minus 1, minus 3, 5, 3, 6, 7.
My array value is now shifted by one position.
My sliding window shifts by one position.
And then I again traverse this entire window.
To find out that my maximum value is 5.
Okay?
## [49:30]
Now, try to understand this.
Do we need to again and again traverse this array?
Or this window again and again?
Because when this was the window.
Right?
And then the window got shifted by one more extra place.
Right?
So, when I was at this window.
This 3 went out.
This 3 went out.
And this 5 came in.
But these 2 elements are the same.
Right?
And we have already seen what are the maximum of these 2 elements.
Right?
When we are trying to find the maximum of this window.
So, can we figure out one approach?
Can we come up with an approach where I don't need to traverse this again and again.
And instead leverage the output that I had.
Or maybe leverage the learnings that I had from my last window.
So that when I traverse the next window.
## [50:00]
Which is simply removing one element.
And adding one element.
That's what the window is doing.
Right?
So, the window is removing this element.
And it is adding this element.
That's what it is doing at its core.
Right?
So, there is one addition.
One removal.
So, based on my previous learning.
Can I come up with an approach.
Where I don't really need to process this window again and again.
Take some learning from my previous window.
And try to figure out the maximum.
Right?
So, in other words.
What we can say is.
For example.
Let me give an example.
To make things more clear to you.
So, let me find an example.
So, let's say.
That you have.
9.
Okay.
I have to think on example.
## [50:30]
Let's say 9.
Um.
8.
Okay.
Let me think of an example.
So, first example is 9.
Right?
And then.
It's 8.
Okay.
And then.
8.
Okay.
And then.
10.
And then.
1.
And let's say case value is 2.
Okay.
Now.
Let's say this is the first window.
Right?
This is the first window.
And.
Okay.
Let's make case value as 3.
So, let's say this is the first window.
Right?
This is the first window.
And.
## [51:00]
Okay.
Let's make case value as 3.
So, let's say this is the first window.
Right?
So, for 9.
10.
And 11.
Right?
I already know.
That my 11 is the answer for this.
Right?
11 is the answer for this.
So, now.
When I shift the window.
From 9 to 11.
To.
10.
11.
1.
Right?
So, now what happens?
9 goes out.
1 comes in.
Right?
My answer is going to be 11 again.
That's different.
But what I'm trying to figure out is.
Do we again need to check for 10.
11.
1.
## [51:30]
We don't need to do that.
Right?
Because this 10 is irrelevant here.
This 10 is very irrelevant here.
Because we already have an 11.
We already have an 11.
And we know.
That 10 cannot be the maximum.
10 cannot be the maximum.
Because there is an 11.
Which is coming later than 10.
That is going to stay the maximum.
Till this 11 goes out of the window.
Or else we find a value.
An incoming value.
In the next windows.
Which is greater than 11.
So, for example.
If 13 would have come in here.
Then this would have become 13.
The maximum value would have been 13.
And then this 11 would have been irrelevant.
So, what I'm trying to say is.
Let's say there is some value here.
Okay?
There is some value.
And there is a bigger value.
That is coming.
Into the picture.
After this.
## [52:00]
This value.
Right?
So, what I can say is.
When there is a.
And let's say there is a sliding window.
That is like this.
So, let's say there is a bigger value.
And there is some.
Even bigger value.
Something like this.
Even bigger value.
Like this is the biggest value so far.
So, let's say when I am this value.
And the bigger value window.
Right?
I can.
And there is some value.
Here.
Right?
So, what I am saying is.
When I move from.
This window.
To this window.
Where I have this value.
Where this.
Some value goes out of the picture.
Right?
There is some value goes out of the picture.
I have this value.
And the bigger value.
## [52:30]
And even bigger value.
Right?
So, now.
Can I say.
That I don't need to traverse this again.
Because.
Because when I traverse this.
When I traverse this.
Right?
I have this.
Add this value.
And add this bigger value.
So, I can simply say.
I don't need this value.
Because I already have a bigger value.
Which comes after my value.
So, therefore.
When the window shifts.
Because it comes after this value.
This bigger value comes after this value.
So, I know.
For a matter of fact.
That this value.
Can be discarded.
I can completely forget about it.
Because it is never going to contribute.
To my answer.
Right?
Understand this very carefully.
We have this window.
## [53:00]
Where this is the bigger.
This contributes to my answer.
Then my window shifts.
And when my window shifts.
Either it is going to be.
This value.
Or the incoming value.
Or my incoming value.
Right?
So, therefore.
This value.
I can easily discard.
Again.
For example.
If this value.
Is lesser than this value.
In this case.
In this case.
Then it is fine.
We will retain this value.
But if this value.
Is even bigger than this bigger value.
Then we can also discard this.
Because I know.
That.
Though my window.
Will now start from this part.
But this value is now discarded.
Because there is an even bigger value.
That lies.
After this value.
I can get at this.
## [53:30]
If there is an incoming value.
Which is bigger than the values.
That I have already seen before.
Right?
I can discard all those values.
Right?
I know many.
Things would be confusing.
And I would like.
Now present the algorithm for you.
Because this is the general idea.
To focus my algorithm on.
Right?
So, what we will do.
Is we will try to maintain a Q.
We will try to maintain a DQ.
Right?
And we will see how this algorithm works.
So, let me write it down again.
This is 1, 3.
Minus 1.
Minus 3.
5, 3.
6, 7.
And K is 3.
Okay?
So, what I would do is.
I would try to have a DQ.
That will.
Maintain the elements.
## [54:00]
In a decreasing order.
Right?
And at first.
I would insert all the elements.
And at first.
I will insert all the elements.
Into the DQ.
Such that it is sorted.
Right?
So, let's say.
For the first window.
What I would simply do is.
First window.
I will just feed it separately.
So, I will just insert one.
Right?
This is the first window.
This window I am talking about.
Okay?
I will just insert one.
This is the first.
So, I will check.
If 3 is greater than 1.
If 3 is greater than 1.
I can discard this one.
Because this one.
Is never going to contribute.
To any of my answer.
Right?
This one is never going to contribute.
To any of my answer.
One reason is.
## [54:30]
This one.
We are anyway going to shift.
This sliding window pointer.
Right?
In the next iteration.
Right?
And this iteration.
So, 3 is already greater than 1.
So, 3 can contribute to the answer.
But 1 cannot contribute to the answer.
So, I will remove this 1 from the queue.
Right?
So, 3 will be at the top of the queue.
Right?
At the start of the queue.
At the front of the queue.
I am keeping this minus 1.
At this queue.
And this DQ will look currently.
Like this.
Okay?
And I will output.
The front element.
The front element of the DQ.
I will add it to my answer.
The front element of the DQ.
I will add it to the answer.
Right?
So, if I have to put answer.
My answer will be basically like this.
## [55:00]
Clear?
Now you are going to question.
That we are removing this 1.
But we are not removing this minus 1.
Right?
We are not removing this minus 1.
Because.
There might be a possibility.
Where minus 1 contributes to my answer.
And comes out as a maximum value.
Especially when.
3 goes out of the window.
It might happen.
Right?
It is a very much.
It is a possibility.
Let's say these are all negative values.
Let's say these are all minus 100.
Minus 200.
And stuff like that.
So, in that case.
Minus 1 will come out to be a potential answer.
I cannot discard that.
Because it can turn out to be the.
Next potential answer going forward.
But any lesser value.
Which comes before.
My current value.
Then we can just blindly discard it.
## [55:30]
We can blindly discard it.
Because it is never going to contribute.
To my answer.
Because in the window.
In the incoming windows.
I already have a value that is contributing.
Right?
But in this case.
We are not discarding it.
The value that comes later on.
We cannot discard it.
Because.
The current biggest value.
It will go out of the window first.
Than this value.
Right?
So, when this goes out of the window.
Since this has come before.
Since it will also go out of the window.
As well.
Than this value.
Than this value.
So, this minus one.
Can contribute.
Later on.
To.
To my potential answer.
And that is why.
I am maintaining this DQ.
In a decreasing order.
## [56:00]
Makes sense?
Okay.
Now.
Let's shift our sliding window.
So, I have got an answer.
For the first sliding window.
Now.
Let's shift our window.
To this.
Okay.
Let me remove this.
Okay.
So, now.
We have this.
But what is.
What is the element that is going out?
One is the element that is going out.
But anyway.
We don't need to do anything.
Because one.
Remember.
We don't do anything with three and minus one again.
We don't do anything.
We don't touch three and minus one again.
We only see whether one needs to be removed from this DQ.
Because one is going out of the window.
You see.
No.
We don't need to remove that.
Because one is not present in the queue.
## [56:30]
Right.
And then.
We only deal with this minus three.
That is only the incoming element.
And we see.
Okay.
Minus three.
We can add.
We need to check with this last value.
This DQ dot last value.
Because since they are maintained in decreasing order.
Right.
So if this is greater than.
If it is lesser than minus one.
Then therefore it will be lesser than all the elements to its left.
Right.
Because it's in decreasing order.
And again.
Why am I storing this minus three?
Because.
Once this three and minus one goes out of the window.
Then this minus three can be a potential candidate.
And that is the reason we are storing it.
Make sense.
Okay.
The DQ dot front.
That is the first element.
Will again contribute to my answer.
Makes sense.
Because this is the maximum element.
## [57:00]
Because this is the DQ sort in decreasing order.
So the first element is maximum element.
Right.
Now.
Let me shift the window again.
And now.
My window looks like this.
Okay.
So first things first.
Which element goes out of the window?
Three goes out of the window.
Right.
So.
I have to remove it from my DQ as well.
I have to remove it from my DQ as well.
Right.
So I will basically check that.
The element that is going out of the window.
Is it equals to my maximum element.
Of my previous window.
That is the front element of the DQ.
I have to check that.
So now you are going to have a new maximum.
Right.
So you need to adjust that.
So you will remove it from the first.
The first part.
## [57:30]
Right.
Now.
What is the element that is coming here?
Five comes now.
So now.
Five comes.
This is the interesting part guys.
Now focus.
Full focus.
Now five comes.
Five comes and says.
Hey.
I am greater than you.
So minus three is now irrelevant.
Because.
In this window.
Five is anywhere greater than minus three.
And going forward also.
Five is going to stay relevant.
And minus three is anywhere going to get out.
Because now.
With five into the picture.
Both this minus one and minus three have become irrelevant.
Understand this.
Five now in the picture.
Both minus one and minus three.
Which has now become irrelevant.
Because anyway.
The window is going to move.
And with five in the fray.
## [58:00]
Right.
And with these two elements going out as well.
This element has no further chance to be a maximum element.
It is absolutely not possible.
Because of two reasons.
One.
They are anyway going to be out of the window.
They are anyway going out of the window.
Before five.
And if five isn't there in the window.
So basically.
If five is there in the window.
Minus one and minus three stands no chance.
Right.
Clear.
Because five is the maximum element.
Now who is going before.
Who is going out of the window.
Before five.
Minus one and minus three.
Would have standard a chance.
If five was coming before them.
Right.
Because then five would have moved out.
Then minus one and minus three.
Would have.
Would have a chance to become maximum.
But here in this case.
## [58:30]
It is the opposite.
Five is coming after minus one and minus three.
So five would never go out.
When minus one and minus three is there.
So therefore.
Two will never be the maximum element.
So I will remove.
Is minus one and minus three.
And then insert five at the start of the queue.
Now you understand why we are maintaining it in a decreasing order.
And we output five here.
That is the DQ dot top.
Right.
Now.
We update our window.
We update our window to.
Minus three.
Five.
And three.
Now we take.
Is the maximum element.
Like what is the outgoing element.
Minus one.
We don't care about minus one.
Because we already have a five.
So it is.
The front is greater than the outgoing element.
So I am not sure.
## [59:00]
I know that minus one won't be present in the queue.
Right.
So I don't need to bother about it.
Now.
Three comes in.
Three comes in.
Three is the incoming element.
So three can be a potential candidate later on when five goes out of the window.
Right.
It can be a potential maximum.
So I will store it.
Right.
And in this.
My DQ dot front.
That is five will be my answer.
Make sense.
Okay.
Now move this window.
Let's move this window.
And now this is my window.
Which is the outgoing element.
The outgoing element is minus three.
Minus three is anyway less than the front of this queue.
Which is not present in the queue.
It has no chance.
Because I am destroying the queue in a decreasing order.
Don't need to worry about it.
What is the new element that is coming in?
Six.
Six is greater than both three and five.
## [59:30]
So now with six in the picture.
This five and this three.
In its lifetime would never stand a chance to become a potential maximum candidate.
Right.
Because five and three will never stand a chance when six is in the fray.
And six is always going to be in the fray.
Because five and three will go out before.
So six will still stay.
But five and three will go out before six.
And when six is there.
Five and three can never be a potential candidate to be the maximum.
So therefore six will remove five and three from the queue.
And six will come here.
And also my output will be six here.
Because now my DQ dot front is this.
Right.
Okay.
## [60:00]
Now.
The last final output.
That is three, six, seven.
Which is what element is going out?
Five.
I don't care about it.
Because I have a greater element at the front.
So I don't care about it.
Right.
Now six comes into the picture.
Seven comes into the picture.
Seven will come and remove six.
Because again.
With seven in the fray.
Three and six can never be.
Three is anyways out.
Six can never be a potential candidate.
Right.
And then I output seven DQ dot front to my answer.
Now.
To understand the time complexity.
How do we figure out the time complexity?
So this is very simple.
It's very simple.
For every element.
For each element.
It has been inserted into the queue once.
## [60:30]
And removed from the queue once.
Inserted into the queue once.
And removed from the queue only once.
So for every element.
There are at most two operations.
Right.
So therefore the time complexity is O of N into 2.
Which is O of N.
And we know to insert elements into the queue.
And remove elements from the queue.
If you're removing elements from the end or the start.
That is a constant operation.
So if you're adding elements to the queue.
That's also a constant operation.
So therefore there is no extra cost over it.
To add elements into a DQ.
Right.
So therefore the time complexity comes out to be O of N.
Right.
Is the solution clear?
Is the solution clear?
Is the solution clear?
Is a very nice solution this is.
## [61:00]
These are the problems that will actually enhance your thinking capabilities.
And will like cross your.
You know.
Enounce your thinking capabilities basically.
Then why are you using this queue?
Because the candidates that are.
Those candidates are not.
Some candidates are not required anymore.
Right.
Okay.
I see an overwhelming response of 95%.
So I think it's a good time that you can start the code.
If the solution is clear.
Because there's.
There's a code.
Things will get more clear when you can see the code.
Okay.
Okay.
Okay.
Okay.
Okay.
So we'll learn about DQs and how to code DQs in Java.
## [61:30]
So yeah.
Let's start the code then.
Let's not waste time.
Okay.
So one edge case which we have to handle is.
If there is no queue.
I mean if my nums.length right.
Is equals to equals zero.
Then we have to enter.
Like return a new array.
Okay.
So always be mindful of these edge cases.
So just return a new array.
That's an empty array.
Just return an empty array.
Because this might be a possibility.
Right.
Okay.
My nums.length is.
Updated to one.
Okay.
Then we don't need this.
Okay.
I thought this is zero.
## [62:00]
Okay.
So then we at least have one element.
Okay.
Now we will define a DQ.
DQ is defined like this in Java.
D E Q U E.
Okay.
DQ of integer.
DQ equals to new array DQ.
Okay.
This is how you define a DQ in Java.
Okay.
And I also going to create the answer array.
Which is going to be.
My.
Nonstop.
Length.
Minus K.
Plus Y.
Okay.
Now.
First.
I am going to process the first window separately.
To make things easier.
Process the.
First window.
## [62:30]
Separately.
Forint.
I equals to zero.
I less than K.
And I.
Plus.
Okay.
So.
What I will do is.
While my DQ.
Is not empty.
And.
And.
What I will do is.
The last element.
The last element of the DQ.
And I will get that by doing DQ dot.
P class.
This is the element.
This is the function.
To get the last element of the DQ.
Right.
So if that is.
So if that is.
Lesser than.
That is lesser than.
My incoming element.
Then I will keep on.
Removing my.
## [63:00]
That is what we are doing.
Right.
So I will keep on removing elements.
From the DQ.
Right.
Till the time.
NumSci.
Is greater than them.
Because if NumSci.
Is greater than each of these elements.
Since these elements have come before.
They are going to be negated.
They have no role.
They have no other role to play.
Going forward.
So therefore.
I am going to remove them.
And once I am done with this thing.
Once I have sanitized the queue.
Once I have removed the irrelevant elements.
That are not going to contribute to my answer.
I am going to add.
My new element.
To the last.
Right.
So.
Add last.
My numSci.
Okay.
This is clear.
Right.
## [63:30]
Then I will remove.
Keep on removing the element.
And then I will add.
My current element.
Yeah.
Okay.
Now let's process the sliding window.
Now let's.
Consider the other windows.
Right.
Okay.
So.
i less than the last first going to contribute to my answer right so i minus k right because it's
going to be a first element and what is the what is going to be answer it is going to be dq dot
the top of the dq first element of the dq so dq dot tweak first right okay now we have to like put
## [64:00]
one element out of the window like there is one this is a new this is this is processing from the
second window so one element is going out of the window so there is one element that is going out
of the window so which element is going out the element which is going out is nine uh this one
element element which is going out so outgoing element let's name this outgoing element is
nums of i minus k right this is my outgoing element this is going out of the window so i have to check
that whether this is the maximum element it is already in the dq right so if my outgoing element
is equals to dq dot peak first that it is if it is in the starting of the queue then i have to remove
## [64:30]
it right because it is out of context so then in that case i have to remove it from the dq okay because
if the outgoing element is the maximum element in itself then i have to remove that right cool and
now there is this incoming element so for the incoming element which is going to my incoming
element my incoming element is going to be nums of i right and then i will copy the same logic
i will copy the same logic here
that while my dq is empty and dq dot peak last is less than my incoming element i will keep on
## [65:00]
removing the irrelevant elements and at the end i will add my incoming element to the dq make sense
okay it's the same logic right and yeah once i'm done at the end i have to add the last element to
my answer because otherwise this will like one and like the last element right the last element the last
max i need to add it to my answer so answer of answer dot len minus one is equal to this thing
bq dot peak first right and i just run my answer okay so let's run this accept it wow i got accepted
in one go cool okay so there's the code let me know if you have any doubts while i case the code in chat
## [65:30]
code is pretty simple just keep station code also let me give you the code
there you go there's a gas station code
any doubts with this code anything you didn't understand it's very easy right whatever if you
understood the algorithm this code is easy there's nothing much to it
## [66:00]
so yeah these are the two most important problems of q and
you see that this is asked in all of these companies last three two and six months
yeah
rough work i can like you can go to my lecture videos you can create notes by the way uh there's
another one problem there's a hacker rank i think this problem it was a very old problem but it was
## [66:30]
a very nice famous problem
yeah i got this problem solve this this is a homework this is a very nice queue problem
solve this it's not just q it would also require you the concept of sorting so solve this
greedy solution is where basically you have to sort and
um so in dynamic programming backtracking you check all the combinations that are possible right
indeed you don't check all the combinations so just like you basically try to go a bit greedy in
your approach right so that's what it is you optimize your search space basically you don't check out
## [67:00]
all the combinations any doubts guys with this with this approach with the code anything or anything
from today's class all right things clear let's take a quick poll was everything clear for today's
class did you enjoy the class you learn new things
okay cool
okay then uh if that's the thing then we can wrap up uh i don't have any more
other questions so there were two questions which we solved and i think these are the two important
## [67:30]
questions that we have already given one homework as well and what else uh yeah
backtracking one i guess it's already uploaded right someone just said only quick sorting is not there
so yeah we have a few minutes of time maybe we can take five minutes more uh if you have any doubts
feel free to ask otherwise you can wrap up any doubts any general doubts feel free to ask thanks
i'm glad that it was helpful so in the next station on monday we are going to cover uh stack problems
stack problems again there i will obviously pick harder problems and uh we'll see how that one goes
so maybe in the next class uh we'll be on stacks um and then what like let me open the syllabus
## [68:00]
well then you don't worry about which problem comes under you because even uh i told you
that the concept is right from the cues but you're not like using that two data structure over here
so i mean can you pick solve problem to it comes under cues in general like if you see the problem
that comes under cues but you don't then use the problem uh like you don't use the problem uh
sorry you don't use the data structure cues over there right okay so this is the syllabus guys so
we have covered all these things i don't know from week one two five it's not written over here
## [68:30]
but we covered whatever we did so bit manipulation two pointers recursion backtracking is also done so
we are already done with week 16 right so we are already done with this and uh we are done with sorting
sorting is mostly done stacks and queues so we covered queues right today so we covered queues today
queues problems so next problem is going to be on stacks okay stacks problems not sure whether we
would require two probably like both the classes for stacks stacks we'll see how many problems i have
so next class would be on stacks you'll see if we would need one more class for stacks so you'll see
that if not required then we can move to heaps and private queues and once we are done so by this week
## [69:00]
if you're done with heaps and private queues you have seen all the data structures except price so then we will jump into
algorithms okay trees is also there now trees are also data structure right so yeah tree will be there
binary search would take two uh two weeks it will be a four class right and today's 24 so i'm going uh
like i would be out so i would miss few classes from 14th august to 26 august so maybe 13th the last
class and the next next class from 28 so maybe we will have a two weeks of class uh two weeks off
so i will give you a sufficient homework so don't worry between that period and before going uh
## [69:30]
i would try to complete at least till binary search so when we come back we start with trees right
so we'll see how many things we have we have 24 so next class is on monday so that is 29 so that week
two more weeks that we have got i think we have five classes right so you have five classes then
stacks and stacks one class this two class and this two class right so yeah i will try to complete my
research at least i will try to complete my research so that it comes to a logical halt and then i will
give you enough problems to practice based on whatever we have done and that would be also a good
time to revise the problems and then when i come back we start with trees we start with dp and we start with
graphs that's the plan and i will make up for the extra classes don't worry i have already missed two
## [70:00]
classes i guess and we'll be missing four five four classes more two weeks of classes i will be
making up for those classes uh somewhere in september right uh if possible before going also i will try
to make up for the classes i have to check my schedule but yeah i'll make up for these classes
uh but i don't get your question
yeah yeah you can uh if your candidate masters then definitely you can graph will take one month so graph i
will i'm covering last okay cool graph will take some time graph there are a lot of problems and
graph is a very important topic okay bye uh i think we are done with this good night there's
## [70:30]
no point in dragging this so you'll see one monday till then stay safe and keep practicing good night
