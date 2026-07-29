# DSA-10-Sets-Maps

## [00:00]
Can you see the sets and maps written here?
Yes, all good.
Great.
Let's start this.
Before we start, I'll give you a gentle reminder that we have a contest coming up next week.
We have a contest coming up next week.
What topics will be there in the contest?
The topics will be, the topics we've done in the past two weeks.
First one will be time complexity.
In time, we've mainly covered about the square root optimization that how we can count factors
in square root time, how we can check for times and all that.
The next topic will be array techniques, that is prefix sum, contribution, these kind
## [00:30]
of problems.
And in the contest, we will have sets and maps as well, which will also be included in the
upcoming contest.
So when will this contest be held?
This contest will be held on what date?
Is it Sunday or is it Wednesday?
Should be 29th, right?
I think you guys voted for Wednesday.
Let's check.
Wednesday is 25th of March.
So the contest will be held on 25th of March and timings, keep the same timings as the
## [01:00]
class ones.
It will be from 8:30 p.m. to 10:30 p.m.
So if you have not studied these topics, you again have a great chance to cover them up.
You have a week's time to cover all these talks.
Great.
So with that, let's start with our first problem for the day.
So first problem guys that we'll be solving is.
So we are given an array.
We are given an array.
Right.
We have to check.
We have to check whether this array contains any duplicate element or not.
## [01:30]
Let's see some examples.
Let's say the array is 5, 6, 1, 9, 8, 7, 6, 8, minus 7.
Guys, tell me, does this array contains any duplicate element?
Do we have any duplicate element in this array?
Yes or no?
Yes.
Yes.
Yes.
Yes.
Yes.
If you see, you can see, this 6 is appearing multiple times.
So we have duplicates, right?
We have duplicates here.
Any other duplicate?
Can you see?
Do we have any duplicate in this array?
Yes or no?
Yes.
Yes.
We have 8 as well.
So we have duplicate element.
We have duplicate element or not.
Let's see some examples.
Let's see the array is 5, 6, 1, 9, 8, 7, 6, 8, minus 7.
## [02:00]
Yes.
If you see, you can see.
This 6 is appearing multiple times.
So we have duplicates, right?
We have duplicates here.
Any other duplicate?
Can you see?
Do we have any other duplicate in this array?
8?
Yes.
We have 8 as well.
8 is also appearing multiple times.
This is also a duplicate.
Apart from this, do we have any other duplicates?
I think no.
Now everyone is coming only once.
So there are no more duplicates.
But we had some duplicates in the array.
So where is the answer?
Will be yes.
That this array contains duplicate elements.
Check it out.
It's not a duplicate element.
The answer will be yes.
It contains duplicates.
## [02:30]
Okay.
Let's see one more example.
So we have 5, 1, 6, 8, 9, 10, 3, 2, 7, 11, 18.
Guys, do we have any duplicate element in this array?
Is this duplicate present?
What do you think?
No.
There are no duplicates.
Right?
## [03:00]
Every element appears only once.
Yes.
So the answer will be no.
There are no duplicates.
Okay.
So guys, assuming you don't have the knowledge of sets and maps right now.
What we have learnt?
We have learnt about arrays.
Right?
So what solution can you think of?
How we can solve this problem?
How we can tell?
Do we have any duplicate element in the array or not?
What we can do?
Any ideas?
Yes.
Travers for the occurrence of each element.
If it has more than once, then it has a duplicating.
Perfect.
Yes.
## [03:30]
Let's say we have this array.
Let's discuss on this array.
Okay.
So what we will do?
We will start from this first place.
Let's call it i.
Right?
Okay.
After that what we will try?
We will try to check.
In this part.
Do we see any 5?
How we can check that?
We will create a j pointer that will start travelling from just the next place.
We will check.
Is this equal to 5?
No, it is not.
So do j++.
Is this equal to 5?
No, it is not.
## [04:00]
Move forward.
Is this equal to 5?
No.
Out of the array.
So we were not able to find one more occurrence of 5.
So 5 is not a duplicate element.
Okay?
Now we will proceed with the next element.
I will go here.
Now j will be here.
At this point.
j will start from i+1.
We will check.
Is this element equal to 6?
No, it is not.
Move forward.
Is this equal to 6?
No, it is not.
Move forward.
Is this equal to 6?
No.
Is this 6?
No.
Is this 6?
Yes.
That means we were able to find a pair of duplicate elements.
In that case the answer will become true.
Answer will become yes that we have duplicate elements in this array.
## [04:30]
So fairly simple to code.
If you have learned from the Ayers lecture.
We have already done this kind of problem.
Right?
So how we will code this?
We will say.
For i equal to 0.
i less than n.
i++.
Right?
Then our j loop.
The inner loop.
Will start from this place.
Will start from i+1.
And we will cover the entire last thing.
j will be i+1 in the beginning.
We will go till the very end.
What we will try to check here?
We will try to check.
If this a of i.
If this a of i.
Is equal to a of j.
That means.
## [05:00]
We are able to find a duplicate element in the i.
Right?
In that case we can return true.
We can return true from our function.
Right?
And.
If let's say these loops ran till the end.
Very end.
If these loops ran till the very end.
We can return false at the end.
Same.
You were not able to find any pair.
That were equal.
Right?
I will do a quick try on that example also.
Let's do a try on this example also.
Let's say we have this array.
Right?
We will start from this 5.
I will be here.
And j will be here.
Correct?
We will check.
We will try to find 5 here.
But if we see there is no element that is equal to a of i that is 5.
## [05:30]
So we will keep on doing this.
But no one will match with 5.
No one will match with 5.
Right?
So next step would be to shift your i here.
Then again your j will start from this point.
Again.
Now we will try to find this one in the remaining part.
But will you find any one?
No.
Because no one is one here.
So this will keep on happening.
You will not find any one.
So then you will move your i here.
J will again start from.
I plus 1.
Now you will search for 6 in the remaining part.
But again you will not be able to find 6.
Again.
Yes.
Then i will be here.
So eventually time per kya hoga?
We will keep on doing this.
And eventually i will reach here.
Yes.
J will be here.
Yes.
Then i will be here.
So eventually time per kya hoga?
## [06:00]
We will keep on doing this.
And eventually i will reach here.
Yes.
J will be here.
So eventually time per kya hoga?
We will keep on doing this.
And eventually i will reach here.
Yes.
J will start from i plus 1.
But we will not be able to find anything.
I will also reach the end.
So if we reach till the very end.
That means we should return false.
Because we were not able to find any pair.
Or we were not able to find any duplicate in the array.
Is this approach makes sense to everyone?
Yes or no?
Is everyone here with this brute force approach?
We have already done this in the previous classes.
Yes.
Yes.
Great.
## [06:30]
Can you tell me what will be the time.
And space complexity of this code?
How much time these for loops will consume?
Will this be order n?
Will this be n square?
What do you think?
Yes.
This will be order of n square.
Because we have two nested loops here.
Right.
We will also verify with the approach we have discussed in the time complexity classes.
Right.
This will come out to be n square.
Guys.
Have we used any extra space here?
So assuming input array was already given to us.
Apart from that array.
Have we used any extra space?
Any extra space that we have used?
## [07:00]
No.
We have not used any extra space apart from the given input array.
So we will say the space complexity would be order of one.
The space use would be order of one.
We generally ignore the input array.
Ignore the input array.
Do not count that in space complexity.
Cheek.
Okay.
Got it.
So I hope everyone can solve this in order of n square time.
Let's solve one more problem.
Next problem is.
Again we have an array.
We have to find.
Frequency of every element.
Okay.
Everyone understand what is frequency?
Frequency means the count.
Right.
Okay.
## [07:30]
Let's say we have an array like this.
We have one.
One.
Two.
Three.
One again.
Two.
Five.
And four.
Right.
So in this problem we have to find frequency of each and every element.
Right.
So what we will try to do is.
So expectation is.
The expected answer is.
That we should print.
That one has appeared how many times?
One has appeared.
One.
Two.
Three times.
Okay.
Then we will say.
Two has appeared how many times?
Two.
Two.
Three times.
Okay.
Then we will say.
## [08:00]
Two has appeared how many times?
Two times.
Two appeared.
Two times.
How many times?
Three appeared.
Three appeared only once.
Three appeared only once.
Right.
Then four appeared only once.
And five also appeared only once.
Okay.
So we have to print.
The count.
Or the frequency.
Of every element.
Of every element.
Okay.
We will say.
One has appeared three times.
So we say.
One has appeared three times.
Two has appeared.
Two times.
So two.
Two times.
Then three has appeared only once.
Four has appeared only once.
## [08:30]
Five has appeared only once.
Okay.
Is the problem statement clear to everyone?
That what we have to solve for?
Yes.
Great.
Now.
The problem statement is clear.
Yes.
Again.
How you can solve this problem?
Can you again use a similar kind of approach?
Can we again use that n square logic?
Let's see what we can do.
Again.
Can we start from here?
I will start from here.
J will again start from here.
Okay.
So currently we will count how many times a of i is present in the array.
How many times this one is appearing in the array.
Right.
## [09:00]
Okay.
So whenever we are on this i.
What we can say?
We have to count how many times it has appeared.
We will need a count variable.
We will need a counter.
Yes.
The count will initially be one.
Because we have to consider this element as well.
Right.
So we will say this one has appeared once.
Till now.
Now.
Check how many more times it will come in the remaining part.
Okay.
Is this element equal to one?
Yes.
So increase your count.
Go forward.
Is this equal to one?
No.
So simply go forward.
Is this equal to one?
No.
Is this one?
Go to two.
Go to five.
Go to four.
## [09:30]
Then none of them are one.
So nothing will happen.
You will reach the end.
Yes.
At this point.
Can you print this line?
That one has appeared three times.
One has appeared three times in the array.
Yes.
Great.
Now we can move to the next element.
We can move to the next element.
Again we will initialize our count with one.
But please tell me one thing.
We have already counted how many times one has appeared in the array.
So should we again count for this one?
If we do that.
We will print here one dobar away.
One is coming two times.
Do we have to print it?
Should we print it?
## [10:00]
What do you think?
We shouldn't print it.
Right.
So somehow we have to skip these elements.
We have to skip these elements.
So what we can do?
In the previous step only.
In the previous step only.
While we were counting how many times a has appeared.
How many times a has appeared.
We will see.
Achcha.
Yeh element math karra hai.
It is equal to one.
So somehow mark it as crossed.
Ki aapko isko first a count nahi gara ma hai.
Somehow cross it.
Then you go forward.
Yama par aap count we increase haro ka sath nahi.
So count will become two.
Is this equal to one?
No it is not.
So simply move forward.
Is this one?
No.
## [10:30]
Is this one?
Yes.
Increase the count.
At the same time cross it.
So that it is not counted once again.
Yes.
Go forward.
Not one.
Not one.
Not one.
End it.
Is this two?
No.
Is this two?
No.
Is this two?
Yes.
Yes.
So increase the count and again cross it so that it doesn't count again.
Go forward.
Not two.
Not two.
Not two.
Complete it.
Can we say two has also appeared two times in the array.
Perfect.
Done.
Chalo.
Wait.
Go to the next one.
And then we can simply skip this element and go to the next one.
Because this has already been counted.
So we go to the next one.
Okay.
Again, make your counter equal to one.
Again, make your counter equal to one.
## [11:00]
Again, make your counter equal to one.
Again, make your count equal to one.
Okay.
And then we can do that.
So we can do that.
Okay.
Okay.
Now again, you start your loop from here.
Again, you start your loop from here.
I is at this place.
J is here.
Count is one.
Now we are checking how many times two will come in the array.
So is this equal to two?
No, it is not.
So move forward.
Is this two?
No, it is not.
So move forward.
Is this two?
No.
Is this two?
Yes.
So increase the count and again cross it so that it doesn't count again.
Go forward.
I will be here.
J will be at i+1.
Count will again be one.
## [11:30]
Okay.
Is this equal to five?
No.
So go forward.
Okay.
Is this equal to five?
No.
No, it is not.
It is three.
No, no.
Ended.
So this three appeared only once.
Perfect.
Let's go to the next element.
It is a cross.
So do what?
Skip it.
Skip it.
Again a cross.
Skip it.
Something non-cross.
So i will be here.
J will be at i+1.
Count will again be one.
Okay.
Is this equal to five?
No.
To come out of the array.
Now we can say this five appeared only once in the array.
## [12:00]
Only once in the array.
Okay?
Great.
Then you move to four.
This way.
J will start from i+1.
Counter is one.
It has ended.
So we can say four has also appeared only once in the array.
Only once in the array.
So again by using this logic we are able to print the frequency of each element.
The main part here is that we have to cross out elements so that they are not printed once
again.
Yes.
Does the approach look good to everyone?
Is everyone gave you the idea that what we are doing and how we are doing it?
Yes.
Great.
## [12:30]
Okay?
Now let us try to code this.
Let us try to code this.
So we will start our loop from i equal to 0.
From the first element i less than n.
i++.
Right?
Here you create a variable count equal to 1.
Right?
For j equal to 0.
Or j will start from which place?
It will start from i+1.
j less than n.
j++.
Here we say if a of i is equal to a of j.
Do count plus plus at the same time.
Cross it.
## [13:00]
Somehow cross it.
So what I will do is I will mark this element as -1.
I will mark this element as -1.
-1 means the element has been crossed.
-1 means the element has been crossed.
Right?
If j loop is finished.
I can print.
I can print that a of i has appeared these many times.
These many times.
Okay?
One more thing we have to consider here is that if the element was already crossed out.
If a of i was already -1.
Because we have to skip these elements also.
Right?
So if the element was already crossed out.
That is -1.
Just skip it.
## [13:30]
How to skip it?
What we can do?
Just do continue.
So continue will skip the remaining part of the loop and directly go to this statement.
That's exactly what we want.
Does this approach make sense to everyone?
Yes?
Right?
Correct.
Now there can be one issue that someone pointed out.
You know what will happen?
Let's say if -1 is already in the array.
Agar -1 pehle si array mein hua.
Then this logic can fail.
Then this logic can fail.
Right?
So what I would recommend is that.
Let's say if the constraint.
Constraints say you that if a of i is from 0 to 10 to power 9.
## [14:00]
Then you clearly know -1 cannot be in the array.
So you can use -1 as a cross.
We can use -1 as a cross.
Correct?
But what if.
What if.
If it is mentioned that the elements can grow from -10 to power 9 to 10 to power 9.
Is now.
What we should use as a cross.
What we should use as a cross.
We should use something that is out of this range.
Something bigger than this.
Or something smaller than this.
So what I will do is.
## [14:30]
I will use.
Int maximum.
Int max.
As the cross value.
As the cross value.
What is int maximum?
It is a value.
The maximum value.
An integer can store.
Or you can just write.
To be simple.
You can just write it.
10 to power 9 plus 1.
So we can use this element to represent a cross.
Okay?
So based on those constraints.
We can decide.
Which element we should use.
For a cross.
For a cross.
Okay?
Great.
Guys, now can you tell me.
What again will be the time and space.
Complexity.
For this food.
How much time we are consuming.
Is this again order of n square?
## [15:00]
Yes, it is n square.
How much space we are consuming?
Space is again order 1.
Because apart from the input array.
We have not created any external storage.
So space will again be order of 1.
Space will again be order of 1.
Okay?
So these are not.
Oh my bad.
This should be a of j minus 1.
Good point.
My mistake.
This should be a of j equal to minus 1.
Not i.
Yes.
Bye bye.
Okay?
A of j equal to minus 1.
Okay?
Miss?
Tell me one thing.
If the constraints were like this.
That n.
Can be as big as 10 to power 5.
## [15:30]
Like will this code work?
Will this code work?
If I say n is till 10 to power 5.
No.
This code will not work.
This code will not work.
Why this will not work?
Yes.
This will cause a TLE.
This will cause a TLE.
Because it is order of n square.
n square means in the worst case scenario.
It can take.
10 raise to power 5 ka square.
That is 10 to power 10 iterations.
Which is way more than 10 to power 7, 10 to power 8.
Hence this will give a TLE.
Right?
Acha.
Yes.
## [16:00]
Will the same thing happen?
Will the same thing happen in this problem also?
Check for duplicates.
Again same issue will happen here also.
Because it is again order of n square.
Again a TLE.
So we need a better way to solve these kind of problems.
We need a better way to solve these kind of problems.
That brings us to the topic for the day.
That is sets and maps.
Sets and maps.
Okay.
First let's talk about a set.
Have you learnt about set in your math classes?
Have you learnt about sets in your math classes?
What is a set?
Let's say I have a set like this.
1, 2, 3.
It is a set.
So tell me one thing.
Can the set contain duplicates?
Can we have duplicates in a set?
Have you seen a set like this?
No.
Set always contains unique elements.
Set always contains unique elements.
Set always contains unique elements.
Set always contains unique elements.
Set always contains unique elements.
## [16:30]
Set always contains unique elements.
Or we can say there are no duplicates.
There are no duplicates.
How it helps us?
It helps us.
It helps us.
It remembers.
The main mode of set is it remembers.
It remembers what you have inserted.
It always contains unique elements.
No.
Set always contains unique elements.
No.
Set always contains unique elements.
No.
Set always contains unique elements.
No.
Set always contains unique elements.
Set always contains unique elements.
Set always contains unique elements.
Set always contains unique elements.
Set always contains unique elements.
Set always contains unique elements.
Set always contains unique elements.
Set always contains unique elements.
Set always contains unique elements.
Or we can say there are no duplicates.
## [17:00]
There are no duplicates.
There are no duplicates.
How it helps us.
It helps us.
It helps us.
It remembers.
The main mode of set is it remembers.
It remembers.
That what you have inserted in this set.
And.
It tells you very quickly.
It has a very fast search.
Or we can say look up.
It is as good as order one time.
It is as good as order one time.
Okay.
So.
I will do a problem on this.
Then you will understand this in a better way.
Okay.
So.
Let's start with the first problem once again.
That we have an array.
And we have to check.
Whether this array contains any duplicate elements.
Or not.
It contains any duplicate element or not.
It contains any duplicate element or not.
Okay.
So.
## [17:30]
Initially what we can do is.
What we can do.
Let's create a set.
First step is.
Create a set.
So.
We have a set like this.
We have a set like this.
Let's call it st.
Okay.
But I will call it set as well.
Set .
Okay.
Now.
Let's start from the very first element.
Very first element.
Guys.
Do we have five.
Present in the set.
Set .
This set doesn't have any five yet.
So.
Do what?
Just insert five in the set.
Okay.
Now.
Let's start from the very first element.
Very first element.
Guys.
## [18:00]
Do we have five.
Present in the set.
Set .
This set doesn't have any five yet.
So.
Do what?
Just insert five in the set.
And move forward.
And move forward.
When you move forward now.
Now.
Set will remember.
Achcha.
Five is inside me.
Five has already been inserted inside me.
Next is six.
Next is six.
Do we have a six in the set?
Do we have a six in the set?
No.
We do not have.
So.
Do what?
Just insert six.
And move forward.
Move forward.
Okay.
Now.
Let's take forward.
## [18:30]
Do we have a one there in the set?
No.
We don't have any one in the set.
So.
Just insert one.
And move forward.
Then we are on this nine.
Do we have a nine in the set?
No.
We do not have any nine.
So.
Simply move forward.
Simply move forward.
But before moving.
Make sure you insert this nine in the set.
Then we are on this eight.
Yes.
Do we have this eight in the set?
No.
We do not have.
Move forward.
Move forward.
Do we have seven in the set?
No.
We do not have seven in the set.
Just insert seven.
And move forward.
Then we are on six.
Guys.
Do we have any six.
## [19:00]
There in the set?
Yes.
We have a six in the set.
So.
Can we say.
A duplicate element has been found.
Duplicate has been found.
Because.
Six was already there in the set.
Six was already there in the set.
So.
Can you see.
When you reach index i.
Your set remembers.
All the elements.
Before it.
Hithanyei elements.
Isse pehle ayaite.
Set remembers information.
For all of them.
You can ask set.
Achsa batao.
Yee element set me haiya nahi hai.
In a constant time.
In constant time.
So.
If we have to code this.
How we can code this.
First of all.
## [19:30]
You create a set.
Of type integer.
Then.
You loop over this array.
Initially set will be empty.
Then.
You run a loop over the array.
i less than n.
i plus plus.
Okay.
Here you check.
If set.
Contains.
If set.
Contains.
A of i.
That means.
We have found our answer.
We can say.
Return to.
That our set.
Contains.
This element.
A of i.
Hence we have duplicate.
Otherwise.
You come here.
You come here.
And you insert.
## [20:00]
A of i in the set.
For future searches.
For future searches.
Right.
That's it.
At the end.
If you were not able to find.
Any duplicate in the set.
You return false at the end.
That's it.
Does this logic and code.
Make sense to everyone.
Right.
How this code is working.
Yes or no.
Yes.
Right.
Now.
If I ask you about the time.
How much time it has been consumed.
For this.
So.
We have a loop running here.
Right.
We check in the set.
Do we have a of i or not.
Yes.
How much time this searching will take.
This searching will take.
As good as constant time.
## [20:30]
So it is order of 1.
Achcha.
If it doesn't contain.
We will come here.
We will insert in the set.
How much time insert will take.
In the set.
Again close to constant time.
Again close to constant time.
Again close to constant time.
So this loop.
Runs for n times.
And do this constant operations.
Yes.
So time is as good as order of n.
Time is as good as order of n.
Yes.
And then how much space we have used here.
Now tell me.
Instead of.
Just having an array.
We have created our own set.
That means we have used some external space here.
Achcha.
How many elements can be there in the set.
There can be n elements in the worst case.
In this set.
Yes.
The space will be order of n.
Space will be order of n.
## [21:00]
Right.
Does this logic make sense to everyone.
If you guys have any doubt.
Let me know.
We can take doubts for 5 minutes.
Then we can do that.
And do the constant operations.
And do the constant operations.
Yes.
So time is as good as order of n.
Time is as good as order of n.
Yes.
And how much space we have used here.
If you guys have any doubt.
Let me know.
We can take doubts for 5 minutes.
Then we can proceed further.
All here.
Set index plane.
Okay.
Okay.
I have created a set.
Which will store integers inside it.
I have created a set.
Which will store integers inside it.
## [21:30]
Let's say.
If we had characters here.
If we had let's say a here.
Then b here.
Then c here.
In that case.
I would have created a set of.
Character type.
Of character type.
Okay.
If you are coding in C++ or Java.
You have to give these types.
But if you are coding.
Let's say Python or JS.
Giving this type is not required.
You can just create a set like this.
That.
St.
Equal to.
New set.
Something like this.
Okay.
But if you are coding in strict type languages.
You need to specify.
This set will contain.
Which type of elements.
Which type of elements.
Okay.
By searching in set is order one.
You can just assume for now.
## [22:00]
It is order one.
The magic behind it.
We will learn in some future classes.
How internally this works.
But for now you can remember.
The searching.
So whatever operation.
We are doing on set.
Let's say we can insert.
We can insert something.
Right.
We can insert something.
We can remove something.
We can check.
We can search something.
We can insert something.
Right.
We can insert something.
We can remove something.
We can check.
We can search something.
Okay.
We can insert a key.
We can remove a key.
We can search a key as well.
Okay.
We can also ask.
How many elements are there in this set.
Okay.
## [22:30]
So all of them.
All of them will just take order one time.
Order one time.
How it internally works is.
You can assume that it works in order one.
Internal implementation we will discuss in the future classes.
Okay.
Right.
Please repeat the time.
So it is part of solving with loops and variables with using sets.
With loops and variables.
Because it is out of the scope.
It is very basic.
Sets.
Yes.
I can explain again.
This is just a constant operation.
Again a constant operation.
We have only constant operations.
So one plus one plus one plus one plus one.
N times this will be N.
So this will be order one.
And space.
Why this space will be N.
Because we have created an external set.
Which is using some extra space.
## [23:00]
That's it.
Okay.
iPad not visible.
Okay.
It is visible now.
Okay.
Is everyone fine with this?
Can everyone understand this logic?
Can we move forward?
Yes.
Great.
Let's proceed further.
Next thing guys.
Let's see the next problem.
Okay.
We were discussing the time of this.
It is order N.
Now if N is around 10 to 5.
Will this order work?
Yes.
This is order of N.
So this should be good to go.
This will give you an accepted word.
And accepted word.
Okay.
Okay.
Okay.
So this is not visible.
Okay.
It is visible now.
Okay.
Is everyone fine with this?
Can everyone understand this logic?
## [23:30]
Can we move forward?
Yes.
Great.
Let's proceed further.
Next thing guys.
Let's see the next problem.
Okay.
We were discussing the time of this.
It is order N.
Now if N is around 10 to 5.
Will this word work?
Yes.
This is order of N.
Okay.
Next thing we have to learn is about maps.
Now in this problem.
Right.
We have to find frequency of every element.
We have to find frequency of every element.
Okay.
Now for this problem.
We can use something known as maps.
We can use something known as maps.
## [24:00]
Maps again contains unique elements.
Maps again contains unique elements.
Unique keys we can say.
Unique elements are unique keys.
Okay.
Set only contains keys.
Whereas map contains a key value pair.
Right.
Unique key.
No duplicates.
Right.
Maps contain unique key value pairs.
Unique key value pairs.
Again there can not be any duplicate.
It remembers again what you have inserted in this.
It remembers what you have inserted in the map.
Again it has a fast search or lookup.
## [24:30]
Again order one.
Similar to order one.
Right.
When we insert.
We just don't insert a key.
We insert a key value pair.
We insert a key value pair.
We insert a key value pair.
Key value pair.
Or we can remove a key.
We can search for a key.
Remaining functions remain the same.
They remain the same.
Okay.
Does everyone understand what is a key value pair?
Guys have you seen json?
Let's say we have a json like this.
Let's name.
Let's say name is Dhruv.
Right.
Age is 25.
Right.
You can have these kind of key value pairs.
Key value pairs.
Right.
## [25:00]
So, this is basically a map.
This is basically a map.
Okay.
Let's see how this.
How this map can help us.
This frequency problem.
How this map can help us solve this frequency problem.
Let's see.
So, now instead of creating a set.
We will create a map.
So, let's create a map.
Okay.
Our goal is to find frequency of each element.
Like this.
We have to find frequency of each element.
Like this.
We have to find frequency of each element.
Like this.
We have to find frequency of each element.
Like this.
So, now instead of creating a set.
We will create a map.
So, let's create a map.
Okay.
Our goal is to find frequency of each element.
Like this.
Okay.
So, what we do is.
We start from the first place.
Okay.
## [25:30]
So, is this one.
There in the map.
Do we have a one there in the map.
No.
One is not there in the map.
It means one has appeared about the very first time.
So, we can insert a key value pair.
Okay.
One has appeared once.
One has appeared once.
Okay.
Then we do Y++.
Then we reach here.
Now we check.
Do we have a one there in the map.
So, we can insert a key value pair.
Okay.
One has appeared once.
One has appeared once.
Okay.
Then we do Y++.
Then we reach here.
Now we check.
Do we have a one there in the map.
Yes.
We have a one there in the map.
So, increase its count.
Increase its count.
## [26:00]
Count becomes two.
Count becomes two.
Then you go here.
Then you check.
Do you have this two in your map.
Do we have a two there in the map.
No.
It is the value.
Not the key.
If you look at the keys.
Do we have a two.
No, we do not have a two.
So, we insert a two here.
That two has appeared for the very first time.
For the very first time.
Great.
Go further.
Then we check here.
Do we have a three there in the map.
No.
So, three has appeared for the very first time.
You insert three comma one.
Three comma one.
Then you go to the next one.
You see a one here.
Right.
So, one is already there in the map.
So, you increase this count.
## [26:30]
You make it three.
You make it three.
Okay.
Then you go to the next element.
Do you have two in the map.
Yes, you have a two in the map.
So, increase the frequency.
Count becomes two.
Count becomes two.
Then you go here.
Do you have a five in the map.
No.
So, insert five in the map.
And frequency is one right now.
Then you go and check here.
Do you have a four in the map.
No, you don't have four.
So, you insert four.
And say after that.
Four has appeared for the very first time.
Now, our answer is nothing but just this map.
Just this map.
Just print this map.
And we have our answer.
We have our answer.
So, depending on whichever language you are using.
## [27:00]
You are using C++, Java, JS or Python.
Right.
You just see the syntax and how you can print your map in your corresponding language.
But does the logic make sense to everyone?
Right.
How this map will help us find the answer in a very easy way.
In a very easy way.
Yes.
Right.
Okay.
So, if we have to code this.
What we can say?
We can create, let's say, a frequency called map.
Let's create a map named as frequency.
Okay.
Right.
We create a frequency map.
Then we traverse over the i.
So, for i equal to zero.
## [27:30]
i less than n.
i plus plus.
Okay.
First we check.
If this map.
I'll call it just MP.
Let's keep similar names map.
We'll check if this map contains.
If this map contains a of i.
If it already has a of i.
In that case, what we should do?
We should increase the count.
So, we'll do map of a of i plus plus.
So, this is our key.
Increase its frequency.
That's it.
Okay.
If it is not there in the map.
If it is not there in the map.
You say map of a of i equal to 1.
## [28:00]
That you insert it in the map.
Just print this in the map.
That's it.
At last, just print this map.
Just print this map.
Okay.
Guys, I am writing pseudo code.
So, the syntax may change based on your language.
But I hope the logic makes sense to everyone.
Logically, things should be fine.
Yes.
Right.
Please repeat map.
There was lag.
Lag lag again.
Okay.
So, I'll repeat once again.
I'll repeat once again.
Let me check of the speed.
Speed seems to be fine.
Guys, is it fine now?
Or do we still have lag?
## [28:30]
Again lag.
Okay.
So, let me re-join once again.
I'll re-join guys in a minute.
Don't worry.
I'll explain key value pair once again.
Let me know if it is fine now.
Is everything fine now?
Can you see if it is moving perfectly fine?
One, one, two, three, one.
It is fine.
Okay.
Let me know if it is fine now.
Is everything fine now?
Can you see if it is moving perfectly fine?
One, one, two, three, one.
It is fine.
Okay.
Okay.
Let me know if it is fine now.
Is everything fine now?
Can you see if it is moving perfectly fine?
One, one, two, three, one.
It is fine.
Okay.
Let me know if it is fine now.
Let me know if it is fine now.
Is everything fine now?
Can you see if it is moving perfectly fine?
One, one, two, three, one.
That is fine.
## [29:00]
Okay.
Let me know if it is fine now.
Let me know if it is moving perfectly fine.
One, one, two, three, one.
That is fine.
Yes.
Chal.
Great.
I will explain once again.
Now we have a code also.
We will do a small try run.
That will also make sense.
Okay.
So what basically is a key value pair?
That if you think of JSON.
If you have done basic JavaScript.
JSON is nothing but a key value pair only.
JavaScript object.
Right?
You have a key name and value growth.
You have a key age with value 25.
Right?
So these are key value pairs.
These are key value pairs.
Okay.
This will make more sense when we do more problems.
## [29:30]
Let's start from here.
Okay.
Now our goal is to.
We have been given this array.
And our goal or our maksad.
Is to print this frequency for every element.
Okay.
So we first of all create an empty map.
It is empty right now.
Okay.
We start from the very first element.
We check.
Is this element a of 5.
That is one.
Is this element there in the map.
So it has appeared for the very first time.
So what we do?
We insert this in the map.
Saying this has appeared for the very first time.
So we will say.
One has appeared.
One time.
One time.
Great.
Then we go forward.
Then we go forward.
Again we check.
## [30:00]
One.
There in the map.
Yes.
This time we have.
So what do we do?
We increase its value by one.
We increase its value by one.
So this value becomes two.
This value becomes two.
Right.
Acha.
Do we have this two in the map?
No.
We do not have two.
In terms of key we do not have a two.
It serves for keys.
Right.
It serves for values.
So we do not have a two in the map.
So we insert.
Key two has appeared.
For the very first time.
For the very first time.
Great.
Go further.
Now.
Do you have this three in the map?
No.
You do not have three.
So insert this three has appeared for the very first time.
## [30:30]
So this condition will be running.
In this case.
Then you will go here.
Is this one there in the map?
Yes.
It is in the map.
So increase the count by one.
Increase the count by one.
Go further.
Check.
Do we have this two in the map?
Yes.
We already have.
So increase its value.
Increase its value.
Do you have five in the map?
No.
So this state will be running.
Five has appeared for the very first time.
Then you go here.
Is four there in the map?
No.
So insert four has appeared for the very first time.
Done.
This loop has been completed.
Just print this map.
## [31:00]
You have your answer.
Now this makes sense to everyone.
That how this map.
Is helping us.
Find this.
Frequency for every element.
Frequency for every element.
Yes.
Easier.
Now again.
If I ask you.
About the time and space.
How much time and space.
Is being consumed here.
So as we discussed.
This contains function.
This insertion.
Updation.
All of them are constant operations in a map.
Okay.
So this will not affect our time quantity.
It is as good as order of n.
N times we are doing some constant operations.
## [31:30]
So it is order of n.
How much space we have used.
So this time we have created a new map.
Right.
We have created a new map.
So this will be order of n space.
Order of n space.
Is this clear to everyone?
Is everyone able to follow up to this point?
No.
There is no way we can do in order of n space.
We need.
We need a map for this.
But if the array was sorted.
Yes.
Then we can do in order and time and order of n space.
We will discuss that when we will cover sorting in more depth.
Okay.
Again TC is login.
Why you are doing this.
So Kevin.
One very important rule to remember is.
Currently we are learning about hash set and hash maps.
Right.
So there we assume.
On an average.
It is constant.
It is constant on average.
Right.
## [32:00]
Again, TC is login, why you are doing this. So Kevin, one very important rule to remember
is currently we are learning about hash set and hash maps, right? So there we assume on
an average, it is constant, it is constant on average, right? If you are appearing for
an interview, then you will always assume this, that hash set and hash map will take
constant time, will take constant time. But in reality, they can take order and time also.
We will discuss that when we cover internal implementation. But for now, good to assume,
they take order one. Interviews are also good to assume, they will take order one. Yes.
## [32:30]
Now by default map of X will be zero. So no need to do contains. So why I have written
like this? Because depending on whichever language you are coding in, you may need to check this.
You may need to check this maybe in JS, Python or Java. But in C++, good thing is, you can
remove all of this, you can just write map of A of I++. Because by default, value will
be taken as zero. So what I would recommend is, now you have your logic, try to figure out
syntax yourself, use GPT, how you can code this, syntax. Because I want to keep it as language
## [33:00]
agnostic as possible, so that everyone can learn in their own language.
All right. So let me explain the code in C++. So what I will do is, towards the end, towards
the end I will code some of the solutions on code forces, so that you can get a just
capture how syntax will also work. All right. Good. Now let us move to our next set of problems.
Next set of problems. Okay. Next problem is, count distinct. Count distinct. Okay. Let's
## [33:30]
say we have an array like this. 1, 7, 2, 2, 1, 3, 4, 7. Okay. Let's if I ask you, how many
distinct elements are there in this array? How many different elements are there in this array?
So we will say, we have 1, we have a 1 here, then we have a 7, then we have a 2. Again,
do not count these two ones again. One already covered. We have a 3. We have a 4. We have
a 7. Right. So we have 1, 2, 3, 4, 5, 6. We have 6 distinct elements. We have 6 distinct
elements in this array. 6 distinct elements in this array. Okay. So these elements are 1, 7,
## [34:00]
2, 3, 4, and 7. So we have to find this count. Like how many distinct elements we have in this
array? Yes. How can you solve this problem? What you can use here to solve this problem?
This is the chart. Count is 5. What is something wrong? Oh my bad, my bad. This is what happens
when you do not sleep properly. So 7 I have counted twice. We have 1, 7, 2, 3, and 4. Thank you guys.
## [34:30]
The answer should be 5. There are 5 distinct elements. 1, 7, 2, 3, 4. Yes. Perfect.
Okay. Can we use set? Perfect. We can use set. Yes. Let's create a set. So we will start
from the very first element. We will say insert this one in the set. Okay. So insert
set. Then you go here. Go to the next element that is 7. Again you insert 7 in the set. Insert
7. Then you go here. You insert 2 in the set. So 2 gets inserted. Perfect. Okay. Now again
## [35:00]
we have a 2. Again we have a 2. You can check. If it already contains, do not insert once again. But
that thing set can do for yourself. So if you try to insert 2 once again, that request will
be ignored. Because set doesn't allow duplicate elements. So this request will get ignored. Okay.
Even if I write a code like this, that we create a set. You create a new set. You run a loop
over this array. For i equal to 0, i less than n, i plus plus. Okay. So we will just say set.insert.
## [35:30]
You just insert this a in the set. And then at last you can just print its size. Print the
size of this set. That's it. Now the good part is, even if you try to insert 2 once again,
that request will be ignored. Why? Because it doesn't allow duplicates. Request is ignored.
Then you go to 1. You want to insert 1. But 1 is already there. That request will be ignored
## [36:00]
by default. Do not worry. Then you go here. Is 3 there in the set? No. Sorry. This will
get inserted. This 3 will get inserted. Then you go here. Then this 4 will get inserted.
7 is already there in the set. Even if you request it once again. This request will be ignored.
And this is over. Set has 1, 2, 3, 4, 5 elements. So we will say the answer is 5. The answer
is 5. Okay. Easy. Does this make sense to everyone? If you are using sets and
maps, if you see your code is very simple. Code has also become smaller. Yes. Right.
Is everyone here with this? I can't see the chat guys. Yes. Okay. Here. Yes. How much time
## [36:30]
and space being consumed here? How much time and space being consumed here? Time is ordered and
space also order of space. Yes. Time, order of space also order of space. Great. Okay.
See. Okay. Now let us move to the next problem. Next problem is we are given two arrays. We
## [37:00]
are given two arrays and we have to find union of them. We have to find union of two arrays.
Union of two arrays. Okay. Let us say in the first version the elements are distinct. So let us
say if we have A. A is 1, 7, 5, 2, 4, 8, 10. Let us take B also. B is 7, 5, 1, 11, 12. So we
are saying no duplicates allowed. So if we talk about let us say only array A. So duplicates are not allowed. If we talk about B, duplicates are not allowed in the array. Let us solve this
## [37:30]
are not allowed in the array. Let's solve this version first. Where does everyone know what you
mean by union? What do you mean by union? Union means include everything at least once. Or we can
say include everything exactly once. So we will include one in the answer. Then include seven in
the answer. Or we can say put everything that is in the first array. Then in the union, will this
## [38:00]
seven come once again? Do we need this seven once again in the union? No. It is already
there. So we can skip it. Do we need this five again in the union? No, it is already there.
Do we need this one? Already there. Do we need eleven? Yes, eleven is not there. So insert it,
insert it. Insert this eleven. Is this twelve there in the union? No. So insert this twelve
aspect. Twelve aspect. So this will be the union of, union of these two acts. These two acts, right?
Is the problem sitting here to everyone? Everyone understands what do we mean by union?
## [38:30]
Yes. Okay. Great. Now, how can you solve this? How can you find union of two arrays, union of two
arrays? Yes. Can we use set once again? Let's just create a set, an empty set like this. First,
insert all the elements of this array. Then insert all the elements of this array. Just print your set,
you have your answer. Yes. So first you create a set, create a set, right? Then you run a loop. First of all,
on the array. So for i equal to zero, i less than n, i plus plus, right? You say set dot insert
## [39:00]
b of i, b of i. Be very careful. I am using m here and n here. So the sizes can be different. As we can see,
let's say array A has n size, n elements and this has m elements. So insert all elements of b in this set as well. So you try to insert this 7, but request is ignored.
## [39:30]
Insert this 5. Request is ignored. Insert this 5. Request is ignored. Insert 1. Request is ignored. Then 11. 11 is not it. Insert it.
Insert 11. Then insert 12. Just print this set, you have your answer. You have your answer.
Yes. Does this make sense to everyone? But again, how set is helping us to solve all these problems very, very easily.
## [40:00]
Yes. Again, time and space will be, time is order n. Guys, is it now order n or it is something else? Let's analyze.
So here we create a set. Constant time operation. No worries. This loop runs for n times. This loop runs for m times.
This will contain in the worst case n plus m elements. Let's say if there was no, there were no common elements
between these two. Let's say if it was 1, 2, 3, 4, 5, 6, 7. This was 8, 9, 10, 11, 12, right? So this set
## [40:30]
will contain how many elements in the worst case? n plus m, right? So if you combine that all these times,
this will be n plus m plus n plus m. n plus m plus again n plus m. If you simplify this,
this will be 2 into n plus m. You can remove constant and say the time would be n plus m.
Time would be order of n plus m. And that's how much space we have used.
Space will again be order of n plus m. Okay? So do not say this order n because both of them can have
## [41:00]
different sizes. So better to include both of them in the answer. Both of them in the answer.
Okay? So manish, good point, manish has raised a good point. Sir, when we are printing union,
does the order matters? order matter karta hai kya? In which order we are trying to print
this set? So currently that we are solving, this ma matter nahi karta hai. But sometimes in some cases,
in some, on some platforms, the order can matter. They can say, achcha, print the union of this,
of these two arrays in increasing order, in ascending order. So what we can do, once you have this set
## [41:30]
with you, okay? This set-se, you can put all elements in a vector array. You just put one,
two, or this set doesn't maintain an order. An element can be in any order in the set. So you
extract all of them in array. And then you call the inbuilt sort function. Then you call the inbuilt
sort function and then print the array. Okay? So you may need to do these last changes,
these minor changes, if some specific order is being asked. But for now, I am not, let's say,
expecting you to print in any specific order. Even if you print in any order, this works for me.
## [42:00]
Yes. But definition, this set can be in any order. So I'll just write it.
Keys can be in any random order. In any random order. Okay? In maps also, in sets also. Keys can be in
any random order. Okay? So I've shared a doc with you guys in the evening. So I'll open that doc once
## [42:30]
again. Maybe this should be here. Yes. So I've already shared this doc on discord. It will give you a
brief notes on sets and maps, right? And towards the end, you will see the syntax in your languages.
Like C++ this syntax will be like this. Okay? Java will have syntax like this. Python will have syntax like
this. JS will have syntax like this. Okay? But if you see, if you talk about in terms of only DSA,
the logic part, in every language, we will have these random functions. Insert kar do, remove kar do,
contains check, check kar lo haiyeh nahiyeh, size bata do, right? In map, we will have a put operation ki,
## [43:00]
insert this key value pair, get the key value pair, erase it, check karo ki haiyeh nahiyeh and get the size,
number of keys, right? So logically, we have to focus on this part. Syntax is the easiest part to care about,
but your logic is the main thing. Thik hai? Coming back. Yes. Okay. Let's check.
Thik hai. First, I'll do one thing. Let's take a small break for five minutes,
till then I fix it. Thik hai. No lag? Apti ko kya? Yes. Dog is shared in announcements. Look,
## [43:30]
you can check from there. Let's do a quick poll.
Let's take a small break for five minutes, it's currently 9:40. Okay. Let's take a small break.
## [44:00]
A small break till 9:45.
Then we will continue with the remaining set of problems.
Thik hai, till then I fix it.
## [44:30]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [45:00]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [45:30]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [46:00]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [46:30]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [47:00]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [47:30]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [48:00]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [48:30]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [49:00]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [49:30]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [50:00]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [50:30]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [51:00]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [51:30]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [52:00]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [52:30]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [53:00]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [53:30]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [54:00]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [54:30]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [55:00]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [55:30]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [56:00]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [56:30]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [57:00]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [57:30]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [58:00]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [58:30]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [59:00]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [59:30]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [60:00]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [60:30]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [61:00]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [61:30]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [62:00]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [62:30]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [63:00]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [63:30]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
## [64:00]
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thik hai, till then I fix it.
Thank you.
