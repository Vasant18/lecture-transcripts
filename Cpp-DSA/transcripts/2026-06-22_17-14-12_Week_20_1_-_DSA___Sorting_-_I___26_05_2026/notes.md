# Week 20.1 - DSA | Sorting - I | 26/05/2026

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
Thank you.
## [02:30]
Thank you.
## [03:00]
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
## [03:30]
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
becomes more organized, data becomes more organized after we sort the data.
Yes.
So we can say data analysis becomes easier.
What else we can say?
If I want to search something, searching also becomes fast.
Searching also becomes fast.
## [04:00]
Let's say if I give you some random words, let's say if I give you here,
apple, orange, banana,
grape, beer, wine, vodka, right?
There can be a lot of things.
So currently, is this data sorted?
First of all, tell me this.
Is this data sorted right now?
No, it doesn't seem like, it doesn't seem to be sorted, right?
## [04:30]
So if I ask you that you have to search something in this array.
If you have to search some word in this array, then you have to start from the first
and compare each word one by one.
Let's say I want to search here in this array, mango exists or not?
Search mango.
So what do we do?
Because you know, data is not sorted.
Then you have to go to each element one by one and compare.
It is not mango.
Is it mango?
No, no, no, no, no, no, no.
Right?
Those data is not sorted.
It is not organized.
But if we sort this data, if we sort this data.
Let's say after sorting, what do we get?
We get apple at the first place.
## [05:00]
Then it should be this banana.
Then it should be this beer.
Then what do we have?
Then we should have Coke.
One should come at the last.
Right?
Now, because we have sorted this data.
Guys, if the data is sorted and we are searching for a value, we are searching for a value.
How we can optimize the search?
How we can optimize the search?
## [05:30]
What we can use here?
What we can use here?
Yes.
Perfect.
Because now data is sorted, we can use binary search.
We can use binary search.
What about binary search?
That?
Let's say I go to the middle element.
I am looking for mango.
So mango should appear after Coke if it is present.
So I can say this part is of no use.
Directly search in this part.
Again, competitively and search will be super fast as compared to this normal linear search.
Right?
So are these points making sense to everyone?
Like what are the benefits of sorting data?
It becomes more organized.
Yes.
And then data becomes easier.
Searching also becomes fast.
These are the main three points which you have to remember that how sorting is helping us.
## [06:00]
How sorting is helping us.
Right?
Okay.
Now let's start with a real world problem.
Everyone would have Gmail app in their phone.
If you are using Google, right?
Gmail app, everyone would be having.
Let's say I have logged into Gmail with two accounts.
In that app, let's say I have two accounts.
One is dhruv.personal@gmail.com.
These are not my email IDs.
They are just for example.
Right?
And once when we have dhruv.work@gmail.com.
Okay?
So in this email, let's say I have received some mails.
Let's say I received one mail at maybe.
## [06:30]
So I will write the timestamps.
I will write the timestamps in 24R format.
Okay?
24R format.
When I received those mails.
So in this first email, let's say I received mails.
At let's say one at 22:15.
One let's say at 21:10.
One let's say at 15:30.
One at let's say 12:10.
One at let's say 909:15.
Let's say I have these timestamps.
So I have received mails at this 10:15 pm, 9:10 pm, 3:30 pm, 12:10 pm, 9:15 am.
## [07:00]
Right?
This is 24R format.
And this work email also have some emails that I received.
Let's say now here we have 23:15, then say we have 22:19.
Maybe we have these three emails at 10:30.
Okay?
And along with these timestamps, we will have some content for sure.
It will have some content as well.
Okay?
Now there is a feature in the Gmail app itself that I can look at the combined inbox.
So if I click on this email, I can look at the inbox of this email, what all mails I received.
## [07:30]
If I click on this email, I can look at all mails I received for this particular email.
There is one more option of all inboxes.
Guys, do you have any idea what this all inboxes will do?
So let me put it in blue, let me put it in delete.
So if I click on this all inboxes or the feature, if I click on this all inboxes feature,
what would happen?
Google will kind of merge these two, these two inboxes and tell me.
This will give me one combined list.
The latest mail you received was at this 11:50.
## [08:00]
Right?
Then after that, you received one at 22:19.
They both are from this particular work email.
Then we will have these main data.
And then 10:30 would be somewhere.
Right?
Is everyone getting the idea?
That if I click on this email, I will look at all mails received in this one.
All mails received in this one.
When I click on all inboxes, I will kind of look at this data.
Look at this data in a merge fashion, in a merge fashion.
## [08:30]
Looks fine.
It combines both inboxes.
Okay.
Let's if we look at it from a simpler level.
Can we say that we had one list of data, which was sorted.
This list, let's, is this sorted first of all, is this sorted?
Similarly, is this sorted?
Is the combined list also sorted?
Yes.
So, it essentially becomes a problem that we are given two lists.
Let's simplify the problem statement.
Let's say we are given an array A.
Array A is sorted.
Let's say array A is 1, 7, 10, 15, 19, 21.
## [09:00]
Okay.
And we have one more array B.
This is also sorted.
This is also sorted.
Let's change some elements from here.
Let's say we have 3 here, 5 here, 6 here, 29 here, 37, 50.
Okay.
Now, we have two sorted lists with us.
And we want a resultant, a C array, which is also sorted.
But this is all sorted and it should be formed using the elements of these two arrays.
So, if we combine these two arrays, the sorted data would be something like 1, 3, 5, 6, 7,
10, 15, 19, 21, 29, 37, 50.
## [09:30]
Right?
So, we have one sorted list, second sorted list, and we want to combine this data into a bigger list
and that should also be sorted.
That should also be sorted.
Okay.
So, guys, what can be the first approach to solve this kind of problem?
What can be the first approach to solve this kind of problem?
Loop, okay?
Yes, let's start with brute force.
2.3 is an optimized version, that is perfect.
But let's see if you see this problem for the very first time.
What can come to your mind?
Yes, or a perfect?
Can I say?
Acha, first approach can be, first approach can be?
## [10:00]
Let's say you have array A with you, you have array B with you.
So, in the C array, you put all elements of A, let's say it is somewhat A1, A2, A3, A4.
You put A1, A2, A3, A4 here.
And let's say you have some elements here, B1, B2, B3, B4, B5.
So, you put here B1, B2, B3, B4, B5.
And then you call the inbuilt sort function.
Let's say you call the inbuilt sort function.
So, sort C.
So, this sort function can change depending on the language.
So, if you need to see, you will write something like sort, C dot begin,
## [10:30]
C dot end.
If you are using Java, this will be arrays dot sort.
C using Python, it can be just sort function, right?
And so on.
They will do the same thing.
They will sort this data.
So, once you apply sort, this list will get sorted.
This list will get sorted.
Okay?
Okay.
Guys, if we do this approach.
If we do this approach, that put all elements of A here.
Put all elements of B here.
And then call the inbuilt sort method.
How much time this code will take?
How much time this code will take?
Yes.
Perfect.
This will be taking N log N time, right?
This code will be taking how much time?
## [11:00]
This will be taking N log N time.
Yes, N plus log N is perfect, right?
So, I can write this code over for this as well.
Let's say, I create a CI.
I loop over AR, let's say, for X in A.
So, C dot, let's say, push back X.
I have put it all elements of A and C.
Similarly, do for B as well.
Do for B as well.
Put all elements of B also in C.
Done.
Now, C has all elements.
You call the inbuilt sort method.
## [11:30]
And then you can finally print or return C whatever is required.
Right?
So, if you look at this code, you can say,
this part will take how much time?
It will take order of N time.
Overall, this loop runs for N time.
Let's say the size of array B is M.
This loop will take how much time?
This will take order M time.
The size of B is M.
Now, if we sort this data.
If we sort this data.
We know if the array size was N.
That would have taken N log N time.
But this time, size of the array is what?
Size of array is N plus M.
So, this will take order N plus M into log N plus M.
## [12:00]
Everyone is getting this idea.
Whatever size into log of that.
And then you print C.
This will be, how much?
This will be again.
Order N plus M.
So, if you combine all of these terms.
Now, you want to find the overall time complexity.
So, you can see the most dominant term
and the whole part is this one.
This will be your TC.
TC would be, how much?
It would be order of N plus M into log N plus M.
This will be your task.
Everyone is getting this idea.
What is the correct time complexity for this approach?
## [12:30]
Yes?
Okay.
Now, my question to you is, can you solve it in a better way?
Can you optimize this part?
So, we can say this approach would have worked
even if the data was not sorted.
Even if this data was in some random order.
This data was in some random order.
And we have applied this approach.
This would have still worked.
We have not used the fact anywhere that the given
arrays were also sorted.
Okay.
Can that fact help us optimize this problem?
Yes.
Now, why tell me?
Because these two arrays were sorted,
can we get the final sorted array in a faster way?
In a faster way?
## [13:00]
Yes.
Perfect.
Now, we can use two pointers here.
We can use two pointers here.
What can we say?
We know, the minimum of all these elements is where?
It is at the beginning, right?
The minimum of all these elements is where?
At here, at this point.
Okay.
Great.
So, can I say?
In my answer array, in the C array,
the first element will be what?
Which element?
The minimum of these two guys?
The minimum of these two guys?
Yes.
If the minimum is one.
So, in the sorted array,
we should have one at the first place.
So, I will put one here.
I will put one here and move this pointer for you.
## [13:30]
Correct.
Okay.
Now, compare this three with seven.
Which one is smaller?
This three is smaller.
So, three will come here.
Three will come here and we will move.
And we move this red pointer forward.
Now, again, compare this five and seven.
Five is smaller.
So, five will come here.
Five will come here and move this pointer forward.
Now, compare this six and seven.
Out of these two, six is smaller.
So, six will come here.
And move this pointer forward.
Now, out of seven and twenty-nine.
## [14:00]
Seven is smaller.
So, we move seven forward.
Take seven and move it forward.
Great.
Now, compare 10 and twenty-nine.
Ten is smaller.
Take ten and move that pointer forward.
Out of these two, smaller one is fifteen.
Take that.
Move it forward.
Now, again, compare.
We have nineteen.
We have twenty-nine.
Smaller is nineteen.
We take nineteen.
And move that forward.
Now, we have twenty-one here.
Twenty-one here.
Twenty-one is smaller.
Take twenty-one.
And move that forward.
Okay.
Now, guys, this blue pointer is at the end.
## [14:30]
Now, we have nothing to compare with the first element of B.
So, what we can say?
Only this part is remaining.
It is already sorted.
So, just take it as it is.
Just take it as it is.
So, take twenty-nine.
Do plus plus.
Take thirty-seven.
Do plus plus.
Take fifty.
Do plus plus.
Yes?
Is everyone getting the idea?
That how we have sorted these two arrays in one big one?
Without actually calling the inbuilt sorting function?
Yes?
Okay.
So, if I ask we are going to write the code for this.
So, how do we start writing the code for this?
## [15:00]
We can stitch up.
At the beginning.
At the beginning.
Let's say we are writing a code.
Merge to sorted arrays.
Right?
Okay.
We will receive two arrays.
A and B here.
And we want to return an array C which is also sorted.
The bigger one combined one of these two.
So, we will create one C as an empty array.
Right?
Okay.
Let's create two pointers.
One for A, one for B.
So, I can say.
A will be at zero in the beginning.
J will also be at zero at the beginning.
Both of them are at zero zero.
Zero index.
Now, we can write a while loop.
While both of them exist.
## [15:30]
So, I also define N and M.
So, N is what?
A dot size.
And M is what?
B dot size.
So, I can write while I is less than N.
And J is less than M.
While both these pointers exist.
While both of them have a valid element in the array.
We can say.
We can compare now.
So, we can compare A of I with B of J.
We can say.
If A of I is less than equal to B of J.
Guys.
In this case.
What we should do.
If A of I is smaller.
If the upper element is smaller.
Or equal.
What we can do.
We can say.
## [16:00]
So, you can just put A of I.
C dot pushback.
A of I.
And you can move I forward.
You can move I forward.
Otherwise.
If B of J is smaller.
In that case.
You can do.
C dot pushback.
V of J.
And you can move J forward.
You can move J forward.
Right.
Is this code.
Making sense to everyone.
Like what we are doing.
In this part.
Yes.
Great.
Now.
Guys.
Is this code complete.
Or some part is left.
Is this code complete.
What do you think.
It is not completed.
## [16:30]
So, if we die in this code.
What will happen.
So, first we will take 1.
Move this forward.
Then take 3.
Move this forward.
Take 5.
Move forward.
Take 6.
Move forward.
Take 7.
Move forward.
Take 10.
Move forward.
Take 15.
Move forward.
Take 19.
Move forward.
Take 21.
Move forward.
And it ends.
And it ends.
Right.
Now.
We will come out of this loop.
Because.
I has reached the end.
But J is still somewhere in the array.
Yes.
So, now we need to copy this entire array.
This remaining array.
And put it here into the C.
So, what we can write it.
We can write a loop here.
So, just for J.
While J is less than M.
## [17:00]
Now, only J is remaining.
So, we can just do this.
We can just do this.
Guys, now is this code complete?
Is this code complete now?
What do you think?
No?
What is missing?
What is missing?
Correct.
We need a same loop.
We need a similar loop for I as well.
Because it is possible that if this could have been A.
And this could have been B.
In that case, I would have not reached the end.
Yes.
So, just put a similar loop for I as well.
So, just write the same loop for I as well.
## [17:30]
So, you don't know that which array might remain at the end.
That's it.
And at the end, at the end, you can return C from.
Return C from.
Okay.
Is this code clear to everyone?
What we are trying to do here?
Yes.
Okay.
Now, let's analyze the time complexity for this code.
Okay.
So, guys, what will be the time complexity of this code?
## [18:00]
Yes.
Perfect.
This would be order N plus M.
This would be order N plus M.
Does everyone understand that why it will be N plus M?
You can clearly see.
Let's say you have two pointers here.
I here, J here, right?
At one step, one of them is moving forward.
Let's say I moves forward.
Then J moves forward.
Then J moves forward.
J moves forward.
Then I move forward.
It keeps on moving forward, right?
It stops.
Then J moves forward.
So, if you see, I will move forward N times.
J will move forward M times.
Yes, this would be N plus M.
This would be N plus M in terms of time complexity.
## [18:30]
In terms of time complexity.
Is it clear to everyone?
Any questions?
Any doubts here?
Faru is asking, sir, what if we have duplicates in the eye?
So, let's say even if they were duplicates, let's say, let's take an example.
Let's say A is
1, 1, 2.
Okay.
And B was, let's say, 2, 2, 3.
Okay.
Now, the final outcome, final result of these two should be what?
Let's try to write on here as well.
Let's see if I quote hundreds of duplicates or not.
## [19:00]
So, we are on this part, we are on this part.
Out of these two, is A of I smaller?
Yes.
So, take one.
Take one and move forward.
So, we move forward.
Again, we compare this one with this two.
One is smaller.
So, take this one.
Let's add some more elements.
Let's add another 5 and 7 as well.
Okay.
We have moved this forward.
Again, now, we have two here and two here as well.
Now, sort of, at both places, we have two.
We should pick which two.
The B is one or A is one.
Or we can take any.
## [19:30]
What do you think?
We can take any.
You can choose any one of them, right?
Not a problem.
So, what I have done in my quote, if they both are equal, I have taken A of I.
So, I have taken the first one.
You can write this as less than also.
In that case, this will work.
Both are fine.
Okay.
So, I have written that if both are equal, take from the first one.
So, I will take this two and move this forward.
Perfect.
Again, two here, five here.
Take the smaller guy, and move forward.
Again, take the smaller guy and move forward.
## [20:00]
So, one is here.
This one is here, right?
Okay.
Now, again, three smaller, take three.
And move this forward.
Done.
Now, only A is remaining.
So, take.
We will come out of this loop.
Copy this entire part as it is.
So, we will take five and seven.
I hope this makes sense.
Take five, move forward.
Take seven, move forward.
So, it handles duplicates also very nicely.
Yes, but sir.
Yes.
So, it is the prerequisite of that thing.
## [20:30]
Okay.
So, this is how we can merge two solid arrays in N plus M times.
So, can we say the Gmail feature, all inboxes feature will work in a similar fashion.
That we can keep two pointers here.
What will come at the first?
The max of these two.
Because we will look emails in the descending order of we have received them.
The latest emails would come at the top, right?
Take this.
So, we can maintain again two pointers here.
One pointer here.
Starts from here.
Bigger one is this.
Take this and move it forward.
Again, bigger one is this.
Take it and move forward.
Now, bigger one is this and so on, right?
## [21:00]
We can apply a similar approach to get this data asset.
Get this data asset.
Yes, looks good.
Great.
So, we have discussed the importance of sorting, right?
We have discussed the real problem also where we can use this kind of problem.
Merge two sorted arrays, right?
Okay.
Now, we have seen that inbuilt sort function.
These inbuilt sort function takes n log in time.
This inbuilt sort function takes n log in time.
Yes.
But the algorithms we have discussed till now.
I think in one of the lectures, if I open.
## [21:30]
The class notes from sorting and setting basics.
If I open the notes.
I think we have done insertion sort.
Is this already done, right?
We have done.
This is going to get replaced.
So, I will just write it.
So, we have done algorithms like insertion sort.
We have done selection sort.
We have done bubble sort.
Guys, do you remember these algorithms?
They were used to sort a given array.
So, if you remember, all these algorithms took how much time?
## [22:00]
All of these algorithms took order of n squared time.
Order of n squared time.
Yes.
So, we decided inbuilt sort function.
The inbuilt sort function.
That takes n log in time.
So, that is much better than these.
That is much better than these.
But have you ever thought that how this inbuilt sort function would have been implemented?
That how we are able to reduce our sort function to n log in.
Yes.
Today, we will learn about that.
Today, we will learn about merge sort.
## [22:30]
Today, we will learn about merge sort.
Which is a sorting algorithm, right?
Which takes n log in time.
Which takes n log in time.
There are two more algorithms.
One is quick sort.
One is heap sort.
Okay.
So, we will look at quick sort in the next lecture.
We will do heap sort.
When we learn about heaps.
All of them takes n log in time in most of the cases.
Today's focus would be to learn about merge sort.
Today's focus would be to learn about the merge sort.
Okay.
Let's start with merge sort now.
Let's start with merge sort.
Okay.
So, what does merge sort says?
## [23:00]
So, I will write an array.
Let's say I have an array here.
So, 10, 6, 3.
Let's make it 5.
Okay.
Let's say we have 8 here.
2 here.
6 here.
9 here.
Okay.
So, we have an array of size 8.
So, we will write a function.
Let's say we write a function.
Whose task is to sort an array.
From L to R.
Now, what is this L to R?
I will say initially I need to sort the array from 0 till last.
This is my primary goal.
That we have to sort the array from index 0 till the last index.
We have to sort this complete array.
## [23:30]
So, idea is.
What we can say.
What we can say.
We can ask recursion.
We can ask recursion.
To sort, let's say, the first half.
So, we want to sort the complete array.
Our goal is to sort the complete array.
So, first do one thing.
We will say.
Divide the array into two equal halves.
Divide the array into two equal halves.
So, in this case the array is of size 8.
So, in one half there will be how many elements.
There will be four elements.
So, I will say I have this bigger array.
So, you divide this array into two equal halves.
## [24:00]
So, first array will look something like this.
This is the first array.
Second array would look something like this.
8, 2, 6, 9.
So, it's the first step here to everyone.
That we have an array of size n.
We divided the array into two equal halves.
Right?
Right.
So, we divided the array into two equal halves.
So, can I call the same function recursively?
So, what I have said is.
I have function f.
## [24:30]
Whose task is to sort the array from l to r.
So, what I can say.
What I can say.
First of all.
Divide into two equal halves.
So, I find the mid.
So, mid will be l plus r by 2.
This is the mid.
I will say.
You sort the array.
You sort the first half.
So, l to mid.
Sort from l to mid.
So, will this call work guys?
Will this all work?
What do you think?
Will this call work?
Yes, this will work.
Why?
Because it is recursion.
It is a smaller input.
We have to have a leap of faith.
That this code will work.
This code will work.
Because we are sending a smaller input.
So, we will say.
Sort the first half.
## [25:00]
We will say.
Sort the second half.
Mid plus 1 to r.
We will say.
Sort first half.
Sort second half.
We have to test recursion.
That it will do its job properly.
For smaller inputs.
So, if I tell you.
If this array is now sorted.
So, upon sorting.
Upon sorting.
This array will look like what?
This first half.
This will become.
3, 5.
6 and 10.
Now, this array is sorted.
Great.
Again.
We have called the function.
For this half as well.
So, what this array will become.
If we sort that.
This will become.
## [25:30]
2, 6, 8, 9.
Yes.
Because we have called recursion.
For this first half.
It is now sorted.
We have called recursion.
For this second half.
It is also now sorted.
Now, yes.
Has it become the same problem.
Has it become the same problem.
That we have.
2 sorted array with us.
We have 2 sorted array with us.
And you need.
To merge them into a bigger one.
Merge them into a bigger one.
So, again.
Can you apply that two pointer approach.
Again.
Can you apply that two pointer approach.
To merge these two sorted arrays.
Yes.
So, if you apply that approach.
We can say.
You have to move this pointer forward.
## [26:00]
Then 3.
Move this pointer forward.
Then take 5.
Move this pointer forward.
Take 6.
Take 6 from here.
Take 8.
Take 9.
Take 10.
And finally the array is sorted.
And the array is sorted.
Yes.
So, after we have sorted.
So, we will say.
Sort first half.
Sort second half.
And last step is that.
You just merge.
Left and right part.
So, you say.
You have to merge this array.
First part is from L to mid.
Second is from.
Mid plus 1 to 1.
So, just send LR.
## [26:30]
This you can calculate.
Mid again.
In that merge function.
So, once you divide into equal halves.
After that you are saying.
Sort the.
Two halves.
Recursively.
Then last step is.
Merge these two sorted halves.
This is how this algorithm will work.
Is everyone getting some idea that.
What we are trying to do here.
What we are trying to do here.
Yes or no.
## [27:00]
Yes.
All right.
That's good.
That's good.
So, let's see.
So, if you look at this code.
This code is written in the recursive fashion.
But there is no base case.
But there is no base case.
Is what base case should come here.
When should we stop the recursion?
Any ideas on when we can stop the recursion here?
Yes.
Can we say.
If we have only one single element in the array.
We can say when L and R becomes equal.
When L and R becomes equal.
Just return.
That part is already sorted.
That part is already sorted.
Okay.
Thicken.
## [27:30]
So, now let's write it properly.
Let's write this code properly.
Let's see what will happen.
Let's see what will happen.
I will try if I can.
Let's see.
That would be great.
If we can try on it here.
So, let's say we have an array.
Let's create an array here.
One, two, three, four, five.
Let's just try on this part first.
Let's see if I are able to visualize it or not.
If not, we will not waste that time here.
## [28:00]
I think we cannot visualize this vector.
Can we visualize an array?
Let's see.
I can visualize the arrays.
So, we'll use normal arrays instead of vectors.
This will give us a brief amount of idea.
That how we are trying to sort the array.
Okay.
Let's take this example.
Let's say we have the same example with us.
This part.
Okay.
Okay.
So, in this we have eight elements.
In this we have eight elements.
All right.
So, I'll say.
I'll write my merge sort function.
## [28:30]
I'll write my merge sort function.
I'll say.
We have to sort this array.
This array starts from index u.
And the array ends at index 7.
Yes.
We need to sort this entire region.
And once the array is sorted.
We'll print that.
We will just print that array.
So, I'll say n is eight in this case.
n i plus plus.
So, I'll merge sort from zero to n minus one.
We'll just print.
Okay.
So, is everyone fine till here?
This is our input.
This array is our input.
Right.
I'll call the merge sort function that I need to sort the array.
## [29:00]
Starting from index zero.
Till index n minus one.
I need to sort the entire array.
Once it gets sorted, I'll print that.
I'll print it.
Everyone fine till here?
Yes or no?
Yes.
Okay.
Cool.
Now, let's write the merge sort function.
Let's write the merge sort function.
We'll receive an array here.
Okay.
Okay.
We'll also maintain l and r that which region we are trying to sort.
Now, our goal is that we'll divide this array into two equal halves.
So, what we'll do?
## [29:30]
We'll calculate mid and middle element.
Mid will be what?
l plus r divided by 2.
Now, we'll see.
Sort the first half.
Sort the first half.
Call the merge sort method.
A from l to mid.
This is your first half.
And then you say, sort the second half.
Sort the second half.
You say merge sort.
So, the first half and end it at mid.
So, you can think of it like this.
Let's say we have some lr here.
## [30:00]
l is here.
R is here.
So, calculate mid first of all, mid is l plus r by 2, mid.
So, we can say this is our first half.
This is our first half.
And this is our second half.
Second half starts from mid plus 1.
Second half starts from mid plus 1.
And goes till r.
Once these two arrays are individually sorted,
we can just call the merge function that we need to merge
these two sorted halves into this bigger one.
So, I'll say merge l and r.
Merge l and r.
Okay.
And when to stop the recursion?
We can say when only one element is remaining,
## [30:30]
we cannot divide into two equal halves.
So, if l is equal to r,
that part is already sorted.
So, just return.
Size one array is already sorted.
Okay.
Yes, everyone find it here.
We just need to write one more function.
But it's the high level idea.
Bring sense to everyone.
Yes or no?
Yes.
Great.
Okay.
Now, let's write the merge function.
This is the challenging part in this problem.
Rest of the part is easy.
Okay.
So, void merge.
So, we'll just say we have an array here.
## [31:00]
We have l here.
We have r here.
Okay.
Great.
Okay.
First, can we say we have,
we'll be having two sorted arrays here.
So, first half would be from l till mid.
Second half would be from mid plus 1 to r.
Yes.
Okay.
So, first of all, let's find the middle element.
Mid will be l plus r divided by two.
Done.
This part is done.
Okay.
Now, in merge two sorted arrays, what we did, we said.
## [31:30]
Let's look at the code.
We did something like this.
Keep pointers at the beginning of these two arrays.
Right?
Okay.
So, we can say our i pointer will be at l.
Because this is the beginning of the first half.
And our j pointer will be at the beginning of the second half.
That is mid plus 1.
Right?
We have kept these two pointers at the beginning of both of them.
So, you can think of it like this.
Right?
Once this part is sorted.
Right?
So, I'll just copy this part.
We have 3, 5, 6, 10.
## [32:00]
I'll write it over.
We have 3, 5, 6, 10.
And we have 2, 6, 8, 9.
Right?
This is our array.
The same array.
Right?
We'll see.
Our i pointer will be here.
This is our first half.
And our j pointer is at this location.
At this location.
Because these two half are sorted.
We'll see l pointer is here.
## [32:30]
Sorry, i is here.
j is here.
Okay.
Now, we'll write.
While both of them, while both of the arrays exist.
So, we can say while i is less than equal to this middle.
This first half exists.
And this j is less than equal to r.
This second half also exists.
Okay?
Now, out of these two.
Which element we'll pick?
So, I'll create a vector here.
I'll put the data in this vector.
So, out of a of i.
So, this time we have the same array a.
But two different locations.
So, we'll say if a of i is less than equal to a of j.
## [33:00]
In that case, we should pick which one?
We should pick a of i.
So, temp dot pushback a of i and do i plus plus.
Otherwise, you can do temp dot pushback a of j and do j plus plus.
In this case, the smaller one is what it is two.
So, we'll put this two into the temp and we'll move this j forward.
Then we compare this three and six.
Three smaller.
Take three and move this three forward.
## [33:30]
Any way to copy this?
Not sure.
I'll just move it forward.
So, from here.
So, from here it reaches here now.
You compare now five and six.
Smaller one is five.
You take five.
Move this forward.
You have six.
So, you have a tie here.
You can take any one.
We have picked here.
The element of the first guys.
Equal take this.
Move this forward.
Now, six is equal.
So, six is smaller.
Take six.
Move j forward.
Eight is smaller.
Take eight.
Move this forward.
Nine is smaller.
Take nine.
Move this forward.
It ends.
Now, copy the remaining part if something is remaining.
So, we'll say copy the first half it is remaining.
So, while i is less than equal to mid.
## [34:00]
Put this entire thing here.
Similarly, put that as well.
While j is less than equal to r.
Take that part as well.
Take this part as well.
Yes.
Is everyone fine till here?
That how we are applying the same logic?
So, we are applying merge two sorted arrays into a bigger array here.
So, this data will come into a temp in a sorted fashion.
Right?
So, this will be two here.
Then three, five, six, six, eight, nine, and ten.
## [34:30]
Is everyone fine till here?
Any questions?
Any concerns?
I will come to the base condition.
I will come back to that.
But is this part making sense?
Is this merge part making sense?
That what we are doing here?
Yes.
Great.
Now, our actual goal was to sort in the same array itself.
Our actual goal was to put this data into the same array itself.
Right?
But we have did this work in a new array.
That is this temp array.
## [35:00]
I wanted this data now in this original part.
So, I can just copy this data.
2 ko ap yaha dal do.
3 ko yaha dal do.
5 ko yaha par.
6 ko yaha par.
6 ko yaha and so on.
I can just linearly copy this elements one by one.
Right?
Okay.
So, what we can say?
What we can say?
So, we can write a loop.
So, this array is from l to r.
Right?
So, for int i equal to l.
i less than equal to r.
i plus plus.
So, a of i guys.
What a of i should be equal to?
And this temp will always be from index 0.
## [35:30]
Temp will always be from index 0.
Right?
Temp will always be from index 0.
In this part, l and r can change.
l and r can change with time, with calls.
So, at the first spot, what should come?
Let's have a pointer for that.
Let's say we have a pointer for that as well.
This is for the temp array.
This should be temp of ptr.
And we can also do ptr plus plus at every step.
That's how we copy the elements from the temp array to the original array.
To the original array.
## [36:00]
Is this part right everyone?
That how we are copying the elements from the temp array to the original array.
This is just the last part.
Can we just update the reference?
The challenging part is.
So, if I give you a key.
You have now two sorted halves in the same array itself.
Problem is, you cannot merge them directly into the same array.
You will need a temp array for that.
You do this process, then you copy back.
There can be some challenges.
Some data can get lost.
That can cause some problems.
## [36:30]
Are you able to understand till this point?
That what we are doing?
So, this is our complete code of merge sort.
Complete code of merge sort.
Let's look at the dry run for this.
Let's visualize how this code will be working.
At every step.
Let's see.
Okay.
Great.
So, initially we have this array with us.
2, 5, 6, 10, 2, 6, 8, 9.
Perfect.
4 step limit reached.
So, let's reduce the size of this array a little bit.
## [37:00]
Let's try to solve.
Let's say for array of size maybe 4 first.
Let's try to solve for this first.
I'll make this maybe.
This is fine.
3, 5 is fine.
Oh, no, no, no.
We should change this also.
Can cause problems otherwise.
And this time n have taken as 4.
Take it as 4 as well.
So, it said we cannot visualize a lot of steps.
So, I've made this little smaller.
Hoping that we can look at 38 steps.
Okay.
Let's see.
Tell which one we'll go.
Okay.
## [37:30]
So, guys.
What we are saying here.
What we are saying here is.
That in the first call.
In the first call we are sorting from 0 to 3.
The entire array we are trying to sort.
Okay.
Great.
So, first call has been made here.
That we want to sort the entire array from 0 to 3.
Perfect.
What's the approach?
You divide the array into 2 equal halves.
You find mid.
Mid is what?
Mid is 1.
So, our first half is 10, 6.
Second half is 3, 5.
First half is 10, 6.
And second half is 3, 5.
Okay.
Now, we'll make calls for these two individually.
So, now a new call has been made for 0 to 1.
## [38:00]
That means we're trying to focus upon this part.
Trying to focus upon this part.
Perfect.
Again.
We are on this part.
Again, the strategy is same.
You divide this array into 2 equal halves.
So, when you divide this array into 2 equal halves.
What you will get?
You will get a 10 here.
And a 6 here.
Great.
This works.
Now, again you divide into 2 equal halves.
Here, right.
So, now we just have one single element in the array.
So, if there is only one single element in the array.
That is already sorted.
Amazing.
One single element in the array is already sorted.
Amazing.
So, we are stopping here.
## [38:30]
That no need to divide this further.
If you see L is 0, R is 0.
That means we are on this part.
It is already sorted.
No need to change anything.
Just read it down.
Now, we'll call the same thing for this half as well.
From 1 to 1.
Now, this part is also sorted.
Base case.
We come back.
It hits the base case and we come back.
LR equal.
It is sorted.
Now, we'll say this part has been sorted by recursion.
This part has been sorted by recursion.
Next part is that we merge these two sorted arrays.
And put the data in the same spots itself.
## [39:00]
Same spots itself.
Okay.
Now, what we'll say?
What we'll say?
Let's look at the merge function.
Let's look at the merge function.
We are now here.
So, L is at 0.
R is at 6.
Mid will be 0 in this case.
Mid will be 0 in this case.
So, this is the first and the second half.
L to mid and mid plus 1 to R.
Okay.
So, we compare this 10 with the 6.
Out of these two, which one is smaller?
6 is smaller.
So, we put this 6 in the temp array.
Then, this part is completed.
Just take 10 in the temp array.
## [39:30]
And copy this part back into the original array.
So, this becomes 610.
This becomes 610.
Doing the same thing here.
Comparison then.
You put this data back into this array.
Okay.
So, can we say guys.
This first half has been sorted now.
Is everyone fine till this point?
How this first half got sorted?
How this first half got sorted?
Yes.
## [40:00]
Okay.
Great.
So, first half is now sorted.
Similarly.
We have made a call from 0 to 3.
We have to sort the entire array.
So, for that we can say.
First half got sorted.
First half got sorted.
Now, it's time to sort the second half as well.
So, we will call this from.
So, 0 to 3.
Mid is what?
Mid is 1.
So, 0 to 1 is sorted.
Now, we will sort 2 to 3.
Mid plus 1 to R.
We will sort this second half.
In the same fashion.
So, we will say.
We have to sort 3 to 5.
Okay.
Divide again 2 equal halves.
So, this is 3.
This is 5 here.
## [40:30]
Again, they will hit the base cases.
They will hit the base cases.
2, 2.
3, 3.
Done.
So, now we will say.
These two are individually sorted.
These two are individually sorted.
This 3 and 5.
Merge these two sorted arrays into a bigger array.
And put it back into the original spots.
This will give you the same thing only.
This will give you the same thing only.
Quickly look at this.
With the same idea.
You apply two pointers and copy back.
And you come back.
Right?
Now.
Can we say.
These two halves have been sorted individually by recursion.
## [41:00]
Last step is to just merge them.
Last step is to just merge them.
Keep two pointers and that would be good to go.
Let us see.
So, your i is where?
i is at 0.
Mid is at 1.
J will be at this 2.
Mid plus 1.
Keep applying two pointer.
Put it into temp.
Once data is already kept in temp.
Copy back to array A.
So, 3 comes here.
5 comes here.
6 comes here.
10 comes here.
And the data is now sorted.
And we finally return back.
To the main function.
Yes?
## [41:30]
Is everyone getting the idea.
That how this code is working?
That how this code is working?
Yes or no?
Any questions?
Any concerns?
Any doubts?
At this point?
Looks good.
All good?
Great.
So, you might have one concern sir.
That you have mentioned.
Keep it dividing array into two equal halves.
What if the array is of odd size?
Will there be any problem?
Even if the array is of odd size?
What will happen?
Go in the answer.
Just give me a minute.
I will answer the question.
Okay.
## [42:00]
I have to switch the context for that.
Just give me a minute.
So, I am saying that.
I have said divide array into two equal halves.
So, that is only possible if the array is of size even.
Guys, what will happen if we have an array of size that is odd?
Let's say we have here.
10, 3, 6, 8, 2.
In this case, L is 0.
Right?
R is what?
R is 0, 1, 2, 3, 4.
R is 4.
So, when you find mid, mid will be L plus R by 2.
That is 2.
Right?
So, now we are saying our first half is this part.
## [42:30]
From 0 to mid.
And second half is this part.
So, that means if the size is odd.
If the original size is odd, that means the left half will carry one extra element.
But that is not a problem.
It is almost of the same size only.
That is not a problem.
Right?
We can just see.
You sort this part.
Let's run with this.
Print text.
You sort this part.
This part would be what?
3, 6, 10.
Then I say, sort this part.
This part would be 2, 8.
## [43:00]
This part would be 2, 8.
And finally, just merge them.
Just merge them.
This will be now 2, 3, 6, 8, 10.
That's it.
Okay?
So, even if it is of odd size, there is no problem.
This approach will still work as expected.
All right.
Now comes the derivation part.
So, this is merge sort.
Right?
I have claimed that this will work in n log n time.
This will work in n log n time.
But how can we prove that?
How can we say for sure that merge sort takes n log n time?
## [43:30]
How to prove that merge sort takes n log n time?
I would love to ask you guys that if you have studied merge sort earlier, do you guys know
why it takes n log n time?
Can you give me some proof for that?
That why it is n log n?
Let's see your thoughts if you have learned it earlier as well.
Depth of T is log n.
Yes, perfect.
And merge takes n percent.
That's a good.
Good analogy.
Let's start from here that we initially had an array of size n here.
## [44:00]
We initially had an array of size n here.
What we will say?
Divide this array into two equal halves of size n by two.
Let's assume it is even for now.
So that we can prove it easily.
Divide two equal halves.
Sort them.
And then finally merge them.
Right?
Here what will happen?
Again, same thing will happen.
Divide two equal halves.
Divide again into two equal halves.
Size n by four n by four.
Right?
## [44:30]
Same for this as well.
And do some stuff there.
So, looking at the high level.
Let's say my function that is merge sort.
Let's say it takes some T of n time.
Okay.
Now, to sort the array.
What I will say.
First, I need to sort the first half.
That will take how much time?
That will take T of n by two.
To sort the first half.
Again, to sort the second half.
It will take T of n by two.
## [45:00]
This is like sort first half.
Sort second half.
And when they both are individually sorted independently.
The last step would be to merge them.
Last step would be to merge them.
So, merge will take how much time?
Size of the first array plus size of the second array.
That is n.
That is order of n.
So, merge.
Merge by time.
So, can we say we will have a recursive equation.
That time required to sort the array of size n.
That will be twice of time required to sort the array of half sizes.
## [45:30]
Plus order of n to merge them.
Is everyone understanding this recursive equation?
Is everyone understanding this part?
We are trying to find time required to sort the array of size n.
That is same as thing.
Time required to sort the first half.
Plus the second half.
Plus the merging part.
Here is the same level.
Yes or no?
If now we just somehow eliminate this T from here.
## [46:00]
And just put everything in some order n or something like that.
Then we will be able to solve the problem.
Okay.
How to solve further?
How to solve further?
Okay.
So, this is our equation.
This is the equation that we have found by observations.
This is a very important equation.
Now, we need to open this T n by 2.
Can I again break down this T n by 2?
Saying that T n by 2 is nothing but same as that time required.
So, it is time required to sort two arrays of size n by 4 plus order n by 2 to merge them.
## [46:30]
Something like this.
Yes.
We can replace T n by 2 with this stuff.
Just expanding this recursively.
What I can write after this is that T n.
If I remove T n by 2 here.
If I substitute this element.
This will be.
If I put this data here.
This will become 4 into T n by 4.
Okay.
Plus twice of order n by 2.
That is same as saying two times order n means.
## [47:00]
So, two times order n by 2 means.
Two times order n by 2 is same as saying order n.
Yes.
Order n.
Great.
So, plus order n.
Is everyone comfortable with the first step?
That how we went from here to here.
I have replaced T n by 2 with this stuff.
Yes or no?
It is simple maths.
It is pure maths.
It is known as master theorem.
Yes.
Like this.
Are you able to understand the first part?
This equation.
Are you able to understand this first part?
## [47:30]
What is this?
Yes.
Okay.
Now, what I will say is.
Instead of having n by 2.
I will further expand this.
I will use this same formula.
For T n by 2.
So, if you put n by 2 here.
This will become.
Twice of n by 4.
Half of this.
And same as this.
Let's replace it here.
So, T of n will become this stuff.
We can just.
Substituting.
These smaller values.
Okay.
## [48:00]
Now, again.
What I will do is.
I will replace T.
I will again apply this equation on T n by 4.
So, what is T n by 4 guys?
It will be.
T n by 4 would be.
This would be.
Twice of T n by 8.
Twice of T n by 8.
Plus.
Plus.
To merge them.
It will take orders.
N by 4.
The same size.
So, then you do.
We will have sort them.
And then merge them.
So, again.
You put this info here.
So, again.
You replace.
T n by 4.
## [48:30]
With this stuff.
What you will get.
You will get.
T of n.
Equal to.
4 into 2.
Becomes 8.
8 into.
T n by 8.
Okay.
Then.
You do.
4 into.
N by 4.
That is same as saying order n.
Same as saying order n.
So, one more order n terms.
Comes here.
And this part remains the same.
Plus.
Order n.
Plus order n.
Is everyone getting excited.
How I am opening this.
How I am expanding this.
It is simple basic maths.
## [49:00]
Nothing very difficult.
Okay.
Now.
Can we analyze some pattern here.
Can we analyze some pattern here.
So, what is 8 guys.
8 is what.
2 raised to power 3.
It is 2 raised to power 3.
Into.
We are seeing.
This thing.
Into.
T of.
N upon.
2 raised to power 3.
Plus.
## [49:30]
3 times order of n.
That is how this equation.
Is kind of working till now.
2 raised to power 3.
Into.
T upon.
T into.
N upon 2 raised to power 3.
Plus 3 into order of n.
Okay.
So, again guys.
You will.
What you will do.
We will again divide this.
Into two halves.
Because this will be.
What this will be.
2 raised to power 3.
And you can expand this stuff as.
2 into.
T upon.
N upon.
2 raised to power 4.
## [50:00]
Plus.
The same stuff.
That is this.
Order.
N upon.
2 raised to power 3.
Yes.
If you simplify this.
When this gets inside.
It will say.
2 raised to power 4.
2 raised to power 4.
This is T also.
2 raised to power 4.
Plus.
2 raised to power 3.
Into this.
Order of.
So, this will again.
Become order of n.
So, 4 times order of n.
2 raised to power 4.
Okay.
That is how.
T of n.
## [50:30]
Is breaking down.
Don't worry.
If you are not able to understand.
If you will just do this.
On pen and paper.
With yours.
If you do it yourself.
You will understand it properly.
Okay.
But the idea.
Is we are just.
Making this term.
Smother and smaller.
Replacing it with the.
Same equation.
With the same part.
Okay.
Okay.
Now.
The last step here is.
Last step here is.
That this thing.
Can go to which point.
Between n upon.
2 raised to power 4.
And 4 comes here.
2 raised to power 4 comes here.
Okay.
Right.
So, this thing.
So, at most.
How many times.
You can divide n.
With 2 power something.
Log n times.
You can just.
## [51:00]
Keep on doing this.
Log n times.
Right.
So, t of n.
Would become what?
2 raised to power.
So, this.
Can be done.
Log n times.
So, 2 raised to power.
This will become.
Log n.
Because we can do this.
Log n times.
Into.
T.
Upon.
This would become 1 eventually.
At some point of time.
And log n times n would come.
So.
This is same as n.
It is maths.
It is maths.
This is same as n.
Plus.
N log n.
## [51:30]
N plus n log n.
This will become log n.
Don't worry.
If you're not even understand.
You can just.
Remember.
This will take n log n time.
Remember this equation.
But in some time.
Again.
Re-watch the lecture.
And try to figure out.
That.
Why exactly it is.
N log n.
Pretty simple math.
If you just do it yourself.
You will be able to understand.
Is it fine?
How did you get order n.
In this.
Okay.
So, what's it.
In this equation.
You can ask me on this.
So, what I'm saying is.
Time required.
To sort the array.
Same as.
Time required.
To sort the first half.
## [52:00]
Plus time required.
To sort the second half.
Plus order n by.
To merge them.
What we are saying.
So, what we are saying here.
What we are saying here.
Sort first half.
So, this is what.
This is.
If this function takes.
If this function takes.
T of n.
This will take.
T n by 2.
This will take.
T n by 2.
And to merge them.
It will take order.
N by 2.
Plus n by 2.
N plus n by 2.
Discussed to merge.
Solider is.
This is same as order.
This is same as order.
That's how we got the equation.
That T of n.
## [52:30]
Is this.
T of n is this.
All right.
So, this makes sense now.
Sure.
But that's what I would recommend.
That you just.
Try doing this math.
On your own.
You will be able to understand this.
And if any part doesn't make sense.
Let me know in this part.
Okay.
So, just remember.
This equation.
This should be clear.
This is super important.
And the merge for ID should be clear.
And it should be clear here.
Finally, this time comes out to be.
Order of n log n.
N log n.
And guys.
How much space we are using in this code?
## [53:00]
How much space we are using?
So, let's say when we want to merge.
When we want to merge.
In the recursive function.
We are building a temp array also.
We are building a temp array also.
That would take order of n space for us.
So, space would be order of n.
So, space would be order of n.
I will discuss about the space and time more.
When we start with dp.
I want to cover recursion.
Time and space in proper depth.
When we start with dp.
Abhika, you can just remember from the high level.
This should be the time and space for this.
Okay.
Coming to the Govind.
Coming to Govind's query.
So, Govind is saying.
I am able to solve the problem given the assignment.
## [53:30]
But companies ask problems which have some stories attached to that.
So, what we can do to prepare for that.
So, guys.
What do you recommend to Govind?
He is able to solve assignments.
But he is not able to understand the story.
And then get from there that what we have to solve.
Practice these questions more.
More questions than practice.
Right.
So, Govind is saying.
Practice more such questions.
So, a good way can be that you can start taking part in context.
Happening on code forces.
Add coders.
Read code.
You will get certain stories there.
Yes.
Relate.
Try to relate here.
Have I solved a similar problem before?
## [54:00]
Try to get from the story here.
What they are exactly asking.
What I need to solve for.
Okay.
Read the problem.
Write some observations.
And then understand that.
What we are doing.
Can you do recursive relation?
I am writing it.
Okay.
I can move to that.
I can move to that.
Yes.
Sure.
I can provide that for practice.
I can do that for practice.
But I would recommend that you start taking part in actual context.
That would be much better.
Sure.
We can do that as well.
We can do that as well.
What a problem.
Sir.
Which course do you recommend for DSF from Coursera?
## [54:30]
I have just.
Coursera have not explored much.
I am not sure from Coursera.
I have never learned from Coursera.
DSM.
I have heard that their AI and MS lab is very good.
But DSM is not really sure.
Sure.
I will check the DM.
I will take some doubts for next 2-3 more minutes.
Then we will move to the advanced questions.
That can be asked in our interviews based on much sort.
Google love to ask these questions.
## [55:00]
We will solve two problems on this much sort.
How many classes we have for sorting?
So, we will have one more class on sorting.
In the next lecture the plan is to cover quick sort and custom comparator.
Okay.
We will cover count sort as well.
If time permits.
So, I will try that.
Count sort is very simple.
It is not that difficult.
Body is here.
What about time about Tower of Hanoi?
Yes.
Yes, that's it.
Tower of Hanoi would be 2 raise to power n.
Space would be order n.
Time would be 2 raise to power n.
## [55:30]
Cyclic sort.
We have already done that.
Redic sort.
No need to cover redic sort.
No.
That is not important for interviews.
Important things are.
So, we should know these six algorithms.
What I mentioned here.
These are the super important algorithms.
Apart from that there we have count sort.
Count sort is super simple.
Nothing very complex.
Very trivial.
Then we have redic sort.
We have buckets or something like that.
So, I also don't remember them.
Not used very frequently.
You can do if you have time.
It's not very important.
Focus on the above part.
These are very important.
You can leave this for now.
## [56:00]
I also don't remember them.
Quicks rate will be covered in Quicksort.
Next class.
Advanced string matching.
Advanced string matching is also not very important for interviews.
For CP I would say it is important.
For CP also you just need to learn KMP or Z.
Even if you don't understand the internals.
You just need to know black box here.
Agar a bit string password okay.
What you will get in the return.
And how you can use that array to solve the problem further.
So, KMP or string hashing.
## [56:30]
These things are more relevant for CP.
These are not important for interviews.
So, you can message me on Discord.
I will check the DM today sir.
I think I have got a lot of DMs.
I will check today.
Sir, I think SC must be in.
Yes.
Yes Vuxel.
Space would be in.
But time would be used to part in.
We have already done this.
Advanced.
Minusel is already covered.
Minusel and answer.
We have done aggressive calls.
We have done painter's partition.
Co-coating bananas and those kind of questions are already done.
## [57:00]
Next contest.
Next contest.
Okay guys.
Are you guys ready for a contest?
Let me just have a quick check.
How many of you are ready for a contest?
Yes.
So, what slables do you want in the next contest?
I will open the topics that are done recently.
Guys, can we do a contest on recursion and backtracking?
Next week maybe.
Bit also?
Yes, we can take bit also.
We can take these three topics.
So, you guys decide among yourselves.
## [57:30]
That next contest we will have bit manipulation.
So, we will have recursion.
We will have backtracking.
These three topics will be there.
Okay.
Today is 26th.
Today is 26th.
Can we have a contest this Sunday?
Let's check.
Type will schedule.
When is the final?
Final is on Sunday.
So, guys what to do?
## [58:00]
Monday.
Saturday.
Next week.
Keep Wednesday.
Okay.
Next Wednesday, next Monday, next Tuesday.
Okay.
I am getting a lot of different options.
No weekday, please.
Can we do contest before IPL starts?
So, IPL starts at 7:30.
Can we start at 7:30?
Can we do contest from maybe 4:30?
4:30 pm.
2:6:30 pm.
We will see.
## [58:30]
By the match starts.
And then we enjoy the match as well.
If the contest goes good.
Is this Sunday?
Date is what?
Date is 31st May.
Is everyone fine with this?
Looks good.
Prep for IPL.
What prep?
## [59:00]
Can we have to Monday night?
That's also fine.
Okay.
Monday night.
Monday night.
So, now we have two options.
Option number one is we can do on Sunday.
From 4:30 till 6:30.
Or we can do, second option is Monday.
That is again in the night.
Let's say from 9:00 to 11:00.
## [59:30]
We have two options.
Let's do a quick poll on this.
Let's do a quick poll on this.
So, I will have again a yes/no poll.
So, say yes for 1, no for 2.
Yes for 1, no for 2.
So, majority says Monday.
That is around 70-80%.
So, that's fine.
We will go with Monday.
We will go with Monday.
That's fine.
Clear winner is Monday.
So, we will keep it on Monday.
9:00 to 11:00 p.m.
So, this Monday, 1st June.
## [60:00]
Decided 9:00 p.m. to 11:00 p.m.
That will be our contest.
All right.
Coming back.
So, guys, till now we have covered that how we can merge two sorted arrays in linear time.
Then we have seen how we can do merge sort and the analysis of merge sort.
That how much time it takes, why it is n log in.
Yes.
Just do it once yourself after the class.
This math is not that difficult.
Now, let's solve some problems that involve the idea of merge sort.
And are super important in interviews.
## [60:30]
First, such question is count inversions.
Count inversions.
How many of you understand that what is an inversion?
What is an inversion?
So, let's write an array.
Let's say we have an array like 10, 5, 3, 2, 1, 6, 3, 7, 8.
Okay.
Very important term here that is inversion.
Okay.
Inversion is nothing but an i, j pair.
i, j pair, which is not in the correct order.
## [61:00]
i, j pair, not in the correct order.
What do I mean by that?
So, if I ask you, let's say, if I, let's write indices also.
Index 0 is this.
Index 0.
Index 1.
2, 3, 4, 5, 6, 7, 8.
Yes.
If I ask you that list all inversions that you can see in this array.
So, we will have some i, j pairs.
These are indices.
Please tell me.
Is 0, 1.
Is 0, 1 pair an inversion?
Is 0, 1 pair an inversion?
Is 0, 1 pair an inversion?
Is 0, 1 pair an inversion?
Yes.
It should be counted.
Why?
## [61:30]
Because 10 and 5 are not in the correct order if we want to sort that.
So, we can say i, j pair such that
a of i is bigger than j.
And obviously i is smaller than j.
This is the inversion definition.
So, 0, 1 is an inversion.
Guys, can we say 0, 2 is also an inversion?
0, 3 is also an inversion.
0, 4 is also an inversion.
And so on.
I think this 10 is bigger than everyone.
So, we will have inversions like 0, 1, 0, 2, 0, 3, 0, 4, 0, 5, 0, 6, 0, 7, 0, 8.
## [62:00]
These are all the inversions for this i equal to 0.
Okay.
Let's say coming at i equal to 1.
So, what all inversions will be there for this i equal to 1?
1 can be this 5, 3 pair.
It is 1, 2.
1, 2 is an inversion.
Then 1, 3 again is an inversion.
1, 4.
Again, not in the correct order.
So, 1, 4 is an inversion as well.
Guys, is 1, 5 an inversion?
Kya 1, 5 is an inversion?
Yes, or no?
## [62:30]
Yes, or no guys?
No, 1, 5 is not an inversion because they are already in the correct order.
5 or 6 is an inversion.
1, 6.
Yes, it is an inversion.
1, 6 is an inversion.
Then 1, 7 is an inversion.
1, 8 is an inversion.
No, not an inversion.
Let's find inversions for this element, 2.
So, I think, A conversion over 2 kya is 2, 1.
That is index 3, which I have missed for this guy.
Is kya.
This is smaller.
This inversion.
That's it.
## [63:00]
So, we will have 2, 3 and 2, 4.
For this element, we will have only one inversion.
3, 4.
Okay.
Then for this, everyone is happy.
No inversion here for this one.
For this 6, you will get this pair.
That's it.
This pair is just an inversion.
5, 6 compare.
I think remaining, everyone is happy.
Yes?
Did everyone understood the problem statement that what is an inversion?
Our end goal is to count all possible inversions.
## [63:30]
Yes?
So, can you guys solve this in n squared time?
Can you guys solve this problem in order n squared time?
How many of you can solve it in order n squared time?
Yes, I think everyone can solve it.
Two nested loops.
Very simple, right?
So, just have two four loops.
Let's say answer equal to zero.
Right?
Two four loops for i equal to zero, i less than n, i plus plus.
Then you have for j.
Guys, where this j will start from?
Where this j will start from?
## [64:00]
Yes, this j will start from i plus one.
Plus one, j less than n, j plus plus.
What do we check here?
If a of j is smaller, or you can say if a of i is bigger than a of j,
that means this is an inversion, do answer plus plus and print this answer.
So, this solution will take order n squared time
and take order one space because we have not used any extra space.
Yes?
But if we go to code forces, if we go to code forces,
let's see what are the constraints given there.
## [64:30]
So, sorting are open.
So, we have count inversions.
In this n is twice into 10 to power 5.
Oh no.
So, guys, will our solution get accepted when constraints are around twice into 10 to power 5?
Around 2 lakh.
Will this solution work?
What will happen?
This will lead to, this will lead to, this will lead to TLA.
This will lead to TLA, right?
Now, our goal is to optimize this further because this solution is logically correct,
but will lead to TLA, will lead to TLA.
## [65:00]
Interesting, interesting.
Now, question is, how we can optimize this?
How we can optimize this kind of problem?
Looking at this problem, merge sort will never come to your mind,
that how the hell merge sort will help us to solve this problem.
But, if you have seen this problem before, let's have seen this today, right?
Merge sort can be used to solve this problem.
Let's see how.
Let's see how merge sort can be used to solve this problem.
Okay, let's discuss the optimized approach for this problem.
So, guys, we have this big array with us.
We have this big array with us, right?
Let's also label the indices.
## [65:30]
We need indices as well.
So, if I can copy that, yes.
I'll write it.
0, 1, 2, 3, 4, 5, 6, 7, 8.
Okay.
Now, we can use an approach similar to merge sort to solve this problem.
What we can say?
Let's say we're writing a recursive function.
That accepts an array.
And also accepts l and r like merge sort.
So, what we will say?
Our goal is to find all inversions in l to r.
## [66:00]
In the entire array, we have to find inversions in l to r.
So, from the main function, from the main function,
we take inputs and all.
We take input of n and the array.
We take the input for the array as well.
And we say, we have to figure out inversions in the array,
in the entire array from 0 to n minus 1.
This is our goal.
Okay.
Okay.
So, we have to figure out all inversions in the entire array from l to r from 0 to 8.
Now, what I can say?
I know my recursion is super faithful.
Right?
I can trust recursion to find inversions from the smaller array.
## [66:30]
Okay.
So, in this part, the array size is 9.
Right?
L is at 0.
R is at 8.
You find mid.
Mid will be what?
Mid will be at 4.
Mid will be at this 4.
At this location.
What I will say recursion.
What I will ask recursion to do is that you figure out all inversions.
You figure out all inversions in the first half.
## [67:00]
For this first half, figure out the count of all inversions.
Similarly, for second half also.
Second half is this part.
Starting from 5.
I will see.
I will ask recursion that now the second half.
## [67:30]
For this second half also.
You figure out the count of all the inversions.
Figure out the count of all the recursions.
Now, we know this function is recursive.
So, we have to trust.
We have to keep a leap of faith that this function will work perfectly fine for these smaller inputs.
For these smaller inputs.
In the first half.
In the first half.
Which all inversions will get counted.
In the first half we will get 0, 1, 0, 2, 0, 3, 0, 4.
So, I think this part will get covered in the first half.
## [68:00]
Right.
Then for this one we will cover 1, 2, 1, 3, 1, 4.
This part will be covered in the first half.
Done.
Then 2, 3, 2, 4 will be covered in this part.
Then 3, 4 will be again counted in this part.
Yes.
So, it's how many inversions we got in the first half.
We got 1, 2, 3, 4, 5, 6, 7, 8, 9, 10.
So, recursion will somehow give me this value 10.
How it will give me?
No need to worry about that.
Just have leap of faith.
## [68:30]
Have a belief that recursion will give you this count.
You will get this 10 from recursion.
I have figured out 10 inversions in this small array.
Similarly, in this array, what inversion will you get?
You will get, I think only one inversion, that is 5, 6.
You get only one inversion, that is 5, 6.
Okay.
You got only one inversion.
Is everyone finding the first step that we have broken this big array into two smaller halves.
And now recursion is how many inversions we will get in the first half and in the second half.
So, recursion will give us this count 10 and this count 1.
Guys, just give me a second, I can't be charged here.
## [69:00]
So, now when I ask recursion to find the count of the first and second half, you will see what has happened.
What has happened?
We have got this pair, we have counted this pair, counted this pair, counted this pair, counted this pair.
We have counted 1, 2, 1, 3, 1, 4.
## [69:30]
We have counted 2, 3, 2, 4, 3, 4.
All of them are counted, right?
5, 6 is also counted in the second part.
But can you see guys, some inversions have been missed.
With this approach, some inversion have been missed.
Inversions such that whose I was here and J was here.
So, recursion will give you this count.
## [70:00]
You will get this 10 from recursion.
So, recursion will give us about 10 inversions in this small array.
Similarly, in this array, what inversion will you get?
You will get, I think only one inversion, that is 5, 6.
You get only one inversion, that is 5, 6.
Okay, you got only one inversion.
Is everyone fine till the first step that we have broken this big array into two smaller halves.
## [70:30]
And how many inversions you will get in the first half and in the second half.
So, recursion will give us this count 10 and this count 1.
So, now when I pass recursion to find the count of the first and second half, you will see
## [71:00]
what has happened.
What has happened?
We have got this pair, we have counted this pair, counted this pair, counted this pair.
We have counted 1, 2, 1, 3, 1, 4.
We have counted 2, 3, 2, 4, 3, 4.
All of them are counted, right?
5, 6 also counted in the second part.
But can you see guys, some inversions have been missed with this approach.
Some inversion have been missed.
Inversions such that whose I was here and J was here.
Can we say, jim sabka I tha first half mein, I tha first half mein and J tha second half mein.
## [71:30]
Those inversions are missing.
So, somehow we have to count that as well because we have to find the answer for the entire array.
Right?
We have to find inversions in the entire array.
I will divide the array into equal ask recursion.
I will ask recursion, you can count that as well.
## [72:00]
You can count that as well, separately right?
So, we will say all these data points have been covered, all these inversions have been covered.
Some are remaining.
Which one are remaining?
Those kind of inversions are remaining.
So, we will figure out how we can count them.
How we can count them?
Okay.
Now, along with counting inversions, along with counting inversions, what I will do is, I will request.
I will ask recursion, do one more thing.
While you are counting inversions, also keep on sorting the array.
Like merge sort.
## [72:30]
Like merge sort, sort the array as well.
So, if you apply merge sort here, this array will come back sorted.
So, what will happen?
You will get 1, 2, 3, 5, 10 here.
You will get this part.
Let's say sort this array also.
Sort this array also.
This will sort what?
3, 6, 7, 8.
So, this function is doing two tasks.
One is, it is counting inversions.
Counting inversions itself.
Plus, sorting the data as well.
Now, why sorting?
Why sorting?
## [73:00]
Because we know what kind of inversions are remaining.
Now, when you will be merging these two arrays in the merge function, what will you say?
Your i pointer is here and your j pointer is here.
Now, tell me, if you pick one item from here.
So, 1 is less than 3.
Because this data is sorted, it will be less than all of them.
To less than all of them, right?
So, there will be no inversion because of this one in this array.
So, safely put this one into the temp array and move forward.
## [73:30]
Again, we have two here.
We have three here.
Two is the smallest guy.
Three is the smallest guy.
Again, two is smaller.
So, there is no inversion.
No inversion in.
Because of this two in this part.
Move this forward.
Then three.
Okay.
So, three here.
Three here.
Again, you will pick this and no inversion in this part.
Now comes the interesting part.
This is the most interesting part.
Guys, now we have five here and we have three here.
We have five here.
We have three here.
Now, which element will get selected into the temp array?
## [74:00]
This three.
This three will get selected in the temp array.
Right?
Okay.
So, if I put this into the CRA, how many inversions will be counted because of picking this three?
Can you tell me?
If I pick this three, how many inversions will be counted when we pick this three?
Two inversions or one inversion?
Two inversions should be counted.
Why?
Because five three is an inversion and ten three is also an inversion.
All these elements are what?
## [74:30]
Bigger than five.
So, they all will be the inversions.
Right?
So, count should increase by two.
Count should increase by two.
Now, we have got this five three inversion and we have got this ten three inversion.
Let's check.
One is this ten three and five three.
So, we have counted which two?
We have counted this zero two inversion.
Oh, sorry.
We have taken this three, right?
This three.
We have taken zero six one inversion.
And we have taken what?
We have taken one six one inversion.
These are covered.
## [75:00]
These are covered.
These are covered.
Is it fine till here?
That we have covered five three inversion and ten three inversion.
We take this three and move forward.
Now, out of these three, five is smaller.
So, we put five in the temp array.
Will any inversion count because of this five?
No.
Because five is smaller than all of them, no need to worry.
Then, you have a six here.
Now, six will get picked.
Because of this six, you will get one inversion.
This is ten six.
Ten six.
So, plus one.
This accounts for ten six one inversion.
## [75:30]
This is zero five one inversion.
This is also been counted now.
Taken from it, move this forward.
Now, what will you say?
Again, you have picked from this.
So, there is an inversion here, right?
So, ten seven.
This should also be counted.
What is there?
This is zero seven inversion.
Again, counted.
It is counted.
Great.
Move this forward.
You will pick eight here now.
So, all these will be the inversions, right?
So, you say again plus one.
This has covered the last inversion as well.
## [76:00]
This has covered the last inversion as well.
And this gives us the final count.
This gives us the final count.
Guys, any doubts?
Any issue?
Any concern till this point?
Yes, this is for counting.
If you are asked to find all ways that in that case, n squared will be the approach that would follow.
Can you repeat the plus two plus one plus one part?
Okay.
So, I'll write some code and then I'll come back here.
I'll come back here, right?
Okay.
So, what I'll say?
## [76:30]
First of all, divide the R into two equal halves.
L plus R divided by two.
You say, sort the first R
and bring back the inversion in that.
Sort the first half and bring back the inversion.
So, I'll say, my answer one will be
f of A, L segment.
So, what sort goes and count goes on.
Then we'll say the same thing.
Sort the second half and bring back the inversion for that.
## [77:00]
So, answer two is f of A mid plus one R.
So, till this point, till this point, we have got this count 10.
And how many inversions we got in the second half?
That is one.
Till now, we have got these redder inversions.
That is 11.
Now, what else is remaining?
What is remaining?
The inversions in which I was here and J was here.
That inversions are remaining.
We have to count them as well.
So, to count them, we'll count them in our merge function.
## [77:30]
So, we will merge
these two sorted arrays and count the remaining inversions.
That will be our answer three.
We'll call the merge function for L to R.
And our final answer would be the sum of these three.
Answer one plus answer two plus answer three.
And when do we stop the recursion?
We say, when only one element is remaining, you return zero.
The array is sorted.
So, there is no inversion.
There is no inversion.
## [78:00]
Any doubts till here?
I'll cover the merge function.
But before that, is everyone clear till this point?
All good till here?
I can see only a few yeses.
What about everyone else?
Yes, great.
So, now,
from here, we have to count the remaining inversions in which I was here and J was here.
## [78:30]
So, now, in the merge function.
What do we say in the merge function?
That we will have an array.
Int L, int R.
So, first half would be from 0 to, sorry, L to mid.
Second half would be from mid plus 1 to R.
Correct.
We have to merge them.
So, I'll create two point as I0, J0, right?
So, sorry, I will be at L, starting point of first half,
starting point of second half, that is mid plus 1, right?
The same code.
So, while I is less than equal to mid and J is less than equal to R.
## [79:00]
Again, you get the same merge sort code.
Nothing very complex.
If A of I is less than equal to A of J, you say, create a temp array.
Temp dot pushback A of I, I++, else, temp dot pushback A of J, J++, right?
And same thing for the remaining parts.
While I is less than 10, so this mid, just put the above thing here.
## [79:30]
Same for the second half, if it is remaining, remove this, remove this.
That's it.
And at the end, copy to the temp array, right?
Okay.
I hope, is everyone finding it here that how the merge works, how the merge works?
Counting part, I'll explain again.
But why merge?
Yes or no?
Yes?
Good.
## [80:00]
So, merge is fine.
Okay.
Now, let's see, while we are merging, how we can count the inversions.
So, 1 is here, and we are here at this 3.
Guys, at this point of time, we are at 1, we are at 3.
So, we will put this 1 in the temp array.
In the temp array, we will put this 1, right?
And we will move this pointer forward.
So, because of this 1, no inversion has been caused, right?
Because 1 3 inversion, 1 6 inversion, 1 7, 1 8, all good?
## [80:30]
Okay.
Then, 2, 3, 2 is smaller, you put 2 in the temp, you put 2 in the temp.
So, this 2 3 is not an inversion, 2 6, no problem because of this 2.
Then, 3.
Again, 3 is smaller.
Let's pick this 3.
Again, no inversion because of this 3.
So, 3, 3, 3, 6, all good, no problem.
You put, pick this 3 and move forward.
Now, comes the interesting part.
Now, element is getting picked from the second half.
## [81:00]
Element will get picked from the second half.
So, this 3 will come here.
So, when this 3 comes here, can we say, the people who are still remaining,
or they are still waiting in the left half, will be the inversions for this 3?
Yes or no?
5 3 will be an inversion.
10 3 will also be an inversion, right?
So, can we say, when we are picking the element from the second half,
when we are picking the element from the second half,
people remaining in the first half will be the inversions for this current element.
This 5 3 is an inversion, this 10 3 is also an inversion.
## [81:30]
So, we pick this 3.
At this point, we increase.
Answer was right now 0 for this merge function.
Because we have taken this 3, we will say we have taken 2 inversions,
5 3 and 10 3.
So, this becomes 2.
We take this 3 into the temp array and move forward.
Now, we have 5 here, we have 6 here.
This 5 will get selected.
Because of this 5, there is no more inversion, okay?
So, 5, 6, inversion, 5, 7, it is sorted, right?
Not a problem.
So, you just pick this 5 here, select this 5 here and move forward.
## [82:00]
Now, this time, 6 will get selected.
All elements remaining in the first half will contribute in the inversion of this 6.
So, we will say 10 6 is an inversion.
So, increase your answer by 1.
So, answer becomes 3.
You put this 6 here and move forward.
Again, here 7 will get selected.
Because 7 is selected, the remaining people will be the inversions for this 7.
Answer becomes 4.
Here 8, again, this 8 will get selected.
This 8 will get selected.
## [82:30]
The remaining people in the first will be the inversion for this 8.
So, again, answer plus plus, answer becomes 5.
Answer becomes 5.
So, the process ends here and all things good to go.
Just copy the remaining part, no more inversions are remaining.
So, only one line we have to add here.
Just maintain one answer variable.
We will say, when we pick the element from the second half,
just increase the count answer plus equal to people remaining in the first half.
So, let's say I was here, this was my I.
## [83:00]
So, can you tell me guys, if I am at this I and this J gets selected,
how many people were remaining?
These people were remaining, right?
This last index is what?
This last index is mid.
So, can I say all people, I to mid with the inversions, right?
So, how many people are there?
There will be mid minus I plus one people.
Just add that into the answer.
We just need to add this single line and we are good to go.
## [83:30]
So, whenever an element gets selected from the second half,
the remaining people will become the inversions for this element.
That is the core idea.
And return answer at the last.
That's it.
That's it.
The only challenging part here is the merge function.
If you look at the f function.
It is very simple, right?
## [84:00]
You count here, you count here.
And you count the remaining inversions.
I here first half and J second half.
This is what is interesting.
For this, just write this one extra line and we are good to go.
Whenever element gets selected from the second half,
there will be people waiting here.
So, they will be the inversions for this particular element.
That's the core idea.
Is it clear to everyone?
Any doubts?
Any questions?
Any concerns?
Good to go?
Yes.
## [84:30]
Yes, Radhan.
Perfect.
Because of zero-based indexing, right?
So, if this is right, let's say it is L starting with this R ending point.
How many elements are here?
There are R minus L plus one elements.
Same formula we have used.
End index minus start index plus one.
That is the only line we have to add to count inversions.
Got it.
This is a very famous question on merge sort.
So, whenever you see this kind of problem that count inversions, right?
You can always think of merge sort.
You can always think of merge sort.
There is one more variation of this problem.
## [85:00]
The problem is famously known as reverse pairs.
Problem name is reverse pairs.
Okay?
That is what we say, count all pairs.
i less than j pairs such that A of i is, let's say, twice of A of i.
Very small change in that case.
I'll open that problem as well.
It is the E problem.
So, bas yahan pa twice aagaya as bar.
A of i is more than twice of A of j.
Again, a very similar kind of problem.
You have to make some adjustments in the merge function.
## [85:30]
And that should be also solvable.
So, this will be your homework.
Try to solve it.
If you face any difficulty here, let me know.
I'll share my code as well with you.
This will be the homework for you guys.
I'll take down for the next five minutes.
Then we'll call it.
Sure.
You can try this first of all on your own.
Okay?
If your people will face some issues, I can discuss this in the next class.
Okay?
So, remember, these two problems are based on this concept.
If you're able to solve these two, you should be good to go.
## [86:00]
These two are based on this concept.
Count inversions and reverse pairs.
We have done both the problems.
Okay?
If you solve reverse pairs, you will get the idea that if, let's say, you have put a two here.
How you can solve the problem?
I can put in future some k value here as well.
If you know how to solve for two, you can know how to solve for k as well.
You have solved both easily.
Right?
So, just solve reverse pairs.
You will be like comfortable with this idea.
You will be good to go with this idea.
So, if we can solve that, I think we are good with this concept.
## [86:30]
So, if we can solve that, I think we are good with this concept.
So, if you solve this problem in lead code, this will be lead code hard.
So, reverse pairs will be lead code hard.
Okay?
## [87:00]
This is for twice.
We have done for one.
But this can also be solved with a similar philosophy.
Great question, great question.
Thanks, Joy.
Thanks.
Yes, Rishabh.
Exactly.
That's what exactly we are doing.
Right?
So, whenever we see a problem, first we try to figure out the brute force for that.
Once we have the brute force with us.
Okay?
Then we try to operate further.
Let's say we are solving this count inversion.
Right?
First we discuss the brute force approach for this.
So, this is like bare minimum.
## [87:30]
You should always be able to solve the brute force.
Then try to think how you can optimize this further.
Now, to optimize, we have certain patterns.
We have sliding window.
We have two pointers.
We have a lot of things.
Right?
Then see what all tools can help you optimize this problem.
Right?
Have you seen this idea?
Here, to count inversions, we can use merge sort kind of idea.
Yes.
This can help us solve reverse pair for k equal to 2.
This can solve us k as well.
Right?
k into a of j.
That's how you, let's say, learn new ideas.
And you just explore your, the kind of problems you have covered.
Right?
See what all tools you have.
Try to write it with them.
## [88:00]
And then see what can be applied to optimize this further.
What I would say is, please create a LinkedIn account if you haven't already.
And start adding people from the companies where you want to go, as connections.
You can have this activity daily.
Let's say before going to sleep, you can send 20, 30 people some connection requests,
where you want to go.
So have them in your list, right?
Try to have some chat with them that I'm preparing for Uber, Red Limit in third year,
## [88:30]
what all things I should learn.
Just build a good repo with them.
What I should do, what I should not do, can you help me, something like that.
And whenever you're ready, it's in fourth year, third year,
you want an internship or placement.
Then you can reach out to them saying, is there a new opening?
I want to work and so on, right?
So build your network.
That will be, I think, crucial if you're not in a good college.
If companies are coming to your campus, that's amazing.
But if not, you have to build a network for that.
All right.
So let's follow it then, okay?
So guys, please ensure.
So how many problems we have today for the homework?
## [89:00]
We have, I think, five problems, right?
First one, you must have done already in the previous class, right?
This is like easy.
So everything is built on top of that.
So first, you need to solve this.
If you're able to solve this, then only you can solve this.
And so on, right?
So five problems, you have two days till Thursday.
I think it should be solvable.
So take out some time today or tomorrow and try to make sure
that you have to solve before the next class starts.
Next class on Thursday, yes.
That's what the match is going on.
When is the match?
That's what the match is going on.
That's what the match is going on.
## [89:30]
Friday match is going on.
That's what the match is going on.
That's what the match is going on.
Yes, contest on Monday, confirm.
Contest on Monday, confirm.
I will announce also.
We will announce also.
Contest on Monday is also confirmed.
But, guys, let's say, I want your honest feedback.
Let's say, are you able to catch up or not?
Because contest bhi hai.
Thick hai.
It is getting too much or it is manageable.
Kiasa lag raha?
Manageable hai.
Classes vaapis.
Manageable hai.
## [90:00]
At any point, if you feel fast or manage, let me know.
We can slow down.
Linklist ka kering.
Linklist next week.
So, next week, we will learn about pointers and all.
I think we will learn about the memory management stuff.
And from Thursday, next week, we will start with linked list.
We are talking on this Thursday, sorting.
So, this Thursday, we will cover two concepts.
So, we have covered merge sort today.
In advanced sorting two, we will cover quick sort and custom comparator.
## [90:30]
Again, two very important things.
We will see very frequently they will be appearing in, let's say, interviews, OAs,
or some contest as well.
So, we will do quick sort.
I will write it somewhere.
Thursday, we will do
quick sort.
And we will do custom comparator as well.
This will be the plan for the next class.
Linklist, I think, would come in the easy medium category.
Not very difficult.
It is just the implementation part.
It is not difficult to me.
It's quite simple.
But the very first thing, you might feel it is hard.
## [91:00]
But eventually, it is easy when you want.
So, five problems.
Thursday, Thursday, we will compare it to the class.
So, Thursday, we will compare it to the class.
So, Thursday, we will compare it to the class.
So, Thursday, we will compare it to the class.
So, Thursday, we will compare it to the class.
So, Thursday, we will compare it to the class.
So, Thursday, we will compare it to the class.
So, Thursday, we will compare it to the class.
## [91:30]
So, Thursday, we will compare it to the class.
So, Thursday, we will compare it to the class.
So, Thursday, we will compare it to the class.
So, Thursday, we will compare it to the class.
So, Thursday, we will compare it to the class.
So, Thursday, we will compare it to the class as well.
This is the plan for the next class.
Linked list, I think, would come in the easy-medium category.
Not very difficult.
It is just the implementation part.
It is not difficult to me.
It is quite simple.
But the very first thing, you might feel it is hard.
But eventually, it is easy when you want.
How about non-comparison way of sorting?
## [92:00]
So, if you want to cover count sort, sort of count sort will need some time.
Maybe in the next class, in the beginning, we can do count sort.
You can do count sort also in the next class, at the beginning.
That is important.
In these three, the more important thing is count sort.
And this is also very important.
Quick sort, let's see.
If we get time, we will do this week.
Otherwise, we will do some later on, in future.
I will try it in order.
But if we will eliminate quick sort for now.
And we will focus on these two parts for now.
## [92:30]
No problem, we will learn it.
Keep sort, we will do when we leave.
Then DP graphs, VD, dry EO.
Okay guys, thanks for joining.
Okay, I will see you on Thursday.
Okay, if you need any help, let me know.
All right.
Take care, bye, bye everyone.
Good night.
Good night.
Bye, bye everyone.
Good night.
Okay.
