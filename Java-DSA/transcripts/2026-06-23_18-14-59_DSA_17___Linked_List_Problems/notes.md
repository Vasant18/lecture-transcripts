# DSA 17 | Linked List Problems

## [00:00]
Thank you.
## [00:30]
Hey everyone, good evening, let me enable the chat.
Hey Abhay, hello.
Hi Dinesh, hi Faizur, hi Mohini.
So today we are going to start off a new topic tank list.
I hope, like, so how many of you attended like last two classes?
## [01:00]
Because last two classes we covered sorting, we covered much and we covered quick sort.
So especially I think the lectures is uploaded.
So please go and check them out.
Because like last class, quick sorting, we learned two important problems.
Those are the only two important problems when it comes to quick sorting.
So that should be enough.
But yeah, you should know it.
Otherwise, if you face such a question in the interview, it would be hard for you to come up with the solution.
So, okay, I will tell the team to vote it.
Thanks, Imranjit.
I've got a bit of quality.
## [01:30]
So, yeah.
So, let's quickly run to the syllabus.
Just waiting for a few more people to join.
We'll start in two, three minutes.
So, let's go to the syllabus once again.
As we do, it's almost our practice now.
So, to do it.
So, okay.
So, let me go through it.
Yeah.
So, okay.
So, now we can see that we have covered.
So, in the first couple of classes, we, I think, covered the basics of Java and arrays and strings and all these things.
Right?
So, that is not included here.
## [02:00]
We also covered two pointers, I guess.
And what else did we cover?
Hashing also, I think we covered.
Right?
We covered hashing, assets.
So, we have done those stuff.
Those stuff.
Right?
We also covered subarray problems, prefix sum.
So, then we dealt into two pointers.
Bit manipulation, we spent some time on that.
We have spent two classes on recursion.
One was the introductory class where I also introduced you to DP.
And then we solved a couple of more problems on recursion.
We solved backtracking problems.
Right?
So, this week, the week 16 is already done because we have already covered backtracking.
We can again get back to a couple of topics in case you guys need it.
But first, we'll go to the syllabus.
## [02:30]
And, yeah.
So, then we did sorting, merge, and quick.
And then, now we are on the linked list.
So, probably, today's and Monday's class is going to be on linked list.
Then, we are going to start stacks and queues.
So, I think stacks and queues would probably take two to three classes.
Yeah.
A couple of important problems in stacks.
Queues not that much important as a topic in itself.
But you would use queues in a lot of other places.
Then, this week is going to be very important.
Heaps and trite queues.
Right?
So, this is going to be an important topic.
Then, my research is going to be another important topic.
So, probably, my research would take...
I'm not sure whether that can be covered in two classes.
So, maybe it might require three classes.
So, yeah.
We'll see how that goes.
## [03:00]
Because I've taken three classes for this.
We'll see how that goes.
Right?
Then, we do trees.
Yeah.
So, once we're into trees, then we're into DP.
And then, we're into graphs.
And that would be almost then.
Then, we would be left with some miscellaneous topics.
So, we'll see how that works out.
Right?
I'm not sure why trite is not included here.
Trite is an important topic.
We have to do that.
So, maybe we have to include that on this list.
And maybe one class on cyclic sorting.
Because that is another important topic.
I could have covered cyclic sorting right now.
But, again, I don't want to bowl with too much of sorting.
So, if any doubts, just feel free to put it down in chats.
## [03:30]
Yeah, yeah.
We will do sessions and graphs.
And please don't worry.
I will cover at least the skeleton of the syllabus.
And then, we'll see which topic you need to delve deeper.
We need to delve deeper.
We will take the feedback of the class.
And we'll see how it goes.
Also, one thing.
I would be out from 14th August to 25th August.
So, we think we would miss 2-3 classes in the middle of August.
So, we'll see how we can cover that up.
So, just let me give you my heads up.
Yeah.
So, probably we'll cover up on some Fridays.
Or, we'll see if I can cover it up before August.
Or, after August.
## [04:00]
After I come back, we'll let you know on that.
But, yeah.
Just give you my heads up so that you can plan accordingly.
Good.
Any questions?
Any concerns before we start off the class?
And one thing.
I know link list, tax queues, trees.
Trees to get.
Maybe you guys think of it as a hard topic somewhere down the line.
Because I know how the narratives run.
Normally, I've seen, like, there are a few topics.
Like, DP.
Graphs.
Tries.
Again, research.
These are the topics I know.
There are a lot of narratives created around them.
They are very important.
They are hard topics.
Right?
## [04:30]
And the rest of the topics are easy.
For example, if I talk about link list.
Right?
If I talk about, let's say, sorting.
No one is really talking about these topics.
And somewhere down the menu by this field.
And maybe these are easier topics.
Or maybe I don't need practice.
I don't need to practice these topics.
Because they're hardly asked.
No, it's not the case.
Every topic is important.
And even in link list.
Today, we are going to solve a couple of problems.
We've already seen in sorting.
Like, those of you have already attended quicksort class.
Or the merge sort class.
Right?
I mean, we have already seen that there are certain problems.
I'm very sure if you haven't practiced those sort of problems,
you won't be able to solve that in a real interview.
Right?
And those problems are equally important.
Because I showed you that how many times the questions I actually asked.
Right?
You saw that.
## [05:00]
If sorting doesn't sound very interesting to you, don't skip those topics.
I mean, if you are not able to attend the class, that's fine.
But make sure to attend, like, what's the lectures?
You know, like, whenever you have time.
Because these are equally important as this.
I get a lot of DMs on Instagram.
And throughout, whenever I have been on social media,
a lot of people reach out to me.
Whenever I go to any college, I always get this question.
That which is the most important topic for DSA?
And the answer is, there is every topic in DSA is important.
But the moment you will understand that,
things will become very easier for you and your interview journey.
And if you don't do that, then obviously you will face challenges.
## [05:30]
Right?
These are important topics.
Undoubtedly.
These are important topics.
Especially DP and graphs.
These are the most important topics.
I completely agree to it.
You would invariably face one question from DP and graph
in every decent product based company interview set for.
But at the same time, these topics are important.
For example, linked list is a topic,
which is like a favorite topic for Amazon.
Right?
I work for Google, so I don't want to talk about Google.
Right?
I have company constraints.
But at least for Amazon, I can tell you that linked list
is one of their favorite questions.
Like, I got asked around two questions on linked list
when I was interviewing for Amazon.
Right?
Similarly, every other topic is important.
Right?
You know, these data structures like link plays, stats, queues,
## [06:00]
tries, all coming together to form.
You'll solve miscellaneous problems at the end if you have time.
But then you will see like how those things are being used.
Right?
Especially in graphs.
Right?
In graphs, you want to solve BFS.
You would need to have an understanding of queues.
Right?
And DQs.
In DFS, when you will be learning DFS,
DFS is all about stacks and recursion.
Right?
So yeah, I mean, you see the important.
DP is all about recursion.
There is nothing to DP.
DP is all about just understanding recursion.
And that's it.
Right?
And then there will be a miscellaneous problem
where you have to figure out that whether you need
to apply DP, whether you need to apply backtracking
or whether you need to apply something else.
Right?
So these things are worth noting.
So that's why I spent some time first,
a few minutes in the class just to let you know
## [06:30]
that, you know, these things are equally important.
Like I'm teaching you all the topics.
That's fine.
But it's also important for you to understand
that all the topics are important
and what should be the exact way
in which you should be learning them.
Right?
The way these topics are structured,
there is also reasoning behind it.
Right?
So yeah.
Cool.
We can start the class, I guess.
So we will be solving linked list questions.
And these linked list questions are not just
about the normal linked list questions
that you generally see.
Like design a single linked list,
single circle linked list,
double circle linked list.
I think these things are already familiar with it.
And if you're not, like, that's fine.
And these are basics.
You can just catch it up any time.
These will be anywhere taught
in your schools and colleges.
## [07:00]
Right?
But now we're going to have to see
the real world interview problems
that are actually asked in English
and they're not straightforward.
And there are some of the things
that you really need to know,
really, really need to know
before you set for the interview.
You just cannot go to an interview
and set, and just, like,
cannot just go unprepared
and set for the interview.
Right?
Okay.
So the first question
that you're going to solve
in today's class, right?
is detecting a loop.
There actually are two variations
to this question,
so we are going to solve both of them.
So detecting a loop
or a cycle in a linked list.
So there's a story behind this.
## [07:30]
So I never practiced
data structure problems as such
when I was in my college days, right?
And at that time,
like, it was back in 2018, 19,
and the people are not talking
about DSA or CP, right?
And there's a reason
why I'm telling you this story.
So at the time,
I used to do a bit of CP.
I was good in, like,
decent in competitive programming.
I was around 5,000 code ship
at that time.
But yeah, I'm not saying
I was a pro
or I used to do it very seriously,
but I just did it out of fun
because, again, at that time,
no one was talking
about competitive programming
on DSA to get a job, right?
So then I went to this company,
and I was not practicing DSA at all, right?
I mean, to me,
linked list was this, that,
some easy topic, right?
That I can easily solve.
You can give me,
throw any question at me
## [08:00]
and I can easily solve this question, right?
And then I went for an interview
with this company
called EPAM Systems,
which happened to be
my very first company
where I eventually joined
and got an offer, obviously.
That's why I joined.
So there in one of the rounds,
I was asked this question, right?
So we'll see what the question is.
What approach did I put forward
in solving that, right?
And we're going to see
also the optimal approach.
So I will continue my story
and also we'll see
the problem as well, right?
So, okay.
So this question is,
there's a linked list, right?
There's a single linked list
and let's say the linked list
looks somehow like this,
like I will take
an example,
minus three, minus two,
minus one, zero.
And let's say
the linked list goes on like this.
## [08:30]
So this is a detection,
there's a single linked list
and this is basically
the linked list looks like, right?
Let's say two, three, four and zero, right?
So if I give you such a linked list,
if I give you such a linked list,
you have to tell me,
just a second.
So if I give you such a linked list, right?
You have to tell me, okay,
whether there exists a loop
in the linked list or not
and the answer is yes
because you can clearly see
that there is a loop
in this linked list
or a cycle in this linked list.
For example,
if you start traversing,
this is let's say the head,
you start traversing
from this head, right?
You reach this node
and this node
and this node
and this node
and this node
and this node
## [09:00]
and this node
and then you again
come back to this node.
That means you're visiting
one particular node
more than once.
So therefore,
there is a loop
in the linked list.
For example,
let's say if I give you a node,
if I give you a linked list
which has no loop,
right?
Like a normal linked list.
For example,
minus three,
minus two or two,
whatever it is,
like one, zero
and then it ends.
Let's say this is null.
That's what happens, right?
In a single linked list
and that's what we generally do.
Like while we do something like this
to traverse the linked list,
what we do is
we take the head
and we do something like this,
right?
While head is not equals to null,
head equals to head.next
and this is how we traverse,
right?
Our linked list.
And we do it till our head
doesn't become null.
In this case,
so if your head
eventually reaches null,
then you know
## [09:30]
that your linked list
doesn't have a loop.
Fair enough.
But let's say
I give you this linked list
which indeed contains a loop,
right?
In this case,
your head will never reach a null.
It will keep on continuing
till your program runs
into an infinite loop
because it will,
like once it reaches at zero,
right?
And then it will traverse
to one, two, three, four,
again zero
and it will keep on traversing.
So this cycle
would be an endless cycle
because there is no null.
There is no end to it.
There is no terminal condition
to it, right?
So therefore,
it is very important
to first figure out
that whether the linked list
that you're traversing
is a cycle,
contains a cycle or not
because if it contains a cycle,
you won't be able to traverse it
as you will do
for a normal linked list,
right?
And that's what the question says.
The question says
that you have to detect
given a linked list,
I will give you a linked list
you have to detect
and obviously a singly linked list
## [10:00]
you have to detect
whether there is a loop
in that linked list
or not.
Is the question clear?
That's very important.
These videos are uploaded
I think in the webinars only.
I will like
have a chat with the team
why don't you ask
these questions
to the Discord channel
because I think
the team takes care of it
and they would be
the best person
to let you know on this
because I am just
interested in the task
of teaching,
making the syllabus,
giving you the homework
and all these things.
I'm not sure that
I don't take care
of the logistics
but yeah,
I can definitely try
to put it in my work.
Cool.
Now let's focus
on the class a bit
otherwise it would be
hard to understand
the problem
so let me down
a quick poll.
## [10:30]
Okay, so
please everyone
try to participate
in the polls.
I mean,
even if you understood
just drop an yes
if it's no,
it's a no,
that's fine
but please
I'll try to
participate in the polls.
Let's see
if the question
is clear or not
and please
everyone try to participate
like I see
I'm 120 participants
so please everyone
try to assist
so it helps you
understand
like when you stand.
Cool,
I see that 95%
people have understood
the question.
## [11:00]
Now,
having said that
let's understand
that,
okay,
I mean,
when I was asked
this question
when this problem
was thrown at me
how did I approach
this problem, right?
because I was 29
at that time
and I was not
practicing DSA
I was not aware
of the patterns
that went around,
right?
So,
you know,
so like
let's assume
that I'm
like one of you,
right?
Okay,
so how would
you approach
the problem?
Let me give you
one minute
to quickly
come up
with an approach
like you can
share it on
in chats.
Try to share it
with me only
privately
so that
you don't
end up
sharing
with everyone
otherwise
everyone
would not
be thinking
independently.
Let's
see
what you guys
can think
of.
What would
you do
when you're
## [11:30]
faced with
such a
problem
in interview?
What would
your approach
be?
Okay.
How many
of you
are,
okay,
this is weird.
Okay.
Let me run
another poll.
I'm
relaunching
the same poll.
Okay.
Just click
on yes
if you understand
what a linked list
is,
if you don't
## [12:00]
know what
a linked list
is.
At least
the basics
of linked list.
I'm not saying
the linked list
problems.
What a linked list
is.
80%
but I expected
a bit more.
See,
I mean,
linked list
is more
of an
array you
can consider
where,
you know,
each of
these are
nodes and
these nodes
are connected
by pointers.
So every
linked list
has two parts.
So if I
take a node
of a linked list,
I have the
data part
and I have
another part
called the
next address
which is
served as
a pointer.
Right?
Just a second.
## [12:30]
Yeah.
So this is
what a linked list
is and you
will get to
know once
we start
coding and
all.
You will
get an
idea.
Right?
Okay.
So a couple
of you got
directly with
the main
approach,
like the most
optimized approach
which is
pretty good.
Right?
But again,
it's not easy
to come up
with that
approach
and even
I was unable
to do so.
So what I
did was
I told
the interview
what I
would do
is I
would keep
a has
set.
I would
keep
a has
set and
whenever I
would be
visiting
the nodes
right?
I would
be
basically
storing
every node
in the
has
set.
So what
I
would
be
doing
is
while
head
is
not
equals
## [13:00]
to
null
I
would
be
doing
key
and
I
would
have
a
set
of
visited
right?
Set
of
let's
say
a
node
right?
And
I
would
be
doing
something
like
if
set
dot
what do
you call
it
contains
head
right?
Then I
would
say
yeah
there
is
a
loop
in
the
link
list
there
is
a
loop
in
the
link
list
I
would
return
to
otherwise
I
will
do
set
add
head
right?
And
then
I
would
like
make
my
head
point
to
the
next
node
and
at
the
end
if
things
are
good
if
I
don't
reach
this
condition
that
means
I
don't
end
up
visiting
a
visited
node
more
than
once
then
I
## [13:30]
80
80
person
says
cool
okay
Pratesh
values
can
be
repeated
and
increased
but
then
we
are
not
creating
a
set
of
integer
we
are
creating
a
set
## [14:00]
of
node
right
node
class
in
itself
and
you
can
overwrite
the
equality
functions
and
all
those
things
you're
not
going
to
in
depth
of
that
because
anyway
this
is
the
not
optimized
solution
right
but
again
the
java
collection
framework
video
which
had
shared
with
you
multiple
times
that
will
give
you
the
answer
okay
how
would
you
create
a
set
of
nodes
and
ensure
that
you
can
do
this
right
but
anyway
this
is
basically
what
the
algorithm
is
that
I
provided
the
interval
and
then
the
interval
said
okay
fair
enough
but
now
tell me
an
approach
that
solve
this
in
constant
space
like
your
approach
is
still fine
it's
linear
approach
O
length
of
the
link
list
but
I
want
the
solution
which
is
still
linear
but
you
would
do
it
in
## [14:30]
O
space
which
I
couldn't
come
of
it
right
that's
fine
I
couldn't
come
of it
but
still
I
got
the
offer
but
I
don't
want
you
to
go
that
right
because
it's
a
pretty
commonly
asked
problem
and
that's
came
out
of
the
problem
I
came
to
know
that
this
is
a
like
inside
this
node
class
you
would
have
you
would
override
the
equals
and
the
hash
method
## [15:00]
right
and
that
would
ensure
that
you
know
this
gives
you
the
correct
output
right
because
node
is not a primitive class
right
node
is
not a primitive class
it's a
it's a custom
class
so whenever
you
will be
using a custom
class
and you
try to use
it in a
hash set
or a
hash map
you
so now
how do
you come
up
with
an
O1
space
solution
many
of
you
talked
about
the
hare
and
tortoise
algorithm
## [15:30]
so now
I'm
very
curious
to
one
thing
that
is
the
reason
I'm
running
another
poll
but I
actually want
to
understand
especially
to
these
guys
if you
know
comment
yes
if you
actually
understand
why
this
algorithm
works
right
I mean
knowing
the
algorithm
is
one
thing
that's
fine
but
understanding
you
actually
understand
how it
works
theoretically
right
and
also
understand
the
time
complexity
and
all
those
things
so
click
an
yes
only
if
you
truly
understand
the
algorithm
the
intuition
behind
it
why
it
works
and
if
you
don't
know
the
algorithm
at all
if
you
don't
understand
how
it
you
know
why
it
works
and
just
know
the
algorithm
but
algorithm
is
easy
right
the
coding
is
easy
but
why
## [16:00]
it
works
because
we
are
don't
understand
it
cool
fair
enough
okay
so
the
algorithm
is
pretty
simple
first
let me
run
you
to
the
algorithm
and
then
I
will
explain
you
the
intuition
behind
it
so
the
algorithm
says
that
you
will
have
two
pointers
so
let
me
again
draw
this
quickly
draw
this
example
so
minus
## [16:30]
3
minus
2
minus
1
0
1
2
I'm
just
taking
an
example
where
there
will
be
a loop
right
4
so
you
will
take
a
pointer
which
you
will
call
the
hair
pointer
right
and
there
will
be
another
pointer
which
you
will
call
the
tortoise
pointer
so
as
the
legend
goes
that
the
tortoise
runs
faster
than
the
hare
right
so
on
## [17:00]
this
note
since
the
tortoise
runs
faster
than
the
hare
right
the
tortoise
sorry
the
hare
okay
the
hare
it
will
always
move at
2xp
than
the
tortoise
and
what
I
mean
is
here
will
always
be
equal
to
hare
dot
next
like
hare
will
always
jump
on
node
and
it
will
move
at
one
iteration
it
will
move
two
nodes
right
so
what
I
mean
by
that
is
if
the
hare
is
currently
here
in
the
next
iteration
the
hare
will
move
to
here
whereas
the
tortoise
if
it
## [17:30]
is
in
this
node
in
the
next
iteration
it
will
move
point
to
this
node
it
is
jumping
it
is
skipping
one
node
because
it
is
moving
the
two
x
speed
of
the
tortoise
right
so
now
if
you
want
to
write
it
down
in
code
or
in
formula
the
tortoise
will
be
the
hare
will
move
at
the
speed
of
here
here
equals
to
here
dot
## [18:00]
next
dot
next
that
is
what
it
is
doing
it
is
basically
skipping
one
node
and
tortoise
will
move
normally
like
we
generally
do
the
English
traversal
it
will
traverse
every
node
right
so
it
is
moving
2x
speed
of
the
tortoise
right
so
now
the
tortoise
is
here
right
the
tortoise
is
here
so
in
the
next
iteration
the
tortoise
will
be
here
right
and
in
the
next
iteration
the
hair
it
will
skip
two
and
it
will
be
here
right
okay
move
this
so
now
## [18:30]
it
will
come
to
zero
okay
so
it
will
come
to
zero
and
it
will
be
here
right
now
notice
one
thing
there
is
one
thing
to
notice
that
whenever
the
hair
falls
into
the
loop
it
is
suddenly
behind
the
tortoise
right
this
is
a
thing
to
understand
like
the
hair
and
the
tortoise
started
from
here
on
the
same
position
and
the
was
always
leading
why
because
the
sorry
the
hair
was
always
I'm
confusing
the
two
the
hair
is
always
leading
right
because
the
hair
was
faster
than
the
tortoise
it
was
moving
and
2x
## [19:00]
the
speed
of
tortoise
right
so
as a
result
what was
happening
was
the
hair
was
always
right
but
suddenly
when
the
hair
cross
the
starting
of
loop
like
zero
is
literally
the
starting
of
the
cycle
then
the
hair
is
suddenly
behind
the
and
it
makes
sense
that's
what
we
understood
visually
as
well
now
let's
see
what
happens
next
so
now
the
tortoise
will
move
here
sorry
it's
a green
pointer
so the
tortoise
will
move
here
and
now
the
hair
which
is
here
will
now
also
come
to
here
right
and
## [19:30]
therefore
therefore
this is
the
loop
where
they
meet
again
so
they
started
from
here
this
is
the
head
this
was
where
they
started
right
and
they
end
up
meeting
again
here
right
so
the
algorithm
says
that
you
will
have
a
head
in
the
tortoise
starting
from
the
head
where
tortoise
will
move
like
in
a
normal
order
it
will
be
moving
one
at
a
time
where
the
hair
will
be
moving
two
nodes
at
a
time
and
if
after
a
point
## [20:00]
in
time
they
meet
that
means
that
there
is
a
loop
in
the
link
list
right
and
if
they
don't
meet
and
they
end
like
the
tortoise
okay
so
one
thing
first
thing
first
the
hair
is
moving
faster
than
the
tortoise
right
so
if
the
link
list
was
like
simply
a
normal
link
list
right
with
the
last
node
pointing
to
null
where
there
was
no
loop
at
all
then
obviously
since
the
hair
is running
at
a
faster
speed
than
the
hair
is
more
likely
to
## [20:30]
faster
than
the
tortoise
right
and
you
will
get
a
null
that
yeah
okay
hair.next
is now
equal
to null
or
hair.next
equals
to null
so
that means
there is
no loop
in the
link list
because
we have
found
a
terminal
condition
that
is
null
right
and
in
that
case
the
hair
and
tortoise
would
never
end up
meeting
each
other
and
that
is
fine
but
what
happens
if
hair
and
the
tortoise
eventually
end up
meeting
each
other
they
will
only
meet
each
other
because
only
if
there
is
a
loop
in
the
link
list
there
is
a
cycle
in
the
link
list
and
that's
the
only
time
where
they
return
true
and
think
of
this
logically
right
I mean
the
hair
is
always
going
## [21:00]
to
leap
two
times
the
speed
than
the
tortoise
right
so
every
time
the
tortoise
is
here
right
and
both
the
hair
started
but
in
case
they
are
meeting
again
means
somewhere
down
the
line
there
was
this
loop
as
a
result
of
which
the
hair
is
getting
behind
the
tortoise
right
and
then
the
hair
is
again
catching
up
with
the
tortoise
because
the
hair
is
moving
2x
speed
than
the
tortoise
so
therefore
they
## [21:30]
should
not
catch
up
because
the
hair
moving
in a
linear
fashion
with
hair
moving
to
x
speed
but
catching
up
meaning
that
the
hair
was
falling
behind
the
tortoise
at
some
point
and
this
falling
behind
the
tortoise
itself
means
that
there
was
a
loop
in
the
link
list
right
## [22:00]
we'll
now
see
why
it
works
set
is
not
better
right
because
set
is
using
an
on
space
here
we
are
not
going
to
take
any
extra
space
okay
cool
why is
not
everyone
participating
in
the
poll
okay
so
any
doubts
## [22:30]
in
my
mind
because
when
I
saw
this
solution
I
had
a
lot
of
doubts
yes
good
question
how
is
it
necessary
for
them
to
meet
if
there
is
a
loop
yes
it's
a
very
good
question
and
I
will
prove
that
exactly
so
I
need
questions
more
questions
like
these
thanks
for
asking
so
yeah
right
so
this is a
very
important
question
this
question
also
came
to
me
that
why
will
they
always
meet
so
what
is
the
question
why
will
they
always
meet
if
there
is
a
like
this
is
the
question
and
this
is
like
a
very
fair
question
## [23:00]
right
so
we'll
see
why
it
is
so
try
to
understand
this
figure
I
think
the
screen
is
going
on
cool
so
understand
this
if
there
is
a
loop
then
there
is
one
thing
for
sure
that
okay
let me
just
try to
remove
these
things
and
set
few
things up
for you
cool
so
understand
this
thing
carefully
that
the
hair
and the
tortoise
started
from
here
right
fair
enough
and
then
both
the
hair
and
tortoise
entered
the
cycle
which
started
from
zero
right
so
## [23:30]
let's
say
the
hair
was
so
the
tortoise
jumped
to
two
places
and
you
saw
the
cycle
but
at
some
point
there
came
some
point
where
the
tortoise
was
here
right
and
the
hair
came
to
here
right
that
means
what
happened
the
hair
now
was
lagging
behind
the
tortoise
and
it
only
happened
because
there
was
a
loop
right
that
is
something
that
we
just
established
right
but now
the
question
is
why
will
they
always
meet
right
okay
so
for that
the answer
lies
here
so
try to
understand
this
the
hair
right
the hair
is moving
2x
the speed
of
tortoise
## [24:00]
right
so
at
a single
iteration
at a
single
iteration
if
my hair
my
tortoise
is moving
one
at a time
the hair
is moving
2 nodes
at a time
right
so
now
consider
this case
where the
hair
and the
tortoise
have entered
a loop
and the
hair
is behind
the tortoise
right
just imagine
this case
okay
now
the thing
that is
happening
is
even
then
the hair
is moving
2 nodes
at a time
while the
tortoise
is moving
1 node
at a time
right
now
can we
say
can we
say
like we
have
read
relative
motion
in physics
## [24:30]
right
try to
understand
this
that
can
we
say
that
this
is
very
similar
to
saying
that
or
imagining
like
this
the
tortoise
is
standing
still
and
the
hair
is
moving
one
node
at a time
can we
say
like
these
two
are
similar
can we
imagine
this
as
a
similar
thing
right
because
if you
consider
the
relative
speed
the
hair
is
moving
with respect
to the
tortoise
the hair
is moving
the tortoise
is
standing
still
the hair
is
moving
one
node
closer
to
time
because
consider
this
the
## [25:00]
tortoise
if you
try to
understand
this
way
that
if
instead
of
thinking
like
this
if
I
just
think
like
this
key
the
tortoise
is
standing
still
it
is
not
moving
but
the
hair
is
moving
by
one
node
so
eventually
they
will
catch
up
because
the
hair
moving
by
two
nodes
and
the
tortoise
moving
by
the
tortoise
is
standing
still
at
one
position
and
the
hair
is
moving
by
one
node
I'm
talking
about
the
relative
speed
here
is
this
clear
and
## [25:30]
this
is
the
exact
reason
why
there
will
be
because
the
tortoise
is
standing
still
and
the
hair
is
moving
one
node
closer
to
him
right
relative
speed
is
just
like
that
right
that
is
the
way
it
works
so
is
the
question
answered
okay
## [26:00]
83 percent
84
85 percent
says things
are clear
so we'll
move on
so now
in such a
scenario
what is
going to
be
the
time
complexity
for the
solution
we understand
that there
is no
there's
just a
two-pointed
solution
so there
is no
involvement
of any
extra
space
we
are
done
with
the
half
set
or
the
complexities
of
half
sets
so the
space
complexity
has
come down
to
o of
one
but the
time
complexity
is still
o of
n
because
we are
traversing
this
length
of the
linked list
more than
once
right
I mean
that is
for sure
we are
traversing
the
length
of
the
linked list
more
than
once
but
the
time
complexity
comes
out to
be
o of
n plus
k
where
k
is
the
length
of
the
cycle
which
## [26:30]
invariably
comes out
to be
o of
n only
because
k is a
part of
n
right
k is a
small subset
of n
right
it can
be the
entire n
as well
if there is
a
single
circular
linked list
but
this is
what
the
time
complexity
comes out
to be
right
and
why is
it
so
why
it
comes out
to be
o of
n plus
k
where k
is
the length
of the
cycle
and n is
the length
of the
necklace
let's
take a look
at that
okay
so
for that
again
think like
this
once
the
hair
and the
tortoise
have entered
the cycle
and let's
say this
length of the
cycle
is
love
length
k
okay
so now
just think
like this
that the
hair and
tortoise
have entered
the cycle
and the
hair is
behind the
tortoise
okay
so the
tortoise
is standing
still
right
and the
hair
is
moving
one
node
at a
time
closer to
the
tortoise
right
so at
## [27:00]
max
so at
max
it
and
that
is
why
the
time
complexity
comes out
to be
o
of
n
plus
k
right
cool
so is this
thing
clear
why the
time
complexity
space
complexity
is
this
how is
the
algorithm
working
why they
will
always
meet
are
these
questions
clear
then we
can
probably
take a
look
at
the
code
yeah
## [27:30]
we will
that is
our second
question
that is
the second
part of
the question
that
how do
we
determine
the
cycle
of
the
length
which
part
is
the
solution
is
pretty
simple
so
there's
nothing
much
to
solution
sorry
the
algorithm
solution
is
pretty
simple
but
understanding
why it
works
is
very
important
because
this
comes
under
the
family
of
fast
and
slow
pointers
and
this
is
something
we
are
going
to
see
more
in
action
so
this
## [28:00]
concept
of
fast
and
slow
pointers
it
also
helps
sometimes
to
find
the
mid
points
of
a
link
list
right
so
so
that
is
this
is
the
concept
of
this
comes
under
the
family
of
first
the
point
right
so
if
you
want
to
find
out
the
mid
point
of
an
array
you
can
easily
do
array.
length
by
2
right
how
would
you
do
that
for
a
link
list
and
find
the
point
what
if
you
find
the
length
of
the
link
list
without
finding
the
length
of
the
point
how
do
that
## [28:30]
end
the
slow
pointer
will
be
exactly
at
the
middle
of
the
length
right
it's
very
simple
right
because
the
slow
point
is
moving
at
2x
speed
of
the
slow
pointer
so
that
is
why
it
also
helps
us
to
find
the
middle
middle
point
of
the
length
as well
right
so
understanding
these
things
are
very
important
because
this
is
just
not
one
problem
it
will
help
you
solve
multiple
problems
yeah
understand
this
how
are
they
meeting
for
sure
once
the
tortoise
and the
## [29:00]
hare
have
entered
the
loop
and
the
hare
is
behind
the
tortoise
right
we
are
saying
that
hare
is
moving
two
nodes
at
a
time
and
the
tortoise
is
moving
at
one
at
time
so
what
is
happening
here
is
think
in
terms
of
relative
motion
in
physics
which
you
iteration
like
every
iteration
the
distance
is
getting
reduced
by
one
node
the
distance
of
the
hare
and
the
tortoise
so
hare
is
here
right
the
tortoise
is
moving
by
one
node
here
is
moving
at
2x
node
so
therefore
the
distance
is
decreasing
between
the
hair
and
the
tortoise
## [29:30]
right
so
therefore
there is
a
high
there
there is
guarantee
that
there
will
always
be
right
because
if
there's
a loop
the
here
will
be
behind
the
tortoise
right
if
there's
no
loop
the
hair
will
run
away
and
reach
there
is
no
meeting
happening
but
if
there's
a
loop
the
hair
will
be
behind
the
tortoise
which
## [30:00]
is
this
thing
clear
I
will
check
it
out
yeah
I
can
check
the
mathematical
proof
and
all
but
this
is
like
very
basic
concept
understand
like
this
think
of it
logically
right
there's
a thing
behind
you
which
is
running
after
you
and
it
is
catching
up
with
you
let's
say
okay
I
put
it
into
words
let's
## [30:30]
say
at
every
instance
of
time
right
at
every
iteration
right
the
thing
which
is
behind
you
it
is
catching
up
by
one
unit
right
so
eventually
it
would
catch
up
with
you
right
so
it
is
very
basic
yeah
cool
so
anyway
we'll
just
code
this
out
quickly
so
I
will
just
share
the
screen
and
code
this
out
this
is
the
first
part of
the problem
which
says
that
whether
you
have
a
link
list
or
not
so
we'll
have
two
pointers
so
so
this
is
## [31:00]
now
an
interesting
thing
that
we
will
do
is
we
will
learn
a
do
while
do
right
this
will
make
things
easier
for
us
okay
so
now
what
we'll
check
is
first
it
might
happen
that
we
are
traversing
over
so
in
linkless
there
are
a lot
of
h
cases
right
so
it
might
happen
the
linkless
itself
is
null
so
in
that
case
there
is
no
loop
so
the
head
is
equal
to
null
right
or
there
is
only
one
element
right
if
there
is
only
one
element
not
## [31:30]
head
actually
I
mean
let's
call
it
the
hair
yeah
so
the
head
or
the
head
next
right
if
they
are
equal
to
null
if
any
one
of
them
is
equal
to
null
we
can
just
say
there
is
no
loop
because
I
mean
if
there
is
only
one
node
right
or
if
there
no
head
dot
next
and
head
is
equal
to
head
## [32:00]
dot
next
dot
next
right
and
we
have
already
checked
that
head
dot
next
is
not
a
null
so
therefore
you
won't
run
into
any
runtime
exception
because
if
you
do
null
dot
next
it
will
result
in
an
error
because
there
is
no
note
practically
it
is
a
null
that
is
also
like
this
check
also
takes
care
of
that
so
therefore
we
the
hair
is
done
because
hair
is
running
fast
so
it
is
more
likely
to
reach
the
## [32:30]
end
of
the
link
list
so
it
will
continue
till
the
time
till
the
head
sorry
the
hair
has
reached
the
end
of
the
link
list
so
if
that's
the
case
we
can
say
there
no
loop
and
we
simply
return
false
because
it
never
met
if
that's
not
the
case
we
continue
this
while
the
hair
is
not
equal
to
twice
in
such
a
case
where
the
hair
is
equal
to
twice
then
what
we
do
is
it
will
never
go
to
this
condition
right
and
we
know
that
this
break
out
of
the
while
loop
and
it
reached
here
because
the
hair
and
the
trotwise
eventually
met
so
we
know
this
and
will
return
2
## [33:00]
that's
that simple
right
so
again
reiterating
we are
both
pointing
the
hair
and
trotwise
are
both
pointing
to
head
you
are
first
checking
if
the
hair
is
equal
to
null
that
means
there
is
the
terminal
condition
right
and
also
we
are
checking
whether
the
hair
dot
next
is
also
null
because
since
we
are
doing
head
next
so
therefore
you
have to
sanitize
for
head
next
as well
because
if
the
hair
is
not
null
but
this
code
will
break
here
right
that
is
why
you
are
sanitizing
this
right
and
in
such
a
case
if
a
null
value
is
found
that
means
there
is
no
loop
otherwise
you're
simply
increasing
the
hair
pointers
as I wish
them to be
right
and
## [33:30]
then
I'm
just
checking
if
they're
equal
I
know
I
have
to
break
out
of
the
loop
and
have
to
return
true
because
they're
in
the
twice
means
they're
met
and
if
they're
met
I
know
that
I
have
to
return
true
because
there's
a
cycle
in
the
winning
test
sharing
this
code
is
a
very
easy
code
nothing
much
nothing
fancy
for the
screen
shared
any
doubts
to the
code
if the
tortoise
is still
and the
hair
is
moving
one
node
yeah
they
will
obviously
they
## [34:00]
will
move
now
but
how
will
you
make
the
tortoise
still
that
is
your
question
how
will
you
suddenly
say
tortoise
don't
move
anymore
but
that
you
have to
understand
whether
the
hair
is
behind
the
tortoise
then
only
can
stop
but
how
would
you
figure
out
that
the
hair
is
behind
the
tortoise
how
would
## [34:30]
have
then
can
say
that
that
is
why
do
while
do
right
but
yeah
k is
the
length
of
the
cycle
like
k is
the
length
of
the
loop
as
well
right
so
k is
the
length
of
the
loop
this
cannot
be
I mean
I don't
know
whether
it
in
simple
while
do
but
if
you
do
it
in
simple
while
loop
this
will
make
matters
more
worse
and
I
don't
think
this
can
be
## [35:00]
but
here
right
which
a
simple
while
loop
does
then
in
the
very
first
instance
it
is
going
to
check
here
and
toto
is
that
equal
because
both
are
pointing
to
head
in
the
very
first
iteration
they're
going
to be
equal
you know
so
it
will
just
take
return
true
but
that
is
not
the
case
in
case
it
will
be
a
false
return
is
true
right
it
is
not
the
because
because
why
is
recursion
required
like
you
don't
need
recursion
right
unnecessary
why
would
you
use
recursion
there's
## [35:30]
nothing
much
to
the
algorithm
if
you
are not
understanding
the
algorithm
okay
anyway
we'll
stop
the
sharing
and
we
will
switch
back
to
the
iPad
okay
so
okay
so
before
jumping
on to
the
next
part
let's
take a
quick
poll
to
see if
things
are
clear
the
classes
are
nine
okay
## [36:00]
85%
says
things
are
good
so
now
the
second
part
the
second
part
of
the
question
is
that
how
do
we
find
the
start
of
the
cycle
what
is
the
starting
point
of
that
cycle
and
this
is
where
I
have
to
bring
a
little
bit
of
mathematics
which
I
don't
like
to
bring
in
DSA
but
yeah
I
have
to
because
otherwise
I
## [36:30]
have
how
I
have
to
know
how
would
you
figure
that
out
so
let's
say
there
are
a couple
of
nodes
right
there
are
a couple
of
nodes
and
this
is
the
head
so
I'm
marking
the
important
points
in red
this
is
the
head
right
this
is
the
starting
of
the
loop
## [37:00]
this
is
where
your
loop
starts
like
this
is
a
loop
start
right
and
then
you
have
a
cycle
then
you
have
a
cycle
okay
and
let's
say
there's
the
node
where
your
a
and
b
like
this
is
the
intersection
point
let's
say
where
your
hair
and
tortoise
met
this
is
the
node
where
your
hair
and
tortoise
met
and
you
have
this
node
right
I
mean
you
would
get
this
not
easily
because
if
you
see
the
head
eventually
become
## [37:30]
equal
at
some
point
right
so
this
is
that
point
right
cool
so
now
let
us
say
that
the
distance
between
the
head
and
the
loop
start
is
a
okay
let's
not
write
like
this
let's
say
let's
give
some
names
to
these
points
right
so
let's
say
this
is
defined
by
a
and
then
your
start
of
the
cycle
right
this
is
the
loop
## [38:00]
this
is
c
and
then
your
intersection
point
is
let's
say
h
okay
these
are
the
point
names
just
to
make
things
easier
easier
p
so
now
the
distance
between
the
loop
start
let's
call
it
let's
call
this
distance
as
f
okay
now
the
distance
in
the
loop
start
so
a
c
is
equal
to
f
okay
now
the
distance
between
c
and
h
but
it
from
the
starting
of
the
loop
is
the
first
intersection
point
let's
call
it
a
okay
so
ch
is
equal
to
a
right
and
then
the
distance
with
intersection
point
to
the
loop
start
right
is
let's
say
b
so
h
hf
## [38:30]
is
equal
to
b
right
now
now
what
is
the
distance
traversed
by
the
tortoise
the
distance
traversed
by
the
tortoise
can
we
figure
that
out
like
till
the
time
they
meet
when
they
both
meet
what
is
the
distance
traversed
by
the
tortoise
since
the
tortoise
was
slow
it
that
is
f
plus
a
right
and
the
## [39:00]
distance
traversed
by
the
hair
when
they
meet
is
equals
to
so
it
is
f
right
plus
a
that
is
this
part
right
we
just
saw
in
the
example
as
well
it
also
covered
this
part
as
well
that
is
b
right
and
again
a
right
so
the
tortoise
this
f
a
b
and
again
a
and
that
is
what
they
meant
right
now
so
now
I
know
that
distance
traversed
by
## [39:30]
the
tortoise
and
the
distance
traversed
by
the
hair
right
is
equals
to
2
into
the
distance
traversed
by
the
tortoise
right
makes
sense
because
the
hair
was
moving
at
a
faster
space
so
therefore
hair
traversed
2x
more
distance
traversed
by
the
tortoise
right
this
is
for sure
I
know
this
because
I
was
moving
it
making
it
move
in
such
a
way
so
can
I
say
that
so
according
to
the
equation
if I
just
substitute
this
formula
can
I
say
that
distance
traversed
by
the
hair
is
f
plus
a
plus
b
plus
a
this
## [40:00]
is
equal to
2
into
the
distance
by
the
which
is
f
a
now
equate
these
this
right
what
is
b
b
is
this
right
so
this
distance
okay
let me
again
draw
it
let me
again
draw
it
so
this
is
the
head
right
this
is
the
head
right
this
is
your
starting
of
the
loop
start
of
the
loop
right
and
then
I'm
## [40:30]
very bad at
drawing
so
forgive
me
so
this
is
the
intersection
point
right
intersection
point
so
your
this
distance
was
f
this
distance
from the
start
to the
intersection
point
this
was
a
and
what
this
means
is
that
this
distance
and
this
distance
is
always
going
to be
same
and
we
just
prove
that
using
this
formula
is
this
thing
clear
because
this
is
a
very
important
concept
you
need
to
understand
that
this
distance
and
this
distance
they
are
going
to be
equal
this
is
what
we
just
figured
out
there's
## [41:00]
a
pole
I
will
be
repeating
once
again
but
by the
time
answer
the
pole
so
see
the
distance
traversed
by the
tortoise
is
f
plus
a
right
what
is
the
hair
go back
to
this
now
so
the
hair
traversed
here
and
then
to
the
intersection
point
which
was
somewhere
around
here
right
and
what
the
hair
did
it
traversed
here
then
revolved
around
the
entire
cycle
and
then
eventually
it
met
it
here
right
so
what
I'm
trying
to
say
is
now
if
I
try
to
put
it
in
## [41:30]
loop
to
the
distance
between
the
intersection
point
to
get
back
to
the
start
of
the
loop
right
clear
okay
so
now
what
does
mean
is
to
find
## [42:00]
out
the
starting
point
we
know
the
head
we have
the
head
with us
it
was
given to
us
in
the
question
right
we
have
the
intersection
point
because
that's
where
the
hair
and the
trottoise
have met
right
so
now
what
we'll do
is
we know
the
head
we
know
the
intersection
point
we
can
station
two
pointers
here
again
like
one
pointer
is
already
stationed
here
and
you
can
make
the
other
pointer
station
to
the
head
and
let
them
move
towards
each
other
one
node
at
time
same
speed
and since
this
distance
and
this
distance
is
the
same
and
## [42:30]
they
are
both
moving
at
the
same
speed
can
we
say
they
meet
here
and
when
we
meet
we
put
this
head
pointer
here
and
let's
say
this
pointer
let's
give
it
pointer
one
and
let's
say
pointer
two
right
this
is
the
intersection
point
this
is
where
they
met
right
and
this
is
the
a
pointer
right
so
now
p1 moves
here
p2 moves
here
at
this
node
p1 moves
at
this
node
then
the
next
node
p1
moves
here
p2
moves
here
right
and
then
eventually
they
both
meet
up
here
and
it
is
very
## [43:00]
simple
because
you
see
the
distance
the
distance
from
2
to
0
is
1
to
3
nodes
and
the
distance
from
this
to
this
is
1
2
3
nodes
and
that
is
why
if
what
## [43:30]
is
the
p1
p2
part
identity
p1
p2
is
very
simple
like
think
about
this
like
you
can
take
an
example
and
solve
this
at
home
what
I'm
trying
to
say
is
like
I
know
the
two
distances
that
are
going
to
traverse
like
p1
is
going
to
traverse
some
distance
and
p2
is
going
to
some
distance
and
both
the
same
distance
equal
distances
so
equal
distance
equals
speed
time
so
## [44:00]
obviously
it
is
moving
2x
distance
of
twice
isn't
it
because
there
is
moving
at
2x
speed
right
so
therefore
it
will
move
2x
distance
right
because
time
is
constant
right
time
is
an
unit
time
at
every
instance
you
can
consider
time
as
an
iteration
over
here
right
but
every
iteration
the
hair
is
moving
2x
2x
nodes
right
so
therefore
it
is
obviously
these
are
basic
concepts
speed
so
I
don't
know
how to
explain
in
such
granular
level
but
just
try
to
think
since
the
hair
is
moving
at
2x
speed
then
dot
y
at
every
instant
of
time
and
every
iteration
so
therefore
the
distance
is
obviously
going
to be
twice
cool
## [44:30]
84%
says
things
are
clear
so
now
we
code
so
the
code
the
first
part
is
going
to be
like
let me
show
this
the
first
part
is
the
time
complexity
for
finding
the
starters
whatever
the
time
complexity
we
had
plus
o
f
and
f
being
f
or
b
whatever
you
choose
to
determine
because
we
are
traversing
one
extra
distance
right
so
that
is
it
okay
cool
so
now
having
said
## [45:00]
that
we
have to
return
the
starting
of
the
loop
so
the
first
part
is
going
to be
exactly
the
same
where
we
detecting
the
loop
so
copy
paste
where
is
the
code
so
copy
paste
the
first
part
of
the
code
because
this
part
is
going
to
be
the
same
right
because
it
might
happen
that
there
is
no
cycle
at
all
and
in
that
case
we
have
to
return
null
that's
it
because
there
is
no
cycle
so
that
means
there
is
no
starting
cycle
so
in
that
case
there
is
null
that
is
taken
by
this
code
so
all
## [45:30]
is
we
will
make
the
one
pointer
point
two
like
we
can
take
two
more
pointers
p
one
p
two
but
I
am
trying
to
do
is
I
am
trying
to
reuse
these
pointers
itself
so
I
## [46:00]
can
either
return
the
.wise
up
to
you
I
choose
to
return
the
head
and
that's
it
because
they
will
eventually
meet
and
whenever
they
meet
they
will
come
out
of
the
while
loop
and
this
exactly
will
give
you
the
start
of
the
name
list
okay
what is
the
compiler
short
choice
okay
okay
we
submit
it
done
code
passes
I'll
paste
the
code
that's
it
this
is
the
code
oh
sorry
I forgot
to share
the screen
I'm so
## [46:30]
sorry
but I
will
explain
the
code
don't
worry
it's
not
a
easy
code
okay
so
see
this
part
of
the
code
this
part
of
the
code
I
remove
okay
and
what
was
the
other
part
was
the
previous
code
this
was
returning
a
false
okay
if
you
don't
it
might
happen
that
the
link
doesn't
have
any
cycle
right
so
in
that
case
what
you
would
return
you
would
return
a
null
node
because
that
means
there
is
no
node
which
is
the
start
of
the
loop
because
there
no
loop
right
makes
sense
now
once
I'm here
once
I'm here
it
means
I
have
the
hair
and
there
there
there
is
right
I
have
to
so
what
I
will
do
is
I
## [47:00]
will
make
the
hair
point
to
the
head
I
can
use
a
p1
p2
pointer
but
I'm
just
using
the
hair
and
tortoise
that's
what
I'm
cool
is
## [47:30]
this
thing
clear
here
guys
the
code
is
clear
which
part
you
want
me
to
screen
once
again
if
there
are
certain
things
you
are
not
able
to
understand
and
this
is
a
general
thing
it
it's
fine
not
everything
## [48:00]
you
will
get
the
first
instance
because
not
everyone
starts
from
the
same
place
right
I
understand
it
spend
some
time
after
the
class
rewatch
the
videos
and
then
you
will
be able
to
figure
things
out
and
in
spite of
that
I
think
there are
multiple
tutorials
doing
the
round
and
you're
still
not
able to
text me
on
Instagram
and I
try to
help you as
as much as I can
can.
But yeah I
I think this
should be
fair enough
I think 80%
of the
class
says that
things are
good
which formula
are we
talking about
okay so
long time
back I
written a
medium
article
okay
so I'm
just sharing
that in the
## [48:30]
group
so in case
you don't
want to
revise the
videos
you can
give it
a go
so if you
don't want
to go to
the videos
go to
this
medium
article
whatever
I taught
is there
in this
caption
in this
medium
article
with the
help of
an
example
right
I took
help
of
this
medium
this
was
shared
by me
I wrote
this
article
around
four years
back
when I was
interviewing
because
a couple
of
these
things
like
at that
point
in
time
when I
created
this
article
there
were
a couple
of
resources
which
was
sharing
the
algorithm
video
but
they were
not
really
explaining
why
they
would
meet
at the start
of the
loop
if I
start
from
the
intersection
point
why
is
the
algorithm
working
basically
this is
## [49:00]
all my
mathematical
group
that I
came up
with
at that
time
and that's
what I
shared
in today's
class
if you
want to
revise
it
this is
the
article
this is
something
that I
wrote
four years
back
I
didn't
get a
question
find the
## [49:30]
starting
point
I
told you
right
so
it
comes
from
the
mathematical
insight
where
we
just
prove
that
those
distances
are
equal
right
so
we
just
saw
that
this
distance
and
this
distance
are
equal
f
is
equal
to
b
right
so
now
f
is
equal
to
b
that
means
what
if
I
have
a
pointer
station
at
here
and
they're
both
moving
towards
each
other
at
the
same
speed
so
I
am
very
sure
they
are
moving
towards
each
other
cool
next
problem
is
another
such
problem
it's
a
very
different
problem
than
these
## [50:00]
fast and
slow
pointer
problems
because
under
this
fast and
slow
pointer
you
would
find
a lot
of
problems
like
one
of
the
problems
like
I
would
give
you
for
homework
is
finding
the
middle
of
the
link
list
without
finding
the
length
of
the
link
this
is
problem
is
probably
asked
in
a lot
of
companies
and
it's
meta
and
Amazon
favorite
question
even
Microsoft
asks
questions
sometimes
and
very
commonly
## [50:30]
asked
in
the
problem
right
so
this
link
list
is
different
on
the
other
link
list
like
normally
a
single
link
list
what
happens
is
you
have
a
data
right
and
you
have
the
next
pointer
like
next
pointer
that
means
that
which
note
your
link
list
is
pointing
to
next
right
that
is
what
is
next
pointer
all
about
here
this
node
in
this
thing
this
special
type
of
link
list
you
will
have
another
pointer
called
the
random
pointer
and
this
random
pointer
can
literally
point
to
any
node
okay
so
let me
take
an
example
for
it
right
so
let's
say
that
this
## [51:00]
is
the
node 7
right
and
this
is
pointing
the
next
pointer
the
next
pointer
is
pointing
to
a
node
13
and
then
you
again
have
the
next
and
the
random
pointer
again
the
random
pointer
can
point
to
any
node
the
next
pointer
will
always
point
to
the
next
node
right
so
then
you
have
this
node
which
is
pointing
to
this
11
and
then
you
## [51:30]
points
to
null
which
is
like
the
end
of
the
length
list
okay
now
let's
take
a
look
at
the
random
pointers
that
we
are
pointing
to
so
all
this
while
you
are
looking at
the
next
pointers
and the
next
pointers
we're
pointing
like
a
normal
length
list
does
but
what
a
random
pointer
will
do
this
random
point
of
7
this
first
note
it
is
pointing
to
null
it
is
directly
pointing
## [52:00]
my
random
pointer
is
also
pointing
to
7
right
so
this
is
random
right
I mean
this
random
pointer
can
point
to
any
of
the
nodes
in
the
link
list
or
it
can
point
to
null
as well
but
the
next
pointer
will
always
point
to
the
next
node
in
the
link
list
right
now
the
question
is
that
make
a
deep
copy
make
a
clone
of
this
link
list
make
a
clone
## [52:30]
of
this
link
list
that
that's
the
question
that's
exactly
the
question
is
you
have
to
make
a
clone
of
this
link
list
including
keeping
intact
all
the
next
and
the
random
pointers
as
it
is
right
and
you
have
to
return
the
head
of
the
new
cloned
link
list
and
the
copy
should
be
a
deep
copy
right
so
how
do you
clone
this
screen
I have
now
a
feeling
I'm
not sharing
the
screen
anyway
so
now
let's
forget
about
the
random
pointers
if
you
have
a
normal
link
list
like
7
13
and
then
11
10
and
stuff
like
that
right
1
and
null
right
how
would
you
clone
this
link
list
it's
very
easy
right
what
you
would
## [53:00]
do
is
you
would
create
a
node
head
like
a
new
head
is
equal to
new
node
right
which
will
contain
the value
of your
head
right
head
head
right
and
then
this
will
basically
create
a
copy
and
then
what
you
would
do
is
while
head
not
equals
to
null
you
will
keep
on
doing
stuff
like
new
so
while
head
dot
next
basically
while
head
dot
next
not
equals
to
null
yeah
so
new
head
dot
next
is
equals
to
## [53:30]
new
node
head
dot
next
and
then
you
would
be
doing
new
node
is
equals
to
head
dot
next
and
head
is
equals
to
head
dot
next
something
like
that
new
head
new
node
it's
a
new
head
I mean
basically
get my
point
right
new
head
is
equals
to
new
head
dot
next
and
basically
what I'm
doing is
I'm creating
a new
linked list
on the go
that's what
I'm doing
like I'm traversing
this linked list
and at each
traversal at each
node I'm creating
a copy
and making it
linked to the
new
linked list
that I'm
forming
and at the end
I'm returning
## [54:00]
into the
next
node
right
this is
very
straightforward
if this is
clear to you
if this is
clear to you
let's figure
out that
how will you
what are the
problems that
comes when
the random
pointer comes
into picture
right
because now
you don't have
just a simple
normal linked
list
you have a
random
pointer node
as well
right
so the problem
that arises
if you just
follow with this
algorithm is
let's say
you're at 7
you're just
reversing this
linked list
as it is
you start
from 7
and you create
## [54:30]
the 7
node
right
you create
a copy
of this
7
node
now what
you do
is you
move to
13
and you
create a
copy of
13
fair enough
right
you make
a copy
of 13
right
and you
make this
7
point to
13
right
but hang
on
your 7's
random
points to
null
and that is
fine
you make
it
point to
null
as well
that's
not an
issue
okay
now you're
hit here
right
okay
you're hit
here
and now
your random
now your next
is pointing
to 11
right
so you make
this
you make
this 11
right
you make
this
no
that's
fine
but 13
## [55:00]
is random
13's
random
points to
7
which is
also fine
you make
it
point to
7
right
fair enough
but when
you're at
11
right
where is
your 11
pointing at
okay
let's not
get there
let's try
to understand
this
let's say
instead of
your 13
pointing to
7
let's say
your 13's
random
pointer
points to
last
node
right
your 13's
random
pointer
points to
the last
node
which is
1
so in
that case
when you're
at 13
when you're
processing
this node
you have
not created
created
## [55:30]
here
because
you have
not
reached
to
this
node
yet
so how
would
you
create
that
node
right
because
you're
traversing
one by
one
right
and
it is fine
if you're
just
creating
according to
the next
variable
because
next
is in a
loop
right
I mean
it is
in linear
fashion
right
it's
one
by
one
so you
can
do
that
pretty
easy
but
a random
pointer
can point
anywhere
like
your
first
when
you're
at
first
node
your
random
pointer
can
literally
point
to
the
last
node
and
your
last
node
is
not
even
encountered
that
last
node
therefore
your
last
node
is
not
created
in
memory
so how
would
you
link
your
random
pointer
to
the
## [56:00]
keep
on
adding
the
linking
those
two
nodes
because
a
random
pointer
can
literally
point
to
any
node
in
the
link
list
and
it
can
be
in
random
fashion
and
you
cannot
create
that
link
list
on
the
go
so
how
would
you
come
up
with
a
solution
so
how
would
you
## [56:30]
just a second
## [57:00]
okay
so
let's
see
what
people
are
saying
so
## [57:30]
hash
map
I
will
give
you
the
link
of
the
problem
like
link
to
the
problem
once
right
you
will
understand
first
create
normal
link
list
with
random
as
null
and
then
fix
all
random
good
start
so
if
I
create
all
the
normal
link
list
then
so
you
are
saying
basically
okay
let me
create
the
link
list
as
it
is
right
let me
create
the
link
list
as
it
is
my
next
is
pointing
to
whatever
it
is
supposed
to
be
right
and
the
link
list
is
in
place
the
only
problem
is
my
random
pointer
now
let's
say
my
7
## [58:00]
random
pointer
is
pointing
to
this
node
right
how
would
you
get
the
memory
address
of
this
node
how
will
you
make
it
point
to
this
node
that's
fine
like
we
know
this
node
all
these
nodes
are
created
you
have
already
created
this
node
in
the
first
pass
fair
enough
but
now
you
are
seeing
here
your
random
pointer
so
now
what
is
happening
is
there
two
nodes
it's
very
important
to
understand
here
this
is
no
day
right
this
is
point
to
13
this
point
to 11
this
is
pointing
to 2
let
me
take
this
and
this
is
the
original
node
and
let's
say
this
is
the
copied
node
so
now
what
I
have
done
## [58:30]
is
I
have
let me
mark it
in green
let me
mark it
in some
other
this is
the
copied
node
the
green
ones
so
7
13
11
2
so
the next
term
is being
marked
right
so
now
again
you
go
here
right
and
you
are
saying
ok
chalo
next
is
sorted
we
random
and
random
is
pointing
to
let's
say
this
node
2
now
you
are
standing
at
here
ok
so
you
are
saying
random
is
pointing
to
2
but
what
is
the
corresponding
copied
address
of
2
how
would
you
know
that
why
programmatically
you
have
to
know
that
because
this
means
that
## [59:00]
this
should
point
like
this
should
point
to
2
so
you
have
this
original
node
and
you
are
seeing
this
which
is
2
so
now
how
could
you
figure
out
what
is
the
corresponding
memory
address
for
the
copied
node
of
2
how
to
understand
this
node
that
means
that
is
this
node
the
corresponding
copied
node
of
this
node
is
this
node
for
this
node
I
have
to
make
it
point
to
2
you
have
to
know
this
as
well
now
how
to
get
this
information
right
right
yeah
exactly
you can
get
## [59:30]
node
this
is
my
original
node
this
is
my
copied
node
you
can
maintain
a
key
value
here
so
now
once
you
are
done
doing
the
next
right
once
you're
done
fixing
the
next
and
you've
created
the
copy
of
the
nodes
all
you
## [60:00]
the
memory
address
of
7
like
the
original
node
as
the
key
and
the
memory
address
of
the
copied
note
as
the
value
that's
it
okay
so
what I
will
be doing
is
whenever
I
will
be
creating
the
copied
notes
right
and
then
what
I
will
be
doing
is
I
would
be
saying
key
okay
add
them
to
hash
map
make
this
an
entry
key
for
7
this
is
the
copy
node
address
for
13
this
is
the
copy
node
address
so
now
when
I
will
be
doing
the
random
mappings
## [60:30]
that
for
7
it
is
pointing
to
2
so
I
just
## [61:00]
to
break
your
heart
it
is
not
the
optimal
solution
I
know
this
will
come
up
easily
if
you
are
practicing
but
to
break
your
heart
this
is
not
the
optimal
solution
so
then
the
question
is
that
## [61:30]
how
would
you
solve
this
right
we
know
one
thing
for
sure
we
need
to
store
we
need
to
somehow
manage
like
the
mappings
right
we
need
to
know
okay
for
7
the
copied
node
address
7
or
13
the
copied
node
address
is
maybe
this
13
for
11
the
copied
node
address
is
this
11
right
so
how
would
you
like
how
would
you
basically
take care
of it
like
you can't
use a
hash
map
the
reason
is
if
## [62:00]
you
are
using
a
hash
map
you
are
taking
an
on
space
right
you
have
to
do
it
in
constant
space
the
time
complexity
will
remain
the
same
time complexity is o that's fine two traversals that is still o that is n is the length of the
length of the length of the length but when you are using a hash map you are taking an extra space
o which is fine but the thing is you can't use a hash map that's it the interview will tell you
you can't use a hash map uh you cannot take an extra space or an extra memory head so this
don't worry kalyan you're still getting smart you came up with the solution which is nice
here was that but yeah okay let me just go through it let me go to the solution
## [62:30]
so we have to understand first key by hash map that's fine but still we cannot get away with
without with the fact that we need to have some sort of mapping okay we need to know okay for this 7
this is our copy note for this 13 this is our copy this is our copied note right for 11 this is our
corresponding memory address of the 11 of this note right we can't use a hash map fair enough but still
how can we how can we store this mapping or how can we know magically that hey for 7 this is my copied
## [63:00]
memory address so this is my cloned note so for that what we'll do is solution is very very interesting
right it blew my mind when i saw it so let's say this is 7 this is 11 this is 2 and this is 3.
like let's take this note okay we'll have the next random pointers random pointers it will just
probably put you off okay so now what i will do is what i will do is this is the original note you know
what i will do i will create my cloned node so let me just write first write the original notes so
7 11 2 and 3 right so what i would be doing is i would be creating the cloned nodes exactly after
## [63:30]
my original notes and make it point to this like this so basically all my clone nodes which i'm
marking in red will be created exactly after the original node and i will create a link list that looks
exactly like this right since we have 7 pointing to 11 now 7 will point to its cloned node right now
and the clone node will be in 0.11 basically think like this i'm inserting a 7 i'm inserting
the clone node just after this in the middle of the students and that's exactly this new link list
## [64:00]
will look like but remember we can't change the link list so we have to like again uh decouple
these two links which we will see later how we do it like that's that's going to be simple
but what happens now is what happens now is that now once i have done this cloned node once i've
done this clone once i've created the clone node exactly after the original node now if let's say
seven now let me take a new uh color and let's say now let's say seven says key i point to three my
random node point random pointer points to three now previously what a problem that i was facing was
that i had no idea where the clone node or what is the memory address of three or the clone node of
## [64:30]
three like where this what is the corresponding cloned node of three but where is the clone node of three
that i created i don't have the memory address with me so i was asking my hash map that hey hash map give me the clone
node memory address of three right but now i'm i cannot use a hash map so therefore what i can say
from here is i know the clone node of three will always be equals to clone node of three will always
be equals to original node of three dot next because i created the node in such a way right i created
the clone in such a way but the clone node will always be next to the original node so now if i see
that my seven if my seven is pointing to three and by the by the by the way seven this seven is the
## [65:00]
original node right and my seven original node of seven the random pointer points to three which is the
original node right because we are just now traversing the original nodes right and we see okay seven is
the original node responding to the original three then what we have to do is what we have to do is
we have to make the random pointer of this node we have to make the random pointer of this node that
is a clone node how will you get the clone node of seven you will get the clone node of seven by just
doing a clone dot next right so we'll make the random pointer so what i'm trying to say is if i am at
this node right if i have this node let's call it temp so my temp dot next that is my what is my temp dot next
## [65:30]
temp dot next is this node that is my clone node and i'm trying to set the random pointer of my clone node so temp dot next dot random i'm trying to set the random
set the random pointer of my clone node that will be equals to that will be equals to my temp uh dot
random that means now i'm going to temp dot random that means this node right it is this node that is
the original node temp dot random dot next is this equation clear this is the heart of the problem this
equation is the heart of the problem what i'm doing is i'm saying okay let me let me like write it like
original that will make it more easier so original node dot next that means i'm trying to set the clone nodes random pointer to
## [66:00]
the random pointer of this three that means i'm trying to set this seven to this three that's what i'm
trying to do because this seven points to three so therefore i'm trying to set this seven to three
right so therefore what i'm doing is original dot random now i'm going to original dot random which
is the original dot random is three and i know what is the cloned node of this pointer that is dot next
that i can easily get next up from next because i know that my clone node always dies to the next of
my origin right so i can have a pattern and i don't need the hash mark so this will solve my problem
i'm setting the original nodes sorry the random nodes original nodes so i will anyway do a clone when i
will be doing one pass right where i will be inserting my clone nodes just after my original nodes that will be just a simple link list node
## [66:30]
intersection between two nodes right and then you will be doing this setting the random pointer and the
third step will be decoupling the nodes that is also very simple you just once you're done with setting
the random pointers the third step will be like making your nodes point to this node point to this
original node point into this that can easily be achieved by doing original dot next is equals to
original dot next dot next i will just quickly go to the code before i ask uh i will not code the problem
yeah anyway i don't have the time to code this problem but what i will do is let me see if i have it in
## [67:00]
submission i think i solved this problem somewhere yeah so i will just quickly share the screen and
i will just go to the code you guys will code this out again um so we'll just quickly see what we did
so this is the problem right and you'll see that what i'm initially doing is if head is null and returning
that's pretty simple right then what i'm doing is i'm just creating this new node just next to my this
is exactly what it is doing i'm creating the new node just next to the original node right so the clone node
so the clone node will be always next to the original node this is what exactly this part is doing then
## [67:30]
this part is all about setting the random pointers this part is all about setting the random pointers
right so this you will see t dot random is going to order random right and then the last part is about
decoupling so these are the three parts of the problem i would highly recommend you to code this
out on your own right but the three parts of this problem one is in creating the clone nodes and
making them insert right after the original node right then setting the random pointers using the formula
which i just showed you and third part is decoupling the original nodes and the clone nodes and it should be
fairly straightforward cool okay i i coded it way back in 2020 at that time i used to give
like very bad uh variable names so that's the reason i'm not giving this quote to you so yeah i would
## [68:00]
ask you to quote this out on your own so yeah any doubts but did you like the solution how many of
you found this interesting because i found this problem very interesting and also i feel let me know if
if things are not yet practice a lot of fast and slow pointed guys this problem is one other problem
but it is very very important problem it's a very very important problem uh but practice all the
fast and slow-pointed problems fast and slow-pointed problems is popular problems i i will anyway i'm
## [68:30]
thinking of covering another class on linked list middle of linked list reorder list these are some of the
problems you can solve uh today you can go to the lectures and yeah uh today mostly we covered two
problems copy list with random pointer another problem was we learned about we actually solved
three problems uh detecting loop in the link list and then figuring out the starting of the link list
and then this problem so yeah found interesting link list is actually a very boring topic in my sound
but yeah there are a couple of problems that you just blow your mind so yeah so it is not that easy to
## [69:00]
come up with a solution without a general hash map right but these type of problems since the different
patterns of problems they would open new ideas into our head right so like try to understand intuition why did
we did this the problem was with we are facing is we needed that memory address we needed that mapping
between the original node and the clone node right that was the general intuition right so for that
we are not able to create a hash map we had the constraints that no interview would tell you
don't create the hash map do this without a hash map right and then you have to do this without
an extra space so now you have this constraint but you need the mapping somehow now how will you gain
this mapping so the answer is very simple you get create that note just next to the next to the
original node so now you have a clear-cut mapping right the clear-cut mapping is that you don't need to
## [69:30]
depend on the hash map but you just need to the clone node will always be next to your original node and that's where you get hold of the clone node that is the note
that's not going to fail when you have duplicate nodes why no no duplicate node see you have to
understand the memory address would be unique right so we would be hashing based on memory
addresses not the data okay so the data would be you i think you are probably confusing data
with the memory address you'll be hashing on the memory addresses
and anyway if you do uh just create a hash map of nodes it would anyway take the memory address
because that's what it does that's that's what it does you don't even have to overwrite the
## [70:00]
equality and the hash code function which i was talking about at the start of the class right because
invariably if you don't overwrite the equals and hashed hash code method uh it takes the object class
method it and then the hashing works is where it works is it takes a memory address and that's
what you really want to do you want to hash on the memory address because memory addresses are going
to be unique for all the nodes okay cool again i will let you tell you okay don't uh copy this code
or don't try to emulate this code because this code is shit i quoted it around four five years back so
yeah cool i think i was able to clear most of the doubts a couple of things we learned i think today was an
## [70:30]
exhaustive class where we learned a couple of mathematical concepts to prove you give you the
intuitions i try very hard to normally not just give you the algorithms uh but also to explain the
intuitions you know uh because that's very important you know that's that's very important
um you will get the algorithms anywhere right but understanding intuition when the algorithm is very
important because if you don't understand intuition when the algorithm will always end up mugging up and
if there are any variants of this problem or a very similar problem which is very similar to this
you won't be able to come up with that approach right so that is why it's very important that uh you
understand intuition by the algorithm so that you can apply to other problems as well and that's why that's how you learn and improve your problems on this case
## [71:00]
uh anyway uh decoupling is going to be easy right decoupling is very similar to
it's easy right i mean it's there's nothing right i mean you basically do a no walk you just keep one
notes that's it right because now you want your original notes to point to the notes as it is right
so you're skipping the clone mode and that is why you're doing a node out next original notes next
will now point to o.next.next because the o.next.next will contain another original node because the o.next will
contain the clone node let's draw an example uh or revisit the recording and you would get to know okay cool i think
we are done um we'll end the class over here uh so we'll continue on monday we'll see if you continue with linked list i will let you know if i can get some
more questions on linked list usually you have like in linked list you have the most important
## [71:30]
for paradigm is the past and the slow pointers and a couple of other problems here and there
uh i think a couple of one or two important problems as well which we didn't touch we'll see
if we would like to do that i would like to give that as homework and otherwise we'll start with some
new topic uh you'll see you'll see that i'll let you know uh in due course of time um by the way if you
have any issues with the recordings and any other stuff related to the class please comment it down and
discord i think herkulat's team will take care of it they will be more than happy to take care of it
okay good night good good night guys i will see you on monday till then stay safe goodbye and keep
practicing and uh yeah i mean you can always reach out to me this is my instagram if you are reaching
## [72:00]
out to me just like make sure you are coming up with a specific doubt and you are uh this is my
instagram and see what you can take a note of this id and uh yeah i mean mention that uh you are coming
from heartbeat as good because i don't reply i don't get the chance to reply to all of the people
right there's a lot of so many things over there cool uh that's it guys uh bye good night take care thanks
yeah yeah i mean even if i forgot about just you please staying in the discord room they will take
care of it i will anyway i keep them telling every day but yeah
