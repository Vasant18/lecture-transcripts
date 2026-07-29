# DSA 11 | Two Pointers (Part - 2) | 17/06

## [00:00]
O que é isso?
## [00:30]
O que é isso?
## [01:00]
O que é isso?
O que é isso?
## [01:30]
O que é isso?
O que é isso?
O que é isso?
O que é isso?
O que é isso?
O que é isso?
O que é isso?
O que é isso?
O que é isso?
O que é isso?
O que é isso?
O que é isso?
O que é isso?
O que é isso?
O que é isso?
## [02:00]
O que é isso?
O que é isso?
O que é isso?
O que é isso?
O que é isso?
O que é isso?
O que é isso?
O que é isso?
O que é isso?
O que é isso?
O que é isso?
O que é isso?
O que é isso?
It was asked in Amazon the most number of times, and then Microsoft and so on.
## [02:30]
So, yeah, it's a very common question, which a lot of companies do ask, right?
So now we'll see what exactly this problem is.
The problem statement is very simple.
But understanding this problem, like coming to the solution of it,
I mean, the solution might also seem very simple,
but the problem is that you would come up with a few issues
if you're just getting started with the problem solving, right?
So the problem is that you would be given an array.
Let's say that array can be 1, 2, 3, 4.
That's it. That's the only input that you'll be getting.
And all you need to do is, you need to tell, you need to, like,
output a resultant array.
## [03:00]
And what does this resultant array would contain?
This resultant array would contain, let's say, that the, for this index, right?
So there are four indexes that we have to fill up, right?
So at this index, this will be the product of all the numbers in the array,
except the product of the element that lies in this current index, right?
So, for example, for this index, what is the current element?
The current element is 1, right?
So, and what are the other elements?
The other elements are 2, 3, 4.
So basically, here you should fill with 2 into 3 into 4.
So this is, which is the 6, this is the 24.
## [03:30]
Similarly, over here, what is the current element?
The current element is 2.
Therefore, your product would be 1 into, like, the product basically of all the other elements,
except varying this position.
So 1 into 3 into 4.
So that is, like, 12.
Similarly, what is the current element?
At the third index, the third index for this index, the current element is 3.
So the product would be 1 into 2 into 4.
You omit this element, right?
And this will be 8.
And then, what is your last, what is the last answer going to be?
The last answer is going to be, current element is 4.
## [04:00]
So your output would be 1 into 2 into 3, where you omit this fourth element, and it is 6.
So if this is your array, your resultant output is 24, 12, 8, and 6, right?
So basically, as the problem says, that product of array, except self.
That means, except the current number, you need the product of all the other numbers, right?
So simple solution to this, you can say that would initially, like, it would come to your mind,
is initially, you know, traverse this array and calculate.
So let me delete this.
And what you would think of, the first solution that would come to anyone's mind is,
## [04:30]
calculate the product of the entire array.
That is, 1 into 2 into 3 into 4, and that is 24, okay?
Now, let's try to, again, fill up this array.
So what you would do, generally, is, you want to fill this indices.
So, what you would do is, you would say, okay, what is my current element?
My current element is 1, right?
So I would just do product, that is, the product of the entire array, right?
Product of the array, the array product, by my current element.
## [05:00]
So if I do that, that would exclude my current element and give the product of the rest of the array.
For example, for the first element, what is the array product?
The array product is 1 into 2 into 3 into 4.
So what is the current element?
The current element is 1.
So you divide it by 1, right?
So you get 24 by 24 by 1, that is 24, right?
Similarly, what is the array product when it comes to 2?
In the second index, it is always going to be like 1, like 1 into 2 into 3 into 4.
So you divide by 2, so you get 1 into 3 into 4, that is 2, right?
Similarly, the third index, what you would do is, you would divide by 3 because you have the entire array product, right?
So you would divide it by 3, and the product would be 1 into 2 into 4, that is 8, right?
And similarly, it will be 24 by 4, that is 6.
## [05:30]
So this is like a very common solution that comes to your head, right?
So get the product of the array, right?
Get the product of all the numbers of the array, and while filling up the array, just divide the particular number with the entire product of the array.
That would give you the product of all the numbers except that number because you're dividing out that number, dividing out the current number from the resultant product.
Now, is this thing, we also find whatever we have covered, is there any doubt to the question?
Is there any doubt on the basic solution that we discussed?
Let's run a quick pull.
## [06:00]
Cool, things are good, right?
Okay, now, seems like the solution would have worked if the numbers were all positive.
or let's say negative.
What if we have a test case where we have got something like 1, 1, and 0?
Does the algorithm work?
Like, let's say this is the array, and now you have to find the resultant array.
So what you would do?
You would say product is 1 into 1 into 0, right?
## [06:30]
And then you would try to fill it like this, like 1, and then you would try to do something like this.
You have 0 by your current element, that is 1, that will give you 0.
But, which is fine, like, this is absolutely fine because if you remove the current element, you get a 0.
That works.
Cool.
Move on to the next element.
So what we'll do is, product is 0, right?
So you overall edit product by 1.
So it's 0 by 1.
That is 0, which is also fine.
I mean, if you exclude this element, the resultant product is still 0, right?
Now, let's say, in case of this, your current element is 0.
## [07:00]
Sorry, your product is anyway 0, but your current element is also 0.
In that case, it would be an infinity.
But anyway, I mean, we know that a division by 0 is something that, you know, gives us an exception.
Like, that is a runtime exception, right?
That is a periprogramming thing.
So, it basically says, you cannot do, or you cannot divide anything by 0, right?
Because if you do that, you would get into something called a runtime, you would get something called a runtime exception, right?
## [07:30]
So, as you can clearly see that, if we just use this logic where we divide, like, where we just do product, like, take the product of all the numbers and we just divide it with the current element, this would fail whenever there would exist as 0 in the array, right?
In the input array.
So, this is one drawback.
And the other drawback is, the question anyway tells you, right?
The question anyway wants you to not to use, not to use division operation.
Like, when you go and solve the question, you would see that, you know, you cannot use the division operation.
That is, like, a part and part of the, like, the solution, right?
You have to make the element.
Anyway, we saw that if we, anyway, use the, even if you were allowed to use the division operation,
## [08:00]
this would have still created an issue, right?
Because of the zeros, because, you know, this array might, input array might contain zeros.
And in that case, you would get into something called a runtime exception.
So, we have to come up with a solution, right?
We have to come up with a solution that would take care of all of this, right?
Like, this, we don't, we don't encounter this problem, this pretty common, and we don't, and we do not need to use the division operator.
Okay, before going that, before going forward to, like, this, an outline sketch of what the solution might look like, let's take a look at the time complexity.
So, the time complexity to find the product of all the numbers in the array is O of n, right?
## [08:30]
And then to build, because we would be traversing each element once, and then to, like, fill this resultant array, this is also O of n, so it is O of n plus O of n, right?
So, our solution should also be in O of n, and, I mean, a resultant solution that we should come up with should also be in O of n time complexity, right?
It should not exceed the time complexity of this one, right?
So, in order to do that, how can we approach this problem?
Okay, so, you'll learn a new concept today, while you're trying to solve this problem.
So, what you will do is, you'll have this array, right?
So, this is our array.
## [09:00]
What we'll do is, we'll learn something called a prefix sum in the last, in our last class, right?
The prefix sum was basically, let's say, if I take the same array, 1, 2, 3, and 4, a prefix sum was something like a cumulative sum, where, so basically something like this, 1, 1 plus 2, 3, 3, 3 plus 3, 6, 6 plus 4, that is 10.
So, basically, your prefix i was saying, cumulative sum from 0 to ith index.
Like, if I add all the elements from the start to my current index, what is the sum of all those elements?
So, that is why your prefix i, like, that is basically what your prefix sum does for you, right?
## [09:30]
That is what the prefix sum does for you, and we saw that, what are the benefits of that, like, using prefix sum and all, right?
And then, when we were solving a few problems last day, we saw that how prefix sum helps, right?
I also gave you homework in some queries where I think we used prefix sum.
Similar to that, similar to this prefix sum concept, we are also going to use a prefix array, where it is not going to be a sum, but it is going to be some sort of multiplication.
We will see what it is.
I called it, you can call it prefix multiplication or something, but it's a very weird name.
So, you can decide what to call it, but you would do something just like this.
So, I will name it the left prefix.
## [10:00]
Now, what will my left prefix of i denote?
It would denote multiplication or, let's say, product, yeah.
Let's call it product.
Product of all the numbers from 0 to i.
And I will also have something called right prefix of i, I mean, another array, similar to prefix, which will be product of all numbers from n minus 1, like, the starting, like, the end of the i, from n minus 1, all the way to i.
So, since it is from 0 to i, that means, like, if this is the array, right, so, if this is the array, then, since it is from 0 to i, right, so, that is why I call it left, because it goes from left to right, and since this is from n minus 1 to i, this is, like, right to left, that is why I call it a right prefix, right?
## [10:30]
We will see more of it in action, right?
So, now, let us try to build these two array, right?
So, for example, I have this array, input array, 1, 2, 3, and 4.
What would be my left prefix array look like?
My left prefix array, very similar to the prefix sum, would be a cumulative of the product, right?
So, initially, it will be 1, then it is 1 into 2, that is 2, then, so far, we have got 2, so, it is 2 into 3, 6, and so far, we have got 6, that is 6 into 4, that is 24.
## [11:00]
If you look closely and take any index, you will see that this index, for example, let us take this index, this index, we know that left prefix of, let us say, at index 2, denotes that what is the cumulative product, if you take the product of all numbers from 0 to this particular position.
You will see that from 0 to this position, the cumulative product is 6, which is exactly what you get at that particular position, if you take a look at the left prefix i.
Similarly, we will do the same thing for right prefix, but we will start from the back.
So, let us consider this array, so, it is 4, right?
So, 4 into 3 is 12, so, now, we are starting from the back, right?
So, 4 into 3 is 12, 12 into 24, and 24 into 1 is 24, again.
## [11:30]
So, again, right prefix, very similar to left prefix, if you take a, like, sneak peek into any one of the syntaxes, for example, let us say, right prefix of 1, this denotes that the cumulative product of all the numbers from this element, like, from this element to this element, that is 2 into 3, 6 into 4, 24, that is what we have got, right?
Now, how can we, so, why did we build these 2 arrays, and how can we leverage these 2 arrays to come up with a solution where you don't have to, like, use any division operation?
It is very simple.
So, what we will do is, once we have built up this left prefix and right prefix, we will have something called our answer element, right?
And we have to fill up these 4 spaces, I mean, 4 elements, right?
## [12:00]
So, let us forget this boundary elements for a while, and let us focus on these 2 elements, okay?
Let us forget the boundary elements, let us not consider the boundary elements for a while, and let us consider the middle elements, right, which are not on the edges, right?
So, for this, for this, for this index, right, so for, let's say, answer i, right, can I say that my answer i is going to be, this, for example, this number, whatever number, whatever is the result, whatever is the result on my left, into whatever my result in the right, will give me the, will give me the answer for that particular index, right?
## [12:30]
So, what is, what is this?
So, basically, how do you calculate?
So, so for this index, I know that my left prefix, left prefix of i minus 1 will give me the cumulative product of all the elements, till i minus 1 position, and
that means this position, and all the number, on the cumulative product, from here, till the end, would be given by right prefix of i plus 1, right?
## [13:00]
So, now, if you want to take a look, like, let's say, what, what is going to be this, what is, what is, what are we going to fill up here?
So, it is, like, what is, what lies to my left prefix?
That is 1.
So, 1 into what lies in my right prefix?
That is 12.
So, it is 12, right?
So, if I want to write it like this, let me delete this.
So, here it is 12, right?
Similarly, for this, similarly, for this, it is going to be whatever is going to be the cumulative product that lies here, right?
## [13:30]
That lies at this, so, for example, we are trying to find for this index, right?
So, what is the cumulative product that lies on to the left of it?
That is 2.
And what is the cumulative product that lies to the right of it?
That is 4, right?
So, it is going to be 8, okay?
Now, for the boundary elements, for the boundary elements, if we apply this logic, let's say, for answer of 0, if we apply this logic, that is, so, i is 0, right?
So, left prefix would be given out of index, out of bound exception.
So, for that reason, your answer would only depend on your right prefix of i plus 1, right?
So, in this case, the right prefix of i plus 1 is going to be 24, and similarly, over here, your right i plus 1, since it's the last index, so, i plus 1 would give an index out of bound exception, so, therefore, your answer at the last index will only depend on left prefix of i minus 1, that is, here, in this case, it is, it is left prefix of i minus 1 is 6.
## [14:00]
So, if you go and compare these two results, these are exactly the same, right?
So, basically, this is going to be my formula, right?
The only thing that we have to check is, if i is equals to equals 0, we won't multiply, we won't take into account our left prefix, and if i is equals to equals to our length minus 1, then we won't take into account our right prefix, and that is,
pretty straightforward, if you think intuitively, if you are at the end, right, you want to find out the product of all the numbers except the last element, that means that you want to find the cumulative product of all the elements till n minus 2 position, right?
## [14:30]
Similarly, if you want to find the product of all numbers except the 0th element, then it is going to be your right of 1, right prefix of 1, which, right prefix of 1 basically would mean product of all numbers from the last till this 1th position, right?
And for all the other elements, which doesn't lie in the boundary, it would be basically equals to this formula, left prefix of y minus 1, right prefix of y minus 1.
And this will make sure that you don't multiply the current element, and you multiply all the other elements, which kind of justifies the product of all the numbers except the 0th set.
## [15:00]
So, let's take a quick poll and understand how many people are comfortable with this solution, and then we'll see.
You can ask questions in the house as well.
Yeah, this is the problem.
So, Gaurav, you're solving this problem that I have just placed in product of ad except self.
Okay, I think 77% are clear, but still...
## [15:30]
I mean, if you have any doubts...
Yeah, yeah, I would explain the answer part.
Yeah, cool.
So, let's say...
This is the formula, right?
The left prefix of i minus 1 into right prefix of i plus 1 for my i-th index.
So, what does this say is...
## [16:00]
So, let's say this is my index, right?
So, there are...
This is the index that you want to find, and there are some elements to its left, and there are some elements to its right.
So, what are you trying to say is, find me, find me the product of all the numbers.
Because what do you want to find?
You want to find all the numbers.
You want to find the product of the entire element, bearing this, except this element, right?
So, you want to find the answer for this element.
What do you want to say is, find me all the product...
Like, find me the product of all the numbers from the start to this index, to the previous index of me.
So, let's...
How would you find that?
Left prefix of i minus 1 would give you that, right?
## [16:30]
And then, you also ask for, find me the product of all the numbers, which is like one position to my right.
That is product of i plus 1.
Sorry, right prefix of i plus 1.
So, that will basically give you product of all numbers from here to the last, right?
So, that you will get by right prefix of i minus 1, and this you will get by left prefix of i minus 1, right?
So, once you have these two things, which are already pre-computed, you can simply multiply it, and that would give you the product of all the numbers of that array, except this element.
Because, anyway, you didn't calculate for this element, you didn't multiply your multiplication.
So, all what you did was, you took this, and you took this answer, and you got your answer.
## [17:00]
I think it's pretty simple and straightforward.
Is this clear now?
See, it is, again, like, you want to find the product of all the numbers, except that one particular element, right?
So, for that particular element, what I'm doing?
I'm saying, product of all numbers to my left, product of all numbers to my right, and multiply these two numbers.
So, this is my, let's say, this is my current index, right?
So, I'm saying, to my left, give me the product of all the numbers, that you will get by your left prefix array, right?
And to my right, give me the product of all numbers to my right, that you will get from the right prefix array.
So, you get whatever you get from the left, and whatever you get from the right, you just multiply it, and that will give you the product of all the numbers bearing this number, because this number you didn't consider.
## [17:30]
I hope this is clear now.
Okay?
I think 89% are cool with it.
Cool.
So, I already did a write-on, right?
You want more test cases?
Okay, we'll, I don't want to take a 0, because 0 would be very trivial.
Let me take some other, let's say, 5, 1, 3, 8, 9, something like that, right?
## [18:00]
So, what is, this is, what is there going to be left prefix going to be?
It is going to be 5, 5, 5 is a 15, 15 is a 120, 129 is a 1080, right?
What is there going to be right prefix?
It would start copulating it from the right.
So, it should be your 9, then it is going to be 9 into 8, 72, 72 into 3, I think is going to be 216, right?
And then 216 into 1 is going to be 216, right?
And then 216 into 5, it is, I think, going to be 1080, yeah, because these numbers are always similar, right?
Okay.
## [18:30]
Cool.
Now, you want to find the answer, right?
Your answer, right?
So, for this index, what is going to be your answer?
Your answer is going to be only this.
That means, product of all numbers from the start to the end.
So, that will be 216.
Similarly, for the last index, what is going to be your answer?
Your answer is going to be this index, that is 120, because it says, product of all numbers from this part to this part, right?
Now, for this index, this index, and this index.
For this index, what is going to be your answer?
Your answer is going to be this, this one, right?
5 into your right prefix, that is 216.
## [19:00]
So, basically, I'm saying 5 into all the numbers that lies to my right, like the product of all the numbers that lies to my right.
And that is being given by your right prefix, because if you want to find the product of all numbers from this to this, this is what your right prefix gives you, right?
This is what your right prefix gives you, right?
Similarly, if you want to find this, this will be equals to your, so, basically, you have to find out, so, let's say, this is your index, right?
So, you have to find out your LP, right?
So, LP of i minus 1, so, this is 5, right?
So, it will be 5 into whatever lies to your right, that is 72, right?
And so, what I'm trying to say is, for this index, what is index?
## [19:30]
I have to find the product of these two numbers, and I have to find the product of these two numbers, and I have to multiply something.
So, that's what I did.
So, I got the product of these two numbers from this position of the LP array, and I got the product of these two numbers from this position of the RP array, right?
And I just multiplied it.
Very similarly, you can do this for this index, and it will also give you the correct result.
So, let me write the code, okay?
Let me write down the code quickly, so that, you know, it makes a little bit more sense to you.
So, let's say I've gotten this, got this input array, and let's have this function, and I've been given this array, right?
And let's say the int n is equals to the length, right?
Okay?
So, now what I'm going to do is, I'm going to take, like, three arrays.
One is going to be my, let me fix them, right?
## [20:00]
Which is going to be new int of n.
Then, I'm also going to similarly take a RP, which is going to give me a new int of n.
And similarly, I also have to write an answer, right?
So, in answer, as equals to new int of n.
Cool.
So, what I'm going to do is, I'm first going to calculate my LP, okay?
So, what I'm going to do is, my LP of 0 would be my ARR of 0, right?
## [20:30]
Very similar to calculating the prefix logic int of i equals to 1, i less than n, i plus plus.
LP of i is going to be my LP of i minus 1 into ARR of i, that is the current element.
Now, calculate RP.
So, it is going to be, my LP of n minus 1 is going to be my ARR of n minus 1.
And, I'm going to start from the back, i equals to n minus 2, i greater than or equal to 0, i minus minus.
LP of i is equals to, sorry, this is RP, right?
## [21:00]
Calculating the RP.
RP of i is equals to RP of i plus 1 into my current element.
Once that is done, I have got my RP and LP, I will calculate the answer, right?
And, and then, I will return the answer, okay?
So, what I'm going to do is, I'm going to say, okay, for int, i equals to 0, i less than n, and i plus plus, okay?
## [21:30]
I'm going to run this loop, and I'm going to get my left product, right?
So, what is going to be my left product?
My left product, so, if my i is equals to equals 0, my left product is going to be 1.
That means, my left product is going to be discarded.
There's nothing on the left.
Else, it is going to be my LP of i minus 1, right?
Similarly, my right product.
And, please understand, that in this left product and right product, I'm not including my current element.
And, that is how, if I multiply left product and right product, I get the product of all the numbers of the array, including, excluding myself, okay?
## [22:00]
Similarly, if i is equals to equals to n minus 1, I ask this question.
If it is true, then we have 1, because there's nothing to my right, so I don't need to consider it.
Otherwise, it is going to be rp of i plus 1, okay?
Now, what I simply do is, answer of i is equals to my left product into my right product.
And, I get on the answer.
This is the code, and it works in o of n time, right?
To build the LP array.
Then, to build the rp array, you take o n time, right?
## [22:30]
Then, to construct the answer, you take o n time.
So, total, it gives you o n time, time complexity.
What is going to be your space complexity?
Your space complexity is going to be also of n, because you are taking three arrays of linear sizes.
I mean, I am not considering the answer, because the answer anyway, you have to return it.
But, other than the answer, you are only taking into account, you are creating two extra arrays.
That is our LP array, rp array, which is our switcher of size n.
So, it is o of n plus o of n.
That is also o of n, right?
That is also the space complexity.
Linear time, linear space.
We are not considering answer as this extra space, because answer anyway, we have to return.
So, is this code, whatever we have seen so far, is clear to you?
## [23:00]
Is it clear to you?
We calculated like LP, we calculated rp, and then we calculated our answer.
If you have any doubts, put it down in charts.
I can see 80% are good, but still, if you have any doubts, there is a good time to put that in charts.
These are very, very basic concepts.
What you can do is, you can take, like after this class, you can sit with a few elements, a few examples of your own, and you can dry run it, right?
## [23:30]
Because it is very intuitive.
So, again, just to simplify things, I am, like, taking two arrays, that is LP, and the other array is rp.
So, at an index, just focus on one index, right?
So, if I say that, if I have an element x, right, in LP of i, what does that mean?
## [24:00]
That means that, that means that, all it is, this x is basically, your cumulative product of all the elements to the right side of x.
Okay?
Okay?
Now, consider this same element, that is x, consider the same element x, which lies at index i, right?
Now, for rp, if you go to this particular element i, and you see that element is x, what does this x denote?
This x denotes that this is the, this is the cumulative sum of all, sorry, cumulative product of all the elements to its right, okay?
## [24:30]
And, obviously, I mean, the sum of this particular original array, right?
So, now, my answer i, answer i, at this element, is basically about this particular product into this particular product.
So, if you multiply this particular product into this particular product, you get the product of all the numbers of the array, except this array, except this current element.
Is this now clear?
So, again, when you're doing answer i, right, when you're doing answer i, for this particular index, right?
So, you want what?
You want the product of all the numbers, except that particular number.
So, what you're doing is, you're saying, okay, give me all, product of all the numbers that lie to my left.
## [25:00]
Product of all the numbers that lie to my left.
Where, from where are you getting this?
In constant time, you're getting this from here, right?
Then, you're saying, okay, give me the product of all the numbers that lies to my right, right?
And, how are you getting that?
You're getting that from this rpi, right?
And, once you have this, once you have all the numbers, once you have this, that all the numbers that lies to its left,
and all the, product of all the numbers, to its left, and product of all the numbers that lie to its right,
and you multiply it, you get the product of all the array elements, except this current element.
I think this should be clear now.
## [25:30]
Logic of calculating lp is very easy.
I mean, it's very similar to prefix sum, right?
So, what does lpi mean?
So, lpi is basically product of all elements from 0 to i.
Similarly, from index 0 to i.
And, what is rp of i?
rp of i is product of all elements from n minus 1 to i.
That is, from the end to that particular index, and lp is just the opposite, from the start to that particular index.
I mean, we saw what prefix sum was, right?
## [26:00]
We understood prefix sum in the last class.
It is very similar to that.
Here, prefix sum was all about that.
So, prefix sum was all about this lp only.
Here, we also have this prefix product from the right to left as well.
Things are clear, right?
Let's take a quick poll before we move forward.
I would highly recommend you guys, whatever I'm teaching you, just sit with those problems.
Before jumping onto the homework problem, especially guys who are having a travel understanding certain things, because these are very basic things.
Just sit with the problems that I've already taught.
## [26:30]
And, if you have any doubts, try to, like, think of some examples and try to dry run the code that I've taught, the algorithm that I've given you.
And try to dry run that, right?
With that particular example.
Still the time it is clear to you.
Until the time you're absolutely sure it works.
And then try to code it out three, four, five, six times.
It gets absolutely, you know, embedded in your head.
Okay?
Cool.
Okay.
So, now, there are a couple of optimizations that we can do to this problem, right?
I mean, I really don't want to get into the optimization.
Otherwise, we won't have time for the other problem.
But, one of the optimization that can happen is, we don't really require, we don't require this LP array and we can only live with the RP array, right?
## [27:00]
I mean, we don't need to construct this LP array.
Because, you will see how it is.
You can modify our code and you will see why don't we require this LP array.
You can.
So, what we will do is, just as I told you, that, okay, I'm not going to calculate LP.
So, I'm going to remove.
Okay, let me not remove it.
Let me scratch off.
Let me scratch off.
So, you are calculating LP here, right?
So, what I'm going to do is, I'm going to mark those things in red, which are not needed.
Okay?
So, we don't need to define the LP array.
## [27:30]
So, I'm removing it.
Right?
Then, I don't need this.
This entire LP computation, I don't need it.
Okay?
I need, still need the RP.
Okay?
Now, while calculating the answer, I need the left product.
Right product, I would anyway get from the RP, right?
But, how would I get the left product, given the fact that I've now removed this LP from my code?
You can get that easily.
All I would do is, all I would do is, I would also remove this.
And, I would basically have a variable called product, which I would initialize to 1.
## [28:00]
Right?
And, this would be, my left product will basically be equals to my product.
In other words, we can make it even simpler.
And, what we can do is, we can remove this.
Right?
We can remove this.
And, we can define our left product outside.
This loop.
Okay?
So, what we'll do is, our left product, we would initialize it to 1.
And, at the end, what we're going to do is, once you're done with the answer calculation for that particular index, you would simply do left product into, I mean, left product is equals to left product into my current element.
## [28:30]
And, my current element is going to be answer of, so not answer, answer is not the current element, that is like the array, right?
Array element.
So, it is error of, so what I'm doing is, instead of constructing a left product array, I am calculating the cumulative product from left to right on the go.
Because, anyway, to have the answer array, I have to traverse from left to right.
So, instead of doing the traversal one separately for having the left product array, what I'm doing is, as I'm doing the traversal from left to right for the answer array, on the go, I'm calculating the left product.
## [29:00]
But, I would still need the right product, I would still need the right product, I cannot compute the right product on the go, because it is from right to left, it's in a different direction.
Make sense?
I mean, again, when, so understand this, when you're trying to calculate the left product, it is from this 0, this is 0, this is n-1, yeah.
So, for the left product, the direction of calculation and computation is this, right?
For right product, direction of computation is from n-1 to 0, so it is from right to left.
But, for your answer, again, the direction of computation is from your left to right, that is very similar to your LP, right?
## [29:30]
So, what I'm suggesting is, instead of creating a separate LP array and storing the values and creating a separate array in itself, you would simply calculate the value for all the product elements, like, till the current element, on the go, since the direction of both these traversals are same.
But, we cannot do the same for rp, because for rp, the direction is different, right?
So, therefore, we need pre-computed values for this rp array, like, let's say we are at this position, right?
So, let's say, again, let's say we have this array, right?
Let's say this is our index, i, okay?
So, what we need?
We need all these blue values, like, all the elements that are there on the left, and we need all the right values, like, all the elements that are there, right values, that are all the elements that ties to his right, okay?
## [30:00]
So, when we are, like, so, this is the answer that we are calculating.
So, when we are calculating the answer, as we are moving from left to right, we can also keep on calculating our LP as well, I mean, our lead product as well, right?
As we are moving along with the answer, we can also keep on calculating our lead product as well, and that is exactly what we are doing, right?
That is exactly what we are doing in our code, where we are initiating our lead product to one, and then we are keeping, along with the answer, we are also keeping on updating our lead product, calculating our lead product, right?
Because, let's say, at this index, we have from here, we started from zero, and we reached this index, and we kept on calculating the lead product on the go, but we don't know the right product, right?
## [30:30]
To calculate the right product, we need to have three computed values, right?
Because this direction is completely the opposite, and we haven't traversed, we haven't seen these elements yet, like, when I'm standing at i, I haven't seen these elements yet, I haven't seen these elements yet, I haven't seen these red elements yet, in order to, like, come up with a value of the right product.
So, that is why we would still need an array, we would still need an array for the right product, but for the left product, we can get away with creating a separate LP array, and that would be a slightly better time complexity, not time complexity, but that would be a slightly slight optimization that we can make, so, that will bring my, that will remove this on for creating the LP array, right, and then also for the space, we will be saving out some extra space, right?
## [31:00]
But your time complexity and space complexity would still remain O of N, right, this is, this you can't do much, I mean, time complexity is anyway going to be O of N, right, you can't do anything better, but your space complexity will also be O of N, just because you have taken an extra RP array, I mean, the right product array, right?
Okay, so, are things clear, like, why we can remove the left product array, because these things are very fundamental things that I'm trying to teach you.
If you understand these things well, then you would be able to understand the other harder problems on two-pointers, like, what is this left prefix, right prefix doing, cumulative sum,
## [31:30]
why we can, why we don't need the prefix sum, like, for the left product, simply because we can calculate it on the go, right?
Let's take a quick poll, and in the meantime, you can put in, put on chats if any doubt you guys have.
Left product is calculating, it's just prefix product, right?
## [32:00]
You understood prefix sum, right, Ritik?
Okay, why not take the start index of left suffix as one, and end index of right suffix as one, yeah, we can take that as well.
But, I mean, if you want to do that, then, yeah, I mean, I can do that, but, like, I don't want to confuse other people, so that's why I'm not answering a question properly, but yeah, you can do that.
Like, I got your point, what you're trying to say.
No, we don't need separate LP traversal, that's what we told, that's what I showed you, right, because since we are calculating the answer, right, on the go from left to right, so that's the only reason we don't need to, like, again, go and calculate the left LP separately.
## [32:30]
Like, on the go, for the answer, we can calculate it, right, cool.
So now, another optimization that can come over here is, now we have a right RP, right, that is the right prefix, or the right product, or whatever is it, right?
And for this is the only reason, our space complexity comes out to be O of N, okay?
I mean, it's time complexity, you can't do anything about it, because, like, you have to traverse all the elements in the area, and you cannot bring it down from linear, right?
So that is fine, but for the space, we are still taking an extra space, again, I'm not considering my answer array as extra space, because anyway, I have to build that answer array and return it, right?
## [33:00]
So we only consider spaces which we auxiliaryly create, so these are called auxiliary spaces, right?
What are auxiliary spaces?
Auxiliary spaces are extra spaces, which are not included in an answer, right, but still we create that, which provides a helping hand to formulate our answers, all answers, right?
So therefore, your RP, LP, these are all auxiliary spaces, you would hear this term a lot, and anybody would be reading to editorials, you would come across these terms, right?
But your answer is not auxiliary space, your answer is a space that is required, like, you have to return the answer.
You have to construct the answer array, right?
## [33:30]
So therefore, what happened?
Yeah, so, so therefore, answer is not, you know, taken as an extra space, but our LP and RP array are taken as extra space, right?
Now we have removed LP, but we still are using RP.
So can we remove this RP as well?
Like, can we come up with a solution where we can basically, where we basically don't use any extra space or any auxiliary space at all, right?
So in order to do that, what we can do is, we can leverage this answer array in itself, right?
Because one thing to what we are sure, we somehow need some form of RP, I mean, at a particular index, at a particular index, right?
## [34:00]
Left product, though, we would anyway calculate, that is easy, because we calculate it on the go, we don't need to store it separately.
We can just have a variable that can store all the elements that lies to the, all the product of all the elements that lies to its left, right?
But for product of all the elements that lies to its right, we need to store it somewhere.
We need it stored, right?
But instead of storing it in this right prefix, what if we store it previously in the answer array itself?
So what I'm trying to get at is, instead of, again, let me go back to that code.
So, again, LP is not required, so we will not take this into account.
## [34:30]
Now let me snatch the RP code as well, with a blue dot.
This will show you that the levels of optimization that we're doing.
So the first level of optimization was removing the LP array marked by red, and now we are removing the RP array, which is marked by blue, right?
So here, instead of calculating the RP, right, what we can do is, we can do the same thing, but in the answer array itself.
Let me see how it can be done.
Okay.
So, calculate RP, but populate in answer array itself, so that you don't require any extra space.
## [35:00]
Right?
So, your answer of n minus 1 is going to be your array of n minus 1, right?
And you're going to do the same thing, where you're going to say, your answer of i is going to be answer of i plus 1 into your arrow of i.
So, basically, what I'm saying is, you're storing, instead of storing it in RP, right, whatever you were storing in RP, instead of creating a separate array, you're storing that now in the answer array itself, right?
## [35:30]
So, now, when you would be actually calculating the answer, right, over here, your right product, your right product would be your answer of i plus 1.
Simple, right?
Because, now again, let me show you how it is working.
So, let's say, we have this array, right?
And, let's say, this is the answer array, right?
And this answer array, you have calculated the RPs, right?
So, this is your stage 1, where you have calculated the RPs, right?
## [36:00]
So, this will contain some elements.
Let's say, if it contains x, right, at this integer i, this would mean product of all elements from, like, basically this.
Like, basically, this will mean this, this part.
Okay?
So, x will denote this part.
Like, product of all the elements that lies in the, this blue area, right?
Now, stage 2, where you would be actually calculating actual answer.
Like, when you would be actually calculating the answer.
Now, what you would do is, your answer is already filled up.
## [36:30]
That's fine, right?
Your answer is already filled up with elements that would have been already filled up in RP, right?
You don't get confused with that.
What are we going to do here now?
Here's the answer.
And we are now going to traverse from left to right, okay?
And what you're going to do is, we are just going to say, okay, let's say, let's pick any one element, right?
Let's pick any one element, let's say, this index, right?
So, when we have reached this element, we know for a matter of fact that, and for all of these elements to its left of i, we already have the actual answer, okay?
We already have the actual answer that we need to return, all the elements to the left of i, because since we have reached i, we have calculated, like, for, like, calculated for the actual answer for all those elements.
## [37:00]
By actual answer, I mean the product of the numbers without that number, my product of all the numbers without that particular number, right?
But this r, this r, so again, this is actual answer.
But this r, this red part, that is to the right, this, this part we haven't traversed yet, right?
We are yet to find the actual answer for this part.
So, what will this part contain?
This part will exactly contain what would, what my RP would have contained, right?
That is, product of all numbers from, like, product of all numbers that lies within this h, right?
## [37:30]
So, now, what I'm trying to leverage is, within the same array, I can divide this array into two,
chunks, and I can get, I can leverage my RP, like, my RP product, right?
As well as, whatever answer I have to return.
So, my answer i, at this particular index, is going to be my left product, right?
So, left product is what?
Left product is just a variable, we don't need to store it, we can just calculate in the go, just as we did for a prefix sum.
This is easy, right?
Just as we saw in this code, right?
Left product is just a variable, so you don't need to store for it.
Left product into your, into your answer of i plus one.
Because your answer of i plus one still stores exactly the same your RP would have stored.
## [38:00]
So, instead of doing RP of i plus one, instead of doing RP of i plus one, you do this, and as a result, you store the, you save out the extra space.
So, now, the only extra space you require is the answer of i, and therefore, your time, space complexity comes out to be constant, because you don't require any extra space to solve this problem.
So, we started using an LP and RP, we removed the LP, and we saw that, since we are traversing in the same direction, we can calculate the left product on the go, and for the RP, yes, we need some space to store the RP, but instead of creating a separate array to store the RP, why not first store that in the answer itself, and then try to fill the answer from left to right?
Is this, question clear?
## [38:30]
Is this, now, is this solution clear?
This is like a constant space solution, but with O of n time complexity.
But why is not TC going down?
TC, how will it go down?
I mean, how will the TC go down?
Ask yourself.
You have to build the answer array, right?
So, to build the answer array, you have to traverse all the elements of the array, na?
So, how can you bring it down from when?
You cannot bring it down from when.
Is this thing clear?
## [39:00]
So, now, this is a good time to actually, yeah, this is making the space complexity better, right?
Time complexity is anyway going to remain the same, na?
Because you have to traverse the array once, twice.
This is a good time to ask questions.
But this is actually an easy problem.
Like, this is a read code medium, but this is like an easy medium problem.
Okay, you guys are just starting out, so don't be too scared with it.
Okay, any doubts or you can move forward to the next problem?
I have written the code, so I won't be wasting time to, like, code this out.
## [39:30]
I have wasted, I will again paste the solution here, I mean, the code here.
Oh, sorry.
The question here.
So, this is the code, right?
This is going to be a code.
And you can just code it out.
It's better that you code it out instead of me coding it out.
And let me know if you're facing issues.
Yeah, but we are not considering answer array because answer array is something that we anyway have to return.
That's what we talked about here, right?
This is this entire context of auxiliary spaces just exactly about that.
Because answer array, anyway, we have to return, right?
So, answer array, we don't consider it as extra space.
We only consider those things as extra space, which are extra to our answers.
## [40:00]
And that is exactly what we call auxiliary spaces.
No, you can code it later, like, no need to code it now, but by tomorrow you should code it.
There shouldn't be a gap of more than 24 hours, otherwise everything will go out of your mind.
But anyway, you have the recording, so that works better for you.
Again, same question, same thing, Dinesh.
I'm calculating LP just like I was calculating prefix sum.
If you haven't attended previous lecture, go and attend that first.
There I covered prefix sum.
If you understand prefix sum really well, this prefix product is exactly the same.
Instead of sum, we are doing a product.
## [40:30]
Okay.
Cool, let's move on to the next problem, because the next problem is actually, it's a tough problem.
Like, this was an easy problem, but we, like, took around one hour to understand this problem.
But this is, this is a tough problem.
Okay, but I don't want to scare you guys.
I would make things easier for you, so don't worry.
But this is, like, I don't know how many of you have heard of it, but this problem is, like, the OG problem of two-pointers.
Like, you cannot call yourself a two-pointer expert, or you cannot call yourself, you cannot say, yeah, I've solved, I've solved, I've seen all the patterns of two-pointers.
Unless and until you have solved this problem, right?
And don't worry, this problem, even I couldn't get to the optimal solution myself.
## [41:00]
I mean, this is, it's like a mind-boggling problem, okay?
So, even when I first came to solve this problem, like, when I first saw the approach, I was able to solve the problem, obviously, in my own way.
But, like, the most optimal approach is going to be over your mind, right?
Okay, cool.
So, let us see that we are given an array, okay?
And, let's say, the array is 42035, okay?
Just give me one second, I'll do someone knocking on the door.
## [41:30]
So, we are given an array, right?
## [42:00]
So, if I just talk about an array, you won't be able to understand it.
Let me draw some things.
I'm very bad at drawing, but let me try to draw a few things for you.
So, let's say there are buildings, okay?
So, these are all height of the buildings at that position.
So, let's say the first building has a height of 4, okay?
Then, comes your next building, which is a height of, let's say, 2, okay?
Then, next building has a height of 0, so I'm just, I just can't draw anything, right?
## [42:30]
It is at the sea level, right?
Then, your next building has a height of 3, right?
And then, your next building has a height of 5.
So, the first building has a height of 4, next building has a height of 2,
next building has a height of 0, next building has a height of 3,
and the next building has a height of 5, okay?
So, now, imagine that there are rain falling.
There are like, there are heavy rains.
There are heavy rain fall, something which is not happening right now,
but, yeah, let's just assume that there is heavy rain fall, right?
## [43:00]
On these buildings.
So, when there is going to be a heavy rain fall on the top of these buildings,
some of the water is going to be trapped, right?
Now, what I mean by that is, let us say,
okay, there was water, let's say there is rain fall here,
and there is some water here, right?
So, this water is not going to be trapped on top of this building,
because it would drain away, right?
It would fall here, and it will fall here.
This is like, very logical, right?
So, there is going to be no water on top of this building, right?
And very similar to this logic, for this building,
## [43:30]
and for this building, the buildings that are on the edges,
there is going to be no water on top of them,
because anyway, the water is going to slide down to this other side.
The buildings that are going to face issue
are the buildings that lies in the middle.
These are these buildings, right?
So, here, if you see that for this building, right?
So, first of all, let's understand where will the waterlogging happen?
The waterlogging will happen all here, right?
So, there will be waterlogging all across like this.
## [44:00]
So, this entire part is going to be waterlogged.
This is going to be the same height.
I mean, if I want to draw this,
let me draw it with red.
Yeah, so this is going to be the same RAR.
This is going to be the height, okay?
So, let me just draw it in a proper way.
So, what we have to report is,
report back is, as answer is,
## [44:30]
the,
okay, so what does we have before I also got zoned out?
We have to compute how much water it can trap after raining, right?
So, basically, what we have to do is,
we have to find, okay,
what is the water that was trapped on top of this building?
In this case, it is zero, right?
So, for the first element,
so the first building,
so let's just building one, two,
this is three,
I mean, there's nothing,
four and five, right?
So, for building one,
we know that there is no water on top of it,
and for building five,
there is no water on top of it.
What about two, three, and four?
So, for building two,
for building two,
how much water is on top of it?
## [45:00]
So, to calculate that,
let me,
you can say,
this is the amount of water,
this is the amount of water
that is trapped on building two, right?
So, this is how much,
how can you calculate this?
So, this is going to be
the height of this building,
the height of this building,
minus this height, right?
I mean,
the height of this building,
that is your four,
right?
The height of this building is four,
height of this building is four,
so four minus the current height
of this building,
that is two,
so that is equal to two.
Now, for this building,
for this building,
what is the,
what is the total number of water
that is there on top of it?
## [45:30]
So, that is,
entirely this, right?
This part,
right?
So, this is how much?
This is exactly the height
of this building again,
because these are all
at the same level,
so the height of this building,
that is four minus zero,
because this building
has a height zero,
so there is entire water,
so this is four, right?
Similarly,
for this building,
the height,
this part is going to be
the total number of water,
right?
So, this is going to be,
again,
the height of this building,
that is this building,
that is four,
minus the height of
this building,
that is three,
right?
The height of this building is three,
## [46:00]
so that is one.
So, what is the total
water that is trapped?
This part,
this part,
and this part,
right?
That is two plus four
plus one is equals to seven.
So, for this answer array,
we have seven,
right?
So, we have to give the
total number of trapped
rainwater,
right?
And to get this total,
like this,
get this total blue area,
right?
To get this total blue area,
what we did is,
to get this total blue area,
we divide it,
we followed an approach
where we divide it
for each building,
like what is the total
number of water
that we have on top
of each building,
right?
So, for this,
we calculate it as this,
then we calculate it for this,
then we calculate it
for the third building,
## [46:30]
and we got our answer,
right?
Let us see another example.
I had another example,
I guess,
let us take another example,
so things will be more clear.
Let's say 4, 0, and 6,
okay?
So, this means
a building of 5, 4,
0, and 6,
okay?
So, this building,
this is the first building,
it has a height of 4,
and this is the height of 6,
okay?
And this is the height of 0.
So, what is going to be
the water logging?
The water logging
is going to be exactly this,
right?
Now, how do you calculate this?
How do you calculate
this entire quantity of water
that has been formed over here?
## [47:00]
How do you calculate it?
So, what we do is,
we say, okay,
what is the water quantity
on top of building 1?
It is 0.
Similarly, for 3,
it is also going to be 0
because there on the boundaries,
they're going to slide down,
right?
So, it's corresponding left and right.
So, the only thing
we need to calculate
is for 2.
So, what is going to be
the body,
the total amount of water body
on top of building 2?
that is basically
this height,
this height,
that is 4, right?
Yeah.
So, 4, right?
So,
## [47:30]
just a second.
Yeah.
So, 4 minus
the current height, right?
That is,
because the current height is 0.
So, 4 minus 0 is 4.
So, the total answer
for this is 4.
That is,
this part is basically
gives you the value 4.
Is the question clear?
What are we trying to find?
I think I've explained
the problem
in the best possible way.
I will also place
the problem link
in the chat.
## [48:00]
This is called
a trapping inverter problem.
One of the very famous problems.
You see
it when asking companies
left and right.
Okay,
it's a very famous problem.
Cool.
I think most of the people
understand this, right?
Okay.
So,
okay,
what if
one building at height 1
and one building at height 6?
You mean something like this, right?
So, in this case,
your answer would be 0, right?
Because there is no water
that can be top of this
because this will slide down
from here
and there can be no water
that can be trapped
on top of this building
because it can slide down
on the other side.
So,
the trick,
the first trick
to solve this problem is
consider
## [48:30]
like for each building,
for each building,
what is the amount of water
that is on top of it?
So,
if we can calculate
that what is the amount of water
that is going to be
on top of each building,
we can easily calculate
the total amount of water.
So,
you have to start
thinking it in the perspective
for each building.
So,
if this is my current building,
what is going to be
the amount of water
on top of it?
And if I do it
for all the buildings
and I add it up,
I will get my required answer.
So,
that's what we just saw.
Okay?
Now,
let us build a gel intuition
of this problem.
For that,
let's take an example.
Let's take this example.
Let's take this example.
406.
So,
one thing is for Shior
## [49:00]
that the boundaries
there will be no water
so for that
we can safely say
that it is going to be 0.
It's all going to be
so for this building
which has a height of 0,
right?
What did we see?
I mean,
how did we calculate?
Like,
we saw,
I mean,
it was very,
realistically,
we could see
through our eyes
that this is 4 minus 0
is equal to 4
but how would you
calculate it programmatically?
How would you come up
with that formula?
The answer is very simple.
The building
that lies to its right,
okay?
and the building
that lies to its left
and the building
## [49:30]
that lies to its right,
whichever of these two
has the minimum height,
this is going to
be the water body
that is going to be
clogged on top of me,
right?
So,
for this example,
I had a building
of height 4
and I had a building
exactly to my right
of height 6.
So,
the water body
that is going to be
on top of me
is going to be
the height of the
minimum building.
Makes sense,
right?
Because otherwise,
if it rises above
this level,
it is going to
slide down,
right?
I mean,
## [50:00]
it cannot hold
more water
because it's
very intuitive,
right?
I don't even know
how to explain it
up at this point
because if the
water level rises
above this,
then it is going
to flow to its left,
right?
And then it cannot
hold in this
particular hole,
right?
So,
therefore,
one thing here
is for sure
that for a
particular building
I,
it has to be
the minimum
height between
my left
and right,
okay?
Now,
let us see,
just take another
example,
where the height
of the first
building is 4.
The height
of the first
building is 4.
The height
of the second
building is 1
and the height
of the next
## [50:30]
third building
is 6.
So,
in this case,
in this case,
what is going
to be my
minimum element?
The minimum
element is 4,
right?
So,
obviously,
the water
body that
is going
to be here
is going
to be 4
but the height
of the current
building is 1,
right?
So,
we have to
subtract that,
right?
We have to
subtract that.
So,
that will be
4 minus 1
is equal to 3.
So,
so far,
we have come
with a formula
where we can
say building
of i or the
water body
or the amount
of water
that has been
trapped in a
particular building
is minimum
## [51:00]
height of your
left building
and your right
building minus
my current
height.
That is the
current height
of the building,
right?
This formula
we can save.
But hang on.
When I say
left and when I
say right,
is it going to
be my immediate
right and
immediate left?
No.
How?
Consider this
example.
Well,
let's say,
okay,
can I
take this
example?
Okay,
let me
take this
example.
## [51:30]
Let me
construct
a few
buildings.
Okay.
These are
the buildings.
Let's forget
about the
heights but
just try to
understand key
buildings are
like this.
So, for this
particular building,
so what is going
to be my
waterlogging?
First, let's
take a look at it.
## [52:00]
The waterlogging is
going to be
somewhere like
this.
Right?
Right?
And if I
want to
draw a line,
this will
be this.
So, I
should have
drawn dotted
lines but
anyway,
just to
indicate that
this is the
height.
Now, let's
consider this
building.
So, for this
building, if I
want to calculate
this area, that
is what is the
amount of water
that lies on the
top of my
building, it
has to be the
maximum height
## [52:30]
of the
building to
my left.
Right?
So, which is
this height of
the building in
this case and
the maximum
height of the
building to
my right.
So, here what
you are saying
is this left
and right.
Just consider
on these two.
What are these
left and right?
Here we saw
that it is just
the immediate
left, like the
building that
lies just to
its left and
the building
that lies
just to its
right.
But if you
do, if you
apply this
formula, you
can understand
that this is
going to give
me a wrong
answer.
So, what I
am trying to
## [53:00]
say is for
a particular
building, if
you want to
calculate the
amount of
water that
lies in the
top of a
particular
building, what
we have to
find is, we
have to say,
okay, what
is the
building, what
is the
building that
lies to my
left, right,
which is the
maximum height
and what is
the building
that lies to
my right, which
is the
maximum height.
Okay.
So, let's
say, yeah.
So, the
minimum of
these two, the
minimum of
these two will
## [53:30]
give me this
height, this
entire height,
let me draw
it in with a
different, the
minimum of
these two will
give me this
height, but I
have to calculate
this height.
So, therefore,
it would be
like whatever I
got, let's say
this is x,
let's say this
is x, so it
is going to be
my x minus
x minus my
current height,
I mean, my
height.
Okay.
So, again, to
calculate the
amount of
water for a
particular building
height, I would
ask myself, what
is the maximum
## [54:00]
height of the
building that
lies to my
left?
I will also
ask, what is
the maximum
height of the
building that
I have seen
that lies to
my right?
right?
What is the
maximum height of
the building that
lies to my
left?
And what is the
maximum height of
the building that
lies to my
right?
So, let's call
it left and
let's call it
let's call it
left max and
## [54:30]
let's call it
right max.
So, then I
can say my
building I is
equals to my
minimum of
left max and
right max.
When you do
this, when you
do this, this
gives you this
entire part, but
you have to
find this part
because this is
your height of
the building.
So, therefore,
you have to
subtract your
current height minus
my height,
minus my
height that is of
the building
high or you
can say height
high or whatever
is it, whatever
the input array
is being given.
So, that is
your height.
## [55:00]
Right?
Is this thing
somewhat, somewhat
clear?
Like, are you
able to intuitively
think that why
is this working?
This is not
programming.
This is basically
basic intuition,
basic, very
common sense.
Whatever water,
what is the
maximum height of
the building that
lies to your
left, the
maximum height of
the building that
lies to your
right, whatever
is going to be
the minimum of
those two.
Because we are
taking the
minimum because
the water level
will be till
that.
After that,
it will overflow
minus my
current height.
I see 94% of
the people understand
this, which is
very good.
## [55:30]
Yes, I want
more test cases.
Thanks, Rupesh.
This is the kind
of a problem which
would get more
clear with test
cases.
So, 40608.
So, let's say
this height of
this is 4,
then this is 0,
then it is 6,
then it is 8.
So, 40608.
Let's first
calculate what is
going to be the
water, total amount
of water.
So, 1 will be
here, this entire
part and the
other will be
this entire
part.
Aren't there
going to be any
other part?
## [56:00]
No, I don't
think so.
There's not
going to be
anything.
Now, using this
formula, we just
figured out, let
us try to
calculate what is
going to be my
answer.
1.
So, let's calculate
for each
building.
Let's calculate
for building
0.
For building
0, we will
say, okay,
anyway, we know
for building 0,
it's going to be
0, but let's
try to use the
formula and see
whether it gives
us 0.
We say, okay,
what is the
left max that
we have seen?
That means,
what is the
building that
lies to my
left?
what is the
maximum height
of the building
that we have
## [56:30]
seen so far on
my left?
That is 0.
So, it is going
to be my
minimum of 0,
comma, what is
the maximum
height of the
building?
What is the
maximum height
of the building
that I've seen
on my right?
8, right?
But understand
this once, okay,
we'll come back
to that.
Minimum of 0
and 8 is 0,
minus 4, that
is going to be
minus 4.
So, minus 4,
anything less than
0, we are going
to neglect it.
So, this is,
we will take
as a 0.
Anything less than
0, it is
practically impossible.
So, we'll take
that as a 0.
## [57:00]
Now, we calculate
for building 1,
right?
So, it is,
you again ask,
what is the
maximum height
of the building
that we have
seen so far
in the left?
4.
What is the
maximum height
of the building
that we have
seen so far
to my right?
Answer is 8.
Minus, what
is my current
height?
0.
So, it is 4
minus 0 is
equal to 4.
So, this is
like a, this
is 4, okay?
This is 0.
Building 2.
Minimum of,
what is the
maximum height
of the building
that I have
seen so far
## [57:30]
to my left?
It is,
I mean,
including myself,
right?
Okay, sorry,
one thing I missed
here, this should
have been fooled.
I mean, you can
consider it, not
consider it, but
if you consider
it, then this
negative thing
would come,
but this is
from the
programming
perspective.
Let's
make this
thing easy
for you.
Let's just
say that we
also consider
the current
element.
Like, when
we are asking
hey, what
is the maximum
number, what
is the maximum
height of the
building that
we have
seen so far
including
myself, so I
include myself
as well in
that.
So in this
case, I say
in the first
element, what
is the maximum
height of the
building that
we have seen
so far,
seen so far
till now, to
my left, that
is 4, 8
minus 4, so
## [58:00]
that is your
0, right?
This takes
things a bit
easier.
So this is
0.
Similarly, for
this is very
easy.
For this
building 2, what
is the maximum,
what is the
left max, what
is the maximum
height of the
building that
I have seen
so far till
now?
Till now, when
I say till
now, I also
consider me
as well,
myself as
well, that
is 6.
What is the
maximum height
of the building
that I have
seen so far
to my
right?
That is 8.
And minus,
what is my
current height?
6, 6 minus
## [58:30]
minimum of 6,
8 is 6,
6 minus 6 is
0.
Building 3,
again,
minimum of
what?
Minimum of
maximum number
to my left,
like the
maximum height
to my left
including myself,
that is what?
6, maximum
to my right,
maximum height
to my right,
minus my
current element,
that is 0.
That is 6 minus
6, 0 is 6,
so we get 6.
Just a second.
I drew it
wrongly, this
should be this,
no?
This water
will be there,
no?
## [59:00]
Okay?
6.
Now,
building,
4.
We all know
it's going to be
0 because it's
at the edge,
but let's see if
our answer gives
us the correct
or not.
What is the
maximum height
of the building
that we have
seen so far
including myself
from the left?
8.
What is the
maximum height
of the building
that I've seen
to the right
including myself?
Also 8,
right?
Because there's
nothing to the right
and if I include
myself,
maximum is 8,
right?
Minus,
what is my
current height?
8.
So minimum
of 8 is 8,
8 minus 8 is
0.
What is going
to be the
total water
body?
So that
## [59:30]
yeah,
I think that
was my mistake.
I didn't do it
properly.
Is this clear?
Is this clear
what we're doing?
Is we able
to write on this
code?
Are we able
to understand
what is happening?
Any doubts?
Cool.
We will move
forward.
We have less
time.
We will move
forward.
Okay.
So now we have
understood exactly
what we have
to do.
So for every
building,
what we have
to do is
we have to
calculate the
left max,
right max,
## [60:00]
get the min
of it,
minus my
current type.
That will give
me for each
building and
then I will
just add it
up.
Very simple.
So far so good.
Now how do I
do it
programmatically?
How do I
do it
programmatically?
So now I
understand that
I need something
called the
left max and
I need something
called the
right max.
This we have
already done.
Let's take
this array only.
What example
do you want
to take?
Do you want
to take this
example?
Let's take
this example
only.
40, let
me change
the color
back to
40608.
If you're
paying enough
attention by
that time,
you might have
already figured
out where
we're heading
towards.
## [60:30]
This is our
input array,
right?
So now what
I'm trying to
say is for
each building,
what I'm
doing?
Minimum of
my left
max,
right max,
minus height,
like whatever,
like this array,
right?
So this array,
so that is
R of
height.
we have
to calculate
this left
max and
right max,
right?
Now if you
## [61:00]
want to
calculate this
left max and
right max,
one approach
would be
like traverse
to its left
and traverse
to its right,
but that would
be like a
linear operation
in itself.
Just to get
this right max,
for every
i it would be
on and the
time complexity
would come
up to be
on square,
which is a
very bad
solution.
And we
can definitely
do better.
So what
I'm trying
to say is
when I
would be
running a
loop from
i equals
to 0
to n
minus 1
and we
will be
calculating
building
i,
we have
to ensure
that
building
i's
computation,
like this
formula's
computation
is done
in
constant
time.
Now how
can we
do that?
We have
done this
just
previously
when we
are solving
the
product
problem,
right?
We can
do some
pre-computation.
So basically
what I'm
trying to
## [61:30]
say is,
if we
somehow
do
some
pre-computations
and we
know
beforehand
that
what
is
going
to be
my
left
max
and
right
max
and
have
it
stored
somewhere,
so what
I'm
going to
say is,
this
l max
of i
will
denote
maximum
element
seen
from 0
to i.
Very similar
to the
prefix
product that
I was
saying
the
product
## [62:00]
of all
elements
from 0
to i.
Similarly,
r max
would
denote
max
element
from
n
minus 1
to
i.
That means
from the
last
to the
current
element.
So let
us
calculate
the
l max
for
this.
It
is
4
4
now
it
is
updated
to
6
it
is
still
6
because
it
is
0
and
it
is
8
I
don't
need
to
explain
this
is
cumulative
maximum
right
max
we
will
start
from
the
right
so
this
would
be
8
8
## [62:30]
8
again
maximum
of 0
and 8
is
8
and 8
done
okay
so now
we
have
this
array
now
we
have
this
array
okay
so
now
again
if
I
have
to
write
like
this
if
I
have
to
write
this
formula
instead
of
this
left
max
and
right
max
I'm
going to
do
is
I'm
going
to
say
okay
I
have
an
lmax
array
so
it
## [63:00]
4
comma
8
minus
what
is
the
current
element
0
that
is
4
minus
0
is
4
building
of
2
similar
6
and
8
minus
6
0
building
of
3
minimum
of
6
and
8
right
6
and
8
minus
what
is
the
current
element
the
current
element
is
0
that
is
6
and
building
of
4
minimum
of
your
## [63:30]
left
max
i
right
8
8
8
8
minus
what
is
the
current
element
8
so
8
8
8
minus
8
is
0
and
this
same
answer
right
so
now
you
understood
that
why
I
made
you
solve
that
problem
first
why
I
took
that
as
my
first
problem
and
now
how
easily
again
used
to
use
the
same
approach
you
use
it
for
some
then
use
it
for
product
now
you
using
the
same
approach
for
getting
the
max
from
left
and
right
and
understood
the
previous
problem
you
would
also
know
that
this
l
max
won't
be
required
because
for
a
very
similar
logic
that
## [64:00]
when
we
are
calculating
this
building
i
we
are
doing
a
traversal
from
left
to
right
so
we
can
calculate
this
l
max
on
the
go
instead
of
having
an
array
so
we
can
keep
on
similarly
to
how
we
doing
that
cumulative
from
left
to
right
we
can
also
have
that
maximum
of
all
the
numbers
till
this
current
index
and
we
don't
need
to
do
any
p
computation
so
this
l
max
array
we
can
negate
yeah
but
we
still
would
need
this
r
max
array
and
the
time
complexity
for
this
would
be
O
n
and
the
space
complexity
would
be
O
n
why
because
we
need
this
right
max
array
as
## [64:30]
cool
I
think
100%
says
okay
see
nothing
no
doubts
in
chat
cool
so
now
again
just like
the
previous
question
time
complexity
we
can't
do
anything
or
anyway
we
have
to
traverse
the
entire
all
the
elements
of
the
array
## [65:00]
to
calculate
I
mean
this
is
very
straightforward
we
cannot
do
anything
with
the
time
complexity
but
now
interviewer
would
ask
you
can
you
do
anything
with
the
space
complexity
can
you
take
this
r
max
and
that's
where
the
solution
gets
a bit
tricky
but
it's
not
that
tricky
either
so
to
optimize
the
solution
and
to
get
rid
of
this
r
max
right
all
you
need
to
do
is
to
understand
this
very
simple
thing
so
when
we
were
calculating
this
so
let's
say
for
b
0
let's
## [65:30]
say
for
b
0
let
me
again
calculate
it
let's
say
we
are
doing
minimum
of
your
l
max
0
and
right
max
0
so
when
you
see
that
this
is
4
right
let's
not
get in
that
direction
let's
try to
make
it
more
easy
for
you
let me
take
this
picture
so
now
I'm
trying
to
calculate
for
this
particular
index
that's
what
we
are
doing
right
but
l
max
we
don't
need
any
extra
space
we
can
calculate
in
the
go
the
problem
is
r
max
because
## [66:00]
for
r
max
we
have
to
store
it
somewhere
in
the
previous
problem
we
were
storing
it
in
the
answer
array
right
and
that
was
helping
us
right
but
here
we
can't
do
that
because
here
we
are
not
creating
any
extra
space
because
we
have
to
return
the
total
amount
of
water
that's
it
total
amount
of
water
that
is
what
we
have
to
return
so
our
answer
or
our
coding
problem
doesn't
ask
us
to
return
any
array
or
stuff
right
so
in
the
previous
problem
it
was
asking
us
to
return
an
answer
array
itself
so
that
is
why
we
could
leverage
that
answer
array
to
bring
down
a
solution
right
but
here
we
have
to
see
## [66:30]
whether
we
can
get
away
without
storing
the
right
max
right
so
what
is
the
right
so
it
very
simple
actually
if
you
think
about
it
let's
say
we
are
here
so
now
when
you
are
here
let's
let's
let's
say
you
are
at
this
building
right
and
let's
say
at
the
end
there
is
some
building
and
let's
say
somewhere
in
the
middle
there
is
this
maximum
building
so
## [67:00]
let's
say
that
if
you're
standing
at
this
index
right
you
are
not
bothering
about
lmax
because
lmax
right
so
what
i'm
trying
to
say
is
let's
consider
this
building
okay
or
let's
consider
this
building
let's
consider
this
building
let's
consider
this
building
okay
now
for
this
building
let's
say
that
we
see
okay
whatever
## [67:30]
is going
to be
my left
max
okay
whatever
is
going
to be
my left
max
let's
say
this
building
itself
forget
about
the
left
max
this
building
itself
it
is
lesser
than
this
okay
okay
now
let me
even
make it
easier
let's
say
you have
these
buildings
where
this
is
the
first
building
you have
some
buildings
here
there
are
some
buildings
here
and
this
is
your
last
building
okay
this
is
your
first
building
this
is
the
last
building
now
let's
say
that
you
are
comparing
the
first
building
with
the
last
building
okay
and
## [68:00]
you
see
your
first
building
is
smaller
in
height
okay
your
first
building
is
smaller
in
height
and
what
was
your
formula
your
formula
was
minimum
of
l
max
right
max
minus
current
height
and
here
only
was
about
r
max
because
you
cannot
take
any
extra
space
to
store
the
r
max
so
you
see
that
this
building
is
smaller
than
this
building
what
does
this
mean
this
means
this
means
in
this
case
I
don't
need
to
consider
my
r
max
value
at
all
why
because
the
formula
says
I
have
to
find
## [68:30]
the
minimum
of
l
max
and
r
max
right
I
have
to
find
the
minimum
of
whatever
building
lies
to
my
left
like
the
maximum
height
of
the
building
from
left
so
now
anyway
I
see
that
this
building
is
of
greater
height
and
we
know
somewhere
down
the
line
we
have
to
take
the
minimum
so
therefore
we
can
safely
ignore
the
r
max
wallah
building
I
mean
we
can
safely
say
hey
I
don't
need
to
know
what
is
going
to
## [69:00]
be
right
maximum
it
might
happen
that
okay
there
is
another
building
which
we
haven't
seen
so far
which
is
even
go
back
here
when
you
had
this
r
max
filled
up
till
8
right
and
you
were
calculating
for
this
right
and
you
had
this
r
max
filled
up
till
8
just
see
this
did
you
require
this
8
anywhere
no
right
because
you
were
calculating
the
minimum
so
all
that
was
required
was
your
L
max
only
right
so
what
I
## [69:30]
need
to
consider
any
elements
that
lies
to
my
right
because
I
only
my
left
max
will
matter
here
right
similarly
the reverse
is also
true
let's
say
you have
this
building
let's
say
you have
this
building
um
## [70:00]
okay
let me
take an
example
1
6
7
8
what's
that example
that I
took
okay
it was
not
done
let me
take an
example
it's
even
bigger
building
okay
now
okay
we take
some
buildings
like
this
okay
## [70:30]
and let's
say there
are some
buildings
like this
okay
so this
is the
first
building
and there
are some
buildings
here
we don't
care about
it right
now
so now
I'm
comparing
the
first
building
and
the
last
building
okay
so what
I'm
saying
is
my
first
building
is
my
left
max
so far
I
don't
know
my
right
max
but I
see
okay
this
building
is
lesser
than
this
building
that
means
I
know
as a
matter
of fact
only my
left
max
will
matter
because
anyway
I'm
minimizing
the
two
values
so for
this
building
only my
left
max
will
contribute
to
my
answer
so I
will
simply
do
left
max
minus
this
current
building
eventually
that
would
be
0
because
that
max
is
## [71:00]
because
n
max
I
can
keep
on
updating
there
will
also
be
a
right
max
and
we
will
keep
on
updating
the
right
max
as
well
as
we
go
forward
but
we
are
not
going
to
create
an
array
and
sort
the
right
max
anywhere
we
are
also
going
to
compute
right
max
on
the
go
similarly
so
now
here
we
will
see
okay
this
building
is
still
lesser
than
this
building
so
that
means
that
## [71:30]
whatever
value
my
right
max
is
going
to
generate
my
right
max
can
be
this
building
or
somewhere
in
the
middle
I
don't
know
but
I
don't
care
because
my
left
max
anyway
is
going
to
be
lesser
because
I
myself
are
less
than
the
current
element
that
lies
to
its
right
and
it
is
already
good
so
that
means
that
means
my
answer
that
is
going
to
contribute
that
is
I
mean
my
left
max
is
going
to
contribute
to
my
answer
again
so
therefore
what
I
will
do
is
I
## [72:00]
see
okay
now
this
building
is
greater
than
this
building
that
means
this
building
is
lesser
so
now
the
reverse
psychology
I
can
say
okay
I
know
in
this
case
in
this
particular
case
this
building
is
lesser
in
height
right
so
therefore
I
can
calculate
my
answer
for
this
## [72:30]
building
right
and
I
know
as
a
matter
of
fact
for
this
building
my
right
max
will
matter
my
left
max
won't
matter
right
so
I
know
as
a
matter
of
fact
that
my
r
max
will
come
into
action
right
so
therefore
I
will
calculate
for
this
building
move
my
pointer
backwards
and
I
will
update
my
r
max
so
now
doing
this
we
come
to
a
situation
where
there
are
these
two
buildings
so
now
when
I
say
okay
and
## [73:00]
let's
say
we
updated
the
L
max
L
max
means
all
the
maximum
height
I
can
say
okay
I
am
lesser
than
you
okay
that
means
my
l
max
is
going
to
contribute
to
my
answer
I
don't
care
about
your
r
max
right
I
mean
I
don't
care
about
these
values
because
and
r
max
also
includes
this
building
as
## [73:30]
well
right
so
I
am
saying
that
I
don't
care
about
your
r
max
because
I
need
the
minimum
of
l
and
r
lesser
than
okay
I
don't
since
I
can
see
that
I
am
lesser
than
you
I
don't
care
about
the
l
max
I
don't
care
about
the
max
I
only
care
about
the
right
max
and
I
can
calculate
the
amount
of
water
using
the
r
max
right
and
I
can
update
the
r
max
so
what
I
am
trying
to
say
is
the
code
will
look
something
like
this
## [74:00]
so
we'll
have
a
we'll
have
an
l
max
initialized
to
0
right
so
if
this
is
the
case
then
I
know
that
okay
I
need
to
calculate
my
answer
and
there's
going to
be
also
an
answer
so
answer
so
I
am
first
going
to
update
my
l
max
## [74:30]
okay
that
is
going
to
be
my
max
of
l
max
and
r
of
low
right
because
I
know
that
my
l
max
is
going
to
contribute
minus
the
current
height
because
I
know
the
l
max
is
going
to
contribute
to
my
answer
and
I
do
a
low
plus
plus
else
if
my
high
is
greater than
less
than
low
in
this
case
I
know
my
r
max
is
going
to
contribute
to
my
answer
so
it
is
going
## [75:00]
to
be
r
max
equals
to
I
update
my
max
first
that
is
going
to
be
air
of
high
right
answer
right
and
I
do
a
high
minus
minus
and
at
the
end
I
return
answer
so
it
still
it
is
one
of
o
mtc
or
the
space
complexity
is
brought
down
to
o
of
right
I
know
this
is
a
bit
tricky
but
the
way
when
## [75:30]
you
would
be
going
ahead
and
dry
running
this
later
as
a
homework
this
this
would
basically
be
like
the
general
approach
is
that
when
I
can
see
that
okay
I
am
lesser
than
you
are
building
to
a
right
that
## [76:00]
means
I
don't
care
because
you
already
are
bigger
like
there's
only
already
one
element
that
is
bigger
than
me
right
the
## [76:30]
other
buildings
to
your
right
because
I
know
since
I
am
taking
the
minimum
of
let
max
and
r
max
I
know
that
my
left
elements
are
going
to
contribute
to
my
answer
similarly
if
I
see
my
right
element
is
lesser
than
the
left
element
I
know
my
right
max
is
going
to
contribute
to
my
answer
and
I
don't
need
to
see
what
are
the
elements
that
lies
to
my
## [77:00]
and
I
and
I
and
I'm
sorry
I
have
less
time
otherwise
I
would
have
shown
a
dry
run
of
this
code
again
but
I
think
taking
this
code
you
can
also
do
it
right
so
what I
would
suggest
is
take
both
of
these
problems
for
homework
and
there
is
another
problem
which
you
can
do
and
this
is
very
similar
to
this
problem
so
## [77:30]
take
these
three
problems
as
homework
this
problem
which
I
just
made
you
understand
right
on
the
basis
of
the
previous
problem
that
we
solved
today
right
and
then
if
you're
comfortable
with
these
two
approaches
then
try
this
problem
okay
in
the
next
class
what
you
see
is
how
comfortable
you
are
I
going
to
run
a
poll
right
so
basically
what
I'm
trying
to
get
at
is
you
guys
in the
next
class
you
know
Wednesday
what
we
will
do
is
you
will
first
check
out
how
much
comfortable
you
guys
are
with
this
current
code
with
this
solution
if not
you
## [78:00]
go
through
this
again
and if
you're
comfortable
then
we
move to
some
other
topic
and we
move from
two
pointers
but if
you're
not
comfortable
we
solve
this
problem
again
and then
we
would
also
solve
the
problem
that
I
sent
you
for
homework
yeah
lmax
and
rmax
will
count
from
the
current
element
I
mean
you can
see
the
code
now
it's
pretty
self
explained
just
see
the
code
is
very
simple
there's
nothing
in
the
code
the
code
is
one
of
the
most
easiest
code
that
you
write
so
yeah
anyway
I think
I think
this is
the problem
you need
to
like
go
and
dry
## [78:30]
do
it
right
so
yeah
I mean
only then
you would
understand
I have
tried
to
give
you
the
hint
the
intuition
behind
this
coming
up
with
this
approach
but
now
it
## [79:00]
class
will
get
the
service
so
yeah
that's
it
guys
any
doubts
or
you'll
enter
class
okay
guys
I think
you're
good
let me
know
if
you have
any
issues
you can
connect
me on
Instagram
link
of
my
Instagram
here
just
let me
know
that
you're
coming
from
like
this
## [79:30]
cohort
otherwise
I
won't
be
getting
a
text
good
guys
we'll
see you
in the
next
class
bye
