# DSA-5-strings-2D-arrays

## [00:00]
great so guys today is today we'll be covering 2d iras and strings we'll begin with 2d iras first
and then we'll move on to strings check out all right so last week we have covered areas okay
this week we'll start with 2d iras first i hope you must have seen these board games
yes snake game tetris this is 2048 connect 4 tic tac torches right if you look at all of them
you will see one thing is common what is that one thing that everyone is kind everyone contains
## [00:30]
something a board some make a knike board right there is a 2d iris kind of structure
we have some rows and columns right so if you want to build any of these games in future
you must have clarity on 2d iras right with that let's begin what are 2d iras and how we can build
our programs in that
## [01:00]
2d iras so if you have to define what are 2d iras one very simple definition can be
2d iras are nothing but they are a collection
they are a collection of 1d iras they are a collection of 1d iras okay for example if you look at this 2048
chicken so if you look at the first row very first row it is an ira it is a 1d ira then again we have a 1d ira
## [01:30]
then again we have a 1d ira then again we have a 1d ira so can we say a 2d ira is nothing but a collection of 1d iras yes collection of 1d iras okay in 2d iras what else we have we have rows we have columns right so let me draw a 2d ira and let me ask you how many rows and columns are present in that
## [02:00]
okay guys if i ask you how many rows are there in this 2d ira
how many rows are there in this 2d ira let me just open the chat for this let's see how many of you
know what are rows and columns because most of the people answer this wrong
## [02:30]
is how many rows are present in this 2d ira is how many rows are there
yes perfect as in this we have
2d ira we have five rows this is first row then we have second row third row fourth row and fifth row
## [03:00]
okay so in this example we have five rows five rows are there and how many columns are there
first column second column third column fourth column there are four columns in this so we'll say this 2d ira
is of dimension five cross four it is of five cross four five rows are there and four columns are there we
always write rows first you always write rows first and then we write columns okay
## [03:30]
so this is how this is how 2d ira will look like now similar to 1d ira is this 2d ira will also have
some indexing check and indexing if you remember in arrays starts with zero it starts with zero
so what we can say this entire thing is what it is zero through zero through first row second row
row third row fourth row right this is fourth row row second row first row and zero through perfect
## [04:00]
similar to that we can have numbering on or indexing on columns also so index zero one two three
this entire thing is column zero column one column two and column three
perfect now if i ask you here how you will identify this what is the index of this particular cell what
## [04:30]
is the index of this particular cell so what will you say this element this cell lies in which row it
lies in row number two so first write the row number two so it is two and it lies in which column it lies in
column one so we will say the location or the index for this cell will be two comma one this will be
two comma one you always write the row index first then the column index see if i ask you about this cell
## [05:00]
guys what will be this cell yes this will be zero it is in zero through and it is in the third column so
zero zero zero comma three zero comma three okay let's try to figure out what will be the top left
what will be the coordinate of the top left element top left is this
it is in zero through and zero column it is zero through zero column if i ask you about the top right
## [05:30]
top right in this case would be this cell only it is in zero through and third column so zero comma three
zero comma three achcha what will be bottom left
bottom left will be this cell it is fourth row and then zero column so four comma zero four comma zero
## [06:00]
if i ask you bottom right bottom right would be this what is your cell this is fourth row in fourth row and
in third column so four comma three i hope these basics make sense to everyone that how indexing is defined
in 2d arrays yes so if i ask you let's say we want to change we want to make let's say this place as 12
## [06:30]
we want to make this place as 12 so what you can do first find the location you have cell carbon
like this is three comma row is three column is two so three comma two right so we will say up array of
three three comma two go when i say comma i just mean this is three comma two this three two go make it 12
make it
so this kind of code will write when we are working with 2d arrays
## [07:00]
two so let me know if it is clear or not okay so 12 percent says it's not clear okay
so i'll just quickly explain again quickly go through again i'll open chat also
## [07:30]
so you can ask
okay so what i said 2d is nothing but a collection of 1d arrays it is a collection of 1d arrays right
we have a lot of 1d arrays like this lot of 1d arrays like this okay in this we have certain rows and
columns so if you look in this chessboard we have a lot of rows lot of rows yes and a lot of columns also
lot of columns also chicken chicken chicken so if we have this board it has how many rows it has five rows
## [08:00]
and it has four columns so this is of dimension five cross four chicken similar to 1d arrays we have
indexing in 2d arrays also so if you see we'll say this entire thing is row zero this entire thing is a row one
then row two then row two then row three then row four then this entire thing this part it is column zero
## [08:30]
this is column one column two and this part is column three yes so whenever you want to find the
location of any cell for example this cell so this cell will lie in first row and second column first row and
second column so coordinates for this cell would be one comma two one comma two and similar to this logic
you can figure out the coordinates of every point that you are looking for okay i hope this makes sense
## [09:00]
yes
all right i think basics should be fine
okay all right so from this now the question is how we can create a 2d array in our code
in c plus plus how we can create a 2d array so yes how do we use to create a 1d array for example if
## [09:30]
you're getting input like this here there will be n elements elements will be a of 0 a of 1 a of 2 till
a of n minus 1 so we get if you're getting these elements so what code we used to write we used to
write achcha we want to create an array of size n of size n right and then we
write a loop to take the input of this 1d array
## [10:00]
yes that's what we used to do with 1d arrays
correct okay now in 2d arrays you will get two things what you will get first you will get
n what is n here n is number of rows okay so i'll just write for rows we will be using variable n and for
columns we will be using variable n
## [10:30]
okay n for rows and m for columns
we will get n and m here in the input first how many rows and how many columns are there
so if you look at this example in this we have five rows and four columns so input will be like
five four and then we will get some elements here
okay
all right then at the first place we will have which element we will have a of 0 comma 0 then we will
## [11:00]
have a of 0 comma 1 a of 0 comma 2 and then last will be a of 0 comma m minus 1
this will be our first row right next row would be everyone will have row number as one so row number
is one column is one column is zero then a of 1 comma 1 a of
1 comma 2 and so on till a of 1 comma m minus 1
## [11:30]
then this will keep on going till the last row last row will have row number as n minus 1 column
number will be 0 here then if you go towards the right it will be a of n minus 1 comma
one a of n minus 1 comma 2 and so on last cell would be a of n minus 1 comma m minus
## [12:00]
this is how our 2d array input will look like that's how we'll get the input
okay now the question is how we can create a 2d array in a program
if we want to create a 1d array of size 10 what we used to write we will write int
array of 10 so this will create a 1d array that will consist of 10 elements five six
## [12:30]
right this is a 1d array of size 10 now if you want to let's say create a 2d array
that has this same structure which is five rows and four columns so you can write
int array we need five rows and we need four columns so first you give number of rows
first give number of rows
## [13:00]
and then give number of columns
as soon as you write this line as soon as you write this line what will happen here in your code
is a 2d array of this type will be created a 2d array will be created in your program
now we have this 2d array with us okay now this has been created
because initially this 2d array will be filled with which value what value it will contain
## [13:30]
it can contain any garbage value it can contain any random value we don't know
it can have any garbage value it can have any garbage value right
okay now if you want let's say if you want to set this cell equal to 10 if you want to make this cell
equal to 10 what you can do you can write array of what is the index of this
## [14:00]
so row is 2 column is also 2 so 2 comma 2 make it 10. perfect if let's say you want to make this as 15
you can write array of this is row number is 3 column number is 1 so make this as 15
## [14:30]
that's how we can change the value at any location at any location if you want to print this again very
easy you can just use cout
cout if you want to take input only in this this particular cell you can do c in also you can just do c in
array of 3 comma 1 right so it will work normally as an integer variable only
## [15:00]
chicken so this 2d will also create integers but in this 2d form but in this 2d form
i hope this makes sense to everyone is everyone clear till this part any doubts if anyone wants to
ask anything specific to only this 2d arrays
yes
all right
## [15:30]
that's how we can create our 2d array now the question is how we can take input of a
general 2d array like this okay if we have let's say n if we had an array of size n that's how we take
input of a 1d array okay now how to take input of a 2d array is okay first we create a 2d array like this
int array first write number of rows what kitni hai that is n columns kitni hai m hai so write array of
## [16:00]
n comma n comma something like this so a 2d array will be created of dimension n cross m what whatever
values we get let's say n is 5 m is 4 will get this structure perfect initially everyone will have a garbage value
okay fine next task is to take input next task is to take input
## [16:30]
now how do we take input for this part how do we take input for this part let's go in a step by step
manner first let's focus on how we can take input for this how we can take input for this if you closely
observe here the row number stays same row number stays same what is changing yes the column number is
## [17:00]
changing the column number is changing so to take input of just this part just this part can i write a loop
like this for let's say j equal to zero j less than m j plus plus take input of of this row so this row is
constant this row number is constant this row number is constant is same can i do c in array of 0 comma j
## [17:30]
just to take input of this first row can we do this i think we can do this right now to take input of the next row
i think again we have to write the same code but with this value one
yes to take input of the next row we have to just make this value two and again the same code
so again this part is repeating so again can we put this in a loop
## [18:00]
can we again put this part in a loop like this
we have to do this for every row right so for i equal to zero i less than n i plus plus
instead of zero right first i will be zero
first i will be zero so take input of the very first row ticket done then i will become one take
## [18:30]
input of the first row then i will become two then take input of the second row then i will become three
take input of the third row and so on so is everyone able to understand that how this loop
how this nested loop will help us get the input of the 2d array is everyone able to understand this part
how we are taking input of the 2d array yes or no
## [19:00]
open the chat and see
yes okay okay cool cool great okay okay so this will help us take the input of the
2d array next thing is how we can display it how we can print this 2d array so to print this 2d array can
we again use this loop can we again use this loop to display the 2d array
## [19:30]
let's say we want to print
we want to print this 2d array
in a row wise fashion
we can just write this instead of c in we can do c out instead of c in we can do c out
## [20:00]
and once this row is completed once this row is completed what we should do we should put an end
del here we should put an end here
we should put an end here okay so let's write this code on an id to see if it works or not
## [20:30]
okay this will give you more clarity so let's move to code forces we can run it there
in open group
so guys i have already added assignments so if you feel the class is going slow and you already know
the topic you can start solving these assignments if you can
## [21:00]
if any people can stay here with me and we can learn together
okay cheeky so let's write the boilerplate code i will stream
using namespace
let me zoom it a little bit
name space std int may
so let's say we want to create a 2d array of let's say 3x3 values we want to put in as 1 2 3 4 5 6 7 8 9
## [21:30]
okay let's make this of 3 cross 4
so 3 rows are there and 4 columns are there so
one two okay so first we'll take input for these two numbers number of rows number of columns
so int n is for rows m is for columns take the input
once the input is taken we will create a 2d array of dimension n cross m first is for rows then is for
## [22:00]
columns so this structure is now ready in our code but they will have garbage values they will have garbage
values okay now first task is to take input of the first row this one two three one to take input of just first row
we can write code something like this key for int j equal to 0 j less than m j plus plus you can do c in
## [22:30]
array of 0 comma j
just for this first row you can do this to take input of the next row
you have to do something like this make it one here now for the next row again you have to take input like
this
okay so if you see things are repeating here zero one two same thing is repeating only this part is changing
## [23:00]
so can we again put this in a loop like this we have to do this for all the rows from one to n
so this code will help us take the input of the 2d array take the input of the 2d array right now once
the input is taken we can simply display it in the same fashion
## [23:30]
same fashion like this we can do c out
and once this row is completed once this row is completed we can do an end in so that we move to
the next line okay let's run this code
and this works as expected we're getting the output as expected
## [24:00]
all right so in almost every 2d array problem the input will be taken like this only so this part
will mostly never change this will remain same only
okay that's how we can take input of 2d arrays
all right is this clear to everyone does anyone want to ask anything
i'll spend two more minutes then we'll move a little faster
## [24:30]
yes something similar to the pattern printing correct please repeat sir so pradeek which part you want me to repeat
now there is no better way to take input this is the only way to take input for this
whole part to repeat so that won't be like possible right now to tribute the whole part
for this uh for this number question how to create empty size array so if you want to create an empty
## [25:00]
size array the first of question is why will you want to get an empty size array
because in c plus plus once the array is created you cannot change its size
if you create an array of empty size what's the point of it what's the use of it so we never get an
empty size array in c plus plus and this is what is disturbing okay i'll turn that off just give me a second
## [25:30]
okay repeat the input part repeat the input part
input drain and current okay okay so let's see this code
is not going to be here to be clear okay now we have to take input right so i'll just
## [26:00]
move this to scaried row so this first row
this is row number zero
row number two right then row zero you can just trim this down
## [26:30]
column two column two column three okay now guys in which order we have to take input
first input has to be taken of this cell this cell is a of
## [27:00]
or array of 0 0 0 0 0 then they will take input of this number that is 0 1
then input of this part it is array of 0 2 input of this part it is 0 3
and then we take input of the first true 0 0 0 0 1 0 2 0 3
## [27:30]
okay then input iska lena
is this one is a part of this one is a part of this one is a one 0 1 1 1 1 2 1 3 then next kya hooga 2 0 2 1 2 2 2 2 2 3 right
right now how that code is helping us how that code is helping us how that code is helping us
how that code is helping us
## [28:00]
how that code is helping us
how that code is helping us
how that code is helping us
how that code is helping us
so if you see initially i will be zero
initially i will be zero
you enter this loop
j kya hai
j is also zero
## [28:30]
right you take input in 0,0 perfect
us ke baad kya hooga j will become 1
now you take input of this in 0,1 perfect then what will happen j will become 2
you take input in 0,2
say then j will become 3
then you take input in 0,3 perfect then j will become 4
so when it becomes 4 now 4 is not less than 4 so kya hooga
loop se bhaar a jayega right and we will do i plus plus
## [29:00]
we will do i plus plus i will become 1 and j will now again start from 0
now we will take input of this 1 0 perfect then j will become 1 1 1 perfect then
1 2 say then 1 3 perfect j becomes 4 this row is completed she can move to the next row
is loop sa bhaar a jayoga do i plus plus i becomes 2
j becomes again 0 to take input of this part
## [29:30]
okay that is 2 comma 0 then 2 comma 1 then 2 comma 2 and 2 comma 3 j becomes 4 this row is completed
okay do i plus plus when you do i plus plus again 3 is not less than 3 this loops also fix this loop also
if you relate this to pattern printing you will see it is kind of very similar to that
## [30:00]
i hope this makes sense now
is this clear
## [30:30]
okay
similar to this we have this code to print this 2d array so instead of just seeing what we have done
we have just used c out to print this 2d array in this row wise fashion in this row wise fashion
i hope this makes sense now
## [31:00]
is it is not visible my screen was not visible oh no my bad my bad my bad
all right all right all right
repeat repeat repeat i'll repeat i'll repeat i'll repeat no worries i'll repeat so we'll move to the next
question that is uh print 2d array column wise and with that you will get the intuition for this as well
## [31:30]
okay
works
okay can you guys up screen can you guys see my screen
yes great okay
## [32:00]
okay let's say we are given this 2d array in the input this 2d array is
one one one seven six two five nine eight three one six eight five two one six six five nine
## [32:30]
twelve and seven he can now for example we are given this 2d array in the input
earlier we have printed the 2d array row wise like this we printed 2d array like this in a row wise fashion
okay now the task is to print this 2d array in the column wise fashion like this first print this
## [33:00]
column then print this column then print this column and then print this column so for this input the result would be
one five one two five that you print these elements first
then you will print these elements this will be seven nine six one nine then you print these elements
this will be six eight eight six twelve then you print these elements this will be two three five six
## [33:30]
okay so now we have to print elements
now we have to print elements in the column wise fashion
print elements in the
column wise fashion
now let's say the input part is already done how many input lately already input is done
## [34:00]
now once the input is done what is the next part how will you start printing these values how you will start printing these values
you will start first of all from column zero
first you will print column zero
this is column zero you will print
then you will print
column one
then you will print
column two then you will print the elements of
column three
then you will print the first loop should be of column that we have to print column zero column one column two until the last point then column three yes
## [34:30]
can we write code like this
okay for j equal to zero
j less than m j plus plus
we have to print every column right
so first print column zero
column zero column one column two column three
## [35:00]
okay so what we have done here is now column number is fixed
now column number is fixed
okay
let's say now initially we are at column zero
we are at this column zero
now what all elements we have to print
we have to print a of or array of zero zero
then a of
## [35:30]
one zero
then a of two zero
a of three zero
and a of four zero
right we have to print this
if you see this column number is fixed
this column number is fixed
we just have to loop over this
we just have to loop over this
so we should start our loop from zero
and go till the last row
## [36:00]
so now column number is fixed
write a loop
to print this column
here column number zero
you print the element at zero through
then the first row
second row
third row
fourth row
same come will do with one
you print this seven
then this
this
this
so once the column number is fixed
we write a loop
## [36:30]
for all the rows
and here we just
and here we just
do
c out
array of
i comma
chicken
are you guys able to understand this
that how this code will print
all things column wise
is
## [37:00]
j is fixed to zero
j is fixed to zero
then we say we are changing row numbers
so row number one
so row number zero
will print this
then row number will become
one
it will print this
it will become two
we'll print this
print this
print this
once all rows are completed
once all rows of this column is completed
we go to the next column
and then repeat this process
## [37:30]
then we go here
repeat this process
then we go to this column
and repeat this
does this make sense to everyone
that how we are trying to print it column wise
yes or no
i hope my screen was shared this time
yes
cool
so if you see
## [38:00]
what i have done is
now to print row wise
we have written code like this
to print row wise
okay
now to print column wise
what we can say
we can move the loop of j above
and move the loop of i here
inside this
we have just done this change
that's it
## [38:30]
i have not altered
the above code
do not change that
just change
once input is taken
then only thing
how you have to solve it afterwards
but do not change this part
so now if you see
or maybe you can remove handle
for a moment
to see all the limits in a single line
if you are getting 147
say perfect
then we have
258
## [39:00]
perfect
then we have 369
perfect
then we have
123
okay
so how this works is
that first we are saying
okay
column number is zero
column number is zero
so print all the rows
of this column
then column number will become one
print all the rows
column number will become two
print all the rows
column number becomes three
print all the rows of this
tick
well it is zero
you will see
print all the rows
## [39:30]
so this will cover
zero zero
this will cover
one zero
till last
that is
n minus one
comma zero
he just
karo gaya
is ke liye
then what will happen
j will become one
and repeat the same process
j will become two
repeat the same process
j will become three
repeat the same process
chicken
i hope this makes sense to
everyone that how we can
print
row and column wise
## [40:00]
so both these it's not that
difficult
if you have understood
pattern printing properly
this would be very easy
it will be cakewalk to
understand this
yes
all right
okay
now let's solve some
tricky problems based on this
let's solve
## [40:30]
wave print
first let's do it
row wise
now what is
wave print
for example if we have
this 2d array with us
we have this 2d array with us
screen i think visible
okay
## [41:00]
now you have to print elements
in a wave fashion
what is wave fashion
you have to print elements
in this order
one seven six two
then you have to print this
then print this
then print this
then print this
so you're going like a wave
to print all elements of 2d array
in a wave fashion
so this will be
first we will print this
these elements
one seven six two
## [41:30]
we'll print
one seven six two
from this two
we will go where
we'll go to this part
this is
three eight nine five
so this part is also covered
then we have to print
all these elements
this one six eight five
one six eight five
## [42:00]
then we have to cover all these elements
this is
six six one two
then we have to cover all these elements
this is
five nine
twelve and seven
okay
so you have to print all the elements in a wave fashion like this
like this
## [42:30]
now how we can print this
how we can print this 2dr in a wave fashion
has any ideas
what we can do
to print this 2dr in a wave fashion
let me upon the chat
let's see if anyone has any idea
if else if condition okay even odd
correct correct
## [43:00]
yes yes
that's good observation
good observation
so if you look carefully
for all even indices
for all even indices
let's say row 0
row 2
row 4
we are printing elements from
left to right
from left to right
from left to right
for all even rows
we are printing elements
left to right
## [43:30]
and for all odd rows
for all odd rows
we are printing elements from
right to left
from right to left
for all odd rows
we are printing elements from
right to left
chicken
so first of all we know
how we can print
in a normal
row order
## [44:00]
how we can print
in normal row order
we know that
yes
we are printing elements from
right to right
we are printing elements from
right to right
we are printing elements from
right to right
we are printing elements from
## [44:30]
right to right
we are printing elements from
right to right
we are printing elements from
right to right
we are printing elements from
right to right
we are printing elements from
right to right
we are printing elements from
right to right
we are printing elements from
right to right
we are printing elements from
right to right
we are printing elements from
right to right
we are printing elements from
right to right
we are printing elements from
right to right
we are printing elements from
right to right
we are printing elements from
right to right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
## [45:00]
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
## [45:30]
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
## [46:00]
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
## [46:30]
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
## [47:00]
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
## [47:30]
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
## [48:00]
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
## [48:30]
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
## [49:00]
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
## [49:30]
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
## [50:00]
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
## [50:30]
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
## [51:00]
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
## [51:30]
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
## [52:00]
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
## [52:30]
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
we are printing elements from
right
## [53:00]
we are printing elements from
right
now based on the
the parity based on the
row is even or odd
we have to decide
that we have to print it
left to right or
right to left
that's it
very easy
so because we have to
print it in a row-wise
fashion
the outer loop
will be of row
the outer loop
will be of row
so for i equal to 0
i less than n
that is number of rows
okay
we can say
## [53:30]
if the row number is even
if the row number is even
if i mod 2 is 0
we have to print
left to right
otherwise
we have to print
right to left
we have to print
right to left
all right
how we can print elements
## [54:00]
of the row number
and we have to print
the row number
## [54:30]
and we have to print
the row number
and we have to print
the row number
and we have to print
the row number
and we have to print
the row number
and we have to print
the row number
and we have to print
the row number
and we have to print
the row number
and we have to print
the row number
and we have to print
the row number
and we have to print
the row number
and we have to print
the row number
and we have to print
the row number
and we have to print
the row number
and we have to print
the row number
and we have to print
the row number
and we have to print
the row number
right to left
## [55:00]
very easy
let's say you are here
right
you are at this row
you have to
want to print elements
left to right
start your
column number
from zero
and good
with the last
chicken
so column number
will start from
## [55:30]
j equal to zero
j less than m
j plus plus
do
c out
array of i comma j
all right
and when the row number
is odd
then we have to print
## [56:00]
right to left
print
right to left
like this
like this
so we will start
from the last column
and go up till zero
and go up till zero
now what will be the
last column
last column will have
which index
last column will have index
m minus one
m minus one
it will have
m minus one
so we start our
loop from
j equal to
m minus one
j greater than equal to
## [56:30]
zero
j minus minus
and we can just do
c out
array of
i comma i comma
that's it
that's how we can
do the
wave printing in the
row wise fashion
ki agar row
sorry
row
agar even
print left to
right otherwise
print right to
left
## [57:00]
that's it
i hope this makes sense
to everyone
that how we are able to
print this 2dra in a
wave fashion
in a wave fashion
so if you were clear
with the previous two
questions this will be
very easy
so just have to take
care of the parity
of the
row
okay
## [57:30]
cool
great
now guys if i ask you
to print
the 2d array
in wave print again
but now in column wise
fashion like this
if we had to print this 2d array
again in a wave fashion
but column wise
something like this
## [58:00]
something like this
so now
the outer loop
should be of what
row or column
first we have to print
column 0
then column 1
column 2
column 3
the outer loop
the first loop
that should be of
column
so we'll write
for j equal to 0
j less than m
j plus plus
so we have here
column based
okay
now can we apply
that same logic
here also
## [58:30]
if column number
is even
if we have
an even column
if the
column number
is even
we are going
top to bottom
we are going
top to bottom
yes
going top to bottom
and when
the column
number is odd
when it is odd
we are going
bottom to top
we are going
bottom to top
if it is an odd column
## [59:00]
we are going
bottom to
top
that's it
that's it
so once the
column number
is fixed
you decide
based on the
column number
if this
column number
is even
go from
top to bottom
go from top
to bottom
else
## [59:30]
else
go from
bottom
to top
bottom
to
top
now
how do we travel
from top
to bottom
how do we travel
like this
so row number
will start from
zero
and we will go
till the last
yes
and do
you do
## [60:00]
your upper
is
gout
array of
i comma
j
okay
and if you
want to
print
bottom
to top
then
your loop
will start
from the
last row
and we will
go till the
very first
row
to the
very first
row
so we will
start
from
n
minus
one
will go
up till
zero
i
minus
minus
## [60:30]
c
out
array
of
i
j
that's
it
so whenever
you get
this way
print
question
you can
clearly see
it is
kind of
alternating
once you
go
top to
bottom
top to
bottom
here
bottom
to
top
bottom
top
so based
on
order
even
you
can
decide
ki
hamai
kaise
move
karna
i hope
these two
questions are
clear to
everyone
of wave
printing
that how
we can
print
wave
## [61:00]
in a
row
wise
fashion
or a
column
wise
fashion
yes
great
now let's
uh
solve
very interesting
problem
based on
this
we have
covered
covered
how
we can
print
normally
row
wise
i hope
everyone
knows
how
we can
print
now
row
wise
how
we can
print
column
wise
then how
## [61:30]
we can
print
in
form
of
wave
wave
row
wave
column
now let's
do one
more
traversal
let's
try to
print
only the
boundary
elements
only the
boundary
elements
that
question is
very
interesting
say we
have this
2d
array
okay
## [62:00]
now we
have to
cover only
the boundary
elements
so we have
to print
elements in
this order
first print
1762
then print
this
then print
this
then print
this
now our
focus only
is only on
the boundary
elements
this boundary
these boundary
elements
## [62:30]
we have to
only print
the boundary
elements
okay
now if you
look at this
question for the
very first time
this may look
a little overwhelming
here how we can
print the boundary
in this order
how we can print
the boundary
elements in this
order
okay we
want 1762
then 3567
1295
then 215
okay
## [63:00]
but let's
break this
bigger problem
to print
boundary into
4 small
sub problems
yes if I
ask you to
just print
this first
row
just print
this first
row
can everyone
do this
can everyone
print this
first row
yes
how will you
do that
just ask
first row
print
just print
the
first row
just write
## [63:30]
we have to
print first row
row number
will be 0
okay
and column
number will
keep on changing
okay
we can write
for j
equal to 0
j
j less than
m
j plus plus
c out
array of
because row number
is 0
I can simply put
0 here
right
## [64:00]
now this part
is covered
what is the next
part
after this guys
we have to cover
which point
we have to cover
this part
now be very
careful we don't
have to print
this two again
this has already
been printed by
this loop
these four
elements have
been covered
now we have to
focus upon this
part
focus upon this
## [64:30]
part
okay
what it is
it is the last
column
it is the last
column that we
have to print
last column
okay
it is last
column
so what will
be the index
or the number
of this last
column
it is three
in this case
but if I have
to generalize
it
let's say
n cross
m fashion
this number
will be
m minus
one
so last
## [65:00]
column means
column is
m minus
one
first row
means
row was
zero
okay
okay
now we have
to focus
upon this
last column
so
sabke liye
column number
will remain
same
that is
m minus
one
what will
change
the row
number will
change
the row
number will
change
and from
which row
we should
start printing
should we
start printing
from the
zeroth row
or from
## [65:30]
the first
row
correct
we should
start printing
from the
first row
why
because we
want to
cover these
elements
then this
element will
also be
included
we don't
want that
so our
loop will
start from
one
I can
write
for
i equal
to one
i less
than n
what is the
very last
row
do i
plus plus
and just
do
c out
## [66:00]
array of
this i
will
change
and
column
number
will
remain
same
for
everyone
that is
m minus
one
that is
m minus
one
i hope
this
part is
clear to
everyone
so the
very first
loop will
cover
this thing
first row
then this
## [66:30]
part will
cover
the last
column
the last
column
okay
next thing
is
we have
to print
all these
elements
now what
it is
it is the
last row
it is the
last row
last row
means
row number
will be
equal to
what
row number
## [67:00]
will be
equal to
four
if i
talk
in terms
of
n
this
row
number
will
be
n
minus
one
this
will
be
n
minus
one
so
row
will
be
n
minus
one
perfect
now
we have
to go
from
right
to
left
okay
row
number
is
fixed
row
number
is
fixed
now
guys
what
is
changing
what
is
changing
the
column
number
is
changing
the
## [67:30]
column
number
is
changing
for
these
cells
now
we
should
start
our
journey
from
which
cell
from
which
column
the
last
column
or
the
second
last
column
yes
you
start
from
the
second
last
column
second
last
column
will
be
m
minus
2
we
we
start
our
journey
from
the
second
last
column
m
minus
2
we
go up
till
0
we
do
j
minus
minus
and
## [68:00]
do
c
out
here
row
number
is fixed
row
number
is
what
it
does
n
minus
1
row
number
is
n
minus
1
what
is
changing
this
column
number
is
changing
this
column
number
we
can
add
space
also
that
is
not
a
problem
now
this
will
cover
the
## [68:30]
last
section
as
well
this
last
row
section
as
well
we
have
printed
these
elements
these
elements
these
elements
now
only
this
part
is
left
only
this
part
is
left
now
how
to
print
this
last
part
how
to
print
this
last
part
this
is
what
it
is
the
first
column
now
it
is
the
first
column
first
## [69:00]
column
means
column
number
will be
equal
to
0
column
will
be
equal
to
0
perfect
now
column
number
is
fixed
that
is
0
now
in
which
order
we
should
start
printing
we
should
start
from
here
and
go
till
the
top
so
guys
from
which
row
we
will
start
from
the
last
row
or
the
second
last
row
yes
we
start
from
the
second
last
## [69:30]
row
and
go
till
which
point
till
the
0
row
or
the
first
row
yes
till
the
first
row
so
we
start
our
journey
from
the
second
last
row
that
will
be
n
minus
2
and
we
go
till
1
going
i
minus
minus
and
we
do
c
out
array
of
so
here
row
number
is
changing
and
## [70:00]
column
number
is
always
0
column
is
always
that's
how
we
can
solve
a
complex
looking
problem
by
breaking
into
smaller
sub
problems
here
a
big
problem
may
look
little
scary
how
we
can
print
this
in
a
boundary
fashion
but
if
you
break
it
down
into
4
smaller
parts
here
we
can
do
easily
do
this
part
then
## [70:30]
the
solution
will
become
very
easy
this
will
become
very
easy
is
this
clear
to
everyone
is
everyone
clear
with
this
any
doubts
yes
## [71:00]
print
the
last
row
y
m
minus
1
y
m
minus
1
y
m
minus
1
okay
so
so
in
why
I
put
m
minus
1
here
what
will
be
the
value
of
this
if
I
ask
you
here
it
is
the
last
column
last
column
number
## [71:30]
if
let's
say
make
a
2D
array
of
n
cross
m
if
2D
array
is
of
n
cross
m
so
this
is
0th
row
first
row
second
row
last
row
will
have
what
row
number
it
will
have
n
minus
1
row
number
this
will
be
n
minus
1
okay
## [72:00]
this
is
column
0
column
1
column
2
last
column
will
have
what
column
number
this
will
have
column
number
as
m
minus
m
minus
so
that's
why
I've
written
here
m
minus
to
cover
all
elements
of
the
last
column
so
if
you
see
here
what
I've
done
is
the
first
loop
covers
this
part
and
the
second
loop
covers
this
## [72:30]
part
and
third
loop
covers
this
part
and
the
fourth
loop
covers
this
right
so
here
if you
see
in the
first
row
we are
going
from
column
0
to
last
then
in
the
second
part
we
start
from
row
1
and
go
to
last
row
in
which
everyone
will
have
this
column
number
right
then
we
cover
this
## [73:00]
part
in
which
everyone
will
have
this
row
n
minus
1
and
column
will
change
from
second
last
to
0
second
last
to
0
then
we
cover
this
part
where
we
start
from
the
second
last
row
that
is
n
minus
2
and
we
go
till
the
second
row
from
the
top
that
is
the
first
row
this
index
one
does
this
make
sense
now
why
this
was
m
minus
1
test
## [73:30]
seems
incorrect
we
can
discuss
that
as
well
yes
correct
clear
great
so
we
have
covered
the
most
important
part
of
2D
arrays
now
if
we
go
to
assignments
of
2D
arrays
so
we
have
done
this
row
order
column
order
then
we
have
done
this
wave
1
2
## [74:00]
and
boundary
we
have
covered
the
hard
portion
of
the
assignment
now
what
is
left
is
find
maximum
guys
in
this
problem
we
are
given
a
2D
array
and
we
have
to
find
the
maximum
element
in
this
2D
array
any
ideas
how
we
can
solve
this
is
this
a
hard
problem
what
do
you
think
can
everyone
find
the
max
element
of
this
2D
array
yes
## [74:30]
or
no
what
you
can
do
just
take
the
input
input
is
taken
right
then
you
want
to
find
the
maximum
element
now
instead
of
printing
the
2D
array
we
want
to
find
maximum
again
we
can
use
the
same
approach
we
can
maintain
answer
equal
to
let's
say
we
can
assume
this
first
cell
is
the
maximum
that
is
array
of
0
0
and
## [75:00]
now
travel
in
the
2D
array
you
can
travel
in
row
wise
fashion
or
column
doesn't
matter
both
will
be
valid
here
and
here
you
can
check
that
if
array
of
i
j
is
better
than
the
answer
update
answer
to
array
of
i
j
that's
it
can
easily
print
the
maximum
element
of
the
2D
array
does
## [75:30]
this
make
sense
to
everyone
it
how
we
can
find
maximum
of
2D
array
it
is
similar
to
1D
arrays
only
now
print
compare
next
problem
is
we
want
to
search
in
2D
array
so
## [76:00]
we
know
how
to
search
in
1D
arrays
similarly
we
can
search
in
2D
array
also
what
a
problem
now
then
we
have
some
row
column
specific
questions
now
this
question
is
row
minimum
here
we
have
a
2D
array
like
this
here
we
will
print
three
numbers
first
we
have
to
print
the
minimum
of
this
entire
row
minimum
kya
hoga
iska
1
hoga
iska
## [76:30]
minimum
kya
hoga
4
hoga
iska
minimum
7
we
print
7
for
this
minimum
is
0
we
print
0
in
this
minimum
is
2
we
print
2
here
minimum
is
0
we
print
0
minimum
is
1
we
print
1
here
minimum
is
1
we
print
1
so
how many
of
we
can
solve
this
how we
can
find
the
minimum
of
every
row
minimum
of
## [77:00]
every
row
so
we
want
to
find
minimum
of
every
row
so
first
thing
the
outer
loop
the
first
loop
should
always
be
of
what
row
or
column
we
go
here
we
take
the
input
now
we
want
to
find
minimum
of
every
row
so
this
## [77:30]
loop
will
help
us
travel
on
every
row
from
0
to
n
we
can
say
the
minimum
of
this
ith
row
is
currently
array
of
i
comma
0
and
now
we
can
travel
in
this
entire
row
to
find
the
minimum
so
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
say
if
the
current
element
that
is
array
of
i
j
if
it
is
better
than
the
smaller
than
the
answer
then
## [78:00]
update
your
answer
to
array
of
i
j
and
once
this
loop
is
completed
we
will
have
the
minimum
of
the
current
row
so
we
can
print
this
input
let's
copy
the
input
from
there
and
we
## [78:30]
get
minimum
of
the
each
and
every
row
if
we
would
have
to
find
then
the
outer
loop
would
be
of
column
and
then
we
will
say
let's
say
this
is
column
0
we
want
to
find
minimum
of
this
column
then
this
column
then
this
column
so
initially
you
assume
the
minimum
element
top
most
so
if
it
is
the
minimum
## [79:00]
this
is
at
width
cell
it
will
be
in
column
j
and
it
will
be
in
the
first
row
that's
it
that's
how
we
can
find
minimum
of
every
column
first
loop
will
be
of
column
you
are
on
0
column
assume
it
is
the
maximum
element
travel
on
this
print
it
then
go
to
the
next
column
assume
it
is
the
minimum
## [79:30]
travel
through
this
print
the
answer
then
assume
it
is
the
minimum
travel
through
this
print
the
minimum
so we
have
these
basic
questions
i hope
everyone
can
solve
this
now
we
have
already
covered
the
harder
part
any
doubts
in
this
any
doubts
in
this
2D
area
part
we
can
take
doubts
for
5
minutes
then
we
can
start
with
the
next
topic
any
## [80:00]
doubts
last
last
two
question
in
1D
area
problem
last
two
question
in
1D
area
problem
that
will do
last
don't
don't
worry
currently
focusing
on
2D
areas
part
in
this
part
row
## [80:30]
with
maximum
once
question
seems
incorrect
could you
please
check
we can
solve
this
we can
solve
this
you can
just go to
slides
dot
career
dot
def
you can
find
everything
there
we
solve
medium
and
hard
## [81:00]
questions
from
webdev
callback
assignment
sections
so
you can
ask
this
in
discord
TS
will help
you
regarding
this
I'm not
teaching
webdev
learning
DSA
today
alright
boundary
diversity
for second
input
boundary
for
second
yes
so
guys
we
have
discussed
how
we
can
print
the
## [81:30]
boundary
traversal
when
we
have
a
2D
but
sometimes
it
can
happen
we
get
only
one
single
row
it
can
happen
or
there
is
one
single
column
in
that
case
if
we
have
one
single
row
or
one
single
column
then
what
is
our
answer
that
array
itself
that
array
itself
so
you
can
just
have
a
check
at
first
here
if
n
is
one
just
## [82:00]
print
those
elements
or
else
if
column
is
one
just
print
that
elements
otherwise
apply
the
logic
we
discussed
but
but
there is
some
way of
printing
border
elements
in
pattern
printing
to
why
not
do
with
that
way
so
if
we
do
with
that
way
the
## [82:30]
problem
will
be
if
you
go
with
that
way
here
if
let's
say
you
do
with
that
way
this
row
will
be
fine
but
when
you
go
to
next
row
then
what
gets
printed
then
5
gets
printed
then
2
gets
printed
then
5
9
12
7
so
elements
print
this
order
1
7
6
2
then
5
then
but
## [83:00]
kya
elements
this
order
do
we
want
elements
in
this
order
no
we
want
elements
in
this
order
there
is
a
problem
right
so
we
have
to
apply
this
logic
only
okay
okay
okay
i think
many people
have
doubt
in
row
with
maximum
once
let's
solve
that
okay
## [83:30]
let's
see
what
is
that
question
row
with
maximum
once
okay
okay
so
the question
says
we are
given a
binary matrix
what does
binary means
## [84:00]
binary means
zero or
one
your task
is to
find
the
index
of
the
first
row
that
contains
maximum
number
of
ones
okay
let's
see
let's
see
some
example
i'll
just
copy
this
example
and
then
share
my
screen
here
so
we
have
zero
one
one
one
zero
zero
one
zero
one
let's
take
a better
example
let's
say
one
one
one
zero
one
zero
one
## [84:30]
okay
first
let's
say
we have
this
two
d
array
with
us
we
have
this
two
d
array
with
us
this
is
row
zero
row
one
row
two
row
three
row
four
row
five
this
is
the
two
array
given
to
us
all
right
if
i
ask
## [85:00]
you
how
many
ones
are
there
in
the
zero
row
now
are
coming
two
times
we
have
two
ones
present
here
then
how
many
ones
are
present
in
this
row
only
one
this
row
has
how
many
ones
two
rows
two
ones
how
many
ones
here
three
ones
how
many
ones
here
only
one
how
many
ones
here
two
## [85:30]
ones
now
if
i
ask
you
which
row
contains
maximum
number
of
ones
which
row
contains
maximum
number
of
ones
in
this
case
the
row
will
be
this
third
row
this
third
row
is
the
winner
which
contains
maximum
amount
of
ones
so
for
this
example
our
answer
will
be
three
here
row
that
contains
## [86:00]
maximum
amount
of
ones
is
three
it
is
the
third
row
okay
let's
look at
one
more
example
okay
okay
in
this
case
first
row
or
the
zeroth
row
contains
two
ones
it
contains
one
two
times
next
## [86:30]
row
contains
one
only
once
next
row
contain
one
two
times
yes
if you
see
here
we
have
a
tie
that
both
of
them
contains
maximum
amount
of
ones
now
how
to
resolve
this
tie
which
one
of
them
will
win
will
zeroth
row
wins
or
the
second
row
wins
who
wins
here
so
tiebreaker
is
given
in
the
problem
as
the
first
row
## [87:00]
the
row
with
a
lesser
index
so
in
this
case
the
winner
will
be
row
number
0
winner
will
be
row
number
0
first
first
first
of
all
is
everyone
able
to
understand
the
question
yes
or
no
yes
cool
now
the
question
is
## [87:30]
how
we
can
solve
this
so
one
thing
makes
sense
here
we
have
to
go
to
every
row
and
check
if
this
is
better
than
our
answer
or
not
so
initially
we
can
assume
best
row
is
1
we
can
assume
best
row
is
the
very
first
row
that
is
at
0
that
is
at
0
or
maybe
you
can
take
it
as
minus
1
also
here
we
have
not
found
## [88:00]
out
we
have
not
found
out
the
answer
yet
best
row
is
minus
1
and
we
can
maintain
a
max
count
variable
a
max
count
variable
okay
now
we
start
from
the
very
first
row
this
row
we
will
do
this
for
all
the
rows
for
i
equal
to
0
for
i
less
than
n
i
plus
plus
now
we
are
on
## [88:30]
this
row
how
to
check
how
many
ones
are
present
in
this
row
how
to
count
how
many
ones
are
there
in
this
row
you
can
maintain
a
counter
you
can
maintain
a
counter
for
this
row
count
is
0
now
travel
through
all
the
elements
of
this
row
and
increase
the
count
if
we
see
a
1
we
can
say
for
j
equal
to
0
j
less
than
## [89:00]
n
j
plus
plus
we
can
say
if
array
of
ij
is
equal
to
1
do
count
plus
plus
right
that
that
so
we
can
find
the
count
of
once
in
this
row
in
this
case
now
we
can
compare
here
if
this
count
if
## [89:30]
this
count
is
more
than
the
maximum
count
in
that
case
we
update
our
max
count
to
this
count
and
at
the
same
time
we
say
the
best
row
will
be
i
best
row
will
be
i
does
this
code
make
sense
## [90:00]
to
everyone
if
you
think
carefully
it
is
same
as
the
question
of
done
in
1
d
array
find
the
maximum
with
its
location
we
are
giving
a
track
of
location
also
with
the
same
concept
we
have
counted
how
many
ones
are
coming
in
this
row
if
that
count
is
better
than
the
max
update
the
max
count
at
the
same
time
store
that
is
this
i
that
is
this
i
row
is
## [90:30]
this
part
late
everyone
how
did
we
find
the
best
row
and
once
this
part
is
completed
we
can
just
print
the
best
row
first
this
loop
will
check
for
the
0
row
then
the
same
part
will
repeat
for
the
next
row
so
if
you
want
I
can
do
a
quick
dry
run
for
this
you
## [91:00]
can
do
a
quick
dry
run
for
this
so
initially
our
best
row
will be
at
minus
1
and
our
max
count
will
be
0
max
count
will
be
0
we
start
from
this
row
0
through
okay
we
have
maintained
count
equal
to
0
variable
then
## [91:30]
we
travel
through
these
cells
is
it
1
it
is
not
1
is
it
1
yes
do
count
plus
plus
is
this
one
yes
do
count
plus
plus
now
this
row
is
completed
check
if
the
current
count
is
better
than
the
max
count
max
count
is
0
it
is
2
it
is
better
so
update
max
count
to
2
and
say
the
best
row
exists
at
0
this
current
one
is
the
best
row
till
now
perfect
## [92:00]
go to
the
next
one
go to
the
next
one
now
again
count
become
0
by the
same
logic
we
count
1
count
plus
0
do
nothing
we
do
nothing
count
becomes
1
is
this
count
better
than
the
maximum
no
so
we
won't
do
anything
go to
the
next
row
again
find the
count
here
count
## [92:30]
will be
2
count
will come
out to
be
2
so
is
this
2
more
than
2
no
it
is
not
so
again
nothing
will
happen
then
we
go
here
here
count
will
come
out
to
be
3
so
is
this
3
more
than
2
yes
it
is
so
update
max
count
to
3
and
store
this
occurred
in
row
number
3
row
number
now
## [93:00]
this
process
will
keep
on
to
the
last
row
here
per
count
1
it
is
less
than
the
count
max
count
nothing
will
happen
count
is
2
nothing
will
happen
this
part
will
be
completed
and
we'll
get
our
answer
as
row
number
3
row
number
3
is
this
clear
to
everyone
is
everyone
clear
with
this
yes
so
it
## [93:30]
says
if
there
is
no
row
with
once
if
we
have
entire
thing
as
0
we
have
to
print
minus
1
so
does
our
code
handle
that
yes
it
handles
how
it
handles
initially
we
have
kept
best
row
as
minus
1
and
max
count
as
0
if
everyone
is
0
so
count
will
come
out
to
be
0
only
so
## [94:00]
is
0
more
than
0
no
so
this
condition
will
never
be
true
this
will
never
run
and
at
the
end
best
row
will
stay
minus
one
only
will
stay
minus
one
only
so
this
code
will
handle
that
case
as
well
it
will
handle
that
case
as
well
okay
all
right
okay
so
prateek
minimum
concept
will
same
here
if
## [94:30]
you
look
here
if
you
understood
this
count
part
similarly
we are
just
finding
minimum
so
if
you
can
find
count
you
can
find
minimum
also
by
the
same
logic
not
that
heart
okay
all
right
so
will
everyone
be
## [95:00]
able
to
cover
this
two
areas
well
apart
before
the
next
class
yes
great
okay
now
we can
start
with
our
next
topic
that
is
strings
let's
move
to
the
next
topic
that
is
strings
strings
are
very
easy
do
not
worry
we
have
already
done
1d
rs
both
similar
only
## [95:30]
some
things
are
new
we will
discuss
that
okay
okay
can
you guys
see my
screen
this
strings
can
everyone
see
this
string
section
yes
great
okay
let's
start
with
a
very
simple
question
now
we are
given
two
characters
in the
input
and we
need to
check
whether
they are
## [96:00]
same
or not
that's
how we
can
do
that
we have
to
take
two
characters
in the
input
so
first
step
is
to
create
two
characters
let's
say
create
char
ch1
comma
ch2
this
will
create
two
characters
for me
in the
memory
ch1
ch2
okay
now
let's
take
the
input
of
these
two
characters
ch1
## [96:30]
ch2
what
will
happen
this
a
will
go
here
this
b
will
go
here
chicken
how
to
check
whether
they
are
same
or
not
what
operator
we
can
use
yes
we
can
use
this
double
equal
to
operator
if
they
both
are
same
we
print
yes
if
## [97:00]
they
are
not
same
we
print
no
this
this
makes
sense
to
everyone
that
we
just
take
input
of
two
characters
and
compare
them
if
same
same
then
this
is
not
right
but
guys
have
you
heard
of
this
line
here
everything
in a
computer
is
stored
in
binary
yes
## [97:30]
everything
in a
computer
is
stored
in the
form of
a
binary
number
form of
a
binary
number
yes
now
what do
you
think
how
this
a
will
be
stored
how
this
a
will
be
stored
is
this
a
even
a
number
is
this
b
a
number
for
example
if
I
ask
you
here
integer
x
I
can
do
and
x
equal
to
20
now
you
can
still
understand
20
## [98:00]
this
is
in
decimal
that
is
based
in
you
can
convert
it
to
binary
form
you
can
get
something
like
this
in
the
binary
of
20
but
how
this
a
will
be
stored
in
form
of
binary
number
so
to
solve
this
there is
a
concept
that
exists
that
is
sky
values
sky
values
okay
so
whatever
character
## [98:30]
whatever
character
you
see
on
your
keyboard
this
keyboard
we
have
a
we
have
s
d
this
we
have
this
dollar
we
have
we
have
percentage
we
have
let's
say
this
these
brackets
every
character
that
you
see
on
your
keyboard
has
been
assigned
a
unique
number
okay
so
if
we
see
here
the
m
on
the
keyboard
you
see
is
assigned
a
number
77
that
is
the
capital
## [99:00]
m
whereas
small
m
has
109
small
m
has
109
now
once
we
assign
every
character
a
unique
number
here
a
65
b
66
ho
gaya
f
kya
ho
gaya
70
ho
gaya
right
once
we
assign
every
character
a
unique
number
now
can we
convert
this
number
into
binary
can we
do that
yes
it is
possible
but
we
## [99:30]
mapped
character
to
this
number
we
mapped
this
character
to
a
number
now
you
may
ask
do
we
have
to
remember
all
these
values
no
so
you
don't
have
to
remember
all
these
values
will
only
focus
on
things
that
matter
to
us
or
are
most
important
for
us
and
the
important
part
is
just
this
section
just
this
section
okay
so
if
you
see
what
matters
to
us
is
we
have
characters
## [100:00]
from
let's
say
here
a
to
capital
z
we
have
capital
a
to
capital
z
just
remember
that
capital
a
has
an
sky
value
of
65
this
has
sky
value
65
z
has
90
z
has
90
okay
similarly
small
a
and
small
z
small
## [100:30]
a
has
value
97
and
it
has
value
z
has
value
122
okay
okay
then
we
have
this
0
to
9
now
guys
don't
get
confused
it
is
not
this
0
it
is
in
this
single
quotes
that
is
a
character
character
## [101:00]
0
to
character
9
character
0
has
sky
value
of
48
this
has
value
of
57
still
we are
asking
you to
remember
these
6
values
I
will
say
no
need
just
remember
these
three
values
these
three
matter
to
us
that
small
a
is
97
capital
## [101:30]
a
is
65
0
is
48
that's
it
just
remember
these
three
values
because
they are
used
extensively
and
but
what
if
I
forget
them
what
if
I
forget
them
is
there
a
way
is
there
any
way
using
which
I
can
directly
print
the
sky
value
of
let's
say
a
using
my
code
can
we
print
the
sky
value
of
let's
say
the
small
a
using
our
code
yes
we
can
do
that
let's
## [102:00]
see
how
we
can
do
that
let's
say
I
have
char
ch
equal
to
a
guys
if
I
do
c
out
ch
to
kya
print
over
this
will
print
a
only
this
should
print
a
only
right
this
prints
a
now
## [102:30]
if
I
want
to
print
the
sky
value
of
this
a
what
I
can
do
just
before
printing
this
ch
I
can
just
write
this
int
key
now
convert
this
character
to
a
int
give
me
the
id
or
the
sky
value
assigned
to
this
character
that's
it
let's
run
this
is
## [103:00]
not
working
let's
refresh
something
with
this
now
it's
running
yes
so if
you see
we are
getting the
sky value
of this
small a
that was
97
yes
now if
you want
the sky
value
of
capital
a
you can
create
ch2
equal
to
## [103:30]
capital
a
and to
print
its
sky
value
you can
just
put
int
in front
of it
that's
it
now
this
small a
has
97
this
big
a
has
65
let's
check the
sky value
of 0
also
so
please
make
sure
you
put
this
0
in
this
single
## [104:00]
quotes
what
does
single
quote
means
single
quote
means
this
is
a
character
if
you
see
out
ch3
directly
this
will
print
this
0
this
character
0
but
if
you
want
to
print
its
sky
value
just
put
an
int
bracket
and
then
print
this
ch3
okay
## [104:30]
so
i'll
just
print
the
normal
character
also
does
this
make
sense
to
everyone
that
if
you
want
to
print
the
sky
value
of
any
character
it's
super
simple
just
put
int
in
front
of
that
and
print
it
and
then
print
it
alright
and
this
is
our
first
question
as
well
on
code
forces
if
you
go
to
strings
assignment
to
go
back
to
this
strings
## [105:00]
assignment
this
is
our
first
question
that
we
have
a
character
given
to
us
and
we
have
to
print
its
sky
value
because
what
we
can
do
it's
very
easy
first
take
the
input
just
take
the
input
and
then
print
print
the
sky
value
of
it
auto
print
sky
value
just
put
int
in
front
of
it
like
this
## [105:30]
let's
test
for
a
for
capital
a
we
should
get
65
perfect
for
0
we
should
get
what
0
has
an
sky
value
of
48
48
working
perfectly
fine
we
can
submit
this
that's
how
we
can
print
the
sky
value
of
any
character
very
easily
just
put
int
## [106:00]
in
front
of
that
okay
now
you may
have
this
question
what
if
you
want
to
do
the
other
way
around
what
if
I
have
an
sky
value
with
me
let's
say
if
I
have
an
sky
value
65
of
65
how
can
we
get
to
a
how
can
you
figure
out
the
corresponding
character
having
this
sky
value
okay
so
I
will
say
no
worries
just
take
the
value
## [106:30]
in
the
input
we
have
this
value
okay
now
we
want
here
is
number
say
which
character
has
been
mapped
so
if
you
do
c
value
if
you
do
c
value
will
get
65
directly
yes
now
if
you
want
the
character
having
a
sky
value
65
just
put
car
in
front
of
it
just
put
car
in
front
of
it
so
## [107:00]
if
you
want
its
character
version
just
put
a
car
if
you
want
the
integer
value
sky
value
just
put
a
net
that
that's
easy
okay
i hope
this
makes
sense
to
everyone
that
how
we
can
go
from
how
we
can
print
sky
value
so
sky
will
be
an
integer
so
just
put
int
in
front
of
that
if
you
want
to
print
the
character
map
to
this
sky
value
just
put
car
in
front
of
that
## [107:30]
this
solves
our
very
first
problems
now
you
may
ask
this
is
the
we
are
printing
directly
we
printed
the
sky
value
here
okay
or
we
printed
the
character
here
what
if
i
## [108:00]
want
to
store
this
character
somewhere
okay
no
worries
just
create
char
ch
and
write
value
here
now
what
is
this
value
this
value
is
65
right
now
so
when
you
convert
it
to
character
this
will
automatically
become
a
only
when
you
see
out
ch
you
will
get
a
only
this
typecasting
will happen
internally
and you
no need
to
worry
you
can
just
put
the
value
here
and
that
value
## [108:30]
will
be
automatically
converted
to
the
corresponding
character
according
to
this
sky
table
okay
so
we are
only
concerned
about
these
three
specific
regions
these
three
specific
regions
okay
now
what
observations
we can
make
from
this
if
you
look
carefully
all
digits
0
to
9
are
stored
or
assigned
or
have
been
assigned
consecutive
sky
numbers
if
## [109:00]
0
48
can
check
2
will
be
at
50
if
0
48
49
2
50
they
are
stood
in a
continuous
manner
and
this
continuity
will help
us
solve
a lot
of
problems
this
continuity
will help
us
solve
a lot
of
problems
okay
now
if
let's
say
user
gives
us
an input
user
## [109:30]
an input
dya
we
do
car
ch
cn
ch
user
ask
us
check
if
it
is
a
lowercase
alphabet
or
not
if
it
is
a
lowercase
alphabet
or
not
how
we
can
check
that
that
if
this
character
is
a
lowercase
alphabet
or
not
so
we
can
say
if
lowercase
alphabet
so
it
must
have
an
sky
value
## [110:00]
in
this
region
it
must
reside
in
this
red
box
it
must
reside
here
that
means
the
sky
value
of
that
lowercase
alphabet
should
be
between
97
to
this
122
yes
the
sky
value
should
be
from
in
this
region
now
to
check
whether
the
given
number
is
a
lowercase
alphabet
or
not
we
can
do
that
take
the
input
and
## [110:30]
check
that
if
the
sky
value
if
ch
is
greater
than
equal
to
97
and
ch
is
less
than
equal
to
this
122
then
this
is
lowercase
otherwise
it
is
not
a
lowercase
right
## [111:00]
although
if you
see here
this
ch
is of
char
type
but
when
we
compare
this
with
an
integer
it
will
automatically
translate
or
get
converted
to
the
corresponding
value
the
sky
value
so
if
I
give
capital
A
will
have
sky
value
of
65
so
is
65
more
than
97
no
it
is
not
so
it
is
false
so
## [111:30]
not
a
lowercase
but
if
I
have
given
let's
say
j
small
j
now
small
j
will
have
sky
value
of
106
so
it
will
lie
in
this
range
so
it
is
a
lowercase
character
it
is
a
we
can
simplify
this
also
because
we
said
here
we
may
forget
the
sky
values
so
instead
of
writing
97
I
could
have
directly
written
small
a
like
## [112:00]
this
and
small
z
like
this
yes
we
removed
the
concept
of
values
we
can
just
say
if
ch
is
greater
than
equal
to
a
and
it
is
less
than
equal
to
z
it
will
lie
in
this
range
for
sure
and
internally
the
sky
value
comparison
will
happen
internally
we
don't
have
to
worry
about
that
and
this
will
lead
us
to
the
same
result
J
## [112:30]
will
have
sky
value
of
what
106
is
it
more
than
sky
value
of
this
at
97
yes
is
106
less
than
equal
to
122
yes
so
it
is
a
yes
so
lower
case
this
will
be
does
this
part
make
sense
to
everyone
does
the
basics
of
sky
values
make
sense
to
everyone
yes
easy
## [113:00]
right
we
want
to
print
sky
values
very
simple
just
type
cast
it
to
int
convert
it
to
int
if
you
want
to
get
the
character
from
the
value
just
type
cast
it
to
character
that's
it
okay
so
we
have
solved
this
first
problem
that
is
character
to
sky
very
simple
nothing
to
worry
about
take
the
## [113:30]
input
now
to
get
the
corresponding
sky
value
just
do
c
out
ch
but
if
we
do
c
out
ch
to
kya
print
hoga
a
print
same
a
will
print
it
again
but
we
want
the
sky
that
is
an
integer
so
just
put
int
in
front
of
this
just
put
int
in
front
of
this
we
get
the
sky
value
okay
perfect
what
## [114:00]
if
we
wanted
the
other
way
around
we
are
getting
the
value
okay
so
you
take
the
value
in
the
input
int
value
c
in
value
okay
if
I
do
c
out
value
if
I
do
c
out
value
I
will
get
the
same
value
in
the
result
in
the
output
but
I
don't
want
that
I
want
the
corresponding
character
so
just
convert
it
to
character
before
printing
it
convert
## [114:30]
this
to
a
character
before
printing
it
just
write
it
like
this
key
we
want
the
character
version
of
this
sky
value
the
character
version
of
this
value
so
now
the
next
question
we
have
to
solve
is
that
we
will
get
an
alphabet
and
we
have
it
can
be
either
lowercase
or
uppercase
and
our
end
goal
is
## [115:00]
to
convert
that
into
lowercase
into
a
lowercase
so
if
you
get
a
capital
a
make
it
small
a
if
it
is
small
a
already
do
nothing
do
nothing
now
this
is a
very
very
interesting
concept
and
you
have
to
remember
this
key
if
you
want
to
convert
from
uppercase
to
lowercase
if
you
want
to
convert
from
upper
to
lower
or
from
lower
to
upper
can
## [115:30]
you
make
certain
observations
based
on
this
table
if
I
want
to
convert
capital
a
to
small
a
the
sky
value
is
changing
by
what
value
it
was
65
right
now
to
make
it
small
a
how
much
I
need
to
add
here
that
is
32
so
if
you
add
32
## [116:00]
this
capital
a
will
become
small
a
yes
if
in
this
capital
B
if
you
add
32
in
this
this
will
become
98
will
lead
to
small
b
let's
begin
the
random
thing
let's
pick
let's
say
n
n
has
sky
value
72
add
32
this
will
become
110
## [116:30]
yes
will
get
to
small
n
so
can
we
say
if
we
want
to
go
from
if
you
want
to
go
from
uppercase
uppercase
to
lower
case
guys
what
we
should
do
we
should
add
32
we
should
add
32
to
the
## [117:00]
sky
value
right
and
if
you
if
you
want
to
convert
lower
to
upper
if
you
want
to
come
from
lower
to
upper
what
you
should
do
you
should
do
minus
32
minus
32
is
this
constant
making
sense
to
everyone
that
to
convert
any
lower
case
to
uppercase
do
a
minus
## [117:30]
32
minus
32
to
convert
uppercase
to
lower
case
just
do
a
plus
32
just
do
a
plus
32
I
hope
this
makes
sense
not
very
difficult
it's
super
easy
yes
great
now
we
had
to
convert
the
given
alphabet
into
lower
case
achcha
to
once
we
take
the
input
## [118:00]
first
we
take
the
input
once
we
take
the
input
okay
then
we
check
if
it
is
lower
case
already
then
no
change
is
required
if
it
is
already
a
lower
case
then
no
change
no
change
but
if
it
is
uppercase
how
do
we
check
for
uppercase
you can
say
if
this
ch
is
greater
than
equal
to
a
## [118:30]
and
and
ch
is
less
than
equal
to
capital
z
if
it
is
an
uppercase
character
do
what
make
it
lower
case
how
we
can
make
an
uppercase
a
lower
case
by
adding
32
in
the
sky
value
yes
so
we
can
directly
do
ch
plus
equal
to
32
and
we
can
print
this
character
we can
print
this
character
## [119:00]
is
this
straight
everyone
we
take
the
input
if
the
character
is
uppercase
make
it
lower
case
by
adding
32
into
it
if
it
is
not
an
uppercase
if
it
is
already
a
lower
case
then
this
condition
is
false
do
not
think
just
print
it
just
print
it
is
## [119:30]
the
concept
of
this
case
conversion
clear
to
everyone
this
will
be
used
extensively
at
lot
of
places
so
let
me
know
if
anyone
has
any
doubts
in
this
opening
the
chat
for
a
few
minutes
no
sir
means
everything
is
clear
right
no
doubt
okay
okay
all
clear
nice
nice
that's
how we
can
convert
## [120:00]
any
character
to
lower
case
all
right
now
let's
solve
one
more
problem
based
on
this
now
we
have
to
categorize
ki
we
will
get
a
character
from
the
user
if
you
tell
this
character
is
a
lower
case
is
it
uppercase
is
it
a
digit
or
is
it
something
else
and
we
call
that
special
you
must
have
seen
in
passwords
right
ki
in
a
password
there
## [120:30]
should
be
one
lower
case
one
uppercase
one
digit
and
one
special
character
special
can
be
anything
apart
from
these
three
things
anything
which
is
not
lower
not
upper
not
digit
is
special
is
special
now
how
do
we
check
whether
character
is
lower
case
or
not
we
can
just
share
ki
joh
character
is
a
lower
case
## [121:00]
a
case
does
it
lie
in
this
box
if
yes
it
is
an
upper
case
a
then
check
here
okay
if
it
matches
perfect
then
it
is
a
special
symbol
it
is
a
special
symbol
so
can
we
say
ki
we
take
the
input
first
car
ch
c
in
ch
first
let's
check
for
lower
case
so
## [121:30]
we
can
say
if
this
ch
is
greater
than
equal
to
a
and
ch
is
less
than
equal
to
this
small
z
this
will
be
a
lower
case
character
you
can
just
see
out
lower
case
else
if
how
to
check
for
upper
case
just
do
the
same
thing
but
with
now
capital
a
and
capital
z
if
## [122:00]
sky
value
is
more
than
this
a
and
it
is
less
than
this
it
is
in
this
range
perfect
here
print
similarly
how
to
check
for
a
digit
guys
can
you write
like
this
ch
greater
than
equal
to
zero
and
ch
less
than
equal
to
nine
will
this
be
fine
no
## [122:30]
this
will
work
in
a
wrong
way
because
you
are
putting
an
integer
here
integer
here
so
zero
doesn't
corresponds
to
this
character
zero
zero
in
the
table
corresponds
to
this
null
character
chicken
this
digit
will
have
sky
value
48
so
make
sure
whenever
you
are
dealing
with
characters
please
put
single
quotes
please
put
single
quotes
say
if
it
## [123:00]
is
a
digit
we
print
a
digit
print
a
digit
otherwise
if
it
is
none
of
them
it
is
a
special
symbol
it
is
a
special
symbol
that's
it
is
everyone
clear
with
this
part
it
how
you
are
checking
here
koi
character
upper
case
lower
case
digital
## [123:30]
special
but
just
looking
at
their
sky
values
just
looking
at
their
sky
values
so
if
you
are
able
to
understand
till
this
point
now
the
strings
part
will
be
very
easy
for
you
the
hard
part
is
this
only
in
the
strings
if
we
look
at
the
initial
few
problems
of
## [124:00]
string
so
we
have
already
solved
the
first
four
problems
now
the
next
things
will
be
based
on
this
right
now
we
have
dealt
here
how
we
can
check
for
every
character
lower
now
we
will
just
deal
with
an
## [124:30]
array
of
characters
now
what
is
an
array
of
characters
that
is
a
string
till
now
we
have
discussed
how
we
can
just
store
a
single
entity
that
is
let's
say
this
small
a
this
small
b
this
capital
b
this
7
this
add
the
rate
in
our
code
but
what
if
let's
say
want
to
store
someone's
name
let's
say
want
to
store
drove
in
my
code
now
is
there
any
## [125:00]
data
type
available
to
us
in
C++
which
can
help
us
store
this
text
this
text
based
information
so
if
you
think
in
a
smaller
manner
if
you
think
in
let's
say
in
more
depth
you
will
feel
here
this
is
nothing
but
a
collection
of
characters
it is
nothing
but
a
character
array
sort
of
thing
here
we
will
have
D
here
we
have
H
here
we
have
R
U
and
V
this
## [125:30]
can
be
treated
as
a
character
array
a
character
array
like
something
like
this
of
size
5
yes
exactly
that's
what
we are
going
to do
to
store
this
text
we can
use
these
character
arrays
we can
use
these
character
arrays
but
this
character
array
comes
from
C
language
comes
## [126:00]
from
C
language
and
it
has
lot
of
disadvantages
as
compared
to
string
that
is
available
to us
in
C++
STL
okay
so
our
goal
would
mainly
to
learn
this
part
to
cover
this
string
STL
because
it
is
very
easy
there
is
automatic
memory
management
I'll
discuss
what
this
means
it
is
less
error
prone
and
more
inbuilt
functions
are
available
which
will
make
our
life
very
easy
okay
so
## [126:30]
a
string
is
nothing
but
a
collection
or
a
sequence
of
characters
it
is
an
array
of
characters
which
are
stored
together
at
continuous
locations
like
this
now
now
if
you
are
just
able
to
figure
out
how
we
can
create
a
string
how
we
can
input
how
we
can
print
it
most
of
our
part
will
be
done
so
so
let's
see
how
we
can
create
a
string
how
we
can
create
a
string
okay
## [127:00]
now
till now
we are getting
only one
single
character in
the input
that is
j
what
if
I
want
to
send
let's
say
draw
in
the
input
so
I
will
require
five
characters
for
to
store
this
name
I
will
require
let's
say
ch1
ch2
ch3
ch4
ch5
I
have
to
write
ch1
2
ch3
ch4
## [127:30]
ch5
okay
then
we have
to
print
also
the
same
thing
ch1
ch2
ch3
ch4
and
ch5
this
will
do
the
thing
we
expect
right
now
ch1
will
store
d
ch2
will
store
h
and
so
on
okay
now
you
may
ask
we
have
not
given
spaces
here
but
still
this
code
is
working
still
this
code
is
working
so
## [128:00]
yes
in
case
of
characters
space
is
not
required
because
character
by
default
works
on
only
one
single
entity
so
even
if
you
don't
put
any
space
so
if
you
put
a
space
d
here
chala
jayega
one
h
chala
jayega
two
and
so
on
but
even
if
you
don't
put
a
space
still
you
will
get
your
desired
outcome
first
first
first
set
d
next
h
then
next
space
## [128:30]
ignore
kardo
next
here
chala
right
so
this
thing
can
work
right
so
first
way
is
that
we
have
discussed
we
can
use
character
array
sort
of
thing
let's
say
create
a
character
of
size
time
and
then
write
a
loop
to
take
the
input
and
so
on
but
it
is
not
the
modern
way
of
writing
this
code
what
we
can
do
is
we
can
just
create
a
string
like
this
string
s
as
soon
as
we
write
this
line
a
string
an
## [129:00]
empty
string
has
been
created
if
you
observe
carefully
this
contains
double
quotes
whereas
characters
are
denoted
by
single
quotes
so
for
characters
we
use
single
quotes
and
for
strings
we
use
double
quotes
we
use
double
quotes
for
string
alright
so
this
string
is
empty
right
now
how
to
take
input
of
this
string
yes
## [129:30]
nothing
just
do
c
in
s
input
is
done
okay
perfect
how
to
print
it
do
we
need
a
loop
yes
first
ways
we
can
write
a
loop
but
how
we
can
write
a
loop
I
don't
know
what
is
the
size
of
this
array
so
I
need
to
write
a
loop
from
0
to
n
like
this
and
then
do
c
out
s
of
i
like
an
array
yes
but
I
don't
know
this
n
what
## [130:00]
is
this
n
what
is
the
size
of
this
string
or
or
or
this
array
so
string
gives
us
in
build
function
that
is
size
so
to
find
the
size
of
this
we
can
write
int
n
equal
to
s
dot
size
so
if
you
do
this
name
dot
size
you
will
get
the
size
of
this
or
the
length
of
this
so
if
you
see
where
first
created
an
empty
## [130:30]
string
we
do
see
in
s
this
string
will
be
stored
here
and
indexing
works
exactly
like
arrays
index
0
element
index
1
index
2
index
3
index
4
and
done
even
if
you
don't
provide
a
length
ki
how
many
elements
are
coming
we
can
still
find
out
the
length
just
for
strings
by
writing
this
size
punch
but
I
have
a
good
news
for
you
if
you
just
want
to
print
you
don't
even
need
this
loop
## [131:00]
you
can
directly
do
see
out
s
that's
how
easy
strings
are
so
is
everyone
comfortable
till
this
point
that
how
we
can
create
a
string
how
we
can
take
input
how
we
can
print
very
easy
just
create
a
string
c
in
c
out
that's
it
does
anyone
have
any
questions
with
this
code
and
then
we
will
now
start
solving
problems
## [131:30]
to
build
let's
say
have
more
depth
in
this
concept
of
strings
we'll
learn
more
things
while
solving
questions
any
doubt
here
it is
just
like
arrays
only
only
this
only
these
two
three
changes
input
and print
it's
exactly
like
arrays
let's
see if
you guys
have
any
doubt
can
## [132:00]
we
print
no
we
cannot
print
I've
discussed
this
already
just
rewind
the
lecture
once
you
have
the
recording
you
will
see
why
that
will
not
work
yes
what
if
we
input
a
sentence
very
good
question
so
okay
let's
say
I
do
hello
world
I
do
a
hello
world
here
right
now
if
I
do
## [132:30]
c
in
s
guys
what
do
you
think
this
s
will
just
contain
hello
or
will
this
contain
hello
world
the
entire
line
try
let's
see
what
happens
so
this
just
gives
us
hello
so
this
just
gives
space
to
input
will
stop
here
this
will
take
input
just
till
this
## [133:00]
point
at
space
it
will
stop
okay
what if
we wanted
the
entire
line
let's
say we
wanted
hello
world
hello
hello
we want
all the
words
in a
single
string
we want
the
entire
line
uske
liye
we have
a
function
available
to us
c
in
will
just
take
the
first
word
if
we
want
to
take
the
entire
line
there
is
a
function
get
line
just
write
get
line
and
in
this
function
pass
c
in
and
s
## [133:30]
now
this
get
line
function
will
help
us
take
the
input
of
the
entire
line
the
entire
sentence
he
can
so
whenever
we are
dealing
with
the
sentences
part
we will
use
get
line
in
normal
problems
in
most
of
the
problems
we will
be
just
using
c
in
so
c
in
will
just
give
us
the
first
word
it
will
just
give
us
hello
in
this
case
not
the
other
words
if
we
also
want
the
other
words
we
can
create
## [134:00]
more
strings
for
that
let's
I
can
create
string
s2
take
input
in
s2
can
create
s3
we can
create
s4
now
we can
do
cout
s
s2
s3
and
s
s
will
now
contain
hello
then
s2
will
be
world
s3
will
be
hello
and
s4
will
again
be
hello
## [134:30]
right
I have
not
put
a
space
that's
why
we're
getting
in
output
like
this
but
I
think
got
the
thing
key
if
we
use
get
line
it
will
give
us
the
entire
line
if
we
use
c
give
us
the
first
token
or
the
first
word
yes
this
looks
fine
sure
I'll
add
more
questions
after
the
lecture
great
## [135:00]
okay
so
now
let's
start
solving
some
problems
based
on
strengths
chicken
let's
open
assignment
directly
and
we
can
start
solving
there
okay
let's
start
solving
this
brother's
question
so
guys
in
this
question
we
are
given
names
of
two
people
and
each
one
of
them
has
a
first
name
and
a
last
name
okay
so
first
person
has
name
Ali
Hassan
second
person
has
name
## [135:30]
Omar
Hassan
now
we
have
to
check
whether
they're
brothers
or
not
how
to
check
that
their
brothers
if
they
have
their
last
name
same
if
they
have
a
common
last
name
they're
brothers
okay
they're
brothers
because
this
Hassan
is
there
in
both
of
them
and
in
this
case
Alice
Singh
and
Bob
Kumar
so
Singh
is
not
equal
to
Kumar
so
they're
not
brothers
they're
not
brothers
okay
all right
## [136:00]
so
how
we
can
check
how
we
can
solve
this
now
first
thing
here
we're
getting
some
text
so
input
must
be
taken
in
a
string
now
can
we
create
four
strings
one
for
this
first
name
last
name
first
name
last
name
we
can
do
that
key
let's
say
s1
s2
and
t1
t2
so
## [136:30]
that's
how
we can
take
input
for
this
problem
now
when
their
brothers
their
brothers
when
they
both
have
their
last
name
as
same
so
s1
may
kya
ho
ga
ali
s2
may
kya
ho
ga
hasan
t1
will
have
omar
t2
will
have
a
same
right
so
if
they
want
to
be
brothers
they
must
## [137:00]
have
same
last
name
that
means
t1
should
be
equal
to
t2
if
it
is
equal
we
print
their
brothers
so
what's
the
required
output
yes
and
no
okay
so
we
print
yes
in
this
case
else
we
put
no
okay
now
you
may
ask
will
string
comparison
happen
directly
will
this
work
perfectly
fine
yes
this
will
work
perfectly
fine
it
## [137:30]
is
this
easy
to
compare
two
strings
what's
wrong
in
this
got
a
no
here
sorry
it
should
be
s2
and
t2
my
bad
s2
and
t2
their
last
name
must
be
same
okay
so
it
is
same
so
we're
getting
result
as
yes
so
whenever
you
want
to
compare
two
text
or
two
strings
you
can
just
use
a
normal
equal
equal
to
operator
and
that
will
work
## [138:00]
like
a
charm
okay
but
you
can't
do
the
same
thing
with
the
c
style
arrays
or
the
character
arrays
that's
why
i told
you
use
strings
do
not
use
character
arrays
okay
this
works
comparison
is
done
next
part
is
lexographical
order
okay
## [138:30]
now
guys
guys
what
is
lexographical
order
what
do
we
mean
by
that
lexographical
order
means
the
dictionary
order
so
if
i
ask
you
in
a
dictionary
in
a
dictionary
will
apple
come
first
or
let's
say
orange
come
first
how
do
we
compare
out
of
these
two
which
one
of
them
will
come
first
in
the
dictionary
apple
will
come
first
why
because
this
a
is
smaller
than
this
o
## [139:00]
okay
makes
sense
what
if
i
ask
you
let's
say
we
have
a
word
this
one
then
we
have
a
b
c
b
and
z
now
out
of
these
two
which
one
should
appear
first
in
the
dictionary
this
above
word
this
word
should
come
first
the
above
word
why
because
here
tie
same
same
same
same
here
## [139:30]
difference
we can
decide
okay
this
s
is
smaller
than
z
okay
so
this
word
should
appear
in
the
dictionary
first
okay
and
the
question
is
we
are
given
two
strings
we
have
to
tell
dictionary
me
pahle
koon
appear
who
will
come
first
in
the
dictionary
now
how
do
we
compare
kip
dictionary
pahle
kona
chahi
so
if
there
was
a
way
by which
we
can
compare
two
## [140:00]
string
let's
say
pahle
a
check
kore
b
b
check
kore
c
b
until
everything
is
same
it
ignores
that
and
figure
out
kip
pahle
bar
unequal
kaha
par
just
compare
that
so
you
may
if
you
try
solving
it
yourself
you
might
think
we
may
need
a
loop
to
ignore
this
part
reach
here
and
compare
and
decide
here
kya
hona
but
in
c
plus
plus
the
in
build
functions
do
this
automatically
for
you
if
I
want
to
compare
kya
I
## [140:30]
can
just
say
I
can
just
use
the
less
than
operator
if
you
open
this
problem
again
to
see
if
it
has
little
less
solved
only
four
people
have
solved
this
if
you
have
apple
and
apple
got
apple
pahle
a
because
p
appears
before
r
just
take
input
string
s
and
t
c
in
s
c
in
t
we
## [141:00]
will
say
if
s
is
less
than
t
like
we
compare
integers
similarly
we
can
see
out
s
otherwise
we
can
see
out
t
this
works
as
expected
let's
try
for
the
second
test
also
okay
we
have
to
print
okay
if
a
will
we
are
getting
given
two
words
## [141:30]
a
b
apple
is
completely
a
this
apricot
is
completely
b
word
to
tell
phele
kone
a
a
b
equal
as
no
okay
so
nothing
major
to
change
if
s
is
less
than
t
we
will
say
first
word
will
come
a
will
come
first
let's
call
them
a
b
as
well
for
consistency
if
a
is
less
than
b
print
a
else
if
they
both
are
same
print
same
else
## [142:00]
print
that's
how
we
can
compare
two
strings
keep
which
one
is
smaller
and
which
one
is
bigger
this
less
than
equal
to
greater
than
will
help
us
to
solve
these
problems
very
very
easily
so
it
says
equal
equal
is
the
expectation
so
let's
make
it
equal
that's
it
let's
sum
it
now
## [142:30]
this
works
as
well
this
works
as
well
so
is
everyone
able
to
follow
till
this
point
is
everyone
able
to
follow
till
this
point
no
## [143:00]
yes
great
okay
all right
so this part
is done
now we
have these
questions
replace
character
remove
trim
## [143:30]
spaces
toggle
case
strong
password
reverse
and
counter
words
okay
now
even
if
I
stop
the
class
here
I'm
pretty
sure
you
guys
would
be
able
to
solve
these
problems
why
because
now
this
just
involves
the
concept
of
arrays
combined
with
the
strings
plus
sky
values
that's
it
for
example
if
we
open
this
replace
character
problem
okay
it
says
you're
given
a
string
s
which
has
only
lower
case
letters
okay
## [144:00]
this
is
the
string
given
to
us
now
we
have
to
replace
every
occurrence
of
c1
with
c2
so
make
everyone
b
so
this
becomes
b
this
becomes
b
this
becomes
b
and
we
get
our
output
that's
it
so
what
we
can
do
is
first
let's
take
the
input
so
input
is
first
we
have
a
string
let's
## [144:30]
call
it
string
s
once
we
got
the
input
ch1
ch2
let's
take
input
ch1
ch2
now
we
can
see
now
go
to
each
in
every
character
of
this
array
or
this
string
what
is
the
value
of
n
here
how
many
elements
does
this
string
has
yes
we
can
find
out
that
by
s
dot
size
write
a
loop
## [145:00]
on
this
string
or
this
array
we
will
say
if
s
matches
this
ch1
just
make
it
ch2
just
make
it
ch2
that's
it
and
at
the
end
print
that
string
and
that
string
and
we
get
a
resulting
output
so
## [145:30]
if
you
see
it
is
nothing
it
is
exactly
same
it
is
an
array
problem
only
it
is
just
an
array
problem
okay
okay
it
also
works
right
so i'm
pretty sure
you may
must be
able to
## [146:00]
solve
you would
be able
to solve
these next
problems
let's say
replace
remove
trim
toggle
strong
password
reverse
i hope
everyone knows
how to
reverse
how we
can
reverse
an array
because remember
the two
pointer
approach
that we
discussed
keep one
pointer at
0 1
at n
minus 1
swap them
then move
this forward
move this
backward
and so on
yes
by that
logic
reverse
the array
if not
you can
just
rewatch
the
array
part
and how
## [146:30]
do we
check
for
palindrome
by the
same
logic
you can
check
for
palindrome
if the
array
or the
string
wants to
be
palindrome
the
elements
at
end points
must
match
for
example
we have
ABC
CBA
is this
string
a
palindrome
what was
the
palindrome
palindrome
was
even
if
we
reverse
this
the
string
will
remain
same
if
I
reverse
this
this
will
be
ABC
## [147:00]
ABC
CBA
it
stays
same
so
if
the
string
wants
to
be
palindrome
can
we
say
we
just
have
to
compare
the
values
at
the
end
points
compare
these
two
if
they
both
are
same
perfect
move
both
this
pointer
forward
check
if
they
are
same
perfect
move
them
forward
same
great
move
them
forward
now
they
have
crossed
each
other
so
we
can
stop
and
say
it
was
a
## [147:30]
palindrome
but
what
if
we
had
let's
say
D
here
now
we'll
start
comparing
like
this
they
both
matches
perfect
move
forward
now
they
both
are
unequal
if
they
both
are
unequal
that
means
it
is
not
a
palindrome
so
we
can
maintain
that
flag
variable
and
do
all
that
stuff
that
we
already
discussed
so
I'm
pretty
sure
you
would
be
able
to
solve
these
## [148:00]
problems
what
I'll
do
is
I
will
pick
few
hard
ones
that
you
may
struggle
with
okay
let's
pick
this
count
words
last
problem
okay
so
guys
if
you
see
we
are
given
a
sentence
we
are
given
a
sentence
now
and
we
have
to
count
how
many
words
are
present
in
this
sentence
how
many
words
are
present
in
this
sentence
## [148:30]
so
here
if
we
see
we
have
five
words
with
us
we
have
five
words
with
us
now
first
of
all
how
do
we
take
input
for
this
string
how
do
we
take
input
for
this
string
yes
we
have
to
use
get
line
we
have
to
use
get
line
for
this
so
we
can
do
get
line
see
in
with
s
input
is
done
input
## [149:00]
is
done
now
to
count
number
of
words
can
we
do
s
dot
size
will
s
dot
size
give
us
five
no
that
will
give
us
the
number
of
characters
in
it
the
length
of
this
string
will
be
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
and
so on
right
this
this
will
not
give
us
5
it
will
give
us
a
bigger
length
it
will
count
each
and
every
character
of
this
so
how
## [149:30]
do
we
get
number
of
words
in
this
how
do
we
get
number
of
words
in
this
has
any
ideas
that
how
we
can
count
how
many
words
are
present
in
this
sentence
in
this
string
let
me
open
the
chat
and
see
if
anyone
has
any
idea
yes
correct
can
we
count
number
of
spaces
yes
first
if
you
see
if
we
## [150:00]
have
5
words
here
we
will
have
how
many
spaces
1
2
3
4
ok
so
if
there
are
4
spaces
so
first
word
then
we
have
a
space
then
a
space
then
a
space
last
word
doesn't
have
a
space
at
the
end
ok
so
can
we
say
jitne
space
hae
humge
humge
humge
humge
uska
plus
1
will
be
our
answer
can
we
say
answer
will
be
answer
## [150:30]
will
be
nothing
but
number
of
spaces
plus
1
spaces
plus
1
now
how
we
can
count
number
of
spaces
how
we
can
count
number
of
spaces
first
let's
take
the
input
so
it's
get
line
c
in
s
n
is
s
dot
size
then
write
a
loop
we
## [151:00]
can
say
if
s
of
i
is
a
space
in a
character
form
like
this
if
it
is
space
do
count
plus
plus
that's
it
and
number
of
volts
will
be
equal
to
count
plus
one
so
in
this
there
will
be
three
spaces
hence
## [151:30]
there
will
be
four
words
plus
one
of
that
works
okay
i hope
this
makes
sense
to
everyone
that
how
we
are
counting
number
of
words
this
works
as
well
okay
## [152:00]
so
i
would
recommend
that
everyone
tries
all
these
problems
first
and
if
you
guys
face
any
issues
we
can
discuss
that
in
the
next
class
or
you
can
put
on
the
discord
channel
okay
so
now
we
taking
all
your
doubts
if
anyone
has
any
doubts
firstly
for
today's
class
no
doubts
okay
shouldn't
we
use
n
dot
length
instead
of
n
dot
size
you
## [152:30]
can
use
anything
you
prefer
i
prefer
using
dot
size
but
yes
you
can
use
length
also
it's
up
to
you
both
are
equally
good
okay
let's
see some
doubts
now
okay
no
sir
no
doubt
level
## [153:00]
level
increase
please
at least
on
assignment
so
currently
we are
in the
phase
of
learning
a
language
okay
the
dsa
has
not
started
yet
it
will
start
from
in a
couple
of
weeks
max to
max to
weeks
it will
start
okay
so first
we are
making sure
everyone knows
the basics
of
programming
they know
strings
they know
arrays
they know
2dra
loops
and all
that
stuff
so that
later on
it doesn't
bother
them
okay
in memory
how 2dra
stored
can explain
the memory
part
so it will
discuss that
## [153:30]
when we
learn about
pointers
and reference
and all that
thing
memory management
today is not
the right
hand to
learn that
to discuss
that
okay
shivan says
please turn
off the
emojis
that is
distracting
shivan
you can
turn off
emojis at
your end
also
like i want
to keep
it on
so that
i want
to make
sure
your guys
are able
to understand
that
what i am
teaching
but if
you are
getting
distracted
by that
you can
just
turn
off
them
is there
any
## [154:00]
alternative
to not
remember
number
32
there are
alternatives
but i would
still recommend
that you
remember
32
because it
is easier
to remember
that
other things
you are
let's say
more likely
to forget
so
lexographical
order
is same
as the
dictionary
order
if you
just
want
to
see
you
can
just
compare
so
which
we
have
taken
input
of
two
strings
so
if
the
first
## [154:30]
string
is
less
than
the
next
string
so
first
will
come
first
will
come
first
for
example
i'll
share
the
string
again
for
example
i have
these
strings
okay
let's
say
we have
a
b
d
c
d
now
how to
decide
which
word
will
appear
in the
dictionary
first
how to
decide
we start
from the
## [155:00]
beginning
right
we cannot
decide
by looking at
just this
a
we have
to move
forward
do they
match
they match
also we
cannot decide
they both
are same
till now
same
till now
okay
now
we have
a c
here
we have
a c
here
right
so
this
c
is
smaller
than
d
so
this
word
should
appear
first
in
the
dictionary
because
it has
a lesser
value
than
this
next
word
so
to
check
you can
just
use
the
## [155:30]
less
than
operator
you can
just
say
if
s
is
less
than
s2
so
s1
will
come
first
and
else
if
they
both
are
same
anyone
can
come
first
right
they
both
are
equal
otherwise
## [156:00]
s2
will
come
nothing
very
complex
okay
sir
please
explain
strong
password
okay
strong
password
so
this
I feel
this is a
real world
application
of
strengths
as well
right
strong
password
key
## [156:30]
when you
go to
any
website
you
might
be
asked
to
sign
up
there
and
it
can
have
some
rules
here
your
password
must
contain
one
lower
case
one
uppercase
one
digit
one
special
right
now
we
discussed
already
how
we
can
check
here
a
given
character
lower
case
digit
special
we
have
discussed
that
now
we
can
maintain
the
count
of
everything
here
is
## [157:00]
password
how
many
lower
case
we
got
how
many
uppercase
we
got
how
many
digits
we
got
how
many
specials
we
got
once
we
have
the
count
of
all
these
four
I
think
we
can
easily
solve
this
problem
lower
is
how
much
one
two
three
four
five
five
lower
case
how
many
uppercase
so
lower
case
we
have
is
five
uppercase
## [157:30]
is
how
much
uppercase
is
just
one
okay
then
digit
digits
are
one
two
three
digits
are
there
three
okay
special
anything
that
is
not
these
three
is
a
special
character
so
we
have
one
special
that
is
at
the
rate
so
we
have
at
least
one
of
everything
so
it
satisfies
it
satisfies
and
it
also
mentions
that
it
should
have
exactly
10
## [158:00]
characters
how
much
do
we
have
here
one
two
three
four
five
six
seven
eight
nine
ten
so
it
matches
all
this
criteria
hence
it
is
a
strong
password
in
real
world
you
will
see
this
should
would
be
at
least
10
instead
of
exactly
10
just
to
tweak
this
little
bit
we
have
made
this
exactly
all
right
so
just
maintain
counters
just
traverse
on
the
string
## [158:30]
and
at
the
end
check
here
if
satisfies
then
it
is
strong
otherwise
it
is
B
this
makes
sense
what
if
we
type
words
with
both
uppercase
and
lowercase
letters
okay
so
if
you
type
both
of
them
with
upper
and
lower
case
so
let's
say
you
type
small
big
now
## [159:00]
if
let's
say
I
do
get
line
and
I
do
c
out
s
I
will
get
the
same
thing
only
in
the
string
only
it
will
store
like
this
only
small
big
okay
now
there
is
a
question
in
the
assignment
which
says
key
whatever
string
you
get
toggle
## [159:30]
the
case
that
if
it
is
lower
case
make
it
uppercase
if
it
is
lower
make
it
upper
if
it
is
upper
make
it
lower
so
for
this
input
the
result
we
have
to
make
is
small
and
big
like
this
we
have
to
change
the
case
if
it
is
small
if
it
is
lower
case
make
it
uppercase
if
it
is
upper
case
make
it
string
we
## [160:00]
will
say
if
it
is
lower
case
how
to
check
lower
case
sky
values
if
s
of
i
is
greater
than
equal
to
a
if
it
is
lower
make
it
upper
so
do
what
make
it
upper
to
minus
32
else
if
it
is
let's
say
uppercase
just
## [160:30]
do
plus
32
that's
it
that's
how
you
can
toggle
the
case
also
in
the
c
out
s
at
the
end
so
i'll
just
do
this
so
now
the
questions
are
not
very
hard
it
just
the
concept
that
we
are
applying
again
and
again
okay
we
are
## [161:00]
going
to
every
element
checking
some
condition
and
making
some
changes
based
on
that
okay
so
now
all
concepts
are
involved
like
concept
of
arrays
strings
combined
with
si
values
okay
so
if
you
spend
some
time
for
the
next
few
days
before
the
next
class
you
should
be
able
to
complete
all
of
them
all
right
let's
take
few
more
doubts
okay
## [161:30]
sorting
of
2D
arrays
so
sorting
of
2D
arrays
we'll
discuss
in
the
next
class
next
class
will
be
on
sorting
and
searching
okay
last
two
questions
of
1D
array
problem
set
okay
so
let's
open
the
problems
of
1D
arrays
if
## [162:00]
I'm
correct
problems
where I
think
pair
counting
triplets
counting
and
quadruplets
counting
right
something
like
that
okay
we
have
to
find
out
in
this
array
how
many
pairs
are
there
such
that
they
add
up
to
a
certain
value
## [162:30]
let's
see
if
code
forces
work
so
let's
wait
till
it
opens
let's
see
some
other
doubts
yes
yes
yes
most
of
the
companies
will
be able
to
clear
that
round
till
the
level
we
cover
okay
yes
yes
you're
going
great
just keep
## [163:00]
on
doing
the
hard
work
how
much
will
we
get
prepared
for
CP
so
whatever
we
are
doing
right
now
is
a
prerequisite
for
CP
you
cannot
start
CP
without
this
so
this
knowledge
will
eventually
help
you
only
in
that
okay
so
if
you
want
to
go
into
CP
I
will
tell
you
the
right
time
to
enter
there
currently
it
is
not
the
right
time
just
spend
2-3
weeks
more
with
this
bootcamp
then
you
can
start
giving
contest
and
is
the
time
## [163:30]
we
have
same
doubts
okay
please
explain
okay
I'm
just
opening
that
waiting
so
that
it
can
open
we'll
discuss
when
it
opens
it
is
still
loading
Rupal
is
asking
sir
isn't
boundary
printing
questions
similar
to
pattern
boundary
pattern
printing
then
why
to
take
four
different
loops
in
this
case
so
I'll
quickly
explain
again
I
think
many
people
have
the
same
doubt
so
Rupal
## [164:00]
in
printing
in
pattern
printing
we
were
printing
elements
like
this
star
star
star
right
in
pattern
printing
we
have
to
print
this
part
how
did
we
do
that
boundary
that
is
I
is
0
I
is
N
minus
1
something
like
that
J
## [164:30]
is
0
J
is
M
minus
1
you're
on
the
boundary
from
the
boundaries
then
print
a
star
then
print
a
star
but
if
you
write
that
same
loop
here
the
output
you
will
get
will
be
1762
let's
say
you
put
1762
then
you
print
53
15
59
12
7
yes
you
will
get
this
result
but
see
carefully
what
has
been
asked
in
the
question
question
## [165:00]
we
have
been
asked
to
print
elements
in
this
order
like
this
first
print
1762
then
print
3567
then
print
1295
then
print
215
so
output
output
output
is
this
1762
3567
1295
and
215
we
don't
have to
display
the
output
like
this
## [165:30]
output
is
1762
3567
and
so
on
that's
why
we
cannot
apply
that
exact
same
logic
I
hope
this
makes
sense
okay
okay
let's
see if
CF is
working
now
yes
great
we will
discuss
the last
three four
problems
right
okay
if we
understand
## [166:00]
the first
one
the next
two are
very
similar
let's
see with
this
pair
some
problem
okay
now
in this
problem
we are
given
an array
chicken
and a
target
value
that is
seven
we have
to tell
in this
array
in this
array
how many
pairs
exist
in this
array
how many
pairs
exist
so that
their
sum
becomes
seven
their
sum
becomes
seven
okay
so let's
## [166:30]
say
if I
say
pair
means
I have
to pick
how many
elements
I have
to pick
two
elements
two
elements
right
I will
say
if my
first
element
is
one
now
what I
will do
is
I will
write
a loop
that
will
travel
over
in this
part
and
check
if there
is any
value
which I
can add
to make
it
seven
so first
I will
try with
this
three
## [167:00]
does
this
match
one
plus
is
one
plus
three
seven
no
okay
move
forward
is
this
seven
yes
increase
your
counter
to
one
okay
we
have
found
one
pair
which is
this
one
six
great
move
forward
is
it
seven
no
is
it
seven
no
no
no
no
no
so
we
have
covered
everything
for
this
one
when
it
was
the
first
element
great
now
let's
## [167:30]
do
the
same
thing
for
the
next
element
that
is
three
obviously
the
first
element
is
three
right
now
check
in front
of
it
do
we
have
any
other
element
that
can
lead
us
to
get
a
sum
of
seven
so
we
will
start
a loop
from
the
next
point
here
is
three
plus
six
seven
no
is
this
seven
## [168:00]
no
is
this
seven
no
yes
we
got
a
seven
hence
increase
the
counter
to
two
counter
to
two
great
move
forward
is
it
seven
no
it
is
six
not
seven
yes
it
is
seven
again
so
increase
the
count
the
count
will
become
three
great
now
we'll
repeat
the
same
process
repeat
the
same
process
we'll
## [168:30]
see
our
first
element
is
this
six
now
and
repeat
the
same
process
for
this
part
okay
so
is
everyone
even
understand
this
that
first
we
are
fixing
one
element
and
then
trying
to
find
the
other
one
other
number
in the
remaining
array
in the
remaining
array
so
it's
very
easy
to
code
you
## [169:00]
write
this
for
int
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
now
you
start
from
from
the
just
next
index
from
i
plus
one
there
you
can
say
if
array
of
i
plus
array
of
j
is
equal
to
target
you
## [169:30]
can
do
answer
plus
and
we
can
print
answer
at
the
last
does
this
make
sense
to
everyone
that
this
code
will
cover
all
the
pairs
now
you
may
have
a
doubt
why
are
we
starting
loop
from
i
plus
one
why
not
from
zero
itself
because
if
you
start
the
## [170:00]
loop
from
zero
again
the
same
number
can
be
included
with
itself
that's
not
allowed
okay
then
what
if
i
start
loop
from
zero
but
i
make
sure
i
ignore
this
then
also
a
problem
because
when
let's
say
we
were
counting
from
one
when
one
was
fixed
you
said
one
six
was
a
pair
perfect
now
when
this
six
will
be
fixed
as
the
first
element
will
you
count
it
again
will
you
count
this
again
no
## [170:30]
we
don't
want
to
count
this
again
so
to
prevent
over
counting
we
do
this
i hope
this
makes
sense
to
everyone
that
how
we
can
find
how
many
numbers
are
there
that
add up
to
this
target
is
this
clear
to
everyone
this
pair
counting
all
apart
yes
or
no
look
on
the
chart
and
see
if
anyone
has
any
doubts
in
this
yes
okay
## [171:00]
great
so
we
have
done
the
pair
counting
what
if
we
want
to
count
triplets
like
this
i'll
say
no
worries
it's
very
easy
to
extend
this
code
just
add
one
more
loop
here
let
me
start
from
j
plus
one
now
the
previous
plus
one
k
less
than
n
k
plus
plus
plus
## [171:30]
array
of
k
equal
to
target
that's
it
if
you
want
let's
say
4
if
you
want
quads
just
add
one
more
loop
starting
from
k
plus
one
that's
how
we
can
cover
all
pairs
or
all
triplets
or
quads
whatever
is
required
if
you
just
wanted
one
single
number
then
these
loops
won't
exist
we'll
just
say
if
area
of
ice
target
right
that's
## [172:00]
how
this
logic
can
go
this
code
can
go
so
with
this
you
will
be
able
to
solve
the
last
three
problems
as
well
last
three
as
well
okay
i can
submit
this
please
sure
i can
submit
this
as
well
which
one
you
want
to
submit
a
pair
counting
one
or
triplet
one
you can
choose
any
one
of
them
i
can
submit
whichever
you
like
pair
## [172:30]
pair
question
first
i
think
in
this
pair
question
we
have
multiple
test
cases
right
so
i've
told
you
in
the
previous
class
when
you
have
multiple
test
cases
what
you
can
do
is
you
can
have
a
test
case
variable
here
int
c
int
then
write
a
## [173:00]
loop
that
runs
for
t
number
of
times
and
then
you
call
a
solve
function
here
and
in
this
solve
you
write
the
whole
logic
here
you
take
input
of
the
array
create
an
array
of
size
n
and
then
## [173:30]
take
the
input
of
target
okay
now
just
count
pairs
write
two
nested
loops
just
say
if
array
of
i
plus
array
of
j
matches
## [174:00]
target
do
answer
plus
plus
z
out
answer
that's
it
let's
bring the
code
let's
let's
case
okay
getting
seven
perfect
let's
try for
this
input
zero
## [174:30]
two
this
matches
as
well
right
so
why did
i create
this
solve
function
in
the
first
place
because
i need
to
solve
the
same
problem
for
multiple
test
cases
okay
so
first
solve
will
be
called
for
this
part
then
for
this
part
okay
here
i take
input
of
the
array
target
and
then
just
count
the
bits
nothing
very
complex
right
let's
## [175:00]
submit
this
this
works
right
now
for
triplets
just
add
one
more
loop
and
that's
it
you
are
done
for
quads
add
one
more
loop
you
are
done
on
top
of
triplets
so
won't
be
that
hard
upload
note
please
sure
when
notes
will
be
available
to
## [175:30]
you
next
15-20
minutes
you
will
get
that
okay
all
right
i'll
take
last
two
doubts
then
we'll
wrap
up
okay
please
explain
problem
last
contest
fastest
runner
so
sort
of
fastest
runner
problem
is
same
as
the
question
in the
assignment
fastest
means
the
person
who took
the least
time
yes
fastest
means
the
minimum
guy
## [176:00]
have
we
solved
the
problem
to
find
the
minimum
element
in
the
array
we
have
arrays
i hope
you
know
how
about
minimum
of
the
array
right
okay
## [176:30]
so
we
have
7
6
4
3
1
2
let's
say
if
we
have
this
data
given
to
us
now
can
you
find
minimum
of
this
array
yes
you
can
do
that
minimum
is
finding
is
very
easy
then
just
write
a
simple
code
that
if
you
assume
that
this
guy
is
the
minimum
that
is
array
of
0
then
write
## [177:00]
a
loop
starting
from
index
1
going
till
the
end
we
will
say
if
array
of
i
is
better
than
the
answer
we
will
update
it
with
array
of
i
now
i
think
in
the
question
location
was
asked
now
find
the
location
so
just
maintain
location
variable
also
location
initially
is
0
if
we
get
a
better
answer
update
location
to
## [177:30]
i
or
i
plus
1
what
is
required
based
on
0
or
1
base
indexing
if
it
is
1
base
make
it
1
and
i
plus
1
now
but
the
small
problem
here
is
that
this
will
give
you
the
first
minimum
that
is
this
1
what
if
they
both
have
1
here
this
code
will
give
you
index
1
2
3
4
this
will
give
you
index
4
but
we
want
## [178:00]
the
answer
as
6
we
wanted
the
answer
as
6
so
how
to
fix
this
just
make
it
less
than
equal
even
if
we
get
equal
to
value
still
updated
this
is
the
best
guy
this
is
the
only
change
we
have
to
make
to
get
the
minimum
which
is
at
the
last
last
minimum
okay
rcv
wins
## [178:30]
again
that's
also
like
not
difficult
this
might
look
tricky
when
solving
the
very
first
time
rc
problem
I think
said
we have
an
array
of
even
size
is
it
even
no
it
is
not
let's
make
it
let's
say
8
again
and
then
it
says
q
start
printing
in
this
order
first
print
this
then
print
this
then
move
this
one
here
print
it
move
it
here
print
it
move
it
here
## [179:00]
print
it
move
it
here
print
it
and
we
are
done
and
we
are
done
right
okay
so we
have to
start
our
journey
from
the
middle
points
okay
so if
this
is
index
0
index
1
2
3
4
5
6
7
chicken
so
n
will
be
given
as
8
if
I
do
n
by
2
so
I
will
get
this
guy
so
I
## [179:30]
can
say
my
j
will
be
at
n
by
2
initially
and
i
will
be
at
n
by
2
minus
1
correct
now
what
you
will
do
you
will
print
this
1
and
do
minus
minus
here
you
print
this
2
then
do
plus
plus
here
and
so
on
you
can
write
a
while
loop
here
you
can
do
c
out
array
of
i
with
## [180:00]
array
of
j
correct
and
then
do
i
minus
minus
and
j
plus
plus
now
when
we
should
stop
until
this
i
is
greater
than
equal
to
because
let's
say
when
we
print
this
we
move
both
of
them
here
print
4
print
2
move
## [180:30]
it
here
print
6
print
8
move
it
here
right
as
soon
as
this
i
goes
out
of
the
array
we
stop
it
i hope
this
makes
also
sense
any
way
to
optimize
some
of
triplets
yes
there
are
ways
we'll
discuss
that
them
at
the
right
time
but
yes
we
can
use
hash
maps
we
can
use
two
pointers
there
are
mainly
two
ways
to
solve
optimize
it
where
## [181:00]
I
can
find
code
forces
problems
of
yours
so
you
can
go
to
slides
dot
kirath
dot
div
okay
here
you
will
find
all
the
resources
we
have
discussed
till
now
so
we
open
dsa
here
you
go
to
week
one
you
will
find
a
link
how
to
join
the
cf
group
you
will
find
everything
here
for
all
the
classes
just
visit
this
link
this
## [181:30]
link
is
slides
dot
kirath
dot
all
right
I
think
we
have
covered
mainly
all
the
doubts
if
you
still
feel
some
doubts
have
not
been
covered
do
not
worry
just
ping
them
on
discord
we
will
look
into
that
you
can
all
## [182:00]
right
guys
with
that
we
can
call
off
see
you
next
week
please
make
sure
you
complete
the
assignments
and
if
you
face
any
trouble
just
let
me
know
all
right
bye
everyone
good
night
see
you
in
the
next
class
## [182:30]
you
## [183:00]
you
## [183:30]
you
## [184:00]
you
## [184:30]
have
you
you
## [185:00]
you
you
## [185:30]
you
you
## [186:00]
you
you
you
you
you
you
## [186:30]
you
you
you
you
you
## [187:00]
you
you
you
you
you
you
you
you
## [187:30]
you
you
you
you
you
you
you
you
you
you
## [188:00]
you
you
you
you
you
you
you
you
you
you
## [188:30]
you
you
you
## [189:00]
you
you
you
you
you
you
you
you
## [189:30]
you
you
you
## [190:00]
you
you
you
you
## [190:30]
you
you
you
## [191:00]
you
you
you
you
## [191:30]
you
you
you
you
## [192:00]
you
you
you
you
## [192:30]
you
you
you
## [193:00]
you
you
you
you
## [193:30]
you
you
## [194:00]
you
you
you
you
## [194:30]
you
you
you
you
## [195:00]
you
you
you
you
you
## [195:30]
you
you
you
you
## [196:00]
you
you
you
you
## [196:30]
you
you
you
you
## [197:00]
you
you
you
you
## [197:30]
you
you
you
you
## [198:00]
you
you
you
you
you
## [198:30]
you
you
you
you
## [199:00]
you
you
you
## [199:30]
you
you
you
you
## [200:00]
you
you
you
you
## [200:30]
you
you
you
you
you
you
## [201:00]
you
you
you
you
## [201:30]
you
you
you
you
## [202:00]
you
you
you
you
## [202:30]
you
you
you
you
## [203:00]
you
you
you
you
## [203:30]
you
you
you
you
you
## [204:00]
you
you
you
you
## [204:30]
you
you
you
## [205:00]
you
you
you
you
you
## [205:30]
you
you
you
you
you
you
## [206:00]
you
you
you
## [206:30]
you
you
you
you
## [207:00]
you
you
you
you
## [207:30]
you
you
you
you
## [208:00]
you
you
you
you
## [208:30]
you
you
you
## [209:00]
you
you
you
you
## [209:30]
you
you
you
you
you
## [210:00]
you
you
you
you
## [210:30]
you
you
you
you
you
## [211:00]
you
you
you
you
## [211:30]
you
you
you
you
## [212:00]
you
you
you
you
you
## [212:30]
you
you
you
you
## [213:00]
you
you
you
you
you
## [213:30]
you
you
you
you
## [214:00]
you
you
you
you
## [214:30]
you
you
you
you
## [215:00]
you
you
you
you
## [215:30]
you
you
you
you
## [216:00]
you
you
you
you
you
you
you
## [216:30]
you
you
you
you
## [217:00]
you
you
you
you
## [217:30]
you
you
you
you
you
## [218:00]
you
you
you
you
## [218:30]
you
you
you
you
## [219:00]
you
you
you
## [219:30]
you
you
you
you
you
you
you
you
## [220:00]
you
you
you
## [220:30]
you
you
you
## [221:00]
you
you
you
you
## [221:30]
you
you
you
## [222:00]
you
you
you
you
## [222:30]
you
you
you
you
## [223:00]
you
you
you
you
## [223:30]
you
you
you
## [224:00]
you
you
you
you
## [224:30]
you
you
you
you
you
## [225:00]
you
you
you
you
## [225:30]
you
you
you
## [226:00]
you
you
you
you
## [226:30]
you
you
you
you
## [227:00]
you
you
you
you
## [227:30]
you
you
you
you
## [228:00]
you
you
you
you
## [228:30]
you
you
you
you
## [229:00]
you
you
you
you
## [229:30]
you
you
you
you
## [230:00]
you
you
you
## [230:30]
you
you
you
you
## [231:00]
you
you
you
you
## [231:30]
you
you
you
you
you
## [232:00]
you
you
you
## [232:30]
you
you
you
you
you
## [233:00]
you
you
you
you
## [233:30]
you
you
you
you
you
## [234:00]
you
you
you
you
