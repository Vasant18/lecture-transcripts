# DSA-15-DSA-Bit-Manupulation

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
Thank you.
## [01:30]
Hello, hello, good evening everyone.
Are you properly audible and visible?
Yes.
Great.
Guys, can you see my screen as well?
Can everyone see my screen as well?
Yes, all good.
Great.
Nice.
Guys, today is the last class in our phase 2, right?
So, in this second phase, what all the topics we have learnt?
Can you even tell?
In the second phase, what all the topics we have learnt?
## [02:00]
Why don't we learn to learn?
Yes, sets, maps, binary search.
So, first we have done time and space.
Complexity.
After that, we have done prefix sums.
Then we have done this topic.
Array techniques, yes.
Two pointers, sliding window.
Sites and maps.
## [02:30]
Yes, great.
I think you need to reverse everything.
Nice.
Then we have done banjee search as well.
We have done number theory basics as well in the last class.
We have learnt about sieve as well.
Number theory basics.
Today will be the last topic of the second phase.
That is bit manipulation.
I will be starting with the next phase from next week.
If you have not started preparing,
I hope, I think most of you are in third or fourth year.
So, placement is going to be right around the corner.
Yes.
So, it is the best thing that you put all your effort
and try to cover up if you have any backlog item.
## [03:00]
Will there be two classes from next week?
Yeah, abhi do classes nahi ho paindee.
But in some time, we can shift to two classes as well.
Okay.
Great.
So, now, let us start guys with today's topic that is bit manipulation.
Okay.
So, I will start with a very simple question first.
Okay.
Guys, can everyone write the code to find x raised to power n?
x raised to power n.
So, let us see if I give you x equal to 4
and n equal to 2.
So, you have to find 4 square that is 16.
## [03:30]
If I give you let us say x equal to 5
and n equal to 3.
So, 5 raised to power 3 would be 125.
Yes.
How many of you can write the code for this
to find x raised to power n?
We have done this before as well.
So, what you can do?
Can we just write a loop?
We know x raised to power n is nothing but
x into x into x into x.
How many times?
N times.
Yes.
Easy.
So, how we can write the code for this?
We can say here,
we can start with answer equal to 1.
## [04:00]
Then we write a loop.
That will run for n number of times.
And at every step, what we will do?
We will say, multiply x into this answer.
Now, by the end of this loop,
you will have x multiplied into this answer variable
n number of times.
And we can print answer it too.
Yes.
Can everyone write this code?
Is everyone able to understand this?
Pretty simple stuff.
Right.
See, if I ask you that how much time this code will take?
How much time this code will take?
Yes, this code will take order of n time
## [04:30]
because this loop will run for n number of times.
And guess how many, how much space?
Are we using any extra space in this problem?
No.
Very simple.
It is order of n.
No extra space being used.
Okay.
Very simple.
This was pretty simple.
Right.
Now, let us make the problem a little interesting.
Now, let us see.
We have to print.
We have to print all powers of 2.
Less than equal to n.
Okay.
Now, for example, if I give you n equal to 20,
you have to print all powers of 2 which are below 20.
Okay.
So, first power of 2 can be 1.
## [05:00]
Next will be 2.
Then 4.
Then 8.
16.
Next will be 32.
But that will exceed 20.
So, we will not print this.
We will just print till 16.
If you have been given, let us say, n equal to 64.
Then you will say, first is 1.
Then 2.
4.
8.
16.
32.
64.
Then 128.
But 128 will cross the 64 mark.
So, we will not print beyond this.
Yes.
So, if you have to print this, how can you do that?
What we can do to print all powers of 2 below n?
## [05:30]
Right shift will learn about right shift.
But think intuitively.
Let us do not know right shift.
What can you do?
Can you use this existing code to print all powers of 2 less than equal to n?
What we can say?
That we will start a loop from 1.
Or maybe what we are doing?
We are printing 2 raised to power 0.
2 raised to power 1.
2 raised to power 2.
2 raised to power 3.
2 raised to power 4.
Something like this.
So, can we say our current i is 0?
Our current i is 0.
And we write a loop.
That while.
Power of 2,i is less than equal to n.
## [06:00]
You print this value.
Print power of 2 raised to power i.
And then you do i plus plus.
Yes.
Is everyone able to understand this code?
What we are doing here is, we are calling the function we have just written.
If you have got 2 raised to power i less than equal to n, then print it and do i plus plus.
Yes.
So, here i was 0, i was 1, i was 2, 3, 4.
As soon as.
So, 2 raised to power 5 will become more than 20.
So, we will come out of the value.
Right?
Okay.
But, yes, can you think?
First of all, can you tell me how much time this code will take?
## [06:30]
Will this take o of n?
Log in.
Let's see very carefully.
Here we are calling this 2 raised to power i function.
Which itself takes order n time.
Which itself takes order n time.
n into i.
But i is a variable that we have created.
## [07:00]
Can you tell me in terms of n?
So, guys, first of all, let's say if I give you n, then how many powers of 2 will be there?
That will be less than equal to n.
If I give you n, then how many powers of 2 will be less than equal to n?
How many powers of 2 will be here?
Log in.
Log in, right?
Because, let's say, even if n was 64.
## [07:30]
You can say 64 itself is the power.
Then 32.
Then 16.
Then 8.
Then 4.
2.
1.
I am asking the count of this.
So, how many counts of this can happen?
Max to max is log in.
Can you count count?
Yes or no?
So, max to max is log in.
We can count.
Log in counts.
Okay.
So, this loop is a loop.
It will run for log in time for sure.
This while loop is run for log in time for sure.
This while loop will run for log in time for log in time.
And guys, how much time this power function will take?
How much time this power function will take?
## [08:00]
This will take order n time, right?
This will take order n time.
Yes.
So, overall, can we say this is n log in?
This is n log in.
Can we say?
Here, this loop run for log in time.
In every step, this power function call will be the time.
Yes.
So, this will be n log.
This will be n log.
But the problem was quite simple, right?
We have to print all powers of 2.
Currently, it is being solved in n log in time.
In n log in time.
Okay.
Now, can you see here?
What we are saying is that if you want to find 2 rest of power 0,
then you call this function, run that loop.
Now, when you want to find 2 rest of power 1,
again you run a loop and find that.
## [08:30]
You want to find 2 rest of power 2,
again run a loop and find that.
2 rest of power 3, again run a loop and find that.
Yes.
But, can we make this better?
Can we repeat?
So, what I am saying is,
so, if let's say you have 2 rest of power i with you.
This is 2 into 2, into 2,
i times.
Now, in the next iteration,
when you are finding 2 rest of power i plus 1,
what you are saying?
Can we go to the first loop?
Can we go to the first loop?
And go to the first loop and go to the first loop?
Yes or no?
Can we avoid this recalculation?
## [09:00]
Can we avoid this recalculation?
Yes.
How you can avoid that?
So, yes.
Can we start with 1?
I will maintain a current variable.
That is currently 1.
I will write a loop.
While this current is less than equal to n.
So, 1 itself is the power of 2.
So, we can print current.
Guys, can you tell me what will be the next power of 2 after this?
Can we just do current star equal to 2?
## [09:30]
So, this number will become 2.
Yes.
Then we check.
Is this 2 less than equal to n?
If it is, print 2 as well.
Print 2 as well.
And again, multiply the current with 2.
It becomes 4.
Again, you check.
If this 4 is still less than equal to when you print it.
And then again, you multiply this current with 2.
This becomes greater.
And so on.
This will give you all powers of 2 that are less than equal to n.
Yes.
Is everyone able to understand this code?
Pretty simple code, right?
To print all powers of 2.
So, I have seen a lot of people writing the code for this.
## [10:00]
In this fashion.
But it is not that optimized.
It is not that optimized.
A better way can be.
You can rightly print all powers of 2.
Like this.
You will just keep on multiplying with 2 at every step.
With 2 at every step.
Okay?
So, I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
## [10:30]
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 3.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
## [11:00]
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
I will just keep on multiplying with 2.
Is everyone fine with this?
Yes?
Amani is saying, can you please explain the TC of the previous code?
Okay.
So, let's say I will do one thing.
Even if we ignore the TC.
## [11:30]
Even if I ignore the TC.
If you just have to compare these two ideas.
Can you clearly say that this one is much better?
Amani can you say that?
This one is much better than that.
Yes?
This one is much better, right?
In this, some repetition would be happening.
In this part, some repetition would be happening.
Yes or no?
Yes?
Okay.
Now, how it came?
Okay.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
## [12:00]
Thank you.
## [12:30]
Thank you.
Can you clearly see this?
## [13:00]
This one is much better.
Can you say that?
This one is much better than that.
## [13:30]
Yes?
This one is much better.
In this, some repetition would be happening.
In this part, some repetition would be happening.
Yes or no?
Yes?
Okay.
Now, how it came?
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
## [14:00]
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
## [14:30]
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is much better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
## [15:00]
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
## [15:30]
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
## [16:00]
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
In this, some repetition would be happening.
In this part, some repetition would be happening.
Yes or no?
Yes or no?
Yes?
Okay.
Now, how it came.
## [16:30]
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
## [17:00]
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is more better than that.
This one is better than that.
This one is better than that.
This one is better than that.
This one is better than that.
This one is better than that.
This one is better than that.
This one is better than that.
This one is better than that.
This one is better than that.
This one is better than that.
That one is better than that.
Now is everyone fine with this?
Yes.
Thanks for pointing it out.
So if you see, it is log square in.
From log square variable to optimize it to log in.
So is everyone fine with this optimization?
This is the most important part.
## [17:30]
The point mainly here was that if you want to print all powers of 2,
never write your code like this.
This will take a lot of time.
This will take log square in.
Then you have a better way.
You can directly use this method.
You can directly use this method.
Okay.
Now let's move forward.
Let's move to the next part.
Now we know that how we can generate all powers of 2.
Now let's move forward.
Let's move to the next part.
Now we know that how we can generate all powers of 2.
Now let's move forward.
Now let's move forward.
Let's move to the next part.
Now we know that how we can generate all powers of 2.
So we want to avoid that repetition again and again.
So we want to avoid that repetition again and again.
So what we can say.
From here you want to go to 2 raised to the power i plus 1.
So just multiply 2 with this part.
In which we find x raised to the power n. So we want to avoid that repetition again and again.
## [18:00]
So what we can say, from here you want to go to 2 raised to the power i plus 1. So just multiply 2 with this part.
Alright. Let's proceed further guys. Now the next thing is super important.
Let's say I give you one n. Let's say n is 51. Now you have to represent
this n into n as sum of powers of 2. And there is no repetition allowed. You cannot repeat anything. There is no repetition allowed.
## [18:30]
Okay. So let's say you want to break down 51. So I can write 51 as 32. So remaining part would be how much? 19, 16, plus 2, plus 1.
Right. So you can break down 51 like this. Correct. Let's say if I give you n as maybe 17.
## [19:00]
You can write 17 as 16 plus 1. If I give you let's say n as 30. You can write 30 as 16. Then 8 plus 4 plus 2.
Okay. Let's say I give you n as 3. You can write it as 2 plus 1. You cannot write it like 1 plus 1 plus 1.
Because there is no repetition allowed. Repetition is not allowed. Okay. We have to break down this n into unique powers of 2.
Into unique powers of 2. Into unique powers of 2.
Into unique powers of 2. Okay. Like is everyone able to understand the problem statement?
Okay. Make n given n. And represent n as sum of powers of 2 without any repetition. Okay.
## [19:30]
Now anyways, how can you solve this problem? Okay. Till we are less than n, then we contain powers of 2.
At last, scatter in there. Okay. Okay. Yes. Divide by 2. Just add there. Same like last one.
Would be easy if you get binary representation. So we assume that you, let's say you don't know anything about binary numbers.
Till now. So how can you intuitively solve this problem? Yes. Yes. Perfect. We can, what we can say.
## [20:00]
Let's say we have 51. We have 51. Now think of the highest power of 2 that you can take.
So 51 we have. Right. Can I take 128? Can I take 64? No. These all are more than 51. Right.
But. Can I take 32? Yes. We can take 32. Right. Next we will have 16. Nice. Can we take 16 as well?
Can we take 16 as well? Yes. Okay. Then next would be 8. Now guess, can we take 8? Can we take 8 here?
## [20:30]
Now 8 nahi le paeng. 8 why nahi le paengi? Because initially we start with 32. Right.
32 le li haamne. Then we have taken 16. That is 48. Already number here. 48. Right. If you take 8.
So number or bada ho jae ga. It will exceed 51. So we cannot take 8. Okay.
Guys, can we take 4? Abhi tak 48 ban chuka hai. If you take 4. Again number 51 se bada ho jae ga.
It will exceed. Now. Can you take 2? Yes. We can. So 48 here taak tha. So this will become 50. We can take this. Right.
## [21:00]
So we will take 2 as well. Then 1 is left. Can we take 1 as well? Yes. Abhi tak number 50 tha.
Is kone ne ke pa 51 ho jae ga. That's exactly what we want. Right. Let's see one more example. Let's say 30 ya maale pas.
Let's take a better example. Let's take maybe 25. Okay. Let's guys try to solve for 25. So what is the first power of 2 that we can include in this?
Can we include 128? No. Already badi power hai. Can we include 64? No. Can we include 32? No. The first we can include is 16.
## [21:30]
So we include 16 here. Okay. Right. Yes. Can we include 8 as well? Can we include 8 as well? Yes.
We can include 8 as well. Some 24 kone ga. That is still fine. Okay. Yes. Can we include 4? Can we include 4? No.
We cannot include 4. Can we include 2 here? Yes. We can include 2 as well. We can include 2. Or not. No.
We cannot include 2. Because kya ho ga. If 2 kardo ga ha. This will become 26. It will exceed 25. We cannot include 2.
Can we include 1? Yes. We can. And we get our house. And we get our house. Is everyone clear with this idea? That whenever you want to represent this n.
## [22:00]
This n. As sum of powers of 2. In which there is no reputation. You start with the highest power that you can take.
And if you can take that. You print it. And focus on the remaining part. Focus on the remaining part.
Okay. Alright. So guys. If I ask you to write the code for this. How can you write the code for this?
How can you write the code for this? How can you write the code for this?
What will be the first step? First step kya hai ga? To find out this power. To find out the nearest power of 2.
## [22:30]
Nearest power of 2. Nearest power of 2. Yes. Okay. So let us say. If I give you n equal to 51.
N equal to 51. Right. So kind of we are saying that. You loop. You loop over this. You loop over this.
Until you are less than equal to this 51. So what we can say is. We can run this loop.
Here first find. The power of 2. Find the nearest power of 2. Find the nearest power of 2. Right.
## [23:00]
So let us say n is 51. So you can start with 1. Then you multiply by 2. It becomes 4. 8. 16. 32. Then 64. Right.
It is at 64 we can stop. At 64 we can stop. Yes. At 64 we can stop. Right. Okay.
But can you take 64 here. Can you take 64 here. No. We will start with 32. So this 32. So I will bring this loop.
I will bring this loop. I know. This loop will cover this part. This loop will cover this part. Okay. And as soon as it becomes 64. We will come on this line. We will come on this line as soon as it becomes 64. Yes. Okay. Then what I will do is. I do not need to print this right now. I am just trying to find the nearest power of 2. Okay. Now at this point. I will bring this loop.
## [23:30]
Now at this point. Our n is 64. But what do we want. What do we want. We want it to be 32. So what we will do. Last step is. Is to divide by 2. Last step is to divide by 2. So this code will give you the nearest power of 2. That we can take. Okay. So is the first declarative variable. Yes. Loop say we will get this 32. We will get this.
## [24:00]
32. We will get this 32. We will get this 32. Right. Now we can start our process. Now we can start our process. Right. So now n is 51. N is 51. Right. Now guys. Can we take 32 in our answer. Can we take 32 in our answer. Yes. So we print 32. Right. Once we have printed 32. Right. Once we have printed 32. Now the remaining part will be how much. Remaining part will be how much. So 51. 32.
## [24:30]
So can we subtract this 32 from this 51? You printed this 32, remaining part is 19. Then we go over this variable. Now, can we take 16? Yes, it is greater than this n. Sorry, it is below this n, we can take this. So as soon as we take this, what happens? The remaining part is now 3. Remaining part is 3. We print this 16. Now we are on this 8. Can we take 8? No. Remaining is just 3.
## [25:00]
We cannot take 8. So go back. Can you take 4? No, you cannot take 4 because we just want 3. It exceeds the 3. Can we take 2? Yes, we can take 2. So we print 2 and remaining part becomes 1. Can we take 1? Can we take 1? Yes, we can take 1. So remaining part of 0. Remaining part of 0. So what we can say? What we can say? That until this number becomes 0, until this number becomes 0, so while n is greater than 0,
## [25:30]
what do we do? What do we do? We say, if this current is less than equal to n, then we print this current
and n minus equal to current we can do. Now the remaining part is 19. Remaining part is 19.
And at every step, from here we have to go back to 16. So how we can go back? How we can go back?
We have to do current, divide equal to 2. Current, divide equal to 2 at every step, at every step.
## [26:00]
This will print the items that will be selected, that will be selected. Okay.
So why we have done current divide equal to 2? So I'm going to think. So what this loop will print, how this loop will go?
So this loop is trying to find the nearest power of 2, with this n. So if n is 51, what will happen in this loop?
It will cover 1, 2, 4, 8, 16, 32. Because they are all less than equal to n, you come into the loop.
As soon as this becomes 64, you come out of this loop. So this point of time pay, this current will be 64.
## [26:30]
This current will be 64. Right? But do we want 64 in the answer?
No. Answer should be 32. So we divide back by 2. Divide back by 2. Say ye.
Once we have this, 32 with us. Once we have this, 32 with us. Right? So we'll check what?
We'll say, this current is right now how much?
Current is 32. Current is 32. And n is 51. And n is 51. Right?
So can we include? So can we include, is this current less than equal to n? Yes it is.
## [27:00]
So we print 32. We print 32. And say, yeah, n ketna bacha hai?
Ab n bacha hai. N 51 tha. Ab n bacha hai. 51 minus 32. That is 19.
Okay? Now from here we do current divide by 2. So we reach on this 16. We reach on this 16.
Okay? Now, can we include 16 in the answer as well? Yes. 16 is less than equal to 19.
So we can take it. So we print it. We print 16. And the remaining part now, sorry.
We print 16 here par. And the remaining part is 3. 16, 19 minus 16. That will be 3.
Okay? Now from 16 we go to this 8. Okay?
## [27:30]
Can we take this 8 in the answer? Current is 8. N is 3. No, we cannot take 8. So just divide by 2.
Okay? Can we take 4? No. Because 4 is more than 3. We cannot take it.
Can we take 2? Yes, we can take 2. So we print 2 and subtract that from n.
The remaining part is 1. We go back to this 1. Can we take this 1? Yes, we can.
Because it is less than equal to 1. We take this. We print 1. N becomes 0.
N becomes 0. And finally we come out of that. We come out of that.
Okay? Is everyone clear with this? Is everyone clear with this?
## [28:00]
That how we can break down n as unique sum of powers of 2.
Okay? Understood?
Aman says, until we are less than n, we contain powers of 2 at last.
As the remainder, is this the same? Yes. Aman, that is fine.
But you can feel that this is more intuitive.
See how things are working. That is, that is a method you have crammed.
Not really understood. That is how things work.
That's how things will work.
Yes? That's how things will work.
Okay?
So there are two steps. First, we find the nearest power of 2.
## [28:30]
And post that, we select the elements that we can select.
That's it. Guess how much time this code will take?
How much time this code will take?
So this loop. Guess how much time this loop will take?
This will be log of n.
Right?
And how much time this loop can take again?
In the worst case, again log n.
Because first, we are here from here.
Where are you from here?
How much time you have done?
So 2 into log of n.
Same as saying log of n.
And no extra space being consumed.
So order one space.
Order one space.
## [29:00]
Order one space.
Okay?
Great.
Okay.
Oral will be plotted.
Now, guys, comes the concept of binary numbers.
Now comes the concept of binary numbers.
Guys, how many of you know already about binary numbers?
What are binary numbers?
What is binary?
Binary is nothing but zeros and ones, right?
Binary means zeros and ones.
Have you heard this thing that everything in a computer is stored in form of binary?
## [29:30]
Yes?
Your computer stores everything in binary.
Correct?
Okay?
So let's say if you have n equal to 51.
So how this number will be stored in your computer, in your machine?
How this will be stored?
So what you can do is, we know 51 is what?
51 is this part, right?
We can write 51 like this.
The sum of these numbers, right?
So think like this.
So we had all these powers of 2.
So 51, we will have 32, 16, 8, 4, 2, 1, right?
Because out of these powers, which all we have selected, we have selected 32, 16, 2, and 1, right?
## [30:00]
So if we select these 4 items, their sum will be 51.
Yes?
So guys, whatever you have selected, put a 1 there.
Put a 1, what all elements you have selected.
And the elements that you have not selected will be stored as 0.
Will be stored as 0.
So that's how 51 will be stored in binary.
That's how 51 will be stored in binary.
Yes?
Are you guys able to understand this?
That if you want to find the binary of any number, you just see, achcha, what all numbers
## [30:30]
you may have taken, and put a 1 there.
Not taken means 0.
Not taken means 0.
Okay?
Yes, if I ask you to find, let's say, the binary of 25.
So how can you represent 25?
25 will be 16 plus 8 plus 1, right?
So you would have taken 16, 8, and 1.
If you write all powers of 2 till 16, that is 16, 8, 4, 2, 1.
So out of all this, you have taken 16, 8, and 1.
So in binary, this thing would be 1, 1, 1 here, and 2 0s here, and 2 0s.
## [31:00]
Okay?
So is the intuition creative even, that how you can convert any number into binary, any number
into binary, that how this will be stored?
Yes.
Okay.
Great.
Now we have, we know that there are mainly two types in C++ of Java.
That is int and long, int long or long long, right?
Which is int.
So 51 can be represented using how many bits?
1, 2, 3, 4, 5, 6 bits.
And 25 can be written in how many bits?
1, 2, 3, 4, 5 bits.
## [31:30]
5 bits.
Okay?
So guys, integer can represent all numbers that can be written within 32 bits.
And long, long can represent all numbers till 64 bits.
Till 64 bits.
Now, let's say we have 51, right?
So 51 we know is what?
It is this part, 1, 1, 0, 0, 1, 1.
This part is 51, right?
Now, till this point, how many places we have occupied?
So numbering will start from the right side.
It is 2 raised to power 0, 2 raised to power 1, 2 raised to power 2, 3, 4, 5.
## [32:00]
Okay?
So if there are 31 bits in an integer, that means,
they are here per sapkuch, here per kushna bu shona ji.
Right?
So it starts from 0, the last place would be how much, guys?
This will be 31.
And at every place, a 0 will be there.
A 0 will be there.
That only,
this part was required and remaining part will be stored as 0.
Remaining part will be stored as 0.
How 31?
Because integer
is of 32 bits.
Integer is of 32 bits.
## [32:30]
Okay?
If you want to store this 51 in a long, long variable,
then what will happen, guys?
What will happen?
The trailing part again will be same.
64 bits for long.
This is for integer.
Okay?
So in long, we will have 64 bits.
So this last place will be 63.
This last place will be 63.
So only these places will be used.
And remaining would be 0.
That we have selected only these places.
And all of them are 0s in the beginning.
All of them are 0s in the beginning.
## [33:00]
Yes.
Okay.
Is everyone clear to this point?
Is everyone clear to this point?
Yes.
So if I ask you,
we are given a number n.
Given a number n,
can you print its binary form?
Can you print its binary form?
Can you just make a simple modification
in this part,
that whichever element that you select,
you print 1 here,
that you selected this.
Else you can just do,
print 0,
that you didn't select this.
That's it.
Yes.
Again, same code can be used
to convert this n into binary.
## [33:30]
Is this n into binary?
See you?
Right.
So Anuj asking sir,
why 31,
why not 32?
Because Anuj,
think of it like an array,
right?
So if you have n elements in the array,
so indexing is from 0 to n minus 1.
So if you have 32,
if the first guy is 0,
the last guy would be 31.
Right?
Okay.
See you?
So is everyone fine till this point?
Is everyone fine till this point?
Another story here?
Negatives.
Now,
so we have discussed that how
this 51 will be stored,
how positive numbers
## [34:00]
will be stored
in binary formatter.
Yes,
we have discussed this.
Now the question is,
how negatives will be stored?
How negatives
will be stored?
How many of you
already know about this concept?
That how do we store negatives?
Yes,
negative guys
is stored in the format of
2's complement.
Now,
what is 2's complement?
2's complement is
that first you do
find the 1's complement,
first you find the 1's complement
and then add a 1 to that,
## [34:30]
add a 1 to that.
Now,
if you have not heard of this before,
this will not make any sense.
So give an example.
Okay?
Okay.
Now let's say you want to store
minus 51
in binary.
Step 1 is that
you first of all
focus on the magnitude.
You have 51, right?
So write 51 in binary.
51,
how much will it be in binary?
How much will it be?
We'll get the same thing.
Let's say we're writing
this in integer.
Let's say we're writing here
in integer.
Okay?
## [35:00]
51,
if you want to find
the binary of
negative 51,
first find 51.
Okay?
This next step is,
next step is,
step 2 is
that you find
1's complement.
Now,
what is 1's complement?
1's complement is
that you invert
or toggle every bit.
1's complement is
that you toggle
every bit.
So wherever you see a 0,
make it 1.
Wherever you see a 1,
make it 0.
So what will happen?
All these guys in the beginning.
## [35:30]
all of them
will become 1.
And all these guys
will toggle themselves again.
So this will become,
so this guy was 1,
it will become 0 here.
1 was there,
it becomes 0 here.
0 becomes 1.
0 becomes 1.
1 becomes 0.
1 becomes 0.
Yes.
That,
first you find 51,
then you invert
every bit.
Now,
## [36:00]
you're going to be 1.
You're going to be 1.
You're going to be 1.
You're going to be 1.
You're going to be 1.
You're going to be 1.
You're going to be 1.
You're going to be 1.
You're going to be 1.
You're going to be 1.
You're going to be 1.
You're going to be 1.
You're going to be 1.
You're going to be 1.
You're going to be 1.
You're going to be 1.
You're going to be 1.
You're going to be 1.
You're going to be 1.
You're going to be 1.
You're going to be 1.
You're going to be 1.
You're going to be 1.
You're going to be 1.
We'll get the same thing.
## [36:30]
Let's say we're writing this in integer.
We're writing here in integer.
Okay?
If you want to find the boundary of negative 51,
first time 51.
This next step is,
step 2 is
## [37:00]
that you find 1's complement.
Now what is 1's complement?
1's complement is that you invert or toggle every bit.
1's complement is
that you toggle
every bit.
So wherever you see a 0,
make it 1.
Wherever you see a 1, make it 0.
So what will happen?
All these guys in the beginning,
all of them will become 1.
And all these guys
will toggle themselves again.
So this will become,
## [37:30]
so this guy was 1,
it will become 0 here.
1 was there,
it becomes 0 here.
0 becomes 1.
0 becomes 1.
1 becomes 0.
1 becomes 0.
Yes.
That first you find 51,
then you invert every bit.
Now, last step.
So this thing is known as
1's complement.
The last step is
that you add 1 to this number.
You just do a plus 1,
that will make this 2's complement.
That will make this 2's complement.
## [38:00]
So if you do a plus 1 on this number,
so 1 will come here.
1 will come here.
So 1 will come here.
So that's how
minus 51 will be stored
in an integer.
Is everyone clear with this tip?
That how negative numbers are stored?
How negative numbers are stored?
Yes.
Yes.
Are you just asking,
but sir,
this is already a number.
For example,
if we can write 51 as,
if you again want to convert
this thing into decimal,
if you want to convert this stuff
## [38:30]
again in decimal,
can you do 2 raise to power 5
plus 2 raise to power 4
plus 2 raise to power 1
plus 2 raise to power 0.
Right?
That's how we will convert
this back to 51.
Yes or no?
If we have this number,
that's how we'll convert this back.
Yes.
Okay.
Now,
who said this?
This number will be
2 raise to power 31
plus 2 raise to power 30
## [39:00]
plus 2 raise to power 29
plus 2 raise to power 0.
Yes or no?
This will be a very big number.
Then how it is negative 51?
How it is negative 51?
Yes.
We'll talk about this.
We'll talk about this.
Okay?
So that's,
that's where we get a concept
of signed and unsigned integers.
Okay?
Get the concept of signed
and unsigned integers.
So by default,
everything is signed
in C++ or Java.
Okay?
So what happens is,
so we know integer,
we know integer,
## [39:30]
here's 51.
Yes.
We know integer stores
everything in 32 bits.
Integer stores everything
in 32 bits.
Correct?
So the first bit,
this first bit
is reserved for sign.
This bit is reserved for sign.
If it is 0,
it means it is positive number.
If it is 1,
it means it is a negative number.
Okay?
So first place is reserved
for sign.
Here is a negative
or a positive.
Okay?
Now you'll see
this number.
Now you'll say,
okay,
this is a 50-month.
## [40:00]
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
## [40:30]
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
## [41:00]
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
## [41:30]
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
## [42:00]
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
## [42:30]
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is not a 50-month.
This is a 50-month.
This is a 50-month.
## [43:00]
And 1, 1, 0, 0, 1, 0.
You get this part.
You can do a +1 to this.
That means 2's complement.
You apply the steps.
Then you get what?
If you do a +1 here, what will happen?
You will get this.
Now guys, can you see what is this number?
Is this 51?
Yes.
Yes.
Again, we got 51 back.
## [43:30]
And because I have seen the first number here, it is 1.
That means it is negative.
So this number is nothing but negative 51.
Negative 51.
Okay?
Okay.
Yes.
So this first bit, this most significant bit is reserved for sign.
## [44:00]
It is reserved.
So this is a 50-month.
So this is a 50-month.
## [44:30]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [45:00]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [45:30]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [46:00]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [46:30]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [47:00]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [47:30]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [48:00]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [48:30]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [49:00]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [49:30]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [50:00]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [50:30]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [51:00]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [51:30]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [52:00]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [52:30]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So I'll regularly make a truth table.
Truth table.
So let's say we have two inputs.
We have A and B.
Okay.
And let's say A is 0, B is 0, A is 0, B is 1, 1 0, and 1 1.
## [53:00]
Okay.
Now guys, if I ask you to find A and B, how many of you are aware of this A and B?
So this is a 50-month.
So this is a 50-month.
Okay.
This is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [53:30]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [54:00]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [54:30]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [55:00]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [55:30]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [56:00]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
## [56:30]
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So this is a 50-month.
So how this will work with normal numbers?
How this will work with normal numbers?
This way kese work karega?
Yes Amal, perfect.
So what we can do is,
what we can do here is,
that first you convert this to binary.
So what will be 20 binary?
This will be 16 plus 4.
16 lehenge hum.
## [57:00]
8 nahi lehenge.
4 lehenge.
2 and 1 nahi lehenge.
This will be the binary of 20.
What is 15?
15 ke liye.
You will not take 16.
You will take the remaining things.
You will take 8,
then 4,
2 and 1.
Okay.
So this will be the binary of B.
Binary of 15.
Now how AND will work?
You will operate AND on every bit individually.
So what will you say?
Achcha.
You have 0, 1.
Again AND 0.
Both are 1.
And 1.
0, 1 and 0.
1, 0 and 0.
Right.
Now,
whatever result you get here,
will be printed back.
## [57:30]
So it is 0, 0.
1, 0, 0.
It is 4 in decimal.
So this will print 4.
This will print 4 here.
This will print 4 here.
Did everyone understand how this A and B will work?
How this A and B will work?
Yes?
Perfect.
Now guys,
if I ask you to print A or B.
Print A or B.
Print A or B.
So how that will work?
How that will work?
What will be A or B?
Again you will do the same thing.
You take these two numbers.
But now operate them in OR.
Operate them on OR.
Okay.
Okay.
So we see,
## [58:00]
1, 0 is it.
1, 0 is it.
0 or 1, 1.
2, 1 is 1.
0, 1, 1.
0, 1, 1.
This number will be 31.
So you print 31.
This will print 31.
Right.
So.
So.
Conversion.
Can we manually do it?
Will we convert this thing manually?
No.
This will be done automatically by the compiler.
So we just know.
A or B.
2 numbers are in our past.
If we do A and B.
Internally like this.
2 numbers are binary.
And each bit separately.
The value again will get printed here.
Again will get printed here.
So.
## [58:30]
Does this make sense to everyone?
Let's see.
Let's see.
ZOR also.
Let's see ZOR also.
ZOR also.
Again you have these two numbers.
You will apply the ZOR operator.
On every bit individually.
So ZOR.
So.
So.
One.
Zero.
Different.
Zero.
One.
Different.
One.
Different.
One.
Different.
One.
This will be your answer.
Convert this back to decimal.
## [59:00]
So.
Any doubts in this part?
Any doubts in this part?
All clear?
All good?
Great.
So.
If you have to find A and B.
A or B or A as or B.
The code is really simple.
You take just the input of these two numbers.
And then write.
Three print statements.
Three print statements.
That would be enough.
Okay.
Cheeke?
Now guys.
We have discussed that.
How we can find.
And or.
Or ZOR.
Of given two numbers.
What if I ask you to find.
The and of an array.
Let's say.
If I give you an array.
## [59:30]
Array is.
One.
Two.
Three.
Let's say.
And of all the numbers.
In this array.
Find.
Bitwise and.
Of all the numbers.
In the array.
Basically.
You want to find.
One.
And five.
And three.
And seven.
You want to find this thing.
You want to find this thing.
So.
How can you do this?
How can you do this?
Yes.
You can just do.
So.
Initially.
What you can do.
You can say.
Your answer variable is this part.
Your answer is.
## [60:00]
A of zero.
Answer is.
A of zero.
Right.
Then you start your loop.
From the first index.
From this place.
I less than n.
I plus plus.
Okay.
Here you do.
Answer.
Equal to answer.
And a of i.
You can.
Keep on including.
One term.
One by one.
One term.
One by one.
Or you can write the same thing as.
Answer.
And equal to i as well.
And equal to a of i as well.
So, we do plus equal to for sum, right, star equal to for multiplication to do AND. If you
want to do the AND of this number in the current variable, you can just use AND equal to. Similarly,
## [60:30]
we will have OR equal to AND ZOR equal to S. If you want to find OR, you just replace it with OR.
If you want to find ZOR, just make it this ZOR. Is everyone care about this? If you want to find
the AND OR or ZOR of an entire array, just write a loop over that, just write a loop over that,
that will be enough. So, how can it be done for three variables if you are asked? Okay,
very good question. So, if we have A, B and C, can you even tell? If we have A, B, C, how
## [61:00]
we can find the AND OR and ZOR of these numbers? So, just write this same pattern A and B and
C. Or you can do this. ZOR, you can do this. Okay?
So, treat these two operators as, let's say, we have AND, A and ZOR, right? You can
## [61:30]
treat them as same as arithmetic operators. Let's say, A, B can do this. For example, let's
say, if I write A plus B. Is A plus B same as B plus A? Are these two things same? Yes
Yes or no? Right? Okay? If I ask here, amarei paas A plus B plus C A. Is this same as B plus
C plus A? Is it same as B plus A plus C? Is it same as saying A plus C plus B? Kya
## [62:00]
is it same as B plus C? We can shuffle around. Right? Exactly. Okay? So, we can say, these
operators are also commutative and associative. Do I understand these two terms? What is commutative?
So, if you have that, you can write A plus B equal to like this. Kya? So, we can say, A
and B is same as B and A. And similarly, for OR also. Similarly, for ZOR also. All these
things are same. Correct? What is associative? It means, let's say, you have A plus B plus C.
## [62:30]
Either you do this first or you do A plus B plus C. They are the same thing. Similarly,
this will work with all these things as well. All these operators as well. Say ye. So, ordering
matter nahi garegi. We will even apply this on each number 1 by 1. Each number 1 by 1.
That's a good thing. Right? Simple ayatak. Does this make sense to everyone? So, we can
## [63:00]
use it for n numbers in the same way. Right? Yes, we can use this for the n numbers in the
same way. So, if let's say we are finding the answer for the array. We want to find the
bitwise AND of all array elements or bitwise OR or bitwise ZOR. Even if you shuffle these
elements, even if you shuffle these elements, the answer will remain same. Yes? I can say,
I know here 1 ZOR 5 ZOR 3 ZOR 7. This thing will be same as 5 ZOR 1 ZOR 3 ZOR 7. Right?
I can shuffle them. Still, the answer will not change. Answer will remain same only. Answer
will remain same only. How to prove this? Think of, like, whenever you want to prove anything
## [63:30]
for bitwise operators, focus only on zeros and ones. Okay? So, let's say, you want to find
0 ZOR 0 ZOR 0 ZOR 1. Okay? Even if I shuffle this, even if I shuffle this, the answer will
remain same only. You calculate, answer will remain same only in every case. First
case, me, ketna answer? 0 ZOR 0 will be 0. 0 ZOR 1 will be 1. 1 ZOR 1 will be 0. Again,
this will give you 0. If you solve for this, this part will be 1. 1 ZOR 0, 1. 1 ZOR 1,
again, 0. Yahan per, 1 ZOR 0, 1 hua. ZOR 1 kia 0 ho gaya. 0 ZOR 0 ho gaya.
## [64:00]
Okay? So, ordering doesn't matter. In case of bitwise also, similar to sum. Similar to sum.
Okay? Okay. Great. So, we have covered the bitwise operators here. How, what are bitwise operators
we have covered about this AND, OR, ZOR, and this NOT operator as well. This NOT operator as well.
Okay? This AND me kia hota tha? And me tha, here, agar, don't know 1 hua, tbhi 1 ho ga
here, right? Otherwise, 0 ho ga. OR me kia tha? Even if any of them is 1. If any of them
## [64:30]
is 1, we will get a 1. Otherwise, we get a 0. ZOR me kia tha? If both are same, toh 0
aayega. This is me, 0 aayega this case ma. If both are different, toh 1 aayega, toh 1 aayega.
Okay? Great. Okay. From here, let's move to the next part. There are two more operators
that we have to learn. These are left shift and right shift. Left shift and right shift
operators we have to cover. Okay? Now, these two are very important operators
## [65:00]
and are used extensively. Let's say you have a number N. So, let's say N is anything in binary,
anything in decimal I am writing in binary. Let's say the number is this. We have this number.
We have this number. Okay? Or I will take a better example. Let's say we have 51. Okay?
What was 51 in binary? What was 51 in binary? 51 was? This was yadar? Yes, double 1, zero, double 1.
Double 1, zero, double 1. Okay? Now, if you are storing this number in an integer, you
## [65:30]
will have some leading zeros at the beginning as well. Like this. What we will say?
Yeah, this is 0th place, first place, second place, till this last 31th place. This is how
integer will be stored. This is how this 50 will be stored in an integer variable. Right?
Now, how does this left shift works? This left shift, what does this left shift say is,
what does this left shift say is, what do I do? Now this number is right? Now this number is right?
Okay? You discard the leftmost element. You discard the leftmost element and insert one zero at the end.
## [66:00]
Insert one zero at the end. Okay? If I again do left shift here, what will happen?
We will again discard the leftmost element and put a zero at the end. If I again do left shift here, what will happen?
We will again discard the leftmost element here. Again discard the leftmost element here and put a zero here.
Put a zero here. Okay? So basically what we are saying is,
So basically what we are saying is,
If we do left shift only once, what will happen? This bit will get removed and a zero here.
## [66:30]
So technically, why it is called left shift? Why it is called left shift? So what has happened?
If you see, all these elements have shifted one towards the left, one towards the left,
one towards the left,
here a zero here and this element is coming out. Okay? That's why it is called left shift.
That's why it is called left shift. That's why it is called left shift.
That's why it is called left shift. That's why it is called left shift.
Is everyone fine till this part? What is left shift?
You discard the leftmost element and put a zero at the end. Discard leftmost and put a zero.
Discard leftmost and put a zero. Discard leftmost and put a zero.
This is left shift operator. Okay?
Now what is the significance? What is the significance of the left shift operator?
## [67:00]
So let's take a simple example.
Let's say you have n equal to 5.
Let's say you have n equal to 5 with you.
Now what is 5? 5 is 101 in binary. Right?
So storing it in an integer will have a lot of green zeros in the beginning.
Then you will have 101. Then you will have 101. Right? Okay.
Now if I do left shift,
If I do left shift, what will happen?
This leftmost bit will be discarded.
This 0 will be discarded.
This 0 will be discarded.
This 0 will be discarded.
## [67:30]
And the end will be 0.
Always 0 will come in.
Okay?
If I again left shift.
Then what will happen?
One more bit.
The leftmost bit will be discarded.
And one more 0 will be discarded.
Even if we had a 1 here.
We always had a 0 here.
We always have 0 here.
Okay?
Okay?
Now guys, can you see?
If we have one time left shift.
Then the number is this.
Right?
Guys, can you find the value of this number?
That is 5.
But when I left shift.
Now what is the number?
Now what is the number?
Now what is the number?
Yes.
It is 5 right now.
This will become 10.
If you convert this into decimal.
## [68:00]
This will be 10.
This will be 10.
If you convert this into decimal.
This will be 20.
Guys, can you see what is happening at every step?
That is the case.
What is the case?
What is the case?
So left shift.
One time.
Is same as.
Is same as same.
Multiply with 2.
Multiply with 2.
Yes or no?
Yes.
Okay.
So left shift is helping us.
Multiply the number with 2.
Without actually.
Using the number.
Yes.
Okay.
So left shift is helping us.
Multiply the number with 2.
Without actually.
## [68:30]
Using the number.
Yes.
Okay.
So left shift is helping us.
Multiply the number with 2.
Without actually.
Using the.
Multiply the operation.
Let's say.
Again.
If you do left shift.
So say.
The leftmost will be discarded.
And you will put one more 0 here.
So number.
If you say.
41.
And so on.
Okay.
Now.
How do we write left shift?
How do we write left shift?
Left shift is represented with.
This symbol.
You have to write.
Less than less than 2 times.
This is known as left shift.
Okay.
So.
For example.
## [69:00]
N equal to 5.
N equal to 5 with you.
Okay.
And if I print.
N left shift 1.
So.
If you would have left shifted.
N.
2 times.
So guys.
What this will print?
What this will print?
This will print.
The double of this.
And this will print.
10.
If.
If we would have left shifted.
N.
2 times.
So.
To left shifted.
2 times.
2 times.
It will become.
20.
So.
This will give you.
20.
This will give you.
20.
## [69:30]
If you would have left shifted.
N.
3 times.
Number 10.
So number 5.
Double.
10.
Then 20.
30.
So.
In general.
In general.
If we have N.
And if we left shift.
With.
It with.
I.
This number.
Will be equal to.
N.
Into.
2 raised to power.
N.
Into.
2 raised to power.
Is everyone able to.
Digest this part.
That.
How left shift is working.
If.
## [70:00]
This thing is very important.
This form is very important.
Right.
Nothing.
Repeat.
Nothing.
Which part to repeat here.
You do understand this.
That.
Whenever we do a left shift.
That.
The leftmost bit is gone.
And.
Zero comes here.
Leftmost bit is gone.
Again.
Zero comes here.
So.
If you left shift.
By only one.
Again you left shift.
It will become 20.
So.
If we just left shift one time.
It is saying.
It is same as number.
Number will get doubled.
## [70:30]
Number will be doubled.
So.
I am saying.
If we left shift N.
By one time.
It becomes 10.
If we left shift by two times.
If we left shift two times.
Number two times.
If we left shift by three times.
Number two times.
Number two times.
It will become 40.
Not 75.
This will be 40.
So.
Can we say.
If we left shift.
I times.
The number will become N.
Into.
2 raise to power.
Into.
2 raise to power.
Into.
2 raise to power.
If we left shift.
If we left shift.
I times.
The number will become N.
Into.
2 raise to power.
## [71:00]
If we left shift.
If we left shift.
I times.
The number will become N.
Into.
2 raise to power.
Into.
2 raise to power.
If we left shift.
2 raise to power.
If we left shift.
2 raise to power.
If we left shift.
If we left shift.
2 raise to power.
2 raise to power.
2 raise to power.
If we left shift.
If we left shift.
2 raise to power.
I say.
You will find.
2 raise to power.
2 raise to power.
I will give you.
The value of I.
Now.
How can you find.
2 raise to power.
In the quickest.
## [71:30]
Fashion possible.
How can you find.
2 raise to power.
Yes.
This will be.
Same as same.
So.
If you put.
So.
If you look at this formula.
Right.
We know.
N.
Left shift.
I.
Is same as.
N.
In 2 raise to power.
1 left shift.
I.
It is same as.
1 left shift.
I.
It is same as.
1 left shift.
I.
It is same as.
1 left shift.
I.
It is same as.
## [72:00]
1 left shift.
I.
It is same as.
1 left shift.
I.
It is same as.
1 left shift.
I.
Only order one time.
To execute.
So.
If you want to find.
2 raise to power i.
If you want to find.
2 raise to power i.
Right.
You can find that.
In order one time.
Using this.
Formula.
Okay.
2.
2.
2.
3.
3.
3.
3.
4.
4.
5.
## [72:30]
5.
5.
5.
5.
6.
6.
6.
6.
7.
7.
8.
8.
8.
9.
9.
10.
You discard leftmost, remove karo, and put a 0 here.
Still, there are 32 bits at all times.
So, aya se work karega.
Okay.
Chikhe.
Alright.
Now guys, there is one very important property about powers of 2.
## [73:00]
Chikhe.
So guys, how will you write 1 in binary?
How will you write 1 in binary?
1 is 1 only.
How will you write 2 in binary?
2 will be 1, 0.
4 will be 1, double 0.
8 will be 1, double 0.
16 will be 1, 4 times 0.
And so on.
Yes or no?
And if you want to find 32.
32 will be, again do a left shift here.
## [73:30]
You will get this part.
You will get this part.
So, can you see a very interesting property about powers of 2?
Can we say, there is only one set bit.
There is only one set bit in powers of 2.
Is everyone clear with this observation?
Because the powers of 2 is only one set bit.
If you are a bit set, that will not be a power of 2.
That will not be a power of 2.
Chikhe.
Yes.
Great.
Chikhe.
Now, next thing we have to learn is right shift.
## [74:00]
So, similar to left shift.
We have right shift.
So, similarly work karega hovi.
As you can think.
We light, left shift like this, right shift will be like this.
Greater than, greater than.
That's how we write right shift.
So, isme kya hova?
What will happen in this?
Let's say we have this number.
Ab, yahan per kya hova?
What will happen in right shift?
Yahan per kya hova?
Left me kya hova tha?
Everyone was shifting left.
And a zero was coming here.
What will happen here, guys?
What will happen here?
In this right shift, isme kya hova?
This bit will be discarded.
And a zero will be inserted at the left.
## [74:30]
At the beginning.
So, sab loog ake right shift ho jayenge.
Chikhe.
If I again right shift here.
If I again right shift here.
Usse kya hova?
The rightmost bit will get removed.
And a zero will come.
And a zero will come in the beginning.
If we again apply right shift.
Usse kya hova?
You remove the rightmost guy.
And again a zero will come in the beginning.
Mas kuch same tariqa sa work kar rahe hai.
Bahan sa remove ra tha ha maara koon sa element?
Left bala, kya remove ra, right bala element remove ra.
Yes.
Yethana difference.
Thikhe.
So, usme kya ho ra tha?
Her step pe every time the number was getting multiplied with two.
## [75:00]
With two.
Yahan per kya hova?
Yahan per every time when you do this.
Let's say.
Achha, dekta.
Let's see this example.
Let's say we have 32, right?
We have 32.
If I do right shift.
Usse kya hova?
You drop this zero.
And a zero will come in the beginning.
So, essentially.
Aap yahan paunch jayoghe.
Right?
Insert zero hai.
So, abh yahan kaunch jayoghe.
Yes?
So, can we say.
Right shift is helping us dividing by two.
Right shift is helping us dividing by two.
So, when you do this.
## [75:30]
It is same as saying.
Divide equal to two.
Divide equal to two.
Divide equal to two.
Okay.
Let's verify also.
Let's say we have.
N equal to.
Maybe.
Let's take as.
17.
Now 17 is an odd number.
So, if you write this in binary, this will be a lot of zeros in the beginning.
And we will have 16.
8 will be off.
4 will be off.
2 will be off.
1 will be off.
Right?
This will be the binary of 17.
Okay.
When you do right shift.
When you do right shift.
Usse kya hova?
So, cons element remove hova?
Yes.
Right most element will get removed.
## [76:00]
And a zero will be inserted here.
So, that we still have the same number of elements.
Now this will become what?
It is 8.
Right?
So, 17th havo 8 ban gaya.
Again you apply right shift.
Usse kya hova?
A remove hojaega.
Again zero will be inserted.
This will become 4.
Again you right shift.
Ye remove hojaega.
Zero yaan jayega.
It becomes 2.
Again you right shift.
Ye remove hoga.
Zero haga.
This becomes 1.
Again you right shift.
This which is removed.
If zero yaan aaga.
It will become 0.
Okay.
So, every time.
Kya hova right shift se?
We will be dividing by 2.
So, right shift one time is same as.
## [76:30]
Making the number half.
Making the number half.
This is right shift.
This is right shift.
Okay.
Is everyone fine with this?
Is everyone fine with left and right shift operators?
Yes?
Okay.
Great.
So, guys.
Dividing by 2.
So, let's say you have two numbers.
A and B.
If you write A plus B by 2.
This thing is same as saying.
That you do A plus B.
## [77:00]
Instead of dividing by 2.
You can write right shift 1 as well.
They both are the same things.
This is right shift by 1.
That means dividing by 2 1s.
Okay.
If I say.
There is a number that I have.
I will write the case.
So, that it is crystal clear.
We write it here.
Let's say N was 70.
If we right shift one time.
We will get what?
We will get 8.
If we right shift two times.
So, we can say N right shift.
## [77:30]
If I is same as N thumb I pass.
You are dividing this with 2 raised to power I.
2 raised to power I.
These two are the one in the same thing.
In the same thing.
So, you will see a lot of people writing binary search code like this.
That in binary search we have to find mid right.
Mid is L plus R by 2.
You will see a lot of people will write it like this.
## [78:00]
Mid will be L plus R.
And then right shift twice.
Why the second thing is better?
Why this one is better?
Because as compared to the arithmetic operators.
This divided division.
Versus this bitwise operator.
This will work faster.
This will work faster.
So, whenever you have an option.
To use bitwise operators.
Prefer using it.
Prefer using.
Bitwise.
Operators.
Okay.
## [78:30]
Alright.
Okay.
So, what about negatives?
I will share this in the theory part.
So, you can read about the negatives.
Negative is not much important.
So, that will not help that much in your interviews.
Important part here.
Let me tell you how this will work.
Moving forward from here.
Next part we have to learn is.
Operations on IS bit.
So, this will be the crux of the previous lecture.
Agar apu yeh samaj ake toh next.
Problems, advanced problems will be very easy for you.
Okay.
But agar yeh samaj nahi aya.
Pher rage bahut diktat aane mali hai.
So, please focus leh.
So, first option let's say.
First is, we have to check.
## [79:00]
Check a bit.
For example, if I give you a number in binary like this.
If I give you a number in binary like this.
Okay.
So, I say, this is the zeroth bit, first bit, second bit, third bit, fourth bit, fifth,
sixth, seventh, eighth and ninth.
Okay.
So, what I will give you.
I will give you a number in.
Let's say, whatever this number is.
You write this in binary.
You will get this part.
Okay.
And you will obviously have reading zeros in the beginning.
Okay.
Now, along with this n, I will give you a variable i.
## [79:30]
I will give you a variable i.
So, that means on which bit we have to focus.
Let's say, whatever n is there.
I give you i as maybe five.
i as five.
So, that means we are focusing on this particular bit.
This particular bit.
Okay.
We are focusing on this particular bit.
Now, our goal is to check that whether this bit is set or not.
How we can find that?
Given n and the i, we have to find it's bit.
It's bit set here.
We have to find this.
Any idea how we can find this?
How we can check it's bit set here?
What we can do here?
## [80:00]
We can do ZOR.
By set, I mean set ka matlab kya hua?
When I am saying, it will be a bit set.
It will be a bit.
Bit ka matlab kya hua?
Zero ya ban?
It's a digit hotha mazhe paas.
Digit means anything that is 0, 1, 2 till 9.
So, same we have bit.
Bit ka matlab 0, 1.
So, whatever bit we have, whatever element we have,
kya hua set hai ya nahi?
Set means on.
On means 1.
Unset matlab off.
That means 0.
## [80:30]
Okay.
So, we check karna hai.
Is fifth place pe.
Is fifth place pe.
Jho bit rakhi hai.
Or, jho element rakha hai.
Woh on hai ya off hai.
Woh one hai ya 0.
Hamei check karna hai.
That makes sense.
Okay.
Now, the question is, how we can check.
Kya yeh wali bit set thiya nahi thi?
How we can check.
Yeh wali bit set thiya nahi thi?
This bit is off.
So, answer will be, that this bit is 0.
This bit is 0.
Answer is 0.
But, if I would have asked, we are batav, 7th bit.
Yeh 7th bit, humari set hai hai nahi hai.
In this case, the answer would have been 1.
Thiha, yeh wali bit on thi, this bit sets thi.
Thik hai.
## [81:00]
This element was 1.
So, how can you find this?
How can you check?
Kya yeh wali bit set hai hai nahi?
Okay.
So, what we can do?
First thing is, so, humko check karna hai, is aayat place pek hao rahe.
The focus is only on this part.
Our main focus is here, on this part, right?
So, what we can do is, we can generate a number such that, kya yehaan par ban aja hai.
And baaki sab jaga par 0 aata hai.
We'll generate a number like this.
We'll generate a number like this.
Now, once we have this number, kyaan focus hai, maan ndal do, baaki sabar 0 aata hai.
## [81:30]
Now, you have to check, kya yeh wali bit set thi hai nahi thi.
How we can check that?
Can we do and of these two numbers?
Can we do and of these two numbers?
Agar nne and gya, to kya hooga?
Is bit ke laba, is bit, except for this bit, everyone will become 0.
Everyone will become 0.
Yes, everyone will become 0.
0, 0, 0, 0 and 0.
Right?
And, yahaan par kya hooga, what will happen here?
This bit was 0, aur yeh 1 tha.
## [82:00]
So, inka and bhi 0 hi ajae ga.
Correct?
So, if this and is coming out to be 0, can we say the bit was off or it was 0?
We can say that.
But, let's say we were focusing upon, maybe some other bit.
It's a focus we were asked about, maybe this bit.
Now, how do we solve for this?
What we'll say, achcha, focus is bit pe karna hai, to yahaan 1 dal do ha.
Generate a number such that, yahaan 1 ajae.
And, yaha, except for this, everyone is 0.
Everyone is 0.
Everyone is a 0.
## [82:30]
So, ab kya hooga?
Again, when you and, again, when you and here, right?
Usse kya hooga?
Except for this, everyone will become 0 only.
Everyone will become 0 only, right?
Because, yahaan 0 hai.
It will force everything to become 0.
And the time.
Ab, yahaan ban tha.
We have 1 here as well.
So, ab, result kitna jai ga?
Yahaan bhi ban na jai ga.
Right?
So, if we are getting a non-zero number, that means, the bit was on, that means, the bit was on, or it was 1.
The bit was set, or it was on, or it was 1.
Same, one and the same thing.
So, yahaan pal wo set thi, ya on thi, ya ban thi.
## [83:00]
Sab ki same baala.
Okay?
Is everyone here with this concept?
That given the number, how we can check?
Given the number and i, how we can check here?
Is i-th place pa you will be a bit set thi, ya nahi thi?
Same lag rae?
Okay?
Now, the question is, how do we generate this number?
How do we generate this number?
How do we generate this number?
How do we generate this number?
So, this is n.
It is given to us.
N is given to us.
How do we generate this number?
How do we generate this number?
Yes, can you see here, we just have one set bit here.
## [83:30]
And remaining all guys are 0.
Remaining all guys are 0.
So, maybe we have inserted some 0s at the end.
Something similar to left shift.
Yes?
So, if I focus was on this 5th bit.
So, we will bring this 1 here.
Right?
And we will put 5 0s here.
We will put 5 0s here.
So, how we can generate this number?
This number is same.
This number is same as 1 left shift i.
That you insert i 0s here and put a 1 here.
Put a 1 here.
Okay?
So, we will call this number as mask.
Let's call this number as mask.
That will be equal to 1 left shift i.
## [84:00]
Okay?
What we will say?
You do and.
You do and with this mask.
If n and mask.
If the and of these two is 0.
Is 0.
That means at the current place.
We had a unset bit.
It was 0 right now.
Ki yaan par 0.
Tabi 0 i result amara.
Otherwise, if it is non-0.
So, it is unset in this case.
Or off we can say.
Else the bit was on.
Else the bit was on.
If you don't understand the concept of this mask.
## [84:30]
That we generate this mask.
1 left shift i.
And then do a and.
And then do a and.
Agar woh 0 aya.
Matlab yaan par 0 tha.
Wernah yaan par bant tha.
See?
Sir, set means.
Ashwani set means yaar.
1.
Whenever I say a set bit.
Set bit.
That means.
May 1 ki baat kirao.
Yaar yaan par bant bada hona chahiye.
Unset matlab yaan par 0 bada hona chahiye.
So, question here tha.
Me check karna tha tha.
Is iath place ne maari bit jo hai.
Woh set haiya nahi hai.
Woh on haiya nahi hai.
Ya woh one haiya nahi hai.
Ye madhla nahi.
Chik hai.
So, we can check very easily.
We can check very easily.
Chik hai.
Okay.
Now, next operation we have to learn is.
## [85:00]
That.
You have to first word checking ki iath bit me kya tha.
Now, your goal is to set the iath bit.
Goal is to set the iath bit.
For example.
If you have this n.
If you have this n with you.
And you are given this i.
You are given this i.
Now, the resultant should be.
One, one, one.
Everyone remains the same.
Everyone remains the same.
And this guy must be turned into a one.
Must be a turn into a one.
So, operation is that you have to set iath bit.
Ki yaan kuch bhi rakhav make it one.
Kuch bhi rakhav make it one.
## [85:30]
That's what we can do.
Again, can we generate a mask.
Ki yaan banh le aayenge.
And except for this, everyone will be zero.
Everyone will be zero here at this point.
Now, agar haanne and kiya.
To sab zero ban jayega.
Achcha.
And will not work.
What can work here?
Can we do or?
Can we do or here?
Or se kya hooga?
Jo bhi number yaan tha.
That will remain same.
This part will remain same.
If we do or.
Yes.
One or zero.
One ha deega.
Zero or zero.
Zero deega.
And because me yaan one rough diya tha.
We have kept a one here.
If we do or.
## [86:00]
To yaan forcefully sko one bana deega.
Yes.
Is everyone here with this part as well?
Ki if we have to set any producer iath bit.
To haa kya agar sakte ho?
To generate a mask.
To generate a mask.
Mask will be one left shift i.
Mask will be one left shift i.
To generate a mask.
And next step will be.
That you print n or mask.
You print n or mask.
This will set the iath bit in this n.
Set the iath bit in this n.
Okay.
Is everyone fine till this point?
## [86:30]
Like how we can check.
How we can set.
Yes.
Amand say sir, I have a doubt in generating mask.
Can I do whatever it is all?
We have learnt about how we can check.
How we can set.
Next thing is toggle.
Toggle iath bit.
So toggle me kya hoga?
For example again.
We will have.
Toggle means flip.
Toggle means flip iath bit.
So for example if we have been given.
This number.
## [87:00]
So our resultant that we want is.
Here jyye number hai.
Baake sabkut jo hai.
Wohs sabkut same rahe.
This should remain same.
This should remain same.
Okay.
But yaha par jo bhi hai na.
Wohh toggle ho da hai.
Wohh flip ho da hai.
So if it was zero.
This should be one.
Okay.
And if it was one.
And if it was one.
It should become zero.
It should become zero.
Right.
So again.
Our area of focus is this bit.
So let's generate the mask first of all.
Let's generate the mask.
## [87:30]
So mask what will happen in mask?
Mask we will say.
Achcha.
Bring a one here.
And everyone else zero.
Everyone else zero.
The focus is mainly on this bit.
Ki yaha par bhan hona chayiye.
Yahaan bhan hona chayiye.
And except for everything should be zero.
Should be zero.
Because focus on my eyes bit piersiqa.
Right.
Okay.
Now the question is.
Which operator you can use?
Can you use and here?
Agar hap nhae and use kiya.
Thayar yehsap to zero ban jayega.
That we don't want.
So and to say nahi yeh.
Can we again use or?
Can we use or?
Or may this part will remain same.
## [88:00]
That is perfect.
This part remain same perfect.
Zero or one ban.
Yeh bhi sahi lag raha.
Chal raha badhiyan nice.
But.
Kya or yahaan work kareega?
Yeh paart sa kut same aajega.
That is good.
Same aagaya pura part.
Same aagaya.
But.
Yahaan to ban aajayega na.
We should have got a zero here.
We should have got a zero here.
So or will again not work.
Or works here but it doesn't work here.
Can we use or?
Can we use or here?
Will or work here?
Yes.
Zor mein kya hoga?
To jahaan bhi zero hai maare paas.
So one.
Zor zero one aayega.
Perfect.
This part will remain same.
Zero or zero zero aayega.
Because on the same hai.
So this works perfectly fine.
## [88:30]
Yeh sahi work kira hai.
Zero or one.
Will give us one.
Okay.
This looks good.
Yahaan par kya hoga?
Absor karenga.
This part will remain same.
That is a good thing.
And one or one zero ban jayega.
Perfect.
That's exactly what we want.
So if we have to toggle bit.
If we have to toggle ith bit.
In this case.
Zor can help us.
In this case.
Zor can help us.
Thikki?
Is everyone clear with this?
That how these operators are helping us perform operations on the ith bit?
Agar akko siraf check karna ta.
You can use and.
Agar akko forcefully set karna hai mape.
Then you can use or.
## [89:00]
Agar toggle karna hai.
Then you can use a Zor there.
Thikki?
Okay.
Great.
Now.
Last operation on this is.
Unset.
How do we unset ith bit?
Jiayse.
Hamne forcefully set kiya tha.
Yaya toggle kiya tha.
Bola gaya.
Let's take these two cases.
It is unset ith bit.
Okay.
So.
## [89:30]
Requirement kya hai?
So.
Requirement is.
Everyone remains same.
Except for this bit.
So.
Yaha par sab same rahe ga.
1, 1, 1, 0, 0, 1, 1, 1, 1.
And joh aith bit hai.
Ust ko aap ka tu unset.
Unset matlab.
Make it forcefully zero.
So.
Yaha par kya anna chahiye?
Zero anna chahiye.
Right.
Similarly here as well.
So.
Area of focus hama rahe ye hai.
To ba kiya sah kut same rahe ga.
Kyunki yaha par kya tha humare paas.
## [90:00]
Yaha par what we want.
We want to forcefully unset this bit.
To yaha par bhi zero anna chahi.
Now which operator we can use here?
Agar hum and garenghe.
If we do and here.
Everyone will become zero.
Yaha par.
To woh toh galat ho gaye pele.
Acha.
Can we do or?
Or garenghe to.
Yaha par sab sab sabi charega.
We'll get the same thing.
Same thing.
But yaha par is zero anna chahiye.
To par yaha toh one ho jahe ga.
Hmm.
This is not working.
Can we use Zor?
Can we use a Zor here?
If we do a Zor.
To yaha saab kut same rahe ga.
Par yaha par baapis bana jahe ga.
## [90:30]
Toh Zor bhi work ni kar rahe ha.
So guys what we can use here?
How to solve this unset is a problem.
What we can do?
We can use negation.
Okay.
Negation.
So instead of generating this mask.
So.
Hamne yaha one kar diya na.
Can we generate a mask like this?
Here.
Ba ki sab loog one rahe ha.
We'll call this.
We will make everything one.
And we will forcefully bring a zero here.
We'll forcefully bring a zero here.
How about this kind of mask?
## [91:00]
The invert of that.
The inversion of that.
Ki jaha focus hai.
Hamne zero kar diya.
And everyone else is one.
Up what we can do?
Can we simply use an and here?
Because everyone here is one.
So joh number taho same rahe ga as it is.
Jaha par.
Same rahe ka and karte hoi.
And because we have kept a zero here.
So forcefully this bit will also become zero.
This part will remain same.
This part will remain same.
Because we have a zero here.
It forcefully becomes zero.
Okay.
But the question is.
How we can generate this kind of mask?
So it is pretty straightforward.
## [91:30]
What we can do is.
So we see that if we just want one here.
And all zeros we can write it like.
One left shift i.
We have to toggle it.
We have to make everyone opposite.
So yahan pa na mar pas agar ye tha.
If we had this kind of mask.
We have to invert everyone.
You can just put a sign of not.
You can just put a sign of not here.
Not here.
Now you will have this kind of mask.
And then you can say.
Your answer is.
n and mask.
This will help you unset the ith bit.
Unset the ith bit.
## [92:00]
Does this make sense to everyone?
Is everyone clear with this?
Yes.
So just quickly summarize.
So there are mainly four operations.
First one is.
If you have to check.
You check.
Ith bit will receive yahan pa na and i.
How to check ith bit about set or not.
You can just take a mask.
That is.
One left shift i.
You can say.
If mask and this number.
If it is zero.
Then the bit is off.
Otherwise it is gone.
Correct?
Okay.
## [92:30]
That is how we can check.
How we can forcefully set ith bit.
So if you want to forcefully set ith bit.
You create a mask.
And then just do or with that.
Just do or with that.
This will forcefully set that ith bit.
If you want to toggle.
If you want to toggle ith bit.
What you can do?
Just do or just do or here.
You want to toggle ith bit.
If you want to unset it.
How you can unset it?
Or you can unset ith bit.
So to unset it.
You generate the invert mask.
## [93:00]
So you do the not of this.
Now what will happen?
You will get this kind of mask here.
Next step is just do and here.
Everyone will remain same.
This will be turned to zero.
So return mask and mask and.
Is everyone care about these four operations?
Yes?
Okay.
Great.
So with this knowledge.
With this knowledge that we have discussed till now.
Let's see.
Assignments.
What we can solve till this point.
## [93:30]
Whereas with this knowledge.
I think you can solve problems till G.
You can solve problems till G.
Okay.
Remaining things.
You will need to learn some more things.
Okay.
I think we can do these three parts.
This will hardly take 10 minutes.
Let's complete that.
And the remaining things.
Single number one.
These four questions.
Will be given in offline video.
Okay.
So let's complete till this point.
And then we can boil it off.
Okay.
This next thing.
We have to learn is.
Everything now is based on this.
Everything is based on.
This concept.
Can I tell you how we can check.
Ith bit.
How we can set Ith bit.
## [94:00]
How we can toggle Ith bit.
And how we can unset Ith bit.
See.
I'll just keep it like this.
Set.
Toggle and unset.
This just checks it.
This just checks.
It changes the number as well.
Okay.
Now.
So as we have learnt.
Let's say we are given N.
We are given N.
Right.
Let's say N is for example.
51.
Our favorite number in this class.
51.
Right.
51 was.
Double 1.
Zero double 1.
Yes.
This is all 51.
Right.
Okay.
Now if I ask you that you have to print.
The binary of this.
You have to print the binary of this.
The approach we discussed was.
## [94:30]
What we can do.
We can find the nearest power of 2.
And see whatever we have taken.
Double 1.
Double 0.
Double 0.
Okay.
Whatever we have taken.
We'll let's say this will be.
51 will be.
How much?
32 plus 16 plus 2 plus 1.
Right.
So we'll see.
We have taken 32.
So 1 here.
We have taken 16.
So 1 here.
8 we have not taken.
4 we have not taken.
2 we have taken.
So we can use that logic to print its binary.
To print its binary.
Okay.
Okay.
Guys.
A simpler approach can be.
A simpler approach can be.
## [95:00]
We know.
We have a number 51.
It is stored in an integer.
It is stored in an integer.
Right.
So we know integer has how many bits.
It has.
32 bits.
32 bits.
Right.
From 0, 1, 2, till 31.
Till 31.
Also this 31 is reserved for a sign.
Reserved for a sign.
So we can ignore it for now.
Okay.
So our focus will be on these positions.
These bits.
Okay.
What we can say is.
Let's say.
We have N here.
Right.
We can check.
Here is place pe.
Ith bit set here nahi hai.
What I am saying is.
You write a loop.
Starting from 30.
## [95:30]
Going up till 0.
I minus minus.
You can just call.
This function.
That's check Ith bit.
You pass the given N.
And you pass I.
You say.
If this bit is set.
If this bit is set.
If this bit is set.
You print.
Or see how.
Print 1 here.
Otherwise you print a 0.
Okay.
So what we are saying is.
This is.
51 is this thing in binary.
A lot of 0s in the beginning.
Yes.
Starting from.
This 30, 31.
## [96:00]
I will give it 30.
I am ignoring the sign a little bit.
29, 28 and so on.
Till 0.
1, 2, 3, 4 and 5.
And so on.
Right.
What I am saying is.
I am checking here.
We start from 30.
Kia ye bit set here nahi hai.
If it is set.
Print 1 else print 0.
How we can check your bit set here nahi hai.
By calling the same function that we just written.
You can call this function.
To check Ith bit set here nahi hai.
Okay.
We can call this for every bit.
For every element.
For every position.
Yes.
And if we get a true.
We can print 1 else we can print 0.
Okay.
Is everyone able to understand this?
That if you have to convert N into binary.
## [96:30]
We can use this simple logic as well.
This simple logic as well.
Oh sorry.
I am seeing it.
My bad.
I will see it again.
My bad.
Okay.
I will explain again.
I will explain again.
Won't take long.
Okay.
Guys we have 51.
Ab visible hai.
As ab visible hai.
Yes.
Sorry sorry.
So we have 51 with us right.
Okay.
51 in binary can be written like this.
A lot of zeros then 1 1 0 1 1.
Correct.
Chik hai.
So what we can say.
Achcha.
We have to convert into binary.
## [97:00]
So we can start from this.
This 30th bit.
So ignoring 31st because of sign.
I don't need sign.
Assume all numbers are positive for now.
Chik hai.
So starting from 30.
Starting from 30.
I have to check here.
Yehan par ye will a bit set hai hai nahi hai.
So can I simply call this function.
To check ki hai.
Is ki is number ki aith bit set hai hai nahi hai.
If it is set.
If it is set.
Print 1 else print 0.
So yeh unset hai ki.
Zero hai ki.
So we print 0.
We do i minus minus.
We reach here.
Priya bit check karo.
Achcha.
Phil 0.
Print 0.
0.
0.
So on.
We reach here.
Achcha.
Fifth value bit set hai.
Print 1.
Fourth value bit set.
Print 1.
It is not set.
Okay.
## [97:30]
Print 0.
Print 0.
Print 1.
Print 1.
So this loop can directly help us convert this number into binary.
This number into binary.
Say lag hai.
Is it easy?
This last part.
Yes or no?
Take off this actually.
I will repeat.
Take off this actually.
Okay.
First step we have 51.
We have 51 right.
So 51 in binary.
Will be something like this.
Yeah I got number.
Our goal is to print this number.
## [98:00]
We have to convert this n into binary.
N into binary.
Okay.
So we start from 30.
Why not from 31?
Because assume number is positive.
N is positive.
And we can ignore the signed bit.
We can ignore the signed bit.
We can start directly from 30.
Cheek hai.
So we have a function with us.
That checks here.
Is n may.
Is ki 30th bit set hai hai.
We can call this function again.
That we've just discussed.
Cheek hai.
So agar ye will be bit.
Set a ti hai hai.
If it gives us true.
Then we print a 1 here.
Else we print a 0 here.
Tumne pehle call case ke lihe 30 ke lihe.
## [98:30]
unset i.
Tumne 0 kira di hai.
Yaha par we get again a 0.
We get a 0.
So we print 0 here.
We call for this i.
0 again.
0 again.
0, 0 so on.
We reach here.
Achcha.
Fifth peh 1 aagi.
So you print 1.
Yaha par you print 1.
Yaha par you print 0.
You print 0.
You print 1.
You print 1.
See?
For every i-th place,
we will call the function
check i-th bit.
For every i-th place,
call the function
check i-th bit
and print according to that.
Print according to that.
Cheek.
Explain check i-th bit.
## [99:00]
That is the same thing.
How we can check
kisi number n ki i-th bit
set hai hai hai nai hai.
How we can check that?
Take n given hai.
You generate this mask.
You take a and.
Agar and 0 ho gaya,
bit of t.
Agar and non 0 ra ta,
mazala bit set hai hai.
Right?
Same logics use ho ga hai.
Is that fine, ma?
Cheek.
Now we have discussed
how we can print in binary.
Yes, if I ask you,
here, aap batao,
## [99:30]
is number n me
kithini set bits tih?
Count number of
set bits in n.
Count number of set bits in n.
So how can you count that?
How can you count that?
It will be 4, right?
It will be 4.
Can you use this same logic?
Can you again use this same logic
to count number of set bits?
Yes?
What will you do?
Correct.
So whenever you get a 1 here,
can you simply do count plus plus?
## [100:00]
If it is set,
you can just increase the counter
and print this count at the end.
Is this back late, everyone?
Here we were printing,
now we just need to count
how many 1s were there.
So you just count that.
You just count that.
Cheek.
Great.
So,
we have seen ki how this loop
can help us,
check this loop can help us
convert number into binary.
Cheek.
It has helped us
to count number of set bits.
Count set bits.
Cheek.
Now,
yes,
if I ask you
that given the number n,
given a number n,
Cheek.
## [100:30]
You have to check.
Check
if it is
a power of 2 or not.
Given the number n,
how can you check
it is a power of 2 or not?
What is special about power of 2?
Only one set bit.
So after this code,
can we just write
if the count
if the count
was 1,
if the count
was 1,
then you can say,
yes,
it was a power of 2.
Otherwise,
it was not a power of 2.
## [101:00]
All right?
is everyone created here
to this point?
Okay.
Cheek.
Now,
Amman has it out.
Sir,
please have been
generation of mass once again.
We always start with 13 in every case.
Yes,
Anut.
So we start with 30.
So if let's say
the number was,
let's say the range is
a of i,
or we can say the number
given to us,
and that is still
10 to power 9.
So we will start
from 30 in this case.
Because we will have
30 bits in an integer,
## [101:30]
32 bits basically.
And we can ignore,
let's say 32 bits
so 31,
30,
29 till 0,
0, 31.
We can ignore this bit
because it is a sign.
We can ignore this
and focus on this part.
Okay?
But if let's say
it was long,
long,
let's say the number
was still
10 to power 18.
Then we have to start,
we have to store this number
in a long, long variable.
Long, long has 64 bits.
So that means
from 0 to 63.
In that case,
you will start your loop
from here.
That is 60 to 60.
So it might change.
## [102:00]
Now coming to
Amman's doubt,
generation of mask.
So Amman,
kya dikarae
generation of mask me?
Let's say we have
kya chathenda.
Okay?
So this case me.
Okay.
So our focus is on this
i-th bit, right?
So let's write
the indices.
Zero-th bit,
first bit,
second,
third,
fourth,
fifth,
and so on,
right?
Thik hai.
## [102:30]
So how to generate
this mask?
How to generate
this mask?
So we want,
kya yeh joo one hai,
wo five par aajai,
wo five par aajai,
right?
So we want to insert
how many zeros here?
We want to insert
five zeros here,
insert five zeros here,
right?
So if I write,
if I left it by one,
it inserts one zero,
do ba garmo,
do insert da rae ga,
in da rae ga,
in da rae ga,
right?
We want to insert
i number of zeros.
Insert i number of zeros
at the end.
So can we say the number
was one initially?
Then we can just do
left shift i.
## [103:00]
This thing is same as
one left shift i.
Yes,
exactly.
This makes sense.
So once you have this mask,
you can check everything.
You can perform any operation
on these highest bits,
right?
You can check,
you can set,
toggle,
and set it.
So with this knowledge,
I think you can solve
problems till j,
right?
This you can try yourself
once,
or even I'll take this
in the offline video as well,
kya?
So you might have felt
today's topic a little hard,
that is fine,
kya?
But eventually,
if you keep on putting
## [103:30]
the effort,
this will become easier.
Things will become very difficult,
kya?
Now take your doubts
for next 10 minutes,
then we'll call it off.
I'll share the notes,
I'll share the notes.
So we'll be covering
advanced number theory later.
So advanced number theory,
apart from this,
like it's not asked usually.
So this part is like
more than sufficient
for the 95 million of the companies.
## [104:00]
Will not be asked
very advanced stuff.
This part should be not.
Thanks, Vyanshu.
Sir, when you're doing
the very first time
how you got the condition
of mask.
This is the thing
you have to learn, right?
So we are learning
a new topic.
When you learn
for the very first time,
get to know
about the new things
that exist.
So you understand
next time you will recall
it.
We can use that knowledge
and apply it later on.
Yes.
## [104:30]
For checking power of two,
yes, yes,
we'll do that only,
we'll do that only.
I'll take that
in the offline video.
How many questions
is good mark
for understanding of topic
and number of questions
because you may be solving
same kind of questions.
Quality matters
more than quantity.
Let's say there is a person
A
who has solved
let's say 500 questions
versus the person
who has solved
300 problems.
## [105:00]
Let's say he has
solved the easy ones
and most of them
are similar.
But this guy
has solved everything
the patterns
that are important
easy, medium, hard
but was important
for the integrator.
So this guy
will win.
This guy will do better
because he understands
the topic
in much more depth.
Easy
So number of questions
is not a good
metric to judge
the other person
has done a good job
or not.
It's the breadth
you have covered
how much topics
you have covered
along with that
the depth.
So I'm trying
to maintain
a good balance
of both these things
in the bootcamp.
So if you go
## [105:30]
to this assignment
you will not see
things are repeating
too much.
The concept
are progressive
so you will see
some parts are repeating
that is for purpose.
And the patterns
are different
in every problem.
So this should be
good to follow.
So if I was studying
like this
does this degree
is complexity
very much.
So if you think
what's your name
Anuj
So you know
everything is based
on binary
So it is that
## [106:00]
important
you should have
knowledge of
binary numbers
you should have
knowledge of
bit manipulation
right?
That is important.
Okay
that is important.
So it's important
to learn about it.
We have not covered
the application part
we have just
started with the
application part
this was very
important.
So we should
be aware of
all these things.
Or the application
we will take
the offline video
of the next class.
what I'm thinking
is instead of
offline video
instead of
making an offline
video
we can do
a live also.
So will you guys
prefer a live
or offline?
## [106:30]
I'll take
politically from
you guys only.
But if we move
this to the next
week
then we will be
extending the
course.
Can we do this
on weekend?
Are you guys up
for weekend?
Saturday?
Or Sunday?
When do you
want?
Okay
so I'll take a
poll.
So either
we can do
a Saturday
or a Sunday
but most likely
this will be
in the noon
around 12 to 2.
So does this
timing suit to
everyone?
Because in the
night we will
have another
## [107:00]
class.
We cannot do
at the same
time.
So either
Saturday or Sunday
I'll take a poll
and based on that
we can cover the
remaining part of
bit manipulation
in the next
class.
Sure, I'll
take care of
that.
I'll take care
of that.
Okay, I'll
share the
phase 3 as
well.
Just give me a
second.
Okay, that's the
## [107:30]
phase 2 is done.
Time, space, prefix,
all this is done, right?
Now in
phase 3, the
next thing that
we have to learn
is, now this is
the core part of
DSA.
It is recursion,
backtracking,
linked list, stack
enqueues, trees.
This is phase 3.
Okay?
And in phase 4 we
have heap, priority
queue, greedy, DP
and graphs.
We have some
small topics as
well that I'll
provide in the
offline video or
we'll do some
small session on
that.
But these are
the major
topics that
we have to
learn.
## [108:00]
This is the
phase 3.
That we'll
start from
the next week.
Okay?
In binary search
mountain array
type of questions
is covered where
we're just curious
to know where
they fall.
As I just
know them.
Okay?
So guys, in
binary search
the variations
that I've done
in the class
that are most
important for
your foundations
plus integrals.
Apart from
that, I've
shared the
extra additional
problems, right?
## [108:30]
Here's this part,
additional problems.
Okay?
So now if you
see, these are
some specific
ideas that you
should know.
Like,
this mountain
array,
have you ever
mountain one?
This peak element,
the same as
mountain array.
Peak element
then we have
this, the
array energy
is rotated.
These type
of questions.
So I've not
covered this
in class,
but you can
solve them
with the
knowledge we
have covered
in the
class.
Concepts
same.
You can
solve these
well.
So the
priority should
be here
assignments
then only
move to
this part.
## [109:00]
Because in
terms of
importance,
the most
important part
is
assignments.
And if
you want
to solve
more,
then these
are the
next
set up
from
problems.
So these
are some
random
miscellaneous
category
of all
mountain
array
problem.
So
we are
already doing
that.
And
in
some
time
we can
have
these
sessions
as well.
## [109:30]
Miscellaneous
sessions
we can
have
on
weekends.
Sir,
can you
please
share
the
format
of
excel
sheet
where
we have
track
So
if you
go to
this
link
now,
the
link
is
dsa.kira.deb
You will find
everything here.
Assignments,
extension,
revisions,
everything is
there.
You just
visit this,
you will get
everything.
Notes and
solutions.
Again,
I have
explained this,
I have
answered this
question already.
Just watch
the recording
once again.
Sir,
can you talk
on discord?
Yes,
you can
just message me
on discord.
## [110:00]
I can
help you with
that.
So,
please add
some additional
sessions with
intuition
development
and some
pep talks.
So,
I would love
to do that.
I would love
to help you,
but for time
it's already
very tight.
I'll try my best
time.
I'll start
adding one
more session
weekly.
## [110:30]
Thank you
everyone.
Thanks for
joining.
Please make
sure you
revise the
concept we
have learned
and focus
on the
assignments.
Even if
you feel
it is
hard,
let me
know on
discord.
We can
answer your
doubts.
That is
more important.
Thank you
so much
everyone.
See you
on weekend.
We'll
continue
from here.
Bye-bye.
Good night.
Thank you.
