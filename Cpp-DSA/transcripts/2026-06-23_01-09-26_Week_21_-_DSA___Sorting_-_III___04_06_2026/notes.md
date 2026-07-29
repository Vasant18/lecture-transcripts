# Week 21 - DSA | Sorting - III | 04/06/2026

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
Hello.
Hello.
Hello.
Good evening, everyone.
How are you doing?
Hello.
Hello.
Hello.
Good evening, everyone.
How are you doing?
Hello.
Hello.
Hello.
Good evening, everyone.
How are you doing?
Hello, guys.
I'm audible.
Yes.
I'm audible.
Yes.
Hi.
Hi.
All good.
Is everything fine?
Can you guys see me?
## [01:30]
Can you guys hear me?
Is my screen visible?
Yes.
Great.
Awesome.
So guys, as you know, the upcoming Monday, we have a contest, right?
So we have a contest this Monday.
Does anyone remember the topics?
What topics will be there?
For this contest?
We have a contest on Monday.
From 8:30 or we can do from 9:00 to 11:00.
Okay.
And the syllabus is, first we will have.
We have a contest on Monday from 8:30 or we can do from 9:00 to 11:00.
Okay.
And the syllabus is, first we will have.
Let's see how many of you remember.
Yes.
Bit manipulation, sorting, battering, right?
So bit manipulation.
You can get rid of it.
Right?
Right?
Okay.
Okay.
Let's see.
Okay.
Let's see how many of you remember.
## [02:00]
Yes.
Bit manipulation, sorting, battering, right?
So bit manipulation, you can get rid of it.
Okay.
Okay.
Okay.
Okay.
And the syllabus is, first we will have, let's see how many of you remember.
Yes.
Bit manipulation, sorting, battering, right?
So bit manipulation, you can get rid of it.
You can get recursion.
Backtracking.
Along with that, there will be sorting as well.
Okay.
So this lecture will also be a part of the upcoming contest.
Okay.
Just a reminder for this.
## [02:30]
Cool.
Okay.
Let's continue with the things we have learned so far.
Yes.
In sorting, what we have covered till now.
Let's see how many of you remember.
We started with what in sorting.
Sorting, what did you do last week?
Yes.
We have done merge sort.
We have done count sort.
Okay.
Along with that.
Yes.
Comparator.
So till now we have done.
So if I open the assignments.
So what we have done so far is, we have done this merge sort part and its applications,
counting versions, reverse pairs.
Then we have learned about the count sort.
And then we have learned about the comparator also.
## [03:00]
The comparator also.
Okay.
I think we have yet to discuss the last question.
That is largest number two.
Okay.
I'll pick this up first and then we proceed further.
Okay.
Okay.
Let's continue with this largest number problem first.
So problem is largest number two.
Okay.
So what does this problem says?
Let's read.
So it says, we are given an array of size n.
We have to arrange them to form the largest possible number after concatenation.
Right.
So let's say we have an array of two numbers.
Let's say we have 9 and 90.
Right.
So one possibility can be that we can keep this array as it is 9, 19.
## [03:30]
And the number we'll get is 9, 1, 9.
Okay.
Or we can sort this array in descending order.
One option can be sort this array in descending order.
And this array will become what?
This will become 19 and 9.
And now if you concat, this will become, this will become 1, 9, 9.
So it's out of these two, which one is bigger?
Okay.
This one, the first one is bigger, right?
This 9, 1, 9 is bigger than this 1, 9, 9.
So this 9, 1, 9 is the answer.
This 9, 1, 9 is the answer.
Similarly, it is mentioned.
So we have this array.
We have five elements here.
We have five elements here in this array.
## [04:00]
Okay.
Thank you.
## [04:30]
So, we have these five elements here.
## [05:00]
So, the best answer we can get from this array is this.
So, it is saying that sort the data.
So, first, after sorting, what we will do is sort in such a manner or rearrange in such
a manner that this 9 comes first, then we have 53, then we have 53, first is 5, then we have
## [05:30]
3 and 30, so in this case, the best answer is formed by this kind of rearrangement.
So, if you look at this carefully, this arrangement is neither in ascending or descending order
in terms of values.
Yes or no?
We are not sorting in just in terms of values.
Okay.
So, any ideas?
That how should we rearrange this data?
## [06:00]
So that the number formed is the last one.
The number formed is the last one.
Any ideas on this?
Did anyone try this problem?
Yes.
Yes?
Yes.
Yes.
Correct.
So, that will always not work, that will not always work.
Yes, Anupam has written the solution, that is the correct solution.
Spend 4 hours.
Very good.
I am not sure about your name.
I will call you Malphi.
Okay.
So, yes.
Correct.
Using combinations?
Yes.
Okay.
So, okay.
So, the simplest way to solve this problem is, so, if let's say you just had two numbers.
## [06:30]
Okay.
In the comparator, you are, let's say, writing a bool comparator CMB.
Right.
You receive an integer A, second integer B. Right.
So, now you have kind of two options.
Either you would want, you will place A before B or you will place B before A. Right.
Okay.
So, this means, either you will concat like A, B or you will concat like BA.
Okay.
I will have two choices.
We will always have kind of two choices.
## [07:00]
Right.
First choice can be, place A before B. Second choice can be, place B before A. Right.
Okay.
So, out of these two, which one should be preferred?
Out of these two, which one should be preferred?
The one who gives the largest number.
So, we will say, we will prefer the one who gives the largest number.
Who gives a bigger number.
Okay.
What we will say, in the comparator, in the comparator, while we are sorting this data.
So, I will write, what I will write is, I will write, sort, array dot begin, array dot end, right.
## [07:30]
And pass the comparator here.
That's sort based on this comparator.
Right.
And then, in this comparator, when you will be comparing two values.
Right.
You will have two options.
Either you will keep A before B or you will keep B before A. Right.
So, what we will do is, if you keep A before B, if you want to let's say keep A, B.
Something like this.
That means, first you will concat A and B. So, I can, how to concat now?
Can we simply concat two integers?
Let's say I have nine and nineteen.
Can I directly concat them?
What do you think?
No.
Right.
## [08:00]
Concatenation is easier and easier.
What I should use to concat them?
In strings.
Right.
So, what I will do is, I will say, convert this A first of all to a string.
Then concat this with the stringified version of B. So, I have converted both of them to
strings and then concatenated them.
Right.
That's our plan.
I can keep the output or the result in a string also.
That is also not a problem.
Not a problem.
Right.
Okay.
Second option can be that first we keep B and then we keep A. We keep B, then we keep
## [08:30]
A.
Right.
So, first B will come, then A will come.
Now, guys, out of these two, which one should come first?
Now, what we will say?
Out of these two, which one we should prefer?
Can we say, if A, B is better than B, A. If A, B is better than B, A, then we should
keep A before B in the array.
Yes or no?
If A, B is bigger than B, A, then keep A before.
Let's say, okay.
Let's say compare this three with this five.
So, first option is A, B would be 35.
Let's say comparing this three with this five while sorting it.
## [09:00]
Three and five are being, three and five are being compared.
Right.
So, first A, B would be, what would be A, B?
A, B will say, A, B would be three string plus five string that is 35.
B, A would be what?
Five and three.
Out of these three, which one is better?
B, A is better.
B, A is better.
That means in my output, in my result, after sorting, five should come first.
Five should come first.
Okay.
Does this make sense to everyone?
So, if A, B is greater than equal to B, that means we can say A should come first.
## [09:30]
In this scenario, in this scenario, what do we do in C++?
If A should come first, return true.
So, that means return true.
Otherwise, return false.
Or you can write the same thing in a single line also.
You can just write, because if this condition is true, return true.
If it is false, return false.
So, just replace all this stuff with a single line.
That is return A, B greater than B.
That's it.
That's what we have done till now.
So, after we have sorted the array based on this comparator, we can simply just concat
## [10:00]
and print the data.
That's the answer.
That's the answer.
We can take one more example.
So, let's say we were comparing 30 with this nine during sorting.
So, A, B will be 309 and B, A will be 903.
Out of these two, 90, sorry.
So, A, B would be what?
A, B would be 309.
B, A would be 930.
Out of these two, bigger one is B, A.
So, 9 should come before 30.
That's how every element will get compared and this array will get sorted.
And at the end, we can simply print this output.
Yes.
## [10:30]
Is this idea clear to everyone?
That how we can solve largest number two?
Okay.
So, I will take your doubts for two, three minutes.
Then we will move forward.
How are we comparing the strings here?
Yes.
So, Shivan, strings.
Okay.
Good question.
I will tell you how the strings will be compared.
So, first of all, tell me.
Will A+B, let's say A and B both are strings.
I say A is a string.
B is also a string.
Stringy version of the integer.
Okay.
Okay.
B+A.
First of all, does everyone agree that if I write B+A or A+B, they both will have same length?
## [11:00]
Yes or no?
Yes or no?
Does everyone agree that they both will have same length?
Because A+B and B+A are same length?
Okay.
Okay.
Okay.
Okay.
Now things will be compared.
How two strings are compared?
So, now question is how two strings are compared?
So, we have discussed this enough.
I think the first class of C++.
Right?
When we started learning programming.
Right?
So, how they are compared is.
So, let's say we have to compare these two strings.
So, our pointer will start from, first we will compare the elements at the first place.
In this case, 9 is bigger.
So, we don't even check further.
This is the answer.
This is the answer.
This is the answer.
This is the answer.
This is the answer.
This is the answer.
This is the answer.
This is the answer.
This is the answer.
This is the bigger one.
## [11:30]
But, let's say we have a string.
Does everyone agree to this?
Does everyone agree to this?
That they both will have same length?
Because A+B and B+A and B+A length is same length?
Okay.
Now things will be compared.
How two strings are compared?
But, let's say we have a string like this.
Let's say AB.
Let's say S1 is something like 99910.
And S2 is something like let's say 99910.
Something like this.
Okay.
Now you can see the first two elements are same.
So, we cannot say right now who one is bigger, who is smaller.
So, check at the next one.
Again they both are same.
We cannot say con, bada, con, chota.
Check at the next one.
Okay.
## [12:00]
Now they both are different.
This one is bigger here.
So, this S1 is the winner.
This is a bigger value.
S1 is a bigger value.
Does that make sense?
That how two strings are being compared?
They are compared based on sky values.
Right, Vishar?
Correct.
Sahi gara.
Yes.
Yes.
What you can do is.
After the concatenation process.
You can convert this data back to an integer.
Again convert this back to an integer.
Right.
And then I hope everyone knows how to compare to integers.
So, how can I compare it?
So, how can I compare it?
Because LANG doesn't allow this string comparison easily.
Right.
So, both are equally good.
Which we compare.
Is everyone here with this?
All good?
Great.
## [12:30]
But this approach gave TLE.
No, Vishar.
This approach should do.
This shouldn't give TLE.
This shouldn't give TLE.
Which method is more efficient.
I ran loop on both A and B till length A plus B as soon as find difference.
Internally.
Loops are running to concat these two things.
Right.
We have inbuilt functions to better utilize them for these functions.
Right.
So, what do we do?
What do we do?
Okay.
Okay.
So, what do we do?
Is everyone here with this?
All good?
Great.
But this approach gave TLE.
No, Vishar.
This approach should do.
This should not give TLE.
This should not give TLE.
This should not give TLE.
Which method is more efficient.
I ran loop on both A and B till length A plus B as soon as find difference.
Internally.
I ran loops on both A and B till length A plus B as soon as find difference.
## [13:00]
Internally.
Loops are running to concat these two things.
Right.
We have inbuilt functions.
So, better utilize them for these purposes.
The code will be much cleaner.
So, in an interview I will prefer writing code like this.
Okay.
I will replace this stuff with this single line.
And that would be good too.
That's the simplest and the best way to solve this problem.
We know this saying dry run.
So, we know which thing is not making sense to you.
Like during sorting.
The whole idea is ki.
Which element will come before which element.
That's the idea.
How to compare.
How to know ki in 9 paella hai ga, 3 paella hai ga.
That is the question.
Right.
In 9 paella hai ga, 34 paella hai ga.
In the order.
After concatination.
## [13:30]
So, what we are saying.
If you are 9 paella hai.
Whatever sorting is being used.
It can be merge sort.
Quick sort.
Selection sort.
Kuchh bhi.
If you have two elements compare gara hai ho.
They will be compared based on this criteria.
We will say.
Option A ma hai paas ka.
If we put this element first and then this element.
So, 39 ma ne goes case mein.
Second option can be.
It can be 9.30.
If I put this 9 first and 30 after this.
In this situation.
Better version is this.
9.30.
So, I will keep this 9 before this 30 in my array.
That's the idea.
And this comparator will help us sort the array.
That's the whole idea.
Main function.
Okay.
So, it will not make any sense.
## [14:00]
This is the continuation of the last class.
I will recommend.
Just look at the last class.
Okay.
Okay.
Great.
So, this covers our largest number 2.
Now, let's.
Quickly revise one more concept.
That will be very useful in today's class.
Okay.
Okay.
So, that concept is.
Let's see how many of you remember this.
Let's say we are given an array.
Which only contains 0s and 1s.
So, we have to sort the array that contains only 0s and 1s.
Any ideas on how we can solve this problem?
If you are given this array which only contains 0s and 1s.
How can you sort this array?
Yes.
We can use two pointers.
Perfect.
Yes.
We can use count sorts.
Great.
Great.
So, there can be many approaches.
## [14:30]
I will start with the first one.
That, what.
What.
How can you sort this array?
Yes.
We can use two pointers.
Perfect.
Yes.
We can use count sorts.
Great.
Great.
Great.
So, there can be many approaches.
I will start with the first one.
That, what.
The newbies will do.
What a layman will do.
What they will do is, first approach can be.
Which is very bad.
What they will do is, they will just use the inbuilt sort function.
They will just do sort a dot, begin a dot int.
Okay.
Yes.
If you are following this approach.
How much time this mode will take?
## [15:00]
How much time this approach will take?
If you use inbuilt sort function.
N log in.
Perfect.
This will take N log in time.
Okay.
So, now.
Can we do something better than N log in?
Yes.
Now, we just have two elements.
We have 0s and 1s.
So, the range is small.
The range is small.
So, can we apply count sort?
Can we apply count sort?
I think yes.
We can apply count sort.
We can definitely apply count sort.
Right.
How count sort can be applied here is.
First, we can count number of 0s.
Count 0s.
Count 1s.
And then place them back at the position.
## [15:30]
So, let's say in this case.
How many 0s do we have?
We have 3 0s.
Sorry, 4 0s.
1, 2, 3, 4.
So, in this case, C0 is 4.
Count of 0 is 4.
Count of 1 is how much?
1, 2, 3, 4, 5, 6, 7.
Okay.
Now, we have counted there are 4 0s and 7 1s.
So, in our array, we can write a loop.
What we can do is, we can just say, starting Mekya Garawa, put 4 0s in the start.
0, 0, 0.
And then put 1, 7 times.
6, 7.
Yes.
## [16:00]
Right.
So, how much time this count sort will take?
How much time this count sort will take?
This will be order n.
Yes.
So, this count sort will take order n time.
Yes.
Technically, what we are doing is, first we are writing a loop counting 0s and 1s.
For i equal to 0, i less than n, i plus plus.
What do we say here?
If a of i is 0, do c 0 plus plus.
Otherwise, do count 1 plus plus.
## [16:30]
And then, in the array, put back, let's say we maintain a pointer.
So, we will say, while for i equal to 0, c 0.
So, put c 0 times 0 in the beginning, a of ptr plus plus equal to 0.
Then, similarly, put 1s in the remaining places.
I hope this code makes sense to everyone.
That how we can apply count sort.
Yes.
I am coming to that.
I am coming to that.
But before going there, I hope everyone is aware about this approach also.
Yes or no?
Looks good to everyone.
## [17:00]
Yes.
So, this is order n.
Right.
So, i bar n key actually.
Right.
Then, a b c 0 times c 1 times.
So, this is totally n.
This will run c 0 times.
This will run c 0 times.
This will run c 1 times.
This will run c 1 times.
This will run n times.
So, if you total this up, overall time would be order of n plus c 0 plus c 1.
What is c 0 plus c 1?
This will be n, right?
So, this translates to, this will be 2 into n.
This will be 2 into n.
Okay.
Now, my question is, can you solve the same problem in a single pass?
So, this count sort is perfect, but this will take two passes.
This is a two pass solution.
This is a two pass solution.
This is a two pass solution.
Okay.
Okay.
Okay.
Now, my question is, can you solve the same problem in a single pass?
## [17:30]
So, this count sort is perfect, but this will take two passes.
This is a two pass solution.
This is a two pass solution.
Okay.
Okay.
Now, my question is, can you solve the same problem in a single pass?
So, this count sort is perfect, but this will take two passes.
This is a two pass solution.
This is a two pass solution.
Okay.
So, can we solve the same problem in a single pass?
Yes.
You know, what Malkias mentioned is correct.
We can do is, we can maintain two pointers, right?
We can maintain two pointers.
## [18:00]
Let's look at the idea.
Let's look at the two pointer idea now.
The better approach, the best one would be to apply the two pointers.
The two pointer approach.
Okay.
Now, we know, we need to sort the arrays of zeros and one.
So, can we say, all zeros should come at the front.
And all ones should go at the back.
Right?
That is how this array will get sorted.
Yes.
So, what we will do is, we will maintain two pointers.
One will be at index zero.
One will be at index zero.
Let's say this is our first pointer.
Let's call it L.
L is here, at the first place, right?
And our pointer R is there at the last place.
## [18:30]
Okay.
Done.
Now, we check what is present at L. Guys, at A of L, at the first place we have zero.
At the first place we have zero.
So, I think this zero is placed at its correct position.
Yes or no?
Yes or no?
Zero to front.
Yes.
So, can we say, till this point, can we say this element is sorted and we can move forward?
Yes or no?
Yes.
Yes or no?
Okay.
Now, at the front, at the front we have a one.
We have a one.
Now, is one present?
Is one placed at its correct place?
No.
This should be placed at the end.
So, what we will do is, we will swap this A of L with A of R. We will send this element
## [19:00]
at the back.
So, kind of we will swap this one with this one.
This one.
This one.
No.
This one.
This one.
This one.
No.
This one.
So, what we will do is, we will swap this A of L with A of R. We will send this element
at the back.
So, kind of we will swap this one with this one.
So, we will swap this one with the last one.
So, they both get swapped.
This one comes here.
This one goes there, right?
After swapping, what can we say?
Can we say now, this element has been sorted because this one has been sent by us from
the front.
## [19:30]
We can do R minus minus.
The part from L to R is yet to be sorted.
Right?
What to do at one?
Send one at the back and bring this element forward.
So, what will happen?
Zero will come here and one will go there.
After this swap happens, we can say, because we have sent this one ourselves at the back.
Now, this part is also sorted.
We can do R minus minus.
We can do R minus minus.
Yes.
Now, at front, we have a zero.
Zero should remain at the front only.
It is sorted.
Perfect.
Just move forward.
## [20:00]
Just move forward.
The array has been sorted till this point.
So, is everyone getting the idea that how the array is getting sorted?
I think we have done this already in one of the classes.
Yes, we know.
Two passes like we are traversing the array twice.
So, can we say what we are doing is.
We are saying, while L is less than equal to R.
While L is less than equal to R.
Can we say, if we get a zero at the front.
So, zero should remain at the front only.
So, we can just do L plus plus and we can move forward.
Otherwise, if at the front, we have a one.
What we can say, swap it with the last one and do R minus minus.
## [20:30]
Do R.
You have one.
You have one.
We say, one is one at the back.
So, we send this one at the back.
R is here.
Zero.
So, here is zero.
One is one.
What do we say?
This part hasn't sorted now.
This part has sorted now.
We have sorted.
We have sorted.
We have one.
This part is sorted till this point.
Okay.
We check in the next step.
L.
Here is zero.
Just move this L pointer forward.
Just move this L pointer forward.
Okay.
Now, at L we have one.
So, this one should go at the back.
So, we will send this one at the back.
## [21:00]
This one goes there.
This one comes here.
Swap happens.
And we will say, this element is now sorted.
This element is now sorted.
We can do R minus minus.
Again, we have a one here.
So, send this one at the back.
So, we say, because we have sent this one backward at the back.
So, this part also sorted now.
We can do R minus minus.
Okay.
Again, we have one only at this point.
So, we reach here.
We send this one at the back.
So, this swap happens.
And we say, this part is now sorted.
And do R minus minus.
At L we have one.
So, we send this at the R.
## [21:30]
So, zero comes here.
One goes there.
Right.
And we say, because we have sent this one here.
This one is also sorted now.
And R comes at this point.
Perfect.
Okay.
We have a zero here.
So, just move L forward.
And we are done.
And the process stops.
R has been completely sorted now.
Is this approach clear to everyone?
L starts from zero.
R starts from N minus one.
Any doubts in this approach?
Any concerns?
Why we are swapping one with one?
It is not easy.
Right?
So, what do you can do?
Let's sit.
## [22:00]
We have a simple running while loop.
This will be order of N.
Right?
This will be order of N.
Order of N.
Is this a single pass solution?
This is a single pass solution as well.
Okay.
So, we have a simple running while loop.
This will be order of N.
Right?
This will be order of N.
Order of N.
Is this a single pass solution?
This is a single pass solution as well.
This is a single pass solution as well.
We are traversing the array only once.
We are traversing the array only once.
So, it is a single pass solution.
It is a single pass solution.
Great to everyone.
Easy.
Nothing complex.
Right?
So, please make sure.
## [22:30]
In time, we have to sort the value of zeros and ones.
Go.
And never forget that.
This is a single pass solution.
This is a single pass solution.
It is a single pass solution.
So, it is a single pass solution.
It is a single pass solution.
It is a single pass solution.
So, it is a single pass solution.
It is a single pass solution.
It is a single pass solution.
It is a single pass solution.
It is a single pass solution.
Right?
So, please make sure.
In time, we have to ask you to sort the value of zeros and ones.
Never say this.
It is a single pass solution.
Start with count sort.
Then you can say we can do count sort.
But that will be a two pass solution.
We can do it in a single pass also.
If we apply the two-point approach.
We can say.
If we have zero, keep it at different.
## [23:00]
If we have one, we have to end.
And we have to sort it.
Okay?
Great.
Now, let's solve a variation on this problem.
Let's solve one variation of this problem.
Okay?
Now, the problem is.
The problem is.
We are given an array.
The problem is rearrange array.
Let's call it rearrange array.
So, question says.
We are given an array.
Okay?
And a value x.
Okay?
So, what we have to do is.
Rearrange the elements.
Such that.
## [23:30]
All elements.
Less than x.
Comes before all elements.
Greater than equal to x.
Now, let's see an example.
What does this mean?
So, let's say the array given to us is.
7, 8, 1, 5, 9, 5, 3, 4, 2.
Okay?
And let's say x is given to be.
X is given to be 4.
Right?
So.
And one more thing is given.
If multiple answer exists.
If multiple answers are possible.
Print n.
## [24:00]
You can find any rearrangement.
Or printing.
You have to change in the array itself.
But we have been .
So, print n.
Okay?
Let's call it finding.
Okay?
So, question says.
We are given an array.
Okay?
Array given.
Along with that.
X is given.
So, based on this x.
We have to do some rearrangement of the elements.
Such that.
All elements less than x.
It comes before all elements greater than or equal to x.
Hmm.
Okay.
So, one of the possible answers can be.
X is 4.
So, what we can say.
First of all, we have to place all elements less than 4.
## [24:30]
So, 7 is not less than 4.
8 is not less than 4.
1 is less than 4.
5 is not.
9 is not.
5 is not.
3 is less than 4.
4 is not less than 4.
It should.
It is greater than or equal to 4.
2 is less than 4.
Right?
So, first we have kept all elements less than 4.
Now we have to keep all elements greater than or equal to 4.
So, remaining elements would be.
This 7, 8, then 5, 9.
Then again 5.
Then again 4.
So, this is one of the possible answers.
This is one of the possible answers.
Right?
Some more possible answers can be.
Now what can happen?
We just wanted all elements less than 4 should come first.
## [25:00]
Well, sorry less than 4 elements are there.
First all elements less than x should come.
Then all elements greater than x, greater than equal to x should come.
Right?
As I was given.
Now, I can say here, here elements are from the shuffle because I can say this part.
So, in this case, the first group is something like this.
This is the first zone, which is less than 4.
And the second zone, which is greater than or equal to 4.
Right?
So, one more possible answer can be.
It can be 1, 2, 3 also.
It can be also shuffle.
So, let's say we have 5 here.
And 7 here.
## [25:30]
Maybe 9 here, 8 here.
Okay?
This is also one of the possible answers.
So, rearrange these elements in such a way.
All elements less than x comes before all elements greater than equal to x.
Is the problem statement here to everyone?
Yes?
We have to find any one rearrangement such that this rule is being followed.
This rule is being followed.
Okay?
Okay.
So, guys, what is the first approach that comes to your mind?
How can you solve this problem?
But taking one extra array.
Okay?
Yes, you are going correct.
We can apply two-pointed.
But before two-pointed, let's look at one solution.
## [26:00]
That is the first solution that comes to everyone's mind.
That is two loops, right?
So, I think we can write two loops.
First, we can traverse on the array.
So, let's say we say for i equal to 0, i less than n, i plus plus, right?
Traverse on the array.
like the first one that comes to everyone's mind, that is two loops, right? So I think
we can write two loops. First, we can traverse on the array, right? So let's say we say for
i equal to zero, i less than n, i plus plus, right? Traverse on the array. You can say,
if a of i is less than x, right? You can just print this a of i. And you can write one more
loop to print the remaining elements. So this first loop will print in this case 1, 3 and
## [26:30]
2. This first loop will get printed. Then in the second loop, what will happen? This 7,
8, 5, 9, 5, 4 will get printed. What we want. Yes. Is this code giving sense to everyone?
Is this idea to everyone? That if you were asked to print, we can simply write this kind
of code. Yes. Okay. But let's say the interviewer asks us, the requirement is that you have to
make changes. You have to make changes in the actual array. So at the end of the process,
## [27:00]
so what we will get in our code is, let's say we are getting a function. So that is void rearrange.
We are getting one array here, we are getting one array here, right? And we are getting the
size and along with that x. Based on which we have to rearrange the data. So it says make
changes in the original array. That is required. Do not print. It says, don't print. Make in
## [27:30]
the original array. That's how we can do this. How we can do this? With this approach, how
we can do this? Naresh asks, sir, why not array of i less than equal to x first and array
of i greater than x in the second? Because Naresh, question ki demand. I hope this makes sense.
Yes. Yes. So when I say ki, aapko same hi array me change karana hai. This is a, there
is a term for this that is in place, right? You have to solve this problem in place in the
## [28:00]
same array. In place means in the same array. Yes. If we follow this approach, can we directly
write, maintain, let's say a pointer and then do pointer plus plus and make in the original
array. Will that code work? Can we approach work? If we follow this kind of approach? Yes or no?
No? Yes. Two pointers are equal ho jayega. But before I go there, I just want to discuss.
Okay, log nai to fassi raihengi, right? Yes, Saurabh, you are right. You are right.
Saurabh is sahiya. Saurabh galat kaya raha hai. Okay. I think this first error should
be clear to everyone. Because Iko samajh aagya hooga. Now my question is, because we want
## [28:30]
to make changes in the original array, in the actual array, thik hai. So we know, if we
want to make changes in the original array, what we can do? We can maintain a pointer here.
Let's say PTR equal to zero. And instead of we print, we can do A of PTR plus plus equal
to A of i. Guys, will this approach work? Chai approach work karegi? What do you think?
## [29:00]
Yes, I would say yes. This will not work. Let's say why this will not work. Okay, that's
why I'm going to discuss this. Thik hai, kya ho guys, case mein? You have this array
with you. Right? Abhi aapka jo i point rahe, woh khaan par hai? i yaha par ho ga, right?
At this point, here is your i. Okay. Your PTR, which is responsible for filling the elements,
is also here. It's also here. Right? What do you say? Is A of i less than x? No, it is
## [29:30]
not less than 4. So move your i forward. Less than 4, nahi. Less than 4, yes.
So kya garo? Add this PTR, overwrite this value as 1. And do PTR plus plus. Hmm. Guys,
do you see a problem here? Yaha par kya dekket hui? Data will be lost. Oh, 7 top gaya
hogga na, Misha ke liye? 7 will never come back. 7 will never come back. Right? So in this
case, data will be lost. Hence, making changes directly won't work. But instead, if we were
## [30:00]
maintaining one extra array, agar am ne array let's say b le liya ho ta, if we would have
done this stuff, ki agar aap isi array b mein katte raho ya push, ya push back katte raho,
that will work. This can be fixed using a temporary array. Right? And then at the end, copy
back again from that array. Yes? But doing this, doing this will take some extra space. Some
## [30:30]
extra space will be taken. That is the con of this approach. This space of n time perfect,
that is required. But the space goes up, the space goes up to order n as well. Now guys,
our goal is, can we solve this problem in constant space? Can we solve it in order n time and order
that is our goal? Everyone clear to this point? Yes. Okay. Now, if I think you must have guessed
## [31:00]
this, you must have guessed this. As because I have discussed this exact same question,
okay? But agar aap a question randomly milta, then how will you think of sort zero value approach?
Let's discuss that. Guys, if you think here, we want to kind of form two groups. We want
## [31:30]
to form two groups, right? One group is less than x, second group is greater than equal to
x. Right? So, it is kind of, can we say, the elements who are good should come at the front.
The good elements should come at the front, and all the bad elements, all the bad elements
should go at the end. Something like this you want to do? Right? If you think it is, if
## [32:00]
I say what is good, good means less than x, good means less than x. Is it not similar
to we are saying that, we want to, let's say, if I call them zero, I want to keep all zeros
first, I want to keep all zeros first, right? And then we want to keep all ones at the end.
So, is everyone able to relate with this? See how this is similar to the sort zero one
kind of problem? Yes? Okay. Now, what we'll do, what we'll do, let's look at this array,
let's look at this array. So, we will maintain two pointers, the best approach is maintain
## [32:30]
two pointer sides. So, here is our L, here is the L pointer, here is the R pointer, right?
So, value of x is 4. So, we are at the beginning. Guys, where this 7 should go? This 7 should
stay at the front or should go at the back? This should go at the back. So, we'll swap
this with the right one. We'll swap this 7 with this 2. And say, we have sent 7 at its
correct place, this 7 part is now sorted. This part is done. It is correctly placed.
## [33:00]
Do R minus minus. Okay? Then, L. L we have 2, right? So, this 2 should present at the
front only. That's great. So, just do L plus plus, we can say, the first part
is sorted. This part is sorted. Right? So, similar kind of strategy, a similar kind
of strategy, what will change in the code? I can bring that same code. We can say, if
the number is good, if it should stay at the front, move forward, otherwise swap and do
R minus minus. So, in this code, guys, what needs to be changed? What needs to be changed?
We only need to change this single condition, that if this element is less than x, keep it
## [33:30]
at the front. Otherwise, move it at the back and do R minus. Any questions? Any doubts here?
What about I remember? Let's complete the diagram. I'll complete the diagram. Okay. Now,
we have 8 here. We have 8. So, where this 8 should go?
It is greater than equal to 4. Right? So, we'll send it at the back. So,
we can say, this 8 is also now correctly placed. This 8 is also now correctly placed.
At the front, we have 4. So, it is greater than equal to 4. So, this must be at the back.
## [34:00]
So, 3 will come here. 3 will come here. And 4 will go there. Right? We can say,
till this part, the data has been sorted and we can do R minus.
At front, we have 3. That is perfect. That means you can just do what? You can do L plus
plus. At 1. Perfect. One should be at the front only. That's amazing. This part is sorted. Just
do L plus plus. Then 5. 5 should go at the end. So, we'll swap it with the last element. That
is 5. So, they both get swapped. They both get swapped. 5 was here. We said, because we have
sent a 5 at the end, this part is also sorted. We can do R minus. Great. Again, this should
## [34:30]
go at the back. So, the 9 comes here. 5 comes here. We say, this part is also sorted now.
And we can do R minus minus. So, this last element, 9, should go at the end only. So, it
will get swapped with itself. And we can say, this part is all sorted now. And we will do
R minus minus. And the process stops. And the process stops. Okay? Is this clear to everyone
that how this approach is working? How this idea is working? Yes? So, if both of them are
## [35:00]
equal, so swap actually, we will do R minus minus. It is clear to everyone. So, here
we will do R minus minus minus. So, guys, if you look at the arrangement we have got, it
is not in the relative order, which was given. So, it is not in the relative order which was
## [35:30]
given. So, it is not that we have said that the answer is always given. And then 7, 8, 5,
9. So, this relative ordering can be changed. So, it is mentioned if multiple answers are possible,
find any. So, I am not sure about the name, but I know the idea. All right? Clear to everyone.
## [36:00]
Nothing fancy, super simple stuff. Simple sort zero one type of problem only.
Arrangement. What is the concern? What is your concern? What arrangement?
It is mentioned in the question that you can return if multiple answers are possible, find
any. Find anyone. Okay? Got it? Okay? I discussed already in the example only.
## [36:30]
That rule should be followed.
Now, let's move to the next problem. Next problem is a little bit the same version of this. But before
## [37:00]
we do that, I just want to ask you one question. Okay? So, this question is called pivot rank.
I will talk about what is pivot. Question name is pivot rank. Okay? So, question says,
problem says that we are given an array of size n and an integer x.
## [37:30]
So, we need to find the correct sorted position for x. So, in this x will be part of the array.
Okay? For example, the array given to us is 7, 1, 5, 2, 3, 10, 11, 6, 4, 9. Okay? Let's say x is given to us as 7.
Now, what we have been asked is that when you sort this array, what will be the correct sorted position for x?
## [38:00]
So, if I sort this area, if I sort this area, that will be what? After sorting this will become...
So, 1 will come at the front, then 2, 3, 4, 5, 6, 7, 9, 10, 11. Right? So, after sorting, we know the correct sorted position for 7 is this one.
We can find its index. Right? So, its index is how much? So, it is index 0. Index 0, 1, 2, 3, 4, 5, 6, 7, 8, 9. Okay?
## [38:30]
So, the correct answer, guys, would be 6. In this case, the answer should be 6. The answer should be 6.
So, how can you solve this problem? What will be your first idea?
What will be your first idea? Can you simply sort the array?
And wherever you find the element x, that will be your answer, right?
## [39:00]
First approach can be that you can just sort the array normally.
You can sort the array. And then you can just find the index of x in the sorted array.
Guys, how much time this approach will take? How much time this approach will take?
So, sorting will require how much time? N log in time.
And this finding part. Even if you apply binary search. This will be log n in binary search or order n if you apply linear search.
Or this can be log n also if you apply binary search. Because the array is sorted. Okay?
## [39:30]
Still, if you add these up, so this term is the dominating term. So, the total time taken would be
N log in. Yes, this will be N log in.
Now, my question to you is, can you guys just find the sorted position for 7, not for everyone?
If we sort, we are finding this answer for everyone, every element in the array.
But we only wanted the answer for this 7. For this 7. Is there any better approach than N log in?
## [40:00]
Yes, sign us given the correct answer.
Swapping. Do we even need to swap?
Do we even need to swap guys?
We only need to swap the index.
When we sort the array, we need to swap out 7.
Guys, think around something counting.
So, if we are sorting the array. So, my observation is, if we are sorting the array.
The point is, now 7 has come in front.
So, 7 should stay at the front only.
## [40:30]
Who is stopping us for this 7 to stay at this position?
The elements below it should come first and then 7 will come.
Yes or no?
The elements below 7 should come first.
We can say, elements less than 7 should come first.
Then 7 will come.
So, can I say, if I just count, if I just count
elements less than 7.
So, I will get how many elements?
## [41:00]
1, 2, 3, 4, 5, 6 elements.
Even if you traverse in the array.
So, we will say, this 1 is smaller.
This 2 is smaller.
3 is smaller.
Right?
6 is smaller.
4 is smaller.
You got how many elements?
1, 2, 3, 4, 5 elements.
I have written something wrong here.
1, 2, sorry.
1, 2, 3, 4, 5, 6 elements.
5 is also smaller, right?
We got 6 elements.
So, can we say, these 6 elements will come before 7 and then 7 will come?
So, 6 elements are smaller.
So, that means, 7 will be present at this index 6.
## [41:30]
So, is this question same as saying,
answer is nothing but count of elements less than 6.
And this thing can be done simply in how much time?
In a single pass.
Yes, this can be done in order n time.
Order n time.
Is this clear to everyone?
Any doubts?
Any questions?
Do we even need to swap anything?
Is counting enough for this?
Counting is good enough, right?
## [42:00]
Simple explanation, right?
So, sometimes the question might look very difficult, might be very tricky.
But, if you look at it carefully, if you make certain observations, it is very simple, right?
So, we have done this before starting in DSS, we have done this introduction to programming, right?
So, the statement has changed.
So, the statement has changed.
Okay.
This is just order n.
All right.
Now, we have learnt these two concepts, pivot rank and this rearrangement type.
Let's now learn about quicksort.
Let's start learning about quicksort.
## [42:30]
Before I go to quicksort, does anyone has any questions up till this point?
Upon this rearrangement or this pivot rank?
Yes or no?
Yes?
Okay.
Next, guys, we have to learn about quicksort.
Before quicksort, let's also learn about quick partition.
Now, what is meant by partition?
What is meant by partition?
Let's see.
We are given an array.
## [43:00]
And this time, you take the pivot element or the x that we have taken in the first question.
Take pivot.
Take first element as the pivot.
And do rearrangement.
And do the following rearrangement.
So, what we will say is, all elements less than x.
All elements less than x should come first.
All elements bigger than x should come after this.
## [43:30]
And x should come in the middle part.
So, x should come in the middle.
All elements less than x should come here.
All elements greater than x should come here.
This is our goal.
So, it is like somewhat the combination of the previous two questions that we have solved.
Let's take an example.
Let's say we want to do quick partition.
We want to do partition for this array.
For this array.
Now, what do we want?
Let's look at the first.
First, all elements less than x should come.
## [44:00]
So, less than x.
What is x here?
x, the pivot.
Or the thing.
Or the element who is the decider.
The king.
To decide elements.
That is the pivot.
Pivot is same as x only.
So, in this case, you have to take the pivot or x as the 7.
This 7 is the king.
This 7 should come here in the middle.
And all elements less than 7 should come here.
All elements more than 7 should come on the right.
That's the goal.
And these elements can be in any order.
Doesn't matter.
So, one possible arrangement could be that.
## [44:30]
You can keep 7 here for now.
We'll start reversing from this part.
So, 1 should come in the left side.
So, 1 comes here.
5 then.
5 also comes here.
2 comes here as well.
3 also comes here.
Then 10 goes there.
10 goes there.
11 goes there.
Then 6 comes here.
4 comes here.
9 goes here.
This is one of the possible arrangements.
This is one of the possible arrangements.
I think these elements can be shuffled among themselves.
These elements can again shuffled among themselves.
So, again, goal is same here.
We have to find any possible arrangements.
If multiple answers are possible, find anyone.
## [45:00]
So, is the problem created every one?
Is the question created every one?
That what we have to solve this time?
So, this is the previous question that we have to solve this time.
So, this is the previous question that we have to solve this time.
We have to find any possible arrangements.
If multiple answers are possible, find anyone.
Find anyone.
So, is the problem created every one?
Is the question created every one?
What we have to solve this time?
So, this is the previous question that we have to solve this time.
So, if we have to solve this problem,
we need to rearrange data based on that.
This is what we have to solve.
X will be same as the first element of the array.
## [45:30]
First element of the array.
And a little bit of change.
If we have to solve this problem,
then we have to solve this problem.
The question is how we can solve this problem?
How we can find such a rearrangement?
How we can find such a rearrangement?
Do not worry about duplicates for now.
Let's avoid duplicates for now.
We will discuss about duplicates also.
But for now, assume that everyone is coming only once.
Right, perfect.
First of all, we want this kind of thing.
All elements less than X should come here.
## [46:00]
All elements greater than X should come here.
So, can we apply the two pointer approach in this part of the array?
Then we will see how to insert this 7 at its place.
Let's solve this in parts, right?
So, what we will say, we will ignore this 7 for now.
We will say our L pointer that starts from here.
L starts from here, from this location.
R starts from here, at the last place.
Now, ignoring X, ignoring X, you can put greater than equal to X also.
## [46:30]
Now, ignoring this 7, can we do this kind of rearrangement?
Ignoring this 7, can we do this rearrangement in this part of the array?
Yes, we can do it.
What we can say?
This L starts from what?
It starts from index 1.
R starts from n minus 1.
What we can say?
While, L is less than equal to what?
If A of L is less than X.
## [47:00]
X came here.
A of 0.
Or let's call it pivot.
Pivot is here.
What?
It is A of 0.
It is A of 0.
If this is A of L is less than pivot.
So, it should remain at the front only.
At the front only.
Just do L plus plus.
In this case, we do L plus plus.
Smaller L plus plus.
Smaller L plus plus.
Smaller L plus plus.
We get a bigger value at this point.
So, this should go at the end.
Here, rearrangement has already been done.
Until this point, rearrangement has been done.
## [47:30]
10 is bigger.
Send it at the end.
We will say the same approach.
You just swap this.
You just swap this.
A of L with A of R.
And do R minus plus.
Done.
So, if you send this 10 at the end.
9 comes here.
10 goes at the back.
And we can say 10 is also now properly rearranged.
Then 4 comes here.
9.
9 is again in the second category.
So, it should go at the back.
So, 9 goes at the back.
4 comes in the front.
We can say this 9 part is also now rearranged.
At L we have a smaller value.
## [48:00]
Perfect.
Great.
Do L plus plus.
Here, you have what?
You have a bigger value.
Send it at the back.
Swap it.
So, 6 comes here.
11 goes there.
Right?
We can say 11 part is now sorted.
Do R minus plus.
Now, 6.
It is smaller.
So, remain in the first part only.
So, just do L plus.
This part is sorted.
And do L plus plus.
And we stop it.
And we stop it.
Is everyone clear till this point that how this arrangement is being done?
We have done this already 2-3 times.
## [48:30]
All good till this point?
I think we are very close to solve this problem.
Right?
Now, only the last step is.
Can we say that this is the whole part?
This part is already now less than x.
This part is already greater than x.
It is already now greater than equal to x.
Right?
Now, tell me guys.
What will be the right thing to do here?
Where I should move this 7.
Where I should move this 7.
So that we can finally return the answer like this.
So, this is possible.
## [49:00]
So, this is possible.
Let me know.
Yes, I think we should swap.
Next step should be that we should swap.
a of 0 with a of r.
Right?
Now, this 7 will be the last one.
What will happen?
So, 6 will come here.
6 will come here.
And 7 goes there.
Now, if you see properly.
Yes, have we got our answer.
That all the limits of x are here.
All the limits bigger are here.
All the limits bigger are here.
## [49:30]
And finally, x is in the middle.
x is in the middle.
It is the king, right?
It is here in the middle.
And all the limits below it are on the left side.
All limits bigger are on the right side.
That's exactly what we wanted.
So, one last line of the right is.
Last step is swap a of 0 with a of r.
Is this idea clear to everyone?
Any doubts?
Any concern in this?
Yes, sir, Rabindra.
That's I have written l less than equal to r.
## [50:00]
Tabi, we have written l less than equal to r.
Tabi, I have written l less than equal to r.
If you write less than there, can be certain problems.
You, your one doubt can come to your mind.
Sir, why didn't you write l here?
Why always r?
It will come here.
Yes, it will come here.
Let's discuss.
Because, can we say, because we are saying
this root will run until when?
So, let's say,
This part is less than x.
Already sorted.
Then, this part is right.
Greater than equal to x.
Now, the last element is left.
L is here.
## [50:30]
You can say,
L is pointing here.
L is also pointing here.
L is also pointing here.
Now, there can be two cases.
First case can be.
That these elements are left.
Should go in the first group.
And first, this element is less than x.
So, if this element is less than x,
then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
## [51:00]
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element is less than x?
Then what will happen if this element goes in the second group?
## [51:30]
Then what will do?
It will swap it with itself and r minus minus will happen.
Yes?
So we can say this red group will get extended here and r minus minus will happen.
That means l stays at the same red point because of that question mark, right?
And r comes one before it that is the last element of the green part.
In both the scenarios, we should swap pivot with this a of r.
Pivot with this a of r.
That's why guys, this less than equal to r is important.
That's why this l is less than equal to r is important.
## [52:00]
Okay?
Is this clear to everyone?
What if actual position of sin is less than x?
We will discuss that.
We will discuss that.
We will discuss that.
Then we will discuss that.
We will discuss that here.
We will discuss that.
All good till this point?
Okay.
Now we are saying that what if 7 was the largest element.
Let's verify this.
Let's see if we didn't have 11.
## [52:30]
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
## [53:00]
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
## [53:30]
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
We didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Let's see if we didn't have 11.
Now where this 7 should go.
This 7 should go at this.
R would be always at this last green element.
Then we will be always at the last green element.
## [54:00]
So again swap this 6 with 7 and we are good to go.
And we have got our answer.
This part what is here?
Everyone here is less than x.
Here is x.
And after this all the elements are greater than equal to x.
Sun looks good.
Who is asked?
But loop will end.
We need to add condition after y loop right?
Condition why don't we need to add condition after y loop right?
Condition why don't we need to add a loop right?
Condition why don't we need to add a loop right?
Is case me r to move away.
You know r state there itself.
Deku here par kya hotar always.
7 here ha tha.
6 here par tha right?
## [54:30]
What happened?
We were here.
L started from at this point.
It is smaller.
Move forward.
You do L plus plus.
Yaha par bhi L plus plus.
L plus plus.
L plus plus.
L plus.
L plus.
Right?
So L n where pohonth ghiya.
This y loop is complete.
You come outside.
Are you still at that point only?
This is the whole idea.
Okay.
Guys, if now someone asks you.
After this process has been done.
Where, what is the location?
## [55:00]
What is the location of this x?
Location kaha par hoogis ki?
Anyone tell?
Kaha par location hoogis x ki?
Which index?
When you have to place ki right?
That will be r.
When you have to place ki right?
That will be r.
When you have to place ki right?
That will be r.
When you have to place ki right?
This last step.
Can we say?
From.
0 till r.
L till n minus 1.
So 0 till r we have all the elements which are less than x.
At this point we have all the elements greater than equal to x.
This is x.
This is r.
We are swapping.
## [55:30]
A of 0.
Or this is let's say.
1.
Not.
Yeah.
As a 1.
So last step.
Is it less than x and less than equal to x?
Just swap this with a of r.
And we are done.
So this pivot.
Will now be at index r towards the end.
Index r towards the end.
Okay.
Guys, is everyone clear with this idea that how this code is working?
How we are able to rearrange data in this format?
So this code is helping us rearrange the data in this format.
In this format.
Yes.
Guys, do you think there is any benefit of doing this process?
## [56:00]
Just if you look at this array.
What has happened after this step?
Is technically what we can say?
Can we say this 7 has now been sorted?
What do you think?
Let's make some observations here.
After the.
Let's say once we have done this.
Once we have done this thing.
Can we say after this partition.
Let's write some observations.
After this partition.
## [56:30]
That's what has happened.
Okay.
Can we say x has now been placed at its correct sorted position?
Does everyone agree with this?
Now x has been placed at its correct sorted position?
Yes or no?
Yes or no?
Can we say?
We have now sorted this element of the array.
We have given up the array.
We have given up the array.
We have given up the array.
We have given up the array.
We have given up the array.
We have given up the array.
We have given up the array.
We have given up the array.
We have given up the array.
Which part of the array needs to be sorted.
Which part of the array needs to be sorted?
Which part of the array still needs to be sorted?
This part of the array still needs to be sorted?
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
## [57:00]
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
This part of the array needs to be sorted.
But guys tell me one thing.
Tell me one thing.
I can say after the partition has happened.
After this partition, the left part and right part can be sorted independently.
## [57:30]
Yes or no?
That means left will remain only in the left part.
Right will remain only in the right part.
Yes or no?
Does everyone agree with this?
After this partition, the left part.
Now the elements here.
For example.
After this partition.
## [58:00]
Yes.
Now we know this part of the array is not sorted.
This part is also not sorted.
This part is also not sorted.
Now can these two arrays be sorted independently?
Is it possible that the element is here?
Or the element is here?
No.
Right?
After sorting.
These elements are here.
They are here.
They are here.
Does everyone agree to this?
Yes.
After this partition.
Left will remain left.
Right will remain right.
That is the whole idea of quicksort.
## [58:30]
That is the whole idea of quicksort.
So what quicksort says is.
What quicksort says.
So I write the code.
And then explain side by side.
What quicksort says.
So quicksort says.
You want to sort the array.
Right?
So you have a function void.
Quicksort.
You will receive an array.
And the range that you want to sort.
So.
We want to sort the entire array.
So I have an LN array.
Right?
So in the main function.
In the main function.
We take input of N.
We take the input of the array.
Right?
We take these inputs.
And then we say.
We need to apply quicksort.
To this array.
Starting from index 0.
Till index N minus 1.
## [59:00]
Okay?
We need to write quicksort function.
Similar to merge sort only.
And then after sorting print the array.
When you come back.
Okay.
Now.
What quicksort says is.
What quicksort says is.
That you call.
Up partition method.
Okay?
Call up partition method.
For the entire array.
LCI.
We need to apply quicksort.
To this array.
Starting from index 0.
Till index n minus 1.
Okay?
We need to write quicksort function.
Similar to merge sort only.
The entire array.
LCI.
I am going to call.
This will return us.
The.
Pivot index.
This will return us.
## [59:30]
The pivot index.
This will return us.
The pivot index.
Now.
What is this partition?
This partition is same as.
This part.
This quick partition.
When we have here.
Partition based on the.
First element.
The first element.
This is the partition.
We have something like this part.
Pivot here.
Right?
All elements should be at the left.
Bigger elements should be at the right.
Okay?
So let's see.
We now know.
Here.
This pivot index.
Whatever pivot index.
We got here.
This element is sorted.
This element is sorted.
Right?
Now we need to.
Sort these arrays.
## [60:00]
These two arrays.
Independently.
Independently.
Right?
So what is this array?
This left part is what?
This left part is.
The array.
From L.
To pivot index.
Minus one.
Because.
Pivot index.
To sort.
Now.
We have to sort.
This remaining part of the array.
And this remaining part of the array.
Right?
So we will say.
Quick sort.
Apply the same logic recursively.
Again do partitioning.
For the left part.
And again do partitioning.
For the right part.
What is the right part?
Right part is.
Starts from pivot index.
Plus one.
## [60:30]
Goes till r.
Goes till r.
Right?
That's it.
And when do we stop the recursion?
We say.
When we have only one element in the array.
If L is equal to r.
Or all elements are finished.
So we can say.
While if L is greater than equal to r.
In this case.
You can return.
The array is already sorted.
Zero or one element is there.
Zero slash one element is there.
Is everyone able to understand this idea.
That how this.
Quick sort logic is working.
Is everyone able to understand this idea.
That how this.
Quick sort logic is working.
Is everyone able to understand this idea.
That how this.
Quick sort logic is working.
Is everyone able to understand this idea.
That how this.
Quick sort logic is working.
## [61:00]
Is everyone able to understand this idea.
Is everyone able to understand this idea.
That how this.
Quick sort logic is working.
Is everyone able to understand this idea.
Is everyone able to understand this idea.
How this.
Quick sort logic is working.
Yes.
So what we are saying is.
If you call this partition method.
What that partition will do is.
Ki.
It will take.
The first element as pivot.
So.
What changes we have to make here.
Let's discuss this also.
What changes we need to make.
In this partition function.
So I will paste this.
So let's call this.
The partition function.
It will receive an array.
It will receive L and array.
Okay.
## [61:30]
Okay.
Okay.
Okay.
So let's call this.
Partition function.
It will receive an array.
It will receive L and array.
Okay.
Okay.
Okay.
So now.
What is happening.
Let's discuss what is happening.
So guys.
Instead of taking pivot.
As A of zero.
Now.
What should be our pivot.
From this array.
It will take the first element of the current array.
What would that be?
That would be A of L.
That would be A of L.
Right.
This would be A of L.
## [62:00]
This would be A of L.
Right.
Should be starting from one next place.
One next place.
Right.
Okay.
So.
This L and R and this L.
We can get confused.
Right.
So let's use maybe some variables.
I and J for this.
Or maybe start or end for this.
Okay.
So.
If it will be A of start.
Now the partitioning may gather in them.
L will start from.
Start plus one.
R will be initially at the end.
Now the same thing happens.
Right.
We swap.
With.
Start now.
And return this R.
## [62:30]
That's it.
Is everyone able to understand this partition logic?
I have just made very few changes here.
So it was firstly solving for.
The full array.
That is from.
Zero to N minus one.
I have just.
Let's say modified this to handle.
A particular subarray from L to R.
Or from start to end.
Only that thing has been changed.
Okay.
Rajan coming to that.
Just give me two minutes coming to that.
Guys.
Any doubts here?
Any doubts in this part?
Does this make sense everyone that how partition is working?
## [63:00]
Yes or no?
Yes.
Does method of.
Yes.
That will change.
Yes.
That will change the TC.
I'll discuss that.
I'll discuss that.
But.
If I ask you about the basic idea.
That how this will be working internally.
I'll discuss that.
I'll discuss that.
But.
If I ask you about the basic idea.
That how this will be working internally.
There are some small small things to be discussed.
I'll discuss that.
Like the.
The.
Fundamental idea.
Is that clear to everyone?
That is this partition process.
This is the main thing about quicksort.
Okay.
So.
We can do a small try-in for this.
Let's do a small try-in for this.
Let's see how quicksort will work.
## [63:30]
If we have to sort this array.
Right.
Initially our L and R values are this.
Okay.
We call this partition function.
We call this partition function.
Okay.
So this applies the partition in this whole array.
Right.
So partitioning will happen.
Firstly.
It will rearrange for this part.
Elements less than X.
And greater than equal to X.
And then insert X at the right place.
This will do.
Okay.
How this will happen.
We will say.
Aap e L ko rukho yaha par.
At the first place.
Keep one L here.
Keep one R here.
Right.
Okay.
This L is what.
As compared to probability is less than 7.
Yeh rehenna chih ghe.
Move this forward.
So time move forward.
Move forward.
Move forward.
## [64:00]
Yeh.
This should go at the back.
So swap karo ghe ap.
So swap karo ghe ap.
9 comes here.
10 goes there.
We will do R minus minus.
Same thing.
Right.
Then 9.
Again should go at the back.
So 4 comes here.
9 goes there.
R minus minus.
Done.
Then 4.
Move forward.
11 is bigger.
Swap.
6 comes here.
11 goes there.
Do R minus minus.
Same thing.
Right.
Then 9.
Again should go at the back.
So 4 comes here.
9 goes there.
R minus minus.
Done.
Then 4.
## [64:30]
Move forward.
11 is bigger.
Swap.
12 goes there.
Do R minus minus.
What is 6?
6 is smaller.
So L plus 2.
Done.
Yehaan tak.
All elements less than XR till this point.
Bigger than XR till this point.
Swap kawing last name.
A of start ko bise.
A of R se.
So what will happen?
This 7 will go here.
And 6 will come.
Done it.
Guys.
Has the partition happened till this point?
Can we say?
Yeh 7.
This 7 has now been perfectly sorted.
And now we need to independently sort this part.
## [65:00]
And this part.
When we come back.
We have the index of this 7 with us.
Index of 7 with us.
Right.
Now you apply quick sort for this part recursively.
And you apply quick sort for this part recursively.
We will take this 6 as the pivot.
We will do partitioning of the pivot.
Right.
Now we have the same logic.
6 is here.
R is here.
Right.
Okay.
1 is smaller than 6.
So move forward.
Smaller.
Move forward.
Move forward.
Move forward.
Move forward.
## [65:30]
Move forward.
Move forward.
So done.
So place the 6 now at this location of R.
6 is here.
6 is here.
4 is here.
Can we say?
Now this 6 has also been sorted.
Right.
Now recursively call for the left part and the right part.
Right part is already empty.
Right part.
Left part is here.
Again we have the same logic.
Try to place 4 at its correct place.
So what we will say?
So what we will say.
There is the same thing.
1 is here.
1 is here.
Now we are solving for this array recursively.
Does this make sense to everyone?
## [66:00]
How recursion will help us complete the problem?
We have done recursion already.
Many times.
This will actually keep on putting all elements at its correct place one by one.
So now 4 is here.
Then let's say 1 is here.
1 is here.
Then 2 is here.
And so on.
And eventually the array will get sorted.
Eventually the array will get sorted.
Got the idea?
How this will be working?
So what quicksort says is.
That first of all your full array.
Do a partitioning of that.
Put this 7 at its correct place.
Then apply the same partitioning for left part and right part independently.
Put 4 at its correct place.
Then put that at the correct place.
And so on.
Everyone will be placed at the correct places.
Hence this quicksort.
This quicksort will sort the array.
This will sort the complete array for us.
## [66:30]
Sort the complete array for us.
Make sense?
Now talking about the time complexity of this code.
How much time this code will take?
Guys, do you feel this is somewhat similar to merge sort?
Initially we had an array of size n.
Then what we said?
That we will divide this array into two halves.
That we will divide this array into two halves.
We will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
A left part and a right part.
Let's say what can be the best case.
The best case is that we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
## [67:00]
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So we will divide this array into two halves.
So let's say what can be the best case.
So let's say what can be the best case.
The best case can be.
Initially you have any elements and then after partitioning.
After partitioning you have half elements here approximately.
And half elements here approximately.
And half elements here approximately.
Again when they will break down recursively.
We would want half element goes here.
And half element goes here.
So here also half element goes on the left part.
Half element goes on the right part.
And so on.
This can be the best case can be partitioning here.
That is happening in a balanced way.
Equal elements.
## [67:30]
Let's say we had one, two, three, four, five, six, seven, eight, nine, ten.
So five elements left.
Five elements right.
Same same.
Almost equal elements on both sides.
So if you are getting this kind of structure.
Now it is same as same.
that is happening in a balanced way.
Equal elements, let's say, we had 1, 2, 3, 4,
5, 6, 7, 8, 9, 10. So, 5 elements
left main, 5 elements right main. Same same
almost equal elements
on both sides. So, if you're
getting this kind of structure,
now it is same as saying,
solving for n, is what?
First, you do partitioning, that will take
how much time? That will take
order n time to do partitioning.
## [68:00]
And, if it is being divided
into two equal halves, let's say,
okay, let's say it was,
let's say, left size, left side
has k elements,
and right side will have how many elements?
It will have n minus k something,
or n minus k minus 1 elements.
So, you can say,
time taken to sort the entire array would be
first order of n, order of n y, to do this
partitioning step, for this partitioning step.
How much time? This will take,
this will be t of
size of this part, time of size of this part.
## [68:30]
This is
t of k
plus size of this right part
right part, this is
t of n minus k minus 2.
This is the
left, right.
The best case would be that
they both are equal.
They are equal.
Equal,
approximately, n by 2, n by 2, right?
So, if it is n by 2, n by 2,
this equation
becomes
same as Merzsort, yes or no?
## [69:00]
This becomes
same as Merzsort,
2 will come here like this.
So, if it is like Merzsort,
this will surely take,
how much time this will take?
Order n log in time.
Order n log in time.
Take it?
Is this best case clear to everyone?
Is this best case clear to everyone?
No, Ravinder, we cannot solve
with quicksort.
So, Merzsort sahi gharpaengi.
Yes?
Did everyone get this?
Why this is n log in?
## [69:30]
If you have done Merzsort,
it is exactly same as
that equation.
This is same as Merzsort.
Then it is same as
saying it is like Merzsort only,
it will be n log in.
It will be n log n.
Thik hai?
But guys,
what can happen in the worst case?
What can happen in the worst case scenario?
This is very, very important.
Listen to it carefully.
What can happen in the worst case scenario?
So, guys,
we are taking pivot
## [70:00]
as the first element.
As the first element, right?
What if
I give you the array
which is already sorted?
If I give you
already sorted array,
what will happen?
So,
you will have,
let's say,
already sorted array,
let's say,
1, 2, 3, 4, 5,
10, 12, right?
If you take
1 as pivot,
right?
So,
what will happen
during partitioning?
You will say,
1 is,
so,
let's apply partitioning.
We will start
L from here,
R from here,
right?
## [70:30]
So,
these elements will keep
on going back
one by one.
So,
this will kind of get reversed.
So,
12,
we do R minus minus.
Again,
12,
send it backwards.
12,
we have 10,
R minus minus.
10,
send it back.
5 comes here,
10 goes there,
do R minus minus.
5 again is bigger than 1,
send it at the back.
5,
it goes here,
4 comes here,
R minus minus.
Again,
4 is bigger,
## [71:00]
send 4 at the back.
4 comes here,
3 comes here,
do R minus minus.
Again,
3 is bigger,
so do R minus minus.
And here we stop.
If you look at this step,
what has happened?
We had N elements.
We had N elements
in the first,
when we started initially,
right?
Partitioning says,
the first element has now
appeared at this point.
So,
now left part has 0 elements,
but right part has how many elements?
It has N minus 1 elements.
Similarly,
it can happen.
Again,
if this data was sorted,
if we take the minimum element
## [71:30]
as the pivot,
then in the next call,
left will have 0 elements,
and right will have how many elements?
N minus 2.
And this chain can keep on going and going.
Yes or no?
No.
This chain can keep on going and going.
In the worst case scenario.
If you look at this,
guys,
how many levels we will have in this tree?
There will be N levels,
right?
This will be taking N iterations,
N minus 1 iterations,
N minus 2 iterations,
right?
So,
if I add them up,
this will be N
plus N minus 1
## [72:00]
plus N minus 2
plus N minus 3
plus N minus 4
and so on.
Guys,
what this will be equal to?
N minus 1.
What is this sum equal to?
This is,
yes,
this is N into
N minus 1 by 2.
This is N into
N minus 1 by 2.
Done.
That means,
in the worst case scenario,
## [72:30]
in the worst case scenario,
the partitioning is happening
like this in a skewed manner.
In a skewed manner.
That we have minimum
in a skewed manner.
This can lead to
N square time.
This can lead to
N square time.
This can lead to
N square time.
So,
best case is quite good.
Best case is N log N.
That is amazing.
But worst case is very bad.
Worst case is very bad.
But,
the probability
of this worst case happening
is very very low.
Okay?
The probability is very very low
for this to happen.
Okay?
So,
what do we say?
In an average case,
in an average case,
## [73:00]
average case is
close to N log N only.
It is close to
N log N only.
Okay?
Now,
there are some ways
through which we can
avoid this worst case
from happening.
We can avoid this worst case
from happening.
So,
in this case guys,
we are taking
the starting element
as the pivot element.
So,
someone can form test cases
in a way that
this always leads to
N square.
This always leads to
N square.
So,
that can happen.
Right?
This would be N plus 1.
N plus 1.
Okay.
So,
## [73:30]
someone can break our code.
Someone can make this
N square.
Yes,
is there any better way
to select this pivot?
So,
can we say instead of,
instead of selecting
the first element
as pivot,
what we can do?
We can have multiple options.
We can either do
last element also.
But,
if the arrow is in descending order,
same problem can happen.
Right?
So,
a better way
to avoid the worst case
is to take
a random index.
To take a random index.
So,
do not take start or first.
## [74:00]
Do not take start or end.
Take any random index.
Take any random index.
So,
this is also known as
randomized to exalt.
Randomized to exalt.
Okay.
That you take
any random index
between start and end.
But,
you are going to have
random index link
and you have to change
a lot of code here.
Yes or no?
So,
this code
is written purely
when the pivot
was first element.
Right,
guys?
What if
we want to take
some random index?
How we can do that
with minimal changes?
So,
what I'll do is,
I'll take
## [74:30]
a random index.
One random index.
So,
I'll say
get random.
I'll write a function
get random.
There are
invalid functions
that say
math.random
something like that.
I want a random number
between start and end.
I want any random index.
What I'll do is,
I will swap
a of start
with a of random index.
And,
remaining code remains the same.
What I've said is,
don't make
the first element
as pivot initially.
First,
choose a random index.
## [75:00]
Let's say,
in this array,
choose a random index.
Let's say,
this one.
Now,
before applying this
arrangement,
I'll move this three here.
Move this swap three and four.
And now,
I'll partition based on this three.
The same process will work now.
We just need to add
these two lines
for randomized quicksort.
We can say,
these two lines
are enough
for
randomized
quicksort.
Now,
if you are
doing this
randomized quicksort,
the probability
of this worst case
## [75:30]
happening is even low now.
It's very, very low.
Any idea
that what is the probability
of this happening?
So,
random index is the best thing
we can do.
Yes?
We have one more method also.
Guys,
if let's say
we want to
shortly divide this array
into two equal halves,
into two equal halves,
right?
There is a concept
of median of medians.
Okay?
This you can research
if you want.
This is an advanced concept.
Okay?
This will guarantee.
This will guarantee
n log in time.
## [76:00]
All right.
So,
it is basically
the idea that
how do we select
the pivot?
So,
if somehow
we are able to select
median as a pivot,
if we are able to select
median as a pivot,
then almost
at every point
we will get
two equal halves.
Right?
You can learn about this
if you want.
Google this median of medians.
You will find some articles
you can read
if you want about this.
Okay?
Even if you don't learn this,
this random part
is still good enough.
Very low probability
that this can happen.
## [76:30]
It is roughly
1 upon n factorial.
So,
let's say
if n is around
10 to the power 5,
this is very very low.
It is 1 upon n factorial
that this can happen.
Yes, sir.
Correct.
But,
till this random part
is also good enough.
This is also good enough.
It is,
let's say for your curiosity,
if you want to learn,
you can explore it as well.
This you can explore
if you want.
Okay?
## [77:00]
Is there any doubts
in this?
Any doubts
till this point?
Is the idea of partitioning
clear to everyone?
Partitioning
then quicksort
is nothing but
doing partitioning
repeatedly.
First we have
done all the array
and what happened?
This element is sorted.
Again do partitioning
for the left half
and the right half
independently.
And recursively
this will keep on happening
and the array
will get smaller and smaller.
Eventually it will stop
and the full array
will get sorted.
And the full array
will get sorted.
## [77:30]
Does this have
any advantage over
merge sort?
Yes, let's discuss that.
So, guys,
do you think
there is any advantage?
Let's say
if we are always
guaranteeing
n log n time
is quicksort,
any benefit
of using
quicksort
instead of
merge sort?
There is one benefit.
One important benefit
is that
quicksort
is in place.
## [78:00]
whereas
merge sort
is not
merge.
Guys, what is
meant by in place?
What is meant
by in place?
Yes, perfect error.
So,
in place means
in place means
we didn't use
any extra array.
We didn't use
any extra array
or we can say
we have done the sorting
in the same array
itself.
## [78:30]
We have not used
no temporary array
was used.
But in merge sort
we have to use
a temporary array
while merging
the two sorted halves.
Yes.
In that case
quicksort is beneficial.
Quicksort is beneficial.
It takes little less space
as compared to merge sort.
Yes.
Okay.
Let's complete
this in place decision
first.
I'll come to the stable part
also.
Okay.
Guys, till now
we have learnt
about selection sort.
Selection sort.
Bubble sort.
## [79:00]
Insertion sort.
Okay.
These all are
n square algorithms
then we have learnt
about merge sort
and we have learnt
about what?
Quicks sort.
We have learnt
count sort also.
Let's look at
count sort also.
Okay.
Let's see.
Guys,
which of them
are in place?
That we have
sorting
that array
directly
without creating
any temporary array.
I think
the first
three algorithms
we have done
within the same array
itself.
We have not
made any new array
in the first three.
So can we say
all of them
are in place?
## [79:30]
If you know
in place
what about merge sort?
Merge sort is
not in place
because it will
use an temporary array.
Not in place.
Quick sort is in place
because we have done
sorting without temporary array.
Guys,
count sort.
Is count sort
an in place
sorting algorithm?
What is count sort
in place?
No.
It is not in place.
Why?
Because we are
using the
frequency array.
Our temporary array
extra space
is being used.
So this is not
in place.
It is not in place.
Guys,
what about stable?
## [80:00]
Now,
there is a term
known as stable.
What is meant
by a stable
sorting algorithm?
Let's discuss that.
So,
let's say
I have an array.
We have here
one permable.
Let's take
an array of
struts,
array of objects.
Let's say
we have
Charlie here.
Name is Charlie.
Age is 85.
Then we have
Alice.
Age again is 85.
Then let's say
we have Bob.
Let's say
9,
maybe 20H.
This data is
given to us.
Let's say
we want to
sort this data
based on age.
## [80:30]
So,
Bob age is
the smallest one.
So,
Bob will come
at the front time.
That's fine.
Now,
we have a tie
between these two.
Charlie and
Alice have
same age.
Who should
come first?
Any of them
can come first.
But,
if we are
sorting,
so if there
is a tie,
if there
is a tie,
and nothing
more is
mentioned,
like literally
equal elements.
So,
can you say
this data
is kind
of equal
only?
So,
if we are
sorting
algorithms
guarantee
data equal,
## [81:00]
in this case,
the Charlie
was present
first.
So,
if it
comes
first,
always,
if it
always
comes
first,
then this
algorithm
is stable.
So,
by stable
means,
the relative
ordering
of equal
elements
remains
same as
the
given
area.
## [81:30]
Stable
means,
the relative
ordering of
equal elements
remains same
as the
given area.
In this case,
the data
is stable.
This sorting
is stable
because
when tie
is
stable,
the
array
is
given
the
values
are
but
if
let's
say
they
got
swapped
so that
means
the
relative
ordering
of
equal
elements
but
was
not
maintained
in this
case,
the
algorithm
is
unstable.
It
is
unstable.
Did
everyone
get this
idea
that
what
is
meant
by
stability?
Yes
or
no?
Yes.
As
I said,
relative
ordering
## [82:00]
of
tie
should
persist.
It
should
remain
same
as
the
given
original
array.
So,
guys,
what
do
you
think?
Let's
start
with
count
sort.
Is
count
sort
stable?
Is
count
sort
stable?
What
do
you
think?
Let's
say in
the
array,
if the
array was
something
like
this,
1,
2,
1,
1,
3,
2,
1.
Once
we
sort
the
array,
this
should
become
what?
1,
4
times,
then
2,
twice,
and
then
3.
Now,
let's
say,
this
first
one
was
of
green
color,
next
one
was
of
blue
## [82:30]
does
count
sort
guarantees
this?
What
do you
think?
No,
right?
It doesn't
guarantee.
So,
we can
say the
count
sort
is
unstable.
It
is
not
stable.
It
is
not
stable.
But
there
are
some
ways
through
which
you
can
make
it
stable.
Can
be
made
stable?
If
you
want
you
can
check.
## [83:00]
I
search
count
sort
stable.
So,
there
are
some
ways
using
which
you
can
make
count
sort
stable.
If
you
want
you
can
go
through
this.
They
will
tell
you
a way
to
do
it
in
a
stable
way.
Is
it
mentioned
here?
They
will
use
some
prefix
some
type
of
approach
to
make
it
stable.
You
can
go
through
this
if
you
want.
If
it
is
not
required
as
such
for
curiosity.
even
if
you
don't
study
this
will
be
fine.
That's
why
we
have
not
covered
this
in
the
class.
It
is
not
that
important.
But
good
to
know
it
can
be
made
stable
with
prefix.
## [83:30]
okay.
Guys,
coming to
quick sort.
What do
you think?
Is
quick sort
stable?
Is
quick
sort
stable?
Correct.
Quick sort
is not
stable.
Quick sort
is not
stable.
Perfect.
Guys,
is
merge
sort
stable?
Is
merge
sort
stable?
Yes,
merge
sort
is
stable.
Why
it is
stable?
So
you're
dividing
the
array
into
two
equal
halves.
Yes,
something
like
this.
So
while
you're
sorting,
can
you just
maintain
that
if
you
are
equal
from
the
left
one
first,
that
way
this
one
## [84:00]
can
be
here,
this
green
one
will
be
here,
then
this
will
be
here,
and
so
on.
Yes,
is
everyone
getting
this
point?
That
merge
sort
is
stable,
because
when
we
are
merging,
we
can
ensure
green
then
blue
and
so
on.
So
merge
sort
is
stable.
Guys,
what about
the above
three ones?
I'm not sure
how many of you
remember this.
Insertion,
bubble,
selection.
Yes,
and you're
right.
So I'll tell you
the answers for
this.
You can
quickly revise
if you're
not sure
what are
## [84:30]
these.
You've
done this
already
in very
early
class.
So
selection
sort
is
not
stable
because
data
can
get
bubble
sort
is
stable.
Bubble
sort
is
stable.
Insertion
again
is
stable.
So
these
are
the
in
place
and
stables
answer
rate.
So
don't
worry
if you're
not able
to
understand
this.
Then
apply
this
concept.
Just
think
what is
in
place.
Stable
if you can
ensure
green
then
## [85:00]
blue
then
white
then
orange
then
it
is
stable.
So
just
revise
this
algorithm
and
then
try
to
make
this
stable
yourself
once
again.
That's
the
idea.
There is
one more
term.
Last time
I just
won't talk
about
22
minutes.
Next
is
the
comparison.
Comparison
based
algorithm.
So
all
these
ones
selection,
bubble,
insertion
are
data
is
being
sorted
with
comparison.
Even
comparing
here.
So
when
you
can
apply
let's
say
in
selection
sort
what
you're
comparing.
Let's
say
the
first
element
is
## [85:30]
the
minimum
element.
one
by
one.
Right.
In
public
comparing
the
neighbors
comparing
something
while
applying
merge
operation.
In
quick
sort
you're
also
comparing
while
partitioning.
So
all
these
are
the
comparison
based
sorting
algorithms.
Whereas
counting
sort
is
not
comparison
based.
Because
here
you
don't
compare
anything.
You're
just
counting
everything
and
telling
the
answer.
Here
no
comparison
is
being
done.
No
comparison
is
## [86:00]
being
done
for
down
sorting.
That's
why it
is a
non
comparison
based
sorting
algorithm.
So
that's
it.
That
covers
the
most
important
part
of
quick
sorting
and
the
remaining
sorting
stuff.
Now
I can
take
any
doubts
you
might
have.
So
by
the
end
of
August
I
think
we
should
be
done
with
all
these
topics.
Is
there
any
pattern
identified
from
which
## [86:30]
sorting
to
use.
So
guys
what
I
will
recommend
first
is
I
can
take
some
questions
on
this
but
I
would
request
everyone
that
you
revise
all
these
algorithms
once
then
we
can
describe
properly
I
think
most
of
will
not
be
on
top
of
this
exactly
what
was
what
was
in
certain
what
should
be
applied
we
can
do
this
in
the
next
class
okay
probably
## [87:00]
for
next
class
so
next
class
will
be
now
we
will
do
pointers
and
memory
management
stuff
in
next
class
so
now
the
plan
is
on
Monday
we
have
a
contest
from
9pm
to
11pm
okay
then
on
Tuesday
next
week
we
will
study
about
pointers
and
memory
management
stuff
and
on
Thursday
we
will
start
with
linked
list
so
## [87:30]
this
class
mainly
will
be
for
the
prerequisite
for
linked
list
because
this
is
important
to
learn
linked
list
especially
in
C++
okay
so
to
learn
linked
list
you
need
to
learn
about
two
things
basically
one
is
this
pointer
is
memory
management
this
is
like
either
of
these
two
depending
on
the
language
again
and
one
is
a
little
bit
about
class
and
optics
that
we'll
cover
the
prerequisites
for
linked
list
on
Tuesday
and
then
we'll
start
with
linked
list
from
Thursday
that's
the plan
yes
## [88:00]
quickshot
is done
quickshot
is done
applying
to
companies
every
company
ghosting
what
is
ghosting
ghosting
right
ghosting
means
they're
ignoring you
it should
complete
okay
so what
you can
do
so
how are
you applying
to
companies
from their
careers
page
directly
or with
some
referrals
or from
a network
what you're
doing
exactly
career page
right
so that
is
not
the
best
approach
to
apply
for
a
job
right
## [88:30]
because
you're
not
applying
let's
say
if google
open
puts
an opening
on
the
page
right
so you
will
apply
and lot
of
other people
also
apply
so your resume
main
it is possible
your resume might
get rejected
there itself
so better way
can be
better way
can be
you take
referrals
from people
at least
if you refer
you have a chance
that someone
will open
HR
then if they like
your profile
then you will
proceed forward
about the interview
process
but it is better
that you build
some network
ask for
referrals
why others
## [89:00]
will give
referrals
then you can
ask for
referral
second
because they
get a bonus
on top of that
let's say
if they give you
referral
and you're able
to clear the
interviews
they will get
some referral
bonus
now it can
be anything
depending on the
company
it can go till
1, 2, 3, 5
lakhs also
so I think
everyone will be
happy to give you
a referral
if you are good
so start asking
for referrals
once you feel
you are ready
questions based
on quick sort
and quick select
so there is
## [89:30]
one question
that we have
to solve
I will take
that up
next week
one question
is something
like this
we have to
find the
smallest
element
of the
area
we will
pick this
up next
week
other than
this
I don't
think
any other
thing
is
important
for
quick
short
any write-up
that includes
everything
we need
to know
about
C++
coding
interview
any
write-ups
I don't
think I have
it right
now
but I
think
you are
looking for
something
exhaustive
so I think
## [90:00]
the most
important
things are
but I think
exhaustive
is nothing
with time
it includes
everything
everything
so it is
like
whatever
you feel
we learned
about some
inbuilt
functions
we have
max
element
we have
accumulate
to find
some of
the
array
elements
we have
sort
function
reverse
function
so these
things
you learned
## [90:30]
when you
encounter
a problem
based on
these
topics
so whenever
you see
any problem
then try
to figure out
is there
which we
can use
don't
let's
cram them
randomly
so do
progressive
learning
whatever you
feel
I have to
read
entire documentation
that is not
important
in quick
sort
can we talk
about
three
way
partitioning
as
it could
be
important
from
interval
perspective
I think
no
it is
not
important
in quick
sort
most
companies
can
worst
case
when
worst
## [91:00]
case
it is
in square
when
it is
sorted
partitions
is it
any way
to avoid
that
worst
case
yes
we can
do
we can
use
random
quick
sort
for
that
that
can
avoid
the
worst
case
in a
much
better
way
if
you
want
to
guarantee
there
something
called
medium
of
medium
but
even
if
they
ask
you
just
ask
you
not
ask
to
implement
this
that
is
the
most
I
think
the
questions
we have
seen
based on
quick sort
as in
interviews
nothing
other than
that
you
can
ask
question
on
this
partition
without
## [91:30]
using
any
in a
single
pass
so
this
function
can
be
asked
so
whatever
theory
we have
come
into
this
class
that
should
be
good
enough
to
solve
the
okay
okay
do we
need
projects
in
DSA
too
while
applying
for
execution
or
DSA
don't
need
any
projects
in
DSA
it's
good
to
have
coding
profiles
so
if
you
can
start
giving
contest
on
lead
code
code
forces
code
chef
add
coder
if
## [92:00]
you
build
a
good
profile
that
can
be
helpful
but
that
is
not
super
important
build
projects
have
DSA
knowledge
that
would
be
good
enough
I
only
have
three
projects
and
DSA
knowledge
yes
that
can
set
as
an
asset
but
those
projects
should
be
good
it
should
not
be
a
simple
thing
let's
say
what
and
you
get
the
idea
not
just
simple
to do
app
it
should
be
something
better
than
that
concise
writer
okay
today
okay
so
we don't
have
any
assignment
for
today
so
will
get
them
by
tomorrow
okay
so
you
will
have
only
three
two
three
four
questions
max
to
max
on
quick
sort
nothing
more than
that
will
be
added
by
tomorrow
can
## [92:30]
we
make
projects
using
AI
yes
you
can
do
that
but
please
make
sure
whatever
AI
is
writing
or
whatever
you
are
generating
the
code
you
understand
even
if
someone
ask
you
but
you
can
use
API
for
sure
how
much
time
someone
can
take
two
years
also
three
years
also
so
it
depends
on
person
to
person
I
would
say
start
can
## [93:00]
you
repeat
how
to
take
DSI
contest
or
problems
on CF
you
mentioned
it
once
in
the
past
how
to
take
DSI
contest
or
problems
on CF
I
didn't
understand
the
question
properly
how
to
take
a
DSI
contest
or
problems
on CF
How to
approach
them
like to
challenge
yourself
I
think
both
asking
different
questions
same
## [93:30]
how
to
approach
how
to
approach
so
whenever
you
open
a
problem
statement
guys
start
coding
then
next
would
be
to
first
is
like
you
understand
the problem
first
then
try
to
make
some
observations
simple
observations
which
## [94:00]
help
can
solve
the problem
simple
observations
right
question
about
what
is
being
asked
let's
say
in this
problem
pivot
right
need
to find
the
correct
sorted
position
for
x
x
what is being asked
## [94:30]
now
based
on
this
you
can
see
in
the
past
have
you
solved
some
similar
question
try to
read with
them
and keep
on doing
this
until you
find a
concrete
solution
and this
## [95:00]
is
being done
on pen
and paper
not on
laptop
right now
once you
have a
solution
in your
mind
now then
you start
coding it
coding starts
when you
have a
clear
solution
as it
said
think
twice
and
go
once
so you
want to
ask that
this is
how you
approach
on a
high level
that's how
you approach
right
how to
practice
for
CP
if you
want to
increase
your
rating
that is
## [95:30]
your
question
I think
based on
this
yes
okay
so if
your rating
is let's
say
if your
CF rating
is for
example
1100
right
now
what I
will say
is
go to
good
forces
so not
much
now you
go to
problem
set
then
## [96:00]
here you
need to
apply
difficulty
so if
your rating
is right
now
1100
so practice
in the
range
from
maybe
this
1100
or you
can just
do
plus
minus
200
you
can
practice
around
900
to
you
can
say
1300
this
could
be
a
good
range
to
practice
you
can
do
this
also
you
can
just
apply
1200
to
1200
like
what I
would
do
is
ideally
if
it
is
right
now
1100
so I
will
try to
solve
1200
problems
I'll do
1200
1200
here
## [96:30]
apply
then I'll
sort
this
data
based
on
number
of
submissions
and
then
practice
from
it
then
start
solving
these
problems
this
will
be
good
enough
if
you
feel
it
is
very
difficult
for
you
right
now
so try
to
reduce
your
difficulty
12
to
11
hundred
keep
on doing
this
try to
make
this
green
try to
solve
this
for
1100
do
it
1000
let's
say
this
then
eventually
you
start
moving
towards
1200
so the
idea
is
you
get
comfortable
with
## [97:00]
the
difficulty
range
and
then
move
forward
to
the
next
one
some
people
practice
like
this
you
can
do
let's
say
plus
minus
900
sorry
900
to
1300
my
I would
suggest
better
way
would
be
to
just
go
rating
by
rating
one
by
one
and
do
that
okay
so
last
two
readout
then
we'll
call it
uh
anything
sir
I was
not
reading
any
webtev
I
just
started
to
focus
on
webtev
DSM
more
then
## [97:30]
yes
yes
I
would
say
that
you
should
do
first
you
don't
know
basic
webtev
and DSM
you should
do
that
first
and
then
move
to
here
since
he said
I have a problem
ending the contest
there are questions
from all topics
currently I don't
know all of them
so it's
feel demotivating
believe me
the question
so
Rishabh
if you are
getting time
you can learn
about those topics
side by side
due to this
I don't even
know the question
I don't know
it's because of
knowledge
I mean
topic
not study
you should
do
less practice
okay
so
Rishabh
after the contest
are you absolving
the contest
you solve
two questions
now
## [98:00]
after the contest
you have to look
here
so
in that
absolving part
what do you feel
is missing
is there a new
topic
or some
observation
that you missed
from that
problem
so
it is the
observation
solve
two three
more problems
based on the
same concept
ask from
GPT
you can get
same
questions
from that
it is a
new topic
and if
you have
time
then
probably
you can
learn
that
as
well
over
time
so
that
in the
next
contest
if it
appears
you are
able
to
solve
that
problem
don't
get
demoted
right
so
contests
are
just
to
improve
you
so
## [98:30]
that
contests
are solely
for learning
purposes
and in
every
contest
happens
no
worries
eventually
reach
there
as well
I'm
having
difficult
in solving
mathematical
based
questions
how
frequent
they are
as
in
interviews
so
by
mathematical
what
do
you
mean
what
kind
of
questions
you
are
asking
like
what
kind
of
maths
FFT
type
maths
FFT
fast
forward
transform
or
advanced
maths
algorithms
or
you
ask
more
SEVE
and all
that
basic
## [99:00]
maths
stuff
how to
solve
a lead
core
can you tell
all so
code
forces
as there is
only easy
medium
hard
type
questions
so
as I
share
you can
first
solve
solve
that
if
they
are
solved
then
let
me
know
I
can
give
more
so
it's not
the
when I
will
know
everything
I
can
also
say
I
know
everything
there
are
a lot
of
advanced
I
also
don't
know
but still
I
am able
to
clock
top
10
trends
as well
## [99:30]
in some
of the
contests
that's
how I
learned
as well
contests
do
after
solve
for
topic
if
you
already
knew
the
topic
but
contest
maybe
topic
more
and get
better
at it
eventually
moderate
level
mass
probability
you are
asking
about
combinatorics
probability
so
I would
suggest
what
this
is
make
sure
that
are
mostly
based
on
the
11
12
knowledge
that
would
be
## [100:00]
good
enough
and
just
look
at
same
math
that's
how
my
students
also
improved
in
these
math
based
topics
probability
p and c
so
just
cover
the
j
part
once
again
and
just
apply
that
not
advanced
means
okay
I
think
we have
taken
all
the
doubts
here
guys
so
we
cover
combinatorics
so
combinatorics
is
not
very
important
with
interviews
for
DSA
in
CPS
it is
required
combinatorics
abhi
plan
nahi
but
let's
say
after
some
months
eventually
## [100:30]
we
are
towards
the
completion
of
the
course
maybe
towards
the
end
we
can
do
something
like that
that
time
I
think
what
we have
covered
so far
is
fine
from my
perspective
yes
we can do that
what
what
will
be
our
last
topic
so
our
last
topic
would
be
in
## [101:00]
phase
4
I
am
coming
here
DPD
graphs
segment
tree
try
or
segment
tree
would
be
our
last
topic
good
night
yes
yes
okay
great
thanks
for
joining
I'll
see
you
next
week
okay
thank
you
everyone
good
night
please
revise
everything
let
me
know
if
you
need
any
## [101:30]
you
## [102:00]
you
you
you
you
you
you
you
you
you
you
## [102:30]
you
you
you
## [103:00]
you
you
you
you
you
you
you
you
## [103:30]
you
you
you
you
you
you
you
you
## [104:00]
you
you
you
you
you
you
you
you
you
## [104:30]
you
you
you
you
you
you
you
you
## [105:00]
you
you
you
you
you
## [105:30]
you
you
you
## [106:00]
you
you
you
## [106:30]
you
you
you
## [107:00]
you
you
you
## [107:30]
you
## [108:00]
you
you
## [108:30]
you
you
## [109:00]
you
you
## [109:30]
you
you
## [110:00]
you
## [110:30]
you
## [111:00]
you
## [111:30]
you
you
## [112:00]
you
you
## [112:30]
you
you
## [113:00]
you
you
## [113:30]
you
you
## [114:00]
you
you
## [114:30]
you
you
## [115:00]
you
you
## [115:30]
you
you
## [116:00]
you
you
you
## [116:30]
you
you
you
## [117:00]
you
you
you
## [117:30]
you
you
you
## [118:00]
you
you
you
## [118:30]
you
you
you
## [119:00]
you
you
you
## [119:30]
you
you
you
## [120:00]
you
you
you
you
## [120:30]
you
you
you
you
## [121:00]
you
you
you
you
## [121:30]
you
you
you
you
you
## [122:00]
you
you
you
you
you
## [122:30]
you
you
you
you
you
## [123:00]
you
you
you
you
you
you
## [123:30]
you
you
you
you
you
you
## [124:00]
you
you
you
you
you
you
## [124:30]
you
you
you
you
you
you
## [125:00]
you
you
you
you
you
you
## [125:30]
you
you
you
you
you
you
## [126:00]
you
you
you
you
you
## [126:30]
you
you
you
you
you
## [127:00]
you
you
you
you
you
## [127:30]
you
you
you
you
## [128:00]
you
you
you
you
you
## [128:30]
you
you
you
you
you
## [129:00]
you
you
you
you
you
## [129:30]
you
you
you
you
you
## [130:00]
you
you
you
you
you
## [130:30]
you
you
you
you
you
## [131:00]
you
you
you
you
you
## [131:30]
you
you
you
you
you
## [132:00]
you
you
you
you
you
## [132:30]
you
you
you
you
you
## [133:00]
you
you
you
you
you
## [133:30]
you
you
you
you
you
## [134:00]
you
you
you
you
you
## [134:30]
you
you
you
you
you
## [135:00]
you
you
you
you
you
## [135:30]
you
you
you
you
you
## [136:00]
you
you
you
you
you
## [136:30]
you
you
you
you
you
## [137:00]
you
you
you
you
you
## [137:30]
you
you
you
you
you
## [138:00]
you
you
you
you
you
## [138:30]
you
you
you
you
you
## [139:00]
you
you
you
you
you
## [139:30]
you
you
you
you
you
## [140:00]
you
you
you
you
you
## [140:30]
you
you
you
you
you
## [141:00]
you
you
you
you
you
## [141:30]
you
you
you
you
you
## [142:00]
you
you
you
you
you
you
## [142:30]
you
you
you
you
you
## [143:00]
you
you
you
you
you
## [143:30]
you
you
you
you
you
## [144:00]
you
you
you
you
you
## [144:30]
you
you
you
you
you
## [145:00]
you
you
you
you
you
## [145:30]
you
you
you
you
you
you
## [146:00]
you
you
you
you
you
you
## [146:30]
you
you
you
you
you
you
## [147:00]
you
you
you
you
you
you
## [147:30]
you
you
you
you
you
you
## [148:00]
you
you
you
you
you
## [148:30]
you
you
you
you
you
## [149:00]
you
you
you
you
you
## [149:30]
you
you
you
you
you
## [150:00]
you
you
you
you
## [150:30]
you
you
you
you
## [151:00]
you
you
you
you
## [151:30]
you
you
you
you
you
## [152:00]
you
you
you
you
you
## [152:30]
you
you
you
you
you
## [153:00]
you
you
you
you
you
## [153:30]
you
you
you
you
you
you
you
you
## [154:00]
you
you
you
you
you
you
## [154:30]
you
you
you
you
you
you
you
you
## [155:00]
you
you
you
you
you
## [155:30]
you
you
you
you
you
you
you
you
you
## [156:00]
you
you
you
you
you
## [156:30]
you
you
you
you
you
you
## [157:00]
you
you
you
you
you
## [157:30]
you
you
you
you
you
## [158:00]
you
you
you
you
you
## [158:30]
you
you
you
you
you
## [159:00]
you
you
you
you
## [159:30]
you
you
you
you
you
## [160:00]
you
you
you
you
you
## [160:30]
you
you
you
you
## [161:00]
you
you
you
you
you
## [161:30]
you
you
you
you
you
you
you
you
you
## [162:00]
you
you
you
you
you
you
you
you
## [162:30]
you
you
you
you
you
you
## [163:00]
you
you
you
you
you
you
you
you
## [163:30]
you
you
you
you
you
you
## [164:00]
you
you
you
you
you
you
## [164:30]
you
you
you
you
you
you
you
you
## [165:00]
you
you
you
you
you
you
## [165:30]
you
you
you
you
you
you
## [166:00]
you
you
you
you
you
## [166:30]
you
you
you
you
you
## [167:00]
you
you
you
you
## [167:30]
you
you
you
you
you
you
## [168:00]
you
you
you
you
you
you
## [168:30]
you
you
you
you
you
you
you
## [169:00]
you
you
you
you
you
you
## [169:30]
you
you
you
you
you
you
## [170:00]
you
you
you
you
you
you
## [170:30]
you
you
you
you
you
you
## [171:00]
you
you
you
you
you
you
## [171:30]
you
you
you
you
you
you
## [172:00]
you
you
you
you
you
you
## [172:30]
you
you
you
you
you
you
you
you
## [173:00]
you
you
you
you
you
you
## [173:30]
you
you
you
you
you
you
## [174:00]
you
you
you
you
you
you
## [174:30]
you
you
you
you
you
you
## [175:00]
you
you
you
you
you
you
## [175:30]
you
you
you
you
you
you
## [176:00]
you
you
you
you
you
you
## [176:30]
you
you
you
you
you
you
## [177:00]
you
you
you
you
you
## [177:30]
you
you
you
you
you
you
## [178:00]
you
you
you
you
you
you
## [178:30]
you
you
you
you
you
## [179:00]
you
you
you
you
you
you
## [179:30]
you
you
you
you
you
you
## [180:00]
you
you
you
you
you
## [180:30]
you
you
you
you
you
you
you
## [181:00]
you
you
you
you
you
you
## [181:30]
you
you
you
you
you
you
## [182:00]
you
you
you
you
you
you
## [182:30]
you
you
you
you
you
you
## [183:00]
you
you
you
you
you
you
## [183:30]
you
you
you
you
you
you
## [184:00]
you
you
you
you
you
you
## [184:30]
you
you
you
you
you
you
## [185:00]
you
you
you
you
you
you
you
## [185:30]
you
you
you
you
you
you
## [186:00]
you
you
you
you
you
you
## [186:30]
you
you
you
you
you
you
## [187:00]
you
you
you
you
you
you
## [187:30]
you
you
you
you
you
you
you
## [188:00]
you
you
you
you
you
you
## [188:30]
you
you
you
you
you
you
you
## [189:00]
you
you
you
you
you
you
## [189:30]
you
you
you
you
you
you
## [190:00]
you
you
you
you
you
you
## [190:30]
you
you
you
you
you
you
## [191:00]
you
you
you
you
you
you
## [191:30]
you
you
you
you
you
you
## [192:00]
you
you
you
you
you
you
## [192:30]
you
you
you
you
you
you
## [193:00]
you
you
you
you
you
you
## [193:30]
you
you
you
you
you
you
## [194:00]
you
you
you
you
you
you
## [194:30]
you
you
you
you
you
you
## [195:00]
you
you
you
you
you
you
## [195:30]
you
you
you
you
you
you
## [196:00]
you
you
you
you
you
you
## [196:30]
you
you
you
you
you
you
## [197:00]
you
you
you
you
you
you
## [197:30]
you
you
you
you
you
you
## [198:00]
you
you
you
you
you
you
## [198:30]
you
you
you
you
you
you
## [199:00]
you
you
you
you
you
you
## [199:30]
you
you
you
you
you
you
## [200:00]
you
you
you
you
you
you
## [200:30]
you
you
you
you
you
you
## [201:00]
you
you
you
you
you
you
## [201:30]
you
you
you
you
you
you
## [202:00]
you
you
you
you
you
you
## [202:30]
you
you
you
you
you
you
## [203:00]
you
you
you
you
you
you
## [203:30]
you
you
you
you
you
you
## [204:00]
you
you
you
you
you
you
## [204:30]
you
you
you
you
you
you
## [205:00]
you
you
you
you
you
you
you
## [205:30]
you
you
you
you
you
you
you
## [206:00]
you
you
you
you
you
you
## [206:30]
you
you
you
you
you
you
## [207:00]
you
you
you
you
you
you
## [207:30]
you
you
you
you
you
you
## [208:00]
you
you
you
you
you
you
## [208:30]
you
you
you
you
you
you
## [209:00]
you
you
you
you
you
you
## [209:30]
you
you
you
you
you
you
## [210:00]
you
you
you
you
you
you
## [210:30]
you
you
you
you
you
you
## [211:00]
you
you
you
you
you
## [211:30]
you
you
you
you
you
you
## [212:00]
you
you
you
you
you
## [212:30]
you
you
you
you
you
## [213:00]
you
you
you
you
you
you
## [213:30]
you
you
you
you
you
## [214:00]
you
you
you
you
you
## [214:30]
you
you
you
you
## [215:00]
you
you
you
you
you
## [215:30]
you
you
you
you
you
## [216:00]
you
you
you
you
you
## [216:30]
you
you
you
you
you
## [217:00]
you
you
you
you
you
## [217:30]
you
you
you
you
you
## [218:00]
you
you
you
you
you
## [218:30]
you
you
you
you
you
## [219:00]
you
you
you
you
you
## [219:30]
you
you
you
you
you
## [220:00]
you
you
you
you
you
## [220:30]
you
you
you
you
you
## [221:00]
you
you
you
you
you
## [221:30]
you
you
you
you
you
## [222:00]
you
you
you
you
you
## [222:30]
you
you
you
you
you
## [223:00]
you
you
you
you
you
## [223:30]
you
you
you
you
you
## [224:00]
you
you
you
you
you
## [224:30]
you
you
you
you
you
## [225:00]
you
you
you
you
you
## [225:30]
you
you
you
you
you
## [226:00]
you
you
you
you
you
## [226:30]
you
you
you
you
you
## [227:00]
you
you
you
you
you
## [227:30]
you
you
you
you
you
## [228:00]
you
you
you
you
you
## [228:30]
you
you
you
you
you
## [229:00]
you
you
you
you
you
## [229:30]
you
you
you
you
you
## [230:00]
you
you
you
you
you
## [230:30]
you
you
you
you
you
## [231:00]
you
you
you
you
you
## [231:30]
you
you
you
you
you
## [232:00]
you
you
you
you
you
## [232:30]
you
you
you
you
you
## [233:00]
you
you
you
you
you
## [233:30]
you
you
you
you
you
## [234:00]
you
you
you
you
you
## [234:30]
you
you
you
you
you
## [235:00]
you
you
you
you
you
## [235:30]
you
you
you
you
you
