# DSA-3-Functions

## [00:00]
if we wanted to print two stars we did this now here we have to print m number
of stars we have to print m stars so first let's take the input m from the
user now to print m number of stars we can again write a loop which that loop
will print a star only once so we can write a loop here for j equal to 1 j
less than equal to m j plus plus and we print a star that's how we can print m
## [00:30]
number of stars and do a handle here so let's test for some test cases let's
check for five cross seven yes so we have five rows and in every row we have seven
stars perfect let's try for someone else let's try for six three we have six
## [01:00]
rows and in every row we have three number of stars
so instead of hard coding key we have to print let's say two or maybe four stars what we have
did we have to print m stars so we cannot do this directly we have to use a loop for this
perfect so this m stars is same as printing a rectangle so this gives us number of rows number of rows this
gives us number of columns so here we have five rows one two three four five and we have seven columns one two three four five six seven
## [01:30]
let's go and submit this as well so two stars is accepted let's submit m stars as well
so these two three problems were fairly simple i hope everyone now knows how to solve this
## [02:00]
let's move to the next set of problems
next problem is square now in rectangle what we had we had two dimensions n and m in square we will have only one dimension given to us yes and here the number of rows will be equal to number of columns
yes yes so if we have to print a square what we should change now in every row how many stars we should print
should print exactly n number of stars print exactly n number of stars so if it is a square we will get just one input now and in every row we have to print n number of stars so we write a loop for that
## [02:30]
and hence we are done only one input is enough let's run this so we get a five cross five square six cross case square
great so that's how we can print rectangle square two stars four stars now let's move to the next set of questions that is here parameter
## [03:00]
now if you look into this pattern see what is happening what is happening right let's copy one of the patterns and let's try to analyze this
so here n is given as five there are five rows okay so when we are on the first row how many stars we have to print guys how many stars we have to print in the first row to print only one star
## [03:30]
when we are on the second row we have to print two stars when we are on the third row we have to print three stars when we are on the fourth row we have to print four stars
five stars when we are on the fifth row we have to print five stars so can we generalize and say if we are on any row i for any row i we have to print how many stars we have to print exactly i stars we have to print exactly i stars
## [04:00]
yes so first row yes so first row one star second row two stars three row third row three stars fourth row four stars fifth row five stars that's it okay now instead of printing n stars fixed stars for every row what we have to do here is when i is one one star i is two two stars i is three three stars and so on so we have to run a look that will print i number of stars that will print i number of stars that will print i number of stars
## [04:30]
that's it hence we get this pyramid we have discussed about this in the live session also you can go through that also okay that's how we can solve the pyramid problem
## [05:00]
this should also work this works let's move to the next one after this we have this inverted pyramid now if you relate this question with the previous one it is exactly same as the previous one but it's just in the reverse order just in the reverse order now we have to print this row first then we have to print the second last row
## [05:30]
the second last row then the third last row and so on yes so instead of here in the same question in this code itself the code for this was for i equal to 1 i less than equal to n i plus plus and
then inside we were printing i number of stars
## [06:00]
see out a star here and then do an end
now we have to print the third row then we have to print the third row then print the third row then print the second row what we can do we can just reverse this loop we can just reverse this loop we can just reverse the outer loop
## [06:30]
so now we can say first print the last row first print this fifth row so initially n here is equal to 5 so 5 stars will be printed perfect then this will be decreased to 4 then 4 stars will get printed like this then 3 stars then 2 stars then 1 stars hence we got the pyramid
## [07:00]
hence we got the pyramid in the inverted fashion that's it so if we want to invert any shape if we want to invert any shape just reverse the outer loop just reverse the outer loop that's it so if you have to make this inverted just reverse the loop from n to 1 that's it that's how we can simply solve this okay let's submit this as well
## [07:30]
so let's submit this as well
inverted pyramid
this also works
next one is square we just discussed how we can print square nothing very complex just quickly write the code for square for square there will be n number of rows so we need a loop for this
## [08:00]
so we need a loop for this and in every row we have to print n number of stars so we need a loop that will run for n number of times
out star and then do a pindle this will give the square to us
this also works
## [08:30]
this also works great
now next concept that we will discuss is that how we can make any shape hollow okay
now we had a square right we had a square the code for square was fairly simple
we had a square the code for square was fairly simple for i equal to 1 i less than equal to n i plus plus for j equal to 1 j less than equal to n j plus plus c out star and then do a end
## [09:00]
to print the square
to print the square
right okay
now
our goal is to make this shape hollow right
so this trick you can apply anywhere now to make any shape hollow first step is to draw the complete shape
## [09:30]
draw the complete shape that you already know that is the square you already know how to create a square yes
now if you want to make this hollow if you want to make this hollow what will happen in hollow is you are only concerned about the boundary elements
only the boundary elements should be star let's see if i have it here yes so now only the boundary elements are stars except all of them are what all of them are spaces blank spaces
## [10:00]
right so we are only concerned about the boundary points right now we should only print only print star at the boundary
## [10:30]
figure out the boundary
figuring out boundary is pretty simple okay
so boundary points are nothing but
first ways that you can look from the shape
that this is i equal to 1
this is the first row
everyone has i equal to 1
or i equal to n
or j equal to 1
or j equal to 1
or j equal to 1
or j equal to n
yes
this is one of the ways to look at
## [11:00]
simpler way can be
once you have written the code for the complete shape
your boundary points will be nothing but these only
i equal to 1
i equal to n
j equal to 1
j equal to n
that's it
just focus on your code only
and this will give you the answer
no need to look at the shape
and figure out from here
you can directly figure this out
figure out the boundary
from the code
## [11:30]
of the complete shape
okay
so first draw the complete shape
then only print at the boundary
okay
so if i have to make this hollow
what you should do
we know that boundary will be
we can say boundary will be
if i is equal to 1
or i is equal to n
or j is equal to 1
or j is equal to 1
or j is equal to 1
## [12:00]
right
so this will be the boundary
so at the boundary print a star
otherwise if it is not the boundary then what we should do
then we should be printing a space here
we should be printing a space here
that's it
that's how we can make any shape hollow
by adding this condition
## [12:30]
that if we are at the boundary
print a star
otherwise print a space
how do we know which are the boundary points
just look at the loop
just look at the loops
the corner points
the starting and ending points
will be your boundary points
that's it
let's write the code for this now
now to make this hollow
i will just focus on the boundary point
so if i is 1
or if i is n
if j is 1
or j is n
## [13:00]
otherwise print a space
that's it
right
now we are only printing the stars at the boundaries
at all other places we are just printing spaces
that's it
great
now next one is hollow rectangle
## [13:30]
so if we want to make rectangle hollow
if we want to make rectangle hollow
the first step is to draw a rectangle
so first let's make a rectangle
so that will be n cross m
so in every row we must print m number of stars
## [14:00]
so that's how we can draw a rectangle
a normal rectangle
okay
so 5 cross 5, 6 cross 9
let's make this
so getting the normal rectangle
now to make this rectangle hollow
what we should do
just focus on the boundary points
so we can say
if i is 1
or i is n
or if j is 1
or j is m
or j is m
## [14:30]
check it is m
m is the boundary point
we print a star
otherwise we print a space
that's it
that's how we can make rectangle hollow as well
okay
let's submit this code
## [15:00]
great
great
now we know how we can draw basic shapes like square rectangle and pyramid
and how we can make them hollow as well
if we had to make pyramid hollow
so pyramid code was something like this
star then do this
## [15:30]
this will print the pyramid for us
let's remove this second input from here
we don't need m now
now if we want to make this pyramid hollow
again focus on the boundary points
boundary points are
if i is 1
or if i is n
or j is 1
or j is i
## [16:00]
then print a star
otherwise print a space
that's it
that's how we can make this shape hollow as well
check it
let's submit
do we have this question?
i don't think we have this question
no worries
what is this triangle?
let's see what is this triangle
okay
now we have to learn
## [16:30]
about the next set of patterns
we have solved till hollow rectangle
now let's move ahead
okay
alright
hollow rectangle we can do
square we can do
okay
we have discussed about this also in the class
that how we can draw a numbered rectangle
okay
so now to draw any pattern which has numbers
or they have let's say characters
## [17:00]
okay
the rule is very simple
what is that rule
first
draw the star pattern
so if i have to draw the star pattern for this
what we can do
so i need
1,2,3,4,5,6,7
you just replace everything with a star
this is a star, star, star, star
maybe i should use other color
star, star
so we
you can see we have 7 here
7 times 1, 7 times 2, 7 times 3
so if we replace everything with a star
## [17:30]
so if we replace everything with a star
star pattern will look something like this
can we easily draw this star pattern
yes we can easily draw this star pattern
it's a normal rectangle
it's a normal rectangle
so take two inputs
go tell m
print a star
that's it
7,6,9
that's how we can draw a normal rectangle
yes
now the next task is
## [18:00]
to replace
these stars with these numbers
let's see what is happening
when i is equal to 1
we are printing 1
when i is equal to 2
we are printing 2
when i is equal to 3
## [18:30]
we are printing 3
when i is equal to 4
we are printing 4
when i is equal to 5
we are printing 5
so can we say
instead of printing star everywhere
we can just print the value of i
we can just print the value of i
yes
that's it
so this thing is pretty simple
just make this i
and we get this numbered pattern
so first focus should always be
to draw the star pattern
## [19:00]
because going from this star pattern
to this is pretty simple
yes
the hard part is to draw this star pattern
let's see one more
now if you look at this one
again we can draw the star pattern very easily
we have the code for this
yes
now let's see how we can replace this star with these numbers
when i is equal to 1
what we are printing
## [19:30]
we are printing
1,2,3,4,5,6,7
when i is equal to 2
what we are printing
again the same thing
when i is 3
again we print the same thing
and so on
so whatever we print
does not depend upon i
it doesn't depend upon i
are we just printing
1,2,7 everywhere
what is this
it is exactly the column number
right
so j will behave like this
j will go from 1,2,7
1,2,7
1,2,7
1,2,m
right
## [20:00]
so now instead of printing i
what we should print
we should print a j
and we will get our required part
that's it
next one we have is
we have to print
instead of numbers
we have to print the characters
a b c d e f g
a b c d e f g
so if you look it is
same as the previous one
just instead of numbers
## [20:30]
we have this a b c d right
so when i is equal to 1
we print from a to g
when i is 2
again we print from a to g
i is 3
we again print from a to g
so whatever we are printing
does not depend upon i
we do not depend on i
right
in every row we are starting with a
then we increase print b
then we increase print c
increase print d
and so on
so what we can do
here we can start with a
## [21:00]
in every row we can start with a
print this ch
and do ch++
and we will get the required output
let's look at the next one now
next one says
when i is equal to 1
print all a's
when i is 2
print all b's
when i is 3
## [21:30]
print all c's
i is 4
print all d's
and so on
so now we start with a
print this a entirely in the first row
then we do a plus plus
then we do a plus plus
then print all b's
then do a plus plus
at the last
then print all c's
then do a plus plus
at the last
then print all d's
then do a plus plus
at the last
then print all e's
and so on
so now what we do
we should create this ch outside this loop
## [22:00]
here
here
first we print a entirely
don't do plus plus at every step now
print this a entirely
here
then do a plus plus
then when you come inside
you print all b's
then do a plus plus
then you print all c's
do a plus plus
then do print all d's
and so on
now you get your required pattern
I hope this makes sense
similarly we can solve this also
## [22:30]
so to draw this numbered pyramid
it's pretty simple
first step is to draw the shape for this
shape for this
how to draw this shape
in every row we have to print i number of stars
i number of stars
ok so first let's draw this shape
drawing shape is very simple
## [23:00]
we can draw the shape like this
we can draw the pyramid shape like this
now
what we need to print
instead of printing these stars
in the first row we have to print 1
in the second row we have to print 2
in the third row we have to print 3
## [23:30]
in the fourth row we have to print 4
in the fifth row we have to print 5
so can we say
what we need to print now
we just need to print the value of i
instead of stars
that's it
just print the value of i
and we should get our desired result
so always the hard part is
drawing the star pattern
replacing is not a big challenge
you can easily do that
ok
## [24:00]
now
this one is interesting
this one is binary pyramid
ok
so now
can we draw the shape for this
we just do the shape for this
we just do the shape for this
shape is very simple
just make this star
we have our shape
we have our shape
let's see what is happening here
once we have drawn the shape
now we have to replace
## [24:30]
now we have to replace
this star here with a 0
then 1 0
0 1 0
this this and so on
now when i is equal to 1
we start with a 0
when i is equal to 2
we start with a 1
when i is equal to 3
we start with a 0
and then we keep on alternating that
when i is equal to 4
## [25:00]
we start with a 1
when i is equal to 5
we start with a 0
and keep on alternating that
yes
yes
we can think about it
in terms of rows as well
in terms of rows as well
okay
that if the row number is odd
can we say
if the row number is odd
if the row number is odd
we start with 0s
## [25:30]
start with 0
and then alternate
between 1 and 0s
if row number is even
if row number is even
we should start with a 1
and then alternate
alternate
hmm
okay
now the question is
## [26:00]
i think this is pretty simple
if row number is odd
we should start with 0
row number is even
start with a 1
we can fix the starting point like this
that's not a challenge
the challenge is
how do we alternate
how do we alternate
so whenever you think this
alternate
whenever you think this alternate
you can use the concept of odd even numbers
you can always use odd even
to alternate stuff
yes
so what you can do is
so
## [26:30]
first of all
here
we can say
start
okay
we can say
if the row number is odd
should start with a 0
otherwise start with a 1
otherwise start with a 1
here we can go to the starting point first
if it is odd start with a 0
if the row number is odd
## [27:00]
start with a 0
if row number is even start with a 1
that's done
okay
now we can just do here
now we can just do here
start
print the value of start
but now this will not alternate
how to alternate this
that is a challenge
if i print this
it will print it like this
0
1 1 0
right
but here what is required
we have to alternate
## [27:30]
between these values
here we print start with 0
then print a 1
then again make it 0
okay
one way is you alternate here itself
here you calculate the
starting point
and now you have to alternate
so you can say
if start was 0
make it 1
or make it
## [28:00]
if otherwise make it 0
if it was 0 make it 1
otherwise if it was 1 make it 0
that's how we can alternate
and we get our desired result
this is one of the ways to solve this problem
let's name it something else
let's say we call it number
we have to print
if row number is odd
our number begins from 0
otherwise it begins from 1
we print this number
then we alternate
## [28:30]
then we alternate
now an easier way
to alternate can be
you can just do
at every step
you can do num++
and instead of printing this num
you can just print num mod 2
because
to alternate stuff you can do odd even odd even odd even odd even
so if you start with a 0
then 0 mod 2 will be 0
## [29:00]
then you increase the number
right
number becomes 1
1 mod 2 will be 1
then number becomes 3
sorry the number becomes 2
2 mod 2 will be 0
then number becomes 3
3 mod 2 will be 1
then number becomes 4
4 mod 2 will be 0
then it becomes 5
5 mod 2 will be 1
you can keep on alternating
in a similar fashion
a better way to alternate
using this mod 2
## [29:30]
if you are not clear with this
you can still use the
previous approach
but it's very commonly used technique
that whenever you want to alternate
you can use the concept of odd even
right
so you can have a num here
num will start from 1
okay
num mod 2
here in this case will be 1
when it becomes 2
it will become 0
num becomes 3
again 1
it becomes 4
again 0
## [30:00]
num becomes 5
again 1
you can think it of like a switch
it is kind of flipping
on, off, on, off, on, off and so on
right
so whenever you want to alternate or flip things
you can use the concept of odd even
perfect
we have even a simpler way to solve this problem
if you look at what we have been printing
they also
alternated every point
if you look here
## [30:30]
first we print 0
then we print 1
0
so this is not alternating
so that will not work
if this would have been 1
then we could have applied that technique
so we have to solve it in this way only
so we first calculate the starting point
based on the row number
and then we alternate from there
so let's submit this
I think we have this question towards the last
yes
## [31:00]
this also works
so you calculate the starting point
and then just alternate
by num mod 2
perfect
what else we have discussed
something we have discussed about the
maybe the number triangle
## [31:30]
let's see if we have discussed about this
yes we discussed about this
we can submit this as well
maybe we can quickly write this
now to make it numbered as it was required
we have to print i in this case
## [32:00]
so this shall also work
so this shall also work
so this shall also work
## [32:30]
great
so we have covered till
this hollow rectangle here
and we have solved this as well
now let's move to the
next interesting set of patterns
let's start with
the triangle
let's start with this triangle pattern
okay
so now if you see here
here n is not exactly the number of rows given to us
## [33:00]
because here if n is 5
how many rows we are printing
we are printing
1,2,3,4,5,6,7,8,9 rows
yes
so these are first 5 rows
and a similar structure is again being printed
in reverse fashion
yes
so if you think carefully
carefully
this is not that hard to print
## [33:30]
if i tell you
that divide your problem into two smaller parts
first is this problem
everyone can print this
we can easily print this stuff
this stuff can be easily printed
right
the same pyramid we just printed right now
just make it star
## [34:00]
once it is printed
what are the next steps
so this row has been printed
printed printed printed printed printed
next step is
to print
this above stuff
in the reverse order
in the reverse order
in the inverted fashion
now the question is
how we can invert any shape
how we can invert or reverse it
yes
## [34:30]
by just changing the
direction of the outer loop
by just changing the direction of the outer loop
yes
if i wanted to print it in the inverse fashion
i could have
run the loop from n to 1
i will get the bottom part
yes
so first lets write the code for the upper part
we got the above part
## [35:00]
now we want the bottom part
how we can get that
by reversing the loop
by reversing the outer loop
but if you see here we get
the middle row two times
we get the middle row two times
why does that happen
lets see
so first we want to print
the first row
then the second row
## [35:30]
third row
fourth row
fifth row
then again we want to print this fourth row
again print this fourth row
then print this third row
then print this second row
then print this first row
so this part was done by the first loop
first section we have done this
now we will write a loop
starting from
n-1th row
## [36:00]
to the first row
otherwise the middle row will get printed twice
we should make this n-1
that's it
that's how we can easily print the triangle
so we just combine two questions
and solve them separately
this is triangle
this is triangle
okay this was not the required one
## [36:30]
although
do we have this triangle somewhere
no
i don't think we have the same question here
maybe this one
yeah this one
yes we just solved this
yes we just solved this
yes we just solved this
## [37:00]
wrong one one
now
can you find my mistake
my output is this
and the answer is this
yes
they have given space after every star
they have given space after every star
so we should also give space after every star
so just give us space
just give us space
and we get our
required triangle
## [37:30]
now this works as expected
great
great
so next is
if we want to make this shape hollow
if we want to make this shape hollow
what we should do
again
to make any shape hollow
the steps were
to focus on the boundary points
so boundary here is
## [38:00]
if i is 1
or if i is n
or j is 1
or j is n
you print a star
else
you print a space
now because i am printing 2 characters here
so a star
must be replaced with a space
and one extra space also
same thing here
## [38:30]
let's put the same thing here as well
now you may see here
we are starting our loop from n-1
let's see what will happen if we give n-1 here
let's see what shape we are getting
this should be i not n
my bad
this should be i
this should be i as well
what if we blindly apply this rule
let's see what will happen
hmm
so some things are getting messed up
so let's start from here
## [39:00]
so now
this just prints the upper part
this loop was printing the upper part
do we need to close this here
do we need to close this here
no
what is this thing
this is
the i equal to n
we don't need a boundary here
so let's remove it
this works
what is this line
it is n-1 line for this
let's remove this as well
## [39:30]
now we get our desired result
so because we divided our bigger problem into two smaller problem
so you may need to remove some temporary boundaries from here
that are not required
so now our boundaries are what
first row here
yes
first column
and this line
j equal to i
this line
let's sum this
so be careful while you apply this rule
in case of the
## [40:00]
problems in which we are dividing into two sub problems
this works as well
so here we removed
this i equal to n boundary
because we were not
completing the shape at this point
and we removed this point also
because we were not
required to print the
boundary at that point
alright
let's move to the next set of questions
## [40:30]
triangle is done
triangle is done
hollow triangle is also done
now we have to solve
right aligned pyramid
we have to solve
right aligned pyramid
how it is different from the first one
in the previous one
that pyramid was left aligned
that pyramid was left aligned
right
now this pyramid is right aligned
## [41:00]
we have to be very careful in this
let's see how we can print
right aligned pyramid
how we can print this
right aligned pyramid
so in the first row you see
we directly do not print this star
we first print some spaces
then we print a star
in the second row again
we print three spaces then we print stars
we print two spaces then stars
a space then four stars
## [41:30]
two stars
last row it doesn't have any space
so let's try to summarize what is happening
ok
so in every row we are doing two things
first we are printing now some spaces
then some stars
so first we have to print some spaces
then we have to print some stars
so when we are on the first row
we are printing four spaces
and one star
second row we are printing three spaces
two spaces two stars
## [42:00]
third row two spaces three stars
third row two spaces three stars
fourth row one space four stars
fifth row zero spaces and five stars
first we can clearly say that if the row number is i
we have to exactly print i number of stars
that we have seen in pyramid also
left line pyramid
yes
how can we generalize this space thing
## [42:30]
how many spaces we are printing
in each row in any row i how many spaces are being printed
if you look at this figure carefully
the square kind of thing has been formed
yes
and in every row some portion is occupied by stars
and some has been occupied by spaces
right
so total number of elements in every row should be equal to 5 or equal to n
## [43:00]
yes
so if you look here also
4 + 1 is 5
3 + 2 is 5
2 + 3 is 5
1 + 4 is 5
0 + 5 is 5
so if ith row has
ith row has i stars
how many spaces it will have
this will have
n minus i spaces
this will have n minus i spaces
because in total
we have n elements
out of which i has been occupied by
## [43:30]
the stars
remaining would be allotted to spaces
so now for every row we have to bring first
five spaces
then i stars
so we can write the code for this
we have n number of rows
so for i equal to 1
i as n equal to n
i++
and we do a cout ender here
so we have to print n number of rows
perfect
now what is happening on every iath row
## [44:00]
first task is to print spaces
how many spaces?
we have to print
n minus i spaces
n minus i spaces
how to print n minus i spaces?
we can write a loop
for j equal to 1
that will run for n minus i times
do a j++
and print a space here
perfect
## [44:30]
perfect
once
the spaces have been printed
the next step is to print i stars
then we have to print i number of stars
how we can print i stars?
again we need a loop
that will run for i number of times
and print i stars
j equal to 1
j less than equal to i
j less than equal to i
j++
## [45:00]
just render
star
that's it
that's it
that's how this code will work
that's how this code will work
let's go quick ryan what will happen
if i give you n equal to 5
okay
we enter here
this thing prints n is what 5 minus 1
it prints 4 spaces
done
print 4 spaces then print 1 single star
perfect
## [45:30]
then i becomes 2
this thing print
5 minus 2 that is 3 stars
as expected
sorry 3 spaces
done
next is print 2 stars
perfect
this seems to be working fine
let's write the code for this
so we have
1 into n
first we have to print n minus i spaces
## [46:00]
then we have to print i stars
then we have to print i stars
print a space
then print i stars
yes
so now we have got a required right aligned pyramid
## [46:30]
this is what i am just now
right aligned
as we were expecting
great
nothing complex we just added the concept of
spaces here as well
looks fun
let's solve the next one now
next one is super interesting
now we have this triangle
now we have this triangle
let's see
what is happening in this triangle
## [47:00]
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's look at every reward is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
## [47:30]
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
## [48:00]
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
## [48:30]
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
## [49:00]
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
## [49:30]
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
let's see what is happening in this triangle
okay
so is this
## [50:00]
where do we want the boundary
boundary will be formed by these spaces
or these stars
who will form the boundary
so let's look at what is required
we have to print
yes we have to print this hollow
hollow triangle
so boundary is formed by these stars
so we will change the code in the star printing only
we have to change code here
okay
so
if
if
where are the boundaries boundaries is i1 i n
if i is 1
## [50:30]
or i is n
or
j is 1
j is i
then we should print a star with a space
because we want this kind of shape
otherwise we will print
a space here
now
do we need to print one single space
or two spaces
how to think about this is
how to think about this is
ki
this star will be replaced by a space
## [51:00]
and what this space will be replaced by
a space only
so we need two spaces here
hence we got our hollow triangle
so very easy to make this hollow if you know how to make the complete shape
this is the hollow triangle shape
this is the hollow triangle shape
this is the hollow triangle shape
this is the hollow triangle shape
this is the hollow triangle shape
this is the hollow triangle shape
this is the hollow triangle shape
this is the hollow triangle shape
this is the hollow triangle shape
this is the hollow triangle shape
this is the hollow triangle shape
this is the hollow triangle shape
this is the hollow triangle shape
this is the hollow triangle shape
this is the hollow triangle shape
## [51:30]
this is the hollow triangle shape
this is the hollow triangle shape
this is the hollow triangle shape
this is the hollow triangle shape
this is the hollow triangle shape
this is the wrong answer
ok
let's look at this also
the triangle one gives us
the wrong answer
why it gives us the wrong answer
if you look here
it says expected
in the first time we are expecting this input
this as the output
but if you look carefully
## [52:00]
we are presenting one extra space
at the end
towards the end
towards the end
so we should not print any
extra space after this
so when we are at this place
when we are at this place
the last star
should just print a star
not a star in the space
so how to get this fixed?
let's see how we can fix this
this is the normal triangle
so we can say if
we are at the last spot
## [52:30]
that is this eye
then just print a star
without a space
otherwise
print a star
without a space
otherwise
print a star
without a space
otherwise
print a star
without a space
otherwise
print a star
without a space
otherwise
print a star
without a space
otherwise
print a star
without a space
otherwise
print a star
## [53:00]
without a space
otherwise
print a star
so this is the triangle
hollow one works
because in that case
that is not space centric
as such
so that is working
great
the next one is
inverted hollow triangle
okay
so let's bring the code
of that hollow
so once we have drawn
that hollow triangle
## [53:30]
this is hollow
this is hollow
now we want to invert this
just reverse this
so all that can be done
so just print
rows in reverse direction
so first print in the last row
nth row
then n-1 row
then n-1 row
then n-2 and so on
so just reverse direction of this loop
start from n
the same
and go up to l-1
## [54:00]
that's all we can print this
in inverted way
so this also works
as is expected
if we are done with the hollow open
just reverse the direction of the loop
fast
so this is how concepts can be clubbed together
## [54:30]
to maybe anything in the hollow open
focus on the boundary points
to make it inverted
just reverse the direction of the outer most loop
alright
now
let's try to solve this diamond
let's try to solve this diamond
hmm
again
can we
can we think of diamond
as two triangles
can we think of diamond as two triangles
if we were just asked this problem
## [55:00]
if we were just asked this
if we were just asked this
we just discussed how we can print this
in a very easy way
right
how we can print this above part
go from 1 to 1
from 1 to 1
always keep it
normal
let's keep it
normal
we have a complete shape
ok
## [55:30]
now what we want
once we have the above shape
again we want to repeat it
again we want to repeat it
but
in an inverted fashion
in a reverse fashion
so we print
row 1 here
row 2 here
3 here
4 here
5 here
then we need to again print
row number 4
row number 3
2 and 1
again
just copy the above code
and reverse the direction
that's it
so copy this code
## [56:00]
once we have printed the above part
just print
it is from n-1 to 1
now we got our diagonal
this was the first
previous problem only
we just printed it in the inverted fashion
hence we got our diagonal
this was the first
previous problem only
we just printed it in the inverted fashion
hence we got our diagonal
this also works
## [56:30]
ok
the next one is
we have done this
in order to hollow triangle
yes
cron will do
do we have any diamond problem
here
yes
now
we have to make this diamond
hollow as well
so to make anything hollow
focus on the boundary points
so here the boundary is
## [57:00]
i is 1
or i is n
or j is 1
or j is i
otherwise it is print
two spaces
because we have to
compensate for this space
as well
and the same thing can be done
here as
here
let's see what we get
ok
looks
little close
## [57:30]
to what we want to solve
we just don't want
stars here
on this
so what is this line
this is the
last row
of the upper void
that means
that means
you don't want
stars on
i =
so let's remove that
we got our hollow shape as well
perfect
why did i remove it from here
because here
i will never be equal to here
it will always start from
any minus one
you can remove it from here as well
you can remove it from here as well
let's see what's wrong
oh i submitted the wrong problem
this should
this is
## [58:00]
all around yeah
yeah
let's see what's wrong
oh i submitted the wrong problem
this should
this is
hollow ram
yeah
this works
we get our
expected
hollow ram
great
great
okay
let's see what's wrong
oh i submitted the wrong problem
## [58:30]
this should
this is
hollow ram
yeah
this works
we get our
expected
great
now we are left with
crown
butterfly
and
invert diamond
three blocks
okay
if we are able to solve this first one
next to our reduce symbol
let's focus on
how we can solve this crown problem
okay
let's see how we can draw this crown
okay
let's see what is happening on each and every row okay
## [59:00]
okay
let's see what is happening on each and every row okay
okay
let's see what is happening on each and every row okay
let's see what is happening on each and every row okay
let's see what is happening on each and every row okay
okay
let's see what is happening on each and every row okay
okay
let's see what is happening on each and every row okay
let's see what is happening on each and every row okay
okay
so when i is equal to one what we are predicting
so here we have three kind of things
we have a start in the beginning yes
## [59:30]
then we have some number of spaces
then we again have a start
then again we have some starts
then some spaces
then again some starts
let's see how spaces are behaving
here we have two spaces
here we have four spaces
here we have six spaces
here we have eight spaces
here we have eight spaces
## [60:00]
so when i is equal to one
we are predicting one star
then how many spaces we are predicting?
we are predicting eight spaces
then how many stars we are predicting?
we are predicting one star
when i becomes two
we print two stars in the beginning in the end
and we print six spaces
then i becomes three
then i becomes three
we print three stars in the beginning
three in the end
and four spaces in the middle
## [60:30]
fourth row
four stars in the beginning
four stars in the end
and two spaces in the middle
then i becomes five
we print five stars
zero spaces and five stars
that's how things are behaving
that's how things are behaving
let's try to generalize this
for any value i
for any row i
we are printing exactly i in the number of stars in the beginning
and i in the end
yes
now if you look at the dimensions of this figure
## [61:00]
here
here we have
n rows
n rows
yes
how many columns are there?
how many columns are there?
yes there are
two into n number of columns
two into n columns
and in every row
i stars
are in the beginning
i are at the end
so how many space would be occupied by spaces?
## [61:30]
yes
total is 2n
and out of 2n
i stars at the beginning
i at the end
so we are ripped with
2n minus
two i spaces in the middle
because total is 2n
this is i
this is i
so this portion will be
2n minus
2y
so now for every row
we have to first print
so let's write the code for this
## [62:00]
so for
i equal to 1
i less than equal to n
i plus plus
so now we have three components in every row
first is
print i number of stars
we know how we can print i number of stars
by writing a loop
then
next step is to print
2n minus
2y
spaces
okay
perfect
once we have
once these spaces are printed
## [62:30]
next
next step is to print
again
i number of stars
that's it
and then we can do our end
then we can do our end
then we can do our end
we already know how we can print i stars
by writing a loop
that will run from 1 to i
2y
this will run a loop that will go from 1 to 2n minus 2y
again a loop that will go from 1 to i
that's it
that's how we can print
this
## [63:00]
crown kind of shape
let's move to sublime and move there
okay
forward and i equal to 1
we have n and number of rows
first we need to print i stars
then
2n minus 2i spaces
then again i stars
let's print i stars first
print a star
same thing will be repeated
## [63:30]
here as well
now we want
2n minus 2y spaces
so we need to get a loop
that will run from 1 to this point
we can write this thing as
2n minus 2y spaces
so we need to get a loop
that will run from 1 to this point
we can write this thing as
2n minus 2y spaces
so we need to get a loop
that will run from 1 to this point
we can write this thing as
2n minus 2y spaces
so we need to get a loop
that will run from 1 to this point
we can write this thing as
2n minus 2y spaces
that's it
## [64:00]
that's it
and then we go to the next loop
so we got our desired result
the crown we were looking for
yes
let's submit this
this should most likely work
## [64:30]
this works
good
next we have
this butter line
okay
very interesting
now we have to
print a butter line
so guys
if we focus on the above part
have we just printed this
## [65:00]
did we just printed this above part
right
now you know what I need to do
now we just want the inverted version of this
yes
how we can edit the inverted version of this
yes
we can just reverse the loop
yes
we can just reverse the loop
we can just reverse the loop
we can just reverse the loop
yes
so if this thing
is our row number 1
2
3
4
and 5
again we want to print row 4
row 3
row 2
## [65:30]
and row 1
and we are done
yes
let's print this butterfly also
this will be printed at the above part
that is the crown
the same code
loop will go from n-1 to
hence we got our butter line
that's it
that's how easy it is
now we have this inverted diamond
## [66:00]
yes again can you see the crown in this
we got our butter line instead
clear it
now we have this inverted diamond
yes again can you see the crown in this
is this the crown
## [66:30]
we just discussed
right
so row 1
row 2
row 3
row 4
row 5
yes
we know how we can print this crown
now we just want to invert this part
so this row will be what
this is row number 2
row number 3
row 4
row 5
row 5
that's it
that's it
so we will print this crown
## [67:00]
but before printing this on top of this
print from
n to
2
so this
above loop will print the crown for us
what we want
we just want these rows on top of this
in the reversed order
so I will copy this code
I don't even need to look
what is inside this
just look at the direction
just look at the direction
we need row n
till
to
## [67:30]
and to
i minus
hence we got our inverted tag
we need row n
till
to
and to i minus
hence we got our inverted tag
we need row n
till
to
and to i minus
hence we got our inverted tag
we need row n
till
to
i minus
hence we got our inverted tag
we need row n
so
wrong one does
yes yes yes one
let's see what's wrong
okay
so if you look at the output
there is no extra space here
in the first one itself
they are asking for one space
they are asking for one extra space here
## [68:00]
so let's print a space
in the middle
so let's print a space
in the middle
so let's print a space
in the middle
we want one more space in the middle
so just do our +1 here
just do our +1 here
to print one more space in the middle
so just do our +1 here
to print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [68:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [69:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [69:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [70:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [70:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [71:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [71:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [72:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [72:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [73:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [73:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [74:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [74:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [75:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [75:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [76:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [76:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [77:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [77:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [78:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [78:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [79:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [79:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [80:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [80:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [81:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [81:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [82:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [82:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [83:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [83:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [84:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [84:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [85:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [85:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [86:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [86:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [87:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [87:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [88:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [88:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [89:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [89:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [90:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [90:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [91:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [91:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [92:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [92:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [93:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [93:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [94:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [94:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [95:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [95:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [96:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [96:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [97:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [97:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [98:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [98:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [99:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [99:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [100:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [100:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [101:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [101:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [102:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [102:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [103:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [103:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [104:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [104:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [105:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [105:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [106:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [106:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [107:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [107:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [108:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [108:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [109:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [109:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [110:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [110:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [111:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [111:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [112:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [112:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [113:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [113:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [114:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [114:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [115:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [115:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [116:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [116:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [117:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [117:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [118:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [118:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [119:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [119:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [120:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [120:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [121:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [121:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [122:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [122:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [123:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [123:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [124:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [124:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [125:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [125:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [126:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [126:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [127:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [127:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [128:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [128:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [129:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [129:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [130:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [130:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [131:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [131:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [132:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [132:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [133:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [133:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [134:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [134:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [135:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [135:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [136:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [136:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [137:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [137:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [138:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [138:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [139:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [139:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [140:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [140:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [141:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [141:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [142:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [142:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [143:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [143:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [144:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [144:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [145:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [145:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [146:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [146:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [147:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [147:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [148:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [148:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [149:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [149:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [150:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [150:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [151:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [151:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [152:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [152:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [153:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [153:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [154:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [154:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [155:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [155:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [156:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [156:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [157:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [157:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [158:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [158:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [159:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [159:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [160:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [160:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [161:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [161:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [162:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [162:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [163:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [163:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [164:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [164:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [165:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [165:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [166:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [166:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [167:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [167:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [168:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [168:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [169:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [169:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [170:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [170:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [171:00]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
## [171:30]
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
so let's print one more space in the middle
