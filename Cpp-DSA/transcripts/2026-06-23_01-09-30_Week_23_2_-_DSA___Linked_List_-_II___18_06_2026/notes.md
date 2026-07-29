# Week 23.2 - DSA | Linked List - II | 18/06/2026

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
Thank you.
## [01:30]
Hello.
Hello.
Good evening, everyone.
How's everyone doing?
Can you guys hear me?
Can you guys see me?
Is everything working perfectly fine?
Yes?
Awesome.
Awesome.
So guys, did you work on the assignments from the last class?
Did you solve linked list problems?
Feels like man seeing you.
Done?
Manish, that's great.
That's great.
How about the others?
Yeah.
Yeah.
Good evening, everyone.
Hello.
Good evening, everyone.
How's everyone doing?
Can you guys hear me?
Can you guys see me?
Is everything working perfectly fine?
Yes?
Awesome.
Awesome.
Awesome.
So guys, did you work on the assignments from the last class?
Did you solve linked list problems?
Feels like man seeing you.
Done?
Manish, that's great.
That's great.
How about the others?
How about rest?
How about rest?
Somewhat?
Okay.
Okay.
Last one.
No worries.
## [02:00]
No worries.
No worries.
So guys, we'll start from linked list, right?
We'll continue with linked list.
So in the last class, we have done some basic questions on linked list.
Before we start, can you even tell me what is going on?
Can you guys hear me?
Can you guys hear me?
Can you guys see me?
Can you guys see me?
Is everything working perfectly fine?
Yes?
Awesome.
Awesome.
Awesome.
So guys, did you work on the assignments from the last class?
Did you solve linked list problems?
Feels like man seeing you.
Done?
Manish, that's great.
That's great.
Okay.
Before we start, can you even tell me what is the benefit of using linked list over arrays?
So, when linked list is useful?
What is the benefit of linked list?
## [02:30]
Can you tell me?
Yes.
Perfect.
So, as Priyanchu mentioned.
Right?
Yes, Manish, that's also good.
Memory efficient, right?
Correct.
When continuous block is not available, okay.
That's right.
That's right.
So we discussed some terms in the last class, like random access.
Right?
First term was random access, right?
How many of you remember what was random access?
Random access.
Random access.
Random access.
And let's say if we compare arrays or vectors with linked list.
Can you tell me who has better random access out of these two?
## [03:00]
So, if you want to randomly access any element from the data, right?
From the array, that will just take order one time, right?
That will just take order one time.
Because data is stored in a contiguous fashion, right?
And we know if you want to do a of i, that is same as star a plus i.
So this is pretty simple.
But if you want to get ith or kth element of a linked list, you have to run a loop till
that point, right?
You cannot randomly access any element of the linked list.
That will require you to run a loop.
## [03:30]
So this will be costly.
That will work in order n time.
Right?
As we discussed, so this random access is good in which thing?
It is good in arrays or vectors, right?
Second thing is, if we talk about insertion at beginning, insert at front.
If you want to insert some data at the front.
In this situation, out of these two, which one is better?
Yes.
In this case, linked list is obviously better.
Linked list will just take order one time.
But to insert at front in the array, it will take you order n time.
Order n time, right?
Okay?
If let's say we talk about insert at back.
## [04:00]
Insert at back.
At the last, we discussed about vector side.
That pushback.
Pushback on an average works in order one time only.
Because we always double the size of the array.
We always double the size of the array.
So that the copying process is minimized.
Correct?
Okay.
Where is the linked list?
If you are using, let's say, a singly linked list and there is no deletion,
then this can also work in order one time as well.
Insert can also work in order one time as well.
We will discuss more about these two today.
But I hope everyone is clear with the first point about random access.
## [04:30]
Yes or no?
Does everyone understand this random access?
We will discuss that.
Don't worry.
Okay?
Alright.
So, let's say we are given a linked list.
Let's say we are given a linked list like this.
Let's say the first node.
The first node has, let's say, value 1.
Okay?
It is created at address 100.
Okay?
It can be any random address.
I am putting it 100.
Okay?
Let's make some more nodes in the memory.
Let's say this node is 7.
This node is 9.
This node is 3.
This node is 9.
Right?
Let's build connection.
Next is this.
## [05:00]
Next is this.
Next is this.
Next is this.
Next is this.
Next is this.
And guys, what will be the next node for the last one?
Next node for this would be?
No.
This would be none.
Okay?
Let's change the addresses.
This is address 70.
Address 50.
Address 30.
Address 190.
They can be placed at any random address.
So, if you are given this linked list.
How you will be given this linked list?
In which format?
What you will be given?
Yes, you will be given only the address of the starting node.
We will be given only the address of the starting node.
And we call that node as the head node of the linked list.
Right?
Okay.
Let's say we have to take the address of the starting node.
The address of the starting node.
## [05:30]
And we call that node as the head node of the linked list.
Right?
Okay.
Let's say we have to take the address of the starting node.
The address of the starting node.
Right?
Okay.
Let's say we have to traverse over the linked list completely.
Right?
So, let's say we want to print all elements of linked list.
So, the first is void print elements.
I am doing a quick revision so that we can study the advanced topic as well.
So, we will be given the head node of the linked list.
Right?
Print linked list, we can say.
Print linked list.
Okay?
How do we print linked list?
What was the approach?
How do we print the linked list?
## [06:00]
By loop, right?
We write a while loop.
So, guys, what is a better option?
Should I directly do this while head is not null?
Just see out head's value.
Give a space and do head equal to head's next.
Is this a good approach to traverse over the linked list?
Yes or no?
No.
Right?
Because if head is lost, the whole body is lost, we cannot recover the remaining data.
## [06:30]
Yes?
Yes.
Because we may need the head once again.
We keep moving the head.
We can never come back.
We can never come back at this point.
Right?
So, better approach would be that you create one more variable.
Let's say we create auto PTR equal to head.
Right?
And you use this PTR to cover the linked list.
So, this PTR will be created here.
You will see.
While this PTR is not null, we print PTR's value and we move PTR to its next.
PTR to its next.
Right?
So, that's how we cover the entire linked list step by step.
Step by step.
At null, we stock.
## [07:00]
At null, we stock.
I hope this code makes sense to everyone.
That how this code will work.
This is the only way using which we can traverse the linked list.
There is no other way.
Right?
So, always make sure you create this PTR variable.
Guys, tell me one thing.
When I create this PTR variable, are we creating any new node?
Does this line create any new node?
Yes or no?
Correct.
It doesn't create any new node.
Basically, what this line do is, it says, we want to store this 100 in a variable.
So, let's just create a variable PTR.
That will store the address of the head node.
## [07:30]
It doesn't create any new node.
It just store the address of that node.
And we say, it is not null.
Move to its next.
It becomes 70 now.
The value at 70 to 7.
Okay.
Move to its next.
And so on.
We will stop at the point which it becomes null.
Great.
Great.
Yes.
If we are asked, let's say, if we are asked to find the length of the linked list.
Or we need to count how many elements are there in the linked list.
What we can do?
How we can make changes in our loop?
What change we should make here?
Just maintain a counter?
Yes.
Just maintain a normal counter.
We will say.
## [08:00]
So, instead of printing, we should count nodes this time.
So, let's do count plus plus.
And one int count equal to zero.
And return this.
Count at the end.
Yes.
I hope this function also makes sense to everyone.
So, we are basically counting how many elements are there in the linked list.
Great.
Awesome.
So, if you guys are clear with this.
Finally, we can start solving some interesting problems now.
We can start solving some interesting problems now.
## [08:30]
Okay.
Let's start with the first problem.
Yes.
If you are not able to understand this, I would recommend that you go to the previous class.
Watch that.
Because without that knowledge, you will not be able to understand further.
Okay.
So, let's start with the first problem for the day.
Yes.
In this problem, we need to find kth node from the end.
Okay.
So, let's take an example.
Let's see, we are given this linked list.
Okay.
And we are required to find the second node from the end.
So, if you go from the end, this is the first node.
It is the second node.
So, our answer is 8.
Similarly, if you look at this example, if you split, it says that we have the linked list
## [09:00]
10, 500, 5 and you need to find the fifth node from the end.
First node from the end, second node, third node, fourth node, fifth does not exist.
So, return minus 1.
So, return minus 1.
Is the problem clear to everyone?
In this problem, we need to find kth node from the end.
Okay.
So, problem says we need to find kth node from the end.
So, I will just take this example.
It was a super simple example.
Okay.
If let's say k is given as 2.
Can you guys tell me, if k is 2, in this case, what is the answer?
## [09:30]
Which one is the second node from the end?
Second node from the end is this 3.
So, answer for this k would be 3.
Answer would be 3 for this case.
Okay.
If I would have asked you to find, let's say, the fourth node from the end.
What would that be?
1, 2, 3, 4.
So, fourth node from the end would be this 7.
This 7.
Right.
Yes.
Guys, have we solved a similar problem before, in which we were asked to find the kth node
from the front?
Yes or no?
We have already solved this problem in which we had to find the kth node from the beginning.
## [10:00]
Does anyone remember how did we solve that?
Yes, Mani.
Your approach is perfectly fine.
Yes.
Correct.
If we have solved that problem, we can basically convert it into the same problem.
Can we say, in this problem, let's say, first node from end is nothing but the last node
from beginning.
Or we can say, nth node from start.
Yes or no?
Can everyone understand this part?
That first node from the end would be same as the last node from the beginning.
## [10:30]
N is basically the size of the list.
Can you say, second node, same thing.
Second node from the end would be n-1th node from the start.
Yes.
Can we say, third node from the end.
Third node from the end would be the n-2th node from the start.
So guys, can we say, any kth node from the end would be n-1th node from the start.
Yes.
Can we say, third node from the end.
Third node from the end would be the n-2th node from the start.
So guys, can we say, any kth node from end would be nothing but, now what can you write here?
## [11:00]
What can you write?
What can you say about this?
Can you say here, the sum of these two things is always constant.
1 plus n, n plus 1, 2 plus n minus 1, n plus 1, 3 plus this thing again n plus 1.
So if it is k, that would be n plus 1 minus kth node from start.
Can everyone understand this math formula?
It's basically a normal AP.
You would have done this concept in AP also?
Yes.
Right.
Now, guys, if you solve this problem in this way, right.
## [11:30]
So you want to find the kth node from the end.
So, we are saying that kth node from the end would be same as the n plus 1 minus kth node
from the start.
But guys, at the initial point, are you aware of this value n or this n is unknown?
Is this n given or it is unknown for you?
It is unknown, right?
We have to find it.
We have to find it.
So, I think to apply this formula, we first need to find the value of n.
## [12:00]
So, let's say we have to write a function.
We are asked to find get kth node from n.
Okay.
Now, we are given the head of the linked list.
Along with that, we have variable k given to us.
So, first we will say, first give us the value of n.
How we can find the length?
Can we use the same function to find the length?
Yes, I will just call this function here.
I will say, find length of this list, right.
Now, once we come back from this function, we have the length with us.
## [12:30]
Now, can I say my answer would be same as, return get kth node from front or from start.
If I just write kth node, that means I want it from start only.
Get kth node.
So, I will pass the gate and I want which node?
I want this node, which is at n plus 1 minus kth location.
Right.
Is everyone able to understand this code?
That how this code is working?
That how this code will work?
Yes or no?
## [13:00]
This looks good, right.
We have discussed about get kth node also in the previous class.
That how we can find the kth node from the list.
Right.
Okay.
So, if you look at this particular solution, can you tell me how much time and space is being
used if we write this code?
If we write this solution?
How much time and space is being used?
Yes.
Yes.
Think upon this.
Yes.
Yes.
Think upon this.
## [13:30]
I think I lost my connection.
Guys, can you see me?
Is everything fine now?
Let me just share my screen once again.
Okay.
All good.
Great.
Rishabh says n plus n plus 1 minus k.
Yes.
That's great.
## [14:00]
That's great.
That's great.
So, Rishabh, can you tell me, let's say in the worst case possible, what we will be doing?
This first function call will do a complete order and traversal till the last.
Will this do complete order and traversal till the very last?
Yes or no?
No matter whatever is the value of k.
Correct?
To find the length.
Yes.
Perfect.
Now, this second, second function get kth node.
It will technically go till this position only.
It will go up to this position only.
It will go up to this position only.
Okay.
Okay.
So, Rishabh, can you tell me, let's say in the worst case possible, what we will be doing?
This first function call will do a complete order and traversal till the last.
Will this do complete order and traversal till the very last?
Yes or no?
## [14:30]
No matter whatever is the value of k.
Correct?
To find the length.
Yes.
Perfect.
Second, second function get kth node.
It will technically go till this position only.
It will go up till at max this position only.
But this can again be the very last node.
Yes or no?
If it's a k was given as one, then you would say, find the length and then again traverse
to get to this node.
Yes or no?
So in the worst case, can we say this code will be doing, you can write n plus 1 minus k.
## [15:00]
But in the worst case, can we say, we will be doing two passes to find the answer.
Right?
So, the time is order n only.
But if we look at the constant also, it is order of 2 into n.
In the worst case, because we are doing two passes, space is obviously order by.
That is not a problem.
Right?
I hope this makes sense to everyone.
That in the worst case, we will be traversing over the linked list twice.
First to find the length and then to get to the actual node.
To get to the actual node.
Right?
So if you tell, interview the solution, the solution is perfect.
Logically, it is perfectly fine.
It is order n also.
## [15:30]
That is also a good thing.
But still, the interviewer will ask you to optimize it further.
The interviewer will ask you that, hey, can you solve this?
Can you solve this?
In a single pass.
That you are not allowed to do multiple passes.
Which means you are not allowed to find the length.
Now the challenge is, can you solve this problem in single pass?
That is the thing we need to think about.
Shivam asked how two passes.
Shivam, we are doing two passes.
First pass is to find the length of the linked list.
## [16:00]
So in this case, the length is what?
1, 2, 3, 4, 5.
Length comes out to 5.
If k was given as 2, that means we were looking for 5 minus.
So, if k is given as 2, that means we wanted second node from the end.
That is same as saying we want 5 plus 1 minus 2th node from beginning.
That is what?
4th node from beginning.
And now we can do the normal looping till that point until we reach the kth node.
There will be two passes.
I hope this makes sense.
But still, it is impossible.
But still, it is possible.
## [16:30]
We will see how we can do that.
Shivam, does this make sense to you?
Sir, what do we mean by pass?
So, Ashwani, think about this.
Passes mean traversals.
Passes means traversals.
So, to find kth node from the end, you need first traversal to find the length.
Otherwise, how will you find second node from the end?
You don't know the length about it.
You then don't know the length of the linked list.
Right?
So, we discussed kth node from the end is same as this thing.
So, first you need to find this end and then you have to apply this formula.
Right?
So, first traversal is needed to find the length.
Once you have the length, you have to find the length.
So, first traversal is needed to find the length.
So, first traversal is needed to find the length.
Once you have the length, you can simply call the get kth node function.
And you want to say, let's say if k was 2, if you wanted the second node from the end,
you are saying, ach, find the length.
Length is 5.
Length is 5.
That means you are saying you want this thing.
5 plus 1 minus 2.
## [17:00]
That will be 4th.
4th node from start.
You can look at the diagram also.
Okay.
Okay.
Okay.
Okay.
So, we discussed kth node from the end is same as this thing.
So, first you need to find this end and then you have to apply this formula.
Right?
So, first traversal is needed to find the length.
Once you have the length, you can simply call the get kth node function.
Minus 2, that will be 4th.
4th node from start.
You can look at the diagram also.
Example also.
Second node from end is same as 4th node from the start.
We can run a loop 4 or 3 times and we can reach here.
So, this will take 2 passes or 2 traversals.
Passes here means traversals.
## [17:30]
Does that make sense to everyone?
Okay.
All good.
Chalo.
Now, let's discuss.
Let's discuss that how we can solve this in the single pass.
Yes, Abhishek.
Your approach seems to be good.
Slow and fast.
Yes.
Yes, Abhishek.
Something like that.
Something like that.
Okay, guys.
Okay.
So, let's discuss that how we can find the 10th node from the end in a single traversal
without even finding the length.
And the idea is very amazing.
You will love the idea.
## [18:00]
Just look at the idea.
Okay.
So, what do we need?
Let's say we want to find second node from the end.
So, what I will do is, I will create two variables.
One will be slow.
One I will create slow.
And one I will create a fast.
I have these two variables with me.
Slow and fast.
Okay.
I will say fast.
What do we want?
We want the second node from the end.
It is a requirement.
Right?
Hey, fast.
Can you move two steps ahead?
So, I will say one and two.
Right?
Now, fast has moved two steps.
## [18:30]
What do we precise?
Fast has moved.
Fast has moved k steps ahead.
Yes or no?
Now, what I will say is.
Hey, fast.
You have moved k steps ahead.
You have moved k steps ahead.
I would want to maintain this gap with you forever.
So, now I will say slow and fast will move together one by one.
So, now it was the initial picture.
I will say slow.
Move one step.
Fast move one step.
Okay?
Slow move one step.
Fast move one step.
Slow move one step.
Fast move one step.
Right?
Now, you can see fast has reached null.
## [19:00]
Fast has reached null.
And we had initially maintained the gap of k.
So, when fast will reach null, can we say slow will be at the required answer?
Slow will be at the kth node from the end.
Yes or no?
Is everyone getting this idea?
That what we have done here.
Without even finding the length.
We have just maintained the gap of k.
So, elaborate.
Okay.
I will take one more example.
I will give one more example.
Let's add some more elements in this link.
Let's take it.
## [19:30]
Okay?
Let's say we have value as 7, address 7, 400 maybe.
I cannot override it.
Okay?
Maybe let's say 1,600.
What's wrong with this?
What?
500, right?
Let's say we have some random addresses with us.
Okay?
Okay.
Okay.
Let's say we have some random addresses with us.
Okay.
Okay.
Okay.
Okay.
Let's say we have some random addresses with us.
Okay.
Okay.
Let's say we have some random addresses with us.
Okay.
Okay.
Okay.
Okay.
Okay.
Let's say we have some random addresses with us.
Let's add connections.
Next.
## [20:00]
Next.
Next.
Next.
Next.
Next.
And then.
Okay.
Now, let's say here we have to find.
So, this is the head node given to us.
Okay.
Let's say we want to find k as given as 6.
Let's say we want to find the 6th node from the end.
Right?
So, I will say.
Hey, fast.
Move.
Okay.
Okay.
Okay.
Now, let's say we want the 6th node from the end.
Right?
So, what I will do.
I will create two variables.
One is slow.
## [20:30]
One is fast.
One is slow.
And one is fast.
Right?
Now, we want.
What do we want?
We want the 6th node from the end.
Right?
So, what I will do.
I will create two variables.
One is slow.
One is fast.
One is slow.
And one is fast.
Right?
Now, we want.
What do we want?
We want the 6th node from the end.
Right?
So, I will say too fast.
Hey, fast.
Move k steps ahead.
Move 6 steps ahead.
Before we start the process.
So, fast will say.
1, 2, 3, 4, 5 and 6.
Correct?
So, fast has already moved k steps ahead.
## [21:00]
Can you say at this point.
That's slow and fast.
Are k steps far away.
They both have a distance of k between them.
Yes or no?
Does everyone agree with this?
Yes, Rajan.
Right?
Okay.
Now, you will say.
We have maintained a gap of k.
We will always continue to maintain this gap of k.
So, we will say.
Now, slow and fast.
We will move together.
So, slow goes here.
Fast goes here.
Okay?
Slow goes here.
Fast goes here.
Slow goes here.
Fast goes here.
## [21:30]
Right?
Now, when fast will reach null.
At that moment.
Can we say.
They both again still have a gap of k only.
So, when fast will reach null.
Slow will be k steps.
Before it.
Hence, slow will be at the kth node.
From the end.
If you look at this.
1, 2, 3, 4, 5, 6.
6th node from the end.
That is the whole idea.
Does this idea make sense to everyone.
Does this idea make sense to everyone.
That how this idea is working.
Looks intuitive.
Not very difficult.
Right?
So, in linked list.
The only challenging part is this.
So that you can.
You can solve the problem.
## [22:00]
In two passes.
You can solve the problem.
In two passes.
That is very simple.
But to solve in a single pass.
You need to know some tricks.
You need to know some ideas.
You need to know some tricks.
Okay?
So, if we have to code this.
If we have to code this.
Let's see how we can code this.
So, we have to find.
We have to find.
Kth node from the end.
So, we say we will create.
First of all, two variables.
One is low.
And one is fast.
Or even we can code it in real ID as well.
Let's open the real ID.
Let's code it there.
Let's go to code.
Find.
Kth node.
## [22:30]
From end.
I am doing it on GFG.
Assignments are not ready yet.
Because polygon was not working.
But assignments will also be added soon.
By tomorrow.
Till then, I am solving it here.
Okay?
We want to get the Kth node from the end.
So, the idea is.
You start.
You create two variables.
Slow will be ahead.
Fast will also be ahead.
So, first step is.
That you move.
Fast.
K steps ahead.
So, you write a for loop.
For hint.
I equal to 1.
I less than equal to K.
I plus plus.
## [23:00]
You say fast equal to.
Fast come next.
Now.
Slow and fast.
Are k distance apart.
Slow and fast.
Are k distance apart like this.
Initially.
Now.
What do we want to do?
We want to always maintain.
This distance of k.
So that.
When fast reaches null.
We have our answer.
So, what we will say.
Move slow and move fast together.
Move slow and fast together.
Move slow and fast together.
So, when you reach the end.
When fast reaches the null.
Fast becomes null.
The answer will be at this null.
Slow will be at the.
Required answer.
Because we had maintained.
This gap of k.
Always.
Right.
## [23:30]
So, what we can say here.
Now, while.
Fast is not null.
Move slow and fast together.
So, do what?
Slow equal to.
Slow is next.
Fast equal to.
Fast next.
And what do we return at the last?
We return slow at the last.
That is how we can solve this problem.
One single pass.
In one single pass.
Is the solution clear to everyone?
Is everyone clear with this idea?
Yes.
Okay.
Good.
Let's try to run this.
I think we have missed one edge case.
We will talk about that.
We will talk about that.
Return slow.
## [24:00]
Okay.
Guys, we want the integer.
We don't want the actual node.
We want its value.
So, returns lowest value.
Value nahi hai hai.
Data naam hai.
Okay.
Let's use data then.
Data.
So, this works for the first sample.
But, guys.
Will this work for this kind of linked list?
Jahaan par kth node exist ni nahi karti hai.
Us case mein kya hooga?
What if kth node doesn't exist?
In that case, we should return what?
We should return minus one.
## [24:30]
We should return minus one.
So, how do you fix that tiling?
Rishikesh says, agar head naam, return minus one.
So, Rishikesh tell me.
If I add this.
If I add this thing here.
If I add yahaan par, agar head naam, return minus one.
Will this solve our problem?
Kya tab ye wali problem solve ho jahe ki?
What do you think?
Kya abhi bhi dikkat aegi?
Abhi bhi dikkat aegi.
Right?
Because list to null nahi hai.
List to exist krati hai.
But, humare paas kth node present nahi.
We don't have any kth node with us.
Right?
So, what we can say.
If you can't move k steps ahead.
## [25:00]
There were not enough nodes available.
If fast is null, return minus one.
Okay.
So, if I add this condition here.
If fast is null.
Return minus one.
Is this condition sufficient?
What do you think?
Will our code work now?
Or will we get a runtime error?
What do you think?
What will happen?
Okay.
Inside the loop you are saying.
Okay.
So, inside the loop, if I put this condition.
Is it correct now?
This should work.
What do you think?
This should work.
This should work.
Okay.
Okay.
Okay.
Okay.
Okay.
So, inside the loop, if I put this condition.
Is it correct now?
This should work.
What do you think?
This should work.
## [25:30]
Okay.
Okay.
So, inside the loop, if I put this condition.
Is it correct now?
This should work.
What do you think?
This should work.
Okay.
Okay.
Okay.
Okay.
Let's try this out.
I have a feeling this might fail.
This might fail.
Where this can fail?
I'll just verify.
Okay.
So, let's say we were given this list.
The list is 10, 5, 100 and 5.
Okay.
And let's say we wanted first node from the end.
This should work.
## [26:00]
This should work for that as well.
Fast null hoga toh, ye here hoga.
Acha.
What if we wanted fourth node from the end?
If we want fourth node from that means the answer is this.
How things will work?
Slow will be standing here.
Fast will be here.
We will say, hey, fast move four steps ahead.
So, fast will do one step here.
Second step here.
Third step here.
Fourth step.
And you are checking if the fast has become null return minus one.
But guys, in this case, we should have returned this 10 and not minus one.
Is everyone getting this point?
## [26:30]
Is everyone getting this point?
That this can again cause some problem.
This can again cause some problem.
Yes.
Yes, Rijikesh.
The correct way would be is move this line up.
Now this will work.
Why this will work?
It will say, it will say that you want to take more steps.
You want to take more steps.
But fast already became null.
So, return minus.
This should most probably work.
This should work.
And this works.
Is this clear to everyone?
That why did we write this line above and not at the bottom?
Not after this.
Because this can again give wrong answer for one of the cases.
This is the correct version.
This is the correct version.
This is the correct version.
This is the correct version.
So, if we write this line above and not at the bottom, not after this.
Because this can again give a wrong answer for one of the cases.
This is the correct version.
This is the correct version.
You can just have a quick look.
Let me know if anything is not clear.
Let me know if anything is not clear.
If we write this line above and not at the bottom, let me know if anything is not clear.
## [27:00]
If we write this line above and not at the bottom, we write this line above and not at the bottom.
Because this can again give a wrong answer for one of the cases.
This is the correct version.
We can just have a quick look.
Let me know if anything is not clear.
All good?
Nice problem, no?
Single pass solution.
Now, tell me one thing guys.
## [27:30]
If you have not learnt or you have not seen this idea before, is it possible that you
come up with this automatically in the interview?
What do you think?
Is it possible?
No, right?
So, it is important that you solve problems, right?
Not possible.
Okay?
Very rare, right?
So, just remember these ideas.
But now, you have seen this idea.
So, next time it is highly likely that if you see a similar problem.
And the good part about linked list is there are very selected kind of patterns on which
you can ask problems, on which you can be asked some problems, right?
## [28:00]
They are very fixed.
So, it is good that you study this topic very well.
It is very easy to do an interview in this topic.
Just study it properly.
You have very limited amount of patterns.
This is the actual code.
All good?
Shall we move ahead?
Let us solve the next problem now?
Yes?
Let us move to the next problem.
Next problem is, we need to find the middle node of the linked list.
Okay?
So, if you look at these two examples.
Now, we need to find the middle node of the linked list, right?
## [28:30]
Again, we do not have any idea about the length of the linked list.
But, guys, if we figure out, if we figure out the length, if we figure out the length of
the linked list.
Let us say, can we say, first of all, we can find the length of the linked list.
Let us pass it.
And then, answer is same as saying, return, get tth node.
Something like, we want the node at n by 2th place.
Something like this we can do.
Yes or no?
To find the middle node.
## [29:00]
So, everyone is able to understand this particular solution?
Yes?
Find the length and then do n by 2.
Right?
Correct?
But again, guys, if you do this, will this again be a two-par solution?
This is for sure, this will work, right?
It is order n only.
But it is a two-par solution that you will be traversing over the linked list twice.
First, to find the length and second time to get to that middle node.
So, you are basically doing n plus n by 2.
n plus n by 2.
Right?
## [29:30]
So, this is a two-pass solution.
This is a two-pass solution.
Correct?
Now, the goal here is, can we again solve this problem in one single pass without finding
the length?
Without finding the length.
Yes, I think people already know the solution for this.
Slow and fast pointer.
Yes, we can again use slow and fast pointer this time.
What is the idea?
This time, what is the idea?
Because the idea this time is, let us say we have this list with us.
So, how many elements first of all do we have in this list?
One, two, three, four, five, six, seven, eight, nine elements.
Right?
So, if n is nine, guys, our middle node will be at which place?
## [30:00]
Middle node will be at which place?
It will be at the fifth place.
Right?
One, two, three, four, five, six, seven, eight, nine.
This is the middle node that we have to find.
This is the answer.
Right?
Okay.
We can obviously do single pass.
We can obviously do this.
Find the length and then do n by two.
Let's tell you one thing.
Is this n by two correct?
Will this work for odd?
Let's say n was nine.
For this n equal to nine, the middle node will be nine plus one by two.
Right?
That will be five.
But if you do nine by two, that will give you four.
## [30:30]
This thing again will not work.
Right?
If n was 10.
If you had, let's say 10 nodes.
If I insert one more node here, let's insert one more node here.
Let's insert one more node here like this.
Let's make it 700.
Okay.
Now guys, if you see when the size is even, so you have one, two, three, four, five, six,
seven, eight, nine, 10.
So in this case, can we say in the above case, this was the middle node.
In this case, one, two, three, four, five.
## [31:00]
Is this the middle node or is this the middle node?
We have now two contenders for the middle nodes.
Yes.
So in case of even, always remember, in case of even, there will be two middle nodes.
And you can be asked to find any one of them.
You will be asked to find either the first mid or the second.
In this problem statement, in this case, if you see, we have list of length six, there
will be two middle nodes.
We are asked to find the second middle node in case of even.
## [31:30]
So in this case, the answer would be, answer would be this nine, this nine, not this thing.
But in some question, you may be asked to find the first middle node, right?
So when length is 10, answer is one, two, three, four, five, six.
So guys, what we should do here?
Because if you do 10 plus one by two, that will give you again five, but you wanted six.
You wanted six.
So what is the correct formula you should apply here?
Can we do n by two plus one?
Will that work?
So if n was nine, this will give us, by two will give us four.
## [32:00]
And it should be four plus one.
Yes.
Looks good.
Similarly, if you do 10 by two, it will give us five.
And we wanted five plus one.
So that's good.
Right?
This formula should work.
So middle node will be guys at n by two plus one.
So you need to do some hit and trial and figure out that what this will be.
Sometimes it is just n by two.
Sometimes n plus one by two.
Sometimes n by two.
Sometimes n by two plus one.
Depending upon the requirements and the problem state.
I hope this simple maths makes sense to everyone.
Yes or no?
For this solution.
Yes.
So you can use the C function also.
But again, if you're doing it in C++, C will require you to use double values.
So you need to make this thing 2.0 or something.
Simply best approach.
Now, you can use the C function also.
But again, if you're doing it in C++, C will require you to use double values.
So you need to make this thing 2.0 or something.
Simply best approach to the C function.
## [32:30]
You can use the C function.
But again, if you're doing it in C++, C will require you to use double values.
So you need to make this thing 2.0 or something.
Yes. So you can use the seal function also, but again, if you're doing it in C++, seal will require you to use double values. So you need to make this thing 2.0 or something. Simply best approach that should work everywhere is this thing. Prefer doing it in normal integers, not with the floating values. Okay, without using the seal or the flow function. This is good enough. Okay, so now we have this thing, right? We can solve this with two paths, that is fine. How we can solve this in a single path? How we can solve this in one single path? That is the challenge now. Okay, so guys, let's see.
## [33:00]
Let's look at the idea. First, let's solve for the odd case. Again guys, we will have two people, slow and fast. We will have two people, slow and fast. The idea here is, idea here is that slow will move with a speed of 1 and fast will move with a speed of 2. Okay, this is the idea. So initially, both of them are at this one. Dono 1 par hai, dono head par hai. But yeah, next step per kya ho ga? Slow will take a jump of 1, fast will take a jump of 2. All good? Great. Next step, slow will take a jump of 1, fast again will take a jump of 2. 1 and 2. But yeah,
## [33:30]
Next step per kya ho ga? Slow will take a jump of 1, fast will take a jump of 2. 1 and 2. Next step per, slow will take a jump of 1, fast will take a jump of 2. 1 and 2. Now you can see, fast has almost reached the end.
is that means we are we have reached the answer we have reached our answer let's see what happens
for the even case also so fast is at again at head do what it is said slow take a jump of one
## [34:00]
fast take a jump of two slow take a jump of one fast take a jump of two slow one step fast two
steps slow one step fast two steps slow one step fast two steps fast again has reached the null so
when fast has almost reached the end slow will always be at the middle node is this idea somewhat
making sense to everyone that why slow is at the middle node
## [34:30]
so can anybody prove this mathematically that why this should work
as you can't understand so can anyone help that how mathematically we can prove this thing that
this should always work
okay so nariya says if a person runs at 2x speed and other 1x speed okay because slow will always
move n by 2 plus 1 okay half the end okay okay so i'll give you a very simple proof i will give you a very
## [35:00]
simple proof so let's say we are running this process for time t this process is
is being done for t amount t units t amount of time okay so in this t amount of time in this t amount of
time right fast has covered how much distance wise fast has covered almost distance n yes or no because fast has
## [35:30]
completed the list in this given time correct and this fast was moving at a speed of two fast has
covered n distance and speed was two speed was two right okay now you can see slow is moving with a speed
of one you can write like this fast moved with a speed of two and it has covered distance equal to n
right so can you tell me now how much distance would slow cover so if you look at this picture right so
## [36:00]
fast is moving at a speed of two and it covered distance n right so can we say this process happened
for how much time this process this process happened for n by two units of time
yes or no in n by two units of time fast will reach the end yes or no correct because
fast fast fast fast fast fast fast fast fast fast fast fast fast fast fast fast fast fast fast fast fast
fast fast fast fast fast fast fast fast fast fast fast fast fast fast fast fast fast fast fast fast fast fast
## [36:30]
so this is the simple maths or simple this is whatever you can say i hope this makes sense to everyone
all good
who asked doubt doubt was asked by
i can't find them so if you had doubts i hope it is clear to everyone
## [37:00]
okay so now the point is next thing is how we can go to this how we can code this solution right
so let's uh write the code for this find the middle node of a linked list
so we have discussion on lead code i'll just quickly log in here
so i'll just remove this for now so we'll create two variables slow and fast
## [37:30]
so slow and fast both will be at the head node
now we'll say we will write a while loop until the fast reaches the end okay so can you write while
fast is not null slow take a jump of one slow equal to slows next fast equal to fast
next okay next because we want to take two jumps right so fast can expect here and again one next
from there and the answer will be stored at this slow yes does this code makes sense to everyone
## [38:00]
while fast is not null slow make a jump of one fast make a jump of two
will this work or is there any problem here
yes perfect fast next can become null right okay so let's quickly see what will happen for this
example okay so we have one two three four and five and then null so initially what we can say slow is
## [38:30]
here fast also here right fast is fast no no it is not null move slow by one step move fast by two steps
done now move slow by one step move fast by two steps now guys tell me is it possible for this
fast to take two steps it can only take one step after one step it will become null and if you try to
do null connects that will give you a runtime error yes that will give you a runtime error because if
this thing became null right you cannot do null connects that can be a problem so we have to always
## [39:00]
ensure that fast should be able to take two steps so how we can write this thing we should say fast is
not null at the same time fast next should also be non-null in that way only we can take two steps
in this way only we can take two steps let's go a little back let's go a little back
sorry fast can be null now and fast can next be null now
so this condition is very very important now this
## [39:30]
this is correct this is correct is this point clear to everyone that why did we add this condition
all good abhishek santosh rajan is it clear what if there is no node if what if there is no node
should we not add this condition okay let's try that you are saying that what if list was empty
## [40:00]
what if list was empty in that case both of them will be null
both of them will be null right then you say while fast is not null fast is null already so this
condition is false you come out and return null there is no problem there is no problem right this
should work there can be a problem although there can be a problem if you write this thing first
this code will not work because you are saying null next again a problem
so this is always check in step by step manner
## [40:30]
first check first check then next check otherwise that will not work okay looks good
can we write fast next to move uh yes uh who wrote this yes then that is correct that is correct
that is correct but i would not recommend you do take three steps because null checks are very important
and other evil null ho gya so diktat sa sakti
so diktat sa sakti
uh uh
## [41:00]
so uh
uh
right we want to do no no no no no no no no no no no no no no no no no no no
compulsion and should come we should have an and not or
## [41:30]
make sense
okay this solves are find the middle
node of the linked list which is in this we were required in this we were required to find
the first middle node we want the first middle node in case of even
## [42:00]
any ideas what we can do if we were asked to find the first middle node in the linked list
i use a change the condition okay we can avoid changing the condition like if we think
if we think
we can avoid changing the condition like if we think
we can avoid changing the condition like if we think
we can avoid changing the condition like if we think
we can avoid changing the condition like if we think
we can avoid changing the condition like if we think
we can avoid changing the condition like if we think
we can avoid changing the condition like if we think
we can avoid changing the condition like if we think
we can avoid changing the condition like if we think
we can avoid changing the condition like if we think
## [42:30]
if fast reaches the end earlier one step earlier slow will stop one step earlier as well
to find the first middle node you will only make one change that is you will start fast from head
connects and this will work this code will give you the first middle node in case of even and
you can try this in the home book because this is the whole idea
that is the whole idea otherwise you just start from this
## [43:00]
i hope this is clear to everyone at least for the even
yes all good any doubts till this point
yes
## [43:30]
guys i would not recommend yeah three steps slow again it can cause a lot of problems
null iayega
max to max no need to move three steps okay
now let's solve one more interesting problem
this was also in your assignment
so this was this problem that you are given this kind of linked list
okay it is a y-shaped linked list
toh mein kya bula gaya
humi ye bula gaya let's say we had one linked list like this
## [44:00]
we had one linked list like this okay and there was one more linked list like this let's maybe remove
some notes from here it is something like this it is let's say it is seven hundred
fifty ninety values let's say values are eleven
ninety
may make it six let's keep it five okay now there were two different link list
and after a certain point after a certain point they both were pointing to a different list like this
## [44:30]
let's ignore the addresses for now it will take some time to change that just ignore that for
now okay let's say we have a structure like this so we will be given the head nodes for two list
this is the head one for list one this is the head two for list two okay in this problem guys we
have to find the point where they first intersect so that means we need to find this particular node we
need to find this particular node okay is the problem clear to everyone and after this obviously we
## [45:00]
have null we have null after this last month this should be null
so this was again in your assignments did anyone solve this problem
yes so uh how did you guys solve this question again the solution that's good use set to retain
address of nodes okay that is also fine pranav already has a solution
## [45:30]
i used two for loops okay i use says using lens yes yes i use that is the first solution
that id should come to your mate to solve this problem with links let's tell me one thing uh
we want to find the intersection point of these two lists let's say first we calculate the length for
the first list so length one is how much one two three four five six seven eight nine ten length one
is ten then what is length two length two is one two three four five six seven eight so this first list has
## [46:00]
length of ten we have ten nodes here second list has eight nodes so what if i can see that the first list
has two extra nodes yes list one has two extra nodes what i'll do is i will move this head one by two
steps i will move it by two steps one and two now can i say can i say both of them kind of now have the
same length that is eight that is it now if i move them together if i move them together the first point
## [46:30]
at which they meet will be the answer yes or no is everyone getting this logic let's first find the
length you came to know that first list had two extra nodes so we what we will do we will make that
both lists have equal length we will move this by two steps now we will say move both of them together
one step one step one step one step one step one step they eventually meet this is the intersection
point of two linked list is the idea clear to everyone
yes okay good so let's tell me one thing if you were to quote this you are saying we have to find
## [47:00]
let's say node star find the intersection point you will get two linked lists this time head one
node star head one okay so first you are saying first of all find length one get length for this head one
first list length two for this head two right now i will say move the bigger list ahead by the delta
## [47:30]
absolute of length one minus length two steps and now move both of them together until they meet yes
right yes if you do this solution it is logically correct it is perfectly fine okay but if you
calculate here you will do first pass to find the length this is order n pass for the first list
then again one more pass order m i will say for the second list and then again in the worst case
## [48:00]
if the intersection happens at the last point then again we are doing one more order n or m whatever
it is right so it is somewhat a three pass solution yes or no it is a three pass solution
is everyone getting this point it is a three pass solution
yes okay now the question is the challenge is can you solve this problem can you solve this problem
without finding the length and in constant space you are not allowed to use these sets or maps
## [48:30]
by intersection i do not mean the value you should compare addresses never compare the values guys
always compare addresses so it is let's say address 100 i need to write it again okay address 200 some random
we are concerned about addresses not the actual values
15 15 15 let's say 29 29 39 89 99 109 right it can be any random addresses when we compare compare the
## [49:00]
addresses not the values values can be misleading values can be misleading okay so avinder says slow fast
fast again slow fast again two pointer list with two will move okay okay map so manish the challenge
is so if you look at this solution this solution will do three passes so in terms of time it will take
how much time it will take three into n kind of time if you assume everything is n for simplicity right
that is same as order n only and space use this order one we haven't used any extra space
## [49:30]
but if you introduce maps or sets the space will go up the space will go up ideally what we want is
still we want to solve the problem we want to solve the problem in order one space only but we need
to reduce number of passes still order n but reduce number of passes that is our goal currently it take
three passes can we solve it in two passes let's think about that let's think about that okay so for
## [50:00]
that we have a very cool idea let's look at that idea yes if we haven't seen this before it is impossible
to think about this okay so let's see so guys head one was here head two was here yes this was the
given setup what i will say i will say move head one and head two together so head one ugly step
here is one here is one here is one here is one here is one here is one here is one here is one here is one
## [50:30]
one here is one here is one here is one here is one here is one here is one here is one here is one
is one here is one here is one here is one here is one here is one here is one here is one here is
## [51:00]
is one here is one here is one here is one here is one here is one here is one here is one here is
is one here is one here is one here is one here is one here is one here is one here is one here is one
here is one here is one here is one here is one here is one here is one here is one here is one here is
here is one here is one here is one here is one here is one here is one here is one here is
## [51:30]
is one here is one here is one here is one here is one here is one here is one here is one here is
before this interaction starts let's say here is part length that is x
## [52:00]
This part is length before the intersection happens. It is wire. And let's call this thing as Z. Intersection is common part. Length is Z.
Okay, now look, what's going on?
PTR 1 move, PTR 2 move, PTR 1 move, PTR 2 move, next, next, PTR 1 here, PTR 2 here, PTR 1 here, PTR 2 here, PTR 1 next, PTR 2 next, PTR 1 next, PTR 1 next, next, next, next.
Now here is important point.
PTR 2 is possible end.
If you don't know where to go, then you'll find the other risk. Head 1.
## [52:30]
Again, continue the process.
PTR 1 moves here, PTR 2 moves here, 1 moves here, 2 moves here.
1 is possible end.
If you don't know where to go, then you'll find the other risk.
If you don't know where to go, then you'll find the other risk.
If you don't know where to go, then you'll find the other risk.
If you don't know where to go, then you'll find the other risk.
If you don't know where to go, then you'll find the other risk.
If you don't know where to go, then you'll find the other risk.
If you don't know where to go, then you'll find the other risk.
So guys, what has happened?
Let's see, PTR 1 was the risk.
How PTR 1 has struggled?
How PTR 1 has struggled?
Then it covered this Z.
## [53:00]
PTR 1 was the risk.
Then it covered this Z.
And when it was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
And then PTR 2 was the risk.
Then PTR 2 was the risk.
And PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
## [53:30]
Then PTR 2 was the risk.
Then PTR 2 was the risk.
So can we say mathematically also?
They should always meet without any problem.
Which means it is impossible to come up with these ideas.
You should know them.
So link is such kind of topic.
Which you should have practiced a lot.
How did PTR traveled X please repeat?
Okay.
So the journey move is the risk.
Then PTR 1 was the risk.
PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
## [54:00]
Then PTR 1 was the risk.
Then PTR 1 was the risk.
Then PTR 2 was the risk.
Then PTR 1 was the risk.
Then PTR 1 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
## [54:30]
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
## [55:00]
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 2 was the risk.
Then PTR 1 was the same as distance travelled by PTR 2.
Hence this logic should work.
This logic should work.
Is this idea clear to everyone?
Why this is working?
Why this is working?
Why this is working?
Yes.
Now let's try to calculate.
## [55:30]
Let's try to calculate.
How many passes we have done?
How many passes we have done?
What is happening?
Let's say turn on the timer.
How many steps have we answered?
The total time to reach the intersection point will be this.
X plus Z plus Y.
Yes or no?
Soucho 1 bar.
Kya itane time me?
Hum ko maara answer mil jae ga?
Kya lagta hai?
So if you will try to code this.
You will say.
Jo PTR 1 hai.
## [56:00]
I will come back again to the time.
Let's first code this.
So that we are on the same page.
So I will open these problems somewhere.
Find the intersection point of link list.
This is the question.
Do we have on?
This will always exist.
We will say.
PTR 1 is at head 1.
PTR 2 is at head 2.
PTR 2 is at head 2.
Hum kya boletenge?
Jab tak yeh doon equal nai ho jathe.
Why PTR 1 is not equal to PTR 2.
Move PTR 1 to its next.
Move PTR 2 to its next.
Move PTR 2 to its next.
Move PTR 2 to its next.
Move PTR 2 to its next.
Move PTR 2 to its next.
Move PTR 2 to its next.
Move PTR 1 to head 2.
Move PTR 1 to head 2.
## [56:30]
Move PTR 1 to head 1.
That's it.
And return.
Either PTR 1 or PTR 2.
That's it.
So, if you look here.
You can see.
This loop PTR 2 is at head 2.
Move PTR 2 to its next.
Move PTR 2 to its next.
Move PTR 2 to its next.
Move PTR 1 to head 2.
Move PTR 2 to head 2.
Move PTR 2 to head 2.
Move PTR 2 to head 2.
Move PTR 2 to head 1.
That's it.
And return.
Either PTR 1 or PTR 2.
So, that will be our answer.
Code is simple.
Logic is tricky.
So, if you look here.
You can see.
This loop will run for.
X plus Y plus Z times.
Yes or no guys?
What do you think?
So, is this not a single path solution?
## [57:00]
What do you think?
Is this not a single path solution?
What do you think?
You can see.
This loop will run for.
X plus Y plus Z times.
Yes or no guys?
What do you think?
So, is this not a single path solution?
What do you think?
So, is this not a single path solution?
What do you think?
You can see.
So, let's say in total.
If you had.
Let's say.
Here we have 4 nodes.
Sorry.
1, 2, 3, 4, 5.
You have 5 nodes here.
You have 1, 2, 3.
3 nodes here.
1, 2, 3, 4, 5.
5 here.
So, if you count them.
There are.
13 nodes.
1, 2, 3.
3 nodes here.
1, 2, 3, 4, 5.
## [57:30]
5 here.
Right?
So, if you count them.
There are.
13 nodes.
So, our loop will only run for 13 times.
So, this is a single path solution.
This is a single path solution.
Is this idea clear to everyone?
Any doubts?
Any questions?
Any concerns?
Easier.
But your technique.
How do you think upon this?
If you would have solved.
With the first approach.
Set.
Map.
So, that code would have been more trickier.
Ye code is more easy.
## [58:00]
How easy code is it?
That's the best thing about linked list.
You can solve.
These kind of questions in one single path.
These questions become very interesting.
And popular for interviews.
Very important.
Right?
So, till now we have discussed 3 problems.
Right?
We have discussed kth node from the end.
We have discussed middle node.
We have discussed the intersection node.
3 points.
Without finding the length.
That is the beauty of these 3 problems.
You should know the solution.
## [58:30]
That is the beauty of these 3 problems.
You should know the solution.
You should know.
Otherwise, it is impossible to do them in the interviews.
Everyone is clear till this point.
Thanks, Ravindra Rajan.
Logic is complex, but code is simple.
Yes.
But logic is complex.
Yes.
But logic is complex, but code is simple.
Yes.
But logic is complex, but code is simple.
Yes.
how will two pointers compare themselves so we are saying while they both are not equal so here vtr1 we are storing addresses right so head 1 where size case head 1 was 100, head 2 was 29 so head 1 was in the value of 100, so head 1 was in the value of 100, so technically we are not comparing the values,
## [59:00]
if we compare the values should not be equal to ptr2t value and this will lead to a wrong answer, so technically internally address he compare, because he store the address, make sense, let's take a small break for 5-10 minutes, then we will solve some more problems depending on how much you guys have energy, I have planned to solve how many more problems, 1,2,3,4 but I don't think
## [59:30]
we will be able to do all 4, let's try to solve 2 or 3, so I will meet you guys after the break in 5 minutes, it's right now 10, I will see you guys at 10-5, can we stop?
can we stop?
can we stop?
can we stop?
can we stop?
can we stop?
can we stop?
## [60:00]
can we stop?
can we stop?
can we stop?
can we stop?
can we stop?
can we stop?
can we stop?
can we stop?
can we stop?
can we stop?
can we stop?
can we stop?
can we stop?
can we stop?
can we stop?
can we stop?
can we stop?
can we stop?
Thank you.
## [60:30]
Thank you.
## [61:00]
Thank you.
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
Okay, so now let's try to solve those kind of problems in which we need to change some
links or some addresses in the linked list.
Now, we have solved problems in which we just have to do the traversals.
You find the kth node, you find the length, count how many times x is appearing in the linked list.
## [64:30]
Find the kth node from the end, find the kth node from the end, again traversal-based problems.
Find the middle node, again traversal, find the intersection, again traversal, right?
We are not modifying the list.
We are only traversing on that list, okay?
Now, we will solve some problems in which we need to actually modify the list, okay?
Okay.
So now, I will discuss about some things, right?
Let's say, guys, we have a linked list with us, okay?
Let's say, we have this linked list with us.
Have I taken the screen from the previous problem?
No?
I will add that as well, so that you guys can revise later on.
## [65:00]
Okay.
So, let's say, we have this list with us, and the next thing is null.
Last guy is null, right?
As usual, the last person is null.
Okay.
Now, let's say, if someone says, you need to insert, let's say, 20 at the front.
You will be given this head node.
You will be given, you will be asked to write a function.
Let's say, node star, insert, add head.
You are given the current list, node star, head, okay?
## [65:30]
And the new node's value that you want to insert.
You need to complete this function, okay?
So, this is the given state, and what do we want at the end is,
here, this list mein kya ho jana chahi?
End mein kya ho jana chahi?
Ek 20 node ban jahi nahi, we should have a new node 20.
And this should eventually become the head of this linked list.
This should become the head.
And yeh kisko karni chahiye point, it should point to this current head.
And now this will be our new list.
Addresses, we can bring back.
## [66:00]
So, we don't want to make any changes in the remaining nodes.
Yeh sattku same rena chahiyeh.
Like this, everything is same.
This is again at address 19.
Yeh kain let's say address ban gaya 400 per.
And this 20 should get inserted.
This is our end goal.
This is our end goal.
Guys, any idea on how we can achieve this particular thing?
What we can do?
How we can insert a new node at the head?
Ham kya gara sakte hai?
Yes, you create a new node first of all.
Yes, correct.
Guys, so in this problem, we need to insert one new node at the front.
## [66:30]
So, pahla step kya hooga?
Khi, aap yeh node memory me create taro.
And how do you create that?
You will write auto.
Give this thing a name.
New node.
Write new node jiske paas yeh value ho.
Isse kya hooga?
Ek nai node create hooga yeh memory me.
Let's say address 400 per and it has this value.
20.
Yeh step complete ho chuka hai.
And isse kya address 400.
Voh stored hai.
Ek new node naam ke variable.
In new node.
Thik hai.
Step one done.
Guys, what is the next step?
## [67:00]
Next step hamei kya gara na hai?
Abhi yeh node.
Or yeh list.
Do nho alaga alaga.
Abhi initialize.
Abhi yeh node create karo ghe.
To joh isse kya next hooga.
Voh point kar raha hooga null ko.
Next would be null.
Next would be null.
Now, what will you try to change?
Yehah se ap kya gara hooga?
What is the next step?
Correct.
You will add a link.
Aakya boloo kya new node hai.
Iska joh next hai.
Voh kya ho jana chahi hai?
New node ka next should become what?
Should become this head.
We will say.
Joh new node hai.
Uska joh next hai.
Voh kya ban jana chahi?
Voh ban jana chahi hai.
Head.
## [67:30]
As soon as we write this second line.
Kya in doon ho ke beech mein.
Ek link add ho chuka hai?
Yes.
Right.
And now.
This function should return.
The new.
Starting point of the list.
So ab list.
Kanada start hooghi?
List will start from this new node.
So just return.
New node.
From.
That's it.
That's how we can insert any new node in the beginning.
Add the front.
Chik hai?
Is this part.
Is this code clear to everyone?
Now you can say here.
Sir but we have never changed the head variable.
Yes I agree we have not changed the head.
Because what will be happening is.
## [68:00]
Let's say in the main function.
In the main function kya ho ra ho hai hai?
Let's say user already has some link list.
Uske paas already link list.
Let's say 1, 2, 3, 4, 5.
Thik hai?
Iska head hihaan pa raishuk hai.
Right.
You will say.
Insert add head.
Aap insert kar do.
20 ko add the front.
And abhi head.
Let's say isko point kar raha tha.
You update your head equal to this.
So to new head hai.
Woh yaan se return ho dai ga.
And it will store the address of the new node.
That is now 400 instead of this 100.
That's how this thing will work.
Is this insert add head function clear to everyone?
## [68:30]
That how this code is working?
How these three lines are working?
Looks good?
Yes.
Yes can you tell me how much time this code will take?
How much time is being taken by this code?
How much space is being used here?
Just for this one function call.
Everything order 1?
Yes correct.
Time will be order 1.
Space will also be order 1.
Not a problem.
Very good.
Alright guys.
Achai guys tell me.
What if initially list was empty?
If we had head null pass, will this code work?
## [69:00]
Initially, head was null.
Let's do it.
Let's do it right now.
We have null pass.
First step, you can create a new node.
Now the new node is null.
Now the new node is next.
The next node is null.
Now the new node is null.
Perfect.
Return new node.
This code can handle the empty list also.
So we don't need to write any edge case here.
This is completely fine.
Create everyone.
That how this insert add head is working?
## [69:30]
Yes.
Follow it.
So we discussed that how we can insert something at the front.
Something at the head.
Okay.
Guys, what if we were asked to delete?
What if we were asked to delete something from the head?
Delete from head.
So this time we will get only one parameter.
That is the starting point of the list.
We will not get any value.
No delete than me.
Now you can think of this like here.
We are stepper.
## [70:00]
We are stepper.
And we have to go back to here.
This part.
We will go back to this part.
Now how this can be done?
So this function should return the new head.
So head start ho raha tha.
Yehaan se.
From 400.
Now head should start from this 100.
So I can just return.
Head ka next.
Will this be correct?
Can we say, if you do main, which is the list, you can say head = delete from head, and head pass.
## [70:30]
Technically, if you initially head point here, move here, and the list ideally starts from here.
Is this code clear to everyone? Yes. But can you tell me one thing?
If we have this head here, but in memory, heat memory, can this node exist?
Yes or no? Yes, this node is still present in the memory.
## [71:00]
So, before we move ahead, we should store first of all, this head in a temporary variable.
So, auto temp = head.
Now, you can safely delete this temp.
Now, you will say, delete this temp, done.
## [71:30]
So, what happens if this node is removed from memory?
And now, you can return it.
This is the perfect approach to solve this problem.
This deletion step is very very important, especially in C++.
In other languages, this deletion will happen automatically through garbage character.
So, you don't need to worry there.
But in C++, in C language, this step is very very important, and you must be aware of this.
Is this code clear to everyone? Any doubts?
Yes, Ravinder, the interview will expect this delete if we are coding in C++.
## [72:00]
Important interview.
Do not ignore this.
But it will show that you are also concerned that what you are doing, you will delete it if it is not needed anymore.
This deletion step is very important.
Now, again guys, if we want to delete from front,
Is this function also working on order 1?
Without any problem?
Is this also working on order 1?
Yes, okay, good.
So, we have seen how we can perform operations at the front.
## [72:30]
Delete be inserted.
Now, let's say we want to perform similar operations on kth node.
Let's say we are given a list.
Let's say what we are asked here is.
Let's say insert a node at kth position.
Let's say here we want to insert 15 at third place.
We are required to insert 15 at third place.
## [73:00]
We want to insert 15 at third place.
So, what can be the steps to start?
We want to insert 15 at third place.
We want to insert 15 at third place.
So, what can be the steps?
So, we want to insert 15 at third place.
We want to insert 15 at third place.
So, we want to insert 15 at third place.
We want to insert 15 at third place.
So, what can be the steps to do that?
We want to insert 15 at third place.
So, we want to insert 15 at third place.
Insert 15 at third place.
So, what can be the steps to make this thing possible?
## [73:30]
How we can achieve this thing?
Any ideas, anyone?
We must have a stop at k-1.
Yes.
Link between.
Correct.
Correct.
Correct.
So, you can see here.
So, what we are saying is.
What we are saying is.
We want to insert 15 at k-1.
Yes or no?
We want to insert 15 at k-1.
Right?
So, we want to insert 15 at third place.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
## [74:00]
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
## [74:30]
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
So, we want to insert 15 at k-1.
Right?
First of all, you get this node.
Second thing.
You need to insert a new node.
So, before you insert a new node, you should create a new node first.
So, how to create it?
You will write here.
Auto new node equal to new node with this value.
## [75:00]
Isse kya hua?
Memory me maare paas ye cheese band chuki hai.
We have this thing with us.
Amare paas ye already a chuka hai.
Iska next tabhi null banao ga.
By default.
Is everyone fine till this point?
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
## [75:30]
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
## [76:00]
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
## [76:30]
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
That here sab loo clear hai.
## [77:00]
That here sab loo clear hai.
Which is perfect.
Now we have formed the new connection.
We can break the old one now.
Now we can say, we can safely say.
Previous connection kaya bana doa.
Make it new node.
Make it new node.
And return finally the head node itself.
Isse kya ho ga?
Ye connection na finally break hua.
And remove.
That's how we have formed.
We have inserted this 15 here.
That's a very important life advice as well.
## [77:30]
It has some deeper meanings also if you try to focus on this.
But I hope this makes sense to everyone.
You must have an offer.
Or some offers.
Right.
Before you break up.
You should have.
Right.
Okay.
All right.
So very important.
Is this part clear to everyone?
Should this code always work?
So who said DSA is not helpful in real life?
Yeo kaam toa raha na.
Right.
Right.
Right?
Okay.
Thay abh isme eek edge case.
What can be that edge case?
Okay.
Let's tell me what if.
I say.
Kyaar.
Is function main set insert at kth position.
## [78:00]
Head.
Kuch abhi list na amare paas.
Man he has.
Man he has.
Man he has.
I have.
I have.
I say.
Kyaar.
Is function main set insert at kth position.
Head.
Kuch abhi list na amare paas.
Man he has.
Man he has.
Man he has.
Insert kardou aap zero par.
Zero basically it says one par.
One means.
Khi aap koos ko head par hi insert karna hai.
To will this function handle the head case.
Khi jab humko head par insert karna hai.
Agar humko head par insert karna hai.
## [78:30]
That means.
Agar humko yahaan par kuch insert karna hai.
Us case mein previous to null a jae ga.
Previous to us koos ho ga hi nahi.
And it can cause some problems here.
It can cause some problems here.
Right.
Toh.
Ye function work nahi kare ga.
Jab k zero a jae ga.
Sorry.
K jab bun a jae ga.
Khi aap ko head par insert karna hai.
At first place.
You should call.
The previous function that you have written.
Which is.
This one.
Insert at head.
Heed.
Pass head.
And value.
K pata ame ban hai.
Toh.
We can say.
This logic should work.
This logic should work.
## [79:00]
This logic should work.
This logic should work.
This logic should work.
If k is valid.
If k is valid.
This logic should work.
This logic should work.
If k is valid.
If k is valid.
This logic should work.
Okay.
So, I hope everyone is getting some gist of this ki.
Ideally may karna kya cha rahe hain.
Okay.
So, we have one question on lead code.
That says.
Design linked list.
Okay.
There we have to build our own complete linked list.
Where we have to write these functions.
Get index.
This will teach us a lot of things.
Okay.
So, you can give it a time.
This logic should work.
This logic should work.
Okay.
So, I hope everyone is getting some gist of this ki.
## [79:30]
Ideally may karna kya cha rahe hain.
Okay.
So, we have one question on lead code.
That says.
Design linked list.
Okay.
There we have to build our own complete linked list.
Where we have to write these functions.
Get.
Index.
I mean, tell me what value is in case mode.
Add at head.
Add at tail.
Add at index.
We have discussed head.
And last one is delete at index.
So, in the next class we will try to implement this whole linked list from scratch.
We will try during the weekend if you want.
Okay.
I had to discuss some more problems.
But I think time is already up.
And I think you guys are already tired.
Okay.
So, I will share these slides.
You can attempt these problems.
## [80:00]
From various platforms.
You can open from lead code or GFG.
And give them a try.
We will continue from here.
In the next class.
Next week.
On Tuesday.
Okay.
Is that fine with everyone?
I will share the link of these slides as well.
You can give them a try.
Okay.
Yes.
Chachi says one more question.
Yes.
I think if you want we can do one more question.
A simple small question that we can do.
Can we do one more?
One minute.
Everyone is in.
Okay.
Good.
So, this is a very interesting question.
Okay.
So, this problem is delete node in the linked list.
## [80:30]
So, we have a linked list.
So, we have a linked list given.
This is a buddy list.
This is a buddy.
This is a buddy.
This is a buddy.
This is a buddy.
This is a buddy.
This is a buddy.
This is a buddy.
It's a buddy.
It's a buddy.
It's a buddy.
It's a buddy.
So,
So,
Otherwise,
you will get the idea.
In this problem.
Memory
we have linked list.
We have given it.
We have given it.
We are given the address of this node.
## [81:00]
And our target is to delete this node.
So, ideally, what do we want?
Is to delete this node in the linked list.
So, ideally, what do we want?
Is to delete this node in the linked list.
So, what do we want?
Is to delete this 5.
You should just make changes in the given linked list itself.
So, end of this 3 should be removed.
We should get this kind of list.
We should get this kind of list too.
So, we should get this kind of list too.
So, we have to get this kind of list too.
So, we have to get this kind of list too.
So, we have to get this kind of list too.
So, we have to get this kind of list too.
So, we have to get this kind of list too.
So, we have to get this kind of list too.
So, we have to get this kind of list too.
So, we have to get this kind of list too.
So, we have to get this kind of list too.
So, we have to get this kind of list too.
So, we have to get this kind of list too.
So, we have to get this kind of list too.
So, we have to get this kind of list too.
So, we have to get this kind of list too.
## [81:30]
So, guys, any idea on how we can solve this problem?
We just have to delete this node.
And we just have to delete this node.
And we just have to delete this node.
And we just have to delete this node.
And we just have to delete this node.
And we just have to delete this node.
And we just have to delete this node.
And we just have to delete this node.
We just have to delete this node.
And we just have to delete this node.
And we just have to delete this node.
And we just have to delete this node.
So, we just have to delete this node.
And we just have to delete this node.
And we just have to delete this node.
## [82:00]
And we just have to delete this node.
And we just have to delete this node.
And we just have to delete this node.
And we need to delete this.
But we just have to delete this node.
And we just have to delete this node.
And we just have to delete this node.
And we just have to delete this node.
And we just have to delete this node.
And we need to delete this node.
But we just have to delete this node.
But we just have to delete this node.
And we need to delete this node.
But we just have to delete this node.
But we just have to delete this node.
And we need to delete this node.
But we just have to delete this node.
And we need to delete this node.
But we just have to delete this node.
So, we just have to delete this node.
So, we just have to delete this node.
So, we just have to delete this node.
So, we just have to delete this node.
So, we have to change the next for this.
So, we have to change the next for this.
So, we have to change the next for this.
So, we have to change the next for this.
So, we have to change the next for this.
So, we have to change the next for this.
## [82:30]
So, we have to change the next for this.
So, we have to change the next for this.
So, we have to change the next for this.
So, we have to change the next for this.
So, we have to change the next for this.
So, we have to change the next for this.
So, we have to change the next for this.
So, we have to change the next for this.
So, we have to change the next for this.
So, we have to change the next for this.
So, we have to change the next for this.
So, we have to change the next for this.
So, we have to change the next for this.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
## [83:00]
So, Manish, it is not possible to reach the previous.
Ramitram, head nahi diya hai.
Head bhi nahi diya hai.
So, we have to change the next value.
In this problem,
we have just given the node
that we have to delete.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
## [83:30]
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
## [84:00]
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
## [84:30]
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
## [85:00]
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
## [85:30]
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
## [86:00]
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
## [86:30]
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
## [87:00]
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
## [87:30]
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
## [88:00]
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
## [88:30]
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
Okay, so, Rishabh, one thing we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, there is no intersection.
So, in the same code itself, what we can say?
You can say, if you have to change the next value.
## [89:00]
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
We have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
## [89:30]
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
## [90:00]
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
## [90:30]
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
## [91:00]
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, some time, it heats up a lot.
So, there are some technical issues going on.
But I will try, if it is resolved,
then yes, I can shift back to the iPad.
I also prefer teaching there.
## [91:30]
It's easier to teach.
Here, there are many times.
I think the link list will take another two days minimum.
Yes.
If you guys want, we can complete in one class also.
But I would want two classes.
So, we have to change the next value.
We have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we can change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
## [92:00]
So, we have to change the next value.
So, we have to change the next value.
We have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
## [92:30]
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
## [93:00]
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
## [93:30]
So, we have to change the next value.
So, we have to change the next value.
So, we have to change the next value.
So, let me know.
Okay.
Take care everyone.
Bye-bye.
Good night.
Take care.
See you guys next week.
## [94:00]
Bye-bye.
## [94:30]
Bye-bye.
## [95:00]
Bye-bye.
## [95:30]
Bye-bye.
## [96:00]
Bye-bye.
## [96:30]
Bye-bye.
## [97:00]
Bye-bye.
## [97:30]
Bye-bye.
## [98:00]
Bye-bye.
## [98:30]
Bye-bye.
## [99:00]
Bye-bye.
Bye-bye.
## [99:30]
Bye-bye.
Bye-bye.
## [100:00]
Bye-bye.
Bye-bye.
## [100:30]
Bye-bye.
Bye-bye.
## [101:00]
Bye-bye.
Bye-bye.
## [101:30]
Bye-bye.
Bye-bye.
## [102:00]
Bye-bye.
Bye-bye.
## [102:30]
Bye-bye.
Bye-bye.
## [103:00]
Bye-bye.
Bye-bye.
## [103:30]
Bye-bye.
Bye-bye.
## [104:00]
Bye-bye.
## [104:30]
Bye-bye.
## [105:00]
Bye-bye.
Bye-bye.
## [105:30]
Bye-bye.
Bye-bye.
## [106:00]
Bye-bye.
Bye-bye.
## [106:30]
Bye-bye.
Bye-bye.
## [107:00]
Bye-bye.
Bye-bye.
## [107:30]
Bye-bye.
Bye-bye.
## [108:00]
Bye-bye.
Bye-bye.
## [108:30]
Bye-bye.
Bye-bye.
## [109:00]
Bye-bye.
## [109:30]
Bye-bye.
Bye-bye.
## [110:00]
Bye-bye.
Bye-bye.
## [110:30]
Bye-bye.
Bye-bye.
## [111:00]
Bye-bye.
Bye-bye.
## [111:30]
Bye-bye.
Bye-bye.
## [112:00]
Bye-bye.
Bye-bye.
## [112:30]
Bye-bye.
Bye-bye.
## [113:00]
Bye-bye.
Bye-bye.
## [113:30]
Bye-bye.
Bye-bye.
## [114:00]
Bye-bye.
Bye-bye.
## [114:30]
Bye-bye.
Bye-bye.
## [115:00]
Bye-bye.
Bye-bye.
## [115:30]
Bye-bye.
Bye-bye.
## [116:00]
Bye-bye.
Bye-bye.
## [116:30]
Bye-bye.
Bye-bye.
## [117:00]
Bye-bye.
Bye-bye.
## [117:30]
Bye-bye.
Bye-bye.
## [118:00]
Bye-bye.
Bye-bye.
## [118:30]
Bye-bye.
Bye-bye.
## [119:00]
Bye-bye.
Bye-bye.
## [119:30]
Bye-bye.
Bye-bye.
## [120:00]
Bye-bye.
## [120:30]
Bye-bye.
Bye-bye.
## [121:00]
Bye-bye.
Bye-bye.
## [121:30]
Bye-bye.
Bye-bye.
## [122:00]
Bye-bye.
Bye-bye.
## [122:30]
Bye-bye.
Bye-bye.
## [123:00]
Bye-bye.
Bye-bye.
## [123:30]
Bye-bye.
Bye-bye.
## [124:00]
Bye-bye.
Bye-bye.
## [124:30]
Bye-bye.
Bye-bye.
## [125:00]
Bye-bye.
Bye-bye.
## [125:30]
Bye-bye.
Bye-bye.
## [126:00]
Bye-bye.
Bye-bye.
## [126:30]
Bye-bye.
Bye-bye.
## [127:00]
Bye-bye.
Bye-bye.
## [127:30]
Bye-bye.
Bye-bye.
## [128:00]
Bye-bye.
Bye-bye.
## [128:30]
Bye-bye.
Bye-bye.
## [129:00]
Bye-bye.
Bye-bye.
## [129:30]
Bye-bye.
Bye-bye.
## [130:00]
Bye-bye.
Bye-bye.
## [130:30]
Bye-bye.
Bye-bye.
## [131:00]
Bye-bye.
Bye-bye.
## [131:30]
Bye-bye.
Bye-bye.
## [132:00]
Bye-bye.
Bye-bye.
## [132:30]
Bye-bye.
Bye-bye.
## [133:00]
Bye-bye.
Bye-bye.
## [133:30]
Bye-bye.
Bye-bye.
## [134:00]
Bye-bye.
Bye-bye.
## [134:30]
Bye-bye.
Bye-bye.
## [135:00]
Bye-bye.
Bye-bye.
## [135:30]
Bye-bye.
Bye-bye.
## [136:00]
Bye-bye.
Bye-bye.
## [136:30]
Bye-bye.
Bye-bye.
## [137:00]
Bye-bye.
Bye-bye.
## [137:30]
Bye-bye.
Bye-bye.
## [138:00]
Bye-bye.
Bye-bye.
## [138:30]
Bye-bye.
Bye-bye.
## [139:00]
Bye-bye.
Bye-bye.
## [139:30]
Bye-bye.
Bye-bye.
## [140:00]
Bye-bye.
Bye-bye.
## [140:30]
Bye-bye.
Bye-bye.
## [141:00]
Bye-bye.
Bye-bye.
## [141:30]
Bye-bye.
Bye-bye.
## [142:00]
Bye-bye.
Bye-bye.
## [142:30]
Bye-bye.
Bye-bye.
## [143:00]
Bye-bye.
Bye-bye.
## [143:30]
Bye-bye.
Bye-bye.
## [144:00]
Bye-bye.
## [144:30]
Bye-bye.
Bye-bye.
## [145:00]
Bye-bye.
Bye-bye.
## [145:30]
Bye-bye.
Bye-bye.
## [146:00]
Bye-bye.
Bye-bye.
## [146:30]
Bye-bye.
Bye-bye.
## [147:00]
Bye-bye.
Bye-bye.
## [147:30]
Bye-bye.
Bye-bye.
## [148:00]
Bye-bye.
Bye-bye.
## [148:30]
Bye-bye.
Bye-bye.
## [149:00]
Bye-bye.
Bye-bye.
## [149:30]
Bye-bye.
Bye-bye.
## [150:00]
Bye-bye.
Bye-bye.
## [150:30]
Bye-bye.
Bye-bye.
## [151:00]
Bye-bye.
Bye-bye.
## [151:30]
Bye-bye.
Bye-bye.
## [152:00]
Bye-bye.
Bye-bye.
## [152:30]
Bye-bye.
Bye-bye.
## [153:00]
Bye-bye.
Bye-bye.
## [153:30]
Bye-bye.
Bye-bye.
## [154:00]
Bye-bye.
Bye-bye.
## [154:30]
Bye-bye.
## [155:00]
Bye-bye.
Bye-bye.
## [155:30]
Bye-bye.
Bye-bye.
## [156:00]
Bye-bye.
Bye-bye.
## [156:30]
Bye-bye.
Bye-bye.
## [157:00]
Bye-bye.
Bye-bye.
## [157:30]
Bye-bye.
Bye-bye.
## [158:00]
Bye-bye.
Bye-bye.
## [158:30]
Bye-bye.
Bye-bye.
## [159:00]
Bye-bye.
Bye-bye.
## [159:30]
Bye-bye.
Bye-bye.
## [160:00]
Bye-bye.
Bye-bye.
## [160:30]
Bye-bye.
Bye-bye.
## [161:00]
Bye-bye.
Bye-bye.
## [161:30]
Bye-bye.
Bye-bye.
## [162:00]
Bye-bye.
Bye-bye.
## [162:30]
Bye-bye.
Bye-bye.
## [163:00]
Bye-bye.
Bye-bye.
## [163:30]
Bye-bye.
Bye-bye.
Bye-bye.
## [164:00]
Bye-bye.
## [164:30]
Bye-bye.
## [165:00]
Bye-bye.
Bye-bye.
## [165:30]
Bye-bye.
Bye-bye.
## [166:00]
Bye-bye.
## [166:30]
Bye-bye.
## [167:00]
Bye-bye.
Bye-bye.
## [167:30]
Bye-bye.
Bye-bye.
## [168:00]
Bye-bye.
## [168:30]
Bye-bye.
## [169:00]
Bye-bye.
Bye-bye.
## [169:30]
Bye-bye.
Bye-bye.
## [170:00]
Bye-bye.
## [170:30]
Bye-bye.
## [171:00]
Bye-bye.
Bye-bye.
## [171:30]
Bye-bye.
Bye-bye.
## [172:00]
Bye-bye.
## [172:30]
Bye-bye.
## [173:00]
Bye-bye.
Bye-bye.
## [173:30]
Bye-bye.
Bye-bye.
## [174:00]
Bye-bye.
Bye-bye.
## [174:30]
Bye-bye.
Bye-bye.
## [175:00]
Bye-bye.
Bye-bye.
## [175:30]
Bye-bye.
Bye-bye.
## [176:00]
Bye-bye.
Bye-bye.
## [176:30]
Bye-bye.
Bye-bye.
## [177:00]
Bye-bye.
Bye-bye.
## [177:30]
Bye-bye.
Bye-bye.
## [178:00]
Bye-bye.
Bye-bye.
## [178:30]
Bye-bye.
Bye-bye.
## [179:00]
Bye-bye.
Bye-bye.
## [179:30]
Bye-bye.
Bye-bye.
## [180:00]
Bye-bye.
Bye-bye.
## [180:30]
Bye-bye.
Bye-bye.
## [181:00]
Bye-bye.
## [181:30]
Bye-bye.
Bye-bye.
## [182:00]
Bye-bye.
Bye-bye.
## [182:30]
Bye-bye.
Bye-bye.
## [183:00]
Bye-bye.
Bye-bye.
## [183:30]
Bye-bye.
Bye-bye.
## [184:00]
Bye-bye.
Bye-bye.
## [184:30]
Bye-bye.
Bye-bye.
## [185:00]
Bye-bye.
Bye-bye.
## [185:30]
Bye-bye.
Bye-bye.
## [186:00]
Bye-bye.
Bye-bye.
## [186:30]
Thank you.
