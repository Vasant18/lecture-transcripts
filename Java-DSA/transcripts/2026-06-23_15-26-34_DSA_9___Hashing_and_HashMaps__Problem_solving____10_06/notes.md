# DSA 9 | Hashing and HashMaps (Problem solving) | 10/06

## [00:00]
Obrigado.
## [00:30]
Obrigado.
## [01:00]
Obrigado.
## [01:30]
Obrigado.
## [02:00]
Obrigado.
## [02:30]
Obrigado.
## [03:00]
Obrigado.
## [03:30]
Obrigado.
## [04:00]
And if you have not understood this problem, there is again a second chance to understand the problem.
Because these are very similar problems, right?
And you can expect any one of these problem patterns, right?
Indeed.
Okay.
So let's start.
So I hope my iPad screen is still here.
Cool.
So let's take a look at this question.
So what does this question say?
So you are given an array.
Okay.
You are given an integer array.
And let's say that an integer array can be 1, minus 1, 5, minus 2, and 3.
Okay.
So this is an array that you're given.
And along with that, you are given a value that is k.
So in this case, let's say k is equal to 3.
Okay.
Now, what you will do is you have to find the maximum length, the maximum length of the
## [04:30]
subarray, where the sum of that subarray is equals to k, right?
So if you see, so in this case, let's say your subarray would be 1, minus 1, 5, and minus
2.
So if you sum of this subarray, it would be 1, minus 1, 0, 5, and minus 2.
So you see, this value is the sum of this.
The sum of this will be equals to 3, right?
Then there is another subarray, let's say 1, minus 1, and 3.
## [05:00]
This also sums up to 3, right?
But we won't take this subarray because this is the one having the, this is of 3-length
subarray, this is of 4-length subarray.
So we will return this subarray.
So the answer would be, the output of this would be 4.
Okay.
This could have also been in subarray, but again, this is neglected because the length of
this subarray is 1.
Let us take another example.
Let's say minus 2, minus 1, 2, and 1.
So here, k equals to 1.
So what are the subarrays whose sum is equals to 1?
1 is this 1.
Another can be 1, minus 1.
Another can be 2, minus 1.
What else?
Another can be 2, minus 2, and 1, right?
So these are all the subarrays that sum up to 1.
Okay.
Wait.
## [05:30]
One thing.
Did I miss it?
Minus 2, minus 1, 2, and 1, right?
Okay.
Yeah.
So this is one subarray.
This is okay.
This is not a subarray, right?
1, minus 1 is equal to 0.
So this subarray is not, sorry.
This is my bad.
This subarray is equal to 0.
So this should not be considered because this sum is equal to 0.
So this subarray is not considered.
Then we have a subarray 2, minus 1 that also, okay.
Again, another mistake I made.
This is also not a subarray, right?
2, minus 1 is also not a subarray because what does the subarray say?
The subarray says the element should be contiguous.
That means the element should be one after the another, right?
So 1 is definitely one value.
## [06:00]
And this is also not an answer.
Sorry.
I can confuse myself only.
Okay.
So let us take a click again.
So 1 is definitely a subarray that can be formed.
Minus 2, minus 1, no.
Minus 1, 2 is a subarray that can be formed, right?
So yeah, these are the two subarrays that are good as possible.
And this would be the answer because this is a subarray whose length is greater than this
subarray.
Hence, the output of this would be 2.
Similarly, for this, 1, minus 1.
And so this was the array, right?
1, minus 1, 5, minus 2, 3.
So let us again take a look at the subarrays that are possible.
Let me reiterate to this once again because I messed it up a bit myself.
Sorry about that.
## [06:30]
Yeah.
So this was one subarray where 1, minus 1, 5, and minus 2, right?
Were there any other subarrays that are possible?
Yeah.
3 was one subarray, but we would ignore it because this is of length 1, but we have already found
a subarray of length 4.
5, minus 2, 3.
This is not 1, minus 1, 5.
Yeah, I think these are the two subarrays possible if I'm not wrong.
Yeah, another one I think is 5, minus 2.
5, minus 2.
This also sums up to 3, but this also we will ignore it, right?
And subarray, we all know, is basically an array, which is basically a part of the array, right?
This is basically a part of the array where the elements are contagious.
So is the question clear?
Let's take a quick poll.
Is the question clear?
## [07:00]
If this is not clear, you can go to this.
I will also give you the 325.
This is the lead code problem number, 325.
If this is not clear, you can go to the question, but I think 82% is clear.
So, I mean, 80% people are clear, so we will continue with the class.
So, okay.
So, today we will learn something.
I mean, already we have done something.
I mean, we have already done this, but still, I haven't put any nomenclature to it.
So, this is basically what you call a prefix sum.
So, what is a prefix sum?
The concept is very simple.
What you do is, let's say you have an array.
So, let's say this is the array.
1, minus 1, 5, and let's say 2.
## [07:30]
So, prefix sum is basically another array where you store the sum, the cumulative sum at each index.
What do I mean by that?
So, the cumulative sum at this index is 1.
The cumulative sum at this index is 0.
The cumulative sum at this index is 5.
And the cumulative sum at this index is 7.
Let us take another example.
Let's say the array looks like this.
2, 3, 5, 7, 0.
Okay.
This is one array.
This is the main array.
So, a prefix sum.
So, a prefix sum array would basically be.
So, this is 2.
Then 2 plus 3, that is 5.
Then 5 plus 5 is 10.
So, 10 plus 7 is 17.
And this is also 17.
Right.
Now, for example, why this prefix sum is important?
Why this prefix sum concept is important?
## [08:00]
This is because, let's say, that you are asked to find the sum of.
Let's say, you are asked to find the sum between index 1, 2, 3.
That means from this to this.
Okay.
So, what you will do is, you would, so, without this prefix sum, how would you do this?
Without this prefix sum, how would you do this?
So, let's say this is the original array.
Let me write this array again.
2, 3, 5, 7, 0.
Okay.
Yeah.
Okay.
So, if it's a lead code problem, don't worry about it.
I have already explained the problem.
What you can do is, you can search the problem.
Like, this problem is basically maximum.
This is the problem.
So, you can search the problem and you can get it in any other platform.
Okay.
## [08:30]
You will get the problem statement at least.
So, it's not going to be.
Yeah.
So, basically, this is the original array.
So, now, if someone comes and tells you, okay, find me the sum between index 1 and 3.
So, basically, what you will do is, you will go to this index and you will start a fall loop
where you will run a fall loop from calculating the sum from this element to this element.
Okay.
Done.
Now, let's just, again, if someone comes and tells you, okay, now find me the index between,
sum between index 2 and 4.
So, again, you will start a fall loop from this index and you will run a loop till this
and you will calculate the sum.
Right.
So, in this way, I can come and I can ask you repetitive questions that, okay, calculate the, you know,
calculate, give me the sum between this index and this index.
## [09:00]
So, the question is, the question is, I have an array, right, and give me the, give me the sum,
give me the sum between index A to index B, right, and so, so, this is one question that I'm asking
and there can be multiple questions, right.
So, we call this question queries.
In programming terms, we call this queries and there can be multiple queries, right,
and let's say this array size is huge, like this array size is 10 to the power of n, okay.
So, now, let us try to understand that for each query, for each query, to calculate the sum,
what is the time complexity?
The time complexity is obviously O of n, right, that is n is the length of the array
because in the worst case, what can happen is, I can ask you to find the sum between zero
## [09:30]
to the length of the array, right.
So, in that case, you have to traverse the entire array.
So, the worst case complexity for each query is O of n, where n is the length of the array.
Now, if I have Q queries, if I have Q queries, this would be O of n into k, right.
So, for every query, you will have O of n into k.
Now, we need to do some, can we optimize this?
Let's say for every query, we have to ensure that we don't have to perform O of n optimization.
And the answer to this is using this prefix sum approach.
So, how does this prefix sum help?
So, let me write, so this is the array, let me write down the array again.
2, 3, 5, 7, 0.
And that's the prefix sum for this is 2, 5, 10, 17, 17, right.
## [10:00]
Now, let's say I have pre-computed this.
I have pre-computed this before getting into the, before getting into answering any queries.
I have pre-computed this value.
So, this would be O of n for calculating this prefix sum.
Very, very simple because I have to, because I have to traverse the array and calculate the sum
and put the sum in the individual index, right.
So, this is done in O of n.
Now, for each query, for each query, let us try to, using this prefix sum, let us try to understand the time complexity.
Before that, let us see how can we calculate, okay.
So, what we will do is, what we will do is, let's say, now we are asked to find the sum between 1 and 3.
That means, from here to here, right.
## [10:30]
So, what we will do is, this would be, the answer for this would be, prefix of 3 minus prefix of 0, right.
That means, that whatever sum, whatever sum you have gone, till here, that is the third index, that is the last index,
this from here, minus, just subtract, whatever sum you have got till here, right.
So, this would be 15.
Now, if you calculate that, 3 plus 5, 8 plus 7, 15.
So, what are we ideally doing is, we are saying, key, if I have to calculate the sum between range of A to B,
I would simply do pre of B, that is, prefix of B, minus prefix of A minus 1.
In other words, what I am saying is, whatever sum, whatever cumulative sum you have got till this index,
## [11:00]
whatever cumulative sum you have got till this index, if you just subtract the cumulative sum that you have got till this index,
that is, if I have to calculate from A, so just subtract whatever sum I have got just before A, just the index before A,
and that will give us the prefix sum between A to B.
Think about it, it's very simple, it's very simple, there's nothing much to explain here.
So, again, there's a very specific formula.
So, pre of, if you have to find the sum between index A to B, it will simply come down to pre of B minus pre of A minus 1.
Yes, we will have a simple boundary check.
Let's say, if you have to find the sum between 0 to 5, in that case, your A minus 1 to minus 1,
## [11:30]
so that will be index out of bounds.
So, this formula, just to handle this boundary condition, this will be pre of B minus,
we will check that if A is equal to 0, in that case, I don't need to subtract anything because we are starting right from the start.
So, in that case, you will only subtract 0, that means we won't subtract anything else, it will be pre of A minus 1.
And in this way, since now, it is for every query, so for every query, we are going to do this,
and this is going to be a constant operation.
So, our time complexity for every query comes down to O of 1, that is constant.
So, now, our total time complexity comes out to be O of N, here the total time complexity was coming out to be O of N into Q, here the total complexity, irrespective of the number of, like, I mean, here the total time complexity, irrespective of the number of Q, whichever is the maximum, right?
## [12:00]
So, is this clear, like, basically, in a nutshell, what we did, using the help, with the help of this prefix sum, what we did was, that for answering every query, we are taking now constant time by doing some pre-computation with the help of this prefix sum.
That means we are not, for every query, we are not going to calculate the sum between each range.
What we are doing, we are simply calculating the sum beforehand, we are storing that in a prefix sum, and then we are using this very simple formula, pre of, sum of A and B is basically P of B minus P of A minus 1.
That is, this is a very simple approach, right?
## [12:30]
Is this thing clear, let's take a quick poll, is prefix sum concept clear?
If it is not clear, please put it down in chat, then what part is not clear?
Almost touching 80.
Okay, I will just quickly recap, okay?
Maybe with some examples, it would be better, right?
Let me recap with some few examples, okay?
Yeah, yeah, I will, I will recap with a few examples, okay?
So, the formula says, that if I have to sum, so the question is clear, right?
I hope the question is clear.
If I have to find the sum from an index, that's in A to B, my formula is pre of B minus,
## [13:00]
pre of A minus 1.
This is the formula, right?
But just, just for the array index of bounds exception, right?
I am saying, before doing this, before just directly doing, because what if the A is equals
to 0?
And if A is equals to 0, then this will be, then we would be accessing pre of minus 1, which
would give us array index of bounds exception.
So, just to handle that one H case, we are writing this formula as sum of AB is equals to
pre of B, right?
Minus, if A is equals to equals to 0, in that case, we won't be summing, we won't be subtracting
## [13:30]
anything, that means you would be subtracting 0, else, this is a ternary operator, I hope
you understand.
So, basically, the formula is this only, that to find the sum between A and B, do this,
P of B minus P of A minus 1, but if it, only if A is equals to 0, in that case, just
omit this part and don't subtract anything.
So, this is basically, this is basically what translates here, programming theory, okay?
Now, let me take a few examples.
Now, let me take an array.
The original array is 2, 3, 5, 8, 13, 12, 6, 1, okay?
This is the array.
Now, let me calculate the prefix sum for it.
So, this is 2, 2 plus 3 is 5, 5 plus 5 is 10, 10 plus 8 is 18, I'm just doing a cumulative
## [14:00]
summation, okay?
18 plus 13 is 31, 31 plus 12 is 43, 43 plus 6 is 49, 49 plus 1 is 50, right?
So, I've done a pre-computation and this will take O of N, okay?
Now, there are two queries where the first query tells me to find the answer between 1 and
5, okay?
So, let me also write the indices, 0, 1, 2, 3, 4, 5, 6, 7, okay?
So, now, I've been asked to find from this index to this index, right?
So, if I have to find it manually, what I would do?
I would keep on, like, adding the elements in that array, that is 3 plus 5 plus 8 plus
## [14:30]
8 plus 13 plus 12, so that will give me 3 plus 5, 8, 16, 69, 20, sorry, 8, 16, 29,
41, right?
And this would take me O of N time, in the worst case, right?
If I have to sum up the entire array.
Now, instead of doing this, instead of summing up the entire thing, let me use this formula,
let me use this formula, that is pre of V minus pre of A minus 1.
But before doing that, let me check, is A equals to 0?
No, A is equal to 0, A is not equal to 0, then I can safely go and use this formula.
So, therefore, pre of 5 minus, what is A is 1, so pre of A minus 1, that is pre of 0.
Now, what is pre of 5?
Pre of 5 is 43, so 43 minus, what is pre of 0?
## [15:00]
Pre of 0 is 2, so that gives me 41.
Make sense?
So, we get the same answer, but we got this in O of 1 with the help of the prefixer.
Let me take another example, let me take this example, 0, 2.
Let's say, let me now take the example of the entire sum of the array, right?
So, 0 to 7 index.
So, in that case, it is pre of B, that is pre of 7, pre of 7 minus.
Here A is equal to 0, that means, if we do this, we are going to run into an exception,
so, therefore, we will subtract only 0, so pre of 7 minus 0, so that means 50, right?
Which is pretty much straightforward, because here we are asking for the entire sum of the array.
If we are asking for the entire sum of the array, then, so, we should not subtract anything,
## [15:30]
right?
Because we should take this, because this pre of N, so, just try to understand this,
pre of length minus 1 basically stores your sum of the entire array.
Make sense?
Pre of, let's say, any particular index, let's say pre of I, what does this denote?
This denote sum of the array till index I.
So, for example, let's say, if I pick any one of these indexes, let's say, I pick this
index 3, and this is 18.
This ideally means that pre of 3, pre of 3 stores some of the elements till index 3.
## [16:00]
That is exactly what it is, right?
So, if you see 2 plus 3 plus 5, 10, 18, right?
So, that is what it is stored here.
So, understand this, pre of I, this is very important, pre of I basically stores the sum
of the array till the index I.
So, what I am saying is, if I have to find, if I have to find the sum,
between A to B, what I would do is, I would say, okay, give me the sum, give me the sum
till index B, and from there, from there, subtract, subtract the sum that you have found till A
minus 1.
That will give me the sum between A and B, right?
Again, think about this.
You have to find the sum between index A to index B.
So, what I am saying is, give me the sum till index B.
That is the upper bound, right?
Give me the sum till index B, and from there, subtract the sum that you have found till A
## [16:30]
minus 1.
So, that will give you the sum between A to B.
So, this is like, this is, let's say, from here, this is B, this is A, this is A minus
1, right?
I am trying to find out the sum between this and this.
So, what I am saying, you have the sum till here, that is free of B, right?
You have the sum till here, that is free of A, yeah, that is free of A, okay, now, this
way we will get confused.
Let me say, let me say that you have the sum till here, that is, from here, that is free
of B, also, you have the sum till here, right?
That is free of A minus 1.
So, if I, if I, from here, from here, if I subtract this part, I would get this part,
## [17:00]
again, with me, I think, I couldn't draw it, well, I am a very bad drawer, by the way.
This is A, B, this is A minus 1.
So, basically, this is saying, that I have the, this part, right?
From there, if I subtract this part, this will give me this part, and what is this part?
This part is free of A minus 1, and this entire part is free of B.
Now, does it make sense?
Is this concept clear?
Let's take a quick poll.
I hope this will be clear.
But this was a very important concept.
## [17:30]
Cool.
So, now, we understood the concept of prefix sum, and we are going to use it a lot, okay?
We are going to use it a lot.
Now, let us come back to the original question.
What was the original question?
The original question was that we have to find the, so there is an array, and we have to
find the maximum length of the subarray, where sum of that subarray equals K, okay?
So, I hope the question is clear, right?
Where we saw one use case, that when we saw an example, this is the array, and we want
to find, let's say, the value of sum is equal to 3.
So, we have to find a subarray, where sum is equal to 3.
So, we saw that one of the subarrays being, sorry, this is the original array.
## [18:00]
This was the original array, and we wanted to find a subarray, whose sum was equal to
3.
So, one of the subarrays being 3.
So, this was one potential answer, could have been one potential answer.
This could have been also one potential answer, 5 power minus 2.
But then we figured out, no, we have even better answer, that is, this subarray, and since
its length is 4, so we'll return the 4.
So, we'll basically return the length of the maximum subarray, whose sum is equal to K,
okay?
Let me see how we can solve this.
So, let me again copy the, here, 1 minus 1, 5, 6, 2, 3, yeah, okay, cool.
So, here, like, I will go to the approach directly, because it is pretty straightforward, and especially
## [18:30]
if you understood the contiguous subarray problem, this would be helpful.
Okay, so, first, let's try to understand how are we coming up with this intuition, like,
I mean, telling you the approach is one thing, but how are we coming up with this intuition
is another thing, right?
So, see, here the question says that you have to find the maximum length.
So, this is one hint, maximum length, subarray, sum, right?
So, now I understand, okay, there is a subarray, there is a sum, right?
So, whenever there is a subarray and there is a sum, I can think of a prefix array concept,
## [19:00]
right?
Because if you were looking at this prefix, if you were trying, when we were trying to find
out the sum between A to B, what we were doing?
We were ideally trying to find a sum of a particular subarray, because this A and B, if I, like,
let's say there was this large array, right, and I was saying to find me the sum between
A to B, this is essentially a subarray, right?
So, one thing I understood the prefix sum is used in subarray, so here I have a subarray
and I have a sum, so I can now think in the direction of prefix sum, right?
This is approach, this is like, I am just trying to give you a built-in intuition over here.
You okay, chalo, I have to find out the subarray sum, right?
This problem deals with the subarray sum, so prefix sum might be involved over it, right?
Now we will see how it will help us.
## [19:30]
So, I have this array, right?
So, let's say, we can write it in a proper way, 1, minus 1, 5, minus 2, and 3.
And let us say, here, we are just building the prefix sum for this, okay?
So, 1, 0, 5, 3, and 6, okay?
Now, we are being asked to find the subarray whose sum is equal to a specific value, okay?
Again, we are being asked to find a subarray whose sum is equal to a specific value, let's
say, k, right?
## [20:00]
Now, what can we do over here in order to find that is, when we are doing this cumulative
sum, cumulative sum, let me delete this again, let me delete this again, and let us say,
when we are calculating this prefix sum, let's say, that we calculated for 1 over here, right?
Then we calculated 0, because 1 minus 1 is 0, right?
So, when we are calculating the prefix sum, that means, let's say, the prefix sum is something,
okay?
This is the prefix sum that we have calculated so far, okay?
And we know, let's say, we need to add some value, let's say, x, to make it k.
## [20:30]
This is the required sum.
This is our required sum.
k is our required sum.
Okay, again, we are calculating the prefix sum on the O one by one, and for each step,
let's say, we know that, okay, we have this prefix sum, okay?
And I need to add some value to it, so that it becomes a required sum.
Again, refer to the similar last question that we solved.
Here, this parameter I know, this value I know, this is also unknown, because this is an
input to the question, k is an input to the question.
So, this is the unknown.
So, this x is the unknown.
So, here, let's say, I have this prefix value for one, which I have found, okay?
So, prefix sum is one, and for the first index, forget about the rest of the indexes, I will
## [21:00]
have to delete the other indexes for now, okay?
So, for example, for the first index, I have got prefix sum as one, and I know that, what
do I need to find?
I need to find, I need to make this sum three, because I know my value of k is provided as
three, right?
Now, what I'm going to do is, so, I need this x.
This x is the unknown, because prefix sum is known to me, required sum is known to me.
So, I need to calculate this value of x, and how would I calculate this value of x?
x will be three minus one.
In other words, I can say this x is equal to my required sum minus prefix sum, right?
So, what does this x denote?
## [21:30]
This x denote the extra value, extra value that I need to add, to make this equals to
my required sum.
In other words, I can also think like this.
I can also think like this, let's say, so, this is one concept, right?
This is one way of thinking about it.
We can also think it like this, that this x is basically the required sum, the required
sum minus the prefix sum that we have got so far.
Let us try to understand this.
For example, we have one, here we have one, and now we know that we have to make this sum
## [22:00]
as two, right?
We need to require some two, so, think in this direction, think in this direction, that to
get this required sum, I've already got this prefix sum, and this is the sum that I need.
What is the value, what is the value that I should subtract?
What is the value I should, here I was saying that, what is the value that I should add,
right?
We can also think it like this, that what is the value, what is the value I should subtract
so that I get this value, right?
Here, so, let's say, prefix sum minus x is equals to k, okay?
## [22:30]
Forget about this.
This, I just told you to give you a, introduce you, but just not forget everything about this.
Just focus on whatever I'm saying right now, okay?
Just focus on the equation right now.
I just deleted this because it might have confused it.
What I'm saying is, there is a prefix sum, right?
And, and this is this x, okay?
And k is the required sum, so, this is my required sum, this is the prefix sum, okay?
## [23:00]
This is, this is something I know, this is something I know, this is my unknown.
So, what I'm trying to say is, what should be that value that I should subtract from the
prefix sum so that I get my required sum?
So, that x is, x is, what should be that value that I should subtract, subtract from my prefix
sum so that I get my required sum that is k, okay?
## [23:30]
And this is very straightforward from this equation, prefix sum minus k is equals to x.
So, I know that in order to get the value that I should subtract from my prefix sum to get
my required sum, that should be prefix sum minus k.
This is, I think, this I have established, right?
Now, let us go back to here and see, okay, now let us try to be, like, let us try to apply
this concept in the main problem.
Now, things will start getting clear.
Let's have one.
So, the prefix sum so far is one.
And I have to make it, I have to make it, what is the required sum?
3 is the required sum, right?
## [24:00]
3 is the required sum.
What was the question?
3, no?
3, right.
So, 3 is the required sum.
So, what is the value I should subtract to make it equal to 3?
So, that should be, let's get on this, based on this formula, prefix sum is 1, right?
And required sum is 3.
So, prefix sum 1 minus 3, that is minus 2, right?
So, we need a minus 2 to subtract it, right?
We need a minus 2, right?
We need a minus 2, so that, so we basically need a minus 2, right?
So, we need a minus 2, that will give us, so if we do 1 minus or minus 2, that will give
us 3, right?
Okay.
## [24:30]
Now, the question is, where would we subtract this minus 2 from?
The minus 2 has to exist in the prefix array, right?
So, that we can subtract it, you know?
Because, again, there we were doing P of B minus P of A minus 1.
So, that was helping us to find the subarray between A to B.
On those lines, what I'm trying to say is, I have this prefix sum.
This is the prefix sum, let's say, that I've calculated so far.
And I want to subtract this minus 2 somewhere that minus 2 should exist in some index before.
So, if I subtract it, I get it right.
What I'm trying to say is, what I'm trying to say is, let's say that this is the prefix
## [25:00]
sum I've already calculated.
This is my prefix sum I've already calculated, okay?
And let's say this is, so far, this is 1.
And let's say somewhere over here, I had a prefix sum of minus 2.
So, I now know that if I subtract, if I subtract this part, now, if I subtract minus 2, what
does it mean?
It means that I'm subtracting this entire subarray.
So, now if I, so this is my whole subarray that I've calculated the prefix sum for.
And if I, if I subtract this entire subarray, then I get this subarray, and this subarray
will have some 3, right?
Because, very simple, this 1, this 1 is the prefix sum from here to here, right?
## [25:30]
And then, I know that I need to find a minus 2 somewhere in that prefix sum, which has been
encountered previously.
That would mean that if I find a minus 2, let's say I find a minus 2 somewhere around here,
and if I subtract this minus 2, that means I am ideally subtracting the prefix sum of
this entire whole part.
So, that would give me a subarray of this part, right?
And this subarray would have a sum equals to 3, because 1, minus or minus 2, you see, I'm
very confident that then this, this sum will, this sum will always be equals to 3.
Let us take an example.
We will get, this will get clear.
So, here, in this prefix sum, do we have a minus 2?
No.
## [26:00]
We haven't seen a minus 2 yet.
Forget about it.
We move on, right?
Now, 1 minus 1 is 0, okay?
So, let me delete this.
Let me delete this, and now let me ask this question, that let me now take this formula,
okay?
Again, let me take this formula.
What is the formula?
Let me write down the formula on top, that x is equal to prefix sum minus k.
So, x equals to prefix sum minus k.
So, k is 3.
What is the prefix sum?
The prefix sum is 0.
So, 0 minus, prefix sum is 0, 0 minus 3, minus 3.
Have we seen a minus 3 anywhere in this prefix sum yet?
No.
We haven't seen, because there's only 1, right?
So, we move on.
And now, this is 5.
## [26:30]
This is 5.
So, now, what is the prefix sum?
Prefix sum is 5, okay?
And what is k?
K is 3.
So, we need a 2.
We need a 2 to subtract it.
We need a 2, basically, in the prefix sum, so that we can subtract it, right?
And that the remaining sub attribute that we left with will give us the answer.
Will give us the answer in the sense that we have the sum equals to k.
So, that can be a potential answer.
But do we have a 2?
No, we don't have a 2 in this prefix sum.
Forget about it.
So, now, 5 minus 2.
5 minus 2 is what?
So, okay.
So, now, we have the prefix sum, 5 minus 2, that is 3, okay?
Now, again, coming back to this formula, prefix sum is 3, k is 3.
That means we need to find a 0.
## [27:00]
Do we have a 0?
Yes.
Yes.
We have a 0.
That means what?
That means that this is, if you subtract this part, if you subtract this part, right?
We need to find the index of 0.
That's different.
Like, where was 0 found?
So, if you subtract this part, we are sure that this sub array will have index.
We'll have, sorry, we'll have a sum equals to 3 and we'll calculate that.
It's very similar to this concept.
Very similar to this concept.
We know b.
We know that exactly what we have to subtract so that we get this value, k, right?
So, in the first problem, in the very first prefix sum problem, what we are doing is, we knew
## [27:30]
this, we knew this, we are trying to find out this, right?
Here, we are saying we know this, we know this, we have to find out this, right?
So, now, we are saying, I know if I find, if I have a certain value, x, right?
If I can find a certain value, x, I have this p of b, it will always give me this k, right?
So, that's what I'm doing, trying to find.
So, let's say I have this.
I know that I have to find a 0.
If I find a 0, if it exists, I calculate the index, right?
And I know if I, so now, that means what?
If I remove this, if I remove this from the answer, I would be left with this sub-array
and that will give me the required sum, right?
And I calculate the length, right?
## [28:00]
Somewhere down the line, let's say I need to store the index of this prefix sum with the
particular index and a map can help me do that, right?
So, let's say I have seen this 0 before, okay?
Now, let me move on and let's say 3 plus 3, 6, 6 minus 3.
6 minus 3, in this case, 3 and 3.
Have you seen the 3 before?
Yeah, we have seen the 3 before.
So, if we subtract that, this just one sub-array will be, will give us the sum 3.
Again, that is pretty straightforward, right?
Okay, so, what are we trying to do is, we are trying to say, okay, we have to maintain
a map where the map will contain the prefix sum and its corresponding index.
## [28:30]
This is going to be very important.
And for every prefix sum, we are going to ask this map, hey, have you seen this prefix sum
before?
For example, again, I have calculated a prefix sum, right?
And I know I have to subtract a certain value x that will be equal to the given target k.
So, this is known, this is known.
So, then x, therefore, will be prefix sum minus k.
So, I would ask my map, hey, do you know this x?
Do you have this x with you?
Have you seen this x already before, right?
Because the map would help that to find, we have already seen in the previous classes.
So, do you have this x already?
If, yes, give me the index.
And once you give me that index, once your map gives you that index, so what you're going
## [29:00]
to do is your current i, your current i minus that index would give you the length of that
sub-array and length of the sub-array that equals to that particular sum k, right?
One thing we also saw in the previous class that once you have found the particular sum,
let's say here, for example, let's say, let me again take this example, okay?
1 minus 1, 5 minus 2, 3.
1 minus 1, 5 minus 2, and 3.
This was the example, right?
Now, initially, initially, your map would contain, before even starting, before even starting
## [29:30]
this entire process, before even starting this entire calculation of prefix sum, in the
map, we should enter something like 0, minus 1, because initially the prefix sum is 0, right?
Even in the last class we did this, even in the last problem we did this, if you remember,
for that consecutive 0's problem, where we inserted a 0 with this index minus 1.
Here also we'll do the same, because initially the prefix sum is 0, right?
So, this 0 should also be in the map, because let's say if I come across, we will come
across very soon, right?
In this example only, right?
Where we would, where we need to, where we need to subtract 0 only, right?
So, therefore, 0 should be present there in the map.
So, that is why we are pre-inserting a value of 0 minus 1 in the map, right?
## [30:00]
So, now, let us start the computation for the prefix sum.
So, this is 1, okay?
So, my 1 is 1, right?
So, now I am saying, okay, do we have a minus 2 in the map?
Do we have a minus 2 in the map?
No, we don't have a minus 2 in the map.
So, just continue.
Don't do anything.
So, this is 1 minus 1 is 0.
This is the prefix sum.
Now, 5, okay?
So, now let me ask the map.
Do you have a 5 minus 3 is equal to 2 in the map?
Okay, also, one thing, okay, another thing which we missed.
Let me go back again.
Let me go back to here, okay?
Let me start again.
## [30:30]
So, let me start again, right?
So, let's say I inserted 0, that is prefix sum 0, right?
With the map, and its index is minus 1, because obviously, index is minus 1, because I haven't
started calculating the prefix sum yet, right?
So, this is my prefix sum.
This is my prefix sum, and this is my index, okay?
Now, let me write in a better way, so that you understand it.
Let me do it properly.
So, let's say here I maintain the map.
Initially, it is, this is the index, and this is the prefix sum, okay?
## [31:00]
So, this is initially 0 minus 1, okay?
This is my array, and this is my prefix sum.
Now, I am starting the computation of the prefix sum.
So, my prefix sum is 1, okay?
This is 1, okay?
Now, I ask my question, that what is the number that I need to subtract, so that I get my
required value as k?
So, this would be 1 minus 3.
I have already done it here.
1 minus 3 equals to minus 2.
Now, I ask this question in the back.
Do you have a minus 2?
It says, no, I don't have a minus 2.
So, since you don't have a minus 2, what I would simply do is, I would move on to the
next index, but before doing that, I need to need to store this prefix sum here with
## [31:30]
the corresponding index, this 1, 1, right?
Now, I move here.
So, 1 minus 1 is 0, okay?
Now, I will say, I will ask, okay, do you have a 0 minus 3 is equals to minus 3 somewhere
in this map?
Minus 3 is present?
No, there is no prefix sum here with minus 3 is present, right?
So, I will move on to the next index, but before doing that, I need to store 0 in this map,
right?
I need to store this 0 in the map, but wait, there is already a 0 that is present here.
So, if I now try to put 0 with this index, with 0, okay, so this should be index 0, I'm
very sorry, this should be index 0, this 1 should be index 0.
Now, if I try to put 0, 1 here, what happens?
## [32:00]
This will also encounter last class.
Let's do this.
Let's try to update the map, okay?
And we'll see what problem we'll run into.
Let's say, we simply say, we update the map.
And we update this index as 1, okay?
So, now, it is 5.
So, we ask ourselves, hey, is there a 5 minus 3 is equal to 2 somewhere in the map?
5 minus 3, 2 somewhere in the map?
Do you see?
No, forget about it.
Move forward.
Before doing that, let's put 5 index 2, okay?
Now, the prefix sum is what?
5 minus 2 is 3.
What is that value of x?
3 minus 3 is equal to 0, okay?
## [32:30]
Now, we ask this map, hey, do you have a 0 in this map?
It says, yes, yes.
We have a 0 in this map and the index for that is 1.
And what is the current index?
The current index is 0, 1, 2, 3.
So, this is the current index.
So, we say, okay, we have found a subarray, which has that sum is equal to your required
sum.
And the length of that subarray is, that length is, so basically, you will keep a max length
and you will keep on updating the max length.
So, that length is, this index 3 minus, what is this index?
This index is 1.
So, it gives us the length of the subarray 2, which is basically, so if you basically,
this is the prefix sum till this, right?
And you are saying, okay, you have found a 0 here.
## [33:00]
So, this is subtracting this part.
So, this is subtracting, let me put it in red.
This is subtracting this part.
So, you will be left with this part.
And therefore, you know that this sum is always equal to 3 and the length of this is 2.
So, if you see from 5 to minus 2, this would be 2.
But here, we are made a blunder because we were asked to find the maximum length of the subarray.
Had we not, when we encountered the 0, had we not updated the index here
and we would have kept it to minus 1,
then, what would have happened?
Our answer would have been 3 minus or minus 1 equals to 4,
which would have given us the bigger subarray.
## [33:30]
Makes sense?
So, now, what we were saying is that this entire subarray,
this entire subarray is actually equal to 3 because think about it.
This subarray is also equal to 3.
This subarray is also equal to 3.
Again, if I put a different value, this subarray,
let me, this subarray,
this subarray is also equal to 3, the blue one.
And also, this subarray is also equal to 3.
But I need which one?
I need the bigger subarray.
I need the bigger subarray, right?
And therefore, therefore, what I'm saying is
if you already see a prefix sum that exists in the map,
you don't need to update the index
## [34:00]
because if you update that index, what you're doing is
you are updating this index to a greater value.
And if you're updating this index to a greater value,
this length will decrease.
Very simple.
If you're updating this index,
if you have seen a prefix sum already in the map
and you're updating the index again,
what will happen is your length will come down.
So, as a result, what you have to do is
if you see there is a value for the prefix sum
that already exists, don't update it.
Only put it in the map if the prefix sum doesn't exist, right?
So, the first time when we saw 0 at this index,
we shouldn't have updated it
and that would have given us a maximum length of 4
that we have seen so far.
Okay.
Now, moving forward.
So, we have got 3.
So, we already saw that with this 3, we've got a length 4.
## [34:30]
Now, 3 plus 3 is 6.
So, 6 minus 3 is 3.
That is what we need to find.
So, also, we need to put 3 over here as well.
We forgot to do that in the previous thing.
So, 3 and with an index 3.
So, now we come here.
The prefix sum is 6.
So, 6 minus 3 is 3.
Have you seen the 3 in this prefix sum before?
Yes, we have seen.
What is our index?
Index is 3.
So, 4 minus 3 is 1.
But is 1?
Is this 1?
So, we have got one sub-value.
We have got one sub-value of length 1
whose sum is equal to 3.
But is this 1 greater than this 4?
No.
So, the maximum length is 4.
And we have done.
So, we return this.
Length is 4.
Any...
I mean, I understand.
It's a lot of information.
We learned a lot of things.
But let's try to understand that.
Like, let's take a quick poll first.
## [35:00]
And also, let's just put it out.
These are very slight important slight concepts.
Like, when you have seen that map, you know,
you should not update it.
And why you should not update it?
These are the very tricky things that you need to understand.
Because this might be very subtle, right?
But you need to understand why are we not updating it.
Right?
Because if you update it, we are decreasing the length.
We have to keep that index as less as possible
so that we get the maximum length.
Exactly, Amir.
## [35:30]
It's similar to the previous one.
That's why I keep on saying,
once you solve the problem and you understand it really well,
you will find a huge array of problems on the similar length.
So, now life would get very easier for you.
So, let me see if I have any similar questions.
Greater than equals 2 is different.
Greater than equals 2 you won't be able to do right now.
So, I'm not giving it to you.
You can do this.
Rainsum query.
This should be your homework.
This should be your homework.
Rainsum query would be your prefix sum.
We already discussed this problem,
but I'm not going to code it.
## [36:00]
And then,
just trying to find a few homework problems for you.
Contagious idea, I think you already solved, no?
No, this is already solved.
Okay.
Ah, so let us quickly see.
73% says they've understood it, which is cool.
Okay, so which part is not clear to you?
Because I did a dry run.
I mean, is the pseudocode not really clear to you?
Because I'm going to code it out just now
so things will get pretty clear.
If the pseudocode is not clear to you, that's fine.
I will code it so things will get clear.
Let me code it out.
Let me code it out.
## [36:30]
I hope that will clear further doubts.
Okay.
What is the last part, Paisal?
Like, what is it?
Okay, let me code it out.
Okay.
That would solve.
Anyway, 75% of people have got this.
I think if I code this out, this would make more sense.
And again, I would be re-explaining it
while we coding this out.
So, yeah.
So, this is the problem, right?
And you can code it in re-explaining.
I would be coding it in re-code.
Same, right?
So, what I'm going to do is
I'm going to calculate a prefix sum.
So, let me take a prefix sum array.
Store new int.
I'm sorry.
Okay.
I need a map.
I need a map because I need to store
## [37:00]
the prefix sum along with its corresponding index.
So, prefix sum tracker,
or let's call it map only.
Let's not give too many big names.
Okay.
Now, I'm going to put.
First of all, I'm going to put in this map,
initialize the map with a 0 prefix sum
and a minus 1.
Okay.
Now, also, I'm going to initialize a max length as 0.
That would ultimately return the answer.
Now, what I'm going to do is
current i equal to 0,
i less than answer length,
and i plus plus.
At the end, I return the max length.
This is what I have to do, right?
## [37:30]
Now, I have to write code between this for 2.
What I'm going to do is
I'm going to ask,
I'm first going to calculate the prefix sum.
Okay.
So, my prefix sum would be
if my i is equal to equal to 0,
then my prefix sum would be
prefix sum of i would be
equal to simply nums of i.
Else, prefix sum
area, prefix sum of i
is equal to nums of i
plus the cumulative sum
that have gone so far,
got so far, right?
## [38:00]
Now, I have to find the value of x.
My x will be prefix sum i
minus k, right?
I can name this x to a better variable
value need to subtract.
Yeah?
That will be equal to
my prefix sum of i
that I've got so far
minus the required sum
that is k.
Now, I have to ask my map.
Do you have,
do you have this prefix sum?
If map dot get,
get value that you need to subtract.
If it is not equals to null,
## [38:30]
let's say,
let me call this contains k.
if there is an entry that exists
for this particular value,
then what I would do?
Then I would update my maxlin.
My maxlin is equal to
mac dot max
the current index
minus map dot get
this value that I need to subtract,
right?
The index of that basically,
the index,
index of that.
And that would give me
the required length, right?
And the maxlin
that I've seen so far.
That is it.
So if it contains the key,
right,
I will simply calculate the length.
Because if the key is there,
there I know that there exists
a subarray
which has this required sum,
right?
So I will simply get that index,
## [39:00]
the least index of that.
And that will give me
the length of the subarray
with sum equals to k
and I would update my maxlin.
Right?
Now,
I have to also put my
current prefix sum
into the match map,
right?
But I have to first check
if not map dot contains key.
Because if it already contains,
I don't need to put it.
Because if I put it,
then I end up
decreasing my length.
So if my map dot contains key
prefix sum of i,
the current prefix sum of i,
right?
If it doesn't contain,
then only I will put
map dot put
prefix sum of i
my
that's it.
So,
calculating the prefix sum,
this is the part,
## [39:30]
right?
This is the value
that I need to subtract.
I check where the value
is there.
So if it's there,
I calculate my,
update my maxlin,
right?
And I now try to
put my current prefix sum
into the map,
but ensuring that
it is already not
there in the map.
So I will run this.
Okay,
this is accepted.
Let me go and submit this.
This is accepted.
Cool.
Now,
I hope this is clear.
there is one small
modification that we
can do,
one small optimization.
That is,
## [40:00]
this prefix sum
array that we created
is not really required.
You can simply
omit this.
I mean,
again,
if this is too heavy,
feel free to omit this step,
but I'm very sure this is
pretty straightforward.
Instead of taking this
prefix sum array,
what we can do is we can
simply have a sum variable.
And instead of doing
all of these things,
what we can do is we can
just do a cumulative sum.
That is what we are doing,
right?
Sum plus equals to num sign.
Because here the prefix sum i
is storing this prefix sum
in an array is not required at all
because anyway we are using
a map to store this prefix sum.
So what we are going to do
with this prefix sum
by storing it in some array
here anyway storing it in a map
and its corresponding index.
So therefore instead of
taking this prefix sum array
as a separate,
## [40:30]
we can just have a sum value.
We can keep on calculating
the sum plus,
calculating the cumulative sum.
And here the sum,
prefix sum of i is basically
the current sum,
sum minus k.
This would remain the same.
This would remain the same.
And this would be your sum
and this would be your sum too.
So this should also
give me the correct answer.
So I have just saved up
an extra space
for taking an extra array.
Oh, okay.
Missed the bracket.
Cool.
So things are clear.
Any problems?
Let me share the code.
## [41:00]
Code is shared.
Take a quick poll before we move on.
I hope this is 80%
people at least agree with this stuff.
Cool.
So you understand
now you solve two problems
of similar categories, right?
One is longest consecutive
subarrays of equal number of,
sorry, maximum length of the subarray
of the equal number of zeros and ones.
Also solved a similar problem
the maximum size
## [41:30]
of the subarray equals key.
We understood
like how this concept
of cumulative sum
and then seeing that
the sum that I need to subtract,
right?
That gives us the sum
of the subarray
and we track the indices
of those prefix sum
and we ensure
that we don't end up
overriding
those prefix sum,
you know,
so that we get the maximum length.
These are all
very similar concepts.
Yeah.
Cool.
So yeah,
this is a very interesting problem.
So I will just
really share the lead code screen.
## [42:00]
The longest consecutive sequence.
I actually asked this question
in one of the Amazon interviews
that I was taking.
So I asked this question
to one candidate
and he couldn't answer.
That's a different thing.
But yeah,
so this is the question.
So I don't know
whether you see
this is asked in
this is asked in Amazon
a lot of times, right?
Anyway,
so this question says
that given an array,
unsorted array,
this is an important point.
Given an unsorted array
of integers,
return the length
of the longest
consecutive element sequence.
You must write an algorithm
to transcend O of n thing.
So basically,
there's an array
and it is saying
that what is the maximum
## [42:30]
longest sequence
that you can get?
Again,
this is a sequence.
This is not a subarray
where the elements
need to be contagious
and all these things.
These are not mentioned.
So don't make any
assumptions in your head
that, okay,
so far we were solving
some subarray problems.
So these are different
problems here.
You have to find a sequence
where the sequence
can come in any order
in this array.
For example,
if you see 1, 2, 3, 4,
these are consecutive
elements from this array
but they are not
consecutive in this array
itself.
I mean,
this 3 comes before 2,
4 comes and that
is why it is unsorted,
right?
So now just don't think
on those subarray lines,
okay?
So here basically
you have to find a sequence
which can come in any
order in that array
but the resulting sequence
has to be consecutive.
So 1, 2, 3, 4
are consecutive numbers
and they all appear
in the array
## [43:00]
and the length of it
is 4.
Another sequence
could have been
let's say 1 and 2.
That could have been
another sequence
but we need the maximum
length so that is
a 1, 2, 3, 4.
Here you see
that in this array
you have all the numbers
from 0 to 8.
So you have 0, 1,
you have 2, 3, 4, 5,
6, 7, and 8.
So that is why
0 to 8 we have a sequence
so therefore the maximum
length is 9, okay?
There can be more test cases.
Let me create
few test cases.
I don't know why
let's say 100 200 101 103 102 105 706 something like that right so one consecutive sequence that
## [43:30]
can form is 100 101 102 103 104 105 106 107 right this is one sequence that can be found another
sequence can be 200 201 202 203 204 again okay these are the two sequence that can be formed so
this one is the largest so you will return 1 2 3 4 5 6 7 8 so you have to return so you have to build
sequences consecutive sequences in this area and you have to return the longest sequence
## [44:00]
so what is a good way of doing this like the first approach that should ideally come to your mind is
that you take this area so let's say this is the area you take this area and you sort this simply
sort so what it will do is it will put all the elements in a sorted fashion so that will help
you to find out the consecutive sequence pretty easy so what you would do is you would just simply
check the okay if this element is is it's just greater this this element is just greater than the
previous element just by one then there's a there's this this then these two numbers are consecutive
again this three is greater than this two by just by one then these numbers are consecutive
this four is greater than three just by one then this number the consecutive but this 100 is not
greater than four by just by one right so therefore this is the maximum sequence that we have got so
## [44:30]
far so the length is four right now and from here 100 we have another sequence a new sequence that is
forming because the sequence is braked over here right because from here we found a sequence and now when
we came to 100 we saw that we cannot 100 anymore we cannot add 100 to the sequence
anymore because they're not consecutive so 100 a new sequence starts so now we check okay 100 and next number is 200 so 200 is we cannot form a sequence in two hundred is we
cannot form a sequence in two hundred therefore the maximum that we have found is four whatever numbers
like one five ten hundred in this case one okay five it cannot form a sequence then it cannot form
a sequence with five hundred it cannot form a sequence with ten so therefore the maximum length that we
## [45:00]
need to return is one so please remember in the worst case where you have no consecutive numbers at all
the minimum output would always be one because individual numbers can be a sequence in itself as well
so here in this case it should be one right similarly if you do this this you take this one so this would be sorted
basically into zero one two three four five six seven eight so here you would get this entire sequence so basically what we are doing is we are sorting this array and we are just checking the okay
the second number is it is it is it exactly greater than the last number just by one if it is we can continue
the sequence and we keep on updating the maximum length if it is not then the sequence is break and
we start the sequence from the current number and hence we continue and with this we continue the process
## [45:30]
the problem with this to do this we have to sort this array and the sorting would take o of n log in time
but we have to do this in o of n time so therefore we cannot use this approach what is a brute force approach
clear i think the brute force approach is clear right let's now understand that how can we solve this problem
problem number yeah yeah
problem
## [46:00]
why there is like only 100 members sorry welcome matches i see less participants in the last two classes
you can use prefix sum and text for every next element
why are you thinking in the on the prefix sum directive prefix sum is used for what prefix sum is
used for consecutive elements in the sub array here i just told you that it's a sequence so order of
the elements in the array doesn't matter you can build a sequence in any order so will the prefix sum help
## [46:30]
just think about it some people are talking about has that that's pretty cool but i hope that i mean i mean
i mean have you seen this sort of problem before and that's why you're saying it's asset
because anyway uh i know that it is pretty much pertinent that obviously this this this is going
to be solved using hashtag or hashtag because this is a class that is based on hash mark hashtag so
whatever problems i will be throwing at you is going to be a hashtag right there's the problem you see
when i give you a miscellaneous problem or when the interview gives you a miscellaneous problem
the question is not going to shout at you hey i'm a hashtag problem or hey i'm a dp problem or something
## [47:00]
like that right so don't think like that start just think about the problem itself and then try to
come up with the situation right so okay so let's uh okay i'll see the screen
okay i didn't have to stop sharing from here
okay and uh by the way this is probably only the last class on hashing so next class we are going to
start with two pointers okay cool uh so uh the homework is already given for the hashing and asset
## [47:30]
problems uh i mean that list that i already shared just try to solve as many problems as you can do
from the list if you can't it's fine there will be some problems you won't be able to solve because
some of those problems would require uh your knowledge of my research and stuff so come back
and solve it right anyway so what is the problem so the problem says that you have to find a sequence
right so let's say this is this is the problem 100 4 200 1 7 8 3 2 5 let me add more numbers to get
one unique number that you duplicate number one one two one seven eight and stuff right so one two three
## [48:00]
four it's and also 101 that's 200 is fine eight and seven six is not there it's also let's say this
is the number is a good example so what we will do is so now we need to find key what is the problem
that we're trying to solve we're trying to solve we're trying to uh get a sequence okay we're trying to get a
a sequence now don't think about hash set and hash map forget forget about all these things don't
think in the on those links what you have to think is if we were if we were able to sort this array
then our life was easy we saw that and then we would have simply then then the elements would
## [48:30]
have been consecrated in itself because sorting gives us that property we can't have we don't have
so what is the other way of doing it because you have written linear time so let's say we get this
first number 100 okay and let us say key we first check e
is there a number 101 that exists in this array right so if 101 exists right then so we have 100
right the first number is 100 right so we go to the first number and we ask ourselves do we have 101
## [49:00]
that exists in the array because if it does then we you know we are good like we are getting a sequence
right so now in order to check whether this number 101 exists in the array what we can do is we can
perform a linear search which will give us an event time which is bad or the other thing what we can do is
we can ask a hash set because has set or a hash map whatever you will see to that which one is better
has it or hash map so that will give us an o1 thing right if we put the elements in a hash set or a
hash map and we just ask the hash set of the hash map it will give us whether the number is present in
the asset or hash map in one thing so what we can do is we can put all the numbers on the hash map
or a hash set right you'll see which one is better and we'll just ask the hash map for the asset hey
## [49:30]
is there 101 in this array and it will say yes 101 is here right so now i have one i have sequence of length
length now i will ask plus one i have like consecutive numbers is there 102 in this array no it is not
there the length that i found so far is is two so i will update my max length to two okay okay so now
100 is done now i come to four okay and i say okay is there a five in the array yes and i'm able to find
whether five is there in the array in constant time using a hazard or a hash map so is there a six in
## [50:00]
the array no six is not there in the array so therefore i can say okay i have i can find a
hash map sorry i can find i have already found a sequence of length two and this will still be two
because i have any anyways all length of two okay so four five so four is done now i come across 200
so i ask hey is there 201 in this somewhere hash map says no so the sequence that i've got so far is
one and my max 10 is still 200 now i come across one okay and i ask okay is there a two yes there is a
## [50:30]
two there is it okay yeah what i have two yeah now i ask hey is there a three in this area uh as
map of the asset will say yes there's a three in the array then i will ask is there a four in the array
yeah there's a four in the area i'm trying to build a sequence consecutive sequence right
considering this current element as my start element now it will say okay is there a five in the array
yeah there is a five in the array is there a six in the array no there is not a six in the array
but just to understand one thing that so we update the max 10 to five that's fine that's completely
fine but my point over here is we started from one we saw two is there we built a sequence we then saw
## [51:00]
three we built a sequence till here then we saw four we built a sequence till here that is also fine
but from four do we again need to check till five or let's say let's say the let's say from four there
was a sequence that was formed like this let's let's say that from four till nine there was a sequence
let's say this six seven eight nine we present in the array and when we started from this four we found a
sequence now when we start from one we come to four and then we again have to check whether five exists
in the array six exists in the array seven exists in the array exists in the array nine exists again
up to the same computation when we know for sure that for four we have already seen that what is the
## [51:30]
like we have already calculated from four as the starting element what is going to be the
maximum sequence that i can form tell what number can i go so there is a sort of a you know
a deduplication or you can say a repeated computation that we are doing right so how can we avoid this
so one good way of avoiding this is when we were now let me do this let me delete all of this let me
clean this up a bit now instead of this is to avoid this duplication right of again generating the
## [52:00]
sequence when we were doing this four right and we're checking for this four let me go back to this
four again and first before trying to generate the sequence first let us see that whether there is a
number so what we are trying to do is we are trying to check whether four plus one exists in the array
or not because we're trying to build a sequence you know and from there we're trying to take it forward
but before doing that before building that sequence let us see now see whether there is a number four
minus one called three already in the sequence already in the area if that is the case then let us skip
four let us skip four don't don't try to build a sequence with four at the starting element because
## [52:30]
i already know that there is a number three right so that then i know for sure that that it makes no sense
for me to start building the sequence on four because whenever i would be encountering three
i this sequence would be anyway be calculated using the same logic similarly let's say when i try to
calculate three i will check is three uh is there a two before trying to build a sequence from three
is there a two yes there is a two now so let's say instead of instead of uh so let's say instead
of this one being here let us say this this is there was three here and let's say one was here
## [53:00]
it will soon understand my point right so now let's say i've got a three here so i see yeah two is
already there in the array so let us skip three now let us not try to build a sequence from three
because anyway i know that i have a two and when i try to build a sequence from two three would be covered and the
corresponding sequences would be covered so similarly for two i will also check the okay is one there
so if one is there then i know okay i don't need to like build a sequence from two because anyway when
i start from one i would get the sequence so therefore whenever i come across a new number what
i would first try to check is is there a number that is just one less than me already present if
present then let's skip the number so for four so when i come across 100 so let's start from 100
first is there a number 99 in the array no it's not present therefore i start building from uh
## [53:30]
100 and 100 and i find a max length of two that is 100 and 101 right now i go to four and i see okay
there is a number three that already exists so short the four you will see four later right four will
anyway be a part of our answer later because we already have a lesser number than that come to 200
do we have a 199 that present that is present in the array no that means 200 is the number from which
the sequence will start that is for sure now do we have a 201 now we try building building the sequence
but no 201 is not there so 200 is one man army so 200 is done so max length still remains as two now we come across
three so now we ask the question very similar is there a two that is already there yes three is all
## [54:00]
two is already there in the hash number the asset so leave this leave this because this will be covered
later okay now let's come across seven so we ask ourselves is there a six somewhere present no six
is not present so we can start building the sequence on seven because seven will be the guaranteed
first element in that sequence is there an eight yes is there a nine yes is there a ten no so
the max length should be updated to three and seven is done we come across eight right and now we ask is
there a seven that is already present here seven is already present so we can simply skip that and now
therefore we are saving the repeated computations that we were doing because anyway you saw
just just now when you tried calculating for seven we calculated this sequence so if you started from
eight you would have calculated this sequence again but the maximum wouldn't have been affected so it
## [54:30]
makes no sense to do the calculations again right so therefore we skip it just by checking whether
seven exists or not now we come across now and we say okay is there a zero in the sequence no zero is
not in the sequence that means it can be starting and now we check is there a two yes there's a two
is there a three yes is there a four yes there's a four is there a five yes there's a five is there a six
no so what is the length the length is five maximum is updated to five so one is done so two comes two says
key okay there is a one so i don't need to check five comes five comes and we check is there a four yes there is a four so we don't we can skip this one
one comes now uh now one comes right so okay this is interesting so one comes and we try to check for
## [55:00]
one okay again we calculate the sequence one two three four five and this answer doesn't get updated
okay but you will again but again you might ask let me just check for one here right why do i need
to check for one again this doesn't make sense we won't check that i would that i would come later but
for now this doesn't affect our answer even if you are doing this even if you are checking for one again
our answer would remain the same that is five right 101 101 says okay is there a hundred yes there is a
hundred right so we don't need to calculate for 101 because the sequence is already calculated or would
be calculated later point of time then we come across nine is there an eight yes there is an eight
## [55:30]
in the area so we don't need to check for it and we return the maximum length as five where the
answer would be five and that five would be one two three four five right so what i'm trying to say is
that first put all the elements of the array into a okay now hash set or a hash map here do we need
to store any sort of mapping like do that does the indices matter over here or does anything require
pertinent to the elements matter there you know for each element for each element in the previous
## [56:00]
problem we have to store the indices right because our indices were helping us to find the maximum length
right but here do you see any such scenario where the index is important because this is a sequence
anyway the index doesn't matter in the index and at what index that particular number appear in this
array doesn't matter right so index is not a very important thing or is there any other important
thing that i need to store as a mapping with that element no right only storing the elements whether
that element is present or not only storing that is modern enough so a map would be an overkill right
because there is no mapping required so we can use a set because our task is to find whether that
element exists or not in one time so you will use a hash set not a hash map so point number one here
we could have also stored in a hash map but as a value what we would have stored it made no sense right so we
## [56:30]
store in a hash set right so first we will put all the elements into the hash set so put all the elements of the array into a hash set
now traverse the hash set and do the same logic that i just told you that if current number minus one
is not present then try to build a sequence from current number and update the length update the max
length if the current number minus one is exist exists then so it's fine then though we are going
## [57:00]
to save that because that will be covered right so this is the logic and at the end we return the
max length okay okay now what about duplicate elements because we computed for one here
and we again completed for one here but remember this is a hash set so has set always stores unique
elements so that would mean that when you get this one you won't get this one again because has set
only keeps the unique elements that's what we discussed in the very first class when we discuss about
hash set and hash maps so therefore this problem is also solved because we don't we we won't be
encountering a particular element more than once and that is fine because we don't need it right so this
## [57:30]
this using this logic or time complexity we would be we would be uh encountering any particular
element in that area exactly once and therefore the time complexity will come out to be open and
the space complexity of storing all the elements considering all the elements are unique is what
is this is this logic clear it's a very concise and a very cute logic this is one of my favorite
problems is this is this clear okay how would i come up with this approach when i solve this problem for
the first time it's a very interesting question so that's that's that is important now see what i
## [58:00]
thought to myself again when i solve this problem i think this was around uh four four years back
right so when i was preparing for my interviews so how i thought about this problem is i saw this
sort them and i can't sort this right so i then thought okay i have to build a sequence so if i
have to build a sequence i have to find you know one time that whether the next number exists or not
and how can i find that whether a number exists or not you know one thing has it simple that's it
then i came across this logic of asset and then i realized okay then i realized the next step was
i realized that next step the next thing that i realized was i don't need to do the computations
and again and again i can just start from the starting number itself so before trying to build a
## [58:30]
sequence from the current number i first check whether the previous number exists or not so the
previous number exist i can just skip this current number because this will be taken care of this is
the second thing that i did and then the third thing what third thing was anyway for the duplicate
elements i knew that i was using assets if i just reverse all the elements on the asset after putting
and after putting all the elements in the array then i'm done i don't need to traverse it again
right quickly let's quote this out this thing is clear so let me quote this out
or i think this is the first actual hash map problem that we are solving has set problem we are
solving so far we are just solving the hash map problems so this is a hash set problem yeah so first we'll do
## [59:00]
is we will take a set of integer set set right and we will take all the elements from the nums and put
it in the area in the set right now we will traverse the set so what we'll do is uh we'll take one
element so you can traverse here you can traverse a has set just like you're using a for each loop just
as you do for a uh an array or a list right because sets are iterable just like uh arrays or list
but maps are not iterative that is why you iterate a map if you remember the first class we were you
## [59:30]
can go and check the recording if you don't remember we were first converting the map into a set by
using the function map that entry set and then we were iterating that entry set using a policy
okay it's not important for now so what we're doing is you use a for each loop for an element
from the set using a for each loop so this will give us each element and this can give you in any
order doesn't necessarily so since there's a has set right so if i put 100 first in that has set
doesn't necessarily mean that 100 will come first so there is no guarantee always remember that when you're
trying to traverse each element and has it there is no guarantee that the it is the elements are going
to come up in the same order in the in which they were inserted right okay so now what we're going
## [60:00]
to do is we are going to simply check you okay if set dot contains element minus one if it contains
element minus one then we're going to skip it if it doesn't contains element minus one then we are
going to start a sequence so our length would be initially one because the current element is a
sequence in itself and what we're going to do is while set dot contains current element plus length right i mean
you will get this element then you're going to do a length plus plus so what we're doing is basically
we are just trying to increase the length by one and we're continuing till the till the consecutive
## [60:30]
elements exists with element this particular element as a starting element okay so let's let's name this
in a better way starting starting okay okay now we have to keep a max length so we will keep a max length
so max length we'll update this answer as max max extend the length that we got okay so yeah so this
would be one if it is not present this is one so we had one element right cool so in this area update
## [61:00]
the max element anything else you need to do no right we just need to check whether this set the next
element is present if it is if an element already exists the previous element exists we can skip this
and uh then what we'll do is we'll try to formulate the sequence and we'll try to update the answer
that's it we can return the maximum this will give us the pirate answer
## [61:30]
again let me share the code
we solved two important problems
and these hash maps and assets we will keep on encountering this every time no not len minus one
len no this is self-explanatory why len not len minus one you will figure it out if you do what i done
because this is one so the next element would be start limit plus one right and if that exists we
update the len to the next element this is this is this is self-explanatory i mean
just do what i don't know you will understand
## [62:00]
length plus because we're trying to increase the length by one and at the same time we're trying
to add so so basically what i'm trying to say is if i have a number 100 and let's say i am my initial
length is one again so 100 plus 100 plus length is 101 now my length is two so 100 plus two is 102.
so my length is basically equals to the number that i would be increasing it to so 100 plus the length
current length would give me the maximum number in the sequence that is what i'm trying to leverage
you can solve it in any way like this algorithm is basically like this now you can solve it in any way
if this is too much for you what you can do is you can take a separate variable let's say
## [62:30]
element right and you can do while element is equals to let's say the next element that is like start
element plus one right something like that and you can do like if this element is present this would
be redundant code but you can do like this length is equals to one element is equal to start element
plus one if this element is present element plus plus and here then process that right this will keep a
track of your uh length and this will also work if that logic is like too much for you to bear at this
stage okay i what i did was i instead of taking this extra variable i leverage this length only to
calculate the because these are growing in similar terms so yeah these are the coding maturities these
## [63:00]
these are these are nothing these are maturities they will develop as you start voting
twitter id try to read the but uh one disclaimer in twitter on twitter i mostly i only post about
cricket so only follow me if you're a cricket fan that i hardly post about tech these days because
tech twitter is very toxic but yeah you can follow me on instagram uh if you if you uh want to get in
touch with me personally i but yeah one thing a few people have been texting me on instagram just make
sure that you don't just drop a high this is point number one because if you just drop a high on
## [63:30]
in the message request i receive a lot of messages on instagram so a lot of people are texting me hi
so i would ideally try to reply to you guys who are part of this quote right so try to say hi i am
you know and when you are trying to message me would be able to send only one message right so what you
try to do is instead of just the high say hi i am from this herkula course four so at least that would
like i would understand it okay you are from this cohort and that would be better for me to reply you
right this is one second is like if you have genuine doubts only then you know please text
yeah i'm in discord as well inside is this one so let me paste the inside
## [64:00]
i don't check the twitter messages i only take the instant messages
discord because i don't check that much instagram is something somewhere i'm very active so it'd be
better to i saw a couple of people already texting on instagram but please make sure that in the first
message that you formulate one though you should have a clear agenda why are you texting me you should
have specific doubts and don't just give a particular problem and say you're stuck in this
problem like ask me to debug that problem and stuff right that is like the most horrific thing
## [64:30]
that anyone can come across because i might be in different i might be using different stuff
and then i'm giving me your code and asking me to debug that that is not done uh so yeah so
ask specific questions good questions and make sure that you tell me that okay i'm a part of
this code otherwise i won't be able to differentiate between a random guy and someone from this class
cool okay so i think we have some time i will discuss another question quickly
instead of wasting time let's let's discuss another question quickly so that we will solve three
questions in a day share this time so we are done with this if there was another question but this
i will solve okay this i couldn't solve it i wanted to solve this okay next class okay so this is one
## [65:00]
problem uh group anagrams again this is an important problem you see this was asked in a lot of
companies but it's an easy problem you should be able to solve this now maybe we won't have time to
code this out but you would try to at least discuss the approach so it says that you are given an area of
strings and they are asked to group the anagrams together so given area of strings to group the
anagrams together so what is an anagram an anagram is basically let's say our string eat and let's
say our string t right so so if you try to understand the frequency of each characters right these are
## [65:30]
separate strings these are separate words but if you see e comes one once a comes once and t comes once
right and all the other characters appear exactly and all the other characters doesn't appear at all
similarly to try to calculate the frequency for t this will also come out to be the same so what
i'm trying to get at is what i'm trying to get at is an anagram two strings can be called an anagram
if they have exactly all the characters if all the characters of those two strings are exactly
equal so here e comes once here e comes once a comes once a comes once t comes once t comes once
that's where the characters all comes here so a string is basically an anagram here the definition
is already there is a water phrase formed by rearranging the letters of a different water
## [66:00]
phrases typically using the original letters exactly one so this is one definition but if you want to
think in this way this is an easy way to think of it that the frequency of each character of both the
strings is exactly going to be the same so the frequency of each character is exactly going to be the same so the
frequency of each character is exactly going to be the same right so then it's an anagram so what
do you what does the question says that you have to basically group the anagrams together so you see
you have eat t tan eight nat bat right so you see that bat is one group right then you have nat and
tan this is another group because you see calculate the frequency of nat you see n a and t comes exactly
once here t and n and exactly once similarly this is another in a group a t and eat t and eight these
## [66:30]
are also in the same group because they're all anagrams because the frequency of each of these characters is
exactly the same right and at the end you have to return a list of lists where this list of lists will
basically be your answer and each of this list will basically be the group of the group of the
strings that are basically the anagrams so is this thing clear question here let's be quick here
because we don't have much time
okay cool um if this is clear so what we're trying to do what we have to do here is
## [67:00]
first we have to calculate the frequency of the characters okay so you know just we save some time
so what we have to first do is we have to calculate the frequency of these characters right so first what we'll do is we'll traverse through each string
str str from strs and we have to cast ch str dot 2 care array
that will basically so we'll take a frequency we'll take a frequency
even 26 because they're 26 characters okay so what we'll do is this is the standard code to calculate
the frequency of any character so this will be frequency of ch minus of a plus plus this is the
## [67:30]
standard code to calculate the frequency of each character why because this is this character ch is
converted into an integer within this ascii character right so let's say uh you encounter an e so e is ascii
ascii character is let's say 90 97 so a is 97 the ascii character of a is 97 right so b is 98 c is 99 d
is 100 e is 101 right so this would mean that your e character let's say for character is e right so for
e e so this is 101 and this a would be converted into 97 right so this would go into frequency of
## [68:00]
uh 4. so what i'm trying to get at is the frequency will look like this is 0 1 2 3 4 5 6 7 and so on
so 0 index will be a b index will be c b sorry first index will be c index will be d t e f d h and
so on right all the value 25 that's why you have taken 26 right so let's say when we do this so let's
say we encounter a character e so e is 101 and a is 97 so 101 minus 97 so e will always end up at index
4 and here and yet increasing the index at this index 4 2 by 1 right similarly let's say we get now a
right we get this character eat a so a is 97 so a minus 97 is zero so this this will be incremented
## [68:30]
this index will be incremented that means the frequency of a is increased by one similarly if
you have t so we have to check that whatever is whatever the actual character of t is i'm not sure
so 97 plus i think 117 18 so minus 97 so that would be the required index and that would be
increased so this is just a code to find out the frequency of the characters right
okay cool so we found the frequency so this frequency array shows the frequency of the characters of this
particular string now what we have to do i have to group the elements i have to group the elements i
have to group those strings whose frequencies are exactly the same right so what i can do is let me
## [69:00]
go through this frequency array and let me convert this array into a string so let me convert this array
into a string we call this freak string or something like this right and what we want to do is
we are going to traverse through each of the individual frequency character frequency
from the frequency array right and we are going to do a string plus equals to air freak
so what exactly is this so this basically is let's say uh let's take this example here so let me
## [69:30]
quickly write it down 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 21 22 23 24 25
so let's say this is back so back what will happen is b is 2 right so 2 may this will be 1 the frequency
would be 1 then uh it is a is also 1 sorry b is 2 na so 2 is 1 so b is b is here right a 0 b is
is 1 so b is 1 a is 1 and t is p u okay z so this is a b c d f g h i j k l m n o p q r s t t is 19 right
## [70:00]
so 19 this will be one okay and this will be zero these all will be zeros okay so what does string
that so now i have this and that's all of these will be zero right so what this frequency will do
is it will create a string with one one zero zero zero zero zero zero all the way till this character
right so it will have let's say from two to uh 18 it will have 16 zeros right so now all these zeros
## [70:30]
and then it will be one and then it will again have all these zeros because these are all zeros right
so you'll again have zero zero till the end right what i'm trying to do is i'm trying to convert the
contents of this array into a string that's it right why am i doing that because i'm going to hash it
i'm going to hash it and how i'm going to hash it i'm going to take a map of a string and this map
will contain a list of string that is map because new hash map so what will happen is why am i doing
this because i want the strings with same frequency to be together right and i know that strings with
## [71:00]
the same frequency right this freak xtr that freak str that i'm calculating right so for eeat for eat
the freak str that will be generated would be the same as the freak str that will be generated for t
and also the freak str that is generated for eight would also be the same right so these three so
this eight eat and d the freak str for these three strings are all going to be the same right because
i'm calculating calculating this week str from this frequency array only and the frequency array is
exactly going to be equal if you compare these two areas or these two areas they are going to be exactly
## [71:30]
the same so therefore if i consider if i if i compute a string from this frequency array the string is
always going to be equal always going to be equal right so what i'm going to do with this and what i'm
going to say is but for each of the strings for each of the strings for the strings that have the same
frequency character i'm going to map it so this freak str is going to be my key and the list of the
strings list of the strings that map to this same frequency string is going to be together so in this
way i'm getting a a a frequency string right a frequency string as my key and all the strings
all the strings the list of strings with the same frequency str will map to this particular strings
right so what i'm going to do is now once i calculated the frequency str from here
## [72:00]
i'm going to tell that okay if map dot get if the frequency str is present okay first let me
i'm going to do like this so if my map dot get contains key again if the map doesn't contain this
key because here what i'm going to do is i'm going to put map dot put peak str a new list
new array list that's what i have to create i have to create a new list because this week str is not
this frequency pattern is not seen yet so that is why i'm creating a new array list and then what i'm going
to do is map dot put for this week str uh no i have to get i have to get this peak str so i have to get
## [72:30]
this array list right i have to get this array list and what i will do is i in this array list i
would add the current string right so what i'm going to do is first i'm going to check okay is this
frequency pattern seen if it is not seen i will just create a new array list now what i would do is
now i have this array list created if it is not there and if it is there so then it would even go
inside so now i'm taking this frequency str i'm taking this frequency pattern right let me name this
frequency pattern frequency pattern okay so i'm getting this frequency pattern now from the map
so i'm getting the list from the map and in that list i'm adding this string that we have just got
## [73:00]
right so at the end what happens is so now once i'm done with this fall loop i'm left with the map
that gives me a that that basically contains this so what you have this frequency str it'll have so
let me go and print this map now okay let me go and print this map so that will make things a bit
weird system let me create it this time it will give a wrong answer okay uh return something let's
say return a new list for now let me just return something we've done an empty list it will give
a wrong answer because we are here to return that list of this but just print this this is the
## [73:30]
frequency pattern for bat that's what exactly i was saying t for a it is one for b it is one and for t
it is one right so this is the frequency pattern for bat for tan and nat this is the frequency
button that is generated from the frequency array so it is a this is this one is for a the first one is for a
this is for n and this is one is for t right so therefore e t and it you see this is the frequency
pattern where a is one e is one this is the quality and this is what p okay so this is the map that
has been generated now the our question says key you don't need to return the frequency pattern just
return the groups just return these groups as a list of lists so what are we going to what are we
going to do is we are so we have this map so we will convert this into a list so there's a
## [74:00]
function called map dot values that gives us a list right so we will get this error list list of
integer list of strings sorry list of string answer is equals to map world values because this is
exactly what so map word values will basically give us this this is it will give us this it will
give us this and it will give us this so that is exactly what we have to return so we return
the answer
map values gives us a list it gives us a list of values right and each of the values is a list in
## [74:30]
itself so it will give us a list of this uh yeah
okay what is the wrong collection list of string cannot be converted okay so it's saying that
collection of list of string cannot be converted into a list of string okay so what we have to do
over here is you have to create a new list return my list this is javaspecific where we pass this
because that really takes a collection okay at least takes a collection so we can simply turn like
this as well this should work yeah okay so basically what we did is i really takes a collection
## [75:00]
and from that collection it creates a new analyst so what we did is map values returns an analyst which is a
collection so we passed this member values and it converted the list of strings into an array so
that's what we did it on so see it now groups is bat and that and like this right i'm sorry i was
i was hurting a bit like i was i probably headed a bit into the solution and explaining this and
probably the code because time was short but i hope you were able to get it now let me go and submit it
okay that is the wrong answer okay let me see where we messed up messed it up but yeah before before
while we debug is this is this quite thing clear because i'm very sorry i kind of rushed through
## [75:30]
things a bit let's take a quick poll
okay uh code is shared right again this is an easy this is this is an easy problem this is not that uh
## [76:00]
tough problem i would say rather that uh uh the previous one was a bit tougher to think about
code is already shared right oh sorry i i i missed the scene sharing yeah excellent how did the screen
sharing stop
yeah uh any any doubts because i i covered this question very hurriedly there are a lot of concepts
here coming like trying to find uh the uh frequency pattern first trying to calculate the frequency of a
## [76:30]
string uh using a frequency array then trying to create a hash of the frequencies and trying to hash it
looping it together a lot of things so no code is here right code is this one
no this okay uh yeah yeah we are trying to we will try to debug this but uh is there any doubt there is
## [77:00]
no doubt right i hope there is no doubt because i don't see any doubts in the chat so let's try to
debug this okay so yeah uh let me see what is the issue so let me submit it again what's the issue
with this okay so there is some issue was there any order it asked me to return bdd and bbc
okay i think it was asking me to return to any order is okay i think i messed up the order is it
asking to return an order no any order i can return then why it is showing the answer this is the output
that i'm giving bdd and okay this is strange because here it says you don't need to return the
## [77:30]
you can return the answer in any order and the problem that i'm facing over here what i'm getting
is here the order is not matching and that therefore they're saying it's a wrong answer
it's weird it's weird and now how would i understand which order they want me to are sorting it i think
they're sorting it okay this is weird this is very weird okay
okay no wait i think i missed i'm missing one point here they are saying that these are two different
## [78:00]
okay sorry my bad no no no they're not judging the order they are saying i'm saying that this
forms under the same frequency hash map but they are saying no this one's on the different frequency
hash map which should be which would be the case right so i think i'm somewhere calculating this
pattern wrongly or i'm putting the values wrongly so let me see what i'm doing wrong so let me see
if i have this some string to carry it i'm calculating this this is pretty straightforward
uh from this free carry that i'm generating i'm calculating the free pattern so free pattern is
initially empty so i'm just doing that
## [78:30]
okay this is cool as well now i'm checking that whether the speak pattern is present
if it is not so i'm trying to get the speak pattern and i'm trying to add this str
okay let me take this case let's try to debug this i don't see any issues in the code i think
uh even if i'm getting an error list if i'm creating a new error list right uh with this
frequency you guys can also debug with me uh that would be helpful so if i'm creating a new
list with the frequency pattern in that case what happens is what um oh but i'm checking now if
## [79:00]
this frequency pattern is not present then only i'm creating a list and i'm getting the previous pattern
okay let me just try to run this let's add this and let me try to print this map
let's try to print this back down as well let's try to print this map here
## [79:30]
something so wrong i'm doing straight forward problem
so initially this map is empty and the free button is this and the string is bddd right now 0 bddd okay
oh okay got it um wait a second this is bdd right so this should be multiple number of these why
## [80:00]
this is not increasing this should increase right number of frequency
is the frequency pattern that i got for the first thing the frequency pattern is wrong right
the frequency pattern is wrong
um there has to be some very similar mistake that i've done so i'm getting from the carrier array
frequency of ch this is just one minus plus plus let me print this frequency array
this b should be not one this should be multiple
## [80:30]
okay okay okay okay okay
okay okay
okay okay
what am i missing here this is let me see if you guys have figured out
## [81:00]
spacing plus plus no no this is fine now this is completely fine this is the way you should write a code
but yeah i mean this is pretty
## [81:30]
okay okay okay okay let us not i think i think character is r or if your character is r okay okay let me do this
okay okay let's look this way and i equal to zero i less than str dot length and i plus plus
so let me take this as gas ch is equals to str dot carrot i
and now let's start to run this
## [82:00]
ah still it's a wrong answer real
okay i i
this is very weird this is a simple uh
okay let me first take this put this back
okay so let me see okay what is wrong here so this is the character that i'm taking i'm doing the
frequency plus plus new in 26 is something got to be wrong here
## [82:30]
see it is a character this is a character
okay
let me not waste time let me see how i saw this previously
i think i saw this previously right yeah i had solved this previously how did i did it
this is the same way i did right
what did i do wrong here
this is exactly what i did map values when did i solve it
i solved it 2020 way back that was the case okay that's fine but uh what did i did here so
## [83:00]
you get a new hash map right so strs if you did an array length is s dot length yes this is what
exactly what i did just right now s dot i minus a plus plus
very strange it's the same code if you can spot any difference let me know but i'm not sure what is
going wrong here
this is exactly what even if i copy this code and paste it here this is exactly what we did just
right now right
this is exactly what i did just right now
## [83:30]
is the other length
see what is wrong i don't know it seems very very weird
let me take this and paste it
is this accepted
## [84:00]
okay i think there is uh some issue because now the code that was
i think there's some issue with the compiler guys because even the code which i just submitted
which have which worked which was accepted is now not getting accepted and this is pretty weird
because this is a very easy code is not there's nothing much to debug and it's not even i think
there's some issue with the compiler i guess so yeah this should be the problem we will try next
day maybe because the same
## [84:30]
yeah yeah sure i will send the code but yeah i mean uh what i figured out is
i took this code that was accepted in may 26 2020 copied this and there's the same code that is
giving a wrong answer here so there must be something wrong with the compiler right so i think there's
some issue i'm giving you the code i don't think there's an issue here with uh over here but
uh just take a look but i think there's some issue for the compiler yeah this is this is the code that
field but uh this this is this this seems very weird it seems very weird yeah i think there's some
issue with the company because i took this code i pasted it and this was the code that was accepted
right four years back and now try to run it and it doesn't run so i think there's some issue with
## [85:00]
the lead code compiler for this problem maybe the test cases and all something is wrong right so yeah
yeah this code is working on your account right so no i mean uh see even if they've added a new test
case that's fine there's no issue with that but the problem is they're not able to figure out this
like if you have multiple characters they're still calculating it as one right i mean the frequency
coming out to be one we saw there are multiple d's over there but the frequency at least this part
should work now this part should work anyway i think there's some issue with the compiler but yeah
cool uh anyway uh this we solved three problems today this one too i think there's some issue with
## [85:30]
the compiler itself but apart from that any doubts guys we are way past the time uh we're able to
understand because we in the last two classes we i think we solved last two classes one of the most
important classes that we like have covered in our course so far where we have done where we learned
hash maps and has set problems uh we learned we learned how can we use prefix sum to solve hash
map problems where do we need to use hash maps where do we need to use assets and how they you know
help us our solution all these things so any doubts guys any uh actually i wanted to but i let me see
uh like for the internal working was harkirath was asking me to wrap up this course within six months
so we'll see if we have time we'll definitely do that otherwise i think there's there's a video on my
## [86:00]
youtube channel you can go and check it out and turn working that makes no sense to fill the values in
minus one because it has to come start from zero that's a very generic code huh okay i will do that
when we do when we start solving more problems so for next class we will be getting started two pointers
uh two pointers has a couple of important problems we will solve that we will spend around two days we
have already solved a couple of easy two-pointed problems but now we also take a look at other two-pointed
problems as well so we will spend around two more days on two-pointed problems and uh then we will
## [86:30]
go on to sorting okay we'll move on to sorting and decursion uh so let's take a quick poll that
everything is clear and we will end the class there
if you have any concerns if you're not able to understand anything just let me know in discord
or instagram and we'll take it up from there okay cool thanks guys uh we will see in the next class
till then goodbye good night and i will let you know when the next class is bye good night
## [87:00]
you
## [87:30]
you
## [88:00]
you
## [88:30]
you
