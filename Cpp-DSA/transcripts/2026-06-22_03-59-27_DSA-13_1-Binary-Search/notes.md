# DSA-13.1-Binary-Search

## [00:00]
So let's learn a few fundamental concepts that will help you a lot in your binary search
journey.
Let's solve this question.
So this question says that we are given a string which contains some leading false values
in the beginning and then some trailing true values at the end.
We have some leading f's and then trailing true's.
It is possible that we have all true's and all false are absent before this, right?
Or maybe we have only false elements and this true is missing from here.
Okay.
Let's see what will be the answer in each of these cases.
So in the first example, we find our first true at this location, yes, at index 4.
So answer will be 4 for the first test case.
## [00:30]
Where do you find the first true in this string?
Yes.
You find this at index 0.
Perfect.
Where do you find first true in this case?
You don't find any true, right?
In this case the answer is minus 1.
Answer is minus 1 that you are not able to find the location of the first true.
Okay.
So if I ask you to solve this problem, what is the first solution that comes to your mind?
What you can do here?
Right.
You can simply write a loop over this thing.
Yes.
And as soon as you find the first true, that will be the answer.
Yes.
You can do something like this.
Now you start traversing from the beginning.
As soon as you see a true value, you say that index itself is the answer.
If you are not able to find it even after reaching the end, like in the last test case,
## [01:00]
the answer will be minus 1.
Answer will be minus 1.
Yes.
But if you write this code, this code will take how much time?
This will take order and time.
This will take order and time.
This thing is nothing but just a linear search solution.
This is a linear search.
That we are traversing over the array linearly.
Normally.
Now, can we use this fact that we only had false in the beginning and trues at the end.
There are some leading false and trailing true values.
Can we use this fact to find the location of the first true in an optimal way?
In an optimal way.
Okay.
## [01:30]
So we are searching for the first true.
If we apply linear search, that takes order and time.
Can we apply binary search here?
We know something about binary search.
Can we apply binary search?
But to apply binary search data must be sorted.
So is this data sorted?
Hmm.
False and trues.
So we can treat false as zeros.
We have already seen this before.
Yes.
And we can treat all trues as one.
If we do that.
Now can we see.
Is this data sorted?
Yes.
This data is for sure sorted.
Right.
It is same as saying we want to find the location of the first one.
Location of the first one.
This data is sorted.
Amazing.
Let's see.
## [02:00]
How we can apply binary search.
How we can apply binary search.
Let's look at this example.
Quickly add a page in between.
Okay.
Now.
How do we apply binary search?
Yes.
That is very simple.
Right.
You keep L pointer at zero.
R pointer at N minus one.
Yes.
Next step is.
You calculate mid.
So mid in this case will be eight.
That is L plus R divided by two.
Zero plus sixteen divided by two.
That will be eight.
You land here.
Okay.
Now.
At this place you see a true value.
You see a true value.
## [02:30]
Right.
Okay.
So what we do here.
If this is a true value.
We know that everyone.
After this will also be true.
Yes.
And we want the location of the first true.
So can we find a better answer on the right hand side?
No.
We are finding the best true.
That is the present at first location.
Right.
Okay.
So we see.
At this mid.
We found a true.
We find a true.
Okay.
What do we do here.
We say.
Till now.
The best answer is eight.
Okay.
And now let's search for even a better answer.
On which side.
Yes.
A better answer can exist only on the left hand side.
## [03:00]
So what do we do.
So what do we do.
We move this r pointer to.
Mid minus one.
Saying this.
That this is our search space.
Now this is our search space now.
Okay.
Again.
Now we calculate mid once again.
Mid will come out to be three.
Okay.
Now you land at a false value.
Now you land at a false value.
You know that this is false.
Everything before this will also be false.
So there is no point in searching.
In that side right.
Should directly search on which side.
On this.
Right hand side.
So what do we do.
We move our L pointer to.
We move our L pointer to.
Mid plus one.
Mid was at three.
We should move L pointer to.
This location.
## [03:30]
So L reaches at this location.
Now L is at four.
R is at seven.
Mid will come out to be five.
Mid comes out to be five.
Okay.
Now at mid.
What do you find.
You see a true value.
You see a true value.
So the first step we do.
Currently the answer was eight.
We found a better answer.
Right.
So we say.
The best answer till now becomes.
This five.
This five.
Okay.
And.
We are trying to find the first true.
So on which side we should search now.
On the left side or the right side.
Correct.
We should search on the.
Remaining left hand side.
So we will move this R to.
Mid minus one.
R to.
## [04:00]
Mid minus one.
So R also reaches at the same point.
Yes.
Mid also reaches at the same point only.
All of them are at index four now.
Yes.
You see again a true value.
So you update your answer.
To this four.
To this four.
And eventually you complete the process.
Right.
You see you find a true value.
You found a true value.
What you should do.
You should search on the left hand side.
That means.
Move your R pointer to.
Mid minus one.
And hence.
Both of them have crossed each other.
Hence we can stop this.
Binary search.
Hence we can stop this.
Binary search.
Right.
Let's write the code for this.
So.
## [04:30]
L starts from zero.
R starts from.
N minus one.
Okay.
Let's also create an answer variable.
That is negative one.
In case we are not able to find.
Any true value.
It will stay minus one only at the end.
Then we write normal binary search.
While.
L is less than equal to R.
Great.
We find mid.
Mid will be.
L plus R.
Divide by two.
Okay.
Then what do we check here.
We check.
If at this location.
A true value.
If we find a true value here.
What do we do.
We update our answer to mid.
Great.
Answer to mid.
And we want.
## [05:00]
Even a better answer now.
We are searching for the first true.
So.
A better answer can only exist.
On the left hand side.
On the left hand side.
Right.
So.
We will update our.
R to.
Mid minus one.
How do you remember these things.
Very easy to remember.
So you can always draw a diagram.
Let's say.
L is here.
R is here.
You calculate mid.
Yes.
Now.
If you want to search on the left hand side.
And.
If you want to search on the right hand side.
We will move your L pointer to.
Mid plus one.
That's it.
So.
Because you want to search on the left hand side.
You will.
Say.
## [05:30]
R equal to.
Mid minus one.
And.
If you see.
A false value here.
You will update L to.
Mid plus one.
L to.
Mid plus one.
That's it.
And at the end.
You can.
Print this.
Answer.
Yes.
I hope this makes sense to everyone.
Right.
Thicken.
So.
Let's see how this will work in the last test case.
L will be here.
R will be here.
R will be here.
You find mid.
Mid is here.
Correct.
Okay.
Now what do you do?
You say it is a false value.
So.
## [06:00]
It means.
True cannot be there before this.
So we will search on the right hand side.
So.
That means L will become.
Mid plus one.
L will reach at.
Mid plus one.
That means at.
This location.
Nine.
Eight.
This is nine only.
Yes.
This is nine.
Ten.
Okay.
Great.
Again we calculate mid.
Mid will be what?
Nine plus sixteen by two.
That is.
Twenty-five by two.
That is twelve.
So we land here.
Again we see a false value.
That means.
The part before this is of no use.
Mid plus one.
Update your L to.
## [06:30]
Mid plus one.
Great.
Again.
Re-alculate the mid.
Mid will be.
Fourteen now.
You see a false value.
Again.
Left part is of no use.
Update L to.
Mid plus one.
Again.
You calculate mid.
Mid is false.
Again you find.
False at this mid.
Mid will land here only at this place.
Again it is false.
Move L to.
Mid plus one.
You reach at the same place as R.
Mid will also now.
Be at the same point.
As L and R.
Again you see a false value.
Move in the right hand side.
So that means move L to mid plus one.
And binary search eventually ends.
It ends.
Right.
## [07:00]
So this answer was never updated.
You always.
Kept on moving right hand side.
Yes.
So answer at the end.
Remained minus one only.
It remained minus one only.
Awesome.
Let's see what will happen in this test case.
L will be here at zero.
R will be here.
Initially mid will come out to be at this place.
Ok.
So this value is true.
We are searching for the first true.
So we update our answer.
The best answer till now is 8.
And search on the.
Left hand side.
That means move R to.
Mid minus one.
Yes.
Mid will also come out to be the same.
R reaches it.
Ok.
Great.
## [07:30]
Again you calculate mid.
Mid will come out to be 3.
Mid will come out to be 3.
Correct.
Again you have a true value.
That means update your answer.
Update your answer to 3.
And search for a better answer on the left hand side.
So R will reach now at mid minus one.
Great.
Again you calculate mid.
Mid will come out to be 1 in this case.
Again mid is true.
Update your answer.
To this.
And search on the left hand side.
That means update R to.
Mid minus one.
Yes.
Mid will also now come out to be at the same place.
We have a 2 here.
Update your answer to this.
And search on left.
## [08:00]
Left means.
R equal to.
Mid minus one.
R reaches here.
And eventually R binary search.
Ends with answer as.
The zero.
Zero.
Yes.
I hope.
Everyone has clear that.
How this binary search covers all the cases.
How this binary search covers all the cases.
Right.
And this just works in log n time.
This just works in log n time.
And order one space.
Order one space.
Great.
So we have seen.
How we can find the location of the first true.
Guys.
What if.
We were asked.
To find the location of the last true.
Like in this case.
The answer should be 12.
Yes.
## [08:30]
In this case.
Last true is at index 16.
In this case.
We do not have a true.
So answer is minus one.
Okay.
First problem we are given.
T in the beginning.
And false at the end.
It is like the.
Other case around.
So it was first.
We had leading false.
And trailing true.
Now we have.
Leading true values.
And trailing false.
And now we want to find the location of this.
Last true.
Last true.
Again.
The data seems to be sorted.
That you can treat.
True as ones.
And you can treat.
False as zeros.
So it is again sorted.
But now in.
## [09:00]
Descending order.
Right.
So again linear search can be applied.
But that again takes order in time.
Can we apply binary search?
Yes.
We can apply data is sorted.
Basically that is the important part.
Let's discuss about data.
Let's discuss about data.
Let's discuss about it.
Now what happens when you land at a true?
Let's say you start a binary search here.
L is here at 0.
R is here at 16.
You find mid lands at 8.
Okay.
Okay.
Now.
Mid lands at 8.
You see a true value.
Amazing.
Update your answer to true.
Update your answer to this 8.
Index data.
Okay.
Now you want to find the location of the last true.
## [09:30]
Okay.
So think logically.
Where you should search the answer.
On the left hand side or the right hand side.
Yes.
You want the last true.
That can exist only on the left.
Sorry.
On the right hand side.
On this part.
So what we will do.
We will move our L pointer to mid plus 1.
Mid plus 1.
Yes.
Calculate the mid.
Mid will land at 9 plus 16.
25.
That is.
12.
This location.
Okay.
Again you saw a true value here.
So you update your answer.
To this 12.
And in hope of a better answer.
You search on the right hand side.
You reach here.
Yes.
## [10:00]
Now if you see the only change we have made till now is.
When you see a true value.
Update your answer.
And you want to find a better answer.
That can only exist on the right hand side.
So instead of moving left.
You want to now go right.
You want to go right now.
That means you should update.
L to mid plus 1.
You should update L to mid plus 1.
Yes.
And if you see a false value.
You should.
Very easily.
Be able to come up with this.
That if you see a false value like this.
Let's say if I landed at a false place.
You want to go left.
You want to search in the left part.
Okay.
In this case.
L is at 13.
## [10:30]
R is at 16.
You find mid will be somewhere here.
So this is false.
The remaining part will also be false only.
So no need to search here.
Update.
R to mid minus 1.
Yes.
Search on the left hand part.
Only this part.
Again mid will come up at this place only.
You see a chart is false.
Search on the left part.
That means make R equal to mid minus 1.
So R reaches here.
And binary search stops.
And binary search stops it.
Yes.
Very easy to realize this.
If you are able to understand.
This fundamental concept.
The journey ahead will be a lot simpler.
Right.
So now let's see some applications of this.
## [11:00]
In the next part.
Alright.
Let's continue.
Now we have a question.
In which we have to count all elements.
Less than equal to x.
Okay.
And we are given an array.
And we will get some queries.
Let's say the first query is 4.
Now we have to count how many elements.
Are less than equal to 4.
This 1 is.
Less than equal to 4.
Then we have this 2.
Right.
Then we have this 3.
Then we have.
This 1.
Right.
So there are.
How many?
4 elements.
Which are less than equal to 4.
Okay.
How many elements are less than equal to 2.
So 1 is.
Less than equal to 2.
Then we have 2.
Then we have this 1.
## [11:30]
Right.
So 3 elements.
There are 3 elements.
Okay.
Then we have 5.
So what all will be counted?
1 will be counted.
5.
This 2.
Then 3.
Then this 5.
5 and 1.
How many elements?
1, 2, 3, 4, 5, 6, 7.
7 elements are less than equal to 5.
Okay.
So if I ask you the first brute force solution for this.
It's very simple sir.
As soon as we get a query.
Just iterate over the array.
And maintain a counter.
Yes.
What will you say?
Just write a loop over this array.
So for i equal to 0.
i less than n.
i plus plus.
We will say if.
## [12:00]
This a of i.
Is less than equal to x.
X will be given in the query.
First it's 4.
Then 2 and so on.
We will just do.
Count.
Plus plus.
Right.
Can maintain a counter here.
Equal to 0.
And print this.
Count at the end.
Count at the end.
But.
You will do this thing for every query.
Right.
So for a single query.
The time will be how much?
Order n.
For q number of queries.
So much.
It will become.
Order of q into n.
Order of q into n.
For every query.
You run a loop of n.
And if I tell you.
The constraints are pretty big.
## [12:30]
Constraints are till 10 to 5.
5.
That means.
If you write this solution.
What you will get?
Yes.
You will get a TAE.
Interview reaction as well.
If you are not able to optimize it.
Further.
Okay.
Let's see.
How we can optimize it further.
Okay.
Now.
We have to count.
How many elements are less than equal to x.
Now.
If we apply that true false logic.
For example.
The first query was 4.
Right.
So.
What all elements should be counted.
Let's write true false for that.
I think this one should be counted.
True.
It should be counted.
Then two should be counted.
## [13:00]
Okay.
Then three should be counted.
Then this one should be counted.
Correct.
Meaning values should not be counted for x equal to 4.
They should not be counted.
Okay.
Now.
All of them are placed at random values.
At random locations.
Yes.
Hmm.
Can we apply binary searches?
No.
We cannot apply that.
Because the data must have been sorted.
Okay.
So.
Sir.
Can we sort this array.
Before we start answering the queries.
Can we sort this array.
Before we start answering the queries.
Yes.
Let's try that.
Let's try that.
If we sort this array.
## [13:30]
Let's add some pages in the middle.
Let's run with this.
Okay.
Okay.
Maybe I'll erase this.
We'll do this once again.
When we reach here.
Alright.
So.
Let's sort this array.
Let's sort this array.
That can give us a lot of clarity.
So.
If we sort this array.
Let's see what it will look like.
## [14:00]
It will be.
We have one.
Two times.
One.
Then we have.
Two.
Then.
We have a three.
Do we have a four?
No.
Do we have a five?
Yes.
One.
Two.
Three times we have five.
Then.
We have two.
Six.
Then seven.
Two times again.
Six.
And double seven.
Have I counted everything?
Yes.
Looks like it.
Three.
Now.
Now comes the interesting part.
Now.
## [14:30]
If the.
Query was four.
We should count this one.
We should count this one.
We should count this one.
We should count this two.
We should count this three.
And.
After this point.
None of them should be counted.
After this point.
None of them should be counted.
Yes.
Now.
If you relate this with the previous thing we have discussed.
Now.
The problem is same as.
Finding the location of the last true.
If you are able to find this.
Let's say we are able to find the index.
So.
Index of the first element is zero.
It is one.
Two.
Three.
Four.
## [15:00]
Five.
Six.
Seven.
Eight.
Nine.
All elements should be counted till that point. Yes. So if index is three, that means your answer will be how much? Yes, answer will be four. If the last true was present at index zero, that means the answer would have been, yes, it would have been one. It would have been one. So how can you write the code for this now? Yes, it is same as finding the last true, finding the last true. So let's write the code for that. So your binuses start from index zero, R, N minus one. We are trying to find the location of this last true. So we maintain one answer equal to minus one. You should always take care of cases in which, let's say,
## [15:30]
the answer remains minus one at the end. So very important to maintain this variable. So while L is less than equal to R, you find mid, you calculate mid, mid will be L plus R divided by two. Then what do you do here? You check. If this element is in the true region or the false region, how do you check true or false? Yes, you check. What will be true here? What will be true here? Which all elements are good? Or which all elements will be counted? All elements which are less than equal to X will be counted. Right? It is given in the problem statement. Yes. So we write, if A of this mid,
## [16:00]
is less than equal to X is less than equal to X, it means we are in the true region. In the true region. We update our answer to mid. And we want to find the location of the last true. So we search on the right hand side. So we do L equal to mid plus one.
If we land on a bigger value, let's say we landed on maybe, let's say this seven. We know it is bigger. None of them should be counted. Go on the left hand side. So update R to mid minus one. Update R to mid minus one. Yes. Now you will have this index with you at the end. You will have this index with you at the end. Right? So if index comes out to be three, in that case, the answer is four. So can you directly print answer plus one as your final answer?
## [16:30]
Can you say your answer will be answered plus one at the end? The count will be answered plus one. Yes. It is perfect. So what if guys, everything was false only? What if we had to count all elements less than equal to maybe zero?
Maybe zero. In that case, everything would have been false. And our answer would have remained minus one only. Yes. In that case, how many elements were less than equal to zero? There were no elements. That means the answer should have been zero only. So answer remained minus one. We wanted it to be zero. The good thing is we're doing a plus one here, which automatically handles this edge case as well. That if no element was found, then answer will be zero only minus plus one, zero. That handles everything gracefully. Perfect. Yes. That's how we can find all the elements less than equal to x using binary search. Right? Now,
## [17:00]
This binary search guys will take how much time? This binary search will take log n time. Log n time. For a single query. For a single query. Right? But we have to apply this binary search for every incoming query. So how many queries we can have? We can have Q number of queries. Right? So from Q into n, this becomes Q into log of n. Q into log of n. And this is within the time limits. Right? So Q is 10 to power 5. Log n will somewhere around 20. That is equal to 10 to power 6, which is way less than 10 to power 8. So this should be working. This should be working.
## [17:30]
This will give you an accepted. For a single query, we have log n. Combined final time taken would be Q into log n. Q into log n.
Maybe we call this function. We call this function for every query. That's it. No extra space is being consumed. So order one is space. Order one is space.
## [18:00]
Now we have used binary search to find the count of elements less than equal to x. Guys, what if I just change the problem to less than x?
What will you change in your code? What will you change in your code?
Yes, absolutely right. Nothing much will change. Now the good region or the true region will be defined by all elements which are less than x.
Yes, you will have all trues at the beginning and then false values here. Right?
You will just remove this equal to from here. That's it.
## [18:30]
And remaining code will remain the same. Okay?
You just put, if it is true, if it is in the true or a good region, you update your answer.
And depending on how you are finding the last or the first true, you make changes in the direction.
That's it.
Easy? Sure.
Let's solve one more problem.
Guys, what if we had to count the same problem, but now we have to count all elements greater than x.
Count all elements greater than x.
Maybe greater or greater than or equal to.
Nothing much will change. Let's say greater than x.
Okay?
Okay.
Okay, I'll just change this.
## [19:00]
Linear search solution is very simple.
You will just update the condition to greater than x.
And as you know, if you do this for every query, this will give you a TA.
Right?
Okay, let's find the correct values for this as well.
If the query says 4, now how many elements are bigger than 4?
It is not bigger.
It is bigger.
Bigger.
Yes.
Then we have 6.
Then we have 7.
6 again.
5, 5.
So we should count 1, 2, 3, 4, 5, 6, 7 elements.
So 7 elements are strictly bigger than 4.
How many elements are strictly greater than 2?
7, 5, 6, 3, 7, 6, 5, 5.
## [19:30]
So 2, 3, 4, 5, 6, 7, 8 elements are strictly bigger than 2.
How many elements are strictly bigger than 5?
So we have the 7, we have the 6, 7, 6.
That's it.
We have 4 elements bigger than this, 5.
Correct.
So we have to answer these queries now.
As I said, we can easily do linear search over this.
That will lead to TLE.
Okay.
Now, can we again apply binary search here?
Let's say the query was 5.
Let's say the query was 5.
So which all elements should be counted?
## [20:00]
We should count this 7.
We should count this 6.
We should count this 7.
We should count this 6.
Except for them, none of them should be counted.
None of them should be counted.
None of them should be counted.
Again, these true-false are scattered.
Yes.
So we cannot directly apply binary search.
But what if we sort this data?
If we sort this data, then these true-false can come together.
These true-false can come together.
So in the case of 5, in the case of 5, which all elements we have to count?
I think we have to count this 6, 6, 7, and 7.
## [20:30]
And we have all false here, all false values here.
Great.
Now you see, the problem has become, you have some leading false values and then trailing true values.
In this, if you are able to find the location of the first true, if you are able to find the location of the first true, that is this index 7.
Can I say, all elements, from the last till index 7 should be counted, all of them should be counted as greater than x?
Yes.
Right.
So if you are able to find this answer, if you are able to find this answer, what you can do here?
You know, everyone should be counted in this region.
## [21:00]
This last index will be n-1.
This index will be answer.
Right.
So overall count will become, yes, this will become the index of this, minus index of this, plus 1.
Plus 1.
Yes.
Now if you are just able to find the location of this first true, we are done.
We are done.
Let's write the code for this.
Very easy code for this, guys.
L is 0, r is n-1.
So you write, also create the answer variable, right?
That is very important.
Let's create answer as minus 1, if you are not able to find it.
So while l is less than or equal to r, we calculate mid here.
## [21:30]
Mid will be l plus r divided by 2.
What do we check here?
We say, now what is our good region?
All elements will belong in this true region.
Yes, we say, if this element is greater than x, yes, then it belongs to this true region.
Yes.
We update our answer to mid.
And what do we want?
We want the location of the first true.
Yes.
So we move in the left hand side in search for a better answer.
r equal to mid minus 1.
Okay.
Otherwise, what do you do?
If you land in this false region, you say, achcha, this region should not be counted directly
## [22:00]
so in this right part.
So you update l to mid plus 1.
l to mid plus 1.
That's it.
That's it.
Right.
Okay.
Now, if you are able to find an answer, if let's say you are able to find this index
7, right, then all these elements should be counted, right.
So this index is n minus 1.
This we have calculated using this answer variable.
Yes.
So overall count will be n minus 1 minus this answer plus 1.
This will be the final answer.
If you simplify this, this negative 1, n plus 1 cancels out.
## [22:30]
So this becomes n minus answer.
This becomes n minus answer.
n minus answer.
But guys, what if, what if this answer remained minus 1 till the end?
For example, if you were counting all elements bigger than 10, then everyone would have been
in the false region itself.
Yes.
In this case, answer is minus 1.
So what you should get as the final count?
That should be 0.
There is no element bigger than 10.
Right.
So you can have a check here.
You can have a check here before printing directly that if answer remained minus 1 only, in that
## [23:00]
case, in that case, what you should do?
You should print directly 0.
That there are no elements that are greater than x.
Otherwise, print n minus answer.
Otherwise, print n minus answer.
Why would we print n minus answer?
Because we know this answer will be the first index of this true.
And we want to count all elements from the last till this point.
Yes.
So this is n minus 1 minus answer plus 1.
This one gets cancelled out and we are remaining with n minus answer.
Yes.
I hope this makes sense to everyone.
This is a very fundamental concept that we use extensively in binary search problems.
## [23:30]
So we know how we can count all elements less than equal to x.
How we can count all elements greater than x.
Now you can be asked some question based on this in assignments.
You have count how many elements, the mix of these two questions.
Count how many elements are greater than equal to x and how many elements are less than
equal to y.
The mix of these two questions.
So how you can solve this?
So if you want to find the count of elements greater than equal to x.
Like in this case.
We know how we can find this count.
Yes.
## [24:00]
Or maybe I'll give you a better example.
I'll just give you a hint that how you can solve this.
I'll note for this entirely.
I'll just give you a hint.
Let's take an array.
So for this you have to apply two different binary searches.
Let's say you want to count all elements that are greater than equal to 2 and less than
equal to 6 maybe.
That means you want to find all elements in this part.
## [24:30]
Now you divide this all into two smaller sub-problems.
First, find this greater than equal to right.
See which all elements are greater than equal to 2.
So you will realize that it is greater than equal to 2, greater than equal to 2, 2, 2 and
so on.
This will be in the true region.
For this first part, this is the false part.
You write a separate binary search for less than equal to 6.
So less than equal to 6.
Who all are less than equal to 6?
## [25:00]
It is less than equal to 6.
And the remaining part is false.
The remaining part is false.
Now, in reality, which all elements should be counted?
Which follow both the criteria?
Which is this region?
Which is true in both of them?
Which is true in both of them?
Right?
Okay.
Now, what you can do here?
So all these elements are greater than equal to 2.
So can you find the location of the first true here?
Yes.
And can you find the location of the last true here?
## [25:30]
Correct?
And based on that, you will get two indices.
Index 2 and index 8.
Right?
Using these two indices, can you say your answer will be 8 minus 2 plus 1, that is 7.
So all these seven elements must be counted.
All these seven elements must be counted.
Right?
So this will become very easy to solve if you are able to visualize this true-false series.
Right?
It is the same problem only.
But two different binary searches.
Very important that you keep the track of edge cases.
Yes?
That what if you are not able to find any element here?
What if answer came out to be minus 1 in this case?
## [26:00]
What if answer comes out to be minus 1 in this case?
In that case, what will be the count that we are looking for?
If you are not able to find any element, which is more than 2,
greater than equal to 2, that means your answer is true, it should be 0.
Count should be 0.
Count should be 0 here as well.
Yes?
Think upon this.
Think upon this.
Make some examples.
It will be easier to solve.
Okay?
Then we have one question that says find smallest element less than equal to x.
Okay?
So, let's say we have this array with us.
Let's say we have this array with us.
Right?
So always think of making that true-false part and remaining code and problem will be very easy.
## [26:30]
Okay?
Let's say if I ask you, x is 7.
Or maybe let's take x as 4.
Now, which all elements, or this would ideally be largest element less than equal to x.
Largest element less than equal to x.
Now, tell me which all elements are less than equal to x.
Let's say x is 4 in this case.
So, this is less than equal to 4, less than equal to 4, less than equal to 4, less than equal to 4.
And all of them are now more than 4.
So, in the false part.
Same problem, guys.
Find the location of the last true.
That's it.
## [27:00]
Or you may be asked to find the smallest element.
Find the smallest element greater than x.
Let's say again x was 4.
In that case, the true will become false.
That's it.
And vice versa.
Now, we'll say 5 is more than 4.
5 is more than 4.
6 is more than 4.
And they all will now come in the false region.
Again, find the location of the first true.
That's it.
So, we'll realize the questions are exactly the same.
## [27:30]
Only this condition will change.
The code will remain exactly the same.
This template will remain exactly the same.
Only this condition will change.
Only this condition will change.
And what do you print at the end will change.
That's it.
So, this will help you to solve the next part of assignment.
In the next part, we'll learn about the new concept.
That is binary search on answers.
That will help us solve aggressive cows,
painter's partition and book allocation problems.
So, see you in the next part.
Hi, everyone.
Let's start with the next set of problems.
That is binary search on answers.
This is the most amazing part of binary search.
So, let's start with this.
So, let's see what is this aggressive cows problem.
So, in this problem, we are given,
as you can see, we are given 4 aggressive cows.
## [28:00]
These are 4 aggressive cows.
You will be given a game.
And you are given some locations of stalls.
So, one stall is at 2.
One stall is at 5.
Next stall is at 10.
And so on.
This data may or may not be sorted.
So, we can sort it if we want.
Now, our goal is to place these cows in these stalls
such that the distance between these cows
is as large as possible.
Because these are aggressive.
If we keep them together, they will keep on fighting.
We want to keep them as far as possible, right?
So, our goal in this problem is to maximize
maximize the minimum distance.
## [28:30]
Now, what does that mean?
Maximize the minimum distance between any two cows, right?
Now, whenever you see this line that maximize the minimum thing
or minimize the maximum,
it should strike you as a binary search problem.
How? I will tell you.
Okay?
Currently, it doesn't look like a binary search problem.
It just says, we have some stalls.
We have some cows.
We have to place it.
And we have to maximize the minimum distance
between these two cows.
I will explain what does this mean, okay?
Now, we have to place four cows on these stalls, right?
So, let's say, we place the first cow here at 2, okay?
## [29:00]
We place the next cow maybe, let's say, at 5.
The next cow, let's say, at 16.
Next cow at, let's say, 29, right?
Now, let's calculate the distance between cows, right?
So, these two are placed at distance 3.
These two are placed at distance 11.
These two are placed at distance 13, right?
So, out of all these distances,
the minimum one is 3, minimum distance is 3.
Our goal is to maximize this gap.
Our goal is to maximize this gap as much as possible, right?
So, in this configuration, the closest distance is 3.
Closest distance is 3, right?
Okay?
Let's try another configuration.
## [29:30]
Let's say, we put the second cow at 10.
Second cow at 10.
Now, in this case, these two cows are placed at a distance of 8.
These two are at a distance of 6.
At a distance of 13.
Out of these three, the closest gap is 6.
Our goal is to even increase it further, right?
Our goal is to increase the gap
or maximize the gap between any two cows.
One possibility can we can place cows like this as well.
There are many possibilities, right?
In this case, the gap we have maintained here is 8.
Here it is 10.
Here it is 16.
## [30:00]
So, minimum of all these three is 8, right?
Minimum is 8.
We have to increase it even further if possible.
So, that is our goal.
That is our goal, right?
Now, how we can find the maximum gap possible?
How we can find the maximum gap possible between any two cows?
Between any two cows.
Let's see.
Let's try for a random number.
Let's say we want to place all these four cows, okay?
While respecting the fact that every two cows should be placed at least a gap of maybe let's say 5.
Can we maintain a gap of at least 5?
Let's try that.
Okay.
## [30:30]
Now, let's start with the very first cow.
Now, can we always place the first cow at the first cow without any problem?
Yes, we can.
Okay.
Let's pick the next cow.
Can we place it here?
Yes or no?
No, we cannot.
Why?
Because if we place the second cow here, the gap between these two will be just 3.
While we want that gap will be at least 5.
We are trying for gap 5, okay?
So, we cannot place it here.
Can we place it here?
Yes, I think we can.
Gap is 8.
So, it is at least 5.
So, it is respected.
We can place the second cow here, okay?
Let's pick the next cow.
Can we place the next cow here?
Yes.
Gap will be 6 only.
Gap will be 6 only, right?
## [31:00]
There is no problem.
Can we place the next cow at 20?
No.
We should respect the fact gap will be at least 5.
Can we place the next cow here?
Yes.
We can place it.
We can place it.
So, gap equal to 5 is achievable.
We can place all these four cows at gap equal to, with a gap of at least 5.
If not exactly, at least 5.
Okay, now let's try for gap equal to 10.
I am just trying for random values.
Can we place these four cows while maintaining a gap of at least 10?
Let's try that.
Let's try that.
Okay.
So, we have placed the first cow at the first store.
Without any worries.
## [31:30]
Great.
Can we place the next cow here?
No.
Gap will be 3.
We want at least 10.
Can we place it?
No.
Gap will become 8.
We want at least 10.
Can we place the next cow here?
Yes, we can.
Gap is how much here?
Gap is 14.
So, that is inspected.
Okay.
Can we place the next cow at 20?
No, we can't.
Gap 4 of the tiger.
Can we place it here?
Yes, we can.
Gap is how much here?
13.
So, we can place it.
Okay.
Now, can we place the next cow here?
Gap will be 7 between these two.
So, cannot place it.
Oh, no.
If we try to put it somewhere in the middle, the gap will decrease, right?
## [32:00]
It will not be respected.
So, that means, if we want to make a gap of at least 10, right?
So, that is not possible.
We cannot put everything.
This cow will be very unhappy, right?
So, gap of at least 10 is not possible.
Gap of at least 10 is not possible, right?
So, tell me guys one thing.
If we are not able to place these cows, by respecting gap of at least 10, but tell you,
can you place these four cows with gap of at least 20 or gap of at least 30 or gap of 11?
Any bigger value than 10?
Is it possible?
Agar 10 be possible nahi hai hai, to be possible on 11, 12, 13, or any more values?
## [32:30]
No.
So, now can you see a pattern?
I'll write a gap here.
Gap can be, let's just start from 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12.
I said, gap of 10 is not possible.
I will not be able to place all of them.
Agar 10 be possible nahi hai hai, to be 11 be ho pae ga?
No.
Because if I'm not able to place them with a gap of 10, if I increase the gap, they will shift further.
I will not be able to place all of them, right?
So, it is all false in that direction, correct?
Okay.
I was able to place with a gap of 5.
## [33:00]
Well, respecting gap of 5 is possible, right?
If I per what we did, we put the second here, third here, and fourth here, right?
Fourth at this place.
Agar gap 5 may respect kar paro?
Will I also be able to respect a gap of 4?
At least 4?
Yes.
Gap of at least 3, yes.
Gap of at least 2, yes.
Gap of at least 1, yes.
Yes.
Let's check for 7 maybe.
Let's check for 7.
Are we able to place all these 4 cows while respecting the fact that everyone has a distance of at least 7?
Let's check that.
So, first cow can always be placed at the first cow without any problem.
Can you place the next cow here?
## [33:30]
No.
Gap 3 we want, at least gap of 7.
Can you place it here?
Yes.
Gap 8, so we can place it here.
Perfect.
Next cow.
Can the next cow come at 16?
No.
Gap 6.
Can you place it here?
Yes.
It is at least 7.
Great.
Can you place the next cow here at 29?
Yes.
Gap 9.
So, gap here is 8, 10, and 9.
It is at least 7, so it is true.
So, if we can keep it in 7, then we will keep it in 7, then we will keep it in 7, for sure.
Right?
Okay.
Let's maybe check for 9.
Are we able to respect a gap of 9?
## [34:00]
Okay.
So, 2, let's place the first cow at the first cow.
Okay.
Can we place the next cow here?
No.
Gap 3 ho jaya.
Gap is 8.
Now, yes, it is more than 9.
We can place it.
Can we place the next cow here?
20 be nahi.
4 ho jaya ga.
Yehaan par 13.
Yes, we can place.
Okay.
Can we place the next cow here?
No.
Gap is how much?
Gap is 7 right now.
If we go further, we are not able to place it.
It is end, right?
So, gap 9 par bhi place nahi kar pare.
Ham gap 9 par bhi place nahi kar pare.
Yes.
Now, only thing to check is, let's check for gap equal to 8.
Gap equal to 8.
## [34:30]
Okay.
So, first cow is placed at the first tall.
Let's check here.
Can we place the next cow here?
No.
Then there is the next cow here?
Yes, we can.
Because we have to now maintain a gap of 8.
Where the next cow will go?
At 16?
No.
At 20?
Yes.
We can place it here.
Next cow we can place at 29.
Now, a gap of 8 has been respected at every point.
Gap is 10, gap is 9, right?
So, minimum is 8.
It is respected.
So, for 8 also we are able to place all these cows, right?
So, now, if you look at this pattern, this sequence.
## [35:00]
Now, can we do a binary search on this gap?
Let's say we fix a gap.
Let's say we fix a random gap of 7.
We check.
Are we able to place all these cows while maintaining a gap of at least 7?
If we can, that means we can place with a lesser gap also.
Yes.
Let's try to increase the answer.
Let's try to increase the answer.
Let's say then we check for 10.
10 gap is too much.
We are not able to place all the cows.
So, we need to reduce it, right?
Because if we increase the gap, it will still not be possible, right?
Try to come back and check for a better balance.
So, in this problem, what we are asked to find?
The maximum gap possible.
So, we have a sequence of all truths, then a sequence of all false, right?
## [35:30]
And our goal is to find this last truth.
Our goal is to find this last truth.
Okay.
Now, let me ask you some simple questions, right?
While we write this binary search, let's first define the lower and the upper limit, L and R, right?
So, what is the minimum gap that can be possible?
I think gap can be zero also.
If we put all these cows in a single stall, gap can be zero also, right?
Okay.
What is the maximum gap possible?
Like, if I just give you two cows, right?
If I just give you two cows, what is the maximum gap you can have between these two cows?
## [36:00]
Yes, you will place the first cow at the beginning and last cow at the last stall, right?
This is the maximum gap achievable.
You cannot have an answer beyond this because there will be at least two cows and you cannot
place it more far away from this.
Yes.
So, maximum gap achievable.
Minimum gap, you can have zero.
Maximum gap you can have is A of N minus one, last stall, minus the location of the first
stall.
These are the upper and lower limits of this gap.
You are not doing binary search on this array.
This may or may not be sorted, right?
We are doing binary search on this answer space, on this gap, okay?
## [36:30]
That if the gap is eight, are we able to place these cows?
If yes, store this in your answer and check for a better value, right?
If not, that means a bigger gap will not be possible.
Try for a smaller value, right?
Okay.
Now, let's write the binary search here.
So, while L is less than or equal to R, correct?
We figure out middle element.
Mid will be L plus R divided by two, right?
Now, what do we check here?
We check if it is possible.
If it is possible to place all these cows, I will pass this array, the location of stalls.
I will pass the value of mid.
## [37:00]
That is the gap we have to maintain, right?
And along with that, how many cows we have to place.
If it is possible to place K cows maintaining a gap of mid, right?
Then we will say the answer is mid and let's try to increase it.
Let's try to increase this gap.
So, we will do L equal to mid plus one.
Otherwise, we will do R equal to mid minus one, right?
And at the end, we will print this answer.
Great.
Let's also create an answer variable.
## [37:30]
Let's also create one answer variable.
We can have answer as minus one or zero, whatever you want to be, right?
This will not matter in this problem.
Okay?
That's how we can apply binary search on this gap.
Now, the last remaining is to implement this possible function, right?
Now, what do we do in this possible function is?
This is a Boolean function, which we will just check.
It is a checker function, right?
That is it feasible to place K number of cows maintaining a gap of this.
So, we will write bool, possible.
So, you receive an array here, the location of these tolls, right?
Then you receive the gap that you have to maintain, right?
## [38:00]
And the number of cows that we have to place.
Number of cows that we have to place.
Okay?
So, initially, can we say that we have placed the first cow at the first toll itself?
Can we say we have just placed the first cow at this toll itself, right?
And the remaining cows we have to place.
Remaining cows we have to place.
Yes?
Okay?
Okay.
Great.
Great.
Okay.
Now, the first toll is occupied.
First toll is occupied, right?
Okay?
Now, we will start iterating from these tolls.
Okay?
Now, we are at 5.
We will check the distance between the previous cow and this toll, right?
## [38:30]
If it is greater than or equal to gap, then only we can place it here, right?
So, for that, we have to maintain where did we keep the previous cow.
So, we have kept the previous cow.
We have kept the previous cow at the first toll, A of 0.
And now, let's start iterating from the indexed 1 toll.
I equal to 1, I less than N, I plus plus.
Okay?
Now, what do we check here?
We check if the current location minus the previous toll, it is greater than or equal to gap,
## [39:00]
then only we can place this cow here.
Yes, then only we can place this cow here.
What do we do?
We say, cows placed plus plus, right?
And we update our previous equal to A of i.
That the last cow was placed here.
Last cow was placed here.
And at the end, what we can say?
That if we are able, if we are able to place cows, if we are able to place at least K cows,
then it is feasible.
If we are able to place, if cows placed is greater than or equal to K,
that means we were able to place all the cows.
## [39:30]
We were able to place all the cows.
Okay?
Let's do a quick drive-in on this, that how this checker function will work.
Okay?
So, let's do a drive-in on this example itself.
So, we have these stalls with us, and number of cows is 4.
Number of cows is 4.
Okay?
So, the maximum gap that we can have is how much?
That is 34.
34.
Right?
So, this, our L value starts from 0.
L is right now 0.
Correct?
And the R value initially is 34.
So, we will try all gaps between 0 to 34.
And try to find the best answer from there.
Okay?
So, we find middle element here.
## [40:00]
Middle will be what?
17.
Now, we will try, can we place 4 cows while maintaining a gap of 17?
So, let's check in the checker function.
We want a gap of 17.
We want a gap of 17.
So, let's bring these cows here.
Now, checking for gap equal to 17.
Gap equal to 17.
All right.
Maybe I'll just zoom it a little bit.
Yes.
So, what do we say here?
Cows place is 1.
Okay?
Cows place.
I'll make a variable for this.
## [40:30]
How many cows we have placed?
It is 1 right now.
And what is previous?
Previous is this 2.
That we have placed the cow at this location 2.
All right.
Now, we start iterating from index 1.
Okay.
Great.
And gap here is 17 right now.
Okay.
So, can we place the next cow here?
Is 5 minus 2 more than 17?
No.
We cannot place a cow here.
Then we check here on the next place.
Is 10 minus 2?
Is this 10 minus 2 greater than or equal to 17?
No, it is not.
We cannot place a cow here.
Then we check here.
Is it more than 17?
No, it is not.
Then 20 minus 2?
## [41:00]
Yes.
The gap is at least 17.
We can place the next cow here.
We can place the next cow at 20.
Great.
We update our previous to 20.
Last cow hasn't placed at 20.
And cows placed is 2 now.
Cows placed is 2 now.
Then we reach here.
Can we place the next cow here?
No.
The gap is 9.
We want a gap of at least 17.
Can't be placed.
Then we reach here.
36 minus 20.
It is 16.
It is 16.
We want at least 17.
Again false.
Right?
So we were able to just place 2 cows.
We wanted to place 4 cows.
So this condition is false.
We were not able to place all the cows.
Right?
So a false value has been returned to this binary search.
## [41:30]
Okay?
Now it is not possible for 17.
So if it is not possible for 17, now for all bigger values, answer will be false only.
Answer will be false only.
Right?
So we'll try to reduce the answer.
Right?
So R will move to mid minus 1.
R becomes 16.
Great.
Now we make this mid equal to 8.
Recalculate this mid.
0 plus 16 by 2.
This becomes 8.
Now let's check for 8.
Now let's check for 8.
We've already checked for 8.
I'll just do a quick drive-in.
Right?
So in this what will happen?
Cows placed is 1 at the first tall.
And the previous was a of 0, that is 2.
## [42:00]
At the first tall location is 2 here.
Right?
Okay.
We have to place the remaining 3 cows now.
Remaining 3 cows.
While maintaining a gap of 8.
Okay.
Now we start from here.
Can we place here?
No.
5 minus 2.
Is it greater than or equal to 8?
No, it is not.
So move forward.
Can we place it here?
10 minus 2.
Yes.
Yes.
That can be done.
So let's place the next cow here.
So next cow will be placed at this location.
Great.
Okay.
So we did.
Cows placed 1 at 1.
And previous is now what location?
At 10.
At 10.
Great.
Can we place the next cow here?
No.
## [42:30]
Gap will be 6 if we place it.
Can we place the next cow here?
Yes.
Gap is at least 8.
So yes, we can do it.
Let's place the next cow here.
Okay.
So cows placed will become 3.
And previous becomes 20.
Now let's move here.
Let's move here.
Can we place the next cow here?
Yes, we can.
Gap is at least 8.
It is 9.
So cows placed is 4.
And previous becomes 29.
Now you can say.
We have already placed all the cows.
Can't we simply return from here?
Yes.
Definitely you can do that.
You can have a check here that if you have placed all the cows.
If cows placed is equal equal to K.
## [43:00]
Return true.
Return true.
Yes.
But if you do that, you might fail on one case.
Because what if you just have to place one cow?
But I think K is at least 2.
So this should also work.
This should also work.
But why did I write this?
I mean, E greater than equal to Q.
Just to tell you.
It is possible that we might have some extra locations as well.
Let's say we had 140 here.
Okay.
Then you say you cannot place any more cows here.
Because distance will be 7 here.
You want distance of at least 8.
Then you will be able to place the next cow here.
Because the distance is at least 8 between these two.
## [43:30]
Now you have placed 5 cows.
But you were asked to place 4 cows.
Right?
So even if you are able to place some extra cow, there is no problem.
You should still be able to satisfy that.
Can you put these K cows or not?
If you can put at least these K cows, then everything is good.
Then everything is good.
Okay.
That's how we can solve this aggressive cows problem.
It's very, very interesting.
Not very intuitive.
We have not solved it previously.
Okay.
So if I try to find the time taken to solve this problem, will be how much?
So this is a loop of log N something.
Log of this difference.
Log of this difference.
Right?
And these many times, a function will be called.
## [44:00]
A function will be called.
That transfer.
N iteration.
That transfer.
N iteration.
So this is like log N calling this function of N.
Right?
Log N times.
So this will be log of this difference.
Log of A of N minus 1 minus A of 0 into N.
This will be the time complexity of this aggressive cows problem.
This will be the TC of aggressive cows problem.
I hope this makes sense to you.
If not, revisit, listen to this and try to form some test cases.
You will be able to understand it.
## [44:30]
Let's move to the next problem now.
Next problem is Pinter's partition.
Let's solve the next problem now.
Next problem is Painter's partition, right?
So in this problem, we are given few painters.
We are given K number of painters in this.
It is 3, right?
Who will be painting these walls?
Who will be painting these walls, right?
See, okay?
First wall will take 10 minutes to paint.
Next will take 8 minutes to paint.
16 minutes to paint.
17 minutes to paint.
And so on, right?
So let's say, we say, the first painter will paint the first 4 walls.
Okay?
And the next painter will paint next 3 walls.
And the last painter will paint the last wall.
## [45:00]
Thank you.
## [45:30]
Thank you.
## [46:00]
Thank you.
## [46:30]
Thank you.
## [47:00]
Thank you.
## [47:30]
Thank you.
## [48:00]
Thank you.
## [48:30]
Thank you.
## [49:00]
Thank you.
## [49:30]
Thank you.
## [50:00]
Thank you.
## [50:30]
Thank you.
## [51:00]
Thank you.
## [51:30]
What about the second painter?
Second painter will complete his work in how much time?
In this much time?
That is 9 minutes.
In 9 minutes.
Great.
The last painter will get his job done in 6 minutes and will enjoy after that.
Now you as a supervisor or a manager will see,
I have given these three painters to work to paint these walls
and the work has been done in how much time?
## [52:00]
In total of 51 minutes.
In 51 minutes, right?
All of them will work paddhally.
All of them will work paddhally and the work has been done in 51 minutes
because this painter took a lot of time.
Why? Because we gave him a lot of work.
Is there a better strategy that we assign the work in a good way
so that the work gets done quickly?
Okay.
What if we have given this 17 wall to painter 2
## [52:30]
and maybe this last wall, this third wall to painter 3?
In this case, the first painter will take how much time?
18 plus 16, 34 minutes.
Now 34 minutes will be enough for painter 1 to do his job.
In this case, painter 2 will take how much time?
17 plus 1, 18 plus 5, 23 minutes.
And third painter will take 9 minutes to do his job.
So now you as a manager will see,
in total of 34 minutes, my work was done.
## [53:00]
My work was done.
Okay.
Now, in the problem, it is given that you cannot assign these walls randomly.
They must be assigned in a section like this.
A section.
A continuous section.
A continuous section.
It can be just of one length.
Then next painter will do his work.
Then the last painter will do his work.
Right?
It cannot be somewhat random.
Like first painter will do 10 and this 6.
And painter 2 will do this 16 and then 3.
It is not allowed.
You have to assign works in sections.
This section, first painter will do.
Next section, second painter will do.
Next section, third painter will do.
Okay.
Okay.
Now in this case, 34 minutes are enough to get this work done.
## [53:30]
So that's what we're optimizing on.
Right?
So painter 1 will take, it's a P1 time.
It will take P2 time.
It will take P3 time.
Total time taken.
You will see as a manager is the max of all these values.
Max of all these values time taken by all these painters.
That is 34 minutes in this case.
Your goal.
Your goal is to minimize this number.
Your goal is to minimize this number.
Right?
So whenever you see, minimize some maximum stuff or maximize the minimum stuff.
That is 100% a binary search problem.
## [54:00]
Okay.
Let's see how we can apply binary search.
Now if I give you any random time, if I give you any random time, let's say I give you maybe
50 minutes and I ask you, can the work be completed within 50 minutes?
Let's check.
Let's check.
So if we have 50 minutes, that means every painter has 50 minutes with him and he can be
assigned some work.
Okay.
Let's start assigning the work.
So first painter can do the first ball time is 10, still he has 40 minutes.
Great.
Can he pick the next ball also?
Yes.
18.
Great.
Then can he pick the next ball also?
Yes.
## [54:30]
This number is how much?
This is 34.
It is within 50.
So we can take that.
17.
Can he pick the next ball also?
No, he can't because this sum will become 51 and we just have 50 minutes for every painter.
So first painter can do these three balls.
Okay.
Let's see the bandwidth of next painter.
Next painter can pick the 17.
Okay.
118.
523.
26.
32.
Right.
So if you have given every painter 50 minutes, I think your work will get done.
Within two painters only, third painter is telling, still the work will be done in 50 minutes.
## [55:00]
In 50 minutes.
Right.
So if we are able to complete the work in 50 minutes, even if I give you 60 minutes or maybe
70 minutes or 55 or any value more than 50, can still the work be completed?
Yes.
The answer is yes.
That yes.
If we can get the work done in 50 minutes, if you increase the time, the work can still be
completed.
Right.
Yes.
So can you see a true kind of series being formed from here?
Yes.
Okay.
Whereas, if let's see, if I've just given you 20 minutes, if I have just given you 20 minutes
to complete the work, 20 minutes per painter as they work parallelly.
## [55:30]
Okay.
Let's see, can the work get done?
In that case, first painter can pick the first wall and second wall.
That's it.
He can't pick the next wall because it will exceed his time.
Then next painter can just pick the 16th one.
If he tries to do this, it will exceed the time.
Not feasible.
Then the last painter can pick 17th one.
That's it.
That's it.
Right.
It means this painter just had these two walls, 18th right?
And he can't do more walls.
Now we have assigned every painter some work based on 20 minutes.
## [56:00]
Yes.
Right.
But we have still some walls left.
That means 20 minutes is not enough to get the work done within these three painters.
Right.
So we can say the answer for 20 will be false.
Answer for 20 will be false.
It is not possible to do the work within 20 minutes.
So other 20 minutes, if I give you just 10 minutes, can you complete the work in that?
Can you complete the work let's say in one minute?
No.
You will get all false values before this.
I think now this should be crystal clear that how we are able to see binary search here.
Right.
Again, we are getting that pattern that we have some leading false values and we want to find
## [56:30]
the first true in this case.
First true in this case.
Right.
Okay.
Now let's check for a case.
Let's check for maybe 34 because we've seen 34 is possible.
Right.
34 is possible.
Let's try for 34.
Okay.
So let's check for 34 minutes.
Is everything feasible or not?
We have already seen it as feasible, but let's just verify with our approach as well.
Okay.
So if you have 34 bandwidth, first painter can do the first wall, next wall and this wall
also.
Time is 34 only if you add this.
Next wall, he can't pick up because time will exceed.
Then the next painter can pick this next 17, 118, 23, 26 and 32.
## [57:00]
That's it.
So if you have 34 minutes with you.
Right.
The work can still be done within these three painters.
This three painter, third painter is still on the beach.
Not a problem.
Okay.
Right.
So as we can see, there is a kind of false of series here.
Right.
And then all truths.
Our goal is to find this first true value.
First true value.
Right.
So let's see how we can write the code for this.
How we can write the code for this.
So let's first discuss the lower and upper limit.
Lower and upper limit.
Okay.
So how much time minimum it will take.
## [57:30]
How much time it will take for sure.
Right.
So this wall takes 10 minutes.
This wall takes 8 minutes.
This wall takes 16 minutes.
This wall takes 17 minutes.
1 minute, 5 minutes, 3 minutes, 6 minutes.
Right.
Even if let's say I had a lot of painters and one painter can work is only one painter is allowed to work on a wall.
Right.
In that case, if everyone is working on a single wall, in how much time the work will get done?
If everyone is working separately, in how much time the work will get done?
Yes, it will get done in 17 minutes.
Yes.
So is it possible to have an answer less than 17?
## [58:00]
Can the work be done less than 17 minutes?
No.
Because this wall will take 17 minutes.
Right.
You cannot reduce this.
It will take 17 minutes and only one painter can work on one wall.
Yes.
So you cannot get the work done in less than 17 minutes.
That is the maximum element of the array.
You cannot have a time less than that.
So lower limit should be set to max element of the array.
Chik hai.
All right.
Achcha.
In the worst case scenario, in the worst case scenario, right, how much time can you have?
Let's say if you had only one painter, if you had only one painter, right, then this painter will paint all the walls.
## [58:30]
So can you say 10?
Well, let's say 10 minutes.
## [59:00]
The next painter can pick this next 17, 118, 23, 26, and 32, right?
That's it.
So if you have 34 minutes with you, right, the work can still be done within these three painters.
These three painters, third painters are still on the beach.
Not a problem.
Okay.
## [59:30]
Right.
So as we can see, there is a kind of false of series here, right?
And then all truths.
Our goal is to find this first true value.
First true value.
Right.
So let's see how we can write the code for this.
How we can write the code for this.
So let's first discuss the lower and upper limit.
Lower and upper limit.
Okay.
So how much time minimum it will take?
How much time it will take for sure?
Right.
So this wall takes 10 minutes.
This wall takes 8 minutes.
This wall takes 16 minutes.
This wall takes 17 minutes.
1 minute, 5 minutes, 3 minutes, 6 minutes, right?
## [60:00]
Even if let's say I had a lot of painters and one painter can work, only one painter is allowed
to work on a wall, right?
In that case, if everyone is working on a single wall, in how much time the work will get done?
If everyone is working separately, in how much time the work will get done?
Yes, it will get done in 17 minutes.
Yes.
So is it possible to have an answer less than 17?
Can the work be done less than 17 minutes?
No.
Because this will take 17 minutes, right?
You cannot reduce this.
It will take 17 minutes and only one painter can work on one wall.
So you cannot get the work done in less than 17 minutes.
## [60:30]
That is the maximum element of the array.
You cannot have a time less than that.
So lower limit should be set to max element of the array.
All right.
In the worst case scenario, how much time can you have?
Let's say if you had only one painter, then this painter will paint all the walls.
So can you say 10 plus 8 plus 16 and so on will be the time taken by him?
Yes.
So in under that time, in that time, I'm pretty sure work will get done.
The work will get done.
## [61:00]
Yes.
So it is nothing but the sum of the array.
This will be the upper and lower limits where we should apply binary search.
Okay.
This will be the lower and upper limits.
So now let's apply binary search.
While L less than equal to R.
We find the middle element from here.
Middle will be L plus R by 2.
Again, we are applying binary search on the time.
That is time 20 possible, but not 50 possible.
This search space is sorted.
This array may or may not be sorted, right?
This array may or may not be sorted, right?
## [61:30]
We are not doing binary search on this array.
## [62:00]
We are doing binary search on this search space.
All right.
So we find mid.
Then we say if it is possible to get the work done within this time, within these k workers.
If yes, update your answer to mid.
Yes, we can do work within this time.
Now let's try to reduce it.
So we will do R equal to mid minus 1.
Yes.
Otherwise, if we are not able to complete this work, let's say in 20 minutes.
Let's try to increase this time.
We will do L equal to mid plus 1, mid plus 1.
## [62:30]
Okay.
And we print this answer at the end.
You can have your answer as minus 1, 0, anything that you want at the beginning.
Now, the only thing left here is to write the checker function or this possible function.
That if you have this much time, can you get the work done within these k workers or not?
So let's write this possible function.
Let's write this possible function.
So we receive an array here, right?
The time taken for every wall to get painted.
Then how much time a worker has?
How much time a worker has?
So I will call this as a time limit maybe.
## [63:00]
Right.
Then how many painters do we have?
That is a.
How many painters do we have?
How many painters do we have?
Okay.
Now, how do we write the code for this?
So let's try to make some observations here.
So initially, we were saying that if we had a limit of 34, the first painter can cover first three walls.
Okay.
Okay.
So let's maintain how much work the current painter has done.
So can we say currently the painter, the painter id is 1, the first painter is painting.
## [63:30]
Yes.
And his work.
Currently he has been assigned 0 work.
Okay.
Painter number is 1 and he has been assigned 0 work till now.
Let's iterate over the array.
For i equal to 0, i less than n, i plus plus.
Okay.
So we check here first of all,
can the same painter do this work or not?
So we can check.
If it's existing work,
if it's existing work,
if it's existing work plus a of i, the next wall,
it is within the time limit,
within the time limit or the mid that we have set.
## [64:00]
Yes.
Then we can assign this wall to this painter itself.
So work will be plus equal to a of i for this painter.
Yes.
That's it.
We can assign the same wall to this one.
Otherwise if it is not under his bandwidth,
it is getting increased.
Okay.
So for example,
in this case,
the painter was 1 and his work was 0 right now.
So we'll check.
Is 0 plus 10 less than or equal to 50?
We're checking out 50.
Yes.
This painter can do it.
Okay.
Or maybe let's check for 34.
## [64:30]
So painter is 1.
His work is 0 till now.
So we are here.
So can this painter do this work if time limit is 34?
Yes, he can.
So we'll say work plus equal to 10.
Then we move here.
Can he do this 8 also?
Yes.
So make it 18.
Can he do this 16 also?
Yes, 34.
Yes, the time limit is 34.
He can do it.
Now we move to 17.
Can the same painter do this also?
No.
Why?
Because 34 plus 17 will exceed 34, right?
So what we should change here?
We should say now painter will become 2.
We will be assigning this work to second painter and the work of that painter will be how much now?
## [65:00]
That painter will have now a work of 17.
Work of 17, right?
Then we move here.
Can the same painter do this?
Yes, work becomes 18.
Can the same painter do this?
Yes, work becomes 23.
Can the same painter do this?
Yes, work becomes 26.
Can the same painter do this?
Yes, work becomes 32.
And we end, right?
So we have just used 2 painters.
We have just used 2 painters, right?
So let's write these conditions.
So if the work can be done by the same painter, we just assign him the work.
## [65:30]
Otherwise, we say painter plus plus, the next painter will do this work, right?
And the work assigned to that painter will be a of i, this upcoming ball, okay?
And at the end, what we should check?
At the end, we should check the number of painters that are required should be less than
equal to the painters that we have, the painters that we have.
By less than equal to, as you have seen, like in this case, 2 painters were enough to get
this work done in 34 minutes, right?
Even if third painter joins in, he can, let's say pick up the last one, still the answer
will remain 34 only because of the first work, because of the work of this first painter,
## [66:00]
right?
So even if we are using only one or two, that is still good.
We should be able to complete the work within these K painters.
All right.
So again, how much time we have consumed in this?
So time will be, so we have a binary search running here.
So this is order of how much?
So we have here max minus this thing.
So you can have an order of n here for this checker function and log of this sum minus
max, right?
## [66:30]
This will be the overall time complexity for this solution and space will be order of 1.
Space will be order of 1, right?
So these are two problems based on binary search on answer, right?
They can be tricky in the very first iteration that when you try to solve them, but as you
practice more and more, it will get comfortable.
You'll get comfortable with this pattern also, right?
We have one more problem based on this in the assignment.
That is a book allocation problem.
The problem is exactly same as painter's partition.
It is exactly same as painter's partition, right?
The similar code, exactly same code will work.
You just have to write one more condition in the main function and that will be enough,
right?
So that will be the hint for the book allocation problem.
You can try that.
That problem has been asked in Google, right?
## [67:00]
These problems are very important and are asked very frequently in a lot of MNCs.
So get this done.
I'll give you more problems on lead code to practice.
Once this is done, let me know on Discord.
I'll give you more problems.
Till then, keep on practicing.
And if you need any help, let me know.
I'll give you more problems.
I'll give you more problems.
If you need any help, let me know.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
## [67:30]
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
I'll give you more problems.
Bye.
