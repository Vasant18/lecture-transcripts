# DSA-12 - DSA-Interview-Problems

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
So, today, we will be starting, we won't be doing any new topic today.
We will be doing some interview problems.
These are some random problems, not based on a single topic.
So, this will test your understanding that are you able to think of solutions randomly.
Yes.
Because we have solved a lot of topic-based problems, today's class will test that are
you able to solve random problems or not.
All right.
Is everyone ready?
Let's start with the first problem.
Give me a yes if you're ready.
Yes.
Let's start with our first problem.
First problem, guys, is very, very simple.
We are given an array which contains only zeros and ones.
Okay?
Our array means zeros and ones here.
## [03:00]
And we have to sort that array.
For example, if the array is 1, 0, 0, 1, 1, 0, 0, 0, then our resultant, the answer would
be, after sorting, this should become, how many zeros we have?
We have 1, 2, 3, 4, 5, 1, 2, 3, 4, 5, and 3 ones.
So, this should be the answer after sorting the array.
Right?
So, the number of elements can be till 10 to the power 6 and a of i can only be 0 or 1.
Right?
Okay.
Guys, so how will you solve this problem?
If I give you this, what will you do?
## [03:30]
Yes, the first approach that you can think is, you can count how many zeros are there
and how many ones are there.
So, in this we have 5 zeros and we have 3 ones.
Right?
Then, you will put, you will put 5 zeros here and 3 ones here.
Yes.
That's what you will do.
So, let's say we have to complete this function.
Void sort 0, 1.
We will receive an array here along with the number of elements.
See?
So, first of all, can you count all zeros, count all ones and then put all zeros in the front
## [04:00]
and then put all ones at the end.
Yes.
Yes, this will cause 2n that we will be traversing over the array 2 times.
Yes or no?
Yes.
So, I will quickly write the code for this.
We will create one count for 0.
Count of 0 is 0 initially.
Count of 1 will be 0.
Yes.
We traverse the array for i equal to 0, i less than n, i plus plus.
We say, if a of i is 0, we do count of 0 plus plus.
## [04:30]
Otherwise, we do count of 1 plus plus.
Perfect.
Because we have zeros and ones only in the array.
Yes.
See?
After this, what we can do?
We can put all zeros in the beginning and all ones at the end.
Yes.
Okay.
Yes.
How will you write the code for this?
How will you put first all these zeros in the beginning and then all the ones?
What we can do here?
Let's say, after writing this loop, count of 0 will come out to be 5 and then count of
## [05:00]
1 would come out to be 3.
Yes.
In place sort.
Achai, you will do this.
Okay.
While count 0, yes.
While count 1, you can do that.
Right?
Yes.
We can do that.
Let's maintain a pointer.
Let's say, a pointer initially at 0.
So, pointer will be at this place, 0.
Right?
We'll say, while we have zeros, so we can say, while count of 0, minus, minus, you can
put a of PTR should be equal to 0 and do PTR plus plus.
## [05:30]
And same loop you can have for ones as well.
While count of 1, minus, minus, you can do a of PTR equal to 1 and do PTR plus plus.
I hope this code makes sense to everyone.
I hope this code makes sense to everyone.
That first you count it and put all zeros at the end, then put all ones at the end.
Yes.
Okay.
Yes.
In this approach, this approach is perfectly fine.
But can you tell me how many times we have traversed the array?
How many passes we have done on the single array?
Twice, two times, right?
First, we have counted how many zeros, how many ones we had.
## [06:00]
Then we put zeros here, then we put ones here, right?
So, there are two passes.
This will be, time would be order of 2 into n.
That is same as order n only, right?
And what about space, guys?
How much space we have used?
How much space we have used?
We have just used order one space.
No extra space has been used.
All right.
Okay.
But, guys, the interviewer will not be happy with this approach.
They would want you to do this problem in a single pass.
We have done two passes to sort this.
We have done two passes.
This is a two pass solution.
This is a two pass solution.
## [06:30]
Now, how we can do this in a single pass?
How we can do this in a single pass?
Now, that is the problem statement.
Yes, correct.
We can use the two pointer approach.
We can use the two pointer approach.
How does that work?
Let's say we create one pointer at the beginning.
Let's call it L.
Let's create one pointer here at the end.
That is R.
Now, we know that if we want to sort an arrays of zeros and ones, what should happen, guys,
at the end?
All zeros should come in the beginning.
And then all ones should come at the end.
Yes, at front, we should have zeros.
## [07:00]
And at the end, we should have ones.
Correct.
So, let's try to see how we can sort this array.
So, we are on this pointer.
Let's say we are traversing this L pointer.
We see a one here.
Guys, where this one should go?
We know if we want to sort an array of zeros and ones, this one should go to end.
One should be present at the end.
So, what do we do?
We swap.
We swap these two elements.
Zero comes here.
One goes there.
Can we say after the swap, this element is now sorted?
This element is sorted and we can do R minus minus.
Yes.
## [07:30]
Don't worry, we'll see that as well.
Now, at L, we have zero, right?
So, starting with a zero, you want to see?
That's what we want.
Yes.
So, we can say it is also sorted.
We can safely do L plus plus.
Okay.
Now, at L, what do we have?
We already have a zero.
So, kya kane?
It is already sorted.
We can just move forward.
Okay.
Again, at the front, we have zero.
Awesome.
It is already sorted.
Just move forward.
Okay.
Now, we have one at the front.
Okay.
Should we have one at the front?
No.
One should be at the end.
## [08:00]
So, let's swap these two.
Let's send this one at the back.
So, zero comes here.
One goes there.
Now, because we have sent this one at the end.
Now, this is also sorted.
And we can do R minus minus.
Yes.
Now, at this L, we have a zero.
Awesome.
It is already sorted.
Let's move forward.
Now, at this place, we have one.
At the front, we have one.
We should send it at the back.
So, let's swap it.
So, zero comes here.
One goes there.
We can now say, this one is now sorted.
One is now sorted.
We do R minus minus.
We reach here.
Yes.
Now, we just have a zero.
## [08:30]
So, it is already sorted.
Great.
Just do L plus plus.
And the work is done.
And the work is done.
Are you guys getting this approach?
That how the array got sorted by this approach?
What we are saying?
What we are saying?
That zeros should belong at the front.
And all ones should belong at the last.
Let's see a small example.
That will cover all your edge gases.
Let's say we have a zero here.
One, one, one.
Zero.
## [09:00]
Zero, zero.
One, zero, one.
Okay.
Let's do this again.
So, L will be here at the beginning.
R will be here.
Okay.
Right.
Now, we see we have a zero here.
Yes.
So, front pe zero ya na thi hai.
Perfect.
So, it is sorted.
Let's move forward.
Now, guys.
At the front, we have one.
At the front, we have one.
Yes.
Where this should go?
This should go at the back.
This should go at the back.
Yes.
So, what do we do?
We swap last.
We swap this L with this R.
Okay.
Hamni one ko one se swap kat diya.
Is this any beneficial?
Is there any benefit of this?
## [09:30]
Yes.
Now, we have manually sent this one at the back.
That means this element is sorted.
And we can do R minus minus.
Yes.
Great.
Now, we are still at this place.
We have one.
Okay.
So, where this one should go?
Where this one should go?
This should go at the back.
So, we send this one at the back.
Zero comes here.
Now, because we have sent a one at the back.
So, we can say this element is sorted now.
We can do R minus minus.
Yes.
Okay.
Now, at the front we have zero.
Amazing.
Amazing.
It is sorted.
We can move forward.
## [10:00]
We can move forward.
Now, we have a one here.
Okay.
So, we should send this one manually at the end.
So, we send this one here.
The back one comes here.
We can say now this one is sorted.
And we can do R minus.
R.
Great.
Now, at the front we have one.
So, one should go at the end.
So, let us send this one at the end.
Zero comes here.
We can say because we sent that one at the end.
Now, at the front we have zero.
Amazing.
We wanted zero only.
It is sorted.
Let us do R plus plus or L plus plus.
## [10:30]
Great.
Now, at the front we have one.
Okay.
It should go at the end.
We send this one at the end.
The zero comes here.
We can say now this one is sorted.
And do R minus minus.
Great.
Now, at the front we have zero.
Amazing.
It is sorted.
Now, do L plus plus.
Now, at L we have zero.
Amazing.
It is already sorted.
Let us do L plus plus and we are done.
Yes.
Now, this logic makes sense to everyone.
Right.
How we are able to sort this array.
How this is working.
Yes.
So, if we have to code this.
Code is very, very simple.
## [11:00]
What we can do?
We can say L will start from index zero.
R will start from the last index that is N minus one.
Right.
We can have a while loop.
Guys, what condition we should write here in this while loop.
Until when this while loop should run.
Yes.
This should be while L is less than equal to R.
Right.
Until these pointers cross each other.
Yes.
Okay.
We can say if at the front.
If at the front we have zero already.
Awesome.
It is already sorted.
Just do L plus plus.
L plus plus.
Correct.
## [11:30]
Now, if we have a one here.
If we have a one at the beginning.
What we should do?
Send it at the end.
Just swap it.
Just swap it with A of R.
And at this moment guys.
Will we do L plus plus?
Will we do L plus plus here?
No.
We will just do R minus minus here.
Saying.
Is this code clear to everyone?
Is everyone clear with this logic?
Yes.
This will keep things very very simple.
## [12:00]
And we are able to sort this array in a single pass.
Yes.
This is again order of N only.
Space is also order of 1.
But the great thing is it is a single pass solution.
It is a single pass solution.
Okay.
So even in an interview.
Do not directly tell the interviewer this approach.
How you should start?
You should say.
We have to sort arrays of zeros and ones.
Okay.
So first simplest thing can be brute force can be that.
You can use the inbuilt sort function.
You can use arrays dot sort.
And pass this array into this.
Yes.
This will take N log in time.
Then you can say.
## [12:30]
Because we just have zeros and ones.
So what we can do.
We can just first of all count how many zeros are there.
And how many ones are there.
We can put zeros here.
Ones here.
Yes.
This is like counting.
Counting sort kind of stuff.
Yes.
This will be order N.
But two passes.
Two passes.
Right.
Then come to this.
Two-pointer approach.
Saying.
We can maintain two pointers.
Right.
Saying.
All zeros should come at the front.
All ones should come at the end.
So whenever we see a zero.
We will just do L++.
If we see a one.
We send it at the back.
Saying.
That is sorted into R minus minus.
And continue the process.
Yes.
## [13:00]
I hope everyone is clear to this point.
Very easy code.
Right.
Yes.
Amazing.
Now.
If I ask you.
The same question.
If I ask you.
The same question.
But I also add one more value.
That is two.
What if we were given a two also.
Now we have to sort an array.
Where we can have zero, ones and twos.
Zeroes, ones and twos.
Right.
So exactly.
Same constraints.
These same constraints.
## [13:30]
But the value can now be till two also.
Right.
Yes.
Everyone knows this national flag.
Okay.
You're saying this national flag.
But let's say the interviews has just asked you this problem.
That how you will sort an array of zeros, ones and twos.
First approach can be.
That you can use the inbuilt sort function.
Yes.
That will be n log in.
Second approach can be.
That you can use the similar counting sort method.
You can use this method again.
Yes.
You can just put let's say else if.
If a of i is one.
Increase one.
Else increase the count of two.
And then put all zeros in the beginning.
## [14:00]
Then put all ones.
Then put all twos.
Right.
But that will again be two into n.
That will again be two into n.
Yes.
Okay.
Now let's try to think.
Can we solve this in a single pass?
Can we solve this in a single pass?
Okay.
Let's see.
Okay.
Let's see.
Okay.
Let's see we have to sort this i.
Sort this i.
Right.
So if we're saying use.
Dutch flag question.
## [14:30]
Dutch flag question.
So what is this flag?
What does this flag say guys?
How we will start?
What is the intuition behind this?
Even if you have not heard of Dutch national flag.
This.
These three words.
Can you still solve this?
What is the intuition?
Okay.
Yes.
We have to sort an i.
That only contains zeros, ones and twos.
Achcha.
Because zeros, ones and twos.
Can we say?
It will always something like this.
All zeros will come here.
Then all ones will come in the middle.
Then all twos will come at the end.
Right.
## [15:00]
Yes.
So.
Agar hamei zero malta hai.
We should keep this zero at the front.
If we get a two.
We should send it at the end.
Achcha.
What if we get a one?
One melega tou kya garehi guys?
Yes.
So we just maintain three pointers of area.
Yes.
That's good.
That's good.
Break error into four parts.
Three ka bhi ka mo jayega?
Okay.
Got it.
Got it.
Three, four parts.
Two pointer.
Okay.
Okay.
Do nothing at one.
All right.
Let's try to figure it out.
How this will work.
Okay.
So.
We will have let's say one L pointer here.
## [15:30]
We will have one R pointer here.
Okay.
Guys, two pointers mein kaam ho jayega.
Or do we need one more pointer?
What do you think?
Will two pointers this time would be enough?
We will need one more.
We will need one more.
Let's see what issue will happen if we just take two pointers.
Okay.
Guys, we start with let's say the zero.
At the front, we want a zero only.
That is perfect.
Great.
So we see this is sorted.
And let's do L plus plus.
Right.
Okay.
Guys, now we see a one here.
## [16:00]
Now how to handle this one?
Is one ke lihe kya gara hi?
We know if we get a zero.
Send it at the front.
If we get a two.
Okay.
Inversion kato.
Agar one milta hai.
Toh kya gara hi?
There can be a problem, right?
Let's say we assume ki just move forward.
Isko here rakhirane do.
Aage badao directly.
But if you directly move forward.
You will find a two here.
Cheek hai.
Achha two mila.
Toh kya gara hi?
Send it at the end.
Now one comes here.
Two goes at the end.
You see achha now two is sorted.
Do R minus minus.
Great.
Now you see a one here.
One ke lihe kya gara hi.
Let's say we do nothing.
Let's do L plus plus.
## [16:30]
Okay.
We see a two.
Okay.
Send it at the end.
So two goes there.
Zero comes here.
Now this two is sorted.
Do R minus minus.
Great.
Now comes the problem.
Now comes the problem.
Guys we see a zero here.
We see a zero here.
Ideally where this zero should go?
This zero should go after this zero at the front.
Yes.
But we have not maintained one more pointer.
We don't know where to send this zero.
Because we are just having these two pointers.
That means.
That means we need one more pointer.
We need one more pointer.
## [17:00]
Great.
So let's create that pointer.
Let's create that pointer.
Okay.
Because what I will do is.
I have already two pointers.
L and R.
Okay.
Let's maintain one more pointer.
That will help us iterate over the array.
Okay.
Over the array.
Okay.
Let's see.
We have a zero here.
Zero should belong in the front only.
Amazing.
So it is already sorted.
Let's do.
Move I forward.
Let's move L forward as well.
Cheeky.
Now we see a one here.
We see a one here.
Now what we should do?
Just move forward.
We can't do anything about one.
## [17:30]
So let's move forward from here.
Okay.
Now we see a two here.
We see a two here.
So where this two should go?
This should go at the end.
So one comes here.
Two goes there.
Now we say this two is sorted.
Just do R minus minus.
Great.
Okay.
Now we got a one here.
We got a one here.
We can't do anything about one.
Just move forward.
Great.
Now we see a two here.
Guys where this two should go?
At the end.
At the end.
So two goes there.
Zero comes here.
We say.
This two is now sorted.
We can do R minus minus.
R minus minus.
Yes.
Now comes the interesting part.
## [18:00]
Now comes the interesting part.
We see a zero here.
We see a zero here.
Right.
Yes.
Where this zero should go now?
Where this zero should go?
This should go at the front.
At the front.
Front.
We have a L pointer.
That keeps a track of the front.
So we send this zero at the front.
One comes here.
And we say this part is also sorted.
That means you can do L plus plus.
L plus plus.
Great.
I'll just change the color of this.
I pointer.
Let's make it.
Okay.
Great.
Okay.
Now add this I.
We have one.
So we can't do anything about one.
Just move forward.
## [18:30]
Just move forward.
Now we see a two here.
Guys.
What should happen with two?
What should happen with two?
Send it at the end.
Send it at the end.
So we send this two at the end.
The backs twos come here.
We say that two is now sorted.
And do R minus minus.
Great.
Now here again we have two.
So two ka jana si, two jana si end per.
So we send this two at the end.
The backs twos come here.
We say this two is now sorted.
And do R minus minus.
Again we got a two here.
So two should go at the end.
Great.
So let's two.
Let's send two at the end.
One comes here.
Because we send this two manually at the end.
## [19:00]
We can say this two is now sorted.
And do R minus.
Great.
Now again we got a one here.
We can't do anything about one.
So just move forward.
Now we are on this zero.
Guys.
Now where this zero should go?
Where this zero should go?
This should go at the front.
At this L.
So we send this zero here.
One comes here.
We can say this zero is now sorted.
We can do L.
Great.
Now at this I we have one.
We can't do anything about this I.
Let's move forward.
We reach here.
Now at this point we have zero.
## [19:30]
So where zero should go?
At the beginning.
At this L.
So zero goes there.
One comes here.
We can say that zero is now sorted.
Because we sent it manually.
And let's do L plus plus.
At I we have one.
We can't do anything about one.
At I again we have one.
We can't do anything about it.
Now this pointer is crossing.
That means the process is completed.
So we have sorted all zeros in the beginning.
We have put all twos at the end.
So remaining part will be ones only.
And the array will be sorted.
And the array will be sorted.
Yes.
Did everyone understand this logic?
How this logic is working?
## [20:00]
Okay.
Yes.
So I'll write some code for this.
And do a quick dry run on a small example after this.
Okay.
Okay.
So now we will maintain three pointers.
L will be initially at zero.
R will be at N minus one.
Yes.
And one I that is zero.
Right.
That will be used to iterate over the array.
Okay.
All right.
Yes.
We can write a while loop.
Guys.
What condition will come in this while loop?
What condition will come in this while loop?
Jahan kya na chayi?
Yes.
It should be I less than equal to this R.
## [20:30]
Okay.
Okay.
We say if A of I.
If A of I is zero.
Guys.
What we should do in this case?
If it is zero.
If it is zero.
We have to send it at the front.
Send it at the front.
So.
You swap.
A of I.
With A of L.
And you do I plus plus.
And you do.
Sorry.
And you do L plus plus.
## [21:00]
Okay.
Guys.
Will we also do I plus plus here?
What do you think?
Should we also do I plus plus here?
Yes.
We should also do I plus plus here.
I will explain why we should do.
See.
I will explain why we should.
Okay.
Else if.
If A of I is one.
If A of I is one.
We can't do anything about it.
Just do I plus plus.
Okay.
Why we have done I plus plus here?
I will explain it.
Just give me a minute.
See.
Okay.
This will be explained.
Don't worry.
Why we have done this.
Okay.
## [21:30]
This will be explained.
Don't worry.
But apart from this.
Is this part fine?
That we swap it with the front and do L plus plus.
Yes.
If it is one.
Just do I plus plus.
Right.
Okay.
If it is two.
If it is two.
That means we should send it at the back.
Send it at the back.
That means we should do swap A of I with A of R and do R minus minus.
And do R minus.
Right.
I am not doing I plus plus here.
I am not doing I plus plus here.
Here I am not doing I plus plus here.
## [22:00]
Now I will tell you the exact reasons.
Why we have done this.
Okay.
Now let's see why this code works.
And why we have done I plus plus here and not here.
Okay.
Let's see a better example.
That will justify this code.
So let's say the array is 0, 0, 1, 0, 2, 0, 1, 1, 0.
Okay.
So let's say the L pointer is here.
R is at the end.
## [22:30]
I is here.
I will just use a red color for this.
Okay.
Guys, we see a 0 here.
We see a 0 here.
So what we should do?
What we should do?
Send the 0 at the front.
So swap this A of I with A of L.
Okay.
They are at the same place.
So same element gets swapped with itself.
Okay.
We can say it is sorted.
And do L plus plus and I plus plus.
Guys, now the important point is.
Why we have done I plus plus here.
If I would stay at this place only.
## [23:00]
Yes or no?
If we do not do I plus plus,
it will not be required.
And we will get stuck in an infinite loop.
Yes or no?
If we don't do I plus plus here,
we will get stuck at this point only.
We say it is 0.
Achcha.
Swap it with the front.
And just do L plus plus.
So we should do I plus plus also here.
Okay.
Great.
So we have done this.
Now again, we see a 0 here.
Okay.
Great.
So again swap it with itself.
## [23:30]
L only.
And increment both of them.
And increment both of them.
Great.
Now we see a 1 here at this I.
We can't do anything about 1.
Just do I plus plus.
Just do I plus plus.
Now we see a 0 here.
Now we see a 0 here.
So what we should do?
Send this 0 at the front.
So swap these two values.
0 goes there.
1 comes here.
And we say this 0 is sorted.
Do L plus plus.
And at the same time do I plus plus also.
Yes.
Is this part fine?
## [24:00]
That we send this 0 there.
1 comes here.
Right.
And we do L plus plus along with I plus plus.
Yaan bhi sehi bak kar rahe.
Right.
Then we have a 2 here.
Then we have a 2 here.
Right.
So this 2 should go at the end.
So 2 goes there.
0 comes here.
We can say this 2 is now sorted and do R minus minus.
Yes.
Guys.
If you see I have not done I plus plus here.
Because if we have done I plus plus, this 0 would have been skipped.
This 0 would have been skipped.
Iskom yaan dalna bhu jate.
Right.
So when we send 2 at the back, we should not do I plus plus.
We should just do R minus minus.
## [24:30]
Alright.
Now at this I we have 0.
So where this 0 should go?
This 0 should go at the front.
At this point.
So 0 goes there.
1 comes here.
We say 0 is now sorted.
Do L plus plus as well as do I plus plus.
Now at this point again we have 0.
So send it at the front.
So 0 goes there.
And 1 comes here and 0 goes there.
Right.
We say this 0 is now sorted.
Do L plus plus and do I plus plus as well.
I is at this one.
## [25:00]
We can't do anything about this one.
So just move forward.
We have one here.
We can't do anything about it.
Just move forward.
Now the array is sorted.
Now the array is sorted.
Okay.
Great.
Is everyone able to understand the logic behind this algorithm?
It is famously known as the Dutch National Flat algorithm.
DNF algorithm.
The important part here is that we have to do I plus plus in the 0 scale.
But not here.
But not here.
Okay.
## [25:30]
Yes.
So it feels like a hack.
So that's why we are doing interview problems.
Because if you have not done this idea before, thinking this in an interview is super difficult.
Yes.
What if 0, 1, 2, 3?
You won't get 0, 1, 2, 3.
Do not worry.
This would be sufficient.
Because there will be too many conditions in that case.
If the interviewer has made up their mind that they want to reject you, then they could ask you.
They may ask you 0, 1, 2, 3, 4, 5 as well.
Yeah.
So do not worry.
Till this point it should be enough.
Okay.
## [26:00]
Like is everyone there with an important point like why we have done I plus plus here and why we have not done it here.
Yes.
The reasoning behind it is, I'll write it here.
That will make sense.
That the element.
The element that comes from the back.
The element that comes from the back after swapping.
It can be anything.
0, 1, and 2.
Yes.
It can be anything.
But can you tell me the element, the element that comes from the front will be 1 only.
## [26:30]
Will be 1 only.
Right.
So we can skip it.
So we can skip it.
Either it will be 1 or we are at the same space.
Or L is already equal to I.
There can be two cases.
Both of them will be handled by this L plus plus, this I plus plus.
Yes.
So the only thing people forget is this I plus plus here.
The remaining part is super simple.
Right.
Just take care of this and you are good to go.
All right guys.
Shall we move forward?
We have done a couple of problems.
Yes.
Great.
So these two patterns, very important to remember.
They are asked very, very frequently.
## [27:00]
All right.
Let's move to the next set of problems.
Next thing we have to solve is the famous Keden's algorithm.
Many people were already asking for this in previous classes.
That is the maximum subarray sum.
Whereas the question says that we are given an array.
Let's say the array is 1, 2, 3, 1, 6.
1, 7.
And we have to find the subarray with maximum sum.
Can you tell me what will be the answer for this array?
What is the best subarray that we should choose here in this case?
## [27:30]
Which will give us the maximum sum.
All of them.
Right.
The best is that you choose all of them.
The entire subarray.
Why?
Because it is positive.
Right.
So in this case, the answer is 1 plus 2 plus 3 plus 1 plus 7.
This will come out to be how much?
7 plus 3 is 10.
And we have 5.
Right.
Sorry, 4.
So this should be 14.
14.
Right.
So 14 is the answer for this.
Great.
Let's see one more example.
Guys, what if all elements are negative?
In this case, what is the best subarray that we should choose to achieve the largest sum or
## [28:00]
the maximum sum?
Yes.
We should take only this minus 1.
Only this part will give us the best answer.
Because if we try to make our subarray larger, it will reduce our sum.
It will reduce the sum.
Right.
In the first case, take the entire subarray.
Take the entire array.
And when we have all negatives, only take the minimum element.
Great.
So positives are all good.
Guys, what if we have a mix of both?
Let's say we have 1, 7, 10, minus 9, 5, minus 100, 7, 8.
## [28:30]
Let's make it minus 1 as well.
And 9.
Boom.
Guys, how we can solve for this?
First of all, can you tell me what is the best sum we can achieve in this case?
Is this 7, 8, 9 the best answer?
What do you think?
Yes.
I think in this case, this should be the best answer.
7, 8, 9.
Right.
So, does that mean we should only take all the positives?
## [29:00]
Will only positives give us the best answer?
Okay.
Let's see one more case.
Say we have minus 1, 7, 10.
Or guys, can we have a better answer than this?
Is this the best answer?
Think upon this.
Ach, this is the best answer.
Yeah.
So, what we'll do is, let's say we have minus 1, 7, 10, minus 9, 15, minus 100, 7, 8, and 9.
Let's make it 25 maybe.
## [29:30]
Okay.
So, in this case, what is the best summary that we can take?
I've made this 25.
I've made this 25.
I think this time, the best answer is this.
Okay.
Because if we take this summary, the sum would be 7 plus 8 plus 9.
That is 15 plus 9.
That is 24.
Okay.
But if we take this, we will get 17 plus 25 minus 9.
This surely looks more than 24.
## [30:00]
Yes.
This is 16.
Right.
This will be 33.
This will have a sum of 33.
This is better than this 24.
Right.
That means we can have, in the answer, the best summary can be a mix also of positives and negatives.
Yes.
Right.
So, the positive idea, only positive idea is not good enough.
Right.
We can have both.
Sure.
Now, I hope everyone understands the problem statement.
Now, if you have to solve this in a brute force way, can everyone solve this in N square time?
Can everyone solve this in order N square time?
## [30:30]
Yes.
Yes.
What will you do in N square?
Yes.
Can we do carry forward?
Can we use the carry forward technique?
Right.
We can simply write two nested loops for L equal to 0, L less than N, L plus plus.
Let's create a sum equal to 0 variable.
Then, your second loop starts from L, R less than N, R plus plus.
Guys, what do we write here?
What do we write here?
Sum plus equal to how much?
Yes.
It will be A of R.
And we say, our answer is equal to max of answer comma sum.
## [31:00]
That's it.
We can have answer set to negative infinity at the beginning.
And at the end, we can print this last.
I hope everyone knows about this technique.
We have done this in previous classes.
Right.
This will work in N square time.
And how much space is being used here?
This works in order to one space.
Order to one space.
But if the constraints are really big, if the constraints are like this, 10 to the power
6 and A of I can be till 10 to the power 9 to negative 10 to the power 9.
## [31:30]
Yes.
Will this approach work?
Will this give you accepted?
What do you think?
This will give us a TLE.
This will give us a time limit executed.
A time limit executed.
Yes.
So, now we have to optimize it.
Now we have to optimize it.
Okay.
Let's see how we can optimize it.
Okay.
Let's look at another example.
Let's try to figure out how we can solve it from there.
Say we have 7, 8, minus 50, 10, 2, 3, minus 7, 15.
## [32:00]
Let's say 3.
Okay.
Okay.
Guys, can you tell me what is the best sub array we can get here?
Which sub array will give us the best sum?
15, 3.
So, this will give us 18.
Okay.
Any other candidate?
Do we have any other candidate?
10, 2, 3.
Okay.
This gives you how much?
5.
This is 15.
Okay.
15 we have.
We have 18.
Guys, what if we combine both of them?
15, minus 7, plus 18.
This will give us, this will be 8, plus 18, 26.
## [32:30]
Right?
So, again, we have a mix of both.
Yes.
I think this test case will help us figure out an idea that can help us solve this problem
in a better way.
Okay.
Okay.
Let's do one thing.
Let's do one thing.
We know we should start our sub array.
Let's start our journey from here.
Let's say our eye pointer is here.
Okay.
So, we have a positive element.
We have a positive element.
Let's take it.
Let's take it.
So, till now, this is the best sub array that we can form.
That is 7.
Right?
Then, let's go to the next element.
## [33:00]
Hmm.
Okay.
Again, we get a positive element.
Right?
So, it makes sense that we should extend this.
Yes.
That's great.
Now, we are at this negative 15.
Okay.
If you see here, on the previous part, we are getting plus 15.
So, that's a good thing.
That's a good thing.
Let's just extend this.
Let's just extend this.
But, guys, as soon as we extend this, what is the new sum?
Initially, sum at this point was 7.
This point, sum became 15.
This point, this became minus 35.
## [33:30]
This became minus 35.
Yes?
Let's say we reach here.
Now, the sum that we are getting from behind is negative 35.
Right?
Yes.
Now, tell me one thing.
Is it beneficial to carry this minus 35 along with the forward part?
Or it is better that we start a new sub array from here?
What makes more sense?
Should we start a new sub array or continue the existing one?
A new sub array, right?
Because it is negative.
Start a new sub array.
So, we drop this.
This is now not a good sub array.
Let's start from here.
Because that one gave us a negative answer.
Let's start from here.
## [34:00]
Let's start from here.
Okay.
10.
Amazing.
Sum is 10.
Great.
Now, we move forward.
Guys, now we are on this too.
We can either do two things.
Either we can extend this sub array or we can start a new sub array from this too.
Guys, what makes more sense?
Should we extend this or start a new sub array?
Extend.
Extend why?
Because we are getting some positive value from behind.
That is a good thing.
So, let's extend this.
Sum becomes 12.
And let's move forward.
Again, we have two options here.
## [34:30]
Either we can extend this or start a new sub array from here.
What makes more sense?
Again, extend because we are getting a positive value from behind.
Amazing.
So, sum becomes 15.
Great.
Okay.
Now, we are on this negative 7.
Right.
As we have seen, negatives can also be there in the answer.
So, it doesn't make sense to directly save this.
We should try to see.
Achcha.
Should we start a new sub array from here or should we extend this?
Guys, again, what makes more sense here?
Extend.
Right.
Because we are getting something positive from behind.
That can help us get a better sub array eventually.
Now, the sum dropped.
## [35:00]
The sum dropped to it.
But still it is positive.
It can help achieve a better sum at the end.
So, we reach here.
We reach here.
Again.
Guys, you are at 15.
You are at 15.
Right.
Again, we are getting something positive from behind.
So, it makes sense to extend this.
Again, extend this.
Sum becomes 23.
Great.
Let's move forward.
Again, we have two choices.
Extend this or start a new sub array.
So, it makes sense to extend this.
Sum becomes 26.
And our process gets.
Okay.
## [35:30]
So, guys, are you getting somewhat idea that how we are trying to solve this?
Let's see.
One more example that will make things crystal clear for you.
Okay.
Let's say we have 7, 8, minus 100, 8, 9, 20, 50, minus 500, 60.
Let's make it 160 maybe.
Minus 70 and 50.
Okay.
Right.
First of all, guess.
Can you find what is the best sub array in this case?
What is the best sub array in this case?
## [36:00]
Is it this one?
Or we have something better than this?
This is the best one.
This is the best one to me.
Last three elements.
Okay.
Now, let's see how we will achieve this.
Let's maintain, first of all, a sum equal to 0 variable.
One more answer variable.
That is initially negative infinity.
Because we want to find maximum, so let's keep it negative infinity at the end.
At the beginning.
So, we start our journey from here.
We have 7.
It is the first element itself.
So, we take this.
We take this.
Right.
Is it better than the answer?
Yes.
## [36:30]
Update this.
We have taken this part till now.
Let's move forward.
Now, this 8 has two choices.
Either extend the existing sub array or start a new one.
Guys, what makes sense?
Extend kare yan apar.
Yes, new sub array start kare.
Extend, right?
Because we are getting something positive from behind.
Extend this.
Abhishek says new sub array.
Abhishek, no.
Think.
Is only 8 better or 7 is better?
What is better?
7 is better, right?
It makes sense to extend this.
So, sum becomes 15.
Is it better than the answer?
## [37:00]
Yes.
Update your answer to 15.
All right.
Now, we are on this big negative value.
That is negative 100.
Again, guys, we have two choices.
Extend this or start a new sub array from this minus 100.
What makes sense, guys?
In which case we get a better answer?
In extending.
Because we are getting something positive from behind.
Agar is from Akila.
Negative 100.
This will be negative 100.
But if we take the entire thing,
this will be something more than negative 100.
Yes or no?
At this point, I am saying.
Not here.
I am only saying till this point.
So, we are getting something positive from behind.
## [37:30]
So, let's include this in this sub array only.
So, this sum now drops to negative 85.
Is it better than the answer?
No.
So, we don't update the answer.
Let's move forward.
Now comes the interesting part.
Now comes the interesting part.
We are on this 8.
Again, we have two choices.
Either you extend the current sub array
or you start a new one from here.
Now, guys, what we should do?
We should start a new one from here.
Why?
Because,
that is giving us a negative value.
Negative value.
## [38:00]
That decreases our overall answer.
So, it is better
that we don't include anything from the past
and start a new sub array from here.
So, we drop this entirely.
We reset our sum to 0.
Now, we are on this 8.
It is 8.
Now, sum becomes 8.
Sum becomes 8.
Is it better than the answer?
No.
No worries.
Let's move forward.
Now, we are on this 9.
So, guys, what we should do here?
Extend this or make a new one.
Extend.
It becomes 17.
Great.
Is it better than the answer?
Yes, it is.
So, update your answer and move forward.
## [38:30]
Now, we are on this 20.
Guys, what to do here?
We have a positive sum.
So, extend this.
Extend this.
Sum becomes 37.
Better than the answer?
Yes.
Update your answer as well.
Let's close it further.
We get a 50.
We get a 50.
Great.
Extend this.
Because we are getting something positive from behind.
Sum becomes 87.
Answer also becomes 87.
Right.
Okay.
Now.
Now, yes.
Again, we are getting something positive from behind.
## [39:00]
So, it makes sense to extend this sum array.
So, let's extend this.
But after extending, this becomes negative 413.
Is it better than the answer?
No.
Okay.
So, let's move forward.
Well, now we reach this 160.
If you see at the sum, this previous sum is giving some negative vibes.
It is bringing a negative sum from behind.
So, what to do here?
Start a new subarray.
Start a new subarray from here.
We say drop the existing one.
Let's reset our sum back to zero.
Let's start subarray from here.
## [39:30]
Sum becomes 160.
Is it better than the answer?
Yes, it is.
Update the answer to 160.
Great.
Now, we are here.
Okay.
Again, guys.
What to do here?
Extend this or start a new one.
We should extend this.
We should extend this.
Because we are getting something positive from behind.
So, extend this.
Sum becomes how much?
Sum becomes 90.
Is it better than the answer?
No, it is not.
So, just move forward.
Now, we are on this 50.
Guys, should we extend it or make a new subarray from here?
## [40:00]
Extend this, right?
Because we are getting something positive from behind.
This positive is 90.
So, we extend this.
The sum becomes 90 plus 50.
That is 140.
Is it better than the answer?
No.
Or maybe let's do one thing.
Let's do one thing.
Instead of 50, guys, let's make it 150.
Okay.
Now, in this case, sum was 90.
As we include this, sum will become,
how much?
260, right?
This will become better than the answer.
240.
Have I done something wrong?
## [40:30]
310.
Oh, my God.
This should be 240, right?
This should be 240.
My God.
This is what happens when you sleep less.
240.
All right.
So, this will be the best subarray in this case.
Like, is the idea making sense to everyone?
That what we are doing here?
At every index, we are having two options.
Either extend the existing subarray or start a new one.
Start a new one.
So, let's try to write the code for this.
Okay.
So, we make two variables.
## [41:00]
Sum equal to zero.
And answer equal to negative infinity at the beginning.
All right.
Let's start our loop from zero.
I less than n, I plus plus.
What we can say?
If we are getting a negative sum from behind.
If we are getting a negative sum from behind.
Whereas in that case, what we should do?
We should reset our sum to zero.
We should reset our sum to zero.
Now, you include the current element in your sum.
And just check if the new sum now is better than the answer.
## [41:30]
That's it.
And print this answer.
That's it.
Yes, we should be saying, what if all are negatives?
Let's see how this code would handle that case also.
Let's say we have this kind of an array.
Let's make this minus 10.
Okay.
So, we start our journey from here.
This is I.
## [42:00]
Sum is initially zero.
Sum is zero right now.
Okay.
Answer is negative infinity.
All right.
Okay.
We see some.
Is some negative?
No, some is not negative.
It is already zero.
No problem.
Include this element in your sub-array.
So, include this negative in the sub-array.
Sum becomes minus 10.
Is this minus 10 better than the answer?
Yes, it is.
Yes, it is.
So, let's update this to negative 10.
Great.
Now, we reach here.
Now, we reach here.
At this minus 2, we have two options.
Either extend this existing sub-array or start a new sub-array from here.
## [42:30]
So, in this case, what makes sense?
What makes sense?
Should we extend or start a new one?
Yes, we should start a new one from here because we are getting a negative sum from behind.
So, we are saying if sum becomes negative, reset it to zero.
So, this sub-array is dropped.
This sub-array is dropped.
Sum becomes again zero.
Now, we include the current element in the sub-array.
Sum becomes negative two.
Is it better than the answer?
Yes, it is.
Update answer to negative two and move forward.
Now, at this minus three, again, we will have two options.
You extend this existing sub-array or you start a new one from here.
## [43:00]
Guys, what makes sense here?
To start a new one.
To start a new one.
Right?
Because we are getting a negative sum from behind.
So, if sum is negative coming from behind, let's reset it to zero.
We will say, now we will start the sub-array from here.
Sum becomes negative three.
Is it better than the answer?
No, it is not.
So, let's move forward.
Again, this minus one will say, should we extend this or make a new one from here?
Guys, what we should do here?
Yes, make a new one.
Why?
Because we are getting a negative sum from behind.
So, we reset our sum to zero.
## [43:30]
This gets removed.
This now gets things loaded.
Sum becomes minus one.
Is it better than the answer?
Yes, it is.
Update our answer to negative one and so on.
I hope, Rishabh, this makes sense.
That how this code is handling this in all negatives case also.
That's why I have kept this answer as negative infinity.
A very common mistake you will see is people keeping this answer as zero in the beginning.
What will happen if you keep zero in the beginning?
So, end the answer, zero right?
Right?
So, it is best that we keep it as negative infinity.
## [44:00]
So, this is int min in C++.
Right?
This is integer dot minimum value in Java.
I think in JS and Python you are really right, negative infinity.
I am not really sure.
Just check with that.
But logic wise, this should be fine.
Okay.
I hope this code is clear to everyone.
Yes, Vassal, very good question.
Sir, what if the question also asks about the sub array with maximum sum in the sum?
Achha, Vassal is saying, sir, sum tam niqal denge, sum tam be sum ha jaya.
But what if we have to actually tack or return the sub array?
That will give us the maximum sum.
## [44:30]
Here comes your understanding.
Here comes your understanding.
See ke?
Now, let's see what's happening.
Let's see what is happening, right?
Let's again take this case.
Now, the question is, the little advanced version of this.
The question is same.
It is maximum sub array sum.
But in this case, we have to print the array as well.
We have to print the sub array as well.
## [45:00]
We have to actually find the sub array as well, right?
So, Abhilash is saying, sir, we can keep two pointers to keep track of sub array.
Yes, yes, Arsh is saying we can take a new auxiliary array.
New auxiliary is not required, actually.
Abhilash, I think your point is correct.
I think we can do that.
Chalo.
I will simply tell you what we should do.
Let's observe together what was happening, what was happening, right?
So, our I was here.
Our I was here, right?
So, we have already created one sum variable.
That was 0 initially.
We created an answer variable that is negative infinity, right?
## [45:30]
Okay.
Guys, how we can keep track of a sub array?
How generally a sub array is defined?
How we can define any sub array?
Sub array is a continuous part of an array, right?
It can be denoted using two integers, L and R, right?
So, we can say,
the L and R points that we have to find.
Guys, if we are successful in finding the L and R points,
that where the sub array starts and where it ends,
I think we are able to find our answer.
Yes?
So, we just need to find these two values,
answer L and answer R,
that where does the sub array starts,
where does it ends?
Chiqui.
## [46:00]
It can have any value in the beginning.
Let's keep it minus or minus or maybe.
You can keep any value here.
Okay.
All right.
Chiqui.
So,
initially, we are here on this 7.
So guys, sum is 0.
Right?
So, either we start a new one or extend,
it is the same thing only.
So, we say,
abhi sub array ho gaya.
Right?
Yes, at this point,
sum becomes 7.
Okay?
Guys, is this 7 better than the answer?
Is it better?
Yes, it is.
So, update your answer to 7.
Guys, at the same point,
should we update these two values also?
Ki abhi takka best sub array ho gaya.
Start it at index 0
## [46:30]
and also end it at index 0 as well.
Right?
Should do these things.
Correct?
Okay.
Let's move this I forward.
Let's move this I forward.
Okay.
Now, we got this 8.
So, should we guys extend this
or make a new one?
We should extend this
because we are getting a positive sum.
So, extend this.
Sum becomes 15.
Is it better than the answer?
Yes, it is.
Update the answer.
At the same time,
when you update the answer,
also update
the starting and ending points
of your sub array.
Right?
Guys, now can you tell me
## [47:00]
ending point kya ho gais ka?
This sub array will have an ending point
at the same index that is I.
Ending point is same as I.
Right?
That is 1.
How do we know
where the sub array started?
How do we know
where the sub array started?
In this case,
we didn't change that.
It is 0 only.
Okay?
It is fine.
I'll tell you.
We have to take one more variable.
I'll tell you when.
Okay?
Let's move forward.
We have negative 50 there.
Right?
So, sum becomes,
sum becomes,
negative 35.
Is it better than the answer?
No, it is not.
Till now sub array is this.
## [47:30]
Till now sub array is this.
Okay?
So, answer is not updated.
We just move forward.
Whereas now,
if you see,
we are getting
a negative sum from behind.
So, what we should do here?
What we should do here?
Should start a new sub array?
Should start a new sub array from here?
So, sum becomes 0.
Sum becomes 0 at this point.
Okay?
Great.
Then we take this.
Sum becomes 10.
Sum becomes 10.
Amazing.
Is it better than the answer?
No, it is not.
So, just move forward.
I will make this 13.
For a better example.
Let's say we reach i.
## [48:00]
Now,
should we guys extend this
or make a new one?
Extend this.
We are getting a positive sum from behind.
Sum becomes 12.
Okay?
Is it better than the answer?
No, it is not.
So, don't do anything.
Let's move forward.
Now,
we are on this 13.
We are getting a positive sum from behind.
So, extend this sub array.
Sum becomes 35.
Or maybe 25.
25.
Okay.
Is this 25 better than the answer?
Yes, it is.
So, update answer to 25.
Yes.
And we can say,
our sub array is surely ending at this point.
## [48:30]
I, that is 5.
All right.
But guys,
how do you find the starting point now?
Is it 0?
Is the starting point 0?
No, it is not 0.
So,
that means,
we should have kept the track of the starting point also.
That at the last time,
last time,
when did we started a new sub array?
Last time,
when did we started a new sub array?
Right?
So,
we need one more variable that is start.
We need one more variable that is start.
That will keep a track,
ki,
ye sub array start khaan par hua.
## [49:00]
Yes.
Right?
So,
that means,
jab past me am yaha par the,
right?
We say,
achcha,
sum negative ho gaya.
All right.
We'll start a new sub array from here.
That means,
you update the start variable.
And this would have been placed
here.
Then you would have reached this i.
Now you can get
the starting point from this variable here.
Does this make sense to everyone?
That we have to maintain this start variable also?
Otherwise,
we'll lose the track.
Ki,
go start number 1.
Yes?
## [49:30]
Correct.
Now,
if now we have to make changes in our code,
let's see what changes we have to make.
Let's see what changes we have to make.
We have to make very minimal changes here.
So,
along with these two variables,
we need,
first of all,
the answer variables,
answer L,
let's take it minus 1 in the beginning,
answer R,
you can take any two values of your choice,
it doesn't matter in this case.
Okay?
And let's take,
last time subarrays start,
let's take it as 0 in the beginning.
Okay?
Okay?
Take it 0 in the beginning.
If the sum we are getting negative from behind,
that means,
we are starting a new subarray here.
## [50:00]
We are starting a new subarray at this point.
Yes?
So,
we are resetting our sum to 0,
and we will say,
the new subarray now will start from this index i.
From this index i.
Right?
Okay?
Then we include this into our answer,
this into our subarray.
Okay?
Now,
we check
if this sum
is better than the answer.
So,
we check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
## [50:30]
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
## [51:00]
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
## [51:30]
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
We check the number of subarray.
So, we check the number of subarray.
So, we check the number of subarray.
So, we update our answer to this sum.
We check the number of subarray.
We check the number of subarray.
So, we check the number of subarray.
So, we update our answer to this sum.
We say, answer l will be equal to this start variable.
The last time we reset it, the subarray.
And answer r, it ended at i.
It ends at i.
## [52:00]
The current market.
So, we just inserted these two, three, four lines.
That will do the job for us.
Yes.
If now we want to print the actual subarray, we can just write a loop.
From this answer l to answer r.
We can just print a of i.
We can just print a of i.
Yes.
Is this idea clear to everyone?
Yes.
## [52:30]
I think everyone can solve the previous version.
That you will see in any YouTube video.
You will find this rarely.
What if we have to keep track also of that subarray?
Yes.
It is not that difficult.
It is not that difficult.
It is not that difficult, right?
Just maintain these two pointers l and r.
That whenever you find the best subarray, update it.
Yes.
We need to also maintain that where the subarray was resetted last time.
So that we can put it here.
So that we can put it here.
Okay.
Okay.
I will quickly repeat.
I will quickly repeat.
I will take this test case only.
I will quickly repeat that what happens.
Okay.
Yes.
## [53:00]
Initially sum is zero.
Initially sum is zero.
Answer you have taken as negative infinity.
Okay.
Starting point you can take as minus one.
Doesn't matter.
In the beginning.
Okay.
Answer is negative one.
Answer is negative one.
Answer is negative one.
Answer is negative one.
First of all, is everyone clear with the purpose?
matter in the beginning okay answer is negative one answer are negative one like first of all is
everyone clear with the purpose that why we have maintained all these variables these two have
already used in the previous problem yes these we are maintaining to find the actual summary
the starting and ending of that summary this keeps the track where the summary was resetted last time
## [53:30]
this will make sense when we do a driver okay okay initially we are here i is here right okay
i is here or maybe we should keep start as zero start zero is matters start zero matters let's
keep start as zero now we are here this is some negative some is not negative so we do not read
## [54:00]
Thank you.
## [54:30]
Thank you.
## [55:00]
Thank you.
## [55:30]
Thank you.
## [56:00]
Thank you.
## [56:30]
Thank you.
## [57:00]
Thank you.
## [57:30]
Thank you.
## [58:00]
To the 7 at the same time we say the sub array starts at 0 and ends at 0 as well.
So starting point kya hai?
Zero hai and ending point bhi 0.
This is the best sub array till now.
Yeah, the first step is the first step is the first step.
Yeah, let's move forward.
## [58:30]
Now we are here.
Now it makes sense to extend this sub array because we are getting a positive sum from behind.
So sum becomes 15.
Guys, is this 15.
Guys, is this 15 better than the answer?
So you update your answer, you update your sub array that your sub array started at 0.
So your start pointer is here.
I will keep track of this also.
Start pointer is here.
But sub array started at 0, ended at i.
## [59:00]
So this becomes 0 again and this became 1.
The best sub array is here.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
The best sub array is this one.
Now we reach here.
Again it makes sense to extend this because we are getting a positive sum from behind.
Sum becomes negative 35.
Now comes the interesting part.
## [59:30]
That will make all things crystal clear.
Now we are on this 10.
So should we extend this or start a new sub array from here?
Start a new one.
Start a new one.
So we say.
If you reset your sum to zero.
You remove all this stuff.
And you say now you will start a new sub array from here.
We will start your new sub array from this i.
Okay.
Now you include this 10 in your answer.
In your sub array.
Sum becomes 10.
Yes.
## [60:00]
Is this 10 better than your answer?
No it is not.
So do nothing.
Just move forward.
Now you are here.
You are getting a positive sum.
So extend this.
It becomes 12.
Right.
Is it better than the answer?
No it is not.
So don't do anything.
Just move forward.
Again positive sum.
Extend this.
This becomes 25.
Is it better than the answer?
Yes it is.
So update the answer.
Start has become 3 already.
Yes.
So sum became 25.
Better than the answer.
## [60:30]
Update 25.
At the same time update your best sub array.
You see your best sub array starts from here.
And ends here.
So start is 3.
And this is 5.
Now this makes sense to everyone.
Right.
How this start is helping us.
And these two variables are helping us.
Keeping the track of the best sub array.
Yes.
So Abdullah the problems will be shared tomorrow.
Because polygon was down.
We were not able to create it today.
That will be shared by tomorrow.
Okay.
Banush I would recommend now that you please watch the recording after the class.
Because it will waste a lot of people's time.
Right.
Can we avoid using answer L.
Because no sir.
We can't do that.
We can't do that.
So let's continue.
Let's continue.
To understand why we should not just rely on the start variable.
## [61:00]
Okay.
Let's see we move forward.
Now sum.
We are getting positive from behind.
We put negative 7 here.
Sum drops to 18.
Maybe I will just make this.
Minus T.
Make this negative.
No.
So I would recommend now that you please watch the recording after the class.
Because it will waste a lot of people's time.
Right.
Can we avoid using answer L.
Because no sir.
We can't do that.
We can't do that.
So let's continue.
Let's continue.
To understand T.
Why we should not just rely on the start variable.
Okay.
Let's even move forward.
Now sum.
We are getting positive from behind.
We put negative 7 here.
Sum drops to 18.
Okay.
## [61:30]
Now.
This sum is 18.
Is it better than the answer guys?
No.
It is not.
So just move forward.
Now we are negative 15.
Or let's make it negative 19 maybe.
Sum becomes.
Minus 1.
Is it better than the answer?
No.
It is not.
So move this forward.
Now when you reach here.
You see.
You are getting a negative sum from behind.
That means.
You reset your sum to 0.
To drop this entire sub array.
Move your starting point here.
Okay.
Now as you understand.
Why did I maintain these two variables separately?
## [62:00]
Why did not rely on this start variable?
Because this can change.
This can change.
Right.
Okay.
So I hope this is now clear to everyone.
If not.
I will recommend just to watch the recording one second.
Just a quick diagram.
This should be crystal clear.
Okay.
Alright.
Cheek.
Alright.
Great.
I will take a quick 5 minutes break.
Let's take a quick 5 minutes break.
And then we will move to the next set of questions.
Okay.
So it is currently 9:56.
Let's take a small break.
Till 10:02.
And then we will learn an amazing technique.
For a category of questions.
Okay.
So please be ready.
## [62:30]
That is very interesting to learn.
Okay.
Okay.
Okay.
Thank you.
Thank you.
Thank you.
Thank you.
## [63:00]
Thank you.
## [63:30]
Thank you.
## [64:00]
Thank you.
## [64:30]
Thank you.
## [65:00]
Thank you.
## [65:30]
Alright, so welcome back everyone. Are you guys able to hear me, see me properly? Is everything working fine?
## [66:00]
Yes, great. Let's learn the next concept. Let's learn the next concept. It's a very interesting concept. If you have not done it earlier. So let's say we are given an array. The array is 0, 1, 0, 2, 4, 6, 3, 1, 5. Okay. So we are given an array. So the array is of size N, right? N here is how much? 1, 2, 3, 4, 5, 6, 7, 8, 9.
## [66:30]
And it is given that any value in this array, any value in this array can go from 0 to n-1.
Okay. 0 to n-1, the values can go. Alright. So n here is 9. So values can be from 0 to 8 only.
## [67:00]
That are the allowed values. Right. Now you have to find all the integers. You have to find all integers.
All integers.
All integers.
All integers.
All integers.
## [67:30]
from 0 to n minus 1 which are missing, which or we can say which are repeating. Let's solve
for repeating.
## [68:00]
For repeating first.
## [68:30]
Which are repeating?
Please, can you tell me which numbers are repeating in this array from 0 to n minus 1?
Is 0 repeating?
Yes.
0 is coming multiple times.
0 is repeating.
Is 1 repeating?
Yes.
1 is repeating.
Correct.
Great.
Is 2 repeating?
2 is coming only once.
So 2 is not in the answer.
Is 3 repeating?
No, only once.
4 only once and so on.
Yes.
## [69:00]
Please, if I give you this problem, how will you solve this?
What is the first approach that comes to your mind?
Yes.
I think people can use hash map.
You can use the answer approach.
So first brute force.
Can everyone do brute force on this?
Can everyone do this in order n squared time in order 1 space?
Yes.
2 nested loops.
Perfect.
Can you do the better approach using hash map?
Can you do hash map in order n time and order n space?
This is hash map.
Now what will you do in hash map?
You will build a frequency array or frequency map.
Here 0 is coming 2 times.
1 is coming 2 times.
2 is coming only once.
3 appeared only once.
4 appeared only once.
## [69:30]
5 only once.
6 only once.
And remaining all 0 times.
And whatever elements came more than once.
Whatever elements came more than once.
That will be in the answer.
That will be in the answer.
Yes.
Can we say that?
Yes.
Can we say that?
Whatever elements appeared multiple times.
That is.
Can we say frequency of x is more than 1.
That means that x should be there in the answer.
I hope everyone is clear to this point.
Yes or no?
Does anyone have any questions?
No.
Does anyone have any question here at this point?
Can we use vector of pairs?
How that will help?
I mean.
Right?
Even if let's say use a vector of pairs.
Or you use hash map.
## [70:00]
Or use a set.
That will still.
Take auto-end.
So.
Whatever elements appeared multiple times.
Whatever elements appeared multiple times.
That is.
Can we say frequency of x is more than 1.
That means.
That x should be there in the answer.
I hope everyone is clear to this point.
Yes or no?
Does anyone have any question here at this point?
Can we use vector of pairs?
How that will help?
I mean.
Right?
Even if let's say use a vector of pairs.
Or you use hash map.
Or use a set.
That will still.
Take auto-end space.
Yes or no?
Whatever use.
Set.
Map.
That will take auto-end space.
Right?
So actually 2n is same as n only.
## [70:30]
So not a problem.
Okay?
My challenge is.
My challenge is.
Can you solve this problem.
In order-end time.
In order-one space.
Can you do this.
Order-end time.
In order-one space.
Zohar.
Abhilash.
Zohar will not work here.
Zohar will not work.
It is a different problem.
Zohar will not work.
So that's why I'd say.
Don't memorize these kind of problems.
Zohar will not work.
From wherever you've learned that Zohar trick.
See where it works.
It doesn't work here.
I'll give you one more array.
Give you one more example.
## [71:00]
Let's say if I change the elements to.
Maybe something else.
We have.
Zero, one.
Two, one, one, one.
Zero, three, four.
Okay.
Guys, in this case.
In this case.
What is our answer?
We can do this in order-end time.
And order-end space.
Using hash map.
Hash set.
Or anything.
We can do this in order-end time.
And order-end space.
Using hash map.
Hash set.
Anything else.
We can do that.
We can do that.
Sorting.
Sorting itself will take n log in time.
So we already have a better solution than this.
That is order-end.
This hash map.
We can make three.
So in this case.
The answer will become.
Zero, one, three.
## [71:30]
That these three numbers are repeating.
Zero is repeating.
One is repeating.
And three is repeating.
Yes.
So Zohar thing will not work.
Do not worry about Zohar.
Okay.
I hope everyone understands.
Here.
We can do this in order-end time.
In order-end space.
Using hash map.
Hash set.
Or anything else.
Yes.
Tanush says.
Sir.
Will two pointer work?
We can do after sorting.
So two pointer.
Yes.
Sorting itself will take n log in time.
We already have an n solution.
Okay.
So sorting is not a good one.
So we cannot sort the array.
We cannot do n log in sorting.
Right.
So first of all.
## [72:00]
Is everyone clear with the goal?
What are we trying to solve?
We want to find all repeating elements.
In order-end time.
And in constant space.
That means we can't use hash map.
We can't use hash set.
We can't do anything.
If we have to do this in order-end.
We can't do n.
We can't do this in order-end.
We can't do that in order-end.
We can't do that in order-end.
We can't do that in order-end.
We can't do that in order-end.
We can't do that in order-end.
In order-end time.
And in constant space.
That means we can't use hash map.
We can't use hash set.
We can't do anything.
If we have to do this in order-end.
We can't do that in order-end.
We can't do that in order-end.
Arrays.sort.
And then you apply something.
You figure out.
But if you sort.
It will itself be n log in.
It will lie something here.
## [72:30]
So now here comes the concept of cyclic sort.
Now you are saying cyclic sort.
Yes.
Let's understand this technique.
Let's learn this technique.
What is cyclic sort?
Okay.
It's a very interesting powerful technique.
Let's see.
How this will help us find all repeating elements.
In constant space and order-end time.
See again.
So I'll write the indices.
This is index 0.
Index 1.
2.
3.
4.
5.
6.
6.
6.
7.
## [73:00]
7.
7.
8.
four five six seven eight okay
## [73:30]
let's make elements like this two five one zero three zero
## [74:00]
zero zero zero zero zero zero zero zero zero zero zero zero zero zero zero zero zero zero
## [74:30]
zero zero zero zero zero zero zero zero zero zero zero zero zero zero zero zero zero
## [75:00]
one two five okay guys in this case which elements are repeating which elements are repeating in
## [75:30]
this case zero is repeating yes one is repeating and two is repeating right so on zero one two and five
is also repeating yes so this should be our answer zero one two five okay let's start our journey from
the first place now we know the values are from zero to n minus one only it is given in the problem
statement your values that can go from zero to n minus one okay please if we have two here if we
have two here in an ideal world where we where we would prefer putting this two in this array
## [76:00]
in an ideal world where this two should exist at this place at index two right at index two
so what we'll say you send this to add index two and bring whatever is there so one comes here two
goes there yes as soon as this is done we can say we have placed this two correctly or we can say this
two is now sorted this two is now sorted great now guys at the front place we have a one we have a one
so in an ideal world where this one should exist at index one at index one so let's send this at index one
## [76:30]
so one here five comes here now we can say great now this one is also sorted now this one is also
sorted great now at the first place again we have a five we have a five because in an ideal world where
this five should go at index five at index five so let's send this five there the zero comes here and
we say this five is also sorted this five is also sorted right now at the beginning we have zero so it
should exist at zero only amazing it is also sorted now it is also sorted so now can we go to the next
## [77:00]
index can we move forward yes we can i'll make this clear like this now we reach at index one
it is already placed at the correct place great let's move forward again it is already sorted let's
move forward okay guys now we have a zero here ideally where this zero
## [77:30]
if we have two here in an ideal world where we where we would prefer putting this two in this array
in an ideal world where this two should exist at this place at index two right at index two
so what we'll say you send this two at index two and bring whatever is there so one comes here two
goes there yes as soon as this is done we can say we have placed this two correctly or we can say this
two is now sorted this two is now sorted great now guys at the front place we have a one we have a one
## [78:00]
so in an ideal world where this one should exist even at index one at index one so let's send this
one here five comes here now we can say great now this one is also sorted now this one is also sorted
great now at the first place again we have a five we have a five because in an ideal world where this
five should go at index five at index five so let's send this five there the zero comes here and we say
this five is also sorted this five is also sorted right now at the beginning we have zero so it should
## [78:30]
exist at zero only amazing it is also sorted now it is also sorted so now can we go to the next index
can we move forward yes we can i'll make this clear like this now we reach at index one it is
already placed at the correct place great let's move forward again it is already sorted let's move forward
okay guys now we have a zero here ideally where this zero should go this zero should go at index zero
yes but if you see we already have a zero there we already have a zero there so we can't do anything
## [79:00]
just move forward let's move forward now we see a three here is where this three should go ideally
the count at index three so let's send this at index three so three he goes there zero comes here we
say now that three is socket that three is socket great now we have a zero here we have a zero here
zero should go at zero only but we already have a zero there so nothing will happen we can't do
anything just move forward we reach here five is already sorted just move forward okay we have one
guys where this one should go this one should go at one only but one already one so we can't do
## [79:30]
anything just move forward okay we have a two here where this two should go at two only but we already
have a two here we can't do anything we reach this five this five should exist at this five but already
five we can't do anything about this five and the process yes yes are you able to see now how this
array will help us find the repeating elements can you tell me which elements are repeating
## [80:00]
so at zero we have zero that was expected at one we have one it is expected two we have two three we
have three at four we have zero at four we have zero that means here we were not able to find four
and because zero is here it means it is repeating because right can we say this zero is repeating
similarly this one is repeating two is repeating this five is repeating hence we get our answer
yes so can we say if the element doesn't match the index value we can say if a of i is not equal to i
## [80:30]
that means guys which element is repeating what does this means this means a of i is repeating
yes yes at the same time can we say can we say keep this i this i is missing
Thank you.
## [81:00]
Thank you.
## [81:30]
Thank you.
## [82:00]
Thank you.
## [82:30]
Thank you.
## [83:00]
Thank you.
## [83:30]
Thank you.
## [84:00]
Thank you.
## [84:30]
Thank you.
## [85:00]
Thank you.
## [85:30]
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
## [86:00]
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
## [86:30]
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
## [87:00]
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
## [87:30]
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
And for we have zero.
At four, we have zero.
That means here.
We were not able to find four and because zero is here, it means it is repeated.
because you know what about it.
Right?
Can we say?
Can we say?
Yeah.
I mean, that means that means we were not able to find four and because zero is here.
It means it is repeating.
## [88:00]
Because you know what about it?
Right?
Can we say?
This zero is repeating.
Similarly, this one is repeating.
Two is repeating.
This five is repeating.
Hence, we get our answer.
Yes.
So, can we say?
If.
This one is repeating.
Two is repeating.
This five is repeating.
Hence, we get our answer.
Yes?
So, can we say?
If.
This one is repeating, two is repeating, this five is repeating.
Hence, we get our answer.
Yes.
So, can we say?
If.
This one is repeating.
This one is repeating.
This one is repeating.
This one is repeating.
This one is repeating.
Hence, we get our answer.
## [88:30]
Yes.
Can we say?
If.
The element doesn't matches the index value.
We can say.
If a of i.
Is not equal to i.
That means.
Guys.
Which element is repeating?
What does this means?
This means.
A of i is repeating.
Yes.
Yes.
At the same time.
Can we say.
Can we say.
Keep this i.
This i is missing.
Yes.
## [89:00]
Or no?
So, is this concept.
Helping us.
To find both.
Repeating.
As well as missing elements.
Yes.
Or no?
It is.
It is helping us.
Find both.
Repeating.
As well as missing elements.
Yes.
Let's do one more example.
Let's do one more example.
For better clarity.
One.
One.
Two.
Zero.
Zero.
Five.
Two.
Three.
Eight.
So.
Index zero.
## [89:30]
One.
Two.
Three.
Four.
Five.
Six.
Seven.
Eight.
All right.
So, we'll start our journey from here.
Maybe I'll make it more interesting.
Let's remove one from here.
Let's maybe put something like.
Five here.
And let's put.
Four here.
Okay.
Let's make.
This.
Eight.
Let's make all of them.
Let's do this.
Take it.
Okay.
Let's start our journey from this first element.
So, here.
One.
So, where this one should go.
Where this one should go.
At index one.
## [90:00]
So, we send.
This one at index one.
This five comes here.
And we say.
Yeah.
This one is now sorted.
This one is sorted.
Great.
Now, at this index.
We have five.
At i.
We have five.
Where this five should go.
This five should go at index five.
At index five.
So, let's send this five there.
Let's bring this.
## [90:30]
Eight here.
And we can say.
This five is now sorted.
This five is now sorted.
Okay.
Great.
Now, we have eight here.
Where this eight should go.
This eight should go at this eight.
Eight.
But we already have an eight there.
So, swapping will not help us.
Swapping will not help us.
Swapping will not help us.
So, just move it forward.
Just move forward.
We can't do anything.
Okay.
This is already sorted.
Just move forward.
Okay.
It is two at two.
Amazing.
It is already sorted.
Already sorted.
Let's move forward.
## [91:00]
Let's move forward.
Now, we have a four here.
Guys.
Where this four should go.
Where this four should go.
This four should go at index four.
So, let's send this four there.
Eight comes here and we say.
Now, this four is sorted.
This four is sorted.
Great.
Now, at this place, we have an eight.
So, where this eight should go.
At eight.
At eight, we already have an eight.
So, we can't do anything.
Just move forward.
Already sorted.
Move forward.
Sorted.
Move forward.
Okay.
Now, at six, we have five.
## [91:30]
Thank you.
## [92:00]
Thank you.
## [92:30]
Thank you.
## [93:00]
Thank you.
## [93:30]
Thank you.
## [94:00]
And we can say, this 5 is now sorted.
This 5 is now sorted.
Okay?
Great.
Now we have 8 here.
Guys, where this 8 should go?
## [94:30]
This 8 should go at this 8.
But we already have an 8 there.
So swapping will not help us.
Swapping will not help us.
So, just move it forward.
Just move forward.
We can't do anything.
Okay?
This is already sorted.
This is already sorted.
Just move forward.
Okay.
It is 2 at 2.
Amazing.
It is already sorted.
Already sorted.
Let's move forward.
Now we have a 4 here.
Guys, where this 4 should go?
Where this 4 should go?
This 4 should go at index 4.
So, let's send this 4 there.
So, let's send this 4 there.
8 comes here and we say, now this 4 is sorted.
## [95:00]
This 4 is sorted.
Great.
Now at this place, we have an 8.
So, where this 8 should go?
At 8.
At 8, we already have an 8.
So, we can't do anything.
Just move forward.
We reach here.
Already sorted.
Move forward.
Sorted.
Move forward.
Okay.
Now at 6, we have 5.
So, where this 5 should go?
This should go at index 5.
But, was already sorted.
So, we can't do anything about this.
So, let's move forward.
Let's move forward.
Great.
See, okay.
Now we have 3 here.
Where this 3 should go?
At index 3.
Yes, it is not 3.
## [95:30]
So, we send this 3 there.
8 comes here.
We say, now this 3 is sorted.
Now this 3 is sorted.
We have an 8 here.
Where this 8 should go?
At 8.
It is already sorted.
We can't do anything about it.
So, let's move forward.
8 quality, we have 8.
It is already sorted.
Let's move forward.
Yes.
Now, by looking at this array,
can you tell me which elements are repeating?
Which elements are repeating?
8 is repeating.
Yes.
5 is repeating.
## [96:00]
And 8 is already taken.
So, 5 and 8 are repeating.
Yes.
And guys, which elements are missing?
Which elements are missing?
I think 0 is missing.
6 is missing.
And 7 is missing.
I hope now this logic make sense to everyone.
This logic make sense to everyone.
Yes.
Let's do the code for this now.
Let's code this.
Let's see how we can code this.
Right.
So, let's see how we can do this.
So, we write a for loop.
It starts from 0.
We go to every element 1 by 1.
## [96:30]
Yes.
Okay.
We say, the current element is what?
A of i.
Current element is A of i.
What is the correct position of this element?
What is the correct position of this element?
Or is the correct index?
What is the correct index for this element?
A of i only.
This A of i, it should go at the same place only.
Yes.
So, we can say, if A of correct index.
## [97:00]
If A of correct index is not equal to element.
If at that place, we do not have this element already.
What we should do?
We should swap A of i with A of correct index.
Yes.
And after the swap has done.
After we have swapped.
Let's say, we had 1 here in the beginning.
Yes.
So, we send this 1 here.
This 5 came here.
Right.
Now, should we do i++ or we should stay at the same place only?
## [97:30]
Should we do i++ or stay at the same place only?
Stay at the same place?
So, how do we stay at the same place?
We shouldn't do i++ here.
Now, to stay at the same place, I can use a trick.
I can do i-minus here.
This will help us stay at the same place.
Because we did a minus here.
Here we can do the increment.
Yes.
Okay.
If it already had the element.
## [98:00]
If the correct index had already the correct element.
We can't do anything.
I'll quickly repeat.
Do not worry.
Do not worry.
I'll quickly repeat.
So, that everything makes sense.
Okay.
So, 1, 2, 3, 0, 4, 0, 4.
Let's say we have this array.
0, 1, 2, 3.
## [98:30]
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have the array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
## [99:00]
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
## [99:30]
Let's say we have this array.
Let's say we have this array.
We have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
Let's say we have this array.
I++ or we should stay at the same place only?
Should we do I++ or stay at the same place only?
## [100:00]
Stay at the same place?
So how do we stay at the same place?
We shouldn't do I++ here.
Now to stay at the same place, I can use a trick.
I can do I minus minus here.
This will help us stay at the same place.
Yes, okay.
If it already had the element.
If the correct index had already the correct element.
We can't do anything.
So this code is good to go.
This code is good to go.
I'll quickly repeat.
Do not worry.
I'll quickly repeat.
Do not worry.
I'll quickly repeat.
## [100:30]
So that everything makes sense.
Okay.
So 1, 2, 3, 0, 4, 0, 4.
Okay.
Let's say we have this array.
0, 1, 2, 3, 4, 5, 6.
Okay.
So we are here.
So I is at index 0.
I is at index 0.
Right?
Okay.
Okay.
So 1, 2, 3, 0, 4, 0, 4.
Okay.
Let's say we have this array.
0, 1, 2, 3, 4, 5, 6.
Okay.
So we are here.
So I is at index 0.
I is at index 0.
Right?
Okay.
So we are here.
So I is at index 0.
## [101:00]
I is at index 0.
Right?
Okay.
The element guys, what is the element right now?
The element is 1.
Element is 1.
Right?
Where it should go?
It should go at index 1 only.
Now here, a of i.
Yes.
Okay.
We say, if the value at correct index.
That the value at 1.
If it is not already 1.
We should send it there.
So we send this 1 there.
This 2 comes back.
Right?
And we say, this element is sorted.
This element is sorted.
Right?
This element is sorted.
Now, I do i minus minus.
This is you .
I did i minus minus.
Okay.
## [101:30]
Uske baad kya hoga?
You go here.
I plus plus hoga.
You stay at the same place.
This will help us to stay at the same place.
Right?
Now, this 2.
Element is 2.
Correct index is also 2.
We check.
What do we have?
Already have 2.
Add 2.
We have 3.
It is not equal to 2.
So let's send this 2 there.
We send this 2 there.
We bring this 3 here.
Now, this element is sorted.
Yes?
Wasim.
Correct index.
Think.
Think carefully.
Correct index is i or a of i.
Agar woh i hotha.
From swap.
Think na.
Abhi yahan par 3.
## [102:00]
Right?
Element is 3.
Iska say index kya hoga?
0 hoga ya 3 hoga?
3 hoga.
Right?
We have to send this 3 here.
Yes?
So, if this value is 3.
It should go at 3.
3 itself.
Okay.
We are checking.
If it is not equal to this current element.
Send it there.
So we send this 3 here.
This 0 comes here.
We say now this is sorted.
Great.
Now we check.
Yahan 0 hai.
Right?
Achha.
Element is 0.
Correct index is also 0.
We check.
If a of 0.
These 2 no ap equal hain.
So we can't do anything.
## [102:30]
We say it is sorted.
And move forward.
Move forward.
It is sorted.
Move forward.
Move forward.
We each here.
Again 4 pe 4 hai.
Nothing happens.
Move forward.
Now, this comes the interesting part.
Yahan dekhoi.
Element is 0.
Its correct place is 0 itself.
But when you go to 0.
We already have a 0.
So nothing happens at this stage.
Nothing happens here.
So just move forward.
We have a 4 here.
Element is 4.
Correct index is 4.
We already have a 4 at 4.
So we can't do anything.
Just move forward.
Vachsal.
In the beginning only I have mentioned the constraints.
## [103:00]
The constraints for this.
A of i can go from 0 to n minus 1.
Okay.
Is everyone clear till this point?
And how this code is working?
And helping us find this array.
Now this special array.
Which is not actually sorted.
It is almost sorted.
We have tried to put the correct elements at their spots.
Now we will traverse over this array.
We will traverse over this array.
We will traverse over this array.
I equal to 0.
I less than n.
I plus plus.
Okay.
We check.
If.
A of i.
If two are equal.
## [103:30]
Then we don't get any information from that.
That was expected.
But we can say.
If a of i is not equal to i.
At this point guys.
Can we say.
That a of i.
Is repeating.
And i is missing.
And i is missing.
So now whatever the question demands.
We have to find repeating or missing.
You can find using the same code.
Yes.
So this loop will remain.
Exactly the same.
Only this part will change.
Depending upon.
Whatever is required.
Whatever is required.
## [104:00]
Yes.
Is everyone clear with this.
That how this loop.
Will help us build this array.
And.
This last loop.
Will help us find.
The repeating.
And missing elements.
Yes.
Shouldn't we add a check.
For i minus minus.
Because we.
Can have a mismatch.
At 0 index as well.
So sorry.
That was already handled.
Even if we had a mismatch here.
Right.
Let's say.
We send this one there.
It is perfect.
It is sorted.
Right.
Why I have done i minus minus.
Because I know.
This for loop.
Will automatically do i plus plus for me.
## [104:30]
So it will just go here for a second.
And whenever we do i plus plus.
We again come back here.
So essentially.
We stay at the same place only.
We stay at the same place only.
What if we.
Have some element.
Who index not present.
Amazing question guys.
Amazing question.
Alright.
Now.
Before we go there.
Before we go there.
I want to ask you one thing.
Guys.
We have solved this problem.
When I said.
Zero to n minus one.
Zero to n minus one.
Yes.
Can you solve the same problem.
If I tell you.
That elements are from one to n.
Then also.
You can apply the same logic.
Elements one same tag.
Think logically.
## [105:00]
Can you apply this logic again.
Can you apply this logic again.
Other elements.
One same tag.
One same tag.
One same tag big.
How are you.
If elements are from.
Zero to n minus one.
This logic is perfectly fine.
But.
What I have said is.
If I change elements.
From one to n.
I have two.
Plus one.
Plus one here.
Plus one here.
Essentially.
We again have.
N elements only.
Can we again.
Apply this same logic.
It is same as.
Same here.
This was.
In zero based indexing.
It is in one based indexing.
Yes or no.
## [105:30]
Right.
This bar.
I think someone has written.
Yes.
So let's say.
Element of five.
Five will go to index four.
You have to just.
Make this minus one.
The correct place.
Would be minus one for this.
And the remaining part.
Will remain exactly the same.
Only one minus one.
Will come here.
And some condition change.
Might come here.
You will do plus one here.
Okay.
So try this as an exercise.
That.
How will you solve this.
For one based indexing.
Not very hard.
It's very simple.
Okay.
But before that.
You have to.
Okay.
## [106:00]
Okay.
Now.
Let's solve a lead code hard.
Let's solve a lead code hard.
Based on this concept.
Okay.
That will also help.
Clear the doubts.
When elements are out of range.
Okay.
Guys.
Now the question is.
First.
Missing.
Positive.
This is the last question.
First.
Missing positive.
Okay.
Now.
The array size.
Can go from.
110 to power.
6.
Maybe.
And a of i guys.
A of i.
Sorry.
10 to power.
9.
## [106:30]
To 10 to power.
9.
So question says.
You find.
First.
Missing positive number.
Let's say.
The array is.
Minus 7.
Then we have.
2.
Then we have.
4.
1.
5.
6.
Can you tell me.
What is the first.
Missing positive number.
In this array.
3.
Right.
What is the positive number.
Positive means.
That.
Starts from.
1.
2.
3.
4.
## [107:00]
And so on.
Yes.
So we see.
1 is already present in the array.
Perfect.
2 is already there.
3.
3 is not there.
That means 3 is the answer.
3 is the answer.
Okay.
Before I move to cyclic sort.
Guys.
If let's say you were given this problem in an interview.
How will you approach this.
What comes to your mind first.
How you can find the first.
Missing positive.
Yes.
Can you put all these elements in a set.
Here you put.
Let's say.
1.
2.
4.
5.
6.
5.
6.
7.
## [107:30]
7.
7.
8.
Yes.
Then you loop over.
For.
You put everything in a set.
1.
2.
4.
5.
6.
7.
Right.
Then you check.
For.
I.
It does not contain.
I.
That means.
I is our answer.
I is our answer.
Yes.
You can do this thing.
This will work in order n time and order n space.
Yes or no.
Can everyone do tell this point.
## [108:00]
Yes.
Okay.
Can you tell me.
What is the smallest possible answer in this case.
What can be the smallest possible answer in this case.
Is it 0 or is it 1.
Positive means we start from 1.
Okay.
So that means the smallest.
Possible answer can be 1.
Okay.
Guys.
What can be the largest possible answer.
Largest possible answer.
Is it 29.
Think carefully.
Is it n.
Still.
I have not seen the correct answer till now.
N minus 1 is again wrong.
Max of error again wrong.
Yes.
The correct is n plus 1.
The largest missing positive here can be n plus 1.
## [108:30]
Yes or no.
Think about this.
You might have all elements from 1, 2 and shuffled.
If you have 5, 1, 2, 3, 4.
In this case the answer is 6.
Answer is 6.
Right.
Can you have an answer more than 6.
Can you get an answer more than 6.
Yes or no.
Because even if you try to remove this 1.
If you try to remove this 3.
So 3 answer.
If you remove this 5.
Then 5 answer.
Yes.
The biggest possible answer can be n plus 1.
Yes or no.
You are thinking about these constraints.
Imagine I have already given you an array.
I have given you an array.
I have given you an array.
I have given you an array.
If you have an answer more than 6.
Can you get an answer more than 6.
Yes or no.
Because even if you try to remove this 1.
So 1 answer.
If you try to remove this 3.
So 3 answer.
## [109:00]
If you remove this 5.
Then 5 answer.
Yes.
The biggest possible answer can be n plus 1.
Yes or no.
Okay.
You are thinking about these constraints.
Imagine I have already given you an array.
I have given you an array.
The biggest possible answer can be n plus 1.
Yes or no.
You are thinking about these constraints.
Imagine I have already given you an array.
I have given you an array.
Of size n.
Right.
Which can have let's say negatives also.
In this case.
What is the answer?
This case answer.
Answer is 2.
Right.
We want to make the answer.
## [109:30]
As big as possible.
Yes.
We want to make this answer.
As big as possible.
Right.
So.
We can have 1.
If we miss 1.
How we can get 3 as an answer.
I can have this.
1, 2 should be there.
And here.
I will get 3 as the answer.
Yes or no.
Yes or no.
If I want 4 as an answer.
I should must.
I must include 1, 2, 3 anywhere in the array.
And baakya kuzbiraklu.
Except for 4.
Yes.
Can we get 5 as an answer.
Yes.
## [110:00]
You keep 1, 2, 3, 4.
And yaan kuzbiraklu except for 5.
Yes given.
How can you get 6 as an answer.
To want 6 you must put all numbers from 1 to 5.
Maybe in any order.
That order doesn't matter.
It doesn't matter.
But.
Now I am saying.
Can you get an answer more than 6?
Can you get an answer more than 6?
No.
Right.
So can you say the smallest possible answer.
Answer value I am saying.
It can be 1.
And the largest possible can be n plus 1.
Okay.
Yaan tak is everyone clear?
Yes.
Okay.
Now we know here ki answer.
## [110:30]
Can go from 1 to n plus 1 only.
Okay.
Let's try to apply cyclic sortier.
Let's try to apply cyclic sortier.
How that can help us.
We know our answer can go from.
1 to n plus 1.
So basically we are trying to find.
From 1 to n plus 1.
What is the first number.
That is missing.
Yes or no.
Basically the question becomes.
We are trying to find.
The smallest value.
From 1 to n.
Which is missing.
And if no one is missing.
That means answer is n plus 1.
What do you guys say?
It is not the same question.
To find the smallest value.
From 1 to n.
Which is missing.
And if no one is missing.
That means answer is n plus 1.
What do you guys say?
It is not the same question.
To find the smallest value.
From 1 to n.
## [111:00]
Which is missing.
And if no one is missing.
That means answer is n plus 1.
What do you guys say?
It is not the same question.
To find the smallest value.
From 1 to n.
Which is missing.
And if no one is missing.
That means answer is n plus 1.
To find the smallest value.
From 1 to n.
Which is missing.
Yes.
So how we can find this?
We can use.
Cyclic sort for this.
We can use.
Cyclic sort for this.
Okay.
So for simplicity.
I am taking this array.
In one base indexing.
To make things.
Clear in a better way.
Okay.
Guys we see a minus 7 here.
## [111:30]
So tell me.
Whenever we see a negative element.
Or a 0.
What we should do?
Can we put this at the correct spot?
Can we do anything about this minus 7?
No.
No.
We can't do anything.
So just skip it.
Just skip it.
Okay.
At 2.
We have 2 only.
Yes.
So it is sorted.
Move forward.
Okay.
We have a 4 here.
Where this 4 should go?
This 4 should go at 4.
This 4 should go at 4.
1 comes here.
We say.
This 4 is sorted.
Amazing.
Now at this place we have 1.
Guys where this 1 should go?
## [112:00]
At 1.
So we send this 1 here.
Minus 7 comes here.
We say.
This 1 is sorted.
Right.
Okay.
We can't do anything about it.
So let's move forward.
Sort it.
Move forward.
Already sorted.
Move forward.
Already sorted.
Move forward.
Done.
Now.
By looking at this array.
Can you tell me which number is missing?
Yes.
It is the third one.
Third one is missing.
Is everyone clear with this?
That how this logic is helping us?
How this logic is helping us solving the problem?
Yes.
The only interesting part here is.
The only condition here is.
## [112:30]
That if.
We say.
If a of i.
Is less than equal to 0.
Just ignore it.
Just continue.
That's it.
Just add this line.
And remaining things will follow.
Okay.
So.
This question was asked.
To my friend.
In.
Blinkit.
Blinkit's interview.
Obviously.
He was not applying for delivery by rule.
He was applying for it.
S0.
Okay.
I hope.
Everyone.
Liked this last technique.
Yes.
Today we have covered guys.
Three, four patterns.
First we have covered.
That how we can sort.
Zero, one.
## [113:00]
How we can sort.
Zero, ones and twos.
Right.
Then we learned.
How we can find.
The maximum subarray sum.
We also saw.
That how we can find.
The actual subarray.
In this case.
Yes.
Same thing.
But finding subarray also.
Subarray.
Then we saw.
A very important.
And interesting.
That is cyclic sort.
Where does this help us.
To find.
Let's say repeating.
Or missing numbers.
This can be used.
At a lot of places.
Okay.
Great guys.
Let's keep it here only.
Right.
So what I will do is.
I will share the links.
## [113:30]
For all these problems.
So there will be no.
Next week.
No CF assignments.
Right.
What I will share is.
I will share all lead code problems.
Yes.
I will share lead code problems.
Based on.
These concepts.
You will get.
Them as it is.
Right.
This will contain.
Four or five problems.
That will help you.
Get comfortable.
With this technique.
Okay.
Yeah.
Great.
Right.
Discuss Q&A.
Let's take.
Five minutes.
Let's spend.
Five minutes for Q&A.
Before I do that.
Next week.
## [114:00]
Next week.
We will be learning.
This topic.
Yes.
We have.
Binary search.
Next week.
We have binary search.
Next week.
So I would urge everyone.
To please make sure.
You have revised.
Sliding window.
Because that might be required.
In the next session.
Okay.
Any backlogs.
In previous assignments.
Please make sure you clear them.
Alright.
So what if there is seven in the array.
So again.
If there was seven in the array.
We could have just ignored it.
Because it is.
Yes.
Correct.
This condition would be.
If it is negative.
Or.
## [114:30]
If it is.
More than n.
Just ignore this.
Yes.
We will cover.
Every taking binary search.
We will cover.
Aggressive cause.
We will cover.
Pocoating bananas.
And a lot of problems.
That are.
Important for interviews.
Okay.
More than n actually.
Because even if we see n plus 1.
We will ignore that.
We will ignore that.
We will ignore that.
Agar.
If we had six.
Then four is our answer.
Right.
And four will be the answer.
So we just focus on placing.
All elements from one to n.
We don't do anything about.
The elements outside it.
Okay.
Alright.
Let's take.
## [115:00]
Doubt for five minutes.
Someone said to take Q&A.
Just curious to know.
We will cover.
Yes.
Yes.
But we will do that.
Don't worry.
We will do that.
Actually we have already done it.
But not mentioned it like DP.
But we have already done it.
Okay.
Does DNC approach.
Should be covered now.
No.
That is not required.
That will be overkill for this problem.
Yes.
But we will cover that DNC.
When we learn about segmentaries.
Or we will learn about Merch sorts.
Tabam kar gai mus tis ko.
Please tell how to think about test cases.
As when the test cases are given.
Then I am able to think.
But when they are not given.
It takes time to think about.
What to take time.
That is exactly the point.
Right.
## [115:30]
So test case.
We already know what to fix.
But.
When you don't know.
What are the test cases.
Then you have to think about it.
And that can take some time.
That will help your.
Problem solving skills to boost.
That you should do right.
That will help you in the longer run.
I know they are very hard to think.
But you will get better at them eventually.
Because.
Let's say you solved a problem.
You don't know where it is failing.
If let's say if you remember.
The interval some problem.
Right.
Everyone fails that problem.
Now whenever you see.
A similar question in future.
You already know.
Because you spend a lot of time on that.
But if you are solving it.
And you saw.
You might forget.
Right.
## [116:00]
So if you invest some time.
In later on stages.
It will help you.
It will give you better returns.
So do not.
Shire.
Shire in spending time on test cases.
Right.
Think about it as much as possible.
I am currently in 6.
Same.
I have interest for CP in Brazil.
Should I invest some time in CP.
Now.
Yes.
Then you can do that.
You can do that.
But I do not know.
You have done DEV or not.
Because DEV or not.
I do not know.
You have done DEV or not.
Because DEV or not.
Because they will also be crucial at this point.
Because you have to build some projects also.
Right.
You should have a.
Good overall profile.
Do not compare the projects.
You need both things.
## [116:30]
Hold these things.
In repeating array.
What if index.
Of the.
Element is not present in the array.
Just ignore.
In that case.
I have written that.
In that case.
If the element.
Is negative.
Or it is more than in.
Then we are just.
So.
In this case.
Once the n.
We have indices.
Right.
Apart from these.
If this is small.
Ignore it.
Just continue.
Well sir.
I am doing almost three questions.
Every contest.
They have three.
How to level up from here.
So.
Even what is your rating right now.
What is your code forces rating right now.
## [117:00]
So I will tell you a general trick for this.
So if you are doing code forces for some time.
Okay.
Okay.
Let's say your rating is right now.
Maybe.
1200.
Right.
I am assuming it is 1200 right now.
Okay.
So do what.
Practice problems of.
13 and 1400.
Of your.
Just next and next to next difficulty.
How to practice that.
How to select best problems from here.
Just this.
Directly open problem set.
No need to follow any sheet.
CF is the best thing only.
Right.
Just open problem set.
Let it load.
I will tell you.
If you are targeting CF and CP.
So the goal is to get comfortable with every rating range.
## [117:30]
Abhi let's have the rating 1200 right.
So you have to grow beyond this.
So try to practice 13 and 1400 problems.
This difficulty problems practice grow.
And try to make your.
Ye number.
100.
If you are able to solve.
If you are able to solve.
If you have solved.
100 problems over difficulty.
You get comfortable with it.
Okay.
So when I wanted to grow beyond expert.
And CM.
I was practicing this rating range.
Okay.
So whatever is your rating.
Just do plus 100.
Plus 100 of that.
And practice in that range.
Now how to practice.
You go here.
Apply difficulty.
It is 13.
Say 1400.
## [118:00]
To apply.
Once you click on apply.
You will get new list.
Let it load.
It is looking really slow.
Okay.
So the problem.
The idea is to go to problem set.
You apply this filter.
And then at last you sort by this.
Sort by the most number of summations.
And practice.
That kind of problems.
That will be the.
Ideal set of problem set practice.
Okay.
Okay.
## [118:30]
I have done today.
How to cover assignments.
I have knowledge.
Intermediate AI.
So what I will recommend is.
You go to code forces.
If you know.
The link.
You open this link.
You will get the assignments link.
From.
DSA.Kira.Def.
You will get assignments from here.
You open assignments.
If you already know programming before.
You do not need to solve the starting problem.
You can skip that if you want.
Try to start from the topic.
Time and space.
You start directly from here.
Or maybe you can do.
This mixed practice also.
This will be the.
Best thing to do right now.
Okay.
The next contest scheduled.
So tell me.
## [119:00]
Should we do.
The next contest.
Screen visible name.
Screen not shared.
Oh my bad.
My bad.
I will quickly repeat what I mentioned.
Guys.
Can you see my screen now.
Really sorry.
Yes.
Up visible.
So quickly repeat.
Let's say your current rating is 1200.
Right.
So try to practice problems of.
One difficulty next.
13 and 1400.
So how to choose problems from there.
You go to problem set.
You open problem set from here.
Okay.
Then you apply difficulty.
13 to 1400.
You click on apply.
You will get this list.
Then next step is you sort them.
In descending order of submissions.
Once you do that.
## [119:30]
You will get a list of problems.
Best to practice that.
No need to follow any other sheet.
This is the best thing to practice.
Next contest schedule.
I was asking here.
Next contest for the next week.
Current schedule.
So you can do it.
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
So instead of doing bi-weekly contest.
Shall we shift to.
Towards monthly contest.
Let's do a contest.
After every month.
Let's say.
End of every month.
Okay.
So instead of doing bi-weekly contest.
Shall we shift to.
Towards monthly contest.
Let's do a contest.
After every month.
Let's say.
End of every month.
## [120:00]
Okay.
So instead of doing bi-weekly contest.
Shall we shift to.
Towards monthly contest.
Let's do a contest.
After every month.
Let's say.
End of every month.
So instead of doing bi-weekly contest.
Shall we shift towards monthly contest.
Let's do a contest.
After every month.
Let's say.
I'll do a quick poll on discord.
Okay.
I'll do a quick poll on discord.
Okay.
I'll do a quick poll on discord.
And based on that.
We'll decide.
Weekly will be like.
Too much.
Bi-weekly I think it's still fine.
Right.
But I think participation has gone little down.
That's what I was asking.
We'll do a quick poll on discord.
Okay.
So we'll do a poll and decide based on that.
Okay.
## [120:30]
Great guys.
We can take one last doubt.
I think I've covered all Q and A's.
Anything else you want to ask.
Or we can call it.
In repeating element.
1, 2, 9, 5, 9, 5, 4.
Here 9 is repeating.
But you've not understood the question properly.
The question says the elements are from 1 to n.
Or they are from 0 to n minus 1.
Here 9 is more than that.
So you cannot solve this with psychic sort.
Okay.
Alright.
Thank you so much everyone for joining.
I hope you guys learned something new today.
Okay.
I'll see you next week with binary search.
Please make sure you spend time on DSA.
And work on your problem solving cells.
Bye everyone.
Good night.
See you next week.
Bye everyone.
See you next week.
Bye everyone.
Good night.
See you next week.
Bye everyone.
## [121:00]
See you next week.
Bye everyone.
Good night.
See you next week.
Bye everyone.
See you next week.
I'll see you next week with binary search.
Please make sure you spend time on DSA.
And work on your problem solving cells.
Bye everyone.
Bye everyone.
Good night.
See you next week.
## [121:30]
Bye everyone.
