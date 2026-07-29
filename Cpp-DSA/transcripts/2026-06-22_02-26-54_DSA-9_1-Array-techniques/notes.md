# DSA-9.1-Array-techniques

## [00:00]
3 or it can be 4. So, this savary is just 5 or 5, 11.
3, 4.
If the starting point is 4,
if the starting point is 4, we will have only
one savary, that is this 4 to 4.
Is everyone able to understand the concept
of savaries? Yes or no?
So, I've written all the savaries that can exist.
If we start from here, we can end here,
we can end here, here, here or here.
If we start from 7, savary can be this,
this, this or this and so on.
Yes.
Guys, if I ask you, let's say we have
## [00:30]
this savary. Can you tell me the starting
and ending index for this savary?
Yes, start kaampar or hai?
End kaampar or hai? Starting at 1, ending at 2.
Ending at 2. If I ask you about
this savary, 7, 8. It starts at
1 and ends at 2.
If I ask you, only this part.
Is this a savary? Yes. Starts at 1,
ends at 1 as well.
So, can we say every savary will have a starting point
that is L and an ending point
that is R and R should always
be bigger than L or it can be same also.
## [01:00]
So, R should always be, or we can say
L should always be less than equal to R.
Yes.
Is this clear to everyone that what a savary is?
It is any continuous part of an array
and we can represent it by two indices,
one starting point and one ending point.
Yes.
Okay.
Now, if I ask you guys, for any generic array
of size N, let's say we have an array
of size N like this.
A0, A1, A2, A3, A4 till A of N minus 1.
If I ask you, in total, how many savary exist?
## [01:30]
Count number of savaries.
Count total number of savaries.
Now, how we can count that?
We know a savary can be denoted
using two things, one L and one R.
So, if we start savary from index 0,
if we start savary from index 0,
first savary can be just this.
That means R is 0
or it can be this.
That means R is 1.
It can be this as well.
That means R is 2.
It can be this as well.
That means R is 3 and so on.
It can take any R value from 0 to N minus 1.
## [02:00]
If I just ask you the answer
or the count only for this part.
That when we start from here,
how many savaries we get?
First is this,
second is this,
third is this,
till the last one.
Just how many terms are these?
How many terms are these?
These are N terms
or N minus 1 terms?
These are N terms, right?
So, we will get N savaries
when we start from index 0.
Okay?
We can start from index 1 as well.
Index 1 as well.
If we start from index 1,
guess how many savaries we can get?
So, if we start here,
## [02:30]
we can end here itself
or we can end here
or we can end here
and so on,
we can end here, right?
So, we can end at 1,
we can end at 2,
we can end at 3,
so on,
we can end at N minus 1.
Whereas,
how many savaries will be there
for this case
when we are starting from A of 1?
This will be N minus 1.
This will be N minus 1.
N minus 2.
Okay?
If we start from 2,
if we start from index 2,
in that case,
how many savaries we will get?
R value can be 2,
3,
4,
till N minus 1.
So,
there will be N minus 2 savaries
for this case.
Yes,
it can come more.
## [03:00]
So,
this can go till,
L can be at most N minus 1.
When we are starting from here,
we have only one option to end,
that is this itself.
R can only take N minus 1,
that is only one option.
So,
if we have to count,
overall,
how many savaries were there,
we just need to add
this last column.
This will be the sum
of first N numbers,
that is,
N into N plus 1 divided by 2.
So,
in total guys,
we will have N into N plus 1 by 2 savaries.
Is this concept clear to everyone?
That for any array,
how many savaries we can have
and how we can derive it?
## [03:30]
Yes?
Okay.
Great.
Let's see if I ask you
to print all savaries.
Let's say we have a small array.
Let's say we have this
1, 2, 3, 4.
Okay.
First savary will be just 1,
then 1, 2.
Let me take some other example.
So,
we have this
1, 7, 5 and 9.
Okay.
First savary is 1.
Then we have to print,
say 1, 7,
1, 7, 5,
1, 7, 5, 9.
Next savary will be
just the 7,
## [04:00]
then 7, 5,
then 7, 5, 9.
Next savary will be just 5,
then 5, 9,
and this 9.
First we have written
all savaries starting from this 1.
Then all savaries starting from this 7.
All savaries starting from this 5,
5 and 5, 9.
All savaries starting from this 9.
That is this 9 itself.
Okay.
So,
how we can print all these savaries?
How we can print all these savaries?
That is the issue.
So,
we know how we can denote a savary
by L and R.
So,
L can take
any value from 0 to N.
## [04:30]
Guys,
what is the minimum value of R?
Can R also start from 0?
Can R also start from 0?
What do you think?
Or it would be at least
same as L.
Same as L, right?
Same as L.
And you do R less than N.
R plus plus.
Can I say at this point,
at this point,
you will have the value of L and R
decided.
You will have one R.
That means you will have a savary.
## [05:00]
That means you have a savary.
Now,
if we have to print savary from L to R,
we can just write a loop
for I equal to L,
I less than equal to R,
I plus plus.
You just print
A of I.
And then you do a new line.
That is,
C out,
I hope this makes sense to everyone,
that how we can print all these savaries.
This outer loop will decide the values of L and R.
So,
various numbers are L 0 and R is also 0.
So,
print this.
This will first give 0 0,
## [05:30]
and we print this savary.
Then,
this becomes 1,
we print this savary.
Then,
this becomes 2,
print this savary.
It becomes 3,
we print this savary.
R becomes 4,
that means,
we are out of the array now.
We go here,
now L becomes 1.
L becomes 1,
R starts from 1,
we print this savary,
using this loop.
Then,
it becomes 2,
we print this savary.
Then,
it becomes 3,
we print this savary.
It's over,
then L will become 2,
that means,
we are here.
R is also 2,
we print this savary.
Then,
R becomes 3,
we are focusing on this savary now.
Then,
we print it using this loop.
Then,
L becomes 3,
## [06:00]
we are on this part,
R is also 3,
we print it,
R becomes 4,
completed,
out of this loop,
we reach here,
L becomes 4,
again out of this loop.
I hope this code makes sense to everyone,
that how we can iterate over all the savaries,
or print all the savaries.
Yes or no?
Yes.
Great.
Can you tell me,
the overall time complexity of this code,
if we want to print all savaries,
how much time this code will take?
How much time this code will take?
Yes,
this will be order of n cube.
This will be order of n cube.
This loop runs for n times in the worst case,
## [06:30]
again n times,
approximately n,
this will again be n,
so order of n cube.
Yes,
any extra space being used here,
any extra space being used here?
No extra space?
So space will be order of 1.
Space will be order of 1.
Okay.
Space will be order of 1.
Right.
Okay.
Now,
let's solve a very interesting problem.
That has been asked in Google.
The problem name is,
we have to find
sum of all savaries.
## [07:00]
Sum of all savaries.
Okay.
For example,
if you guys,
if you were given this array,
the first savary is this.
So sum of this savary is
1.
Sum of this savary is
8.
Sum of this savary is
13.
Sum of this savary is
22.
## [07:30]
Right.
Sum of this savary will be
7.
12.
21.
5.
14.
And 9.
Right.
So we have all these savaries
for this given array.
You find sum for each savary
individually,
first of all.
And now you are interested
in finding
the sum of all savaries.
That means you do
1 plus 8
plus 13
plus 22
plus this
plus this
plus plus plus plus
plus.
And whatever is the answer,
we have to print this.
We have to print this.
Is the question related to everyone?
What we want to solve?
We want to find
sum of all the savaries.
## [08:00]
We just want to find
this last value.
This last value.
Yes.
Right.
Now,
if I ask you,
if we have to make
changes in this code,
how we can do that?
Let's try to figure out
first of all from this code.
Now we have
a savary here.
Let's first of all
find sum of the savary.
So we create
sum equal to 0 variable here.
Instead of printing it,
we just do
sum plus equal to
a of i.
## [08:30]
Let's create one answer
variable outside.
And we do answer
plus equal to this
sum.
And print
this answer at the end.
Print this answer at the end.
Does this code make sense
to everyone?
That instead of printing it,
we just find the sum
and put that sum
into our answer
and print that answer at last.
Yes or no?
Is everyone created this part?
A laptop clock is not working.
It's actually iPad.
## [09:00]
You can directly add to answer also.
You can directly add to answer also.
I've just written this part
for more clarity.
For more clarity
I've written this.
Okay.
Guys,
if you write this code,
can you tell me
the time complexity
for this code?
How much time
this code will consume?
Will this again
be order of n cube?
Yes.
And space will be order 1.
Because no extra space
is being used
apart from the input array.
This question has asked
been Google.
I hope this solution
makes sense to everyone.
Okay.
Now the question is
can you optimize this more?
## [09:30]
Can you solve this
in a better way?
What can you do here?
It is n cube.
Loop of n here,
loop of n here,
loop of n here.
Guys,
if you look at this part,
if you only look at this part,
here we have
the value of l and r
decided for this sabare.
Okay.
This loop
is finding sum of that sabare.
Here we are trying to find
sum of
a of l plus a of l plus 1
till a of r.
That's what we're trying to find.
## [10:00]
And because of that
we're running a loop here
that is costing us
a loop of n.
Do you have any idea?
can we somehow
remove this loop
and calculate it faster?
What we can use?
Yes,
we can use perfect sum.
We can use perfect sum
for this part.
So instead of running a loop here,
can we say
we want to find sum from l to r?
We want to find sum from l to r.
## [10:30]
So we can say
if
l is 0
then
sum will be
p of r
directly
else
sum will be
how much?
Sum will be
p of r
minus p of
l minus 1
and we can
add this sum
into our answer.
Obviously,
before this
we have to build
perfect sum array.
## [11:00]
Yes?
Is this
optimal
ideal here to everyone?
How we were able
to remove this loop
entirely?
This loop entirely.
Now because of this
as the time
has been reduced
the time has been reduced
to order of n
square
order of n
square
but at the same time
I feel the space
has been increased
to order of n.
Why the space has increased?
Space has increased
because of the
perfect sum array
because of the
perfect sum array.
Is everyone
clear to this point?
That how we are able
to optimize it
to order of n
## [11:30]
square?
Yes?
This is the last question
then we will wrap up.
Just 5-10 minutes more.
Right?
This is order of n square.
Guys, if I ask you
out of these two
out of these two
n cube order 1
and n square order n
which one is better?
Which one is better?
You will say
achcha
if we compare time
and this is the winner
if we compare space
then first one is the winner.
But guys, in reality
what do you feel
is more important
or what is more expensive?
What matters more?
Does time matters more?
Or the space
matters more?
## [12:00]
What matters more?
They have given a choice.
Yes.
Guys, time matters more.
Time matters more
as compared to
space.
Because let's say
you are on Google, right?
You are searching
something on Google
and that takes
two minutes
to get you the result back.
Will you wait
for two minutes?
Or you will go
to another website?
Yes?
You will ship
to another website?
So for a user
time is very important.
Time is very important.
Doesn't matter
how much space
they are using
at the background.
What I am more
concerned about?
I want quick response.
Time is more important.
So time is more important.
So if you have to compare
## [12:30]
out of these two ideas
the second one is better.
The second one is better.
The second one is better.
Okay?
But what if I tell you
in the given problem
it was mentioned
that n
the size of the i
can go from
1 to 10 to power 5.
Now tell me
will the first code
the first solution
or will this
second solution work?
Is this good enough
to work?
Yes or no?
They are not good enough.
I can say
this was the brute force solution.
## [13:00]
This was kind of
a better solution than that.
Now what can be
an optimal solution?
So if n is 10 to power 5
that means we have to
somehow solve it
in n log n
or order of n.
So I would say
the best solution for this
solves the problem
in order n time
and order of n space.
This is the best possible
achievable time
compensative for this solution
for this problem.
So let me know guys.
Should we discuss it right now
or should I make an offline video
and you can watch it later on?
I will do a quick poll.
## [13:30]
Okay, so
can I create a new poll?
I don't think I can create a new poll.
So let's say
I use this yes or no poll.
Okay.
Guys, write yes for
should we continue?
So yes means
yes means online right now.
No means later on
I will record a video for that
and you can watch it later on.
So let's launch this poll.
Okay.
## [14:00]
So majority wants to continue.
Okay, nice.
So let's continue.
I think the people
who want it offline
can watch it later on
in the recording itself.
Let's go.
Nice to see.
Let's continue.
How we can solve this
in order n time.
Okay.
This is a very interesting concept.
Okay.
We will enjoy it really.
So let's copy this part.
I just need this.
## [14:30]
So let's return
all the salaries
for this existing array.
Right.
What we are saying is
1, 7 and 1, 7, 5.
Right.
So we have 1, 1, 7, 1, 7, 5.
We take some of them.
We take some of them
and then add it to our answer.
And then add it to our answer
at last.
Okay.
But can I do one more thing?
## [15:00]
Instead of adding it row-wise,
first add this row,
then add this row,
add this row,
add this row.
Can I go like this?
Instead of saying it,
can we do?
The answer is
plus 1 into 4
plus
1, 2, 3, 4, 5, 6.
7 is coming 6 times.
## [15:30]
Plus.
Then we have 5.
1, 2, 3, 4, 5, 6.
5 also appears 6 times.
Plus.
This 9 appears 4 times.
Plus this 9 appears 4 times.
Can we find some like this also?
We have 1.
Let's see how many times
1 appears in all these sub-arrays.
1 appears 4 times.
So we can do 1 into 4.
Let's see how many times
7 appears in any sub-array.
This 7,
this element appears
## [16:00]
1, 2, 3, 4, 5,
6 times in all these sub-arrays.
This 5 appears
6 times in all these sub-arrays.
This 9 appears
4 times in all these sub-arrays.
We can just do the sum
and find the answer.
This will be 4
plus 42
plus 30
plus 36.
So 46
plus
this will be
66
100 plus 12
1, 1, 2.
This will be 1, 2.
Does this make sense to everyone?
This can be 1 more
## [16:30]
if you're finding the answer?
Yes?
Right?
Okay.
Now,
let's take a generic idea.
So basically what I'm saying is
let's say we have
any sub-array like this.
Let's say we have
array A of 0,
A of 1,
A of 2,
A of 3,
A of 4.
A of n minus 1.
Okay?
So can you tell me
what we're saying is
to find the answer
for a generic array.
So answer will be
A of 0
## [17:00]
into number of
sub-arrays it appears in.
Into number of sub-arrays
in which A of 0 appears.
Plus
A of 1
into number of sub-arrays
in which
A1 appears.
Plus
A2 into
number of sub-arrays
in which A2 appears.
And so on.
So if we just find out
this element
this element
how many sub-arrays
will come in?
We just need to
multiply this A of 0
with that
to figure out
its contribution
in the answer.
A1
how many sub-arrays
## [17:30]
will come in?
Multiply that
with A1
that will be the
contribution of this A1.
Is this concept
making sense to everyone?
Like in this problem
this 1 appears
in 4 sub-arrays
1 into 4
this 7 appears
in 6 sub-arrays
7 into 6
this 5 appears
in 6 sub-arrays
so 5 into 6
9 appears
in 4 sub-arrays
1, 2, 3, 4
so 9 into 4.
I think
if we somehow
just figure out
this value
here 4
6
6
and 4
I think we have solved
the problem
if we just figure out
these values
then we have solved
the problem
right
## [18:00]
yes
okay
now
guys without
let's say
creating the sub-arrays
can you tell me
in how many sub-arrays
in how many sub-arrays
will A0 appear
0, 1, 2, 3
so A0 will appear
in how many sub-arrays
can you tell me
4 sub-arrays
4 sub-arrays
if I ask you
in how many sub-arrays
will A of 1 appear
A of 1 appear
it will appear in 7
it will appear in
7, 5
7, 5, 9
it can also appear in
## [18:30]
1, 7
1, 7, 5
1, 7, 5, 9
so this 7
will appear in how many sub-arrays
it will appear in 6 sub-arrays
will appear in 6 sub-arrays
if I ask you
in how many sub-arrays
will A2 appear
first is this 5
then 5, 9
are these 2
the only sub-arrays
in which it can appear
no
we can have more
we can have 7, 5
we can have 7, 5, 9
that's it
or we have more
yes we have more
it can be 1, 7, 5
1, 7, 5, 9
in all these sub-arrays
this 5 will appear
again 6 sub-arrays
## [19:00]
6 sub-arrays
if I ask you
in how many sub-arrays
will A of 3 appear
it can be just this
this
this
and this
4 sub-arrays
4 sub-arrays
this counting makes sense
let's try to generalize it
let's say we have
any A of i
let's say we had
a bigger array
1, 2, 3, 4, 5, 6, 7, 8
now we want to find out
in how many sub-arrays
will this 4 appear
will this 4 appear
so we know
a sub-array has a starting point
a sub-array has a starting point
## [19:30]
it also has an ending point
so if we want
that this element 4
must be present
in the sub-array
can you tell me
where our sub-array can end
it can end here
so the sub-array can end
at this spot
for itself
it can end here
it can end here also
it can end here also
it can end here also
now if we want
this 4 must be included
where our sub-array can start
sub-array can start
it can start from this 4
it can start from this 3
it can start from this 2
it can start from this 1
yes can the sub-array
## [20:00]
start from this 5
can this 5 be a starting point
yes or no
no
it cannot be a starting point
because we want this 4
must be included
now can we say
we can start from
any of these points
and we can end at
any of these points
choose one starting point
choose the starting point
and choose one ending point
and choose one ending point
from here
so we have 4 starting points
1, 2, 3, 4
and we have
1, 2, 3, 4, 5 ending points
where there will be
## [20:30]
how many options
there will be
20 such sub-arrays
that is 4 into 5
in which
this 4 will be presented
one can be
this 1 to 4
that we choose
this starting point
and this ending point
or we can choose
this starting this ending
this starting this ending
starting ending
this one this ending
now we can choose
this starting point
and this as the ending point
or this ending point
or this ending point
we can choose this as the starting point
and any of these as the ending point
choose any
choose this starting point
and choose any of these as the ending point
basic maths
we have 4 options
## [21:00]
from where we can start
5 options from where we can end
so in rule there will be
20 sub-arrays in which
this 4 will be presented
this 4 will be presented
is this counting logic
somewhat makes sense to everyone
right
how we are saying
if we want to include this
that means
we have to start before it
either we can start here
here, here, or here
if we want this must be included
we should end after this only
we can end here
end here
here, here, or here
so 4 starting points
and these many ending points
in these many sub-arrays
this 4 will be included
will be included
yes
ok
so just saying
## [21:30]
logically here
formula will drive
formula will drive
but this logic makes sense
if we want to include 4
we should start before it
so we can either start from here
here, here, or here
if we want this must be included
we can end only after this
we can end here
here, here, here, or here
ok
so we have 4 starting points
we have 5 ending points
there will be 20 sub-arrays
there will be 20 sub-arrays
ok
if we have to generalize it
if we have to generalize it
let's write the formula for this
a of 0
a of 1
a of 2
a of 3
let's say any a of i is here
## [22:00]
a of i plus 1
till a of n minus 1
we want to see in how many sub-arrays
will a of i be present
a of i be present
ok
so if we have a of i
let's tell you how many starting options do we have
how many starting options do we have
we can start from 0
we can start from 1
2
3
kill this i
we can start from any of these points
we can start our sub-array from any of these points
and we can end our sub-array from any of these points
any of these points
## [22:30]
so we have to just find how many starting options do we have
and how many ending options do we have
and how many ending options do we have
whereas how many starting options are there
so these are i starting options
or i plus 1 starting options
these are i plus 1 starting options
i plus 1
because we are starting the counting from 0
not from 1
these are i starting points
i terms plus 1 terms
0 also
ok
how many ending options are there
how many ending options are there
so last term
minus first term plus 1
## [23:00]
you remember the formula
to count
how many terms are from l to r
you have to do
r minus l plus 1
so how many terms here
n minus 1
minus i
plus 1
this will be how much
these ones will get cancelled out
this will be n minus i ending options
n minus i ending options
that's it
ok
everyone understand this part
these many starting options
and these many ending options
how do i say n minus i
just apply this formula
that we have done
counting intervals problem
that will be r minus l plus 1
## [23:30]
so n minus 1
minus this i plus 1
yes
so now in how many sub-irays
this a of i will appear
that will be the starting options
into ending options
right
and once we have this
we just have to multiply this term
with a of i and add it to our answer
that's it
so now you have to tell me the code for this
the code is very very simple
so just iterate over the array
## [24:00]
like this
we say answer plus equal to
how many starting options are there
i plus 1 starting options
how many ending options
n minus i
into a of i
into a of i
in these many sub-irays
a of i will appear
so just add it to your answer
and just
print this answer
and we are done
this will give us
sum of all these sub-irays
just simple order n loop
time is order n
and space is order 1
space is order 1
space is order 1
space is order 1
is this idea clear to everyone?
## [24:30]
so can you see
from n cube
we optimize to n square
then we optimize to order n
with order 1 space
let's see if anyone has any doubts in this
yes
got it
just rewatch the recording once again
how we are finding the simple count
watch it tomorrow once again
you will be clear with that
okay
so i think let's keep it in here only
i'll just give a quick recap
what we have learnt today
so firstly we have started with
the tc
## [25:00]
time of the tb just revised the
things we have done in the previous class
yes
order n loop
order infinity
because it never stops
then log n loop
right
then these basic questions
then we discuss about
the importance of constraints
that if n is such big
then what will work
what will not work
that what is the maximum possible value of n
you put that into your tc
let's say it is n log n
so if this value
for 10 to power 7
comes out to be more than
this number
this limit
it will give a tl
if it is smaller
it will work
okay
## [25:30]
let's say for 100
everything will work
but for 10 to power 18
only log n and order 1 will work
none of them will work
none of them will work
because they will take more iterations
than this number
yes
then we discuss about the space complexity
so as we discussed it is not the total space consumed
it is the maximum space utilized at any point
so for this example we have maximum used 4 mb at a time
so space would be 4 mb not 12 mb
so 4 mb
this is an example also
this example me order n space is there
in this we have n into n space
in this
the tricky part
## [26:00]
we have only order n space
it is not order n square space
because well
because the array create
and as soon as the scope is finished
it gets destroyed
again n
destroy
this will be order of n at any time
at max
then we discussed about the prefix one part
right
if we have to solve any range
some query problem
okay
that means we have given an array
we have to find some of elements from l to r
okay
now brute force can be
we write a loop
for every query
but that is very unoptimal
that will lead to q into n time complexity
how we can improve that
instead of answering every query like this
first
we build a prefix summary
## [26:30]
by maintaining a running sum
sum equals 0 variable
we build a prefix summary
once we do this
p of i is defined like this
we can answer any query very efficiently
how
using the formula
this
that sum from l to r
will be p of r
if l is 0
will be equal to p of r minus p of l minus 1
if l is not 0
okay
derivation was very easy
p of r is this part
just expand it a little bigger
to show l and l minus 1 also
so we want this
this is p of l minus 1
this answer will be
the subtraction of these two terms
subtraction of these two terms
okay
then we discuss the variation of this
## [27:00]
so here we build prefix summary
by making a running sum variable
then we answer the queries
very efficiently
in constant time
so every query
only if
we focus only on one query
it is answered in constant time
that is
order one time
to convert to
convert one base to zero base
just do l minus minus and r minus minus
okay
that we have to remember this part
then we saw some variation on this
let's say we want to count vowels from l to r
so we know
vowels will contribute one in the answer
and constants will contribute zero in the answer
so if we just make this contribution array
and then apply the same concept of prefix sum
we can solve this also very efficiently
in n plus cube time
## [27:30]
okay
there are some more variations
which you can go through assignments
then discuss about subarrays
subarrays are continuous part of an array
we can denote it by l and r
right
where l is always less than equal to r
to print it it's very simple
you just write a loop
just write a loop over there
zero to n
l to n
here you will have a subarray from l to r
to print it just write a loop from l to r
and print it
this will be order of n cube
then we discussed sum of all subarrays
we can do that in n cube time
just find sum instead of printing it
just find sum and add it to your answer
this will again take n cube time
## [28:00]
how we can remove this loop
we can use a prefix sum here to find sum from l to r
this will become then order n square and space will be order n
because of prefix sum array
how we can further optimize this
doing the contribution technique
we want to find this sum
so we see 1
7
5
you can just see
in how many subarrays this will this 7 appear
in how many subarrays will this 5 appear and so on
that formula will come out to be
this
just see the starting options
look at the ending options
multiply them
in these many subarrays this A of 5 will appear
the contribution will be
## [28:30]
subarrays
into A of 5
just add it to the answer
and then take it
then take it
that's it
we have only one question left from the assignment
that is
based on sliding window
i will recommend that you get a try
we can discuss that in the next class
next week
next week guys
we will be starting with sets and maps
we will be doing sets and maps
okay
so we have a contest also
on 17th march
okay
so prepare for this contest
so what i will do is
sliding window is not that hard
i will recommend that you give it a try yourself
i will share the solution tomorrow
tomorrow is your solution for the sliding window problem
in the notes
## [29:00]
okay
and prepare for the contest
you will have these two topics in the contest
next we will do
set and maps
before we do set and maps
i would recommend that we learn about vectors
pairs
and some built-in functions
basically a little bit about STL
or if you are doing in Java or any other language you can learn collections
i will share the docs for C++
Java
Python
and JS
let me know if you need anything else in other language also
i will just share a doc for this
please make sure you come prepared with this
## [29:30]
because they will be used a little bit in this lecture as well
set maps will be covered in this
and we will solve a lot of interview problems in the next class
okay
i will take doubts for the last 3-4 minutes
and then we will call it out
thanks
thank you so much everyone
when we will do cadence
so cadence that is maximum savary sum
so that will be done in this interview problems
right
we will see a lot of lead world problems like rainwater trapping
this maximum savary sum
and there are some more problems
container, maximum water, something like that
so all of them will cover in the interview problem section
so not very
everything that is important will be covered for sure
okay
## [30:00]
so time will be 10-7 in the laptop
so Karan if you see here
laptop got time 10-56 here
that is correct
but
iPad me it shows 10-7
because whenever I connect it to the laptop
it just stays static only
it doesn't change this
okay
so till n-1
there are n terms not n-1
I should think it like this way
let's say if I write numbers from 1 to n
if I ask you
how many terms are there
these are n terms
these are n terms
what if I say
## [30:30]
make it 0
make it 1
make it 2
make it n-1
so we have just done a -1
so still there are n terms only
if this was one base indexing
if we just do a -1 on top of that
it will get converted to zero base indexing
number of terms will not change
only the index will change by one
it will become one lesser
that's it
okay
iPad app
I am using your free notes
I am using free notes for iPad
free notes
## [31:00]
okay
sir please give read code problems
what I have put a limit is
so if you guys solve
if at least hundred of you solve assignments
by this Sunday
I will share read code problems
then only I will share
okay
can you make an alternative sliding window
sir when you do not worry
so I will share the syllabus once again
so sliding window is kind of same as 2 pointers
okay
it is same as 2 pointers
today I just wanted to give you a little idea of sliding window
more depth will be covered in 2 pointers lecture
## [31:30]
so just given one question on sliding window
you can solve that without sliding window also
you can solve it with prefix also
okay
but don't worry
that will be covered as well
aren't we counting IF term twice
once in starting Savaris
what I will recommend is
okay
it will not count two times if you see here
what we are trying to find is
let's say we are on this Savaris
okay
now we will show you how many Savaris
we can say
if we want to include this 7 in the Savaris
we can either start from here
or we can start from here
## [32:00]
and we can end here
end here
or end here
so we have 2 starting options
we have 3 ending options
so this 7 will appear in 6 Savaris
how you can see
this term is two times
what will it be
that what will it be
1 Savaris count
0 to 1
0 to 2
0 to 2
0 to 3
we have to count Savaris
from 1 to 1 also
so ending 1 also be same
this Savaris
this Savaris
right
so it will appear in both
start options as well as
end options
okay
DP win
so let me see
sorry
## [32:30]
okay
so
this is
I have planned for this phase
we will do these topics
set maps
2 pointers
interval problems
binary search
bit manipulation
number 3 rate
this is phase 2 going on
then in the phase 3
we will do recursion
backtracking
linked list
stack queues
and binary details
in phase 4 we will do
key priority QPD
DP and graphs
ok
we will still be having
1 to 2 topics left after this
let's say we will have to try
and segmentaries
that we can cover towards
the end of August
they are optional to learn
but good to learn
ok
so you can think
based on the current plan
## [33:00]
we should be able to complete
everything by the end of August
or September 1st week
by this plan
ok
if we want to complete a little quicker
then I need to do some more classes
let's say we can do 2 classes per week
or we need to do some offline videos
we can discuss
when we reach that time
but I think the current pace
should be fine
to cover these topics
increase the pace
after this phase
but right now I think this phase
should
this phase should be fine
ok
alright
let's take 1 to last doubt
then we will call it off
sir will there be more class of sliding window
so
a class would be sufficient
## [33:30]
for sliding window
sliding window is same as 2 pointers only
so we will be covered there
do not worry
code forces
code forces
yes
good
yes
so what do I mean by 100
I mean
let's say go to
array techniques
or this time and space
hit it open
yes
so you can see the first problem
has been solved by
27 people right now
I want this number should be
at least 100
then only it makes sense
to share extra problems
right
so once this is done
for this array techniques
## [34:00]
and 100 number has been
achieved here
at last for the previous
week assignments
so if you have any backlogs left
please try to cover it
as soon as possible
otherwise
we will keep on
stacking it up
alright
I think with that
we can call it off
so guys please revise
and complete assignments
by next week
we will have a contest as well
bye bye
if you need any help
let me know on the call
alright bye everyone
goodnight
see you next week
## [34:30]
we'll see you next week
bye
## [35:00]
we'll see you next week
bye
## [35:30]
bye
## [36:00]
bye
## [36:30]
bye
## [37:00]
bye
## [37:30]
bye
## [38:00]
bye
## [38:30]
bye
## [39:00]
bye
## [39:30]
bye
## [40:00]
bye
## [40:30]
bye
## [41:00]
bye
bye
## [41:30]
bye
bye
