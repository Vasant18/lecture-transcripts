# DSA-14-DSA-Number-Theory

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
Thank you.
## [01:30]
Thank you.
## [02:00]
Hello, hello.
Good evening, everyone.
I hope I'm properly audible and visible.
Yes.
Great.
Amazing.
Okay.
Guys, can you see my screen?
Is everyone able to see my screen?
Yes.
All good.
Right?
Okay.
Is there any echo?
Or is everything fine?
All good, right?
Chalo.
## [02:30]
Great.
Let's start with today's topic.
Guys, today we will be learning about number theory basics.
All right.
Okay.
So, I will start with a very simple question.
Okay.
Guys, if I ask you that, I will give you a number N.
And you have to print all factors of N.
For example, if I say that I give you 36, then you need to print.
You need to print 1, 2, 3, 4, 6, 9, 12, 18 and 36.
## [03:00]
Right?
So, these will all be factors of 36.
Okay.
So, guys, how can you solve this problem?
How can you print factors of a given number N?
Have you already solved this before?
Yes.
Let me ask.
Can everyone solve this problem in order of N time?
Can everyone do this in order of N time?
Let me know.
## [03:30]
Yes.
You will simply run a loop starting from 1 to N.
And you will see a factor.
You can simply do this.
Right?
For.
I equal to 1.
I less than equal to N.
I plus plus.
Great.
Here you will check.
If N mod I is 0.
That's amazing.
I is a factor of N.
We can print this I.
Okay.
Great.
Check it.
So, I think everyone can do this in order of N time.
## [04:00]
Yes.
Can we do this in something better?
Can everyone do this in square root N time?
Yes.
Yes.
Great.
So, guys.
What change we will make in our code?
If let's say I just.
Again put this code.
Right?
I let's say go to root N.
Or maybe write the same thing as.
## [04:30]
I into I less than equal to N.
Right?
Same thing.
I less than equal to root N.
Yes.
Now.
Will this code give me all the factors?
Will this code give me all the factors?
No.
Guys.
What this code will give us?
What this code will give us?
Half of the factors, right?
It will give us the first half till this point.
## [05:00]
Yes.
It will give us the first half till this point.
Right?
Okay.
Then guys.
How we can print these numbers also?
How we can print the remaining number also?
How we can fix that?
Yes.
N by I.
Perfect.
As everyone is mentioning.
That when we print I.
We know.
Whenever we get one factor.
We get a factor in pairs.
Right?
One factor is I.
That if we get let's say one as a factor.
The other factor would be 36.
## [05:30]
When we get 2 as a factor.
We will get a second factor is 18.
We get 3.
We get 12 also at the same time.
We get 4.
We get 9 also at the same time.
We get 6.
6 will be 6 only.
The other pair.
Okay.
So.
Can we just do here?
We can print I as the first factor.
And we can also print N by I.
We can also print N by I.
## [06:00]
At the same time.
Now.
Will this print all the factor guys?
Will this code print all the factors?
Is code se kya ho ga?
Is code se kya ho ga?
Yes.
This will print all the factors.
But in which order?
But in which order?
We may get duplicates also.
So first of all.
How we can avoid duplicate?
How to avoid duplicate?
Perfect square.
Yes.
Can we have a check here?
## [06:30]
So we say at this point we get two factors.
First factor would be equal to I.
Second factor would be equal to N divided by I.
We can say if F1 is equal to F2.
We used to do count plus plus here.
Right?
Now we want to print them.
We can just print the first factor.
That is F1.
Correct?
Otherwise we can print both of them.
Otherwise we can print both of them.
## [07:00]
Yes.
So yes.
Now will this code print all the factors for us without any duplicates?
Yes.
This looks good.
Great.
So if we give input as 36 to this code.
Right?
Then we will get first of all one pair.
That is 1, 36.
They will get printed together.
## [07:30]
Then it will print 218.
It will print 218.
Then it will print 312.
Then it will print 49.
And eventually it prints 6.
Yes.
He can.
So this code will print all the factors.
But guys.
What if we wanted to print them in ascending order.
In this ascending order.
How we can do that from here.
## [08:00]
Sort them.
Yes.
A very simple approach that you put all these numbers into an array.
And just do arrays.sort and then print it.
Yes.
But guys tell me.
If we sort this array.
Right?
The time would increase.
The time taken to sort them will also increase.
Yes.
Yes.
So can we avoid sorting?
Can we avoid sorting here?
And think of something smarter.
## [08:30]
Guys.
Guys.
If you see here.
The first half.
Automatically gets printed in the sorted order already.
Yes.
The first half.
Is already getting printed in the sorted fashion.
If you look at the second half.
This second half.
Right?
I think it is getting printed in the reverse order.
Yes or no?
It gets printed in the reverse order.
## [09:00]
Yes.
So if we manage them somehow.
Then I think we can print them in a sending order also.
Yes.
So what if I tell you.
Can you maintain two arrays?
Can you maintain two arrays here?
In the first array you keep on pushing these green elements.
In the second array you keep on pushing these yellow elements.
Right?
And then here you print first these green elements.
And then print the yellow elements but in reverse order.
## [09:30]
Yes or no?
Does this make sense to everyone?
Right?
Yes.
Now.
But if we use two arrays.
That will increase the space also.
One array will also be enough.
Right?
I think we even don't need an array.
You can directly print that this also.
Yes.
Yes.
Joy.
Perfect.
I just suggest.
## [10:00]
Just tell me one thing.
If let's say I just write this code.
If I just write maybe this code, if I just print F1 in this loop.
What is the first solution?
Now I'll say, let's see, I print the first half using first loop.
If I just print F1 in this loop, if I just print F1 in this loop, if we write this code, I think we have already done half of the work.
## [10:30]
This one, two, three, four, six will get printed with this loop.
Yes.
Yes.
Right?
Okay.
Now, what we can do here is, let's say, I'll convert this to a while loop first of all.
I'll start I from 1.
I'll write while I into I is less than equal to N and do I plus plus H.
## [11:00]
So this code will print the first half for us.
Yes.
Does this part make sense to everyone?
This first part that this will print the first half for us.
Yes.
Now let's focus on printing the second half, but in reverse fashion now.
So this loop, in case of 36, if we have 36, right?
## [11:30]
So what will happen here?
Initially, our I will be equal to 1.
So 1 is a factor.
We print 1 here.
Great.
Then I becomes 2.
2 is a factor.
We print 2 here.
Great.
Then I becomes 3.
We print 3 also.
Then I becomes 4.
We print 4 also.
I becomes 5.
5 is not a factor, but still we do I plus plus.
Then I becomes 6.
We print 6.
Correct.
## [12:00]
Then guys, now I become 7.
Okay.
I become 7.
Now what will happen?
We will come out of this loop.
We will come out of this loop.
Yes.
Okay.
Now when we come out of this loop, right?
It is 7.
Now what I will do is, I will write this same code.
Similar code to print the remaining part.
Okay.
Now I is 7.
I is 7.
## [12:30]
Okay.
I think I should again make I equal to 6.
I will again make I equal to 6 because we just want to iterate over the root n part.
So I will do I minus minus.
So that this thing again becomes root n.
Yes.
Okay.
Now what we can do is, I is 6, right?
I is 6.
Now I will go in the reverse fashion like this.
Like this.
Okay.
I will write, while I is greater than equal to 1.
## [13:00]
Okay.
Again, the same code here.
And I will do I minus minus here.
And this time we print F2.
This time we print F2.
This time we print F2.
## [13:30]
Okay.
How many of you are able to understand this loop?
And how this is working?
Yes.
Yes, Kevin.
Perfect.
I think we should add one more condition here.
Let's see.
Okay.
I think everyone should be fine till this point.
That this loop prints the first half.
That is 1, 2, 3, 4, 5 and 6.
Sorry.
Not 5.
6.
Okay.
## [14:00]
The first loop covers the first half.
Yes or no?
Is this fine with everyone?
Yes.
Okay.
Then, when I come out of this loop,
I will become 7.
I has become 7.
I will again make that 6.
I will again make I equal to 6.
Because we just want to check from 1 to root n.
From 1 to root n.
Okay.
Great.
Then, what we will check here?
Here we will check 36 mod 6.
## [14:30]
Is it equal to 0?
Yes, it is equal to 0.
Yes.
Now, but in this case,
F1 is equal to F2.
If I print F2,
6 will get printed twice.
So, I should write a check here.
I should write a check here.
That if
F1 is not equal to F2,
then only print it.
Then, only print this.
Correct.
Great.
Say,
then I will do I minus minus.
## [15:00]
I becomes 5.
I becomes 5.
Okay.
Is 5 a factor of 36?
It is not.
So, I will do I minus minus.
I becomes 4.
Okay.
Is 4 a factor of 36?
Yes.
So, F1 will be 4.
F2 will be 9.
The guys, what will you print now?
We will print this F2.
So, 9 gets printed.
9 gets printed.
Again, we do I minus minus.
I becomes 3.
Is 3 a factor?
Yes.
So, F1 is 3.
## [15:30]
F2 is 12.
We print 12.
Again, we do I minus minus.
I becomes 2.
Is 2 a factor?
Yes.
2 is a factor.
F2 is 2.
F2 is 18.
We print 18.
Again, do I minus minus.
Okay.
I becomes 1.
Is 1 a factor?
Yes.
So, F1 is 1.
F2 is 36.
We print 36.
## [16:00]
Is everyone clear with this now?
That how this reverse loop can help us print the second half as well?
Without even sorting, showing in arrays or anything else?
Yes.
If still not clear, just do a dry run after the class.
Okay.
I think if you just start from this point, you will be able to see.
Atchaya, first half was getting ridden in ascending order.
Second half was in descending order.
## [16:30]
So, I will go over them in the reverse fashion.
In the reverse fashion.
That's it.
Okay.
All right.
This is a good start.
Now, we can print all factors in ascending order.
How much time, guys?
This just takes how much time?
The first loop runs for root n time.
This also runs for root n time.
Correct?
So, 2 into root n.
## [17:00]
Basically, it is root n only.
So, order would be order of root n.
Guys, did we use any extra space?
Did we use any extra space in this case?
No extra space used.
Right?
So, this will be order of 1.
So, this will be order of 1.
Order of 1.
Okay.
I hope everyone is here till this point.
Yes.
So, this we have done already.
Most of the part we have done already.
Right?
Now, let's start learning something new.
Let's start learning something new.
Okay.
Now, we know that if we want to print factors of a given number, we can easily print them just
## [17:30]
in root n time.
Perfect.
Now, guys, we have to print factors.
We have to print factors of all the numbers.
of all the numbers from 1 to n.
For example, if I give you n equal to 7.
## [18:00]
Now, I want you to print factors of all the numbers till 7.
Let's say if n is 1.
Sorry.
If n is 7, the output should be 1 will have only 1 factor.
2 will have 2 factors 1 and 2.
3 will have again 2 factors 1 and 3.
4 will have 1, 2 and 4.
5 will have 1, 5.
6 will have 1, 2, 3, 6.
7 will have 1, 7.
## [18:30]
Okay.
So, if I give you 7 as input, you need to print this data.
You need to print this data.
Okay.
Okay.
Guys, how can we solve this problem?
What we can do to solve this problem?
Order n square.
Okay.
n square can be done.
Can we do something better than n square?
We need a for loop, right?
Two loops.
Guys, can I do this?
I know we need to print all factors of numbers from 1 to n.
## [19:00]
So, again, I can loop over the numbers starting from 1, i equal to 1, i less than equal to m, i plus plus and now can we call our function print factors for this i.
And in this print factors function, we do the same work we just discussed, we do this same work.
So, guys, if we write this code, how much time this code will take, how much time this code will take?
## [19:30]
Yes, perfect Kevin, this would be n into root n time, n into root n time, and guys, did we use any extra space here?
Was any extra space used in this case?
No extra space used.
So, space would be order 1.
## [20:00]
Okay.
So, now, we are able to solve this problem in n root n time, in n root n time.
Okay.
Now, guys, can you optimize this further?
Can we optimize this further?
Possible to optimize.
Abhi, ham solve gar rahe hai, n root n mein.
## [20:30]
Okay.
Can we make this even better?
Let's think upon this.
Let's think upon this.
Okay.
So, if we realize what is happening right now is, let's say, for every number from 1 to n,
we call this print factors function.
Okay.
Then, this function mein kya hor rahe hai?
What is happening inside this function?
Let's say, our i is for now 7.
Okay.
So, we traverse our loop till root n, that is, root 7, and we check.
## [21:00]
Is this 1 a factor of 7?
Yes, print it.
Is 2 a factor of 7?
Yes, print it.
No, 2 is not a factor.
Don't print it.
Is 3 a factor of 7?
No, don't print it.
And so on.
Yes.
For example, if n was a big number guys, let's say, if n was 37, if n was 37, so at some
point of time, i will also become 37, because we want to print factors of this 37.
## [21:30]
So, 37 will say, achcha, check for 1, is 1 a factor?
Is 2 a factor?
Is 3 a factor?
Is 4 a factor?
Is 5 a factor?
Is 6 a factor?
Right.
So, if you see here, only 1 will say yes to 37, else, everyone else will say no.
Yes or no?
So, can you see, some iterations are being wasted in the root n function?
If you want to check for 37, you check, achcha, 1 hai ke nahi hai?
## [22:00]
1 hai, badiya.
Kya, 2 hai?
Nay, 2 to nahi hai.
Tau, beghar mein hai check kar liya hai.
3 bhi nahi hai, again, useless iteration.
Again, 4 bhi nahi hai, useless iteration.
Again, 5 bhi nahi hai, beghar mein check kar liya.
And so on.
Correct?
So, we are doing some wastage.
We are checking on some irrelevant numbers.
We are checking on some irrelevant numbers.
That is, increasing our time to n root n.
To n root n.
Thik hai?
So, let's learn a very amazing technique through which you can make this n root n to n log n.
## [22:30]
n log n.
Thik hai?
Chalo.
Let's learn about that technique.
Okay.
Let's say, again, we have the same data, n equal to 7.
Right?
Let's try to optimize it.
Let's say, we have n equal to 7.
Guys, the first step here, the first step here is to create 7 empty arrays.
Chik hai?
I will create 7 empty arrays.
## [23:00]
These arrays will contain all factors of that number.
Okay.
Don't worry about the code right now.
Let's first understand the logic.
We'll write the code.
Thik hai?
Okay.
Now, guys, let's start from 1.
Let's start from 1.
Guys, can you tell me, what we were doing right now is, we wanted factors of 1.
## [23:30]
Yes.
Then we were calling that root n function.
Right?
Instead of doing that, let's see.
This one will be a factor of what all numbers.
This one will go in which of these lists.
Can you tell me?
This one will go in which of these lists?
All the lists, right?
This one is a factor of everyone.
This one is a factor of everyone, right?
## [24:00]
So, let's put this one here in every list.
Great.
So, guys, as soon as we do this, can we say, we have listed out all factors of 1?
Right?
Okay.
Now, guys, tell me, this 2 will be a factor of what all numbers.
Where these 2 will go?
In which list these 2 will go?
## [24:30]
Yes.
It will go in all multiples of 2.
That is, it will go in itself first.
2, here, 2 here, 2 here.
Yes.
Guys, as soon as we do this, can we say, we have listed out all numbers.
We have listed out all factors of 2 as well.
Right?
Accha.
Now, comes the turn for this 3.
Guys, 3 will be a factor of which all numbers.
## [25:00]
3 should go to 3 and 6.
That's it.
3 should go to 3 and 6.
3 and 6.
As soon as this gets done, can we say, we have listed out all factors of 3 as well?
Yes.
Now, comes the turn for this 4.
Guys, where this 4 should go?
Where this 4 should go?
Only to this 4.
## [25:30]
But let's say, we had 8, 9, 10, 11 also.
In that case, this 4 will go to 8 also.
Yes.
But in this case, it will go to only this 4.
Great.
So, we add this 4 here.
And can we say, we have listed out all factors of 4 as well?
Great.
Guys, now where this 5 will go?
So, this 5 only.
Great.
At this point, we have listed all factors of 5 as well.
## [26:00]
Then, give you the term for this 6.
The 6 will only go to the 6 only.
If we had more numbers, then 6 would go to 12, then 18, then 24 and so on.
We have listed all factors of 6 as well.
Great.
Then, 7 will go to only this 7.
That's it.
So, is everyone getting a bit of idea that what we are trying to do?
## [26:30]
Instead of for every number, instead of checking here, we are saying, we are sending this I to all its multiples.
We are sending this I to all its multiples.
## [27:00]
Yes or no?
Yes.
So, let's see how this works.
Right.
Okay.
So, we know, we want to find all factors from 1 to n, for all numbers from 1 to n.
So, I will loop over this.
For i equal to 1, i less than equal to n, i plus plus.
Right.
Okay.
Now, comes the interesting part here.
Now, comes the interesting part here.
Guys, we will see where this i should go.
## [27:30]
Where this i should go.
For example, guys.
For example, guys.
If we had 5.
So, 5 should go to 5, 10, 15, 20, 25.
Right.
Correct.
5 should go to all these places.
If let's say the number was 7.
So, 7 should go to 7, then 14, then 21, 28, 35 and so on.
Correct.
## [28:00]
So, I will write a loop for the loop.
So, I will write a loop for j.
So, the loop starts from the same number itself.
The loop starts from the same number itself.
So, I will write a loop for j.
So, I will write a loop for j.
So, I will write a loop for j.
So, I will write a loop for j.
So, I will write a loop for j.
So, I will write a loop for j.
So, I will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [28:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [29:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [29:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [30:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [30:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [31:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [31:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [32:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [32:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [33:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [33:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [34:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [34:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [35:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [35:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [36:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [36:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [37:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [37:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [38:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [38:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [39:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [39:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [40:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [40:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [41:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [41:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [42:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [42:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [43:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [43:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [44:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [44:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [45:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [45:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [46:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [46:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [47:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [47:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [48:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [48:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [49:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [49:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [50:00]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
## [50:30]
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write a loop for j.
So, j will write n here.
## [51:00]
So, j will create one extra size.
Right.
So, if at every spot, we want an integer.
We write int array n.
Here, what do we want?
At every spot, I will call this array factors.
Size n plus 1.
At every spot, we need a vector.
I need a vector.
So, we will write the type of every bucket that is a vector.
That is what is meant by this code.
Yes, it is a 2D vector.
It is kind of an array of vectors.
So, we call this as an array of vectors.
## [51:30]
So, if I say factors of maybe 2.
That means we are talking about this bucket.
This bucket.
Got it?
You will use this structure in graphs also.
So, it is very important to understand this.
Okay.
Great.
Alright guys.
Great.
So, we have discussed that how we can print factors of all the numbers.
How we can print factors of all the numbers from 1 to 1.
Correct.
So, if let's say we were asked.
Just to print.
Sorry.
Just to count.
For example.
## [52:00]
Just a follow question on this.
Now, let's say we don't want to print.
We just want to count.
We just want to count.
So, we will say 1 has only 1 factor.
1 has only 1 factor.
2 has 2 factors.
2 ke paas 2 factor hai.
1 and 2.
3 ke paas bhi 2 factors hai.
1 and 2.
So, write 2 here.
4 ke paas 3 factors hai.
So, print 3.
Just the count of this.
5 has only 2 factors.
So, print 2 here.
6 has 4 factors.
## [52:30]
So, 4.
7 has only 2 factors.
Okay.
Now, guys just want to find the count of all the factors from 1 to n.
Okay.
Let's start with this.
So, how can you solve this problem?
How can you solve this problem?
Yes.
Yes Gundam.
Perfect.
Is this problem same as the previous one only?
Now, we just want the size of these lists.
If I write this same code again.
## [53:00]
If I write this same code again.
This gives us the entire data that we want.
So, once this loop is completed.
We just want to print the size of these lists.
So, I can just iterate over this loop once again.
I equal to 1.
I less than equal to n.
I plus plus.
I can just print the size of factors of i.
## [53:30]
Factors of i dot size.
That how many elements are there in this list?
Yes.
Is everyone able to understand this part?
Let's just build this and then print the count or the size of this list.
Yes or no?
Yes.
Deepak says no.
Deepak, what is not clear?
What this code will do?
What this code will do?
This code will produce.
This data.
This data.
What do you want?
You want.
How many factors are?
2K, 2K, 2K, 2K, 3K, 3K, 3K, 5K, 2K, right?
## [54:00]
Now, just print the size of these lists.
Just print the size of these lists.
Yes.
Does this make sense?
Just print their sizes.
Just print their sizes.
Okay.
Alright.
Okay.
So, if we do this, if we do this, this will take how much time in space, guys?
How much time and space will be used here?
How much time, first of all?
Yes.
Same as old.
Yes.
Perfect.
Again, login.
Okay.
Now guys.
## [54:30]
Can we optimize on space here?
Can we optimize on space here?
Because now we don't want the factors.
We just want their count.
We just want their count.
Yes.
What you can do?
Instead of, instead of making the factors array, I'll just make a normal array that will
just count.
How many factors this number has?
Okay.
Now, again the same code, let's say we have one.
Right?
Now, one will go to all its multiples.
One, two, three till n.
Right?
So, once we run this loop, I think we should increase the count for every multiple.
So, we are doing factors of j dot add i.
Instead of this, we can just do factors of j plus plus.
So once we run this loop, I think we should increase the count for every multiple. So we are doing factors of j dot add i. Instead of this, we can just do factors of j++. That this j got one more factor. This j got one more factor. Yes or no? Are you able to understand this part?
## [55:00]
Can we just get a variable and do n++? Try it and that will not work.
## [55:30]
Let's look in there. You can do that n by i. Counting the first loop by math count is equal to n by i.
Thinking about this, just give me a second. We are saying here we can do this in order n by just counting n upon i.
So if n is 7, you will say one has 7 factors.
## [56:00]
I think you are solving some other problems. This is not the problem we are solving.
One came in seven times. But what I want to print. I want to print this data.
I want to print these counts.
Guys, do you have any doubts in this specifically? Are you counting total? We don't want total. We just want with every number how many factors this number has.
## [56:30]
Guys, any doubts here? I want to proceed further. Let me know. Is this clear to everyone?
All good? Yes? Great.
So guys, if we do this, I think we can just again run a loop to print the count of factors here.
What we can print here? We can just print the count that we have stored here in this array.
We can just print how many factors this i got.
We can print this icon.
## [57:00]
So guys, what is prime? What is the prime number?
## [57:30]
Prime means exactly two factors.
Exactly two factors.
Right?
So guys, what is prime?
What is the prime number?
Prime means exactly two factors.
Exactly two factors.
Right?
One in the number itself.
One in the number itself.
Okay?
All right.
So guys, how can you check a number is prime or not?
So, is prime function can be dependent upon the count factors function.
Can be dependent upon the count factors function.
Can be similar.
So, if we can check a number is prime or not.
## [58:00]
So, is prime function can be dependent upon the count factors function.
Can we say that if the count of factors of m is equal to two.
That means this is a prime number.
Can we say this?
Yes.
Okay.
And guys, how much time this count factors will take?
How much time this count factors will take?
What is the best thing you can do for count factors?
## [58:30]
Root n.
Root n for your write.
So, if you write this code in this fashion, this will take how much time?
This will take m root n time with order one space.
Yes.
Is this clear to everyone?
Is everyone fine till this point?
If I say print all primes from one to n.
We can simply do this logic.
Right?
It's fine.
Depends on count factors.
We can do this in root n time.
Correct.
Okay.
Yes.
Can we solve the same problem in n log n time?
## [59:00]
Can this previous problem help us?
Can this previous problem help us to figure out all primes from one to one?
Right?
By looking at this data, can you tell me which all are prime numbers?
People with, yes, people with exactly two factors will be prime.
Right?
That means I can use this same code.
I can use this same code here.
I can use this same code here.
And I will print only those numbers whose factor count is twice.
So I will say if this I has, if this I has exactly two factors, then only it is a prime number.
## [59:30]
Yes.
Is everyone here with this?
Just an extension of the previous problem.
This will again work in n log n time and order n space, order n space.
But we have to check the two factors for primality.
## [60:00]
Right?
In the previous question, we have said, here figure out the count of factors for all numbers.
If you have this data with you, can you not tell who is prime and who is not prime?
So one just got one factor, two got two factors, three got two factors, four got three factors and so on.
The people who got exactly two factors will be the primes.
Yes, that's exactly what we want.
So we count factors using this loop, using this multiples loop.
Right?
And if the count is exactly two, it is prime.
It is prime.
Easy.
## [60:30]
Everything is progressive guys.
So first we have done the n root n.
Yes.
Then we optimized into n log n.
If we want only the count, then we can improve on space also.
Okay.
Now comes the actual topic that we have to study.
That is SIEF.
People just study SIEF directly.
But before learning about SIEF, you should study this also.
Because this idea is similar to SIEF, but will be used at a lot of places.
Okay.
Now let's learn about SIEF.
Alright.
Guys, again, the goal is same.
The goal is same that we have to print all prime numbers from one to one.
## [61:00]
The goal is still same that we want to print all prime numbers from one to one.
Okay.
So we are able to solve this problem in n log n time using this code.
Okay.
Now guys, first thing tell me.
We are maintaining a factor count array here.
We are maintaining a factor count array here.
Yes.
Instead of integer array.
So our goal is not to count factors.
Our goal is just to print all primes.
Okay.
So can we create a boolean array instead?
A true false array kind of thing.
That is this number prime or not.
Because integer will take 4 bytes.
## [61:30]
Correct.
Whereas boolean will take only 1 byte.
So we are trying to focus.
Can we make this even better?
Yes.
So let's try to make a boolean array.
I will call it S prime.
Of size again n plus 1.
Okay.
Okay.
No.
No.
What we can say.
Let's say n is in this case, let's make n as for example 20.
So make a very big area size 21.
To give a small demo.
## [62:00]
So this is first index 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20.
Perfect.
So I create a boolean array.
Guys, boolean means true and false.
True and false.
So let's say initially I assume everyone is a prime number.
I say everyone is a prime number in the beginning.
I say everyone is a prime number in the beginning.
Okay.
Alright.
Now we know here 0 and 1 are not primes.
## [62:30]
0 and 1 to prime.
So I will mark them false.
I will mark them false.
0 and 1 to prime.
Alright.
Now we start our journey from 2.
We start our journey from 2.
Guys, tell me one thing.
If 2 is prime, can I say all multiples of 2 will not be prime?
What do you think?
If 2 is prime, can I say all its multiples will not be prime?
Why so?
I can say 4.
Let's say 4.
Right?
So I know 4 ke paas 1 factor 1 to ho gai.
And 4 bhi ho gai.
Ab 2 bhi us ka factor banna cha raha hai.
## [63:00]
20 mein gusna cha raha hai.
So agar 2 is ke 20 mein guse ga, that means it will increase the count of factors.
Hence, make it non-prime.
Hence, make it non-prime.
Because they all will now contain more than 2 factors.
What they had already.
Which they had already.
Does this make sense to everyone?
That if 2 is prime, all multiples of 2 will not be prime.
So I can mark all of them as false.
I can mark all of them as false.
I can mark all of them as false.
Correct?
## [63:30]
Now comes the turn of this 3.
Guys, if 3 is prime, can I say all multiples of 3 will not be prime?
Yes or no?
By the same logic.
Correct?
So, I will make everyone.
Let's say go to 6, make it false.
Go to 9, make it false.
I will go to 12, it is already false.
15, I will make it false.
18, already false mark.
Perfect.
Done.
Great.
Now we come to 4.
If we say, 4 is not a prime.
4 is not a prime.
## [64:00]
Now, do we even need to go further to all its multiples?
Do we even need to mark here 4 ka 8, 12 and so on will not be prime?
Yeah, goh already pehle hi mark ho chuk yongi.
Pehle goh non prime already mark ho chuk yongi, right?
Because 2 have already covered them.
Yes?
So we can skip this.
We can skip this.
Correct?
Now comes to 5.
Now we come to 5.
If 5 is prime, that means 10 is not a prime.
15 is not a prime.
20 is not a prime.
Already everyone is already marked false.
Amazing.
Okay.
Then comes 6.
6 already false.
No need to run a loop on this point.
## [64:30]
Then we see 7 here.
If 7 is prime, that means 14, 21 will not be prime and so on.
Yes?
I think in this area now only primes have survived.
Only primes have survived.
Yes?
And we get our answer as 2 is prime, 3 is prime, 5 is prime, 7 is prime, 11 is prime, 13 is prime, 17, 19 is prime.
Yes?
So I will write some code for this.
I will write some code for this.
Okay?
Let's try to go one step deeper.
Okay?
So first step is I create a boolean is prime.
Okay?
And I set everyone to true.
## [65:00]
Here, everyone is prime.
Okay?
Then I manually mark.
I manually mark.
Here, 0 and 1 to prime mean.
0 and 1 are not prime.
Well, I will mark them false.
They are not prime.
Now, the loop starts from.
Now, the loop starts from 2.
We go up till n.
We do i plus plus, okay?
Then, guys, what do we check here?
What do we check here?
We check if this number is prime, then only.
If this number is prime, then only go to all its multiples and mark them non-prime.
So I will start a loop.
J.
Guys, now tell me from which location this J will start.
So we are on 2.
So we should start from 4, 6, then 8 and so on.
Okay?
Okay?
Let's see.
Let's see.
Let's see.
## [65:30]
Let's see.
If we are on 3, we should start from 6, then go to 9 and so on.
Should we start from i or 2 into i?
So I will write first i.
If I write j equal to i, j less than equal to n, j plus plus, i say is prime of j is false.
Is this code correct?
I will mark this as i.
## [66:00]
Right.
Is writing i correct here?
No.
You will start from which location?
We will start from 2 into i.
We will start from 2 into i.
Now this is clear to everyone.
Yes.
Now if you see.
First of all, we have saved on space a little bit.
We are using an integer array before.
Now we are using a boolean array.
So 1/4 which space we are using now.
Now we are using a boolean array.
So 1/4 which space we are using now.
So 1/4 which space we are using now.
So 1/4 which space we are using now.
Now we are using a boolean array.
Now we are using a boolean array.
Now we are using a boolean array.
So 1/4 which space we are using now.
Plus, earlier we were iterating to every, let's say we were on 2.
We were going to all multiples of 2.
Then we went to 3.
All multiples of 3.
Then we went to 4.
And all multiples of 4.
All multiples of 5.
## [66:30]
All multiples of 6.
This time we are going to a multiples.
Only if the number was 10.
Right?
That means again which time is saved?
Yes or no?
In the previous code, we were doing this for every i.
Now we are doing primes.
Right?
So again, some time would have been saved.
Yes or no?
Oh my god, my god.
This should be j plus equal to 1.
Sorry.
Should be j plus equal to 1.
Correct.
Now we are going to all multiples of 2.
We are going to all multiples of 2.
Then we went to 3.
All multiples of 3.
Then we went to 4.
And all multiples of 4.
All multiples of 4.
All multiples of 5.
All multiples of 5.
All multiples of 6.
All multiples of 6.
This time we are going to a multiples.
Only if the number was 10.
Right?
## [67:00]
Should be j plus equal to 1.
Correct.
Exactly.
First, I would like to show a small demo on this.
Just so that everyone is clear with this thing.
Whereas this thing is known as sieve.
I will quickly play this.
Let's say we want to find all primes.
We want to find all primes from 1 to 100.
Okay?
From 1 to 100.
So we start our loop from 2.
We start our loop from 2.
If we start our loop from 2.
That means we will not be primes.
Yes or no?
## [67:30]
So what happens in the first step itself?
2 is prime.
That means 4, 6, 8.
All of them will not be prime.
Correct?
Hence you can see all of them have been marked false.
Right?
Now we go to 3.
Now 3 per kya ho ga?
6 will be marked false.
9, 12, 15 and so on.
So this 3 will mark its multiples as non-prime.
So 5 will mark 10 as non-prime.
Now we go to 3.
Now 3 per kya ho ga?
6 will be marked false.
9, 12, 15 and so on.
So this 3 will mark its multiples as non-prime.
So bolo kuri yaas remove ho jayenge.
Right?
See kya?
Now comes the turn of 5.
Now 5 se kya ho ga?
5 will mark 10 as non-prime.
15, 20 and so on.
## [68:00]
All its multiples as non-prime.
Correct?
They also got removed.
Now for 6.
6 is already non-prime.
So mahan pe kus bhi nahi kareenge.
We go to 7.
7 is still a prime.
So go to all its multiples and mark them all.
Now for 6.
Now for 6.
6 is already non-prime.
So mahan pe kus bhi nahi kareenge.
We go to 7.
7 is still a prime.
So go to all its multiples and mark them all.
Now for 6.
6 is already non-prime.
So mahan pe kus bhi nahi kareenge.
We go to 7.
7 is still a prime.
So go to all its multiples and mark them non-prime.
So kus all numbers eliminate ho gae.
And you keep on doing this for every number.
Yes.
I hope this is clear to everyone.
Because this concept.
This idea is known as sieve.
This idea is known as sieve.
Sieve of Eratosthenos.
## [68:30]
This idea is known as sieve.
Sieve of Eratosthenos.
Now for 6.
6 is already non-prime.
So mahan pe kus bhi nahi kareenge.
Now for 6.
6 is already non-prime.
We go to 7.
7 is still a prime.
So go to all its multiples and mark them non-prime.
So kus all numbers eliminate ho gae.
And you keep on doing this for every number.
Yes.
Now we can do some improvements in this code.
For that you have to be very attentive.
So be optimized for power to others code.
Okay.
Here is the clear.
Here is the clear.
Yes.
Now the first option is to be able to do this code.
So we can do some improvements in this code.
For that you have to be very attentive.
So we can do some improvements in this code.
So we can do some improvements in this code.
So we can do some improvements in this code.
So we can do some improvements in this code.
So we can do some improvements in this code.
So we can do some improvements in this code.
## [69:00]
So we can do some improvements in this code.
So we can do some improvements in this code.
So we can do some improvements in this code.
So we can do some improvements in this code.
For that you have to be very attentive.
So we can optimize the power to others code.
Okay.
Here is the clear.
Here is the clear.
Yes.
Now the first optimization that we can do here is.
Instead of writing 2 into i here.
I can write this even as i into i.
Then it will work.
I into i will work.
Why so?
Let's discuss that.
This thing is very important.
## [69:30]
This will work.
When we were on 2.
So 2 would have marked.
4 as nonprime.
6 as nonprime.
9 as nonprime.
Right?
Then.
My bad.
4, 6, 8 as nonprime.
Then 10, 12 and so on.
14 and so on.
Now, when 3 starts marking.
It's multiple as nonprime.
So currently we start from 2 into 3.
That means we again go to this 6.
Right?
This will go to 6.
This goes to 9.
## [70:00]
This goes to 12.
15.
Then 18 and so on.
Okay.
Then next prime comes 5.
5 goes to 10.
Then 15.
20.
25.
30 and so on.
Then 7 says.
Marked 14 nonprime.
Then 21 nonprime.
28.
35.
42.
49.
56 and so on.
Okay?
Yes?
Yes?
50.
50.
50.
50.
50.
50.
50.
50.
## [70:30]
So tell me one thing.
When we are on 5.
5 goes to 10 and marks it nonprime.
But now we are on 5.
But now we are on 5.
But now we are on 5.
But now we are on 5.
Can 10 first mark is false?
Yes?
10 already false mark is false?
Because of this 2.
This part is already covered.
So we are on 5.
So we are on 5.
Now 15.
Can we already mark is false?
Nonprime.
Because of 3.
Right?
So we are on 5.
So we are on 5.
So we are on 5.
20.
20.
So we are on 5.
20.
Yes?
So no need to go here.
## [71:00]
Can we not directly start from 25?
Yes or no?
2K link should cover everything.
Because this is a good thing.
Right?
4 cover nahi hoa hoa hoa.
6 we is not cover nahi hoa hoa.
6 we is not cover nahi hoa hoa.
2 ke le to.
Now when we go to 3.
3 will say go to 6, 9 and mark everyone has false.
But 6 already cover also because of 2.
Again can we not directly start from this point.
So 2 wants to start from 4.
3 wants to start from 9.
5 wants to start from 20.
So 2 wants to start from 25.
So 2 wants to start from 25.
So 2 wants to start from 25.
So 2 wants to start from 25.
So 2 wants to start from 25.
So 2 wants to start from 25.
So 2 wants to start from 25.
So 2 wants to start from 25.
So 2 wants to start from 25.
So 2 wants to start from 25.
So 2 wants to start from 25.
## [71:30]
So 2 wants to start from 25.
So 2 wants to start from 25.
So 2 wants to start from 25.
So 2 wants to start from 25.
So 2 wants to start from 25.
So 2 wants to start from 25.
So 2 wants to start from 25.
Similarly for 7 nice.
40 would have already been marked by 2.
21 by 3.
28 by 2 again.
35 by 5.
42 by 2.
49 much over.
Does this make sense to everyone?
That it clearly makes sense that you start from i into i instead of 2 into i.
## [72:00]
To save some more iterations.
To save some more iterations.
Yes?
Looks very intuitive.
Correct?
Okay.
So we can make this i into i as well.
Alright.
Now guys.
Very interesting point.
Last improvement we can do here is.
I think we can make this thing also.
i into i less than equal to n.
We can do this at both places.
Why?
We can do this here.
Think upon this.
For example, let's say your n was 36.
## [72:30]
Correct?
So i is 1 for example.
So i starts from 2.
So 2 here is i.
2 is prime.
It will go to 4, 6, 8, 10.
And so on.
Correct?
Then i becomes 3.
I becomes 3.
Alright?
Then 3 is prime.
We start from 9.
Then we go to 12, 15 and so on.
## [73:00]
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
## [73:30]
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
## [74:00]
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
## [74:30]
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Then we go to 12, 15 and so on.
Does this make sense to everyone?
That it clearly makes sense that you start from i into i instead of 2 into i.
To save some more iterations.
## [75:00]
To save some more iterations.
Yes?
Looks very intuitive.
Correct?
Okay?
So we can make this i into i as well.
Alright?
Now, very interesting point.
Last improvement we can do here is.
I think we can make this thing also.
i into i less than equal to n.
At both places.
Why?
We can do here.
Think upon this.
For example, let's say your n was 36.
## [75:30]
Correct?
So i is 1 for example.
So i starts from 2.
So 2 here is i.
2 is prime.
It will go to 4, 6, 8, 10 and so on.
Correct?
Then i becomes 3.
i becomes 3.
Alright?
Then 3 is prime.
We start from 9.
Then we go to 12, 15 and so on.
Then we make i as 4.
i is non-prime.
Then i is 5.
5 is a prime.
So 5 goes to 25, 30 and 35.
## [76:00]
Done.
Then i becomes 6.
i becomes 6.
6 is not a prime.
So nothing happens.
Then comes 7.
Let's say we just have i less than equal to n here.
So 7 enters here.
7 is prime.
7 is prime.
7 will start from 49.
Guys, but do we have 49 in this array?
n is just 36.
We don't have 49.
Right?
Now, even if we go to further numbers, this loop will never run.
Yes or no?
What I am saying is, if i has already become more than root n, this loop never runs.
## [76:30]
Correct?
So there is no need to enter after root n.
Make sense?
Simple easy.
So do not cram anything here.
Everything is super logical.
Right?
Why have we written this?
Why have we written this?
Why have we written this?
Why have we written this?
It should be totally simple.
No need to cram it.
Yes?
Great.
Because this thing is no need to cram it.
No need to cram it.
## [77:00]
No need to cram it.
Thank you.
## [77:30]
Thank you.
## [78:00]
Thank you.
## [78:30]
I is non-prime.
Then I is 5.
5 is a prime.
So 5 goes to 25, 30 and 35.
Done.
Then I becomes 6.
I becomes 6.
6 is not a prime.
So nothing happens.
Then comes 7.
Let's say we just have I less than or equal to N here.
## [79:00]
So 7 enters here.
7 is prime.
7 will start from 49.
Guys, but do we have 49 in this array?
N is just 36.
We don't have 49.
Right?
Now even if we go to further numbers, this loop will never run.
Yes or no?
So what I am saying is,
if I has already become more than root N,
this loop
never runs.
## [79:30]
Correct?
So there is no need to enter after root N.
No need to enter after root N.
Make sense?
Simple thing.
So do not cram anything here.
Everything is super logical.
Right?
Why have we written this?
Why have we written this?
Why have we written this?
It should make totally sense.
No need to cram it.
Yes?
Great.
So this thing is known as sieve.
This thing is known as sieve.
And now if I tell you the final time and space for this.
So it's time for this optimized sieve that I have written is
## [80:00]
order of N into log of log N.
And space.
## [80:30]
In this array.
N is a 36.
We don't have 49.
Right?
Now even if we go to further numbers,
this loop will never run.
Yes or no?
What I am saying is,
if I has already become more than root N,
this loop
never runs.
Correct?
So there is no need to enter after root N.
## [81:00]
No need
to enter
after root N.
Make sense?
Simple thing.
So do not cram anything here.
Everything is super logical.
Right?
Why have we written this?
Why have we written this?
It should make totally sense.
No need to cram it.
Yes?
Great.
So this thing is known as sieve.
This thing is known as sieve.
And now if I tell you the final time and space for this.
So it's time for this optimized sieve that I have written is order of N into log of log N.
## [81:30]
Okay?
And space we have used is order N in this case.
Order N in this case.
Now why it is N log of log N?
Right?
Mathematical proof is quite challenging, quite difficult.
I also don't know.
Right?
You just need to remember this.
That this will be N log of log N.
Just remember this.
Okay?
Is it fine with everyone?
So now you need to just remember this.
TC.
I also don't know the proof for this.
Proof is very complex.
Out of scope hai.
Bas pata hona chai.
Ye hota hai.
## [82:00]
Okay?
If I want to read more of these algos,
where you can find them,
you can find them on CP algorithms.
This is the site called as CP algorithms.
Yehaan meh jayega.
Okay?
Perret kyaan.
Correct.
Cheek hai?
So till now what we have covered guys,
we have seen that if we want to print all factors of a number,
from one to n.
We can do that in N root N time.
Even better, we can do that in N log N time.
We can do this multiples method.
This multiples method, right?
So there is no proper name for this algon.
## [82:30]
Right?
We call it a sieve style loop.
We call it a sieve style loop.
It is a variation of sieve.
Cheek hai?
We can do this, right?
If we just want the count,
we can replace this vector of arrays
or an array of vectors with just a count array.
Just a count array like this.
And then print the count of all the factors.
If we just want prime from one to n,
we can again use this method.
Just print factors which had,
just print I,
which had only two factors.
Yes?
We can even make this better with,
using this concept of c.
## [83:00]
With the concept of c.
Cheek hai?
Yes, I'm.
If you are asked to print all times from one to n,
you can tell all the approaches that,
I can do this in N root N time.
I can do this in N log N also.
I can do this in N log of log N also.
I have three approaches.
So if interview is long,
you can explain everything.
But if the time is short,
you can just focus on the last part.
You can just tell.
I know three approaches.
We can do any one of them.
We can do this in N square also.
N square in the receptor.
Okay?
Cheek hai?
Now, the last part I want to cover is,
that is based on prime factorization.
Right?
So I will take this,
that part in the next five minutes.
So let's take a small break for five minutes.
## [83:30]
We'll take a small break.
Till 10, 10.
And then we will learn about
the prime factorization part.
Okay?
This is also a very cool technique
that you should know.
Okay?
We'll cover that in the next five minutes.
So see you guys after the break in five minutes.
## [84:00]
Bye.
## [84:30]
Bye.
## [85:00]
Bye.
## [85:30]
Bye.
## [86:00]
Bye.
## [86:30]
Bye.
## [87:00]
Bye.
## [87:30]
Bye.
## [88:00]
Bye.
## [88:30]
Bye.
## [89:00]
Right?
Let's continue with the remaining part.
Is everything fine?
Are you able to hear me?
Screen is visible.
All good?
Yes.
Great.
So let's learn about the next technique
that is prime factorization.
All right?
So guys,
let's see if I give you a number.
For example,
12.
So can you tell me
how you can prime factorize 12?
So I'll take that.
Do not take that towards the end.
## [89:30]
Do not span.
Okay?
Okay.
If we prime factorize 12,
we should get 2
into 2
into 3
into 3.
Right?
Right?
Right?
Right?
Right?
## [90:00]
So let's go.
## [90:30]
Let's continue with the remaining part.
Is everything fine?
Are you able to hear me?
Screen is visible.
All good?
Yes.
Great.
So let's learn about the next technique
that is
prime factorization.
All right?
So guys,
let's see if I give you a number.
For example,
12.
So can you tell me
how you can prime factorize 12?
## [91:00]
So I'll take that.
Do not take that towards the end.
Do not span.
If we prime factorize 12,
we should get
2
into
2
into
3.
Right?
If I give you
n as maybe
15,
15 will be
always how much?
This will be
3 into
5.
Correct?
Let's see if I give you
n as
37.
37 itself is the prime number.
You just write 37 here.
If I give you
n as maybe
36.
## [91:30]
So 36 is
4 into 9.
That is
2 into
2
4
3
12
356.
Yes.
Guys,
we have to prime factorize
a given number.
All right?
So,
again,
I'll ask you guys,
guys,
how you can do this?
Think of the first principles,
how you can print,
how you can prime factorize
a given number?
Let's try to solve this
first in order
n time.
Okay?
Let's say we are on 12.
We are given n as 12.
Right?
## [92:00]
The smallest prime,
any number can have
is how much?
2.
Right?
So,
I'll start my loop
from 2.
I'll go till n
in case the number
is prime itself.
Okay?
Now,
if I say,
if n mod i is 0,
if I just print i here,
so guys,
what this code will do?
What this code will do?
This will print all the factors
of n except for 1.
So,
if n is 12,
this will print
2,
then 3,
then 4.
Oh no,
6.
Oh no,
right?
So,
we do not want
these non-prime factors.
## [92:30]
We want to prime factorize
this number.
Yes?
So,
this part is not good.
But,
what we can see here is,
if,
let's say,
2 was a factor of 12.
Right?
Now,
2 can occur multiple times
in this 12.
So,
2 into 2.
Right?
So,
what I will do is,
I will write a while loop here.
That while,
n mod i is 0,
you keep on printing i.
And,
at the same time,
divide this n with this i.
For example,
we are getting n as 12.
## [93:00]
So,
n will be 12.
Right?
We start from 2.
2 is a factor of 12.
Yes.
So,
while,
2 is able to divide 12,
print 2.
So,
2 divides 12,
perfect.
You print it 2.
So,
this gets printed.
Right?
You divide n with i.
Now,
the remaining number you have to print is 6.
Correct?
Then,
you are on 6.
Is 6 mod 2 equal to 0?
Yes.
So,
you print again 2.
So,
this 2 also gets printed.
The number remains is 3.
Now,
we come out of this loop because
3 mod 2 is not 0.
We do i plus plus.
## [93:30]
i becomes 3.
Is 3 mod 3 equal to 0?
Yes.
So,
we enter this y loop until this 3 divides this n.
Keep on dividing it.
So,
you print 3 here.
This n becomes 1.
You come out of the loop.
And,
here i is,
you do i plus plus,
i becomes 4.
n has now become 1.
So,
you come out of this.
Come out of this.
Does this code make sense to everyone?
That how this code is helping us to prime factorize a given number?
Yes.
Did you understand that how 4,
6 and 12 were ignored because of this y loop?
Whenever you go to 4,
right?
## [94:00]
You will never get 4 as a factor.
Why?
Because all 2s would have been extracted from this n.
It will never have 2 as its remaining part.
Lightweight,
easy.
Okay.
Yes.
If I ask you,
how much time this code will take?
How much time and space this code will take?
So,
if you see,
I have taken n as 12,
right?
And,
only,
we went only till 3.
At 4 it stopped.
Correct?
Some iterations happened in the middle.
No problem.
But,
if n was 37,
in that case,
this loop,
## [94:30]
will run only for one time,
only in the last at 37.
Then,
it will stop.
Sometimes,
it can end early.
Sometimes,
it can get till order n.
So,
can I say,
it can at max,
we order n in time,
and order 1 in space.
Think about this.
Will this be n log n?
n log n ta bota,
jab,
hum proper n tak jate.
Let's say,
n is 12,
right?
This n is always changing with this iteration.
Yes or no?
If n was 12,
right?
So,
2 was a factor.
We printed 2.
Now,
n became 6.
Yes.
Again,
## [95:00]
2 is a factor.
n became 3.
We printed 2.
We do i++.
i became 3.
Again,
a factor.
Print 3.
And,
we are done.
Hum 12 ta dai hi nahi.
We just went till 4.
And,
some 3 iterations happened here.
Correct?
Chikke?
Yes.
So,
was it n?
It is surely something less than n.
For sure.
We ended before.
Okay.
Now,
what happens here?
In case of prime number.
When we have a prime number,
in that case,
all numbers are ignored.
Except for n.
This loop never runs.
This part never runs.
At 37,
this loop runs only once.
Only once.
N is in the worst case scenario,
## [95:30]
total iterations that can happen through this code,
will be n only.
Will be n only.
Yes.
It's nearly n only,
right?
So,
it is order n.
Is this fine with everyone?
It cannot go beyond n.
Amisha n se kami ho ga.
N ho ga worse ke maja number put prime ho ga.
Correct?
Chikke?
Now,
can you time factorize this?
Again,
same thing in root n time.
We have done this in n time.
Now,
I'll give you this as a homework.
That,
can you optimize this to root n time?
## [96:00]
Very few lines to change here.
Chikke?
Just try this on your own key.
How can you do the same thing in root n time?
Chikke?
I'll move to the next part.
Next part is more important.
Chikke?
Now,
in this problem,
we were asked to prime factorize only one single number.
Only one single number,
right?
We get only one n and prime factorize it.
Now,
we can get queries.
We can get queries to prime factorize.
We can get prime factorization queries.
So,
constraints will be something like this that
queries can be till 10 to the power 6.
You can be asked 10 to the power 6 queries.
## [96:30]
Okay?
And the number in every query,
let's call it x,
that can go till 10 to the power 6 as well.
Correct?
Okay?
Now,
the problem is,
you cannot apply this logic.
n to chalega hi nahi.
Root n bhi nahi chalega.
Okay?
So,
we need something better.
We need something better.
Now,
instead of asking one single query,
we can be asked a lot of queries.
Okay?
Is everyone clear to the problem statement?
Let's say I ask you here,
x when I could be here,
12.
So,
you have to print 2 into 2 into 3.
If I give you x as 15,
you have to print 3 into 5 and so on.
## [97:00]
A lot of queries can be asked.
A lot of queries can be asked.
In the previous one,
we just had one single query.
Only one single query.
So,
that was not a problem.
But this time here,
it can be asked a lot of queries.
A lot of queries.
Okay?
I mean,
we cannot all factors for all x.
Okay?
Okay?
So,
now,
without wasting any time,
I will tell you that
what we have to do here is,
there is a concept known as
SPF.
Now,
what is SPF?
SPF is
smallest
prime factor.
## [97:30]
Smallest prime factor.
Okay?
Whenever I say SPF,
SPF means
smallest prime factor,
not what you find in the sunscreen.
What difference is that?
Okay?
It is smallest prime factor.
Okay?
Now,
I will take an array.
Let's take some big array.
Okay.
So,
I will remove this.
Let's start filling this array first.
First I will explain what is SPF
and how it can help us.
Okay.
Okay.
Can you tell me
the smallest prime factor of 2 maybe?
## [98:00]
The smallest prime that 2 has?
2 itself?
Yes.
Smallest prime that 3 has?
3 itself.
Smallest prime of 4?
2.
Yes.
Smallest prime for 5?
5 itself.
Smallest prime for 6?
3.
Oh, sorry.
2.
Who is the smallest prime for?
6.
Correct?
Okay.
Smallest prime for 7, guys.
7 itself.
Smallest prime for 8?
8 will be 2.
For 9 it is 3.
## [98:30]
For 10 it is 2.
For 11.
11 itself.
For 12,
2.
13,
13.
14 kill a 2.
15 kill a 3.
16 kill a 2 again.
Then 17.
17 itself.
2.
19 itself.
And 2.
And 0 and 1.
Are not required.
I will just ignore them.
I will just ignore them.
Alright?
Okay.
So,
if let's say we have this SPF array with us.
The smallest prime factor array with us.
Okay.
Guys,
now if I ask you to prime factorize maybe let's say 16.
How can you prime factorize 16 using this array?
## [99:00]
How do you start?
You say,
actually we want to prime factorize 16.
You go to 16.
Smallest prime for 16 is 2.
Okay.
Print 2.
Now remaining part is what?
8?
Go to 8.
Smallest prime for 8 is what?
2.
Great.
Print 2.
Remaining part is what?
4.
Go to 4.
Smallest prime for 4 is 2.
Print 2.
And go to remaining part.
Remaining part is 2.
Achha.
Smallest prime for 2 is 2 itself.
Print 2.
Remaining part is 1.
Go to 1.
And we stop.
Let's do this one more example.
## [99:30]
Let's say we want to prime factorize maybe 20.
Okay.
So,
we start from 20.
Smallest prime of 20 is what?
2.
We print 2.
And remaining part would be 10.
Remaining part here would be 10.
So,
we go to 10.
SPF for 10 is 2.
You print 2.
And remaining part is how much here?
5.
You go to 5.
SPF of 5 is 5 itself.
You print 5.
Remaining part is 1.
You go to 1.
You stop.
Okay.
Is everyone getting this idea that how this array is helping us trying factorize the given number?
## [100:00]
Yes or no?
Let's say I give you n as maybe 15.
So,
SPF for 15 would be 3.
So,
you print this 3.
And you know remaining part is what?
15 by 3.
That is 5.
You go to 5.
5 by 5 you print 5.
Remaining part becomes 1.
You go to 1.
Yes or no?
Yes.
So,
very easy to code this.
So,
if you have your SPF array with you,
what you can say is,
you take X in the query,
## [100:30]
int X,
c int X.
Then you write a loop,
while X is not equal to 1.
First of all,
you print here,
iska smallest line kya ho ga?
So,
you print
SPF for this X.
And now,
this remaining part would be,
you divide the number X with SPF.
That's it.
And this loop will help you try and factorize a given number.
Yes,
we just have to build or pre-compute this SPF array.
But,
agar ek bar build ho ga,
so kya ye kar sate ga mesha?
## [101:00]
Yes,
everyone here with this part.
But if we have this array with us,
we can simply write a code like this.
Yes?
Now guys,
if I ask you,
how much time this code will take?
How much time this code will take?
I'll come to SPF array once again.
But how much time this code will take?
Can you see?
We are dividing on every step.
We are dividing this X on every step.
And,
it will at least be divided by 2 at every step.
Even if it is 16,
we go to 8,
we go to 4,
we go to 2,
we end it.
Even if it was 15,
## [101:30]
we go to 5,
again we go to 1.
So can you see?
In the worst case scenario,
it can only be log n.
It can only be log n in the worst case.
Okay?
In the worst case scenario,
we can say it is log n.
Right?
Okay.
So now queries are super fast.
We can prime factorize a given number in log n time very easily.
Yes?
Now the only part remaining is that,
how do we build this SPF array?
How do we build this SPF array?
Acha.
Before we do that,
guys,
can you identify the prime numbers from this SPF array?
## [102:00]
So we know prime is 2 is a prime number.
Then 3 is prime,
5 is prime,
7 is prime,
then
it will write from here.
So primes are what?
This 2 is prime,
3 is prime,
5 is prime,
7 is prime,
then we have 11,
13,
17,
19.
Guys,
can you see something special about these primes?
Yes?
Can you see a number is prime?
Number is prime.
If
## [102:30]
SPF of i
is i itself,
the smallest prime
for this i
is the number itself.
That means this number i is prime.
Yes or no?
Correct?
Yes?
Now,
again we can use a sieve style logic here
to build this SPF array.
Let's see how we can build it.
So,
first of all,
we create a SPF array.
We create a SPF array.
Maybe of size n plus 1.
So,
guys,
what do we do in sieve?
Sieve,
what do you mark everyone as prime?
You mark everyone as prime.
Here also,
you mark everyone as prime.
## [103:00]
How do you identify prime in this case?
You mark SPF of i equal to i.
Okay?
So,
you mark everyone as prime.
Mark
everyone as prime.
So,
you start your loop
from maybe 2.
Go till n.
You say our SPF of i
is i itself.
The number itself
is a prime number.
First step,
you mark everyone as prime.
Now,
from here,
from here,
we start our loop
from 2.
## [103:30]
What do we say?
If
this number i
is a prime number,
how do we check for prime?
We say if SPF of i
is equal to i.
If this i is a prime number,
go to all its multiples.
That means,
start your loop from i,
go up till n,
j plus equal to i
and update
their SPF.
SPF of j
will be equal to minimum of
SPF of j,
i.
## [104:00]
Okay.
So,
let's discuss this.
Is everyone clear with the first part?
We create one SPF array
and mark everyone as prime.
Yes?
Okay.
So,
I'll take this array as a reference.
I'll take this as an example.
So,
first,
what do you do?
You mark everyone as prime.
How do we say a number is prime or not?
We say that if SPF of i
## [104:30]
is i itself,
number is prime.
We mark everyone as prime.
So,
2 by 2 are here,
3 by 3,
4 by 4,
5,
6,
7,
8,
9,
10,
11,
12,
13,
14,
15,
16,
17,
18,
19,
and 20.
Okay.
Great.
Now,
we start our loop from 2.
Guys,
is 2 a prime number?
Is 2 a prime number?
Yes.
How do we check?
If both these things matches,
it is a prime.
What do we do?
We go to all its multiples,
go to 4,
go to 6,
go to 8,
and so on,
and update their SPF.
So,
we start our loop from i.
You can start from 2 into i also.
No worries with that.
## [105:00]
You can start from 2 into i or i into i.
Both will work.
I'll start from 2 into i in this case.
Okay.
So,
I go to 4.
What do I check?
4 ka smallest prime 4.
But,
I have a better answer.
I have 2.
So,
I'll make this 2.
I'll make this thing 2.
So,
this becomes 2.
Go to 6,
make it 2.
Go to 8,
make it 2.
Go to 10,
make it 2.
2,
2,
2,
2,
2,
and 2.
2 goes to all its multiples
and make their SPF as 2.
Right?
Aman,
what do I do?
## [105:30]
Is everyone clear with this part?
2 went to all its multiples,
update their SPF to 2.
Okay,
minimum clear.
But,
first they clear.
First they clear,
yes,
okay.
Now,
we go to 3.
3 b prime.
Yes.
So,
we go to all multiples of 3.
3 b prime 6.
Now,
you see,
now 3 is called 3 mark
but we already have a better answer to there.
That's why this line is important.
That's why it is important.
## [106:00]
Now,
you can see minimum
why it looks like here?
If the first one is better answer,
so let's keep it that only.
So,
3 will go to 6.
Okay,
2 will go to 9.
2 will go to 9.
9 will go to 9.
9 will go to 9.
Make it 3.
12 will be already 2.
Don't change it.
15 will make it 3.
18 will be already 2.
Don't do anything.
That's it.
Now,
4 will go to 5.
4 is not prime.
4 is not prime.
Correct?
So,
that means,
no need to run a loop for this.
Directly go to 5.
Up now.
What 5 will do?
Go to all its multiples.
Go to 10.
## [106:30]
Go to 15.
Go to 20.
And update if the value is still more than 5 there.
Again,
can we start from I into I in this case?
Because the smaller values,
before that will already be marked.
That 5 ke liye,
yet 10,
15,
20th already pehli marko cho ga ga ga na.
Because of 2 and 3.
We can start from 25.
Because that would not have been marked yet.
But the same logic.
Right?
Are you guys able to understand this part?
That how this code is working?
Yes.
## [107:00]
We are using minimum.
Because we are storing
the smallest prime factor.
It says in the name itself,
the smallest prime factor.
That's why we have taken a minimum here.
Even if we start from I into I,
still this minimum is important.
Still it is important.
Because,
let's say this 5,
even if you go start from 25,
you will want to go to 30 also,
after that point.
But we already have a 2 there.
Don't make it 5.
Stick with 2 only.
Stick with 2 only.
That's it.
Okay?
Guys,
this code is exactly same as CIF.
If it is prime,
## [107:30]
go to all its multiples.
Again,
you can do root n.
You can do root n.
With the same logic.
Correct?
So it is exactly like CIF.
So time would be how much?
n log of
log n.
Space would be
order n
because of this
SPF array.
So,
we pre-compute
or build this SPF array
and then we are ready
to answer any
query which is coming our way.
In log n time.
All right?
Clear to everyone.
This SPF has a lot of applications.
## [108:00]
This exact code will help you a lot
in the longer run.
Okay?
Okay?
So prefer writing it like this only.
As I can see some people are saying
mark everyone minus one.
Don't do that.
You will be
grateful in future.
You will be happy in future.
Right?
This code can be used
as it is at a lot of places.
Don't play dirty games.
Keep it simple as it is.
Okay?
All right?
This is perfect.
So we pre-compute this.
We pre-compute this.
And once we have pre-computed this
now for every query
we run this loop.
So this loop will come in
a while loop
while
queries minus minus
## [108:30]
take the input
and you do this.
So this will be
overall will be
n
log of log n
to pre-compute
or build the SPF plus
Q into log n
to answer all the queries.
This will be the final time taken.
Space would be ordered.
Okay?
Is everyone clear with this?
Any doubts in this time?
Okay.
So
this was the class.
This was the number three basis
that we should always
keep in mind.
So today we have
just not learned CIF.
We have learned
all its variations
using which
## [109:00]
we can solve
a lot of problems.
Because CIF directly
is not asked that much.
You are asked
those variations
which we have covered
in detail.
Now
you have an assignment
on code forces
which contains
10 high quality problems.
Go and solve that.
Maybe you can solve that
tomorrow.
but
that will give you
a lot of clarity
on these concepts.
Okay?
And
do not get disheartened.
I will share my solutions
as well.
Okay?
But try to learn from that.
Tabhi we are going to learn from it.
Okay?
Randham says
GCD and LCM.
Okay?
I will just
give a quick
## [109:30]
GCD and LCM.
So
GCD
we can do
when we study recursion.
I will just give a
toadaboth hint.
In class
have you done something
on this
Euclidean's algorithm?
To find
HCF of two numbers.
Euclide division
lemma or something like that.
Kuch kia phele ya sa?
Class 10th me
other topic
in CITI me.
Right?
So same logic
is used to find
GCD
or HCF.
Because that can be used
to find
GCD
or HCF
in quicker time.
## [110:00]
I am going to discuss
future class mein.
And agar
GCD
nikaal paoge.
LCM nikaal na.
Bhoot simple hai.
Because if you remember
let's say we have
two numbers
A and B.
There is a formula
that exists
that A into B
is equal to
HCF
their HCF
into their LCM.
Correct?
Kuch asa formula
bhi hotata
class third
pardha hoi wala.
If you can find
HCF
with this idea
I think
at the same time
can you also
not find LCM?
Agarami A patay
B patay
B patay
B patay
## [110:30]
Thank you.
## [111:00]
Thank you.
## [111:30]
Thank you.
## [112:00]
Thank you.
## [112:30]
Thank you.
## [113:00]
I will look while in this point.
## [113:30]
Do not get distracted.
I will share my solutions as well.
Okay.
But try to learn from that.
Tabi hum aage about buying.
Okay.
Gundam says GCD and LCM.
Okay.
I will just give a quick GCD and LCM.
Right.
So, GCD we can do when we study recursion.
Okay.
I will just give a little hint.
Okay.
I will just give a little hint.
Guys, in class 10, have you done something on this Euclidean's algorithm to find HCF of two numbers?
Euclid division lemma or something like that?
## [114:00]
I will just give a little hint.
I will just give a little hint.
I will just give a little hint.
I will just give a little hint.
Right.
So, same logic is used to find GCD or HCF.
Okay.
Because that can be used to find GCD or HCF in quicker time.
I am going to discuss in this future class.
And, if you remember, let's say we have two numbers A and B.
We have A and B.
There is a formula that exists that A into B is equal to HCF.
Their HCF into their LCM.
## [114:30]
Correct.
If you can find HCF with this idea, I think at the same time, can you also not find LCM?
If we know A, B know it.
Thank you.
## [115:00]
Thank you.
## [115:30]
Thank you.
## [116:00]
Thank you.
## [116:30]
Thank you.
## [117:00]
So, because only you guys have stayed till the end, so only you guys will get the opportunity
to decide this.
I'll do a poll right now.
I will not give Discord people chance today because they are not here.
Yeah, this will also include it.
So, slavers will be, slavers will be what would have been in the last one.
So, please check that.
## [117:30]
Set maps, right?
Then we have, okay, we have sliding window.
Sliding window and two pointers will be classed.
Next will be binary search.
We will have math also, right?
We will have these three topics.
So, kaafi kush hai karen na.
Let's jay kar le.
Can I launch my own poll?
## [118:00]
Nahi, yaar.
I have to do a yes or no.
So, guys, say yes for Sunday.
And no for Wednesday.
So, let's keep on Wednesday.
That is only 2nd April.
Right?
## [118:30]
No Sunday.
Now, have a quick break for rest karo, aram karo.
And kal vaapas vaapas continue karo.
Okay?
So, thank you so much, everyone.
I will see you next week.
Next week, we will start with bit manipulation.
Next topic, bit manipulation.
Aramara, right?
And then this 2nd phase will also get completed.
All right?
Okay, I think someone has given me a quote.
## [119:00]
Hence, sir, I am getting a TLE.
Your code looks fine.
Reason for TLEs, you are not using FastIO.
Just search what is FastIO.
And that would be good to go.
Alright, Kevin is saying for a CP class.
Currently, my studio is very busy, but
maybe somewhere in holidays, we can make some time
for that as well.
Thank you so much everyone. Good night. See you guys next week.
Bye-bye. Good night. Take care.
