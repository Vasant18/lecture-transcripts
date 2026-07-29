# Week-11-DSA-Two Pointers-Sliding Window

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
Thank you.
## [01:30]
Hello, hello. Good morning, everyone. Can you guys hear me? Can you guys see me properly? Yes. Great. Great. Guys, is my screen visible to everyone? Can you guys see my screen without any lag? Yes. Great. Let's start with today's topic. Today we'll start with a new topic that is sliding window and two pointers. All right. Let's start.
Okay. Let's start with the question that we've already solved in the previous class. Let me turn off my discord. You might be getting some disturbance from there. Let's close it.
Okay. So, let's start. Okay. Yes, if I ask you that you are given an array, let's say we have an array like this. The array is 1, 7, minus 5, and 6, right? You have to print, you have to print, you have to print sum of every subarray separately. For example, the first subarray that we will have in this array would be this just 1, then we will have 1, 7, then we will have 1, 7, minus 5, and so on, right? So, first we will print, the first subarray has a sum of 1, then next subarray has a sum of 8, okay?
## [02:00]
Then next subarray has a sum of, how much is this sum, guys? This will be 8, minus 5 would be 3, then this sum would be 9, okay? Then the further subarrays would be just this 7, that has a sum of 7, then we have this 7, minus 5, that will be 2, then we will have 7, minus 5, and 6, this will be how much? This will be 2, plus 6, that is 8, okay? Then we will have just this minus 5, then minus 5, 6, this is 1, and then just this 6, okay?
## [02:30]
So, is the question that we have to print the sum of all subarrays separately, yes? Sum of subarrays separately, okay?
## [03:00]
So, if I ask you, guys, what will be the first solution that comes to your mind? How we can solve this problem?
Can everyone solve this in order of n cube time?
So, I will list it here like this. Let's write it sum like this, 7, then we have 2 here, then we have 8 here, minus 5, 1, and 6, okay?
So, if we have to find sum of every subarrays separately, we can do a n cube solution, right? So, we'll iterate over all these subarrays. How do we do that? We write a loop 1 for L, and then 1 loop for R, R starts from L, goes till N, and we do R plus plus, correct?
## [03:30]
And at this line, at this point, what we will say, our subarray has been decided, right? A subarray has been decided at that point, and we have to find sum.
So, the most simple approach can be that you can run a loop, you can create a sum variable equal to 0, and write a loop here, for I starting from L, I less than equal to R, I plus plus.
So, you can do sum plus equal to A of I, then you can print the sum here, okay? And once this gets completed, you can add a new line, you can add a new line, print, let's call it LN, this will print a new line, print a line, okay?
## [04:00]
So, I hope this makes sense to everyone, this n cube, everyone is familiar with this, right? How we can print sum of every subarray separately, in order to n cube time, yes?
Yes, how much sum this takes, how much space this takes, how much space this would take? This is order of 1, order of 1 space, right?
## [04:30]
Because we are not using any extra space apart from this input array, correct, okay?
Yes, is there any way to optimize this? Can we optimize this loop of sum?
Here, what we are doing, we are trying to find A of L, plus A of L, plus 1, till A of R, can we find this sum, efficiently?
Yes, if we replace this loop with a prefix sum, if we replace this loop with a prefix sum, let's do that.
## [05:00]
If we replace this loop with prefix sum, what we can say?
That if L is 0, then the sum would be prefix of R, otherwise if L is not 0, in that case,
the sum would be prefix of R minus prefix of L minus 1, and then we can print this sum, right?
Obviously, before this, before using prefix sum, we have to build this on top of this, yes, right?
So, as soon as we do this optimization, right, now the loop, this loop now has been converted
## [05:30]
to order 1 time, order 1 time, and that will optimize our time, that will optimize our time
to how much order of N, order of N square time, but because we used a prefix sum R, we used
a prefix sum R, that would increase space to how much, how much space will become?
It will become order N space because of the prefix sum R, because of the prefix sum R, okay, great.
Okay, guys, if I ask you, can you optimize on space?
Can we solve the same problem in order N square time, but in constant space?
## [06:00]
Can we optimize on space now?
Yes, correct.
So, this was the brute force solution, first of all, that was the N cube solution.
I will call it a brute force solution.
This was a little better solution, because we removed one loop, we made it N square from
N cube, right?
An even better solution can be, that we use the carry forward technique.
We use the carry forward technique.
## [06:30]
Let's learn, what do we mean by this carry forward technique?
Okay.
First, I will write the code, then I will explain, and I will explain, that how it is working.
So, in the brute force, in the N cube loop, what we were doing?
First, we were fixing the starting and the ending points of our subarray, the starting and
ending of our subarray, using this loop, two loops, right?
What we can do?
We can take this sum equal to 0 variable outside this loop here.
Yes.
We remove this loop from here.
At this point, we just add one line, sum plus equal to A of R, sum plus equal to A of R.
## [07:00]
This code will also do the same job first, the same job first.
Okay.
Let's see how this code will work.
Let's see how this code will work.
Okay.
I'll take an example.
So, we are starting from this.
Initially, L is here.
R is also here, right?
Here, we create a sum equal to 0 variable.
Perfect.
Sum is 0 right now.
Okay.
We enter this loop.
R is at this point.
What do we say?
Increase sum by A of R.
So, sum becomes 1.
## [07:30]
Sum becomes 1.
We print 1 here.
That means we have printed the sum of this subarray.
Perfect.
Okay.
1 has been printed.
Great.
Then, you do R++.
So, your R goes here.
R goes here.
Right?
Now, guys, the good thing is, we already have this sum.
We just need to add 7 to get the sum of the new subarray.
Right?
So, sum becomes 8 and we print 8.
We print 8.
Then, again, we do R++.
R++.
We increase our sum with A of R.
Sum becomes 3.
Sum becomes 3.
We print 3 here.
We have got the sum of this subarray as well.
## [08:00]
Now, if we have the sum of this subarray, we want to print some of the next subarray.
We just need to add 6 to that.
We just need to add 6 to that.
So, we will do R++.
We will add 6.
It becomes 9.
We print 9.
Great.
Now, R will go outside the loop.
Yes.
Now, we have covered all these subarrays which were starting from this point.
Now, next thing will be, L will start from here.
R will be here as well.
Again, we make R sum equal to C.
Sum equal to C.
Great.
Now, we increase sum with A of R.
Sum becomes 7.
Sum becomes 7.
We print 7.
Great.
## [08:30]
Then, we go here.
We increase it by minus 5.
Sum becomes 2.
We print 2.
Right.
So, it print the sum of this subarray.
Then, we move R point in here.
We just need to add 6.
Sum will become 8.
And, we print 8.
So, this covers the sum of this subarray as well.
Now, this is completed.
R++ will go outside the loop.
That means, we have covered all the subarrays starting from this point.
Now, let's do L++.
We start from here.
Sum is 0.
Right.
We add this to R sum.
It becomes minus 5.
We print minus 5.
Great.
Go to the next one.
## [09:00]
We have a sum.
This would be 1.
Just add 6 to that.
Sum becomes 1.
We print 1.
Done with this as well.
Let's move L at this point.
R at this point.
Sum is again 0.
We increase the sum with A of R.
That is 6.
Sum becomes 6.
We print 6.
We do R++.
We reach here.
We do L++.
We reach here.
Yes.
Is this idea,
making sense to everyone,
that how this code is also helping us to do the same task,
but in a more efficient way?
Yes or no?
Right?
Now, if I ask you,
## [09:30]
guys, how much time this code will take?
Now, we just have two loops here.
We just have two loops here, right?
So, this will be order of N square.
Yes?
And how much space?
How much space is being utilized?
It's just open space.
Because we are not using any external space.
We are not using any external space.
Yes?
So, compared to the previous techniques,
first one, the brute force one,
that was N cube.
Then we had this,
fixing some optimization.
That was order N square in time,
but order N in space.
Can we optimize on space as well?
Yes, we can do that.
How we can do that?
By using the carry forward technique,
using the carry forward technique.
## [10:00]
Guys, this technique can also help us
solve problems like print max
of every savary separately
or print of minimum
of every savary separately.
If instead of sum,
we have to find min or max.
Can you do that as well?
Can everyone do that as well?
Yes?
Swastik is saying not clear,
sir, please explain it again.
Swastik, which part is not clear?
Did you understand the question?
Have you attended previous classes?
Do you know about this one
and this one?
The first and second approaches?
Because if you know about them,
then only this will make sense.
Otherwise, this won't make any sense.
## [10:30]
Okay?
Okay.
I think that's a better solution
is order of N space.
Better of it?
Okay.
Yes, can we optimize it further?
Can we do this
any better than in N square time?
Is there any way to make this better?
No more, this second approach is not clear.
I think you have not read it
in the previous classes.
You should read it in that first.
Okay.
Rishabh is asking,
sir, can we do this in a better way?
Can we move it to order N time?
Is it possible to do in order N time?
The answer is no.
The answer is no.
Why the answer is no?
## [11:00]
Can we even say?
Why the answer is no?
Because we have to print answer
for every subarray.
We have to print answer
for every subarray, right?
So, how many subarrays will be there?
Yes, because there will be
N square subarrays, right?
And we have to print answer
for every subarray.
Separately.
So, this is the best we can do.
This is the best thing we can do.
In order N square and order 1 space.
Yes.
So, this is not sliding window.
This is carry forward technique.
I will explain what sliding window means.
This is the carry forward technique.
Okay.
That is used essentially
for these kind of subarray problems.
## [11:30]
Yes.
It is a better solution
as compared to the brute force
and this better one.
Okay.
Sure.
Now, let's solve the next set of problems.
Okay.
So, our today's topic is
sliding window and two fighters.
Sliding window and two fighters.
There are mainly four,
five kind of patterns
that we need to cover
in this topic.
First one
is the questions
which will
consist of
a window of fixed size.
Let's call it K.
Fixed size K.
## [12:00]
The second kind of problems
that are based on two pointers
is that we have to find
longest
subarrays
where a condition is given.
Where we have
a certain condition.
The next set of problems
is we have to count.
Instead of longest
we have to count
subarrays
where some condition is given.
Right.
And the last set of questions
is we have to find
the smallest
or we can shortest.
We have to find
the shortest
subarrays
where some condition
## [12:30]
is given to us.
Okay.
So,
we'll start
with each one of them
one by one
and we'll do
we'll analyze
what kind of problems
can be asked on this topic.
So, let's start
with the first one.
So, question is
maximum
subarrays sum
of
size k
of size equal to
k.
Okay.
Let's say
we have been given
an array like this.
The array is
1
7
minus 5
3
8
11
minus 6
and 2.
## [13:00]
Okay.
And k has been given
as 3.
K has been given
as 3.
Okay.
As the problem says
we are given an array.
Right.
And we have to consider
all its subarrays
of size 3.
So, what all subarrays
will be there
of size 3?
The first one will be
this subarray
of size 3.
Correct.
The next one will be
this 7
minus 5
3.
The next one will be
minus 5
3
8
Right.
Next would be
3
8
11
then 8
11
minus 6
then 11
minus 6
2.
Yes.
## [13:30]
So, we have to
iterate over all
these subarrays
and we have to tell
which of them
has the maximum sum.
What is the maximum sum
possible across all
these subarrays?
Okay.
Yes.
If we can look at
the first subarrays.
Okay.
What is the sum
for this subarray?
Sum is 8
minus 5
that is 3.
3.
Right.
Okay.
If we talk about
the next subarray
that is this one.
First one had 3.
Right.
So, how much sum
this has?
It has
7 plus 3 is 10
minus 5
that is 5.
Okay.
What is the next sum
that is possible?
## [14:00]
This one.
That is how much?
11 minus 5
that is 6.
Then this has sum
19 plus 3
22.
The next
subarray
will have sum
19 minus 6
13.
The next subarray
has sum
13 minus 6
that is 7.
Okay.
That are all
possible subarrays
of size equal to 3.
It's out of all this.
Which one is the best?
## [14:30]
Which one is the best?
Think this is the best
22.
Right.
So, we'll see
the answer.
Answer for this example
would be 22.
22.
Okay.
So,
is everyone clear
with the problem statement
that what we are asked to do?
We have been given an array
that we have to go into
all subarrays
of size 3
size k
and we have to choose
the best one among them.
We have to choose
the best one among them.
Yes.
28 carry out.
28 carry out the rush.
28 carry out the rush.
Have I missed something?
9, 8, 11.
## [15:00]
Where do we have 9 here?
It is 3.
It is 3.
It is 3, right?
It is fine now.
The best one would be
this is the value.
This one.
3, 8, 11.
We have to find the
best sum possible.
Okay.
Now,
yes,
can everyone
solve this problem
in order n squared time?
Can everyone
solve this in n squared time?
Yes.
What you can do
in n squared time?
What will you use?
## [15:30]
We have to explore
all subarrays of size k.
Yes.
Yes.
Can we use
the carry forward technique here?
Can we use
this technique here?
This technique
covers all the subarrays.
This technique
covers all the subarrays,
right?
Here we can just
have a check.
Now we don't want
to print it.
Can we just
have a small check here?
That if
the length
of this subarray
is k,
## [16:00]
right?
We can update
our answer
to max of
answer,
this sum.
Can we just
make this change
in the previous code?
What do you think?
Will this work?
Yes.
Is this
changing sense
to everyone?
That if
we just
make this change,
if we just
make this change,
that if length
is k,
then update
your answer.
You can have
answer in the
beginning.
You can set
your answer
## [16:30]
to negative
infinity in the
beginning.
Yes.
And this
technique should
work.
This technique
should work.
Yes.
I wish you
can do that
as well.
But still,
that will again
take order n
squared time.
All you can do
if length
is k,
you do this.
If length
has become
more than k,
you can break
also,
you can break
also.
But that
won't impact
the performance
a lot.
Still,
that will go
order of n squared
only.
There will still
be two loops
running inside.
Yes.
That will still
be order of n squared.
## [17:00]
Is this
solution created
everyone?
This k
will be given
in the input.
You will get
this k
in the input
itself.
Right?
So if I
have to write
it properly,
it will
be in a better
way.
You can
imagine
that will
write a
function.
Let's say
int
solve.
We'll
receive an
array here.
Length of
the array
n and
k side of
the sub
array.
That will
consider
right.
And then
we apply
this logic.
## [17:30]
How we can
find this
length?
I'm saying
length equal
to k.
How we can
find this
length
variable?
How we
can find
this
length
variable?
Yes,
perfect
Raj.
So if
we know
sub-array
starts from
L and
ends at
R.
Agar
yeh maara
sub-array
hain.
Uski length
kithini
hogi?
That would
be R
minus L
plus 1.
R
minus L
plus 1.
Everyone
remembers
this
from the
time
complexity
lecture?
Yes,
we've
done
this
already?
Yes.
You can
just say
length kithini
hogi
hain.
Just replace
this
with
list
up.
Okay?
I hope
this
makes sense
to
everyone.
If
we use
## [18:00]
extra space,
so space
would be
order of
1.
Great.
But guys,
if I tell
you,
the constraints
of this
problem say
that n
can go
till
10 to
power 6
and k
also can
go from
1 to
n.
These are
the constraints.
Do you
see n
square working
here?
Will n
square work
for these
constraints?
n square
chalega?
Nahin chalega?
Why not chalega?
## [18:30]
Because n
square means
n square
means in
the worst
case
this will
be 10 to
power 12.
Right?
It is way
more than
10 to
power 7.
Right?
This will
give you
a TLE.
Let's see
a better
way to
optimize it.
Let's see
a better
way to
optimize it.
I think
most of
you have
guessed it
already.
That way
I was
doing the
diagram.
You must
have guessed
it.
What
we will
do?
Okay.
Guys,
if we
talk about
the very
first window,
it is
this one.
Yes.
## [19:00]
First,
what we
can do?
We can
figure out
the sum
for the
very first
window.
Very
first
sub
array.
Yes.
Guys,
iska
sum
kitna
ayega?
What
will be
the sum
of
this
first
window?
Sum
would
be?
This
would
be
8
minus
5
3.
Sum
a
gya
here
to
3.
In the
beginning,
let's
also make
answer
also
equal to
the
same
value
that
is
3.
Let's
assume
this
is
the
best
possible
sub
array
till
now.
Now
we
have
to
go
to
the
next
sub
array.
So
we
have
to
go
to
the
next
one.
## [19:30]
window.
This
new
element
3
will
increase
the
sum.
This
gets
added
and
at
the
same
time
this
gets
removed.
Yes
or
no?
So
we
are
currently
here.
We
want
to
go
to
the
next
window.
So
what
happens
on
this
tip?
Can
we
say
this
element
got
removed
and
the
new
element
got
added.
right?
So
we
will
say
sum
minus
1
go
so
sum
at
the
same
time
3
add
to
3
plus
2
## [20:00]
5
so
sum
becomes
5
is
this
5
better
than
the
answer?
Yes
So
let's
update
the
answer
to
5
update
the
answer
to
5
perfect
currently
now
we
are
on
this
window
now
from
here
we
have
to
go
to
the
next
one
next
window
that
is
this
one
if
we
want
to
go
from
this
yellow
one
to
this
pink
one
right
what
will
change
this
element
will
be
added
right
and
this
element
will
be
removed
this
will
be
removed
right
so
we
can
say
5
plus
8
karoja
and
minus
7
karoja
so
essentially
you are
doing
a
plus
1
sum
## [20:30]
will
become
6
sum
will
become
6
is
it
better
than
the
answer
yes
update
your
answer
to
6
amazing
now
you are
on
this
window
right
now
if
you
want
to
the
next
window
which
is
this
one
3
8
11
what
we
will
say
this
minus
5
will
get
removed
at
the
same
time
what
will
happen
this
11
will
get
added
and
the
remaining
part
will
remain
exactly
the
same
exactly
the
same
so
we
do
plus
11
and
this
minus
5
gets
removed
so
minus
of
minus
5
## [21:00]
now
we
are
on
this
window
3811
now
when
we
want
to
go
to
the
next
one
what
we
will
say
this
element
should
get
removed
and
this
should
get
added
add
this
remove
this
so
we
do
minus
3
and
plus
of
this
minus
6
so
this
is
essentially
22
minus
9
equal
to
how much
13
equal
to
13
is
this
13
better
than
the answer
no
so
let's
keep
answer
as
## [21:30]
and
add
this
2
right
so
sum
minus
8
at
the
same
time
you
do
plus
2
sum
becomes
13
minus
6
that
will
be
7
sum
becomes
7
is
it
better
no
so
let's
keep
answer
as
it
is
and
now
the
process
is
completed
all
some
areas
have
been
covered
of
size
3
now
if
we
try
to
go
to
the
next
one
we
will
say
the
next
element
doesn't
exist
so
that
means
the
process
has
been
stopped
yes
is
## [22:00]
this
idea
that
how
we
are
transitioning
from
one
window
to
the
next
one
let's
say
on
this
one
right
where
we
will
see
to
go
to
the
next
window
we
will
add
this
element
and
remove
this
element
yes
wait
now
if
we
have
to
code
this
let's
see
how
we
can
code
this
right
where
is
the
first
step
the
first
step
is
to
build
the
answer
for
the
first
window
## [22:30]
okay
let's
wait
this
is
also
index
0
index
1
index
2
3
4
5
6
7
perfect
guys
the
very
first
window
will
start
from
which
point
very
first
window
will
start
from
which
point
it
will
start
from
0
it
will
start
from
0
right
and
will
end
at
which
index
will
end
at
index
will
it
be
k
or
will
it
be
k
minus
1
that
will
be
k
minus
1
right
so
## [23:00]
either
you
can
do
first
loop
you
can
say
for
i
equal
to
0
i
less
than
equal
to
k
minus
1
i
plus
plus
you
say
sum
plus
equal
to
a
of
i
so
where's
this
loop
this
loop
will
calculate
the
answer
for
the
very
first
window
the
right
so
this
essentially
calculates
the
sum
for
the
very
## [23:30]
first
window
perfect
now
next
step
is
at
this
point
what
we
have
said
that
has
been
equal
to
3
perfect
now
on
the
next
line
itself
we
create
an
answer
variable
that
is
initially
equal
to
this
sum
so
this
answer
becomes
3
right
now
from
here
we
have
to
figure
out
the
answers
for
the
remaining
windows
from
the
remaining
windows
right
okay
let's
say
we have
to
find
the
answer
for
this
window
now
we
have
to
find
answer
for
## [24:00]
this
window
now
okay
because
what
I
will
say
in
the
very
first
iteration
this
element
will
get
included
on
the
next
iteration
this
element
will
get
included
on
the
next
iteration
this
element
will
get
included
so
we
start
my
loop
from
k
itself
and
I
will
include
elements
one
by
one
by
one
now
we
build
the
answers
for
the
remaining
windows
I
will
say
calculate
the
answers
for
the
remaining
windows
right
## [24:30]
so
we
write
again
a
for
loop
now
this
for
loop
will
start
from
k
and
go
till
n
this
loop
will
start
from
k
and
go
till
n
okay
perfect
now
guys
currently
we
have
the
answer
for
this
window
right
and
our
i
is
now
here
what
we
will
say
this
element
will
get
included
so
we
can
say
sum
plus
equal
to
a
of
i
sum
plus
equal
to
a
of
i
so
this
element
got
included
this
element
got
included
right
but
it
contains
now
## [25:00]
all
these
values
all
these
values
guys
do
we
need to
remove
something
yes
we
need to
remove
this
one
we
have
to
remove
this
one
to
get
answer
for
this
window
if
this
is
i
what
will
be
the
index
of
this
value
yes
this
will
be
i
minus
k
perfect
so
we
include
a
of
i
and
we
remove
a
of
i
minus
k
as
## [25:30]
soon
as
we
write
these
two
lines
we
have
got
this
sum
for
the
next
window
now
sum
plus
3
and
we
do
minus
1
this
becomes
5
now
we
have
to
update
our
answer
so
can
we
just
write
we
want
to
find
the
maximum
one
so
we
can
write
answer
equal
to
max
of
answer
comma
this
sum
answer
comma
sum
## [26:00]
that's
it
and
at
the
end
we
can
print
our
answer
we
can
print
our
answer
at
the
end
yes
is
this
code
making sense
to
everyone
how
this
is
working
is
the
last
moment
is
working
i'll
do
a quick
drive
on
how
it
is
working
is
everyone
care
with
the
first
step
first
of
we
calculate
the
answer
for
update
our
answer
to
3
great
now
from
here
we
have
to
move
to
the
next
set
of
windows
right
next
set
of
savaries
okay
## [26:30]
now
what
we
will
say
our
index
i
starts
from
k
k
is
3
so
we
start
from
here
we
start
from
here
what
we
say
we
will
include
this
3
so
sum
increases
by
3
perfect
and
we
exclude
this
a
we
remove
this
we
add
this
then
i
reaches
here
now
we
have
to
include
this
element
sum
kya
garenghe
sum
me
you
## [27:00]
do
plus
8
and
remove
this
minus
7
so
agar
ye
i
here
this
will
be
i
minus
k
that
will
get
removed
now
you
will
have
sum
of
this
window
the
next
one
okay
then
you
will
try
to
include
this
11
plus
this
include
this
and
remove
this
you
will
get
the
sum
for
this
next
window
then
update
the
answer
great
then
you
do
i
plus
plus
you
reach
here
then
you
try
to
include
this
you
include
this
you
remove
this
you
get
the
answer
for
this
great
you
update
the
answer
then
you
go
here
you
include
this
you
## [27:30]
remove
this
you
include
i
you
remove
i
minus
k
you
check
with
the
answer
and
hence
you
reach
here
and
the
process
has
been
completed
it
has
been
completed
does
this
make
sense
to
everyone
how
this
code
is
working
yes
please
explain
range
of
last
two
I
hope
this
makes
sense
now
we
will
say
you
try
to
include
k
remove
this
then
you
include
this
you
include
this
you
say
include
this
remove
this
## [28:00]
and
that's
it
is
everyone
clear
with
this
approach
that
how
this
sliding
window
is
working
guys
don't
post
long
comments
yes
ok
guys
if I
ask
time
how much
time
this
code
is
taking
how
much
time
this
code
is
taking
now
we
have
two
loops
so
will
this
be
order
of
n
square
n
square
hold up
no
this
is
just
order
of
n
this
is
just
order
of
n
why
order
of
n
how
many
time
this
loop
will
run
order
## [28:30]
and
did
we
use
any
extra
space
here
did
we
use
any
extra
space
here
no
we
just
used
this
sum
variable
this
answer
variable
it
is
a
constant
space
solution
order
one
space
solution
yes
so
from
n
square
time
we
are
finally
able
to
optimize
it
to
order
n
isn't
that
amazing
guys
isn't
that
great
yes
right
okay
## [29:00]
so
now
if I
ask
you
have
to
solve
let's
say
any
question
first
you
build
the
answer
for
the
very
first
window
you
update
your
answer
with
that
then
you
have
to
start
sliding
include
this
one
remove
this
one
include
this
remove
this
include
this
remove
this
and
keep
putting
the
answer
that's
how
you
can
solve
any
sliding
window
problem
in
which
size
is
fixed
in
which
size
is
already
fixed
so
let's
solve
one
more
variation
on
this
let's
solve
one
more
variation
## [29:30]
of
this
is
this
time
instead
of
an
array
we
have
to
count
vowels
in
every
substring
in
every
substring
of
size
k
of
size
equal
to
k
ok
so
we
have
a
string
let's
say
string
is
a
c
e
d
g
e
f
i
k
ok
alright
and let's
say the
window
size
the
window
size
k
has
been
## [30:00]
given
as
4
has
been
given
as
4
ok
so
we
have
to
find
how
many
vowels
are
present
in
every
window
so
the
first
window
will be
of
size
4
this
is
the
first
window
right
guys
how
many
vowels
we
have
in
this
how
many
vowels
we
have
in
this
window
two
vowels
a
and
e
so
we
print
this
answer
2
great
then
we
go to
the
next
one
guys
how
many
vowels
are
present
in
the
next
one
window
this
one
just
one
great
then
how
many
in
the
next
one
from
this
c
to
g
again
## [30:30]
just
one
great
then
go to
the
next
one
it is
of
size
4
right
so
size
4
this
will
start
from
this
should
be
the
next
time
there
are
two
es
then
what
about
this
only
one
how
many
in
this
two
great
normally
in
the
last
one
we
have
e
and
i
we
have
two
we
have
two
so
we
have
to
print
the
count
of
## [31:00]
vowels
in
every
substring
of
size
k
of
size
k
is
the
problem
that
what
we
have
to
solve
yes
now
if
i
ask
you
how
can
you
solve
this
problem
what
will
you
use
can
you
look
at
a
string
or
an
array
given
and
we
have
to
consider
every
substring
or
subarray
of
size
k
that
is
given
to
us
so
this
can
be
a
sliding
window
problem
because
if
it
is
a
size
k
right
we
can
if
we
go
to
the
next
one
we
just
have
to
remove
one
element
and
add
one
remove
one
and
add
one
and
so
on
right
this
window
will
slide
great
## [31:30]
okay
yes
in the
previous
problem
we
were
maintaining
a
sum
variable
maintaining
a
sum
variable
now
in
this
problem
what
we
should
maintain
what
we
should
maintain
count
variable
the
count
of
what
the
count
of
hours
yes
so
let's
maintain
a
count
variable
that
will
maintain
the
count
of
hours
because
that
what
we
have
in
the
problem
statement
so
first
step
is
to
figure
out
the
answer
for
the
very
first
window
which
is
this
one
which
is
this
one
so
we
calculate
it
first
so
we
write
a
loop
starting
from
0
till
k
i
plus
## [32:00]
plus
we
create
one
count
equal
to
0
variable
okay
now
is
this
count
will
always
increase
will
this
count
increase
on
all
points
or
will
it
only
increase
on
vowels
this
will
increase
only
on
vowels
right
so
to
check
first
that
if
is
vowel
if
is
vowel
s
of
i
if
s
of
i
is
a
vowel
then
only
do
count
plus
plus
right
now
everyone
knows
how
we
can
write
a
function
that
checks
a
character
can
everyone
do
this
how
to
check
## [32:30]
a
character
is
a
vowel
or not
this
right
capital
A
E
I
O
U
depending
on
the
problem
statement
it
contains
both
lower
and
upper
or
it
just
contains
either
one
of
them
yes
kike
now
once
we
have
done
this
once
we
have
done
this
can
we
print
the
count
of
vowels
in the
very
first
window
so
this
part
of
code
what
will
do
it
will
count
and
print
the
very
first
count
so
ye
part
I
think
cover
this
part
has
been
covered
yes
now
we
have
to
slide
the
window
and
## [33:00]
find
the
answer
for
the
next
ones
how
we
have
considered
all
elements
till
this
k
minus
1
index
we
include
this
remove
this
kike
so
we
start
including
from
i
equal
to
k
we
keep
on
including
till
i
less
than
n
i
plus
plus
kike
ok
now
this
d
wants
to
get
included
in
the
window
next
space
kike
so
we
have
to
include
the
contribution
of
this
and
remove
the
contribution
of
a
will
## [33:30]
this
d
increase
the
count
no
so
before
while
i
am
including
this
i
have
to
check
if
is
wobble
then
we
should
do
count
plus
plus
count
less
close
now
i
will
get
included
and
i
minus
k
will
get
removed
i
minus
k
will
get
removed
so
guys
kya
ye
## [34:00]
a
wobble
hai
is
this
a
wobble
yes
it
is
a
wobble
right
so
that
means
jab
ye
window
se
bhaar
jaye
ga
when
it
will
go
out
of
the
window
we
should
decrease
our
count
we
should
decrease
our
count
right
so
we
should
check
ki
if
the
guy
we
want
to
exclude
if
is
wobble
s
of
i
minus
k
if
that
guy
is
a
wobble
that
means
we
should
decrease
the
count
we
should
decrease
the
count
and
hence
at
this
point
at
this
point
we
will
get
the
correct
value
or
the
updated
value
of
the
current
end
of
the
current
end
yes
and
at
this
point
we
can
just
## [34:30]
print
this
does
print
this
does
this
code
make
sense
to
everyone
again
the
same
setup
first
what
we
do
here
we
include
s
of
i
or
we
say
we
include
the
i-th
element
and
here
we
exclude
or
remove
i
minus
k-th
element
that
goes
out
of
the
window
out
of
the
window
yes
correct
so
the
core
idea
is
still
the
same
but
we
just
added
one
condition
## [35:00]
just
one
condition
right
again
guys
how
much
time
and
space
has
been
consumed
here
how
much
time
and
space
being
consumed
here
again
same
kind
of
loops
k
times
n
minus
k
times
so
this
will
be
order
of
n
time
and
order
of
one
space
yes
okay
so
we
can
say
this
problem
is
same
as
the
last
one
if
we
just
replace
this
a
with
one
b
with
zero
c
with
zero
e
## [35:30]
with
one
d
with
zero
g
with
zero
again
e
with
one
f
with
zero
i
with
one
and
k
with
right
same
problem
like
contribution
how much
every element
is
contributing
in the
answer
yes
you can
build a
contribution
array if
you want
but that's
not a
good
practice
right
because
if you
do
if
you
make
a
contribution
array
that
will
increase
your
space
to
order
of
n
but
we
can
do
the
same
thing
on
the
fly
like
this
into
the
same
thing
on
the
fly
like
this
and
solve
this
in
constant
space
solve
this
in
constant
space
while
the
constant
that
contribution
idea
is
just
for
your
mind
## [36:00]
this
will
contribute
one
this
will
contribute
zero
one
and
so
on
so
this
count
will
change
based
on
this
based
on
this
yes
so
let's
say we were
on this
window
right
we want
to include
this
i
element
so
count
change
not
because
of
this
but
windows
remove
yes
so
count
should
decrease
count
to
decrease
we'll
check
that
we'll
## [36:30]
remove
that
makes
sense
only
those
elements
will
change
your
answer
which
are
vowels
this
makes
sense
because
if
this
is
always
use
sliding
window
wherever
you
see
and
you
have
to
consider
all
sub
arrays
or
sub
string
of
a
fixed
size
that
## [37:00]
is
given
as
k
you
can
always
use
a
sliding
window
you
can
always
use
sliding
window
for
that
okay
all
right
now
let me
give you
a tricky
question
based on
this
are you
ready
for
this
let's
solve
a
hard
problem
on
this
yes
let's
solve
one
hard
problem
on
this
these
ones
were
easy
these
ones
were
easy
okay
now
I'll
see
how many
of you
remember
the
stuff
from
the
previous
classes
okay
count
how many
different
elements
count
distinct
elements
in every
## [37:30]
window
count
distinct
elements
count
distinct
elements
in
every
window
of
size
k
you
will
take
a set
set
would
be
interesting
because
it's a
very
common
mistake
set
let's
say
we
have
let's
say
1
2
1
3
## [38:00]
4
2
5
1
6
and
let's
say
k
is
given
as
4
k
is
given
as
4
okay
yes
in
the
very
first
window
how
many
distinct
elements
are
there
how
many
distinct
elements
are
there
3
we
have
1
2
and
3
we
have
3
different
elements
so
answer
will
be
3
for
this
okay
for
the
next
window
guys
what
is
the
answer
next
one
4
right
we
have
4
different
elements
here
so
4
again
## [38:30]
4
nice
then
next
again
4
we
have
4
different
elements
let's
change
it
let's
change
these
values
let's
make
it
5
let's
make
it
5
2
or
3
right
we
have
5
2
and
4
so
3
elements
what about
the last
one
the last
window
that we
have
here
we
have
2
different
elements
we
have
2
different
elements
right
## [39:00]
so
guys
we
have
to
print
this
output
we
have
to
print
this
output
okay
now
we
have
to
print
the
count
of
distinct
all
elements
for
every
window
so
when
you
hear
this
word
distinct
elements
what
comes
into
your
mind
that
is
a
set
set
right
you
insert
all
these
elements
in
a
set
let's
put
everyone
here
set
1
2
and
3
if
we
try
to
insert
this
one
again
this
will
be
ignored
very
nice
you
## [39:30]
will
say
include
4
and
you
say
remove
1
but
guys
is
this
the
answer
is
the
answer
3
or
is
the
answer
4
answer
is
4
right
but
3
because
we
were
using
a
set
set
we
have
skipped
inserting
this
because
set
can
only
contain
unique
elements
yes
so
set
what
can
you
use
instead
of
set
can
## [40:00]
we
use
maps
here
can
we
use
hash
maps
yes
let's
use
a
map
let's
make a
frequency
map
so
for
the
very
first
window
we
will
say
1
2
is
coming
once
3
is
coming
once
perfect
amazing
now
you
go
here
right
you
go
here
now
you
say
include
this
4
that
means
4
will
become
1
and
you
remove
this
1
only
once
right
so
count
of
1
will
become
1
now
we
will
say
how
## [40:30]
many
keys
are
there
in
the
map
we
have
4
keys
so
answer
is
4
amazing
now
from
here
to
the
next
window
this
one
now
what
will
you
say
include
this
2
so
count
of
2
will
become
2
at
the
same
time
remove
this
2
ok
you
do
frequency
minus
minus
again
we
have
4
elements
here
so
count
will
be
4
only
great
now
you
reach
here
now
you
reach
here
you
say
include
5
5
5
5
now
you
say
remove
## [41:00]
1
so
you
do
count
of
this
1
minus
minus
so
count
0
how many
elements
are there
in the
map
how many
keys
are there
in the
map
there
are
5
keys
but
is
our
answer
5
answer
is
4
answer
is
4
what
we
should
do
to
fix
this
when
someone's
frequency
became
0
we should
remove
this
as well
right
if
the
count
0
we should
remove
it
at
the
same
time
otherwise
we
will
get
some
extra
answer
some
## [41:30]
yes
then we
move here
when we
move here
include
this
5
remove
this
3
then
when you
include
5
the
count
of
5
will
become
so
go to
the
next
one
which
is
this
one
yes
we
say
include
this
5
so
count
of
5
will
become
2
and
remove
this
3
so
count
of
3
will
become
0
now
as
soon
as
this
count
become
0
we
have
to
## [42:00]
remove
this
key
from
the
map
now
you
have
3
keys
in
the
map
that
means
we
have
3
unique
elements
in
this
map
hence
the
previous
answer
4
now
you
go here
you
go to
this
window
you
include
this
you
enter
this
5
here
count
of
5
becomes
3
right
then
you
remove
this
4
here
so
count
of
4
will
become
0
as
soon
as
it
become
0
remove
remove
from
the
map
now
you
have
two
keys
in
the
map
hence
the
answer
will
be
2
hence
the
answer
will
be
2
yes
is
this
clear to
everyone
how
this
question
can
be
solved
as
## [42:30]
well
so
now
we
have
combined
two
concepts
we
have
combined
multiple
concepts
right
so
in
DSA
this
thing
is
very
crucial
that
you
cannot
skip
any
topic
and
we
are
going
in
a
perfect
order
so
make
sure
that
your
backlogs
are
clear
you
don't
create
any
necessary
backlogs
can
everyone
write
the
code
for
this
themselves
yes
again
same
code
you
will
build
the
very
first
window
then
you
include
this
remove
this
and
find
the
answer
## [43:00]
let's
move
to
the
next
set
of
problems
currently
we have
discussed
all
problems
in which
subarray
size
was
fixed
and
we
were
sliding
the
window
like
this
next
will
be
this
and
so
on
yes
right
now
let's
solve
the
next
set
of
problems
those
problems
mostly
start
with
this
kind
of
line
that
we
have
to
find
the
longest
find
longest
subarray
having
some
let's
say
## [43:30]
having
some
less
than
a
value
x
we
have
to
find
the
longest
subarray
having
some
less
than
x
and
guys
in
these
kind
of
problems
you
will
observe
that
is
quite
big
and
all
the
values
in
the
array
will
be
positive
very
crucial
point
to
remember
all
values
are
positive
all
values
are
positive
all
values
are
positive
let's
see
an
## [44:00]
example
let's
say
the
array
is
1
7
8
5
6
4
3
2
9
7
okay
and the
given value
of x
the given
value
of limit
or the
x
is
for
example
let's
take it
as
10
let's
take it
as
10
okay
can you
tell me
the
longest
subarray
that has
some
less
than
10
can
everyone
give it
a try
here's
the
longest
subarray
that
has
some
less
than
10
4
## [44:30]
3
2
okay
is
4
3
to
the
right
answer
everybody
think
it is
4
3
2
the
best
subarray
the
longest
subarray
we have
that has
some
less than
10
is
of
length
3
yes
so guys
what
we have to
print
here
we have
to say
the
answer
is
3
the
maximum
length
achievable
is
3
the
length
is
3
okay
okay
right
yes
can
everyone
## [45:00]
solve
this
problem
in order
n
square
time
can
everyone
use
the
first
technique
that
we discuss
this
today
itself
yes
or no
we can
again
bring
that
same
loop
same
loop
n
square
this
will
cover
some
of
all
these
subarrays
correct
you can
just
say
if
this
sum
is
less
than
x
we
## [45:30]
have
to
find
the
longest
subarray
we can
have
an
answer
variable
let's
call it
maximum
length
you can
say
maximum
length
is
equal
to
max
of
max
length
comma
the
current
length
of
the
subarray
what
will
be
the
current
length
of
the
subarray
that
will
be
yes
that
will
be
r
minus
l
plus
1
r
plus
l
plus
1
yes
can
everyone
do
this
time
would
be
order
of
n
square
space
## [46:00]
would
be
order
one
space
would
be
order
one
yes
great
but
n
square
as we
can
see
will
not
work
will
not
work
this
will
give
us
a
TLE
this
will
give
us
a
TLE
right
okay
so
we
need
a
better
way
or
a
more
efficient
way
to
solve
this
a
more
efficient
way
to
solve
this
let's
see
how
we
can
solve
this
enough
much
more
efficient
okay
right
so
what
we
will
do
here
is
let's
I'll
create
two
variables
first
of
all
okay
l
and
r
I'll
create
one
variable
l
and
one
variable
r
we
## [46:30]
start
our
journey
from
this
element
from
this
element
right
okay
guys
what
is
the
current
sum
what
is
the
sum
of
this
current
window
just
this
element
right
great
let's
try to
expand
this
window
let's
go
okay
guys
as soon
as we
expand
this
sum
get
now
we
just
add
7
to
this
sum
will
become
8
sum
becomes
8
perfect
let's
move
forward
let's
move
forward
as soon
as soon
as we
sum
will
become
60
sum
## [47:00]
will
become
60
right
okay
but
can
this
sum
be
more
than
this
10
can
we
take
this
sum
is
this
sum
valid
no
right
that
means
what
we
should
do
we
should
shrink
this
window
we
should
shrink
this
window
how
we
can
shrink
this
let's
start
removing
this
1
let's
remove
1
from
here
the
new
sum
will
be
minus
1
of
this
that
will
15
right
yes
can
we
take
this
15
sum
is
this
valid
no
it
is
not
valid
right
so
we
should
shift
this
## [47:30]
l
again
to
this
r
so
we
remove
this
7
sum
sum
8
yes
we
can
take
that
no
problem
great
let's
move
forward
we
reach
here
sum
becomes
13
sum
becomes
13
yes
can
we
take
sum
as
sum
more
than
this
10
no
what
we
should
do
shrink
the
window
shift
this
left
pointer
here
as
we
do
that
we
remove
this
8
from
the
sum
sum
becomes
5
sum
becomes
5
great
let's
try to
go to
the next
## [48:00]
window
let's try to expand
this
we reach here
sum
becomes
11
yes
can
our sum
be 11
can we
take that
no we
cannot
take that
so
remove
this
element
sum
becomes
6
again
6
great
expand
this
sum
becomes
10
yes
can
we
take
sum
as
10
let's
confirm
question
says
less
than
x
it
says
less
than
x
it
doesn't
say
less
than
equal
to
x
that
means
10
so
## [48:30]
we
should
move
this
l
forward
so
sum
again
becomes
4
now
it
is
valid
perfect
now
we
try
to
include
this
sum
become
7
yes
is
7
fine
can
we
take
7
yes
7
is
old
enough
let's
try
to
expand
it
further
then
we
reach
here
we
can
take
this
as
well
great
okay
then
we
reach
here
sum
becomes
18
can
we
take
18
no
we
can't
take
18
we
can't
take
18
so
what
we
should
do
we
## [49:00]
should
start
shrinking
this
window
one
by
one
start
removing
elements
from
the
left
one
by
one
so
we
remove
first
of
all
this
4
the
new
sum
becomes
14
great
yes
can
we
take
14
no
we
again
let's
shrink
this
window
so
sum
becomes
we
remove
this
3
from
our
sum
sum
becomes
11
sum
becomes
11
yes
can
we
take
a sum
of
11
no
we
can't
take
it
so
again
shrink
this
window
again
l
reaches
here
again
l
reaches
here
sum
becomes
9
we
can
take
9
not a
problem
but
here
great
## [49:30]
let's
move
forward
okay
when we
go
here
sum
becomes
16
sum
becomes
16
okay
can
we
have
a
sum
of
16
not
allowed
so
shrink
your
window
remove
9
sum
becomes
7
then
you
do
R++
and
you
will
get
out
of
the
array
so
this
will
help
you
explore
all
possible
windows
one
by
is
everyone
getting
a bit
of
idea
what
we
will
do
here
so
let's
## [50:00]
study
this
formally
let's
again
go
step
by step
right
so
RL
will
start
from
here
L
and R
both
will be
at
index
0
in
the
beginning
let's
say
L
is
at
index
0
right
then
this
R
at
every
step
will
move
forward
we
try
to
expand
our
window
at
every
step
so
we
will
write
a
for
loop
that
starts
from
0
go
still
then
we
will
say
our
sum
will
## [50:30]
be
increased
by
A
of
R
this
current
element
will
get
included
in
our
sum
we
include
this
right
as
we
have
seen
once
this
has
been
included
the
sum
may
increase
the
sum
may
increase
right
the
sum
can
become
greater
than
equal
to
X
this
window
let's
say
we
were
at
this
L
to
R
window
which
was
valid
right
when
we
go
to
R
plus
1
X
right
this
is
possible
this
window
would
## [51:00]
have
become
invalid
right
so
we
will
say
while
the
window
is
invalid
invalid
means
sum
would
have
become
greater
than
equal
to
X
you
remove
A
of
L
from
your
sum
and
do
L
plus
plus
right
when
you
reach
at
this
point
when
you
reach
at
this
point
that
surely
means
this
condition
is
now
false
then
only
you
have
come
here
that
means
sum
is
finally
less
than
X
now
we
can
do
whatever
comparison
is
required
we
can
do
whatever
comparison
is
required
right
here
we
have
to
find
the
longest
right
so
here
we
can
say
we
## [51:30]
can
maintain
a
max
length
variable
we
will
say
max
length
equal
to
maximum
of
max
length
the
current
length
of
window
the
current
length
will
be
r
minus
l
plus
1
r
minus
l
plus
1
right
do not
worry
if this
doesn't
make sense
do not
worry
I'll do
a quick
dry run
and this
will
absolutely
make
sense
here
step
pick
out
right
it's
very
easy
to
understand
I'll
go
step
by
step
I
will
make
this
example
even
better
as
you
guys
may
have
this
doubt
as
we
have
elements
## [52:00]
as
7
5
6
100
7
50
20
10
16
okay
yes
yes
I'm doing
that
only
I'm doing
that
only
let's
take
the
value
of
x
as
for
example
let's
take
it
30
let's
take
it
30
okay
yes
first of all
can you
tell me
the
longest
sub
array
in
this
array
which
has
a
sum
strictly
smaller
than
30
3
yes
what is
that
one
7
## [52:30]
5
6
yes
perfect
say
but
you
look
L
will
be
here
R
will
be
here
let's
make
sum
also
equal
to
0
the
answer
or
the
max
length
variable
is
also
0
is
also
0
we
increase
our
sum
with
a
of
r
sum
will
become
this
7
guys
is
this
sum
invalid
is
this
sum
invalid
it is
## [53:00]
valid
right
we can
take
a value
smaller
than
x
so
this
condition
is
false
this
condition
is
false
so
we
directly
come
here
we
update
our
max
length
variable
to
1
best
the
first
step
we
include
this
we
say
it
is
valid
answer
becomes
1
now
we
do
r
plus
plus
now
we
do
r
plus
plus
we
include
this
5
in
our
sum
sum
becomes
12
is
this
sum
valid
yes
it
is
valid
it
is
valid
right
so
## [53:30]
sum
is
12
is
it
more
than
30
it
is
it
is
valid
right
so
we
will
come
here
update
our
max
length
to
2
best
2
1
2
2
2
3
then
we
do
r
plus
plus
then
we
do
r
plus
plus
we
reach
here
now
sum
becomes
18
sum
becomes
18
guys
can we
have
this
18
sum
yes
it
is
less
than
x
so
we
can
take
it
again
this
loop
maintain
we
directly
come
here
length
becomes
3
length
becomes
3
okay
great
## [54:00]
now
we
reach
here
now
is
the
interesting
and
most
crucial
part
guys
when
we
do
this
sum
would
become
invalid
this
window
has
become
invalid
so
we
should
start
shrinking
this
window
we
should
start
removing
this
element
so
we
remove
this
7
from
here
sum
becomes
triple
1
now
we
are
on
this
window
now
is
this
sum
valid
can
## [54:30]
we
take
triple
1
can
we
have
triple
1
here
no
we
cannot
have
so
do
what
again
this
loop
is
running
remove
this
5
you
do
L
plus
plus
this
value
becomes
106
I'll
write
it
on
the
top
it
becomes
106
now
can
we
take
a
sum
of
106
no
we
cannot
take
we
cannot
take
so
again
we
are
in
this
loop
only
so
keep
on
shrinking
this
we
reach
here
sum
becomes
100
sum
becomes
100
can
we
take
can
we
take
a
sum
of
100
no
we
cannot
take
so
what
will
happen
this
## [55:00]
l
will
reach
here
condition
now
guys
you
can
see
l
is
here
r
is
here
what
does
that
mean
that
means
when
r
is
here
at
this
point
100
we
will
not
get
any
sub
array
which
can
have
some
less
than
30
that
means
we
cannot
have
any
sub
array
which
can
have
a
sum
of
less
than
30
can
you
tell
me
if
r
is
here
and
l
## [55:30]
is
here
what
will
be
the
value
of
r
minus
l
plus
1
what
will
be
this
value
this
will
come
out
to be
0
why
0
l
is
at
r
plus
1
right
so
r
minus
r
plus
1
plus
1
you
simplify
this
will
become
r
minus
r
minus
1
plus
1
so
r
cancel
right
this
length
becomes
0
so
this
will
not
put
any
impact
on
our
max
length
if
this
number
itself
was
bigger
than
## [56:00]
next
step
is
do
r
plus
plus
next
step
is
do
r
plus
plus
now
sum
will
become
7
can
we
have
a
sum
of
7
yes
sum
of
7
so
no need
to
shrink
here
this
loop
can
be
skipped
directly
come
here
the
max
length
is
3
already
the
current
length
is
1
skip
the update
and
it will
stay
3
only
let's
do
r
plus
plus
we
reach
here
we
reach
on
## [56:30]
can
we
have
such
a
big
sum
so
we
cannot
have
so
what
we
will
do
we
will
move
this
l
pointer
will
try
to
reduce
the
window
sum
will
become
50
is
this
50
valid
so
move
your
l
pointer
sum
becomes
0
and
you
come
out
of
the
loop
because
now
0
is
30
again
max
length
is
3
current
0
you
skip
the
update
now
you
reach
here
sum
becomes
20
I
## [57:00]
think
20
is
valid
so
no
need
to
shrink
the
window
just
come
here
max
length
is
3
current
length
is
1
so
3
remains
the
answer
then
we
go
here
okay
sum
becomes
30
sum
becomes
30
can
we
have
a sum
of
30
is
sum
of
30
valid
because
it
clearly
mentions
we
want
sum
less
than
x
sum
less
than
x
so
we
need
to
shrink
the
window
we
come
## [57:30]
out
of
this
loop
we
update
our
length
3
will
remain
the
answer
3
will
remain
the
answer
let's
go
here
sum
becomes
26
can
we
have
26
yes
we
can
have
not
a
problem
so
this
loop
will
not
run
we
will
update
3
will
still
be
the
winner
r
plus
plus
and
the
process
x
and
the
process
x
is
this
solution
making
sense
to
everyone
how
this
is
working
yes
## [58:00]
so
essentially
what we
are doing
is
at
every
step
we
are
including
we
are
including
a
of
r
the
rth
element
right
now
here
we
we
are
## [58:30]
seeing
window
invalid
if
this
window
is
invalid
shrink
that's
that's it
## [59:00]
that's it
and here
we
## [59:30]
Thank you.
## [60:00]
Thank you.
## [60:30]
Thank you.
## [61:00]
Thank you.
## [61:30]
At the end, we can print this answer.
At the end, we can print this answer.
This max length rate.
This max length rate.
Yes.
Great.
If I have to ask you, the time, how much time is being used here?
## [62:00]
Now, what is the time complexity guys here?
Is the time n square?
We have a loop running here.
We have a loop running here.
What do you think?
It is not n square guys.
It is order of n only.
And space is clearly order of one only.
Okay.
Okay.
I'll give you a better example.
So, that you will realize.
Okay.
Okay.
## [62:30]
I'll give you a better example.
So, that you will realize.
Okay.
Okay.
Let's see.
I'll give you a better example.
So, that you will realize.
Okay.
I'll give you a better example.
So, that you will realize.
Okay.
I'll give you a better example.
So, that you will realize.
Okay.
I'll give you a better example.
So, that you will realize.
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
I'll give you a better example.
So, that you will realize.
Okay.
Okay.
## [63:00]
yes so essentially what we are doing is at every step we are including we are including a of r the
rth element right we are seeing if this window is invalid shrink it shrink it yes shrink it
## [63:30]
that's it and here when you reach here when you reach here the window is now valid
window is now valid you update your answer you to the printing so whatever is required
okay okay at the end we can print this answer at the end we can print this this max length
yes great yes if i have to ask you the time how much time is being used here
now what is the time complexity is the time n square we have a loop running here
## [64:00]
we have a loop running here kya n square what do you think it is not n square guys it is order of n only
and space is clearly order of one only okay okay i'll give you a better example so that you will
and we have j equal to one while j is less than equal to n
## [64:30]
and then you do j plus plus i becomes two again j will go from one to n
how much time will be used in this loop what will be the time complexity for this loop
okay n square will this be n square n square q ho ga yeh
when i is one j is going from one to n
## [65:00]
n iterations happen okay then you do i plus plus i becomes two again j will go from one to n
again n times i becomes three again j will go from one to n again n iterations and so on when i will
become n again you will go from one to n again in iterations if you sum this up if you sum up this column
this will become order of n square this will become order of n square yes this n written n times this is
n square now is the interesting part that what has been happening in the solution is how the time
## [65:30]
will change if we move this j outside the loop abh isse kya ho ga think carefully now is this still order of n square
now will this will be order of n square now this will be order of n this will be order of n let's realize
why okay we have i we have j we have number of iterations when i is one j will go from one to n
## [66:00]
and iterations happened and iterations happened okay yes when i became two when i became two now when
you enter the loop abhi j ki value kitni hai is j still one or j has become n plus one j has become
n plus one right so kya abhi loop run karegi will this loop run no this will not turn this will not run
so j will not turn so there won't be any iteration happening because of this j but again we will do i plus
## [66:30]
this will not turn this will not turn right again zero iterations happened
if you add this column you will get n only
does this make sense to everyone
this r is always moving forward this l is always moving forward
this will be n plus n
## [67:00]
says that no sir didn't get it okay did you understand this example
the second example
okay do you know how this is n square kya pya pata ki why it is n square
you know this is n square right
## [67:30]
so here we moved this j on top of this
when i was one we came inside this loop this loop will run for n times one to n so n iterations happened in
in this case in this case we do i plus plus i becomes two now you again enter this loop
now tell me will this loop run again
what do you think will this loop run again
think carefully now j is not one j would have become n plus one right
## [68:00]
because i have not reset this again again now j is not one page so now i will move and times j will move and times same concept you can apply in two pointers same concept you can apply here yes
and we are not resetting it we are not resetting it so this would be
## [68:30]
clear to everyone is everyone here with this and how this code is working
Yes, I'm here.
## [69:00]
Yes, I'm here.
## [69:30]
So this loop in total will run n times.
This loop in total will run n times.
This loop in total will run n times.
This will be n plus n kind of solution.
This is not n square.
This will be n plus n.
Aritha says that no sir didn't get it.
Aritha, did you understand this example?
## [70:00]
The second example,
that the order n is why?
No, okay.
Do you know how this is n square?
Why it is n square?
You know this is n square, right?
We moved this j on top of this.
When i was 1,
we came inside this loop.
This loop will run for n times 1 to n.
So n iterations happened in this case.
## [70:30]
We do i plus plus,
i becomes 2.
Then you again enter this loop.
Now tell me, will this loop run again?
What do you think?
Will this loop run again?
Think carefully.
Now j is not 1.
j would have become n plus 1, right?
Because i have not reset this j again.
Ab j kahaan hooga?
j hooga n plus 1 pere.
So abhya loop run hini karegi.
Zero iterations happened.
## [71:00]
Does this make sense now?
Abhya loop run hini karegi.
This will be auto.
Yes?
So same concept se kya ho rahe?
i hamesha aage moog kar rahe.
j hamesha aage moog kar rahe.
In total, i will move n times.
j will move n times.
Same concept you can apply in two pointers.
Same concept you can apply here.
Yes?
l hamesha aage moog kar rahe.
And we are not resetting it.
l hamesha aage moog kar rahe.
And we are not resetting it.
So this would be n only.
This would be n only.
Clear to everyone?
Is everyone clear to this?
How this code is working?
Yes?
Amazing.
Right.
## [71:30]
So now we have seen the longest subarray problem.
Having sum less than x.
Okay?
Let's solve one more problem.
Little harder problem on this.
Again longest subarray kind of problem.
Now we have to find the longest subarray.
Containing.
Okay.
We have to find the longest subarray.
With no duplicates.
This question was asked to my friend.
In google.
That you have to find the longest subarray.
With no duplicates.
Let's see an example.
Let's give an array.
The array is one, two, three, four, five.
Then let's say we have three here.
We have six here.
We have four here.
We have ten here.
## [72:00]
We have one here.
Okay?
Yes.
Can you tell me.
The length of the longest subarray.
That has no duplicates.
That has no duplicates.
That has no duplicates.
Length five.
Anything else?
You have to find the longest subarray.
We have to find the longest subarray with no duplicates.
Let's see an example.
Let's give an array.
The array is one, two, three, four, five.
Then let's say we have three here.
We have six here.
We have four here.
We have ten here.
We have one here.
Okay.
Can you tell me.
The length of the longest subarray.
That has no duplicates.
That has no duplicates.
That has no duplicates.
Length five.
## [72:30]
Anything else?
Maybe we can take this also.
Length six.
Right?
This will be a better choice.
Length six.
Yes?
Okay.
Now, can we apply the same logic here as well.
Again, we have longest subarray kind of problem.
Let's see if we can apply two pointers or not.
Okay.
So, we will keep an L pointer here.
We will keep an R pointer here.
Okay.
So, again we will write the same kind of code.
L is at zero.
We will write a for loop.
## [73:00]
R starting from zero.
R less than N.
R plus plus.
Okay.
First step.
That we include this one.
Okay.
We have to check.
So, what can help us check.
That in the current window.
We have duplicates or not.
We can use a set.
We can use a map.
Yes.
In a set or map.
I will prefer using a map here.
Okay.
I will use directly a map here.
We will say.
Achcha.
One came insert one in the map.
One has appeared for the very first time.
Amazing.
Then you go here.
Then you include this two in the map.
Two has appeared for the very first time.
## [73:30]
Then you go here.
Include three in the map.
Three has appeared for the very first time.
Then you go here.
Include three in the map.
Three has appeared for the very first time.
Great.
Include four.
Include four in the map.
Include four in the map.
5.
One time later.
Great.
When you reach.
Add this three.
Now.
You will say.
The frequency of three has become two.
That means.
What we should do is.
We should try shrinking this window.
We should try shrinking this window.
We should try to reduce size of this window.
Right.
So we will remove this one from the window.
The frequency of one will become zero.
So we will remove this one from the map.
The frequency of one will become zero.
So we will remove this one from the map.
## [74:00]
Take care.
Badiya hai.
Guys.
Is this window valid now?
Is this window valid now?
Is this window valid now?
Is this window valid now?
Is this window valid now?
Is this window valid now?
No.
No.
No.
No.
It is not valid.
What is the issue?
What is the issue here?
Issue is.
This three is appearing multiple times.
That is not allowed.
Right.
So again we have to remove.
This two.
So frequency zero.
So remove from the map.
Remove from the map.
Then you reach here.
Okay.
Guys.
Now.
## [74:30]
Is the window valid?
Yeah.
Abhi window valid.
Nah.
Abhi valid nahi.
So let's again shrink it.
Let's again shrink it.
Amazing.
Count became one.
Count became one.
Hmm.
Guys.
Is this window valid now?
Abhi valid nahi.
Abhi valid nahi.
So let's again shrink it.
Let's again shrink it.
Amazing.
Count became one.
Count became one.
Hmm.
Guys.
Is this window valid not?
Abhi valid nahi.
Abhi valid nahi.
Abhi valid nahi.
Abhi valid nahi.
Abhi valid nahi.
Abhi valid nahi.
## [75:00]
Abhi valid nahi.
Abhi valid nahi.
Abhi valid nahi.
Abhi valid nahi.
Abhi valid nahi.
Abhi valid nahi.
Abhi valid nahi.
So let's again shrink it.
Let's again shrink it.
Abhi valid nahi.
No.
It is not valid.
But we should do.
We should remove this 4.
Is it valid now?
Abhi valid nahi.
Abhi valid nahi.
Yes.
Great.
Let's proceed further.
Let's expand this.
Okay.
Count of 10 is 1.
Perfect.
No problem.
Let's move forward.
We reach here.
Okay.
Count of 1 becomes 1.
## [75:30]
Again no problems.
Right.
R++.
The process is over.
It is over.
Okay.
This idea makes sense to everyone.
Why did we maintain a map here?
We have a map used here.
Just to check.
You can duplicate.
Right.
Yes.
Guys.
The first step would be.
To include.
A of r.
This time in the map.
Right.
Then we write a while loop.
While.
Window is invalid.
While window is invalid.
Jab tak kya karu.
Remove.
Remove.
Remove a of l.
## [76:00]
And do l plus plus.
Okay.
So jab tak window.
Valid.
You come out of this loop.
And update your answer.
And you update your answer.
Answer you say.
Answer becomes max of.
Answer comma.
R minus l plus 1.
R minus l plus 1.
Is this photo code making sense to everyone.
The same photo we have written.
It is the same idea.
We have just introduced map.
Because it was the requirement of the problem.
Because we have to check duplicates.
We have to check duplicates.
We have to check duplicates.
Is the idea.
The same thing we have written. It is the same idea. We have just introduced map because it was the requirement of the problem. Because we have to check duplicates. We have to check duplicates. Is the idea, the intuition behind sliding window two pointers making sense to everyone? How they can help us solve these kind of problems? Yes, window is invalid would be a function with a loop. Right? Correct. So in this case, how we say include A of R? You have to put A of R in the map. So you can say frequency of A of R plus plus.
## [76:30]
How we can remove it? You can say frequency of A of L minus minus. How do we check? Ye window valid hai hai nahi hai? Guys, what condition should come here in this problem? Kab tak window rahi ki invalid? Jab tak is right wale element ki frequency more than one hai. Right? For example, when L was here, right? R was able to reach this point? Yes. Okay. Ab when this, until when this window will be invalid?
## [77:00]
To be able to reach this point, we will be able to reach this point to the point to the point, and we will be able to reach this point.
And we will be able to reach this point to the point to the point, and we will be able to reach this point, and we will be able to reach this point to the point, and we will be able to reach this point.
So that's the point, I think it's going to be able to reach this point.
And we will be able to reach this point, and we will be able to reach this point.
## [77:30]
And we will be able to reach this point, and we will be able to reach this point, and we will be able to reach this point.
And we will be able to reach this point, and we will be able to reach this point.
And we will have to reach this point.
And we will be able to reach this point, and we will reach this point.
Thank you.
## [78:00]
Thank you.
## [78:30]
Thank you.
## [79:00]
Thank you.
## [79:30]
will be invalid.
Jab tak is three ka count more than one.
Right?
When the count of this three is more than one, then is the window invalid.
Right?
So condition will be here.
While the frequency of A of R is more than one, tab tak aap is ko aage shrink karte ro.
## [80:00]
You remove this one, you remove this two, you remove this three.
## [80:30]
Thank you.
## [81:00]
First step would be to include Jab tak is three ka count more than one.
Right?
When the count of this three is more than one, then is the window invalid.
Right?
So condition will be here.
While the frequency of A of R is more than one, tab tak aap is ko aage shrink karte ro.
You remove this one, you remove this two, you remove this three.
## [81:30]
Now it is perfect.
Now it is perfect.
Is it clear to everyone?
Is it clear to everyone?
So this idea that you include, while it is invalid, you remove it and then compare the answer.
This template will remain same in every problem of longest saviary kind of signal.
Yes?
Right?
So we have covered the two concepts.
First one was easy.
Sliding window was easy.
This is the most crucial concept of the entire class.
Problems involving longest saviaries.
Okay?
I would want to cover two more patterns.
## [82:00]
I would want to cover two more patterns today.
Okay?
For that I will need 30 minutes.
Right?
So is everyone charged up?
Can I do 30 minutes more?
Yes?
I can give you a five minutes break.
I will have water.
You can have some water.
Let's take a break for five minutes and then we will complete the remaining stuff.
Right?
It is 1.47 right now.
We will meet again at 1.52 PM.
Right?
Okay?
So break till 1.52.
Let's complete the remaining part of the today.
In the remaining 30 minutes.
Sure.
Let's see you in five minutes.
## [82:30]
Let's complete the remaining part of the today.
Let's see you in five minutes.
Let's do it.
Let's complete the remaining part of the today.
Let's do it.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
## [83:00]
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
## [83:30]
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
## [84:00]
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
## [84:30]
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
## [85:00]
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
## [85:30]
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Let's see you in five minutes.
Alright, so welcome everyone.
Are you ready?
Shall we continue?
Let's go.
Now let's see the next set of problems.
## [86:00]
Let's say in case, let's say we have to count sub-arrays with no duplicates.
The same question, but a slight variation that we have to count.
Question is to count sub-arrays with no duplicates.
When the question changes from longest to count, what if I tell you we just have to change
one single line in our code?
I'll tell you the trick.
Before we do that, let's do a quick dry run on how we can do this.
## [86:30]
Okay?
Okay.
This array is quite big.
Let's get it smaller so that we can do proper dry run.
Okay.
As we say, we have to count sub-arrays with no duplicates.
Okay.
Let's say we start coming together.
Will this one be counted?
Yes.
Will this one to be counted?
Yes.
Will this one to be counted?
Yes.
Will this one to be counted?
Yes.
Will this one to three be counted?
Yes.
Yes.
Yes.
Yes.
We have counted five sub-arrays till now.
## [87:00]
But can we have this sub-array?
Can we have the entire array as a sub-array?
This will be valid?
Will this be valid?
No.
Because it has three two times.
We cannot have duplicates.
Okay?
So we'll see.
When we start from one.
When we start from one.
We will get one, two, three, four, five sub-arrays.
Five.
Okay.
Let's see.
We start from two.
We can just take this two, two, three, two, three, four, two, three, four, five.
We cannot take this three.
We cannot take this.
So we'll get one, two, three, four sub-arrays.
Okay?
When we start from three.
Again, we can take this three only.
This three, four, this three, four, five.
So three sub-arrays here.
## [87:30]
We start from four.
One sub-arrays.
Two sub-arrays.
That's it.
Let's see.
Even if we had one seven here.
Then also the things would have remained the same only.
Because we cannot go beyond this five.
Because three will be multiple times after that.
I mean, it is negative.
Okay?
When we start from five.
I've done something wrong.
My bad.
This should be.
When we started from three.
This three only.
This three, four, this three, four, five.
Okay?
When we start from four.
We can just take this four.
This four, five.
We can take four, five, three now.
Why?
Because this three is not in this window.
We can take this.
We can take this.
We can take this also.
So four sub-arrays here.
When we start from five, we'll get three sub-arrays.
## [88:00]
This five.
This three.
This.
this three is not in this window. We can take this. We can take this also. So four sub-irays.
When we start from five, we will get three sub-irays. This five, this three, this.
## [88:30]
you
## [89:00]
Okay, let's say we start counting together. Will this one be counted? Yes. Will this one to be counted? Yes. Will this one to three be counted? Yes. Yes. Yes. We have counted five sub-irays till now. But can we have this sub-irray? Can we have the entire array as a sub-irray? This will be valid? Will this be valid? No. Because it has three, two times. We cannot have duplicates. Okay? So we'll see. When we start from one, when we start from one, we will get one, two, three, four.
## [89:30]
Five sub-irays. Five. Okay? Let's see. We start from two. We can just take this two, two, three, two, three, four, two, three, four, five. We cannot take this three.
We cannot take this. So we'll get one, two, three, four sub-irays. Okay? When we start from three, again we can take this three only, this three, four, this three, four, five. So three sub-irays here.
We start from four, one sub-irays, two sub-irays, that's it. Let's say even if we had one, seven here, then also the things would have remained the same only. Because we cannot go
## [90:00]
beyond this five because three will include multiple times after that. I mean, it is negative. Okay?
When we start from five, I have done something wrong. Oh my God. This should be.
When we started from three, this three only, this three, four, this three, four, five. Okay?
When we start from four, we can just take this four, this four, five. We can take four, five, three now.
Why? Because this three is not in this window. We can take this. We can take this also. So four sub-irays here.
When we start from five, we'll get three sub-irays. This five, this three, please.
## [90:30]
When we start from three, we will get one, two sub-irays.
When we start from just this seven, we'll get only one sub-irays.
Right? So total count would be nine, three, twelve, plus four, sixteen, plus three, nineteen, twenty-one, twenty-two.
Okay? So the answer for this would be twenty-two.
Okay?
Is everyone clear with the problem statement?
Is everyone clear with the problem statement?
Yes?
Right?
So the count would be twenty-two.
Yes?
Can everyone do n-square for this?
## [91:00]
Can everyone write n-square for this?
Just duplicate aya.
You stop it.
Stop the loop from there.
Yes?
Can you do carry forward?
But the goal is to do this in order n-time.
Order n-me karna.
Twenty-three, you didn't count one other sub-irays.
Okay?
So I counted this one.
One, two, one, two, three, four, and five.
So five sub-irays, when we start from this one.
Okay?
When we start from two, I'll again quickly count this.
Two, three, four.
Right?
Four sub-irays.
One, two, three.
## [91:30]
Four, five, four, five, three, four, five, seven.
This will be like four, then three plus two plus one.
This will be nine, three, twelve, plus four, sixteen.
Sixteen plus six will be two.
Right?
Thick ya?
It's right to only, right?
So I hope it's fine.
Thick.
N-square, everyone can do.
But we are solving here for order n.
We have to solve it in order n time.
Okay.
Let's apply the same logic guys.
Let's apply the same logic.
Let's say L is here.
## [92:00]
R is here.
We create a map because we don't want any duplicates.
Either ham set use karin, ya ham map use karin.
If we can use set, refer that.
If we cannot use map.
Map will handle everything.
Thick ya?
We include one in the window.
One has appeared for the very first time.
Thick ya?
Okay.
Okay.
Guys, we are on this window.
Right?
So will this window be counted in the answer?
Can you count hona chahiye answer mein?
This one?
Yes.
So at this point, answer will become one, right?
That this small window is valid.
We should count it.
But yeah, let's move forward.
Then we go to this point.
## [92:30]
Thick ya?
2 has appeared for the very first time.
Guys, is this window valid?
Can you window valid hai?
Right?
It is valid.
Because call to clickage nahi hai.
Now guys, can you tell me, jab L yaha par hai, right?
R yaha par hai.
I can say, when my R is 2, when R is at this 2, we should count 2 sub-arrays.
We should count 2 sub-arrays.
What are those 2 sub-arrays?
Those 2 sub-arrays are just this 2 and this 1, 2.
Kay, ye point?
Ye point se lika rin?
We count this 2 as a sub-array and 1, 2 also.
## [93:00]
This part also.
Yes?
So answer is, at this point will become 3.
Will become 3.
Yes?
Then we expand our window.
We reach here.
Chik hai?
We got a 3.
So 3 has been for the very first time.
Amazing.
Okay.
Yes, is this window valid?
Is the current window from L to R valid?
Yes, it is valid.
Okay.
Yes, yaha par kitne sub-arrays count honen chahi hai?
How many sub-arrays we should count here?
Just 1, 2 or 3.
Kitne sub-arrays yaha par is 3 pend ho re ho re ho re ho.
3, right?
We should count just this 3, this 2, 3, this 1, 2, 3 also, right?
## [93:30]
We can say, agar L se R tak, hamaari window valid hai, that means,
isme har ek sub-array joh R phe end ho ga, ho valid ho ga.
Right?
So what do we will count?
We will say, achcha, count this 3.
3, count this 3, 2, count this 3, 2, 1 also.
Maybe I will move this a little bit here, so that we can see at the end every point clearly.
This sub-array and this sub-array also.
Great.
Let's move forward.
So answer is, we will add 3 to 1 answer, answer will become 6.
Answer will become 6.
Then we go ahead.
Okay.
## [94:00]
We will include this 4 in the map.
4 for the very first time, right?
Okay.
Guys, now how many sub-arrays will be counted ending at 4?
How many sub-arrays will be counted at this point?
We will count 4 more sub-arrays, right?
Ye 4, ye 3, 4, 2, 3, 4 and 1, 2, 3, 4.
Yes?
This 4, this 3, 4, this 2, 3, 4 and 1, 2, 3, 4.
Because if this window is valid, then it will be valid, it will be valid, it will be valid, it will be valid, it will be valid, it will be valid, it will be valid and it will be valid.
Cheek?
Answer will become 10 now.
Plus 4, we have done.
## [94:30]
Okay.
Now we are on this 5.
We are on this 5.
Great.
5 appeared for the very first time.
Guys, it's...
This window valid?
That means, that should also be counted like this.
## [95:00]
We will count 5 more sub-arrays.
Just 5, 4, 5, 3, 4, 5, 2, 3, 4, 5 and 1, 2, 3, 4, 5.
Yes?
Answer will become 15.
We have done a plus 5 here.
We have done a plus 5.
It is not a prefix sum.
It is not a prefix sum.
We reach here.
Now the interesting part comes.
Now the interesting part comes.
Okay?
Now 3 has appeared for the second time.
Guys, what we should do at this point?
We should move this L pointer forward.
## [95:30]
Move this L pointer forward, shrink the window, right?
So we move this forward, right?
Frequency of 1 becomes 0.
0 goes, it will be removed.
Then, guys, is this window valid?
Is the current window valid?
No, it is not valid.
Remove this 2.
It becomes 0.
Remove it.
Guys, is the current window valid?
Kya ye valid hai?
It is not valid.
So do what?
Remove 1 appearance of 3.
So count of 3 will become 1.
## [96:00]
Guys, is the current window valid?
Kya ye window valid hai?
Yes or no?
Yes, it is valid, right?
Yes, tell me.
So at this point,
how many more sub-arrays will be counted?
This 3 should be counted.
This 5, 3 and 4, 5, 3.
That's it.
Will we count this also?
No, we will not count this.
We will count this 3,
this 5, 3 and this 4, 5, 3.
Good.
So answer will become at this point.
## [96:30]
Thank you.
## [97:00]
Thank you.
## [97:30]
Thank you.
## [98:00]
Thank you.
## [98:30]
This is 5, 4, 5, 3, 4, 5, 2, 3, 4, 5 and 1, 2, 3, 4, 5.
Yes.
Answer will become 15.
We have done a plus 5.
We have done a plus 5.
It is not a perfect sum.
It is not a perfect sum.
We reach here.
Now, the interesting part comes.
Now, the interesting part comes.
## [99:00]
Now, 3 has appeared for the second time.
Guys, what we should do at this point?
We should move this L pointer forward.
Move this L pointer forward.
Shrink the window.
So, we move this forward.
Frequency of 1 becomes 0.
Is this window valid?
Is the current window valid?
No, it is not valid.
Remove this 2.
It becomes 0.
Remove it.
Guys, is the current window valid?
## [99:30]
Kya yeh valid hai?
It is not valid.
So, do what?
Remove 1 occurrence of 3.
So, count of 3 will become 1.
Guys, is the current window valid?
Kya yeh window valid hai?
Yes or no?
Yes, it is valid.
Right?
Yes, tell me.
So, at this point,
how many more sub-iris will be counted?
This 3 should be counted.
This 5, 3 and 4, 5, 3.
That's it.
Will we count this also?
No, we will not count this.
We will count this 3,
this 5, 3 and this 4, 5, 3.
Great.
## [100:00]
So, answer will become at this point.
## [100:30]
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
## [101:00]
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
## [101:30]
Thank you.
## [102:00]
7, 3, 7, 5, 3, 7, 4, 5, 3, 7.
So 22, 22.
R++ process is over and I think again we have got our answer.
Again we have got our answer.
Yes.
Gaurav said third part not understand after 15.
Okay, I will quickly explain again.
This last part.
Is everyone comfortable till 15?
## [102:30]
Is everyone fine till this point?
Yes.
Okay.
Great.
When we include the next element, count of 3 will become 2.
2.
The current window is not valid.
Why it is not valid?
Valid you nahi hai.
Because 3 is appearing multiple times.
Yes.
3 multiple times are.
So what we should do?
We should shrink the window so that the current window becomes valid.
Okay.
So how we shrink it from the left.
This happens.
Yes.
Now is it valid?
Kya abhiya valid hai?
## [103:00]
Abhiya valid nahi hai hai.
So kya gauru?
Shrink karu.
We reach there.
Kya abhiya valid hai?
Abhiya valid nahi hai.
Kya gauru?
Shrink karu.
Kya abhiya valid nahi gauru?
Now is it valid?
Yes.
Now it is valid.
So tell me.
At this point, how many more sub-arrays should be counted?
How many sub-arrays should be counted at this point?
3 sub-arrays.
Yes.
Only this 3.
This 5, 3.
And 4, 5, 3.
We will count these 3 sub-arrays.
## [103:30]
Make sense now?
So answer will get increased by 3.
Not by 6.
Yes.
That's the crucial part here.
Great.
Then we move to 7.
We include 7 here.
Now we will get 4 sub-arrays.
Answer becomes 22.
Answer becomes 22.
## [104:00]
3 multiple times.
So what we should do?
We should shrink the window so that the current window becomes valid.
Okay?
So how we shrink it?
From the left.
This happens.
Yes.
Now is it valid?
Now is it valid?
## [104:30]
Yes.
Now it is valid.
So tell me.
At this point, how many more sub-arrays should be counted?
How many sub-arrays should be counted at this point?
3 sub-arrays?
Yes.
Only this 3.
This 5, 3.
And 4, 5, 3.
We will count these 3 sub-arrays.
Make sense now?
So answer will get increased by 3.
## [105:00]
Not by 6.
Yes.
That's the crucial part here.
Great.
Then we move to 7.
We include 7 here.
Now we will get 4 sub-arrays.
Answer becomes 22.
Answer becomes 22.
Does this make sense now?
So idea is still very similar to the previous problem only.
Yes.
If I just copy the previous code.
L is at 0.
We will try to expand it every time.
Include A of R.
While window is invalid.
You remove or shrink the window.
After you reach here.
Once you reach out of this loop.
## [105:30]
That means now the window is valid.
Now it means the window is valid.
Window is valid, right?
So you should increase your answer here.
You should increase your answer here.
This answer will be increased.
By how many terms?
By how much value the answer will get increased?
Yes.
That will be the length of the current window.
That is R minus L plus 1.
Bas poor code mein itna hi change karna hai.
That's it.
Jo abhi length of current window hoki.
Ustaniya sahih answer maha increase ho dae ga.
We will consider all sub-arrays.
## [106:00]
Jo vaha per end ho dae tha.
This 3 ke lii ye mila tha.
Window will be right.
We will consider this 3.
5, 3 and 4, 5.
I have drawn this so that everyone has.
Crystal clarity ki kya hora her step for.
Yes.
Otherwise the logic is completed the same only.
If you just added this counter.
This somewhere even.
Easy hai.
This might look hard.
When you look at it for the very first time.
We count sub-arrays with no duplicates.
Kese karin hai.
But it is the same problem as the longest sub-arrays with no duplicates.
Bas yana par.
When you compare the maths.
You just replace this line with answer plus equal to r minus l plus 1.
## [106:30]
It's an easy direct.
It's an easy direct.
Yes.
Yes.
You need to solve it with pen and paper.
That is required.
Right?
So when the class is over.
You can revisit the recording.
And just quickly dry run away step.
Whatever you feel is not clear to you.
And if you still need that.
You can reach out to us on discord.
Okay.
Is everyone clear with this count-based problem?
Is everyone fine with this?
Yes.
So.
There is any problem that you solve.
With this longest sub-array.
If I just make it count.
It is the same problem.
Just change this line.
Just change this line.
## [107:00]
It's an easy change.
Garnas.
Thik hai?
Great.
Sure.
Let's solve the last pattern of problems.
Okay.
How this question also goes to this topic.
Sub-arrays.
Some divisible by k in which is negative also allowed.
Okay.
Rishabh.
I have already planned this question for the next class.
So next class.
I will quick update.
So this next class would be the interview problems.
Some more interview problems.
Right.
You remember the class in which we did mixed practice.
Right.
So we will pick selected problems from the previous 3-4 classes.
## [107:30]
Okay.
And we will solve them in the next class.
That is on Thursday.
Don't worry.
I have planned a few problems for that day.
Right.
So we will do that.
Right.
Let's stick to the focus.
Let's directly focus on the topic that we planned for today.
Okay.
We will do this on next class.
Okay.
This last pattern.
That would solve this.
What if.
What if let's say.
We are asked some shortest array based problems.
Let's say we want to find the shortest.
Sub-array.
Shortest sub-array.
With let's say sum.
## [108:00]
More than x.
Again the same constraints.
N is very big.
10 to the power of 6.
Values in the array.
Values in the array.
A of i.
Again they are positive.
Again they are positive.
Okay.
Because this technique will only make sense when the elements are positive.
If we can have both negative and positive.
Then these approaches won't work.
What will work in that case will discuss in the next class.
Okay.
Let's say the array is 1, 7, 8, 15, 7, 9, 15, 6 and 9.
## [108:30]
So the value of x is 20.
Value of x is 20.
Guys can be the smallest sub-array or the shortest sub-array that has sum more than 20.
More than 20.
Let's make it in one thing.
Let's make this 5.
Let's make this 5.
Let's make this 5 as well.
Now I have changed.
I have made it shortest.
I have made it more than.
Earlier we have solved longest and less than.
## [109:00]
Okay.
15, 9.
This one.
Is this one the shortest sub-array?
15, 5.
Nishant, we want greater than x.
Equal allowed nahi hai.
We want strictly more than x.
15, 6.
Yes.
This looks like a better answer, right?
Can we have a smaller incident, 2?
Or you can take this one also.
15, 9.
It is also fun.
## [109:30]
Right?
I think in this case, the answer will be 2.
The smallest or shortest sub-array with length.
With sum more than x can be 2.
It is short-ta ni ho-payega.
Correct.
Now the question is, how we can solve this?
How we can solve this?
Again, I hope everyone can do this in n-squared time.
You can do the carry-forward technique and you can solve it in n-squared time.
Yes.
Thik hai.
Up.
We have to solve this in something better.
Guys, can we use the same two-pointers technique here?
Let's see.
## [110:00]
Now, this time we want to find the shortest sub-array.
So, the concept will change a little bit.
Not a lot.
Thik hai.
Chalo.
Let's see.
Let's make a sum variable.
Okay.
In two pointers, what we do?
First, we create l equal to 0.
Then, we try to expand our window.
r starts from 0, r less than n, r plus plus.
Thik hai.
Okay.
We do sum plus equal to a of r.
Thik hai.
Nyaadha clear ho ga?
So, sum becomes 1.
Sum becomes 1.
Okay.
Thik hai.
## [110:30]
Guys, at this point, sum is 1.
At this point, sum is 1.
But, tell me.
Can we take this sub-array as our answer?
Can we take this sub-array as our answer?
Is it valid?
Is it valid?
No, it is not valid.
Because we want a sub-array which has sum more than 20.
So, guys, in this case, if the sub-array is invalid,
agar sub-array inner-ed hai,
toh will we shrink it?
Kya am shrink karengi?
Aar we should expand it.
Ami kya karna chayi hai?
We should expand it, right?
Abhi do valid ho ga ho.
Let's try to expand it.
## [111:00]
At this point, sum becomes 8.
Okay.
Guys, is this sub-array valid?
Kya hai sub-array valid hai?
It is not valid.
Because sum is still less than 20.
Okay.
So, what we should do at this step?
Again, increase it.
Again, expand it.
We expand it here.
Sum becomes,
sum becomes how much?
13.
Is this sub-array valid?
Not yet.
So, again, expand it.
Again, expand it.
Sum becomes 13 plus 15.
That is,
this will be how much?
28.
28, right?
## [111:30]
Because now,
the sum has become more than 20.
Right?
So, is this sub-array valid?
Kya hai sub-array valid hai?
It is valid, right?
So, this is the moment.
This is the moment.
We should increase our answer.
We should update our answer to 4.
The smallest sub-array till now.
The best one
has a length of 4.
Has a length of 4.
Which has sum more than 20.
Yes?
Guys, abhi sub-array valid hai.
Right?
## [112:00]
The smallest sub-array valid hai.
This is the moment.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
## [112:30]
The smallest sub-array valid hai.
## [113:00]
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
The smallest sub-array valid hai.
## [113:30]
So shall we update our answer also?
Answer should become 3.
We have got a better answer.
Right?
Great.
Okay.
It is valid.
So let's again try to shrink it.
Sum became 20.
Sum became 20.
Okay.
Now scan.
Is this sub-array valid?
Now is this sub-array valid with 20?
We wanted a sub-array more than 20.
We wanted a sub-array more than 20.
## [114:00]
Is this sub-array valid?
Is this sub-array valid?
Yes.
It is valid.
So what we should do?
First step.
Update the answer.
Answer.
Best 3.
So let's keep it 3 only.
Great.
Because it is valid.
We want to find the shortest one.
Let's try to shrink it.
Let's try to shrink it.
New sum became 20.
Now is this any more a valid sub-array?
No.
Sum 20.
We wanted more than 20.
So what we should do?
Expand it now.
Expand it now.
Sum will become 29.
Is this valid?
Yes.
Update the answer.
We'll remain a sub-array.
Yes.
We'll remain a sub-array valid with 20.
## [114:30]
So what we should do?
Expand it now.
Sum will become 29.
Is this valid?
Yes.
Update the answer.
Will remain 3 only.
It is valid.
Try to shrink it.
Try to shrink it.
Sum becomes 14.
No longer valid.
Expand it.
Sum became 29.
It is valid.
Yes, it is valid.
Update your answer.
Remain 3 only.
It is valid.
Try to shrink it.
Sum becomes 14.
No longer valid.
Expand it.
Sum became 29.
It is valid.
Yes, it is valid.
Update your answer.
Remain 3 only.
It is valid.
Try to shrink it.
## [115:00]
Sum became 24.
Is it valid?
Yes, it is valid.
It is valid.
Update answer to 2.
And because it is valid, again try to shrink it.
Try to shrink it.
Sum became 15.
No longer valid.
Try to expand it.
Sum became 21.
It is valid.
Amazing.
Update the answer.
2 only.
Valid it.
Try to shrink it.
You reach here.
Sum became 6.
No longer valid.
Expand it.
Sum became 15.
No longer valid.
Expand it.
Sum became 15.
## [115:30]
No longer valid.
Expand it.
And that ends the process.
The best answer we found is 2.
The best answer we found is 2.
The best answer we found is 2.
Okay?
Is this idea making sense to everyone?
Ki what has changed when we made it shortest sub-array?
Yes?
Okay.
So what we will say?
When we include this.
When we include this.
Now we will write a loop.
We will write a loop.
While window is valid.
While window is valid.
Try to shrink it.
But because window was valid.
Update your answer here.
We will say answer is equal to minimum of answer comma the current length.
## [116:00]
That will be r minus l plus 1.
And you remove a of l.
And do l plus plus 1.
That's it.
Only this part will change.
Now this answer condition has gone inside the loop.
And this while loop is stored while window is valid.
Right?
So that's how the code will change.
Or the concept will be a little bit modified.
When we are asked the shortest sub-array.
The shortest sub-array.
Yes sir.
## [116:30]
So it's kind of a greedy technique.
It is kind of a greedy technique.
Right?
So we can say.
Ki.
When let's say we are at this lr.
We want to make it smaller.
We know.
Ki aar ye valid hai.
Matab ye to answer leesakne hai bhaadi hai.
Let's try to reduce it.
One by one.
It is valid.
Great.
Update the answer.
Reduce it.
Valid hai?
Update the answer.
Okay.
To expand it.
And so on.
Yes.
Aarjus.
Don't worry.
We will discuss Rdk in the upcoming classes.
Do not worry.
Let's try to stick with the score of the class.
Krishna asked.
What is the question?
## [117:00]
Ask.
Shortest sub-array.
With highest sum.
Krishna will do that in the next class.
Already planned it.
Don't worry.
So quickly guys summarize.
What we have learnt today.
In 5 minutes.
There are mainly 4 patterns we have discussed.
4 or 5 patterns.
We started with the carry forward technique.
Does everyone remember the carry forward technique?
If we want to iterate over all these sub-arrays in n squared time we can use carry forward.
What was carry forward?
It was something like this.
R starts from L.
## [117:30]
R less than n.
R plus plus.
Okay.
Okay.
You maintain a sum variable at this point.
Here you do sum.
Plus equal to A of R.
And here you can print the sum.
Yes.
This was the carry forward technique.
That works in order n squared time.
And whatever problems we have discussed today.
Can be solved with carry forward easily.
But it is not the optimal approach.
And might give you TLE.
Might give you TLE.
Then we discussed 4 more techniques.
## [118:00]
First one was the sliding window.
Guys.
What about sliding window?
What about sliding window?
We are given an array.
And a size also.
We have an array.
Or we can have a string also.
Yes.
And a value K is given.
The size of the sub-array.
The idea is.
First of all, what do you do?
Build the answer for the first window.
Build the answer for the first window.
Build the answer for the first window.
How do you do that?
You write a loop.
Starting from 0 to k.
Let's say here you do sum plus equal to A of i.
Or better to write it in a generic form.
Let's say what we will do.
We will include A of i.
Or better to write it in a generic form.
Let's say what we will do.
We will include A of i.
We will write it in a generic form.
Let's say what we will do.
## [118:30]
We will include A of i.
We will write it in a generic form.
We will write it in a generic form.
Let's say what we will do.
Include A of i.
Include A of i.
Yes.
Then we set our answer to the first window.
Then we will try to transition between the windows like this.
One by one.
So we will say.
This element gets removed.
And this element gets added.
And so on.
How do we do that?
## [119:00]
We say.
A for loop starting from k.
Going till n.
I plus plus.
Here we include.
A of i.
A of i.
And guys.
What do we remove here?
What do we remove here?
Yes.
This will be.
A of i minus k.
I minus k.
Perfect.
And here what we do.
We update.
The answer.
Right?
Then you update the answer.
Whatever is required.
Great.
This was the sliding window.
Second pattern.
Then next was.
The longest sabare.
## [119:30]
Longest sabare.
Which this is like a very good idea.
That whenever you want to revise something.
No?
You can take a blank paper.
And keep on writing what you have learned.
These papers can help you retain this information for a longer period of time.
As well.
Yes?
Then.
Longest sabare.
How do we solve this?
We first all create.
L equal to zero.
Both of them.
L and R are at zero.
You include a of i.
You include a of i here.
Or a of r is a better word.
You include a of r here.
Then you say.
## [120:00]
While.
The window.
Is.
Invalid.
While the window is invalid.
You try to remove the elements.
Remove a of l.
And do l plus plus.
Then you reach here.
Now the window would have become valid.
You update the answer.
Whatever is required.
Yes?
Right?
If this was a count problem.
If this was a count problem.
What we have changed?
Is pure code mein kya change hooga?
Yes.
## [120:30]
Correct.
What will change?
We will just change this with.
Count plus equal to.
R minus l plus 1.
R minus l plus 1.
That's it.
Okay?
When it is the shortest sabare.
It is the shortest sabare.
Tab code gaya hooga?
Tab ki bhoot easy hai.
No need to memorize it.
But.
It's good to write it for revision.
Shortay sabare.
Uske liye.
We include A of R.
We will say while window is valid.
While window is valid.
Okay?
You update the answer.
Inside the loop.
And you try to shrink it.
That's it.
Plus.
Ittana hii change hai.
I hope.
Today's class was clear to everyone.
You learnt something new.
## [121:00]
That could be helpful in future interviews.
Yes?
I would request everyone.
To revise it properly.
And solve the assignments.
Given on.
Code forces.
And please also clear the backlogs.
Please clear the backlogs.
Because on thursday.
On thursday.
We will solve problems involving all concepts.
From prefix sum.
Prefect sum.
Contribution.
Right?
And in sets and math.
Right?
And today's class also.
Two pointers.
And sliding window.
Okay?
Thank you.
Thank you.
Thank you.
So basically.
Three classes.
Including today's class.
So please revise it.
And come prepared for the next class.
## [121:30]
Okay?
Next.
Our next to next week.
That is binary search.
Binary search.
We will do the advanced part as well.
I will upload the notes.
Don't worry.
I will share the notes in 5-10 minutes.
Don't worry.
Okay?
Yes, we will tag my Twitter as well.
Okay?
Yes, we will tag my Twitter as well.
Okay?
Okay?
Okay.
Okay.
So, let's go ahead.
Okay?
Okay.
Okay.
Okay.
Okay.
So, let's take Q and A for 5-10 minutes.
Then we will wrap up.
Okay.
So, let's take Q and A in next class.
Okay.
I don't know what is the context.
## [122:00]
What are you saying?
A question.
F of X is this.
Update.
Okay.
We can take this in the next class.
Okay.
All right.
Hmm.
You should have shared a code for sliding window.
Yeah.
This looks good.
This looks good.
Okay.
Okay.
So, let's take Q and A for 5-10 minutes.
Then we will wrap up.
Okay.
So, let's take Q and A for 5-10 minutes.
Then we will wrap up.
Okay.
So, let's take Q and A in next class.
Okay.
First approach.
I would prefer writing the second one only.
Because that is more easy to understand.
Because it can get a little difficult to explain why this is.
That is more intuitive.
So, I would prefer writing the second one only.
Because that is more easy to understand.
## [122:30]
Because it can get a little difficult to explain why this is.
That is more intuitive.
So, I would prefer writing that one.
Okay.
Okay.
Okay.
Okay.
I think I have taken the Q and A.
Vishal Singh I have forgot to share links of the code.
No.
No.
Vishal I have not forgotten.
Okay.
Guys.
Everyone try this link.
So, I will create a link with you.
I will listen to the chat for a minute.
Dsa.
Kirath.
Okay.
Guys.
Try opening this link.
I will share with everyone.
Okay.
So, I got a feedback key.
It is better that you put everything at a single place.
So, you can open this doc.
And you will find everything at a single place.
Okay.
Lead code problems for that.
You can see in quick links.
I will share this screen with you.
Right.
## [123:00]
So, you can see in quick links.
Right.
So, you can see in quick links.
You can see in quick links.
I will share this screen with you.
Right.
So, you can see in quick links.
So, you can see in quick links.
You can see in quick links.
You can see in quick links.
Okay.
So, you can see in quick links.
You can see in quick links.
You can see in quick links.
Okay.
Okay.
Okay.
Okay.
Okay.
So, you can see in quick links.
You will have additional problems.
Right.
You can open this.
You will find all the lead code.
I have already shared.
You can solve them.
But, please make sure.
## [123:30]
Before you start solving them.
You have already completed the assignments.
Okay.
I am again opening the chat for your questions.
I hope this doc helps everyone.
It has everything.
Notes and slides and content solutions as well.
So, this link would be I think useful.
The most crucial part is over.
The fundamentals are over.
We can have slight variation of them as well.
That will cover in the next class.
Don't worry.
Okay.
Please discuss previous context problems.
We could add quarter.
Oh, that would be too much to discuss right now.
Because that will take some time.
We will see if I get time in the coming weeks.
We can have a session on that as well.
But, for as of now, I am already packed up.
So, we will take it right now.
## [124:00]
Okay.
Okay.
All right.
All right.
All right.
All right.
Super 30 interview insights.
If you can share some with.
For super 30 interviews, you should be good with the projects.
Whatever tech stack you are using, you should be comfortable with that.
You should be having a deep knowledge in that.
Okay.
So, we just want to verify that you are using AI or you are building them yourself.
Even if you are using AI, you have the concept here or not.
That matters the most.
Okay.
And do not mention anything that you don't know already.
Will we be able to cover everything before August?
I think, this can go till September.
Because I want to take it in a good place so that everyone can understand this.
Yes.
Great.
Thank you so much everyone.
I will see you next week.
Please make sure to keep your hard work going on.
Thank you so much everyone.
I will see you next week.
Please make sure to keep your hard work going on.
## [124:30]
Thank you so much everyone.
Thank you so much everyone.
I will see you next week.
Please make sure to keep your hard work going on.
Thank you so much everyone.
Thank you so much everyone.
Thank you so much everyone.
Thank you so much everyone.
I will see you next week.
Please make sure to keep your hard work going on.
Because without that nothing is possible.
Right.
You attend the class but you don't solve it yourself.
It won't be helpful.
Thank you everyone.
Enjoy your weekend.
Bye bye.
See you next week.
## [125:00]
Bye bye.
## [125:30]
Bye bye.
## [126:00]
Thank you.
