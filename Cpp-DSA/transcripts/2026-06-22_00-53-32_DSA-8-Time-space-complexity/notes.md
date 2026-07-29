# DSA 8 - Time & Space Complexity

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
## [02:30]
Thank you.
## [03:00]
Thank you.
## [03:30]
Thank you.
## [04:00]
Thank you.
## [04:30]
Thank you.
## [05:00]
Thank you.
## [05:30]
Thank you.
## [06:00]
Thank you.
## [06:30]
Thank you.
Thank you.
## [07:00]
Thank you.
## [07:30]
Thank you.
## [08:00]
Thank you.
## [08:30]
Thank you.
## [09:00]
So, generally speaking, if you want to find, let's say sum of first 100 numbers, let's
## [09:30]
try to find the answer for this.
So, how can you find this?
Can you rewrite this sequence?
## [10:00]
If you add this?
## [10:30]
every pair gave us 101. Every pair gave us 101 like this and so on. Now can you guys tell me how
many times 101 is written here? How many times 101 is written here? This is 100 times. Yes,
## [11:00]
this is 100 times. So can I rewrite this stuff as 101 into 100? Yes, I just need to take S, sorry,
this 2, so left hand side and we will get our answer and we will get our answer which will come
out to be 101 into 50 that is 5050. Did everyone understand this idea that how we were able to find
## [11:30]
sum from 1 to 100 in an easier way? In an easier way? Yes, right, okay. Now can we generalize this
instead of putting 100 here? Can we try to find a formula for n?
Let's say we have S equal to 1 plus 2 plus 3 plus 4 till n, right? Okay. What I will do is now I will
## [12:00]
rewrite the same thing but in reverse. So first term will be n, the next term will be n minus 1, right? N
minus 1 would have been here, right? What would have been here? n minus 2, right?
n minus 2 and so on. Last term would have been 1. Last term would have been 1.
Now again if you see, let's see what every pair gives us. So if we add these 2 terms, what we will get? We will get n plus 1. If we add these 2 terms, again we get n plus 1. If again we add these 2 terms, we get n plus 1. So on. If we keep on doing this, every term, every pair will correspond to n plus 1 only.
## [12:30]
Yes. This can help us. Yes. This can help us. So if we again add these 2 sequences, 2s will become, this thing will be n plus 1, n plus 1, again plus n plus 1, again plus n plus 1 and so on till n plus 1 only.
## [13:00]
Now guys, can you tell me how many terms, how many times is n plus 1 written here? How many times we have n plus 1 written here?
There are n pairs, there are n pairs, there are n pairs, 1, 2, 3 till n, right? So this is n plus 1 written, n number of times.
## [13:30]
n number of times. Yes. Now we wanted to find the value for s, the value for s, s will come out to be n plus 1 into n by 2.
Or we can say, this will be same as n into n plus 1 by 2. A very, very important formula to remember, guys.
## [14:00]
A very important formula to remember.
That if you want to find sum of first n numbers, the formula for that is n into n plus 1 by 2, n into n plus 1 by 2.
Even if you forget this formula, I think you can still derive this very easily.
You can still derive this very, very easily.
Just write the same thing but in reverse and then add the corresponding terms and you will get your answer.
You will get your answer.
## [14:30]
Does this make sense to everyone?
Yes.
Again, the which part is not clear.
So when we were finding sum from 1 to 100, we have written the same thing but in reverse, right?
So we add these two terms, these two.
Everyone will correspond to 101, 101, 101, 101, right?
So it is 101 written 100 number of times.
## [15:00]
We just solve it to get our answer.
Similarly, if we are trying to find the answer from 1 to n, from 1 to n, we did write the same stuff but in reverse, but in reverse.
When we write it and we decide to add these two sequences, what we will say?
These two terms will correspond to n plus 1.
These two again will correspond to n plus 1.
If we add these two again, n plus 1.
If we add these two again, n plus 1.
## [15:30]
This is nothing but n plus 1 written, n number of times.
n number of times.
If we just simplify this, this s will come out to be n into n plus 1 by 2.
n into n plus 1 by 2.
I hope this makes sense to everyone.
Yes.
Right.
Pointless, Astus, I will be sharing an offline video for that soon, by next week.
## [16:00]
Okay.
Today's focus would be to cover time and space complexity.
Okay.
Okay.
So, this covers our first part to find sum of n, first n natural numbers.
Okay.
Now, let me give you a variation based on this.
Now, let's say instead of finding sum from 1 to n, what if guys, we wanted to find sum from, let's say, sum between the middle part.
Let's say we want to find sum from, let's say, 9 plus 8.
## [16:30]
Sorry, 9 plus, 10 plus 11 plus 12, till 100.
Okay.
Now, we want to find this sum.
Now, we want to find this sum.
So, how we can find sum for this, when the series doesn't start from 1, but it starts somewhere from middle, somewhere from middle.
How we can solve this kind of problems?
## [17:00]
Any ideas on this?
How we can find this sum?
Yes.
Yes.
That's just perfect.
We can do this.
So, we know the answers when the series starts from 1.
So, what we will do is, we will say, we know if this series, if this series would have started from 1 and we had all the terms, then we can find the answer.
## [17:30]
Yes.
If this series would have started from 1, so 1 plus 2 plus 3 plus 4, 5, 6, 7, 8.
And then this thing appeared.
If this would have been the case, then we can easily find the answer.
Yes.
We can easily find the answer.
But if we are adding this part in our answer, we will get this thing extra.
## [18:00]
The answer will become more of this sum.
So, can I subtract the same thing again?
Did everyone understood this approach?
What we have done to find this sum?
We said, achcha, once 8 tak ka sum agar yahan par hota, then it would have been super simple.
## [18:30]
So, what we have done, we just added that here.
But if we add that, we will get a wrong answer.
Because we were interested in finding this part.
So, what we will say, the answer would have been increased because of this.
So, we remove this part once again.
We do, let's call this x.
So, we do a plus x and a minus x at the same time.
So, that the answer remains the same.
Answer remains the same.
Okay.
Now, what will be the answer for this first part?
## [19:00]
This will be n into n plus 1 by 2 minus here n is 8.
So, n into n plus 1 by 2.
Just simplify this to get your answer.
Just simplify this to get your answer.
Is this great, everyone?
Is this great, everyone?
Basic maths, elementary maths.
Even if you want to find some middle part, you can use this formula.
You can use this formula.
## [19:30]
Yes?
Okay.
Great.
So, let me ask you a very basic question in which most people make some mistakes.
Okay.
So, let's say if I give you 3 here, 4 here, 5 here, 6, 7, 8 till 100.
Guys, can you tell me how many numbers will be there in this sequence?
## [20:00]
How many terms we can say?
How many terms are there in the above sequence?
These are 97 terms.
What do you guys think?
These are 97 terms?
No.
These are 98 terms.
## [20:30]
These are 98 terms.
That's perfect.
These are 98 terms.
See, guys.
Why these are 98?
Let's take a small example.
Let's say we have 3, 4, 5, 6, 7, 8.
Now, if I ask you how many terms are there in this sequence?
You may say, so what we can do is just subtract these two terms.
8 minus 3.
So, if you do 8 minus 3, you will get 5 as the answer.
5 as the answer.
But when you count it manually, you will say as the first term, second term, third term, fourth term, fifth term, sixth term.
## [21:00]
There are 6 terms, not fifth term.
Okay?
So, when you do this, 8 minus 3, this will give you 5.
You need to add a 1 to that.
You need to add a 1 to that.
Why?
Because we want to include this 3 also.
This 3 is also included.
Right?
So, the answer for this will be, there are 8 minus 3 plus 1 terms.
## [21:30]
This will be 6 terms.
So, if we have to generalize this.
Okay?
Let's say we want to find how many terms are there.
Let's say we have L, L plus 1, L plus 2, L plus 3, so on, till R.
If I ask you how many terms are there in this sequence, what you can say?
There will be R minus L, that's it, or we need to do a plus 1 as well.
We need to do a plus 1 as well.
## [22:00]
There will be R minus L plus 1 terms.
R minus L plus 1 terms.
Again, a very, very important formula to remember.
Yes.
Does everyone understand this?
That there will be R minus L plus, so R minus L plus 1 terms.
Right?
Very important to remember this plus 1, this plus 1.
Yes?
Okay.
Great.
Now, if I ask you, do you guys know difference between these two brackets?
## [22:30]
Let's say I write, I'll just take a better example and write it here.
Let's say I write 3 to 8.
How many of you understand the difference between these fours written on the paper?
## [23:00]
So, we have two kinds of brackets here, right?
First is this square bracket.
Square bracket, right?
They represent inclusivity.
Right?
And these round brackets represents exclusivity.
What do I mean by that?
By 3 to 8, we consider all integers written from 3 to 8 and 3 and 8 are also inclusive.
## [23:30]
So, this means 3, 4, 5, 6, 7 and 8.
Okay.
Guys, what will this mean?
Here, 3 is included.
Here, 3 is included, right?
3 will be included.
3, 4, 5, 6, 7.
But now, 8 will not be included because of this round bracket.
This says, 8 is not included.
8 is not included.
## [24:00]
We just stop before 8.
We stop before 8.
Okay.
Great.
Then, what do we mean by this?
Here, 3 is not included.
So, we start from 4, 5, 6, 7 and 8.
Okay.
For the last one, both of them are not included.
So, we will say, we will start from 4, 5, 6 and stop at 7 itself.
So, stop at 7 itself.
## [24:30]
Does everyone understand this?
Does everyone understand this?
About the inclusive and exclusive bracket?
Yes.
So, the formula that we have discussed, we have discussed when both the terms were inclusive.
Both the terms were inclusive.
This formula will be R minus L plus 1.
## [25:00]
R minus L plus 1.
So, can you derive the formula for the remaining ones also?
Let's say L is included, but R is not included.
Here, L is not included, but R is included.
Here, both of them are not included.
Let's try to find the formula for these three as well.
Okay.
Okay.
Guys, what will be the answer for this one?
When L is included, but R is not included.
## [25:30]
Will this be R minus L?
It will have one lesser term as compared to the above one, because R has gone, R has gone.
So, this will be R minus L.
Because of this formula, can we say?
In this, let's say, there were how many terms?
1, 2, 3, 4, 5, 6 terms.
Now, we know we have removed R.
So, this will have one lesser term, that is 5.
So, one less than this part.
One less than this.
## [26:00]
Similarly, can we say for this also, the next one also?
This will also be again R minus L.
This will again be R minus L.
Because here, what has happened?
L has been removed.
R is still there.
R is still there.
Guys, what about this?
What about this?
So, can we say?
Let's say we have discussed about this.
Now, from here, one more term has gone.
One more term has gone.
So, this will be R minus L minus L.
## [26:30]
The important thing here to remember is the first part.
If you are clear with the first part,
I think you can easily derive the answers for the remaining ones also.
Is this clear to everyone?
Is everyone clear with this?
Yes.
Great.
So, this we have already covered.
## [27:00]
So, we have covered.
What till now we have covered?
First of all, how we can find sum of fun first N numbers?
Formula for this was equal to N into N plus 1 by 2.
And if we have to count, how many terms are there from L to R?
The answer for this is R minus L plus 1.
So, these are two important things to remember.
Using them, we can derive anything.
We can derive anything.
Great.
## [27:30]
Okay.
Now, let's move to the next part of the section that is factors.
Okay.
Guys, do you remember what do we mean by factors?
Have we discussed about factors before?
So, if I ask you, let's say we have a number 12.
Can you tell me all the factors of 12?
What all numbers will be the factors of 12?
## [28:00]
Yes.
1, 2, 3, 4.
Yes, this is good.
Perfect.
We will have 1.
1 is a factor.
2 is a factor.
3 is a factor.
4.
Then we will have 6.
And then we will have 12.
We will have these 6 factors.
All right.
Okay.
If I ask you to find factors of 15.
Guys, can you list the factors of 15?
15 ke liye answer kya ho ga?
Yes.
## [28:30]
This will be 1, 3, 5 and 15.
Okay.
Now, if I ask you, if I ask you to find or to print.
Let's do counting first.
If I ask you to count.
We have to count factors of a given number N.
See kya?
So, for 12, we should report that 12 has.
## [29:00]
That this 12 has how many factors?
1, 2, 3, 4, 5, 6 factors.
So, we have 6 factors.
For 15, we have how many factors?
We have 4 factors.
So, if we get 12 in the input, we should print 6.
That it has 6 factors.
If we get 15 in the input, we should print.
We have 4 factors.
We have 4 factors.
Okay.
Cheek.
## [29:30]
All right.
Guys, can you tell me what is the minimum factor?
Minimum factor any number N can have.
Let's say we have a number N.
What do you think?
Minimum will be 1 always.
Minimum will always be 1.
Yes.
1 divides everything.
Correct.
1 will be the minimum factor.
Guys, what is the possible value of maximum factor?
## [30:00]
What can be the maximum factor?
Max can be N itself.
Yes.
It can be the number itself.
The number itself.
Right.
So, to count how many factors a number has.
Can we do something like this?
Key.
Write a loop.
Starting from the minimum one.
That is this one.
Go till N.
Do I++.
## [30:30]
What do we check here?
We check here.
If.
This I is a.
Factor of N.
Then we do.
Count++.
We create one count equal to 0 here.
And finally.
Print this count here.
Print this count here.
Yes.
## [31:00]
Like is everyone able to understand this code?
Right.
This print will be Cout when you write code in C++.
This will be system.out.print when you write in Java.
This will be print if you write in Python itself.
So, depending upon which language you are coding in.
This thing will change.
In JS this will be console.log.
Right.
So, from now on I will be preferring writing the sudo codes.
So, that the people from other languages can also follow.
## [31:30]
Right.
Is this clear to everyone?
This part?
Yes.
Great.
Guys, how do we check this thing in our code?
How do we check if this I is a factor of N or not?
How do we write this in our code?
We write, ki when we divide N with I, the remainder must be 0.
## [32:00]
The remainder must be 0.
Right.
If N mod I is 0, then this will be a factor of N.
This will be a factor of N.
Okay.
Right.
Thikken.
Great.
Now, guys, can you tell me for a given number N, for any given number N, how many times this
loop will run?
## [32:30]
Or in other words, there will be how many iterations?
There will be how many iterations?
Now, what do you mean by iterations?
Iteration means how many times the loop runs?
It is same as saying, how many times the loop runs?
## [33:00]
Okay.
So, for a given number N, let us say N was guys 10.
If N was 10, can we say this loop will go from 1 to 10 and check for every number that
is this a factor of N or not?
Right.
So, this loop will run for N number of times, for N number of times.
In the above code, can you say this will take, this will do N iterations.
## [33:30]
There will be N iterations for this piece of code.
Iteration means how many times the loop will run.
In this case, the loop will run for N number of times.
So, we say there will be N iterations.
There will be N iterations.
Yeah, that, okay?
Kis code, there will be N number of iterations.
Yes.
Okay.
Now, guys, a very important rule to remember here is.
## [34:00]
Okay.
So, let us say we are solving some problem on code forces.
Okay.
We are solving some problem on code forces.
Okay.
Now, we write some code.
There is some code, right?
We paste our code here and then we click on the submit button.
Then we click on this submit button.
When we click on the submit, guys, what happens?
Do you know what happens when you click on submit?
This code is evaluated.
Is it correct or not, right?
This code is evaluated.
## [34:30]
Where does this get evaluated?
This evaluation happens on code forces servers.
Code forces have their own machine in which they will run this code, right?
And evaluate whether the code was correct or not.
So, this can give either accepted, the code was correct.
Or it can give us that this was a wrong answer.
Or you might get a TLE also.
Now, what is TLE?
TLE is time limit exceeded.
Time limit exceeded.
Okay.
You might get some other errors like runtime errors.
## [35:00]
So, you may get these kind of audits back from the code forces servers.
Code forces servers.
Guys, when do you get accepted?
When do you get accepted?
When the code is perfectly correct?
When it's perfectly correct, you get accepted.
It pass all test cases.
Okay.
When do you guys get a wrong answer?
If you miss something, let's say you didn't take the value in long-long.
Then the answer is not matching.
In that case, you might get a wrong answer.
Correct?
Or maybe you're using some other logic to solve that problem, which is not correct.
Again, you will get the wrong answer.
## [35:30]
Or the output is not matching, we can say.
Output format is not matching.
So, you get a wrong answer.
Guys, when do you get time limit exceeded?
Has anyone got this TLE before?
Time limit exceeded.
Yes?
Guys, as the name suggests, it says time limit exceeded.
When does this happen?
This happens.
When your code is taking too long to execute.
Taking too long to execute.
Now, what do we mean by too long here?
So, in general, in most code forces problem, you will be given only one second as the time limit.
## [36:00]
Time limit in the most problems would be one second.
Would be one second.
How can you check that?
That what is the time limit for a given problem?
So, very easy to do that.
You go to code forces.
Let's say I go to groups.
I open this bootcamp group.
Let's say we go to mispractice.
We open the first problem.
Can you see a time limit here?
On the top, it says one second.
Let's see some more.
Again one second.
## [36:30]
Again one second.
This has two seconds.
So, it varies between one to two seconds.
In general, in most of this will be two seconds.
Time limit.
Right?
So, this will be given in the problem.
How much time limit do you have?
So, now if your code takes more than this time limit to execute.
Now, which error you will get?
You will get this time limit exceeded error.
Time limit exceeded error.
Okay?
Thik hai.
And why do we get this runtime error?
You get runtime error when you try to access memory which is not within your reach.
For example, let's say if we create an array of size 10.
## [37:00]
Now, we know ki indices are valid from 0 to 9.
For this example, index 0 is valid, 1 is valid, till 9 these indices are valid.
Okay?
So, you can do array of 8 without any issues.
But can you do array of minus 1 or can you do array of 100?
Now, you are trying to access indices which are not valid.
Which are not valid.
So, you may get into runtime errors.
You may get into runtime errors.
Runtime errors.
Okay?
Today, our primary focus would be on this time limit exceeded.
Time limit exceeded.
So, we discussed if our code is taking more than the time limit, we will get a tail.
## [37:30]
We will get a tail.
Time limit exceeded.
So, in general guys, you can assume there is a standard assumption that you can make.
This is the standard you can maintain.
Okay?
That in one second, in one second, the servers, the code forces servers can execute at most
10 to the power 8 iterations.
In a single second, you are allowed to have 10 to the power 8 iterations at max.
This is the limit.
## [38:00]
So, in one second, that means in one second, you can write a loop.
That can run for 10 to the power 8 times.
10 to the power 8 times.
Okay?
Yes, if I ask you, if you had, let's say if you had 2 seconds, if you had 2 seconds, in
that case, how many iterations you would have been allowed to make, if you had 2 seconds?
Can you find the corresponding number for this?
If you had 2 seconds, how many times will you be allowed to run the loop?
Or how many iterations can be there at max?
Is it 10 to the power 16?
No.
The ratio is correct here.
This will be, if you are increasing time, if you are making time by twice, right?
## [38:30]
So, iterations will also be doubled, guys.
So, this will be 2 into 10 to the power 8.
Iterations will be allowed.
Okay?
Guys, if let's say we had 10 seconds, if we had 10 seconds in our hand, in 10 seconds,
how many maximum iterations you can make?
In 10 seconds, how many maximum iterations you can make?
Yes, this will be 10 to the power 9.
This will be 10 to the power 9.
By 10 to the power 9, if you had 1 second, 10 to the power 8, if I give you 1 more second,
## [39:00]
this will be plus 10 to the power 8.
If I give you 1 more second, plus 10 to the power 8, this will be written 10 times.
Yes, if I give you 10 seconds, this will be 10 into 10 to the power 8 iterations.
That is same as 10 to the power 9 iterations.
That is same as 10 to the power 9 iterations.
See again.
Great.
Okay.
So guys, can we say, in the above code, in the above code, this code will work perfectly fine.
This code will work perfectly fine.
This logic is correct, right?
If let's say, the value of n, if the value of n is 10 to the power 8, if the value of n
## [39:30]
is 10 to the power 8, and we run this loop, we are trying to find the number of factors
for 10 to the power 8.
So we can say, this loop will run for 10 to the power 8 times, 10 to the power 8 times.
So there will be how many iterations?
There will be 10 to the power 8 iterations.
Yes, if I ask you how much time this will take, how much time this will take, now we know.
To execute 10 to the power 8 iterations, we just need 1 second, we just need 1 second.
We just need 1 second.
Yes?
Okay.
Guys, if I say that, if my n is 10 to the power 9, if my n is 10 to the power 9, so if n is
## [40:00]
10 to the power 9, and we are trying to find factors of this 10 to the power 9, so this
loop will run for 10 to the power 9 times, 10 to the power 9 times.
So there will be 10 to the power 9 iterations, there will be 10 to the power 9 iterations.
Okay?
Now, guys, to perform 10 to the power 9 iterations, how much time is required?
How much time is needed?
Yes?
There will be 10 seconds.
There will be, 10 seconds we just discussed, that if I give you 10 seconds, you can at most
do 10 to the power 9 iterations.
So you will need at least 10 seconds, you will need at least 10 seconds.
## [40:30]
So how we can find that?
Just divide the number of iterations by 10 to the power 8.
So we can do this, 10 to the power 9, divided by 10 to the power 8, to get this 10 seconds.
10 seconds.
It is simply the literary method that you could have studied in your school time, in class
3rd, 4th.
Great.
Okay.
Now, guys, if I say my n was around 10 to the power 12, 10 to the power 12, and we
are trying to find factors of 10 to the power 12.
So there will be 10 to the power 12 iterations.
Now, can you tell me how much time is required to execute these number of iterations?
How much time is required?
## [41:00]
Yes, it will be 10 to the power 12 upon 10 to the power 8.
This will be 10 to the power 4 seconds, 10 to the power 4 seconds, okay.
So this means around 10,000 seconds, 10,000 seconds, 10,000 seconds.
We know the number can be as big as, let's say, 10 to the power 18, 10 to the power 18.
So if n is 10 to the power 18, we know there will be 10 to the power 18 iterations, there
will be 10 to the power 18 iterations.
Yes.
Right.
So now to perform 10 to the power 8 iterations, how much time will be required?
So, 10 to the power 18 upon 10 to the power 10.
## [41:30]
So, 10 to the power 8.
This will be equal to 10 to the power 10 seconds, 10 to the power 10 seconds.
Guys, can you tell me how big is this number, 10 to the power 10 seconds?
Is this number in some minutes?
Are these some minutes or this is some hours?
What is this?
How big is this number?
This number is very big.
This number is very big.
Will this be in days?
Let's say 5 days, 6 days.
What do you think?
How big is this number?
This is years, right?
This number will be in years.
This number will be in years.
Can you tell me how many years?
## [42:00]
How many years?
10 to the power 10 corresponds to how many years?
Yes, this is around 300 plus years.
So guys, what do you think?
Will you be alive to watch the output?
Will you be alive to see?
Let's say 10 to the power 18 here.
So, we know this loop, 10 to the power 18 times.
And to execute this loop.
How many years?
How many years?
How many years?
How many years?
How many years?
How many years?
How many years?
How many years?
How many years?
How many years?
How many years?
How many years?
How many years?
10 to the power 10 corresponds to how many years?
Yes, this is around 300 plus years.
So guys, what do you think?
Will you be alive to watch the output?
Will you be alive to watch this?
## [42:30]
No.
Will your children be alive?
Their children?
No, right?
So, can you see the problem here?
This code will take a lot of time.
And this will give you a TLA.
This will give you a TLA.
So, you will not be alive to watch this output.
Guess, can you imagine what could have happened?
In this, this much time.
What could have happened?
Kya kya ho chuga ho ga?
Kya kya ho chuga ho ga?
Kya kya ho chuga ho ga?
World war.
So, you will not be alive to watch this output.
Can you imagine what could have happened?
In this, this much time.
What could have happened?
Kya kya ho chuga ho ga?
Ithne salome.
World war.
Alien, right?
So, I feel GTA 6 shall release ho chuga ho ga.
## [43:00]
Yes, you might get the GTA 6 also.
But your code is still running.
To find, achcha, how many factors this number will have.
What else could have happened?
Cars might start flying.
But still your code is running.
To find, achcha, how many factors this number will have.
What else could have happened?
Cars might start flying.
But still your code is running.
To find how many factors this number will have.
We might have got a life on Mars.
But still your code is running to find how many factors the number has.
Yes.
So, can you see the power or the bad part of writing a bad code?
Of writing an unoptimized code?
How bad this can be?
So, this code is running.
on mars but still your code is running to find how many factors a number has yes so can you see
the power or the bad part of writing a bad code of writing an unoptimized code right how bad this
## [43:30]
can be so this code is not in just minutes or hours or days this code is taking 300 years to
figure out how many factors a number has so the simple task taking too long taking too long
yeah is everyone clear that why are you getting a tele yes great so that's the bad part
of writing an unoptimized code now let's try to optimize our solution let's try to optimize our
solution okay okay let's again write the factors of 12. so factors of 12 were one two three four six
## [44:00]
and twelve six and twelve right okay now there is one very simple observation observation that we can
make here is if you pick one number from the front and one number from the back and if i multiply them
that's what we will get we'll get 12. if i pick this two and six if i multiply these two again we'll get
12. yes again if we multiply these two numbers again we get 12. okay interesting let's see some more
## [44:30]
examples let's pick for example 24 or maybe let's pick 18 factors of 18 will be 1 2 3 4 is not a factor
5 no 6 yes 9 and 18 itself does this idea works here also if you pick one element from the front and
one from the end you must say that then you get 18 the same number you pick this 2 and 9 again you get 18
you pick this 3 and 6 again you get 18. so when you start picking numbers from the corner and start
## [45:00]
pairing them you will see everyone will give product same as the given number same as the given number
let's see one more example let's see 36 so 1 2 3 4 then we'll have 6 9 12 18 36 right let's say we pick this
one with this 36 we get 36 we pick this 2 and 18 again 36 we multiply them 3 and 12 again 36 4 and 9
## [45:30]
again 36 6 with itself again 36 again is everyone able to understand this that if we start picking
elements from the corner from the corner they will always get a product of the number itself of the
number itself yes so i'll just write it so that you remember when you are revising you get 12
again you get 12 again you get 12 what happens on the next one
118 gives you 18 2 9 again gives you 18 3 6 again gives you 18. 136 gives you 36
## [46:00]
2 18 gives you again 36 3 12 again gives you 36 4 into 9 again gives you 36 6 into 6 again gives you 36
right okay now can we use this observation to improve our solution to improve our solutions okay okay let's
see we're trying to find the number of factors for 12 for 12 okay so what we'll say our n is equal to 12
n is equal to 12 right so what all factors we will get we will start our loop from 1 1 will be a factor
## [46:30]
2 will be a factor 3 will be a factor 4 will be a factor then 6 will be a factor and 12 will also be a factor
okay so these will be the factors of 12 right so currently what we're doing is we are going on each
one of them one by one and at every step we are doing count plus plus count plus plus count plus
plus count plus plus count plus plus and so on for every factor right instead of this guys can we say
## [47:00]
if we got this one as a factor if we got this one as the factor at the same time can i say this will
have one more factor that is 12 divided by 1 okay if this this value is i if this value is i what this
value will be what this value will be let's call it j let's call it j do i know the i into j is always
coming out to be n always coming out to be in so this j will be equal to n divided by i j will be equal
to n divided by i right so can you say at the same time this j or n divided by i will be equal to 12
## [47:30]
yes when in the loop we figured out to factor at the same time can we say n by i n is 12 so 12 by 2
that is 6 6 will also be a factor of 12 right when we are saying 3 is a factor at the same time can
we say 4 will always be a factor 4 will also be a factor yes when we say 4 is a factor can we say
3 will also be a factor 2 will also be a factor and 1 will also be a factor right now we start our loop
## [48:00]
from this point we say 1 is a factor at the same time can we say 12 is also a factor so instead of
doing count plus plus this can we do count plus equal to 2 can we increase count by 2 saying 1 and 12
have been counted 1 and 12 have been counted okay now when i becomes 2 we say 2 is a factor
2 is a factor so can we say 6 will also be a factor 6 will also be a factor so again can we do count plus equal to 2
when we say 3 is a factor can we say at the same time 4 will also be a factor and again do count plus 2
## [48:30]
right and now if you see we don't need to go beyond this point because all the factors have
been counted all the factors have been counted beyond this point
are you guys getting this approach that now we can stop early now we can stop early earlier we
were going to every i one by one now we have stopped at this place only because of this observation if
we pick elements from the corner they will always multiply into the same number right so when we say
## [49:00]
one is a factor at the same time we can say 12 is also a factor when we got 2 as the factor we can say
6 will also be a factor when we say 3 is a factor we can say 4 will also be a factor so we can just do
count plus 2 at every step count plus 2 at every step is this part somewhat making sense to everyone
okay now we can stop a bit early stop a bit early yes right so you may think that this is half
you may think this is half right okay but guys what if you look here if n is 12 what will be the half
of n what will be n by 2 n by 2 will be 6 this will be 6 but is are we going till 6 6 is here we have
## [49:30]
stopped at 4 only we have stopped at this 3 only right we have not gone beyond this point so this is
not n by 2 this is not n by 2 n by 2 is incorrect this is not n by 2 this is not n by 2 because n by 2
would have been 6 but we have stopped way before it we have stopped way before it
what is this how we can figure out what is this point at which point we can stop at which point
we can stop this is not n by 4 this is square root n this is under root n let's prove it why this
## [50:00]
is root n why this is rooted okay can you see here we have two sections let's call this section one
let's call this section two okay now can you see section one and section two are exactly same
but what has changed only the bigger number here is written before every factor is in the second section
also all factors are here in the section one also but difference in the section one can we say this
## [50:30]
one is less than 12 it is less than it is less than it is greater than greater than greater than
only this thing has changed in both the sections otherwise both of them are counting the factors only
yes okay now out of these two guys what we want to cover we just want to cover the first section
because that will be sufficient to get us the answer to get us the answer so can we say in the first
section in the first section this i is always less than n by i i is always less than n by i i is always
## [51:00]
less than n by i in section one this is the first section i is always less than n by i in the second
section guys the reverse thing happens this four is bigger than three six is bigger than two 12 is bigger
than one right okay so this i is more than this j that is n by i i is more than n by i so we are
interested only to cover the first section only to cover the first section that is i should be less
than n by i if you simplify it if you move this i to lhs this will be i square less than n or this will
## [51:30]
be i less than root n i less than root i less than root did everyone understand this that why this is
root n and why not n by 2 so n by 2 is incorrect root n is the correct answer root n is the correct
answer root n is the correct answer is the correct answer yes right very easy to prove nothing complex
yes so in the section one i was less than n by i right so we just want to cover the first section
## [52:00]
we just simplify it when you simply will get i less than root n i less than root n so guys will this
logic work for all the cases or we have missed something will this work for all numbers what do you think
yes we have missed one case yes we have missed the case for perfect square we have missed the case for
perfect square let's take an example of 36 okay so i'll just copy this 36 we have let's say now n is 36
## [52:30]
okay if n is 36
if n is 36 right okay let's list out all factors of 36 this will be one two three four
okay what else six nine 12 18 and the number itself 36 okay so when we reach one we say one is a
factor at the same time can we say 36 will also be a factor right and do a count plus two count plus two
## [53:00]
okay when we say two is a factor at the same time we can say 18 will also be a factor so again you do
count plus two count plus two when you say three is a factor we can say 12 will also be a factor
again do count plus two four is a factor you will say nine will also be a factor so say do count plus two
when you say six is a factor now again this will come out to be six this will come out to be six
yes should we do a count plus two here
## [53:30]
what do you think should we do a count plus two here so here two made sense here also two made sense
two made sense two made sense two made sense here we just need to count one yes here we just need
to count one so at this point we do count plus plus or count plus equal to one
and we do not need to go beyond this point this will be same as nine twelve will give you nine will
give you four as the other pair then three then two then one right we just need to cover the first
## [54:00]
section the above section guys where we are stopping guys where we are stopping we are stopping at six
so what is root 36 it is six only so i feel this six is also included this six is also included so
this should be less than equal to less than equal to less than equal to less than equal to less than
is this case clear to everyone that only in one case when both factors are same we do count plus one
otherwise in all other cases we do count plus two count plus two is this logically to everyone
## [54:30]
yes perfect perfect now if we have to write the code for this if we have to write a code for this
we can write a loop let's create one count equal to zero okay so four start from one now you don't
need to go till n where we need to go till we need to go till root n we need to just go till
root n i plus plus okay we say if n mod i is zero if n mod i is zero okay that means if n mod i is zero at
this point we will get two factors we will get two factors one is the factor itself this i itself
## [55:00]
yes what is the other factor that is j the other factor will be n divided by i other will be n divided by i
yes so can we say here if i and j both are same if both are same then do a count plus plus
otherwise you do a count plus equal to count plus equal to two and finally print this count
## [55:30]
is this logic clear to everyone is this code making sense to everyone if we're only covering the first
section if both factors match like in case of 36 when we reach six in this case in this case you do count
plus plus plus otherwise you do count plus two count plus two easier looks fine yes great now by just
this very easy observation let's see what has happened let's see guys what has happened i'll bring that
table again
## [56:00]
okay now let's see
if n is 10 to power 8 if n is 10 to power 8 so if n is 10 to power 8 is this code in this code how many iterations will be there
if n is 10 to power 8 then how many iterations will be there for this code there will be root n iterations root n that is root 10 to power 8 that is 10 to power 4
10 to power 4 iterations yes this time it is root n okay so this will be 10 to power 4 iterations
## [56:30]
okay so if i have to ask you how much time it will take to execute on the servers can i definitely say this
will be somewhat less than one second
because we know 10 to power 8 iterations can be performed in one second so it is less than that so
right right let's maybe do for this big numbers directly okay let's say if n is 10 to power 12
## [57:00]
10 to power 12 so if n is 10 to power 12 guys how many iterations will be there if n is 10 to power 12
we will do root n iterations that means 10 to power 6 iterations 10 to power 6 iterations
is again can this be executed within one second in less than one second right right take care okay if i
say n is 10 to power 16 n is 10 to power 16 now to perform if n is 10 to power 16 we need how many
iterations root n iterations that is 10 to power 8 10 to power 8 so this will exactly be one second this will
## [57:30]
will exactly be one second now if n is 10 to power 18 we need how many iterations if n is 10 to power 18
there will be root n iterations that means 10 to power 9 iterations which will take 10 seconds which will
take 10 seconds which can you see the power of some simple observation in the previous approach
the logic was taking 300 plus years to find the answer now from 300 plus years we have just came down to 10 seconds
## [58:00]
that's the power of observations that's the power of observations is this clear to everyone
that how we're easily able to optimize this from 300 plus years to just 10 seconds to just 10 seconds
yes yes our observation means so if you see here we just made some basic observations like this
yes because of this we were able to find approach like this we can count in a better way
## [58:30]
in a faster way we can stop early was this a very hard observation to make or it was very simple
it was very simple right so that's the power of simple observations because of the simple observation
you were able to come up to this approach and because of that you were able to optimize it this much
optimize it this so small observation can have a huge impact can have a huge impact right that's why
dsa and problem solving is important guys second because this thing everyone can do but can you do this
can you do this can you optimize stuff can you save some cost for the company or for yourself
## [59:00]
right is everyone clear till here is everyone clear till here
yes like that sir uh it will still give tl on 10 to one manipulation was fixed so not
worry if let's say you are given 10 to about 18 in the input the code force will increase the
time limit to 10 seconds don't worry about that 10 seconds is still a very small number has come to
see what you can do but you cannot get a time limit of clean source years that is not possible right
## [59:30]
now in majority questions and code forces so if i have not shared the assignment but in assignment
nsl 10 to about 12 so that will easily work with this approach but if you apply the previous approach
that was taking n iterations that was taking n iterations
right that would give tle that would give tle but in this code this through this code this will get
accepted this will give exit okay i hope that makes sense
## [60:00]
but if you fix it that can happen but standard assumption can be the iterations are simple so we
can assume this will take one second to execute so to be on a safer side to be on a safer side what
do we say here in a single second we can perform around 10 to 7 to 10 to 8 iterations
to be on the safer side again but if the code is simple like this if the code is quite simple like
this right in these cases we can assume a second we can do 10 to 8 iterations there is no problem there is
## [60:30]
no problem with that okay
get the very good question how to identify when to apply normal code versus the optimized code
so this will discuss after a small break because i'll take a small break of five minutes it's right
now 1 14 let's take a small break let's take a small break till 1 20 pm have some water we'll continue
and discuss the next topics that are more important that are the time and space complexity we have built
a very good intuition about them see why they are important right so we'll back in
## [61:00]
in five minutes and we will continue from we'll continue from there okay
## [61:30]
Thank you.
## [62:00]
Thank you.
## [62:30]
Thank you.
## [63:00]
Thank you.
## [63:30]
Thank you.
## [64:00]
Thank you.
## [64:30]
Let's say give you a very simple code like this.
We have a for loop.
I equal to 1.
I less than equal to n.
I plus plus.
And let's say some basic work is done here.
Let's say printing or doing some plus minus.
Okay.
If I ask you how many iterations will be there in this code, then what will be your answer?
This code will be doing how many iterations?
This will be n iterations.
There will be n iterations.
So n is the correct answer for this.
Okay.
Let me give you one more code.
I will write it.
For i equal to n, i greater than equal to 1, i minus minus.
## [65:00]
Guys, how many iterations for this case?
Iskele answer kya hooga?
Will this again be n?
Will this again be n?
Will this again be n?
If you see f just in a direction.
Now they are going from n to 1.
The same thing.
Still, there will be n iterations.
There will be n iterations.
Yes.
Let's take one more example.
Say we have for i equal to 1, i less than equal to n, and i minus minus n v2 plus 8.
## [65:30]
You can assume here that n is greater than 0.
Imagine n is greater than 0.
So, in the third case, how many times this loop will run?
Or how many iterations will be there?
What do you think?
Will this be n iterations?
Will this be n?
Think carefully.
Will this loop ever stop?
You are doing i minus minus here.
What do you think?
This loop will ever stop?
No, this is an infinite loop.
This loop will run for infinite times.
## [66:00]
This loop will run for infinite times.
Is this clear to everyone that why this loop run for infinite times?
For example, if I give you n equal to 10.
So, is 1 less than equal to 10?
Yes, you enter the loop.
You do i minus minus.
i becomes 0.
Is 0 smaller?
Yes.
Is minus 1 smaller?
Yes.
Minus 2 smaller?
Yes.
Everyone is smaller than you know?
This loop will never stop.
This loop will never stop.
And this will be, this will be taking infinite iterations.
Infinite iterations.
Is this clear to everyone?
Yes.
Great.
Now let's see something more interesting.
## [66:30]
Now we have to count how many iterations will be there in this case.
We have one i.
While this i is greater than 1, we are dividing it by 2 at every step.
We are dividing it by 2 at every step.
Okay.
So, let's take some example.
Let's say we had n equal to 16.
Okay.
So, i will initially be 16.
16 is more than 1.
Enter the loop.
You divide it by 2.
i becomes 8.
Again more than 1 divide by 2.
Becomes 4.
Becomes 2.
Becomes 1.
And we stop it.
## [67:00]
We stop it.
So, this loop will perform in this way.
That i will be 16.
Then it will become 8.
Then it will become 4.
Then it will become 2.
Then it becomes 1.
And finally, it stops.
Finally, it stops.
Now guys, can you tell me how many times loop ran in this case?
Were there n iterations?
Is this n?
Is this n?
Is this n?
For n equal to 16 guys, loop ran for 1, 2, 3, 4 times.
Only 4 times.
4 times.
Is this root n?
Is this root n?
## [67:30]
Root n matches, right?
Root n matches this stuff.
But if, let's say, I would have given you n equal to 32.
If n was, let's say, 32.
So, I will start from 32.
Then become 16.
Then become 8.
4.
2.
And finally become 1.
We stop here.
So, how many iterations in this case?
1, 2, 3, 4.
Sorry, 5 was this.
1, 2, 3, 4 and 5.
5 iterations.
5 times for 32.
So, root 32 is also kind of 5 only.
Yes.
## [68:00]
But is it root n?
Is this thing root n?
What do you guys think?
Is this root n?
Or is this something else?
Yes, this is log n.
This is log n.
Log n is the correct answer, guys.
So, if you have any power of 2.
Let's take a big number.
Let's say we take, okay, 4096.
So, 4096 is, I will be initially 4096.
This will become 4096.
2048, then 1024, then 512, 256, 128, 64, 32.
## [68:30]
The same thing will happen now.
16, 8, 4, 2, 1.
You finally stop here.
So, how many iterations?
1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12.
12 iterations.
12 iterations.
12 times.
As if this was root n, then 12 square was 144.
And it is much bigger.
It is much bigger.
Right?
Root 4000.
Let's see what is root 4000.
2 to square root 4000.
## [69:00]
It is 63.
It is 63.
But loop ran only for 12 times.
So, root n is also not the answer.
Root n is also not the answer.
n is not the answer.
Root n is also not the answer.
And the correct answer is log n.
The correct answer is log n to the base 2.
Log n to the base 2.
Why it is log n?
So, if you see.
So, 16 ki rianser ki tna aya?
4 aya.
32 ki rianser ki tna aya?
5 aya.
Right?
So, it's something a power of 2.
Ki, this number can be divided by 2 how many times?
## [69:30]
That is log n.
That is log of n.
Right?
If you look here.
So, 2 ki power 12 is 4096.
So, you need to find, let's say, 2 ki power k should be around equal to n.
Should be approximately equal to n.
So, what this k will be equal to?
This k will be equal to log of n.
So, in this case, the loop will run for log n times.
The loop will run for log n times.
If you are not aware of this log, if you have never seen this term before,
I would recommend that you study about this a bit.
What are log and exponentials?
This will be used a lot in the upcoming things.
So, good to know.
Okay?
Okay?
## [70:00]
I hope this makes sense to everyone.
That the answer about this will be log of n.
Log of n.
Yes?
Okay?
Okay.
Guys, what if we do this?
What if we do this?
Earlier, we were dividing.
Now, we are multiplying.
Let's say, in this case, n is 16.
n is 16.
Okay?
Let's make it less than.
For example, let's make it less than.
Okay?
So, i will initially be equal to 1.
Then it becomes 2.
It becomes 4.
Then it becomes 8.
It becomes 16.
And we stop.
And we stop.
## [70:30]
Guys, will this again be log n?
What do you guys think?
Will this again be log n?
Because we are again covering the same terms, but in the reverse direction.
But in the reverse direction, this will again be log off.
This will again be log off n to the base 2.
To the base 2.
Is this clear to everyone?
Same thing, but in reverse direction.
In reverse direction.
This will again be log off n to the base 2 will be log off n to the base 2 will be log off n.
## [71:00]
This will again be log off n to the base 2.
This will again be log off n to the base 2.
This will again be log off n to the base 2.
This will again be log off n to the base 2.
This will again be log off n to the base 2.
This will again be log off n to the base 2.
This will again be log off n to the base 2.
This will again be log off n to the base 2.
This will again be log off n to the base 2.
But focus here.
You are starting from 0.
You start from 0.
You enter the loop.
0 into 2 will remain 0 only.
Again 0 only.
This will not change.
You will be stuck in this loop forever.
Loop forever.
This will be an infinite loop.
This will be an infinite loop.
Okay.
Let's discuss one more thing.
Guys, what if in the previous example, in this example, I change this 2 to 3.
## [71:30]
If I make this 3, what will be the number of iterations?
Yes, this will become log n to the base 3.
Now let's solve some nested loop problems.
Let's solve some nested loop problems.
Guys, can you tell me how many iterations will be there in this code?
How many iterations will be there in this code?
Now we don't have one single loop.
## [72:00]
We have a nested loop.
We have a nested loop.
So let's see.
How do we find the answer for nested loops?
So to solve this in a good way, you can create a table.
Okay.
You have two values.
I and J.
I and J.
Okay.
You start from I equal to 1.
I start from 1.
Then I will become 2.
Then I will become 3.
And I will go till n.
I will go till n.
Okay.
This is how I will behave.
I will be 1.
Then become 2.
And go till n.
When I was 1.
When I was 1.
At that moment, how J was behaving?
## [72:30]
We enter here.
J will go from 1 to n.
J will go from 1 to n.
J will go from 1 to n.
J will go from 1 to n.
J will go from 1 to n.
Okay.
So if I ask you.
How many iterations?
How many iterations happened at this step?
How many iterations happened only for this step guys?
Only for this step.
So what will you answer?
Only for this case.
The first line.
In that case, how many iterations happened?
n iterations.
So at this moment, n iterations happened.
Yes.
Okay.
When I became 2.
When I became 2.
Again, J will behave in a similar way.
It will go from 1 to n.
It will again go from 1 to n.
And there will be again n number of iterations.
## [73:00]
N number of iterations.
Yes.
When I becomes 3.
Again, J will go from 1 to n.
There will be n iterations.
And the same.
I will go from 1 to n.
The same.
I will go from 1 to n.
And there will be again n number of iterations.
N number of iterations.
Yes.
When I becomes 3.
Again, J will go from 1 to n.
There will be n iterations.
And the same thing will keep on happening for every value of i.
For every value of i.
Yes.
So now, to find the final answer.
The last step is to just add the last column.
Just add the last column.
Just add the last column.
Just add the last column.
## [73:30]
So this is n.
Written how many times?
n.
Written how many times?
n times.
This will be n into n iterations.
Or you can say n square iterations.
n squared iterations.
Does this make sense to everyone?
That how we have solved the nested problem.
If we have to find number of iterations in a nested fashion.
Yes.
Great.
Okay.
Now.
Will you guys try to solve this one?
In this case, how many iterations will be there?
Again, try to apply a similar method.
Ki check karo.
1 ke liye kya hooga.
## [74:00]
Jab i2 hooga tab kya hooga.
Jab i3 hooga tab kya hooga.
And so on till n.
Take a minute to solve this.
Then we will discuss.
Just write i, j and number of iterations.
Okay.
Okay.
So i can start from 1, 2, 3 and go till n.
Now just check at every step what will happen.
n square is not the right answer.
Yes.
Sujan is right.
This is the sum.
Yes.
## [74:30]
Farhan perfect.
Yes.
Perfect.
Perfect.
Perfect answer.
Okay.
So when i is equal to 1, j will, this loop will run for only one time.
j will go from 1 to 1.
That means only one single iteration.
One single iteration.
Okay.
When i became 2.
When i became 2.
Now j will go from 1 to 2.
So there will be 2 iterations.
There will be 2 iterations.
Perfect.
When i became 3.
There will be 3 iterations.
And so on.
I'll just turn this off.
Okay.
When i becomes n, j will go from 1 to n.
And there will be n iterations.
There will be n iterations.
There will be n iterations.
## [75:00]
Now to find the final answer.
Just add the values in the last column.
So this is 1 plus 2 plus 3.
So on till n.
This will be equal to n into n plus 1 by 2.
As I said, please remember this formula.
This will be used at a lot of places.
So please remember it.
This will be n into n plus 1 by 2.
So please remember it.
This will be n into n plus 1 by 2.
So please remember it.
This will be n into n plus 1 by 2.
So is everyone clear till this point?
Is everyone clear till this point?
Yes.
Okay.
Okay.
Good.
So now let's go.
Now to find the final answer.
Now to find the final answer.
Just add the values in the last column.
So this is 1 plus 2 plus 3.
So on till n.
This will be equal to n into n plus 1 by 2.
As I said, please remember this formula.
This will be n into n plus 1 by 2.
## [75:30]
Okay.
So is everyone clear till this point?
Is everyone clear till this point?
Yes.
Okay.
Okay.
Good.
So now let's go.
Do one thing.
Let's do one thing.
Imagine you have two people.
There is Tanmay Bhatt.
There is Mr. Beast.
They have two ideas, right?
Let's say they are trying to solve a very simple problem.
Like they have to sort an array.
They want to sort an array.
They want to sort an array.
They want to sort an array.
They have two ideas.
Let's say Tanmay Bhatt has some idea 1.
To sort the array.
Mr. Beast has some idea 2.
To sort the array.
Okay.
Now I give them the same input.
I give them the same array to sort.
## [76:00]
Let's say Tanmay Bhatt has some idea 1.
To sort the array.
Mr. Beast has some idea 2.
To sort the array.
Okay.
Now I give them the same input.
I give them the same array to sort.
Let's say Tanmay's code took around 12 seconds.
Okay.
And Mr. Beast's code took around 10 seconds.
So can you tell me whose code was better?
Whose idea was better?
Is it Tanmay or is it Mr. Beast?
Mr. Beast?
Because here 80 seconds less time.
Tanmay's code took 12 seconds.
Whereas his code took just 10 seconds.
So this must be better.
This must be better.
But guys what if I tell you Tanmay was using the very first version of Windows XP.
Right.
Whereas Mr. Beast was using the latest Mac OS.
So can you tell me whose code was better?
Whose idea was better?
Is it Tanmay or is it Mr. Beast?
Mr. Beast?
Because here 80 seconds less time.
Tanmay's code took 12 seconds.
Whereas his code took just 10 seconds.
So this must be better.
## [76:30]
This must be better.
But guys what if I tell you Tanmay was using the very first version of Windows XP.
Right.
Whereas Mr. Beast was using the latest Mac OS.
So don't you think it's unfair with Tanmay.
That code might get little slow on Windows XP.
It's not updated.
Yes.
So to make it a fair game.
So what I did was.
## [77:00]
We gave this same laptop.
The same.
We give them the same laptop.
Same Mac OS to Tanmay.
And we saw.
Now his code is only taking 8 seconds.
His code is just taking 8 seconds.
Now can we say.
Now can we say.
So he's the.
It's a better idea.
Can we say that.
It takes 8 seconds.
It just takes 10 seconds.
Can I both say.
No.
We cannot say.
Why.
What if I tell you.
Tanmay has written the code in Rust.
## [77:30]
That is super fast.
Right.
Whereas.
Mr. Beast.
Was using Java.
That is quite slow as compared to Rust.
Okay.
To make it a fair game for both of them.
What I did.
I said.
Beast.
You convert your code to Rust.
And then let's see who wins.
Okay.
Then we saw massive improvement.
Now code is just taking 6 seconds.
Then we shifted it to Rust.
Now can we say.
Is Beast the winner.
Because his code is taking less time.
Can I both say.
Yes or no.
Again maybe no.
Why.
Because let's say.
## [78:00]
Mr. Beast is sitting around.
Let's say.
Mount Everest.
Yes or no? Again, maybe no. Why? Because let's say Mr. Beast is sitting around, let's say Mount Everest. And Tanmay is somewhere close to a volcano. So because of a lot of heat, the machine may not perform at its best. Right? So we need to provide a similar environment to both of them. Let's say we brought Tanmay to Mount Everest as well. Now his code is also taking 6 seconds.
## [78:30]
Now can you guys see that this execution time, then comparing these execution times can be very misleading to figure out which idea is better. Yes?
So this execution time is not a good parameter. I can say this execution time
is not a good parameter.
## [79:00]
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
## [79:30]
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
## [80:00]
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
## [80:30]
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
## [81:00]
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
## [81:30]
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
## [82:00]
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
## [82:30]
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
## [83:00]
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
## [83:30]
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
## [84:00]
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
## [84:30]
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
## [85:00]
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
## [85:30]
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
## [86:00]
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
## [86:30]
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
## [87:00]
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
So this execution time is not a good parameter.
Thank you.
