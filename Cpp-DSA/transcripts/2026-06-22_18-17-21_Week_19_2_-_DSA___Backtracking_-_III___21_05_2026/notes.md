# Week 19.2 - DSA | Backtracking - III | 21/05/2026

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
So, one possibility can be, the rad can go right, right, right, then down, down, down.
## [03:00]
Yes, this can be one of the possible paths.
So, right, right, right, and down, down, down.
What other paths can be there?
One path can be, it can go right, then down, then right, down, right, down.
One more possible path.
And there can be, there can be several such possible paths.
And there can be several such possible paths.
Does everyone remember this question?
Yes?
Okay.
Now, so question everyone remembers.
Does everyone remember solution as well?
Yet, how did we solve this problem?
What do we say?
What did we say?
We say, we said, inner function will maintain where we are at right now.
## [03:30]
So, initially we will be at 0, 0 and we want to reach this particular cell.
At every step, we will have two options.
Either, from this i, j, we can either go down or we can go right.
Correct?
So, if we decide to go down, guys, what will be the new coordinates?
If we decide to go down, what will be the new coordinates?
Yes, it will be i plus 1, j.
This will be i plus 1, j.
Right?
And when we decide to go right, in that possible case, what will be the coordinates?
Yes, this would be i, j plus 1.
## [04:00]
This would be i, j plus 1.
Correct?
So, we will make these two function calls.
Obviously, we have to maintain a path also.
So, we will maintain a path.
So, when we are going down, what we will say?
Inner path, we will push back.
That we have gone down from here.
Right?
And we will pop back when we come back.
And we can say, second option can be that we can go right.
And we will do path.popback.
Everyone remembers the solution.
This makes sense to everyone.
And in the main function, we just say, start from 0, 0.
Obviously, you take input for NNM before this.
## [04:30]
Input, link, NNM, NNM.
Those trivial steps can be handled very easily.
Okay?
And maintain a path and so on.
Now, the most important question here is that, when do we stop the recursion?
When do we stop the recursion?
Does anyone remember?
Where do we stop the recursion?
From stop occurring in school?
Yes.
Out of bound condition and the destination condition.
So, when we say it is out of bound, we can say, when I has become N or J has become N.
That means, we have gone out of the grid.
In that case, just return.
This means, we have gone out of the grid.
Return from here.
Okay?
## [05:00]
Second case can be that we have reached the destination.
So, what is our destination?
The destination is, this last cell, N minus 1, M minus 1.
So, we will say, if I has become N minus 1 and J has become M minus 1.
So, we print our path.
And then finally return from.
Finally return from.
Right?
I hope this code makes sense to everyone.
Yes, we have done this a lot of times.
Same other kind of problems.
## [05:30]
Yes?
Great.
Now, we have solved the problem, when the rat was allowed to go down and right.
Now, let us solve one variation of this.
Let us solve one variation of this.
One more variation is, that now the rat is allowed.
Rat is allowed to move in all four directions.
Okay?
Now, rat can go down.
Rat can go right.
So, rat can go down.
Rat can go right.
If some, at some point, rat reaches there, it can go left also.
It can go down also.
It can go left also.
It can go up also.
Again, the problem is same.
## [06:00]
Print all possible paths.
Okay?
Now, these are some of the paths.
Some more paths can be.
Some more paths can be.
That, let us say, this rat goes right, then down.
So, I will draw a path.
It goes right, down, then goes left, then goes down, right, right, up, up, right, down, down, down.
This can be now.
Some extra paths that can come because of these two more possibilities.
Yes or no?
We can get some extra paths as well.
Yes?
We have to print all possible paths.
Just making sure.
We have to ensure.
We do not visit a cell more than once.
## [06:30]
Like, what do I mean by this?
Let's say it is possible that rat went right, then went down.
Then, does it make any sense that rat goes up again?
It will keep on going like this forever then.
Yes?
So, we are allowed to visit a cell at most once.
Does this make sense to everyone?
That, what changes when we bring left hand up?
Yes?
Yes.
Dhangra at in the mix.
Okay.
Now, guys, how do we write the code for this?
How do we write the code for this?
Can we write a similar kind of code?
That earlier, earlier, we had two options.
## [07:00]
Now, we have two more options.
Now, we have two more options.
So, we will write two more calls here.
We will make two more calls here.
So, either we could have went down.
And now, we can move up also.
We can move up also.
So, what is meant by going up?
So, I will just push u here.
So, if I go up, what will be the new coordinates?
What will be the new coordinates if you decide to go up?
Yes, this would be i minus 1 j.
Because you are deciding to go up.
Down, can I?
Down was i plus 1.
So, row number was increasing.
If you go up, row number is decreasing.
Yes?
One more possibility can be.
You can go left also.
## [07:30]
You can go left also.
You can go left also.
Right?
So, you will push l.
And what do we mean by left?
So, if we decide to go left.
That means, i would stay same.
Row will stay same.
Column will decrease by 1.
Yes?
And again,
So, these will be the four possibilities that we can have.
Either go down or go up.
Go right or go left.
Thicken.
Now, when do we stop?
This is the most crucial part now.
When we reach a destination, we can simply print our path.
That's great.
That's great.
Okay.
Now, guys, think about this.
Out of the grid.
Earlier, you could go out of the grid only by moving in right and down.
## [08:00]
Yes?
So, in the first question, what was there?
Rad was moving right, right, right or down.
So, at every point, at every point,
either row was increasing or the column was increasing.
We said, the rat can go outside because of,
let's say, if the column exceeded or the row exceeded.
But this time, because the rat can go left also,
so, if we kept on going left, left,
he can go out of the grid from here as well.
From the left boundaries as well.
Earlier, rat would go outside
either because of this boundary or this boundary.
Great.
Now, rat can go outside because of the upper boundaries as well.
## [08:30]
Because, what if, if he kept on going left, left,
or he kept on going up, up.
So, we have to handle these two conditions as well.
Okay.
So, what we have to change here?
What we need to change here?
Yes.
Can we say, if I became negative or I became minus one,
then also it has went out of the grid or J has become negative.
Then also, the rat has gone out of the grid.
Yes.
Are these changes clear to everyone?
Like, what changes we have made so far in this problem?
Not a lot of changes we have done.
## [09:00]
Very simple changes, right?
But, now, a very crucial question.
Guys, will this code work?
Will this code work?
Do you see any problem in this code?
Do you think there are some cases where it can fail?
It can cause some problems.
Yes.
There can be some infinite condition that the rat keeps on visiting the same cells again and again.
So, what can happen?
Let's see.
So, let's say we have said, the rat starts from here.
He goes down.
He goes down.
He went down.
He went down.
## [09:30]
He went down.
Again, he tried going down, but he went out of the grid.
So, he will come back.
Now, instead of going down, we will say, rat, can you try going up?
But, if we go up, that means these cells are getting visited again and again.
They are getting visited again and again.
Yes.
So, how do we make sure that the rat doesn't visit the same cells again and again?
How can we do that?
Any ideas?
Yes.
Perfect narration.
Perfect.
Yes, we can do that as well.
Correct ratio.
You guys are right.
You guys are right.
Nice.
What we can say is, okay.
So, I'll just draw a similar diagram here.
## [10:00]
Initially, the rat is here.
Initially, the rat is here at this particular cell.
Okay.
Okay.
What I will say is, because we start our journey from this rat, from this cell, I will create
one more array, I'll call it the visited array.
Okay.
Every cell in that visited array, so I can remove this rat for now.
I will say every cell in that visited array will be false.
Here, abhi humne isko visit nahi kiya.
We have not visited this cell.
Not visited, not visited, not visited, not visited, not visited, not visited, not visited,
## [10:30]
not visited, not visited, not visited.
Okay.
Great.
Now, we start our journey from 0, 0, 0, right?
So, first step, as soon as we reach at this cell, after these base conditions,
we write one line here, that is very crucial, we write visited, visited of i, j as 2.
We write one line here, visited of i, j true.
So, what this line will do?
It will say, achha, abhi, abhi, 0, 0, par ho, mark it as visited.
Isse, abhi, true mark kare kare kare kare kare kare kare.
Ki humne isko visit kare liya, don't, no need to come back here again.
Thik it.
Now, go down from here.
So, we reach at this cell, we reach at this cell.
## [11:00]
Yaha bhi humne isko true mark kare denge.
We'll mark this as true.
Again true mark kia.
Then, it will call again for down, again for down.
We'll mark this cell also.
We'll mark this cell also as true.
Sahi hai, badhi hai.
Again, we have reached here, we'll try going down again.
Okay, it goes down, it says, achha, yeh bhi hap visit ho chuk hai.
Yeh bhi humare path mein hachuk hai.
This is also in our path right now.
Great.
Now, again, you try going down from here.
You try going down from here.
You reach out of the grid, you come back here.
Now, you will try going up.
You will try going up.
Up, up, you will, if you try going up, you will say, achha, it is already visited.
## [11:30]
That means, it is in my path right now.
Guys, what does this means?
If it is already visited, that means, we cannot go back.
Yes.
If it is already visited, that means, we cannot go back.
So, let's just add a condition here.
If you have reached out of the grid, or we can say, if this cell is already visited.
If cell is already visited, you can return from here.
You won't find any path from here because we are not allowed to go to same cell twice, same cell twice.
## [12:00]
Okay.
So, just add this line, just add this line.
Okay.
Great.
Now, from here, from here, you said up, then you can try going right.
So, you went right, you mark this as true.
You mark this as true.
You mark this as true.
Great.
Now, from this cell, you will try going down first.
## [12:30]
Down jana possible nahi, it is out of the grid.
You will come back, you will come back here directly.
You will try going up.
Achha, you can go up.
We can go up.
Now, from here, what will you say?
Can you go down?
So, when a call will be made for down, what will happen?
It will say, it is already visited, return from here.
Return from here.
So, now, this cell will try going in the right.
Sorry, down is tight.
It will try going up.
It will try going up.
It will go up.
Yes, it will try going up.
Achha, abh yaan par kya hoga?
Similar thing.
Similar thing.
It will try going down, but down to nahi jaya paaye ga ho.
So, it will go up.
## [13:00]
It will go up.
So, when it goes up, again.
Again.
Now, you cannot go down from here.
Already visited.
You can't go up out of the grid.
You can't go left.
Left-hi nahi jaya paao ga, right jaya paao ga.
So, you go right.
You go right.
And so on.
And so on.
So, is this idea somewhat makes sense to everyone?
That how did we maintain ki, yaar, yeh cell, agar already visited ho gaya hai, no need to go.
No need to go.
After, yeh bish ke ni cha na si.
This line should be here.
Okay.
## [13:30]
Yes.
There is one more thing we have to write here.
When all the things are explored, when all the things are explored, and when we go back
to the previous function call, we have to mark it again as unresested.
Again mark it as false.
When you leave from here.
When you leave from here.
Now this code is completed.
Now this code is completed.
Okay.
Why did we add this line?
That can be a doubt.
Yes.
This last line can be a doubt.
Yes.
So, let's see one more case.
Let's see one more case where this will make more sense.
## [14:00]
See ya.
I'll make a smaller grid so that you understand the idea for this as well.
Okay.
Let's make a small grid like this.
Okay.
So, let's take this grid.
Let's say guys, we have this grid, right?
So, rat will start from here.
## [14:30]
Rat will start from here, right?
From 0 to 0.
What do you say?
You mark this as true.
Now from here.
What will you try?
You will first try going down.
So, abhi takka juh mara path ho ga.
Tell me what.
If you try going down here.
So, path is right now just down.
Just this down.
See ya.
You have reached this cell.
It is not visited.
So, we'll mark it as visited.
Okay.
Ye visit ho chuka hai.
Now, from here.
You will again try going down.
So, you go down.
Great.
Now, from here.
So, path has become now.
Down and down.
Path is now.
Just down and down.
Okay.
## [15:00]
Now, from here you will try going down again.
But when you go down, what will happen?
It is out of the grid.
So, you come back.
You come back here.
You will say, achcha.
Don't go down now.
Try going up.
So, when you try going up here.
What will happen?
It is already visited.
So, you again come back.
You again come back.
Now, you try going right.
So, right here you try gare ga ho.
So, it goes right.
So, path becomes down, down, right.
Great.
Now, from here.
Again, it can't go down.
Out of the grid ho jay ga.
Can it go up?
Yes, it will go up.
So, ye visit ho gaya.
It is visited.
We'll say path is right now.
Down, down, right up.
Okay.
Now, from here.
What will happen?
## [15:30]
Up.
Again, we have went up.
Now, what will happen from here?
It will try going down.
Down already visited.
Can't go there.
Up.
Out of the grid.
Can't go there.
Okay.
Then, it will try going right.
So, when it goes right, you will say, achcha.
We have reached here.
It has also visited.
Path has now become down, down, right, upright.
From the right, you have pushed up here.
We have done this path.
Now, what will happen from here?
You will try going down.
You go down.
You reach here.
Path has become this.
## [16:00]
Again, you try going down from here.
You reach here.
Now, you have reached your destination.
Yes.
So, this is one of the paths.
This is one of the paths.
You went down, down.
Right, up, up.
Right, down, down.
Perfect.
Okay.
It is perfectly fine.
This thing is done.
Now, whenever we reach at this cell, we can just return.
Okay.
Great.
Now, we come back here.
We come back here.
We have said, we have been down.
So, we will pop back this down.
When we come back.
When we come back.
Okay.
Now, from here, it will try going up.
## [16:30]
Can it go up?
No.
It can't go up.
Not allowed.
It is already visited.
Then, can it go right?
No.
It will go out of the grid.
Can't go right.
Can it go left?
No.
Out of the grid.
Can't go left.
Can't go left.
So, now we're just saying, we have explored all possibilities for this particular cell.
Right.
Now, this cell will be removed from our path.
It will again go back.
We'll again go back to this particular location.
Yes.
So, when we go back there, we will pop back this down.
And we will mark this as unvisited.
Right.
We have to mark this as unvisited because now it is no longer in our path.
Now, we have to mark it as unvisited.
## [17:00]
Now, from here, we have tried going down.
We have tried going down.
Okay.
Can we go up?
No.
Out of the grid.
Can we go right?
No.
Out of the grid.
Can we go left?
No.
Already visited.
So, now you can mark this cell as unvisited and go to its previous caller.
You can mark this cell as unvisited and go to its previous caller.
So, we will say, you have explored going right as well.
You have explored till right.
Can you go left from here?
No.
You can't go left from here because it is already visited.
So, we can mark this as unvisited.
## [17:30]
Go back to its caller.
So, we will go here.
We will go here.
So, this cell we have tried going down, going up.
Now, we will try going right.
Okay.
Can we go right from here?
Yes.
It is not visited.
That means we can go to right.
So, we go here.
We mark it as true.
Yes.
Now, this was the important part.
That if we wouldn't have marked this as false,
then we would have missed out on a path like down, down, right up, right down.
Does this make sense to everyone now?
That why we are making this false?
## [18:00]
Because if we do not make this false,
all future paths cannot be explored.
We have to keep this path and this visited area in sync with each other.
That means path change will be true.
Does this make sense to everyone?
It is clear to everyone that why we have marked false?
Right.
Rather than saying no.
So, rather than, can you understand this thing?
If we don't mark false, then we could not go here again.
Because everything would have marked true only.
## [18:30]
Still, it is not in our path right now.
These cells are not in our path right now.
If they are marked true, because of this condition, we will come back.
We will come back because of this condition.
Right.
So, it is important.
When a cell is completed, when we explode all possible directions,
we have to mark it as false as well.
Mark it as false as well.
It has the same reason as,
ki jab bi hum pop back karte hain.
When we pop back, why do we pop back?
So that, ye chee se path mein na ra hai.
Right.
Why we mark it as false?
Kyu ki ye bhe chee se path mein na ra hai.
That's it.
Clear to everyone.
## [19:00]
Doesn't it, it is still not clear?
I would suggest, watch the recording once again after the class.
And just try with some examples.
This will be clear.
Thank you.
## [19:30]
Thank you.
Thank you.
## [20:00]
Thank you.
Thank you.
## [20:30]
Thank you.
Thank you.
## [21:00]
Thank you.
Thank you.
## [21:30]
Thank you.
Thank you.
## [22:00]
Thank you.
Thank you.
## [22:30]
Thank you.
## [23:00]
Thank you.
Thank you.
## [23:30]
Thank you.
## [24:00]
Thank you.
## [24:30]
Thank you.
## [25:00]
Thank you.
## [25:30]
Thank you.
## [26:00]
Thank you.
## [26:30]
Thank you.
## [27:00]
Thank you.
## [27:30]
Thank you.
## [28:00]
Thank you.
## [28:30]
Thank you.
## [29:00]
Thank you.
## [29:30]
Thank you.
## [30:00]
The same reason as, ki jabbi hum pop back karte hai, when we pop back, why do we pop back?
So that ye cheeze a path mein na ra hai, right?
Why we mark it as false?
Kyu ki ye bhe cheeze is path mein na ra hai.
That's it, clear to everyone, but then if it is still not here, we say just watch the recording
one second after the class and describe with some examples.
This will be here.
## [30:30]
Everything would have marked only and still it is not in a path right now.
These cells are not in a path right now.
If they are marked true, I'm just finding him up because because of this condition.
We'll come back, we'll come back, we will come back because of this condition, right?
So it is important when a cell is completed, when we explode all possible directions, we
have to mark it as false as well.
Mark it as false as well.
It has the same reason as ki jabbi hum pop back karte hai, when we pop back, why do we pop
## [31:00]
back?
So that ye cheeze path mein na ra hai, right?
Why we mark it as false?
To ki jabbi hum pop back karte hai, that's it, clear to everyone?
Other than if it is still not clear, we'll just watch the recording one second after the
class and describe with some examples.
This is the video.
## [31:30]
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
## [32:00]
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
## [32:30]
Thank you.
Thank you.
Thank you.
## [33:00]
Thank you.
Thank you.
## [33:30]
Thank you.
Thank you.
## [34:00]
Thank you.
Thank you.
## [34:30]
Thank you.
## [35:00]
Thank you.
Thank you.
## [35:30]
Thank you.
Thank you.
## [36:00]
Thank you.
Thank you.
## [36:30]
Thank you.
## [37:00]
Thank you.
Thank you.
## [37:30]
Thank you.
## [38:00]
Thank you.
Thank you.
## [38:30]
this condition right so it is important when a cell is completed when we explode all possible
directions we have to mark it as false as well mark it as false as it has the same reason as
## [39:00]
when we pop back why do we pop back so that right why we mark it as false
and describe it some examples this will be
## [39:30]
you
## [40:00]
you
## [40:30]
you
## [41:00]
you
## [41:30]
you
## [42:00]
one three two more can be two one three
some more can be two three one some more can be three one two three two one right so this is how we
can shuffle all these elements this is how we can shuffle all these elements right so our goal is
to print all possible permutation our goal is to print all possible permutations yes everyone
## [42:30]
gave the problem statement can you understand the problem statement that what we want to solve
yes we have to figure out all possible arrangements we have to figure out all possible arrangements
okay now how do we start this problem how do we start this problem okay so initially we have this array
with us initially we have this array with us right okay now guys tell me we have to uh figure out all
possible arrangements right so at the very first place who can come for the very first place what
choices do we have can one come at the first place can we have a one at the first place
## [43:00]
and as soon as we said ki first place to one now we cannot take this one once again we cannot take
this one again so i'll just cross it out here one quality place right what other options do we have
for the first position to be asked yes definitely to be asked who can also come at the very first place
so if we keep two at the very first place two at the very first place we say we have kept two at
## [43:30]
the first place now we cannot take two once again because it is already taken it is already taken
right similarly there is any other option that we have for the first position yes we can keep three
also we can keep three also so if we keep three at the first place if we keep a three at the first place
there we have kept two here we have kept one if we keep three at the first place that means now in
the next calls next calls we cannot take three once again we cannot take three once again yes okay then now in this
## [44:00]
this array we have two people remaining we have two people remaining in this array right so for the
next place guys for the next place what can come we can have either two or we can have three yes so if
we decide to take two if we decide to take two here we have taken a two right and for the next call
for the next calls we cannot take two once again because two is already taken right or from this place we
we could have taken three as the next guy we could have taken three as the next guy if we would have
## [44:30]
we would have taken three then the remaining options for the future calls would have been that we have
taken three also so we will mark this three as false it is also used now okay now from here we have only one
element remaining and one place remaining there is only one option we can just place three so we place
three at this particular cell we place three at this particular position and say now everyone has been
used everyone has been used great so everyone has been used that means this is one of the permutation
## [45:00]
one two three is the permutation right here again only one person is left so we can just take this
only at this particular position we can only take two as soon as we take two we would have used all
the elements you would have used all the elements from here right so as we have used all the elements
right so what path we have got from here we have got two sorry we have got one three and two this is the
next permutation so we have covered one two three we have covered one three two similarly guys when we
have taken two for the first place now for the next place here you will have two options either you
## [45:30]
keep one or you keep three so what will happen from here from here you will say
either you can keep one here or you can keep a three here if you decide to keep a one that means
now from the choices you have used what you have used two already now you have used one also if you
took three from here if you took three from here that means the remaining choices are left is only this
one because you have used two and three already and now because only one element is remaining only one
## [46:00]
choice is there that is this three okay so now this has also been taken this has also been taken
and we have got one more permutation which is this path that is two one and three similarly here also
we have taken two three here only one possibility left
you can only take one from here so we just cross it out we have taken everyone we have taken everyone
that means we have got one more condition that is what that is this two three and one and the same
## [46:30]
thing will work for this three as well yes you have taken three now you have two options either take one or two
then one option left two one this will cover three one two and three two one is okay is everyone
getting the idea that how we are approaching this problem yes or no yes so initially what we will
say what we will say here for the first place we can use any of them we can use any of them let's
say we use one here let's say we use one here so once we have used this one we cannot again use
## [47:00]
one right so in our path we will push back one and make sure that we cross this out because we don't
want to give one free second use of them yes so guys now the question is how do we cross this out
how do we cross this out how can we cross this out yes yes perfect can we maintain a true false
sign of array i will maintain an array so we have an array like this i will maintain one more array
let's call it used okay have we already used that element or not use that initially everyone is false
## [47:30]
false and false that i have not used the element at index zero i have not used the element at index one
i have not used the element at index two okay so in our function in our function i will keep three things
first is this array the array given to us this a array right along with that i will keep this use array
that what has been used till now this used array and the path and the path that path is a super
important thing because last minute okay now now we can see for the current position for the current
position that is the first position we will have all these options so once we will make a call by
## [48:00]
keeping one here then we'll make a function call by keeping two here one call while keeping three here
and so on so my all the options my all options are present in this array in this a array so i can see
so for i equal to zero i less than n these are all my options these are all my options
right but i have to make sure that this element has not been used already this element has not
been used already right so let's just write a condition that if this element if this ith element
## [48:30]
is not used if it is not used then we can use it at the current place so i'll say path dot pushback
array of i so we have given this one a chance to be present here and we will say that this one has been
used so do not use it again for the future calls what will you say here you will say used of i is
true used of i is true that means you have crossed this out you have crossed this out and now you're
going at this place so now you'll make a function call too the same thing array remains same you have
crossed out used and you will pass the path as well you will pass the path as well right so what
## [49:00]
will happen from here you have kept one you have pushed this one into the path into the path array
you have crossed this out you have made a function call here so you have
and again you will say one is already used so we cannot keep one here so is not used
so we can keep a two here great we can keep a two here you will say one two has been used in your path
you have one two you can only use three you have used three you will push back into your path three
pushback right you say cross out here okay yes now you have crossed out all the elements now you have
## [49:30]
crossed out all the elements what does that mean key we have got one arrangement we have got one
arrangement how do we check for this how do we write the base case for this so at every step path is
growing path is growing so can we have been path dot size becomes equal to a dot size when the path
exactly becomes three when path exactly becomes three that means we have got our answer we can print our
path from here and return and return and return yes only one thing is remaining now when you go back from
## [50:00]
here so you have kept three you cannot keep anything else so you go back so you pop back you pop back the
current element from the path at the same time you say now it is no longer being used now it is no longer
being used you can mark use dot i as false again the same concept when something is getting removed
from the path when you are going back you are saying it is now not being used covered all the options go
back now two is also not being used in your path you just have this one now you will give this three a
chance so we'll do path dot pushback three you will mark this cell as used you will go here only two
## [50:30]
will be called and you will eventually stop here as well so is everyone getting the idea is everyone
getting the idea that how this code will be working how this code will be working
yes all clear yes so really there can be more ways to solve this problem as well i have taken the
simplest possible way to solve this problem okay the most intuitive way right that we start from
where we see a chave to form combinations so what is the first thing we can put at the first place
## [51:00]
either we can start with one cross it out or we can start from two cross it out or we can start from
three cross it out and in the future call just check the same thing only the things that are not
crossed out we can take them that's it so it is very standard backtracking right that you
keep something in the path that you keep something in the path you take this and then you undo that
then you undo that and try the next possibility
so how to try the next possibility this loop tries the next possibility right
## [51:30]
okay clear it everyone
this should not be the doubt right now
if you have doubt in this path.popback i would recommend boss the first lecture we have covered it there
## [52:00]
for this example okay so we can get uh i'll quickly do a small try run let's see
so let's say right so the game starts from here that you have this array with you
right okay so initially your path is empty your path is empty right now
path is empty right now okay so path is empty a is of size three so they are not equal so we'll come here
okay so we come here we'll say for the first place we can either keep a one or we can keep a two or we can keep a three okay so
## [52:30]
we say keep a one here so one is not used one is not used that means we can one is not cross out right
so we can keep one here so in the path we say push back one we pushed back one right at the same time
we say it is so we push back one to the path and we cross it out so that we don't use it once again
now we make a function call to the next part now this is our array now what can come at the next
place either we can have two or three we again run a loop over this one is crossed out that means we
cannot put it here it is already used can we keep a two here yes we keep a two so we do path dot push
## [53:00]
back two we do path dot push back two okay and mark this as two can be used earlier great now we
make a call at this particular location at this particular location now we'll say we cannot we
again run a loop over this array we cannot keep one it is used cannot keep two used three is not
used we can keep three so in our path we will push back this three we will push back this three yes
mark it this three as used and now we check the size of path has become same as size of the array
so we print this part we print this foundation one two three and return and return so you reach back
at this place you reach back reach back at this place right so from here what you will do now you
## [53:30]
will say is three koa unused mark kardo three is now unused you make it again you remove across from
here and remove this three from here because you have reached here again now this three is no longer
a part of your path or your answer so remove it when you have reached here so you said there was only
one option that we could have kept three here so now you go back here you go back to this
location you have said we have kept a two here we've kept a two here and then made a call
you came back so remove that now two is no longer being used in the array so remove the cross from
here and do path dot pop back remove this two from the path because you reached back here again
## [54:00]
now you will give this three a chance you will say go to the three now this three is used and put it in
in the path okay now you will say one is used you cannot put one here two is not used you can put
it to here you will say path dot pushback to market as used go here completed printed return so you have
used uh two from here now you will unmark it because you've reached back here again now two is no longer
in the path so remove two from here and unmark it and unmark it i hope this makes sense now whenever the
## [54:30]
recursion goes back to remove this from the path so that we can explore all possibilities so we can
explore all possibilities got it great so i think guys this should be very trivial now
otherwise we will not be able to explore all possibilities this thing will become more clear
when we solve the next problem next problem is super amazing next problem is n queens how many of you have
played chess before do you guys know basic rules of chess yes okay so let's say we have a chess board
## [55:00]
let's say we have a chess board here something like this okay
so it is a four cross four chess board in reality let's say eight cross eight something like that right
let's say we have a four cross four chess board right so we are currently interested only in queens
## [55:30]
only in queens right so let's see if i guys if i place a queen here can you tell me this queen
will attack which all cells which all cells will be attacked by this queen
i've been missing interested in queens diagonal right so this queen will be attacking these diagonal
these diagonal as well so i'll just mark it which all cells are being attacked so i think this will be
attacked this will be attacked this will be attacked this will be attacked because queen attacks diagonally
## [56:00]
is anything else any other cell that will be attacked by this queen
yes can we say the same column this will also be attacked this will also be attacked this will also be
attacked the same column will be attacked and same row will also be attacked
right draw the lines so queen is attacking this row this column this diagonal and this diagonal yes
so queen attacks in all four directions this or this horizontal vertical diagonal one diagonal two it
## [56:30]
attacks in all possible directions right now the problem is the problem is so question name is n queens right
so we are given we are given a n cross n n cross n grid or we are given n cross n chess board
and along with that we are given n queens we are given n cross n chess board and we are given n number of queens
our task is to task is to place all the queens in such a manner
## [57:00]
that no queen is being adapted so let's say if we are given if we are given a four cross four chess board
right system of all of this stuff
okay so we are given a four cross four chess board in this case right so guys if n is four in this case so
chess board is of four cross four that means we are given four queens so first queen second queen third
## [57:30]
queen fourth queen we are given four queens okay so we have to place these four queens on this chess board
such that no one is attacking each other okay so let's try to play some queens let's say i place the first
queen at this particular location okay now guys tell me one thing as soon as i place the first queen here
can i place the next queen in the same room can i place the same queen in the next room is it possible
no right can we say one queen exactly one queen will be placed in a single room
## [58:00]
we cannot have two queens in the same right otherwise they will keep on attacking each other
fallout and we have to place exactly four queens so we will be assigning only one row to a queen so that
they don't attack each other let's say at least row wise yes right let's say we have kept the first
queen here now instead of trying the possibilities for the same row can we directly move to the next row
## [58:30]
and try somewhat here somewhere here yes okay can i place the next queen at this location can we
place the next queen at this location yes or no no what is the problem yes if we keep a queen here it
will be getting attacked by the above queen so it is not allowed yes can we place a queen here can we
place a queen here no we cannot again they will be attacking each other diagonally not allowed then what
we can do can we place the queen here can we place this queen here yes it is one of the possibilities
## [59:00]
you can place second queen here now you have placed the second queen here now the next queen cannot be
placed in the same row so now we can try placing it in the next row somewhere in the next row okay can
we place the next queen here no attack can we place it here no attack can we place here no again being
attacked oh no that means we were not able to place any queen in this row in this row guys if we were
not able to place any queen in this row does it make any sense to try this in the next row does it make
## [59:30]
any sense to try this in the next row no right we cannot keep any row empty because we have to
exactly place one queen in one row right so what do we do from here we backtrack we backtrack here
we were not able to please place any queen here so last call last time we have done at this place
we have kept the second queen here now instead of keeping the second queen here let's keep it here
okay we have kept the second queen here great now the next one can we place the next queen here no
## [60:00]
here no attack here no again big attack here again big attack not possible so what do we do we backtrack
so we go back here we said yeah let's try for the next cell so can we place this third queen here can
you place it no it will get attacked it will get attacked it will get attacked can we place it here
## [60:30]
no again this will get attacked that means this third row so what do we do we backtrack we back to the
previous row now we'll say we have try we have tried keeping queen at all possible cells so we backtrack
from here as well we said first queen was placed here let's try putting this queen on the next cell
so we kept this queen here we kept this queen here great now move the next row and try facing the next queen
can we place the next queen here no attack here no again attacked here no again attacked here yes we
## [61:00]
can place it here there is here there is no attack so we reach here at this particular location yes can
we place the next queen here yes not a problem now we attack now then go to the next row can we place
the next queen here no here no here yes we place here we go to the next row we say everyone is now
being placed everyone has now been placed so this is one of the possible answers this is one of the possible answers
is this idea somewhat makes sense to everyone that what we are trying to do
yes so we're trying for every possibility we're trying for every possibility okay so how do we solve
## [61:30]
this problem how do we solve this problem i'll start writing some code for this let me know something
doesn't make sense so as initially initially we need one empty board like this we need one empty board like
this
initially we'll say our board is empty like this like this
it is empty right now okay so we'll write a function f we'll write a function f which will say
## [62:00]
currently we're on which room abhi ham is roper so let's call it room or you can call it i also
currently we're on which row and we'll maintain this board also we'll maintain this board also
initially this board is empty this board is initially empty no queen has been placed right okay now we
start from the very first row we start from the very first row now we can try placing queens one here let's
try first of all try placing a queen here then we make a call to the next row then we when we come back we
remove the queen from here and try using the queen here then again go to the next row come back remove
## [62:30]
from here place it here and so on so what we'll say we'll traverse over this row we'll say for j
equal to zero j less than n j plus plus okay we'll check if we can place a queen if we can place a queen
at i comma j if we can place this queen at i comma j we'll write a function for this
equal attack already now there is no attack being happened if we try placing here if we can place a queen here
we'll say board of ij you do board of ij equal to queen and now you go to the next row now you go to
## [63:00]
the next row right when you come back you remove the queen from here you again make this place empty
you again make this empty or you can put a dot dot means empty okay again here make it empty and try
placing on the next end yes right and when do we stop the recursion when do we stop the recursion we
stop the recursion when we have placed all the queens and the row reaches here and the row reaches here
## [63:30]
you can see when i becomes n when if i becomes n we can stop the recursion we can print this board
and return from it we can print this board and return from it there is any doubts in this code any doubts in
this code
we look at this can place function we look at this can place apart from this can place like is this idea
that you place a queen in this cell go to the next row right try all possibilities there come back
## [64:00]
remove queen from here and type of the next cell okay is this idea clear to everyone
yes now the only challenging part here is that how we can write this can place function this can place
function okay how we can write this can place function okay let's discuss about this can place function
yes let's let's imagine uh let's say we were at this particular location let's say two queens have
already been placed like this okay and now we are trying to place a queen here at we're trying let's
## [64:30]
say at first let's say this thing if i'm trying to place a queen here where i need to check ki queen
already placed i think we need to check first of all in the same column above we should check where in the
the upper diagonal this also guys do we need to check in the same row ki koi queen already here
place like nahi do we need to check here no no need to check here because abhi tak kisi
so we are placing one queen per row so we have only placed queens on top of this
## [65:00]
so just check in the same column in this direction and in this direction should just check in these three
direction does this make sense to everyone because here nothing is placed right now right they all are
empty right now so we just need to check in the upper part in the same column in this part and in this
part so we only need to check in these three parts if we already get if we get a queen already placed in
any of these directions we will say we cannot place a new queen here we cannot place a new queen here okay
## [65:30]
so let's see how we can write this can place function so this will be a boolean type of function
can place she can so we'll try for i comma j that can we place this can we place a queen on i comma j
or not we obviously have to send this board also to send this board also but this will not know
here right okay so we have to check in three parts three directions first of all same column
## [66:00]
and diagonal one and diagonal two if we just check in these three directions over this diagonal and this
diagonal should be good to go guys how do we traverse upwards how do we traverse upwards
let's give this a better name
## [66:30]
Thank you.
## [67:00]
Thank you.
## [67:30]
Thank you.
## [68:00]
Thank you.
## [68:30]
Thank you.
## [69:00]
Thank you.
## [69:30]
Thank you.
## [70:00]
So, we will try for i,j that can we place this, can we place a queen on i,j or not?
We obviously have to send this board also, we have to send this board also.
Otherwise, this will not know.
So, we have to check in three parts, three directions.
First of all, same column and diagonal one and diagonal two.
If we just check in these three directions, if we just check in these three directions.
If we just check in these three directions, this diagonal and this diagonal, it should be good to go.
Okay.
Guys, how do we traverse upwards?
## [70:30]
Let's give this a better name.
We don't get confused between loop variables in this.
Let's call it x, y.
Can we place a queen at x, y or not?
Okay.
Guys, to check for the same column, we need to check from row zero till this current row and column remains the same or let's call it r comma c.
Okay.
Guys, how do we check for the same column?
## [71:00]
Can we say that we start from this location and we'll keep on moving up step by step?
Start from here and keep on moving up and keep on checking.
So, we'll say we will start from the same cell.
I will be r and j will be column.
This r comma c.
Okay.
How do we move up?
How do we move up?
So, when you want to go up, that means the column will be up.
The row number will keep on decreasing.
The row number will keep on decreasing.
So, can I write?
## [71:30]
Can I write here?
While this i is greater than or equal to zero, you just check.
If a queen, if board of i comma j already has a queen, you return false from here.
Otherwise, you do i minus minus.
Otherwise, you do i minus minus.
Can everyone understand this?
That how we're moving in the same column like this step by step?
And if at any spot we find a queen, we say answer is false.
We cannot place a queen.
That's right.
That's right.
That's right.
Now, guys, the next part is how we can move in this direction.
## [72:00]
In this direction.
What is this diagonal?
If you move this cell here, that means your row is decreasing.
Row decreases by one and column also decreases by one.
Yes.
Again, row minus minus, column minus, row minus minus, column minus.
Can we write the same thing here as well?
For the first diagonal, what is happening?
## [72:30]
Again, i is starting from the initial location, this particular cell.
Again, a while loop.
While i is greater than or equal to zero.
At the same time, j is also decreasing.
So, j is also greater than or equal to zero.
And we'll do j minus minus it.
That's how we can traverse in this direction also.
In this direction also.
And if we get any queen, if we get any queen, answer is false.
Answer is false.
Similarly, tie for this direction as well.
Row again decreases, but this time column increases, column increases.
## [73:00]
Row decreases, column increases.
So, i minus minus and j plus plus.
So, same code.
Just j plus plus.
Now, j can cross that diagonal.
Cross the grid.
So, it will be now j less than.
j less than.
And if these three loops ran perfectly without any problem,
that means this, these locations are empty, then we can return true at the end.
We can return true at the end.
Yes, we can place a queen here.
Yes, we can place a queen here.
## [73:30]
Does this make sense to everyone?
That how do we write this can place function?
It is the most challenging part of this problem.
Can place function.
How do we decide that?
Isn't it right?
Any doubts in this part?
Any doubts in this problem?
So, now what we are trying?
How do we call this function as a main function?
From main we will say
that initially our board is empty.
## [74:00]
Board is empty.
So, call for zero and pass this board.
So, first take input for this n.
Dimensions and then create a board of n cross n.
Create a n cross n board.
Make everyone empty in the beginning.
Right?
That's how we can solve this problem.
Start from the first row.
You say, can we place a queen here?
Okay.
If you can, place a queen here.
Go to the next row.
Can you place a queen here?
No.
Can you place a queen here?
No.
Can you place here?
No.
Can you place here?
Yes.
Place it.
Go to the next row.
## [74:30]
And so on.
When you come back, remove from here.
Remove one queen from here.
Try for the next cell.
Try for the next cell.
If it is there.
This code will explore all possibilities.
This code will explore all possibilities for us.
Okay.
Understood?
Great.
Similarly, you can get some similar questions on other chess pieces.
Like, can you place kind of n knights?
Right?
So again, that will also have some similar concept.
You will try for every cell.
That can you place a knight or not?
Can you place a knight or not?
Something like that.
## [75:00]
The core concept, the core idea will remain same.
That you try for every particular cell.
You check, can we place here?
Okay.
If we can place, place.
Go to the next cell.
You come back, remove from here.
Try for the next possibility.
Try for the next possibility.
What will change is this can place function will change.
This can place function will change.
Okay.
Great.
So, now let's take a break for five minutes.
Let's take a five minutes break.
It's 9.45.
Let's take a break.
Till 9.50.
And then we will solve the last problem for the day.
That is Sudoku solved.
I'm clearing the notes.
## [75:30]
You can quickly revise them if you want.
You can have some water.
And then we will continue in the next five minutes.
I'll send it to everyone.
All right.
Let's see you in next five minutes.
## [76:00]
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
## [76:30]
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next six minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
## [77:00]
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
## [77:30]
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next five minutes.
We'll see you in the next six minutes.
We'll see you in the next five minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
## [78:00]
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next seven minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
## [78:30]
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
And we'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
## [79:00]
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
We'll see you in the next six minutes.
## [79:30]
We'll see you in the next six minutes.
We'll see you in the next six minutes.
Okay, so is everyone back?
Let's continue.
Okay.
Next, from here we have Sudoku solver.
Guys, how many of you played Sudoku before?
Have you seen at least this kind of diagram before in your newspaper or somewhere else?
## [80:00]
Yes.
So what is the aim of Sudoku?
Like how you have to solve this?
Let's say we're given some partially completed Sudoku, right?
So we have numbers.
We have numbers from one to ninth, right?
In every column, in every column, one to nine will be present exactly once.
If I place a one, one cannot come once again.
This would be unique.
This would be unique, right?
It can be five, six.
Let's say if we already have a nine in this row.
So nine.
Eight.
Can we put a one here?
## [80:30]
Yes, we can.
So everyone remains unique.
So I'll copy the rules formally.
So these are our formal rules.
So each of the digits one to nine must occur exactly once in each row.
Okay?
Each row digits one to nine must occur exactly once in each row.
Okay?
Each row digits one to nine must occur exactly once in each column, right?
## [81:00]
And each digits one to nine must occur exactly once in each of the nine three cross three subgrade.
It means that this is a box, right?
It means that people should not repeat.
People should not repeat.
People should not repeat.
People should not repeat, right?
Every row should have unique elements.
Some repeat row, some column, that's our end goal.
That's our end goal.
Right?
Everyone understands that what we have to solve.
What we have to solve.
Right?
We have to complete this Sudoku.
We have to complete this partially for Sudoku.
So after completing, we should get something like this.
## [81:30]
Should get something like this.
Okay?
If you want, you can verify.
Every box has unique elements.
Unique elements.
Unique one to nine.
No one is repeating in the box of three cross three.
Right?
No one is repeating in the row.
Every row has unique elements.
No one is repeating in the column also.
You can check any column.
Just people are being shuffled.
One to nine is being shuffled in every row in every column such that no one repeats in any one of them.
And this box also contains unique elements.
This box also contains the unique elements.
Okay?
Did everyone get the idea that what we have to solve for?
## [82:00]
What we have to solve for?
Yes?
Great.
Now, we are given a partially filled Sudoku.
Right?
Okay?
So we can start from the very first cell.
Guys, if five is already placed here.
If five already placed here.
So can we replace this five with anything else?
Do we have an option for that?
This five will remain here only.
We can't change this five.
Yes?
So if we already have a value placed here.
We cannot change it.
We cannot change it.
Again.
This place again has something already placed.
## [82:30]
So we cannot change it.
Now this is the first empty cell.
This is the first empty cell.
Now guys, if this cell is empty.
If this cell is empty.
What options do we have?
What choices do we have for this particular cell?
We will try to keep a digit from one to nine.
Between one and nine.
Yes?
So first we will check.
Can we place a one here?
Can we place a one?
Can we place a one?
Is there any problem placing a one here?
No problem.
Right?
So how do we check?
Can we place it or not?
So to check.
First of all, check in the same row.
## [83:00]
Again.
Check in the same column.
And check in the same box.
In this box.
If not present.
Keep a one here.
And go to the next cell.
Then you come back.
And if you are not able to find any possible answer.
Putting a one here.
You can try putting a two here.
But you will check.
Can you put a two?
I think we can.
There is no problem in this row.
No problem in this column.
Two is present here.
Not here also.
So we can place a two also.
Then we move to this cell.
And again try all possibilities.
Let's say.
So we come back.
Can we place a three here?
Can we place a three here?
No.
We cannot place a three.
Why?
Because three is already present in this row.
## [83:30]
So place maker finally.
Four.
Can we place a four?
Yes, we can place a four.
So we try for all possibilities.
So this looks somewhat similar to n queens.
This looks somewhat similar to n queens.
There are just very small changes.
Okay?
Let's discuss about that.
So now we will see.
In n queens problem.
We have to place only one element per row.
Only one element per row.
In n queens.
Yes.
But here we have to place multiple elements.
Here we have to place multiple elements.
In one row.
You can place let's say one here.
You can place two here.
Six here and so on.
Right?
So instead of going.
Once you place.
Instead of going to the next row.
## [84:00]
You must go to the next cell.
Okay?
Okay.
So this looks somewhat similar to n queens.
This looks somewhat similar to n queens.
Right?
There are just very small changes.
Okay?
Let's discuss about that.
Instead of going to the next row.
You must go to the next cell here.
You must go to the next cell here.
Correct?
That is the major difference.
Okay?
So let's write the code.
Let's write some code for this.
So we will see.
We will maintain the current coordinates.
So we are saying we are at i, j.
And we will also maintain the code.
That is given to us.
## [84:30]
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
## [85:00]
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
## [85:30]
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
## [86:00]
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
So we will be able to maintain the code.
And go to the next cell.
And go to the next cell.
Then you come back.
And if you are not able to find any possible answer.
Putting a 1 here.
You can try putting a 2 here.
But you will check.
Can you put a 2?
I think we can.
There is no problem in this row.
No problem in this column.
2 is present here.
Not here also.
So we can place a 2 also.
Then we move to this cell.
And again try all possibilities.
Let's say.
## [86:30]
So we come back.
Can we place a 3 here?
Can we place a 3 here?
No.
We cannot place a 3.
Why?
Because 3 is already present in this row.
So place maker finally.
4.
Can we place a 4?
Yes we can place a 4.
So we try for all possibilities.
So this looks somewhat similar to n-queens.
This looks somewhat similar to n-queens.
Right?
There are just very small changes.
Okay?
Let's discuss about that.
So now we will see.
In n-queens problem.
We have to place only one element per row.
Only one element per row.
In n-queens.
Yes.
But here we have to place multiple elements.
## [87:00]
Here we have to place multiple elements.
In one row.
You can place let's say one here.
You can place two here.
Six here and so on.
Right?
So instead of going.
Once you place.
Instead of going to the next row.
You must go to the next cell here.
You must go to the next cell here.
Correct?
That is the major difference.
Okay?
So let's write the code.
Let's write some code for this.
So we will see.
We will maintain the current coordinates.
So we are saying we are at i, j.
And we will also maintain the board.
That is given to us.
This time this partially filled board will be given to us.
Okay?
Great.
Now.
It is possible that.
## [87:30]
At this i, j.
We already have a value present.
We already have a value present.
Right?
So can we say.
If board of i, j.
It is not empty.
If it is not a dot.
That means.
Just go to the next cell.
We cannot do any change here.
So guys.
How to go to the next cell?
So from here we have to go to the next cell like this.
So row remains the same.
Column changes.
So we say.
Go to i, j plus one.
Go to i, j plus one.
Right?
Okay.
If it is empty.
If it is not empty.
Just navigate to the next cell.
Guys.
If it is empty.
If it is empty.
What do we check?
## [88:00]
So if it is empty.
If it is empty.
If it is empty.
That means.
That means we can try for some possibilities here.
So possibilities can be from 1 to 9.
So it was from i, j plus one.
Otherwise.
We will try.
Placing a digit here.
Okay?
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
So we have to go to i, j plus one.
From 1 to 9.
So let us write a loop.
For value starting from 1.
Value till 9.
Value plus plus.
## [88:30]
Okay.
Okay.
Now we will write again a function.
If.
Can place.
If we can place.
This value.
At i, j.
If we can place this value.
At i, j.
Right.
Then place it.
So say.
Board of i, j.
Equal to this value.
Once we have put it.
Now go to the next cell.
i, j plus one.
Parap.
Okay.
And when you come back.
Remove from the board.
Again make it empty.
Again make it empty.
Okay.
Does this idea.
Somewhat make sense to everyone.
That what we are trying out.
What we are trying out.
## [89:00]
There are some cases to this.
But the initial idea makes sense to everyone.
Yes.
Right.
Now.
If you can see.
I am navigating the self like this.
If you look at this code carefully.
We are traversing in a single row.
Right.
We are traversing in a single row.
Right.
Let's say.
We are traversing in a single row.
Right.
Let's say.
start here.
Already.
We went here.
Again.
Not empty.
We went here.
Again.
Not empty.
We went here.
It is empty.
We will try some possibilities.
Let's say.
We put a one here.
We went here.
Put a two here.
We went here.
Not empty.
We went here.
## [89:30]
We went here.
Put a two here.
We went here.
Not empty.
Go ahead.
Put a three here.
Go ahead.
Put a four here.
Go ahead.
Put a five here.
Go ahead.
Put let's say a nine here.
Go ahead.
Guys.
Now you can see.
If.
You reach at this particular place.
If by going right, right, right, right, right and right.
If you reach here.
Guys.
From here.
You should go where?
That means.
You need to go to the next row.
First cell.
If this row is over.
Go to the next row.
First cell.
How do I write this?
## [90:00]
How do I write this?
We can write.
If.
The columns are completed.
If J has reached M.
If the current row is completed.
You do what?
You go to the next row.
At column zero.
At column zero.
And return from here.
So that you don't.
Keep on calling this stuff.
Because.
If it is completed.
Go to the next row.
And return.
Once you come back.
Once you come back.
Right.
Does this make sense to everyone?
That how we will basically navigate.
To the next row.
So we move.
After placing.
## [90:30]
Placing.
Placing.
Go here.
Again.
You keep on placing.
Completed.
Go here.
Completed here also.
Go here.
And so on.
Then you go here.
When you reach here.
That means.
The row has become in.
Row has become in.
Now you can stop.
You can see.
If the row has become in.
You can print this board.
And return.
You can print this board.
And return.
You can print this board.
And return.
Okay.
Is this idea clear to everyone?
You can print this board and return. Okay. Is this idea clear to everyone? That how we are navigating
## [91:00]
and how we are stopping? Hear what we are saying? Move to the next row.
Hear what we are saying? All rows completed, we can stop.
Okay. Is this solution clear to everyone? That how this is working?
Yes. Great. Now, let's discuss about the can place function.
Let's discuss about the can place function. Guys, how will you write this can place function?
## [91:30]
Let's say if I give you a value, let's say if I tell you here, can you place a 3 or not?
For this cell, check, can you place a 3 or not?
Right. Does this make sense to everyone?
Right. Does this make sense to everyone? That how we will basically navigate to the next row.
## [92:00]
So, we will move after placing, placing, placing, placing, placing.
When it comes to go here. Again, you keep on placing, placing, placing.
Completed, go here. Completed here also, go here and so on.
Let's say you keep on going here, again, again, again, again, again.
You can print this board and return. You can print this board and return. Okay.
Is this idea clear to everyone? That how we are navigating and how we are stopping.
## [92:30]
You can print this board and return. You can print this board and return.
Okay. Is this idea clear to everyone? That how we are navigating and how we are stopping?
Okay. Here what we are saying, move to the next row.
## [93:00]
Here what we are saying, all rows completed, we can stop.
Okay. Is this solution clear to everyone? That how this is working?
Yes. Great. Now, let's discuss about the can place function.
Let's discuss about the can place function. Yes, how will you write this can place function?
Let's say, if I give you a value, let's say, if I tell you here,
here, here, check. Can you place a three or not?
## [93:30]
For this cell, check. Can you place a three or not?
So, where, where check? You will check. First of all, in this same column,
that three already placed here, we have to check here also. Again, check where? Check in the same row.
Check in the same row.
That three already present here. And last thing, check in the same box.
Check in the same box.
## [94:00]
So, in this box, what does this element present here?
Okay. Let's see. How we can write this. Let's see how we can write this.
Can place function. Okay.
So, we receive ij and a value that we want to place in this board. So, let's pass board as well.
Now, we have to check in the same row, same column and same box.
Guys, how do we check in the same row?
Let's call it R, C.
## [94:30]
If we check in the same row, that means, only the column number will change and row number will remain same.
So, can we write for j equal to zero, j less than n, j plus plus.
Can we say, if board at this row, row same and this j, if it is already equal to value, return false.
That we cannot place this value because this row is already present.
Yes. Can everyone understand this code? Can everyone understand this piece of code?
## [95:00]
Yes or no?
Yes? Can you please repeat? So, Vinash, what do we want? We want to check.
Let's say, we have, we want to check at this cell. We are trying to place a three here.
So, we need to check, kya three already present to nahi hai?
Is row mein, yaa fir is column mein, yaa fir is box mein.
We need to check at these three places. So, how do we check in the same row?
How do we check in the same row? Let's say, this is R, C.
So, what we can say, it is, let's say, row zero, row one, row two, chik hai?
Then this is, okay. So, if I want to check, kya is row mein,
## [95:30]
kya present to nahi hai, three already. So, I will say, I will check all these cells.
I have to traverse over all these cells to check, kya three present hai hai to nahi already.
So, for all these cells, row number will remain same. Only the column number will change.
So, it is two comma zero, two comma one, two comma two, two comma three and so on.
What have written here is?
We check in the same row. So, we traverse in every column in the same row.
If it is already equal to value, return false, return false.
Does this make sense now? That we check in the same row. Similarly,
## [96:00]
how we check in the same column? In the column, what happens?
A row number will change, column will remain same.
So, their row number will change. I is zero, I less than, this would be M not M, I bad.
Okay, I less than N.
In this case, the bodies will always be of nine plus nine.
So, here, N and M both are equal only. So, we can use N only. That is fine.
Okay, so, do this. So, row will change, column will remain same. If it is already equal to value,
if in the same column, let us now traversing over these cells. Here, column number remains
## [96:30]
the same. Only the row number will change. Only the row number will change. So, if you already
find a three here, a three here, or the same value here, you return false. You return false.
Is this clear to everyone? Is this part clear to everyone? How do we check for same row and same column?
Right? Now guys, how do you check for box? That is a little tricky. How do we check for the box?
How do you check for the box? You have to check for this part. For this cell, you have to check
## [97:00]
for this part, this box. For this cell, you have to check for this part. How do we check in the boxes?
How do we check here? Is box element present? This can be quite tricky. So, let's discuss this.
How we can do this? Okay. So, let me write the row and column number first of all. So, this is
row zero.
two, three, four, five, six, seven, eight. Okay. Column zero.
## [97:30]
Column one, column two, column three, column four, column five, column six, column seven, column eight.
Right? Okay. Guys, if I ask you, just focus on, just focus on the starting point of every box.
Starting point of the first box. Starting point of this. Starting point of this. Starting point of the next
box. Starting point of this. Starting point of this. Starting point of this. Starting point of this.
Starting point of this. Starting point of this. Is, can you notice a pattern for the starting points?
## [98:00]
The first box starts at zero comma zero. Then the next box starts at three comma zero. Sorry, zero comma
three. Row zero. Column number three. Next box starts at zero comma six. Next box starts at three comma zero.
Next box starts at three comma three. Next box starts at three comma six. Next box starts at six comma zero.
## [98:30]
Next box starts at six comma six. Can you notice a pattern between among these starting points?
So, if my i and j both are a multiple of three? That means that one box starts at four comma zero.
That means that one box starts at three. Can you verify this?
## [99:00]
zero zero. Then zero three start at three. Can you notice a pattern? If they both are multiple of three? Then
paqka waas a box start ho ra hai. Right? If you consider any other cell. Vahapar
doono loo multiple nahi hoonge. Khoi ek multiple ho sukta hai. But agar doono hai. That means
maas a box start ho ra hai. Right? Now, guys, what if I tell you, let's say for any cell. Let's say,
## [99:30]
I am on this cell. I am on this cell. For any cell, how can you figure out the starting point of the box?
Because agar haap ne uska starting point nikaal liya. Let's say, yeh cell hai. If you figure out starting point is ka iya,
then you can just write a loop of three cross three. So, just check in this 2D part. Agar yeh cell hai.
If I just tell you, agar haap yeh nikaal loo. If you just figure out this coordinate, you can just check in this box very easily. Right?
## [100:00]
Okay? So, guys, the simplest trick is, for any cell i, j, for any cell i, j, we know all of them are what? All of them
are multiples of three. All of them are multiples of three. Right? Yehsai, humare paas ek yahan
per cell hai. Let's say, cell is 4, 5. Cell is 4, 5. Guys, can you tell me,
ki yeh wala cell kaunse box mein aata ho ga? Iske lii box start ka haapar ho ga? We know box
starts at multiples of three. So just before multiples of three kaunse ho ga yahan per?
## [100:30]
3 ho ga. 5 se pelle kya ho ga starting point just? 3 ho ga. Previous multiple. So, box will start from 3.
So, 4, 5 ke liyeh, this cell ke liyeh starting point yeh hai maara. If I tell you, if I say you,
batau yaar ki, if we have 6, let's say 8. Iske liyeh box start ka haa se ho ga?
6 is already a multiple of 3, 6 se ho ga ga? 8 se pelle just kya aaye ga? 6 aaye ga,
6, 6 se box start ho ga. So, 6, 8. So, 6, 8 box will start from here. 6, 6.
Kaisap ko yeh idea sa hi laga hai?
Or any i, j,
## [101:00]
just previous multiple of three we have to figure out less than equal to i.
Let's say yeh say leh. If you figure out starting point is ka yeh, then you can just write a loop of 3 cross 3.
So, just check in this 2D part. Agar yeh say leh, if I just tell you, agar ap yeh ni kaal no, if you just figure out this coordinate,
we can just check in this box very easily, right?
## [101:30]
Okay? So, guys the simplest trick is, for any cell i, j,
for any cell i, j we know, all of them are what? All of them are multiples of 3, all of them are multiples of 3, right?
Jaysay humare paas eek yahaan per cell hai. Let's say cell is 4, 5.
Cell is 4, 5. Guys, can you tell me, ki yeh bhala cell koon se box ma aata ho ga?
Is ke liyeh box start kaahan per ho ga? We know box starts at multiples of 3. So, just before multiples of 3 koon se ho ga?
## [102:00]
3 ho ga? 5 se peele kya ho ga starting point just? 3 ho ga? Previous multiple. So, box will start from 3.
So, 4, 5 ke liyeh, this cell ke liyeh starting point yeh hai maara. If I tell you, if I say you,
gatao yaar ki, if we have 6, let's say 8. Is ke liyeh box start kaahan se ho ga? 6 is already a multiple of 3, 6 se ho jayega.
8 se peele just kya aayega? 6 aayega, 6 aayega. So, 6, 6 se box start ho ga. So, 6, 8.
So, for 6, 8, box will start from here. 6, 6.
Ke sab ko yeh idea sa hi lag rahe? Aur any i, j.
i se aap kya karu? Just previous multiple of 3 we have to figure out less than equal to i.
## [102:30]
Multiple of 3. So, closest multiple of 3 less than equal to i. Closest multiple of 3 less than equal to i.
Closest multiple of 3 less than equal to i. Ke sab ko yeh point fair lag rahe? Is everyone getting this point?
Is everyone getting this point? Is everyone getting this point? Yes.
Yes, I think, correct, correct. You have written it perfectly.
So, how can you find this in an easier fashion? How can you find this?
## [103:00]
For that, you can just do. So, you have i, divide i by 3. Do i by 3. Do j by 3.
And then, just again multiply this with 3. Your box will start from here.
The box will start from here. Let's verify, let's verify. So, let's say we have 4 cross 4 comma 5, right?
So, when you do 4 by 3. Let's verify here only. If you have 4 comma 5. So, what is 4 by 3?
## [103:30]
And 5 by 3, right? 4 by 3 is 1. If you take the floor value. So, 1 into 3. So, you do this.
First, you multiply. 4 by 3 is 1. So, this becomes 3. 5 by 3 is again 1. Again becomes 3.
That's how you get it. Super vp. You are solving for, let's say, 6 comma 8.
6 comma 8. It will be what? 6 by 3 into 3. Then, 8 by 3 into 3. This will become 2 into 3, 6. This becomes 2 into 3 again 6.
## [104:00]
So, let's take some more examples. Let's see.
## [104:30]
Let's see.
## [105:00]
Let's see.
## [105:30]
Let's see.
## [106:00]
Thank you.
## [106:30]
Thank you.
## [107:00]
Thank you.
## [107:30]
Thank you.
## [108:00]
Thank you.
## [108:30]
Thank you.
## [109:00]
Thank you.
## [109:30]
Thank you.
## [110:00]
Thank you.
## [110:30]
Thank you.
## [111:00]
Thank you.
## [111:30]
Thank you.
## [112:00]
Thank you.
## [112:30]
Thank you.
## [113:00]
Thank you.
## [113:30]
Thank you.
## [114:00]
Thank you.
## [114:30]
Thank you.
## [115:00]
Thank you.
## [115:30]
Thank you.
## [116:00]
Thank you.
## [116:30]
Thank you.
## [117:00]
Thank you.
## [117:30]
Thank you.
## [118:00]
Thank you.
## [118:30]
Thank you.
## [119:00]
Thank you.
## [119:30]
Thank you.
## [120:00]
Thank you.
## [120:30]
Thank you.
## [121:00]
Thank you.
## [121:30]
Thank you.
## [122:00]
Thank you.
## [122:30]
Thank you.
## [123:00]
Thank you.
## [123:30]
Thank you.
## [124:00]
Thank you.
## [124:30]
Thank you.
## [125:00]
Thank you.
## [125:30]
Thank you.
## [126:00]
Thank you.
## [126:30]
Thank you.
## [127:00]
Thank you.
## [127:30]
Thank you.
## [128:00]
Thank you.
## [128:30]
Thank you.
## [129:00]
Thank you.
## [129:30]
Thank you.
## [130:00]
Thank you.
## [130:30]
Thank you.
## [131:00]
Thank you.
## [131:30]
Thank you.
## [132:00]
Thank you.
## [132:30]
Thank you.
## [133:00]
Thank you.
## [133:30]
Thank you.
## [134:00]
Thank you.
## [134:30]
Thank you.
## [135:00]
Thank you.
## [135:30]
Thank you.
## [136:00]
Thank you.
## [136:30]
Thank you.
## [137:00]
Thank you.
## [137:30]
Thank you.
## [138:00]
Thank you.
## [138:30]
Thank you.
## [139:00]
Thank you.
## [139:30]
Thank you.
## [140:00]
Thank you.
## [140:30]
Thank you.
## [141:00]
Thank you.
## [141:30]
Thank you.
## [142:00]
Thank you.
## [142:30]
Thank you.
## [143:00]
Thank you.
## [143:30]
Thank you.
## [144:00]
Thank you.
## [144:30]
Thank you.
## [145:00]
Thank you.
## [145:30]
Thank you.
## [146:00]
Thank you.
## [146:30]
Thank you.
## [147:00]
Thank you.
## [147:30]
Thank you.
## [148:00]
Thank you.
## [148:30]
Thank you.
## [149:00]
Thank you.
## [149:30]
Thank you.
## [150:00]
Thank you.
## [150:30]
Thank you.
## [151:00]
Thank you.
## [151:30]
Thank you.
## [152:00]
Thank you.
## [152:30]
Thank you.
## [153:00]
Thank you.
## [153:30]
Thank you.
## [154:00]
Thank you.
## [154:30]
Thank you.
## [155:00]
Thank you.
## [155:30]
Thank you.
## [156:00]
Thank you.
## [156:30]
Thank you.
