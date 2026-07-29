# DSA 9 - Array Techniques

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
Thank you.
## [01:30]
Hello, hello, good evening everyone.
Are you properly audible and visible?
Yes, great.
Great to see you guys.
So, let me share my screen and we can discuss the plan for the upcoming classes.
Okay.
Okay.
Can you guys see my screen?
## [02:00]
Let's open this.
All right.
I hope everyone can see my screen.
Yes.
Okay.
Great.
So, guys, currently we are learning the DSA second module, right?
We have completed the first module that was in which we learned a language.
Now the actual DSA has started.
In the previous class, in the last week, we have discussed about time and space complexity.
## [02:30]
Today's focus would be on prefix, some sliding window and contribution technique.
Next week, we will have a contest.
So, if you little focus here, we have changed this to Tuesday, not to Wednesday.
Why we have done this?
So, you must have seen there is a super 30 contest on Wednesday next week.
So, we have pre-poned this contest to Tuesday.
This contest will be consisting of these topics and we will have this contest from at same time from 8 p.m. to 10 p.m.
## [03:00]
I hope you have the clear.
Then post that we will be learning about certain maps, then two pointers, then again a contest, some interview problems, binary search, then again a contest, bit manipulation, number theory, then again a contest.
So, this will be the plan of the second module that we are learning right now.
Does anyone has any questions around this?
## [03:30]
So, super 30 contest is kind of a surprise.
You can get any kind of questions there.
Okay.
Sure, I can give more questions but complete the already given ones first.
Sir, we will be covered things like maps.
Yes.
So, maps will be covered next week.
Maps will be covered next week.
Sets maps, right?
Vectors will be given as a homework.
So, I will share the notes with you that which you need to cover before the next class.
## [04:00]
All right.
So, if you already know a bit about prefix sum sliding window and contribution and want to solve assignments, so I have already added assignments in your group, so you can just open that.
So, you can go to your code forces group.
Open your groups from here, then go to this bootcamp 1.0.
So, I have added this array techniques assignment.
You can start solving it if you want.
## [04:30]
The rest of the people who do not have any idea about prefix sum sliding window and contribution, let's start with today's class.
So, let's begin with today's class.
Before we start with the prefix sums and all that, let's just quickly revise the things we have learned in the previous class.
Because in the last class, we have learned about the time complexity.
So, how do we find time complexity?
First step was to find number of iterations in terms of input size, that is n.
## [05:00]
You find it is n square, n into n plus 1 by 2, whatever the number of iterations are, just find that.
Once you have figured out number of iterations, next step is that you remove all the constants from them.
That you remove all the constants from them.
Next step is to remove all lower contribution terms, or we can say you just keep the highest contribution terms.
For example, if I say the number of iterations, the count of that has come out to be n square plus 3n plus 10.
## [05:30]
Let's make it 5n square.
So, guys, if I ask you the time complexity for this, what would that be?
What will be the time complexity for this expression?
This will be order of n.
Okay, let me again turn the chart on.
This will be order of n square.
This will be order of n square.
## [06:00]
Perfect.
We order of n square.
Achcha.
If the number of iterations would have been 11n cube plus 12n square plus 13n plus a very big number, 17,000.
So, guys, what will be the time complexity of this expression?
Which term we will keep at the end?
Yes, just order of n cube.
## [06:30]
Order of n cube.
Great.
Let's try to find the time complexity of some quotes.
Let's say if I give you a normal loop for i equal to 1, i less than equal to n, i plus plus.
And some basic work is being done here.
Guys, what will be the time complexity of this code?
Just this code.
This will be order of n.
## [07:00]
This will be order of n.
Yes, perfect.
This will be order of n.
Okay.
Let's see one more code.
Let's say we have for i equal to 1, i less than equal to n and i minus minus.
And some basic work is being done here.
It is given in the question that n is greater than zero.
n is greater than zero.
Guys, will this again be order n?
## [07:30]
What do you think?
What will happen here in this loop?
Is this order n?
Yes, this is order infinite.
This is an infinite loop.
This is an infinite loop.
This loop will never stop.
Hence, the time quantity for this will be order of infinite.
Okay.
Then next,
## [08:00]
we have for i equal to 1,
i less than equal to n,
i star equal to 2.
We are multiplying this i
with 2.
i star equal to 2.
And some basic work is being done here.
Guys, what will happen here?
Will this be order n?
## [08:30]
Or will it be something else?
This will be order of log n.
Yes, this will be order of log of n.
I hope everyone understands that why this will be log of n.
Because there will be log n iterations.
Why?
See how i will work.
First i is 1.
Then it will become 2.
Then 4.
Then 8.
Then 16.
Then 32.
Then 64.
And so on.
So, assume now if n was 64,
## [09:00]
the loop would have ran how many times?
1, 2, 3, 4, 5, 6, 7.
That is same as log of n.
That is same as log of n.
Perfect.
Let us look at some nested examples.
Let us say we have 4.
i equal to 1.
i less than equal to n.
i plus plus.
And then in this j loop,
we have j equal to 1.
j less than equal to i.
## [09:30]
j plus plus.
Okay.
And some basic work is being done here.
Guys, what will be the time complexity of this code?
What will be the time complexity of this code?
Let us see your answers.
This will be order of n squared.
Yes, this will be order of n squared.
So, how we find answers for the nested ones?
So, we see.
The outer loop consists of i.
i goes from 1 to n.
## [10:00]
So, 1, 2, 3, 4, till n.
Okay.
Okay.
When i was 1,
when i was 1,
how j behaves?
How j functions?
j will go from 1 to 1.
j will go from 1 to 1.
How many iterations happened in this case?
Just in the first case,
only one iteration happened.
Okay.
Then, when i became 2,
i became 2,
j will go from 1 to 2.
## [10:30]
1 to 2.
In this case,
2 iterations happened.
When i became 3,
j will go from 1 to 3.
3 iterations happened.
When i became 4,
j will go from 1 to 4.
4 iterations happened.
And so on.
When i became n,
j will go from 1 to n.
n iterations happened.
Now, to find the total answer,
to find the final answer,
just add the terms in the last column.
So, this will be 1 plus 2 plus 3 plus 4 up till n.
## [11:00]
Guys, what this summation was equal to?
This summation was equal to n into n plus 1 by 2.
Right?
So, this will be the number of iterations.
n into n plus 1 by 2.
If we simplify this,
this will become n square plus n divided by 2 like this.
Now, we have count of iterations.
Next step is to remove all constants.
Then, remove the lower terms.
That is n.
## [11:30]
We are left with only order of n square.
Answer will be order of n square.
I hope everyone remembers this stuff
that we have done in the previous class.
Yes.
Yes.
Great.
Now, the next thing we have to discuss
is the importance of constraints.
Importance of constraints.
Right?
So, whenever you open any code forces problem.
So, let me open a code forces problem.
Okay.
## [12:00]
So, let's say we have this array techniques problem.
Range sum query.
Okay.
So, if you will vary in almost every problem,
you will see,
you will be given like this.
Input first line consists of integer n
and the values n can take.
n can take 1.
It can go till 10 to the power 5.
Right?
It can go till 10 to the power 5.
So, guys, can you tell me
if I am thinking of idea
that is order of n square.
Will this work?
## [12:30]
Will an order n square algorithm work
when n can take 10 to the power 5 value?
Yes or no?
Will it work?
No.
It will not work.
Why it will not work?
Because we have discussed
ki,
at most,
we can have
10 to the power 7
to 10 to the power 8 iterations
in one second.
we have to remember
we have to remember
this word, right?
Ki in one second
we can have
at most
10 to the power 7
## [13:00]
to the power 8 iterations.
Thik hai?
Okay.
So, now if I tell you
my n was around
10 to the power 18.
Now, can you tell me
can order n algorithm
work here?
Can order n algorithm work
when n is
this big?
n is around
10 to the power 18.
Can an order n algorithm
work?
No.
It will not work.
It will not work.
Order n will not work.
Let me do one thing.
## [13:30]
Let's create a small table here.
Let's say we have
okay, let's say we have
order of n cube
order of n square
order of
n.
Let's also have
n log in
n log in
Let's have
## [14:00]
order of log n
also add
order of 1
I am writing
the most standard ones
that are used
very frequently
let's add root n also
let's somewhere
add root n also
let's make a space
for that as well
this is n log in
then n we have
let's add order
root n here
okay
guys
if n is 10 to power 18
can a n cube algorithm
## [14:30]
work
if n is 10 to power 18
can an n cube algorithm
work
no
it will not work
why this will not work
because if
n is 10 to power 18
in the worst case scenario
this will lead to
10 to power 18
cube
which is way more
than 10 to power 7
10 to power 8
this is bound
to give TLE
okay
will then n square
algorithm work here
n square work
again this will not work
## [15:00]
because it will become
10 to power 36
which is again way more
than 10 to power 8
10 to power 7
will not work
guys will n log n work
will n work
no
none of them will work
they all will get
TLE
guys will root n work
in this case
will root n work
in this case
no
root n will also
not work
because in the worst
case scenario
it will lead to
10 to power 9
again it is more than
n to power 7
10 to power 8
## [15:30]
so this will not work
okay
guys will n log n work
sorry will this
log n work
will log n work
in this case
what does it
yes
log n will work
log n will work
why log n will work
let's just calculate
how much value
will it take
let's say we have
log 10 to power 18
this is just around
okay this is like
base 10 it has found
## [16:00]
let's do log base 2
and this
so it is around 60
this value is just
around 60
which is way less than
10 to power 7
10 to power 8
so this will work
this is bound to work
this will work
okay
guys will order one work
will order one work
in this case
I think yes
order one should also work
so it
the number of iteration
doesn't depend upon
the input size
it is order one
so this is
this will work
for sure
this will work
for sure
## [16:30]
is everyone clear
with this first part
is everyone clear
with this first part
that how we are telling
clear
kaunsi work karegi
in kaunsi work
nahi karegi
part which part
is not clear
please tell about
root n
how happened
so root n
will not work
no
okay
so if in the worst case
## [17:00]
scenario
n can be
as big as
10 to power 18
so if it is
order of root n
that means
in the worst case
it will take
10 to power 18
ka root
that is
10 to power 9
this 10 to power 9
is more than the limit
it is more than the limit
hence this will not work
hence this will not work
right
this will not work
whereas
if you put
log
## [17:30]
10 to power 18
this is just around 60
which is way less than
this number
this limit
so this will work
so this will work
okay
let's discuss about the next one
that is
10 to power 9
guys if n is 10 to power 9
will n cube work
will n cube work
so in the worst case
it will take
10 to power 27 iterations
the cube of 10 to power 9
this will again not work
this will again
## [18:00]
not work
guys will n square work
10 to power 18
no it will not work
guys will n work
will order n work
for 10 to power 9
again this will not work
so if n doesn't work
can we say
n log n
will also not work
yes
okay
guys in this case
will root n work
will root n work
in this case
so 10 to power 9
ka root ketna ho ga
around 10 to power 4.5
which is less than this limit
## [18:30]
which is less than this limit
hence this should work
hence this should work
right
if root n works
i think the smaller values
will also work
the smaller values
will also work
right
does this make sense
to everyone
in this case
root n is working now
root n is also working
right
root
okay
then next we have
## [19:00]
10 to power 7
next we have
10 to power 7
guys will n cube work
or let me ask you
this way
out of all this
out of all this
which one will work
first
when n is 10 to power 7
which one will work
first
can n cube work
can n square work
can n log n work
can order n work
what do you think
let's go from this side
## [19:30]
will order 1 work
yes this will work
will log n work
yes it should work
for log n as well
will root n work here
yes if
root n works for 10 to power 9
it should work for 10 to power 7 also
with a smaller value
yes will order n work here
will order n work in this case
if n is 10 to power 7
what do you think
what do you think
yes this will work
this will work
## [20:00]
order n will also work
why
because n is 10 to power 7
and order n
will lead to 10 to power 7 iterations
in the worst case
which is around
close to limit only
so this will work
this will work
whereas if i say you n log n
will n log n work in this case
let's see
what will be n log n in this case
so you can do
10 to power 7
10 to power 7
into
## [20:30]
log 10 to power 7
so this value comes out to be
1 2 3 4 5 6 7 8
guys this value exceeds 10 to power 8
this value exceeds 10 to power 8
so can we say
this will also not work
this will also not work
because it exceeds the limit
it exceeds the limit
if n log n doesn't work
n square will also not
n cube will also not
## [21:00]
is this clear to everyone
that how we are finding
looking at the constraints
how we are realizing
kia kama karega
and kia kama nahi karega
yes
right
okay
yes for log most of the times
we will use base 2 only
base 2 only
okay
guys for 10 to power 5
will n cube work
will n cube work
## [21:30]
no n cube will not
because it will become
10 to power 15
so ye nahi chalega
guys will n square work
10 to power 10
will not work
will n log n work in this case
will n log n work in this case
let's check
let's calculate
so 10 to power 5
into log base 2
10 to power 5
so 1 2 3 4 5 6
it is around 10 to power 6
it is around 10 to power 6
which is less than the limit
## [22:00]
hence this should work
hence this should work
i think if n log n works
the smaller values will also work
the smaller values will also work
okay
guys what about when n is 10 to power 4
will n cube work in this case
will n cube work in this case
it will not work
why because it will become 10 to power 12
in the worst case scenario
10 to power 12 iterations will not work in 1 second
## [22:30]
hence it will give a daily
so this will not work
guys will n square work
will n square work in this case
what do you think
n square is will be around 10 to power 8
will be around 10 to power 8
which is close to the upper limit
upper limit
so here
we can say
the answer is maybe
it may or may not work
because it is very close to limit
very close to the number limit
so it depends on other factors also
## [23:00]
like
how
it depends on the constant factor also
or how complex our code is
so this may or may not work
this n square may or may not work
for 10 to power 4
okay
what about n log n
what about n log n
will n log n work in this case
when n is 10 to power 4
yes this will work
if n log n works for 10 to power 5
if n log n works for 10 to power 5
definitely this way work
## [23:30]
is this row clear to everyone
10 to power 4
yes
next is guys
10 to power 3
will n cube work in this case
will n cube work in this case
it will become
10 to power 9
10 to power 9
this will not work
this will not work
## [24:00]
guys will n square work here
will n square work here
now will this be a maybe
or will this be a yes
collector
this will be a maybe
or this will be a yes
this will be a yes
because in the worst case
it will be
10 to power 6
10 to power 6
in the worst case
so it will be a lesser for sure
if we compare with this limit
okay
if n square works
## [24:30]
i think the smaller ones
will also work
the smaller ones
will also work
great
okay
guys when n is
just 100
10 to power 2
now will n cube work
will order of n cube work in this case
yes
now n cube will also work
because it is now
10 to power 6
in the worst case
10 to power 6
in the worst case
the cube of this
this will work
## [25:00]
if n cube works
we can say the smaller values
will also work
the smaller values
will also work
now i hope
everyone realizes
the importance of constraints
here whenever you see
a code forces problem
by looking at this problem
let's say open
range sum query
i can clearly say
if n is around
10 to power 5
in the worst case
then i am pretty sure
n square will not work
## [25:30]
n square will definitely
not work in this case
right
because it will exceed
the limit of
10 to power 7
10 to power 8
it will become
10 to power 10
that will give
a time limit
exceed it
that will give
a time limit
exceed it
so i need
if n is 10 to power 5
so i need to solve it
under n log n
i need to solve it
under n log n
any of them will work
but n square
or anything above it
will not work
will not work
yes
## [26:00]
so these are some
common time complicities
that you will see
yes
and i hope
everyone now
realizes
ki how we can
let's say
how we can decide
ki iar is
in constraints ke liye
ye algorithm
work kare ge
nai kare ge
you just look at
the worst case
you put this value
in the
time complicity
and see
if it exceeds
this number
it will give
TLE
hence it will not work
if it is below
## [26:30]
than that
then it will
then it will
is this part
clear to everyone
shall we proceed
ahead
yes
right
okay
so
let's move to the next part
that is
space complexity
that is
space complexity
now it is
almost same as
the time complexity
you see there are
same steps
that you remove
## [27:00]
constants
that you remove
the lower
contribution terms
but instead of
number of
iterations
here what do we
find
we find the
maximum
space
utilized
at any point
at any point
okay
yes
so
I will give
you an example
for this
what do we
mean by this
let's say
we have a
graph
on the
x-axis
they are
plotted in
time
right
at time
equal to
0
time
equal to
1
time
## [27:30]
equal to
3
time
equal to
4
time
equal to
5
okay
and on
the y-axis
we have
the space
being used
the space
being used
let's say
here we are
using
1 mb
2 mb
3 mb
4 m
okay
let's say
time
equal to
0
no space
was being
used
at time
equal to
1
we are
using
let's say
amount
of
3
space
## [28:00]
at time
2
we are
using
let's say
just
2 space
at time
3
we are
using
let's say
only 1
space
time
4
we are
using
space
of
4
time
5
we are
using
a
space
of
2
so
the
graph
is
something
like
this
now
in this
case
what we
have to
find
can you
tell me
how much
maximum
space
was used
## [28:30]
how much
maximum
space
was used
in our
program
will it
be the
sum of
these
numbers
will it
be the
sum
let's
say
this
1
plus
2
plus
3
plus
5
sorry
this
is
3
plus
2
plus
1
plus
4
plus
2
will
this
be the
sum
or
will it
be the
maximum
value
or
let's
say
I'll
ask you
in
simpler
terms
now if
## [29:00]
I ask
you
let's
say
your
laptop
should
be able
to handle
this
code
right
so
should
it
have
let's
say
only
4
MB
the
minimum
limit
should
be
4
MB
or
it
should
be
1
sorry
my
bad
this
is
3
3
plus
2
plus
1
plus
4
plus
2
this
will
be
5
## [29:30]
plus
1
6
10
12
which
how much
storage
do you
require
in your
laptop
is it
12 MB
or it
is
4 MB
how much
would be
enough
4 MB
or 12 MB
4 MB
will be
enough
yes
4 MB
will be
enough
right
that's
why
we are
concerned
about
the
maximum
space
utilized
not
the
total
space
very
important
point
## [30:00]
to
remember
is
the
maximum
space
utilized
at
any
point
okay
so
in
your
laptop
if
you
want
to
store
let's
say
time
0
you
are
not
storing
any
file
at
time
when
you
were
storing
3
files
at
time
2
you
deleted
one
file
hence
only
one
file
is
there
only
two
files
are
there
you
added
3
more
files
now
you
had
4
files
to
delete
2
## [30:30]
files
now
you
have
2
files
left
so
if
you
see
you
just
needed
the
files
for
only
4
spots
you
just
needed
4
spots
not
12
spots
does
that
make
sense
to
everyone
yes
great
now
let's
look at
an
example
let's
look at
an
example
let's
see if
I
create
an
array
here
of
size
## [31:00]
n
and
then
write
a
loop
i
plus
plus
and
some
basic
work
is
being
done
here
as if
I
asked
you
the
time
complexity
of
this
code
what
would
be
the
time
complexity
of
this
code
time
order
of
n
yes
if
I
ask
you
about
the
space
complexity
## [31:30]
so
what
do
you
think
what
will
be
consuming
space
this
array
or
this
loop
which
thing
will
consume
space
I
think
this
array
will
consume
some
space
and
that
will
be
how
much
that
will
be
n
right
this
will
be
consuming
n
we
will
be
creating
n
integers
right
the
space
in
this
case
would
be
order
of
## [32:00]
n
as
well
because
of
this
because
of
this
does
this
make
sense
to
everyone
so
loops
will
contribute
to
time
complexity
and
arrays
will
contribute
to
space
complexity
will
contribute
to
space
complexity
let's
create a
2D
array
let's
say
we
have
a
2D
array
like
this
of
n
cross
m
dimension
then
we
have
a
loop
here
## [32:30]
let's
say
that
will
go
from
0
n
i
plus
plus
j
less
than
m
j
plus
plus
then
some
basic
work
is
being
done
here
okay
again
I'll
ask
you
about
the
time
and
space
complexity
of
this
code
is
how
much
time
will
be
consumed
in
this
code
how
much
time
will
be
consumed
here
n
into
m
## [33:00]
this
will
be
order
of
n
into
m
now
you
would
have
seen
I
have
not
said
it
n
square
I
have
said
n
into
m
right
because
this
is
m
we
have
two
variables
now
in
the
input
okay
and
guys
how
much
space
is
being
utilized
how
much
space
is
being
utilized
that
is
again
n
into
m
same
space
but
this
space
has
appeared
because
of
this
2D
array
right
this
will
be
order
of
n
## [33:30]
into
m
n
into
m
as
well
because
there
will
be
n
into
m
elements
n
into
m
elements
okay
now
let's
take
a
tricky
example
which
will
depict
this
case
which
will
depict
this
case
let's
say
I
do
for
i
equal
to
0
i
less
than
n
i
plus
plus
then
we
create
for
j
equal
to
0
j
less
than
m
j
plus
plus
we
## [34:00]
have
a
normal
loop
running
here
okay
guys
first of
all
can
you
tell
me
the
time
complexity
of
this
code
the
time
complexity
of
this
code
time
will
be
n
into
m
now
if I
talk
you
if I
ask
you
about
the
space
complexity
how much
space
is
consumed
here
will
it
be
order
of
n
square
or
will
it
be
order
of
n
collector
## [34:30]
how
much
space
will
be
consumed
here
yes
here
the
space
would
be
order
of
n
not
order
of
n
square
very
important
point
to
remember
the
question
is
why
so
let's
see
what
will
happen
initially
I
will
be
0
you
enter
the
loop
so
an
array
of
size
n
is
being
created
so
at
this
point
you
were
using
this
n
space
then
you
hit
this
bracket
as
soon
as
you
hit
this
bracket
whatever
variables
that
were
in
this
bracket
in
this
scope
## [35:00]
gets
destroyed
gets
destroyed
and
you
go
here
now
I
becomes
1
you
enter
this
loop
and
this
loop
runs
as
soon
as
you
encounter
this
bracket
the
scope
of
this
array
finishes
hence
it
is
again
removed
from
the
array
hence
it
is
again
removed
from
the
memory
from
the
memory
so
can
you
see
at
a
particular
instance
at
loop
at
an
iteration
only
one
array
is
alive
the
previous
one
already
they
are
dead
right
so
at
any
instance
can
## [35:30]
I
say
at
any
instance
when
i
was
1
i
was
2
i
was
3
till
n
at
i
equal
to
0
so
it
is
from
0
at
0
we
used
n
space
and
it
got
destroyed
at
1
again
we
used
n
space
again
it
got
destroyed
we
used
n
space
again
it
got
destroyed
n
space
got
destroyed
n
space
got
destroyed
now
can
you
see
at
a
particular
moment
you
only
use
order
of
n
space
order
of
is
this
late
everyone
that
why
this
space
used
here
is
order
of
n
and
not
order
of
n
square
here
## [36:00]
how
it
will
space
when
loop
will
end
it
will
auto
end
so
no
space
taken
how
will
it
space
when
loop
will
end
it
will
auto
end
no
space
taken
can
you
give
me
an
example
yes
so
this
memory
will
automatically
be
free
by
the
compiler
itself
so
whenever
the
scope
is
finished
it
will
be
gone
from
the
memory
that's
it
all right
I hope
everyone
understands
what is
time
and what
is
space
complicity
they are
very easy
not
very
difficult
and we
using
them
lot
of
times
in
almost
every
problem
## [36:30]
we
solve
right
so
this
topic
will
become
stronger
and
stronger
with
time
now
shall we
go ahead
to the
next
topic
let's
start
learning
about
the
next
things
yes
great
now
let's
start
with
a
very
interesting
problem
this
question
is
famously
known
as
the
range
sum
query
range
sum
query
so
this
question
says
that
we are
given
an array
okay
we have
an array
let's
say
the array
is
7
1
5
minus
## [37:00]
3
2
10
5
and
8
okay
let's
write
indices
so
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
and
7
we are
given
an
array
along
with
the
array
we are
given
some
queries
now
what are
queries
queries are
basically
some
questions
that
will
be
asked
upon
this
array
for
example
the
first
query
contains
the
query
will
contain
two
indices
1
l
and
1
r
so
once
you
will
get
1
l
value
and
## [37:30]
r
value
so
the
first
query
is
1
2
3
first
query
is
1
3
now
you
need
to
find
a
of
1
plus
a
of
2
plus
a
of
3
what
will
be
the
answer
for
this
query
a
of
1
is
1
a
of
2
is
5
6
plus
a
of
3
that
is
minus
3
so
6
minus
3
will
be
3
so
answer
will
be
3
in
this
case
the
next
query
is
from
0
to
4
so
we
need
to
find
a
of
0
plus
a
of
1
plus
## [38:00]
a
of
2
plus
a
of
3
plus
a
of
4
now
can
anyone
tell me
the
answer
for
this
query
what
will
be
the
answer
for
this
query
0
to
4
so
if
I
have
to
write
it
in
a
generic
way
we
need
to
find
a
of
l
plus
a
of
this
12
ok
let's
verify
so
8
plus
5
13
10
## [38:30]
plus
12
this
will
be
12
ok
guys
what
will
be
the
answer
for
5
to
6
we
want
to
basically
find
a
of
5
plus
a
of
6
plus
a
of
6
this
will
be
10
plus
5
that
is
15
that
is
15
everyone
is
here
with
a
problem
statement
that
we
have
an
array
then
we
will
get
some
this
that's
what
you
will
do
right
ok
so
if
you
write
the
code
for
this
so
## [39:00]
first
I
think
first
if
you
take
input
you
create
one
n
you
do
c
in
n
here
then
you
create
an
array
then
you
take
input
of
this
array
you
do
c
in
a
of
i
so
here
you
take
input
right
this
code
might
change
a bit
if
you
are
going
in
java
or
python
but
i
think
you
get
the
idea
you
take
input
of
n
and
the
array
once
the
input
part
is
done
once
you
have
this
input
on
the
next
line
you
## [39:30]
now
now
we
want
to
run
a
loop
that
will
run
for
q
number
of
times
so
we
can
write
for
i
equal
to
0
i
less
than
q
and
i
plus
plus
here
## [40:00]
we
take
input
we
create
one
l
and
r
we
do
c
in
l
c
in
r
right
now
input
is
done
now
how
do
we
find
answer
how
do
we
find
answer
for
this
just
write
a
loop
now
create
a
variable
let's
say
sum
equal
to
0
and
we
run
a
loop
here
for
j
equal
to
l
go
till
r
do
j
plus
plus
and
we
do
sum
plus
equal
to
a
of
j
and
then
you
print
this
somewhere
you
print
this
somewhere
## [40:30]
that's
it
I hope
everyone
understands
this part
of
code
is
everyone
clear
with
this
part
that
how
this
code
will
work
yes
now
guys
if I
ask
you
the
time
complexity
of
this
code
so
let's
see
how
we
find
that
so
here
we have
to
input
no
problem
return
array
no
problem
so
which
all
things
will
contribute
to
time
this
loop
will
contribute
this
will
do
n
iterations
n
## [41:00]
iterations
yes
then
the
outer
loop
will
run
q
number
of
times
q
number
of
times
okay
then
we
will
have
a
loop
that
runs
from
l
to
r
l
to
r
guys
can
you
tell
me
in
the
worst
case
scenario
in
the
worst
case
scenario
how
many
times
this
loop
can
run
only
this
inner
loop
in
the
worst
possible
case
how
many
times
this
loop
can
run
i think
in
the
worst
possible
case
my
l
can
be
0
and
r
can
be
n
minus
1
that
means
we
have
to
cover
the
entire
## [41:30]
array
in
the
worst
case
this
can
go
from
0
to
n
minus
1
that
is
n
times
hence
this
can
run
n
number
of
times
now
if
you
see
it
is
nested
into
this
query
so
for
first
query
it
runs
from
0
to
n
next
query
again
goes
from
0
to
n
next
query
again
goes
from
0
to
n
so
this
will
be
how
much
in
total
this
will
be
order
## [42:00]
is
everyone
clear
for
this
analysis
that
how
we
can
say
this
is
order
of
q
into
n
yes
or
no
yes
great
now
guys
what
if
i tell
you
in
the
given
problem
if
n
can
be
from
1
to
10
to
5
and
q
the
number
of
queries
can
also
be
from
1
to
10
to
5
now
can
you
tell
me
under
## [42:30]
these
constraints
under
the
situation
will
our
code
work
yes
this
will
give
a
TLE
why
this
will
give
a
TLE
because
q
can
be
maximum
10
to
power
5
n
can
be
maximum
10
to
power
5
in
the
worst
case
10
to
10
iterations
not
feasible
not
feasible
hence
this
will
give
a
TLE
will
give
TLE
so
we
need
to
think
of
some
other
idea
to
make
it
better
to
make
it
better
yes
now
here
comes
## [43:00]
the
let's
see
what
is
a
perfect
sum
or
cumulative
sum
array
so
i'll
just
copy
this
once
again
remove
all
the
elements
first
of
all
the
first
element
will
be
same
as
the
## [43:30]
first
element
of
the
given
array
so
it
is
7
itself
is
what
will
come
here
at
this
spot
the
sum
of
first
two
elements
that
is
8
what
will
come
at
this
spot
the
sum
of
first
three
elements
that
is
how
much
7
plus
1
8
plus
5
13
plus
13
is
what
will
come
here
at
this
spot
the
sum
of
first
four
elements
sum
of
first
four
elements
that
is
how
much
7
plus
1
plus
8
13
minus
3
that
will
be
10
10
is
what
will
come
at
this
spot
the
sum
## [44:00]
of
first
five
elements
like
this
okay
now
one way
is
that
you
calculate
it
again
and
again
like
this
7
plus
1
plus
5
minus
3
or
2
or
you
can
say
sum
of
first
five
elements
right
I
think
we
already
have
this
sum
at
this
point
so
can
we
not
just
do
10
plus
2
to get
our
answer
right
so
we
can
say
12
will
come
here
if
I
ask
you
what
will
come
at
this
spot
you
can
just
add
10
to
that
so
## [44:30]
this
will
be
22
what
will
come
here
27
what
will
come
here
35
35
so
first
of
all
everyone
clear
with
this
array
that
what
is
the
prefix
sum
array
so
write
it
in
a
generic
fashion
I
can
say
p
of
i
is
equal
to
the
sum
till
the
i-th
index
so
a
of
0
plus
a
of
1
plus
a
of
2
till
a
of
i
till
a
of
1
this
is
the
formula
for
prefix
sum
array
prefix
sum
array
okay
now
the
failure
is
## [45:00]
okay
great
then
now
the
problem
is
again
same
only
the
question
is
same
now
let's
say
we
are
being
asked
queries
let's
say
I
get
a
query
from
0
to
5
now
if
we
want
to
find
sum
of
these
numbers
from
0
to
5
yes
can
you
now
tell
me
the
sum
of
these
numbers
in
a
quick
fashion
can
you
tell
me
the
answer
for
this
without
running
a
loop
on
this
array
can
you
use
prefix
sum
array
here
tell
me
the
answer
yes
the
answer
will
be
p
## [45:30]
of
5
that
is
this
number
that
is
22
right
okay
if
I
ask
you
a
query
like
0
to
3
now
without
even
looking
at
this
array
can
you
tell
me
the
answer
from
here
yes
the
answer
will
be
this
10
sum
of
numbers
to
this
index
3
that
will
be
10
if
I
ask
you
the
query
from
0
to
7
now
can
you
tell
me
the
answer
without
doing
this
array
the
answer
will
be
this
35
right
so
basically
that
## [46:00]
means
that
if
in
our
query
L2R
if
L
is
0
if
L
is
0
then
we
directly
have
an
answer
from
the
prefix
array
yes
and
that
is
nothing
but
P
is
everyone
clear
till
this
point
that
in
the
queries
if
L
is
0
I
think
then
we
are
sorted
their
work
is
quickly
done
yes
okay
now
what
about
the
queries
when
L
is
not
0
when
L
is
not
0
let's
say
you
want
to
find
answer
from
2
to
6
that
## [46:30]
now
how
can
you
find
the
answer
using
prefix
summary
so
what
you
can
say
we
need
answer
from
2
to
6
what
if
I
do
P
6
will
be
this
entire
thing
this
entire
thing
in
from
this
P
6
can
I
subtract
this
part
and
I
will
get
this
answer
for
example
let's
say
you
want
to
find
answer
from
L
to
R
let's
check
if
this
works
let's
## [47:00]
you
want
to
find
answer
from
L
to
R
okay
but
if
you
do
P
of
R
will
give
you
what
will
give
you
sum
of
all
the
elements
at
this
point
yes
now
out
of
this
out
of
this
which
part
you
don't
want
you
don't
want
this
part
you
don't
want
this
part
that
part
is
from
0
to
L
minus
1
0
to
L
minus
1
yes
so
if
you
want to find its answer from 2 to 6, you can say the answer is P of 6. Answer is P of 6
## [47:30]
minus P of 1 minus P of 1. P of 6 is what? It is 27. P of 1 is 8. Hence the answer is
20. So it will be 19. Let's verify it also. So 5 minus 3 is 2. 2 plus 2 is 4. 4 plus 10
plus 5 is 19. So hence this works. Or I can prove it more formally as well. Let's say
we want to find A of L plus A of L plus 1 plus A of L plus 2. This is the query that we want
## [48:00]
to answer. So what we can say? To find this. So to make this in terms of prefix, we have
to add some terms here and then remove some terms here. Yes. So what I will add in subtract?
We can add A of 0 plus A of 1 till A of L minus 1. I will add this part. I will remove
this part as well. So that the answer remains the same. Minus A of 0 plus A of 1 plus A
## [48:30]
of 2 till A of L minus 1. So this thing, this thing will become P of R and this thing will
become P of L minus 2. Is this concept making sense to everyone that our prefix sum is helping
us to find the answers for other queries as well where L is not 0. Let's take one more
example. Let's say we wanted to find answer from 3 to 7. Then we can say the answer will
## [49:00]
be P of 2. Yes. So P of 7 is what? 35. P of 2 is what? 30. Then the answer will be 22.
So if we want to find the answer from L to R, we can say you can do P of R, but P of R
will consider this extra part. Let's remove that to get our answer. Is this clear to everyone?
Why P of 7 minus P of 2? Okay. Let me check. Once more. Okay. I will do it. I will repeat
## [49:30]
once more. So let's say you want to find answer from L to R, right? You want to find answer
from L to R like this, of this subarray L to R. You want to find A of L plus A of L plus
1 plus A of L plus 2 till A of R. Correct? Now we have to somehow use perfect sums to find
this answer quickly because if we run a loop over this array one by one, that will cause
a TLE, that will give a TLE, right? Okay. So we want to find the sum of this subarray
## [50:00]
from L to R using perfect sum. Yes. If you do P of R, if you write P of R, what does P
of R means? P of R means A of 0 plus A of 1 till A of R, till A of R, right? So if you
do P of R, that will give you the sum till this index R, sum till this index R, okay? But
we are only interested in finding sum from L to R, right? So it has given us some extra
part, some extra part that we don't want. So we should subtract something from it to
get our answer. Yes. So I just write it in a proper way. This is A of 0 plus A of 1 plus
## [50:30]
A of 2. It will somewhere have, let's say, A of L minus 1 plus A of L plus A of L plus
1 till A of R, right? This is P of R. Yes. Now, out of this thing, what we want? We want
this part. We want this part. We want this part, right? Guys, what is this red part? What
is this red part in terms of P? In terms of P? This is P of L minus 1. This is P of L minus
## [51:00]
1. And this sum we are trying to find. This is the answer we are trying to find. Yes.
So can we say, this is P of R only, this is P of R only. So if I just move this term
there, can I say, my answer is nothing but P of R minus P of L minus 1. So we wanted sum
from L to R. P of R will give us this full value. So we will subtract it. This part is
nothing but this part is P of R. This part is P of L minus 1. Now, does this make sense
## [51:30]
to everyone? Does this formula, its derivation makes sense to everyone? Yes. So now can we
just summarize that if we want to find sum from L to R, we want to find sum from L to R, the
answer is nothing, it can be, there can be two cases. First case, if L is 0 and when L
is not 0. Where is when L is 0? Then what is the answer? If L is 0, then what is the answer?
## [52:00]
Answer is P of R itself. Answer is P of R itself. When L is not 0, then what is the answer?
Answer is P of R minus P of L minus. P of L minus. Is this clear to everyone? The prefix sum
formula. Now, can you see? We can answer any query very easily without running a loop again
and again. Let's say once we have this prefix sum array with us, once we have this prefix
sum array with us, we can answer any query of the previous of that A of L plus L plus 1
## [52:30]
till A of R. We can find this sum of any sub array from L to R in constant time using prefix
sum array using prefix sum array. So if I go back to the previous code, let's see what all
changes we have to make. Let's see what all changes we have to make.
So this input part remains same. We take input of the first array, given array, right? Now,
here, before answering queries, yes, before answering queries, let's build a prefix sum array. We'll
## [53:00]
build a prefix sum array before answering queries. Here we'll write the code for building the prefix
sum array. Okay. Assuming the prefix sum array has been built, we'll write the code for that,
don't worry. Once the prefix sum array has been built, we will write a loop for taking input
of all the queries. We take L and R, right? Now, to find the answer for this query, we don't
need a loop. We don't need a loop. What we can say? We can just say, if L was equal to 0,
## [53:30]
then the answer is what? Then the answer is P of R. Yes? Otherwise, the answer is P of R minus P of L minus L.
Is this part great, everyone? Right now, how we're answering queries very, very fast, without running any loop here. Yes?
Now, the only challenge here left is to build the prefix sum array. To build the prefix sum array. Now, guys, how we can build the prefix sum array?
## [54:00]
If you carefully see, prefix sum is nothing but the running sum till this point, the running sum till this point. Yes?
The simplest way can be that you create a sum variable that is 0. Okay? Then, you are currently at this index 0. You are at this point.
So, you increase your sum by this 7. Sum by this 7. Sum becomes 7. You put 7 here. You put 7 here. Then you go to the next place.
## [54:30]
You increase sum by 1. Sum becomes 8. You put this sum here. Right? Then you go to the next one. 8 plus 5 will become 13. You include 5 into this sum.
This now becomes 13. This now becomes 13. Then you go to this place. You reduce sum by 3. It becomes 10.
You store sum at this place 10. Right? Is everyone able to understand this? That you maintain a sum variable and just keep storing it at this point.
So, let's say when you reach at this point, you will have sum of all these numbers. You store it here. When you reach here, you will have sum of all these numbers. Just store it here.
## [55:00]
So, very easy to code. Just create a prefix array first of all. Okay? Then you create a sum equal to 0 variable in the beginning. Then you write a loop over the array.
Over the array. You do sum plus equal to a of i. You update your sum and add p of i. You store this sum. You store this sum.
Is this creation part of prefix sum clear to everyone. That how we can create a prefix array also. Yes? Looks easy. Right? Okay?
## [55:30]
Yes. How much time this loop will take? Again n. Loop of n. Right? Okay? Now, let's see here. Then we have a loop of red q running here.
And inside this we don't have any loop. It is just some basic work. So, if you find now the overall time complexity guys, that will be how much?
This n plus n plus q. That is 2n plus q. Remove the constant, it will become n plus q.
## [56:00]
So, now if you see from n into q, we have optimized our solution till n plus q. Till n plus q.
And n plus q will get accepted here. This will work here. But n into q will not work and give us q.
Right? And q both are 10 to the power 5 in the worst case. If we add them, the sum is 2n into power 5, which is less than 10 to the power 7, 10 to the power 8.
And this will work. This will work. Now, because of this prefix summary, because of this prefix summary, we were able to optimize on time a lot. A lot.
## [56:30]
So, if I ask you, the space complexity of this code, the space complexity of this code, what would that be?
How much space is being consumed in this code? That will be order of n again? Order of n again? Yes.
Order of n. Order of n. Order of n. Why it is order of n? Which thing is causing it to be order of n?
We have two arrays here. One is this prefix summary and one is this input array.
So, in general, generally speaking, we do not consider this input array in the space complexity.
We can ignore this input array from the space complexity. So, if we just focus upon the arrays, except for the input, this will be order of n space.
## [57:00]
This will be order of n space because of the prefix summary. Whereas, in the previous solution, the brute force solution, right?
The time here was q into n. Time was q into n. But if I would have asked about you, if I asked about the space complexity, the space would have been order of one.
Not order of n. Why? Because, generally speaking, in most of the part, we do not consider this n input array in the space.
So, interview will focus on, I have to give you the array. So, I will not count that as a space.
## [57:30]
I want to see your idea, your algorithm, how much extra space it will use. So, have we used any extra space apart from this array? No.
So, talking about the space for the extra part, it is order of one. But, when we are using prefix sums, in that, the interviewer just gave us this array in the input.
Okay? This array, we have created ourselves to optimize the solution, to make it faster.
That is why this prefix sum array has now made the space to order of n, increase the space to order of n.
Is this part created to everyone? Is this part created to everyone? Yes.
## [58:00]
Okay. Great. Okay. Now, in almost any prefix sum problem, there are two phases.
First phase is that, you take input of the array, then you build a prefix sum array, and then you start answering queries, right?
You will never be doing it. You will take query and then build prefix sum.
That doesn't make sense, right? You build prefix sum first, and then answers, then answer all the queries very efficiently, very efficiently.
Now, whenever you see this kind of problem now, that given an array and some queries from L to R, and you have to find some A of L plus A of L plus 1 till A of R.
## [58:30]
Now, you should realize that this is a prefix sum pattern. This is a prefix sum pattern, right?
Because, if we write a loop, that will give a TLE. So, better way can be, we build a prefix sum array.
We build a prefix sum array. Once we have built that, then we can answer queries very efficiently, how we can find sum from L to R.
There are two formulas. It is equal to P of R itself. When L is 0, when L is not 0, then the answer will be P of R minus P of L minus 1.
## [59:00]
Yes. Now you can ask me, tell me one thing. What if I don't write this and just write this formula rightly?
Can you see a problem in this? If you do not write this case, L equals 0, can this code cause a problem?
What if L was 0? If L is 0, this thing will become 0 minus 1, that is minus 1. Can index be minus 1? Can index be minus 1? No.
Index cannot be minus 1. This can give a runtime error or a segmentation fault. Segmentation fault. Okay?
## [59:30]
So, please be careful. Make these two cases to make your life easy. Make your life easy.
I hope everyone is aware of this concept. The thing you need to remember is this. This formula you need to remember.
Okay? Okay. Great. Now, let's solve some interesting variation of prefix array. Okay?
Now, instead of array, we are given a string. Okay? We are given a string. Let's see the string is A, B, C, D, A, E, F, G, H, I, J, K, L. Okay?
## [60:00]
Let me write indices also. So, index 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, and 12. So, we have 13 elements in this string. Okay?
Given a string. Given a string and some queries. Now, queries look like, again we have L and R.
And now in this range, L to R. Now, in this range, L to R, for example, L is this, R is this.
We have to count number of vowels. Count number of vowels in L to R. In L to R.
## [60:30]
For example, if I give you a query, 0 to 4. 0 to 4 means this part.
Guys, can you tell me how many vowels are there in 0 to 4? How many vowels are there from 0 to 4?
There are two vowels. This A and this A, right?
Okay? If I give you a query, 3 to 7. Now, can you tell me how many vowels are there from 3 to 7?
In this part? We have D, not a vowel, A is a vowel. A is a vowel, right? F is not a vowel, D is not a vowel.
## [61:00]
So, again, we have two vowels here in this part. Two vowels. So, what about if I ask about 5 to 12?
How many vowels are there from 5 to 12? E is a vowel, then I. That's it. Again, two vowels in this range.
So, vowels are A, E, I, O and U. Let's do one last query. How many vowels are there from 0 to 12?
In the entire string. How many vowels are there? 1, then 2, then 3, 4, right? We have 4 vowels from 0 to 12. So, answer will be 4. Answer will be 4.
## [61:30]
Is the question clear to everyone? Is everyone clear to the problem statement? Last is L. This is L, not E. This is L.
This is L. Okay? Now, if I ask you, what is the simplest solution you can think of? The simplest solution can be, whenever you get a query, write a loop from L to R.
Write a loop from L to R. Let's say for every query. For every query, LR, you do what? You write a loop. You maintain a counter. Count is 0.
## [62:00]
If you write a loop for I goes from L to R. You say if this S of I is a vowel, do count plus plus and print this counter.
Correct? Now, this will be same again the brute force solution. This loop will run for Q number of times. This loop in the worst case will run for N number of times.
## [62:30]
If I give you the entire string again and again. That count vowels from 0 to 12. Count vowels from 0 to 12. Right? In the worst case, this can be again N.
So, this will lead to again a same time-grounds complexity of Q into N.
I hope this brute force makes sense to everyone. Yes or no? Yes?
Now, if you look at this carefully, you will see, again we are having some queries from L to R and we have to count something. We have to count something.
## [63:00]
In prefix sum, PPA problem also, we had some queries, L to R and there we have to find the sum. There we have to find the sum.
Now, somehow, can we convert this problem into the same problem we have just solved? We have just solved.
You can see, how we can do that? How we can do that? You can do that looking at the contribution.
Guys tell me, here in this problem, what we are doing? We are counting number of vowels.
We go to every index one by one and we count, is this a vowel or not? If it is a vowel, we will do count plus plus, we will do count plus plus.
## [63:30]
If I ask you, what will be the contribution of this A in the answer? What will be the contribution of this A in the answer?
You will say 1.
If we encounter this A in the range, we will increase the answer by 1. Yes, perfect.
What will be the contribution of this B? Will this B ever change the answer?
No, the contribution of this will be 0. Contribution of C will also be 0. D ka bhi 0 hoga. A ka 1 hoga. E ka bhi 1 hoga. F ke liye 0 contribution. It will increase count by 0. For G, again contribution is 0. H ke lika contribution. 0. I ke liye 1 rahe ga. J ke liye 0 rahe ga. K 0, L 0. Yes?
## [64:00]
So, what I am saying is, the vowels will contribute 1 in the answer and the consonants will contribute 0 in the answer.
K e, yaha ta sii lag rahe. Yes?
Now, what if I tell you, if you just convert this string into this array, now it is the exact same problem we have just solved.
Now, if I ask you, achcha, count number of vowels from 0 to 4. That means, basically we are asking the sum of numbers from 0 to 4 in this array.
## [64:30]
Yes, that is 2. If I ask you, number of vowels from 3 to 7. That is basically, achcha, you need to find the sum of all the elements in this array, in the above array, in the contribution array.
That is, again, 2. 5 to 12. That means, you are asking, vowels in this part, which is same as the sum of this part. The sum of this part. That is 2.
So, now, guys, is this not the same problem we have just solved? Now we just have to apply range sum query on this array, on this contribution array. Yes or no? Yes?
## [65:00]
So, the variations of prefix sum can be asked like this also. That you are given a string, you build a contribution array, and then you solve the same problem on this contribution array.
Now you have this contribution array with you. Just build prefix sum for this. That would be 1, 1, 1, 1, 2, 3, 3, 3, 3, 3, 4, 4, 4, 4.
## [65:30]
Once you have prefix sum array for this contribution array, now you can again solve the problem in the similar fashion. Solve the problem in the similar fashion.
Is everyone clear with this? Any doubts? Because if you are clear with this, then the prefix sum concept will be super easy for you. All clear?
Great. Yes? So, I will just open the assignments, okay? I will just, we will quickly go over the assignments, okay? And we will see.
## [66:00]
So, now first question is exactly same as the previous one. The first, that is the conceptual question we have learnt.
Okay, given array, find sum of elements from L to R. Okay? Let's, if you see here, here indexing starts from 1.
So, for example, you see here a of 1, a of 2, a of n is given. And let's say if they ask you the sum from 1 to 3, that means they are asking 1 plus 2 plus 3.
So, this is known as 1-based indexing. It is known as 1-based indexing. When they say 2 to 4, that means index 2 and index 4.
## [66:30]
1 to 5 means the entire array. Right? Here 1 to 2 means the first two elements. 2 to 4 means this part.
So, here you are given the array in 1-based indexing. In 1-based indexing.
So, what change we have to make in our code? Because I think we have solved the problem for 0-based indexing.
What change we should make in our code? So, I will just show my code. So, here. So, here, if you see, I have taken everything in 0-based indexing.
That we have a 0, a 1, a 2 till a of n minus 1, like we normally have. And the indices, queries, L, R, they will be from 0 to n minus 1, 0 to n minus 1, or from 0 to n inclusive.
## [67:00]
So, let's put it this only, n minus 1, right? This is 0-based indexing. This is 0-based indexing.
But in the question, we are given 1-based indexing like this. A1 hai, A2, A3 till A n, then L and R, 1 to n.
Now, what change we should make in our code to incorporate for 1-based indexing, for 1-based indexing?
## [67:30]
What do you think? What change we should make? Yes, yes, given perfect. Perfect.
Guys, in 1-based indexing, so I'll just show you the difference for clarity. So, 0-based indexing.
Guys, as the name suggests, 0-based and 1-based. 0-based means indexing starts from 0.
Starts from 0. Here, indexing starts from 1. Okay. For example, if I have an array like this.
## [68:00]
12, 7, 8, 5, 9. Okay. You can have an array here also. In 0-based indexing, indexing starts from 0.
This is index 0, index 1, 2, 3 and 4. Okay. Here, indexing will start from 1. Guys, no matter in which programming language you are coding.
I think every programming language follows this indexing. Yes, everyone follows this. 0 is indexing. Right?
But in some questions, they can give you the problem in this part. It is 1-based indexing. Okay. Now, we know if we want to find the sum from this range, if they give us 1, 2 in this part, that means they are asking the sum of this region. Right?
## [68:30]
And we can apply the prepersonal formula normally, that if L is 0, then answer is P of R. If L is not 0, then the answer is P of R minus P of L minus 1. Correct?
So, we are doing everything in 0-based indexing. But what if the question is given in 1-based indexing? What we should do?
So, do we change anything in the input part? We normally take input like this only. From 0 to N minus 1, we take this input.
## [69:00]
But now the next part is, while we are answering queries, if they ask us to find sum from 3 to 5, that means they are asking to find sum of this part.
We have to convert this to 0-based indexing. How we can do that? 3 means, 3 in 1-based means, 2 in 0-based.
5 in 1-based means, 4 in 0-based. So, we are reducing these two indices by 1. We just reduce these indices by 1.
So, in your question, in your code, just change one thing. When you take the input, just do L minus minus and R minus minus.
## [69:30]
This will help us convert 1-based indexing to 0-based indexing. That's it. No other change required.
Just make this change and we are good to go. And we are good to go. Does this make sense to everyone?
Just make this L minus minus, R minus minus and we are good to go. That's it. So, it is same as the thing we have just solved. Okay?
Let's look at the next problem.
Next problem says that, you are given an array, okay? And some queries, standard prefix and set-up.
## [70:00]
Given LR, output the sum of elements at even indices in range L to R. Okay? What does that mean? What does that mean?
So, this means, for example, we have an array like this. 17, 10, 9, 8, 3, 8, 11, 1, 5. Okay? So, 0, 1, 2, 3, 4, 5, 6, 7, 8. Again, we will get some queries.
## [70:30]
Now, in this range L to R, right? Now, in this range L to R, we have to only focus upon the elements at even indices.
For example, if I give you a query, let's say from 1 to 6. So, we basically want to find some of this region, 1 to 6. We only want to consider elements at even indices. So, 1 is not even. So, ignore this. We have 9 at even index. So, add 9 to your answer, add 3 to your answer and add 11 to your answer.
## [71:00]
We are only focusing on elements at even indices in this range. So, here, for this query, the answer will be what? Answer will be 9 plus 3 plus 11. That will be 12 plus 11. That will be 23. Okay? If we were asked to find some of, if the query was, let's say from 5 to 8, the focus would have been only on 2 indices. That is, this 6 and this 8. 11 plus 5 will be 16. Is the question clear to everyone? So, whatever range we are given, in that range, we just come to the answer.
We are only focusing on elements at even indices, we are only focusing on elements at even indices in this range. So, here, for this query, the answer will be what? Answer will be 9 plus 3 plus 11. That will be 12 plus 11. That will be 23. Okay? If we were asked to find some of, if the query was, let's say from 5 to 8, the focus would have been only on 2 indices. That is, this 6 and this 8. 11 plus 5 will be 16. Is the question clear to everyone? So, whatever range we are given, in that range, we just consider the elements at even indices. We ignore elements.
## [71:30]
Yes? Right. So, now, if you look carefully, we just have to ignore all indices. They will never contribute on the answer. Right? But if we do a brute force, let's say we write a loop for every query, that will be a TLE. So, how we can convert this to prefix and problem? As we have to ignore all indices, can I just make the elements at all indices as 0? I will just make them 0.
## [72:00]
And now it is the same problem. Given a range, find the sum of that range. Now, if I tell you find the sum from 1 to 6, just find the sum. Just do normal sum, same formula.
But before that, make sure you make these terms 0. So, make these terms 0. If I do it, just find the sum from this, and we are done.
So, here, again, we have done the same thing. The contribution, right? So, this 17 will contribute as it is in the answer. This will contribute 0 in the answer. As it is. 0 in the answer. Contribute 3, contribute 0. Contribute 11, contribute 0. Contribute 5.
## [72:30]
So, we just, again, focus upon the contribution of every element, and make 0 whatever is not required, whatever is not required.
Is this late, everyone? Easy, eh? Just focus on the contribution of every element in your answer.
Right?
Thick, eh?
So, let's just quickly go through the next ones also.
Count vowels, we have done this.
## [73:00]
Then, D, we have range sum of squares.
Guys, again, the same problem. But now, instead of adding the element itself, we have to add its square.
We have to add their squares.
So, let me ask you, what will you do?
What will you do here?
Let's say you have this array.
2, 3, 1, 4, 2.
Now, we know, this 2 will not contribute 2 in the answer.
But, it will contribute 4 in the answer.
This will contribute 9 in the answer.
1 in the answer.
16 in the answer.
4 in the answer, right?
This will be the contribution array.
Now, you build prefix sum on top of this, and then solve the problem.
## [73:30]
That's it.
Is everyone able to understand this?
That they can tweak the question a bit, but the overall concept remains the same.
Yes.
Right?
Next is E.
It says, count numbers with digits sum K.
So, here in this problem, we are given an array.
Then we have, what is 3?
3 is number of queries.
10 is sum of digits.
Okay.
Guys, what is the sum of digits for this 19?
Sum will be 10.
So, this will be counted in the answer.
## [74:00]
So, we have 19.
We have 55.
We have 10.
We have 37.
And we have 19.
91.
So, this will contribute 1 in the answer.
This will contribute 1 in the answer.
The sum will be 1.
So, this will not contribute in the answer.
So, this will contribute 0 in my answer.
We will contribute 1.
We will contribute 1.
Just apply prefix sum on this, and we are booked to go.
So, the only part you see in this problem is just to build a contributionary.
## [74:30]
And then, again, it becomes the same problem.
It becomes the same problem.
Yes.
Correct.
Okay.
Is everyone clear to this part?
Shall we proceed further?
Let's learn about one more concept.
Let's talk about the next concept that is sub-arrays.
How many of you already understand what do we mean by sub-array?
## [75:00]
If someone asks what is sub-array, you will say a sub-array is nothing but a contiguous.
A contiguous part of an array.
A continuous part of an array is known as a sub-array.
Because any sub-array can be denoted using two indices.
L and R.
L is where the sub-array starts.
R is where a sub-array ends.
For example, let's say you have an array like this.
## [75:30]
1, 7, 8, 5, 11.
Okay.
Okay.
So, index 0, index 1, index 2, index 3, index 2.
Okay.
Guys, if I ask you.
So, is this 7, 8, 5 a sub-array?
Is this 7, 8, 5 a sub-array?
Yes or no?
Yes, it is a sub-array.
Right?
It is continuous.
Okay.
Guys, is this 1, 7, 8, 5 a sub-array?
Is this 1, 8, 5 a sub-array?
Yes.
But if I ask you this 1, 7 and this 5.
Is this a sub-array?
Chai ye sub-array hai?
## [76:00]
No.
It is not a sub-array because this is not contiguous.
It should be continuous or in other terms, we can, we should be able to denote it using
two indices, L and R.
Okay.
Let's say, if my L is 0, if my starting point is 0, if my starting point is 0 and R is 0,
I am talking about this sub-array.
Okay.
If my L is 0 and R is 1, R is 1, let's write this.
So, we have L, we have R.
So, when L is 0, R can be 0, 1, 2, 3, 4.
## [76:30]
So, when I say L is 0, R is 0, that means we are talking about this sub-array.
Okay.
When L is 0, R is 1, that means this sub-array.
L is 0, R is 2, that means 0 to 2, this sub-array.
L is 0, R is 3, that means this sub-array.
L is 0, R is 4, that means this entire sub-array.
Yes.
Okay.
Let's say when L is 1, when L is 1, that means we start from this point.
First would be from 1 to 1.
Next will be from 1 to 2.
Next will be from 1 to 3.
Next will be from 1 to 4, this sub-array, right?
## [77:00]
So, when L is 1, R can take values from 1, 2, 3, and 4.
Okay.
Next, when L will be 2, when L will be 2 here, right?
When L will be 2 at this point, we can have R equal to, that means this sub-array.
This sub-array will mean 2, 3.
This sub-array will mean 2, 4.
So, when L is 0, R can be from 2 to 4.
Similarly, when L is 3, when the starting point is 3, the ending point can either be 3 or it can be 4.
So, this sub-array is just 5 or 5, 11.
3, 4.
If the starting point is 4, if the starting point is 4, we will have only 3.
## [77:30]
1 sub-array, that is, this 4, 2, 4, 4, 2.
Is everyone able to understand the concept of sub-arrays?
Yes or no?
So, we have written all the sub-arrays that can exist.
If we start from here, we can end here, we can end here, here, here, or here.
If we start from 7, sub-array can be this, this, this, or this, and so on.
Yes.
Guys, if I ask you, let's say we have this sub-array.
Can you tell me the starting and ending index for this sub-array?
Yes, start kaam par or hai?
End kaam par or hai?
## [78:00]
Starting at 1, ending at?
End kaam par, ending at.
If I ask you about this sub-array, 7, 8, it starts at 1 and ends at 2.
If I ask you only this part, is this a sub-array?
Yes.
Starts at 1, ends at 1, actually.
## [78:30]
Thank you.
## [79:00]
Thank you.
## [79:30]
Thank you.
## [80:00]
Thank you.
## [80:30]
Thank you.
## [81:00]
Thank you.
## [81:30]
Thank you.
## [82:00]
Thank you.
## [82:30]
Thank you.
## [83:00]
Thank you.
## [83:30]
Thank you.
## [84:00]
Thank you.
## [84:30]
Thank you.
## [85:00]
Thank you.
## [85:30]
Thank you.
## [86:00]
Thank you.
