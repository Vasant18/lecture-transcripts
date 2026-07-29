# DSA-2.1-loops-patterns

## [00:00]
for some inputs let's remove these test cases let's test for five yes let's
test for six looks good let's test for seven looks good so first one was very
very simple I hope everyone knows how to do this yes the next one that we have to
solve is now instead of printing one two three four five what we have to print we
have to print two stars in every room we have to print two stars in every room how
## [00:30]
we can do that pretty simple instead of printing I here what we can do we can
just print two stars and hence we are done here we get five rows each having
two stars six rows each having two stars and so on so that's how we can solve the
very first problem that is two stars now instead of two stars if we were asked to
## [01:00]
print four stars in every room if we were asked to print four stars in every room
what we would have changed yes instead of printing two stars we would have just done
four stars here and we have got this pattern that in every room we have four
stars we have four stars right perfect but what if this number is variable now
## [01:30]
instead of giving a fixed number that is two stars or four stars what we have got we
we have got m stars now each row should be printing how many stars each row should
print m stars so if we wanted to print four stars we did this if we wanted to
print two stars we did this now here we have to print m number of stars we have to
## [02:00]
print m stars first let's take the input m from the user now to print m number of
stars we can again write a loop which that loop will print a star only once so we can
write a loop here for j equal to 1 j less than equal to m j plus plus and we print a star
that's how we can print m number of stars and do a handle here so let's test for some test cases
## [02:30]
let's check for five cross seven
yes so we have five rows and in every row we have seven stars perfect let's try for someone else
let's try for six three we have six rows and in every row we have three number of stars so instead
## [03:00]
of hard coding key we have to print let's say two or maybe four stars what we have did we have to
print m stars so we cannot do this directly we have to use a loop for this we have to use a loop for
two stars perfect so this m stars is same as printing a rectangle so this gives us number of rows number
of rows this gives us number of columns so here we have five rows one two three four five and we have
## [03:30]
seven columns one two three four five six seven let's go and submit this as well so two stars is accepted
let's submit m stars as well so these two three problems were fairly simple i hope everyone now knows
how to solve this yes let's move to the next set of problems next problem is square now in rectangle what
## [04:00]
we had we had two dimensions n and m in square we will have only one dimension given to us yes and here
the number of rows will be the number of columns yes so if we have to print a square what we should
change now in every row how many stars we should print should print exactly n number of stars print
exactly n number of stars so if it is a square we will get just one input now and in every row we have
## [04:30]
to print n number of stars so we write a loop for that and hence we are done
only one input is enough let's run this so we get a five cross five square six cross case square
great so that's how we can print rectangle square two stars four stars now let's move to the next set of
## [05:00]
one of our first question status here parameter now if you look into this pattern see what is happening
what is happening right let's copy one of the patterns and let's try to analyze this
so here n is given as five there are five rows okay so when we are on the first row how many stars we have to print guys how many stars we have to print in the first to print only one star when we are on the second row we have to print two stars
so here n is given as five there are five rows okay so when we are on the first row how many stars we have to print guys how many stars we have to print in the first row how many stars we have to print in the first row
## [05:30]
how many stars we have to print in the first row we have to print only one star when we are on the second row we have to print two stars when we are on the second row we have to print two stars when we are on the third row we have to print three stars when we are on the fourth row we have to print four stars when we are on the fifth row we have to print five stars
so can we generalize and say if we are on any row i for any row i we have to print how many stars we have to print exactly i stars we have to print exactly i stars yes so first row one star second row two stars three row third row three stars fourth row four stars fifth row five stars
## [06:00]
that's that's it okay now instead of printing n stars fixed stars for every row what we have to do here is when i is one one star i is two two stars i is three three stars and so on so we have to run a loop that will print i number of stars that will print i number of stars that's it hence we get this pyramid
## [06:30]
we have discussed about this in the live session also you can go through that also okay that's how we can solve the pyramid problem
## [07:00]
this should also work yep this works let's move to the next one
after this we have this inverted pyramid now if you relate this question with the previous one
it is exactly same as the previous one but it's just in the reverse order just in the reverse order
now we have to print this row first then we have to print the second last row then the third last row and so on yes
## [07:30]
so instead of here in the same question in this code itself the code for this was for
i equal to one i less than equal to n i plus plus and inside we were printing i number of stars
## [08:00]
see out a star here and then do end it right now first this code will print the first row in the second
row third row fourth row fifth row if we want to invert this that print fifth row first then print the fourth row
## [08:30]
then print the third row then print the second row what we can do we can just reverse this loop we can just reverse the outer loop
so now we can say first print the last row
first print first print this fifth row so initially n here is equal to five so five stars will be printed
perfect then this will be decreased to four then four stars will get printed like this
## [09:00]
then three stars then two stars then one stars hence we got the pyramid in the inverted fashion
that's it so if we want to invert any shape if we want to invert any shape if we want to invert any shape
just reverse the outer loop just reverse the outer loop that's it so if you have to make this in inverted
just reverse the loop from n to one that's it that's how we can simply solve this okay let's submit this as well
## [09:30]
inverted pyramid
this also works next one is square we just discussed how we can print square nothing very complex
just quickly write the code for square for square there will be n number of rows so we need a loop for this
## [10:00]
and in every row we have to print n number of stars so we need a loop that will run for n number of times
star and then do a window
this will give the square to us this also works great now next concept that we will discuss is that
## [10:30]
how we can make any shape hollow okay now we had a square right we had a square the code for square was fairly simple
for i equal to one i less than equal to one i less than equal to n i plus plus
for j equal to one j less than equal to n j plus plus
## [11:00]
cout star and then do and l to print the square right okay now our goal is to make this shape hollow right
so this trick you can apply anywhere now to make any shape hollow first step is to
## [11:30]
draw the complete shape draw the complete shape that you already know that is the square you
already know how to create a square yes now if you want to make this hollow if you want to make
this hollow what will happen in hollow is you are only concerned about the boundary elements
only the boundary elements should be star let's see if i have it areas so now only the boundary elements are stars
## [12:00]
except all of them are what all of them are spaces blank spaces
right so we're only concerned about the boundary points
right now we should only print only print
star at the boundary
how to figure out the boundary figuring out boundaries pretty simple okay so boundary points are nothing
## [12:30]
but first ways that you can look from the shape that this is i equal to one this is the first row
every one is i equal to one is i equal to one or i equal to n or j equal to one or j equal to one
or j equal to one yes this is one of the ways to look at
## [13:00]
simpler way can be once you've written the code for the complete shape
your boundary points will be nothing but these only i equal to one i equal to one j equal to one j
equal to one that's it just focus on your code only and this will give you the answer
no need to look at the shape and figure out from here you can directly figure this out figure out the
boundary from the code of the complete shape okay so first draw the complete shape then only print at the boundary
## [13:30]
okay so if i have to make this hollow what you should do we know that boundary will be
we can say boundary will be
if i is equal to one or
i is equal to n or j is equal to one or j is equal to one right
## [14:00]
so this will be the boundary so at the boundary print a star
otherwise if it is not the boundary then what we should do then we should be printing a space here
we should be printing a space here that's it that's how we can make any shape hollow by adding this
condition that if we are at the boundary print a star otherwise print a space how do we know which are the
## [14:30]
boundary points just look at the loop just look at the loops the corner points the starting and ending
points will be your boundary points that's it let's write the code for this now now to make this hollow i'll just
focus on the boundary point so if i is one or if i is n if j is one
## [15:00]
or j is one or j is one or j is one or j is one or j is one or j is one or j is one or j is in
otherwise print a space that's it
right now we are only printing the stars at the boundaries other all at all other places we are just printing spaces
## [15:30]
great now next one is hollow rectangle
so if we want to make a rectangle hollow if we want to make rectangle hollow the first step is to draw a rectangle
so first let's make a rectangle so that will be n cross m
so in every row we must print m number of stars
that's how we can draw a rectangle a normal rectangle
## [16:00]
so five cross five six cross nine so getting the normal rectangle now to make this rectangle hollow
what we should do just focus on the boundary points so we can say if i is one or i is n
or if j is 1 or j is m a helper check it is m is the boundary point we print a star otherwise we print a
## [16:30]
space that's it
that's how we can make rectangle hollow as well okay let's submit this code
## [17:00]
great now we know how we can draw basic shapes like square rectangle and pyramid and how we can make them
hollow as well if we had to make pyramid hollow so pyramid code was something like this
star then do this this will print the pyramid for us let's remove this second input from here
## [17:30]
if we don't need m now
now if we want to make this pyramid hollow again focus on the boundary points boundary points are
if i is 1 or if i is n
or j is 1 or j is i
then print a star
## [18:00]
otherwise print a space
that's it that's how we can make this shape hollow as well
let's submit do we have this question i don't think we have this question no worries
what is this triangle let's see what is this triangle
okay now we have to learn about the next set of patterns we have salt and hollow rectangle now let's move ahead
## [18:30]
all right all the rectangle we can do square we can do we have discussed about this also in the class
that how we can draw a numbered rectangle okay so now to draw any pattern which has numbers or they
have let's say characters okay the rule is very simple what is that rule first draw the star pattern
## [19:00]
so if i have to draw the star pattern for this what we can do so i need one two three four five six seven
you just replace everything with a star this is a star star star maybe i should use other color
stars so we you can see we have seven here seven times one seven times two seven times three
so if you replace everything with a star
## [19:30]
so our star pattern will look something like this
can we can we easily draw this star pattern yes we can easily draw this star pattern it's a normal rectangle
so take two inputs
go till m print a star
that's it
## [20:00]
seven six nine that's how we can draw a normal rectangle yes now the next task is
to replace these stars with these numbers let's see what is happening when i is equal to one
we are printing one when i is equal to two we are printing two when i is equal to three we are printing three
when i is equal to four we are printing four when i is equal to five we are printing five
## [20:30]
so can we say instead of printing star everywhere we can just print the value of i
we can just print the value of i yes that's it so this thing is pretty simple just make this i
and we get this numbered pattern so first focus should always be to draw the star pattern because
going from this star pattern to this is pretty simple yes the hard part is to draw this star pattern
## [21:00]
let's see one more now if you look at this one again we can draw the star pattern very easily we have
the code for this
yes now let's see how we can replace this star with these numbers when i is equal to one what
we are printing we are printing one two three four five six seven when i is equal to two what we are
## [21:30]
printing again the same thing when i is three again we print the same thing and so on so whatever we print
does not depend upon i it does not depend upon i it does not depend upon i are we just printing one to seven
everywhere what is this it is exactly the column number right so j will behave like this j will go from one
to seven one to seven one to seven one to seven one to m right so now instead of printing i what we should
print we should print we should print a j
## [22:00]
and we'll get our required part that's it
next one we have is we have to print instead of numbers we have to print the characters a b c d e f g
a b c d e f g so if you look it is same as the previous one just instead of numbers we have this a b c d right
## [22:30]
so when i is equal to one we print from a to g when i is two again we print from a to g i is three we
again we print from a to g so whatever we are printing does not depend upon i right in every row we are
starting with a then we increase print b then we increase print c increase print d and so on
so what we can do here we can start with a in every row we can start with a print this ch and do ch
## [23:00]
a and we will get the required output yes let's look at the next one now
next one says when i is equal to one print all a's when i is two print all b's when i is three print
all c's i is four print all d's and so on so now we start with a print this a entirely in the first row
## [23:30]
then we do a plus plus then we do a plus plus then print all b's then do a plus plus at the last then
print all c's then do a plus plus at the last then print all d's then do a plus plus at the last then
print all e's and so on so now what we do we should create this ch outside this loop here first we print
## [24:00]
a entirely don't do plus plus at every step now print this a entirely here then do a plus plus
then when you come inside you print all b's then do a plus plus then you print all c's
do a plus plus then do print all d's and so on
now you get your required pattern i hope this makes sense
similarly we can solve this also so to draw this numbered pyramid it's pretty simple first step is to
## [24:30]
draw the shape for this
how to draw this shape in every row we have to print i number of stars i number of stars
okay so first let's draw this shape
drawing shape is very simple we can draw the shape like this
## [25:00]
we can draw the pyramid shape like this now what we need to print
instead of printing these stars in the first row we have to print one
in the second row we have to print two in the third row we have to print three in the fourth row we have
to print four in the fifth row we have to print five so can we say what we need to print now we just
## [25:30]
need to print the value of i we just need to print the value of i instead of stars that's it
just print the value of i and we should get our desired result
so always the hard part is drawing this star pattern replacing is not a big challenge you can easily do
that okay okay now this one is interesting this one is binary pyramid okay so now can we draw the shape
## [26:00]
for this we just do the shape for this shape is very simple just make this star we have our shape
we have our shape right let's see what is happening here
once we have drawn the shape
## [26:30]
now we have to replace this star here with a zero then one zero zero one zero this this and so on
hmm now when i is equal to 1 we start with a 0 when i is equal to 2 we start with a 1 when i is
equal to 3 we start with a 0 and then we keep on alternating that when i is equal to 4 we start
with a 1 when i is equal to 5 we start with a 0 and keep on alternating that yes yes we can think
## [27:00]
about it in terms of rows as well that if the row number is odd can we say if the row number is odd
if the row number is odd
we start with zeros
start with 0
and then alternate between one and zeros if row number is even if row number is even we should start with a 1
## [27:30]
okay now the question is i think this is pretty simple if row number is odd we should start with 0
row number is even start with a 1 we can fix the starting point like this that's not a challenge
## [28:00]
the challenge the challenge is how do we alternate how do we alternate because whenever you think this
alternate whenever this is alternate you can use the concept of odd even numbers you can always use
odd even to alternate stuff yes so what you can do is so first of all
## [28:30]
here we can see here we can see start okay we can see if the row number is odd should start with a 0
otherwise start with a 1
here we can go to the starting point first if it is odd start with a 0
if the row number is odd start with a 0 if row number is even start with a 1
## [29:00]
that's done okay now we can just do yamper start print the value of start
but now this will not alternate how to alternate this that is a challenge if i print this this will
print it like this 0 1 1 0 right but here what is required we have to alternate between these values
here we print start with 0 then print a 1 then again make it 0 okay one way is you alternate here itself
## [29:30]
here you calculate the
starting point and here now you have to alternate so you can see if start was 0 make it one
or make it if otherwise make it zero if it was zero make it one otherwise if it was one make it zero
## [30:00]
that's how we can alternate and we get our desired result this is one of the ways to solve this problem
let's name it something else let's say we call it number we have to print
if row number is odd our number begins from zero
otherwise it becomes from begins from one we print this number then we alternate
then we alternate
## [30:30]
now an easier way to alternate can be you can just do at every step you can do num plus plus
and instead of printing this num you can just print num mod two
because to alternate stuff you can do odd even odd even odd even
so if you start with a zero then zero mod two will be zero then you increase the number right
number becomes one one mod two will be one then number becomes three
## [31:00]
so if the number becomes two two mod two will be zero then number becomes three three mod two will
be one then number becomes four four mod two will be zero then it becomes five five mod two will
be one yes so it will keep on alternating in a similar fashion
a better way to alternate using this mod two if you are not clear with this you can still use the
the previous approach right but it's very commonly used technique that whenever you want to alternate
## [31:30]
you can use the concept of odd even right so you can have a num here
num will start from one num mod two here in this case will be one when it becomes two it will become zero
num becomes three again one it becomes four again zero num becomes five again one you can think it
## [32:00]
of like a switch right it is kind of flipping on off on off on off and so on right so whenever you want to
alternate or flip things you can use the concept of odd even perfect we have even a simpler way to solve
this problem if you look at what we have been printing they also alternated every point so if you look here
first we print zero then we print one zero so this is not alternating so that will not work
## [32:30]
if this would have been one then we could have applied that technique so we have to solve it in this way only
so we first calculate the starting point based on the row number and then we alternate from there
let's submit this i think we have this question towards the last
yes
## [33:00]
this also works so you calculate the starting point and then just alternate by num mod two
perfect
what else we have discussed i think we have discussed about the maybe the number triangle
let's see if we have discussed about this yes we discussed about this we can submit this as well
## [33:30]
maybe we can quickly write this
now to make it numbered as it was required
just have to print i in this case
## [34:00]
so this should also
so this should also work
so this should also work
great
so this should also work
so we have covered till this hollow rectangle here
## [34:30]
and we have solved this as well
now let's move to the next interesting set of patterns
okay
let's start with the triangle
let's start with this triangle pattern
okay
so now if you see here
here n is not exactly the number of rows given to us
because here if n is five
## [35:00]
how many rows we are printing
we are printing one two three four five six seven eight nine rows yes
so these are first five rows
and a similar structure is again being printed in reverse fashion
yes
so if you think carefully
this is not that hard to print
## [35:30]
if i tell you
that divide your problem into two smaller parts
first is this problem
everyone can print this
we can easily print this stuff
this stuff can be easily printed
right
the same pyramid we just printed right now
just make it star
once it is printed
what are the next steps
## [36:00]
so this row has been printed
printed printed printed printed printed
next step is to print this above stuff
in the reverse order
in the reverse order in the inverted fashion
now the question is how we can invert any shape
how we can invert or reverse it
yes
by just changing the direction of the outer loop
## [36:30]
by just changing the direction of the outer loop
yes
if i wanted to print it in the inverse fashion
i could have run the loop from end to one
i'll get the bottom part
yes
so first let's write the code for the upper part
we got the above part
now we want the bottom part
how we can get that
## [37:00]
by reversing the loop
by reversing the outer loop
but if you see here we get
the middle row two times
we get the middle row two times
why does that happen
let's see
so first we want to print the first row
then the second row third row
fourth row fifth row
then again we want to print this fourth row
## [37:30]
again print this fourth row
then print this third row
then print this second row
then print this first right
so this part was done by the first loop
first section we have done this
now we will write a loop
starting from
n minus one of the row
to the first row
otherwise the middle row will get printed twice
## [38:00]
we should make this n minus one
that's it
that's how we can easily print the triangle
so we just combine two questions
and solve them separately
this is triangle
okay this was not the required one
although
do we have this triangle somewhere
## [38:30]
no i don't think we have a same question here
maybe this one
yeah this one yes we just solve this
wrong one one
wrong one one
## [39:00]
okay now can you find my mistake
my output is this and the answer is this
yes they have given space after every star
they have given space after every star
so we should also give space after every star
so just give us space
just give us space
and we get our required triangle
## [39:30]
okay now this works as expected
so next is if we want to make this shape hollow
if we want to make this shape hollow what we should do
again to make any shape hollow the steps were to focus on the boundary points
so boundary here is if i is one or if i is n or j is one or j is n
## [40:00]
you print a star
else you print a space
now because i'm printing two characters here
so a star must be replaced with a space and one extra space also
same thing here
## [40:30]
let's put the same thing here as well
now you may see here we are starting our loop from n minus one so let's see what will happen
if we give n minus one here let's see what shape we are getting
this should be i not n my bad this should be i
it should be i as well
what if we blindly apply this rule let's see what will happen
so some things are getting messed up okay
so let's start from here
so now
## [41:00]
this just prints the upper part
this loop was printing the upper part
do we need to close this here
do we need to close this here no what is this thing
this is the i equal to n we don't need a boundary here so let's remove it
this works what is this line it is n minus one line for this so let's remove this as well
now we get our desired result
so because we divided our bigger problem into two smaller problem
## [41:30]
so you may need to remove some temporary boundaries from here that are not required
so now our boundaries are what
first row here yes first column and this line j equal to y this line
let's sum this so be careful while you apply this rule in case of the
problems in which you are dividing into two sub problems
## [42:00]
this works as well
so here we removed this i equal to n boundary because we were not
completing the shape at this point and we removed this point also because we were not
required to print the boundary at that point
let's move to the next set of questions
## [42:30]
triangle is done hollow triangle also done
now we have to solve right aligned pyramid we have to solve right aligned pyramid
how it is different from the first one in the previous one that pyramid was left aligned
that pyramid was left aligned right now this pyramid is right aligned
we have to be very careful in this chicken
## [43:00]
let's see how we can print right aligned pyramid so in the first row if you see we directly do not
print this star we first print some spaces then we print a star
in the second row we print three spaces then we print stars we print two spaces then stars a space
then four stars last row doesn't have any space so let's try to summarize what is happening okay
## [43:30]
okay so in every row we're doing two things first we are printing now some spaces then some stars so
first we have to print some spaces then we have to print some stars so when we are on the first row
we are printing four spaces and one star second row we are printing three spaces two stars
third row two spaces three stars fourth row one space four stars fifth row zero spaces and five stars
## [44:00]
first thing we can clearly say that if the robot number is i we have to exactly print i number of stars
that we have seen in pyramid also left line pyramid yes how can we generalize this space thing how many spaces
we are printing in each row in any row i how many spaces are being printed if you look at this figure
## [44:30]
carefully a square kind of thing has been important yes and in every row some portion is occupied by stars
and some has been occupied by spaces right so total number of elements in every row should be equal to five or equal to n
yes so if you look here also four plus one is five three plus two is five two plus three is five one
## [45:00]
one plus four is five zero plus five is five so if ith rows has ith row has ith row has i stars how many spaces it will have
this will have n minus i spaces this will have n minus i spaces because in total we have n elements out of which
i has been occupied by the stars remaining would be allotted to spaces so now for every row we have to
## [45:30]
bring first n minus i spaces then i stars so we can write the code for this we have n number of rows so
for for i equal to one i is n equal to n i plus plus and we do a cout ender here so we have to print n number of rows
perfect now what is happening on every iath row first task is to print spaces how many spaces we have to print
## [46:00]
n minus i spaces how to print n minus i spaces we can write a loop for j equal to one that will run for
n minus i times do a j plus plus and print a space here perfect once the spaces have been printed
## [46:30]
the next step is the next step is to print i stars then we have to print i number of stars
how we can print i stars again we need a loop that will run for i number of times and print i stars
j equal to one j less than equal to y j plus plus
just render stars that's it that's how this code will work let's do a quick ryan what will happen
## [47:00]
if i give you n equal to five okay we enter here this thing prints n is what five minus one it prints four
spaces then print four spaces then print one single star perfect then i becomes two
this thing print five minus two that is three stars as expected so three spaces done next is print two stars
## [47:30]
perfect this seems to be working this seems to be working fine let's write the code for this
so we have one two n first we have to print n minus i spaces
## [48:00]
then we have to print i stars
print a space print a space then print i stars
yes so now we have got a required right aligned parameter this is what our limit is now right
aligned as we were expecting great nothing complex we just added the concept of spaces here as well
## [48:30]
looks fun let's solve the next one now next one is super interesting
now we have this triangle now we have this triangle
let's see what is happening in this triangle
## [49:00]
okay let's look at every robot is happening so in the very first one we need a space here
it looks somewhat similar to the previous one only yes or no
## [49:30]
so in the previous one
we had four spaces then a star first one matches then next we have three spaces then two stars but
## [50:00]
if we look carefully here a star is also having a space between them we have a space here also
it exactly looks like the previous problem only if i just copy this entire thing this should be two here isn't it
## [50:30]
the first row has four spaces then three spaces then two spaces then three stars one space four stars zero spaces five stars but now if you look carefully every star is being printed with a space
now we have a star space here star space
## [51:00]
that means in the previous code itself if i just replace this star with star space we will get our required
that's it so if you properly analyze stuff on pen and paper things won't be that hard this might look hard in the first go but if you see it is the same question only we have just printed star space instead of just printing a single star
that's it
## [51:30]
let's submit this code
this will be this triangle
let's submit
next one is the hollow origin of this
how are we gonna make this hollow
very simple to make this hollow look at the boundary points
so is this
where do we want the boundary boundary boundary will be found by these spaces
## [52:00]
or these stars
who will found the boundary
so let's look at what is required we have to put we have to print
yes we have to print this hollow
hollow triangle
so boundary is formed by these stars
so we will change the code in the star printing only
we have to change code here
okay
so if
where are the boundaries boundaries is i1 i n
if i is 1 or i is n or
j is 1 j is i
## [52:30]
then we should print a star with a space because we want this kind of shape
otherwise we will print
a space here
now
do we need to print one single space
or two spaces
how to think about this is
this star will be replaced by a space
and what this space will be replaced by
a space only
## [53:00]
so we need two spaces here
hence we got our hollow triangle
so very easy to make this hollow if you know how to make the complete shape
this is the uh this is the follow triangle
triangle one gives us the wrong answer
## [53:30]
okay let's look at this also
the triangle one gives us the wrong answer why it gives us the wrong answer if you look here
if you look carefully we are printing one extra space at the end towards the end
## [54:00]
so we should not print any extra space after this so when we are at this place when we are at this place when we are at this place the last star should just print a star not a star in the space
so how to get this fixed
so we can fix this this is the normal triangle
so we can say if we are at the last spot
at the last spot that is this eye then just print a star without a space
## [54:30]
otherwise print a star with a space
on screen you won't find much of a difference but we are just saying here
so that is not required these ones are required these ones are required
## [55:00]
so first the triangle
hollow one works because in that case that is not space centric as such
so let's just write this okay great the next one is inverted hollow triangle okay so let's bring the color of that hollow so once we have drawn that hollow triangle
## [55:30]
is this hollow yes this is hollow now we want to invert this just reverse this so all that can be done so just print
rows and reverse direction so first print in the last row nth row then n-1 row then n-2 and so on so just reverse direction of this loop
start from n and go up to l1
that's all we can print this in inverted way
## [56:00]
so this also works as expected if we are done with the hollow one just reverse the direction of the loop fast
so this is how constraints can be clubbed together to maybe anything the hollow one focus on the boundary
points to make it inverted just reverse direction of the outermost loop all right now let's try to solve this diamond
## [56:30]
let's try to solve this diamond
hmmm again can we can we think of diamond as two triangles can we think of diamond as two triangles
if we were just asked this problem we if we were just asked this
## [57:00]
we just discussed how we can print in this in a very easy way right how we can print in this above a part
go from one to one
always keep it normal let's keep it normal
we have a complete shape okay now what we want once we have the above shape
## [57:30]
again we want to repeat it but in an inverted fashion
in a reverse fashion so we print row one here row two here three here four here five here
then we need to again print row number four row number three two and one again just copy the above
code and reverse the direction that's it
so copy this code once we have printed the above part
## [58:00]
just print it from n minus one to one
now we got our diagonal this was the first previous problem only we just print it in inverted fashion
hence we got our balance
## [58:30]
so this also works okay the next one is we have done this inverted hollow triangle yes
crown will do do we have any diamond problem here yes okay now we have to make this diamond
hollow as well so to make anything hollow focus on the boundary points
so here the boundary is
i is one or i is n or j is one or j is i
## [59:00]
otherwise we just print two spaces because we have to compensate for this space as well
and the same thing can be done here as well let's see what we get
okay looks a little close to what we want to call we just don't want stars here on this so what is
## [59:30]
this line this is the last row of the upper part that means that means you don't want to start on
i will be equal to that so let's remove that
we got our hollow shape as well perfect why did i remove it from here because here i will never be equal to
again it will always start from n minus one you want you want to remove it from here
this is hollow shape as well
## [60:00]
let's see what's wrong
oh i submitted the wrong problem this should this is hollow diamond
this works
we get our expected hollow diamond
## [60:30]
great now we are left with crown butterfly and inward diamond three blocks
okay okay if we are able to solve this first one next to one it is simple so let's focus on how we
can solve this crown problem okay let's see how we can draw this crown
## [61:00]
okay okay let's see what is happening on each and every row okay so when i is equal to one what we are
reading take so here we have three kind of things we have a stars in the beginning yes then we have some
number of spaces then we again have a star then again we have some stars then some spaces then again
## [61:30]
some stars let's see how spaces are behaving here we have two spaces here we have four spaces
here we have four spaces
here we have six spaces
here we have eight spaces
here we have eight spaces
so when i is equal to one
## [62:00]
we are predicting one star then how many spaces we are predicting we are predicting eight spaces
then how many stars we are predicting we are predicting one star when i becomes two we
print two stars in the beginning in the end and we print six spaces then i become three we print three
stars in the beginning three in the end and four spaces in the middle four through four stars in the beginning four stars in the end
and two spaces in the end and two spaces in the middle then i becomes five we print five stars
## [62:30]
zero spaces and five stars
that's how things are behaving let's try to generalize this
for any value i for any row i we are printing exactly i number of stars in the beginning and i in the end
yes now if you look at the dimensions of the sticker here we have n rows
## [63:00]
n rows yes how many columns are there is how many columns are there
yes there are two into a number of columns two into n columns
and in every row i stars are in the beginning i are at the end
so how many space would be occupied by spaces
yes total is 2n and out of 2n i start at the beginning i at the end so we are left with
## [63:30]
2n minus two i spaces in the middle because total is 2n this is i this is i so this portion will be
2n minus 2n so now for every row we have to first print so let's write the code for this so for i
equal to one i less than equal to n i plus plus so now we have three components in every row first is
## [64:00]
print i number of stars we know how we can write i number of stars by writing the loop then next step is
to print 2n minus 2i spaces okay perfect once we have once these spaces are printed next next step is to
print it again i number of stars
## [64:30]
that's it and then we can do over and then we can do over and then we can do over and
we already know how we can print i stars by writing a loop that will run from 1 to y this will run a loop
that will go from 1 to 2n minus 2y again a loop that will be from 1 to i that's it that's how we can print this crown kind of shape
let's move to sublime and move there okay
## [65:00]
for and i equal to 1 you have any number of rows
first we need to print i stars then 2n minus 2i spaces then again i stars
let it print i stars first
## [65:30]
and a star same thing will be repeated here as well
now we want 2n minus 2y spaces so we need a loop that will run from 1 to this point
we can write this thing as we can write this thing as 2 into n minus i
that's it and then we go to the next thing
## [66:00]
so we got our desired result the crown we were looking for
this is it's something it is this this should most likely work this works good
## [66:30]
next we have this butterfly line okay very interesting
now we have to print a butterfly
so guys if we focus on the above part have we just printed this
did we just printed this above part right now you know what i do now we just want the inverted version of this
## [67:00]
yes yes we can just reverse the loop we can just reverse the loop yes so if this thing is our row number 1 2 3 4 and 5 again we want to print row 4 row 3 row 2 and row 1 and we are done
yes let's print this butterfly also
## [67:30]
this will print this will print this will print the above part that is the crown the same code
loop will go from n-1 to
hence we got our butterfly that's it
that's how easy it is
## [68:00]
is this is the crown we just discussed
## [68:30]
right right so row 1 row 2 row 3 row 4 row 5
yes we know how we can print this crown
now we just want to invert this part
so this will be what this is row number 2 row number 3 row 4 row 5
that's it so we print this crown but before reading this on top of this print from n to 2
## [69:00]
so this is the crown so this is the crown for us so this above loop will print the crown for us what we want we just want these rows on top of this in the reversed order so i will copy this code i don't even need to look what is inside this just give us the direction we need row n till 2 and do i minus this
hence hence we got our inverted tag
## [69:30]
so we want to check this one let's check this one okay so if you look at the output there is no extra space here in the default line itself they are asking for one space they are asking for one extra space here
so let's print a space in the middle
## [70:00]
we want one more space in the middle so just do a +1 here
so just do a +1 here just do a +1 here to print one more space in the middle
## [70:30]
this should be fine
i think this should work yes this works so i think we have discussed all the problems
yes we have discussed all the problems if you still have any doubts please reach out to us on discord we are there to open it to you
## [71:00]
thanks for watching see you in the next video
thanks for watching
## [71:30]
thanks for watching
## [72:00]
thanks for watching
## [72:30]
thanks for watching
## [73:00]
thanks for watching
## [73:30]
thanks for watching
## [74:00]
thanks for watching
## [74:30]
thanks for watching
## [75:00]
thanks for watching
## [75:30]
thanks for watching
## [76:00]
thanks for watching
## [76:30]
thanks for watching
## [77:00]
thanks for watching
## [77:30]
thanks for watching
## [78:00]
thanks for watching
## [78:30]
thanks for watching
## [79:00]
thanks for watching
## [79:30]
thanks for watching
## [80:00]
thanks for watching
## [80:30]
thanks for watching
## [81:00]
thanks for watching
## [81:30]
thanks for watching
## [82:00]
thanks for watching
## [82:30]
thanks for watching
## [83:00]
thanks for watching
## [83:30]
thanks for watching
## [84:00]
thanks for watching
## [84:30]
thanks for watching
## [85:00]
thanks for watching
## [85:30]
thanks
## [86:00]
thanks for watching
## [86:30]
thanks
## [87:00]
thanks
## [87:30]
thanks
thanks
## [88:00]
thanks
thanks
thanks
## [88:30]
thanks
thanks
thanks
## [89:00]
thanks
thanks
thanks
## [89:30]
thanks
thanks
thanks
## [90:00]
thanks
thanks
thanks
## [90:30]
thanks
thanks
## [91:00]
thanks
thanks
## [91:30]
thanks
thanks
## [92:00]
thanks
thanks
## [92:30]
thanks
thanks
## [93:00]
thanks
thanks
## [93:30]
thanks
thanks
## [94:00]
thanks
thanks
thanks
## [94:30]
thanks
thanks
## [95:00]
thanks
thanks
thanks
## [95:30]
thanks
thanks
## [96:00]
thanks
thanks
thanks
## [96:30]
thanks
thanks
## [97:00]
thanks
thanks
thanks
## [97:30]
thanks
thanks
## [98:00]
thanks
thanks
thanks
## [98:30]
thanks
thanks
## [99:00]
thanks
thanks
thanks
## [99:30]
thanks
thanks
## [100:00]
thanks
thanks
## [100:30]
thanks
thanks
## [101:00]
thanks
thanks
## [101:30]
thanks
thanks
## [102:00]
thanks
thanks
## [102:30]
thanks
thanks
## [103:00]
thanks
thanks
thanks
## [103:30]
thanks
thanks
## [104:00]
thanks
thanks
## [104:30]
thanks
thanks
## [105:00]
thanks
thanks
thanks
thanks
thanks
## [105:30]
thanks
thanks
thanks
## [106:00]
thanks
thanks
thanks
## [106:30]
thanks
thanks
## [107:00]
thanks
thanks
## [107:30]
thanks
thanks
## [108:00]
thanks
thanks
## [108:30]
thanks
thanks
## [109:00]
thanks
thanks
## [109:30]
thanks
thanks
## [110:00]
thanks
thanks
## [110:30]
thanks
thanks
thanks
thanks
## [111:00]
thanks
thanks
thanks
## [111:30]
thanks
thanks
thanks
## [112:00]
thanks
thanks
thanks
## [112:30]
thanks
thanks
## [113:00]
thanks
thanks
## [113:30]
thanks
thanks
## [114:00]
thanks
thanks
## [114:30]
thanks
thanks
## [115:00]
thanks
thanks
## [115:30]
thanks
thanks
## [116:00]
thanks
thanks
## [116:30]
thanks
thanks
## [117:00]
thanks
thanks
thanks
## [117:30]
thanks
thanks
thanks
## [118:00]
thanks
thanks
## [118:30]
thanks
thanks
thanks
## [119:00]
thanks
thanks
## [119:30]
thanks
thanks
## [120:00]
thanks
thanks
thanks
thanks
thanks
## [120:30]
thanks
thanks
thanks
## [121:00]
thanks
thanks
## [121:30]
thanks
thanks
thanks
thanks
## [122:00]
thanks
thanks
thanks
## [122:30]
thanks
thanks
thanks
## [123:00]
thanks
thanks
thanks
## [123:30]
thanks
thanks
thanks
## [124:00]
thanks
thanks
thanks
## [124:30]
thanks
thanks
## [125:00]
thanks
thanks
thanks
thanks
## [125:30]
thanks
thanks
thanks
## [126:00]
thanks
thanks
thanks
## [126:30]
thanks
thanks
thanks
## [127:00]
thanks
thanks
thanks
## [127:30]
thanks
thanks
thanks
## [128:00]
thanks
thanks
thanks
## [128:30]
thanks
thanks
thanks
## [129:00]
thanks
thanks
thanks
## [129:30]
thanks
thanks
thanks
## [130:00]
thanks
thanks
thanks
## [130:30]
thanks
thanks
## [131:00]
thanks
thanks
thanks
## [131:30]
thanks
thanks
thanks
thanks
## [132:00]
thanks
thanks
## [132:30]
thanks
thanks
## [133:00]
thanks
thanks
## [133:30]
thanks
thanks
## [134:00]
thanks
thanks
## [134:30]
thanks
thanks
thanks
## [135:00]
thanks
thanks
thanks
## [135:30]
thanks
thanks
thanks
## [136:00]
thanks
thanks
## [136:30]
thanks
thanks
thanks
## [137:00]
thanks
thanks
## [137:30]
thanks
thanks
thanks
## [138:00]
thanks
thanks
thanks
## [138:30]
thanks
thanks
thanks
thanks
## [139:00]
thanks
thanks
## [139:30]
thanks
thanks
thanks
## [140:00]
thanks
thanks
thanks
## [140:30]
thanks
thanks
thanks
## [141:00]
thanks
thanks
thanks
## [141:30]
thanks
thanks
thanks
## [142:00]
thanks
thanks
## [142:30]
thanks
thanks
## [143:00]
thanks
thanks
thanks
## [143:30]
thanks
thanks
thanks
## [144:00]
thanks
thanks
## [144:30]
thanks
thanks
## [145:00]
thanks
thanks
thanks
## [145:30]
thanks
thanks
thanks
thanks
## [146:00]
thanks
thanks
thanks
## [146:30]
thanks
thanks
## [147:00]
thanks
thanks
## [147:30]
thanks
thanks
## [148:00]
thanks
thanks
## [148:30]
thanks
thanks
## [149:00]
thanks
thanks
## [149:30]
thanks
thanks
## [150:00]
thanks
thanks
## [150:30]
thanks
thanks
thanks
## [151:00]
thanks
thanks
thanks
## [151:30]
thanks
thanks
thanks
## [152:00]
thanks
thanks
thanks
## [152:30]
thanks
thanks
thanks
thanks
thanks
## [153:00]
thanks
thanks
## [153:30]
thanks
thanks
thanks
## [154:00]
thanks
thanks
thanks
## [154:30]
thanks
thanks
thanks
## [155:00]
thanks
thanks
thanks
## [155:30]
thanks
thanks
thanks
## [156:00]
thanks
thanks
thanks
thanks
## [156:30]
thanks
thanks
thanks
## [157:00]
thanks
thanks
## [157:30]
thanks
thanks
## [158:00]
thanks
thanks
## [158:30]
thanks
thanks
## [159:00]
thanks
thanks
thanks
thanks
## [159:30]
thanks
thanks
thanks
## [160:00]
thanks
thanks
thanks
## [160:30]
thanks
thanks
thanks
## [161:00]
thanks
thanks
## [161:30]
thanks
thanks
## [162:00]
thanks
thanks
thanks
thanks
## [162:30]
thanks
thanks
thanks
thanks
## [163:00]
thanks
thanks
thanks
## [163:30]
thanks
thanks
thanks
## [164:00]
thanks
thanks
thanks
thanks
thanks
thanks
