# Week 19.1 - DSA | Backtracking - II | 19/05/2026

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
So today we will be going deeper into backtracking.
So anyone please confirm.
Can you guys see my screen?
Can everyone see this part?
Backtracking to generate parentheses and all this stuff.
Yes.
Great.
Let's start now with our first problem of the day.
So first problem is generate parentheses.
Let's see what this problem says.
The problem name is generate parentheses.
## [03:00]
So let's say if we are given n equal to 1, we need to return all valid parentheses of size 2.
Basically, it should have one opening bracket and one closing bracket.
So if n is 1, we have only one possible answer that is this.
Okay.
Okay.
If n is equal to 2, then we will have, I think, two possible answers.
So this one and this one.
## [03:30]
Okay.
Okay.
If n is equal to 3, then we will have multiple possible answers.
Let's say we have first three opening brackets, then three closing brackets.
One can be opening, closing, opening, closing, opening, closing.
One can be this also.
Then we can have, right?
These are some of the possible cases.
Any other case I have left here?
## [04:00]
Can anyone tell?
There will be one more case here, I think.
Or we have covered everything.
Anything else you can think of?
These two we have covered.
Yes, so I think everyone is getting the gist of the problem statement that what we want
## [04:30]
to do here, we want to print all valid balanced parentheses, right?
So if I ask you, let's say, if I write, opening, closing, closing, opening, will this
be a valid parenthesis?
Is this valid?
## [05:00]
Yes or no?
No, it is not valid.
It is not valid.
But if I ask you, are these, are all of them valid?
Are all of these valid?
Yes or no?
Yes, they all are valid.
Right.
Now the question is, question is, how we can generate all these parentheses?
How we can generate all these parentheses?
I think we have missed one.
There is one more case.
Shall I write it?
## [05:30]
Yes.
I think there is one more case like this.
Yes.
Is this also balanced?
Yes.
I think there should be five cases for n equal to three.
Okay.
So, everyone understands what is meant by valid and invalid.
Right.
When do we say a parenthesis is, is this string balanced?
This is valid.
## [06:00]
When do we say that?
So, we can say, let's say in this case, we have opening bracket and closing bracket.
So, this closing bracket will get paired up with this opening bracket.
Yes.
Great.
Then, when we reach this closing bracket, this doesn't have an opening bracket before this.
So, which makes this invalid, which makes this invalid, right?
What happens in the above cases?
Let's say we see this.
Opening and closing.
They both pair up.
Opening, closing, this pairs with the opening one.
## [06:30]
Great.
Then, opening, opening.
Then, when we get this closing, it gets paired up with the previous one.
Then, this gets paired up with the previous one.
Right.
Similarly, here also, this closing will have this pair.
This closing will have this pair.
This closing will have this pair.
This closing will have this pair.
This pair.
This pair.
And this pair.
In this case, this closing will pair up with this opening bracket.
This closing will pair up with this opening bracket.
This closing will pair up with this opening bracket.
And so on.
## [07:00]
Yes.
Does everyone get the idea?
That what do we mean by valid and invalid parentheses?
Yes.
Correct.
Okay.
Now, the question is, how we can, given a value of n, given a value of n,
how we can generate all possible parentheses?
How we can generate all possible parentheses?
Great question.
Great question.
So, let's start making the choice diagram that what choices do we have?
## [07:30]
Right.
Okay.
So, initially, we'll say, let's say, we are solving for n equal to 2.
We're solving for n equal to 2.
Okay.
So, if n is equal to 2, that means we need to place, we need to place two opening brackets
and two closing brackets, right?
If n is equal to 2.
Okay.
Fine.
So, we will start from the first place.
Can we say, till now, till now, I'll create a function F, okay?
## [08:00]
Till now, I have placed zero opening bracket.
I have not placed anything.
Till now, we have placed zero closing bracket.
And our goal is to place two opening and two closing, right?
You can start with this.
That how many opening we have already placed?
How many closing we have already placed?
And how much we have to place at the end, okay?
Great.
And we can say, till now, our string is empty.
## [08:30]
Our string is empty that we want to form.
Okay.
Guys, can you tell me at the first place, at the first place, what choices do we have?
Can I start my string with the opening bracket?
Can we start our string from the opening bracket?
Yes.
So, first choice is that you put an opening bracket here.
If you put an opening bracket, you will say, achcha, we have placed one opening bracket and now the string looks something like this.
## [09:00]
Right?
Yes.
Guys, tell me one thing.
At the first place, can we place a closing bracket as well?
Can we place a closing bracket at the start?
Yes or no?
No, right?
What is the problem?
Why we cannot place closing bracket at the first place?
## [09:30]
Because if we place the closing bracket at the first place, this closing will not find any opening bracket before this, which can be used to pair up with this bracket.
Does that make sense?
Does that make sense?
Is closing bracket opening will not find any first place, then the pair will not be used to pair up with this.
Does that make sense?
So, I think we cannot place closing bracket at the first place.
Yes?
Great.
Now, we are at this place.
We are at this state.
## [10:00]
That till now, we have placed one opening bracket, zero closing bracket and we have to place two opening and two closing.
Okay.
Guys, tell me at this position, at this state, how many options do we have?
Can we again place an opening bracket?
Can we again place an opening bracket?
I think yes, we can place.
This will say, we have placed two opening brackets and the string will become this.
Right?
Now, guys, could we have placed a closing bracket here also after this?
## [10:30]
Can we place a closing bracket also after this?
Yes, we can.
How we can say we can?
We can say, achcha, till now, we have placed one opening and zero closing.
That means there is still one unpaired opening left before which can be paired up with the upcoming closing bracket.
Great.
That means we can keep a closing bracket also here.
## [11:00]
What would that do?
It will say, achcha, we are on this state.
We are putting a closing bracket here.
So now, we would have placed one closing also and string becomes this.
Is everyone fine till this point?
Is it clear?
We are just making choices.
Ki, kya, kya choice raih ghe, maha rapas, her step.
Okay.
Now, let's look at this point.
## [11:30]
Is, now, can we again put an opening bracket here?
Let's see what choices do we have.
Can we put an opening bracket here?
Yes or no?
No, we cannot put an opening bracket here.
Why?
Why we cannot put?
Why we can't?
Because opening brackets are completed.
They are completed.
We can now only put a closing bracket.
Great.
So, we will just put a closing bracket that will make a function called to.
## [12:00]
Achcha, we have placed a closing also and the string becomes this.
Great.
Achcha.
Yes, at this state, at this state, can we try both possibilities?
Can we put an opening bracket?
Yes, we can still, one is left.
So, we can put it, we can put it.
So, if we put an opening bracket here.
If we put an opening bracket here, this will lead to saying, achcha.
## [12:30]
Now, we have placed two opening brackets and the string will become this.
We have put an opening.
Guys, can we put a closing also here?
Can we put a closing bracket here?
What do you think?
No.
We can't put a closing bracket here.
Why?
Why we can't put a closing bracket?
## [13:00]
Yes.
Correct.
Correct.
So, can we say, we can only place,
only place a closing bracket
if we already have
an unpaired opening bracket.
Yes.
Yes.
This case, you can see, till now, we have placed one opening, one closing.
## [13:30]
So, no one is unpaired.
Everyone is paired only.
No one is unpaired.
So, we cannot put a closing bracket here.
Because we are unpaired.
Now, the last steps.
Guys, from this state, can we put an opening bracket?
Can we put an opening bracket here?
No.
No, we can't.
Why?
Because they are already completed.
They are already completed.
We can only put a closing bracket.
Can we put a closing bracket?
Yes.
I think we can.
## [14:00]
Because, till now, we have placed two opening, one closing.
That means, one bracket is still unpaired.
And, we can pair that with the upcoming closing bracket.
Great.
So, we will put a closing bracket here.
And, this will say, we have put now two closing brackets as well.
And, the string will be this.
String will be this.
Right.
Okay.
Similarly, here also.
Here, we can't put an opening bracket.
Why?
Because they are already finished.
## [14:30]
Can we put a closing?
Yes.
We can.
Or, we can say so.
Because, we have, till now, we have kept two opening and one closing.
That means, one opening is still unpaired.
We can pair up with the upcoming closing bracket.
Great.
So, let's put a closing bracket here.
And, this will form, we have put a closing bracket.
So, this will form this kind of string.
This kind of string.
Okay.
Is everyone getting a bit of idea?
## [15:00]
So, when all of them are completed.
So, this is our, these are, our possible answers.
These two are, our possible answers for n equal to 2.
For n equal to 2.
Yes.
Correct.
Chalo.
Great.
Now, let's try to formally form the conditions.
Okay.
So, we are writing a function, f, right?
We are writing a function, f.
Saying, kya, till now, we have placed these many opening brackets, these many closing, and
## [15:30]
how many, how much we have to, how much we have to put.
Chik hai.
So, at every step, we will have kind of two options.
Either put an opening bracket.
Or put a closing bracket in.
Or put a closing bracket in.
Can we always put an opening bracket?
Can we always put an opening bracket?
Yes or no?
No, right?
No, right?
What we have to check?
What we have to check before this?
## [16:00]
Correct.
Can we say, if count of open is less than n, then only we can place it.
Then only we can place it.
And once we place it, we can just make a function call to open plus one, close and end.
So, this part remains safe.
This part remains safe.
Yes, this is our first option.
Right?
Okay.
Guys, can we always put a closing bracket?
Can we always put a closing bracket?
## [16:30]
No.
We can only place, if we have, if we already have an unpaid opening bracket before.
How do we check for this?
How do we check for this?
When we will have an unpaid opening bracket before.
Yes, correct.
Can we say, if the count of open already placed, if the count of open is more than the count of close, that means we have some unpaid opening bracket placed before this.
## [17:00]
So, now we can put a closing bracket elsewhere.
Yes.
And when do we stop the recursion?
When do we stop the recursion?
When both of them becomes equal to n.
When both of them becomes equal to n.
Right?
Can we say, if open equal to n and closing also equal to n.
We have placed everything.
## [17:30]
We can print the path.
So, we will maintain the path also.
And return from.
And return from.
How to maintain this path?
Like the previous class, what we will do?
We will create a string here.
So, whenever we put an opening bracket, we will say path plus equal to opening bracket.
When you come back, you pop back from this, you remove from the path.
Similarly here as well, when you try for the closing, you put that into the path.
## [18:00]
When you come back, you just pop back.
And from the main function, from the main function, what do you call?
That you take input of n.
You take input for this n.
Right?
Then you say, maintain, create a string path.
And call this function, currently you have placed 0 opening, 0 closing, and you want to put both, you want to put, make both of them n in.
## [18:30]
Right?
And pass this string also.
We will receive the string also in this function.
Just pass this path.
That's it.
Okay?
Is this idea making sense to everyone?
Does this idea make sense to everyone?
Yes, any questions, any doubts here?
## [19:00]
Right?
So, you know, this is battering only.
We are implementing battering using recursion.
Yes.
So, there are two choices.
At every spot, either you can place an opening bracket or a closing bracket.
## [19:30]
Can we always place an opening bracket?
No.
We have to check.
Agar abhi tak opening complete nahi honyeh, then only we can place.
Can we always put a closing bracket?
No.
We can only put, agar kuch unpaid bachay, tabhi place kar pahayenge.
And we make both these function points.
Why pop back after methods?
So, Ravinder, we have covered this in detail in the previous class.
Check it.
Still, I will do a quick dry run.
Let's, I will take a bigger example also for n equal to 3.
## [20:00]
So that everything makes sense.
Okay?
So, let's see how n equal to 3 wala case will work.
So, for n equal to 3, how we will start the game?
We will say, achcha, till now, we have placed 0 opening, 0 closing and our goal is to place
3 opening and 3 closing brackets.
Okay.
Great.
Check it.
With that, I am maintaining a path string, which is always the same.
## [20:30]
Okay?
So, in the choice diagram, I have showed you that strings are different step, right?
Instead of making a different string for every step, I will just maintain one single string
and I will keep changing in that.
It is more optimized.
Check it.
So, let's see how this will work.
So, let's see here what will happen.
So, we start from here.
## [21:00]
So, we come here.
Have we reached the base case?
Not yet.
Okay.
Guys, can we put an opening bracket here?
Yes, we can.
This 0 is less than 3.
It means all opening are not still completed.
We can put an opening bracket.
So, let's put an opening bracket at this point.
So, opening becomes 1.
This becomes 0.
Oh, closing is still 0.
And we want 3 opening, 3 closing.
And till this point, the path is what?
Path is this.
## [21:30]
That we have put this opening bracket here.
We have put this opening bracket here.
Right?
Now, we have made a call to this function.
And it will now explore all possible ways from here.
When it comes back, we will remove this opening bracket from here.
Okay.
We will see what will happen here.
Now, let's go to this function call.
Okay.
Now, we will say, achcha.
Till now, we have placed 1 opening and 0 closing.
We are here.
Have we reached the base case?
## [22:00]
Not yet.
Still, can we again place an opening bracket?
Yes.
Yes, we can place.
We can place.
Because they are still not completed, we can place them.
So, let's put an opening bracket as well.
So, if we put an opening bracket, count becomes 2 and the path becomes opening and open.
Because we have pushed back here before making the call.
All right.
Now, again, you call this function.
In this function call, you will say, achcha.
Have we reached the base case?
## [22:30]
Not yet.
Can we again place an opening bracket?
Yes, we can.
Yes, we can.
Because they are still not completed.
So, function call will be made to this.
3 opening brackets have been placed.
0 closing have been placed.
Then we have to place 3.
Path becomes this.
Path becomes this.
Great.
Now, you call this function.
This function has been called.
Have we reached the base case?
Not yet.
Guys, can we place an opening bracket now?
Can we place an opening bracket now?
## [23:00]
No, we can't.
Because they are already completed.
We have to place 3 and all of them are already placed.
Now, we can only place the closing bracket.
Can we place the closing bracket?
Yes.
Open count is 3.
Close count is 0.
That means there is still unpaid left in the beginning.
So, we can put a closing bracket here.
So, we put a closing bracket here.
Put a closing bracket.
Path becomes this.
## [23:30]
Again, when you make a function call to this.
Again, opens are completed.
You can just put a closing.
So, you put closing here.
Path becomes this thing.
Again, when this function is called, opening are completed already.
Make a function call to next thing.
And the path becomes this.
## [24:00]
And the path becomes this.
Right?
Now, can we say, we have placed all of them.
We have placed all of them.
We can finally print the path.
We can finally print the path.
So, our first possibility, our first possibility gets printed.
So, these things get printed on the screen.
Great.
Then you go back.
Go back at this call.
We have placed closing here.
We have placed closing here.
Now, what we will do?
This function will now return.
It returns here.
This function.
## [24:30]
We have put closing.
Now, we will remove this closing from this path.
Remove this.
Now, we reach back at this location.
We have placed a closing bracket here.
Again, remove that.
Again, we reach back to this particular cell.
Again, we pop back the closing bracket.
Now, we reach at this place.
## [25:00]
Or, again, now we reach at this place.
Right?
In which we have placed two opening brackets already.
And we placed one opening bracket and then made this call.
We come back here.
Now, we say remove opening from here.
We have reached back at this point.
Remove opening from here.
And now, at this place, give closing a chance.
And now, give closing a chance.
So, when you give this closing bracket a chance, you will check.
## [25:30]
Is this something unpaid?
Yes, there is something unpaid.
You can give closing bracket a chance.
So, we will say now you put a closing bracket.
And now, you put this closing bracket as well.
Yes.
Now, when you make a function call here.
Two opening, one closing.
Can you put an opening here?
Yes, you can.
So, you will put an opening bracket here.
The count becomes three.
Path becomes this.
## [26:00]
So, if you see here.
So, how this function has been called from here?
From these particular locations?
So, this path string maintains what choices we have made till now.
So, this was like opening we have made, again opening, closing, again opening.
This is during the path.
Right?
So, whenever a function call gets completed, we remove that thing from the path.
So, that we have the current answer in this path itself.
I hope this makes sense here.
## [26:30]
Why we are doing this pop back?
This pop back step is very, very important.
This is very, very important.
Yes.
And this should cover all the cases.
This should cover all the cases.
I hope this makes sense to everyone.
Doing a dry run endlessly is not like a good thing.
Right?
I think it makes sense.
Dry run on this small example is good enough.
Yes.
This gives us an idea that how we can make the choice diagram and how we can write the code.
That's good enough.
No need to dry run on big example because that will consume a lot of time.
## [27:00]
Okay.
Great Krishna.
Now, if it is still not clear, I would recommend that you watch the previous class because we
have covered that in detail in the previous class.
Right?
Can we ignore part or pop back?
No, no, we cannot ignore that.
We cannot ignore this as well.
All of them are important.
When you make changes to the path, doing pop back is also crucial.
## [27:30]
Otherwise, the path will become wrong.
The path will become wrong.
Okay.
Chalo.
Let's move to the next problem.
Let's solve the next problem.
Next is keypad combinations.
Next is keypad combinations.
Okay.
Guys, how?
I'm not sure.
Have you guys seen the old generation phones like Nokia 1100?
Something like that.
I'll just open a picture of that.
## [28:00]
Phones like this, which used to have these keypads.
Nostalgia.
Okay.
Okay.
Great.
Now, the question is, the problem is, you will get a string.
Let's say I give you a string.
That is 23.
Okay.
Now you need to tell me what possible combinations we can form while pressing these two digits.
## [28:30]
Yes.
If I press this two, if I press this two one time, what will be printed on the screen?
Okay.
If I print this, if I click on this two, two times, you will get B.
When I press this two, three times, I will get C.
Yes.
So can we say, this two can be replaced either with A, B or C.
## [29:00]
Right.
This two can be replaced with either A, B or C.
Yes.
Similarly, this three can be replaced with D, E or F.
Right.
So, if someone has pressed 23, 23, the possible combinations can be, the possible combinations
can be, first would be, they can get A, D on the screen or they can get A, E on the screen
## [29:30]
or A, F on the screen.
Yes.
So, it can be A, E, A, D, A, E, A, F.
Yes.
Yes.
Any other possibilities that we can get?
Any other possibilities that we can get?
Correct.
We can get this B, D also, B, E also, B, F also.
## [30:00]
Right.
We can get B, D, B, E, B, F.
So, similarly, we can get C, D, C, E and C, F as well.
There will be nine possibilities.
There will be nine possibilities.
Okay.
Great.
So, if the problem just said that we had a string of length two, then it is quite easy
to solve.
We can just have two nested loops to solve this problem.
But guys, what if this string is huge?
## [30:30]
What if this string is of, let's say, bigger length, the string is 23, 5, 6, 7.
Okay.
Now, you know, this two can get replaced with either A, B or C.
Yes.
This three can get replaced with D, E, F.
This five can get replaced with J, K, L.
## [31:00]
This six can get replaced with M, N, O.
This seven can get replaced with P, Q, R, S.
Right.
There will be a lot of possible combinations.
One can be, let's say, A, D, J, M, P.
One can be A, D, K, O, R.
## [31:30]
Right.
You have to choose one alphabet from everyone.
Yes.
So, how do we just solve this with loops?
That will become very tricky.
That will become very tricky.
Right.
Yes.
Okay.
Now, let's see.
Let's see how we can start solving this problem.
So, in this, again, we have to print all possibilities.
## [32:00]
All possibilities.
Right.
So, let's say we have this string given with us.
Let's say, we have this string given to us.
I'll make this 234.
Okay.
234.
And let's solve for 23 first.
I'll make this bigger in the next example.
So, can we say, initially, we start from this place.
Currently, we have here.
At this two.
Okay.
Guys, this two can get replaced with which alphabet.
Instead of two, we have three possibilities.
## [32:30]
Either we can place A here, B here, C here.
So, at this point, at this point, can we make two function calls?
Sorry, three function calls.
That, either you can put an A here, or you can put a B instead of two, or you can put a C.
Yes.
Yes.
Now, when you have made a choice for two, now, eventually, you will make a choice for three.
## [33:00]
Now, you will make a choice for three.
Now, what will come instead of this three?
And this will be called three times here.
Yes.
Now, for three, again, you will have three options.
## [33:30]
Again, you have three options.
Either replace these three with D, E, or F.
Again, three function calls will be here.
Replace with D, replace with E, or replace with F.
Correct?
And now, you will say, you have made a choice.
For every alphabet, this index pointer reaches the end of the string.
So, one possibility can be, so, this will happen for every case.
## [34:00]
So, we can say, one possibility can be A, D, A, E, and A, F.
Similarly, here also, we will make three function calls, similar to this.
Yes.
That will become B, D, B, E, B, F.
Yes.
Again, at this point, you can make three function calls like this.
I'll just draw them.
Same thing from here.
## [34:30]
Yes.
Same for this as well.
Right.
So, this will form.
B, D, B, E, B, F, C, D, C, E, C, A.
## [35:00]
Does, is everyone getting a bit of idea that what we are trying to do here?
We start from the first place.
We see what choices are available to us at this spot.
We make a call to that and go to the next index.
Again, we see what possibilities or what choices do we have at this place.
And we make one call for every guy.
We make one call for everyone.
## [35:30]
When this index reaches the end.
When this index reaches the end, we can say one path can be A, D, one can be A, E, one can be A, F.
Similarly, if we would have placed B, so B, D, B, E, B, F and so on.
So, this is the idea that how we are approaching this problem.
Yes.
Right.
Okay.
Let's try to write some code.
Let's try to write some code.
## [36:00]
So, we will say in our function, we have to maintain this given string, maintain this given string, also maintain the index, the current index, where you are standing right now.
Okay.
Let's say at this place, at this place, the digit that you have is S of index.
Yes.
Initially, we start from zero.
Abhi, yam, yahan par hongi.
## [36:30]
We will say digit is two.
Digit is two.
Guys, now we have to map.
Now we have to map, kiya, agar yahan two padai, if we have a two here, what we can replace this two with?
We can replace this two with A, B, C.
We can replace three with D, E, F, and so on.
So, how do we store this information?
We have to store this information somewhere in our code, we have to store this somewhere in our code, kiya 2 ke le ke option se, 3 ke le ke option se, 4 ke le ke option se.
## [37:00]
Guys, what comes naturally to your mind?
What we can store?
How we can store this data?
We can do a map.
Yes, we can make a map.
We can make a map.
Let's call it keypad.
Let's maintain a map of character comma string.
And here is for this character, what options do we have?
Let's call it keypad.
Thik ya?
Achcha.
How do we store it?
## [37:30]
Can we say, achcha, 2 ke liye, we will have ABC.
For 3, we will have DEF.
For 4, we will have GHI.
For 5, we have JKL.
For 6, we will have MNO.
For 7, we will have PQRS.
## [38:00]
For 8, we will have TUV.
For 9, we will have WXYZ.
Okay?
Is this idea looks fine to everyone?
That first, let's store this information in our program, in our map.
Here, 2 ke matlab, we can replace 2 with ABC, 3 with this, 4 with this and so on.
Can everyone build this map?
## [38:30]
Can everyone build this map?
Okay.
Abaldai Singh, Nareesh Singh, can't understand.
So, Nareesh, kya chi samajna gheri, what they are not able to understand?
Don't you know about maps?
Okay.
You know maps, okay?
So, what I am saying is, let's say, we are on this 2.
We are on this 2.
## [39:00]
Now, we have to replace this 2 with either A, B or C.
But, how do we know in our code, kya 2 ke lihe kya options hai maare paas?
3 ke lihe kya options hai?
4 ke lihe kya options hai, right?
So, we are maintaining a map for that, ki we can replace 2 with ABC.
We can replace 3 with DEF.
We can replace 4 with GHI.
So, joh bhi yahan par image me given tha, I have just written that in form of a map.
I have created a map in our code, so that we can have options, ki agar yahan 2 aya,
## [39:30]
we can replace 2 with ABC and so on.
Okay.
You can use linked list, you can use array.
But, I think this is the most intuitive thing that you can do.
Yes, you can replace 2 with ABC, 3 with DEF, right?
And so on.
## [40:00]
So, it makes sense ki ar, ye value, this key is being paired with what all possibilities.
So, map seems more intuitive.
You can have other structures also.
But, this is like what I'll prefer.
So, now we know the current place where we have 2, current place where we have 2, so guys, we can replace this 2 with which all alphabets, this 2 can be replaced with which all alphabets from either A, B or C.
## [40:30]
So, can we say what choices do we have at this point that we can get from this keypad map.
So, keypad of digit.
So, if this digit was 2 right now, if it was 2, we'll get choices as A, B and C. We'll get choices A, B and C.
And now we'll make a function call for each one of them.
## [41:00]
Now, I will say for the character CH in choices, first you will give A the chance, first you will give A the chance to be here.
So, we'll say path plus equal to this CH or you can do path dot pushback also ki aapne is A ko pushback kar diya path mein.
Then you go to next index, index plus 1.
When you come back, again you pop back and give let's say B the chance and again make a function call.
## [41:30]
When you come back, remove B from here, give C a chance and explore all possibilities.
When you come back, again pop back.
Right?
And when do you stop the recursion?
When do you stop the recursion?
You stop when index reaches S dot size.
You just print the path.
And return.
And return.
## [42:00]
Okay?
Alright.
Does this make sense to everyone?
Any questions?
Any doubts?
Understood?
This format of for loop is unfamiliar to me.
So, Abhinav, this is generally known as the for each loop.
It is known as the for each loop.
You can try.
You can explore in your language that what are for each loops.
## [42:30]
So, basically it is same as sing.
It is same as sing.
You are just traversing on this string.
It is same as sing.
You are just writing, let's say, for i equal to 0, i less than this choices dot size, i plus plus, ch equal to choices of i.
And then you do some work.
Right?
I have replaced this big syntax with this for each loop.
## [43:00]
So, these two lines are exactly this way we are working on.
First, ch will be this a, then ch will be this b, then it will be c.
This is how this for each loop will work.
This is the normal loop.
This is the for each loop.
Yes, Abhinav, for each loop exists for c pluses as well.
## [43:30]
So, you can use for each loops in c plus plus with vectors, with sets, with maps, with strings.
Okay.
Just explore this a bit.
They are not very difficult.
It is super easy.
Very easy concept to learn.
But still, if I remove syntax for a bit,
Did everyone get the intuition, the idea that how we are solving this problem?
## [44:00]
Sentence is not the issue.
Main thing is, I have to learn is the logic part.
How do you all understand the logic?
Yes.
Great.
Okay.
Okay.
Okay.
So, what I will do is, I will just do a dry run for a small example.
## [44:30]
Let's do a dry run for a string of length 3.
Okay.
All right.
Or maybe I will just take it to Python Tutor.
Let's do it there.
For more clarity.
So, what I will do is, I will just take it to Python.
So, what I will do is, I will just take it to Python.
So, what I will do is, I will just take it to Python.
So, what I will do is, I will just take it to Python.
So, what I will do is, I will just take it to Python.
So, what I will do is, I will just take it to Python.
So, what I will do is, I will just take it to Python.
So, hash and float.
So, hash and float.
So, first you will maintain a map of character, string.
So, first you will maintain a map of character, string.
Let's call it keypad.
Okay.
You insert entries manually here for two.
## [45:00]
You will have ABC.
Okay.
So, what I will do is, I will just take it to Python.
Okay.
So, what I will do is, I will just take it to Python.
So, what I will do is, I will just take it to Python.
For three, you will have DEF.
For four, you will have GHI.
## [45:30]
For five, you will have JKL.
For six, you will have MNO.
For seven, you will have PQRS.
For eight, you will have UV.
For nine, you will have WXYZ.
## [46:00]
Right.
So, first we build this keypad, this map, right?
Then, let's say our string given is 234.
Okay.
Is the string given to us.
All right.
I will write a function F.
I will pass this string.
I will maintain this map globally, so that I don't have to pass it, just for example, right?
So, string I will create, I will create a vector for path.
So, we pass string S. This is the given string.
## [46:30]
Currently, we are on index zero.
Okay.
And the path.
Okay.
So, currently, we are on this index.
So, first, let's extract the digit.
So, we will say the digit is S of index at this place.
It's a start here.
We are at this place.
Right?
Index is zero.
Index is zero.
So, we are standing on this two right now.
Standing on this two right now.
Standing on this two right now.
We are standing on this two right now.
## [47:00]
Right?
We are at this place, right?
We are at this place.
Right?
Index is zero.
Index is zero.
So, we are standing on this two right now.
We are standing on this two right now.
Okay.
Digit is two.
Okay.
We can replace two with which all characters.
That we can get from this map, from this map.
So, we can say.
The choices at this place is string choices would be.
You can get from this map, keypad of this digit.
## [47:30]
So, we can replace two with a, b, and c.
Now, we will make three separate calls.
Okay.
First, we will give this a a chance.
Then, b a chance.
Then, c a chance.
We will say for char ch in choices.
Let's put this first of all a in the path.
So, path dot push back the ch.
You go to the next index.
You go to the next index.
This is the path.
Okay.
Vector, let's make it char.
Should not be integer.
## [48:00]
Okay.
When we come back, we pop back this from the path as usual.
And then, we give the other vector a chance.
When do we stop the recursion?
When index reaches s dot size.
At this point, we print this path.
How to print this path?
Just traverse over this array.
And then, we print this path.
Just traverse over this array.
Okay.
Okay.
And then, we put the other vector a chance.
When do we stop the recursion?
When index reaches s dot size.
At this point, we print this path.
How to print this path?
Just traverse over this array.
Okay.
Do and del and return.
That's it.
Okay.
Let's try to dry down this.
Okay.
Do and del and return.
That's it.
Okay.
Let's try to dry down this.
Okay.
Do and del and return.
That's it.
Okay.
## [48:30]
Let's try to dry down this.
Okay.
Do and del and return.
That's it.
Okay.
Let's try to dry down this.
Okay.
Do and del and return.
That's it.
Okay.
Let's try to dry down this.
Okay.
So step limit reached size.
I reduce the string a little bit.
I'll make it lesser 24 for now.
Okay.
Okay.
So step limit reached size.
I reduce the string a little bit.
I'll make it lesser 24 for now.
Okay.
Okay.
So step limit reached size.
I reduce the string a little bit.
I'll make it lesser 24 for now.
Okay.
So step limit reached size.
I'll reduce the string a little bit.
## [49:00]
I'll make it lesser 24 for now.
Okay.
So step limit reached size.
I'll reduce the string a little bit.
I'll make it lesser 24 for now.
Okay.
So we start from here.
We create this map.
You can ignore this part.
Okay.
What is wrong?
Okay.
Okay.
So we start from here.
We create this map.
You can ignore this part.
Okay.
What is wrong?
create this map. You can ignore this part. Okay. What is wrong? Okay. This is like the thing we have to see. Function string. Okay.
## [49:30]
Becoming harder to dry run. This path. Want to reduce this a little bit. So I'll just create this path globally. So that it doesn't get passed again and again.
## [50:00]
Let's see if we can visualize properly on a single screen.
## [50:30]
I think it will become very hard to dry run here. Okay. So I'll still try. So initially we are here.
String is right. And index is zero right now. Index is zero. Index is zero. So digit is two, digit is two, digit is two, right?
So we can replace two with which alphabets? We can replace two with which alphabets.
We can replace two with which alphabets? We can replace two with this.
## [51:00]
We can replace two with which alphabets. We can replace two with the alphabets.
We can replace two with the alphabets. We can replace two with the alphabets.
So we can replace two with the alphabets.
A, B, or C, right? So this string choices, this choices is same as saying A, B, and C.
So first what we'll do is, we will give A a chance. So inner path, we will say,
## [51:30]
this will not help. This will not help.
Again, very difficult to try.
Okay, I thought I would have to go back.
So I'll again ask you guys.
In this entire code, guys, what is troubling you?
What is troubling you?
Do you feel that you are not able to understand?
## [52:00]
Okay.
So, why I was using a vector?
Reason is, here, I would ideally use string only in the path.
I've just used vector so that, but still it is not visible.
Last part logic inside for each.
Loop in recursion.
Loop, it is similar to climb stairs too.
## [52:30]
So in climb stairs too, you would have choices.
Either you can make a jump of one or a jump of two or a jump of three till a jump of K.
What do we have here?
Here, agar two hai, either we can put A here or we can put B here or we can put C here.
So I'll just make choice diagram once again.
So in the main function, in the main function, what we will say, in the main we will say, here we will take the input for this string.
## [53:00]
Yes, we will say, here string is given and we are currently on index 0.
Currently index 0.
And obviously maintain a path also, maintain a string path.
Pass this path here as well.
And obviously we have to create a map also, build that keypad map, then take input, create string path.
## [53:30]
All this function.
And now what will happen in this?
Let's see.
Let's also pass path from.
Okay.
So let's see what happens.
So you will say function abhi kaya amare pass.
You have this string with you.
That is, let's say string is 24.
Okay.
## [54:00]
String is 24.
Currently you are on index 0.
You are on index 0, right?
And that means at this point.
You have reached the end already.
No, you have not.
Index is 0.
Size is 2.
You first of all see ki yahan par kaya digit app kaya paas.
Digit is 2 right now.
Digit is 2.
Okay.
So digit is 2 right now.
What choices do you have?
You have a, b and c.
Yes.
So first in this for loop we will say ki try to push a.
Try to push a in your path.
So we made a function call for a.
kiya amane a ko chooz kar liya.
Right?
And now you will say go to the next index.
And at this point our path is what?
Path is a.
Path is a.
Okay.
So digit is 2 right now.
What choices do you have?
## [54:30]
You have a, b and c.
Yes.
So first in this for loop we will say ki try to push a.
Try to push a in your path.
So we made a function call for a.
Kiya amane a ko chooz kar liya.
Right?
And now you will say go to the next index.
And at this point our path is what?
Path is a.
Path is a.
Now we have reached this location.
Now we are on index 1.
Now we are on index 1.
Now we are on index 1.
Now we are on index 1.
Now we are on index 1.
Okay?
Index 1.
Digit is 4.
Digit is 4.
## [55:00]
Okay?
Digit is 4.
So what choices do we have for digit 4?
We have ghi.
So we will first give g a chance.
Then h a chance.
Then i a chance.
So we push back.
g into our path.
We push back g into our path.
We made a function call here.
Yes.
G came here.
And now we have reached index 2.
We have reached index 2.
Yes.
We reach here.
So this index has reached s dot size.
We have made a choice for everyone.
In the path we have ag.
So this ag gets printed.
This ag gets printed.
Grid ag gets printed.
Grid ag gets printed.
Grid gets printed.
Grid gets printed.
## [55:30]
Grid ag gets printed.
Grid ag gets printed.
Now we go back to the path.
And now we have reached index 2.
We have reached index 2.
We have reached index 2.
So this index has reached s dot size.
So this index has reached s dot size.
We have made a choice for everyone.
In the path we have ag.
So this ag gets printed.
This ag gets printed.
Grid ag gets printed.
Now we go back to this function call.
At this point we have given g a chance.
We have given g a chance.
Now we pop back this g from the path.
And now we will give this h a chance.
## [56:00]
This h a chance.
We put h here.
Pass by h here.
You go to the same part.
Index 2 ho gaya.
Again we have reached the end.
So one more answer would be a.
So you print this a as well.
Great.
Now you go back from here.
## [56:30]
You have gave h a chance.
Now remove this h from the path.
Remove this h from the path.
And give.
And give this i a chance.
Give this i a chance.
Now we will make a function call for i.
Again you have reached the end.
This place.
And path.
When you made this call.
This would be ai.
Aap push kar ke call kar ho ge.
Right.
So ai is your path.
Again.
Print that.
Print that.
Okay.
And this again goes back here.
## [57:00]
Okay.
Now we have given this i a chance as well.
We have explored all the options.
Explode all the options.
So this function also gets completed.
So we return.
So we return.
So we first of all pop back this i.
Now it is complete as well.
Now we return.
Back.
Now we return.
Back.
To here.
Saying.
We had given a a chance.
We had given a a chance.
Right.
Now pop back this a.
Pop back this a.
And now give.
B a chance.
So.
We have given b a chance.
And again.
We have given b a chance.
Again.
We have given b a chance.
And again.
We have given b a chance.
## [57:30]
So.
We have given b a chance.
So.
We have given b a chance.
So.
We have given b a chance.
So.
We have given b a chance.
And again.
The same calls.
Will happen here as well.
Same thing.
Will happen here as well.
So you will get.
B.
G.
B.
H.
B.
I.
You come back.
Everyone will be removed.
You will say remove b.
And now give c a chance.
And again.
This thing will repeat.
Now.
Does this make sense to everyone.
That how this code is working.
## [58:00]
How this for loop is working.
So.
We make.
A call for every.
Possible choice.
We make a call for.
Every possible choice.
Every possible option.
Okay.
How G.
H.
And I.
Are getting chances.
Okay.
Krishna.
Have you.
Attended the previous lectures.
Sir.
Iqbar.
But.
What is your first lecture?
I'll just quickly ask.
How many guys.
How many were clear.
Clear.
Right.
Anything motion very clear.
That's good.
Okay.
## [58:30]
So.
Can we move ahead.
I think.
I think.
I think.
I think.
I think.
Same doubts are.
I'm already.
Very clear.
That's good.
Okay.
So.
Can we move ahead.
I think.
I think.
Same doubts are.
Yes.
Great.
Let's move ahead.
Let's move ahead.
Let's move ahead.
Let's move to the.
Next problem.
Now guys.
Next problem is.
Encodings.
Next problem is.
Encodings.
It's.
Quite.
## [59:00]
Similar to what we have just done.
There is a subtle difference between the.
The two.
Let's discuss that.
Next is.
Next is.
Next is.
Encodings.
Next is.
Next is.
Encodings.
Okay.
So.
Now.
Let's see.
We can see.
Are.
We are.
Given a string.
First of all.
Saying.
Let's see.
Is.
Is.
Is.
Is.
Okay.
So.
Now.
Let's see.
## [59:30]
We can see.
Are.
We are given a string.
First of all.
Saying.
Let's say.
Is.
One.
Two.
Three.
Four.
Right.
So.
We know the encodings.
Encoding is given to us.
Key.
We can replace.
One with.
A.
We can replace.
Two with.
B.
We can replace.
Three with.
C.
Replace.
Four with.
D.
And so on.
We can replace.
## [60:00]
26 with.
Z.
Okay.
Now.
For this.
Possible string.
What all.
Encodings.
We can get.
So.
I'll tell you.
So.
For this.
One.
Two.
Three.
With.
A.
This.
Two.
With.
B.
Three.
With.
Right? This is the first possible answer. One possible answer can be that you can say, you can replace this 12 with what? So we know 10 is j, j, k, l. You can replace 12 with l. You can replace 12 with l. Then 3 would be c, 4 would be d. This is one more possibility.
## [60:30]
Yes. One more possibility can be that you can keep 1 here, then 23, then 4. So 1 means a, 1 means a, 23 means what? So this will be, would be y, 24 would be x, w.
## [61:00]
Right? So 23 means w. So it would be a, w and d. So these are some of the possible answers for this given string, for this given string.
## [61:30]
So given this input, we have to print all such possible encodings. We have to print all such possible encodings. Yes.
Is the problem clear to everyone? In this case, what we have done, we are saying, achha, 1 alag tha, 2 alag, 3 alag, 4 alag.
Yaha par am ne kya kiya? 12 here, then 3 alag, 4 alag.
What we have done here? 1, 23 and 4.
And we get these corresponding answers.
## [62:00]
Problem is clear, right?
Okay.
So now, how do we start solving this?
How do we start solving this?
So let's see, what all options we will have.
What all options we will have, right?
So we will start from this string.
We have this string with us, right?
Initially, we will be on which index?
We will be on index 0.
## [62:30]
Now, at this point, you can have, I think, multiple options.
First option can be, that you can replace this one with A.
You can replace this one with A.
So you can call it here.
You put A here.
You put A here.
And now you will explore the possibilities for the remaining part.
Again, you will explore recursion similarly.
This is our first possible choice, that you just take one single digit.
## [63:00]
Yes, at this location, do we have any other choice?
Do we have any other choice also?
Yes.
What is that choice?
Yes, correct.
Instead of taking just the first character, can we take the first two characters?
We can take this 12 and this 12 will get replaced.
This 12 will get replaced with L.
## [63:30]
And now, your index will become what?
Here you went to index plus 1.
Here you will go to which index, guys?
You have taken the first two elements.
That means now you have replaced this 12 with L.
Now you should make a call to this part, this remaining part.
So this would be index plus 2.
Index plus 2 you reach at this location.
## [64:00]
For the first list, we have two choices.
Either take just one character, A ban jayega, or you can take two characters, to L ban jayega.
Guys, will it make any sense that we take three characters?
Will we ever want to take three characters, Kha laktar?
Kha may bhi karna chahiye?
No sense, right?
We can either take one digit from here, or add max two digits.
## [64:30]
Yes.
Similarly, let's talk about this part.
Now, when you are here, add this two.
Again, you will have two options.
Either take one digit only.
If you take that, that means you will replace, you will replace this two with what?
You will replace this two with B.
And you will make a function call again.
So the same part, index plus 1.
So yeh pointer, yeh 3 peh hain chahiye?
Okay.
Do you have any other choice at this place?
## [65:00]
Can you take two people also?
Can you take two people also?
Yes, we can take this.
It is 23.
We can replace 23 with what?
With W, right?
We can replace with W.
Now, because we have taken two people, we will move this pointer at this place, at this four.
So this pointer reaches at this four.
Again, does it make any sense to take further more characters?
## [65:30]
We can take one or two.
Three doesn't make any sense because we can have at most 26.
Right.
TK.
Now, let's talk about this part.
Again, we will have, first, can we just take one character?
Yes, we can always do that.
So three means C.
Three means C.
And you make a call to this piece, this book.
So, if guys, only one character is remaining.
## [66:00]
Can we take two people here?
We can take one, that is three place with C.
Will it make any sense to take two people here?
Yes or no?
No, right?
So, what do we have to check?
What do we have to check?
Ki, the digit, the number formed using two digits should be
Should be less than equal to 26.
## [66:30]
Yes or no?
Yes?
Then only we can make a call.
Right?
Now, at this place, guys, can we again, it is exactly same as this part only.
## [67:00]
Now, they all are same.
We are at four.
Because only one last element is remaining.
We can only take off length one.
So, we will replace this four with D.
Replace this four with D.
So, replace with D.
Replace with D.
Replace with D.
When you do that, this pointer reaches out of the string.
Index plus one.
And we finally stop here.
## [67:30]
We finally stop.
So, what all answers we have got?
We have got here A, B, C, D.
The first one.
Great.
Then we have got A, W, D.
Perfect.
And then we have got this L, C, D.
Yes.
Is this approach, is this idea making sense to everyone?
That at every particular point, at every point, we can have at most two choices.
## [68:00]
Either take one single digit or take two digits.
Or take two digits.
Yes.
Clear.
Okay.
All right.
Now, you might face certain challenges while writing the code for this.
## [68:30]
First challenge can be that how you will do this mapping?
Now, how you can do this mapping?
First, tell me about this.
Let's say I am on one right now.
How you will say, actually, one go convert karo ap A mein?
Or take 12 convert that to, uh, let's say L.
How will you do these kinds of conversions?
String to string map.
Okay.
Sky.
Yes.
Sky is the perfect idea.
## [69:00]
You can use sky values.
Yes.
Great.
You can use sky values.
Okay.
Map is not a great idea.
Why?
Because there are 26 entries, not a good idea to put 26 entries yourself manually.
There are just 10 entries.
That is still fine.
But these many entries are like not recommended.
We can use some simple maths to map them.
We can use some simple maths to map them.
Okay.
Okay.
Before I move to code, let's do one more example.
Let's do one more example to just make sure we have covered all possible conditions.
## [69:30]
Okay.
What if we have a one zero three four?
Let's say the string is one zero three four.
Okay.
So, we start from the first index, this place.
What do we say?
We will have two options.
Either take length one or take length two.
So, if you take length one, you will replace this one with a.
We are replacing this one with a.
## [70:00]
And you make a function call to the next index.
That you reach here.
Great.
Or you could have taken two people.
You could have taken two people.
So, 10 means j.
10 means j.
You have taken j here.
And made a call to index plus two.
Okay.
Now, guys.
Can you see a problem here?
## [70:30]
Can you have zero in the front?
Can you have zero here?
Is it possible to replace zero with anything?
Yes or no?
No, right?
So, can we say, if we reach at this particular cell, this is a dead state.
Just return directly from here.
If it is zero, we cannot replace zero with anything.
So, no further cause will be made.
## [71:00]
No further cause will be made.
We just stop here.
So, we go back.
Now, we have taken two people here.
j.
Okay.
Now, we are at this three.
So, guys.
At this three, again, we can have two options.
Either take length one or length two.
Can we take length one?
Yes, we can.
We can take length one.
Three will be replaced with C.
And we move to the next index.
That is this four.
Yes.
Could we have taken two elements here?
## [71:30]
No.
Not allowed.
Why?
Because, again, this will exceed 26.
So, not possible.
All right.
Thick it.
When you reach here, only one possibility.
You can take only one letter here.
Only one letter here.
That is D.
And we finally reach end of the index.
At this point, you print the path.
The path is what?
## [72:00]
JCD.
It is the only possible path.
We cannot take this one letter Y because we don't get any path from this side.
This index was not able to reach the end.
So, no path from here.
We just found this one valid path.
That is JCD.
Thick it.
Did everyone understand this idea of zero also?
Zero we can't get started.
We can't get started.
Yes.
## [72:30]
Right.
Okay.
So, let's try to write the code for this.
Let's try to write the code for this.
What is inner function?
So, I want to know from you guys.
What we have to maintain?
The given strength, obviously, right?
What else we have to maintain in this function?
Index.
That's it.
Along with that, we need a path.
Path.
## [73:00]
Now, at every point, we will have two options.
Either take one digit or take two digits.
Either take one digit or take two digits.
Okay.
So, let's say the string or string is one, two, three, four.
Okay.
So, if I write guys, if I write S of index, what S of index will be?
## [73:30]
Will it be this character one or will it be this one?
In two numbers, what will it be this character one or this digit one?
Character, right?
This will be a character.
This will be this thing, right?
So, how do we convert this one to this integer one?
How do we do this conversion?
How do we do this conversion?
How do we convert this one?
## [74:00]
Typecasting, okay?
Depends on which language you are using.
So, in C++, typecasting will not work.
Yes.
Raoul is given the right answer.
San, what you are writing will not work.
That will give you the SKI value.
No wrapper classes.
So, what you can do?
You have this one with you, right?
Or I'll teach maybe something generic.
So, that can be translated into other languages also, right?
## [74:30]
So, guys, what you can do?
So, if I tell you, or take one digit, how many of you understand substrings?
How many of you understand substrings?
They are same as subarrays.
So, if I take one digit, that means I want to say that my first number, I can say S dot substring
substring, substr, index 1.
## [75:00]
What does this line mean?
What does this line mean?
This means, I want a substring of S.
This is S.
I want substring of S, starting from this index.
Index is 0 right now.
0.
And of length 1.
So, in C++, the substring functions, substring, substring function takes starting index, key where
to start the substring from and the length that you want.
So, if you say, take one digit, that means we are saying just take this one.
## [75:30]
If we want two digits, we can say, number 2 would be this thing.
This will give you, this will give you 1, this will give you 1, 2.
Does this make sense to everyone?
Ki yaha par kya honne wala?
This function will give you what?
This will give you, this one for this thing.
## [76:00]
And this will give you, 1, 2 for the first call.
All right.
Now, next part is, this is a string.
This is a string, right?
So, we have to convert this string to an integer.
Convert string to an integer.
Yes.
## [76:30]
So, I need to convert this one to basically this one.
We need to convert this 12 into this 12.
Yes.
How we can do this conversion?
How we can do this conversion?
For this, let's say, we will have some input function for sure.
So, convert string to integer.
Let's say, in Java, C++ and Python, all of them.
## [77:00]
Let's say, if A is able to help us with this.
This much time.
Okay.
All right.
So, as for Java, you can do this thing.
You can write integer.parcent s.
Okay.
In C++, you can write, I think, s2i function is there.
This is saying, string to integer.
## [77:30]
Okay.
In Python, you can just write int in front of that.
Okay.
So, based on whatever language you are using, you can convert a string into an integer.
Right?
So, I will just write here.
So, whatever string we have got, whatever string we have got, I will convert that to integer.
So, two integer I am writing.
So, based on your language, just write the correct function.
## [78:00]
Okay.
Is everyone fine till this point?
Ki what we have done?
Ki here, pahili possibility, you just put this one, or you put this one, two.
So, number one mein kya aagaya?
We have one.
Num two mein kya aagaya?
We have one, two.
Now, the next part.
Next part is, we have to map.
## [78:30]
Next thing is, we have to map.
We have to map, ki agar yahan par 1 hai, give a to us.
Now, we have an integer with us.
Agar 12 hai, then give, let's say agar 10 hai, then give j to us.
Agar yahan par 26 hai, give us z.
Now, we have to convert this integer into a character.
Integer into a character.
## [79:00]
Integer to a character.
Okay.
Cheeke.
How do we write this function?
Let's say I am writing, get alpha beta.
I will give you a number and convert that to the corresponding alpha beta.
Yes.
Any ideas?
How will you do this?
How will you convert this one to a?
## [79:30]
Maybe two to b.
Three to c and so on.
How will you do this?
Yes.
Can you use the concept of sky values in c plus plus?
Correct.
Correct.
You can say whatever the number is.
You can say return a plus number minus one.
## [80:00]
So, if I give you one, you will say one will give you a only.
So, it will stay at one only.
Right.
If I give you two, you will add one to this a, it will become b.
If you want, let's say, if I pass three, just add two to this a, this will give you c.
How you can get the corresponding alphabet from this integer?
## [80:30]
Yes.
Return type would be kya?
Return type would be kya?
Sky values use karreya meh aapar.
Depending on your language, you can see how you can make, do this conversions.
You can do this conversion.
Okay.
Now, we finally have this.
From this one, we already have.
Let's say this a.
For this 12, we have l with us.
Right.
Okay.
Okay.
## [81:00]
Can we always take one digit?
Can we always take one digit?
Yes or no?
Think again.
Can we always take one digit?
Not always.
There is one case where we can't take.
Jab, here we can't take.
When we can't take zero, we can't take.
Right.
So, can we say?
If we can take one digit, when we can't take one digit, then we can't take one digit.
## [81:30]
This number is not zero.
If number one is more than zero, then we can take one digit.
We can say, you find the character.
You can call this get alphabet function.
What alphabet you will get corresponding to this number.
It's a one type one.
You put that into your path.
## [82:00]
You go to the next index.
You come back.
You come back.
You pop back.
Is everyone fine with the first case?
If you have just taken the first digit, okay, convert that to integer.
We got one from there.
Get corresponding alphabet.
## [82:30]
That is A.
In your path, put A.
Go to the next index.
Explore all possibilities.
Come back and remove it.
Yeah, that's it.
Great.
Now, when you take two digits, same check here.
Now, what check we should add here?
If we are taking two digits, can we say our number two should be at least 10 and at max can be 26?
## [83:00]
If that's the case, then we do the same thing.
We say, get the corresponding character for this number two.
And in your path, you push back this ch.
Now, you make a function call to index plus two.
Why?
## [83:30]
Because we have taken two people already.
Okay.
And path remains same.
You come back.
You remove this character from the path.
Is everyone clear with this as well?
If we take two people, we have to ensure that the two numbers should be between 10 and 26.
If that's the case, we can take this and go to the index plus two.
Go to index plus two.
## [84:00]
Yes.
Sign is asking, sir, why num greater than equal to 10 is important?
Why this thing is important?
Guys, it is possible.
Let's say, again in this case, 104, 103 for example.
Let's say you land at zero.
You will say, you cannot take one single digit because zero is not allowed.
Yes.
But if you try to include digits, it will become what?
## [84:30]
This number will become four.
Zero, four.
When you convert that, when you convert zero, four into integers will become four only.
So if you just write this condition, this will lead to a wrong answer.
Right?
So this check is also important.
This check is also important because of this zero.
This zero can spoil the game for us.
Does this make sense?
## [85:00]
So because this zero doesn't create any problem, so that we have kept at least 10 home and at max 26 home.
Does this make sense to everyone?
These two conditions?
Can we have here for the conditions?
Yes.
Okay.
Great.
## [85:30]
Now last step guys.
When do we stop the recursion?
When do we stop the recursion?
When do we stop it?
Yes.
When index reaches, s dot size, you stop the recursion, print the path and return from.
And return from.
Alright.
That's it.
There was some very tricky parts in this problem.
Let's say the conversion things were more tricky.
## [86:00]
Okay.
This will help you at a lot of places as well.
This will help you at a lot of places as well.
Much more dip, so that you have to use this problem.
Okay.
Right.
Don't worry.
First time, but if you solve it 2-3 times, you will get used to this concept as well.
In this, the interesting part is, battering was easy.
Hard part was conversions.
How do you convert this one to this one?
Then convert this to A.
## [86:30]
Then 12, first of all, to this 12.
Then convert this to L.
That is a trickier part.
Okay.
So this can help you solve this problem.
How N is greater than U to 10 will save us from the wrong answer is because num2 is always, yes, yes or correct.
Because in num2, we are always taking two digits, right?
We are saying two digits.
So if we take two digits, that means, that means, at least 10th number hona hai chahiyeh.
## [87:00]
And at most, it can be 26, not more than that.
If it was 27, then it is, again, we cannot take that.
57, we cannot take.
98, again, we cannot take.
We can only take till 26.
By 10, because we don't want ki 0, 0, 1 na le le, 0, 2 na le le, 0, 9, 9 na le le, that's why.
Yes.
## [87:30]
Yes, Balaji, we can do that as well.
You can say, agar yaan, kahi bhi 0 a jata hai.
We can say, the only guy that is causing problems is 0.
Is 0, right?
So what we can do is, ki, agar yaan par 0 a jata, let's say, if s of index, itself is 0, no need to go further, just return, it is an invalid case.
Then we can get rid of these conditions as well.
## [88:00]
We can remove this condition as well.
Tab yeh bhi kaam kar jara hai.
Okay.
Adhine Singh, I am only once seeing narrow screen or, is the screen, is everyone fine with the screen?
Kus dikkar hai toh batao.
All good?
Fine?
Yes.
## [88:30]
Okay.
Now it is fine.
Great.
Mazha aya?
Good question?
Yes.
Difficult koj ba.
So, if you solve difficult, tabi toh growth hogi hai maari, right?
Great.
So, till now, we have covered three problems.
We have covered three problems.
We have covered generate parenthesis, right?
We have covered...
## [89:00]
We have done the keypad combination.
Then we have done this encoding problem also, right?
So, you can see here in every problem, we are trying to explore here what all choices currently we have.
And based on the conditions, let's say in this generate parenthesis, right?
Condition was here, yeh tha na maare paas, right?
So, we can always place an opening bracket, but closing ke lihe kya hona chahi?
We should have one unpaired bracket.
## [89:30]
Closing bhi condition hai.
Khi, agar closing khatam hogi, again we cannot place closing.
So, based on certain conditions, we are placing elements, right?
In keypad combinations.
Vaha par kya given tha?
Ki ar, aap kya paas two, three, four rahe ga?
You can replace two with a, b, c, three with so on, four with something else, right?
So, agar two-paramil explore all possibilities, go to next one, explore all possibilities, next one, explore all possibilities, and stop.
Right?
We are exploring all possibilities there.
Encoding mein kya tha?
## [90:00]
Ki we so, achcha, shuru karengayam starting se.
We have, let's say, one, two, three, four.
So, we can replace this one with a, or we can replace this one, two with l.
We cannot take one, two, three.
So, what choices do we have?
Either take one character or two characters.
These choices tiya maare paas.
So, based on question, whatever question we get, we have to think here ki, what choices can we have?
What choices can be there?
And from that choices, how do we go to the next call?
What do we update?
## [90:30]
Index plus one kareng, index plus two kareng, what has to be done?
And after that, when to stop?
And you have, as you guys must have seen, ki, yas joh concept hai, path, and ho to exactly same hi hai.
Path concept is same.
Ki, ki, when you make a choice, you put something in the path, you come back, you remove from the path.
## [91:00]
Right?
I think this framework should make sense to everyone.
Explore all possible choices, make a choice diagram, and see where we will go after that, and when to stop.
That's it.
So, let's take a five minutes break, and then we will solve the remaining two questions.
So, let's take a break till 10.9.
Okay.
## [91:30]
So, I'll see you guys in the next five minutes.
You can have some water, you can revise these concepts.
We'll continue with the remaining part in five minutes.
Thank you.
## [92:00]
Thank you.
## [92:30]
Thank you.
## [93:00]
From that choice is, how do we go to the next call?
What do we update?
Index plus 1 kare, index plus 2 kare, what has to be done?
And after that, when to stop?
And you have, as you guys must have seen, here the concept of path is exactly the same, path concept is same.
## [93:30]
When you make a choice, you put something in the path, you come back, you remove from the path.
I think this framework should make sense to everyone, explore all possible choices, make a choice diagram and see where we will go after that and when to stop.
That's it.
Alright, so let's take a 5 minutes break and then we'll solve the remaining two questions.
## [94:00]
So let's take a break till 10.09.
So I'll see you guys in the next 5 minutes.
You can have some water, you can revise these concepts.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
## [94:30]
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
## [95:00]
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
## [95:30]
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 6 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
## [96:00]
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
## [96:30]
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
## [97:00]
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
## [97:30]
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
## [98:00]
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
## [98:30]
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
## [99:00]
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
We'll continue with the remaining part in 5 minutes.
Alright.
Is everyone back?
Can you guys see me?
Can you guys hear me?
Let's continue guys.
Okay.
All good.
Great.
Let's continue with the class.
Let's move to the next problem.
## [99:30]
Okay.
So next one is we have done a similar problem before.
Let's see how many of you can solve this one.
Okay.
Next is the combination sums problem.
Combination sum.
Okay.
Let's start with combination sum.
## [100:00]
Right.
So what does the problem says is, let's say we're given an array with us.
Let's say array is 2, 3, 5, 7.
Okay.
This is the array given to us.
Let's look.
This is the array given to us.
This is the target element that we want to form is let's say 8.
Okay.
Okay.
## [100:30]
The target we want to form is 8.
Now we can choose one element multiple times also.
Our goal is to make sure the sum becomes 8.
Okay.
So one way can be that we can choose this 2, 4 times.
One possible way.
Yes.
We can choose this 3 and 5.
Again, we get 8.
Let's add one more case.
Let's say we, if we had, uh, maybe a 4 here.
One more case could have been, we can take this 4, 4.
## [101:00]
Right.
One more case can be, we would have taken 2, 2, 4 as well.
Right.
These are some of the cases which we can get if we want a sum of 8.
I think we have solved a similar problem before.
We have solved subsequences with sum equal to K.
Yes.
Does everyone remember this problem?
## [101:30]
Find subsequences with sum equal to K.
Yes.
Right.
But can you understand the difference between these two?
Let's say if I add target is 8.
In this case, you will have only one answer.
That is 3, 5.
Can you tell me difference?
## [102:00]
Yes.
Yes.
Right.
So, we can see here.
Any element.
## [102:30]
Thank you.
## [103:00]
Thank you.
## [103:30]
Thank you.
## [104:00]
Thank you.
## [104:30]
Thank you.
## [105:00]
Thank you.
## [105:30]
Thank you.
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
I will remove a and this for now.
Okay.
These are the states index and some other states.
We say if we take this element, we say f of, you go to index plus one and sum will become
sum plus a of i.
If you don't take this element, you just go to the next element and some remains same.
At the end you stop if index reaches n, you say if the sum matches the target, print this path and return from it.
## [110:00]
Yes. Maintain the path also, you say path.pushback a of i. You come back, you pop back from here.
Then you decide to not take. So path will remain same only, just go to the next index.
## [110:30]
That's it. Everyone remembers this concept.
Yes. Right. Cheek. Now, here what has changed is, here what has changed, that we can take the same element multiple times also.
Yes. We can take this two multiple times also. We can take this three multiple times also.
All right. All right. Okay. So there is a difference in these two questions.
## [111:00]
One difference is we can take element as many times as we want.
Also, it is given here in this problem, the elements in the array are all positive.
let's say it is still 10 to our nine.
And the target is also in the same range.
## [111:30]
also one condition that all elements are distinct.
That means there is no reputation in these elements in these elements.
So two is here only once, three is only once.
You can have duplicates as well.
Yeah, but you cannot have duplicates in the input in the given array.
Okay. What happens here? In this problem, a of i can be negative also.
## [112:00]
a of i can be negative also.
and target again can be negative also.
And elements, you can say duplicates can be there.
Okay. All right. Now let's see how we can start solving this problem.
Okay. So we know any element can be picked as many times as we want.
## [112:30]
Okay. So let's say we are on this array and we want target as eight.
Initially, we will be standing on index zero.
Initially, we will be standing on index zero.
Guys, what options do we have at this point?
First option can be, let's not select this two.
Let's not put this two into our answer.
If we said, do not take this two.
Do not take this two in the answer.
Then you simply say, go to the next index.
## [113:00]
Target eight.
If you say, you do not take this element.
Simply go to this part.
And.
So.
And.
So.
Or we can say, f of zero.
Right.
Okay.
Sum bhi zero chal raha.
And index zero par hai.
When we go and we will say, achcha.
## [113:30]
We go to index one.
And sum.
Abhi bhi zero hi chal raha hai.
We are saying, f of index and sum.
Okay.
Then.
Second option can be.
That.
We select this element.
We select this element into our path.
Okay.
So.
If we select this element into our path.
Okay.
So.
If we select this element into our path.
So.
What will happen?
So.
Path here is empty till now.
Yaan par path will become two.
That we have taken this two one time.
We have taken this two one time.
Right.
Now guys.
Iske baad ham call kya garinge.
What all we will make.
We are sure.
Ki.
## [114:00]
If we take this element.
Sum will become two.
Sum will become two.
But.
The interesting part that you should note here is.
That.
After taking this two.
I think we can take this two.
Once again.
Also.
We can take this two multiple times also.
Right.
So.
We will not move the index.
Index.
Will still be at zero.
Ki.
Is two kam phir se bhi le sakta hai.
We can take this two.
Again also.
Right.
Again.
Yaan par again.
We will have two possibilities.
Either.
We will not take this two anymore.
If you do not take this two anymore.
## [114:30]
From here.
What will you say.
Path will remain same.
If you do not take.
You go to the next index.
You go to the next index.
You go to the next index.
You will go to index one.
And sum is still two.
Second option can be.
That.
If you do not take.
If you do not take this two anymore.
You go to the next index.
You go to the next index.
You go to index one.
And sum is still two.
Second option can be.
That.
If you do not take.
You go to the next index.
You go to the next index.
You go to the next index.
You go to index one.
And sum is still two.
Second option can be.
That.
If you decide.
If you decide.
To take this two.
Once again.
## [115:00]
Then.
Your path will become two two.
That you have taken this two.
Multiple times.
Right.
We will say.
Achcha.
Sum will become four.
Sum will become four.
Sum will become four.
Can we again.
Take two as well.
Yes.
We can again.
Take two as well.
So.
Again.
We will not move the index.
We will stay at the same level.
So.
Again.
We will not move the index.
We will stay at the same level.
Index.
We will stay at the same index itself.
Until we are satisfied.
Yes.
That means.
## [115:30]
This time.
We will have two choices.
First is not take.
So.
If we.
Not take this further anymore.
Just go to the next index.
Index.
And sum will remain same.
If you decide to take this element.
Because you can take this element.
Again.
Also.
You do not move the index up.
Index same.
Sum.
Because you have taken the element.
That is a trick that we can apply here.
Because we can take.
One element multiple times.
## [116:00]
So.
Once you take.
You can again take this.
So.
Stay at the same index.
Just increase your sum.
Just increase your sum.
Okay.
Let's say.
We have reached at this point.
Let's say.
If the target was 4.
Let's say.
The target was 4.
In just this case.
Thicken.
Tell me.
On this function call.
On this function call.
Kia.
Am.
Index 0 par khade.
We are on index 0.
Ha na.
And sum.
Has already.
Became equal to target.
Can we stop here.
## [116:30]
Can we stop at this point.
And saying.
Here.
This will be our answer.
Yes.
There is no point to go further.
Because we know.
Elements in the array.
Are positive.
Elements in the array.
Are positive.
We can go further.
We can stop here itself.
Right.
Because.
Okay.
So.
I will just write.
A pseudo code for this.
Right.
Now.
Let me know.
If something.
Doesn't make sense.
So.
Same concept.
What will change.
So.
## [117:00]
If we just.
Take this element.
You stay at the.
Same index.
Because we can.
Take the element.
Once again.
If you not.
Take this.
When to stop.
If.
Sum has become.
Equal to target.
Right.
You can print the path.
And return.
Okay.
Or if.
Index.
You have reached the end.
Again.
You can return.
Right.
## [117:30]
But.
There is one more case.
Let's say.
If this element.
Let's say.
If this element.
Achah.
We have reached.
Let's say.
We do not.
Take this.
Three.
Anymore.
Then.
Sorry.
Let's say.
If we say.
Do not.
Take.
Three.
So path.
Will become.
Empty.
Three.
Three.
Three.
Okay.
But.
If you decide.
To take this.
Three.
To decide.
## [118:00]
To take this.
Three.
So path.
Will become.
Three.
And you stay.
At the same.
Place.
Only.
Again.
If you decide.
To take.
Three.
Again.
If you decide.
To take.
Three.
In that case.
Path.
Will become.
Three.
Three.
Some will become.
Six.
Here.
At this point.
Index.
One.
Some is six.
If.
## [118:30]
Some has become.
More than the target.
Will we get.
Any valid answer.
From here.
Considering all elements.
Are positive.
No.
Right.
We will not get.
Any valid path.
From here.
So we can stop.
If.
Index.
Becomes.
In.
Or.
Some becomes.
More than target.
Again.
We can stop.
Again.
So the most.
Crucial concept.
Here was.
This part.
That.
If we can.
## [119:00]
Take.
One element.
Multiple times.
You can.
Just play at.
The same.
Index.
And.
Increase.
The sum.
Increase.
This.
Yes.
Is.
Any doubts.
Any question.
In this.
Is it.
Clear to everyone.
So.
Very small.
Change.
As compared to.
Subsequence.
Sum.
Equal to.
K.
That small.
Change.
## [119:30]
Is that.
If you can.
Take.
One element.
Multiple times.
Just.
Stay at.
The same.
Index.
Because.
Again.
We can.
Take that.
All right.
Great.
We have to.
Cover.
Four more.
Problems.
We can.
Do them.
In the.
Next.
Class.
Those.
Four.
Problems.
Are.
Permutations.
Print.
## [120:00]
All.
Permutations.
Of.
A.
Given.
Number.
Right.
We have to.
Solve.
Last.
Sudoku.
Solver.
Okay.
Think.
We will.
Cover them.
In the.
Next.
Class.
We have.
Done.
Five.
From.
Today.
Right.
Five.
Or.
Four.
Second.
And.
I would.
Recommend.
Everyone.
## [120:30]
I would.
Request.
Everyone.
To.
Please.
Complete.
Assignments.
So.
We will.
Cover.
All.
These.
Stuff.
As well.
On.
Thursday.
Okay.
Initially.
I.
Hadn't.
Planned.
To.
Include.
This.
Combinations.
And.
One.
More.
Problem.
But.
As.
We have.
Increased.
The.
Classes.
## [121:00]
I.
Added.
Three.
More.
Problems.
Much.
More.
Depth.
Okay.
Any.
Questions.
If.
Anyone.
Wants.
To.
Ask.
Something.
Let me.
Know.
Yes.
We can.
Solve.
Rubic.
Cubes.
Rubic.
Cube.
Also.
In.
DSA.
Get.
## [121:30]
In.
The.
Next.
Class.
Can.
You.
Please.
Reach.
Reach out.
To.
Me.
On.
Discord.
Okay.
So.
How.
To.
Decide.
That.
We.
Might.
You.
So.
Uh.
Raju.
Have.
You.
Or.
Sorry.
About.
Your.
Name.
## [122:00]
So.
If.
You.
Remember.
The.
Climb.
Stairs.
In.
Which.
The.
User.
Had.
An.
Option.
Either.
They.
Can.
Take.
To.
One.
Key.
So.
It.
Can.
Go.
To.
Let's.
Say.
The.
Current.
Position.
Plus.
One.
## [122:30]
And.
We.
Have.
To.
Reach.
In.
Or.
They.
Can.
Make.
At.
Most.
A.
Jump.
Of.
Three.
So.
You.
Will.
Do.
Yes.
So.
Instead.
Of.
Writing.
This.
Three.
Times.
Can.
You.
Not.
Write.
A.
Loop.
Here.
We.
## [123:00]
Have.
Three.
Possibilities.
Either.
Make.
A. Jump.
One.
Or.
We.
Can.
Make.
A. Jump.
Three.
Possibilities.
We.
Can.
Say.
F.
Of.
Back.
And.
All.
That.
Stuff.
Right.
So.
When.
Choices.
Are.
Dynamic.
Let's.
Three.
So.
You.
## [123:30]
Can.
Write.
Like.
This.
But.
What.
If.
You.
You.
Have.
Any.
Option.
In.
That.
Case.
Right.
So.
Loops.
Are.
Not.
That.
Difficult.
To.
Understand.
In.
Recursion.
Just.
Think.
Do.
Do.
We.
Have.
Right.
## [124:00]
Let's.
Say.
In.
Keypad.
Problem.
Agar.
You.
Is.
We.
Cannot.
Write.
That.
Code.
Like.
This.
Because.
Sometimes.
There.
Can.
Be.
Three.
ABC.
Something.
There.
Can.
Be.
Four.
P.
Q.
RS.
To.
## [124:30]
Replace.
That.
Stuff.
With.
A.
So.
Biology.
As.
I.
Discuss.
About.
The.
Time.
And.
Space.
Do.
Not.
Worry.
About.
Time.
And.
Space.
Do.
Not.
Worry.
About.
Time.
And.
Space.
For.
Recursion.
And.
## [125:00]
Back.
Tracking.
We.
In.
most so i would recommend that you follow the boot camp properly okay follow the dsa boot camp
as well as if you get time cover the dev boot camp as well web dev boot camp okay and build
some good projects because these two are the most crucial things to get an internship right work on
this in your vacations and try to get an internship by the end of this vacation okay do an internship
## [125:30]
when you come back after an internship after six seven months then you can explore other parts as
well i would recommend you can explore either ai or web3 depending on your interest and then you
can look for opportunities and that in that domain last time but abhi in your summer vacation in your
summer break i would recommend here up you focus on these two things this will be a strong foundation
for you okay yes so when we have dynamic choices we need to use a loop perfect that's how we can put it
## [126:00]
in the right way sir which all trees we will cover so in terms of trees so first we'll cover the binary
trees we'll cover binary trees in that we'll do a binary search tree or binary search trees also
we'll do heap also right there are certain types of binary trees let's say complete all that we'll do
that as well definitions and what else we'll do with trees we'll do segmentary also so that's the plan
## [126:30]
in the course okay so the above three are more relevant with respect to interviews
this is a little less important but is like important for let's say the online rounds
you can get a question of segmentary as well so we'll cover the segmentary also in one class
uh where do we use avl trees so uh if you have heard of sets right sets and maps
## [127:00]
under the hood they are built on avl trees some similar concept or we can say self-balancing trees
self-balancing binary search trees
or you would have heard of red black trees also
this somehow follow the same principle only right so whatever you
when we say sets and maps they are built on top of this
## [127:30]
right if i say unordered map or unordered center
they are built on a concept called
so we'll cover them in detail when we learn about hashing right so you would have heard of this this
is hash set hash map these are built on the principle of hashing and these are three set and tree maps
## [128:00]
based on the principle of trees
okay
we'll see if we have time we'll cover this theoretical part as well but i think less chances are there
because they are not very important with respect to interviews
good to know not very important this is very important this is very important
okay so sets and maps they're usually ordered this will be kind of ordered or sorted in a some way
## [128:30]
the below one will be in some some random order some random order that we can't predict
attention recording was open two minutes you can read my computer how we are just wrapping up
so no worries
so that is the last time of engineering uh what should do didn't get any one campus placement
## [129:00]
off a little conclusion tense currently okay so vishal can you send me a resume on discord i'll just
check that what you have done till now and based on that we can discuss that what you can do
he's saying huge huge backlog and overwhelmed and not even able to catch up to the current
presentation so uh yes i would say first cover the backlog there is no point in attending the life
class if you are not covered the backlog already better to cover the backlog first and then try to catch up
## [129:30]
so just go to that place and cover that part first did we complete arrays and strings all the concepts yes
the majority thing that were important we've called all the concepts
the question tower of hanoi if in that if we try to do for loop
it will be done using dp or something else something else dp will not be able to do that problem using loops
## [130:00]
we have to use stacks there to implement using loops
advanced string matching algo so reship that are not very important with respect to interviews
here let's say we have a kmp z algorithm right and we have string hashing these are
concepts that are required in cp not in interviews so you can skip them no need to worry about them
## [130:30]
uh silence i didn't remember uh cadence yes we have done that already you can find them in interview
problems we have done cadence in that class okay
all right guys so let's call it let's call it so i would again say please guys complete your assignments
do not create backlogs
## [131:00]
okay so there are only five problems in the assignment
and we have skipped conditions also so i think there are four problems all
only to solve these four problems so please complete them before the next class okay we'll meet in the
next class and cover the next set of problems take everyone bye bye good night see you in the next class
we're gonna see you in the next class and see you in the next class
## [131:30]
we're gonna see you in the next class and we're gonna see you in the next class
we're gonna see you in the next class and we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
## [132:00]
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
## [132:30]
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
## [133:00]
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
## [133:30]
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
## [134:00]
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
## [134:30]
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
## [135:00]
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
## [135:30]
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
## [136:00]
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
## [136:30]
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
## [137:00]
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
## [137:30]
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
## [138:00]
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
## [138:30]
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
## [139:00]
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
## [139:30]
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
## [140:00]
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
## [140:30]
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
## [141:00]
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
## [141:30]
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
## [142:00]
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
we're gonna see you in the next class
so guys have you completed the assignments
from the last class
yes
amazing amazing
so today we'll be going deeper into backtracking
so anyone please confirm
can you guys see my screen
can everyone see this part
## [142:30]
backtracking to generate parenthesis and all this stuff
yes great
let's start now with our first problem of the day
okay
so first problem is generate parenthesis
let's see what this problem says
the problem name is
generate parenthesis
okay
so let's say
if we are given n equal to 1
we need to return all valid parenthesis
of size 2
basically it should have one opening bracket
## [143:00]
and one closing bracket
so if n is 1 we have only one possible answer
that is this
okay
if n is equal to 2
then we will have i think 2 possible answers
so
this one
and
this one
okay
if n is equal to 3
then we will have multiple possible answers
let's say we have
first 3 opening brackets
then 3 closing brackets
one can be
## [143:30]
opening closing opening closing opening closing
one can be
this also
so
then we can have
right
these are some of the possible cases
any other case i have left here
can anyone tell
there will be one more case here i think
we have covered everything
i think we have covered
covered everything
anything else you can think of
these two have we have covered
## [144:00]
yes
so i think everyone is getting the gist of the problem statement
that what we want to do here
we have covered
so i think everyone is getting the gist of the problem statement
that what we want to do here
we have covered
so i think everyone is getting the gist of the problem statement
right
so if i ask you let's say if i write
i think we have covered
i think we have covered
i think we have covered
covered everything
anything else you can think of
these two have we have covered
yes
so i think everyone is getting the gist of the problem statement
that what we want to do here
we want to print all valid balanced parentheses
right
so if i ask you let's say if i write
## [144:30]
that what we want to do here we want to print all valid balanced parenthesis right so if i
ask you let's say if i write uh opening closing closing opening will this be a valid parenthesis
is this valid yes or no no it is not valid it is not valid
but if i ask you are these are all of them valid are all of these valid yes or no yes they all are
## [145:00]
valid right now the question is question is how we can generate all these parentheses
how we can generate all these parentheses i think we have missed one there is one more case
shall i write it yes i think this is one more case like this
yes is this also balanced
## [145:30]
yes i think there should be five cases for n equal to three okay so everyone understands what is meant
by valid and invalid right when do we say a parenthesis is is this string balanced this is valid
when do we say that so we can say let's say in this case we have opening bracket and closing bracket
so this closing bracket will get paired up with this opening bracket yes great then when we reach this
## [146:00]
closing bracket this doesn't have an opening bracket before this so which makes this invalid which makes
this invalid right what happens in the above cases let's say we see this opening and closing they both pair up
opening closing this pairs with the opening one great then opening opening then when we get this closing it
gets paired up with the previous one then this gets paired up with the previous one right similarly here also
## [146:30]
this closing will have this pair this closing will have this pair this closing will have this player
this closing will have this pair this pair and this in this case this closing will pair up with this
opening bracket this closing will pair up with this opening bracket this closing will pair up with this opening
bracket and so on yes does everyone get the idea that what do we mean by valid and invalid parenthesis
yes correct okay now the question is how we can given a value of n given a value of n how we can generate
## [147:00]
all possible parenthesis how we can generate all possible parenthesis great question great question
so let's start making the choice diagram that what choices do we have right okay so initially
we'll say let's say we are solving for n equal to 2 we're solving for n equal to 2 okay
so if n is equal to 2 that means we need to place we need to place two opening brackets
## [147:30]
and two closing brackets right if n is equal to 2 okay fine so we will start from the first place
can we say till now till now i'll create a function f tk till now i have placed zero opening bracket i have not
placed anything till now we have placed zero closing bracket and our goal is to place two opening and two closing
## [148:00]
right you can start with this
that how many opening we have already placed how many closing we have already placed and how much we have
to place at the end okay great and we can say till now our string is empty our string is empty that we want to
form okay okay guys can you tell me at the first place at the first place what choices do we have
can i start my string with the opening bracket can we start our string from the opening bracket yes so first
## [148:30]
choice is that you put an opening bracket here if you put an opening bracket you will say achcha we have
placed one opening bracket and now the string looks something like this
right yes guys tell me one thing at the first place can we place a closing bracket as well can we place
## [149:00]
a closing bracket
a closing bracket
at the start
yes or no
no right what is the problem why we cannot place closing bracket at the first place
because if we place the closing bracket at the first place this closing will not find
any any opening bracket before this which can be used to pair up with this bracket
## [149:30]
does that make sense
is closing bracket opening
does that make sense
so i think we cannot place closing bracket at the first place
yes
great now we are at this place we are at this state
that till now we have placed one opening bracket
zero closing bracket and we have to place two opening and two closing okay guys tell me at this
position at this state how many options do we have can we again place an opening bracket
## [150:00]
can we again place an opening bracket i think yes we can place
this will say achcha we have placed two opening brackets and the string will become this
right now guys could we have placed a closing bracket here also after this
can we place a closing bracket also after this
yes we can how we can say we can we can say achcha till now we have placed one one opening
## [150:30]
and zero closing that means there is still one unpaired opening left before which can be paired up
with the upcoming closing bracket great that means we can keep a closing bracket also here what would that
would do it will say achcha we were on this state
we are putting a closing bracket here so now we would have placed one closing also and string becomes this
## [151:00]
is everyone final this point is now can we again put a close an opening bracket here let's see what
choices do we have can we put an opening bracket here yes or no no we cannot put an opening bracket here why
## [151:30]
why why we cannot put why we can't because opening brackets are completed they are completed we can
now only put a closing bracket great so we'll just put a closing bracket that will make a function call to
achcha we have placed a closing also and the string becomes this
great great yes at this state at this step can we try both possibilities can we put an opening bracket
## [152:00]
yes we can still one is left so we can put it we can put it so if we put an opening bracket here
if we put an opening bracket here this will lead to saying achcha
now we have placed two opening brackets and the string will become this we have put an opening
guys can we put a closing also here can we put a closing bracket here what do you think
## [152:30]
no we can't put a closing bracket here why
why we can't put a closing bracket
yes correct correct so can we say we can only place only place a closing bracket
## [153:00]
if we already have an unpaired opening bracket
yes yes yes yes yes yes yes yes yes yes so till now we have placed one opening one closing
so no one is unpaid everyone is paid only no one is unpaid so we cannot put a closing bracket
here because unpaid right now the last steps guys from this state can we put an opening bracket
## [153:30]
can we put an opening bracket here no we can't why because they're already completed they're already
completed you can only put a closing bracket can we put a closing bracket yes i think we can because
till now we have placed two opening one closing that means one bracket is still unpaid and we can pair
that with the upcoming closing bracket great so we'll put a closing bracket here
## [154:00]
and this will be here and this will say we have put now two closing brackets as well and the string will
be this string will be this right okay similarly here also here we can't put an opening bracket
why because they're already finished can we put a closing yes we can or we can say so
because we have till now we have kept two opening and one closing that means one opening is still
unpaid we can pair up with the upcoming closing bracket great so let's put a closing bracket here
## [154:30]
and this will form we have put a closing bracket so this will form this kind of step this kind
okay is everyone getting a bit of idea so when all of them are completed so this is our these are
are possible answers these two are our possible answers for n equal to two for n equal to two yes
## [155:00]
correct chalo great now let's try to formally form the conditions okay so we are writing a function
f right we're writing a function f saying kya chha till now we have placed these many opening brackets
these many closing and how many how much we have to put how much we have to put so at every step we will
have kind of two options either put an opening bracket or put a closing bracket in this can we always put an
## [155:30]
opening bracket can we always put an opening bracket yes or no no right what we have to check what we have to
check before this correct correct can we say if open count of open is less than n then only we can place it
then only we can place it and once we place it we can just make a function call to open plus one
## [156:00]
close and end this part remains safe this part remains yes this is our first option right okay
place can we always put a closing bracket can we always put a closing bracket no we can only place
if we have if we already have an unpaid opening bracket before how do we check for this how do we check for this
## [156:30]
when we will have an unpaid opening bracket before
yes correct can we say if the count of open already placed if the count of open is more than the count
of close that means we have some unpaid opening bracket placed before this so now we can put a closing
bracket elsewhere yes and when do we stop the recursion when do we stop the recursion when both of them becomes
## [157:00]
equal to n when both of them becomes equal to n right can we say if
if open equal to n and closing also equal to n we have placed everything
we can print the path so we'll maintain the path also and return from and return from
how to maintain this path like the previous class what we'll do we'll create a string here
## [157:30]
so whenever we put an opening bracket we'll say path plus equal to opening bracket when you come back
