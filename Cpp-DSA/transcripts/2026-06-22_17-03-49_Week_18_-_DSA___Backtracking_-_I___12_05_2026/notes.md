# Week 18 - DSA | Backtracking - I | 12/05/2026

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
Yes.
Great.
So, has everyone completed the recursion assignments?
Yes.
Amazing.
Amazing.
So, today we will be unlocking a new category of problems.
Today we will solve a very new category of problems.
Can everyone see my screen as well?
Can everyone see my screen as well?
Can everyone see my screen as well?
Yes?
Great.
So, guys, I will not waste much time.
We will start directly with the problem statement.
Okay?
So, let's see.
The first problem is, climb stairs.
Okay?
So, imagine, you are somewhere standing on the ground floor.
## [02:30]
Okay?
And you want to reach, let's say, this topmost stair.
In this case, it is just three.
We want to climb these three stairs.
Okay?
So, you have a capability of either taking a jump of one.
Or you can take a jump of two as well.
Okay?
So, at every step, you have two choices.
Either you can make a jump of one.
Okay?
Or you can take a jump of two.
So, if you want, let's say, to climb three stairs.
There are three stairs.
So, one, two, and three.
So, if you want to climb three stairs.
So, one possibility can be that first you take a jump of one.
Again a jump of one.
Again a jump of one.
## [03:00]
Right?
Can you guys tell me one more possibility?
Apart from one, one, one, one.
What option do we have?
What other option do we have?
Yes, we can do one, two also.
We can do, first take a jump of one.
Then take a jump of two from one.
Okay?
Alright.
Any other possibility?
Any other possibility?
Yes, two, one.
Right?
So, one, two, and two, one will be treated differently.
So, we have to print both of them.
Okay?
Two, one.
Yes, any other possibility?
Any other possibility?
Yes, two, one.
Right?
So, one, two, and two, one will be treated differently.
So, we have to print both of them.
Okay?
Two, one.
Yes, any other possibility?
## [03:30]
for n = 3? Any other possible way? No, right? There are 3 possible ways. Okay, so let's try
to solve for n = 4. What if we had 4 stairs? Let's say we had 4 stairs. Now, what answers
can you think of? All 1s, right? Perfect. Take a jump of 1, 1, 1, 1 again, right? So
one way can be this, all 1s. Okay? Anything else you can think of? Yes, perfect. We can
have 1, 1, then 2. We can have 1, 2, 1. We can have 2, 1, 1. We can have 2, 2 as well.
## [04:00]
Right? So these are some possible ways to climb 4 stairs that first we take a jump of 1, 1,
1, 1, or one way can be 1, 1 and then 2, or 1, then 2, then 1, or jump of 2, then 1, then
1, or a jump of 2 and a jump of 2. Right? So there can be a lot of possibilities. Yes?
So our problem is, our goal is to print all possible paths. Print all possible paths.
Okay? This n can increase with time. Okay? If n becomes 5, we will have more possibilities
## [04:30]
and so on. Okay? So is everyone here with the problem statement that what we are trying
to solve? Yes? Some questions here? Great. So now, let's see how we can solve this kind
of problems. How we can solve these kind of problems. Okay? So you look here that initially
you will start from 0th floor, right? You will see, initially you are on ground floor,
that is 0. Okay? Let's first solve for n equal to 3. Let's first solve for n equal to 3.
Initially, I'm 0. Right? Initially, you are at this point. Initially, you are here at this
## [05:00]
point. Right? Guys, on ground floor, what choices do you have? What choices do you have at this
point? Either you can take a jump of 1 or you take a jump of 2. Right? You will have
2 choices at this point. Perfect. So from 0, from 0, we can either go to 1 by taking a jump
of 1 or we can reach 2 by taking a jump of 2. Okay? This is what we have done. We have
taken a jump of 1 here. Jump of 1 and jump of 2 here. Perfect. Now, guys, when we reach
1, when we reach 1, when we reach 1, at this point, will we not have again 2 options, 2 choices
## [05:30]
here. Again, you can take a jump of 1 or you can take a jump of 2. Again, 2 possibilities.
Right? So from this 1, where you can go? From this 1, where you can go? Either, either you
go to 2 by making a jump of 1 again. Yes? Or you can reach 3 by making a jump of 2. Yes?
Okay. Great. Now, if you look here, you have already reached 3 here. So, you have already
reached 3 here. So, we can say one possible way can be jump of 1 and jump of 2. This is
## [06:00]
one of the possible ways. Right? Here you have reached at 2. Here you have reached 2. So, guys,
add 2. How many choices do you have? Add 2. How many choices do you have? Let's say
you reached 1 and 2 and we are solving for 3 right now. So, I will remove this here for
now. Okay. So, we have reached 2 guys. We have reached 2 here. Now, again, we will have
2 choices. Make a jump of 1 or make a jump of 2. But guys, if we make a jump of 2, we
can never come back here. This will get skipped out. This will get skipped out. And we will
exceed the limit. Yes? So, even if… So, let's make 2 cases again here. So, from
## [06:30]
2, you can again make 2 choices. First choice is that you make a jump of 1, you will reach
3. You will reach 3 from there. That is again what we wanted. Right? It's again what we
wanted. Okay? If you make a jump of 2 at this point, you will eventually cross 3. You will
reach 4. And this will become an invalid path. This will become an invalid path. So, this
should not be included. Right? Same here as well. When you have reached 2, you will have
2 choices. Either you will make a jump of 1 or a jump of 2. And you will get this
same choice diagram. We will get this same choice diagram. Now, by looking at this diagram,
## [07:00]
can we say our first possible way can be this 1, 1, 1. Right? One possible way can be
this 1 and 2. Right? One possible way can be this 2 and this 1. Yes? That's what we have
listed here. Okay? So, is everyone getting this choice diagram?
How are we making this choice diagram? Yes? Great. Let's make a choice diagram for n equal
to 4 as well. For more clarity, let's make a choice diagram for n equal to 4 as well. Let's
say we are solving for n equal to 4. Initially, you will start at 0. Now from 0, how many choices
## [07:30]
will you have? Two choices. We have ground floor per home. You are on ground floor, you
want to reach this n. n is 4 in this case now. n is 4 now. So, here you can make a jump
of 1 or you can make a jump of 2. Okay? So, if you make a jump of 1, you will reach 1. If
you make a jump of 2, you will reach 2. Great. Here you made a jump of 1. Here you made a jump
## [08:00]
of 2. Okay. Now when you reach 1, again you will have two choices. Either you make a jump
of 1 or you make a jump of 2. If you make a jump of 1, you will reach 2. If you make a jump
of 2, you will reach 3. Okay. So, I will copy this again. Right? Okay. Now when you have
reached 2, again you will have two choices. Make a jump of 1 or you will reach 3. If you
make a jump of 1, you will reach 3. If you make a jump of 2, you will reach 4. Great.
We want you to reach 4. This is one of the possible ways. So, let's make green. All right.
## [08:30]
Now when you reach 3, again you will have two choices. Make a jump of 1 or a jump of 2. If
you make a jump of 1 here, you will reach 4. That's great. Again a green point. If you
made a jump of 2 at this point, something bad will happen guys here. You will cross this
4. You will reach 5. That is an invalid thing that we don't want. So, this path should not
be included. Okay. Now, here we can stop. This part is covered. This part is covered. Okay.
## [09:00]
When we have reached 3, again we will have two choices. Jump of 1 or jump of 2. So, the
same thing will come here as well. The same thing will come here as well. So, I just copy this.
Okay. When you have reached 2, from 2, again you have two choices. Jump of 1 or jump of 2. So,
this again, choice diagram will come. Same thing will come here as well. So, I just copy this
again. So, is everyone getting this idea? Let's see what is happening. So, when we
## [09:30]
started. So, I will just move this little bit here. So, we started from a 0, right? From 0, we have two choices. Make a jump of 1 or a jump of 2. Again, jump of 1, jump of 2.
So we started from 0, right? From 0 we have two choices, make a jump of 1 or a jump of 2. Again, jump of 1, jump of 2. Again, jump of 1, jump of 2, right? So the things that are marked in green, where we have reached the destination, we have included all those paths. Yes, one path can be 1, 1, 1, 1. Yes, one path can be 1, 1, 2. Great. One path can be 1, 2, 1. Great. All greens are covered.
## [10:00]
from here 2 and 2 from this 2 and 2 will reach 4 and 2 1 1 will reach 4. Any doubts on this?
Is this diagram making sense to everyone? Yes. So at every point you will have two choices.
Every point you will have two choices that will take to your future stare and again there
also you will have two choices. Okay. Now the challenging part is how will you code this?
## [10:30]
So if you try to solve using loops, this will become extremely complicated, this will become
extremely complicated.
So this thing will become very difficult.
So let's see, let's see.
If we try to solve it with recursion, let's try to solve it with recursion, okay.
So what we'll do is, what we'll do is, we'll say, we'll write a function f, we'll write
a function f, which will help us solve this problem.
Let's maintain currently we are at 0, we'll move to 1, then 2 and so on, and where we
## [11:00]
want to reach.
This stores the current location and where we want to reach.
Okay, now, in the main function, what I'll do is, in the main function, I'll call f of
0.
I'll take the input of n, I'll take the input of n, we'll say initially we are on 0 and we
want to reach n, and we want to reach n.
Okay, so guys, currently around 0, you will have two choices.
Either you make a jump of 1 or you make a jump of 2.
## [11:30]
Either you make a jump of 1 or you make a jump of 2.
Either you make a jump of 1 or you make a jump of 2.
Now tell me guys one thing, if you make a jump of 1, if you make a jump of 1, what will change
here?
What will change here?
Will this current becomes current plus 1?
Will the location increase by 1?
Yes.
So we'll say, now make a function call to f current plus 1 and still we want to reach
## [12:00]
n.
Okay?
Guys, if you make a jump of 2, we'll say, okay, if we make a jump of 2, the new cell will
be or the new cell will be current plus 2 and still we want to reach n.
Still we want to reach n.
Okay?
Is everyone able to understand these two function calls?
If you make a jump of 1, make current plus 1, jump of 2, make current plus 2.
Okay.
Now, next part is, when do we stop this recursion?
When do we stop this recursion?
One is that we reach the required cell, we reach the required cell finally.
## [12:30]
So one way can be that we do 1, 1, 1, 1 and we reach here.
Okay?
We'll see how we can print this part, how we can print this part, we'll look at that.
But when current reaches n, we'll say, we should print the path, we should print the path,
whatever we will be doing in a few moments, if we should print this part, if we have reached
exactly n, if we have reached exactly n.
Okay?
And return after that.
And return after that.
Okay?
Okay.
Yes, it is also possible that when we make a jump of 2, let's say we were on this 3 and
if we made a jump of 2, we have exceeded n, we have exceeded n.
In that case also, we should stop the recursion.
## [13:00]
In that case also, we should stop the recursion.
But that path is not valid.
If current is n, do not print any path, just return.
Just return from.
Just return from.
Just return.
Okay?
Are you guys getting a bit of an idea that what we are trying to do here?
Okay, we had two options.
So, we have made two functions.
We have made two function calls.
Yes?
So, what do we have to do here?
Great.
Okay?
Great.
Now, guys, the next thing we have to understand is, how we will store this path?
Next thing is, how we will store this path, that one, one, one, one and so on.
## [13:30]
Okay?
So, for this, we will create a vector or an array list or a list, right?
We want to create a dynamic array.
So, in C++, we have vectors.
So, I am just writing the pseudo code.
So, I will just say, I will create an empty vector, like path, which is initially empty.
Okay?
Initially, path is empty.
You can also pass, you can also create this path in the main function.
Okay?
And pass this path also in the function.
Also pass this path in the function.
It is an empty list right now, or a vector or an array list.
So, you will receive a path here.
This will be a vector in C++.
I am writing a vector.
Okay?
## [14:00]
Path.
Now, when you make a jump of one, that means, this one will get added into your path.
So, I will do path.pushback or path.append one.
Here one, our path has added.
Correct?
When you come back from this function call, you should remove this one from the path.
Why I remove?
I will tell you in a moment.
But just remove it for now.
Similarly, when you will try to make a jump of two, you will say, okay.
If I make a jump of two, so path should include two.
Path should include two.
And when you come back, do path.portback.
Okay?
## [14:30]
And when you have reached n, when you have reached n, you can print this path.
You can print the path here by just running a loop over this list or a vector.
That's it.
That's it.
Okay?
Now, let's do a dry run and understand that how this code will exactly work.
How this code will exactly work.
Let's understand that.
Okay?
So, initially, we take n as the input.
Let's say we are solving for n equal to 3 first.
Let's solve for n equal to 3 first.
Let's solve for n equal to 3 first.
And then we'll solve for n equal to 4 as well.
Okay?
## [15:00]
Okay.
So, how do we start?
We say n is 3.
Initially, our path is what?
Path is empty right now.
Path is empty right now.
Okay.
Great.
Okay.
So, we start.
Initially, we are on this point.
Initially, we are on this point.
Yes.
At current is 0.
N is always same.
You know?
And path is this vector.
N is this 3.
We have not reached the destination later.
Is current more than n?
No.
So, we come here.
We say first option.
What is the first option that we have?
That is, make a jump of 1.
Okay.
So, we make a jump of 1.
So, in your path you will have 1.
In your path you will have 1.
Great.
## [15:30]
And you say f of current plus 1.
So, from this 0, where do you reach now?
Where do you reach?
You reach at this location.
You reach at this location.
You have reached here.
Okay?
You have reached on this particular location.
Now, current is 1.
Again, you come here.
Is current n?
No.
Is current more than n?
No.
Again, you will have two options.
First option is you make a jump of 1.
So, path becomes 1 when you put it here.
And then do current plus 1.
So, from 1 you will now reach 2.
From 1 you will now reach 2.
Great.
Now, current is 2.
Is current equal to n?
No.
Is current more than n?
No.
Again, you will have two options.
First option is you make a jump of 1.
So, path becomes 1 when you put it here.
And then do current plus 1.
## [16:00]
So, from 1 you will now reach 2.
From 1 you will now reach 2.
Great.
Now, current is 2.
Is current equal to n?
No.
Is current more than n?
No.
You come here.
Again, two possibilities.
First you make a jump of 1.
So, you put 1 into the path.
Great.
And now you go to, now you go to current plus 1.
So, from here you will now reach here.
Great.
Yes.
Now we have reached n.
We have reached 3.
Yes.
Now we can print this path.
Now we can print this path.
Yes.
Is this first path clear to everyone?
How we are able to print the first path?
Yes.
## [16:30]
Now the interesting things will come here.
We have printed this.
Now we return back.
Now we return back to this line.
Then we said f current plus 1 n.
We have come back.
Now we will remove this 1 from the path.
Now we will remove this 1 from the path.
Okay.
And now we will say.
Let's try to make a jump of 2 now.
Let's try to make a jump of 2 now.
If we try to make a jump of 2 now.
So, in the path we will add 2.
We will push back 2.
And we go to current plus 2.
## [17:00]
So, 2 has reached 4.
Which is more than n.
So, you say now you will not get any valid path.
So, just return.
So, when you come back here.
Again you pop back 2.
Again you pop back this 2.
Okay.
So, all this part has been explored.
All this part has been explored.
You go back.
This part is done.
Current equal 2 is done.
So, you go back.
So, from this 1.
From this 1.
You said.
Make a jump of 1 and go to 2.
Now you will pop back this 1 from here.
Now you will pop back this 1 from here.
And see.
Now we will try to make a jump of 2.
And you go to 3.
You go to this 3 here.
## [17:30]
3.
Again we have reached the destination.
Again print this path.
Again print this path.
So, till this point.
1, 1, 1 has been printed.
And 1, 2 has been printed.
Amazing.
Now you go back from here.
You go back from here.
Okay.
When you come back.
You pop back this 2.
You pop back this 2.
And for this 1.
We have covered all the cases.
Now you go back to this 0.
Now you go back to this 0.
Okay.
Now we have on 0.
We have tried making a jump of 1.
This part is covered.
This part is covered.
Right.
We will say.
Now remove 1 from your path.
Now remove 1 from your path.
And try to make a jump of 2.
Try to make a jump of 2.
So, in your path you will push back 2.
## [18:00]
And you will move 2.
2.
You will move 2.
2.
Add 2.
Add 2.
Add 2.
You will have again 2 choices.
Make a jump of 1 or jump of 2.
So, this part will be ignored.
Because it is.
They are not true.
So, add this.
You will move 2.
Add 2.
That is.
They are not true.
So, add this.
You will make a jump of 1.
So, you will reach 3.
So, we will say.
You will push back 1.
You will reach 3.
Now you print this path.
So, you will print 2 and 1 as well.
And you go back.
Okay.
Now you will remove this 1 from the path.
Remove this 1 from the path.
You go back.
## [18:30]
Remove this 1.
Now try making a jump of 2.
So, you make a jump of 2.
It exceeds n.
It exceeds n.
So, we return.
We return.
We return.
And pop back.
And pop back.
And pop back.
Right.
So, we go back again.
We go back again.
And remove this 2sv.
Remove this 2sv.
Again the path has become empty.
And we return back to the main function.
And we return back to the main function.
Okay.
Is this code.
Is this idea.
Making sense to everyone.
That what we are trying to do here.
Crystal clear.
Amazing.
Right.
## [19:00]
Are you able to realize.
That recursion has made this problem so easy.
Yes.
That at this location.
We just make 2 calls.
Two options.
First jump of 1.
Jump of 2.
Jump of 2.
Jump of 2.
When to stop.
When to stop.
Or you exceed n.
Or you exceed n.
Okay.
Is this clear to everyone.
Yes.
Return part is a bit busy.
Okay.
Okay.
You will get used to this.
You will get used to this.
Don't worry.
Okay.
So, I will write the code for this very quickly.
So.
Or is everyone clear with the code.
Any doubts in this point.
Clear.
Code is clear.
## [19:30]
Code is clear.
Right.
Code is clear.
What is the intuition.
Like in recursion.
It was believing.
Right.
Why 2 times pop.
Why 2 times pop.
So, what I will do is.
I will move to python tutor.
Because this is the most crucial part of the class.
Okay.
We can spend 10 minutes more on this.
But.
Then the rest of the journey will be quite easy.
Okay.
So, I will write a function f.
I will say currently we are on ground floor 0.
And we want to reach for example 3.
Okay.
And I will maintain a path as well.
I will say vector int path.
I will pass this path from here.
Okay.
Now in this case.
I will write the function f.
I will say currently we are on ground floor 0.
And we want to reach for example 3.
Okay.
## [20:00]
And I will maintain a path as well.
I will say vector int path.
I will pass this path from here.
Okay.
Now in this case.
I will write a function f.
So, I will write a function f.
I will write a function f.
I will write a function f.
Where we want to reach and what is the current path.
Can we set any step?
At any step we will have two choices.
We will have two choices.
Either you make a jump of one here.
Or you make a jump of two here.
Right.
If you make a jump of one.
You will reach at current plus one.
And n will remain same.
And path may matter the ring every second.
If you make a jump of two, you will say.
You will reach current plus two.
You want to reach n.
And path may matter the ring every second.
If you make a jump of two, you will say.
You will reach current plus two.
You want to reach n.
And path may matter the ring.
Okay.
## [20:30]
So, if you make a jump of two, you will say.
And path may matter the ring every second.
And n will remain same.
And path may matter the ring every second.
If you make a jump of two.
You will say.
You will reach current plus two.
You want to reach n.
And path may matter the ring.
Okay.
When do we stop?
We say.
When current becomes exactly equal to n.
Then we have reached our destination.
At this point.
We can print the path.
We can print the path.
So I will just write a loop for that.
For int.
0.
I less than path dot size.
And return from.
There is one more case.
We need to stop.
It is possible that current exceeds n.
This will not give us any valid answer.
So we should stop it.
So we should stop it.
## [21:00]
Okay.
So guys.
When you made a jump of one.
In your path.
In your path.
You will push back one.
You will add one to your path.
Then you call recursion.
To explore all possibilities.
After you have made a jump of one.
When you come back to this function.
You will remove this one from the path.
And you will give to the path.
And you will push back one.
You will add one to your path.
Then you call recursion.
To explore all possibilities.
After you have made a jump of one.
When you come back to this function.
You will remove this one from the path.
And you will give to a chance.
At this particular location.
Okay.
Here you will do pass dot push back to.
And you will do pass dot pop back.
Pass dot pop back.
## [21:30]
Okay.
That is it.
Now let us just include.
Let us try to tell this.
Okay.
Great.
So we start with the main function.
Are we able to see this path?
I don't think so.
We're able to see this path.
## [22:00]
This vector is not visible here.
We are not able to see this vector here.
So what we can do.
We should.
Or maybe I'll just get a string for now.
Let's see if strings are visible.
Okay.
I'm changing it so that we can just visualize here.
Otherwise vector was good enough.
Let's make a string here.
Let's see if string is visible.
This is fine.
So we'll say path.
This should also be fine.
Let's see if we can visualize strings here.
Alright.
Now it's fine.
Great.
Okay.
## [22:30]
So we start from zero that we are on zero right now.
We want to reach three.
Okay.
So we want to reach three.
Okay.
So we want to reach three.
We have not reached three yet.
We are on zero.
So we come below.
Is it crossed?
And no.
So add zero.
We have two choices.
Make a jump of one and make a jump of two.
Let's say first we make a jump of one.
Let's say first we make a jump of one.
So in the path we will add one.
And we move to now.
Abhi 0 par the move to one.
At this point.
Abhi 1 par ho.
You want to reach three.
And in your path.
Your path is one.
Now again.
At this point.
At this point.
Abhi 1 par ho.
You want to reach three.
And in your path.
Your path is one.
Now again.
## [23:00]
At this point.
At this point.
At this point.
Abhi 1 par ho.
You want to reach three.
And in your path.
Your path is one.
Okay.
Now again.
At this point.
You want to reach three.
And in your path.
Your path is one.
Now again.
Okay.
Now again.
At this one.
You will have two choices.
Make a jump of one.
Or make a jump of two.
So when you make a jump of one.
In your path.
You will add one.
You will insert one.
And from this current location.
When you reach two now.
You have reached two now.
Again.
At this two.
You will have two choices.
## [23:30]
Make a jump of one.
Or a jump of two.
So if you make a jump of one.
In your path.
You add one.
And you reach.
Two plus one.
That is three.
Now you have reached three.
Now you have reached three.
So this path.
Is one of the answers.
So we will print this.
And we return back.
And we return back.
And we return back.
Okay.
So at this point.
When we are on two.
We have given this one a chance.
Let's make a jump of one.
Now.
Instead of making a jump of one.
At this point.
We will make a jump of two.
So we will pop back this.
This pop back is very important.
We remove this one from here.
Now we will give.
Two a chance.
## [24:00]
We will push back two.
And now you have reached four.
Now you have reached four.
Which is more than in.
So you stop here.
So you stop here.
This path is not valid.
This path is not valid.
So you come back.
You come back to two.
Now at two.
You have tried both the cases.
You have tried both the cases at two.
You have made a jump of one.
Jump of two.
You have tried all the cases.
Now you can return from here.
Now you return from here.
Now you return back to one.
Now you return back to this one.
You have covered this path already.
You said atcha.
Abhi path one one tha.
We are on one.
We are given this one a chance.
Now instead of making a jump of one.
At this current stair.
## [24:30]
We will make a jump of two.
So we pop back this one.
And give two a chance.
So now path becomes.
One two.
We reach three now.
And we print this path.
One two.
And we return from here.
Okay.
Now we have covered this case also.
At one.
We have tried a jump of one.
Jump of two as well.
Now we go back to zero.
Now we go back to zero from here.
At zero.
We have tried this entire part.
Making a jump of one.
Now we are making a jump of one.
We will try to make a jump of two.
So one go as a pop back.
And now we will try to make a jump of two from.
## [25:00]
From here two ko path mad here.
We reach.
At two.
And go exactly same work.
It will work exactly in the similar fashion.
Okay.
Is everyone getting the idea.
That how we will be solving these kind of problems.
How we will be solving these kind of problems.
Yes.
Looks good.
Even if it is not clear.
After the class.
Once again.
Try to write it on your own.
This will be clear.
Okay.
Great.
Sure.
This solves our first problem.
That is climb stairs.
Now tell me one thing.
In this problem.
## [25:30]
The choices we had was that.
The person can either.
Take a jump of one.
Or take a jump of two.
Let us solve a little hard version of this.
That is climb stairs two.
It is exactly the same problem only.
That there is a user.
Who wants to reach.
Let us say the nth stair.
The nth stair.
He wants to reach.
So when n will be given to us.
That abhi have zero power.
And you want to reach n.
You want to reach n.
In the previous problem.
We had two choices.
Either you make a jump of one.
Or a jump of two.
Right.
Now in this problem.
What will happen is.
You will get one more input.
That is k.
K is the upper limit.
What is k here.
## [26:00]
K is the upper limit.
So let's say if k is four.
So at every step.
User can make a jump of one.
User can either make a jump of one.
Or a jump of two.
Or a jump of three.
Or a jump of four.
Let's say we have reached here.
Again you will have here.
K choices.
Again you will have k choices.
Jump of one.
Two, three, four.
When you reach here.
Again four choices.
One, two, three, four.
So is everyone getting the problem statement.
Here.
Pahle li problem hai.
K ki value two ki one ti jo.
Ab this k can be changed.
This k can be changed.
As per the input.
So let's say if k is four.
So let's say if k is four.
So at every step.
User can make a jump of one.
User can either make a jump of one.
User can either make a jump of one.
## [26:30]
Or a jump of two.
Or a jump of two.
Or a jump of three.
Or a jump of four.
Let's say n is for example three.
And k is also three.
So now you have an upper limit of three.
Here at every step.
Either you make a jump of one.
Jump of two.
Or a jump of three.
So one way can be.
Let's make it n three.
So one way can be one one one.
One way can be one two.
One way can be two one.
One way can be just three as well.
One way can be three as well.
Let's take one more example.
## [27:00]
Let's say n is four.
And k is three.
So one possible way can be all ones.
Or one two one.
Maybe one one two we can write first.
Then one two one.
Two one one.
We can do one three.
Three one.
Two two.
So these will be the possibilities.
That at every step.
Either you make a jump of one.
Or a jump of two.
Jump one.
Jump two.
Jump three.
Up till k.
You can maximum make a jump of k.
This is the new problem statement.
Up here.
This upper limit can change depending on the input.
## [27:30]
It can change depending on the input.
Okay.
So guys now.
How we will extend the same logic.
How we will extend the same logic.
So code will remain almost the same.
Almost the same.
Okay.
So let's write this part in.
So now.
We will get one k also in the input.
We will get one k also in the input.
We will get one k also in the input.
We will get one k also in the input.
Okay.
Let's also pass this k in this function.
What is the upper limit?
Okay.
Now.
Initially we are on zero.
Okay.
Okay.
So at this layer zero.
How many options do we have?
What options do we have?
Either we will make a jump of one.
Or a jump of two.
## [28:00]
Jump of three.
Up till.
Jump of k.
Right.
There can be k possibilities.
One se k tak.
Yes.
So can we write it manually.
Like the previous problem.
Can we write it manually here.
Because k can change.
Yes.
Yes.
So we cannot write it manually like this.
What we have to do.
What we should do here.
What we should do here.
What we should do here.
Yes.
Use loops.
Use loops in this case.
That you will say.
At this cell you will have to do this.
What are the options do we have?
What options do we have?
Either we will make a jump of one.
Or a jump of two.
Jump of three.
Jump of three.
Up till.
Jump of k.
## [28:30]
Right.
There can be k possibilities.
Once a k tak.
Yes.
So can we write it manually.
Like the previous problem.
Can we write it manually here.
Because k can change.
K can change.
Yes.
At this cell.
You will have k options.
You will have k options.
Either you make.
Jump of one.
Till a jump of k.
Jump plus plus.
Okay.
So if you make a jump of one.
You will reach.
At current plus one.
If you make a jump of two.
You will reach current plus two.
And so on.
## [29:00]
So what we will say.
Inner path.
We will say.
We have made a jump of.
This value.
From the current cell.
Guys.
Where we will reach.
From the current cell.
Where we will reach.
Can you tell me.
This problem.
How come.
Yes.
Current plus.
Jump.
Or you can call it.
I also.
You can call it.
I also.
If you want.
So we will reach.
Current plus.
I from here.
And N.
K and path.
Will remain same.
When we come back.
Just pop back.
Just pop back.
## [29:30]
We will jump a chance.
At this location.
We come back.
We remove one.
Now we will give.
Two a chance.
Go ahead.
Come back.
Give three a chance.
And so on.
When to stop.
Exactly same cases.
When current becomes N.
You stop.
And print the path.
Print the path.
And return.
If current exceeds N.
That means.
There is no way.
You can reach N back.
So.
Is.
Everyone clear with this.
We have just made a small change.
Ki.
Pele.
K.
Was two.
Now.
## [30:00]
This can vary.
So we have just added this part in the loop.
That's it.
That's it.
Okay.
Right.
So this is very.
Right.
So if you will.
Okay.
So in recursion.
The hardest part is.
Dry running the code.
Okay.
You will see here.
But dry run is a pain itself.
It's a very painful task.
You dry run completely.
So.
Don't need to dry run in recursion.
Do not dry run too much.
Just have faith.
Here.
We can make one jump of one.
Jump of two.
Till K.
Yeah.
Exactly.
Same choice.
So just.
## [30:30]
Press recursion on that.
Just focus.
And when to stop.
And when to stop.
Okay.
We will get.
Good.
Good with it.
Bedtime.
But.
Okay.
Guys.
Any doubts till this point.
Does anyone want to ask.
Anything at this point.
Yes.
Yes.
Yes.
You will be enough.
You just have to work.
Okay.
So in these kind of problems.
First of all you think of.
What you need to maintain here.
What you need to maintain here in this function.
Okay.
Then you say.
## [31:00]
Abhi ap is point per ho.
From here.
What choices do you have.
Then.
When to stop.
When to stop.
Okay.
So three things.
First thing you have to maintain the state.
This part.
That is the current.
In this case this current is changing.
Right.
So this current will be the state.
Next.
Next is the base case.
He went to stop.
Went to stop.
So if you take care of these three things.
These type of questions will become very easy for you.
Alright.
Okay.
Great.
Let's move to the next question.
Let's try to solve the next question.
So let's solve a similar problem in 2D.
## [31:30]
Let's solve a similar problem in 2D.
Let's solve a similar problem in 2D.
Okay.
So let's say.
We have a 2D array here.
We have a 2D array here.
Right.
So this.
There is a rat.
Right.
Initially rat is here at this point.
So rat is not here actually.
So rat would ideally be here at this place.
Okay.
So rat would ideally be here at this place.
Okay.
So rat would ideally be here at this place.
Okay.
So rat would ideally be here at this place.
Okay.
So rat would ideally be here at this place.
Okay.
So rat would ideally be here at this place.
Okay.
So rat would ideally be here at this place.
Okay.
## [32:00]
So rat would ideally be here at this place.
Okay.
So rat is here at 0, 0.
Rat is here at 0, 0.
Rat wants to reach this destination cell.
So initially rat is at 0, 0.
And wants to reach this last cell which is n-1, m-1.
If it is a n cross m grid.
Okay.
Okay.
So at every step rat can either.
Rat can either.
Rat can either.
Move right.
Or the rat can move down.
Okay.
Okay.
So at every step rat can either.
Rat can either.
Move right.
Or the rat can move down.
Okay.
Okay.
We have to print all possible ways.
Through which.
Rat can reach.
The destination cell.
Okay.
So guys.
One way can be.
## [32:30]
One way can be.
This rat moves right.
Right.
Right.
Then all downs.
through which rat can reach the destination cell.
Okay, so guys, one way can be, one way can be, this rat moves right, right, right, then
all downs.
Okay, so one way can be, that this rat moves right, right, right, so right three times,
then down, down, down, down, down, down.
This is one of the possibilities, one possibility can be, first this rat goes down, then right,
## [33:00]
then down, then right, then right, then down.
Yes, so down, down, right, right for example, then down, then down, then right.
One more way can be, that rat goes all down, down, down, down, right, right, and so on.
So there can be a lot of possibilities, yes or no.
Our goal is to print all these possibilities, our goal is to print all these possibilities.
Is the problem created everyone, is the problem created everyone, yes.
So at every cell, the rat can either go right or down, okay.
## [33:30]
Now how to solve this problem.
So we will say, initially, abhi yam hiha par honge.
And we want to reach here, at any i, j, can we say, at any i, j, we will have two choices guys.
At any i, j, we will have two choices.
First choice can be, that, you go right from here, you go right, okay.
Yes, can you tell me, if at, I am at i, j, and if I decide to go right, what will be the new coordinates, what will be the new coordinates here?
If we go right, yes, this will be i, j plus 1.
Yes, this will be i, j plus 1.
This will be i, j plus 1.
## [34:00]
And if we decide to go down, if we decide to go down, then what will be the new coordinates?
i plus 1.
Perfect.
So, great.
So, can we say, at any i, j, we will have two choices.
Either right jau or down jau.
Okay.
When to stop?
When to stop?
When you reach this last cell, that is n-1, m-1, you reach n-1 and m-1.
Just print the path, and return.
Is there one more case that we should stop at?
Is it possible kya ho, yahan se iam right jai, right, right, again right.
## [34:30]
So, this may go out of the grid as well.
Yes.
Similarly, if we just keep on going down, this can also go out of the grid as well.
Yes.
So, let's add that check as well.
If i has gone outside, we have gone outside this, or we have gone outside this, in that case
also you return.
In that case also you return.
You have gone outside the grid.
Right.
Okay.
So, is this high level idea, making sense to everyone, that any cell, I have no choice only,
## [35:00]
either right or down, when to stop, when you reach your destination, or you go outside the
grid.
Yes.
So, abhi se kodhara nah bhohdi is liya.
So, what we will say, now what we will say.
In the main function, we take inputs, n and m, we take input of both these numbers, bacha,
once we have the input, we will write a function f, which will say abhi hum zero zero
over here.
We want to reach and just pass n m also.
Dimensions, n and m.
Okay.
Along with this, we have to maintain the path.
## [35:30]
So, pass the path vector as well, path as well.
I will just pass the path as well.
Okay.
Now, in this f function.
Void f.
I, j, v, copperham, right.
N, m dimensions, and the path.
And the path.
And the path.
So, it is.
So, we will go right and down.
So, these are characters, right?
Write down the characters.
So, this can be a string as well.
This can be a string as well.
Whatever you want, you can keep it.
I will remove types from here.
You can choose according to your new path.
Okay.
Now, you will see.
If you had any i comma, you will have two choices.
Either you go right or down.
If you go right.
So, in your path, you will push back what?
That you have went right.
And if you go right, the new coordinates would be what?
## [36:00]
It will be i and j plus one.
i comma, j plus one.
I comma, j plus one.
And m will remain same.
N, m will remain same.
Path will remain same.
When you come back, you say, achcha.
From zero zero, we have tried going right.
Now, remove this from the path.
And now, let's explore going down.
Let's explore going down.
So, we will see what we have done.
We will see.
We will see.
We will see.
If you have any i comma, you will have two choices.
Either you go right or down.
If you go right.
So, in your path, you will push back what?
That you have went right.
And if you go right, the new coordinates would be what?
It will be i and j plus one.
I comma, j plus one.
From zero zero, we have tried going right.
Now, remove this from the path.
And now, let's explore going down.
Let's explore going down.
## [36:30]
So, we will see path got pushed back.
Down.
If we go down, the new coordinates would be this, i plus one j.
N, m will remain same.
Path will remain same.
When you come back, make sure you pop back.
Make sure you pop back.
That's it.
We are done.
When to stop?
When you reach the destination that i becomes n minus one.
And j becomes m minus one.
You say, you can print the path.
And return.
Right?
Or, if you go outside the grid, let's say if i becomes greater than equal to n.
## [37:00]
Or, j becomes greater than equal to m.
You just return.
You went outside the grid.
Okay?
So, is this code making sense to everyone?
Is this code making sense to everyone?
Exactly similar code.
Nothing much has changed.
Yes.
I think base case should be i greater than equal to n minus one.
Or, j greater than equal to m minus one.
For second base case.
Hmm.
Actually, even if it is not right.
Problem.
I will tell you the problem.
You are saying.
So, Abhinav has said.
## [37:30]
Sir, base case should be.
I greater than.
N minus one.
Or, j greater than.
M minus one.
This should be the base case.
Can anyone tell me.
Can anyone tell me.
Is my problem.
So, Abhinav tell me.
Is base case.
You can print or not.
Or just return.
What will you do here?
Is base case.
So, you said.
When you reach n minus one also.
You stop there.
But, it is possible.
For example.
You went here.
Here.
Here.
Now, i is n minus one.
But, you shouldn't stop here.
## [38:00]
You should go right also.
You stop at this point.
Or, you go outside the grid.
This condition is wrong.
If you write this condition.
This will stop earlier.
This condition is wrong.
Because, you might.
Stopping.
End of stopping here as well.
This is i equal to n minus one.
Where we have to stop.
We have to stop at this t's.
So, you just keep on moving down right down right.
If you reach destination.
You stop there.
If you go outside.
Then also you stop there.
So, in most of the problems.
We will write the code like this only.
Okay.
This condition is wrong.
## [38:30]
Yes.
Correct.
So, it shouldn't be i greater than m or j greater than m.
So, we know the.
We are solving everything in 0x indexing.
Right.
So, this initial is row 0.
Row 1.
Row 2.
Row 3.
Column 0.
Column 1.
Column 2.
Column 3.
Okay.
So, n cross m.
What is n is 4 here.
M is 4.
In this problem.
So.
What I said is.
## [39:00]
When we reach 3, 3.
That is n minus 1.
Outside the grid means.
I greater than or equal to n.
That is this i is 4 or j is 4.
This is outside the grid.
Right.
So, this should be.
Greater than or equal to n only.
This is correct.
This is correct.
Okay.
Great.
Awesome.
So, now.
We have solved this problem also.
Let's solve a variation of this problem.
In which.
We have this grid again.
Right.
We have this grid with us.
But now.
I will bring that right once again.
Again.
The problem is.
We have this grid again.
We have this grid with us.
But now.
## [39:30]
I will bring that right once again.
Again.
The problem is same.
That we start from here.
We start from here.
We want to reach here.
At this second.
Again.
We can go right and down.
Again.
We can go right and down.
Exactly same problem.
Exactly same problem.
But now.
Some cells are blocked.
New thing is.
Some cells are blocked.
Which means.
We cannot.
Pass.
Through them.
Okay.
So, let's say.
If I block.
If I block.
This cell.
We cannot.
Enter this cell.
We cannot.
## [40:00]
Enter this cell.
We cannot.
Maybe.
Enter this cell.
Let's block this as well.
Let's block this as well.
I will block some random cells.
Let's block this.
Let's block this.
Let's block this.
And maybe let's block this.
Let's block this.
Let's block this.
This one.
Okay.
Now.
Earlier.
We had a path.
Earlier.
We had a path.
Right.
Right.
Right.
Down.
Down.
Down.
Down.
But.
Now.
We cannot have that path.
Because we will not be.
Able to go right and right.
## [40:30]
Because this cell is blocked.
This cell is blocked.
So.
We have to handle this.
Block condition as well.
We have to handle this.
Block condition as well.
So some valid path.
Can we even go.
Down.
Right.
Right.
Down.
Down.
Down.
Okay.
We should not pass through.
These block cells.
We should not pass through.
These block cells.
Is everyone.
The problem statement.
Is everyone able to understand.
The problem statement.
Yes.
Okay.
Now.
How will you solve this.
How will you solve this.
Yes.
Perfect.
## [41:00]
We just need to add one more case.
In second.
Right.
Again.
Can we say.
We will have two options.
Either you go right.
Or you go down.
Yes.
But.
After making this choice.
It is possible that.
You land on a block cell.
It is possible that.
Let's say.
You go right.
After going right.
You land on a block cell.
So guys.
If you ever.
Land on a block cell.
Can you have a path through that.
No.
So what we should do there.
Just return.
Just return back.
That's saying.
Here.
Just add one more condition.
Okay.
## [41:30]
So.
Preferably.
How to write these courses.
But we will say.
Here.
Agar your cell blocked.
If.
This cell is blocked.
If i, j is blocked.
Then do not go ahead from here.
Just return.
Okay.
We will just modify the input.
And in this 2D array.
So.
We will get a blocked array.
Let's say.
In this case.
We will get a 2D array.
A 2D array can be.
Which will store.
So.
How this will be stored is.
Keep.
0, 0, 0, 0, 0, 0, 0, 1.
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0.
So.
Here.
## [42:00]
This 2D array tells us.
Here.
One means blocked.
One means blocked.
One means blocked.
Zero means free.
Zero means free.
So.
Can we say.
If i, j is blocked.
We can return.
If i, j is blocked.
Just return from here.
Okay.
We will just modify the input.
And in this 2D array.
We can check.
Agar your block there.
Just return from here.
Just return from.
Is this straight to everyone?
Yes.
Perfect.
Perfect.
I just wanted to highlight that point.
Code like this.
Logically it is created.
But.
We can have a problem here.
We can have a problem here.
## [42:30]
This problem can be.
Index out of bound.
So.
We will check something like here.
If array of i, j.
Is one.
That means blocked.
You return.
But what if.
This i.
Is already outside the grid.
Oh takt hai na?
Let's say we have came like this.
You go down.
Down.
Down.
Down.
Yaha paunch jayega.
Right.
We are checking.
But.
Already went outside the grid.
So this can give us.
Index out of bounds error.
Okay.
So now.
How to write this code in a better way?
So write this thing.
## [43:00]
Always at the top.
Preferably.
Write this.
On the top.
If outside the grid return.
If blocked.
Return.
Now it is perfectly fine.
You already know that your cell is valid.
If blocked.
If blocked.
Return.
Now it is perfectly fine.
Now it is perfectly fine.
You already know that your cell is valid.
That now you are in grid.
So you can check it easily.
Check it easily.
Check it easily.
Check it easily.
If you want to combine this statement here also.
First check.
Check it easily.
Then write if.
IJs block.
Then return.
Okay.
So in the previous problem also.
## [43:30]
Preferably.
Write this condition first.
Outside value.
And then write this.
Actual conditions.
This is better to write this.
Because you will not.
Get into this petty issue.
Is everyone here with this?
Is everyone here with this?
Great.
Okay.
So we have solved.
Four problems of the assignment today.
Okay.
We have still some time left.
We have a good speed.
Okay.
Let's look at the next problem now.
Next problem is.
Next is.
Print.
Sub-sequences.
How many of you understand.
What do we mean by a sub-sequence?
How many of you understand.
What is a sub-sequence?
How many of you understand.
What is a sub-sequence?
## [44:00]
How many of you understand.
What is a sub-sequence?
How many of you understand.
What is a sub-sequence?
How many of you understand.
What is a sub-sequence?
How many of you understand.
What is a sub-sequence?
How many of you understand.
What is a sub-sequence?
How many of you understand.
What is a sub-sequence?
How many of you understand.
What is a sub-sequence?
How many of you understand.
What is a sub-sequence?
How many of you understand.
How many of you understand.
What is a sub-sequence?
No idea.
Do not worry.
We will look at it.
I don't know.
Okay.
So we will learn.
What a sub-sequence means.
Okay.
Guys.
If I give you an array.
## [44:30]
An array let's say is.
10, 7 and 6.
Okay.
So.
One sub-sequence.
Can be just 10.
One can be 10, 7.
One can be 10, 7.
One can be 10, 7, 6.
One can be 7.
7, 6.
One can be 7.
7, 6.
7, 6.
One is just 6.
Hmm.
Guys.
Have we seen something like before.
Something this.
Something like this before.
What are these?
These are sub-arrays.
Right?
So.
These are sub-arrays.
All of them are sub-arrays.
Right?
They sub-lock sub-arrays.
Then what is the difference between sub-arrays and sub-sequences?
## [45:00]
So in sub-arrays, the part of array that we have taken must be continuous.
That we can take this 10, this 10, 7, 10, 7, 6.
Right?
We can take just 7, 7, 6.
We can just take this 6.
Okay?
Sub-arrays must be continuous.
Sub-arrays must be continuous.
Okay?
Whereas, sub-sequence.
If I ask you that, what guys, what about 10, 6?
Is this 10, 6 a sub-array?
Is this 10, 6 a sub-array?
What do you think?
It is not a sub-array.
## [45:30]
It is not a sub-array.
It is not a sub-array.
It is not a sub-array.
But, is this a sub-sequence?
Yes.
This is a sub-sequence.
So, sub-sequence may or may not be continuous.
Okay?
Is everyone getting the idea?
The main difference between this sub-array and sub-sequence?
That sub-sequence may or may not be continuous.
So, I'll ask you some questions, then we'll proceed.
Okay?
Let's take a bigger array.
So, the array is 5, 3, 2, 1, 0, 9, 10.
Okay.
## [46:00]
I'll ask you.
In this array.
5, 3, 2.
Is this 5, 3, 2 a sub-array?
Yes, it is a sub-array.
It is continuous, it is a sub-array.
Is this also a sub-sequence?
Will this also be a sub-sequence?
Yes.
Also a sub-sequence.
Great.
Okay?
Let's say we have 1, 9, 10.
Is this 1, 9, 10 a sub-array?
Yeah, 1, 9, 10 a sub-array?
## [46:30]
No.
It is not a sub-array.
Sub-array why not?
Because 1, 9, 10.
It is not continuous.
Agar 1, 0, 9, 10.
This would have been a sub-array.
Yes.
So, we'll say that it is not a sub-array.
But guys, is this a sub-sequence?
Is this a sub-sequence?
Yes.
It is a sub-sequence.
Because in sub-sequence, we can skip some elements also.
We can skip some elements also.
So, 1, 9, 10 is a sub-sequence.
Okay.
Let's take one more example.
Let's say we have 3, 2, 1, 0.
Guys, will this be a sub-array?
Will this be a sub-array?
## [47:00]
Yes.
This is a sub-array.
Great.
Will this be a sub-sequence?
Yes.
Correct.
Yes.
Can we say, ki agar if this array, if this is a sub-array, will it always be a sub-sequence
also?
Will all sub-arrays be a sub-sequence also?
Yes.
Okay.
You can say, every, every sub-array will be a sub-sequence also.
## [47:30]
But guys, is the reverse true?
Is the reverse true?
Will every sub-sequence?
This is a no, right?
This is a no.
This is a no.
It's a yes.
Okay.
Let's see one more last example.
Let's see if I ask you.
Is 0, 1 a sub-array?
Is 0, 1 a sub-array?
No.
It is not a sub-array.
Sub-array kya hai mair paas?
Sub-array is this 1, 0, not 0, 1.
So, it is not a sub-array.
Is this 0, 1 a sub-array?
Is this 0, 1 a sub-array?
No.
It is not a sub-array.
Sub-array kya hai mair paas?
Sub-array is this 1, 0, not 0, 1.
So, it is not a sub-array.
Is this 0, 1 a sub-array?
## [48:00]
Is this 0, 1 a sub-array?
No.
It is not a sub-array.
Sub-array kya hai mair paas?
Sub-array is this 1, 0, not 0, 1.
So, it is not a sub-array.
Is this 0, 1 a sub-array?
Is this 0, 1 a sub-array?
Is this 0, 1 a sub-array?
No.
No.
Yeh sub-sequence bhi nahi hai.
Yeh sub-sequence bhi nahi hai.
That means, the order in which the elements are given, that also matters.
Right?
So, order of elements should remain same as the given array.
Okay?
Did everyone understand the idea that what a sub-array and sub-array is?
## [48:30]
Difference one kya kya hai?
Yes.
Okay.
So, Rohit, subset kya hota hai?
Sub-set is also same as sub-sequence.
But, subsets me, generally bhi say ki, order matter nahi karata.
So, we'll say, 0, 1 will become a subset.
But, subset definitely producing a vague.
It can change depending on the problem.
So, what I will say is ki, sub-array mein pata hai, we know sub-sequences.
So, in majority of the problems, whatever you solve, subset and sub-sequence will be same.
Sub-set will be same as sub-sequence in 99% problems.
Do not worry too much about this right now.
## [49:00]
We'll discuss when we come to that.
But, abhi gale we should understand these two.
Sub-array and sub-sequence.
Okay?
Alright.
Now, coming back.
How we can print all sub-sequences?
How we can print all sub-sequences?
Before I ask you about sub-sequences.
Guys, do you remember that, how did we print all sub-arrays?
Let's do a quick revision.
How can we print all sub-arrays?
How can we print all sub-arrays?
Let's do a quick revision.
How can we print all sub-arrays?
Let's do a quick revision.
How can we print all sub-arrays?
Let's do a quick revision.
Let's do a quick revision.
How can we print all sub-arrays?
How can we print all sub-arrays?
How can we print all sub-arrays?
How can we print all sub-arrays?
How can we print all sub-arrays?
I will tell you the question once again.
Let's say if I give you this array, if I give you this array, your task is to print all
## [49:30]
these sub-arrays, you have to print all these sub-arrays.
How you will print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all sub-arrays?
How can we print all sub-arrays?
How can we print all these sub-arrays?
How can we print all sub-arrays?
How can we print all sub-arrays?
How can we print all sub-arrays?
How can we print all sub-arrays?
How can we print all sub-arrays?
How can we print all sub-arrays?
How can we print all sub-arrays?
How can we print all sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
## [50:00]
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
How can we print all these sub-arrays?
So when you reach at this point, your L and R has been decided.
So this will be your sub-array.
## [50:30]
And you can just print from L to R.
You can print this array from L to R.
Yes?
That's how we print all sub-arrays.
Yes or no?
Yes?
If you are forgetting this, just quickly revise the sub-arrays lecture.
You will be able to revise it.
Okay?
So sub-arrays are continuous.
We can just have these two nested loops.
Ending point, we have L and R.
We can print from that.
We can just write a loop once more from L to R to print that sub-arrays.
Okay?
So sub-arrays we were able to print by this code because it was continuous.
Extracting or ending point is continuous.
Okay?
## [51:00]
So sub-arrays are denoted by start index and end index.
Okay?
How do we denote a sub-sequence?
How do we denote a sub-sequence?
How do we denote a sub-sequence?
Okay?
So, to let's say extract a sub-sequence from this array,
Can I say every element?
Can I say every element?
Every element will have two choices.
Either you come in the subset or you take the current element in your sub-sequence or you skip it.
## [51:30]
Or you do not take this element in your sub-sequence.
So, let's say if I say that let's skip this, let's skip this, let's take this, let's skip this, let's skip this, skip this and let's take this.
Okay?
So, this will denote a sub-sequence like 2, 1 and 10.
If I say take all, that will mean we have taken the entire array.
5, 3, 2, 1, 0, 9, 10.
If I say select nothing, select nothing.
In that case you will get an empty sub-sequence as well.
Yes?
## [52:00]
Yes?
Everyone getting this idea that how we can denote a sub-sequence?
In a sub-sequence, every element will have two choices.
Take or not take.
Include or exclude.
Yes?
So, can you tell me for a given array of size n, a given array of size n, how many sub-sequence
can be there?
How many sub-sequences can be there for an array of size n?
Yes, this will be 2 raised to power n.
This will be 2 raised to power 2 raised to power.
We have to print all these sub-sequences.
We have to print all these sub-sequences.
## [52:30]
Okay.
Great.
So, now, think from the abstract level.
Okay.
You will be given this array and our goal is to print all sub-sequences of this array.
So, can we say we will start our journey from the zeroth index.
We are on this 5.
Yes?
So, on this 5, we will have two choices.
Let's say we are on this index right now.
Can we say for this 5, we will have two choices.
Either take or not take.
Either include or exclude.
Yes, if we take this.
So, we will have two calls here.
## [53:00]
That either you take the current element or you do not take the current element.
Yes, if you take the current element.
Can we say this 5 will get added to our path.
This 5.
If you take this.
We will say array of index.
Add this into the path.
If you take this.
Add in the path.
And move to f of index plus 1.
Yes.
You take this and move here.
Again, you will have two choices here.
Take or not take.
Again, two options here.
## [53:30]
Take, not take.
Take, not take.
And so on.
Yes.
One option is.
You take it.
Add it into the path.
When you come back.
You do pop back.
You remove it from the path.
Second option can be.
That you do not take this element.
Yes.
If you decide.
To not take this element.
Then.
Will you add this element in the path.
Agar you skip it.
Will you add it in the path.
Yes or no.
No.
If you want to skip it.
You will not add into the path.
So just make a call to f of index plus 1.
f of index plus 1.
## [54:00]
Okay.
Okay.
How many of you are able to understand this part?
Clear?
Okay.
Great.
I think most of the guys are clear.
That's it.
So.
I'm going to take a very small test case.
Let's say we can see.
Let's say we take.
10, 3 and 6.
Okay.
We have this array with us.
We will say.
Initially.
Where are we?
Currently we are on index 0.
## [54:30]
We are on index 0.
At this location.
So.
At this we will have two options.
Either take or not take.
So.
Take or not take.
So.
If you take it.
Your path.
Right now.
Becomes what?
Your path becomes 10.
And from here.
You move to the.
Next index.
Yes.
If you decide.
To not take this 10.
Then.
This path will remain empty.
For now.
And.
We will just move to the.
Next location.
Again.
Here you will have two options.
## [55:00]
Take or not take.
So.
If you take.
So.
Your path will become what?
10, 3.
Yes.
And you move to the.
Next index.
That is this.
6, 1.
10, 3.
To skip this.
To skip this.
To decide to skip this 3.
Your path will just remain 10 only.
Your path will remain.
10 only.
Right.
And you will reach.
This place.
Okay.
Then when you reach 6.
Again you have two options.
Take or not take.
If you decide to take.
Then you will get.
What?
10, 3.
It will become 10, 3.
## [55:30]
6.
And.
This index will now go out of bound.
It will now stop.
It will become n.
Now we can stop.
If we decide.
To skip this 6.
We will get.
10, 3.
In the sub sequence.
10, 3 here.
Again.
We have reached.
Out of the array.
We have said.
We have.
Taken this 10.
Then taken this 3.
And then not taken this.
6.
We get.
This sub sequence.
This path.
Okay.
So can we say.
When this index reaches n.
We can stop.
We can stop.
## [56:00]
Same thing will happen here also.
Same thing will happen here also.
But is everyone getting the idea.
Is everyone getting the idea.
That how this code will work.
Explain why not push again once.
So.
Naresh.
What we are saying is.
Here every element.
Will have 2 choices.
This app is 10 paru.
You will have 2 choices.
Either you will take this.
Or you will not take this.
If you take this.
Then you should add this 10.
To your answer.
This sub sequence.
If you decide.
To skip this.
It will remain same only.
It will just remain empty only.
You reach at this 3.
Now this 3 will again have 2 options.
## [56:30]
Take or not take.
If you take.
You put 3 here.
If you do not take.
Then this sub sequence.
This sequence will just remain.
10 only.
This will just remain.
10 only.
Why we are not pushing again.
Because we have to explore 2 options.
Take or not take.
Take and not.
Got it.
So.
Let's try to code this.
Let's try to code this.
So in our function f.
In our function f.
In our function f.
We will maintain.
The given array.
Right.
And index.
And index.
First we will get n.
And array.
Let's take input of these 2 things.
## [57:00]
Then.
We will call function f.
Currently.
We are on index 0.
We have to print all sub sequences.
We have this array.
And n we can find out.
Right dot length.
Okay.
Let's also maintain the path.
Alright.
So we will say.
This will be f function.
Index.
We maintain the array.
We maintain the path.
So.
On this current element.
We will have two choices.
Either take.
Or not take.
If we decide to take this element.
We will say.
Path.
Got pushed back.
This array of index.
I will just make it small.
And then you call for the next index.
So you make index +1.
## [57:30]
This array and path remains the same.
When you come back.
You pop back.
To remove this.
And in this case.
When you decide.
To not take this element.
Then we will just make it small.
And then you call for the next index.
So you make index +1.
This array and path remains the same.
When you come back.
You pop back.
To remove this.
And in this case.
When you decide.
To not take this element.
Then we just.
Make this call.
To go to next index.
Without adding.
This current element into your path.
That's it.
When to stop.
When your index becomes exactly.
Array.lin.
We stop here.
And we print the path.
And then return from.
Then return.
## [58:00]
That's it.
This is how we can print all.
Subsequences.
This is how we can print all.
Subsequences.
Yes.
Any doubts in this.
Any doubts?
Any questions here?
Processing.
But in this.
In this.
This is how we can print all.
Subsequences.
So.
We are having a problem.
That's not a problem.
Right now.
So.
Even if they are repeating.
Right.
Our goal is to print.
Our goal is to print.
All subsequences.
Right.
Things will repeat.
But can we say.
Let's say.
I have.
## [58:30]
This 1036.
I know.
This part is repeated.
I know.
This part is repeated.
But.
We will get different answers.
At the.
When we will print.
At the end.
We will get.
Always a different path.
We will discuss.
One degree.
Do not.
Move ahead.
Both of them are equally good.
You can use.
Any one of them.
Which one you prefer.
If.
Don't want.
Repeat.
Store in set.
Instead of vector.
No.
We are over complicated.
Let's just focus on.
## [59:00]
What is relevant for today.
Yes.
Yes or no.
Yes.
Okay.
All right.
Great.
Great.
Great.
Now.
Let's solve.
One last problem for the day.
Let's solve.
One last problem for the day.
Okay.
So.
Currently.
We have printed.
All sub sequences.
Right.
In the next question.
We are focused on.
We have to print.
We have to print.
We have to print.
All sub sequences.
With sum equal to k.
For example.
If we have an array like this.
The array is.
## [59:30]
One minus one two.
Zero.
Okay.
Let's say we have minus two also.
And in this case.
Maybe let's say k is given as zero.
That means.
We have to print.
All sub sequences.
With sum equal to zero.
So.
One such answer.
Can be just zero.
We select just only this.
Zero.
Yes.
Any other answer possible.
Any other sub sequence.
Which has sum equal to zero.
One minus one.
Perfect.
This is one minus two.
Anything else.
Two minus two.
Yes.
Okay.
Okay.
So.
Let's say we have minus two.
Let's say we have minus two also.
## [60:00]
And in this case.
Maybe let's say k is given as zero.
That means.
We have to print all sub sequences.
With sum equal to zero.
Two minus two.
Yes.
Anything else.
Yes.
Yes.
Good.
You guys are getting the idea.
Nice.
So.
One can be.
We can combine them also.
One minus one zero.
One minus one zero.
Or.
Two zero minus two.
Or.
We can take the entire.
Array also.
One minus one.
Two zero minus two.
Yes.
So.
These are some of the sub sequences.
That will have sum equal to zero.
## [60:30]
Yes.
We have to print only the ones.
Which have sum equal to k now.
Right.
Cheek.
Guys.
Any idea.
How we can solve this.
Any idea how we can solve this.
E case or me so hai.
Or.
One case or me so hai.
Anything else that we have missed.
Ha.
I think.
We can remove zeros right.
Ye bhim kar sakta hai.
Nice nice.
Good.
Iska bhi zero hai hai.
Yes.
Perfect.
So.
What we can say.
What we can say.
Yara ek kam kam kam kar sakta hai.
So we know.
When we reach.
## [61:00]
Here.
When we reach here.
At this point.
Can we just verify here.
Iska sum.
Agar k aya hai.
If the sum is k.
Then only print it.
Only print it.
Can we just add a check here.
If sum is k.
Then only print.
Otherwise do not print.
Otherwise do not print.
Otherwise do not print.
Kye ye baat sahi legi hai.
Yes.
Now.
To check here.
Sum k aya hai nahi.
First.
We have to write a loop.
To verify that.
Ki iska sum k aya hai nahi nahi.
Yes.
Yes mohit.
## [61:30]
That's exactly what we'll do.
Can we avoid a loop here.
To calculate sum.
Can we not have a sum parameter also.
Can we also maintain a sum parameter here.
Ki abhi sum kya chal raha hai.
At this point.
Sum kya chal raha hai.
Abhi sum zero hoga initially.
We want a sum of k.
We want a sum of k.
Yes.
Sum zero chal raha hai.
Let's maintain k also.
When we say.
If we take this element.
Will sum also change.
Because we are taking this.
So sum will become sum plus array of index.
This is how sum will change.
And k will remain same.
If we do not take this element.
## [62:00]
Then sum will remain same.
Sum will remain same.
And here we can just have a check.
That if.
Now.
The sum is equal to k.
Then only print the path.
And return.
Okay.
So.
We can avoid a loop from there.
We can avoid a loop.
If we maintain this.
Sum variable also.
If we maintain a sum variable also.
Okay.
Is this clear to everyone?
Is everyone clear with this?
Yes.
That is also fine.
But I would say.
Preferably write quotes.
Like this what I am writing.
Because.
The same quotes will help you in DP also.
Okay.
You can write it in a lot of ways.
## [62:30]
But this template will help you a lot.
When you solve DP also.
Okay.
You can do here.
You can write also.
You can also do sum plus equal to.
Array of index.
Then you come back and remove it.
But preferably write like this.
Because this will help you in DP also.
In DP also.
Okay.
Great guys.
So.
We will keep it in here only.
We will not learn anything new from here.
Okay.
So.
This will be the content of today's class.
Now you can go to code forces and start following the assignments.
I will share the link.
So.
DSA.
.
F.
This is.
This is.
This is.
This is.
## [63:00]
This is.
This is.
This is.
This is.
This is.
This is.
So.
I have already.
We have discussed all of them already.
Okay.
So share the link in the chat as well.
Okay.
Now there are some questions like.
Sir.
What is the question?
What is the question?
Backtracking actually?
So what we have done today is actually backtracking.
Okay.
So if I have to formally define it.
What we can say?
I have not focused too much on jargon today.
I have focused on the concept.
But there are some jargon that we need to know.
I will share a doc for that as well.
So backtracking.
So if someone asks you.
What is the backtracking guys?
Can you even define it?
What is backtracking?
## [63:30]
What you have done till now?
Yes.
So if someone asks you.
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
Can't even define it.
What is backtracking?
What you have done till now?
Yes.
Exploring all possible ways.
Yes.
So what I will do is.
I already have a doc with me.
I will open that.
Just give me a second.
I will open that and we can go through from that.
## [64:00]
Today the more important thing was to cover this concept.
Okay.
But this was the most crucial part.
Now I will create this.
## [64:30]
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
## [65:00]
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
## [65:30]
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
## [66:00]
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
## [66:30]
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
## [67:00]
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
For example, in the factorial problem.
We were saying here to find f of n.
To find f of n.
We can just call f of n minus 1.
And once we have the answer for that.
I'll just multiply n with that.
Okay.
So recreation helps us go deeper into smaller sub problems.
## [67:30]
n tha, it became n minus 1 and so on.
Now what is backtracking?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
## [68:00]
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
## [68:30]
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
## [69:00]
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
## [69:30]
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
## [70:00]
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
## [70:30]
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
## [71:00]
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
## [71:30]
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guys?
What is the backtracking guy?
What is the backtracking guy?
What is the backtracking guy?
What is the backtracking guy?
What is the backtracking guy?
What is the backtracking guy?
What is the backtracking guy?
What is the backtracking guy?
What is the backtracking guy?
What is the backtracking guy?
What is the backtracking guy?
What is the backtracking guy?
What is the backtracking guy?
## [72:00]
What is the backtracking guy?
What is the backtracking guy?
What is the backtracking guy?
What is the backtracking guy?
What is the backtracking guy?
What is the backtracking guy?
What is the backtracking guy?
What is the backtracking guy?
Factorial problem
We were seeing here
To find f of n
To find f of n
We can just call f of n minus 1
And once we have the answer for that
I will just multiply n with that
Okay?
So, recursion helps us go deeper into smaller subproblems
n tha
It became n minus 1 and so on
## [72:30]
Now what is backtracking?
It helps us to return to previous state
We explored all possibilities
It helps us come back
and try different possibilities
Yes
So, backtracking is a technique
in which we explore all possibilities
Okay?
Through recursion
This is
Through recursion type
Recursion mean
We have choices
We have choices
We make a choice
We explore
And then we undo that
So basically
Some things we need to know is
State kya hoti hai
## [73:00]
So in client state the state was
Let's say
Abhi ab khaan khaadi ho?
That is the current state number is the state
In sub sequence
State hama par kya hai?
The current index is the state
And the sub sequence chilleri
that is also the state
In function we maintain the index
So here I think
Thank you.
## [73:30]
That choice and try another, this is the foundation for every backtracking problem.
When do we use it?
Parent all solutions, generate all possibilities, find all valid configuration and so on.
## [74:00]
Yes.
So, subsequence we have, maze paths we have done, we have done these two concepts today.
We will learn about this generate parenthesis Sudoku and Queens in the next class.
Someone asked me difference between recursion and backtracking.
So, can you see fundamentally, do know difference, kya ho ka mainly?
Link is not working.
Samekne share gradhi, I think you can open that.
So, recursion kya gradhi?
For example, in the factorial problem, we were saying here, to find f of n, to find f of
n, we can just call f of n minus 1 and once we have the answer for that, I will just multiply
## [74:30]
n with that.
So, recursion helps us go deeper into smaller sub-problems, n tha, it became n minus 1 and
so on.
Now, what is backtracking?
It helps us to return to previous state, we explored all possibilities.
It helps us come back and try different possibilities.
Yes.
So, backtracking is a technique in which we explore all possibilities through recursion.
This is through recursion type.
We have choices, right?
But in backtracking we have choices, we explore and then we undo that.
So, basically the difference is recursion or backtracking.
Some things we need to know is, state kya ho tih hai?
So, in client state, the state was, let's say, abhi ab khaan khaan khaari ho?
That is the current state number is the state.
In sub-sequence, state haa par kya hai?
## [75:00]
The current index is the state and the sub-sequence salary is also the state.
In function, we maintain the index.
This is the state, current index is the state.
In function, we maintain the index.
So, here I think, here I am not saying this is the state.
Current index is the state.
Maze me, jisme raten na maize tha, that i, j is the state.
That is help us decide ki abhi abhi ab khaan khaari hai.
What is the choice?
This is the choice was jump 1, 2, sub-sequence me, take or not take.
Maze me, move right, move down for the choices.
Base case, that means we should stop.
These were the choices, right?
So, in the case, we have to stop.
So, in the case, we have to stop.
So, in the case, we have to stop.
So, in the case, we have to stop.
So, in the case, we have to stop.
You make a choice, explore possibilities to recursion, go deeper and undo that choice and try different possibilities.
## [75:30]
So, we do push back, we go there and come back and pop it back.
Now is, why do we undo?
So, if current path is 1, now recursion, explore all possibilities starting from 1.
So, for example, the climb stairs are, in climb stairs.
Let us say we made a jump of 1, we explore all possibilities.
## [76:00]
When we came back, we undo this choice, we remove this choice and try it now for 2.
Try it now for 2.
So, after turning, we remove 1, so that we can try other possibilities.
We have tried 1, now try it 2.
If we do not undo the choice, the path will become incorrect.
The path will become incorrect.
The path will become incorrect.
Okay?
Is everyone able to follow up till here?
Yes?
Great.
So, we have covered this already.
I think formatting should be 1, 1, then 1, 1, 1, and 3.
This should be 1, 2, 2, 1.
These are 3 possibilities.
I think it's the formatting, but I think you get the idea.
At every study you have two choices.
Jump one, jump two.
This will be the thing we are doing here.
Right?
## [76:30]
So, if you see, this is the insight, right?
That for all possible choices, choose it, move to the next place, undo that and try for
another case.
That's it.
That's it.
In every background we will be doing this only.
Okay?
I think you can now read, after this, I already discussed this concept.
Okay?
So, we just, we should understand here, what is the state, what do we mean by choices,
base, case, and why do we undo and what should we undo?
Okay?
Okay?
So, we should understand here, what is the state?
What do we mean by choices, base, case, and why do we undo and what should we undo?
Okay?
Okay?
So, we should understand here, what is the state, what do we mean by choices, base, case,
and why do we undo and what should we undo?
Okay?
So, we should understand here, what is the state, what do we mean by choices, base, case,
## [77:00]
and why do we undo and what should we undo?
Okay?
Okay?
So, you can go through that, but more important is, even if you don't go through this, more
important is that you are able to solve problems, right?
What are the important?
Even if you don't know the jargon, important part here, you should be able to solve problems
from the first principles.
What are the matter?
Okay?
No, no.
We haven't discussed time and space for recursion.
So, what I will do is, what I am planning is, because this recursion and backtracking is
## [77:30]
very much linked with DP.
Okay?
So, I will not be discussing the time and space for recursion until we start DP.
Okay?
So, you can ignore time and space for now.
We will learn about recursive course time and space when we start learning about DP in phase 4.
Okay?
I will not worry too much about the time and space for recursion and backtracking.
Okay?
Yes.
Yes, we will have one more class on backtracking.
So, in the next class, I am planning problems like I have planned.
We will cover generate parenthesis.
We will cover also keypad combinations.
Okay?
Okay?
We will also learn about Nquils.
Okay?
We will also learn about Nquils.
So, we will solve these three major ideas in the next class.
## [78:00]
Maybe if time permits, we will solve Sudoku also.
Okay?
So, I will just give you an idea.
You will just open, just google them.
You will be able to find them on Leetko.
Let's say open keypad combinations.
Okay?
So, we will solve this in the next class.
We will just give you an idea that problem is in this case-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
Let's see if it opens up.
We will solve these four in the next class-backtracking-2.
And, what is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
## [78:30]
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
## [79:00]
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
## [79:30]
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
## [80:00]
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
## [80:30]
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
## [81:00]
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
## [81:30]
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
## [82:00]
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
## [82:30]
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
## [83:00]
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
## [83:30]
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
## [84:00]
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
## [84:30]
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
## [85:00]
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
What is the question-me-hay-kya?
