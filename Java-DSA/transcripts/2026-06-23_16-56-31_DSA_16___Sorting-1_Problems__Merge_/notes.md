# DSA 16 | Sorting-1 Problems (Merge)

## [00:00]
Gracias.
## [00:30]
Gracias.
## [01:00]
Okay.
So, again, you guys got the link in Discord, right?
I see less participants.
We're going to start in a while, but why is it not so low?
Is it because it's a Friday?
Okay.
Cool.
## [01:30]
Thanks for a couple of two, three minutes.
We'll start at 9:15 around.
So, till that, if you have any doubt, feel free to ask me.
If you have any feedbacks, also let me know down in advance.
I've shared the syllabus as well.
So, any doubts with the syllabus, anything you want me to improve, or any topic you want
me to touch on, apart from the syllabus that I've shared, I think this is a good time to
discuss before we wait for one or two minutes.
A couple of you texted me on Instagram, and I told you one thing, I mentioned two things.
One is that you are from Harkirath's cohort, which some of you did, I saw.
## [02:00]
But then again, just message like, "Hey, I'm from Harkirath's batch.
That's it."
I mean, at least try to come up with some questions if you have.
Or it's fine.
If you don't have any questions as of now, you can just have the ID or hit the follow.
That's it.
Later on, when you have questions, you can ping me, right?
Because there are so many people asking doubts over there.
So, it makes sense to reply to those who have genuine doubts, right?
And obviously, I would try to prioritize the ones who are from this batch.
So, yeah.
Syllabus, I think it's shared a couple of times here.
I think you will get it in the group, Discord group.
## [02:30]
So, online assessment, see, again, it's very similar to what we are doing over here, right?
So, you have to go and revise stuff.
Yeah, Ravel, it's good.
It's good enough.
It's mostly towards cloud, so it's not that bad.
Yeah, we are going to do a lot of recursion questions.
We just did recursion, very basics of it.
And I think we did a couple of backtracking problems.
But when we go into DPE, I mean, we are going to obviously solve a lot of...
I mean, DPE is recursion, right?
It is just recursion only.
Then you solve trees, lots and lots of recursion.
## [03:00]
So, when you solve trees, your concept of recursion will get even better.
So, don't worry.
Even, okay, no, merge sorting.
Today, we are going to actually solve a few problems on merge sorting.
So, basically, merge sorting, though, you guys already know.
I'm very sure, like, you have been taught in the class, like, how to do merge.
Or even if you don't know, you would learn, right?
So, how many of you know merge sorting, at least how it works?
Like, not just not, it's okay.
If you don't know the coding part, at least you know, like, how it works.
Let's see, let's take a quick poll.
Let's take a quick poll.
No, no, it's not.
Let me find this poll.
## [03:30]
Like, this question, I don't know, but.
Video not uploaded, I think we have to ask the team for that.
I think you guys have a discord channel, right?
So, you guys can ask over that.
I don't know why it is like.
## [04:00]
Okay, let's take this poll quickly.
Okay, now people are joining in.
I think there's an issue.
I mean, if I don't join the class, people don't join.
Let me tell my team to upload the.
Just a second.
Okay, I've told the team to upload the bitwise second video.
Okay, what else?
## [04:30]
Okay, 64%, you guys already know Mozart.
So, what I wanted to say, even if you don't know, that's fine, you're going to.
So, see, like, you guys, like, 64% of people, you know Mozart, right?
So, even if you don't know, you would learn about it in a college or class, right?
## [05:00]
That's it.
That would be there in your syllabus.
Now, the thing is, the problem is that, let's say now, when someone, somebody was asking,
right, that, hey, we can just do arrays.sort.
Like, I brought you a collection.sort.
And just sort the elements, right?
Why do we need to solve sorting on merge sort?
So, it's not like that.
So, the questions that you're going to solve today, we will see that you can,
you cannot directly sort the array.
Again, if you just directly sort the array, it's not going to give you the answer.
You have to apply the concepts that are applied in merge sorting, right?
Algorithm.
So, we are going to apply, take inspiration from that algorithm, and we are going to come
up with our own algorithms to solve those problems, right?
There is also a quicksort, which we are going to see in the next class.
So, in the next class, you will solve some problems related to quicksorting, okay?
So, the thing is that, what we need to do is, this is not exactly merge sort or quicksort
## [05:30]
that we are going to learn, but we are going to solve problems which are related or inspired
from the merge sorting algorithm, problems which are inspired from the quicksorting algorithm,
right?
So, directly merge sorting won't help.
And if you just do arrays.sort, that is also not going to work, right?
So, we will start with a very simple question now that we have got a decent number of students
in the class.
So, let's quickly, let me share the screen.
And we will start off with a very basic, very basic problem first, in case you don't
know merge sort is or maybe you don't know the code of it.
So, I will just quickly go through it, right?
And we are going to solve some actual interview problems.
So, last class was about backtracking.
## [06:00]
Okay.
So, basically, okay.
And merge sort problems is very, very important, right?
It is very, very important.
It has a lot of companies.
I would give you some problems after today as well to solve.
So, again, I will give you a sheet.
Try to solve as many problems as you can.
Even if you can't, that's fine.
We might again come up, when we start solving miscellaneous problems at the end,
we might again come and touch this topic, right?
Because this is a very, very important topic.
You just cannot miss this topic, right?
Every topic is important, but this topic is very important and it's favorite of a lot of
## [06:30]
companies, right?
So, and within merge sorting, there is a pattern called an interval pattern, right?
So, basically, this interval pattern problems, I have a video on it.
I will send you in a while, right?
In this class itself.
That this interval pattern problem is derived from the merge sort.
We are going to solve one problem from this interval pattern as well.
So, we will see.
Okay.
But before that, what is merge sort?
So, let's try to understand this.
For example, we have this array.
52, 63, 1, 8, 6, and 3.
Right?
So, let's say we have this array.
So, what merge sort generally does is, it says, okay, divide the array into two parts.
First, divide the array into two parts.
So, now we have two arrays.
The two arrays are, the first part is 52, 63, and 1, and then we have got 8, 6, and 3.
## [07:00]
Okay?
So, you can divide the array into two parts.
Now, merge sort again says, okay.
Now, again, divide this one, this array into two parts.
Right?
So, now you get 52.
3 by 2 is 1 and 2 on both sides.
You can either take 52, 63 on one side or you can take 63 on the other side.
So, let me just take 52 on one side and 63 or let's take 63 here and let's pick 1 here.
Okay?
Also, similarly, you divide the array into 8 and 6 and you divide the array into 3.
You understand, right?
I'm basically picking the array into two chunks.
Like, I'm picking the main chunk, dividing into two parts, then again picking one chunk
and dividing into two parts.
## [07:30]
So, again, this is basically a recursion, by the way.
If you can, by the time I figured it out, this is basically a recursion, right?
So, then what we want to do is, we are again going to break it into chunks.
That is 52 and 63 till the time we come up with only one element.
So, this is just one element.
So, this is the base case.
There's 8.
This is 6.
And this is 3, right?
Now, what you got to do is, once you have reached this base case where you have merged
it to a point where it is only two elements, right?
You need to merge back.
You need to merge back these two elements again, right?
So, the idea is that, hey, if I have these two arrays, let's say if I have these two arrays,
that is this array, let's say I have this whole array, right?
## [08:00]
It is saying, break down the array into two parts.
So, for example, in this case, it was 52, 63, and 1.
And in this case, it was 8, 6, and 3, right?
So, it is saying, break the array into two parts and sort these two arrays individually.
So, as a result, you will get 1, 52, and 63 here, and you will get 3, 6, and 8 here.
And then merge.
Then merge these two arrays, right?
So, basically, when you merge these two arrays, you get the sorted array.
So, first things first, there is an important question that we have to solve.
Merge two sorted arrays.
This is the first question that we are going to solve in today's class.
And when we solve this question, you will see how can we apply this in merge sort, right?
## [08:30]
But, having said that, what is merge sort?
Merge sort is basically when you have an array, you want to sort an array, right?
And then you try to sort this array, right?
You try to break this array into multiple chunks, right?
Into two chunks, right?
So, let's say you took this original array, and you broke into two chunks like this and this, and then you further divided this array into two chunks, ultimately, until the time you reach the terminal elements where each element is, where you only have a single element, where each chunk will contain one single element.
And that gives you an idea, okay, a single element is sorted in itself, right?
So, that is the basic case, okay?
So, now all you have to do is, you need to merge these two elements.
Now, you need to merge 52 and 63, okay?
So, for example, now if I write it down over here, now if I just write the terminal cases, okay, 52 here, and if 63, you have one, you have one over here, and you have eight, six, and three, right?
## [09:00]
And the other part.
So, now what you have to do is, you have to say, okay, 52 and 63 came from this, right?
And I divided two parts, now I need to merge this back.
I need to merge these two back, okay?
So, when I merge these two back, it is a simple check.
It is a simple check which element should go before what, right?
It is just a simple comparison of two elements.
So, I see, okay, 52 comes before 63, so you get, you merge that, right?
One is just one, so one is here, right?
One is just a single element.
Now, you try to merge back these two elements, right?
So, now you have to merge back these two elements, and you will get one, 52, and 63, right?
## [09:30]
Similarly, you merge eight and six, you get six, eight, right?
And then you try to merge it with three, you get three, six, eight, right?
And now you have three, six, eight.
So, now we started from here, we started from here, and we broke that into two parts, and we got this, this part is sorted, like this part, this part is sorted, the right part being sorted, and the left part also being sorted here, right?
And now you have to merge these two arrays, so that we get the final sorted array, that would
be one, three, six, eight, 52, and 63, right?
Now, the question is, how do you merge these two sorted arrays, right?
This is what the question says, because this part is already sorted, and this part is already
sorted, right?
Now, how do you merge back these two sorted arrays is something we are going to look at,
## [10:00]
right?
So, again, if you want to write the recursive code for a merge sort, it would be somewhere
like this, something like this, int ar, int lower bound and then upper bound, right?
So, initially, when you call this merge sort function, so you will pass merge sort ar of
0 and n minus 1, right?
This is basically when you will be calling the merge sort function, and this is your definition,
right?
This is the definition of your merge sort, right?
The definition would be basically this ar, and it will, like, from starting index, the start,
and the end, right?
The base case would look something like this.
So, if your l is equals equals to u, you can simply return.
## [10:30]
You don't need to do anything, right?
Because you have got the back bi, right?
Now, all you need to do is you need to have a function, right?
Which will, you will need to recursively call the function, because you need to break
down the array into two parts, right?
So, you need to pass the error, and it will start from l, right?
And you need to find the midpoint.
You need to find the midpoint.
So, how will you find the midpoint?
You will find the midpoint by doing l plus u minus l by 2, right?
When we learn about binary search, you will see why you are doing like this instead of not
doing l plus u by 2.
I know, like, teachers will tell you to do l plus u by 2, but why we are not doing like
this?
Like, see, even if you do c, even if you write down the equation, this will eventually give
you this, okay?
So, it is basically doing l plus u by 2 only to get the midpoint, but if you write like
## [11:00]
this, so that we don't run into overflow issues, okay?
You will see more of it in depth when we do the binary search, okay?
But, basically, this is doing like this.
Like, basically, you are doing n mid equals to l plus u by 2, right?
So, you get the midpoint.
Because you have to divide the array, right?
So, I run from l to mid, right?
So, I do a merge sort.
I do a merge sort of one part, right?
The left part from the starting position to the mid, and I do a merge sort from ARR for
mid plus 1 till u.
So, basically, this is my mid.
This is my mid.
This red one is my mid.
So, I do from this is my l and this is my u.
So, I do from here to here and I do from mid plus 1 to u, right?
## [11:30]
Make sense?
So, this is what I do.
I call this function recursively and at the end, what I do is I merge back.
I merge back these two sorted arrays, right?
Because now I get these two sorted arrays and I would pass l mid, mid plus 1 and u, right?
So, my merge function definition would look something like this where I have a single array, right?
And this array is going to two parts.
So, one part is the start one and the end one and the start of the second half and the
end of the second half.
And now I have to write a code, right?
That will basically solve this problem of merging two sorted arrays, right?
## [12:00]
So, this will, we have to do it in O of N because see, imagine this question where
you are given two arrays.
Here, we have broken down the array into two parts where you can also think about this
question in this way.
Let's say you are given two sorted arrays.
Let's say 52, 63 and 78 and let's say you are given another array, ARR1, ARR2, right?
Let's say 1, 80 and 100, okay?
So, now they ask you to return you an array, right?
Where you would basically have all the elements of the array and it would be in sorted question.
So, I would do this.
One thing you can do is you can basically copy all the elements of ARR1 and ARR2 and put
it here.
## [12:30]
So, that would take O of N time and then you basically sort all the segments, right?
So, that would take you O of N plus O of N log N.
So, let's say the total number of elements of both ARR1 plus ARR2 is equal to N.
So, let's say ARR1 dot length.
I mean, the cumulative length is N, right?
So, this will take you O of N log N time, right?
But we ideally want to do this in O of N.
So, ideally, this merge function should give me a time complexity of O of N, right?
So, again, merge sort is very easy, right?
Merge sort, when you have to write the code for merge sort, it's that easy.
We try to first write a base case where if you have only one element in the array, we know
that we don't need to worry anymore because that one single element is sorted in itself.
## [13:00]
Then we try to find out the mid, right?
So, then we try to merge sort the two different halves of the array.
And when we have these two different halves sorted in itself, then we try to merge it, right?
That's it.
That's what merge sort is and the complexity is O of N log N.
Right?
We're not going to deep into it.
But now the question that we're trying to solve is we're trying to solve.
We're trying to write the code for this merge.
And how can we solve this merge?
So, this merge is like this is where the main focus is.
This is the most important part.
So, this is the logic that we will write and merge.
That logic we would use to solve a couple of more problems.
Okay?
So, now I have a very simple straightforward question for you.
That will also help you to write this code for this merge function, right?
## [13:30]
That given two sorted arrays, right?
Try to merge these two sorted arrays and ensure that after merging this array is sorted itself.
For example, this should be 1, 53, 63, 78, 80 and 100.
Make sense?
So, one brute force way of doing it would be what you would do is you would put all the individual elements of array 1 into this cumulative array.
Right?
And then you would also put the elements of array into this cumulative array.
And then you would just sort it.
Right?
It is an easy approach.
And this will give you an O in log N time approach.
But no, we don't want to do that.
We know that both these arrays are sorted.
## [14:00]
So, we want to use these two properties of this array.
Right?
And we want to merge it so that we are able to do this in O of N time instead of O of N log N time.
We want to basically avoid the sorted.
Because we know that both these two arrays that we are trying to merge is already sorted.
So, now we want to combine these two arrays in a sorted fashion.
So, what is the correct way of doing it?
Right?
And once you know this, how to solve this, you will be able to solve the questions that we are going to solve further in the class.
I mean, the question won't be that straightforward.
We are going to see that.
The next question that is coming up.
But at least if you know this, this is going to be the idea.
This is a very important idea.
You have a very important question on this when we solve linked list.
That merge two sorted linked lists.
Like instead of an array, you would be given a linked list.
This is a very important linked list question.
## [14:30]
I mean, when we go for linked list, right?
In the next couple of classes, we will come across this question.
Right?
Here we are solving merge two sorted arrays.
I mean, this is the difference of data structure.
The basic idea just remains the same.
Merge two sorted arrays.
Right?
And this merge two sorted arrays is exactly what the same logic would apply in this merge function as well.
The only difference is here you are given just one array.
There are no two arrays.
But this individual array is divided by two chunks.
But this is one chunk and this is another chunk.
You can also consider it like this.
You can also consider this as one array and consider this as another.
You can also consider this like this.
Because this array, this one array is divided by two chunks.
Right?
So you can consider that as two arrays in itself.
The two sorted arrays in itself.
And you are trying to merge that into that individual array.
## [15:00]
So the question is basically the same.
Right?
The question is basically the same.
So you basically need to solve the question for this.
That given two sorted arrays.
Right?
You need to merge these sorted arrays.
And so that the desired array is also sorted.
And you need to do this in linear.
Is this thing, whatever we have learned so far, is this thing clear?
Any doubts?
No, we haven't done merge two sorted arrays.
Cool.
I mean, I think this is pretty straightforward.
So I don't want to waste a lot of time in it.
If you have any doubts, 10 seconds to post your doubts.
Yeah, Gaurav.
You would use two pointer.
Right?
You would actually use two pointer.
Okay?
Let's take a quick poll.
## [15:30]
Is there a poll running?
Okay.
Let's take a quick poll.
Is there a poll running?
Okay.
There is a limitation of merge sort.
But that is like space related stuff.
But I mean, that's not important right now.
There is a thing called external merge sorting.
So you can read about it if you're that interested.
But that's not important right now.
Cool.
I see most of the people are very cool with the...
One thing is like try to participate in the polls.
Like I see 92 people in the class, but only 60 of you have answered.
So at least yes or no helps me to uncheck that, you know, okay.
Like we are moving in the right direction.
Right?
Cool.
So 80% are cool with the thing.
So now how are we going to do it?
Do it?
Right?
So let's see this.
Again, this is something that can be solved with two pointers.
So we have already learned two pointers.
So this should be fairly easy.
So this should be fairly easy.
## [16:00]
Okay.
So let's see.
So let's see.
Okay.
Let's see.
Okay.
Let's see.
Okay.
Let's see.
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
So let's see.
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
## [16:30]
So six elements.
Let me write it.
Okay.
So now what we'll do is, we will place the pointer, two pointers, one pointer for this
area.
So let's, we'll call it, let's say something.
Right?
So let's say we'll call this S and we'll call this E. We can give it any names.
Right?
So S will point to the first element of the first area and E will point to the first
element of the second area.
Right?
And we will simply check.
If ERR one of S.
Right?
Or let's call it simple, simple IJ.
Okay.
That will be better.
Right?
I mean, it will be better for you to visualize.
Okay.
So let's say this is, let's say this is I and let's say this is J. Okay.
So I is J zero and J is zero.
## [17:00]
Initialized.
Right?
And I is pointing for ERR one.
Like it is denoting for the position of ERR one.
And A is pointing to the position of ERR two.
Right?
What we will do is we will check.
You will run a loop.
I am writing the entire code by the way.
We will check.
Okay.
While I is less than ERR one dot length.
Right?
Because we don't need to go beyond this.
And J is also less than ERR two dot length.
Because J denotes for ERR two.
Right?
We don't need to go beyond this.
You know?
Okay.
If my, if my ERR of, sorry, ERR of one of I is less than ERR two of J.
## [17:30]
That means what?
This element or this element, which is lesser.
Right?
We are trying to figure out that.
Okay?
So if ERR one of I is less than ERR two of J, in this case, that is not the case.
In this scenario, that is not the case.
But let's say, let's say if ERR one of I is less than ERR two of J.
Right?
Understand this, that both these two elements are sorted in itself.
Right?
So here, we want to push the lowest element.
In the original array, we want to push the minimum element.
Minimum element.
So what would be the minimum element?
To find out the minimum element, we need to find out the minimum of, the minimum element
of this array.
Like the minimum of, to get the minimum element of the original array, we need to find the
## [18:00]
minimum of the minimum element.
The minimum element of ERR one and the minimum element of ERR two.
These are the only two things we require.
Right?
We don't need to scan the entire array of ERR one and ERR two, just to get the minimum
element of ERR three.
We know that, okay, like the minimum element of both these two elements will give me the minimum
element of this array.
Right?
So that's why we have started from I equals zero to J equals zero.
Right?
I think, okay, if ERR one, I is less than ERR two J because these are currently the two
minimum elements.
So the minimum of them is going to be my answer.
So I will have an end K equals to zero.
That will basically point to my ERR of three.
Okay?
## [18:30]
So my original ERR of K plus plus is equals to ERR of one, ERR one of I plus plus.
Basically I'm incrementing both I and K.
That's it.
Nothing else.
Else, if this is not the case, if ERR two of J is lesser than ERR one of I.
So in this case, ERR two of J is lesser than this one.
Right?
So in this case, one will go here.
So what I will do is ERR of K plus plus is equals to ERR of two J plus plus.
This is exactly what I'm going to do.
Right?
So basically what I'm doing is.
Okay.
One is lesser.
One is done.
So now increase my J to here.
Right?
So now I is lesser.
So 52 comes here.
## [19:00]
Right?
Which is lesser?
Again, I is lesser.
So 63 comes here.
I moves forward.
I is now here.
I is 78, which is lesser.
78 or 80.
This is done.
This is done.
78 is lesser.
It moves forward.
And we come out of this.
Come out of this loop.
Right?
But there are still two elements left that we need to cover.
And what are these two elements?
These two elements are 80 and 100 because they're not covered.
Right?
So what we have to do is in such a case where one of the elements of the L is exhausted,
we need to cover.
We need to fill the remaining array, which is not being exhausted into the main array.
Right?
Because they are the greatest elements and they're greater.
## [19:30]
And this also, you know, that these two elements are like these, all the remaining elements
are greater than all the elements of this array.
That is why these got exhausted.
Very simple.
Right?
So that is why we will simply do this thing while I is less than ERR one dot length.
You will simply do ERR of K plus plus is equals to ERR one.
I plus plus.
You are simply just putting back elements into the array.
Nothing else.
Right?
And also you will learn another loop while J is less than ERR two dot length.
ERR of K plus plus is equals to ERR of ERR two of J plus plus.
That's it.
So basically now we see.
Okay.
While I is less than ERR dot length.
Sorry.
This is I know.
## [20:00]
This is I.
So is I less than ERR dot length?
No.
Because the I has already exhausted.
So this is also skipped.
Now this comes.
So J is still less than ERR dot length.
Okay.
So what we will do is we will simply keep on putting 80 and 100 till we run J out of this array.
So this is your merge sorting code.
Like not merge sorting code.
This is basically your merge two sorted arrays per code.
Right?
So when we initially try to merge the two sorted arrays.
Till the time one of the array is exhausted.
And when one of the array is exhausted.
The remaining array, we try to fill it up by using these two sorted nodes.
That's it.
Is this thing clear?
And now I think you will be able to write the merge function.
This is your homework.
This is going to be your homework.
Like how do you write the merge function?
Because this is exactly the logic that you are going to apply.
Right?
Instead of two arrays, you have only one array.
But like your arrays, two arrays have been denoted by this S and E.
Right?
And just a trick, just a hint.
You would need a temporary array.
## [20:30]
You would need a temporary array.
You would need a temporary array.
You would need a temporary array to store the elements.
To store the elements.
To store the merge elements.
Like for example, here we store the merge elements in this ERR3.
So here you don't have that array.
Right?
So for that, what you need to do is you need to store this merge elements into this temporary
array and then transfer back.
Once you are done with the merge, you need to copy it back to the original array.
Right?
And that will, this is going to be your homework.
This is going to be your homework.
Like how do you write the merge function?
Because this is exactly the logic that you are going to apply.
Right?
Instead of two arrays, you have only one array.
You don't have that array.
Right?
So for that, what you need to do is you need to store this merge elements into this temporary
array and then transfer back.
Once you are done with the merge, you need to copy it back to the original array.
Right?
## [21:00]
And that will, that array will be merged.
Cool.
Any doubts?
Okay.
We can, we will, I will solve some questions now.
So we'll get to know.
Okay?
Just give me a while.
Yeah.
Is it nice?
Okay.
But I think it's fine to have a good refresher.
Because anyway, we didn't take much time.
## [21:30]
We hardly took around 20 minutes to, I think it will serve as a good refresher.
Because this thing is important.
Right?
Hmm.
So recursive part is basically just dividing your two arrays.
Right?
So here you are basically dividing the two arrays.
You have two chunks.
Right?
And you're asking these two arrays to perform the merge sort.
So basically what I'm saying is that initially we started with a bigger problem.
Right?
For example, if this was your array.
Right?
This was your original array.
Right?
This was your original array.
You are asking the merge sort function that, okay.
Now your merge sort function is asking you to sort this whole array.
## [22:00]
So what you're ideally saying is.
Okay.
I want to solve this bigger problem.
First, I would solve, I will divide this array into two parts.
And I would first solve this portion of the problem.
Like I'm asking, okay.
This, like go and merge this part of the array for me.
Right?
And go and merge this part of the array for me.
So I'm basically dividing the array into two parts where, and where I'm dividing this array
into the blue part and the green part.
And I'm saying he merge, like sort these two arrays for me individually.
And then once I'm done.
So that is why these two merge functions are for, right?
This merge function is, this one is for the blue part, but which divides into, which asks
the left part to sort itself.
And then the green part is this one.
## [22:30]
The second line is for the green part, which asks this green part to come and sort itself.
Right?
Now when these two parts at this end of these two, at this end of these two lines, right?
These two individual parts would be sorted.
Right?
Now what we got to do is we need to apply this merge function.
Right?
Because now we have an array where both these two parts are sorted.
We then need to apply the merge function to sort these two arrays.
And that will give us this.
Temp array is a deep copy, right?
I mean, arrays are deep copy.
I mean, what do you mean?
It's an array of integers, right?
So it would be a deep copy.
Integer are primitive types.
And anything primitive type, it doesn't matter whether you copy it by reference or.
Because integer is a primitive type, right?
## [23:00]
It's not a reference type.
Space complexity is on.
Space complexity in merge sort has to be on.
Okay.
Cool.
So I think now we have understood merge sort.
So let me now jump to this question.
Very interesting question.
But the problem is that this is a.
This is a lead code premium level problem, but it's a very important problem.
Let me see.
How can I?
Okay.
Let me give you a different link meeting rooms to lead code.
## [23:30]
Let me see if I can find.
Let me see.
I think it's interview bit.
I think it's interview bit.
It has the same problem, right?
Oh, it is asking for an OTP.
Just give me one second.
I found a relevant link to the interview bit.
So.
## [24:00]
419836.
Hmm.
Hmm.
Hmm.
Hmm.
I don't know why they have all these bullshit.
Okay.
Okay.
Okay.
So I will just share the screen.
Not share the screen.
I will just give you the link.
Right.
And you can open the link and just read the problem.
I will also explain the problem here.
So basically this problem is that.
Okay.
Okay.
So what happens now?
There's a very, this is actually a very realistic problem.
You can.
So when we go to office.
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
So I will just share the screen.
I will just give you the link.
Right.
And you can open the link and just read the problem.
I will also explain the problem here.
So basically this problem is that.
## [24:30]
Okay.
So what happens now?
There's a very, this is actually a very realistic problem.
You can.
So when we go to office.
When you go to office, any office.
Yeah.
And this is, I'm talking about going to office physically, not like working from home or something.
That's what you joined by a Google Meet or Zoom.
Right.
So when you go to office, there are basically cubicles.
Right.
Where we work.
And this is, I'm talking about going to office physically, not like working from home or something.
That's what you joined by a Google Meet or Zoom.
Right.
So when you go to office, there are basically cubicles.
Right.
Where we work.
Right.
So when you go to office, there are basically cubicles.
Right.
Where we work.
Right.
Like where we have our own desks.
Right.
Then there is cafeteria.
Then there is gym.
And depends.
## [25:00]
Like all the amenities that sleeping rooms and all these things that depends on the office.
Right.
If you're working for a big step or a startup, it might different.
Right.
And, but which of the companies would have one thing in common, where they would have certain
meeting rooms or conference rooms.
Not really conference rooms.
Conference rooms are generally bigger, but we call it meeting rooms.
Right.
So now what happens normally, let's say we as a team, right.
If I'm working in a team.
Right.
So team will have multiple meetings.
So when you go to office, there are basically cubicles.
Right.
Where we work.
Right.
Like where we have our own desks.
Right.
We have a daily standup call where you have to give updates.
Or maybe we might have a sprint planning call, which happens every two weeks.
Or maybe we can have different types of calls.
It can be a one-on-one with the manager or a different types of calls.
Right.
Different types of meetings that we have.
Right.
So now what happens is for every meeting, a room is booked.
Right.
It does not happen that, okay, we have to do a standup.
So everyone will just stand up in the cubicle and start giving a standup.
## [25:30]
No, that doesn't, it doesn't happen that way.
So we are meeting room is booked.
Right.
And we try to attend.
Like we tend to go to that room.
Right.
So we have to do a standup.
Right.
Right.
We have to do a standup.
So everyone will just stand up in the cubicle and start giving a standup.
No, that doesn't, it doesn't happen that way.
So we have meeting room is booked.
Right.
And we try to attend.
Like we tend to go to that room and to that meeting room.
And you know, like perform a meeting over there, attend a meeting over there.
So meeting room has multiple things.
Like it has a projector, sharing stuff.
Right.
And a lot of things.
Right.
In a meeting room.
## [26:00]
And there's this large table where you can sit and everyone can sit comfortably
and can discuss stuff.
Right.
This is what the concept of meeting room is in case you have not encountered.
Right.
So now this is my team.
Right.
In a big office.
There are multiple teams.
There are multiple teams.
Right.
Now what happens is you are supposed given the, you know, that these are the number of teams
that are going to, that are going to sit at this particular floor.
Right.
For example, your work, you are like, you are being asked to design key.
Okay.
Let's say you are given the charge of Amazon.
Right.
And you know that at Amazon, you have multiple teams.
Like you have AWS teams and within AWS, you have three teams.
Then you have, let's say, a couple of teams from Alexa.
## [26:30]
Right.
And you know all of the, you know, the number of teams that sits.
Right.
And you also know the meeting schedules.
Okay.
So, let's say that for example, for Alexa team, the meeting, they have a meeting for that
starts.
And let's take any particular day.
Let's take any particular day.
We are not going to make this complex.
We are not going to make this very complex.
We are just going to say, okay, just for a particular day, we are doing this.
Okay.
So let's say for Tuesday or Friday, they are saying, okay.
This is for Alexa team.
The meeting starts at one and ends at three.
Okay.
Let me take the actual example.
Let's say the meeting starts from, let's say the meeting starts from zero and ends at
30.
Right.
For some, for some reason.
## [27:00]
Right.
I mean, I'm not exactly giving you the AM and PM thing, but I'm trying to say consider
this as a duration.
Right.
So then let's say there's another team, team B. Then meeting starts from five to 10.
And we consider these as units of time.
So zero is one unit of time.
30 is one unit of time.
Five is one unit of time.
10 is another unit of time.
Okay.
And just a second, let me just understand the input of this problem as well.
Okay.
Cool.
So then you have a team C sitting and it is saying, we have a meeting that starts from 15
and ends at 20.
## [27:30]
Okay.
So now if you draw, try to draw these timelines.
Let's say this is zero and let's say this is 30.
Okay.
So now let me term this as, just mark this team as red.
Okay.
Let's mark this as blue and let's mark this as green.
Okay.
Now what I'm going to do is I'm going to say E.
Okay.
This for team A, right.
Let me give it a team A.
Right.
It starts from zero and it ends at time 30.
So it is going to cover this entire block of time.
Right.
## [28:00]
This is going to cover the entire block of time.
So for sure, for sure, they need one meeting room.
That's for sure.
They need one meeting room.
That is for sure.
Now, you know that, okay, B comes into the picture.
So let me now draw, let's say 5 somewhere here.
And let me draw somewhere 10 over here.
And let me draw somewhere 15 over here.
And let me draw somewhere 20 over here.
Right.
So now, now this team B or team blue.
Okay.
They have a meeting from, they have a meeting from 5 to 10.
That means this part.
## [28:30]
Right.
The team A has meeting from A to like from 0 to 30.
Team 5 has a meeting from 5 to 10.
Right.
And team green or team green has a meeting from 15 to 20.
Right.
So now, what do you understand from this?
What do you understand is there is an overlap here.
Let me draw it for that.
There is an overlap here between 5 to 10.
And there is an overlap here between 15 to 20.
Right.
So if you have only one meeting room, if you have only one meeting room in this entire building,
the problem is A would come at time 0.
Right.
And when, and the meeting is going to continue.
## [29:00]
And when B comes, the team B comes or team blue comes at time 5, they are going to see,
Oh, the meeting room is blocked.
Now, where are we going to go and do our meeting?
Right.
So they need to find another room.
So that is why for sure, you know, you need another meeting room.
So you need two meetings.
Okay.
So A is meeting at, A is doing a meeting at meeting room 1 and B is doing a meeting at meeting
room 2.
Right.
A enters at 5, A enters at time 0, B enters at time 5.
Right.
Now, B, A's meeting is still continuing at time 10.
A's meeting is still continuing, but B is done with this meeting.
B is done with this meeting.
Right.
So B leaves.
And when B leaves, this meeting room 2 is now relinquished.
## [29:30]
I mean, meeting room 2 is now empty because B has left.
So by the time when C comes, when team C comes, right.
They see, okay, I have two meeting rooms at time 15.
A's meeting is still going home because it is supposed to go till 30.
But this meeting room 2 is empty.
So C can easily go in and check in into this meeting room and they can perform the meeting
until time 20.
And then they can leave.
Right.
Then they can leave.
And then again, this meeting room 2, 3, 2 will be empty.
Right.
So therefore, and then C leaves and there are no incoming team.
And then A leaves at 30.
Therefore relinquishing this meeting room 1.
And we are good.
So if this is given to us as input that, okay, these are the meeting intervals.
## [30:00]
These are the meeting times.
Like A comes at end time 0 and these are time 30.
B comes at 5 and these are 10.
C comes at 15 and leaves at 20.
What are the minimum number of meeting rooms that would be required for me to sustain these
three teams meeting schedule for a particular day in a particular flow.
That's it.
That's the problem is all about.
So here we saw, given this fine schedule, we need two meeting rooms.
Let's take a look at another example.
Let's take a look at a more complex example.
So let's say this will make it more clear.
So 1 and 18.
So it is saying team A is coming at 1 and leaving at 18.
Then there is another team who is coming at 18 and leaving at 23.
Then there is another team that is coming at 15 and leaving at 29.
I'm just following the example that is given in interview with coming at 4 and leaving at 15 and 2, 11 and 5 and 13.
## [30:30]
So these are the different A.
Okay.
So now what happens is team A comes at 1.
So let me draw this entire timeline.
Okay.
So let's say team A comes at this one.
Okay.
And they are going to continue till 18.
So let me draw down all the timelines first.
1, 2, 4.
This is 2.
This is 4.
This is 5.
15.
11.
Let me write it down here.
## [31:00]
Then there is 13.
Then there is 15.
What else?
There is 18.
23.
24.
Anything else?
Okay.
Okay.
Okay.
So let's say team A.
Okay.
So let's say team A.
Okay.
Okay.
Okay.
Anything else I am missing?
18.
I think we are good.
Okay.
So I can go and delete this.
Okay.
Okay.
So now what happens is that one comes.
Okay.
Team A comes and they say okay.
We are going to do.
## [31:30]
We are going to come to this meeting room and book this till time 18.
Okay.
That is this one.
Right.
So they come at one and they know they would leave at 18.
Cool.
So now we know that okay.
At least we need one meeting room for sure.
Because otherwise we will A do its meetings.
Okay.
Okay.
Now B says that okay.
I will come at time 18.
Okay.
So when B comes.
So let's see.
It's a different dates.
We got different color.
So when B comes.
Okay.
Let me see the same color.
Because the number of colors will denote the number of meetings room.
Okay.
So now when B comes at time 18.
What can ideally happen is when B comes at 18.
## [32:00]
A is leaving.
Right.
So B can leverage this meeting room.
Right.
And till 23.
We don't require any extra meeting.
Right.
Because A is leaving at 18.
Again.
A is leaving at 18.
And B is coming at exactly the same time.
Right.
So B can get into that meeting room as A is leaving.
And they will continue till 23.
So now only that one meeting room that we have got.
We still surprise.
Okay.
Now C comes in at time 15.
Right.
I'm going by teams.
I'm not going by time.
I'm just going by the teams.
I'm just going by the input.
So now 15.
When C comes at 15.
Right.
## [32:30]
And it will leave till 24.
So the problem is.
That.
When it comes at this 15.
Right.
And we take a different color.
When it comes at 15.
And it's going to do its meeting till 24.
The problem is.
That at this time.
A is doing its meeting.
And we have only one meeting room.
So therefore we know.
Okay.
One meeting room won't suffice.
Because C is coming at 15.
And by that time.
A is using up the meeting room.
So therefore we definitely need another meeting room.
So now we have two meeting rooms.
Make sense.
Okay.
So C is done.
Right.
Now let's take a look at D.
When does D come?
Time 4.
And leaves at 15.
Right.
So now.
## [33:00]
One thing is for sure.
We have two meeting rooms.
One is the blue.
And one is the green.
So when D comes at time 4.
Right.
When D comes at time 4.
A is already using that one meeting room.
You can see this blue line.
It overlaps.
Right.
So A is already using that one meeting room.
Right.
The other meeting room.
We can give it to D.
Right.
So what will happen is.
A will come at 1.
Then at meeting room 1.
The blue meeting room.
Then D will come to the green meeting room.
And they will do its meeting till 15.
When D would leave the green meeting room.
The C will join this meeting room.
And will do its meeting till 24.
So far.
## [33:30]
Two meeting rooms are good enough.
So we are done with this as well.
Now we come for this.
2 and 11.
That is.
Let's say team E and team F.
Okay.
B, C, D, E, F.
Okay.
There is a problem.
E comes at 2.
E comes at 2.
And leaves at 11.
E comes at 2.
And leaves at 11.
So E comes at 2.
And it leaves at 11.
And it leaves at 11.
Right.
So now what is the problem.
The problem is.
That.
When E comes.
B was already having a meeting room.
I mean.
A was already in a meeting room.
So one meeting room is blocked.
Okay.
Now.
## [34:00]
That means.
That E needs.
A second meeting room.
Okay.
Second.
Yeah.
So A needs.
So when E comes.
One meeting room is blocked.
Right.
At time 2.
A is already doing meeting in one room.
So E needs another meeting room.
So let's say it takes.
The second meeting room.
We have two meeting rooms so far.
So now E takes the second meeting room.
That's fine.
But E is supposed to do the meeting till time 11.
Right.
So now.
When D comes.
At time 4.
He sees that both the meeting rooms are blocked.
Because he overlaps with A as well as E.
So he needs a third meeting room.
## [34:30]
So therefore.
We need another meeting room.
Right.
So now.
So far.
So far.
We have three meeting rooms.
Where A comes at 1.
Then E comes at 2.
And takes the second meeting room.
And D comes at 3.
And takes the third meeting room.
Because there are three overlaps right now.
Okay.
The three meetings that are going on.
At this point of time.
That is at 4.
Right.
Now at 11.
E leaves the meeting room.
At 11.
So we have one meeting room.
Which is empty.
That is the yellow one.
Then at 15.
D leaves.
And C immediately comes and takes it up.
So yeah.
D and C.
Right.
So D comes.
## [35:00]
And D comes and leaves the 15.
And C takes up the meeting room.
Second meeting room.
The green wall of meeting room.
And it continues till 24.
And A leaves are 18.
Which B comes and takes up.
Right.
So three meeting rooms.
So far is good.
Now we have another team that is coming at 5.
And that is.
And that is.
This place.
Right.
So F comes.
And F says I am going to run a meeting from 5 to 30.
So.
Again.
Let's run this problem once again.
A comes.
At 1.
E comes at 2.
And it says the meeting of A is still going on.
So it goes to the second meeting room.
So A goes to the first meeting room.
E goes to the second meeting room.
Then at 4.
## [35:30]
You have D.
Right.
And it says OK.
That both the two meeting rooms are blocked.
Because both of them are still having meetings.
Right.
And it goes to the third meeting room.
Right.
Now F comes.
F comes at time 5.
Okay.
F comes at time 5.
And at time 5.
Let's take a look at the scenario.
This meeting room is blocked.
Because A is having this meeting.
This meeting room is blocked.
Second meeting room is blocked.
Because D is having this meeting.
And this meeting room is also blocked.
Because E is having this meeting.
So all the three meeting rooms are blocked.
Right.
Because all these three meeting rooms are happening parallel.
So F needs a meeting room.
Right.
So therefore.
We need another meeting room.
## [36:00]
So we have to increase our answer to 4.
So that.
When F gets into the other meeting room.
So then the meetings can start.
So again to sum it up.
We need four meeting rooms.
Because we have done with all the inputs.
So just to sum it up.
What will happen is.
A will come at 1.
And will take the meeting room till 18.
Again.
At 2.
E will come.
And take the meeting room.
Sorry.
At time 2.
E will come.
And it will take the meeting room from 2 to 11.
Right.
Then your F will come.
Sorry.
Your D will come.
And take the meeting room from 4 to 15.
Right.
Then your F will come.
And take the fourth meeting room.
From 5 to 13.
Right.
## [36:30]
At 15.
So then that will be taken up by C.
Right.
And O and E will leave.
TK at 11 and 13.
That's fine.
When C comes.
It will take the room.
It can take.
Okay.
So when C comes.
What are the meeting rooms that are empty.
Right.
C has taken out of these three.
One meeting room.
So there are two meeting rooms.
So there are two meeting rooms.
And A also has left one meeting room.
So therefore there are three empty.
Three empty meeting rooms.
And A also has left one meeting room.
So therefore there are three empty.
Three empty meeting rooms.
So B like whoever this is coming.
I don't know.
So B can take any of these three meeting rooms.
And B can take any of these three meeting rooms.
And B can take any of these three meeting rooms.
And C has left it by the time it has come to 15.
So C can take any one of these meeting rooms.
But the consensus is that you don't need an extra meeting room.
Because now there are three meeting rooms.
And C comes.
Right.
## [37:00]
And when by the time B comes.
Right.
Like there are four meeting rooms.
So A has now.
So A has left this meeting room.
Right.
So now.
Okay.
So at this instance.
At this instance.
What are the meeting rooms that are empty?
C has taken out of these three.
One meeting room.
So there are two meeting.
Empty meeting rooms.
And A also has left one meeting room.
So therefore there are three empty.
Three empty meeting rooms.
So B.
Like whoever this is coming.
I don't know.
So B can take any of these three meeting rooms.
Which is empty.
And therefore we don't need.
Because there are like empty meeting rooms.
So it can take any one of those empty meeting rooms.
And they're good.
Like they don't need an extra meeting room.
To it is four.
Is the question clear?
## [37:30]
Is the question very clear?
Because this problem.
Is very important.
And people just change the words.
And you ask you this question.
The question is extremely important.
Because people just change the words.
And ask you this question.
And there are different variations to this question.
This comes under the interval problem section.
Let's take a poll.
Let's take a poll.
Let's take a poll.
## [38:00]
Let's take a poll.
Okay.
Let's take a poll.
Okay.
96 percent says things are clear.
Okay.
So now.
How would you approach this problem?
Approach this problem.
Okay.
So to approach this problem.
Basically what you need to understand is.
What is the brute force way of tackling this problem?
Okay.
The brute force way of tackling this problem is.
That you will come across.
Maybe.
Every interval.
Right.
And you will try to find the intersection points.
Within all other intervals.
And basically these are intervals.
Right.
There's a start and end.
That is basically.
Okay.
Is there an issue?
Has this creating stopped?
Okay.
Okay.
Let's take a poll.
Okay.
So now.
How would you approach this problem?
## [38:30]
Okay.
So to approach this problem.
Basically what you need to understand is.
That what is the brute force way of tackling this problem?
Okay.
The brute force way of tackling this problem is.
That you will come across.
Maybe.
Every interval.
Right.
And you will try to find the intersection points.
Within all other intervals.
And basically these are intervals.
Right.
There's a start and end.
That is basically.
Okay.
Is there an issue?
Okay.
Has this creating stopped?
Give me a second.
Give me one second.
Give me one second.
I think there was some issue with the iPad screen sharing.
## [39:00]
Hmm.
Okay.
I think there was some issue with the iPad screen sharing.
Hmm.
Okay.
So.
This is an interval.
Right.
This is nothing but an interval.
So what I'm trying to say is.
That the brute force way of solving it is.
What you would do.
Is basically.
You will just check the.
For each of these intervals.
Right.
What is the intersection?
What is the intersection?
What is the intersection?
What is the intersection with the other intervals?
Right.
And if you try to do that.
If you try to do that.
If you try to do that.
And if you try to do that.
And if you try to do that.
If you try to do that.
The complexity would be.
O of N square.
Right.
Which is not something you want.
Right.
## [39:30]
You want to do it.
This is an O of N type.
Right.
Or O of N log N type.
This is even better.
But you don't want to do it.
In O N square.
Right.
I mean.
Just try to understand.
Like what exactly.
How do you find this?
Like if you.
If I don't tell you the approach.
Just try to think.
Let me.
Let me.
Let me ask you this guy.
This question.
How would you solve this?
Yeah.
You are right.
Aditya.
You are given the thinking.
In the right direction.
The minimum number of conference room.
Required is determined by the.
Maximum number of overlapping meetings.
At any given point of time.
Exactly.
## [40:00]
This is a very nice catch.
Very good.
This is exactly.
The heart of the problem.
So the minimum number of meeting rooms.
That you need.
Is determined by the maximum number.
Of overlapping intervals.
So see.
If at a time.
There are four meetings.
That are going on.
So that means invariably.
You would need four meeting rooms.
Right.
Because what.
What will a team do.
When a team comes.
When a team comes.
To find a meeting room.
And at a particular instance of time.
And they see okay.
Gracias.
## [40:30]
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
## [41:00]
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
Gracias.
And if these meeting rooms are empty, then they can take any one of these meeting rooms
and this extra meeting room is not required.
Right?
This is the funder.
Right?
## [41:30]
So, how would you solve this?
How would you solve this?
Even if you want to come up with a brute force approach, you see such a problem, just want
to understand how would you solve this.
Find the frequency array at every hour in the max of the time.
Frequency array at every hour.
And then get you.
I mean, first of all, this is not hours, time, minutes, seconds.
Just think this as units of time.
Don't think in...
See, hours, minutes, seconds are units of time.
Right?
So, forget hours, minutes, and seconds.
Consider this 1 as a unit of time, 18 as a unit of time.
Right?
Let's say where the time is noted starting from 0 all the way to some integer.
Just like that.
Right?
Forget about hours, minutes, a second.
Treat this as intervals.
Basically treat these as intervals.
Time is just one of these units.
We'll try finding overlapping intervals at a time, at a time we need room for each other.
## [42:00]
How would you find these overlapping intervals?
How would you find...
How would you find...
What are the maximum number of overlapping meetings that is happening at this time?
What is the maximum number of overlapping intervals that is happening right now?
How would you figure that out?
Anyone?
Any idea?
How do you figure this out?
I can give you the solution, but I also want to understand how are you approaching this.
How will frequency array help?
How will frequency array help?
How will frequency array help?
Frequency array with prefix sum array of the frequency max and frequency sum...
What do you mean?
I mean...
How is going to prefix sum help you in this?
## [42:30]
And why do you need frequency array in the first place?
Is it really that important?
One thing you can do just for starters is...
Since you are talking so much about frequency array and all...
Just try to...
Like...
These are the timelines right?
This is the start and this is the end right?
So one thing you can do is...
When I was explaining you the approach what I did...
I sorted the timelines...
That's what I did right?
So if you can somehow sort the timelines...
## [43:00]
Like whatever timelines has been given to you...
Be it a start interval or an end interval...
Right?
Just sort the timelines...
Straight up...
So if you sort the timelines...
You will get an array like this...
Right?
And then you can like understand...
Okay...
We will go one timeline after another...
And we can check that...
Okay...
At one...
What are the events that are happening?
Then at time two...
What are the events that are happening?
And at time four...
What are the events that are happening?
And so on...
This is one way of understanding this...
But what we are trying to get at is...
We need to sort the intervals first...
Somehow...
That will help us...
Is that thing clear?
We need to have...
Like we need to...
## [43:30]
Instead of going...
Instead of going...
By the schedule...
Instead of going one by one...
By the schedule of each team...
Right?
We will...
We would start from the lowest...
We will start...
We will traverse along the intervals of time...
Right?
Along the increasing intervals of time...
And then each interval of time...
We will check that...
Is there any event?
Is there any team that is coming?
Or is there any team that is leaving?
Right?
So that's what we are trying to get at.
So how can we do that?
Right?
That's what we are trying to get at.
Right?
So...
This is a very, very interesting solution...
Very, very interesting solution.
So what we'll do is...
Right?
I will take this problem...
## [44:00]
Because it is a very complex problem...
I will try to make this easy for you.
So...
Let me...
First remove this...
All of this...
Let me take a...
And take a big reserve.
Okay?
Okay?
Yeah?
Cool.
Now...
So...
I am going to divide these timelines...
Into two parts.
One is the start interval...
And one is the end interval.
So...
## [44:30]
If I just sort the start intervals...
If I just...
Put the start intervals...
Right?
And one place...
So it is going to be...
1...
18...
15...
4...
2...
And 5...
Similarly, the end intervals...
18...
23...
24...
15...
15...
11...
And 13...
Right?
And then I am going to...
Sort the start and the end intervals...
Individually.
These are two separate areas...
That I am going to form...
And I am going to sort these...
Start areas...
And the end intervals...
Separately.
Because...
## [45:00]
I understand one thing...
That if I sort the intervals...
According to time...
To figure things out...
If I go according to the timelines...
Instead of going according to the schedules...
Of each team...
It will be easier...
Also when we are solving this example...
For understanding...
We are also doing the same...
Right?
We are trying to understand the timelines...
Okay...
At time 4...
That we will be able to figure out...
At time 4...
That these are the number of meetings...
That are already happening...
At time 4...
A is having a meeting...
Then D comes in...
E is already having a meeting...
So that would be able to...
It would be easier for us to visualize...
Right?
So we will sort...
1...
2...
4...
## [45:30]
5...
15...
Right?
Make sense?
Okay...
So now why are we sorting...
The starting and the ending?
Right?
The reason is fairly simple...
The reason we are sorting this is...
We want...
A...
We want to see...
That...
When are the teams coming?
Right?
One by one...
Sorted according to the...
Increasing interval of time...
Okay?
So when I sort this...
I know...
The first team...
The first team is coming at 1...
The second team is coming at 2...
The third team is coming at 4...
## [46:00]
And so on...
Right?
Similarly...
If I sort the end times...
I also know according to the...
Increasing intervals of time...
That when are these teams leaving...
One by one...
Right?
Because if I sort this...
This would be easier for me to visualize...
And come up with a logic...
Right?
It's that simple...
Okay?
So all the start times are being sorted...
I've like...
I've...
Segregated all the start times...
Into one array...
And I've segregated all the...
All the end times into another array...
Called the end array...
Right?
And I've sorted the individual...
Each of them...
Right?
Now...
Now...
Now what I'm going to do is...
I know...
That the minimum number of meeting rooms...
## [46:30]
Required is going to be...
I think Aditya had this answer...
The minimum number of meeting rooms...
Is going to be...
The maximum number of overlapping...
This is very important...
Maximum number of overlapping meetings...
Right?
That is happening...
At any given point of time...
This is exactly what we want to find...
What is the maximum number of overlapping meetings...
That is happening at a given point of time...
And this is exactly what we're going to find out.
So let me just come over here...
of overlapping this is very important maximum number of overlapping meetings right that is
happening at give any given point of time this is exactly what we want to find what is the maximum
number of overlapping meetings that is happening at a given point of time and this is exactly what
we're going to find out so let me just come over here and let me just write the start at the end
## [47:00]
right so what were the start the start where um 1 2 4 5 15 18 right sorted on sorted order the
sorting is just for make life easier for us 1 2 4 5 15 18 and 11 15 18 23 24 11 15 18 23 24 we
don't care about the order like uh it's i mean we don't care about the order right order as in like
we at this when we have like segregated and sorted it we don't know that which team is coming at
what time because that information is lost but if you want to show the information you can store it
but for this problem we don't need that we just need the minimum number of meeting rooms required
## [47:30]
that's it that's what we got and for that we need to find this that what is the maximum number of
overlapping meetings happening at a particular amount of time that's what okay now let's see
so now we are going to do like now this is a sorted array this is also sorted right so what we're
going to do is we are going to we are going to try merging these two sorted arrays and see how the
magic happens right just now we learned that how do we merge two sorted arrays right we're going to
do the same thing over here and we are going to see how the magic unfolds and helps us to find
the it helps us to give the answer right okay so i right points to the start array and j points to
## [48:00]
start it again these are two sorted arrays and we're trying to merge these two sorted arrays right and now
here and just understand how this is going to give us the answer so i is pointing at one and e is j is
pointing at eleven which one is lesser which one is lesser one is lesser and obviously start time is
going to be anywhere lesser than e right okay that means one comes here right so i'm going to basically
going to sort it uh sorting exactly is not required but let's keep our pointer here we don't need to
let's exactly sort these two arrays into one array that thing is not required so instead we will have
um few variables one of the variables being let's call it let's say uh let's call this variable a
## [48:30]
counter or this you can also call this as um
free meeting rooms here let's call this counter yeah let's call this meeting this is counter
okay it is a counter so now and also we are going to have our meeting rooms required like this is
actually going to be my answer okay meeting rooms required let's call this as answer we are going to
denote this by answer okay these are the two these are the two variables which we are going to use
right and this is going to be counter equals to zero right now this is also going to be answering
equals to zero right now what we're going to do is you're going to check hey hey if start of i
## [49:00]
if start of i
is less than end of
start of i is less than end of end of j then what we will do is we will do a i plus plus and a
counter plus plus and also okay you'll see what else you will do but what we're doing is okay if
start i is less than nj that means what that a meeting has started so that is why we are doing
## [49:30]
a counter plus plus we need one meeting again so therefore what is happening is i would be increased
right and i will now point to the second starting okay so now this means at this stage we know okay
there is one meeting which is already started right now and counter is equals to one and we'll do also
for answer is equals to max of the current answer that we have seen and the counter this answer is
basically the minimum number of meeting rooms required so at this stage answer also becomes one
right again at this stage there is one team that has come in right what does this denote when i has
## [50:00]
moved here that one team has come in right and the meeting has started so that team requires one meeting room
one and the counter is one right now i moves to that is the second start position now we are checking
that hey is 2 less than 11 that means what if 2 is less than 11 which is true in this case it means
that another meeting has started before the other meeting has ended does it make sense right because
if j is still pointing to the starting of the ending array that means no meeting has ended because if some
meeting was ended right so let's say this was let's let's say let's suppose this was 22 let's just assume that this
## [50:30]
was 22 what happened let's say this is 22. in that case 11 would have been lesser and in that case 11
would have come right so that would have meant key a meeting ended a meeting ended before this next
meeting is starting so in that case we could have freed up the meeting room and we can do we can do all
other things right but that is not the case right so that means that 2 is again less than 11 so which
means that okay so the counter needs to increase i mean the same logic the counter needs to increase
2 here and the counter has now become 2 that means that two parallel meetings going on and answer is
## [51:00]
also updated to 2 right is 4 less than 11 yes 4 is less than 11 so that means what that means again
it is going to follow this this this block that means that okay there are two meetings that are
already going on and n j is still j pointed n pointed still pointing to the first first that
means no meeting has ended yet right try to try to map try to map the code the logic with the reality
that's what i do right so no meeting has ended yet so that is why j is still pointing to the end
right and we have and we have gone to this third element of the start that means what the two
meetings have started but no meeting has ended right a third meeting has also come
the third meeting has also come come up right that means we are going to do another room
## [51:30]
right because it is again going to come here counter plus plus i plus plus and answer will also be
updated to 3 and now i will point to 15. now comes the interesting part now starter is sorry nj is less
than start i end j this 11 is less than 15. that means what this nj is less than start i that means what
it means uh this means a new meeting starts it means a meeting has ended before a meeting has
ended before our old meeting has ended before before a new one started this was about
## [52:00]
an another meeting has started before another meeting has already before any of the previous
meetings has ended a new meeting has started before any of the previous meetings are ended right and
this means that and a meeting up any of the previous one of the previous meetings that is going to end
before a new meeting is going to start that's what it is about in this case 11 this meeting whatever
was the first meeting that is going to end right this is going to end first before and then the next
meeting comes into picture and in this case what we'll do we'll free up one meeting the first one to definitely do j plus plus
because j keeps a track of the entire day we'll do a counter minus minus we'll do a counter minus minus
why because we're going to free up one meeting room right we're going to free up one meeting room
## [52:30]
right and what this counter does this counter does exactly this thing max number of overlapping meetings
so the value of the counter at any instant of time would exactly give you that what is the overlap right
now right here there were three overlaps that is why the counter increased now the counter is going
to decrease because one meeting has ended so now there is going to be two parallel meetings that is going on so
therefore the counter value would get reduced to two but hang on we need the maximum overlapping we need
the counter is the current overlapping but we need the maximum overlapping which is denoted by answer
so that is why whenever we are increasing the counter then only we will be updating our answer in this
## [53:00]
case we are decreasing the counter so there is no need to update the answer it will be a redundant line
right cool so therefore now i know i have to increase j and my counter is updated to
two okay cool so my j now points to 50. now again an interesting case my start of the next meeting
and the end of some of the any of the previous meeting is coinciding is coinciding in this case
what we will do see in the previous much so in the previous merging merge what we want to call it
merge of two sorry rd code we didn't have an equals to uh like if this if it is less we were doing this
## [53:30]
if it is greater than equals to we're just doing this right we didn't have anything of sorts where
we didn't have three conditions like we didn't have less than greater than equals to if it is less
or if it is greater than equals to or you could have also done like this as well like less than
equals to or greater this would have also given you the same answer right but here if you do this
it is not going to work it is not going to work why now again put this into reality again put this
into reality see at 15 at time 15 we know because at the end we are like sorting these two areas and
that means we're actually sorting going according to the increasing order of time right at 15 we know
## [54:00]
one meeting is ending and another meeting is starting right so what you ideally want does you want to be
greedy we want to say consider the scenario at 15 one team is coming out from a room and another team is
another team is waiting to enter any of the meeting rooms right so ideally what i would want is the
team the team that was coming out let them come out first and then we will go and enter that right so
that is the reason that is the very reason it is very important that we allow the meeting to end first
see if you would have allowed the meeting to this new meeting to start first before this has ended
## [54:30]
like if you had if you had process in this case where si is equals to equals to ej in in this case if you
would have processed this first you would have ended up increasing the counter right but this is not
required because this is not this is not a parallelization of meeting you want to do greedy and
what you want to do is else if nj is equals to equals to start i what i want to do is i want to
simply do an i plus plus and j plus not an i plus plus i want to simply do a uh j plus plus you can do an
i plus plus as well but let's consider a j plus plus that means that let that let that end meeting
## [55:00]
complete first right just a second okay is this game visible okay cool okay so what i'm trying
to say is key at time 15 there is a meeting starting and there's a meeting ending okay so
process increase the j increase the j to this right and at the same time also you have to increase
the i as well because you don't need to increase the counter over here or do anything over here
the counter will remain the same so what i'm trying to say is at this stage increase both and
## [55:30]
don't do anything with the counter because the overlapping other thing is not changing right
there is this point in time where one team is coming out and one team is entering that's it
it's that simple so the counter is getting balanced right the counter is getting neutralized one team
is coming out one team is coming in okay so one team is getting this position so therefore increase
both the counters and that will do the job similarly at 18 right now you're getting this this case right
again this case right so um just a second did i miss any case okay so let's say that one two four came in
## [56:00]
right and we are 11 15. so one two four did i miss any case it miss any uh i missed this one now that is why i'm saying
okay i mean i missed this interval five thirteen but i mean sure let's not get there so one two three four
five cool team so now i my j is here my i is here and my j is here right again the same case where one
## [56:30]
meeting is ending and another meeting is starting so we'll again utilize the counter and we will say hey
no need no need increase i and increase j right so now ideally what happens is we are out of start
and we are always going to run out of start first because we know start is always going to be less
than end i mean the maximum element of start is always going to be the sum of the elements at the
end that is pretty straightforward right so we know that we'll run this while i is less than start dot
length and once we know that okay we have exhausted the starts we have exhausted all the start
## [57:00]
intervals that means you have exhausted all the meetings so i know there are still two meetings
that is going to end right there are still two meetings that are going to end which we are in
process but we don't need to process that we don't need to process them because they will end on their
own there are no no no new meetings that are coming in right what we care we care when a new
meeting is coming in do we need a new meeting room or not so that is why once there's all this new
meeting and music all the start intervals having process we know that okay there are some
intervals the meetings are some meetings are going to end but there is no new meetings that are
going to come up right so therefore we can safely say that we will only run this thing
till i is less than start.nl so that we understand what are the new meetings that is coming in and at the end we will return the
## [57:30]
answer right so this counter variable basically keeps a track this counter variable basically
keeps a track of your maximum number of overlaps at a given instant of time and you use this answer
to find the maximum of this overlapping intervals is this thing clear the code is very simple there's
nothing there's nothing to code right it is very simple i'm not going to code this out you can try it
out yourself but is this thing clear i've given you the problem link
## [58:00]
out you can try it in and you can try it out you can try it out you can try it out you can try it out
wow 90% says things earlier which is good so you understood right how we used this merging like here
## [58:30]
this question didn't scream to us hey you have to use more sorting or you have to like merge to sorted
arrays or something like that but we used this concept of sorting to merged arrays into solving this
problem but when we were solving this problem we were not able to figure out now this is exactly
how we need to do it right uh which else if part else if part is basically saying okay if the end is
lesser than the start that means what that means the meeting is ending before right our new meeting is
## [59:00]
starting so in that case we free up the counter like this counter basically suggests that what are the
number of overlapping meetings that are happening what are the number of paralyzed meetings that are
happening so one meeting is coming off so therefore we are decreasing the counter and we are
decreasing the end variable the end pointer as simple as that right so yeah
clear okay so there is another very interesting question minimum number of platforms required
this is a very very famous question again same thing they would give you a start and they would
## [59:30]
end you a end so there are trains that are coming into the platforms there so there is the arrival here
in case of start and end there will be an arrival of trains and there are departure of trains right and
you know when a station train arrives in different platforms right so they will give you the arrival
and departure times so they would ask you that okay what are the minimum number of platforms required
so there also you need to find the number of overlapping trains that are coming at a different
instance of coming instant of time so all you got to do is you need to sort the arrival time
separately you need to sort the departure time separately and you need to sort these two merge
areas and while you're sorting these two areas all you got to do is you need to keep this counter
variable and you need to keep this answer variable just go to the problem once let me know that i mean i'm not going to
## [60:00]
i mean i'm not going to quote this out but let's let me know if i try to relate to this problem
minimum number of platforms required again or at a railway or a bus station just go to the
problem once it's exactly the same problem and you will see they have sorted the array they
have uh basically they've sorted here and uh maybe excuse they have segregated there
and they're sorted into two arrays arrays and they're available in the departure
and they just try to merge it and they have used these two counter variables and the and the answer
also let me give you the
## [60:30]
this is uh let's save this video there's also going to be a problem for this it is content all types of
patterns for interval problems this is like i picked only one pattern there can be multiple patterns
so this video is going to be helpful and let's take this as a sheet right so today if you open up
the sheet right you will see that we solved the type four there are six types of problems right type
six being the hardest don't try it yet right but we just solve the type four right where you basically
## [61:00]
separate out the end and we separate out the star and we sort them individually and then we merge them
so minimum number of platform required minimum meetings room required there is another problem
where you basically have to find the right and find the right interval right there also you do the same thing
okay so let's learn one more thing we have 20 minutes so let's learn a few important things
i get to the intervals this will help you to solve problems so let's say
that you have two intervals you can l1 and l2 okay so let's say you have an l1
## [61:30]
no not l1 what do you call it s1 so this is l1 this is the interval l1 and this is s1 and l1 like start
in it and then you have an interval l2 that is s2 and e2 okay so now you have to merge these two
intervals okay the problem is if you merge these two intervals so you would get an interval who's
starting is s1 and his ending is e2 right so this is case one right there can be another case where
## [62:00]
this is your interval your interval is this your interval is this s1 and e1 but your second interval
overlaps the second interval overlaps where basically what i'm trying to say is your s2 is less
than e1 right because your this l2 interval starts before the l1 interval ends right so in this case
so in this case your merged interval if you try to merge these two intervals you will have
s1 e2 previously were having also previously also having s1 e2 here you also are going to have s1 e2
right now there can be another case there can be another case where this is your interval l1 start
## [62:30]
of start 1 and e1 and there is another l2 which lies between these two intervals that means it starts
after your l1 right it starts after l1 but ends before your l2 ends so in this case the merge interval
will be basically s1 and e1 right because this is going to be most sucked in this interval itself
right now there can be another case in multiple cases right there can be another case where this
is your l1 s1 and e1 right and your l2 starts before your l1 just like this this is your s2 e2
## [63:00]
right and this is l2 so in this case you merge these two intervals right this will be s2 will
be the starting of the interval and the end to end one will be the end right because you are merging
these two intervals so this will be the start and this will be the end right another case can be
this is your l1 e1 right and this is your s2 e2 so in this case it will be s2 e1 also another case can
be this is your there can be multiple cases that's what i'm trying to show you this is l1 s1 e1 and
this time your entire l2 eats up the l1 right so in this case it is going to be s2 e2 which is going to
## [63:30]
be the entire merging of interval so there can be so many cases right and there will come a point in time
where you have to say okay what is the start and end of the two intervals let's say there are two
intervals right i need to merge these two intervals right so there's a formula for it right starting
this point of the merged interval is going to be minimum of s1 that means the start of l1 and the
start of l2 and the ending point and the ending point of the merge interval is going to be the max of
## [64:00]
end one of the first interval like the end of the first interval and the end of the second
interval this is a formula always remember it right similarly if you have to find that's the
intersection point in the two intervals like this is an interval and this interval the intersection
point is discussed the entire interval itself right let's consider this case the intersection
point is going to be this interval and this interval like this the s1 and e2 are the intersection
points right that is this interval is the intersection point for this this entire interval is the
intersection point right for this for these two intervals this part and this part is s2
## [64:30]
2 e1 they are the intersection points right so find the intersection point of two intervals
right that the start point is going to be uh max of s1 and s2 and endpoint is going to be the min of n1
and n2 okay okay so now to figure out uh this is going to be the start and it's going to be so
just the opposite of this right max of s start and min of n now one thing it might happen that there is no
intersection it might happen that there is no intersection at all in this case the start point
## [65:00]
is going to get greater than the end point so let's say this is s1 so let's say this is 3 5 just
to put things in perspective and this is let's say 8 10. so these two are not in non-overlapping right
so the star what is what is going to be the start point the start point is going to be the max of
3 and 8 so start point is going to be 8 and the end point sorry and end point is going to be
minimum of 5 and 10 is going to be 5 right so you see start point is greater than end point so that
means there is no intersection had there been an intersection this would have been that means
okay there is some intersection right and that in that case if you someone would have asked you to
## [65:30]
give you the intersection points you would return this start point again but before returning that
first check whether there is an intersection because that might happen there is no intersection at
all there is no overlapping so this formula would give you whether there is an inter overlapping
okay make sense yeah we are sorting cool these are very important concepts uh this will help you
so i would give another problem a lot of homeworks actually we'll see if we will solve some of the
problems in the next class or we'll start something new so there is another uh problem
merge solid intervals the problems that i just the the the topics that i taught you it basically uses
this it basically uses this this finding the intersection of two intervals and finding the
## [66:00]
merged points of the two intervals cool any doubt so far let us take a final poll
enjoy the class any doubts learning new things how are you feeling put it in chats we'll see i think also
you're getting homework you've got to see the first cool
## [66:30]
keep class a bit early i will try let me see
cool okay i think uh we have 10 minutes of time if we want to discuss any doubts we can otherwise we
can enter class i think we are done so uh basically um like i've given you a couple of homework so try to
put this merge sort i will give you the homework exactly try to first code the merge sort this is
important second is try to code the uh this problem uh the interview problem meeting rooms right and
## [67:00]
third try to code the minimum number of platforms required once you do two and three your concept
will get clear right and four is revise this concept these formulas which i taught you and then solve
this final this problem uh merge merge intervals right this problem this is this is going to be your
homework right so first try to code for the merge sort then solve the coding for the meeting rooms then
minimum number of platforms this will give you an idea of this pattern and then solve the
merge intervals problem if you do this you will have some clear understanding and then i've already
shared you the sheet uh this one this this video so you can go through it if you are interested
## [67:30]
further interested to solve more and more problems for the similar type right cool so any doubts any
questions yeah exactly you're right you have to keep on solving things that's why the homeworks have
been given right so i i mean i would highly suggest you to solve minimum number of problems because
that will give you confidence because these two are very similar type of problems so if you solve
this problem like you'll be able to solve the other problems so that would be beneficial to you right
## [68:00]
depends on you i mean this is a very subjective thing go up uh if you think if you are forgetting
anything just try to revise the concept you have enough time right between the sessions like our
sessions usually happen on wednesday so after wednesday you have a lot of time you have a weekend
till monday the next session so you have enough time right so try to like solve the question and
uh do as many questions as you can this depends on the audience uh if the audience is up for it i'm
happy to solve but again i feel that if you should like you should pick one classical question and
understand it very very well because if you understand that problem very well you will be
## [68:30]
able to solve the other problems very easily when we're going to solve dp we're going to see exactly
that we're going to cover mainly one question or two questions but using those two questions you
understand it really well you'll be able to solve all the other questions it's that easy dp is that easy
but yeah i will take that as a feedback and i will try to definitely incorporate that for the next session
anyway guys i think we are good uh being good to end the class here uh if you have any doubts we'll see uh if you have any doubts feel free to ping me on instagram
i will again ping uh like please my user id but again let me know that you are from harkirat squad
and also send me the question the specific question that you have only then i will be able to reply you
okay you will get that in the sheet so i share a youtube video right so in this youtube video you
## [69:00]
will get to go to the description and you will find the sheet or go to the youtube video that will
also help right so yeah cool okay guys in the next class we're going to uh i wish i think you
maybe didn't uh follow the right approach or maybe ping me up once again if you have specific
question only then please text otherwise you can just follow me up there when you have a question in mind then only text
otherwise just for an hi and hello it doesn't make sense because there are a lot of dms that i do see
on instagram right cool let's uh wrap it up we'll see the next class then and um next class uh we are
going to probably solve we'll see what we will do like you will uh you can give me a feedback whether
you want to continue on the merge uh much problems one more class on much problems or i think i will
## [69:30]
just run a poll on discord in the weekend and you'll see uh and i will see if i can come up with any
questions and you can continue with merge or we can go to the quicksort uh problems on quicksort
where we're going to actually leverage quick sorting algorithm to come up with the approach another homework
would be before the class go and learn quicksort okay that's it because we're going to leverage
quicksort and come up with those problems okay guys thank you good night stay safe have a nice weekend
please practice the problems we are going to see you in the next class good night guys bye if you have
any doubts feel free to reach out to me on instagram but don't just drop a hi okay cool in there bye
## [70:00]
you
## [70:30]
you
## [71:00]
you
## [71:30]
you
## [72:00]
you
## [72:30]
you
## [73:00]
you
## [73:30]
you
you
## [74:00]
you
you
## [74:30]
you
you
you
## [75:00]
you
you
you
you
## [75:30]
you
you
you
you
you
you
## [76:00]
you
you
you
you
you
you
## [76:30]
you
you
you
you
you
you
## [77:00]
you
you
you
you
you
you
## [77:30]
you
you
you
you
you
you
## [78:00]
you
you
you
you
you
you
## [78:30]
you
you
you
you
you
you
you
## [79:00]
you
you
you
you
you
you
## [79:30]
you
you
you
you
you
you
## [80:00]
you
you
you
you
you
## [80:30]
you
you
you
you
you
you
## [81:00]
you
you
you
you
you
## [81:30]
you
you
you
you
you
## [82:00]
you
you
you
you
you
## [82:30]
you
you
you
you
you
