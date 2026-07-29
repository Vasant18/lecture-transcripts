# DSA-10.1-Sets-Maps

## [00:00]
Hi everyone. I hope you guys are having a great time in this bootcamp. Let's continue with the
remaining setup problem. The first one that we solve is the twosum problem. So what does the
problem says? In this problem, we have been given an array and a target value, right? Now we want
to pick two elements from this array. We want to pick a pair from this array such that their sum
is equal to this target. Okay. So in this case, the target is 11. So can we pick a pair such that
their sum is 11? Yes, we can pick this 9, we can pick this 2. Sum will be 11. Hence the answer is yes.
## [00:30]
You could have picked this 6 and this 6 5 also. You could have picked this 6 and this 5 also.
There can be multiple ways. Even if there is just one way, still the answer will be yes. Okay. That
is the next example. In the next example, we have this array and the target is 9. So again, can we
make a target of 9? Yes, we can pick this 7 and we can pick this 2. The sum would be 9. Hence the answer
is yes. But if the target was 100, now can we achieve a sum of 100 using any two values of the
## [01:00]
array? No, we cannot do that. Hence the answer is no. Hence the answer is no. So guys, what can be the
brute force way to solve this problem? What you can do? Yes, you can write two nested loops. You can
write two nested loops here. The first loop will be for i equal to 0, i less than n. You have done this already
in the loops set or the array set, right? So j will start from i plus 1, j less than n, j plus plus, right?
## [01:30]
We will say if this a of i plus a of j is equal to target. Hence we are able to find a pair who has sum equal to target. So we can return true in this case.
Yes, we are able to find such a pair whose sum is equal to target. Ok?
Even after completion, if we are not able to find any such pair, at the end we can return false.
## [02:00]
We can return false. So I am writing all these things in a function. So let's say we have a function,
a boolean function, check pair sum, here we receive an array, we receive its size and we also receive a target value.
So that's how we can code this. That's how we can code this. You check for all the pairs.
## [02:30]
So check for all the pairs. If the sum is equal to target, you return true, else you return false at the end.
So if we calculate the tc for this, the time for this, the time would be order of n square.
Time would be order of n square and space would be order of 1. Space would be order of 1.
As you have guessed it, that if n is very big, if n is around 1 lakh, this solution, this order of n square solution
## [03:00]
will give you a tl, will give you a time limit exceeded. Hence, we need to optimize this solution.
We need to optimize this solution. So let's see how we can optimize this solution.
Let's pick the first example. Let's take the first example, okay. Let's pick this.
So we know we want to achieve a sum of 11, a sum of 11, right?
## [03:30]
So we start our journey from the very first element, from the very first element, right?
Here, what do we do? Initially, we create a set. Here, we create a set. We'll decide what this set will remember.
But let's create a set first of all. Okay. Let's say we are on this one. Okay. Now, what does this one wants?
This one wants that if he is able to get a 10, then the sum will become 11. So this one will be searching for 10.
## [04:00]
This one will be searching for 10. So do we have a 10 available in the set? No, 10 is not available.
So do what? Put this one in the set and move forward.
Alright. Now, we are on this 7. Now, 7 wants to become 11, right? We are searching for another value such that the sum becomes 11.
So 7 is searching for what value? 7 will be searching for 4.
It will be searching for 4. So do we have 4 available in the set? No, 4 is not available.
## [04:30]
So what do we do? We just insert 7 and move forward. And move forward. Great.
Now, we have a 6 here. We have a 6 here.
Now, what 6 will search for? 6 will search for 5 because it wants to become 11.
But do we have a 5 available in the set? No, we do not have. It will come in the future.
But currently, we do not have 5 in the set. So what do we do? We just insert 6 in the set and move forward.
## [05:00]
Now, when we reach 5, when we reach 5, this 5 will be searching for what number?
This 5 will be searching for 11. Sorry. 5 will be searching for 6 because it wants to become 11.
So do we have a 6 available in the set? Yes. We have a 6 available in the set.
So we can say we are able to find such a pair whose sum will be 11.
## [05:30]
Whose sum will be 11. That's it. Very easy to code.
How we can code this? So I will again copy the previous function.
I will just copy this function. Let's write the code here.
Okay. So again, we will traverse over the array.
But let's first create a set. Let's first create a set of integers.
Initially, set will be empty. Set will be empty. Okay.
## [06:00]
We go to each and every element one by one.
Let's say we are on the i-th element. Let's say we are on this i-th element. Okay.
Or let's take this as i. We are on this i-th element.
So if it is 5, it wants the other guy to be 6. Okay.
If this is a of i, if this thing is a of i, what should we add here so that it becomes target?
## [06:30]
So we will be searching for target, we will take this term there, target minus a of i.
We will be searching for target minus a of i.
So if the current term was 5, we will be searching for 11 minus 5, that is 6.
That is 6. Okay.
So if we are on a of i, the required term, the required term would be target minus a of i.
And if this set, if this set contains, if this set contains this required element, that's awesome.
## [07:00]
It means we are able to find such a pair whose sum will be this target.
So we can return true from here.
We can return true from here.
Otherwise, what should we do?
We should insert the current element in the set.
Insert the current element in the set.
And we should proceed further.
We should proceed further.
Yes.
## [07:30]
Let's do a quick dry run on this example.
Let's see what will happen.
So we start our journey from here.
Initially, set is empty.
Set is empty.
Right?
Okay.
We are on this point.
Okay.
So we are on 1.
Target is 11.
So the other required term would be 11 minus 1, that is 10.
So do we have a 10 available in the set?
No, we do not have.
So this statement is false.
So this block is skipped.
We directly come here.
## [08:00]
So what do we do here?
We insert a of i in the set.
That means we insert this one in the set.
Amazing.
Let's move forward.
Now we are on this 7.
The required term would be 11 minus 7, that is 4.
So do we have a 4 in the set?
No, we do not have a 4.
So again we come here.
We insert this 7 and move forward.
Insert this 7 and move forward.
Then we are on this 6.
We are on this 6.
So target is 11, a of i is 6, the required element would be 5.
## [08:30]
Required would be 5.
So do we have a 5 in the set?
We do not have.
So we simply insert 6 and move forward.
Simply insert 6 and move forward.
Okay.
Now we are on this 5.
What does 5 wants?
5 wants target minus 5, that is 6.
Do we have a 6 in the set?
Yes, we have.
So return true.
Return true and the program stops.
Great.
The search is completed.
Okay.
Let's see one example in which the target element cannot be found.
## [09:00]
Let's take a small example.
Let's say the elements are 1, 7, 8, 2.
And the required sum is 15.
15 is there.
Let's take it 16.
Okay.
We start from here.
So what does this 1 wants to become 16?
So required element will be 16 minus 1, that is 15.
Do we have 15 in the set?
We do not have.
## [09:30]
So we just insert this 1 and move forward.
This 7 wants the other term to be 16 minus 7, that is 9.
Do we have 9 in the set?
We do not have.
So we just insert this 7 and move forward.
This 8 wants another 8 in the set.
So do we have another 8 in the set?
We do not have.
So we just insert this 8 and move forward.
## [10:00]
We cannot pick the same element twice.
But if we had another 8 here, then the answer would have been true.
But we cannot pick the same element twice.
Okay.
Now we are on this 2.
2 wants the other element to be 14.
That is 16 minus 2, 14.
Do we have 14 in the set?
We do not have.
So we just insert 2 and move forward.
Now you see, we reached the end.
## [10:30]
We reached the end.
But we were not able to find any such pair.
So we come at this statement and return false.
And return false.
I hope this makes sense to you.
Okay.
Now, what would be the TC and SC for this?
How much time is being consumed here?
Let's see.
Let's see.
We have a loop running here.
Required is this.
This simply order 1 operation.
Contains again.
Set is magical.
Right?
This will just check in order 1 time.
## [11:00]
So do we have this element or not?
So again order 1.
Insert is again order 1.
So no problem.
This loop is just simply order n.
Just simply order n.
And what about the space?
How much space is being consumed?
Maximum space consumed will be by this set.
That is order of n.
That is order of n.
So now, if the constraints were till 10 to the power 5, this code will give you accepted.
This code will give you an accepted verdict.
## [11:30]
And accepted verdict.
Yes.
Looks easy.
For every element, we search for its complement that if we want 16, the other element should be 8.
So do we have 8 in the previous site or do we have 8 in the set?
If we have that, then it means we are able to find a pair.
We do this for every element.
And if we are not able to find any such pair, then we return false at the end.
Return false at the end.
Great.
Let's move to the next problem.
## [12:00]
Next problem is again a variation of two sum.
Let's take this example again.
Currently, what we were doing?
We were just checking that whether any pair exists or not.
Now we have to count all such pairs.
Now we have to count all such pairs.
Now we will count all such pairs.
Okay.
Let's see what all pairs can be there.
## [12:30]
We want a sum of 11.
We want a sum of 11.
Right?
We want a sum of 11.
One pair could be.
Let's write all the pairs.
So this is index.
Let's write indexes.
Index 0, index 1, index 2, 3, 4, 5, 6, 7 and 8.
Okay?
Okay.
So we want target as 11.
Will this 1 find any other pair that sums to 11?
No.
Will this 7 find any pair that sums to 11?
## [13:00]
No.
Will this 6 find any pair?
Yes.
It will find this 5 and this 5.
So we will have a pair at index 2, 3.
One pair can be 2, 3.
I am writing indices.
So 2, 3 pair.
One would be this 2, 8 pair.
I am writing all i, j pairs such that a of i plus a of j is equal to target.
## [13:30]
Okay?
So 2, 3 is there.
2, 8 is there.
Let's move to the next one.
That is 3.
So we can have this pair.
This 5 with this 6.
That is a 3, 7 pair.
A 3, 7 pair.
Okay?
Will this 2 find any pair?
Yes.
So we will get this pair.
That is 4, 5.
4, 5.
Okay?
Will this 9 find any other pair?
No.
Will this 11 find any other pair?
No.
6?
Yes.
We can get a 7, 8 pair.
So in total there will be how many pairs?
1, 2, 3, 4, 5.
So in this case the answer is 5.
## [14:00]
That there are 5 pairs.
Whose sum would be equal to this target that is 11 in this case.
Okay?
So brute force is very very simple.
How to do brute force?
Just in this code.
Instead of returning true.
What do you do?
You just do helper.
Count++.
Right?
You create a counter also.
Count equal to 0.
And you return count.
Only that change, this change we need to make.
Whenever you see.
A pair that equals to target.
Count++.
And return the count at the end.
But again this is order of n squared.
It is order of n squared.
We again need to optimize this.
Okay?
So let's see how we can optimize this.
## [14:30]
Okay.
What we can do here is.
Instead of a set.
We can create a map.
We can create a map.
Why do we need a map?
So I'll discuss the approach first.
Then you will realize that.
Why do we need a map here?
Okay.
So let's create a map first of all.
Let's create a map.
So what does this map will store?
This map will store.
Element.
Along with the element.
In the previous problem we were storing.
Achcha.
Whether this element.
Was present in the array or not.
Let's say this 7 was there in the set or not.
In the array or not.
Right?
Now we'll check how many times.
This 7 was there in the array.
Along with the element.
We'll also store its frequency.
It's with its count.
## [15:00]
Or frequency you can say.
Okay?
Chalo.
Let's start with this one.
So now one wants another pair.
One wants another element.
So that it becomes 11.
So one wants a 10.
One wants a 10.
Do we have a 10 there in the map?
No.
We do not have any 10 there in the map.
So what we will do.
We will just insert 1.
That is 1 appeared once in the array.
So the frequency of 1 will be 1 right now.
1 right now.
Okay?
Let's proceed further.
This 7 wants a 4.
To become 11.
So do we have a 4 there in this map?
No.
We do not have any 4.
So we insert this 7 in the map.
That 7 has appeared.
## [15:30]
For the very first time.
The count is 1 for this 7.
Okay.
Let's go forward.
Now we are on this 6.
We are on this 6.
The 6 wants the other element to be 5.
Do we have a 5 there in the map?
No.
We do not have any 5.
So let's insert this 6 in the map.
And move forward.
So 6 has appeared.
For the very first time.
The count of 6 is 1.
Perfect.
Now.
We are on this 5.
We are on this 5.
What do 5 want?
5 want a 6 to become 11.
So do we have a 6 there in the map?
Yes.
We have a 6 present in the map.
One time.
So this 5 will form a pair with this 6.
With this 6.
Yes.
So the count.
## [16:00]
Or the answer.
Let's maintain an answer variable.
That is 0 initially.
It will become 1.
It will become 1.
We have covered which pair?
Here we have covered this 3, 2 pair.
This pair has been covered.
This pair has been covered.
Now.
What we will do?
We will move forward.
But before you move forward.
Make sure you insert this 5 in the map.
So the count of this 5 will become 1.
Okay.
Okay.
Now you are on this 2.
You are on this 2.
What does this 2 want to become 11?
It wants 9.
It wants 9.
So do we have a 9 there in the map?
No.
We do not have a 9.
No worries.
Just insert this 2 and move forward.
Move forward.
## [16:30]
Now we are on this 9.
What does this 9 want?
This 9 wants a 2 so that it becomes 11.
Do we have a 2 in the map?
Yes.
We have a 2 present once in the map.
So this 9 can form a pair with this 2.
Hence we will add 1 to our answer that one more pair has been found.
One more pair has been found.
And this pair is which one?
This one is 4,5 pair.
So we mark this also.
Yes sir.
This pair is also covered.
This pair is also covered.
Great.
And we can move forward.
But before you move forward, make sure you insert the current element.
That 9 has also appeared for the very first time.
Yes.
Great.
Let's move forward.
## [17:00]
Okay.
Now what does this 11 want to become 11?
It wants a term that is 0.
A 0.
Right.
Do we have any 0 in the map?
No.
We do not have any 0.
We do not have any 0.
So we simply insert this 11 in the map.
And move forward.
Great.
Now we are on this 6.
We are on this 6.
What does 6 want?
6 wants a 5.
6 wants a 5.
How many times?
5 is there in this map.
One time.
One time.
So this 6 will form a pair with this 5.
Right.
So we will add 1 more to our answer that 3 pairs have been covered.
And this pair is 3,7.
3,7.
So answer became 3.
## [17:30]
This pair has also been covered.
This pair has also been covered.
Great.
Let's move forward.
But make sure you insert this 6 and then move forward.
The count of 6 now will become 2.
Count of 6 will become 2.
That 2 times we have seen 6 in the past.
Great.
Let's move forward.
Now we are on this 5.
Now we are on this 5.
What does this 5 want?
What does this 5 want?
This 5 want a 6 to become 11.
How many times we have seen 6 in the past in this map?
We have seen 6 for the 2 times.
For 2 times.
So this 5 will form a pair with this 6 as well as this 6.
So it will cover both this 2,8 as well as 7,8.
## [18:00]
So let's mark them as well.
We covered these 2 pairs also.
And the answer now became 5.
Answer now became 5.
That's it.
Let's write the pseudo code for this and then we will do a drive-in on one more example.
Okay.
So very easy to code.
First of all you create a map of integer, integer.
Let's call it MP.
Okay.
Then you traverse over this array.
You traverse over this array.
I will just write a pseudo code.
Now if the current element is a of i, the other element that is required will be target minus a of i.
## [18:30]
Target minus a of i.
Okay.
Now you can check if map dot contains, if map dot contains this required element.
If map contains this required element.
So for example when we were on this 5, the required element is 6.
Required element is 6.
Now this 5 will form pair with all 6 that are available in the map.
So the answer will increase by the count of this 6 present in the map.
Right.
So we will do answer plus equal to map of required.
## [19:00]
So whatever is the value present here will be the increase in the answer.
Yes.
Okay.
Great.
We add this to our answer.
Now what next step is to insert this current element in the map.
So we can check if this map already contains a of i.
If this map already contains a of i.
What we can do?
We can say map of a of i plus plus insert, increase the count.
If it is not present, if it is not present, insert it for the very first.
## [19:30]
That's it.
Okay.
Let's do a quick run on some other example for more clarity.
Let's say a is 1 minus 1, 2 minus 2, 0, 0, 1.
Or maybe I'll take a better example.
Let's say we have a 0 here.
Then we have a minus 1.
0 once again.
1, 0, 0, minus 1.
Let's take minus 1 and one more.
Okay.
Let's say we have this array.
And the target here is 0.
## [20:00]
The target here is 0.
Target here is 0.
Okay.
Okay.
What we'll do?
We'll start from this first element.
We'll create a new map.
We'll create a new map.
That is initially empty.
It is empty.
Okay.
Now we are on a 0.
We are on 0.
What does this 0 wants to become 0?
It wants another 0.
Do we have any 0 in this map?
No, we do not have any 0 in the map.
So we do nothing here.
So answer is not changed.
Answer is not changed.
But we insert this a of i in the map.
It is for the very first time.
It is not there in the map.
So we insert.
## [20:30]
We say 0.
The count of 0 is 1.
The count of 0 is 1.
Great.
Let's move forward.
Okay.
Now we are on this minus 1.
What does minus 1 wants to become 0?
So target is 0.
Minus of minus 1 will become 1.
So the required element is 1.
Do we have any 1 in the map?
No.
We do not have any 1 in the map.
So answer will remain 0 only.
And we move forward.
But before we move forward,
we insert the current element in the map.
Is minus 1 already there in the map?
No.
So insert it for the very first time.
So frequency of minus 1 becomes 1.
Let's move forward.
Okay.
Now we are on this 0.
Do we have any other 0 present in the map?
Yes.
## [21:00]
We have a 0.
How many times?
One time.
So this 0 will form a pair with the 0.
Yes.
So count or your answer will increase by the frequency of this 0.
Frequency of the 0.
Hence your answer will now become 1.
It was initially 0.
Now it has become 1.
Why 1?
Because this 0 has now formed a pair with this 0.
It becomes 0.
Great.
We can move forward.
But first insert the 0 in the map.
So 0 is already there in the map.
So increase its count.
So we have seen 0 for two times.
For two times.
Let's move forward.
Now we are on this 1.
We are on this 1.
What does this 1 want to become 0?
It wants a minus 1.
## [21:30]
So do we have a minus 1 there in the array?
Yes.
We have a minus 1 there in this map.
How many times?
One time.
So your answer will increase by 1.
Because we will find one more pair which adds up to 0.
Hence your answer will become 2.
And we also insert this 1 in the map for the very first time.
So frequency of 1 will become 1.
Great.
Let's go to the next one.
Now we are on this 0.
What does this 0 want to become 0?
Another 0 only.
How many times we have 0 in the map?
Two times.
So we will have this 0 and this 0 as well.
So two more pairs will be added in your answer.
Hence we will do answer plus equal to map of 0.
That is this term.
Answer has become 4.
## [22:00]
Great.
Let's insert this 0 in the map and move forward.
Count of 0 will become 3.
Okay.
Similarly here.
What does this 0 want to become 0?
Another 0.
How many 0s we have in the past?
We have this 0, this 0 as well as this 0.
So the answer will increase by 3.
Answer will increase by 3.
Answer becomes 7.
And we insert the current 0 also into the map.
The count of 0 to 0 will become 4 in the map and we can move forward.
That's it.
What does this minus wants to become 0?
A 1.
Do we have a 1 in the previous in the array or in the map?
Yes, we have a 1 appearing 1.
Hence this minus 1 will form a pair with this 1.
Answer will increase by 1.
Answer becomes 7.
## [22:30]
Let's also insert this minus 1 in the map and move forward.
So count of this will become 2.
It is already present.
Minus 1 was already there.
So we come here and increase its count.
It becomes 2.
Let's proceed further.
Here on this one.
What does 1 want?
1 wants another minus 1.
Do we have a minus 1 there in this past or this array or this map?
Yes, we have.
Right?
Two times we will find, we will form two more pairs.
Which one?
This one and this one.
Hence we add two more to our answer.
We insert this one in the map.
Count becomes 2.
And we move forward.
And the process ends.
We have our answer at the end.
## [23:00]
And we can return this answer at the very end.
That's how we can count the number of pairs that adds up to target.
That adds up to target.
That's it.
See, again, time and space consumed would be order n.
And order n.
Because again, this contains function and this insert function will, both of them will take
order one time.
So this is good to go.
This will be order n and will get accepted under the bigger constraints also.
Under the bigger constraints also.
This will give you an accepted order.
Great.
Let's start with the next set of problems that is the subarray-based problems.
## [23:30]
Okay.
So in this problem, we have to check that in the given array, do we have a subarray that
has a zero sum?
That has a sum equal to zero.
Okay.
Let's say the array is 7, 3, 4, 6, minus 10, minus 10 again, 7, 8, and then we have
1, then minus 16.
So can you find any subarray inside this array, which has a sum equal to zero?
## [24:00]
Can you find any one?
Let's see.
I think this subarray has a sum equal to zero.
Yes.
This will be 4 plus 6, 10, minus 10, sum is zero.
Any other subarray you can think of?
Do we have any other subarray that has sum equal to zero?
Let's see.
This also has a sum of zero.
7 plus 8, 15 plus 1, 16, minus 16, this is zero, right?
This is zero.
Okay.
So in this case the answer is yes.
The answer is yes that we have a subarray that has a sum of zero.
That subarray can be this one, it has sum equal to zero.
## [24:30]
Or it can be this one, it also has a sum of zero.
We just have to tell a yes or no answer that do we have any subarray that has sum equal
to zero?
Okay.
How we can do this?
How we can do this?
Can we solve this problem?
First of all, in order of n cubed time.
In order of n cubed time.
Can you do that?
Yes.
You traverse over all the subarrays.
If you find any subarray with zero sum, the answer is true.
Else the answer is false at the end.
Right?
This you must be able to do if you have attended this subarray lecture.
Okay.
Can you improve it to order of n squared?
To order of n squared?
## [25:00]
Can you do that?
Yes.
That can be done also.
If you just do prefix sums, yes, you can just do.
You traverse over all the subarrays like this.
For l equal to zero, l less than n, l plus plus.
Then you start your r loop from l, r less than n, r plus plus.
Here you just take, if sum from l to r is equal to zero, then we say the answer is true.
So we can return true here.
Otherwise at the end we return false.
We return false at the end.
## [25:30]
And what do you write at this place sum l to r?
In this n cube solution you will write a loop to find sum from l to r.
In n squared solution what you can do, you can use the prefix sum formula, you can build
a prefix sum on top of this and here you can write that formula that p of l, so p of r minus
p of l minus one, when l is not zero.
Otherwise it is just p of r when l is zero.
Yes, you can use these formulas to optimize it to order of n squared.
But the sad part is that n is again very big till 1 lakh.
So again none of these solutions will work, none of them will work.
So we need to optimize it further, we need to optimize it further.
Let's see how we can optimize this.
## [26:00]
How we can optimize this.
Okay.
So we have a subarray sum problem, a subarray sum problem.
So whenever you hear this term subarray sum, first always think of that you can use prefix
sum or not.
Prefix sum or not.
Let's say we have this array.
Let's build a prefix sum on top of this.
So prefix sum array would be 7 here, 10 here, then you do 10+4 that is 14, then 20, 10, 0, then
you get 7, 15, 16, 0 again, right.
## [26:30]
Hmm.
So you see a term zero in the prefix sum array.
You see a term zero here.
What does this mean?
This means in the original array sum from starting point till this point was zero.
Till this point was zero.
Yes.
Sum was zero till this point.
Hence we have this subarray also that has sum equal to zero.
Let's verify.
This is 10, this is 20 till this point, and minus 20 it has become zero.
Correct.
This is great.
We again see a zero here.
We again see a zero here.
So if we are able to see a zero in the prefix sum array, can we say that we can get a subarrays
## [27:00]
of sum equal to zero?
Yes.
That means that starting to say that sum zero was 0.
Yes.
That means that starting to say that sum zero was 0.
So we can return to ruin that case.
Okay.
Great.
But will this case, will this condition, is this condition sufficient or do we need something
else also?
Let's take one more example.
Let's take one more example.
Let's see.
The array is 10, 7, 3, then we have let's say 0 here.
## [27:30]
0 toh.
Okay.
Let's take 0 also.
Let's take minus 10.
Now let's build a prefix summary.
Let's build a prefix summary on top of this.
That will be 10, 17, 20, 20 again and 10 again.
Now if you just focus on the prefix summary.
Now if you just focus on the prefix summary, if you just focus here, you will see there
is no term that is zero.
That is no term that is zero.
Does that mean there will be no subarray that has sum equal to zero?
## [28:00]
You can say you have a subarray that has sum equal to this one or you have this subarray
that has sum equal to zero.
The first one will be just this.
Just this.
Or you can take this one.
They both have sum equal to zero.
But prefix sum is not able to depict this.
Prefix sum is not able to identify this.
If you are able to find a subarray with sum zero.
Actually it is able to.
You have to think carefully.
Let's say we are able to find a 10 here.
And a 10 here also.
And we will continue taking the sum.
## [28:30]
Add this, add this, add this, add this.
So if this sum is 10 and this sum is 10 again.
That means from the next point till this point nothing was added.
That's why these two terms remained the same.
Which means this part will be zero.
This subarray will have a sum equal to zero.
You can look here also.
If this term is 20 and this term is again 20.
That means from here to here nothing was added.
So this part.
This should again have a sum of zero.
Again should have a sum of zero.
Right.
Ok.
Let's analyze the prefix sum formula.
That will give us more clarity.
## [29:00]
Ok.
So we know sum from L to R.
Any subarray L to R will have.
Formula would be P of R minus P of L minus 1.
If L is not zero.
And if L is zero.
The formula is P of R.
Formula is P of R directly.
Yes.
What do we want?
We want.
This sum should be equal to zero.
That means either P of R becomes equal to zero.
When L is zero.
That was in the first array.
You can see.
Achah.
This term has become zero.
That means this is the R value.
And what is the L value in this case?
L was zero.
## [29:30]
Right.
So this was a subarray.
That had sum equal to zero.
Yes.
You look here.
Again you see a zero here.
This is the R value.
L will be zero for this.
That means this subarray will also have a sum of zero.
Right.
You can verify this.
We will also have a sum of zero.
Great.
Next part.
When L is not zero.
That means P of R.
Let's take this term.
So this term should be equal to zero.
Let's take this term in the right hand side.
So we can say P of R should be equal to P of L minus one.
When L is not zero.
When L is not zero.
When L is not zero.
When L is not zero.
Okay.
Okay.
This term was 10.
## [30:00]
And.
The same term 10 repeated here.
So this will be L minus one.
That means.
The next term.
From here.
Till this R.
The sum is zero.
The sum is zero.
Yes.
Right.
You see a 20 here.
Yes.
So this will be the R.
Right.
So have we seen a 20 before also.
Yes.
So this would be L minus one.
L will be the next term.
That means we are talking about this subarray.
This subarray also has a sum of zero.
Also has a sum of zero.
Let's consider all subarrays.
Let's say all cases in the first one as well.
Okay.
Let's see how we can identify all subarrays with sums equal to zero.
Okay.
## [30:30]
Let's start.
So we will start from here.
We will start from here.
Now what should happen.
Either P of R should become zero.
Or this should be for L equal to zero.
Or P of R minus P of L minus one should become zero.
That means.
If I take this that side.
They should be equal.
They both should be equal.
When L is not zero.
Great.
Okay.
So is this term equal to zero.
Is this term equal to zero.
No.
Have we seen this seven in the past.
In the past.
No we have not.
Great.
So let's move forward.
Let's move forward.
## [31:00]
Now this is ten.
Is this equal to zero.
No.
Have we seen a ten in the past.
No we have not.
So let's move forward.
Now prefix sum is fourteen.
Is this sum equal to zero.
No.
Have we seen fourteen in the past.
No.
So simply move forward.
We see a twenty here.
We see a twenty here.
Is it zero.
No.
Have we seen twenty in the past.
No we haven't.
So let's move forward.
Here prefix sum becomes ten.
Is this equal to zero.
No.
We have seen a ten in the past.
Yes we have seen ten in the past.
What does that mean.
What does that mean.
That this is l minus one.
Right.
## [31:30]
So subarray will start from the next point in the original array.
So it is saying that this subarray will have sum equal to zero.
Assuming it is r.
This was l minus one.
Yes.
So this will be l.
This will be r.
This will give you a subarray of sum zero.
Subarray of sum zero.
Great.
Let's move forward.
Let's go here.
Ok.
Is this term itself equal to zero.
Yes.
What does that mean.
l will be zero in this case.
So l will be directly zero in this case.
So that means l is at this point.
R is here.
So the subarray starting from the beginning.
Till this point also has a sum of zero.
Also has a sum of zero.
Great.
## [32:00]
Let's move forward.
We are on seven.
In the prefix the term is seven.
Have we seen seven in the past?
Yes.
We have seven in the past.
Right.
So this will be l minus one.
This term would be l.
That means this subarray will also have a sum equal to zero.
Let's verify.
Seven plus three.
Ten.
Plus ten twenty.
Minus twenty becomes zero.
Yes.
This subarray also has a sum of zero.
Also has a sum of zero.
I hope this makes sense to everyone.
This also has a sum of zero.
Great.
Was this term itself zero?
No.
## [32:30]
We have seen seven in the past.
Yes we have.
So this will be l minus one.
So in the next point this would be zero.
This would be zero.
Great.
Let's go here.
Eight.
We have eight in the original array.
Perfect sum at this point would be fifteen.
Fifteen.
Have we seen fifteen in the past?
No we have not.
So we will not get any subarray that has some zero ending at this point.
So let's move forward.
Is this zero?
No.
Have we seen six in the past?
No.
So let's move forward.
This term is zero.
Yes it is zero.
That means from the start till this point the subarray sum would be zero.
This subarray will also have a sum equal to zero.
## [33:00]
This entire array.
Great.
Okay.
Okay.
First case is covered.
Have we seen any zero in the past as well?
Yes we have seen zero in the past here.
That means this would be l minus one.
This is r.
L starts from here.
That means this subarray will also have a sum equal to zero.
Yes this subarray will also have a sum equal to zero.
Yes this subarray will also have a sum equal to zero.
Sum equal to zero.
This is how we can cover all these subarrays.
We can cover all these subarrays.
Now this.
Once we convert this subarray sum problem into a prefix sum problem.
It becomes similar to the problems we have just solved.
Let's see how.
Let's see how.
In this problem we just have to tell yes or no.
So let's see how we can code this.
Let's see how we can code this.
Let's see how we can code this.
This is bool.
Check.
Subarray.
Sum.
So we receive an array here.
## [33:30]
We receive n here.
Right.
In this we are solving for zero.
We can solve for x also.
But let's first solve for zero.
Okay.
Now what do we want?
First let's maintain a running sum variable.
Let's see how we can code this.
It becomes similar to the problems we have just solved.
Let's see how.
In this problem we just have to tell yes or no.
So let's see how we can code this.
Let's see how we can code this.
This is bool.
Check.
Subarray.
Sum.
So we receive an array here.
We receive n here.
Right.
In this we are solving for zero.
We can solve for x also.
But let's first solve for zero.
Okay.
Now.
What do we want?
First let's maintain a running sum variable.
## [34:00]
Let's maintain a prefix sum variable.
Pre is equal to zero.
So I just want this 7, 10, 14, 20, 10, 0.
I just want these values.
I do not want the entire array at the end.
I just want these values.
Okay.
So I can run the loop for i equal to zero.
i less than n.
i plus plus.
Okay.
That's all.
We can increase this sum with a of i.
Yes.
This is the prefix until this point.
We say if this itself is zero.
If this itself is zero.
We can return true.
We can return true.
Great.
That means starting from zero till this i.
The sum has become zero.
## [34:30]
So definitely we have a sub array that has sum equal to zero.
So we return true in this case.
Awesome.
Great.
This covers our first case.
First case.
How do we cover this case?
Second case is that have we seen this prefix sum.
Let's say we reach this 7.
Have we seen this 7 in the past?
So if we maintain a prefix sum array and search in that.
That will be very costly.
How do we search quickly?
How do we search quickly?
We can use a set.
We can use a set.
So let's create a set.
And in that set we will be keep on inserting.
These prefix sum values.
Prefix sum values.
I'll create a set here.
I'll create a set here.
Again of integer type.
## [35:00]
Let's highlight this set.
I'll create a set here.
Yes.
Now in the set.
What do we check?
In the set we check.
If this set contains.
This set contains.
The same value.
Then we can return true.
Then we can return true.
Yes.
We reached this 7.
We wanted a 7.
We have seen this 7.
Great.
It means.
This will be l-1.
The sum from the next point.
Till this 7.
Will be 0 in the original array.
Great.
And if both of them are false.
We just insert this value in the set.
And move forward.
## [35:30]
And move forward.
That's it.
And at the end.
If you are not able to find any such value.
We return false.
We return false at the end.
We return false at the end.
Let's do a quick dry run.
For a small test case.
Let's say the array is.
1.
7.
Minus 6.
Minus 1.
Okay.
Let's take.
This would be.
Let's take one more minus.
Okay.
Let's see how this code will work.
How this code will work.
Initially we take.
A prefix sum variable.
Pre-variable.
## [36:00]
Right.
Okay.
Initially it is 0.
It is 0 right now.
When we reach here.
This value would become 1.
This value would become 1.
Okay.
Is this 1 equal to 0?
No it is not.
Do we have 1 in the set?
No it is not.
Have we seen 8 in the past?
No we have not.
So just insert 8 and move on.
Then we go here.
When we go here.
This prefix sum becomes 2.
So is this 2 equal to 0?
No.
Have we seen 2 in the past?
No we have not.
So just insert 8 and move on.
Then we go here.
When we go here.
This prefix sum becomes 2.
So is this 2 equal to 0?
No.
Have we seen 2 in the past?
No.
## [36:30]
So just insert 2 and move on.
Now we reach here.
We reach here.
2 minus 1 becomes 1.
It becomes 1.
Okay.
Is this 1 equal to 0?
No it is not.
Have we seen 1 in the past?
Yes.
1 is there in the set.
That means this guy would be L minus 1.
Yes.
So the subarray will start from the next point.
And it will end at this point.
This will have a sum of 0.
This will have a sum of 0.
Yes.
So we return true at this point.
And we were able to find a subarray with some 0 in this array.
Great.
Yes.
Let's see an example.
Okay.
Let's say it was.
1, 7 and minus 2.
Minus 2.
In this we do not have any subarray that has sum equal to 0.
## [37:00]
So for that.
How do we do not have any subarray that has sum equal to 0?
So for that.
How do we do not have any subarray that has sum equal to 0?
So for that.
How do we do not have any subarray that has sum equal to 0?
We will start.
How we will start.
We will create a pre-variable.
Prefix sum will be 1 till this point.
Is this 1 equal to 0?
No.
Have we seen 1 in the past?
No.
So just insert 1 and move forward.
Now we are on this point.
Prefix sum becomes 8.
Have we seen.
First check.
Is 8 equal to 0?
No it is not.
Have we seen 8 in the past?
No.
## [37:30]
So just insert 8 and move on.
Prefix sum becomes 6.
Have we seen.
Or is this 6 0?
No.
Have we seen 6 in the past?
No.
So insert 6 and move forward.
So we have reached the end.
We have to find any such subarray that has sum equal to 0.
Hence we return false at the end.
We return false at the end.
Great.
Great.
Now if instead of 0 this was x.
That we had to check if there is any subarray that has sum equal to x.
For example.
The array is.
1, 7, 5, 6, 5, 1, 6.
Okay.
## [38:00]
And the x value.
We want the sum to be equal to.
Let's say.
What should we take.
Let's take it 12.
Let's take it 12.
So do we have any subarray in this array that has sum equal to 12?
Yes we have.
This has sum 12.
Right.
Okay.
This also has a sum equal to 12.
Anything else?
I think this also has a sum equal to 12.
This one.
5, 1, 6 also has sum 12.
There are 3 subarrays that have sum equal to 12.
Right.
So in this case we have to tell true or false the answer is true here.
Okay.
So now how our code will change?
## [38:30]
How our code will change?
So now what do we want?
Ki sum from l to r should be equal to x.
That means p of r or p of r minus p of l minus 1.
This should be equal to x.
This should be equal to x.
When l is not 0.
And when sorry for l is 0.
It is for l not equal to 0.
Okay.
Okay.
Great.
So what do we want?
3 should be equal to x.
Yes.
So we replace 0 by the 1 by x.
It becomes x itself.
Yes.
Okay.
Okay.
## [39:00]
Otherwise we want to satisfy this condition.
Right.
So we will be traversing for this r.
What do we want?
Ki p of r minus p of l minus 1 should be equal to x.
Yes.
That means p of l minus 1 should be equal to what?
We move this here.
We bring x here.
So we can say.
What do we want?
Ki p of l minus 1 should be equal to p of r minus x.
Correct.
So we will see how many times we have seen this term in the past.
This term in the past.
So we will just do a minus x here.
So we just put x here.
And we do pre minus x.
Pre minus x.
Let's take an example to understand it better.
## [39:30]
Okay.
Let's write on this one.
Okay.
We have x equal to 12.
Great.
Okay.
The prefix sum would here be.
Let's see how this will work.
We have a set here.
Let's empty the set.
Prefix sum variable.
It will be 1 at this point.
Okay.
So now we want sum as 12.
Sum as 12.
Right.
So what changes I will make.
I will make this thing as x.
And this thing as 3 minus x.
If it is not 0 now.
We will be checking for x.
Okay.
So is this value.
Is this 1 equal to 12?
No it is not.
Is this or have we seen 1 minus 12 in the past?
No we have not.
So just insert this 1 and move forward.
Insert 1 and move forward.
## [40:00]
Now we are here.
The prefix sum becomes 8.
The prefix sum becomes 8.
The prefix sum becomes 8.
The prefix sum becomes 8.
Okay.
Is this 8 equal to 12?
No it is not.
So come here.
Have we seen 8 minus 12 in the past?
No it is not.
So just insert this 1 and move forward.
Insert 1 and move forward.
Now we are here.
The prefix sum becomes 8.
The prefix sum becomes 8.
The prefix sum becomes 8.
Okay.
Is this 8 equal to 12?
No it is not.
So come here.
Have we seen 8 minus 12 in the past?
That is minus 4.
No we have not.
So insert 8 and move forward.
Insert 8 and move forward.
Now you reach here.
## [40:30]
The prefix sum becomes 13.
Prefix sum becomes 13.
Okay.
So is this 13 equal to 12?
No it is not.
Have you seen 13 minus 12 in the past?
Yes you have seen.
You have seen a 1 here.
You have seen a 1 here.
That means.
This will be your l minus 1.
So start on the next guy.
This subarray will have a sum equal to 12.
This subarray will have a sum equal to 12.
Right.
So you return true here.
You return true here.
That's it.
You only need to make these two changes for x.
For x.
Okay.
Now if we were asked.
To find a subarray.
## [41:00]
So we know.
Ki when we reach here.
This is 13.
Right.
13 minus x is 12.
We want 1.
So we will see a 1 at this point.
This is l minus 1.
So subarray would be.
Iska index plus 1.
Till this point.
Till this point.
Right.
So along with this prefix sum value.
You can store the index.
That where this was found.
Where this was found.
And you can print.
You can just do a plus 1 here.
And you can end your subarray at this point.
That will be your final answer.
That will be your final answer.
Okay.
And if you want to count.
How many subarrays are there.
With sum equal to x.
You can use the same approach.
That we discussed.
In the previous set of problems.
## [41:30]
Okay.
If we had to count.
Let's say.
If we had to count.
Let's write the code for that.
Count subarrays.
With.
Sum x.
So we receive an array here.
And we receive an x here.
We receive an x here.
Okay.
Okay.
We create one answer equal to 0 variable.
We create a map.
We create a prefix sum variable.
Okay.
Let's put this map on the top.
We create a map here.
Okay.
Now let's traverse the array.
Here we do.
Pre plus equal to a of i.
Okay.
Now.
## [42:00]
If this tree.
Is itself equal to x.
Then we have found a subarray.
That starts from a subarray.
That starts from a subarray.
We create a prefix.
We create a prefix sum variable.
We create a prefix sum variable.
Okay.
Let's put this map on the top.
We create a map here.
Okay.
Now let's traverse the array.
Here we do.
Pre plus equal to a of i.
Okay.
Okay.
Now.
If.
This tree.
Is itself equal to x.
Then we have found a subarray.
That starts from a subarray.
That starts from l equal to zero.
So we do.
Answer plus plus.
Answer plus plus.
Yes.
## [42:30]
Okay.
Now.
Otherwise.
In the next cases.
That.
Pre of r.
Minus p of l minus 1.
Should be equal to x.
When l is not zero.
Or we can say.
P of l minus 1.
Should be equal to what?
We take this term there.
Bring x here.
So this should be equal to p of r.
Minus x.
We will search how many times.
We have seen.
So I will say map dot.
If map dot contains.
This pre.
Minus x.
We will do.
Answer.
Plus equal to.
Map of.
Pre minus x.
So we can form.
## [43:00]
These many subarrays.
We can form.
These many subarrays.
Similar to.
Counting to some problem.
Okay.
How many.
Values we find in the past.
Okay.
So we will say.
If.
Map dot contains.
This pre.
We can say.
Map of.
This pre plus plus.
Else we do.
Map of.
Pre equal to 1.
It is the first time.
We are inserting this in the map.
That's it.
And at the end.
We can return the answer.
We can return the answer.
At the end.
We can return the answer.
At the end.
We can return the answer.
At the end.
Yes.
## [43:30]
Let's do a quick dry run.
For an example.
So that it's crystal clear to you.
Maybe let's do it.
On this one itself.
That we want.
Sum as 12.
Right.
Let's continue with this one.
Now we have to count.
How many survivors are there.
Such that.
Their sum is equal to x.
Good.
So.
Let's create.
These variables.
We have a prefix sum variable.
We have an answer variable.
That is 0.
Pre.
I am maintaining here.
Because I want to store it.
At every step.
I want to show you at every step.
Otherwise.
One single variable is enough.
## [44:00]
Yes.
Okay.
Let's also create a map.
Let's also create a map here.
Okay.
I will just remove this one.
So that we get.
The other example also here.
Okay.
Now.
Prefix sum initially is 0.
Pre is 0.
We enter this loop.
This prefix.
This pre becomes 7 here.
Okay.
We want sum as 12.
We want sum as 12.
X is 12 here.
Great.
Is this 7 equal to 12?
No.
Alright.
Have we seen.
This pre is 7 minus 12.
That is minus 5 in the past.
No.
We have not seen.
Do nothing.
## [44:30]
Does this map contain this pre?
No.
It doesn't contain.
So insert.
That 7 has appeared for the very first time.
For the very first time.
Just insert it.
Okay.
Then you go to the next element.
This pre becomes 12.
This pre becomes 12.
Alright.
So is this 12 equal to this x that is 12?
Yes.
That means you have find one subarret that will give you 12.
That is this one.
7, 5.
So your answer becomes 1.
Answer becomes 1.
Alright.
Now you check here.
Have you seen 12 minus 12 in the past?
Have you seen any 0 in the past?
No you have not.
No need to do anything here.
Now insert this 12 in this map.
## [45:00]
It has appeared for the very first time.
So we will say 12 has appeared for the very first time.
Great.
Now you reach here.
Sum becomes 18.
Sum becomes 18.
Okay.
So is this 18 equal to 12?
No it is not.
Okay.
Have you seen this 18 minus 12?
That is 6 in the past.
No.
Do nothing.
18 has appeared for the very first time.
Great.
Then you reach at this point.
This becomes 23.
This becomes 23.
Is 23 equal to 12?
No.
Okay.
Have you seen 23 minus 12?
That is 11 in the past.
## [45:30]
No you have not.
No you have not.
So just insert this 23 and move forward.
Now you reach here.
Now you reach here.
3 becomes 24.
3 becomes 24.
Have you seen.
Oh sorry.
Is 24 equal to 12?
No it is not.
Have you seen 24 minus 12?
That is 12 in the past.
Yes.
You have seen that one time.
You have seen that one time.
That means.
That means.
You have seen 12 here.
That means it is L minus 1.
So sub array start with the next one.
This sub array will have a sum of 12.
So how many times you have seen 12 in the past?
Only one time.
So your answer increases by 1.
## [46:00]
That you have seen one more sub array that has sum equal to 12.
The first one was this.
Second one is this one.
Okay.
Great.
Let's insert 24 here and move on.
Now this sum becomes 30.
Sum becomes 30.
3 becomes 30.
Is this 30 equal to 12?
No it is not.
Have you seen 30 minus 12?
That is 18 in the past.
Yes we have seen 18.
How many times?
One time.
That means.
You will find one more sub array.
So 18 you have seen here.
It means it is L minus 1.
So sub array from the next point till this point.
## [46:30]
Will give you again 12.
This will again give you 12.
Right.
So increase your answer by 1.
That we have found 3 sub arrays.
You insert this 30 in the map.
And you move on.
I hope this approach is clear to everyone.
This makes sense to everyone.
Yes.
If not just do a quick dry run on few examples.
Take few examples on your own.
And do a dry run on this code.
This should be clear for you.
If you have any more doubts you need help.
Let me not discord.
Thank you everyone.
See you in the next class.
