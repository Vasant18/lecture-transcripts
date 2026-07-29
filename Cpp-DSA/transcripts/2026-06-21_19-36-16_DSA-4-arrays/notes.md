# DSA-4-arrays

## [00:00]
all right so let's begin reactions are off today so i will turn on the chat for a moment
let me share my screen first
okay so can you guys see my screen
## [00:30]
is this iris visible to everyone yes great so people are asking for a link you can just open
the code forces group link so i have shared my screen already you go to groups
then you go to this hard school bootcamp 1.0 you will find this iris assignment and you can start
solving questions from here all right let's begin let's begin with our new topic that is areas let's
## [01:00]
start with a very simple problem imagine if we are asked to store marks of five students so we are given
five numbers in the input which represents the marks of five students we just need to store them in our
program so what we can do we can create five variables five integer variables and take the input
## [01:30]
and take the input that's it very easy you need to store five marks just create five variables
and store these marks that's it what if we were asked to store the marks of 10 people
in that case we need to create 10 variables and need to take input 10 times right this also will work but
## [02:00]
we're managing a lot of variables here right some mistake can happen some mistake can happen we
might miss to take input of let's say m6 or maybe m7 something can be missed because there are a lot of
variables we have to manage still it is fine it will work for 5 and 10 students we can do this but guys
what if i ask you to store marks of 100 people then do you think this is a good approach that we create
## [02:30]
100 variables and then take input like this so it is impossible and very hard to manage we cannot we
we should not create 100 variables like this and then take input they will be very hard to manage right
so we need something else to solve this problem we need a better way to solve this problem right
because managing hundred variables like this is like impossible and mistakes can happen
is everyone getting this point let me just confirm if everyone can understand this
## [03:00]
yes so you cannot create 100 variables and store that them like this it will be a very big problem
yes so we need some better way we need some better way okay so a better way to do this problem
is to use arrays is to use arrays now what is an array
now first step is you need to store marks of 100 people so we need to get 100 variables first of all
## [03:30]
so one way to create 100 variables is this that you write int m1 m2 m3 till m100
an alternate way or a better way can be so in your main function let's say you have your main function
inside the main function you create an array now what is an array so i'll tell you that first let's try to
create an array so i write int marks 100
## [04:00]
just by writing this one single line we are able to create 100 variable at the go
by just writing this single line we have created 100 variables
when we write this line what will happen in the memory
100 variables will be created like this
## [04:30]
right this will be our first variable second variable third fourth till 100 so this is our
first variable second variable third variable fourth variable fifth variable sixth seventh and so on and
the last guy will be the hundredth variable
a better way now we don't need to write like this int m1 m2 till m100 better way can be just write this
statement now we have an array this helps us create 100 variables at the go right now next very one very
## [05:00]
important thing is that here i have numbered everything from one so one two three four five six and so on
but in reality they are numbered starting from zero so it is not the first block this will be the
zeroth block zeroth variable first variable second third fourth fifth sixth and the last guy will be
## [05:30]
yes it will be 99 so that's how they are numbered that's how they are they are indexed so this is the
zeroth place first place second place third place till the last 99th place i hope this makes sense to everyone
so at a go we are able to create 100 variables we are able to create 100 variables
## [06:00]
okay now let's say you want to access this variable you want to update the value here so what you can write
let's say you want to make this 17 so how can you make this 17 you can just write marks you want
to access which variable at index one you can write marks of one equal to 70.
great if you want to make this place as 25 so you can just write marks at index 4 should be 25
## [06:30]
perfect if you want to make the last place equal to let's say 75 you can just write marks
at 99 at 99 at 99 variable is nothing but it is 75 that's how we can update these values that's how we
can update these values now in the previous question we have to take input we have to take input like this
## [07:00]
yes i will take input like this here if you see if i want to take input then what we have to write
so this line will create these 100 variables for us yes perfect then we can write first take input in
this variable this is marks of zero so write c in
marks of zero marks of zero perfect then take input at this block what is this block this blocks this
## [07:30]
block is marks of one so you can write again you can write one c in
marks of one okay then take input here you can write c in
marks of two marks of two perfect and do this stuff till which point do this stuff till
## [08:00]
the last index that is 99th that is 99th c in marks of 99 but guys do you feel is it practical to
write this 100 times write 0 1 2 till 99 is that visible no is there a better way of doing this
can we replace this with a loop can we use a loop here can we just write c in
## [08:30]
marks of i
and our i variable will start from 0 and will go till 99 yes can we do this so instead of writing
this part 100 times what we can do we can just write a loop for i equal to 0 i less than equal to 99
## [09:00]
i plus plus and that's how we can take the input so this whole block can be replaced by these two three lines
so if you look carefully to take input of 100 variables you will just need to write this code
first create this 100 variables and then you can take input using a loop using a loop
## [09:30]
is everyone able to understand till this point yes or no
that how arrays are helping us very easy this line will help us create those 100 variables
and that's how we can take input very easily yes
right so that's how we can take input of this part looks fine looks fine now let's formally study what
## [10:00]
are arrays that will give you a better intuition that what are arrays let's see some formal definition
so arrays are nothing but they are a collection of similar kind of data stored stored together at
that's it so they all should either be integer or they all can be long long or they all can be character
## [10:30]
they all can be a boolean but they must be of same type it helps us create variables it helps us create
multiple variables of the same data type using a single name right if you look here in this example
## [11:00]
so we created only one array that is marks which will help us access these 100 variables right
so everyone has same name that is marks but each element has different index that is their unique id
that is their unique id but all have same name that is marks yes all have same name whereas in the
previous one in the previous code we have written m1 m2 m3 so this is very very hard to manage very hard to
manage right okay so it helps us create multiple variables of the same data type using a single
## [11:30]
name that was marks in the previous case right each element can be accessed using the array name along
with its unique index and one very important point indexing starts from zero it doesn't starts from one so
indexing starts from zero and the last element last element will be at n minus one what is n here
n is the total number of elements in the array so for example if this array has 10 elements
## [12:00]
indexing will start from zero and the last element will have index 9 that is one less than the number of
elements i hope this part makes sense to everyone okay the array stores similar kind of data it helps us
create multiple variables of the same type using a single name each element has a unique id that is
its index that is its index and indexing starts from zero and the last element has index n minus one it has
## [12:30]
index n minus one i hope this is clear to everyone yeah great now let's see how we can create an array
so to create an array the syntax is very very easy first you write the write the data type that you need
variables of which type like in the previous example of marks we needed variables of int type great then
## [13:00]
you write the name of the array the name of the array the name of the array and the last part is you
write number of elements that how many variables do you need how many variables do you need at a go
right so this line will create an integer array somewhat like this
first element will have index 0 index 1 index 2 what will be the index at this point
## [13:30]
this index will be the size minus 1 that is 20 minus 1 that is 19 this will be 90 and every element this
every bucket every block will store an integer an integer an integer what will happen here
when you create an arrow of flow type
this is a little longer because it is storing 30 elements so index 0 1 2 3 and so on and last guy will
## [14:00]
have element so the last guy will have index 29 one less than this and at every bucket at every bucket
we are storing a float value a float value what is the float value it is value that that may contain
decimal points let's say it is storing 12.4 here 12.7 1.5 and so on here we have long long so an array of long long will be created
## [14:30]
of size 500 so this will have name a this will have name b this will have name c it is very big array of size 500
so index 0 1 2 last will have 499 and at every spot there will be a long long value stored long long value stored
right fine next point is once you create an array like once the array has been created so if you focus
## [15:00]
here so this line will create 20 variables an array of 20 size initially what all values will be present
at these blocks what they will contain what they will contain will they always contain zero will they always
contain zero will they always contain zero no that's not the case whenever you create an array or whenever
you create any variable right they are assigned any random value that is often referred as a garbage value
## [15:30]
or often referred as a garbage value we'll see this in code as well
that's how we can create our array let's move forward next is how we can access elements of the array
## [16:00]
so this line will create an array of size 20 and at every place we will have an integer
it is same as this
so when this array has been created at every spot what value will be there
at every spot we will have a garbage value
## [16:30]
at every spot we have a garbage value
so i'll denote garbage values by random question mark see that any value can be present here at the
the beginning when we create the array there can be any random value okay now we do a of 0 equal to 31 so what will happen we go to index 0 and make this place 31 now it doesn't contain any random garbage value it is now 31 perfect then we do a of 1 plus plus
## [17:00]
okay first of all is this operation allowed yes it is allowed is this operation allowed yes it is allowed but what will happen at a of 1 we have a garbage value at a of 1 we have a garbage value so that garbage value for example if that garbage value was 17
hypothetically if it was 17 because of this line what will happen it will become 18 it will become 18 so garbage
## [17:30]
so this will print a garbage value so this will print a garbage value this will print a random
garbage value a random garbage value fine now as we know that array indices are from 0 to n-1 this is 0 and this
will be n-1 okay now if you try to access a of i where i is not valid that is it is either less than 0 somewhat
## [18:00]
here or it is more than n-1 somewhat here okay it can lead to undefined behavior that undefined behavior can be a
runtime error or a segmentation fault or accessing any garbage value or it may print any garbage value
okay so be very careful do not access invalid indices indices are from 0 to n-1 do not do let's say here
## [18:30]
in this case you can do a of ones that is perfect you can do a of 19 that is perfect but you shouldn't
do a of 20 because 20 is not a valid index it may lead to some undefined behavior you shouldn't do a of
minus one this will again lead to some undefined behavior
so be very careful while you access any index make sure it is between 0 to n-1 0 to n-1 perfect
## [19:00]
so this covers a little bit basics of arrays that is very crucial for the upcoming part okay i am opening
the chat for your questions if anyone has any doubts specific to this only not any other future doubts
just these doubts any doubts related to this let me know or we can move forward okay
## [19:30]
people are saying to repeat which part you want me to repeat or maybe what i'll do is what i'll do is i'll write some code for this i'll write some code for this and we'll have a demo there
okay that will give more clarity
## [20:00]
okay
let's say we create an array of size 100 like this okay so when we create this array
we are kind of having 100 elements in the memory now
like this till the end this is index 0
index 0 index 1 index 2 3 and so on last guy will have index 99 now all of them will have garbage values
## [20:30]
it can contain any random value let's test it from some random values let's say we do c out a of 2
let's print a of 2 let's print a of 5
let's print a of 3 let's see what will happen
## [21:00]
so in this case it gives 0 but it may or may not be 0. okay let's test for let's say we do c out
a of 99 again an endel
so here here we are lucky we are getting zeros but it can be any random value maybe we can try
somewhere else also let's say we can try on code forces
go to custom innovation paste your code here let's say we try in 17 let's run it
## [21:30]
now if you look here we are getting some random values right so because when we create an array
it can have any random values that is the garbage value so we are getting garbage values here it may
be somewhat different on any different any other platform right but if if i want to change let's say
a of 2 i can make a of 2 equal to 100 now when i print it it will be 100 only i'm pretty sure but
## [22:00]
here there can be any random values any garbage value that i have no control over at this point
so this gives 100 it gives zeros so anything can happen right they can have any garbage value
fine okay this is the these are the basis of array right
so indices are valid from 0 to 99 what if i try to print a of 100 or maybe a of thousand now is this
## [22:30]
index valid is this index valid no it is not valid so what can happen
it can lead to any undefined behavior in this case it prints a garbage value right
but let's see what will happen in code chef sometimes it may give runtime error it may give some garbage
value anything can happen so never access out of range indices so here if you see you're getting zero
## [23:00]
what if you do a of minus five let's run this
here again we get zero but anything can happen it can give any garbage value
but it can lead to any undefined behavior
so there we get a garbage value but it might stop in between also that can also happen and you may
see some error you have a segmentation fault so do not access out of bound indices chicken
## [23:30]
okay now let's say we create an array of size 10 we create an array of size 10
and we take input from the user let's say we give one two three four five six seven eight nine ten
maybe let's make them 11 13 14 51 71 18 19 any random values here right if we have to take input
## [24:00]
what we can do we can write c in a of zero then c in a of one c in a of two we should do this till which
point till a of nine but but is it a good way to write this no how we can write this in a better way
if you see carefully every line is same so just write c in a of i and put this stuff in a loop we
## [24:30]
can write for int i loop starts from zero
and it goes till this nine
and we take input like this scene array of time it replace this stuff by this loop and if we have to
print all these elements what we can do we can use the same loop and we can do cout instead of c in
## [25:00]
so this will help us
take input as well as give the output let's see if this works
yes this works perfectly fine
one two three four five six seven eight nine ten
and this matches the
given input that is perfect
## [25:30]
i hope this makes sense to everyone
let me know if it is clear or not let me do a quick poll
well i'll just connect my charger
looks like most of you are clear that's good
## [26:00]
i'll be fine now yes it's good
all right
i may need to do it again
## [26:30]
i'll just give me a second i'll accept it
okay
## [27:00]
uh just a second nice meanwhile people who have understood you can try the very first one one good
forces very first problem is to print array in reverse order okay you can try it for a couple of
minutes i'll fix it i'll fix my setup till then
## [27:30]
go ahead in reverse order and you can try it for a couple of minutes
and then you can try it for a couple of minutes
and then you can try it for a couple of minutes
and then you can try it for a couple of minutes
and then you can try it for a couple of minutes
and then you can try it for a couple of minutes
and then you can try it for a couple of minutes
and then you can try it for a couple of minutes
and then you can try it for a couple of minutes
and then you can try it for a couple of minutes
and then you can try it for a couple of minutes
and then you can try it for a couple of minutes
and then you can try it for a couple of minutes
and then you can try it for a couple of minutes
## [28:00]
and then you can try it for a couple of minutes
and then you can try it for a couple of minutes
okay let's everyone try the first problem on code forces
i'll share the link once again
till then i'll get it fixed
## [28:30]
so there is the group link
okay i'll be back in a couple of minutes
## [29:00]
so i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
## [29:30]
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
## [30:00]
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
## [30:30]
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
## [31:00]
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
## [31:30]
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
## [32:00]
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
and i'll be back in a couple of minutes
all right i think this will not work today
so i'll share the slides only
you can cover with slides
all right
okay can you guys see my screen
## [32:30]
let me open the chat
okay
yes
great
okay
let's continue with this
we've covered till this part
## [33:00]
yes
now let's see
how we can take input
and give output of the array
okay
now in the questions
that we will be solving in future
array
may or may not be
may not be the fixed size
what does that mean
here we are creating array of size 10
but user can tell us
i will be giving you 5 elements
and those elements are
11
12
13
21
17
so create an array of size 5
and then store it
so how we can do that
## [33:30]
first of all
first of all
you need to
take input of n
take input of n
take input of n
the number of elements
that will be stored in stored in the array
yes
then the next step is
to create an array
of what size
the array will now be of this size n
whatever the input we get from the user
so create an array of size n
okay
now run a loop to take the input
so we know indexing starts from 0
## [34:00]
and goes till n minus 1
goes till n minus 1
so write a for loop
for int i equal to 0
i less than equal to n minus 1
i plus plus
you do c in a of i
that's how you can take the input from the user
right
and to give the output
to print the output
just
again copy paste this code and
here we are doing printing with spaces
## [34:30]
so this will
first of all store all these elements
and then print them on
print them in the given order itself
right
this works for an array of size 5
let's see if we want to store 7 elements
so we will give 7 in the input
so 7 elements
and then
then there will be 7 elements
and
we have to give actual 7 elements
so 1
1st element
2nd
3rd
4th
5th
## [35:00]
6th
and it says 7th
we are giving 7 elements in the input
so they all will be stored in this array
and then they will be printed here
I hope this makes sense to everyone
that how we can take input of any generic array
of size n
so if we have this input
the output will be this
the same array
so this is the code we can write
to take input of any given array
is this clear to everyone
## [35:30]
this we will use in every question
let's do it again
the basic traversal
that how we can traverse on the array
and take input from the user
okay
many of you are not clear
so let me open the chart
that what is not clear
okay
## [36:00]
okay
uh
array length
once again please okay
but sir is
is garbage value also dependent on the type of the array
yes
yes
so if let's say we have integer array
the garbage values can be anywhere from 0 to 10 to power around 9
if it is let's say a boolean
then garbage values can be true false
if it is a character
it can be a
it can be hash
it can be anything right
it depends on the
## [36:30]
type of the data
okay
i am not familiar with the c++ interest in js
should i continue here to deep dive in js
so you just need to study arrays in js
and you should try solving the problems
if you already know js
you can start solving these problems already
and wherever you feel here i am not able to solve it myself
then you can look at the solution from our side
okay
solution will still be the same in c++ or javascript
logic will stay same
the syntax will change only
only syntax will change
what if i do
## [37:00]
we will discuss this
so i will share notes for these kind of cases
but it is not very much relevant to current thing we are discussing
okay okay negative index negative index
why array index starts with 0 why wouldn't it be easy starts with 1 so why
so aryan will discuss the actual reasoning of this when we study pointers
but for now just remember that indexing starts from 0 and goes till n-1
## [37:30]
how to take input in array
how to take input in array is
as we discussed
ki first user will give us ki achcha
there will be n elements
so first we take this input n from the user
perfect
we create a variable n and take input in that
then we need to create n variables
how we can create n variables using an array
so we can create an array like this int the name of the array and this square bracket that we need n elements
okay then we have to take these elements as input
## [38:00]
so we have to write c in a of 0 c in a of 1 and so on till which point
till the last index that will be a of n minus 1
so instead of writing this here what i have written i have written a loop
that i have to take c in a of i input of a of i and i will go from 0 to n minus 1
it will go from 0 to n minus y
## [38:30]
in a similar way when we take input usse gya ho ga
this 11 will be stored
so what will happen when we take input
after this loop the array will look something like this
it will look something like this
okay
it will look something like this
this will be index 0 index 1 2 3 4 5 and 6
## [39:00]
that's how we can take input and print the array
okay
now is this clear to everyone
nope
now everyone is clear with this
the basic stuff
you may have some other doubts related to other things but is this part clear
otherwise we won't be able to move forward
you won't be able to understand further
## [39:30]
alright looks fine
okay
now if we go to the first question our first question is
to print array in reverse
so for example if we get this as the input that there are 5 elements and those elements are 7 8 1 2 4
we need to print this array in reverse order
that is first we need to print this 4 then print this 2 then print this 1 then print this 8 then print this 7
## [40:00]
okay
so output will be 4 2 1 8 and 7 what is mentioned here
okay
so how we can print array in reverse
once we have taken the input from the user
how we can print the array in reverse order
guys what do you think what we can do
what we can change here to print this array in reverse order
what can be done
let me look at your thoughts
how we can print array in reverse order
swap
## [40:30]
swap okay
yes yes perfect
instead of running the loop
from 0 to n minus 1
we can run our loop from
n minus 1 to 0
that first print
the element at index n minus 1
then go to its previous
then go to its previous
then go to its previous
previous
till you reach 0
so print all these elements from right to left
So instead of writing loop.
## [41:00]
Thank you.
## [41:30]
Thank you.
## [42:00]
Thank you.
## [42:30]
Thank you.
## [43:00]
Thank you.
## [43:30]
Thank you.
## [44:00]
Thank you.
## [44:30]
Thank you.
## [45:00]
Thank you.
## [45:30]
Thank you.
## [46:00]
Thank you.
## [46:30]
Thank you.
## [47:00]
So we can print the array in reverse order.
## [47:30]
That's how we can print the array in reverse order.
This should most likely work.
This should most likely work.
Let's maybe try on code forces.
Let's give some input.
I think this works.
Yes, yes, yes, yes, yes, yes, yes, yes, yes, yes, yes, yes, yes.
## [48:00]
So we can do it.
## [48:30]
Okay.
Let's find sum first.
Let's find sum first.
Let's find sum first.
Okay.
I think we don't have the question sum here, sum will be here.
Okay.
Guys, what if we have to find sum of the array?
So here we will have five elements in the array and we have to add them to get our final answer.
## [49:00]
So here the answer.
So here the answer.
So here the answer will be 1 plus 2 plus 3 plus 3 plus 4 plus 5.
So how we can find the sum of all these elements is what we can do, how we can find some of all these elements.
What can be done?
Yes.
We can simply add that.
We can simply add that, right?
Instead of printing, we can just do here.
We can write a loop to print all elements of the array.
What can we do?
What can we do?
We can just do for int i equal to 0, go till n minus 1, i plus plus.
And you can have a sum variable here.
And you can do sum plus equal to a of i and outside the loop, you can print the value of sum.
You can print the value of sum outside the loop.
## [49:30]
Right?
Instead of printing, we can just do here.
We can write a loop to print all elements of the array.
What can we do?
We can just do for int i equal to 0, go till n minus 1, i plus plus.
So you can.
And you can have a sum variable here.
And you can do sum plus equal to a of i.
And outside the loop, you can print the value of sum.
You can print the value of sum outside the loop.
Let's test for the given example.
## [50:00]
Code service is working very slow.
Maybe I'll shift to code forces only.
So 5, 1, 2, 3, 4, 5.
So here we take input from the user.
## [50:30]
This array.
The code will stay same till this point.
And to find sum of all the elements, we can just go to each element one by one and add that value to our sum.
Add that value to our sum.
And at the end of the loop, we can print the sum.
We can print the sum.
We can print the sum.
Okay.
Does this make sense to everyone?
Yes or no?
Is this clear to everyone?
Yes.
Great.
Okay.
Let's submit this on code forces.
## [51:00]
Let's see if this works or not.
So this gives a wrong answer on test case too.
Right?
Guys, what can be wrong here?
What can go wrong here?
What can go wrong here?
So if you see, it just says, okay.
Okay.
Okay.
Let's submit this on code forces.
Let's see if this works or not.
Okay.
So this gives a wrong answer on test case too.
Right?
Guys, what can be wrong here?
What can go wrong here?
So if you see, it just says signed integer overflow.
## [51:30]
So we are not able to store this sum in an integer variable.
So what we should use?
What we should use?
We should use a long, long here.
We should be using a long, long here.
So just make this long, long.
Why do we need long, long here?
You can look at the constraints.
So if you go back to the problem and look at the constraints, it says that n can be as big as 10 to power 5.
## [52:00]
That is 1 lakh.
And all elements can be this value also.
So let's say if everyone is 10 to power 9.
So if 10 to power 9 is written 1 lakh times, the sum will be 10 to power 14 and we cannot store 10 to power 14 in an integer variable.
That's why we need a long, long here.
Okay.
That's why we need a long, long here.
This should work.
## [52:30]
This works, right?
So the mistake was of not using the long, long.
We should be using a long, long here.
Right.
I hope this makes sense to everyone that why we are using long, long here.
Okay.
One more thing here.
If you carefully say I'm writing again and again, I less than equal to n minus one.
## [53:00]
I less than equal to n minus one.
We can write the same loop in a better way.
How we can write it?
Instead of writing it less than equal to n minus one, I can write the same thing as less than n.
Here also less than n.
Why we can write it?
Because if you see here, n minus one was inclusive, that the last guy that will be entering this loop will be n minus one chicken.
## [53:30]
But if I make this exclusive, then n minus one will not be entering the loop.
So it's in the other way.
We can write it less than n.
We can write it less than n.
So here 0 to n minus one is same as 0 to n and n is exclusive here.
So last guy that will be valid here will be n minus one.
## [54:00]
So this loop will also work in the similar fashion.
So I'll be using this convention from all the problems from here.
If anyone has any doubts in this question, let me know.
Then we'll proceed further.
No doubts.
People who are asking for group link here.
I've shared it multiple times.
Just go to slides.kira.dev.
You will find everything there.
## [54:30]
Guru DSA.
Here you can find the group link.
Everything you will find here.
Okay.
Uh, no problem.
You shouldn't be using this syntax because, uh, indexing starts from zero and that place will be missed.
And index n is invalid.
You cannot do inclusive n in that.
Why array index starts from zero?
Won't it be easy?
## [55:00]
We'll discuss already.
I will discuss this in deep, in proper depth.
Then we cover pointers.
Share link again.
Okay.
I'll share link again.
Once.
Okay.
Why long, long while creating it, it is necessary to take equal to zero.
Yes.
Yes.
Sum equal to zero makes sense, right?
Otherwise, what value will keep in sum?
If you don't write any value here, this will be a garbage value.
## [55:30]
This thing will be a garbage value, right?
We can't do that.
This should be equal to zero.
In the beginning.
Right.
That's how we can find the sum.
Okay.
Explain the constraints again.
I'll repeat that towards the last also.
No, do not worry.
Uh, to take input that already answered, right?
Okay.
So this covers our some problem.
Even if you have some doubts on this, do let me know.
## [56:00]
We'll cover this again towards the end.
Okay.
Let's solve the next question.
Now.
Next question is that we are given an array and we have to find its maximum element.
Let's say we have this array given to us.
Okay.
Okay.
So in this array, the maximum element is nine, this nine.
So how we can find maximum element of this array?
## [56:30]
Okay.
So initially let's create one answer variable.
Obviously we'll take the input and all that stuff is done.
Once input is done.
We are now trying to find the maximum element.
Okay.
Our loop will start on the very first element here.
Okay.
Okay.
Initially, let's say we are at this point.
Okay.
First of all, can we say that our answer, we're trying to find the maximum element.
Let's assume the first element at index zero is the maximum element.
So our answer will be one in the beginning.
That this guy is the maximum till this point.
This guy is the maximum.
This guy is the maximum.
Okay.
## [57:00]
Now we can start our loop from this point.
Okay.
Okay.
Let's say we are at this point.
Okay.
Initially, let's say we are at this point.
Okay.
Initially, let's say we are at this point.
Okay.
First of all, can we say that our answer, we're trying to find the maximum element.
The first element at index zero is the maximum element.
So our answer will be one in the beginning that this guy is the minimum till this point.
This guy is the maximum.
This guy is the maximum.
Okay.
Now we can start our loop from this point.
Now we can start our loop from this point and check all the elements one by one.
## [57:30]
Okay.
We'll see.
Is this four better than the answer?
We're trying to find the max.
Is this four better than the current answer?
Yes, it is better.
So what we will do?
We will update.
We'll update our answer to four.
That till this point, the maximum element is four.
Great.
Then we proceed to the next element.
This is eight.
Achah.
Is this eight better than the current answer?
Yes, it is better.
So update the answer to eight.
Update the answer to eight.
## [58:00]
Perfect.
Then go to the next element.
Okay.
Is this seven better than the answer?
No.
Answer is better.
Eight is greater than seven.
So eight is better, right?
Then just move forward from here.
Okay.
Okay.
Is this seven better than the answer?
No.
Answer is better.
Eight is greater than seven.
So eight is better, right?
Then just move forward from here.
Okay.
Is this nine better than the answer?
Yes.
Nine is better.
So update.
Update the answer to nine.
The answer is nine till this point.
Okay.
Go further.
Okay.
## [58:30]
Is this three better than the answer?
No.
Answer is nine.
It is three.
So just move forward.
Now we have covered all the elements of the array and we have this answer stored here.
So nine is the maximum element of this array, right?
So we have covered all the elements one by one.
Okay.
So if you write the code for this, it's very simple.
You can say first take the input and everything.
Then you can say your answer is the first element itself.
That is a of zero.
This is your answer.
Okay.
Okay.
So if you write the code for this, it's very simple.
You can say first take the input and everything.
Then you can say your answer is the first element itself.
That is a of zero.
This is your answer.
The very first element is your answer.
Then start your loop.
Start your loop.
Start your loop from index one.
## [59:00]
Go till the last.
And at every place.
Check.
You can say the first element of this array, right?
So we have covered all the elements one by one.
Okay.
So if you write the code for this, it's very simple.
You can say first take the input and everything.
Then you can say your answer is the first element itself.
That is a of zero.
This is your answer.
The very first element is your answer.
Then start your loop.
Start your loop from index one.
Go till the last.
And at every place.
Check.
That if this a of i.
If this a of i.
## [59:30]
Is better than.
It is greater than the answer.
Then what you should do.
At this moment.
Update your answer to a of i.
Update your answer to a of i.
Okay.
And at last you can print your answer.
At last you can print your answer.
So initially what we do.
We assume.
The first guy.
First guy to be our.
Maximum element.
Our answer.
Right?
So if I erase this quickly.
## [60:00]
We can do a quick dry run.
Initially we assume.
Atch.
Answer is this.
Perfect.
Then start your loop.
From which point.
Start your loop from index one.
Till this from this point.
Atch.
Is this four.
Better than the answer.
Yes it is.
So update answer to a of i.
What is answer now.
Answer will become.
Four.
Answer will become.
Four.
Okay.
Go forward.
Do i plus plus.
Now you reach here.
Again you do.
## [60:30]
Is this eight.
Better than the answer.
Yes it is.
So update the answer to eight.
Update the answer to eight.
Update the answer to eight.
Great.
Go further.
Go further.
Okay.
Then we compare.
Is this seven.
Better than the answer.
No it is not.
So do nothing.
Do nothing.
Okay.
Is this nine.
Better than the answer.
Yes it is.
So update your answer to nine.
Great.
Then you go.
do nothing okay is this 9 better than the answer yes it is so update your answer to 9
## [61:00]
great then you go forward then you check is this 3 better than the answer no it is not it is not
greater than the answer so this part is false so it is ignored we go to the next element now we are
out of array now i has become n and n is not less than n it is equal to n so we come out of the loop
and print this answer hence 9 is our answer does this make sense to everyone that how we can find
## [61:30]
the maximum element of the array yes or no is this clear to everyone that how we can find the maximum
element of the array yes great okay that's great now we can easily find the maximum element of the
## [62:00]
array but guys in the question if you see on code forces where we have been asked two things
if you look at the maximum question it says first of all find the maximum element also find its location
or its position so we can say the answer is 4 the maximum element is 4 and it is present at location
3 first place second place third place it is present at location 3 now how we can keep a track of the location
## [62:30]
how we can track the location it's very very easy it's very very easy so what you can do in the same code
just insert just create one more variable that is location okay initially we are assuming that our answer
is the first element itself okay so maximum element is a of 0 and it is present at location 1
## [63:00]
it is present at location 1 perfect okay now you traverse the elements one by one
you go to this point the next point okay is this 4 better than the answer yes initially answer will is 1
so it is better than the answer
so we have created two variables like this answer and location
okay now this a of i is better than our answer so we update our answer to 4 while you update your answer
## [63:30]
at the same time update what is the location we found it so this element was found at which position
so if index is 1 position will be 2 plus 1 of it so position will be i plus 1 position will be i plus 1
## [64:00]
so position will become 2 in this case will become 2 in this case great or location maybe i am using location as the
variable name so location will become 2 at the second place okay let's go forward
okay then we find 8 is 8 better than the answer yes it is so update your answer to 8 at the same time
update the location location is what location is 3 it is 3 location will become 3 perfect
## [64:30]
then we get 7 is 7 better than the answer no it is not so just ignore it and move forward
is 9 better than the answer yes it is 9 better than the answer yes it is better so update your answer
at the same time update the location where it is found it is found at index 1 sorry index 0 1
2 3 4 index 4 by miller location will be plus 1 that is 5 so location becomes 5 location becomes 5
## [65:00]
then we go forward
okay then we get to this 3 is this 3 better than the answer no it is not so just move forward and towards the end we have our answer the maximum element along with that we have its location just print the answer and the location
## [65:30]
that's that's it so very easy to keep track of location also so at every time the answer changes update the
location also that's how easy it is okay does that make sense to everyone like how we can keep track of this location also is this clear to everyone
yes
## [66:00]
great in java we have int answer yes you can do something like that yes so in c++ you can have int
minimum int min but that is not really required in this question you can just assume the first element to
be the maximum or the minimum element whatever is required in the question
## [66:30]
uh but here yes and won't it break no it won't break it won't break i'll discuss it once again
i guess do not worry i'll discuss it towards the end once again how it will work
can these inputs yes there any boolean also there can be boolean also but in the question it is like
given it is their integers all right okay so we have figured out that how we can
## [67:00]
get the maximum element from the array okay guys if we were asked to find the minimum element of the array
with its location what we have to change in this code
other minimum instead of maximum what we have to change in this code
what we should change
right perfect to find the minimum element of the array
## [67:30]
so i think you guys can easily solve now the sum of the array minimum maximum these are some basic
questions that you should be able to solve i think we are comfortable in solving that how we can find max
## [68:00]
how we can find minimum how we can find the sum of the array as well
okay now let's proceed further and solve the next category of problems
our next question is now here we are getting the array first is the size of the array that is six
we have six elements along with that we're getting a target element that we have to search in this array
## [68:30]
so guys in this area you have to check whether 10 is present or not so is 10 present in this array
no 10 is not present in this array so it will we will say it is not found we are not able to found
this not able to find this 10 okay whereas if you look at this array we are trying to find 8
so is 8 present in this array yes we have 8 at this place so we will say it is found it is found
## [69:00]
i hope the question is clear to everyone that we have to search whether this given element is present
in the array or not is it present in the array or not okay now how can we check whether this element
is present in the array or not what we can do
what we can do now we know we have an array right and we also have this target element
## [69:30]
target is already given to us here 8
so once we can we can take the input first take to take input you can do int n c in n then you can
take input of this target and target c in target then take input of this array that is a n
write a loop like a loop like this
## [70:00]
see in a of i you can do this once the input is done now we have to search whether this target element
is present in the array or not so how we can do that how we can do that we can simply go to each and
every element of the array and try to compare it with the target value okay if any a of i matches with
## [70:30]
this target our answer is true our answer is true so we can maintain a flag we can maintain a flag let's
say this flag is initially false you can take it true also but let's say we assume it is false right now
we will maintain one boolean flag equal to false okay
this flag initially is
## [71:00]
false it is false right now okay now we can start traversing over the array from the very first
place it is this place all right we'll see
we'll see is this seven equal to target element no it is not so just move forward
is this six equal to target no it is not okay move forward is this eight equal target yes it is equal to
## [71:30]
target so change the flag value it is false right now make it true make it true make it perfect now we
have options we can either continue like traversing over the array or we may stop also here we can just
come out of the loop and say we are able to find this eight we're able to find this target print true yes
or found whatever is required in the question correct okay so let's say we compare with this we it is not
## [72:00]
equal we don't change anything it does not equal we don't change anything here it matches the target
element we update our flag to be true now if we want we can continue in the same loop is this equal
no so don't do anything is it equal don't do anything is it equal no don't do anything out of the loop
now once you are out of the loop if this flag value has changed if it has changed that means we were
able to find this target element in the area right now that makes sense to everyone so what we can do
## [72:30]
here we can write a loop for i equal to 0 i less than n i plus plus saying that if a of i matches the
target element if it is equal to target element great update your flag
to true that you are able to find this target element you are able to find this target element
otherwise don't do anything otherwise don't do anything at the end of this loop you can just check
## [73:00]
if the flag value is true if flag is true if it is true you can say we are able to
find this in the area so it is found otherwise
it is not found otherwise it is not found
## [73:30]
this is the logic this is our logic this part
we create one flag we create one flag we drive us over the array if any element matches the target
we make our flag equal to true if flag is true print found otherwise print not
if let's say this value was 10 so nobody will match the target element nobody will match target
element and flag will remain false only this will work for that case as well will work for the other case as well
## [74:00]
in which element is not there in the array i hope this makes sense to everyone how we can search an element in the array how we can search an element in the array very very easy
just traverse over the loop and compare if any element is equal to the target element or not
yes great
## [74:30]
that you can try as a question as a homework you can try this to find a second highest number
okay yes many people are saying break so there is a thing in loops right if you want to come out of
the loop straight away if you want to come out of the loop straight away you can write break here as soon as
we find our target element here we can say ki acha aage jane go point in here no need to go further you can
just come out of this loop and save some time so you can directly break and come out of this loop
## [75:00]
you can do this as well so it is optional it is an optional thing if you do this it will be better
but even if you don't do it it is it will still work this will still work but break is recommended here
is it is recommended okay
all right
so this will give us
## [75:30]
that is any element present in the array or not perfect next is again a very similar question
now in this part again we have an array and a target element now we have to tell how many times
this target element is present in the array so in this case this seven is present three times so we
have to print it is present three times here we have to count how many times eight is present
## [76:00]
so eight is present how many times only one time so we have to print one here
very easy now how we can do this count thing first take the input all this part now instead of maintaining
a flag maintain a count variable maintain a count initially count is zero right and as soon as you find
any element that matches your target just do count plus plus just do count plus plus and here
## [76:30]
print the value of count print the value of count here print the value of count
i hope this also makes sense to everyone if you have to find the count of any element x
just traverse over the array and see if the current element matches the target just do count plus plus
and print and print that count at the print that count at the right yes
## [77:00]
so this covers i think the first six seven questions of our assignment
these first six questions right
clear perfect
i think you can do the comparison directly also but how do you know at the end whether you were able
## [77:30]
to find the element or not how will you decide that let's go further let's go further
so next is a very interesting question guys now the question we have is that we are given an array
and we have to check whether the given array is sorted or not sorted means whether it is in ascending
order or not so if you look at this first example here we have one two two eight eleven thirty one so
## [78:00]
all these values are in ascending order so we print yes they are in ascending order they are sorted
but if you look here this data is not sorted this array is not sorted it is not in ascending order
so if we have a seven here the next value should be at least be seven it cannot drop it has to rise
it cannot drop right so the answer for this array has to be no it is not sorted okay now how we can check
## [78:30]
the given array is sorted or not let's try to think of some logic but how we can say an array is sorted or not
okay now let's see what we can say for an array
## [79:00]
to be in ascending order can we say any element any element a of i any element a of i let's say i am
standing here i am standing at any index i this value should always be greater than equal to the previous
element yes or no for array to be in ascending order every value should be bigger than the previous value
## [79:30]
value at previous index yes
this should be true for every eye
and if this fails if this fails that means the array is not in ascending order okay let's see okay so in this case guys where we should start our loop from you should start from zero or from one here be very careful we should start our loop from one by why because this one doesn't have a previous element
## [80:00]
it doesn't have a previous element in that case this condition will go out of bound that is index minus one will give some runtime error to start your
loop from the previous one is this two and one in the correct order yes they're in the correct order perfect move forward are they both in the correct order yes perfect are they both in the correct order yes perfect are they both in correct order yes perfect are they both in correct order yes perfect are they both in correct order yes perfect are they both in correct order yes perfect are they both in correct order yes perfect we come out of the loop and there was no issues there were
## [80:30]
no issues so in this case the answer is yes in this case the answer is yes in this case the answer is yes there are no issues every index satisfied this property every index is not in correct order yes we come out of the loop and there was no
no issues there was no issues there were no issues so in this case the answer is yes in this case the answer
is yes there are no issues every index satisfied this property every index satisfied this property
## [81:00]
okay but what will happen here what will happen here we'll start from here okay is this six
equal or bigger than the previous element no the condition has been violated here the condition has been
violated here so we can say straight away this array is not sorted in ascending order it is not sorted in ascending
order all right so again we can maintain a flag here again we can maintain a flag here
## [81:30]
what we can do is
the starting part is same
we take input
so i'll write it again
i'll write it again okay take input first of all int n cn
n return r a take its input
## [82:00]
once the input is done okay now we have to check for every index this must be true this must be true okay
so let's maintain a flag let's maintain a flag let's see initially it is false
okay then let's start our loop from index one
## [82:30]
so what should happen at every index so if a of i is greater than equal to the previous value it means
they are in correct order they are in correct order
so there are no issues there are no issues no issues here
## [83:00]
whereas if this condition is not true if this condition is not true then what you should do
change the flag value to true make this flag to true and you can directly break from here
key we found an issue we found an issue the array is not sorted the array is not sorted
right
## [83:30]
no issues here okay if they are not in the correct order make flag true and break array is not sorted
and when you come out of the loop if the flag value has changed now if this flag is true that means the array is not sorted
the array is not sorted
otherwise
## [84:00]
if there were no issues till the last till the end it is sorted it is so
okay
as soon as we see this condition is not satisfied just make flag as true and break from it
is this clear to everyone
is this making sense to everyone if anyone has any doubts let me know in the chat
## [84:30]
here okay
what if both is greater than all i'm not sure what does that mean explain again explain again okay i'll
explain once again
and you know if you have not done dsa before i would recommend that you should watch the previous
lectures if you have some knowledge you can continue
## [85:00]
okay this
can we go for multiplication operations in an array yes you can do that you can do that as well
at last why are you taking only flag why not flag one for true condition
you can take anything so what i'm doing is key
initially you can take any value of flag let's say you can take a true here
make it true in the beginning and change it to false and then just check if it is true now if it has not
## [85:30]
changed if this flag value has not changed
then if you can say it is sorted as you can say it is not sorted you can take according to your convenience
you can either take it false or true just change it here just change it here okay now let's see how
this code will work let's maybe we can see one two more examples
let's say we have this array the array is 10 12 16 1 9 8 where is this array sorted is this array sorted
## [86:00]
no it is not sorted let's see how we will figure out my code here
so we'll create one flag that is initially false okay flag is false here right now we'll start our loop from here
so we'll check is a of i
## [86:30]
greater than equal to the previous one yes it is so no issues no issues move forward move forward go here
then compare these two elements are they in the correct order yes no issues here perfect go here
are they both in the correct order yes or no no they are not in the correct order so will you will come
here make flag as true make flag as true and you will break that means you will stop your loop and
## [87:00]
come out of the array and if now flag is true it means the array is not sorted it is not sorted
all right this covers the case when the array is not sorted so what if the array was sorted
if the array was sorted initially flag is false here let's make it maybe 17 and 90
we start our loop from here are they in the correct order yes they're in the correct order perfect move forward
## [87:30]
are they both correct yes they are correct perfect move forward are they both correct
yes no issues are they both correct yes no issues
you come out of the array loop is completed flag is still false flag didn't change so answer is sorted
answer is sorted
i hope this makes sense to everyone that how this code is checking the arrays sorted or not is it sorted or not
## [88:00]
is this clear now
yes
great
so this is how we can check whether the given array was sorted or not
okay you can improve this code a bit so if you see this if block is empty
## [88:30]
you can improve this code a bit so if you see this if block is empty
let's just write the else part okay let's just write this else part
okay so if this will be a of i is less than a of i minus one
this will be false when a of i is less than a of i minus one
correct correct so you can write it like this also if a of i is less than a of i minus one that means array is not sorted
## [89:00]
and you can just break otherwise do nothing otherwise do nothing and go to the next element
okay okay so if whenever you see any empty if block what you can do is try to remove it just write the
## [89:30]
opposite condition of that and just write that code
this covers our this is sorted problem this covers our is sorted problem okay
## [90:00]
now let's go to the next problem next problem is
sort zero one so this problem says we are given an array that only contains zeros and ones
so this array can only have zeros and ones
this array can only have zeros and ones
we can only have zeros and ones okay our task is to sort this array we have to sort this data
## [90:30]
or print this data in ascending order
sort this data or you can say print this data print this array in ascending order
okay guys what do you think how we can solve this problem how we can sort a zero one
ka array how we can sort a zero one ka array without using any inbuilt function try to think from the
## [91:00]
first principles what you can do to sort an array that contains only zeros and ones
what do you can do to pointer okay for loop yes her perfect
nice source is saying you can just count here
yes it is perfect you can just count how many zeros and how many ones are coming for example in the first
## [91:30]
example we have how many ones here ones are coming how many times so count of one
is three or sorry it is four and count of zero in the first example
is two right
so in the first example count of zero is two count of zero is two count of one is four
## [92:00]
so now if you have to sort this data so we know here all zeros should appear first and then all ones should
appear first print all zeros then print all ones that's it and we already know how we can count
key how we can count how we can find the count of zeros and how we can find the count of ones
okay so what we can do we can create two counters count of zero count of one chicken we can run the loop
## [92:30]
now we know the element can either be zero or one only so we'll say if a of i is zero
do count of zero plus plus right and if it is one
## [93:00]
do count of one plus plus by the end of this loop you have the count of zeros and ones you have the
count of zeros and ones with you perfect now first print all the zeros print all zeros
then print all ones and your data is now sorted now your data is sorted how we can print all zeros
so whatever is the count write a loop for i equal to one goes till count of zero
## [93:30]
and print all zero here print a zero
with a space and then write a loop to print all ones count one print all ones here
hence you can print now the data in ascending order
does this make sense to everyone that how we can sort a zero once in a very easy way just count how
## [94:00]
many zeros are there count how many ones are there print all zeros print all ones did i sorted
clear to everyone
yes yes yes it is optimal it is optimal right great
## [94:30]
so we know the data in credit order should be
we should have all zeros
distributing for people who didn't understand so we should have all zeros
then all ones should appear right so just count how many zeros are there
count how many ones are there print all zeros print all ones you have the data in ascending order
## [95:00]
that's it
that's it right
okay so this covers our first part this covers our first part till this h problem
now let's discuss next concept next concept is like very very simple okay if i give you two numbers a and b
if i give you two numbers a and b
## [95:30]
let's say a is three or maybe a is four this is a
and this value is let's say seven this is b
if i ask you you have to swap these two numbers so what we want at the end is
this seven should go here in a and four should go here in b
we have to swap these two numbers we have to swap these two numbers
## [96:00]
so do you guys know how we can achieve this how we can achieve this
how we can swap two variables how we can swap two variables
you guys know you can use a third variable for that you can you're allowed to use third variable
## [96:30]
yes
perfect you guys already know that's great so what you can do is
to swap these two numbers okay can i directly write at this point can directly write a equal to b
and b equal to a
a equal to b and b equal to a will this code work
will this code work no this will not work why because as soon as you do a equal to b
## [97:00]
this value becomes seven okay and then you do b equal to a then this is this will remain seven only
because a is also seven so they will not be swapped so this code is wrong this will not work
so how you can swap it
by using one more variable so create a temporary variable
create a temp
store the value of a in this temp so temp is also storing four now so what i have done is
## [97:30]
i have written int temp equal to a okay now we can do a equal to b now a will become seven
now this becomes seven perfect now this b should be equal to which element
b should be equal to a plus a is seven what we want we wanted four right we can get the value from
the temporary variable that's how we can swap two variables
## [98:00]
that's how we can swap two variables using the temporary variable
i hope this makes sense to everyone that how we can swap two numbers
this concept will be used drastically a lot of times in future that how we can swap these two
numbers using this third variable yes
great okay that's how we can swap these two numbers okay okay we also have a inbuilt function
## [98:30]
for this so if we go to the code part if i go to this part okay i can create int a equal to let's say
four b as seven okay then you can if you want to swap it if you want to swap them you can write int
temp equal to a a equal to a a equal to b b equal to 10 to swap them and then you can print the value of a and b
## [99:00]
now a should contain seven
b should contain four
let's try this
yes we're getting the correct output a is seven now b is four now
perfect now if you want to swap you can use the inbuilt function that also under doubt does the same thing
what you can do is you can just write swap a comma b that's it it will do the same thing for you it will
## [99:30]
just swap these two variables a will become seven b will become four so even if you didn't understand
this concept that how they're swapping you can just use this inbuilt function to swap it okay now this
swap is very very important because it is used at a lot of places okay let's see at which places we
can use it so here we can use it to swap two numbers okay now let's see a question now in this
## [100:00]
question we are given an array let's see these two examples
so this question says swap alternate elements he can so in this array if you see
the first pair we have is this seven eight so we are swapping them eight seven it becomes eight seven
and the next pair is one two swap these two perfect then this four doesn't have the next guy so nothing
## [100:30]
happens to four and a result is eight seven two one four fine let's see one more example so seven nine
this pair eight one is a pair two four is a pair swap these two will get nine seven swap these two you
will get one eight swap these two will get four two and you need to print this as your result
so is the question clear to everyone okay what we have been asked to do we have to swap alternate
## [101:00]
elements we have to swap the adjacent or alternate elements is the question clear to everyone
we have to swap alternatively
yes right so now the question is how you can do this how you can achieve this result how you can
## [101:30]
achieve this result okay
so as we can see we have to focus upon the adjacent pairs but focus on the adjacent pairs
so whenever you have to focus on the adjacent pairs always start your loop from one from index one
okay let's say i start my loop from here at this point
this eight should be swapped with which element the previous guy the previous guy so you can write swap
## [102:00]
a of i with which element a of yes a of i minus one swap with the previous element
okay so this array will become eight seven till this point perfect then i have to repeat the same process
for which element for this one or for this two yes i have to repeat this for this two again swap i a of i with a of i
minus one this becomes two one and again make a jump of two you will get out of the array
## [102:30]
okay so what i'm saying is let's say in this problem you start from this one
you swap these two it becomes nine seven then make a jump of two
repeat the same thing here repeat the same thing here make a jump of two again swap these two make
a jump of two you are out of the array you can stop the loop
okay now question is why did we take a jump of two why not a jump of one
okay let's say we start from here we swap these two it becomes nine seven
## [103:00]
now if we go there then we'll try to swap this eight with this seven is that what is required no we have
to swap seven nine then eight one then two four so you start from here make a jump of two swap these two
make a jump of two make a jump of two you get out of the array you stop the loop
so very easy to code very very easy what you can do is can just write the loops starting from one go till
## [103:30]
n i plus plus this time you do i plus plus or even the jump of two right so you should do i plus equal
to two make a jump of two swap a of i with a of i minus one a of i minus one that's it
that's how we can achieve this desired result right this swap function will do the same thing that we
want this will swap these two elements these two elements is everyone able to understand this logic
## [104:00]
that how we can get this desired result yes or no
yes
okay
how we can do swap that also we can do but that is like not required at the moment
## [104:30]
abhi uski zhorat nahi hain
uh pradigal repeat that once again towards the end you can stay till the end i can repeat that
what if the array is initialized with odd elements then how swap will work so if you focus here the
whatever elements we have doesn't matter here right i can do a quick dry run for this
so we start from here chicken we swap a of i with a of i minus one so if we swap these two so we
get eight seven perfect make a jump of two then swap these two we get two one make a jump of two now
## [105:00]
index is out of this range index is not valid now we will come out of the loop hence we get a desired result
if the size of the array was even you start from here swap it
go here swap them go here swap them go here the loop stops and you get your result
okay
## [105:30]
okay things it should be fine
let me open the poll once again chat once again guys do you have any doubt in this
any doubt in this problem is this clear that how we can get this desired result the swapping alternate
elements
yes okay great
## [106:00]
okay let's solve the next question now next question is we have to reverse the array in actual way
okay okay okay now we are given an array and we have to actually reverse the array
we just not have to print the array in reverse order we have to actually reverse it
so what does that mean that means if you have an array like this
## [106:30]
let's say you have an array like this one two three four
seven and ten let's say you have an array like this okay now you actually want to reverse it in the
memory that 10 should appear here seven should appear here four should appear here three must be here
## [107:00]
two must be here one must be here to actually reverse it
okay so the question is how we can reverse it
how we can get this desired result how we can get this desired result
so if you carefully see what has changed in this array is
we have kind of swapped one and ten
yes we have kind of swapped one and ten then we have swapped kind of this two and seven
## [107:30]
this two with seven and we have swapped this three with this four
right in that what we have done to reverse the array we're trying to swap elements from the corner
let's swap one with ten this is fixed then swap two with seven we get this perfect then swap this three with four we get this that's it
## [108:00]
is this idea means to everyone that how we can reverse the array just pick elements from the corner
just pick elements from the corner and swap them and keep on doing this until
they are completed it is reversed completely how we can check it is reversed completely or not
let's see with the help of an example
## [108:30]
so we can create two variables let's say one variable i is present here
and one variable j is present here
now we want to swap these two okay so 10 comes here one goes there right now after this step this part
is fixed this part is fixed that what we wanted now do what move this i forward
## [109:00]
and move this j backward again swap these two so seven comes here two was there again move both of them
forward
j comes here now swap them again this becomes four this becomes three
## [109:30]
then move i forward
i will reach at this spot at index three sorry at this index zero one two three and j will reach at
this place now can you see both i and j have crossed each other
at this moment can we stop and say here error river so chuk hai at this point can we say the array has been reversed
## [110:00]
yes
so what we have done is we started from the corner elements
our i has started from index zero
they started from index n minus one we swap them
and move forward and move forward again swap them move forward
## [110:30]
again swap them move forward
once they cross each other we can stop once they cross each other we can stop
chik hai so what we can say or we can write the code for this we can say initially i will be at 0
j will be at n minus one chicken we'll write a while loop we'll write a loop
till which point our loop should run while this i is less than equal to j
you swap a of i with a of j the last element and then do then move i forward that means do i plus
## [111:00]
and j move one backward that means do j minus j minus and this code will help you reverse the array
this code will help you actually reverse the array and now if you want to print the array you can
normally write a loop for n i equal to 0 i less than n i plus plus you can just do c out a of i and now
## [111:30]
you will get the array in reversed order you will get the array in reverse order okay is this approach
to reverse the array clear to everyone that how we can reverse the array using this two pointer approach
keep one pointer at the beginning one at the end swap these two values move forward swap move forward swap
once they cross we can stop we can stop
## [112:00]
is this clear to everyone
that how we can reverse an array using two pointers
cross condition cross condition cross condition how that will be handled so i've written here
while i is less than equal to j what does that mean so if you look here i will be at index zero
index one index two three four five right so i will start from zero j will start from five
## [112:30]
swap these two perfect move forward i becomes one j becomes four it is still valid swap then move
forward i becomes two j becomes three at this point swap them then i becomes three and j becomes two hence
i has become two now sorry i has become three now when it reaches here j becomes two now they both have
## [113:00]
crossed each other
crossed means j has now become less than i that is not valid what should happen this i should always be
less than equal to j i should always be before j right this means that key i is always before j when
they cross come out of the loop the array has been reversed just print it just print it okay
so the loop starts from i equal to its alternate swap no it will start from i equal to one only
## [113:30]
because indexing starts from zero not from one
all right so this is how we can reverse the
given array reverse the given array
so this concept will help us solve the problems till j
we have done all problems till j arrange the numbers can be done sorry till k
we can solve all problems till this k okay do we have time yes we have some time
## [114:00]
we can spend 15 20 minutes more to discuss the next set of problems right there are little hard problems
as compared to these ones okay but don't worry we'll discuss them very slowly and let me know if anything is
not clear here okay okay let's discuss the missing number problem
okay it's very interesting i'll move this to salad raw and we can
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
## [157:00]
Thank you.
## [157:30]
Thank you.
## [158:00]
Thank you.
## [158:30]
Thank you.
## [159:00]
Thank you.
## [159:30]
Thank you.
## [160:00]
Thank you.
## [160:30]
Thank you.
## [161:00]
Thank you.
## [161:30]
Thank you.
## [162:00]
Thank you.
## [162:30]
Thank you.
## [163:00]
Thank you.
## [163:30]
Thank you.
## [164:00]
Thank you.
## [164:30]
Thank you.
## [165:00]
Thank you.
## [165:30]
Thank you.
## [166:00]
Thank you.
## [166:30]
Thank you.
## [167:00]
Thank you.
## [167:30]
Thank you.
## [168:00]
Thank you.
## [168:30]
Thank you.
## [169:00]
Thank you.
## [169:30]
Thank you.
## [170:00]
Thank you.
## [170:30]
Thank you.
## [171:00]
Thank you.
## [171:30]
Thank you.
## [172:00]
Thank you.
## [172:30]
Thank you.
## [173:00]
Thank you.
## [173:30]
Thank you.
## [174:00]
Thank you.
## [174:30]
Thank you.
## [175:00]
Thank you.
## [175:30]
Thank you.
## [176:00]
Thank you.
## [176:30]
Thank you.
## [177:00]
Thank you.
## [177:30]
Thank you.
## [178:00]
Thank you.
## [178:30]
Thank you.
## [179:00]
Thank you.
## [179:30]
Thank you.
## [180:00]
Thank you.
## [180:30]
Thank you.
## [181:00]
Thank you.
## [181:30]
Thank you.
## [182:00]
Thank you.
## [182:30]
Thank you.
## [183:00]
Thank you.
## [183:30]
Thank you.
## [184:00]
Thank you.
## [184:30]
Thank you.
## [185:00]
Thank you.
## [185:30]
Thank you.
## [186:00]
Thank you.
## [186:30]
Thank you.
## [187:00]
Thank you.
## [187:30]
Thank you.
## [188:00]
Thank you.
## [188:30]
Thank you.
## [189:00]
Thank you.
## [189:30]
Thank you.
## [190:00]
Thank you.
## [190:30]
Thank you.
## [191:00]
Thank you.
## [191:30]
Thank you.
## [192:00]
Thank you.
## [192:30]
Thank you.
## [193:00]
Thank you.
## [193:30]
Thank you.
## [194:00]
Thank you.
## [194:30]
Thank you.
## [195:00]
Thank you.
## [195:30]
Thank you.
## [196:00]
Thank you.
## [196:30]
Thank you.
## [197:00]
Thank you.
## [197:30]
Thank you.
## [198:00]
Thank you.
## [198:30]
Thank you.
## [199:00]
Thank you.
## [199:30]
Thank you.
## [200:00]
Thank you.
## [200:30]
Thank you.
## [201:00]
Thank you.
## [201:30]
Thank you.
## [202:00]
Thank you.
## [202:30]
Thank you.
## [203:00]
Thank you.
## [203:30]
Thank you.
## [204:00]
Thank you.
## [204:30]
Thank you.
## [205:00]
Thank you.
## [205:30]
Thank you.
## [206:00]
Thank you.
## [206:30]
Thank you.
## [207:00]
Thank you.
## [207:30]
Thank you.
## [208:00]
Thank you.
## [208:30]
Thank you.
## [209:00]
Thank you.
## [209:30]
Thank you.
## [210:00]
Thank you.
## [210:30]
Thank you.
## [211:00]
Thank you.
## [211:30]
Thank you.
## [212:00]
Thank you.
## [212:30]
Thank you.
## [213:00]
Thank you.
## [213:30]
Thank you.
## [214:00]
Thank you.
## [214:30]
Thank you.
## [215:00]
Thank you.
## [215:30]
Thank you.
## [216:00]
Thank you.
## [216:30]
Thank you.
## [217:00]
Thank you.
## [217:30]
Thank you.
## [218:00]
Thank you.
## [218:30]
Thank you.
## [219:00]
Thank you.
## [219:30]
Thank you.
## [220:00]
Thank you.
## [220:30]
Thank you.
## [221:00]
Thank you.
## [221:30]
Thank you.
## [222:00]
Thank you.
## [222:30]
Thank you.
## [223:00]
Thank you.
## [223:30]
Thank you.
## [224:00]
Thank you.
## [224:30]
Thank you.
## [225:00]
Thank you.
## [225:30]
Thank you.
## [226:00]
Thank you.
## [226:30]
Thank you.
## [227:00]
Thank you.
## [227:30]
Thank you.
## [228:00]
Thank you.
## [228:30]
Thank you.
## [229:00]
Thank you.
## [229:30]
Thank you.
## [230:00]
Thank you.
## [230:30]
Thank you.
## [231:00]
Thank you.
## [231:30]
Thank you.
## [232:00]
Thank you.
## [232:30]
Thank you.
## [233:00]
Thank you.
## [233:30]
Thank you.
## [234:00]
Thank you.
## [234:30]
Thank you.
## [235:00]
Thank you.
## [235:30]
Thank you.
## [236:00]
Thank you.
## [236:30]
Thank you.
## [237:00]
Thank you.
## [237:30]
Thank you.
## [238:00]
Thank you.
## [238:30]
Thank you.
## [239:00]
Thank you.
## [239:30]
Thank you.
## [240:00]
Thank you.
## [240:30]
Thank you.
## [241:00]
Thank you.
## [241:30]
Thank you.
## [242:00]
Thank you.
## [242:30]
Thank you.
## [243:00]
Thank you.
## [243:30]
Thank you.
## [244:00]
Thank you.
## [244:30]
Thank you.
## [245:00]
Thank you.
## [245:30]
Thank you.
## [246:00]
Thank you.
## [246:30]
Thank you.
## [247:00]
Thank you.
## [247:30]
Thank you.
## [248:00]
Thank you.
## [248:30]
Thank you.
## [249:00]
Thank you.
## [249:30]
Thank you.
## [250:00]
Thank you.
## [250:30]
Thank you.
## [251:00]
Thank you.
## [251:30]
Thank you.
## [252:00]
Thank you.
## [252:30]
Thank you.
## [253:00]
Thank you.
## [253:30]
Thank you.
## [254:00]
Thank you.
## [254:30]
Thank you.
## [255:00]
Thank you.
## [255:30]
Thank you.
## [256:00]
Thank you.
## [256:30]
Thank you.
## [257:00]
Thank you.
## [257:30]
Thank you.
## [258:00]
Thank you.
## [258:30]
Thank you.
## [259:00]
Thank you.
## [259:30]
Thank you.
## [260:00]
Thank you.
## [260:30]
Thank you.
## [261:00]
Thank you.
## [261:30]
Thank you.
## [262:00]
Thank you.
## [262:30]
Thank you.
## [263:00]
Thank you.
## [263:30]
Thank you.
## [264:00]
Thank you.
## [264:30]
Thank you.
## [265:00]
Thank you.
## [265:30]
Thank you.
## [266:00]
Thank you.
## [266:30]
Thank you.
## [267:00]
Thank you.
## [267:30]
Thank you.
## [268:00]
Thank you.
## [268:30]
Thank you.
## [269:00]
Thank you.
## [269:30]
Thank you.
## [270:00]
Thank you.
## [270:30]
Thank you.
## [271:00]
Thank you.
## [271:30]
Thank you.
## [272:00]
Thank you.
## [272:30]
Thank you.
## [273:00]
Thank you.
## [273:30]
Thank you.
## [274:00]
Thank you.
## [274:30]
Thank you.
## [275:00]
Thank you.
## [275:30]
Thank you.
## [276:00]
Thank you.
## [276:30]
Thank you.
## [277:00]
Thank you.
## [277:30]
Thank you.
## [278:00]
Thank you.
## [278:30]
Thank you.
## [279:00]
Thank you.
## [279:30]
Thank you.
## [280:00]
Thank you.
## [280:30]
Thank you.
## [281:00]
Thank you.
## [281:30]
Thank you.
## [282:00]
Thank you.
## [282:30]
Thank you.
## [283:00]
Thank you.
## [283:30]
Thank you.
## [284:00]
Thank you.
## [284:30]
Thank you.
## [285:00]
Thank you.
## [285:30]
Thank you.
## [286:00]
Thank you.
## [286:30]
Thank you.
## [287:00]
Thank you.
## [287:30]
Thank you.
## [288:00]
Thank you.
## [288:30]
Thank you.
## [289:00]
Thank you.
## [289:30]
Thank you.
## [290:00]
Thank you.
## [290:30]
Thank you.
## [291:00]
Thank you.
## [291:30]
Thank you.
## [292:00]
Thank you.
## [292:30]
Thank you.
## [293:00]
Thank you.
## [293:30]
Thank you.
## [294:00]
Thank you.
## [294:30]
Thank you.
## [295:00]
Thank you.
## [295:30]
Thank you.
## [296:00]
Thank you.
## [296:30]
Thank you.
## [297:00]
Thank you.
## [297:30]
Thank you.
## [298:00]
Thank you.
## [298:30]
Thank you.
## [299:00]
Thank you.
## [299:30]
Thank you.
## [300:00]
Thank you.
## [300:30]
Thank you.
## [301:00]
Thank you.
## [301:30]
Thank you.
## [302:00]
Thank you.
## [302:30]
Thank you.
## [303:00]
Thank you.
## [303:30]
Thank you.
## [304:00]
Thank you.
## [304:30]
Thank you.
## [305:00]
Thank you.
## [305:30]
Thank you.
## [306:00]
Thank you.
## [306:30]
Thank you.
## [307:00]
Thank you.
## [307:30]
Thank you.
## [308:00]
Thank you.
## [308:30]
Thank you.
## [309:00]
Thank you.
## [309:30]
Thank you.
## [310:00]
Thank you.
## [310:30]
Thank you.
## [311:00]
Thank you.
## [311:30]
Thank you.
## [312:00]
Thank you.
## [312:30]
Thank you.
## [313:00]
Thank you.
## [313:30]
Thank you.
## [314:00]
Thank you.
## [314:30]
Thank you.
## [315:00]
Thank you.
## [315:30]
Thank you.
## [316:00]
Thank you.
## [316:30]
Thank you.
## [317:00]
Thank you.
## [317:30]
Thank you.
## [318:00]
Thank you.
## [318:30]
Thank you.
## [319:00]
Thank you.
## [319:30]
Thank you.
## [320:00]
Thank you.
## [320:30]
Thank you.
## [321:00]
Thank you.
## [321:30]
Thank you.
## [322:00]
Thank you.
## [322:30]
Thank you.
## [323:00]
Thank you.
## [323:30]
Thank you.
## [324:00]
Thank you.
## [324:30]
Thank you.
## [325:00]
Thank you.
## [325:30]
Thank you.
## [326:00]
Thank you.
## [326:30]
Thank you.
## [327:00]
Thank you.
## [327:30]
Thank you.
## [328:00]
Thank you.
## [328:30]
Thank you.
## [329:00]
Thank you.
## [329:30]
Thank you.
## [330:00]
Thank you.
## [330:30]
Thank you.
## [331:00]
Thank you.
## [331:30]
Thank you.
## [332:00]
Thank you.
## [332:30]
Thank you.
## [333:00]
Thank you.
## [333:30]
Thank you.
## [334:00]
Thank you.
## [334:30]
Thank you.
## [335:00]
Thank you.
## [335:30]
Thank you.
## [336:00]
Thank you.
