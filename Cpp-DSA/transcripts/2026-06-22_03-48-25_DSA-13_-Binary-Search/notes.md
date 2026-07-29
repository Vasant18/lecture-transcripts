# DSA-13 -Binary-Search

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
Hello.
Hello.
Good evening, everyone.
Are you properly audible and visible?
Yes.
Great.
Great.
All right.
Can you guys see my screen?
Is my screen visible to everyone?
Yes.
All good.
Guys, today we will be starting with binary search, a very, very interesting topic and a super
important topic if you are targeting big agencies.
All right.
I think we have covered the intro of binary search in summary class, right?
So, I will give a quick intro again one second for binary research.
So, let's start with the first fundamental problem of binary research, right?
Okay.
Let's say I give you, we are given a sorted array.
Right?
And along with that sorted array, we are given a target value.
So, let's start with the first fundamental problem of binary research, right?
Okay.
Let's say I give you, we are given a sorted array, right?
And along with that sorted array, we are given a target value.
Okay.
We have to check, whether this target element, check.
Is my screen visible to everyone?
Is my screen visible to everyone?
## [01:30]
Yes.
All good.
Sure.
Guys, today we will be starting with binary search, a very, very interesting topic and a
super important topic if you are targeting big agencies.
All right.
I think we have covered the intro of binary search in summary class, right?
So, I will give a quick intro again one second for binary research, right?
So, let's start with the first fundamental problem of binary research, right?
Okay.
Let's say I give you, we are given a sorted array, right?
And along with that sorted array, we are given a target value.
Okay.
So, we have to check whether this target element, check whether this target is present in the
## [02:00]
array or not.
Okay.
So, let's take an example.
Let's say the array is 1, 7, 10, 15, 29, 37, 117, 135, right?
And the target, let's suppose is 15.
Okay.
So guys, do we have 15 present in this array?
Yes or no?
Yes.
We have 15 present in the array at this point, right?
So, for this case, the answer will be true.
The answer will be true for this case, right?
But, if let's say the target value was something else.
If the target value was, for example, 150.
## [02:30]
So, do we have 150 present in this array?
What do you think?
Screen not visible.
Yes, it must be visible, right?
Visible, right?
So, if target is 150, do we have this 150 there in the array?
No, we don't have.
So, answer for this case would be false.
Would be false.
Right?
Okay.
All right.
So, guys, when you see this problem, what is the simplest way to solve this problem?
What you can do?
You can just loop over the array and compare with every element one by one that it is equal
to target or not.
Yes, we can do linear search.
We can do easily linear search, right?
Because if you write a loop like this for i equal to zero, i less than n, i plus plus,
## [03:00]
right?
We'll say if a of i matches the target element.
Amazing.
That means we can return true from here.
We can return true from here.
And if we are not able to find target element anywhere in this case, we can return true from
here.
And if we are not able to find target element anywhere in this case, we can return true from
here.
That means we can return true from here.
If we are not able to find target element anywhere in this case, we can return true from here.
If we are not able to find target element anywhere in the area at the end, we should return what?
We should return false at the end.
We should return false at the end.
## [03:30]
I hope this code makes sense to everyone.
This will be a linear search function.
We'll have an array here.
One n, size of the array and target.
Yes.
If I ask you in the worst case scenario, how much time this code can take?
Will this be order n?
Yes.
This can be ordered in which case, let's say the target element was not there in the
array.
So it means we have to scan through the entire array and still we will not be able to find
this 150.
In that case, this can go up to order n.
## [04:00]
So time would be ordered n.
How much space is being used here?
Are we seeing any extra space here?
No extra space being used here.
So order of 1x.
Space is order of 1x.
Okay.
Now can we use the benefit of this information that the array was sorted?
That the array was sorted.
So what we have done is called linear search.
Right?
This linear search will work in all kinds of arrays.
This linear search will work in all kinds of arrays.
Right?
But we have this extra information that the array is sorted.
So can we use that for some benefit?
## [04:30]
Can we fasten up our process?
Right?
I'm missing divided in half every time.
Yes.
We can use binary search.
All right.
Great.
Let's look now what is binary search.
Let's see what is binary search.
Let's copy this.
The target element we are searching for is 117.
Right?
Let's solve first for target as 117.
Okay.
So how binary search starts is, first we create two pointers.
Right?
Our search space, we are searching between this L and R.
Right?
Between this L and R.
So L will be at index 0.
## [05:00]
R will be at index n minus 1.
So index 0, 1, 2, 3, 4, 5, 6 and 7.
Okay.
All right.
So we currently have L equal to 0.
L is right now 0.
Right?
R is 7.
Okay.
Once we have these two things, what we'll do guys?
Next step will be what?
Next step would be to calculate the index of the middle element.
So how do we find the middle element?
So L is at 0, R is at 7.
So how we can find mid?
Yes, we can just take average of these two.
So mid is nothing but, mid is nothing but L plus R divided by 2.
So L is 0, R is 7.
## [05:30]
So 0 plus 7 by 2 will be equal to how much?
This will be equal to 3.
This will be equal to 3.
So mid initially will land here.
Mid initially will land here.
Right.
Okay.
Then we will compare the target with this middle element.
Achcha.
So middle element is 15.
This target is 117.
Okay.
So I know they both are not equal.
They both are not equal.
But guys, can you tell me one thing?
By looking at this 15, where can this 117 lie?
Can this lie on the left hand side?
Is it possible that this 117 is there in the left hand side?
Yes or no?
Correct.
## [06:00]
It is not possible.
Why?
Because the array is sorted.
The array is sorted, right?
So it makes sense that if this value 15 is smaller, right?
So this left hand side is of no use.
This left hand side is of no use.
And what we can say?
What we can say?
What we can say?
That we should search in the right hand side.
We should search in the right hand side.
So if we want to search in the right hand side, R will remain at this point only.
What will change?
What will change?
This L will move to mid plus 1.
This L will move to mid plus 1, right?
Okay.
Now again repeat the same process.
Guys, now L is where?
## [06:30]
L is at index 4.
R is at index 7.
Okay.
So what will be the middle value here?
In this case, this will be 4 plus 7 divided by 2.
That is 11 by 2.
That will be equal to 5.
Equal to 5.
So midlands, midlands at index 5.
Great.
Okay.
Now this value is 37 and we are searching for 117.
Again, can we say the same thing?
Can we again say the same thing that on the left hand side, it cannot lie.
We should search in the right hand side.
So again, we say this part is of no use.
This part is of no use and search in the right hand side.
Search in the right hand side.
Great.
Now L is at index 7.
## [07:00]
R is at index 6.
R is at index 7.
Again, we find average.
This will be 6 plus 7 by 2.
13 by 2 will again come out to be 6.
At index 6, we finally got the matching value.
So we will say we are able to find this target.
Hence the answer is 2.
Hence the answer is 2.
I hope this logic makes sense to everyone.
I know we have already covered this in some of the previous class.
Yes.
And we have quick revision so that the rest of the content makes sense.
Okay.
So this was a case in which the target element was found in the array.
But it is also possible that we are not able to find the target element.
## [07:30]
It is in the array itself.
So let us take that case also.
Okay.
So what we will say?
Again, let us take target now.
Let us take some missing values.
So target is equal to maybe 20.
Target is 20.
Right.
Okay.
Okay.
So again, L will start from index 0.
R will start from index n minus 1.
Yes.
Okay.
Now we are searching for 20.
Right.
We are searching for 20.
I will copy this table once again.
Right.
Okay.
Okay.
So again, L will start from index 0.
R will start from index n minus 1.
Yes.
Okay.
Now we are searching for 20.
Right.
We are searching for 20.
## [08:00]
I will copy this table once again.
Right.
So L is at 0.
R is at 7.
Okay.
So what will be the mid in the first case?
What will be 0 plus 7 by 2.
That will come out to be 3.
So mid will initially land here.
Mid will initially land here.
Okay.
Now, we compare this mid value with this 20.
Okay.
Okay.
On which side we should search.
So mid is 15.
We are searching for 20.
I can't do 20.
Left side or right side?
Towards the right side.
Perfect.
So we will say this part is of no use.
This part is of no use.
Search in the right side.
So what we should do?
## [08:30]
Move your L to mid plus 1.
Move your L to mid plus 1.
Right.
Okay.
Then again, L is at 4.
R is at 7.
Mid comes out to be how much?
Mid comes out to be 4 plus 7.
By 2.
That is 11.
By 2.
That is 5.
Mid comes out to be 5.
So mid lands here.
Mid lands here.
Okay.
This is the interesting part.
Right.
So we have 37 here.
And we are searching for 20.
Guys, which side we should search now?
On the left side or the right side?
Which side we should search?
Correct.
We should search on the left hand side.
So can we say, if this value is bigger than target, then these values are of no use.
## [09:00]
They are useless.
No need to search here.
No need to search here.
No need to search here.
So now we want to search in the left hand side.
So what we will do?
Move our R pointer to mid minus 1.
Mid minus 1.
Great.
Now, L is at 4.
R is also at 4.
Right.
Mid will also come out to be 4.
It will also come out to be 4.
It will also come at the same point.
Okay.
Now, this is 29.
This is 20.
Okay.
So this mid value is bigger.
So in this case, which side we should search?
Should we search on the left hand side or the right hand side?
What makes most sense?
On the left hand side, right?
Because we are searching for a smaller value.
## [09:30]
So to search on the left hand side, what do we do?
We move our R pointer to mid minus 1.
Mid minus 1.
Yes.
Now, if you see here, these both pointers have crossed each other and we are still not able
to find this target.
That means the answer is false.
That means the answer is false.
I hope this makes sense to everyone.
We have done a quick revision of binary search.
Yes.
Great.
I'll write.
Quickly, I'll write the code for this.
It's very easy to write.
What we have not done earlier is to analyze the time complexity of binary search.
We'll do that today.
## [10:00]
Okay.
So initially we are starting our binary search.
We'll say our L pointer will be at 0.
R will be at N minus 1.
We'll write a while loop while L is less than equal to R.
While we have some elements to search, right?
Okay.
Then we calculate the mid.
Mid will be L plus R divided by 2.
Okay.
Great.
Now we have to compare.
We have to compare the middle element with this target.
With this target.
Okay.
The middle element is itself equal to target that what we are looking for.
## [10:30]
Yes.
Yes.
If that happens.
If this mid matches the target.
Can we directly return true from here?
Can we directly return true from here?
Yes.
Correct.
Okay.
Perfect.
See here.
Okay.
What can be other cases?
Other cases can be that this mid is not equal.
It can be smaller.
If A of mid is less than target.
Right?
If this middle element is smaller than target.
So on which side we should search?
On which side we should search in this case?
Think guys.
In this case, which side we should search?
## [11:00]
Correct.
We should search in the right hand side.
Should search in the right hand side.
For example.
So target was size 117.
Initially our mid was 29.
Initially our mid was 15.
Correct.
Okay.
This value is smaller.
That means we should search in the right hand side.
On the right hand side.
Now to search on the right hand side.
To search on the right hand side.
What we will update.
So our R was initially here.
R was here.
Mid landed here.
Right?
We said.
This middle element is smaller.
We should search here.
We should search here.
We should search here.
That means we should move our L pointer to mid plus 1.
Mid plus 1.
Yes.
## [11:30]
As the right hand side.
That means say L will be equal to mid plus 1.
Okay.
Alright.
Great.
Now the last case would be.
If the value is not equal.
Not smaller.
That means the value is bigger.
The middle element is bigger.
That means the middle element is bigger.
That means the middle element is bigger.
Now the last case would be.
If the value is not equal.
Not smaller.
That means the value is bigger.
The middle element is bigger.
That means we should search in the left hand side.
We should search.
In the left hand side.
That means.
Move your R pointer to.
Mid minus 1.
Mid minus 1.
And if you are still not able to find.
The target element.
## [12:00]
Return.
Return.
False at the end.
Return.
False at the end.
Guys.
I hope this code makes sense to everyone.
Yes.
Is everyone clear with these two lines.
That how they will be working.
Yes.
Great.
Alright.
Now.
Come back to the end.
The middle element is bigger.
That means we should search in the left hand side.
We should search in the left hand side.
We should search.
In the left hand side.
Alright.
Now comes the final part.
Of analyzing the time complexity of binary search.
Time complexity of binary search.
Okay.
I think space we are not using any extra space.
So space would obviously be order one only.
Let's see how we can find the time complexity of binary search.
## [12:30]
We were saying log in.
That's absolutely correct.
That's absolutely correct.
Time will be log in.
Okay.
But can you guys tell me why the answer is log in.
Why the answer is log in.
Why L less than equal to R.
How will it.
Okay.
So search.
Think like this.
So in this case.
At the end if you remember.
L became 4.
R became 4.
We were here at the last point.
Yes.
What if this value was 20.
What if this value was 20.
So we should be searching at this point also.
Right.
L less than equal to R means.
One single element left.
One single element left.
And we should check that also.
Check that also.
## [13:00]
Yes.
Great.
I think you guys are right.
You guys are right.
So initially if you see guys.
Initially if you see.
We are searching on the array of full size.
Right.
The array size is n.
Or we can say the search space is n.
Search space is n.
Right.
What do we do here.
We find the middle element.
We find the mid.
Correct.
Then we say.
We know either element will lie here.
Or it will lie here.
Correct.
Let's say the element lies here.
So what we will do.
The search space.
Will get reduced to half.
Yes.
Now it is of n by 2 size.
Okay.
Again we will find the middle element.
## [13:30]
Mid let's say comes here.
We say.
This element let's say is not equal.
Right.
And the element will lie here.
On this side.
That means.
Our search space.
Our search space.
Again.
Will be reduced to half.
N by 4.
And.
When we keep on doing this.
Eventually this search space.
Becomes of only size 1.
Correct.
So can you see.
This becomes n.
N by 2.
N by 4.
And only 1.
So in how many steps.
This became almost 1 or 0.
Log n steps.
This will be.
Log n steps.
So time would be.
Order of.
Log n.
## [14:00]
I hope this makes sense to everyone.
Yes.
Great.
We are always reducing.
The search space by half.
At every iteration.
So there can be.
At most.
Log n iterations.
Great.
So this will be.
Log of.
This will be.
Log of.
Great.
So.
In this one.
We were asked.
To check.
The presence.
Whether the element.
Is present.
Or not.
What if.
I would have asked you.
To find the index.
Where the element.
Is present.
And if not.
Present.
## [14:30]
Then what we will change in this code.
So this becomes of int type.
Now we want to find the index.
The index.
Yes.
If this middle element.
Matches the target.
Instead of true.
We return mid itself.
We return mid itself.
The index.
And.
If you are not.
Able to find.
And if you are not able to find.
Then we return.
Then we return.
Minus one.
And that element.
Was not found.
That the element was.
Not.
Found.
Yes.
Super easy.
## [15:00]
Yes.
Great.
You know.
Let me ask you one more question.
So we have discussed.
Binary search.
When the array is sorted.
In ascending order.
Array was in ascending order.
Guys.
Can we apply binary search.
If the array was in.
Decreasing order.
Yes.
Okay.
Now.
Let's say if I give you.
The same problem.
But the array.
Is in decreasing order.
So what.
Will you change.
In your code.
I'll just make this array.
In descending order.
Let's say we have.
## [15:30]
135.
117.
69.
62.
5.
4.
3.
Minus.
Okay.
So I'll bring the same code here.
Let's say bring the same code here.
Now it is just in decreasing order.
We have to do a minimal change.
Very minimal change.
Right.
So.
We find the mid.
If mid matches target.
Amazing return true.
Now.
As if the middle element is smaller than target.
For example.
Target is 117.
And this mid is 5.
This is 5.
Now we want to increase it.
## [16:00]
Now we want to increase it.
That means we should search in which side.
We should search in the left hand side.
If we want to increase it.
If we want to increase it.
Search in the left hand side.
So only these two lines will be flipped.
That's it.
Only these two lines will get flipped.
If we want to now increase it.
Search in the left hand side.
Do that.
Do r equal to mid minus 1.
Yes.
So since the right hand side.
Do l equal to mid plus 1.
Yes.
Yes.
Is this clear to everyone?
Or do we need an example?
Is everyone clear with this?
Yes.
Great.
Amazing.
Okay.
Now.
We have seen a case.
You need a dry run.
I'll do a small dry run.
Okay.
## [16:30]
I think someone has said.
So.
We are here at 117.
Right.
You find mid.
Now mid is smaller.
Mid is smaller.
It means we want to increase this value.
If we want to increase it.
If we want to now increase it.
So the left hand side.
Do that.
Do r equal to mid minus 1.
Yes.
So the right hand side.
We want to increase this value.
We want to increase this value.
So on which side.
We should search.
We should search on the.
Left hand side.
On the left hand side.
Right.
So l was here.
R was here.
For example.
Mid was here.
Now to search on the left hand side.
What will you do?
## [17:00]
You will move your r pointer to.
Mid minus 1.
And again apply the same concept here.
Yes.
So only this line will change.
If this element was smaller.
Now.
Instead of searching in the right side.
Search in the left side.
That's it.
And vice versa.
For example.
If let's say you were searching for.
Maybe.
Three.
Okay.
And you landed here.
Now you want to decrease this value.
To decrease it.
You should search in the right hand side.
That means move your l pointer to.
Mid plus 1.
And you will be searching now.
At this place.
At this space.
Yes.
I hope this makes sense.
It's quite simple.
## [17:30]
Right.
Alright.
Okay.
Now let's proceed further.
In this case.
Let's go back to this.
In which we were finding index.
So in these cases.
The elements were distinct.
The elements in the array were distinct.
There was no repetition.
There was no repetition.
Okay.
But it is possible the elements can repeat.
The elements can repeat.
Okay.
So in that case.
Let's say we're interested in finding the first occurrence.
First occurrence of target.
First occurrence of target.
Okay.
Okay.
Let's say the array given is.
1, 2, 2, 2, 2, 2, 3, 4, 5, 5, 6, 7, 7.
Okay.
And the target is 2.
Okay.
Let's write indices.
## [18:00]
Index 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, and 12.
Okay.
Guys.
In this case.
If you see target is 2.
And 2 is present at a lot of places.
At a lot of places.
Right?
In this, we are interested in finding the first occurrence of 2.
So 2 occurs first time at index 1.
So answer in this case would be.
Answer would be.
Index 2.
1, 2, 2, 2, 2, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, and 12.
Okay.
In this case, if you see target is 2.
And 2 is present at a lot of places.
At a lot of places.
Right?
In this, we are interested in finding the first occurrence of 2.
So 2 occurs first time at index 1.
So answer in this case would be.
Answer would be.
Index 2.
Answer would be index 1.
Okay.
Can everyone solve this problem in order of n time?
## [18:30]
Can everyone apply linear search to solve this?
Yes.
Okay.
But we know that the array is sorted.
The array is sorted.
Okay.
So if the array is sorted.
Can we use this fact.
And try to apply binary search here.
And try to apply binary search here.
Okay.
Now, let's see how we can apply binary search here.
Okay.
Let's see how we can apply binary search here.
Okay.
Okay.
Now, let's see how we can apply binary search here.
Okay.
Okay.
So if the array is sorted.
Can we use this fact.
And try to apply binary search here.
And try to apply binary search here.
Okay.
So again, the process will start from here.
L will be at index 0.
R will be at the last index.
So L is 0.
R is 12.
## [19:00]
Guys, what will be the mid in this case?
Mid will be 0 plus 12 by 2.
That is 6.
So mid lands somewhere here.
Mid lands somewhere here.
Okay.
Okay.
So we are looking for 2.
We are looking for 2.
And this element is 3.
This element is 3.
Which side we should search now?
We should go in the left side.
Okay.
Okay.
Okay.
Okay.
Okay.
So we are looking for 2.
We are looking for 2.
And this element is 3.
This element is 3.
Which side we should search now?
We should go in the left side or the right side?
Go in the left side.
Why?
Because 2 is smaller and can only exist on the left hand side.
Okay.
## [19:30]
Now to go on the left hand side, what we will do?
We will move this R pointer to mid minus 1.
We will move this R to mid minus 1.
And say this part is of no use.
This part is useless.
Great.
Okay.
Now again, L is 0.
R is 5.
Mid will come out to be 2.
Mid will come out to be 2.
Okay.
Great.
Now guys, we say, at this index 2, we have a 2.
At this index 2, we have a 2.
So should we directly return 2 from here that index 2 is the best index?
Or should we continue our search?
Yes, correct.
We should still continue our search.
So what we can do here is, we will update our answer variable.
Let's maintain one answer variable.
That was initially minus 1.
Okay.
As soon as we land here.
## [20:00]
As soon as we land here, we say 2 per 2 will get.
Okay.
So 2 is one of the possibilities.
2 is the best answer till now.
Best answer till now.
Right.
Okay.
Guys, can we get even better answer than 2?
If yes.
On which side?
Left side or right side?
Correct.
We should search on the left hand side.
We will say we have explored all this.
Right.
Now search on the left hand side.
So R will move to mid minus 1.
R will move to mid minus 1.
Right.
Again you find mid here.
Again you find mid.
Again you find mid.
Mid comes out to be 0.
Now this element is smaller than 2.
Right.
So if 2 is present, where it can be present?
On the right side or the left side?
On the right side.
Correct.
## [20:30]
So we will move our L pointer to this location.
To this location.
Great.
Now again mid will come out to the same thing.
Right.
So we will move our L pointer to this location.
To this location.
Great.
Now again mid will come out to the same thing.
Right.
So we will move our L pointer to this location.
Great.
Now again mid will come out to the same thing.
Right.
So we will move our L pointer to this location.
To this location.
Great.
Now again mid will come out to the same thing.
Mid will also come at the same place only.
At this index 1 only.
This has also been explored.
Right.
Now you will see.
Achcha.
You again found 2.
You again found 2.
Right.
So is this value better than the answer?
## [21:00]
Yes.
So update your answer.
Update your answer.
And guys, we have to find the first occurrence of 2.
So after this point, where our search would go?
We are looking for even a better answer than this.
We should search ideally in the left hand side.
Because we are finding the first occurrence.
Left side means R equal to mid minus 2.
And the search stops here.
And the search stops here.
And the search stops here.
And the search stops here.
Great.
So this makes sense to everyone a little bit.
Like what we are trying to do.
Yes.
So I will bring that same code again.
This was for a sending order.
Right.
Okay.
So what we are changing here is.
What we are changing here is.
Is quite simple.
Now, what we will do is.
We will create one answer variable.
## [21:30]
Answer initially will be minus 1.
Then let's say the element is not found.
When the element is not found.
Right.
Atcha.
When we say atcha.
This element is equal to target.
This element was equal to target.
Earlier we said return mid from here.
But yes.
Should we return middle from here?
Will this be correct?
Will this be correct?
Will this be correct?
No.
So when we saw actually two here match.
So we can say this five can be one of the answers.
But can we even get a better answer?
Yes.
If yes.
On which side?
On left side.
Why?
Because we are finding the first occurrence.
Right.
What we will do?
We will store this answer.
We will store this answer for now.
Right.
This is the best answer till now.
## [22:00]
And after that.
Please choose us for even a better answer.
So go on the left hand side.
Left side means.
You do r equal to mid minus five.
R equal to mid minus five.
That's it.
You just have to make this change.
Just have to make this change.
And remaining quote remains the same.
So we can say.
So we can say two here match.
So we can say two here match.
So we can say two here match.
So we can say two here match.
So we can say two here match.
So we can say two here match.
So we can say two here match.
So we can say two here match.
So we can say two here match.
So we can say two here match.
So we can say two here match.
So we can say two here match.
That's it.
You just have to make this change.
You just have to make this change.
And remaining quote remains the same.
## [22:30]
Remaining quote remains the same.
But a quick poll on how many were cleared at this point.
And then we'll proceed further.
Okay.
All right.
I see 90% of it clear.
That's amazing.
Okay.
Yeah.
We find it difficult to.
Yes.
So for that you have to be clear here.
So you have to be clear here.
Okay.
So guys.
The people have understood the first occurrence.
That how we can find first occurrence of target.
## [23:00]
If the question asks you to find the last occurrence.
If the question asks you to find the last occurrence.
She can.
So I'll just change this a bit.
If the question was last occurrence.
So in this case the answer will be.
This index five.
This index five.
What will you change in this code?
Amazing.
You just have to change one single line.
Okay.
So I'll copy this code once again.
Super simple.
## [23:30]
Okay.
Now when you see.
This matches the target.
Now search for even a better answer.
Now better answer will exist where?
Because you're finding the last occurrence.
We will search on the right hand side.
Right hand side means.
That means.
L equal to.
Mid plus one.
L equal to.
Mid plus one.
That's it.
And remaining things will remain.
Remaining things will remain.
Exactly the.
Same.
Okay.
Okay.
Yes.
Any doubts.
If anyone wants to ask anything at this point.
No doubts.
All clear.
Okay.
Okay.
## [24:00]
Great.
Everything is clear.
That's amazing.
So change the return statement.
Yes.
Yes.
Good point guys.
I have returned minus one here.
Ideally.
What I should return here at the end.
Yes.
Very good.
This should be answer.
Very good.
This should be return answer.
In the previous one also it should be return answer.
An answer in this case.
Great.
Okay.
Now.
We saw that how we can find the first occurrence.
And the last occurrence of target.
Right.
Again they will all work in login time.
They will all work in login time.
Okay.
Okay.
Now.
We saw that how we can find the first occurrence.
And the last occurrence of target.
## [24:30]
Right.
Again.
They will all work in login time.
They will all work in login time.
Okay.
Okay.
If let's say the question asks you about the last and first occurrence.
In a single question.
If the question asks you to find the first and last occurrence.
In a single question.
Can you do it in a single binary search.
Or we need two different binary searches.
Correct.
Perfect.
We cannot do this in a single binary search.
You have to write two binary searches.
Separately for last occurrence.
And separately for the first occurrence as well.
Okay.
## [25:00]
That's amazing.
Guys.
Just a follow up question on this.
These two.
Right.
If I ask you.
That.
We are given a sorted array.
Again.
We have a sorted array.
Given a sorted array.
Right.
And you have to count.
How many times.
A target is present.
Count.
How many times.
A target.
Is present.
Count.
How many times.
Target.
Is present in this array.
So what you can do here.
Yes.
You can use a map.
For sure you can use a map.
But.
Guys.
## [25:30]
Again think.
Let's do this.
This will be interesting.
This will be fun.
Okay.
So.
I will give you the same.
Yes.
Yes.
Yes.
Yes.
So the array is sorted.
Given a sorted array.
Okay.
You have to count.
How many times.
Target.
Is present in the array.
So if you see.
Two is present in this array.
How many times.
One.
Two.
Three.
Four.
Five.
Five times.
So answer will be five in this case.
Answer will be five in this case.
## [26:00]
Great.
Okay.
Yes.
Can you easily apply linear search.
Can you go to every element one by one.
And maintain a counter.
It is not two.
Ignore.
It is two.
Count plus plus.
Count becomes one.
Count becomes two.
Count becomes three.
Four.
Five.
So I think everyone can apply linear search on this.
Linear search you can do.
Time would be how much.
Time would be order n.
Space would be order 1.
Space would be order 1.
Yes.
Please tell me.
In this case.
Linear search solution is better.
Or the map is better.
That you build a map first.
## [26:30]
And then answer.
If you do map.
Time would be order n.
Space would be order n.
Space would be extra as order n.
Yes.
Okay.
When comparing these two.
In this case.
Which one is better?
Linear is better right?
Linear is much better.
This one is the winner.
Why?
Because they both are almost same in time.
but space wise linear search.
Linear search space.
Okay.
So both of them solve this problem in order n time.
Now.
Can we use this fact key array sorted.
And solve this in a better time?
Yes.
What we can do?
Is it the same as previous problem?
Yes.
Yes.
Perfect.
Yes.
Can you guys find the first occurrence of two?
## [27:00]
Yes.
You can find.
Can you find last occurrence of two?
Yes.
That will come at index five.
Once you have the first and last occurrence.
Can you say that?
Yes.
That will come at index five.
Once you have the first and last occurrence.
Can you say that?
No.
No.
No.
No.
No.
come at index 5. Once you have the first and last occurrence, can I say because the array is sorted,
if 2s are present, they all will be together. They all will be together at this point.
Yes. Okay. So let's call it the first occurrence. First, last. Can you tell me the count? How many
## [27:30]
times we will have 2 in this array? This will be 5 minus 1 plus 1, right? Everyone remembers this?
Yes. Plus 1 is important, right? Last occurrence minus first occurrence plus 1 plus 1. This will be
your answer. This will be your answer. Correct. Easier. This is same as the previous problem.
You just find this last and first occurrence separately and just apply this formula. Just
## [28:00]
apply this formula, right? Guys, in these kinds of problems, please take care of the edge cases.
Think about, let's say this 2 was not there in the array. Yes. So in this example, if target was 2,
so first will come out to be 1, last will come out to be how much? 5. And you can apply this formula.
But let's say, if the target was something that is not in the array, let's say target was here 9.
In that case, your first and last, both will be coming as minus 1. Both will be coming as minus 1,
right? So yes, if either of them is minus 1, then can you apply this formula?
## [28:30]
This will give you a wrong answer. What you should do here? You should write a check. You should write a
condition that if the first is minus 1, if it is not present, then the answer is 0. Otherwise,
the answer is last minus first plus 1. Last minus first plus 1. Yes?
Guys, if we use this approach, then what will be the resulting time and space complexity?
If we apply binary search? Twice into log of n. Yes? 2 we can ignore, it is a constant. So it
## [29:00]
is as good as log of n. And space would just be order of 1. Space would just be order of 1. Yes.
I hope this makes sense to everyone. Right? Great. Okay. Guys, some people said map here. Some people said
map here. And we saw linear search was better than map. Yes? Will this always be the case?
## [29:30]
That our linear search is better than the map? That it will always be the case?
No. That it will never be. Can you tell me? In which case this map will win? The linear search.
If sorted, then linear. Okay. Lookup. Okay. Unsorted. Okay. Okay. Guys, I am saying
ki, just ignore binary search for a moment. Just compare these two. Just compare these two.
Just compare these two. Right? So tell me one thing. In this problem, we were given the array.
And we were asked only once, "Ki ar batao? 2 kiti ni var aay gai saare?"
## [30:00]
We had just one single query. Yes or no? Yes. Yes. I used perfect. Multiple test cases.
If you have only one test case, in that case, linear search is the winner than the map.
Correct? But if you had multiple queries. If initially, let's say, I asked you 2 kiti ni var aay ga.
Then I asked you 3 kiti var aay ga. 5 kiti var aay ga. 7 kiti var aay ga. Right?
If I asked you this multiple times. Yes. In that case, linear search for every query will do q into n.
Yes or no? Correct? So this was for a single query. But if you had multiple queries.
## [30:30]
If you had multiple queries, in that case, linear search will blow up the time. That will become for every query
where you do a linear search of n. Yes? Does this make sense to everyone?
This will lead to a TALE. This will lead to a TALE. Yes?
But now if you use the map and counting approach. Map counting approach.
So, when I say map counting approach, what will you do?
So, you receive an array. Right?
You will directly build a map, first of all. Frequency map. Here 1 is coming once.
## [31:00]
2 is coming 5 times. 3 is coming 1 time. 4 comes 1 time. 5 comes. 2 times. 6 comes once. 7 comes to 8.
Can everyone build this map in order and time? Can everyone build this map?
Yes, we have done this in maps. We do. Right?
So, once the map has been built. Now, if in future I ask you any query, tell me how many times 3 comes?
It is only once. How many times? 4 comes. Only once. How many times? 6 comes. Only once.
So, can you answer now any query in order 1 time? In order 1 time? Yes?
## [31:30]
So, in that case, the map will win. So, first loop will come of N to build the map plus a loop of queries to answer the queries.
So, this will give you an accepted word. So, be careful of what has been asked. In some cases,
linear search is the winner. In some cases, map is the winner. Right? So, keep your mind and eyes open.
Okay? Yes. So, time would be this. If we talk about space. So, space in the first case would
be order of 1 and space in this case would be order of N because of map. Because of map. Yes?
## [32:00]
Yes? Even if, let's say, we had multiple queries, can we apply binary search? Can we apply binary
search if we had multiple queries? Yes? In that scenario, in that scenario, how much time binary
search will take? We get Q queries and for every query we apply binary search. So, this will be Q into
log of N. Q into log of N. Will this work? Yes. This will also give you accepted.
And space would be just order of 1 because you don't use any extra space in binary
## [32:30]
search. Yes? So, if you have multiple queries, guys, out of these three, which one will be the best
approach? Linear search, map counting, or binary search? In this case, the winner will be the map.
So, I'll tell you, here, the best thing comes out to be this map counting when you have multiple queries.
Right? But the same guy was the worst thing when you had just one single query.
In that case, the winner was binary search, and the worst was map. But as soon as we do multiple queries,
## [33:00]
in that case, this map becomes the best thing. Right? So, depending upon what have been asked,
right? What is the requirement? Things can change. Things can change. So, it's better that you analyze
everything. Do not pre-assume ki, you know? Think about it. Then only you can come to a conclusion.
Tables can get turned, right? Great. Abhinav says that in real world, we always have multiple queries,
not necessarily abhinav. So, let's say, in the interview, the interview can ask,
yaksha, ek array hai, right? Array is given. It is already sorted, and the target is given.
So, if you get only one single query, then it makes sense to definitely apply binary search,
## [33:30]
because that will work in login time. That's it.
What's wrong with this? Great. Okay. So, now, I think everyone is comfortable with the basic
questions, right? That how we can, first of all, search in a sorted array, right? You can find
true false, you can find index in descending order also. You can find first and last occurrence.
First and last occurrence. You can also count how many elements are present in the array,
by using the same concept of first and last occurrence. Yes? Now, let's move to some advanced
## [34:00]
problems, some advanced problems on binary search. Now, the problem says, you are given an array.
You are given an array, right? And this array may or may not be sorted. Okay? This array may or may
not be sorted. So, I have written nothing here. I have not written a sorted array. It means it can be
anything. Okay? Given an array and some queries. And some queries. Right? Every query contains
one integer x. Your goal is to count how many elements
## [34:30]
in the array in the array are less than x. How many elements in the array or maybe less than
equal to x. Okay? Let's say the array here is 7, 1, 6, 2, 8, 1, 5, 6, 9. Okay? This is the array
given to us. Let's write queries now. Let's say the first query is x equal to 3. Okay? Can you tell me
## [35:00]
the answer for the first query? Can you count how many elements in this array are less than equal to 3?
Okay? I think this 1 is lesser. This 2 is lesser. This 1 is lesser. Right? So, the count is 3. There
are 3 people who are less than equal to 3. So, for the first query, the answer will also be 3. Great.
Now, let's say next query asks you, tell me how many elements are less than equal to let's say 5.
## [35:30]
So, 7 is not lesser. 1 is lesser. 2 is lesser. 1 is lesser. 5 will also be counted. Yes? So, answer
will be 4. Answer will be 4 in this case. Let's take one last example. Let's see if x is 20. If x is
20, in this case, how many elements are less than equal to 20? I think all of them. All of them. So,
1, 2, 3, 4, 5, 6, 7, 8, 9. Count is 9. Count is 9. Okay. Let's discuss the brute force approach
of this first. As soon as you get a query, can you just run a loop on this array and count all the good
## [36:00]
elements? Yes? Very easy. I think everyone can solve this problem in q into n time. For every query,
run a loop of n. Right? But if you do that, queries are very big. So, queries are 10 to power 5.
n is also 10 to power 5. So, this solution will lead to tl. Okay? Now, can you use a map here? Can map help us here?
So, map gives us the count of elements equal to x. How can you do less than equal to x?
## [36:30]
But if you iterate the map, you iterate the map, that will again give you tl. That will again give
you tl. You cannot iterate over the map. Like in the previous problem, we were just saying the answer
is the map of whatever the key is given to us. Yes? In just order one time. Let's say we were asked,
how many times two will come. So, we are having a map. We just check the map. Two comes five times.
We are not looping over the map. But in these kind of queries, we might need to loop over the map. Yes.
## [37:00]
We can do some things on map to solve this. You can maintain prefix sum of map and then you can solve
this. But that is like a little bit more complicated. But you must maintain the keys are in sorted order of map.
Guys, if you build a map like this. Here, one map will be like a little bit over complicated for the
We will be like a little bit over complicated but I think we do not need to do that.
Because it will be more difficult for us. Audit map maintain and things will become quite difficult.
Yes, we will need to sort a map also.
## [37:30]
Tree map use. Exactly. So, ignoring that part, map left. Let's come to binary search part.
Guys, can you apply binary search here?
Is the array sorted? Array is not sorted. So, tell me guys one thing. Even if we sort the array,
even if we sort the array, will it change our answer? Will it affect our answer? No.
So, first there is that we sort this array. So, when we sort this array becomes one, one, two.
## [38:00]
So, we have one, one, two. Then, five, double, six. Five, double, six. Seven, eight, nine.
Seven, eight and nine. But here, we get this array. Okay. Now, guys, if I ask you,
count how many elements are less than equal to three? How many elements are less than equal to three?
Now, can you use binary search to answer this query in a quicker fashion?
Yes. Even perfect. You said it here. If we just find the last occurrence of three,
if we just find the last occurrence of three, I think we can get the answer from there. Yes.
## [38:30]
But what if three is not there in this array? What if three is not there in this array?
Correct. Correct. We are less than three while I lost the currency. Yes. Okay. Guys, think in this way.
Should this one be counted? If query is three. Should this one be counted? Yes.
Should this one be counted? Yes. Should this one be counted? Yes. Should this five be counted? No.
## [39:00]
You shouldn't count this five. Don't count this five. Don't count this six. Don't count this seven.
Don't count eight. Don't count nine. Right? So, that means we need to count all elements,
which were less than equal to x, which were less than equal to x. Yes. Can we find the last occurrence,
last occurrence of x, last occurrence such that the value is less than equal to x? Yes or no? Can we find
## [39:30]
the last occurrence when the element is less than equal to x? So, for example, here, the last occurrence guy
would be this 2. So, this is index 0, index 1, index 2, 3, 4, 5, 6, 7, 8. Yes. So, this will give us
index 2. This index 2 means we have to count all elements till index 2. Right? In that case, what
will be our answer? Will the answer be this 2 or will it be the plus 1 of this? The plus 1 of this. Right?
The plus 1 of this. Great. So, now the question becomes how we can find the last occurrence of the
## [40:00]
element less than equal to x, less than equal to x. Okay? Let's see how we can find that. Let's see how
we can find that. Okay. So, let's start binary search from here. Or maybe let's do a simpler thing
first. If you get a sequence like this, that you have a lot of truths in the beginning and then you
have lot of faults at the end. Can you find the last index? Can you find the last index where the
element is true? Where the element is true? Yes. Can you apply binary search here to find this last
## [40:30]
true? To find this last true? Think upon this. Can you find the index of the last true using binary search?
Yes. But we know that binary search only works on when the data is sorted. Okay. Now guys think,
is this data sorted? Is this data sorted? Yes. We can assume this true as 1 and this false as u.
So, is this data sorted? Yes, it is sorted. That means we can apply binary search. Okay. Now,
## [41:00]
how do you apply binary search here? So, L will be initially here. R will be here. Right? Let's
suppose mid comes out to be here. Mid lands at false. So, if this is false, we know that the elements ahead
of it will also be false. Yes, it will also be false. So, in which side we should search? On the left hand side,
on the left hand side. So, search here. Again, you find mid, let's say mid land somewhere here.
So, you see, it is true. So, you store this in your answer. So, this is one of the possible answers.
We need a better answer. We wanted the last occurrence of true. So, now where to search?
## [41:30]
Search in the right hand side. So, you will move this L pointer
in the right hand side. And we can continue doing this until the search is completed.
Yes. Does this make sense to everyone? We start with L equal to 0. R equal to N minus 1.
While L is less than equal to R. Right? We find mid equal to L plus R divided by 2.
Correct? What do we check here? We check if A of mid, if this thing is true,
if this thing is true, that means it is one of the possible answers. Let's take answer as mid.
## [42:00]
Initially make answer as minus 1. If not found, somehow, we update answer as mid. Okay?
After this, we update this in the answer. Now, where we should search?
Where we should search after this? We should search in the right hand side.
That means update L equal to mid plus 1. If it is false, if it is false, that means
the rest of the guys will also be false. So, search in the left hand side. That means update
R equal to mid minus 1. Yes. Is this code clear to everyone? That if we are given a sequence like
## [42:30]
this, we can easily find the occurrence of the last true, occurrence of the last true. Yes or no?
Yes. Okay. Now, guys, coming back to here, we wanted to count this, we wanted to count this,
we wanted to count this, right? So, if the condition was true here, we should move towards
the right side, otherwise move to the left hand side. So, what I should change in my code?
What we should change in this code? You just have to change one single condition.
## [43:00]
You will say, if this middle element, so now what is the definition of true? What is the definition of true?
Definition is, the element is less than equal to x, less than equal to x, right? So, we will say,
if the middle element is less than equal to x, you update answer as mid and search on the right
hand side, otherwise you go on the left hand side. That's it. You just change this single condition.
## [43:30]
Is everyone clear with this? That how we are able to find the last occurrence of element less than
equal to x? Yes, we have just changed this single condition, right? And guys, at the end,
at the end, what will be the final count? So, if index comes out to be two, then the answer is three.
Answer is index plus one, right? Answer is index plus one. So, we return answer plus one as the result.
This was count elements less than equal to x. Yes? Yes, Vishak. Now guys tell me, if the desired element,
## [44:00]
if there is no valid index. So, for example, okay. So, let's just see what will happen, right?
Guys, if x is five, then what is the last index less than equal to five? This will be counted, counted,
counted, counted, not counted, not counted. This will come out to be three. So, three plus one,
four is the correct answer. This works. Perfect. What if x is 20? So, it is less than equal to 20.
## [44:30]
Yes, yes, yes, yes, yes, yes, yes, yes. So, index will come out to be eight. Eight plus one will be
nine. Yes, that is also correct. That is also correct. What if the x was, let's say, zero? Now,
we have to count all elements less than equal to zero, right? Now, everything will come in the false
category. Everything will come in the false category. Correct? And answer will never be changed.
Answer will always remain minus one only. It is, will always come here. So, if answer comes minus one,
that means none of the things should be counted. None of them should be counted, right? So, we will
## [45:00]
just do, by default, a plus one happens here. So, minus one plus one becomes zero. So, that is perfect.
That's exactly what we want. That's exactly what we want. Yes? So, I think this code handles
everything very nicely. This handles everything very nicely.
So, I think this code works perfectly fine when we are able to find one, two, right?
## [45:30]
So, this all this will be counted. Index will come out to be two. We do a plus one to that. Amazing.
So, I think this code works perfectly fine when we are able to find one, two, right?
Right? So, this all this will be counted. Index will come out to be two. We do a plus one to that. Amazing.
If x was five, last element will come out to be this. Index three plus one, four, say, 20. So,
everyone is smaller. So, index will come out to be eight. You do a plus one. Answer becomes nine.
## [46:00]
That is perfect, right? But what if x was zero? In case of x is zero, others would be zero as well.
Because there is no element less than equal to zero. So, everyone will come in the false category.
We will come in the false category. And the answer, the index that binary search will give you will be
minus one. Yes? Because this never changes. This never changes. We always come in this condition.
It is false, false, false. So, maybe here. Everyone is bigger, bigger, bigger.
So, this answer remains minus one till the very last. When we do plus one, it automatically becomes zero.
## [46:30]
Thank you.
## [47:00]
Thank you.
## [47:30]
Thank you.
Thank you.
Thank you.
Thank you.
Does this make sense to be?
So, the binary search will give us the index of the element less than or equal to 3, the
## [48:00]
last index search that.
So, it will be 2 in this case.
Index will be 2.
So, if index is 2, that means we have to count all elements still index 2.
Right?
So, just do a plus 1 of it and this will be 3.
Because everyone should be counted.
Is this now played everyone?
Yes?
Great.
All right.
So, now I will just give a quick recap.
So, problem said here, we were given an array and some queries.
Right?
And every query will contain x.
What is x?
x will be a number and for every query we have to count how many elements will be less than
equal to x.
So, if we normally apply linear search here.
That will lead to TLE.
That will lead to TLE.
A better way could be that we sort this array before answering any query.
## [48:30]
First, let's sort this array.
Now, the array is sorted.
Now, the array is sorted.
Now, the array is sorted.
Now, the array is sorted.
Now, the array is sorted.
Now, the array is sorted.
Now, the array is sorted.
Now, the array is sorted.
Now, the array is sorted.
Now, the array is sorted.
Now, the array is sorted.
Now, the array is sorted.
Now, the array is sorted.
Now, the array is sorted.
Now, the array is sorted.
Now, the array is sorted.
Now, the array is sorted.
So, the array is sorted.
Now, the array is sorted.
Now, the array is sorted.
Now, the array is sorted.
Now, the array is sorted.
Can we quickly count how many elements are less than equal to 3 using binary search here?
What can we do here?
What can we do here?
What can we do here?
## [49:00]
x3 is x3.
So, can you find the elements less than equal to 3 using binary search?
What can we do here?
Yes.
How can we do here?
If you are just able to find the last occurrence of the element that is less than equal to 3.
cool two three.
## [49:30]
Thank you.
## [50:00]
Thank you.
## [50:30]
Thank you.
## [51:00]
Thank you.
## [51:30]
Thank you.
Thank you.
## [52:00]
Thank you.
Thank you.
Thank you.
## [52:30]
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
## [53:00]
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
## [53:30]
Thank you.
## [54:00]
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
## [54:30]
Thank you.
Thank you.
If we are able to find this index somehow, then can we find the answer?
Yes, we can easily find that.
Agar index 2 aata hai, that means everyone till index 2 should be counted.
Isko count karo, isko bhi count.
## [55:00]
Thank you.
## [55:30]
Thank you.
## [56:00]
Thank you.
## [56:30]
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
## [57:00]
Thank you.
## [57:30]
Thank you.
## [58:00]
Thank you.
## [58:30]
Thank you.
## [59:00]
Thank you.
## [59:30]
Thank you.
