# Week 15.1 - DSA Bit Manipulation Part 2

## [00:00]
Yes, first I will be to create a mask. We will create a mask like, this is it. Our focus
is on this particular bit. What we will do? We have created a mask such that we have a
1 rackhau and take off the highest power output that you can take. What should happen?
So 51 we have, right? Can I take 128? Can I take 64? No. These are more than 51.
And remaining everyone. But can I take 32? Yes. We can take 32. Here we should have one
here. Can we take 16? Can we take 16 as well? Can we take 16 as well? Can we take 16 as well?
## [00:30]
Yes. That's exactly what we do. Then next would we create one here and can we take 8?
Okay. Then what's the benefit of this? Can we take 8 here? If we do AND, if we do AND,
what will happen? Because we are doing AND, this whole part, this whole part, this will become
0. Everyone will be 0 and 8. Already number here, 48. Everyone after this, everyone after
this. So we cannot take 8. Okay. Guys, can we take 4? Now, what if we come here? Now, it depends.
Now, if it was you, we will get a 0 here. But if it was 1, we would have bought a
## [01:00]
48. What we can say is that we generate this mass. Can we take 2 as well? Now guys, how
do we generate this mass? Can we take 1 as well? Yes. Can we take 1 as well? Yes.
I mean, number 50, sum. If we can take 51, that's exactly what we want. Yes. Yes, perfect.
No, Priyanshu, your answer is wrong. We cannot do this. Let's see one more example.
Let's see one more example. Yes, Tarun, your answer is right. Let's take a better example.
So what we can do, we can create a mass with 1 like shift i. Okay. This is the mass. Next
step is, do AND with this. So we'll say, so what is the first power of 2 that we can include
in this? This was N. Can we include 28? No. If this result is 0. Can we include 32? No.
## [01:30]
If this result is 0? No. Can we include 32? No. We will say, the bid is 0 at this particular
place. We have a 0 bit or we have an unset. Include 16 here. But if the result is not 0, that means we add a set bit. Can we include 8 as well? Yes.
We can include 8 as well. That's how we can check some 25 because that is still fine. Okay?
This can we include 4? Is how you can make sure that the higher bit is always set? No. Say, what is the number? We cannot include 4.
Can we include 2 here? 1 N. Okay? And the area of focus is this particular piece. Okay? Now, your goal is to make sure this bit is set.
This will become 26. It will exceed 25. It cannot include 2. We have to change this to 1. Yes, we can. Number should become this.
## [02:00]
Number should become this. This becomes 1. And this will remain same. What we can represent, what we can do here? This N.
As sum of powers of power, in which there is no reputation, you start with the highest power that you can take. Again, you generate the mask.
And if you can take that, you print it and focus on the remaining part.
Now, once you have this mask with you. I copied the wrong line. I should copy this.
So, guys, if I ask you to write the code for this. How can you write the code for this?
How can you write the code for this?
So, we will put a 1 here. We will put a 1 here, right? This is. And remaining, everyone will be 0.
## [02:30]
What do we do the first step?
First step, what do we do?
0 here as well.
So, find out this power mask that we put, find out the nearest power of 2. And this time, what we do?
We do a power.
So, how or will help us?
So, whatever was before this bit.
Before this bit.
If I give you everyone remains same.
Yes.
N equals.
Everyone after this.
So, correct.
Everyone remains same here as well.
We will loop over this.
Now, here we have put a 1 until when we do OR.
You are less than equal to this.
0 will become 1.
That's what we want.
What we can say is.
And 1 will always remain 1 only.
Exactly.
So, very easy.
We will say, again you generate the mask.
## [03:00]
Power of 2.
And the next step will be nearest.
To do OR.
To do OR.
This will be the nearest.
That's how easy it is.
Power of 2.
That's how we can say.
So, let's say N is 51.
Okay.
So, we can start with 1.
We can revise the next one.
The next one was tau the line becomes 4, 8, 60, 32.
So, then 64.
Here we have 0.
What should happen?
It should become 1.
At 64 we can stop.
If we would have 1 here.
Yes.
At 64 we can stop.
Take both the examples.
Okay.
But, in case we had 1 here.
Can you take 64 here?
We should still get it.
No.
So, we will start to toggle it.
## [03:30]
So, this should be 0.
So, 0 should become 1.
1 should become 0.
I will bring this loop.
And the remaining part should remain same.
Remaining things will remain same.
How can we toggle ISPT?
Does anyone remember the logic of this loop?
We will cover this toggle.
Okay.
And as soon as it becomes 64.
Yes.
What we can do, we can use ZOR.
So, again we generate this mask.
And this time we do a ZOR.
This time we do a ZOR.
I do not need to print this right now.
ZOR will help us.
The nearest power of 2.
Everyone before this.
At this point.
Because we have 0 here.
We have 0 here.
1 ZOR 0 will be 1.
But 0 ZOR 0 will be 0.
What do we want?
What do we want?
Everyone after this will also remain same.
## [04:00]
If we have 0.
0 ZOR 1 will be 1.
Perfect.
And 1 ZOR divided by 0.
That's exactly what it is.
In this case the nearest power of 2.
ZOR can help us.
In this case ZOR can help us.
That we can take.
This time we do ZOR.
This time we do ZOR.
Now we have to unset.
Now we can start our process.
Now we have to unset ISBIT.
Now if we have 0 here.
Zero remains 0.
Now guys.
Can we take 32 with our answer?
But can we take 32 with our answer?
Yes.
We have to make it 0.
We have to make it 0.
We have to make it 0.
We have printed 32.
The remaining part will be how much?
The remaining part will be how much?
What we can do is.
This mask will not help us.
Can we subtract?
This part will become 0.
## [04:30]
That's not what we want.
If we do all.
If we do all.
This thing will always become 1.
Always become 1.
Again.
Or will not help us.
Can we do ZOR.
ZOR will not help us.
Can we do ZOR.
ZOR will not help us.
Can we subtract?
This part will become 0.
This part will become 0.
This part will become 0.
This part will become 0.
That's not what we want.
You print it.
Can we do ZOR.
ZOR will toggle it.
ZOR will not toggle it.
It will go over this variable.
Then we go over this variable.
So this time.
Instead of having this mask.
We generate the complement mask.
What is the complement mask?
It is below this end.
We can take this.
As soon as we take this.
## [05:00]
Everyone here is 1.
What happens?
The remaining part is now.
Remaining place is 1.
Remaining place is 1.
Remaining place is 1.
Can we take 8?
No.
Remaining is just 3.
We cannot take 8.
Now.
Once we generate this mask.
Can you take 4?
No.
We cannot take 4.
Can we take 2?
What will happen if we do?
Yes.
We can take 2.
Everyone before this will remain 2.
And the remaining part will remain 2.
Now.
Because.
Here we have 0.
Here we have force to be put as 0.
So no matter what the remaining part is.
It will become 0.
The remaining part will become 0.
Right.
So this time the mask.
## [05:30]
What we can see?
The complement.
Until this number becomes 0.
Until this number becomes 0.
And now we can just do.
N is greater than 0.
And what do we do?
Yes.
Yes.
Everyone remembers these rules.
This current.
Everyone remembers this concept.
This is less than equal to 0.
In the entire manner.
Yes.
I mean.
N minus equal to 0.
Now the remaining part is 19.
The remaining part is 19.
Yes.
The problem says that.
And at every step.
From here we have to go back to 16.
The task is to remove.
How we can go back.
How we can right most.
## [06:00]
We have to do.
Current.
Divide equal to 0.
Given the number N.
Your task is to remove these.
Right most set bit.
Okay.
So I will give you an example.
This will be n.
That will be selected.
Okay.
15.
How you can even tell.
How you can write 15 in binary.
So what this loop.
Perfect.
How this loop will go.
4 times 1.
So this loop is 4 times 1.
The nearest power of 2.
Now the question says U2.
So if n is the right most set bit.
What will happen in this loop?
It will cover 1.
2.
So this point of time.
So we should.
This current will be 64.
Once we unset it.
The number becomes.
## [06:30]
Do we want to learn the answer?
No.
Answer should be.
Anyway.
Tell me what will be the decimal conversion of this number.
I will write this number in decimal.
Say here.
Yes.
This will be 14.
Once we have this.
So if the input was 15.
The answer will be 14.
So we will check what answer.
This will be 14.
14 is the answer.
We will say.
Okay.
Great.
Let's take right now.
Let's say.
The number was.
Current is 32.
The number was.
Current is 32.
And 10 is 15.
Okay.
So can we.
Let's add one more.
Can we include.
Is this current less than equal to.
## [07:00]
Yes.
So guys.
How do we write 36 in binary print?
32.
How do we write 36 in binary print?
32.
How do we write 36 in binary print?
Can you tell?
N.
51.
N.
51.
That will be 32 plus 4.
32 we have to take.
16 do not take.
No.
This will be the binary of.
Now.
Can we include 16 in the answer?
We have to unset the right most.
16 is less than equal to 19.
So in this case.
We will see.
It is this one.
And the remaining part.
Unset it.
Once we unset it.
16 happens.
And the remaining part is 3.
What do we get?
## [07:30]
16.
19 minus 16.
That will be 3.
This thing will also become you.
From 16 we go to this.
What is this number?
What is this number?
Can we take this 8 in the answer?
Okay.
Now guys.
If you were given this problem in an interview.
How can you solve this?
Can we take 4?
We can solve this from more than 3.
We cannot take it.
Can we take 2?
Yes we can do to solve this.
So.
We print 2.
And subtract that from n.
The remaining part is.
What I can think of is.
You start from the right most.
Yes we can.
We are going to find the right most set bit.
Then take this.
We print 1.
So start from 0.
Okay.
We say 0 is.
## [08:00]
0.
Yes.
We finally find a 1.
This is the right most set bit.
Because we are coming from right old.
This is the right most set bit.
As uniquely set of 1.
What do we can say?
Okay.
How are we?
0, 1, 2.
So.
We can call the function unset.
We can call the function unset.
As the remainder.
We will pass this in.
And pass this.
And that is 2.
You can see that this is more intuitive.
And return.
That is the method you have crammed.
Not really understood.
That's how things work.
So we will start from the right.
1 by 1.
That's how things will work.
A set bit.
So unset.
That's how things will work.
So right.
## [08:30]
So we have to start from right guys.
Right means this is 0th bit.
1st bit.
We find the nearest power of 2.
And post that.
That means that we can select.
I plus plus.
That's how much time this code will take.
If we have a set bit.
We will say.
First how to check it is set bit or not.
Again we can call this function.
Check is bit.
So this loop.
Depends on these functions to solve these kind of problems.
This will be log of n.
So we will say.
Right.
And how much time this loop can take again.
In the worst case.
Again log n.
If this n has a 1 here.
We have a 1 here.
If it doesn't work.
So 2 into log of n.
At the same time.
If it is 1.
Then we have to unset it right.
## [09:00]
That is the only thing.
Then we can just call this.
Alright.
Just call this.
Check it.
Great.
That's it.
Maybe we can have an answer variable here.
That is same as n in the beginning.
Order will be log.
Now guys.
Comes the concept of binary numbers.
Now comes the concept of binary numbers.
Answer will be unset ith bit.
And then you break out of this loop.
Okay.
Break out of this loop.
How many of you know already about binary numbers?
What are binary numbers?
Answer.
What is binary?
Binary is nothing but 0s and 1s.
Right?
Binary means 0s and 1s.
Have you heard this thing that everything starts from the rightmost bit is stored.
## [09:30]
As soon as we find a binary here.
We see.
Achai.
It's got a one set.
So you break any binary.
Correct.
Okay.
So let's say if you have n equal to 1.
So how this number will be stored in your computer.
Now if I ask you.
In the worst case scenario.
So in the worst case scenario.
How many times this loop can run?
51 is.
In the worst case.
This part.
Right?
We can write 51 like this.
This loop can run how many times?
The sum of these numbers.
Right?
So think like this.
31.
So we have.
You find all these powers at 31st place.
Or this loop is going from.
We will have.
This loop is going from.
16.
## [10:00]
0.
8.
4.
2.
Last will be 30.
That is included.
Out of these powers.
31 times.
All we have selected.
So this in the worst case scenario.
That we find.
One at the very end.
16 at the very end.
That means this loop can run 31 times.
So if we select.
These four items.
There some will be.
If I ask you guys.
Can you solve this problem.
Without running a loop.
And the elements.
That you have not selected.
Will be stored as 0.
So that's how.
Does anyone have any idea of this.
51 will be stored in binary.
How we can solve this problem.
That's how 51 will be stored in binary.
That we have to.
Unset the rightmost.
## [10:30]
That's how.
First thing is to find.
The binary.
The common sense of.
What all numbers.
You may have taken.
And put a 1 there.
Not taken.
It means 0.
In this case.
If you write a code like this.
This will ask you.
To find.
Let's say the binary of.
But in reality.
I will tell you.
How you should put it in this.
16.
Plus 8.
In the worst case.
You would have taken.
16.
If you write.
All powers of 2.
Till 16.
That is.
16.
8.
4.
2.
## [11:00]
Whenever you want.
In binary.
Unset.
The rightmost.
1.
We can use.
Amazing formula.
That is.
How you can convert.
Any number into binary.
Any number into binary.
We can use.
The result.
Of this.
This will come.
We know that.
There are only two types.
That is.
Int and long.
This will unset.
The rightmost.
Sit.
Let's prove this.
Let's prove this.
51.
Can we represent using.
How many bits.
1, 2, 3, 4, 5, 6 bits.
Now.
If you want to.
## [11:30]
Unset.
The rightmost.
That means.
This integer.
Can represent.
First thing is that.
If this is N.
Can be written within.
If this is N.
32 bits.
First you have to find.
N-1.
N long long.
First find N-1.
Can represent all numbers.
Till 64 bits.
Now.
How to find N-1.
Till 64 bits.
To minus 1.
Let's say we have 51.
That.
All of them will become 1.
It is this part.
1.
0 will become 1.
This part is 51.
At this place.
Now.
Till this point.
## [12:00]
How many places.
So.
Numbering will start from the right side.
It is.
2 raised to power 0.
2 raised to power 1.
2 raised to power 2.
So.
0 here.
The rightmost set bit becomes 0.
And everyone before that.
Will become 1.
The last place would be how much nice.
Does everyone agree with this.
That because.
When we do a plus 1.
And it will get back to.
A 0 will be there.
A 0 will be there.
That only.
That when you do a minus 1.
What happens.
Rightmost set will become 0.
And all of the remaining part.
After that will become 1.
Stored as 0.
Remaining part will be stored as 0.
Because when we do a plus 1.
Because integer will get back in.
## [12:30]
Now.
Is off.
32 bits.
Integer is off.
As soon as you do.
And width of these two numbers.
If you want to store this.
This part will remain.
Again will be same.
Because nothing has changed here.
You will get the same result.
On this part.
64 bit for long.
Now what happens here.
What happens integer.
You will have 1 and 0.
0 and 1.
So you have kind of.
Flipped everything in this part.
So.
Flipped everything in this part.
So.
Everything here will become 0 only.
Everything will become 0 only.
So only these places will be used.
Yes.
And.
Remaining would be 0.
That we have selected only these places.
And all of them are 0.
## [13:00]
Unset the.
Rightmost set bit.
Unset the.
Rightmost set bit.
Is everyone clear with this part?
Is everyone understand this?
That how.
N and n minus 1.
Given a number n.
Given a number n.
Can you print its binary form?
Take one more example.
Can you print its binary form?
What we can say.
Let's say our n is.
Can you just make.
A simple modification.
Something like this.
In this part.
That whichever element.
That you select.
Okay.
Let's take this number.
Else you can just do.
Okay.
Now we want to unset the rightmost set bit.
So first task is you find n minus 1.
Yes.
First you find n minus 1.
## [13:30]
Again same code can be used.
What will be n minus 1?
This n into binary.
To find n minus 1.
What you will do?
You will unset this.
Right.
So.
Why 31?
Why not 32?
Because Anuj.
Think of it like an array.
Right.
So if you have n elements in the array.
So indexing is from 0 to 1.
So if you have 32.
If the first guy is 0.
The last guy would be 31.
Right.
Okay.
Alright.
Now.
So does everyone agree that this will be n minus 1?
So if every byte is n minus 1.
Because every byte is n minus 1.
Because every byte is n minus 1.
We will get this thing.
We will get this thing.
This will be n minus 1.
Now.
## [14:00]
Correct.
Now we have discussed that how.
If you perform this.
51 will be stored.
In binary form.
It will remain the same.
We have discussed it.
Now the question is.
This part remains the same.
How negative something changes.
How negatives.
Will be stored.
And.
The remaining part.
How many subs already know about this concept.
This part.
Everyone will become 0.
Everyone will become 0.
In this part.
Yes.
Negative guys.
Because everyone is.
In the format of 2's complement.
Everyone is the opposite of each other.
Now.
What is 2's complement?
Now.
2's complement is.
That first.
You do.
## [14:30]
Find the 1's complement.
First.
Find the 1's complement.
Add a 1 to that.
Now.
If you have not heard of this before.
This is.
This will not make any sense.
Sir.
Give an example.
Ok.
Ok.
Now.
Let's say.
One important part is.
You can say.
You can say.
Both are ordered.
But still.
If you have to choose one.
If you have to choose one.
First approach.
Next approach is.
51.
Return.
51.
And.
N-1.
That's it.
Let's say.
## [15:00]
Ok.
Ok.
That's good.
That's good.
51.
What will happen?
Now.
Step 1.
One important part is.
You are running a loop.
51.
But.
Next tip is.
The TC for this is order 1.
That you find 1's complement.
Like in an interview will you mention that this is order 1 time.
Now what is 1's complement?
1's complement is.
2nd one is for sure.
1's complement is.
2nd one is for sure.
2nd one is for sure.
But.
You are saying TC is order 1.
So whenever you see a 0.
So do you think it order 1 analysis is good enough?
Whenever you see a 1 make it 0.
## [15:30]
So the problem here is.
How do you decide?
All of this will become 31 only.
Why not some other number?
Because the currency that we have.
And all these guys.
Assume that the numbers.
The number we are getting is 10 to the bar 9.
So this will become 31.
So this guy was 1.
It will become 0 here.
31.
Would be.
Able to store this part.
31 will be able to store 31 9.
But.
As soon as.
I changed the constraints.
To 10 to the 18.
Now will this code work?
First you find it will be enough.
For this number.
Then you think what?
Every bit?
No.
It will not be enough.
## [16:00]
Correct.
So in this case what will you do?
You will change this to.
You will change this to what?
63, 64.
Something like that.
Yes.
So that means.
What you keep here.
Depends upon.
The maximum value of n.
Yes or no.
What you keep here.
Depends on the maximum value of n.
So preferably.
Instead of writing.
I will write a k here.
Right.
And k.
Will be something dependent upon.
This max value of n.
Okay.
So it's 10 to the 18.
10 to the power 9.
We need.
Till 31 bits.
Correct.
Yes.
So what are these numbers?
What are these numbers?
## [16:30]
These are the log of this.
It is the log of this.
Right.
We can say k will be.
Log.
Or you can say max value of n.
Max of n.
So if it is 10 to power 9.
31 will be enough.
If it is 10 to power 18.
In that case.
51 in binary.
Or 63 will be enough.
51 in binary.
Okay.
So whenever it is order 1.
You can say it is log of n.
Let's say log of n.
Because it depends upon that.
It depends upon that.
So I am writing here an integer.
Okay.
51.
Yes.
Yes.
Is everyone fine with this?
Yes.
If you want to find.
The boundary of everyone.
This is shortly order 1.
## [17:00]
It is not any problem.
Whether it is long or long.
It will work in both of them.
But here you find till which place you go.
Depends upon the number.
Depends on the number.
Now what is one's complement?
Unless there may be a string with last sequence of 1.
Can also every bit.
That is also.
This loop is depending upon.
String size.
Every bit.
String size per event.
So wherever you see a 0.
So we can say it is 30.
We can say it is.
Depend upon this k.
That is the max value of n.
Max value of n.
So what will happen?
All these guys in the beginning.
All of them will become.
Is everyone clear with this concept?
That whenever you want.
To unset these the right most set bits.
What you can do?
What you can do?
## [17:30]
You can use this formula.
This is super important.
The formula is n and n minus.
n and n minus.
And this will be Europe at a lot of places.
Let's see.
Some more applications of this thing.
Some more applications of this thing.
Yes.
So now I will give you a number n.
First you find 51.
Then you invert every bit.
If it is a power of 2 or not.
So this thing is known as one's complement.
So if I give you let's say n as 32.
You should answer me 32 is a power of 2.
So the answer is yes.
That will make this 2's complement.
But if I give you n as maybe let's say 17.
17 is not a power of 2.
So you will answer it as no.
Answer it as no.
## [18:00]
I think we have discussed this same problem in the previous class.
Yes.
So what is special about the numbers?
So 1 will come here.
1 will come here.
What is special about this?
The power of 2.
So that's how minus 51 will be stored.
Yes.
So 1 is only 1 in binary.
2 will be 1 0.
4 will be 1 double 0.
How negative numbers are stored.
How negative numbers are stored.
How negative numbers are stored.
4 times 0 32 will be.
Yes.
Yes.
Are you just asking?
Yes.
Sir.
It's a special number.
Sir.
Power of 2.
If we have only one set bit.
## [18:30]
Let's say you again want to convert this thing into decimal.
Now if we just convert this again decimal.
Can you do over these 30 bits 1 by 1.
Let's say we have this number.
Right.
2 times 0 4.
This bit 1 by 1.
And just count how many set bits are there.
And if the count of set bits.
Right.
And if the count of set bits.
That's how we will convert this back to 51.
It's equal to 1.
Yes or no.
If we have this number.
That's how we convert this back.
Yes.
Yes.
Otherwise we can say it is not a power of 2.
Who said this?
I am going to explain it.
Now what will happen here?
What will happen now?
## [19:00]
This number will be.
2 times to power 31.
In this case.
How we can count set bits.
We will iterate over each bit 1 by 1.
And that again will take.
Around these many iterations.
Around log n iterations.
Yes or no.
30 or 60.
This will be a very big number.
Yes or no.
Then how it is negative 51.
How it is negative 51.
So count set bits.
Either we will do 30 or maybe.
You can decide.
This will also work.
Yes.
If you do this.
Then we get the concept of signed and unsigned integers.
See.
Get the concept of signed and unsigned integers.
So.
So.
By default.
In C++.
Again the same challenge.
## [19:30]
So what happens is.
Can you solve this problem.
Integer.
Without.
We know.
Integer.
Stores everything in 32 bits.
Integer stores everything in 32 bits.
Correct.
So.
The first bit.
This first bit.
Is reserved for signed.
Yes.
This bit is reserved for signed.
Perfect.
If it is 0.
If it is just do.
N and N minus 1.
If it is 1.
If it is just do.
N and N minus 1.
The result would be.
So.
First place.
So.
This formula.
In all of these cases.
So.
## [20:00]
That will get removed.
That will get removed.
That will get removed.
Everyone will become 0.
In a single step.
Yes.
So can we say.
If after doing.
N and N minus 1.
Which unsets.
Which unsets the right most set bit.
Will make the numbers 0.
We can say.
If N and N minus 1.
If this thing becomes 0.
In a single step.
That means.
It is a power of 2.
Otherwise.
It is not a power of 2.
Is everyone care with this?
Why this works?
Because we know that.
## [20:30]
Power of 2.
That means.
A set bit.
And this formula.
What does that set bit?
Unset.
So.
If it becomes 0.
That means.
It had only one set bit.
So we print.
Yes.
So.
I am saying.
One more way.
Is to right shift.
If right shift is 0.
Then it is power of 2.
But.
And how will you decide.
How many times.
You have to right shift.
How will you decide that.
For example.
Here you have to right shift.
One time.
Here two times.
Three times.
Four times.
Five times.
Six times.
## [21:00]
You have to run a loop there.
Right.
You cannot do that in a single step.
But.
Here.
You are saying directly.
Just do N and N minus 1.
And if that comes out to be 0.
The answer is yes.
Otherwise answer is no.
Okay.
Is everyone clear with this application.
Okay.
How this is helping us.
Okay.
Yes.
Yes.
Yes.
Every bit operation.
Every bit operation.
They say this.
And.
Or.
Zor.
Left shift.
Right shift.
Everyone.
Or toggle.
Everyone works in order one time.
## [21:30]
And they all are super fast.
They all are faster than the automatic ones.
That is.
Plus.
Minus.
Star.
Divide.
Modulo rate.
So.
In terms of supremacy.
These are much faster.
These are much faster.
Okay.
So.
Whenever you have.
A choice.
Prefer using these ones.
Prefer using these ones.
Okay.
So.
Let's move to the next problem guys.
Next one is.
Again.
Very simple problem.
Give the number and check if it is.
Odd or not.
Check if it is odd or even.
Very simple problem.
Very simple problem.
But.
The challenge here is.
## [22:00]
That you will set a number in it.
To just do a modulo with 2.
You can just do modulo with 2.
And if it is 0.
You will set a.
In this case.
The number is even.
Otherwise.
The number is odd.
But.
Now the challenge is.
You have to solve this.
Without using modulo operator.
You are not allowed to use this modulo operator.
Then how can you check.
The given number is odd or even.
Yes or no.
How you can check that.
But.
If you look here.
If you look here.
If you look here.
If you look here.
The number is odd or even.
But.
If you look here.
If you look at the first bit.
Yes Rishabh.
The code looks.
Check the least.
Yes correct.
## [22:30]
First bit here on.
Perfect.
First bit again.
1 is negative in nature.
Let's say 0.
0 is all 0's.
1 is.
All 0's.
Then you can not directly convert this like this.
1 0.
3 is.
You cannot do this.
4 is some 0's in the beginning.
What will happen internally.
What will happen internally.
5 is.
1 0 1.
Again.
Let's say you have this number.
Some 0's and then.
1 1 0.
Again the steps are same.
Again the steps are same.
Can you see a pattern.
Between all and even numbers.
What is happening.
What is the 1 compliment of this.
1 compliment of this.
Last.
## [23:00]
It will become 0 0 0 0.
This is the last bit of everyone.
And 1 1.
If you have a 0.
It's a 0 here.
0 1 0.
1 you have a 1 here.
2 has last 0.
3 has last bit.
4 has last bit.
Next step you do +1 2 this.
That means 6 has this bit.
Then you get what.
If you do a +1 here.
What will happen.
What is the most.
Or if the 0th bit.
If the 0th bit.
You will get this.
Now guys.
Can you see.
What is this number.
If 0th bit is 1.
If 0th bit is 0.
Is this 51.
If 0th bit is 0.
## [23:30]
Yes.
Again we got 51 back.
That means it is negative.
So this number is nothing but.
Negative 51.
Negative 51.
Yes.
All numbers have 0 at the end.
All even numbers have 0 at the end.
And all odd numbers.
Have 1 at the end.
So that means.
We just need to focus on the last bit.
Just focus on the last bit.
Okay.
So guys.
How we can check.
Whether the last bit is 1 or not.
The 0th bit is 1 or not.
How we can check that.
Can I simply call the function.
Check ith bit.
At this end.
Check the 0th bit.
## [24:00]
If it is 0.
That means.
The number is even.
Else it is odd.
Hello.
Hello.
What is everyone doing today?
Right.
Now.
When.
Check ith bit.
In that case.
In that case.
What we are doing.
In that case.
Significant bit.
Is reserved for a sign.
So we want to check this particular bit.
So we generate a mask.
So if we want to.
If we want to.
Check.
On this part.
Right.
So whatever the n is.
Whatever the n is.
No matter what do we have here.
What do we have here.
Our focus would always be on the last place.
## [24:30]
That means.
The mask will be 1 here.
And all 0's here.
All 0's here.
Right.
And we do and here.
So everyone here will become 0.
And.
If we had a 0 here.
We get a 0.
If we had a 1 here.
We get a 1 here.
Correct.
Yes.
Which in this case.
What is our mask.
What is our mask in this case.
This number is what.
It is 1.
Right.
It is 1.
It is 1.
It is 1.
Or it is 1 left shift 0.
That left shift 1 0 times.
That means the number remains same only.
Number remains same only.
Correct.
So technically we are just doing.
## [25:00]
And of n with 1.
And of n with 1.
So we can simplify it and say.
We can simplify it and say.
That if.
N and 1.
If n and 1 is 0.
That means the last bit.
The rightmost bit.
Is 0.
So it is even.
Otherwise it is odd.
It is odd.
Yes.
Yes.
So we will see a lot of people writing this kind of code.
Here up n and 1 checker low.
Agarwo 0 atar.
It is even.
If it is non zero it is odd.
It is odd.
Okay.
Is everyone fair with this as well?
Is everyone fine with this?
Right now you can check if the number is odd or even.
Without using the model operator.
You can use the and operator.
## [25:30]
You can use the and operator.
Okay.
Just do and with 1 and you are.
Good to go.
You are.
Good to go.
Alright.
Okay.
You must remember.
You must remember.
Okay.
Any doubt till this point?
All clear?
Okay.
Okay.
Cool.
Now we have covered till this part.
Next part.
I will give you some more problem based on this.
Okay.
Yes.
Have we already solved count set bits?
That given the number n.
## [26:00]
Count how many set bits are present in that number.
Right?
For example.
If we have n equal to 20.
So 20 in binary will be what?
16 plus 4.
Right?
So 16 will be 1.
8 will be 0.
4 will be 1.
And remaining 1 will be 0.
So 20 will have.
How many set bits?
20 will have 2 set bits.
1 set bit here.
1 set bit here.
The count is 2.
Okay.
If I give you n as.
Maybe 32.
In that case.
Delta is 1.
Here.
And 5 times 0.
This is.
In this case you have only 1 set bit.
## [26:30]
So your answer is 1.
You have to count how many set bits are present in the number n.
So what you can do here?
What you can do?
Again we can loop over.
All the bits one by one.
And if it is set bit.
We can just increase the count.
So assuming it has an integer range.
I will write a loop.
Starting from.
30.
Go out to 0.
I minus minus.
You will say.
If.
Check out your bit.
If you have a set bit at this place.
Then you do.
Count plus plus.
And then you print the count.
Then you print the count.
Okay.
Right.
If it is integer range.
You can go to 30, 31.
Yes.
31.
## [27:00]
But if it is.
Long, long range.
You have to change this to 63.
62.
Something higher than.
Right.
If it is integer range.
You can go to 30, 31.
Yes.
31.
But if it is.
Long, long range.
You have to change this to 63.
62.
Something higher than that.
Depending on the constraints.
Okay.
So I will write it K.
I will write it K or K minus 1.
You can decide.
K will be.
K will be 32 for int.
And K will be 64 for long.
Right.
You can do this.
You can do this kind of loop.
Right.
## [27:30]
Okay.
Now.
Do you agree that.
This loop will work for sure.
But.
Let us say we had a lot of zeros.
We had a lot of zeros.
Here.
Right.
Or maybe.
Let us say we are counting like this.
Correct.
So we are saying.
We know everything is zero.
So is there a way.
We can stop early.
Is there a way.
Through which we can stop early.
In this case.
We will find one here.
So we should count it.
Again.
We will go to these places.
We will go to this place.
We will go to this place.
We will go to this place.
We will go to this place.
We will cover all these places one by one.
Is there a way.
We can skip them.
## [28:00]
Is there a way.
We can skip them.
Yes.
Yes.
Yes.
Perfect.
I use.
Yes.
We can do that.
Perfect.
Yes.
What we can do here is.
We know here.
There is a super super formula.
That is.
N and N minus one.
N and N minus one.
Now.
What this line will do.
It will.
Unset.
It will unset.
The rightmost.
Set bit.
We will unset.
The rightmost.
Set bit.
For example.
I have a number.
Right.
## [28:30]
So we will say.
Achcha.
Abhi.
Initially.
N is this.
We will say.
Achcha.
Number is not zero.
That means.
We will surely have one set bit in that.
We will surely have one set bit if the number is not zero.
So.
Let's count that.
Let's make answer is initially zero.
Let's do plus plus.
Once we do plus plus.
I will apply this operation.
I will apply this operation.
What this will do.
It will unset the rightmost set bit.
So this thing will become zero.
That is again.
Non-zero.
It means.
It will surely have one set bit.
At least one set bit.
So it will increase my count.
And again.
Use this operation.
This operation will make.
## [29:00]
This zero as well.
This zero as well.
And the number has become zero.
That means.
There are no more set bits.
Hence we can stop.
Hence we can stop.
So.
Very easy to write.
I will write the code.
And then I will take one more example.
To ensure that it is crystal clear.
So.
I will maintain a counter here.
Counter zero.
I will say.
While.
My n.
Is not zero.
What we can do.
And here what we can do is.
Write.
N equal to.
N.
And.
N minus one.
This will remove.
The rightmost set bit.
Remove the rightmost set bit.
## [29:30]
And we will print the.
Or return the count.
Whatever is required.
Okay.
Let's take one example.
Let's take one good example.
Let's say the number was something.
This is binary.
What we can do.
Okay.
So.
How this code will run.
We will say.
We count zero at the beginning.
Let's make count as zero.
What is the one complement is this?
Is this n zero?
This n is not zero.
This n is not zero.
That means there will surely be a sentiment.
One.
One.
Zero.
We will increase our count.
Zero.
And we use this operation.
And n minus one.
This will unset.
The rightmost set.
## [30:00]
What will happen?
This guy will become zero.
Look.
Is this number zero?
No.
That means that we have at least one set bit.
If you make your count as zero.
And unset this bit as zero.
Again number is not zero.
You increase the count.
Make this zero.
Again number is not zero.
You will get this.
Again you increase the count.
And unset the rightmost set.
So how much this number is?
This loop ran for four times.
Hence four is your answer.
Hence four is your answer.
Yes.
This time.
This group will take how much time?
That means it is negative.
So this number is nothing but negative.
Number of.
Negative 50.
Okay.
Number of set bits.
## [30:30]
Correct.
Yes.
So this first bit.
This most significant bit.
Is reserved for sign.
Because in this we can skip the useless.
Now this will happen only with signed integers.
This will happen only with signed integers.
If the number is unsigned.
There is a concept of unsigned integer.
If the number is unsigned in that case.
There will be no reservation for this sign.
There will be no reservation for this sign.
Okay.
And directly.
So till now what we have.
What is meant by unsigned.
We have covered these only is ith bit.
Then we have covered.
Positives.
And the application of n and n minus 1.
Right.
## [31:00]
So these integers are not allowed.
Negatives.
Ith bit operations.
Are not allowed.
Okay.
The second thing is.
I will share a proper doc on this.
You should know about these things.
But if I keep on getting.
More into the depth of this.
You will not be able to solve problems.
Whatever you are solving.
Can it be optimized with this approach.
I will leave the theory part.
I will share a good doc.
Which you can go through.
Easier.
It's a theoretical part.
Let's proceed further.
Let me ask you one simple question.
One more simple question.
Question is as simple as.
I will take one last.
You have to swap.
Minus 5.
How it will be stored.
Okay.
If you want to store minus.
First find 1.
## [31:30]
B as 20.
B as 20.
Okay.
5 will be 1, 0, 1 in binary.
What do I want?
Yeah.
0's only should not be swapped.
8 will become 20.
You take it.
And B will become 20.
Flip everything.
How many approaches are you aware of.
How you can swap these two numbers.
How you can swap these two numbers.
Last step is do a plus 1.
You can use all.
You can use all.
You can use all.
I will come to the right.
I will come to the right.
You get all once here.
1, 0, 1.
This is your answer.
First I think you can use the inbuilt swap function.
Okay.
Easy here.
Swap A comma B directly.
We have seen here.
How we can get inbuilt 1.
## [32:00]
A number into its binary form.
Into its binary form.
Right.
What else you can move ahead.
Can you do it with the third variable?
I need to shift.
I need to shift.
Losing a temporary variable.
Just a second.
I have only one title today.
What do you want to say?
You can write temp equal to A.
Then A equal to B.
And B equal to 10.
Yes.
I think everyone will be aware of these approaches at least.
Now we can swap two numbers.
There is one more approach.
Third one is.
That we do not create a temp variable.
Without a temp variable.
You can do some plus minus.
## [32:30]
You can do some plus minus.
Okay.
Guys, can you see?
Then you can.
I will leave it up to you.
You should try this on your own.
Yes.
Try this on your own.
This part.
Let's move to the important part that we have to cover.
Fourth one.
The next thing that we have to cover is.
We will not use any extra variables.
We will just try to use only these two variables.
And then try to swap them.
Bitwise operators.
Okay.
Then we will use the ZOR operator.
I think you must have heard of them.
ZOR operator.
Okay.
Let's see.
How ZOR will help us.
First I write the code.
Then I will explain.
What I have to write is.
A is A and B.
A is or B.
## [33:00]
Okay.
Then I write B as.
And let's say A is ZOR.
B is 0.
A is 0.
B is 1.
Again write A as.
A is 0.
What?
And 1.
Will this code swap these two variables?
Will this code swap these two variables?
Just write A and B.
Now guys.
If I ask you.
A is or B three times.
A and B.
What?
How?
How many of you are aware of this?
Let's see what happens.
Okay.
Now.
We have a given value of A.
Let's say we create two variables.
And B.
And the initial value of them is what?
Initial value of them is.
A and B.
## [33:30]
So 0, 0 and how many of you are?
Should be 0.
And B respective.
0 and 1.
Again.
Now we are storing A.
Now we are storing A.
At the first step we are storing A is or A.
Right.
Okay.
Now.
Again when we do A is or B what happens.
We are storing.
We are storing the ZOR of these two values.
We are storing A is or B.
Yes.
If.
With this B.
If any guy has one.
Let's say.
In the first case.
Both are storing these two.
1.
0 or 1.
So this should be.
This is fine.
This is how or works.
This is 10 to me.
## [34:00]
What will happen?
When we do A is or B with ZOR of B.
What happens here?
We say.
If both bits.
If both are same.
Then 0.
Will this B gets cancelled out.
Will this B gets cancelled out.
Can we left with only A?
First case.
Now the question is.
Why does this get cancelled out.
Why does this get cancelled out.
Why does this get cancelled out.
If this is on that.
Then we will come back to this.
You should make a different end.
Then you should make a group table for ZOR.
Okay.
So if both are same.
So 0.
If both of them are different.
Then 1.
1 is 0.
Does this make cancelled out.
Another 1 is 1.
Then we will have a 0.
## [34:30]
Both are 1.
Okay.
A can be 0 or 1.
If I ask you about the NOT of this.
Yes.
Same will be NOT of A.
ZOR says.
If A is 0.
What will be NOT A.
If they are different.
Then make it 1.
So 0, 0 is same.
Then the result is 0.
So 0 is different.
1.
1 is different.
If it is 1.
1 is different.
1 is different.
1.
1 is different.
1 is the same.
NOT A will be 0.
Okay.
That's how this basic operators will go.
Interesting.
So it says.
If something is similar.
Then.
ZOR will become 0.
## [35:00]
ZOR will become 0.
Right.
Okay.
This works for some simple number like 0.
What I have numbers like.
I take only one time.
This binary.
So we have already seen.
And I have a N.
This all binary.
That N looks something like this.
So what will happen if I do N ZOR.
If I do N ZOR.
Essentially I am doing.
This thing.
This first block.
When you do a ZOR.
You will see everyone is same.
Correspondingly.
And second block make a difference.
And the ZOR for the same things.
Is 0 only.
Yes.
So can I say.
This thing is used with conditions.
This thing is used with conditions.
Everyone will become 0 in this case.
Here for example.
Let's say.
## [35:30]
A is B.
Any value.
And B is better than C.
For example.
It is used to combine two conditions.
It is true.
It is a very important concept.
That we must remember that.
N ZOR is 0.
Because these two are helping us.
In the logic part.
If we do a ZOR with 0.
What happens?
What happens?
When we do a ZOR with 0.
What happens?
What happens?
When we do a ZOR with 0.
What happens?
What happens when we do a ZOR with 0.
What happens in that?
You get the same number back.
You get the same number back.
Because in one 0.
Both are different.
We get a bitwise operators.
These two are bitwise operators.
Both 0.
We get a 0.
Both 0.
## [36:00]
These two are bitwise operators.
If we do ZOR with 0.
If we do ZOR with 0.
If we do ZOR with 0.
We get the same.
What happens when we do ZOR with 0?
What happens when we do ZOR with 0?
What happens when we do ZOR with 0?
What happens when we do ZOR with 0?
What happens when we do ZOR with 0?
What happens when we do ZOR with 0?
We do ZOR with 0.
What happens when we do ZOR with 0?
We do ZOR with 0.
What happens when we do ZOR with 0?
What happens when we do ZOR with 0?
What happens when we do ZOR with 0?
What happens when we do ZOR with 0?
What happens when we do ZOR with 0?
What happens when we do ZOR with 0?
What happens when we do ZOR with 0?
Let's see how they will work.
For example, if I give you A as?
Combining with 0.
Remain 0 only.
B as?
1.
Combining with 0.
## [36:30]
Remain 1 only.
Remain same only.
Okay.
Now what will happen if I write ZOR?
Then you combine A and B.
1.
Got toggled.
What will happen if I write ZOR?
A and B.
Sorry, that's 1.
So till now we have seen here.
A and B.
So this is a bitwise AND.
This is a bitwise AND.
But,
So can you do ZOR with ZOR?
And if you do ZOR with 0.
The thing will remain ZOR.
ZOR 0 is 0.
It will work with normal.
Whatever you give in the green work with normal.
That will remain the same only.
Yes.
But yes, perfect.
What we can do is ZOR with 1.
That first you convert a 0 here and then it becomes 1.
If you put a 1 here, it becomes 1.
What will be a 20 binary?
## [37:00]
So,
The first thing will help you is 16 plus 16.
This will help you 4 and all other things.
This will help you 2 and 1.
This will be the binary of 20.
So as you remember,
When we were 15, focusing on this part.
You toggle like A.
You will not take 16.
In that case, ZOR as helpful.
In that case, ZOR as helpful.
Then 4, 2 and 1.
Check it.
Yes.
This will be the binary of B.
Binary of 15.
Now, how AND will work?
So, coming back.
Let's give you a division like this.
What will you have?
ZOR 1.
ZOR B.
ZOR C.
You have 0, 1.
ZOR D.
0, 1 and 0. 1, 0 and 0. Now, whatever result is going to be the result of this expression. So it is 0, 0, 1, 0, 0, 4. This will print 4. This will print 4. 0, right? It will come up to 0. Why this A and B will work? Because you know this A and B will work. So you can rearrange them. You can rearrange this stuff. I can bring these two A's together. This is like A's or A. If I ask you to print A or B, print A on C's or B. So how that will work? And how that will work? Okay. Now, A as or A will be what? It will be 0 because it will be 0.
## [37:30]
So you can also take these two numbers. But now operate them in order. So this will again be 0. Again C's or C is 0. Again D's or D's. So we see. So you can see. So you can see. 0 or 1 will be 0 or 1. So everyone clear with this concept. Whenever you do 0 or 1, you put equal numbers. The result is 0. The result is 0. Correct? Now let's talk back to this. So now we can do this. So now we can do this. So we can convert this manually. No. Initially we have two numbers. Initially we have two numbers. Initially we have two numbers. Initially we have two numbers. So we just know A or B. So we have two numbers. If A and B. So we have two numbers.
## [38:00]
Now we have two numbers. If A becomes A or B. So what happens here. So we have two numbers. Again you do B equal to A or B. So does this make sense to be A or B. So let's see. What will happen guys? What will happen?
## [38:30]
This B will get cancelled out. This B will get cancelled out. Because A or 0 will only be this A. Again you have these two numbers. You will apply the ZOR operator. This becomes every bit. And this thing is now being stored in B.
So B becomes A after this step. So 1 0. Now again you do A equal to A or B. So what is A or 1? A is. Both are same. So A or B different.
You do ZOR with different 1. You will be that A right now. Convert this back. What will happen with this? A gets cancelled out. And you will get B. Hence any doubt in this part. Hence B will come.
## [39:00]
Any doubt in this part. And these two numbers will be swapped. These two numbers will be swapped. Okay. So it's super easy. Just write it once. If you are still not clear. You will be able to. See the pattern. You will be able to solve it.
So if you have to find A and B. A or B or A ZOR B. So these are the small problems. You will take the input that B should be aware of. And then you will learn 3 print statements.
That would be right. Okay. Okay. Okay. Okay. Now guys. We have discussed how we can find AND or ZOR. So now guys.
Already one of the hard problems. What if I ask you to find the AND of an array? Let's say if I give you an array.
These are the foundations that we should be aware of. Now comes the interesting part. Let's say you have an array now.
## [39:30]
And now you want to find. Super important. That is the AND of all the numbers in this array.
Find single number. Wait a voice AND. So I will explain this with us to all the numbers. Yes. Have you heard of group marriages?
Group marriages. Basically you want to find 1 and 5 and 3 and 7. Lots of people are getting married together.
You want to find this. Not with everyone. So how can you do a couple? How can you do this?
You will have some couples. There is let's say couple 1 which will have 1 boy 1. You can just do.
So initially what you can do you can say. Your answer will have couple 2. Your answer is A of 0.
## [40:00]
Answer is A of 0. There will be a lot of people start your loop from the first index from this place and so on.
So we can say in couple 1 there will be 2 people. I will write them as let's say 1 1. 1 boy 1 girl.
In couple 2 again 2 people. Here you do. Answer. 1 boy 1 girl. Answer. And in couple 3 again 3 people.
Keep on including 1 by 1. Keep on including 1 by 1. Now let's say you have entered this marriage.
You are alone right. Or you can write the same thing as you are looking for some food.
And let's say your ID is also fair. So let's say we just have 3 couples for now. Okay.
So we do plus equal to for some people. And you crash this marriage. Let's say you are equal to for multiplication.
## [40:30]
Or ID 4. To do AND. But if ID is something as you are.
And of this we can have the current video. You can just use AND equal.
So we have a couple. Similarly we will have OR equal to. We have some couples.
And ZOR equal to S. ZOR equal to S. ZOR equal to S. ZOR equal to S. ZOR equal to S. ZOR equal to S. ZOR.
5 5 6 6. If you want to find OR. So now you are alone. If you want to crash this marriage.
You are just for food. And your wife will not be here. Okay.
And the remaining people will be always in pair. Remaining everyone is in pair.
Remaining everyone is in pair. The AND OR ZOR. Now our goal is to look over that.
Find the imposter. That will be enough. That will be enough. Find the imposter.
Who has crashed the marriage. Okay. Or in other words. In other words. How can it be done for every element?
It is a repeating device. So every element. If we have A, B and C. If we have A, B, C.
## [41:00]
How we can find the AND OR and ZOR of these numbers. Except. Just write this simple.
Or one number AND B and C. That appears only once. Or you can do this. Goal is to find that number. ZOR you can do this.
Okay. Is everyone clear with the problem statement? Got it. Is everyone clear with the problem statement?
The interesting part is that this data can be shuffled as well. So currently we can say it is sorted.
## [41:30]
But it can be shuffled as well. Even if I shuffle this. So this will be. And this is all right.
We can treat them as same as quadratic operators. So this will be. And this is all right.
For example. This is 4 at the beginning. Right. Let's say if I write A and be shuffled.
Is A plus B same as B plus A. But still you can see. There is only one number. That is alone.
That is alone. I think in this case also. 4 is alone. So 4 is the answer in this case. Right. Okay.
In this case. If I ask for it. A plus B plus C. So everyone else. Is this same as. Everyone else is coming in pairs. Right.
So B plus C plus A. Is how you can find the element which occurs only once. It appears only once. Is it same as.
## [42:00]
What you can do. Same A plus C plus B. Yes Priyanch. Perfect.
What we can do is. So first approach can be. We can shuffle around. First approach can be.
What you can do is. Right. We will create a hash map. We will create a hash map.
So we can say. We will create a hash map. So each of one number two times. Two came two times. And associated. Three came two times.
Do us understand these two terms. Four came only once. What is the commutative? That you can write A plus B. Five came twice.
Six came twice. So we can say. And then you write three over B is same as B and A. One two times A. One is not the answer.
And similarly four. Two times A. Two is not the answer. Three two times not the answer. Four once. Oh yes. One is the answer. Sorry. Four is the answer.
## [42:30]
Similarly four is the answer. Right. If you do this hash map. All these things are the same. In that case correct. The time and space associative. How much less?
Either you do this first. Or you do. A plus B plus C. They are the same thing. Both order n. Similarly. This will work with. All these things as well. All these operators as well. Time is order n. Great. So yes again. So ordering matter n. All right.
Will you apply. This on this number. Can you optimize. Either on time or space. Can you save some time here. Right. Can we save time here. I don't think so. Because we have to iterate over all the elements.
We have to iterate over all the elements. So order n. So time n. But can we save on space. Can we solve it. So we can use it for n numbers in the same way. Right. Yes. Can we solve it in order numbers.
## [43:00]
For the n numbers in the same way. So if let's say we are finding. Yes. Correct. Answer for the array. Now binary search. If you want to find the bitwise and. Sort the array elements. Or bitwise data may not be sorted.
Even if you shuffle these elements. Even if you shuffle these elements. Even if you shuffle these elements. Yes. Then you can apply binary search here. Then you can apply binary search here.
Then you can apply binary search here. I can say. But I know it was not sorted. Shuffle. In this data you cannot actually apply binary search. ZOR 7. For that you have to sort the array.
And if you sort the array. And if you sort the array. And then it becomes n log in. So sort. 5 ZOR 1. ZOR 3 ZOR. Then you will again. I can shuffle them. Still the answer will not change.
## [43:30]
That will be more than this half of proof. Answer will remain same only.
How to prove this. Think of. Like whenever you want to prove anything. Now minus bitwise operators.
This will take only on zeros and one. Okay. Okay. So let's say. You want to sort the array. I want to find zeros. ZOR 0. ZOR 0. ZOR 0. With ZOR. What do we can do.
See. Guys. Even if I shuffle this. Even if I shuffle this. The answer will remain same only. If I just ZOR.
To calculate. Answer will remain same only in every case. What we will get. First case in the answer.
Zero ZOR 0 will be zero. Zero ZOR 1 will be one. ZOR 1 will be zero. This will leave you zero.
If you solve for this. This one will be one. We can shuffle this one zero. Answer will not again zero. So it will bring equally.
## [44:00]
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 so ordering doesn't matter the result will be similar to some similar to my needs
okay okay so we have covered the bitwise operators and because they both are same
sorry is what i mean you're not operated as this will become zero zero zero zero zero four and method of zero
don't know what i mean right otherwise you are going to remain so we are going to even if any of them is one if any of them is one we will get a one otherwise you get a zero so pretty simple
## [44:30]
just do those are of the entire same answer so zero i aega this is the reason you can just maintain the difference you know one i a to one i just loop over the area
okay all right integer x and a from here let's go to the next part you see there are two more operators that i have to learn
these are left shift that's right that's a good one that's right order n time order one's case
left shift and just this is all of the entire number
## [45:00]
yes okay is this later these two are very important in this case extensively let's say you have a number n
so those duplicates will cancel out anything else you're writing one will get cancelled out two will get cancelled out three will get cancelled out five gets cancelled out okay
five gets cancelled out okay six gets cancelled out i'll take up a data from here it's 51
okay guys what was 51 in binary what was 51 in binary is everyone clear with this is everyone clear
yes great now guys i'll give you a small homework for this so double one zero double one in this problem the data was shuffled
## [45:30]
if the data is shuffled then the best solution would be this ZOR1
if you're showing this number in an integer we will have some leading zeros at the beginning as well order n in time and order one in space like this
what we will say
yeah this is if i say data was sorted
first place secondary is already in this last 31
like in this case this is how integer will be stored
can you find integer will be stored in the integer
right
now how does this left shift works
can you apply binary search
what does this left shift say is
and here apply a group posted directly
abhi e-numma reha kya pas
abhi e-numma reha kya pas
abhi e-numma reha kya pas
abhi e-numma reha kya pas
## [46:00]
abhi e-numma reha kya pas
abhi e-numma reha kya pas
and order one ck
you discard the left most element
this can be done
and insert one zero at the end
insert one zero at the end
if the data is not sorted
if i again do left shift here
what will happen is sorted here
then we can use binary search as well
we will discard
this ZOR will become
the second best element
and put a zero at the end
ok
if i again do left shift here
what will happen
we will again discard
the left most element here
let's make it a little harder
again discard
left most element here
and put a zero here
put a zero here
ok
so basically what you are saying is
abhi e-numma reha
## [46:30]
in this case what has happened
if we do left shift only once
if we do left shift only once
this bit will get two or one number
and x is only once
goal is to find that
instead of left shift
now we have left shift
so what has happened if you see
now we have these elements
so what has happened here is
one towards the left
like in this case
here x zero will come
every one of the elements
higher than this
ok
that's why it is called left shift
that each element is left shift
and x zero is coming
and there is one imposter
that appears to everyone
find in this part
so what is left shift
we have to find that imposter
let's take a simple example
## [47:00]
2 here
let's say you have n equal to 5
1 3 here
let's say you have n equal to 5
now what is 5 here
5 is
1 0 1 in binary
ok
data can be shuffled
in both these cases
answer is 4
then you will have 1 0 1
then you will have 1 0 1
right
ok
now if i do left shift
what will happen
let's start with the first approach
let's start with the first approach
guys what is the first approach
that comes to your mind
## [47:30]
we will be discarding this problem
what do you can do
can you use map again
can you again do map as a solution
can we again do map as a solution
0 will come here
ok
then map as a solution
again left shift
everyone now will be 3 times
so what will happen
one more bit
the left more split
again you have to map
even if we had a 1 here
again that will be
order in order in
ok
now guys can you see
if we have left shift
then the number will become this
ok
guys can you see the value of this
to optimize this
goal is to optimize this
but when we left shift
goal is to
can we solve the number
without using any space
yes
## [48:00]
it is 5 right now
solve it
in order of 1 space
if you convert this into decimal
this will be 10
this will be 10
if you convert this into decimal
this will be 20
that is the challenge
guys can you see what is happening
at every step
what is this case
so left shift
in this case
will the ZOR help us
one time
will ZOR help us in this case
what happens now
with the ZOR of the array
is same as
multiply with 2
if you do ZOR of this array
what happens is
this 1 will cancel out
the next 1
this 1 will still remain
this 2 cancel out
the next 2
## [48:30]
still this 2 remains
3 cancels out
5 cancels out
6 cancels out
so what do you get at the end
you get 1 ZOR
2 ZOR
3 ZOR
this will not multiply the number
and so on
ZOR will not work in this case
how do you write left shift
if something left shift
is represented
that could have cancelled out
but suppose if there are odd times
how that will get cancelled
this symbol
less than 2 times
this is known as left shift
## [49:00]
so
if you have
how we can solve this
so
n equal to 5
I will explain with a simple example
let's say
left shift
1
7
5
so
7
what this will print
3
what this will print
how this array will look like
how this array will look like
let's write this in 5
left shift
n
1 1 1
2 times
coming to the end
2 times
what is 5
5 is 1 0
what times it will become
20
so
this will give you
## [49:30]
5 comes here
this will give you
again I know 5 will come 3 times
if you would have left shifted
that can be shifted
anywhere 3 times
what is that
number 10
sorry number 5
3 is 1 1
3 is 1 1
3 is 1 1
or 0 1 1
so
in general
again 3 times
we have n
left shift
with i
this number
will be equal to n
into
2 raise to power i
what I am saying is
7 appear 3 times
2 raise to power i
then
5 3 times
everyone able to digest this part
## [50:00]
till this point
how left shift is working
even I can shuffle this data
by shuffling I have made this kind of array
here we have 3
this red one is all 7s
I have shuffled them
then we have 5s I have shuffled them
3 I have shuffled them
repeat
you have to relate with the proofs
ok
can you tell me
that whenever we do a left shift
when you look at this
what can you say
everyone is coming
0 comes here
as a group of 3
everyone is coming as a group of 3
if you left shift
what will happen
if I do
sum of them all over
again you left shift
it will become 20
if I do sum of this column
if we just left shift one time
it is same
## [50:30]
it is same as number
number double
what is wrong with this
number will get doubled
number will be doubled
so I am saying
if we focus on this last column
by one time
it becomes 10
if we left shift by 2 times
what can you say
if we left shift 2 times
the sum of this column
so 1, 2, 3, 4, 5, 6, 7, 8, 9
it is 9
sum of the left shift by 3 times
last column
how much will it become this time?
2, 4, 5, 6
if we left shift by 3 times
if we left shift by 3 times
if we left shift by 3 times
if we left shift by 3 times
if we left shift by 3 times
if we left shift by 3 times
can we say
if we left shift by 3 times
whatever sum you get
from every column
if we do sum of any
## [51:00]
if we do sum of any
if we do sum of any
if we do sum of 2 times
if we do sum of 4 times
if we do sum of 3 times
if we do sum of 3 times
if we do sum of 3 times
column of sum of 4
that will always be
a multiple of 3
always be a multiple of 3
does this part make sense?
yes or no?
yes?
why that is the case?
because everyone is coming
in a group of 3
even if you shuffle them
sum will still be
a multiple of 3 only
right?
you want to find
2 raised to power i
good part is
interesting part is
as soon as the imposter enters
so imposter in this case is 4
I will give you the value of 4 enters
so 4 is 1 double 0
## [51:30]
4 is 1 double 0
in the quickest fashion possible
how can you find 2 raised to power i
as soon as the imposter enters
yes this will be
same as same
so if you put
so if you look at this formula
right?
now we know
left shift i
as soon as the imposter enters
what will happen?
so you want 2 raised to power i
so can you put n as 1 here?
this rule will get disturbed
so we can say 2 raised to power i
this will be disturbed
but it is same as
1 left shift i
it is same as
1 left shift i
when the imposter enters
it is same as 1 left shift i
okay?
so whenever you want to find 2 raised to power i
you will find the sum of this
## [52:00]
every column 1 by 1 shift
so the last column has a sum of 9
this left shift operator
again has a sum of 6
in general this column
bitwise operators
now we will have a sum of 7
sum of 7
super fast
are extremely fast
okay?
sum of 7
order 1 time
yes now by looking at this data
if you want to find
looking at this data
can you decode what number we would have kept
as an imposter?
can we say that the sum of 3 is still a multiple of 3?
after the left shift
after the left shift
after the left shift
it is still a multiple of 3?
after the left shift
after the left shift
it is still a multiple of 3?
after the left shift
it will definitely have a 0
the most disturbed
left most bit is vacant
it is still a multiple of 3
## [52:30]
it is still a multiple of 3
it is still a multiple of 3
it is still a multiple of 3
it is still a multiple of 3
it is still a multiple of 3
it is still a multiple of 3
it is still a multiple of 3
it is still a multiple of 3
it is still a multiple of 3
it is still a multiple of 3
it is still a multiple of 3
it is still a multiple of 3
it is still a multiple of 3
it is still a multiple of 3
it is still a multiple of 3
we should have
discard this
and put a 0
can we say that the columns
there are still 32
again left shift
what do we have done?
discard left shift
remove and put a 0
still there are 32 bits
at all times
we will be having
a set bit
okay?
does everyone agree with this part?
the columns that got disturbed
we will be having a set bit
## [53:00]
now guys
there is one very important property
about powers of 2
okay?
so guys
how will you write 1 in binary?
how will you write 1 in binary?
yes
everyone agree with the idea
that how this is going to work?
we will write every column
1 by 1
right?
so it will be 1 0
it is the 0th bit
1st bit
1 double 0
0th column
8 will be 1st column
2nd column
so I am iterating over every column
1 by 1
so I will write a loop
1 4 times 0
starting from this 0
going till k
so k can be 13
depending on int or long now
32 will be
## [53:30]
again do a left shift here
I will write it as j
it is column
I will use j for column
you will get this part
j for column
so can you see a very interesting property
about powers of 2
idrating over the array
so I will write the array
there is only one set bit
then we have
there is only 5
one set bit
then we have 7
then we have 5
then this
4 got inserted
then again we have 5
there is only one set bit
then we have 7
if there is only a bit
this was the array
if there is only one set bit
then it will not be a power
now I have fixed the column
column is 0
column is 0
## [54:00]
I need to iterate now over the array
now it is 3
0 right shift
it is set
so similar to left shift
0 right shift
so similarly we have 5
this bit is set
here
7
left shift like this
4
right shift
what will happen in this
let us say we have this array element
what will happen in the array element
what will happen in the array element
what will happen in the array element
what will happen in the array element
what will happen in the array element
what will happen in the array element
what will happen in the array element
what will happen here
what will happen here
what will happen here
what will happen here
what will happen here
## [54:30]
this bit
will be discarded
and a 0 will be inserted
this a of i
as the array element
what will happen in the array element
what will happen here
if i again right shift here
then again right shift here
what will happen here
sum plus
then rightmost bit
will get a sum plus plus
and a 0
once we have this sum of this column
what will be saved
if we again apply right shift
mod 3
what will happen here
that means
we have to set rightmost guy
with an answer variable here
and again a 0 will come in the array
we have to set rightmost guy
and again a 0 will come in the array
at this jth place
we have to set rightmost
so we will paste left
and rightmost answer
this answer key
up jth would be set
## [55:00]
so what will happen here
so what will happen here
every time return
the number was getting multiplied
with 2
with 2
what will happen here
what will happen here
every time
when you do this
let's say
let's say
first we are focusing on
the 0th column
if i do right shift
what will happen here
this is 0
and a 0 will come in the beginning
mod 3 is not 1
so essentially
otherwise
let it be 0
right
again you apply rightmost bit
you remove the rightmost bit
then we will check here
here is 0 and 6
so it will be 0
here is 7
so can we say
right shift is helping us
dividing right shift
by 0
right shift
if some mod 3 is not 0
## [55:30]
some mod 3 is not 0
in that case
so when you do this
this is the same as 0
it means
you set this bit
divide you set this bit
divide you set this bit
okay
let's verify also
let's see if we have
the intuition behind the sum mod 3
as i mentioned
so until
17
so let's say
So if you write this in the same post term, a lot of zeros in the beginning, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in three times, every number comes in
## [56:00]
It will disturb certain columns, so this column still will be a multiple of 3.
This column will again be a multiple of 3.
This column will get disturbed and become 7.
Now as it got disturbed, that means,
So, if you have got a disturbance at this place,
## [56:30]
that means you must have a sit bit in this imposter.
This is right shape.
Does this make sense to everyone now?
Is everyone fine with this?
Is everyone fine with this?
Is everyone fine with this?
Yes?
Yes?
Yes?
Yes?
Yes?
Yes?
Yes?
Yes?
OK?
Yes?
Yes?
Yes?
## [57:00]
Yes?
Yes?
OK?
Great?
All right.
Nice.
So guys,
the code might...
This is right shift by one.
That means dividing by two ones.
Yes?
This is k into n.
If I say...
If I say...
I will write this case.
The array value is still here.
Either 30 or 60.
We write it here.
It is kind of k into n.
But space is now order 1.
Space is now order 1.
OK?
Let's say...
There are two solutions to this problem.
We must know.
If we right shift one time,
we will get what?
We will get 8.
If we right shift two times,
So, two times divided.
## [57:30]
So, in this case,
map is less.
You can say map was better in this case.
If you let's say...
Now, this is the right shift.
What will happen?
Why it is subjective?
So, we assume...
The time of map is order 8.
Time of map is order in.
Assuming...
So, we can say...
Inside shift.
I is same as...
That you add something...
All of them work in order 1 time.
This is the average case.
This is the average case.
2 raised to power i.
OK?
This is the average case.
But this is the worst case.
This is the worst case.
So, you will see a lot of people writing binary code like this.
In binary code you have to find mid-right.
I will discuss...
## [58:00]
I will discuss...
In the future classes.
Because you will see...
A lot of people writing it like this.
It will be L+R.
And then write it twice.
So, worst case...
If hash function is not good.
If hash function is not good.
This time can blow up to n2 operators.
This divided division.
This time can blow up to n2 operators.
This divided division.
This time can blow up to n2 operators.
This time can blow up to n2 operators.
So, whenever you have an option blow up.
So, use bitwise operators.
Instead of maybe using a hash map.
You can prefer using a tree map.
Or a sorted map using.
Sorted map using.
Sorted map or a tree map.
And if you go with that.
If you go with that operators.
The time will automatically become nLogin.
Time will automatically become nLogin.
Right.
## [58:30]
So, in that case.
This will then.
Because...
I will share this in the theory part.
So, you can read about it.
You should know.
Both of your roses.
And depending on the constraints on the hash engine.
So, hash function is good.
But if you are not that sure of the hash function.
I will forward from here.
Prefer writing this up.
Next part.
Prefer writing this up.
Operations on ISBT.
Yes.
This will be login.
But if you have to understand.
Then this will be for sure.
And it will be very easy for you.
Okay.
But if you have not understood.
Please focus here.
Okay.
## [59:00]
So, first option.
First is.
We have to check.
Okay.
I should say.
For example.
If I give you.
A number in binary like this.
If I give you a number in binary like this.
Okay.
So, I say.
This is.
I will just.
The zeroth bit.
First bit.
Second bit.
Third bit.
Fourth bit.
Fifth.
Sixth.
Seventh.
Eighth.
And ninth.
Okay.
So, what I will give you.
I will give you a number in.
Whatever this number is.
You write this in binary.
You will get this part.
## [59:30]
Okay.
And you will obviously have reading zeros in the beginning.
Any doubts in this point?
Now.
I will give you a variable i.
So, that means.
On which bit we have to focus.
Let's say.
Whatever n is there.
I give you i as maybe 5.
i as 5.
So, that means you are focusing on.
Let's proceed further.
Last two questions.
Now we have.
This particular bit.
Single number 3.
Now.
Our goal is to check 3.
That.
Whether in this case.
This bit is set or not.
How we can find that.
And.
Given that we have.
2 input.
We have to find ith bit.
Ith bit is set or not.
We have to find this.
That appear only once.
## [60:00]
Our goal is to find.
Any ideas how we can find this.
How we can check ith bit is set or not.
Okay.
So, in an example.
Let's say the array is.
You can do Zor.
Something like.
Papa.
By set.
I mean.
When I am saying.
This bit is set.
What is that?
0 or 1?
It's a digit.
4, 5.
Digit means.
Anything that is.
0, 1, 2 till 9.
7.
So.
So.
Whatever bit we have.
Whatever element we have.
Set means.
This is the array.
On.
On means.
I move this 1 here.
Unset means.
## [60:30]
I move this 5 in the beginning.
Off.
That means 0.
I move this 6 and 0.
Now check ith bit is 5th place.
If you have to find the impostors.
In this case there are 2 impostors.
So.
On and off.
4 and 7.
That makes sense.
Except for these 2.
Now the question is how we can check.
Every 1 is coming in.
Set.
This 1 is in pair.
Set.
2 is in pair.
3 is in pair.
5 is set.
6 is in pair.
This 4 and 7 should be done.
The answer is return.
4 is an impostor.
5.
7th bit.
Return this kind of out.
This 7th bit is set here.
In this case.
What do you need to solve this problem?
## [61:00]
The higher evenly bit on.
The same bit.
Set.
This element was.
Will Zor help us here?
So.
How can you check here?
If we do a Zor.
What will happen?
If we do a Zor.
What will happen?
If we do a Zor.
What we can do?
First thing is.
So.
If we do a Zor.
It's only on this part.
These elements will get cancelled.
Our main focus is here.
It will get cancelled out.
So what we can do is.
We can generate a number such that.
If we do a Zor.
If we do a Zor of the entire area.
You will be left with.
The Zor of impostors.
The Zor of impostors.
The Zor of impostors.
Once we have this number.
Yes.
## [61:30]
If we focus on the Zor.
If we focus on the Zor.
If we focus on the Zor.
If we focus on the Zor.
If we focus on the Zor.
If we focus on the Zor.
If we focus on the Zor.
If we focus on the Zor.
If we focus on the Zor.
If we focus on the Zor.
If we focus on the Zor.
If we focus on the Zor.
If we focus on the Zor.
If we focus on the Zor.
If we focus on the Zor.
If we focus on the Zor.
If we focus on the Zor.
If we focus on the Zor.
That is the challenging part.
Is bit ke lava.
Is bit.
Except for this bit.
Everyone will become 0.
Everyone will become 0.
Zor 3 times.
Okay.
If we do Zor 3 times.
So first time we have Zor.
Next time you do Zor.
What will happen?
0, 0, 0 and 0.
## [62:00]
Again these two will get cancelled.
What will happen here?
This bit was 0.
Or it was 1.
Let's do one thing.
I'll give you 5 minutes to solve this.
Meanwhile I'll have some Zor.
And it's coming out to be 5 minutes.
Can we say the bit was 44.
Or it was again at 1:49.
We can say that.
But.
Let's say we were focusing upon.
How you can solve this.
Focus we were asked about.
Maybe this bit.
Now how do we solve for this?
What will we say?
Focus this bit.
Generate a number.
Such that.
Here 1 comes.
And.
Except for this.
Everyone is 0.
## [62:30]
Everyone is 0.
Everyone is 0.
So what will happen?
Again when you AND.
Again when you AND here.
What will happen?
Except for this.
Everyone will become 0 only.
Everyone will become 0 only.
Because here is 0.
It will force everything to become 0.
AND we time.
Ab yahaan 1 tha.
We have 1 here as well.
So ab result kithna a dayega?
Yahaan bhi banna a dayega.
Right?
So if we are getting a non-zero number.
That means the bit was ON.
That means the bit was ON.
Or it was 1.
The bit was set.
Or it was ON.
Or it was 1.
The same thing.
The same thing.
## [63:00]
Yaan par wo set thi.
Ya on thi ya one thi.
Sab ki same baala.
Okay?
Is everyone here with this concept?
That given the number.
How we can check?
Given the number and i.
How we can check here is i th place pa you will be set thi a nahi thi.
Now the question is.
How do we generate this number?
How do we generate this number?
How do we generate this number?
How do we generate this number?
How do we generate this number?
How do we generate this number?
How do we generate this number?
How do we generate this number?
How do we generate this number?
So this is n.
It is given to us.
n is given to us.
How do we generate this number?
How do we generate this number?
Guys can you see here we just have one set bit here.
## [63:30]
And remaining all guys are zero.
Remaining all guys are zero.
So maybe we have inserted some zeros at the end.
Something similar to lift shift.
Yes?
So if I focus was on this fifth bit.
So we will bring this one here.
Right?
And we will put five zeros here.
We will put five zeros here.
So how we can generate this number?
This number is same.
This number is same as one left shift i.
That you insert i zeros here and put a one here.
Put a one here.
Okay?
So we will call this number as mask.
## [64:00]
Let's call this number as mask.
That will be equal to one left shift i.
Okay?
What we will say?
You do and.
You do and with this mask.
If n and mask.
If the and of these two.
Is zero.
That means.
At the current place.
We had a unset bit.
It was zero right now.
Otherwise if it is non zero.
So it is unset in this case.
Or off we can say.
Else the bit was on.
Else the bit was on.
Else the bit was on.
If you don't understand the concept of this mask.
That we generate this mask.
One left shift i.
And then do a and.
If it was zero.
Then it was zero here.
## [64:30]
Then it was one here.
See?
See?
Sir set means.
Ashrani set means one.
Whenever I say a set bit.
Think of any solution.
I'm talking about one.
Here we can solve this.
Yes.
Ashrani set means one.
Whenever I say a set bit.
Think of any solution.
I'm talking about one.
Here we can find a solution.
How we can solve this.
Yes.
Ashrani set means one.
Here we can find a solution.
That how we can solve this.
Yes.
Ashrani set means one.
Ashrani set means one.
Ashrani set means one.
Ashrani set means one.
Ashrani set means one.
Ashrani set means one.
Ashrani set means one.
Ashrani set means one.
Ashrani set means one.
## [65:00]
Ashrani set means one.
Ashrani set means one.
Ashrani set means one.
Ashrani set means one.
Ashrani set means one.
Ashrani set means one.
Ashrani set means one.
Ashrani set means two.
Ashrani set means one.
Ashrani set means one.
Ashrani set means one.
For example, in order n times, if you have this n with you, can you do this? And you are given this i. Now the resultant problem is that if we do a ZOR, this guy must be turned into a 1.
So 4 and 7 separately will not get 4 and 7 separately. Now let's think about 4 and 7. Again, can we generate a mask that we will get here? Everyone will be able to find one number or the other number.
## [65:30]
But how to find that one number? Now let's analyze 4 and 7. So 4 is what? 7 is what? Can we do OR? If I do OR here, we will get the number here. That will remain the same. This part will remain the same. If we do OR.
Guys, if you tell me, we had two impostors. I know nothing about them. But I know.
## [66:00]
Don't call ZOR and OR, that is coming out to be 0, 1. Now can you tell me anything about these two cases?
If we have to set anything about these two numbers, then what can we do to generate a mask?
To generate a mask, I can say that it is 0. That means either both of them would have a one left shift i or both of them would have a one left shift i.
To generate a mask, the next step will be, that means one of them will have a 0.
One of them will have a 0. Set the ith bit. Set the error of 0, 1. Set the error of 0, 1.
## [66:30]
There can be a lot of possible cases. But I can see one thing surely.
If we have 0 at this place, that means, they must be the same at this place.
Whether 0, 0 or 1, 1.
If we have one iron about how we can set up a difference. Next thing is toggle. Does everyone agree with this part? Toggle ith bit.
For example, again, we will have toggle means we know that the difference exists here. Toggle means flip iron.
So for example, if we have been given, imposters have different 0th bit. Can we say?
## [67:00]
Because we have one here, we do a ZOR. Toggle ith bit. Toggle ith bit. I can separate them out based on 0th bit.
So if it was one different 0th bit, that means, imposter number 1. Let's say imposter 1 has 1 as 0. Imposter 1 has 1 here. Imposter 2 has 0 here.
It should become 0. Let's say this is the case. Imposter 2 has a 0. So again, our area of focus is this bit.
## [67:30]
So let's generate the mask first of all, let's generate the mask. So mask what will happen in mask? Mask 1 will say, based on this information, and everyone has 0. I will form 2 groups.
The focus is mainly on this bit. And the group criteria would be 0th bit. I will say, group 1 will contain all members that have 1 at 0th bit.
Group 2 will contain all members that have 0 at 0th bit. Which operator you can use? Can you use AND here?
Yes, you can use AND here. Imposter 2 will be part of group 2. Imposter 2 will be part of group 2. Can we again use OR?
## [68:00]
Now let's, I did it over the area. This part will remain same. That is perfect. This part remains the interesting part.
This part remains the interesting part. Okay. I will form 2 groups. This part remains the interesting part.
But, AND, OR here will work. Okay. Same again. Same again. Same again. Same again. Same again.
But where this size should be in group 1. In group 1, we should have got a 0 here.
So OR will again not work. OR works here, but it doesn't work here.
So this 5 goes in group 1. So this 5 goes in group 1. Perfect. Then we go to this 1.
Yes. If 1 goes in group 1. So what will be 0 at 1? So 1 should go. So 1 will again go in this part. First group.
## [68:30]
0, ZOR 0, 0 will be the same. This 2 will be the same. This 2 will be the same. This 2 will be the same.
This 2 will be the same. This 2 will be the same. This 2 will be the same. This 2 will be the same.
This 2 will be the same. This 2 will be the same. This 2 will be the same. This 2 will be the same.
Yes. Okay. This looks good. 2 will go in second. This part will remain the same. That is a good thing.
And 1 ZOR 1 should go in group 1. Perfect. That's exactly what we want.
So if we have to toggle with the second group. If we have to toggle ith bit, in this case ZOR can help us.
Which group? It is odd, right? 0, 0. In this case ZOR can help us.
3 here. Okay. 3 here. Is everyone clear with this?
How these operators are helping us perform 5 in the ith bit?
If we have to check it out, 6 in group 2. If we have to set it out, then you can use OR in group 2.
## [69:00]
If we have to toggle it, then you can use ZOR.
Group 2.
8 in group 2.
6 in group 2.
Yes.
Okay.
Rating.
Now, last point is unset.
That based on this criterion, unset are the groups.
Yes.
Now.
Guys, now if you do ZOR.
We have to set this group.
And ZOR of this toggle.
What you will get here?
These 2 cases.
And what you will get here?
It is unset is bit.
## [69:30]
You will get what?
You will get 7 from here.
So.
Because everyone gets cancelled out.
5 gets cancelled out.
1 gets cancelled out.
3 gets cancelled out.
Yes.
Here what will happen?
2 gets cancelled out.
4 remains.
6 gets cancelled out.
8 was cancelled out.
You get a 4.
Hence, you get your answer.
So, requirement is.
Everyone remains same.
Except for this bit.
So, here are the same rows.
1.
Everyone understand the logic.
0.
1.
First, you find the ZOR.
Then you find two positions.
Because based on that position, we can create two groups.
You form two groups.
You form two groups.
Then you do ZOR of these two groups separately.
## [70:00]
ZOR of these two groups separately.
Everyone will become zero.
Here both are odd ones.
Can we do OR?
It is in that case also.
We will get the same thing.
I will take a small example.
I will take a small example.
Let's say, I will take.
But, here is 0 and 4.
And here is the 1x.
It is not working.
Can we use ZOR?
Can we use a ZOR here?
If we do a ZOR.
Here is the ZOR here.
If we do a ZOR.
Here is the same thing.
But here is the same thing.
Here is the same thing.
I will take the same thing.
I will take a small example.
Let's say, I will take.
But here is 0 and 4.
Here is the 1x.
It is not working.
Can we use ZOR?
Can we use a ZOR here?
If we do a ZOR.
Here is the same thing.
But here is the same thing.
## [70:30]
Here is the same thing.
But here is the same thing.
But here is the same thing.
Then ZOR is not working.
That is what we can use.
In this case, the impostors are.
What we can do?
8 and 10.
In this case, answer is.
You can use negation.
Okay?
So this is 8 negation.
8 and 10 are impostors.
Instead of generating this mask.
Okay.
So, first step is.
ZOR of this area.
Can we generate a mask in this?
When you do ZOR of the area.
You will get what?
You will get 8 ZOR 10.
We will get 8 ZOR 10.
We will make everything 8 ZOR 10.
And we will forcefully bring a 0 here.
We will forcefully bring a 0 here.
We will forcefully bring this 8 ZOR 10.
8 is 1 triple 0.
## [71:00]
How about this kind of mask?
10 is 1 0 1 0.
To do a ZOR.
You can 1 here.
0 here.
0 here.
1 here.
0 here.
Where the focus is.
We have 0 here.
Now, anyone else is 1.
At this place.
Now what we can do?
Can we simply use an AND here?
Because you get the ZOR value.
And ZOR is coming out.
Because everyone here is 1.
0 0.
So the number is same as it is.
And then we know nothing about the same AND.
And because we have kept a 0 here.
So forcefully.
I can surely say.
Okay.
This part will remain same.
This part will remain same.
This is the 0 position.
Now the question is.
## [71:30]
How we can generate this kind of mask?
First position.
Second position.
What we can do is.
So now we will form groups.
Based on the first bit.
This bit.
Here we see.
If we just want 1 here.
And all 0s.
You can write it like.
1 at this place.
We have to toggle it.
We have to make everyone.
Opposite.
If we have this kind of mask.
We have to invert everyone.
You can just put a sign of not.
We will have a 0 at the first position.
Now you will have this kind of mask.
We will form two groups based on this criteria. This will help you unset the Ith bit. We will contain all those elements. This makes sense to everyone. Is everyone clear with this? Group 2 will contain all the elements. Just quickly summarize. So there are mainly four operations. First one is that we have to check. Okay. Now what we can do is let's cover the Ith bit. Let's cover the Ith bit. Let's cover the Ith bit. Let's cover the Ith bit. We can divide into groups. We can just take a mask. That is 8 will be 1. 8 will be 1.
## [72:00]
2 will be mask and this number. 1 double 0. Sorry. 0 0 1 0. If it is 0 then the bit is off. Otherwise it is fine. 0 0. Correct. 10 is. Okay. That's how we can check. How we can forcefully set Ith bit. So if you want to forcefully set Ith bit. To create a mask and then just do or with that. Just give them these numbers. Right. Okay. If you want to toggle. If you want to toggle Ith bit what you can do. Okay. Just do. Now what will happen. We start from here. We start from here. We want to unset it. Guys this 8 will go in.
## [72:30]
So our focus now will be. We are deciding based on. This first position. We are focusing on this one. Ith bit. This one. This 0. So to unset it. To generate the inward mask. This will you do. The knot of this. So this 8 has 0 here. So it will go in. You will get this kind of mask here.
## [73:00]
This 2 has a 1 here. So this goes in group 1. 4 has a 0 here. So it goes in mask group 2. And 2 has a 1 here. So group 1. 4 has a 0 here. So group 2.
10 has a 0 here. So group 1. 6 has a 1 here. So group 1 again. Yes. Now if you do ZOR of group 1. So group 2 elements separately you will get your answers.
Let's see. Assignments. What we can do is just to separate them out. Based on some criteria. How do you find the criteria. How do you find that.
## [73:30]
How do you find that. If you just figure out. Okay. Observe ZOR log your Arica. You have the ZOR of those two important things. You can solve the problems.
That means they both will have.
We have solve problems at this position. Okay. And remaining things you will need to learn some more things.
I think we can do these 3 parts. This will hardly take 10 minutes. Let's complete that. And the remaining things single number 1. These 4 questions.
Will be given in offline video. Okay. Right. Let's complete this code for this. And then we can write the code for this.
The next thing. Here to learn is. The first step is. Everything now is based on this. Everything is based on this concept.
## [74:00]
Can I know how we can check ith bit. How we can set ith bit. How we can toggle ith bit. And how we can unset ith bit.
We will be equal to zero in the beginning. Like this. You traverse over the line. Set. This is just.
Traverse over the array. It changes the number. And x in array. Okay. Okay. You see.
You may not do here. This variable. I will call it. If given n. Right. You say n is for example. x 51.
Our favorite number in this class. 51. Right. 51 was double one. Zero double one.
So or equal to x. Okay. So this was 51. Right. Okay. Now. If I ask the ZOR of the array to print.
Now we have to find the binary of this. You have to print the binary of this. The approach we discussed was.
## [74:30]
In this position. What we can do. We can find the nearest power of 2. And see whatever we have taken.
Double zero. Double zero. That means. That whatever we have taken.
Of any set bit. Let's say. This is the left. Most will be jealous. How much?
Find the position of any set bit. 32 plus 16 plus 2 plus 1. Right. This is all right. So we will say.
We have taken 32. So 1 here. So we have taken 16. So 1 here. So we have taken 16. So 1 here.
It is minus 1. 2 we have taken. 2 we have taken. It will always be found. So we can use that logic to print this binary.
It will always be found. So we can use that logic to print this binary. But let's write it 4. Okay. Okay. Okay. So for.
## [75:00]
It is a simpler approach. It travels over. It is stored in an integer. It has. So bits can be either 64 or 32.
Or 32 bits. So I am writing bits. Right.
From 0 to 1 to 2 to 31. I will say. Till 31. If. Also this bit. 31 is reserved for a sign.
So we can ignore it for now. Okay. So our focus will be on. These positions. These bits.
If it is 1. That means. What we can show.
We can form groups based on this position. We have n is equal to i.
We can check. Here is placed.
It is a group based on this position. You write a loop.
## [75:30]
Starting from 30. Okay.
Going up till 0. Now.
i minus minus. You can just group all separately.
This function. Let's check.
It is right. Group 1. You pass 0.
Group 2. And you pass 0.
You see. If this bit is set. Just loop over the array.
This bit is set. You print.
You will print 1 here.
Otherwise you print as 0. Now. If you have a set bit.
If this x has a set bit at this position. Okay.
So what we are saying is. It will go in this one.
51 is this thing in binary. A lot of zeros in the beginning.
So group 1. Yes.
## [76:00]
Starting from. Otherwise. 30, 31. I will give it 30.
I am ignoring the sign a little bit. 29, 28 and so on.
Still 0, 1, 2. So now.
These two are values. 4 and 5 and group 1.
What I am saying is. I am checking here.
We start from 30. And group 2.
This bit is set here. If it is set.
Print 1, L print 0. How we can check. This bit is set here.
By calling the same function. That means just written.
So, minus 1. You will have set bit for sure. You will have set bit for sure.
You will have set bit for every element. For every position.
And if we get it for 0. That means.
Both the numbers are the same.
If you have to convert.
## [76:30]
And the question says itself.
This simple logic as well.
This will never be minus 1. This will stay at the side.
Oh sorry. I have screen shaped.
My bad. I will see it again. Okay.
Just everything with the logic part.
First you find Zor of the R.
Where any position you have to differ.
Then based on that position. You form groups.
You form groups. And do their Zor.
And do their Zor.
Yes. Sorry sorry.
So, okay.
We have 51 with us right.
Now, let's move to the last question.
51 in binary canvas like this.
Last problem is.
That we have to print all subsets.
Lot of zeros then 1 1 0 1 1.
Correct.
## [77:00]
Next is.
So, what we can say.
We have to convert into binary.
Print all subsets of an alley.
This 30th bit.
So, ignoring 31st because of sign.
I don't need that.
It is a new term subsets.
I think we have already learnt about.
So, starting from 30.
Starting from 30.
You have to check here.
You can simply call this function.
To check here.
This number is set.
If it is set.
Print 0.
So, it is unset.
So, we print 0.
We do i minus minus.
We reach here.
10, 7, 8, 8.
So, it is 0.
Print 0, 0, 0.
So, on.
We reach here.
Print 1.
## [77:30]
Now, the bar is set by nature.
It is not set.
Print 0.
Print 0.
Print 1.
Print 1.
This loop can directly help reducing LR.
convert this number into LR.
This number into LR.
This number into LR.
1 ending index.
Is it easy?
This is a sub-arrays.
So, sub-arrays will be in this case.
What?
10 will be.
10, 7.
10, 7, 8.
10, 7, 8.
10, 7, 8, 5.
Correct?
Then next sub-arrays would be.
Just this 7.
8, 5.
Should be continuous, right?
Okay.
Then this 8.
First step we have 51.
We have 51, right?
Then only 8.
## [78:00]
So, 51 in the binary will be something like that.
There are how many sub-arrays?
Our goal is to print this number.
To convert this N into binary.
N into binary.
So, everyone is aware of this sub-arrays.
So, we start from 30.
Why not from 31?
Because assume number is sub-sets.
And we can ignore these sub-sets.
We can ignore the signed bit.
They can be, okay.
So, we have a function with us.
That checks here this N.
Is ki 30th bit set here nahi hai.
We can call this function again.
That we just discussed.
Okay.
For example, if I ask you to ask.
If I ask you to ask.
If it gives us true.
Then 10, 8 a sub-arrays.
A 1 here.
## [78:30]
Is the print a 0 hai.
No it is not a sub-arrays.
Because this is not a sub-array.
Because this is not a sub-array.
Because this is not a sub-array.
But again it is a subset.
Then it is a subset.
If I ask you 10, 8, 5.
Is this part a sub-array?
Is this part a sub-array?
We print 0 here.
No it is not a sub-array.
We call for this I a subset.
Sub-array must be discontinued.
Sub-array must be discontinued.
So, you print 1.
Here you print 1.
Here you print 0.
For any array of size.
How many sub-arrays?
They will print 1.
For every ith place.
We will call the functions check ith bit.
But every ith given size of n.
Then we will call the functions check ith bit.
And print according to that.
There will be 2 rest to par n subsets.
2 rest to par n subsets.
2 rest to par n subsets.
## [79:00]
How many rest to par n?
We will prove that.
Explain check ith bit.
So, we have 4 elements.
So, we have 4 elements.
We have 4 elements.
Now we have 3, 4.
So, how subset are found is.
Every element.
It says.
N given.
Every element.
You generate this mask as.
Take a AND.
If AND 0.
Take.
Second one is not.
Hit of t.
If AND 0.
So, let's say I am on this thing.
So, 10 will have 2 choices.
Similarly, we will take that 10 or not take that 10.
Similarly, 7 will also have 2 choices.
Either take that or not take.
Is it fine in your subset?
Again 8 will have 2 choices.
Take or not take.
## [79:30]
Now we have discussed how we can find 10 choices.
Take or not take.
So, if everyone will have 2 choices.
This guy has 2 choices.
2 choices.
Count 2 choices.
Count 2 choices.
2 choices.
Over all because they are independent.
There will be 2 rest of the number of set bits in N scenarios.
So, how can you count that?
So, how can you count that?
10 can say.
Take.
Everyone will have to do 4 or not only 4.
Can you use this same logic?
Can you again use this same logic?
So, one case can be.
To count number 1 of set bits.
Yes.
What will you do?
So, whenever you get a 1 here.
Can you simply do count plus plus 7.
Take on this 8.
Not taken this 5.
## [80:00]
So, the first thing will form which subset?
It will form the entire array.
10, 7, 8, 5.
If it is set, you can just increase the counter and print this count at the end.
So, next will form what subset?
This will form 10 and 8.
Because only those two were.
If we were printing, now we just need to count how many ones were there.
So, this take not take approach will cover all these subsets.
Will cover all these subsets.
Will cover all these subsets.
Great.
So, is everyone clear with this?
That all subsets load can help us.
Check.
This load can help us convert number into binary.
They will not be aware of this part.
You must have done this in math also.
Okay.
It has helped us to count number of set bits.
Count set bits.
Should I draw all subsets?
Okay.
Okay.
Now, if I ask you that given the number n.
## [80:30]
Given the number n.
Okay.
Okay.
Okay.
Now, the goal is to print all subsets of binary.
Check.
Goal is to print all subsets of binary.
Check.
If it is take maybe size 3.
The power of 2 or not.
Because there will be a lot of more subsets when size is 4.
It will be 16.
Okay.
Given the number n.
How can you check if it is the power of 2 or not?
So, I'll denote 0.
What is special about power of 2?
So, we know that every element can be taken or skipped.
So, after this code.
Can we just write if the count.
If the count was 1.
If the count was 1.
If the count was 1.
Yes.
I'll say if any element is taken.
I will denote that by 1.
Otherwise, it was not a power of 2.
## [81:00]
Take means.
I will say it as 1.
No.
Take means 0.
What does it mean?
Zero.
Okay.
So, we know if the size is 3.
If the size is 3.
How many subsets?
8 subsets.
2 raise to power.
We always start with 13 every case.
Yes.
Anut.
So, we start with 30.
I will start writing the counting.
From 0 till 8.
A of 5.
All you write is the number given to us.
0, 1, 2, 3, 4, 5, 6, 7.
Okay.
So, we will start from 30 in this case.
## [81:30]
There are 8 subsets from 0 to 7.
We will have 30 bits in the integer.
Next step is I will write 32 bits of them.
I will write binary numbers.
Let's say 32 bits of them are possible.
So, 31, 30, 29, 30 places.
So, 0 in binary will be 0.
Ignore this bit.
1 will be 0, 0, 1.
2 will be 0, 1, 0.
3 will be 0, 1.
But let's say it was long.
4 will be 1, double 0.
Let's say now it will be 1, 0, 1.
10 to power 18.
Then, we have to start.
We have to store this number in a long, long barrier.
Can we write?
Everyone in binary has 64 bits.
Now, what we can say?
That means from 0 to 60.
This is the 0th position.
First position.
In that case, you will start and move from here.
That is 60.
## [82:00]
So, for 3, it is the 0th bit.
First bit.
For 6, it is 0th bit.
First bit.
First bit.
Now, what I will say is these numbers will help us form the subset.
These numbers will help us form the subset.
How they will help us?
This first says.
This 0 says.
0 by 0 means 0 was not taken.
That means it says 10 was not taken.
10 was not taken.
1 was not taken.
2 was not taken.
So, in this case.
In the first case.
You get 1 empty sub.
So, our focus is on this i-th bit.
You get 1 empty sub.
In the next case.
You say 0th bit.
That means you will take.
2nd.
## [82:30]
3rd.
1 and 2 have not taken.
And so on.
Next, how to generate this mask.
It says 0 was not taken.
1 is not taken.
1 is not taken.
1 is not taken.
So, we want to insert.
How many 0's here?
We have taken what?
We want to insert.
5, 0, 0 and 7.
Insert.
5, 0, 0 right.
Next is 1, 0.
That was taken.
So, 0 is not taken.
1 is not taken.
2 is taken.
0 is not taken.
2 taken.
0 is 10.
Insert.
I.
Number of 0.
So, is taken.
At the end.
Then, 1, 1, 0.
## [83:00]
Take element.
1 initially.
All taken.
Then, 7 taken.
This thing is same as 1 left shift.
Did everyone understand this?
That how these binary numbers help us form all these subsets.
This makes sense?
Form all these subsets.
So, once you have this mask, you can check everything.
You can perform any operation on these.
What do we say?
Aksha?
If the size of the array is checked, you can check.
You know there will be only subsets.
So, with this knowledge, I think you can solve.
To least to find n subsets.
Problems.
So, from 0 till 7, I will write.
This will be a try to subsets.
Or even I will take this in the offline video as well.
Then, I will say, ach.
Can you write 0 of my numbers?
Binary will be 0, 0, 0, 0, 0.
## [83:30]
Eventually, if you put in the effort, this will become easier.
Now, I will say, the binary of these numbers will help us form a subset.
For example, in this thing, binary is 1 double 0.
So, here, 0th element is not taken.
First element is not taken.
Second element is taken.
That means, second element is what?
This is the array, 0, 1, 2.
That means, 8 is taken.
So, you include 8 here.
You include 8 here.
Hmm.
Is everyone fine with the logical part?
Ashutosh, Mohit.
Sir, we will cover advanced numbers later.
So, advanced number theory, apart from this, it is not asked usually.
## [84:00]
So, this part is more than sufficient for the 95 hundred of them.
So, let's decide the code for this now.
Code for this.
So, we need a loop, first of all, to this part should be.
So, we need a loop, first of all, to this part should be.
So, we need to print two rest to par n subsets.
Two rest to par n subsets.
Thanks, Vyanshu.
We need a loop that will run for two rest to par n times.
And then print each subset individually.
Print everyone individually.
Sir, where are you doing the very first time?
How will you start?
This is the thing you have to write.
This is the thing you have to write.
This is the thing you have to write.
This is the thing you have to write.
I am writing this thing as mask.
We are learning.
When you start with mask, you get to know about the new things.
Mask, this will go till which number?
So, you understand it.
Two rest to par n.
Next time you start with zero.
Next time you start with one.
Two, three, four, five, six.
## [84:30]
I will go till two rest to par n.
Two rest to par n.
Two rest to par n.
Okay.
Guys, how we can write two rest to par n.
Yes.
Yes, Danush.
Danush, we will do that only.
I will write two rest to par n.
Can we use something left shift?
Yes, we can write one left shift n.
One left shift n.
Correct?
So, this loop running questions is good mark for understanding of topics.
Two rest to par n.
We will do.
Number of questions.
Because you might be solving.
Same kind of question.
So, this loop.
We will take it over this part.
Zero, one, two, three, four, five, six, seven.
Correct?
Now, let's say we have a mask.
We are at three.
## [85:00]
We are at three.
We are at three.
From this array, how many elements were taken?
Was the first element taken or not?
Was the first element taken or not?
But this guy has solved everything.
The patterns that are important.
I equal to zero, I less than one.
But it was important.
This guy will do better.
Because you understand the topic in much more depth.
So, the number of questions is not a good...
What do we say here?
A metric to judge.
If you check the bit.
It's the breadth you have covered.
How many topics you have covered.
Along with that, the depth.
If the ith bit is set.
So, I am trying to maintain the good balance of both these things in the bootcamp.
## [85:30]
So, if you go to this assignment, you will not see that things are repeating too much.
You will see how this or print this.
So, you will see some parts are repeating.
That is for purpose.
Here, you print one, and the patterns are different in every problem.
So, this code will help you print all the subsets of the array.
Print all subsets of the array.
Okay.
So, we will do a quick dry run on how this works.
How this works.
So, first the mask is zero.
So, mask is zero.
Everyone is zero.
That means zero.
This 10 checks.
Am I selected?
No.
So, if you want to check it out, no.
So, if you want to check it out, no.
8 selected, no.
## [86:00]
So, we print.
You don't have an empty line.
You have empty line.
Okay.
Next is one.
One may be checked.
So, this 10 asks.
Am I selected?
Yes, I am selected.
So, should I have knowledge of binary numbers?
Then this 1 asks.
Then mask becomes two.
Mask becomes two.
So, this 10 asks.
Am I selected?
I am not selected.
We have not covered the application part.
Yes.
We have just started the application part.
We have just started the application part.
Then this, the buy two garrette into two garrette task.
Am I selected?
Not selected.
Not selected.
So, this 7 is perfect.
We should be aware of all these things.
And so on.
What I am thinking is, instead of making an offline video, let me know.
Instead of making an offline video, we can do a live also.
## [86:30]
So, will you guys prefer a live or offline?
I will take politely from you guys only.
Live.
Okay.
But if we move this, this is the most crucial part of it.
So, then we will be good in these problems.
Can we do this on weekend?
Are you guys up for weekend?
There are some two or three more problems that I will add in to the additional set.
But yeah, this will build a strong foundation in bit manipulation.
I will just check the assignment once.
I hope we have done it.
But when do we want?
Okay.
So, I will take a poll.
So, either we can do a Saturday or a Sunday.
Just a second.
But most likely this will be in the noon.
Around 12 to 2.
## [87:00]
So, does this timing.
So, we have covered all this part already.
We have covered this also power of 2.
Or even check.
Count set bits in an optimized way as well.
And we have covered the last four problems as well.
So, this is the most crucial part of Saturday or Sunday take a poll.
And based on that, we can cover the remaining part of it.
Put some effort.
Revise the concept.
See if there is any gap you are not able to understand.
Write it down.
And try to take care of that.
I will solve it.
And try to complete.
Next class will be on Thursday.
And we will start with our phase 3.
So, it is important that you spend time over the next 4 days to cover any backlog that you have.
So, that you can come up with a fresh mindset.
Fresh mind for the next phase.
## [87:30]
Thank you.
Thank you.
Which topic?
Yes, recursion list.
Now, the core DSA thing will start.
Finally.
I will share this part.
Okay.
Phase 2 is done.
Time, space, prefix.
I will create a backup first.
I don't want to lose this data.
Now, in phase 3.
The next thing that we have to learn is.
Now, this is the core part of DSA.
It is recursion, backtracking, linked list.
Now, in phase 3.
We will have.
And in phase 4 we have.
We will have backtracking.
Priority QBD.
DP.
These are two amazing concepts.
And we have some small topics that I will provide a lot of these videos.
## [88:00]
Or we will do some small topics about that.
These are the major topics.
Very simple.
So, after half the journey, half the journey, half the journey.
We have linked list.
This is the phase 3.
Super important link list.
Link list has stack, queues.
Recapitation of all these things are super important.
This will be your mostly phase 3.
This will be your mostly phase 3.
I will just verify once as well.
Let me see.
In binary search mountain area type of questions is covered.
Where they are just curious to know where they fall.
As I just know them.
Okay.
So, in binary zone.
The variations that I have written in the class.
That are like most important for your foundations.
And this will start from.
Part from that.
Thursday that is.
Part from that.
## [88:30]
I have shared the extra additional problems.
Right.
And will be completed.
Till.
Yes, this part.
Additional problems.
Okay.
So, now if you see.
Now.
These are like.
Some specific areas that you should know.
Like.
In the next phase.
We will have DP graphs.
Mountain array.
Priorities and all that stuff.
This is the same as mountain array.
Peak element.
Then we have.
People are not able to move forward.
In second to third, we have done a lot of things already.
So, I have not covered this in class.
But you can solve them.
Phase 2.
We have covered in the class.
Concepts same.
You can solve these ways.
We should do this as well.
## [89:00]
So, the priority should be.
Assignments.
Then only move to this part.
Because in terms of importance.
The most important part is assignments.
And if you want to solve more.
Then these are the next set of problems that you will solve.
This part is done already.
Okay.
In phase 2.
So, these are some random conclusions.
From Thursday we will start somewhere.
So, next step.
Okay.
Yes.
That is actually.
You will feel it like magic only.
There are some amazing techniques.
Share a discord.
A query in discord.
Sure.
I will check that.
I will check that.
I will check that.
Miscellaneous problems from phase 2.
Okay.
Great.
We will be doing that.
## [89:30]
I have already shared some additional sessions as well.
I have already shared some additional sessions as well.
You can find them there.
Sir.
Can you please share the format of Excel?
I can share some additional problems also.
If you go to this link in fourth year as well.
If you have time.
The link is dsa.kira.dev.
You will find everything here.
I will share it by evening.
Okay.
I will share it by evening.
I will share it by evening.
Okay.
I will share it by evening.
I will share it by evening.
Okay.
I will share it by evening.
I will share it by evening.
I will share it by evening.
That is not a problem.
Okay.
I have answered this question already.
Just watch the recording once again.
Okay.
## [90:00]
Sir.
Can you talk on discord?
Yes.
You can just message me on discord.
I can help you with that.
Guys.
Were you fine with the pace of today's class?
Speed was fine.
Because I am feeling that if we just have one class on a single topic.
That is like super fast paced.
Sir.
I would love to do that.
I would love to help you in the future.
It is already very tight.
That will be more helpful.
Okay.
I will try to make time from next weekend.
I will try to have two classes from next day.
Thank you everyone.
Thanks for joining.
Please make sure you revise the concept we have learned.
## [90:30]
And focus on the assignments.
Even if you feel it is hard.
Let me know on discord.
We can answer your doubts.
Try not to give up.
That is more important.
Yes.
Yes.
Yes.
We are saying that your bit journey has just started.
So this has just started.
Okay.
And we have covered the foundation in the simplest way possible.
We have not crammed anything.
That is the most important part.
We must not crammed anything.
You must understand.
So this has just started. And we have covered the foundation in the simplest way possible. We have not crammed anything. That is the most important part. You must not crammed anything. You must understand. This is how you work. That is more important.
## [91:00]
We have covered all your doubts. Guys, see you next week. Please work hard. So work hard. Let me know if you need any help. With that, see you guys next week. Bye-bye. Take care, have fun.
