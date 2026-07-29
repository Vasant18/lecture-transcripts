# Week 22.1 - DSA | Pointers and Memory Management | 09/06/2026

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
Thank you.
## [01:30]
Thank you.
Yes.
Okay.
Nice.
So let me share my screen and we'll proceed.
Okay.
Can everyone see my screen as well?
Yep.
Wait.
Well, it's just a reminder once again.
Right?
So the upcoming Monday, we have a contest, right?
Reminder for the contest.
I hope everyone remembers.
What's labor is there.
We have four topics this time.
First one is bid manipulation.
Then we have recursion, backpacking, and we have sort, right?
## [02:00]
So we have these four topics coming in the upcoming contest on Monday.
So this is on Monday from 9:00 PM to 11:00 PM.
So everyone is already aware about this, that we have a contest.
The upcoming Monday, right?
Video is linked.
Okay.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
is it for everyone or is it fine now you say it's no lag for me okay
## [02:30]
that's good it is fine right okay great so okay so first thing that we have a contest upcoming
## [03:00]
monday so please note this time the contest will not be shifted right so please make sure you are
prepared for the upcoming contest on monday okay so the future topics now what are the future
topics that we will be learning we'll be learning about linkless we'll be learning about stack
queues trees and heaps graphs right all this
you
## [03:30]
will be required to master dsa now to understand many of these topics we will need one thing that
## [04:00]
is some knowledge upon memory management and pointers so today's class mostly will be focused
## [04:30]
around c++ so this bootcamp i know is already language agnostic but today's class is quietly
linked with c++ so if you are who if you are someone who codes in java python j so any other
language so the starting part may not be very relevant for you okay but if you want you can
sit and understand these concepts if don't if you if not you can just drop off and prepare
for the contest okay the starting half is like limited to c++ that part but the last part
the later of the class is let's say important for everyone that builds a very good intuition
on linked list okay just a second yes all right so is that clear to everyone are we good to
## [05:00]
go shall we start okay great so let's start with a very simple question so i'll move to code
reader and let's write some code maybe i'll own just too dark thing okay okay all right so let's
write a very simple code let's say we have a variable in x equal to 10 okay and i'll just
write this print statement c out x guys what will happen with this code what will happen if i just
run this so we will have one variable x equal to 10 and this x will get printed that's it nothing
## [05:30]
complex nothing fancy right we'll just get 10 in the output great but tell me one thing let's say i create a function f and pass this x in that function
okay okay and in that function f let's say in void this is void f i receive this x here and here i do x plus plus
now is any idea that what will be the output of this program will it be 11 because we have done plus
plus in the function or will it remain 10 only or will it throw compilation error because we have again
## [06:00]
used a variable with the same name so three options are so will this
will this give 11 in the output or 10 or this will give a compilation error because of
using the same variable name let's see how many of you already know this and what will happen with this
code yes this will remain 10 only perfect you guys are perfectly right this will remain 10 only
good so if i visualize this let's see what happens let's see what happens
okay so a variable x has been created in the main function okay we call f of x
## [06:30]
all right now you can see in the main function we have x and in f function we have x and they both
are different they both are independent right so if i do x plus plus this x will get incremented which
is in f and the main one main one will remain same once this function is completed this x this f x is
destroyed and we go back to the main function and this x remains as it is this x remains
this is clear to everyone very simple code nothing fancy okay so this variable remains same the value
## [07:00]
hasn't changed but guys what if what if we wanted what if we wanted that this x should get modified when
we come back what if we want that this x should get incremented in the main function
through this f function so is there any way using which we can make sure that this actually changes
is there any way yes okay abhishek is saying that we can make it global so making global is never a
good practice never make global variables especially in an interview or in a production
## [07:30]
based code in cp you can do but nowhere else yes abhishek says pass by reference perfect that is the
answer is so instead of writing int x if i just put one ampersand here if i just put one ampersand
here before x now let's see what happens now let's see what happens so see x is created as then in the main
function perfect now in this f function what is happening this x is somewhat pointing to the same
## [08:00]
memory same location right and it actually gets changes it actually gets changed when we come back
right so let's see what happens when we put ampersand here what happens when we put ampersand
here let's take some examples let's take some examples let's say in the main function
in the main function i create one variable int x equal to 10 okay then i create int y equal to x
let's see what happens when we write these two lines when we create int x equal to 10 so in a memory
a block this x is created this x is created right this x is created and the value 10 has been given
## [08:30]
to this okay now when x will get created it will get some address in the memory this box will have
some address in the memory let's say it has been created at address 150 this is the address of this
block i'll keep address at the bottom okay this is variable x created at address 150 any random
address you can write here okay and value 10 is kept it what happens when we do int y equal to x
again we do int y so a new variable will be created
## [09:00]
so this new variable be what this variable will be y it will be y let's say it has been created at a
different address let's say 200 it can be any random address just for example it's 200 and we put x here
what is x x is 10 so 10 is being copied here okay so guys if i do y plus plus if i do y plus plus
what happens this y changes this y becomes similar x still remains the same if i do x star equal to 10
what happens x gets multiplied with 10 this becomes 100 and y remains the same they're working
## [09:30]
independently as expected i hope everyone is able to understand this simple code yes
okay now let's see what happens what happens when we put ampersand here when we put ampersand here
let's take that example now instead of writing int y equal to x i will write int ampersand y equal to x
let's see what happens let's see what happens so i think the first step remains the same
so a variable x will be created in the memory this is a variable x variable x value 10 address give any
## [10:00]
random address let's give address as 100 okay then when we say int ampersand y equal to x it's very
important whenever you see this ampersand sign on the left side when you are creating a variable
with this code with this code no new actual integer will be created what happens is this y will now
be just another name here what we can say now this y y is an alias for x that means it is just
## [10:30]
another name for the same existing variable so what happens when you write this line you will say
int ampersand y equal to x now you can just write int x comma y what does this mean that both x and y
belong to the same memory location belongs to the same memory location so now when i do y plus plus
when i do y plus plus what happens y is what this is why it says right so y becomes 11 now you do x star
equal to 10 what is x x is this variable only you multiply 10 this becomes 110 yes now if you try to print
## [11:00]
and if you try to print x and y what they will come out to be they both will come out to be same
that is 110 is everyone getting this idea that what happens when you put this ampersand here what
happens when you put this ampersand here right so in this case we can say this x is a normal variable
this x is a normal variable
## [11:30]
that we have learned until now it is a normal integer variable whereas whereas this y is a special variable
this y is known as the reference variable this y is known as the reference
all right does this part make sense to everyone that what is different when we write ampersand here what
## [12:00]
is different when we write ampersand here no no that is not valid i will come to that
but till now what we have discussed does that make sense to everyone
can everyone understand the difference between these these two quotes the first quote and the second quote
yes cool great so now cool that is good this is a reference variable concept now where we can use this
reference variable concept where it is useful where this can be useful any ideas guys like what is the
## [12:30]
main use of this reference variable where will you use it i've used it before
yes for pass by reference for memory management okay passing vectors yes perfect so while you were doing
while you were solving the recursion and backtracking problems so before going to that i'll take one
small example let's take one more example you can just ask us that what is the final output of some
code then i'll take that example of vectors
## [13:00]
can you guys solve this one that what will be the output for this code
all zeros yes this will be all zeros right perfect so what happens at every step here
one variable x will get created in the memory yes variable x let's address at 100 value 10 is stored in this
value 10 is total great then you create a reference variable y for x so now x and y both are one in the same thing
## [13:30]
same memory location for both of them then z z is again a reference variable for y so y is this
this is again an alias for this existing variable y now you can see all of them point to the same
memory location you do x plus plus this changes this becomes 11 you do y plus plus this becomes 12
then you make z equal to 0 so this becomes 0 now all of them are the same variable only so all of them
will give you 0 all of them will give you 0 so that means a single variable can have a single memory
## [14:00]
location can have multiple aliases multiple aliases right okay now talking about that vector example
talking about that vector example right so let's take one example
let's say i create a vector here
vector int a it has let's say values one two three then i write vector int b equal to a i copy this
## [14:30]
i do b of zero plus plus and then i print c out a of zero
now what happens here what this code will give you will this give you the output as so a of zero is one
will this give you two or will this give you one let's write this
one or two this time it is a vector it is not a primitive it is a vector
## [15:00]
san says two if it's arid's reference all right let's see guys what happens what happens let's see
so on the first line on the first line you create a vector like this one two three so what happens
a vector will get created of size three
so this will store one this will store two this will store three right okay so let's say this one
is stored at address hundred
how many of us are aware that an array or vector the data is always stored at contiguous memory
## [15:30]
locations are you aware of that that this array or vector is always created elements are stored in
continuous fashion right you must have heard of this statement so if this first integer is at address
100 where this next guy will be if it is continuous will this be at 101 will this be at 101 no this
will not be at 101 this will be at 104 and this will be at 108 but why you said it is continuous
then why here we have 104 and not 101 because you must have heard of this that integer is of
## [16:00]
four bytes integer is of four bytes if you dive deeper if you look at the let's say the deeper picture
you will say that this integer is like quite big like this four bytes so it will store basically
one zero zero one zero one one zero two one zero three so this it is quite big and it will store
this part so every integer is of four bytes that's why the first place will store will be stored at one zero zero one zero one zero one zero three all of these places will be used by the first one then the next guy will start from one zero four
## [16:30]
one zero four then next guy will start from one zero eight so we only write the starting addresses not the ending addresses i hope this makes sense to everyone
108 109 110 so next one will be starting at 11 and so on yes is that clear to everyone that int takes four bytes so this is how this will perform
okay now what happens this is basically this is basically a this is basically a all right this is basically a okay now when we write b equal to a guys have we used any ampersand here can you see any ampersand here no you cannot see any ampersand here so what will happen a new variable will be created
## [17:00]
a new b will be created a new b will be created here which will copy all the array elements of a but they will be new variables so this will be created everything different it takes to 200 so 200
## [17:30]
204 and 203 is this clear to everyone this part because you haven't put any reference variable here that's why we get a new vector we get a new vector now if i do b of 0 plus plus that means this is b this is b of 0 plus plus this becomes 2 and a of 0
a of 0 or the array remains exactly the same a of 0 will give you one in the operator one in the operator is this clear to everyone
yes i mean python things behave little differently okay so what i'm planning is so i'll cover this thing mostly in c plus plus because c plus will give you the best clarity that how everything is being done in the memory okay for js python and java i'll give you docs which you can relate with to understand the next concepts okay so until you have put a reference here put an ampersand here right this will create a new location this will create a new location okay now let's
## [18:00]
let's say we are writing a recursive code okay let's be writing a normal recursive code to print a vector let's
say create a vector here like this vector n a 1 2 3 4 5 okay i'll call a function f pass this vector and also
## [18:30]
pass let's say the size of this it is currently of size 5 and in this f function i receive a vector here
and this size n here i will not put ampersand here this was like my muscle memory okay so what i'll say print a of n minus on the last element and after printing this call f of a n minus 1 and stop when n becomes 0 can everyone understand this code that what this code will do what this code will print will this code print the array elements or vector elements in the reverse order or the actual order what we will get here in the output
## [19:00]
abhishek i'll come to that as well just wait for some time i'll come to iris as well yes so this will give you
five four three two five four three two one that is in the reverse order okay now let's visualize what will happen at every step what will happen at every step
what will happen at every step
so okay you create a vector in the main function i can we see this properly i don't think so okay so you can see
## [19:30]
we have in the main function it says we have a object of vector in type okay it is an object of vector in type
all right it is not showing properly but let's see what will happen at every step
we print five we call f of a of n minus one okay
first tell me one thing when you reach when the recursion reaches at zero at zero how many vectors you will have in the memory will there be only one single vector that is one two three four five or you will have multiple
copies of that vector will there be only one single copy or multiple copies multiple copies right because you are passing this vector with reference so you are passing this vector with value so can we set every recursive call at every recursive call a new vector will get created a new vector will get created at every recursive call yes i'll just take a snapshot of this
## [20:00]
right so in the main function if the vector created was something like this
## [20:30]
one two three four five this is the vector created let's have address like 100
one zero four one zero eight one one two and one one six right okay as soon as we make
the first call in the f function one more vector will be created at some different address let's say
two hundred two zero four two zero eight two one two two one six right you print the last element again call f of a minus one so once again guys one more copy will get created at address
## [21:00]
at address let's say three hundred three zero four three zero eight and so on
is everyone getting this idea and this will keep on happening this will keep on
yes
so because of this small typo this small missing ampersand the space complexity will go up the space complexity
## [21:30]
would increase drastically because we are passing vectors by values we are passing vectors normally so this will increase the space complexity drastically
yes because what can be a better way what can be a better way to solve this problem
do we need multiple copies of the same array or one array was just enough to traverse on it
what do you think was one single copy good enough
yes one was enough right why do we need so many vectors why do we need so many vectors
why do we need so many vectors who is how to fix this thing how to fix this thing just put
## [22:00]
just put an ampersand just put an ampersand that's it let's see what will happen now
can you see they all are now somewhat pointing to the same a that is the main function
right this time no new copies have been created all of them are referring to the same a that was created
so fix is so the fix is fix is pass vectors by reference pass vectors by reference is this clear to everyone
## [22:30]
is everyone clear with this concept naresh i will come to array i will come to array i will come to array
trust me trust the flow i am going with the flow i will come to array as well
otherwise we will get confused okay just have some patience all clear till this point
that if we don't put reference new copies will get created new copies will get created
okay now let's discuss let's discuss what will happen if we would have done the same thing with strings
what will happen if we would have done the same thing with strings
## [23:00]
let's say create one string here string s let's say equal to okay let's say create one more string here
t equal to s etc okay let's say i change let's say do t of 0 equal to a i have made this change t of 0 equal to a
now the question is when i print when i print s of 0 guys what this will print what this s of 0 will print
will this print d or will this print a correct this will print d because of the same concept we haven't used any reference variable here so this will create two different copies so first time what will happen this will create a string for us string is nothing like just an array only something like character array
## [23:30]
one two two three four and five okay so this will be d
## [24:00]
one two two three one three one two one three one zero four yes this will be one zero one one two one zero three one zero four yes this will be one zero one why because character takes one bite
## [24:30]
well i just confirm this character how many bytes is it one or two
so in c plus plus this takes one bite perfect in java c sharp it takes two bites talking about c and c plus plus this takes one bite okay if it takes one bite so one zero zero zero one zero one zero two one zero three and one zero four
Okay, cool. Now, when you write t equal to s, this will create a new string altogether. At 200, 201, 202, 203, 20. Okay, great. Now, when you change this t of 0 equal to s, so this thing becomes a, the original thing remains the same. Alright? Okay. This will, like, be two different strings. I hope that makes sense to everyone. If we wanted to make one single string only, what we could have done?
## [25:00]
We have just written a reference here. We have just written a reference here. So, with this, you will create only one string. They are both. s and t, both are one and the same thing here.
Now, when you change this t of 0, both of them will be changed. Both of them will get updated. Right? I hope everyone is able to understand the difference between these two.
## [25:30]
So, that means now, whenever you are playing with recursion, you are doing backtracking, right? And in your function parameter, you are having a string or you are having a vector.
If you are having string or vector, please ensure you pass them by reference.
Pass them by reference. Otherwise, you will unnecessarily keep on creating multiple copies of the same thing that may lead to either TLE or MLE or some runtime error.
Okay?
## [26:00]
Because it will take a lot of time to create so many copies of the same thing. So, it can lead to TLE.
It can lead to memory limit executed as well. Or it can give you runtime error that is same as this memory limit. Same cause.
That space is not available, it is runtime error or memory limit executed.
Does this part also make sense to everyone?
I am going a bit slow so that we can understand everything properly.
So, this was the concept of reference variables, reference variables, some important points to keep in mind, some important points to keep in mind when working with reference variables.
## [26:30]
Let's tell me one thing. Let's say I create int ampersand X.
Now, what do you understand through this code?
What do you understand from this code?
Does this code make any sense?
So, we know that one reference variable X should be created, right?
But the question here is, reference variable X has to be created, right?
But the question is, to which memory location it will refer to?
## [27:00]
Like earlier we have seen, let's say we have some existing variable.
Let's say we have this A equal to 10 and I create one reference variable that refers to this A.
This is completely fine.
But I just create here, int ampersand X.
It is right now not referring to any existing variable.
So, the question is, will this code even compile?
What do you think?
Will this code even compile?
## [27:30]
The answer is no.
This will not compile.
This will give you a compilation version.
Are you guys getting this point?
Because when we create reference variables, when we create reference variables, it is compulsory
to assign them to an existing variable.
Is that clear to everyone?
This first one is correct version that you say, this reference variable B will refer to A.
## [28:00]
So, this reference variable can only refer to some existing variable only.
If you do not put anything here, this will not compile.
This code will not compile.
Okay, let's try to run this.
Maybe let's try to run this on code shift.
That will show us the proper error as well.
So, this says, error, X declared as a reference but not initialized.
It has been declared.
It has been declared.
So, this code will not compile.
This code will not compile.
## [28:30]
Any doubts at this point regarding this part?
What is great to everyone?
That when you create a reference variable, make sure it is assigned to an existing variable.
Otherwise, it won't make any sense.
It won't make any sense.
Great.
There is one more thing.
One more thing.
So, I'll just take a snapshot of this and put in the notes.
So, that you can again refer whenever needed.
Okay.
Now, let's look at the next thing.
## [29:00]
Next thing is, let's say we had two variables.
int A equal to 10, int C equal to 20.
Okay.
So, till now, what will happen?
From the first line, one variable A will get created.
Value 10, address 100.
Then, second line, C will get created.
Value 20, address, let's say 200.
Then, a reference variable B is created.
That refers to A.
So, we'll just put comma here B.
Both of them refer to the same memory loop system.
All right.
Now, guys, think upon this.
Can I, in future, can I ever do ampersand B equal to C?
## [29:30]
Let's say I want, here, abhi kya ho raha hai?
Ki yeh B or A same hai.
Kiya, aisa kata future mein ki B or C same ho jai?
Ki hum, isko yahan se atakar yahan kar saka hai.
Is this possible?
What do you think?
Is this thing possible?
The answer is no.
The answer is no.
Once a reference variable is created, or once it is binded with this A.
## [30:00]
So, once a reference variable is created, and assigned an existing memory location,
in future, it is not possible to assign it to some other memory location.
Is this clear to everyone?
I could have done B equal to C.
That means copy the value of C into this B.
That is perfectly fine.
But I cannot do that B.
Currently, you are binded with A.
## [30:30]
Now, do one thing.
Do not bind yourself with A.
Bind yourself with C.
That is not possible.
Once you have binded two variables,
they will always be binded together until the process ends.
Until the process ends.
So, please keep these points in mind.
Some small points, but yeah.
You should have clarity on this.
But once you create a reference variable,
you cannot do these things with that.
Any doubts up to this point regarding this reference variable?
## [31:00]
Yes, the reference binding is constant.
So, we should think of it as a new data type.
No.
You should not think of it as a new data type.
What you should think is,
we are saying to run this code.
Okay, we can run this code.
So, it gives some error there.
L value required as left operand of assignment.
Ampercent be equal to C.
It is not possible.
It is not possible.
So, Abhinav asked that.
Why though?
Why we cannot change the binding?
## [31:30]
So, tell me, Abhinav, one thing.
Let's say you create one variable A here.
With value 10, address 100.
Okay.
Now, is there any way in the same main function
that I say,
A, do not refer to this.
Do what?
Make some new variable 20 and go there.
That's not possible.
That's not possible, right?
This A will stay forever
till this function is there.
So, once you have made this binding,
this will be there till the end of the process.
This is for the reference variables.
This is for the reference variables.
## [32:00]
Abhishek, don't think this as a new data type.
What you can think is,
here, whenever we keep,
whenever we put an ampersand,
whenever we put an ampersand,
right,
nothing major happens.
It just says,
here,
this point of time pe,
do not create any new variable.
Aap koi nai variable,
create mat karo,
joh existing x hai na,
uskai bas ek or naam a jae ga,
that is y.
So, y is just one more name
given to this x.
That's it.
It is not a new data type.
If I ask you,
is y ka type kya hai?
Ye y bhi e integer hai.
If I ask you,
what is the type?
## [32:30]
Type of x,
it is integer.
Type of y,
it is still an integer only.
That what is being stored in y?
An integer.
What is being stored in x?
An integer.
So, once you have written this line,
they both now will work
in a similar fashion.
They both will work
in a similar fashion.
Nothing fancy.
It will just help us
avoid to create
multiple copies of the
same thing,
of the same memory location.
Then I shall come to linkless,
I will come to linkless,
I will come to linkless.
Do not take multiple jumps.
## [33:00]
Are ampersand a and a same?
Good question.
Very good question.
So, guys,
any doubts till this point?
Anything you want to ask,
specific to what we have discussed till now?
We have discussed about
the reference variable.
We have discussed about
the reference variable.
So, if someone asks you that
what is the reference variable,
you can say it is nothing,
but it is just an
alias
for an existing variable.
It helps us avoid,
it has to prevent
creating
multiple copies
## [33:30]
of the same.
okay,
quick recap if possible.
If reference variable also
similar type,
then why it is
not stored as
separate copy
example for
in taking another forward?
So,
that is the purpose, right?
That's how reference variable works.
The purpose was that
we could have done this.
We could have done this normally
if I write normal integer.
But if we want here
## [34:00]
a multiple,
a 9 copy create now,
let's say when we were
passing in a function column,
let's say when we did
the first example,
let's say I did this,
int x as 10,
I called x,
came back printed x,
and I did x plus plus plus here.
So,
what happens here?
When I come back,
x remains 10 only
because this x
and this x
are different.
What if I wanted
that this should have
got modified?
Then I should pass
this thing by reference.
If I put ampersand here,
now this x
and this x
will be exactly the same.
## [34:30]
It is just another name
for this same variable
in the main function.
Now they will change.
Now they will change.
So,
I think you must have used
the swap function,
right?
Let's say I create
two variables here.
I'll put this also.
I'll put it at the end.
So,
let's say create
a equal to 10
and b as 20.
I call a swap function
a and b.
Once I come back,
I print the value
of a and b again.
Now in the swap function,
I receive two things
a and b.
Do we already know
how to swap two integers?
Yes.
We can just make a temp variable.
## [35:00]
Temp equal to a,
a equal to b,
b equal to 10.
Right?
Now guys,
tell me one thing.
When we come back,
will these values
actually get swapped
in the main function
or will it still print
10 and 20?
What will happen here?
No nourished,
ampersand,
okay,
just wait.
It will be same,
right?
I'll ignore these
kind of questions for now.
So swap will not happen.
But if we want,
so let's see what will happen
here.
Just quickly see what will happen.
Different in both of them.
## [35:30]
So swap has happened
but only in the
swap function.
not in the actual main function.
Yes,
if we want,
main may be actually swap
what we should do.
Should we change anything here?
Should we change anything
at line 15?
No,
nothing here.
Just receive these values
by reference.
Just receive these values
by reference.
That's it.
So that new copy
is not created
and we're using
the existing a and b variables.
You can see
it uses existing variables
and the swap happens
actually in the
main function variables
that we want.
So in these circumstances,
## [36:00]
reference can be useful.
It can be useful
when you want
to actually modify the stuff
or you want to prevent
creating multiple copies
of the same stuff.
In that case also
reference are useful.
Reference are useful.
Alright.
I hope this reference part
makes sense to everyone.
It's not very difficult.
It's super simple, right?
Basically,
the crux is
when you,
as soon as you put
an ampersand here,
you put an ampersand here,
no new copy will be created.
It will use this
existing variable.
Use the
existing variable.
So in this case,
## [36:30]
it will remain 10, 20.
If I pass this by reference,
this will give us 20, 10.
All good till this point.
All good.
So to prevent multiple copies
and
use the
same
location.
## [37:00]
Now guys,
what I've said is,
I've just said that
whenever we create
a variable
through reference,
whenever we write this
int ampersand
b equal to a,
no new variable is created
using the existing thing only.
So,
just one more name
is given to the
existing variable.
That is this y.
It is an alias
to an existing variable,
for an existing variable.
Okay.
How we can verify this
in our code?
So,
technically,
x,
address of x,
## [37:30]
address of y,
and address of z
should be same for all of them.
What is the reference variable?
Address should be same for all of them.
If we create value normally,
if we create this variable normally,
then they both would have
different addresses.
So,
is there any way?
Now the question is,
is there any way
through which we can
print
the address
of some variable?
Is there any way
using which we can print
the address of some variable?
Yes,
there is a way.
Let's say,
in the main function,
you have one integer
## [38:00]
x equal to 10.
If you do cout x,
what this will print for you?
What this will print?
Yes,
this will print
10 as expected.
What will happen at this step?
A variable x will be created.
x is here,
10 is here,
address 100.
If I do cout x,
this will print us
the value 10 for us.
If you want to print this 100,
the address of this variable x,
to do that,
the syntax is,
you say,
cout
ampersand x.
Now what is ampersand x here?
Here ampersand means,
## [38:30]
here ampersand means,
the address of operator.
Ampersand means,
it is the address of operator.
So we say,
cout address of x.
cout address of x.
Is this clear to everyone?
That when we use this
ampersand with cout,
it prints the address of
the variable that we put in.
Address of the variable
that we put in.
Let's see in the code as well.
Let's see in the code as well.
What do we get here?
## [39:00]
Let's see in the code as well.
Let's see in the code as well.
Let's see in the code as well.
Let's see in the code as well.
Let's see in the code as well.
Let's see in the code as well.
Let's see in the code as well.
Let's see in the code as well.
Let's see in the code as well.
Let's see in the code as well.
Let's see in the code as well.
Let's see in the code as well.
## [39:30]
Let's see in the code as well.
Let's see in the code as well.
Let's see in the code as well.
Let's see in the code as well.
Let's see in the code as well.
Let's see in the code as well.
## [40:00]
Let's see in the code as well.
int a or int x equal to 10, I say cout x.
So this will print 10.
If I do cout ampersand x, this will print the address of x.
In this case, we assume the address is what?
It is 100.
So this should print 100.
This should print 100.
Let's run this code.
Let's see what do we get from this code.
Okay.
Now this gives us some gibberish number.
What is this?
Why do we have this f and d in the address?
Address should be an integer, right?
## [40:30]
Why is this a random string?
What is this thing?
Yes guys, perfect.
Perfect.
As you guys think this is a hexadecimal number.
So whenever you see anything that starts with 0x.
That means this thing is an hexadecimal number.
This is an hexadecimal number.
Let's verify this.
So this will be an integer only.
Let's just convert.
I will just copy this.
I will write hexadecimal to decimal converter.
I will put the value here, converter.
So this value translates to this value in decimal.
Do we understand what is hexadecimal?
Do we understand what is hexadecimal?
What is decimal?
What is decimal?
So this number is this integer in decimal.
So hexadecimal means base 16.
Do we understand what is hexadecimal?
What is decimal?
So this number is this integer in decimal.
So hexadecimal means base 16.
Decimal means base 16.
Decimal means base 16.
So this is a hexadecimal number.
Let's verify this.
So this will be an integer only.
Let's just convert.
I will just copy this.
I will write hexadecimal to decimal converter.
I will put the value here, converter.
So this value translates to this value in decimal.
Do we understand what is hexadecimal?
What is decimal?
So this number is this integer in decimal.
## [41:00]
So hexadecimal means base 16.
Decimal means base 10.
We have already done binary numbers, right?
Binary numbers.
Binary numbers means base 2.
Base 2.
This is our number system.
If you are curious, you can learn about this.
Like just remember it is hexadecimal, right?
I think you must have learned this if you are doing computer science.
## [41:30]
You must have learned this concept.
Okay.
So addresses are always printed by default in hexadecimal.
That's great.
That's great.
Next thing.
Let's say I create one more variable here.
Int y equal to 10.
Okay.
Let's say I print y.
I do end l.
Then I do c out y end l.
So this y should print 10 for sure.
Or let's do y equal to x like this.
Base any idea what this ampersand y will print.
It will print the address of this variable y.
Is it possible to predict that what will be the address of this y?
Is it possible to predict what do you think?
Or will this be assigned randomly?
Randomly.
Randomly.
This will be assigned randomly.
It is not possible to predict what will be the address of this y.
But I can surely say one thing.
## [42:00]
I can surely say one thing.
I can surely say one thing.
that this will be different.
that this will be different from the variable y.
It will be different from the variable y.
The variable y.
Is it possible to predict what will be the address of this y?
Is it possible to predict what do you think?
Or will this be assigned randomly?
Randomly.
Right.
This will be assigned randomly.
Not.
It is not possible to predict what will be the address of this y.
But I can surely say one thing.
I can surely say one thing.
That this will be different from the address of x.
Does everyone agree to this?
That whatever we get here, it will surely be different than this value.
This address.
Because there are two different values.
It will be different from the address of this y.
That whatever we get here.
It will surely be different than this value.
This address.
Because there are two different values.
## [42:30]
This will be different from the address of x.
Does everyone agree to this?
That whatever we get here.
It will surely be different than this value.
This address.
Because there are two different value locations.
So you can see.
There are two different numbers.
There are two different numbers.
For bb8.
For bbc.
Two different numbers.
Right.
Two different numbers.
I take a snapshot for this as well.
Okay.
So you can see.
There are two different numbers.
There are two different numbers.
For bb8.
For bbc.
Two different numbers.
Right.
Two different numbers.
## [43:00]
I take a snapshot for this as well.
But guys.
Now tell me one thing.
If instead of making a normal.
A new variable.
If I put a reference variable.
I create a reference variable here.
I do int ampersand y equal to x.
Now what does this line mean?
This will create a reference variable.
One more name.
For an existing variable x.
So this time.
Is it possible to predict that.
What will be the address of y?
Yes or no?
Yes.
Correct.
So this time.
Is it possible to predict.
What will be the address of y?
Yes or no?
Yes.
Correct.
So this will be.
Exactly.
Same as the address of.
Same as the address of.
Let's verify as well.
## [43:30]
Let's verify as well.
Yes.
In A1c.
We got the same addresses for both of them.
Same addresses for both of them.
Clear to everyone.
Is this address of operator.
Clear to everyone.
Is this address of operator.
Clear to everyone.
Super simple.
Just put ampersand.
And then give the variable name.
It will give you the address of that variable.
It will give you the address of that variable.
It will give you the address of that variable.
Okay.
So some things.
Which I feel.
You might find confusing.
Is.
Ki yar.
Is code me.
Aap dekho to.
Aap yaha par bhi.
Dekho to.
Aap yaha par bhi.
Dekho to.
Yaha bhi.
Aap ampersand use kar raho.
Yaha par bhi.
## [44:00]
Yaha par bhi.
Ampersand use kar raho.
Yaha par bhi.
Ampersand use kar raho.
Yaha par bhi.
Ampersand use kar raho.
Yaha par bhi.
Ampersand use kar raho.
Yaha par bhi.
Ampersand use kar raho.
Yaha par bhi.
Ampersand use kar raho.
But.
They are using some different context.
Line 9.
Pe use.
Different.
Line.
Level.
Different.
Can we understand difference.
What is different between these two ampersands.
We are using that ampersand with c out.
So this prints the address of this variable x.
Right.
It prints the address of variable x.
While we are creating a variable.
While we are creating a variable.
If we put ampersand there.
## [44:30]
That means it is a reference variable.
Right.
So I will write here.
You might get confused because of this.
Because you can see this ampersand at multiple places.
Ampersand.
So first use case is.
For reference variables.
So let's say you do int a equal to 10.
And then you want to create a reference variable for this.
You will do int ampersand b equal to a.
So both of them now will be pointing to the.
Both will be the same thing.
Right.
Okay.
Second use case.
Second use case.
Is as the address of operator.
Okay.
So we can see this ampersand at multiple places.
Right.
Ampersand.
So first use case is.
For reference variables.
So let's say you do int a equal to 10.
And then you want to create a reference variable for this.
You will do int ampersand b equal to a.
So both of them now will be pointing to the.
Both will be the same thing.
Right.
Okay.
Okay.
Second use case.
Is as the.
## [45:00]
Address of operator.
Let's say you do this stuff.
And you do see out ampersand a.
Is this clear to the variable.
So this same ampersand can be used in multiple different meanings.
So let's say you do int a equal to 10.
So let's say you do int a equal to 10.
And then you want to create a reference variable for this.
You will do int ampersand b equal to a.
So both of them now will be pointing to the.
Both will be the same thing.
Right.
Okay.
Second use case.
Is as the address of operator.
Let's say you do this stuff.
And you do see out ampersand a.
Is this clear to variable.
So this same ampersand can be used in multiple different meanings.
Multiple different context.
Yes.
Okay.
Now.
Can you use.
## [45:30]
Have you seen the use case of this ampersand of it anywhere else as well.
Have you used this ampersand anywhere else as well.
Before this.
Yes.
Correct.
Bitwise.
Yes.
So single ampersand guys.
Is also used as the bitwise and.
Okay.
So you can have two variables.
Int a as 10.
Int b as 20.
You do see out.
A and b.
Right.
Now you can see.
One same thing.
## [46:00]
Same ampersand is used in so many different places.
And all of them have different meanings.
So point is.
When it is being used.
While creation of anything.
It is a reference variable.
If it is used.
Only one with only.
With one single variable.
And not anything is being created.
Let me not declaring anything.
Int.
Float.
Float.
Anything.
and not anything is being created, not declaring anything, int, floor, cat, float, anything.
So it is like the address of operator. If this ampersand is used between two numbers, two numbers,
it will perform as bitwise. It will perform as bitwise. Any doubts with respect to this?
## [46:30]
Yes, Abhinav. Split personality disorder.
All good. We can move forward. We can learn more stuff as well.
## [47:00]
Now we've discussed about that how we can print addresses also for some existing variables,
for some existing variables. So before we move forward, let's take a small break for five minutes.
Until then, if you want to just quickly revise whatever you have learned till now.
I'll share the notes and then we can proceed further in the next five minutes.
These are the notes.
So just a small break so that you will come fresh for the next concepts. So break,
small break till 9.45.
## [47:30]
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
## [48:00]
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
## [48:30]
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next six minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
## [49:00]
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
## [49:30]
See you guys in the next six minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
## [50:00]
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next five minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
## [50:30]
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
## [51:00]
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
## [51:30]
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
## [52:00]
See you guys in the next six minutes.
Okay.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
## [52:30]
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
## [53:00]
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
## [53:30]
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
## [54:00]
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
## [54:30]
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
## [55:00]
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
## [55:30]
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
## [56:00]
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
## [56:30]
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
## [57:00]
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
## [57:30]
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
## [58:00]
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
## [58:30]
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
## [59:00]
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
See you guys in the next six minutes.
Okay.
Now that's great.
That's it.
Now we have discussed that.
If let's say we want to print the array elements.
## [59:30]
One, two, three, four, five.
Okay.
We can write a loop for that.
Has anyone tried printing this.
Let's say if I just see out a.
Guys what this a will print for us.
Any idea.
Will this print the array for us.
One, two, three, four, five.
Okay.
Or this will give some address.
Yes.
Perfect.
This will give you the address of the first element of the i.
That is the element at the zeroth index.
## [60:00]
Let's verify also.
If we want to verify what will be the address of the first guy.
That will be a of zero.
Address of this guy.
The next one.
Two, three, and four.
I'm saying this line seven and line nine will be giving the same output.
Isn't it?
So can we conclude that if we print the name of the array.
It will give us the base address of the array.
Base address is same as saying it gives us the address of the zeroth index or the address of the first element of the array.
## [60:30]
Present at zeroth index.
Is this clear to everyone?
Just be careful of this.
When you print the array name.
It will give you the address.
Or the base address of the array.
Or the address of the very first element of the array.
Looks good.
Let's take a snapshot for this as well.
## [61:00]
Okay.
So till now we have discussed.
Let's say we have a variable.
We have a variable.
With us.
Let's say we have a variable with us.
I will move it.
Okay.
So if we have a variable.
And we want its address.
## [61:30]
If we have a variable.
And we want its address.
How we can get its address?
What was the idea?
How we can get the address of any variable?
Perfect.
We can just use the ampersand operator.
We can just use the ampersand operator.
We can just use the ampersand that is.
The address of operator.
Okay.
Guys.
What if we have some address with us.
What if we have some address with us.
And we want the variable back.
What I am saying is.
Let's say we have a variable x.
Okay.
Value is 10.
Address is 100.
If I say.
## [62:00]
That we want to print.
We want the variable back.
What I am saying is.
Let's say we have a variable x.
Okay.
Value is 10.
Address is 100.
If I say.
That we want to print.
The value.
Or let's say.
We have this x with us.
And we want to print.
This address.
100.
We can just do.
See out.
Ampersand x.
This will give us the 10.
So this will give us 100.
The address that we wanted.
Guys.
If let's say.
I have 100 somewhere with me.
If we have 100 somewhere with us.
Can we reach.
## [62:30]
This value 10.
Can we print.
This value 10.
Using this address.
Can we print.
10.
Using.
The address.
Of.
That is 100.
So yes.
We can do that.
For that guys.
We have a.
D.
Referencing operator.
For that we have a.
D.
Referencing operator.
To just put a star.
And give it.
An address.
It will give you the value.
## [63:00]
In return.
This is the idea.
To give some address to this.
And it will give you the value back.
It will give you the value back.
Is that clear to everyone.
Let's say.
If I do.
Star.
100.
Star means basically.
I want the value at.
100.
What is the value at.
Address 100.
The value at.
Address 100.
Is 10.
Value at.
Address 100.
Is 10.
So.
If we want to access.
This 10.
Using the address.
D.
## [63:30]
Referencing operator.
Just put a star.
Give address.
We say.
We want the value at.
This is set as value at.
100.
That is 10.
Alright.
Cheeky.
Now.
Let's say.
We have.
Some.
Addresses with us.
Right.
Now I will tell you guys.
I will tell you a formula.
I will tell you a formula.
The formula is.
For any array a.
A of i.
Can be written as.
Star.
A plus a.
We can write.
A of i as.
Star.
A plus i.
Now.
## [64:00]
What does this formula.
Says.
What does this formula.
Says.
That.
We want.
A of i.
We want the.
Ith.
Index value of a.
That is same as.
Value at.
A plus i.
Let's decode this.
Let's decode this.
What it says.
This star here is what.
Star here is.
Is the value at.
Or the.
Referencing operator.
Value at.
So this thing.
Must be an address.
This thing.
Must be an address.
What is a.
What is this a here.
A is the.
Base.
## [64:30]
Address of the array.
Let's say 100.
If the array starts from there.
Two.
Three.
Four.
Nine.
Five.
So.
One.
Two.
Three.
Four.
Nine.
Five.
So.
One.
Two.
Three.
Four.
Six.
Six.
So.
Let's call this a.
Okay.
Guys.
If this is 100.
Next one will be 104 and so on.
Right.
So.
What does a mean here.
A means 100.
## [65:00]
Right.
An address.
Plus i.
Let's say I write.
A of zero.
What is a of zero.
A of zero is same as saying.
Star at.
A plus zero.
A plus zero is same as.
Zero only.
Sorry.
A plus zero is same as A only.
So.
We want the value at a.
What is a?
A is the base address of the array.
That is 100.
So.
What is the value at 100?
That is.
That is one.
This gives us one.
This is how it is calculated under the hood.
Right.
Okay.
Now.
If we want to find it's A of one.
That will be star.
A plus one.
## [65:30]
Because of this formula.
Okay.
Guys.
What is A now?
What is A?
A is 100.
A is 100.
And we are doing plus one to that.
Okay.
So.
A is 100.
In this case.
And we are doing plus one.
So.
This would be equal to one zero one.
No.
Should be one zero one.
But that's not the case.
That's not the case.
Why?
Because.
Because.
This 100 is not a normal value.
It is not just another value.
It is.
## [66:00]
An address.
It is an address.
Right.
It is an address.
If this thing is an address.
And we add.
Let's say plus one to that.
It means.
From 100.
Go to the next location.
Go to the one next location of this 100.
So.
Wherever it ends.
Go to the next place.
So.
One zero one.
One zero zero plus one.
Would be same as.
Saying.
Go to one zero four.
Go to one zero four.
That's how the addition works with addresses.
That's how addition works with addresses.
If guys.
If it was.
Let's say.
A plus two.
## [66:30]
It would have taken us to one zero eight.
Go.
Two steps ahead.
Go two steps ahead.
That is the idea.
That is the idea.
Is everyone getting this point?
Is everyone understanding this formula?
That how.
This A of I.
Is working internally.
Under the hood.
Yes or no?
Okay.
So.
Just remember this formula.
That we have.
A of I.
That A of I.
Can be written as.
Star A plus I.
Right.
So.
I will verify this as well.
So.
Let's say.
I write a loop.
## [67:00]
For int.
I equal to zero.
I less than five.
I plus plus.
Due to C out A of I.
What I am saying is.
A of I.
Is same as saying.
Star A plus I.
The value at this address.
So.
Even if I write.
Star A plus I.
Instead of A of I.
This should give us.
The same result.
This should give us.
The same result.
Yes.
Looks good.
Looks good.
Right.
Now.
Because this is.
Addition.
Can the same thing.
Be written as.
Star I plus A.
Yes or no?
Because addition is cumulative.
## [67:30]
We can write this thing.
That means.
This same thing.
Can be written as.
I of A as well.
So.
Till that you are using.
A of I.
That is like.
A of I.
That is like.
A good approach.
But.
You may find.
But you will not find somewhere.
But yeah.
This will also work.
If you write.
I of A.
This thing will also work.
See.
This will also work.
Now.
Why is this working.
Because.
Under the hood.
Formula is same for both of them.
And will give you the.
Same answer.
Yes.
## [68:00]
Abhinav.
Hearing the other side.
We like.
Is everyone getting this point.
So.
Can you simply see.
If you just have.
Now.
That was the.
Intention behind.
Storing the base address.
Into this A.
That if you have.
The address.
Hundred with you.
You can reach.
Any element of the array.
In constant time.
Can I say.
You can reach.
You can access.
Any element of the array.
In constant time.
Because.
That's how things works.
Under the hood.
Because data is.
Continuous.
## [68:30]
Because data is.
Continuous.
So.
Any doubts.
Till this point.
Any doubts.
With the array part.
Everything looks good.
Yes.
Abhishek.
So.
Plus i means.
That if it is an address.
It will go that many steps ahead.
It will go that many steps ahead.
Depending on the.
Depending on the.
Depending on the.
Type.
Alright.
Everything good.
## [69:00]
Now.
Let's discuss.
A very important.
A crucial.
Let's see.
This is an array.
In the main function.
Okay.
And in my.
F function.
I pass this.
A.
I come back.
I print.
A of 0.
And in that function.
I receive this array here.
And I do.
A of 0.
As.
What do you think.
Will this become.
## [69:30]
One.
Will this stay.
One.
Or it will become.
Two.
It will stay.
One.
Only.
It will stay.
One.
Okay.
Think carefully.
Okay.
So.
Tell me.
One thing.
When I am passing this.
A.
What does.
A means internally.
If I see out.
A.
What does.
A will give me.
This.
One.
Two.
Three.
Four.
Five.
## [70:00]
Zero.
Addresses.
This address is 100.
First address is 100.
And so on.
Right.
You can find.
Guys.
If I see out.
A.
What a will print.
This will print 100.
The starting address of the array.
Now.
When I call.
A.
I will pass.
I will pass.
I will pass.
What do you think?
100.
Because.
A means 100.
Yes.
## [70:30]
Now.
What is.
A of 0.
A.
A of 0.
Means.
Star.
A.
Plus 0.
Is location.
Now.
Same location.
So.
Two.
No.
Is everyone getting this point?
Because.
Address.
Pass.
So.
Same array.
New array.
Create.
But.
Function.
## [71:00]
Is.
Expecting.
Array.
Is.
I will show you one thing.
Let's say.
I write this.
Will this work?
This works as well.
Ab dekho.
Yahaan par.
Array.
Expect.
Now.
Star.
A.
Woh.
Address.
Expect.
Address.
Expect.
Point is.
If you have.
The address.
Of the starting point.
You can access.
## [71:30]
All the elements.
Yes or no.
Is this hundred.
Can you figure out.
The remaining elements also.
From hundred.
Because of the formula.
That a of i.
Is nothing but.
Star a plus i.
Star a plus i.
Correct.
Okay.
So.
Abh.
Here.
Here.
Here.
Here.
Is this.
Pass by.
Is this.
Pass by reference.
Is this.
Pass by reference.
Can the reference.
Pass here.
No.
We have.
Passed the address.
We have.
## [72:00]
Passed the address.
Right.
So.
This is known as.
Pass by.
It is.
So.
Basically.
Summarizing.
There are.
Three things.
This.
We can call functions.
We can pass by value.
So.
I'll give the example.
So.
This first code.
You can see here.
It is.
Pass by value.
Second stuff.
Here is.
Pass by reference.
That you are receiving the data.
By reference.
Here.
Because of which.
No new variable will be created.
They will still refer to the same memory locations.
## [72:30]
They will refer to the same memory locations.
So.
In total.
Here.
Four bytes here.
Four bytes here.
And the same eight bytes.
Will be used by this swap function.
But here.
Eight bytes here.
And eight bytes here.
Again.
So.
Overall we have used.
Sixteen bytes here.
And we have used here.
What?
We have used.
This.
Now.
I'll give a better example of a password address.
Let's discuss that.
But.
Any doubts with this code.
It.
## [73:00]
It will understand that.
Why the actual array changed.
Why the actual array changed here.
Even if it didn't pass it by reference.
Because.
It's the address of my password.
I will come to that.
Just stay little bit patient.
I will come to vector and arrays as well.
Trust the flow.
Trust the flow.
Everything will make sense.
Everything is connected.
Fine till this point.
Now.
Now.
Let's talk about.
Something very important.
That is pointers.
We have few minutes left.
So we will cover this.
At least pointers.
## [73:30]
Let's say guys.
We have a variable x as then.
If I want to print.
The value of x.
I can do cout x.
If I want address.
I can do cout ampersand x.
Okay.
Now.
If let's say you want to store.
You want to store.
The address.
In some variable.
Then.
What.
Should be.
The type of that variable.
So whatever we are getting here.
Let's say we want to store this address.
In some variable.
So we can see.
This is a number.
This is an integer.
Right.
So can I just write.
Let's say here.
The address.
Variable equal to ampersand x.
I can write this.
This is an address.
## [74:00]
Store this in an integer.
Add.
Will this code work?
Let's see.
So this doesn't work.
It says.
Invalid conversion from int star.
To int.
Okay.
So this doesn't work.
It says.
Invalid conversion from int star.
To int.
Okay.
So this doesn't work.
It says.
Invalid conversion from int star.
To int.
Okay.
So this doesn't work.
So this doesn't work.
It says.
Invalid conversion from int star.
To int.
Hmm.
Okay.
So this doesn't work.
So that means.
We cannot store address.
## [74:30]
Of a variable.
Like this.
Right.
Now.
How can we store address.
Of sum.
Of x.
In some variable.
This syntax will not work.
This syntax.
Won't work.
Even if.
Address.
We know.
Is an integer.
Right.
But.
This integer.
Whatever value we got from here.
Was something special.
It was an address.
Right.
So to store addresses.
To store addresses.
We have.
Something known as pointers.
So.
I will define it for me.
Then I will come back.
## [75:00]
To.
To.
Store address.
In some variable.
We need pointers.
So what are pointers.
So.
Pointers are nothing.
They are.
Special variables.
They are special variables.
They are special variables.
That store.
Address.
Of.
An existing.
Redesign.
They are special variable.
That store.
Address.
Address.
Of.
An existing.
Redesign.
Redesign.
Redesign.
They are special variable.
That store.
Address.
Of.
An existing.
Redesign.
They are special variable.
## [75:30]
That store.
Address.
Of.
An existing.
Redesign.
They are special variable.
That store.
Address.
Of an existing variable.
Okay.
Okay.
So let's say.
We have.
Int.
X.
As.
Okay.
Then.
We have.
Let's call it.
ABC.
Maybe.
Okay.
Then.
We have.
Let's say.
Car.
B.
As.
D.
Then.
Long.
Long.
## [76:00]
C.
As.
Maybe.
A.
Big number.
Right.
Okay.
Now.
You want to store.
Address.
200.
Then.
Address.
200.
Then.
Address.
200.
Then.
Address.
200.
Then.
We have.
C.
With us.
Address.
300.
Now.
What we want.
Is.
We want.
To store.
## [76:30]
This.
200.
This.
300.
Somewhere.
In the memory.
Okay.
Somewhere.
In the memory.
Now.
Sadly.
There is no.
Syntax.
Like.
This.
That.
We.
Just.
Write.
Here.
Pointer.
Address.
For.
A.
Or.
We can.
Say.
Pointer.
To.
A.
Is.
## [77:00]
Address.
Pointer.
Ptr.
C.
Equal.
To.
Address.
C.
So.
Sadly.
This.
Is.
Not.
A.
Syntax.
So.
What.
Syntax.
Is.
Syntax.
Is.
Syntax.
Look at.
Very.
Carefully.
So.
Let's.
Say.
You have.
An.
Integer.
Now.
## [77:30]
We.
Know.
This.
Syntax.
Was.
Not.
Working.
Because.
We.
Want.
To.
Address.
It.
Is.
Syntax.
That.
What.
Does.
This.
Line.
Says.
That.
Will.
Be.
Storing.
So.
The.
Star.
Means.
It.
Is.
Going.
## [78:00]
To.
Some.
Address.
For.
Which.
Kind.
For.
An.
Integer.
Kind.
Of.
Similarly.
What.
Is.
B.
Here.
Is.
A.
Character.
You.
Write.
Car.
It.
Is.
Address.
Of.
A.
Long.
And.
Because.
It.
Is.
An.
## [78:30]
Address.
You.
Put.
A.
Star.
That.
Is.
How.
We.
Can.
Create.
Pointer.
Variables.
That.
Is.
That.
Means.
It.
Is.
A.
Pointer.
Variables.
It.
Will.
Store.
Some.
Address.
Long.
Address.
Does.
This.
Make sense.
To.
Everyone.
That.
How.
We.
## [79:00]
Can.
Store.
Address.
B.
Then.
We.
Create.
Long.
Long.
C.
Equal.
To.
Address.
A.
So.
Address.
Of.
You.
Write.
Car.
Star.
Ptr.
B.
Address.
Long.
Long.
Ptr.
C.
A.
A.
Print.
A.
Print.
## [79:30]
A.
Print.
A.
Print.
Address.
A.
Print.
Address.
A.
Let's.
Print.
Ptr.
A.
So.
Ptr.
A.
Will.
Be.
Same.
As.
Everyone.
How.
We.
The.
Is.
Not.
That.
Complex.
## [80:00]
Syntax.
Is.
Very.
Simple.
So.
Whatever.
Type.
Is.
There.
So.
Let's.
Say.
You.
Have.
A.
Variable.
Name.
Equal.
To.
Some.
Value.
Here.
You.
Want.
To.
Address.
So.
Syntax.
You.
You.
Write.
This.
How.
Much.
Space.
Will.
Be.
Used.
By.
## [80:30]
This.
Integer.
A.
How.
Many.
By.
It.
Occupy.
4.
B.
1.
And.
What.
The.
Next.
One.
Now.
Can.
You.
Think.
By.
These.
Three.
Variables.
Will.
They.
Again.
418.
What.
You.
Think.
Will.
This.
418.
Let's.
## [81:00]
Verify.
Let's.
Verify.
Let's.
Let's.
Do.
Size.
Of.
Ptr.
A.
Size.
Of.
Ptr.
B.
Size.
Let's.
See.
What.
Do.
It.
All.
Of.
Them.
Are.
Giving.
Us.
Not.
418.
All.
Of.
Them.
Gave.
Us.
4, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8
## [81:30]
address yes so address is under root and integer only
## [82:00]
if it is a very big integer so long long right so somewhat like that it is using eight bytes
it will use eight bytes to store that it is
is this clear to everyone this is a tricky question right you can be asked in an interview
yes how much size will they occupy all the pointers will occupy the same size
because all of them are doing same thing storing the addresses so all of them will be eight or four
## [82:30]
depending upon your machine is that clear to everyone
uh even if it was stored in any other base reason is not as a decimal reason is that uh it is 32 i'm
not sure about that so whatever is the machine right so 32 bit or 64 bit depending upon that it
will be either four or eight not because of the system okay so you can just google it as well
size of pointer four or eight so you can see it depends on the architecture and the machine you
are using the company you are using okay 32 bit it will use four bytes 64 will use eight bits
## [83:00]
so uniformity is there all pointers in the program have the exact same size whether it is in star
character double star or void star sabka size same and compiler kee saabse hoga ho
does that make sense right all right so i'll just copy this as well
i'll take one last example now then we'll wrap up then we'll wrap up right okay now guys we have
## [83:30]
discussed the swap function let's again write the swap function swap let's say is int a as n
int b as 20 okay then i write a swap function i pass a and b then i print back a and b values
and in the swap we do the normal swapping
uh in temp equal to a a equal to b b equal to 10.
will the swap happen in this case is this pass by value is it pass by reference or is it pass by address
## [84:00]
what is it out of these three what is happening here it is positive value swap will not happen
swap can only happen in the swap function it will not reflect in the main function
if we want here we can use pass by reference how to use pass by reference
in that swap function just take variables by reference
now the swap has happened right so we know what is pass by value pass by reference
now let's discuss pass by address pass by address so now you will pass address to the swap function
## [84:30]
so instead of passing this value 10 this a you will pass the address of a you will pass the address
of b right and how you will receive now the address of a and address of b you need to take pointers
to store addresses right so you write here int star ptr a int star ptr b
so now we have got the addresses of variables a and b so if let's say in the main you had a and b
that are 10 and 20 let's say address 100 address 200 okay so in the swap function
## [85:00]
you are passing the addresses 100 and 200 so in that swap function two new variables are being created
that are ptr a and ptr b ptr a and ptr b are created which are storing the address so this stores 100
and this stores 200 they will also have their different addresses okay now using these addresses
we have to do swapping so what we can say temp is equal to value at this address so value at this
## [85:30]
pointer a value at a value of this pointer should be equal to value at pointer b and value at pointer
b should be equal to 10 that's it now the swap will happen now this is pass by address
is everyone able to understand the code but what is happening here
star using the first line it is like pointer declaration it is like pointer creation
means star star star here is the de-referencing operator
## [86:00]
that is the value at operator
and we can change that okay is everyone understanding the code
yes or no
yes we'll discuss that we'll discuss that now guys tell me one thing when you're using pass by address
## [86:30]
how many bytes are being consumed how many bytes are being consumed
four bytes here four bytes here and pointer a pointer b eight bytes here eight bytes here
yes so four plus four eight versus plus the 16 that is 24 24 bytes in total 24 bytes in total right
so i'll take a snapshot of this as well right did everyone understand this concept that how pass by
## [87:00]
address was different from password reference so whenever someone tells you they both are one and
the same thing actually they are not one and the same thing there is no subtle difference here you can
see a lot of space has been used because of these pointer variables whereas when you did pass by
reference when you did pass by referencer can you see we just used eight bytes because we just had two
variables in the memory so don't you think pass by reference it's much easier as compared to pass by
address yes or no this is pass by address
## [87:30]
right so this is the major difference between all of these three you must be clear with them you must be
clear with them all right so i'll just share these notes okay before that last thing we can do this
very small thing we'll take a minute or two let's just as we discussed uh for that uh ampersand
is ampersand
## [88:00]
let the intersection go yes we discuss it here about the ampersand similar to ampersand you can see
the star operator also plays multiple roles so star first of all is used at
for pointers right it is used for pointers and star ptr a equal to address of a right
use for pointers any other use case yes as the d referencing operator
## [88:30]
so let's say we have the address of a we can just do see out value add the address ptr
okay okay last use cases to do multiplication right a into b i hope this makes sense to everyone
again one single operator multiple use cases this is the value add operator
## [89:00]
now let me share the notes with you you can quickly go through them if you have some doubts let me
know i'm here for 10 more minutes we can take some doubts and then we'll wrap
can we do yes you can do that as well you can do this as well
or a simpler way can be what you can do is i'll just show it i'll just show it
so let's say you have a variable a with you you want to store address of a in some
## [89:30]
variable you can just write auto let's say ptr equal to a
this code should also work
now you don't even need that star if someone asks you what is the type of this ptr
type of ptr is
in star integer pointer that it stores an address of an integer and just write auto also
we're using auto in the later on in future classes but for basics or fundamentals we have
discussed this part as well because this will be much cleaner to write
## [90:00]
auto was not available in the old versions it recently came in the new versions only
so preferably use auto only in the future classes any other doubts
okay abhinav says why this code is enough let's discuss that
okay so abhinav says this code is invalid can anyone tell me what is the problem with this code
what is the problem with this code syntax logically can anyone tell me what we are trying to do at line
## [90:30]
no number six we are trying to store kind of address of variable
we are trying to store address
so agar address store karna hai woh kaha store hooga kya woh eek reference variable store hooga address
aapka nahi toh woh kaha store hooga eek pointer me store hooga to kya bana ho hap yaa peter how to make a pointer how to make a pointer right int star while equal to address x this is equal to address x this is equal to dot
## [91:00]
now this will create a reference variable for you
this will
## [91:30]
what line number nine does it creates a pointer
and store address
line 11
it creates a reference
variable
referring to x
if you want to snapshot let's take that as well
it can
so this is the first scenario it is the first scenario it is the first scenario
## [92:00]
this is the first scenario it is the first scenario
okay if you talk about this line you will be storing 100
let's say it has been created at address 200
this is the first scenario it is the first scenario
if you talk about this line
## [92:30]
okay if you talk about this line
it's a kya kya kohi naya variable bana hai kya kohi naye location occupy hoi hai nahi
we are just saying x ta mare pas ab ek y ban gay jo ki matlab samehi cheez hai as
this x now we do use x or y both are same things
does that make sense because if you do see out why in the first case you will get 100
if you do see out why you will get 10 here in the second case
okay so we know the confusion is bound to happen what i would suggest is
again revise the class once again again from the start step by step see what is happening right
## [93:00]
think what is your use case do you want a reference variable or do you want to store some address
okay the things are pretty simple if you go step by step and do not take jumps and don't miss out
on anything what we have discussed today was quite deep class but a lot of stuff you i think you
might not be knowing with this before right we have covered references we have covered uh
this pass by value pass by reference pass by address right
## [93:30]
we covered the address of operator as well then we have covered the size of
operator as well for everyone then we have discussed about arrays also that array store
addresses elements are stored at countries we verified that as well right also discussed
that a of i is same as star a plus i what is star here star is the dereferencing operator and again
it has three use cases to create pointers the star or to dereference or to do multiplication
right and we can use i of a also instead of a of i this will give us the same thing
## [94:00]
okay and to store addresses we need pointers this will not work this will not work what we
do we need to add a star here we need to add a star here this syntax is not there we have to put stars
and all of them will have how much size because they are storing addresses all of them will be of
eight bytes all of them will be of eight bytes or four but depending on the machine
right let's see any of the doubts if we have
thanks thank you q and a okay we have questions in some q a let's take that as well point
## [94:30]
uh please help me with this uh centimeter lead code manage all three out of four uh amazing
you were able to solve three that's very good you were not able to solve the fourth one
fourth one i think was based on alien trick if i'm correct that was some dp question right some of
subarrays something like that right okay so even i don't know what alien trick if you open code
forces if you let's i'll search in front of you i'll search for about alien trick
okay so i have a good result it is a you know who is a resource very good resource right i'll open
## [95:00]
this alien trick from here so it is a hard topic importance is two star in terms of cp right
if you open any problem let's say from code forces of this topic the minimum rating you will see of
this problem is what let's see
it is rated 2800 can you imagine how hard is how hard is 2800 who has this winning rating any
guesses is it candidate master master expert i don't have i don't have this much rating okay i'll
## [95:30]
just open graph for tourists everyone knows tourist
so 2800 means international grand master's till this level right so it was an extremely hard problem
very highly unlikely to appear in any interview or on an assessment okay lead code sometimes give these
kind of problems now but you open if you open a little bit of lead code contest i'll open it as well
## [96:00]
if you open lead code for the contest this weekly one right i also solve three only if you look at this
leaderboard you will see that many people did this in three minutes like do you think did they solve this
honestly is it possible that they solve this problem in just 26 seconds yes or no no right let's see if you
open there's that replay what will you get here
## [96:30]
so see what have they have done they have pasted some from external source
they haven't typed anything on their own so what they're doing what do you think what they're doing
copy paste llm right using any llm khulasah yes
so that's how it is not practically possible that so many people can solve this problem
## [97:00]
so these kind of things won't take you anywhere right so do not worry much about that so contest
main purpose see where you like again next question within the range of difficulty learn the new topics
we can solve that again it's not difficult we can skip that i am i myself have never learned that alien
## [97:30]
tech need anybody
i have given more than 200 500 contests
yes so actually they will get removed
so even if you rank to come here as a contest do not worry lead code
actually cheating so don't worry about that just focus on what you are learning
that matters
that is good
in our contests also people use ai some but i also feel at some points but
## [98:00]
but if you are doing
if you are cheating on you are cheating on me
cheating on you are not cheating on you are cheating on you are not
how point are you
people are starting offline rounds so let's say
my friend is in the moment so first two rounds were all online call
now the final rounds were offline blackboard
so now the final rounds were offline blackboard
so now the final rounds were offline blackboard
how did you get the last round
and at that point you won't get much time
so again learn stuff
## [98:30]
because we are currently in college
right so ratings
so ratings are not going to be on the learning part that is more than that okay
is there any use case where password address is better yes i use
so we will continue with pointers in the next class as well
so build a very good information about linked list
linked list we will use pointers ka
addresses ka also we will use in trees as well
so important
can you can go with js for dss since i am learning
## [99:00]
yes you can use that as well
you can use that as well
interview level prep you will not be able to do
but hardcore cp
you will not be able to do
sir i used endle in one question it was not passing
yes yes
so i will just quickly do a google search for you right
so you can see it
very simple
let's say we use do endle versus slash name
who is fast
## [99:30]
inserts a new line allowing the program
to efficiently bash text in the output buffer
in contrast endle inserts a new line
forces the system called to flush
output buffer every single time
drastically slowing down resolution time
so this is basically
slash and sirf every line
pe ja raha hai
endle new line pe ja raha hai
plus kuch extra work bhi kar raha
kuchna kuch
joki kuch slow kar dara prasa samara
so better if you have slash and use kari
but it is possible
kya handle use kari
so we are habitual of that
so how we can get rid of that
we will see many people
what they will do is uh
they will define let's say
like we define the int as long long
## [100:00]
like we define int as long long
people define
ki agar kahi par bhi
endle likhau hai
replace that with slashing
so now if you want you can use endle also
that will automatically get replaced with slashing
that's the point sometimes endle can give you a tld
so prefer using slashing
or you can add this macro into your code
which is how to solve questions if i have after no idea how to solve it what is the best way to handle the situation
should i open this discuss my thought process
try different approaches ask any questions for focus on driving a partial solution
## [100:30]
how to interviews evaluate candidates when they're unable to resolve the solution
okay so let's say you're in an integral assuming you're solving for telling about that
so in an interview
you can start first of all understand the question that what the question is trying to say
then make some simple observations and then based on that
if you are feeling the question is very hard right first idea should be
to somehow come till root 4 solution n square n cube backtracking something
you should you should have you should have at least one solution in your mind
you will do backtracking
you will do backtracking
you will do backtracking
you will do regression
## [101:00]
and then you will do backtracking
you will do backtracking
you will do some direction that how you can begin
focus on those and very very carefully whatever they say take that like as a serious thing that
you will do backtracking
focus on this part
you will give you some little hints
through which you can eventually read a solution
but most of the times whatever you read in the interview will be like
somewhat a variation of what you've already solved
## [101:30]
it is possible
you have learned four concepts
and those four concepts come together in a single question
but you might have covered the smaller sub problems into that problem
earlier as well
it is possible
can you give your simply template please sure i can give that as well so
okay so just give me a second
i'll pull it out from my machine
## [102:00]
so this is my template i'll just put it on pastebin
you can see different macros here int as long long
then end l as slash in just to avoid those issues right
you can see i have some more macros as well
begin end this is for purposes i will share
they say we want to sort the array or reverse
so you must be writing uh sort a dot beginning dot end
## [102:30]
i can just write sort all a
all will expand to this thing
and we can save some time in the context
that's the basically purpose of these these macros
so just share the link for this you can explore if you want
uh that kind of questions can be asked more in online assessments not in
interviews interviews mostly they will ask you like
hardcore data type problems
like sliding window oh yeah two pointers oh yeah right dp recursion
it's a mathematically both i won't think they will be
okay guys that's it for today from my side i hope you enjoyed the class learned something new
## [103:00]
it might feel a little heavy so i would say
if you say revise the note down on your own
and now we'll continue on thursday from here
there are no assignments
okay we can skip it for now we can do that later on
next class uh again continuation of this more about pointers
i think in the first time we should complete pointers and in the later
## [103:30]
we should start linked list and all right
great thanks everyone bye-bye good night take care
## [104:00]
bye-bye good night take care
## [104:30]
bye-bye good night take care
## [105:00]
bye-bye good night take care
## [105:30]
bye-bye good night
## [106:00]
bye-bye good night
## [106:30]
bye-bye good night
## [107:00]
bye-bye good night
## [107:30]
bye-bye good night
## [108:00]
bye-bye good night
## [108:30]
bye-bye good night
## [109:00]
bye-bye good night
## [109:30]
bye-bye good night
## [110:00]
bye-bye good night
## [110:30]
bye-bye good night
## [111:00]
bye-bye good night
## [111:30]
bye-bye good night
## [112:00]
bye-bye good night
## [112:30]
bye-bye good night
## [113:00]
bye-bye good night
## [113:30]
bye-bye good night
## [114:00]
bye-bye good night
## [114:30]
bye-bye good night
## [115:00]
bye-bye good night
## [115:30]
bye-bye good night
## [116:00]
bye-bye good night
## [116:30]
bye-bye good night
## [117:00]
bye-bye good night
## [117:30]
bye-bye good night
## [118:00]
bye-bye good night
## [118:30]
bye-bye good night
## [119:00]
bye-bye good night
## [119:30]
bye-bye good night
## [120:00]
bye-bye good night
## [120:30]
bye-bye good night
## [121:00]
bye-bye good night
## [121:30]
bye-bye good night
## [122:00]
bye-bye good night
## [122:30]
bye-bye good night
## [123:00]
bye-bye good night
## [123:30]
bye-bye good night
## [124:00]
bye-bye good night
## [124:30]
bye-bye good night
## [125:00]
bye-bye good night
## [125:30]
bye-bye good night
## [126:00]
bye-bye good night
## [126:30]
bye-bye good night
## [127:00]
bye-bye good night
## [127:30]
bye-bye good night
## [128:00]
bye-bye good night
## [128:30]
bye-bye good night
## [129:00]
bye-bye good night
## [129:30]
bye-bye good night
## [130:00]
bye-bye good night
## [130:30]
bye-bye good night
## [131:00]
bye-bye good night
## [131:30]
bye-bye good night
## [132:00]
bye-bye good night
## [132:30]
bye-bye good night
## [133:00]
bye-bye good night
## [133:30]
bye-bye good night
## [134:00]
bye-bye good night
## [134:30]
bye-bye good night
## [135:00]
bye-bye good night
## [135:30]
bye-bye good night
## [136:00]
bye-bye good night
## [136:30]
bye-bye good night
## [137:00]
bye-bye good night
## [137:30]
bye-bye good night
## [138:00]
bye-bye good night
## [138:30]
bye-bye good night
## [139:00]
bye-bye good night
## [139:30]
bye-bye good night
## [140:00]
bye-bye good night
## [140:30]
bye-bye good night
## [141:00]
bye-bye good night
## [141:30]
bye-bye good night
## [142:00]
bye-bye good night
## [142:30]
bye-bye good night
## [143:00]
bye-bye good night
## [143:30]
bye-bye good night
## [144:00]
bye-bye good night
## [144:30]
bye-bye good night
## [145:00]
bye-bye good night
## [145:30]
bye-bye good night
## [146:00]
bye-bye good night
## [146:30]
bye-bye good night
## [147:00]
bye-bye good night
## [147:30]
bye-bye good night
## [148:00]
bye-bye good night
## [148:30]
bye-bye good night
## [149:00]
bye-bye good night
## [149:30]
bye-bye good night
## [150:00]
bye-bye good night
## [150:30]
bye-bye good night
## [151:00]
bye-bye good night
## [151:30]
bye-bye good night
## [152:00]
bye-bye good night
## [152:30]
bye-bye good night
## [153:00]
bye-bye good night
## [153:30]
bye-bye good night
## [154:00]
bye-bye good night
## [154:30]
bye-bye good night
## [155:00]
bye-bye good night
## [155:30]
bye-bye good night
bye-bye good night
## [156:00]
bye-bye good night
## [156:30]
bye-bye good night
## [157:00]
bye-bye good night
## [157:30]
bye-bye good night
## [158:00]
bye-bye good night
## [158:30]
bye-bye good night
## [159:00]
bye-bye good night
## [159:30]
bye-bye good night
## [160:00]
bye-bye good night
## [160:30]
bye-bye good night
## [161:00]
bye-bye good night
## [161:30]
bye-bye good night
## [162:00]
bye-bye good night
## [162:30]
bye-bye good night
## [163:00]
bye-bye good night
## [163:30]
bye-bye good night
## [164:00]
bye-bye good night
## [164:30]
bye-bye good night
## [165:00]
bye-bye good night
## [165:30]
bye-bye good night
## [166:00]
bye-bye good night
## [166:30]
bye-bye good night
## [167:00]
bye-bye good night
## [167:30]
bye-bye good night
## [168:00]
bye-bye good night
## [168:30]
bye-bye good night
## [169:00]
bye-bye good night
## [169:30]
bye-bye good night
## [170:00]
bye-bye good night
## [170:30]
bye-bye good night
## [171:00]
bye-bye good night
## [171:30]
bye-bye good night
## [172:00]
bye-bye good night
## [172:30]
bye-bye good night
bye-bye good night
## [173:00]
bye-bye good night
## [173:30]
bye-bye good night
## [174:00]
bye-bye good night
bye-bye good night
## [174:30]
bye-bye good night
## [175:00]
bye-bye good night
## [175:30]
bye-bye good night
## [176:00]
bye-bye good night
## [176:30]
bye-bye good night
bye-bye good night
## [177:00]
bye-bye good night
## [177:30]
bye-bye good night
## [178:00]
bye-bye good night
## [178:30]
bye-bye good night
## [179:00]
bye-bye good night
## [179:30]
bye-bye good night
## [180:00]
bye-bye good night
## [180:30]
bye-bye good night
## [181:00]
bye-bye good night
## [181:30]
bye-bye good night
## [182:00]
bye-bye good night
## [182:30]
bye-bye good night
## [183:00]
bye-bye good night
## [183:30]
bye-bye good night
## [184:00]
bye-bye good night
## [184:30]
bye-bye good night
## [185:00]
bye-bye good night
## [185:30]
bye-bye good night
## [186:00]
bye-bye good night
## [186:30]
bye-bye good night
## [187:00]
bye-bye good night
## [187:30]
bye-bye good night
## [188:00]
bye-bye good night
## [188:30]
bye-bye good night
## [189:00]
bye-bye good night
## [189:30]
bye-bye good night
## [190:00]
bye-bye good night
## [190:30]
bye-bye good night
## [191:00]
bye-bye good night
## [191:30]
bye-bye good night
## [192:00]
bye-bye good night
## [192:30]
bye-bye good night
## [193:00]
bye-bye good night
## [193:30]
bye-bye good night
## [194:00]
bye-bye good night
## [194:30]
bye-bye good night
## [195:00]
bye-bye good night
## [195:30]
bye-bye good night
## [196:00]
bye-bye good night
## [196:30]
bye-bye good night
## [197:00]
bye-bye good night
## [197:30]
bye-bye good night
## [198:00]
bye-bye good night
## [198:30]
bye-bye good night
## [199:00]
bye-bye good night
## [199:30]
bye-bye good night
## [200:00]
bye-bye good night
## [200:30]
bye-bye good night
## [201:00]
bye-bye good night
## [201:30]
bye-bye good night
## [202:00]
bye-bye good night
## [202:30]
bye-bye good night
## [203:00]
bye-bye good night
## [203:30]
bye-bye good night
## [204:00]
bye-bye good night
## [204:30]
bye-bye good night
## [205:00]
bye-bye good night
## [205:30]
bye-bye good night
## [206:00]
bye-bye good night
## [206:30]
bye-bye good night
## [207:00]
bye-bye good night
## [207:30]
bye-bye good night
## [208:00]
bye-bye good night
## [208:30]
bye-bye good night
## [209:00]
bye-bye good night
## [209:30]
bye-bye good night
## [210:00]
bye-bye good night
## [210:30]
bye-bye good night
## [211:00]
bye-bye good night
## [211:30]
bye-bye good night
bye-bye good night
## [212:00]
bye-bye good night
## [212:30]
bye-bye good night
## [213:00]
bye-bye good night
## [213:30]
bye-bye good night
## [214:00]
bye-bye good night
## [214:30]
bye-bye good night
## [215:00]
bye-bye good night
bye-bye good night
## [215:30]
bye-bye good night
## [216:00]
bye-bye good night
## [216:30]
bye-bye good night
## [217:00]
bye-bye good night
bye-bye good night
## [217:30]
bye-bye good night
## [218:00]
bye-bye good night
## [218:30]
bye-bye good night
## [219:00]
bye-bye good night
## [219:30]
bye-bye good night
## [220:00]
bye-bye good night
## [220:30]
bye-bye good night
## [221:00]
bye-bye good night
## [221:30]
bye-bye good night
## [222:00]
bye-bye good night
## [222:30]
bye-bye good night
## [223:00]
bye-bye good night
## [223:30]
bye-bye good night
## [224:00]
bye-bye good night
## [224:30]
bye-bye good night
## [225:00]
bye-bye good night
## [225:30]
bye-bye good night
## [226:00]
bye-bye good night
## [226:30]
bye-bye good night
## [227:00]
bye-bye good night
## [227:30]
bye-bye good night
## [228:00]
bye-bye good night
## [228:30]
bye-bye good night
## [229:00]
bye-bye good night
## [229:30]
bye-bye good night
## [230:00]
bye-bye good night
## [230:30]
bye-bye good night
## [231:00]
bye-bye good night
## [231:30]
bye-bye good night
## [232:00]
bye-bye good night
## [232:30]
bye-bye good night
## [233:00]
bye-bye good night
## [233:30]
bye-bye good night
## [234:00]
bye-bye good night
## [234:30]
bye-bye good night
bye-bye good night
## [235:00]
bye-bye good night
## [235:30]
Thank you.
