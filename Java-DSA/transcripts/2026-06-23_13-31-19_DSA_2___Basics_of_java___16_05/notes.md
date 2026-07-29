# DSA 2 | Basics of java | 16/05

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
Am I audible now?
Yeah, cool.
Yeah, sorry.
I was in a minute.
So I had a discussion with Harikrath last day.
So what we decided on that we are going to start from the scratch, right?
And one of the major reason is a lot of people here are not very conversant, we're not very
conversant with Java, right?
So what we're going to do is the first couple of classes, we are going to obviously solve
a couple of DSA problems, but our focus would mainly be to learn Java from a DSA perspective,
right?
Am I still not audible?
Yeah, I don't know.
Maybe there's one guy, yeah, okay.
So I'm not going to see, I mean, first of all, if you're already coding in CPP, that's fine,
## [01:30]
because at the end of the day, it's very language agnostic, and as I discussed in my last two
classes, that once you know the algorithm, you can easily convert it, right, into any language
of your choice.
The idea to teach you Java, one, you will have Java anywhere in your curriculum, and going
forward in the industry, Java is going to be used, so at some point of time, you need
to learn Java.
So with DSA, we'll learn Java a bit, right?
And second is, when I will be coding alone, since most of the code, it will be on Java,
so you will be able to catch easily, right?
I will be also touching upon collections framework a bit, because without knowing collections
framework, you won't be able to do DSA, right?
So don't worry, I will cover basics of Java, like today will be a very basic class on
## [02:00]
Java with a couple of very basic questions to get you, familiarize you with the syntaxes
of Java.
Second class, I have planned mostly on oops part, right?
Classes, objects, and these parts, inheritance.
And then the third class probably would be a little bit on collection framework, right?
On Java.
And then fourth, on the fourth class onwards, you would get into time complexity and arrays
and get started with DSA.
Having said that, these three classes would also cover a couple of DSA problems.
## [02:30]
And then the third class, you would get started with DSA, right?
And then the second class, you would get started with DSA, right?
And then the third class, you would get started with DSA, right?
And then the third class, you would get started with DSA, right?
And then the third class, you would get started with DSA, right?
And then the third class, you would get started with DSA, right?
And then the third class, you would get started with DSA, right?
And then the third class, you would get started with DSA, right?
And then the third class, you would get started with DSA, right?
And then the third class, you would get started with DSA, right?
And then the third class, you would get started with DSA, right?
## [03:00]
And then the third class, you would get started with DSA, right?
But this would also cover some DSA questions because, see, at the end of the day, today
also, we will be solving a couple of DSA problems as well, but those would be easier problems mostly.
And the focus would be to make you familiarize with Java rather than teaching you hardcore
DSA concepts.
So this would be the first two, three classes.
## [03:30]
So if you already know Java, right, I would suggest you can either follow along, do a refresher,
with me in the next two, three classes, or you can probably come back and join me from
the fourth class itself.
If you are someone who is not very conversant with Java, then please stick with me because
it's not a language that you can really, I would say, bypass, because anyway, you have
to learn it in your site.
I'm very sure that oops concepts would be there in your curriculum and Java would be definitely
there.
And Java, especially if you're targeting pang types, you should definitely, you should definitely
learn Java, right?
So, yeah, I mean, any questions before we proceed?
Any, any doubts?
And see, I'm not going to teach you hardcore Java, so I'm obviously not going to bore you.
## [04:00]
I'm only going to teach Java from an angle from where it would be easier for you to solve
these problems in Java.
That's it, right?
I mean, obviously it's not a Java course.
It's a DSA course.
So I'm going to keep it very, very DSA-centric.
Yeah, we are going to learn every important DSA problem, DSA topics that would be required
to at least clear the interviews.
So don't worry on that.
Cool.
And again, it's again, don't think of it in Java and C++ perspective.
When it comes to DSA, there is not much difference.
Like, if needed, maybe I will take a separate class test to show you that if you're doing
this in Java, what would be the corresponding syntax in C++?
## [04:30]
You can just switch it.
It's very, very easy, right?
When it comes to DSA, again, the focus is on algorithms.
And so with Java, you have collection framework for the same, you have STL and C++.
So maybe I can take one more class where I would just show you, if this is the corresponding
code in Java, how can you convert it into C++?
Because the concepts are all the same, right?
In C++ Java, it's not much difference.
Yeah.
So that's about it.
So maybe I can take one more class if you wish, especially guys who are mostly very focused
on C++.
Yeah, yeah.
I mean, I can provide C++ snippets.
Don't worry on that.
Like, the language part, rest assured, would be taken care of.
Don't worry about the Java or C++ again.
## [05:00]
I mean, just trust me on the next couple of classes, okay, for the next six, seven classes,
you would yourself understand there's not much difference, right?
Yeah, Rahul, whatever I would be teaching, at least I would be dropping all the topics
that are required.
So yeah, if time permits, then you will see at the end of the course, we might touch upon
some advanced user topics, which are generally not asked, which are not asked in interviews,
but just for the sake of curiosity, if you guys are interested, we can look into it.
Cool.
Cool.
## [05:30]
I think we can start now.
Cool.
I think we can start.
So again, I'm not going to teach you Java right from the scratch.
I'm just going to help you understand the syntax of Java and only those things which would
be required while you will be solving these problems.
I mean, I'm not going to touch the core Java from a development perspective.
Like I won't be probably teaching exceptions or threads or stuff.
Right.
So yeah, let's start.
## [06:00]
Okay.
So I hope you're able to see my screen.
Okay.
So first of all, let's understand about the data types.
So, I mean, I'm very sure that people coming from a C, C++, Python background or any other
programming language background, you will be able to relate to it.
So there are a couple of data types that I need to talk about.
A character, right?
So a character is basically stores one byte.
It takes, if you consider the storage, right?
It takes one byte.
Very similar to C++.
Even in C++, the corresponding syntax is let's say X is equals to A, right?
So you can store one character, right?
And the multiple characters generally form a string, which you're also going to see.
And in Java, strings are a bit different than C++.
You're also going to take a look at it, how it is different from C++.
## [06:30]
Then we have a byte, right?
A byte variable typically stores this number from -128 to 128, right?
So any number between this range, you can store, right?
Next comes on integer, right?
An integer is typically of four bytes.
So it basically can store number from -10 to the power 9 to 10 to the power 9, right?
Generally speaking.
Then you have a long, right?
So long is generally of eight bytes, and it can store around -10 to the power 18 to 10
to the power 18, right?
Then you have a Boolean, right?
Generally Boolean people say it is a one byte, but again, it depends on the compiler.
## [07:00]
So I'm not writing anything over here.
And Boolean is basically just your true false.
That's it.
And so, yeah.
And then we have what?
Then we have a double.
Sorry.
First, we have a float.
So whenever you want to store any integral numbers, right?
So int and long, you would go for int and long, right?
So if you want to store an integral number which is greater than 10 to the power 9, you would
always use long.
Then you want to store a number which is in decimal format.
For example, let's say int x = 8, right?
Or long x = a very big number.
Right?
Let's say a very big number.
Okay?
So then you would go for this.
But let's say now you want to store something like 8.23, right?
So there you would go for something like a float.
Float f = 8.23.
And the corresponding version of long is double.
## [07:30]
Right?
So if you want to store a bigger version of float or a bigger decimal number, then you
would go for a double.
So double d = 8.23.
Okay?
So int is equivalent to float.
When you don't want to store int and integral, you would use int.
When you want to store the same in a decimal way, then you will use float.
For long, the corresponding decimal part is double.
Right?
So I hope till now everything is clear.
I mean, it's very similar to C++.
Right?
So there's nothing much difference.
Okay.
Another thing is, let's say there's a very big number.
Right?
For example, 1, 2, 3, 4, 5, 6, 7, 8, 9, like that.
Right?
A very big number.
So what you can do is, you can split this number and write like this.
## [08:00]
Long L = 1, 2, 3, 4, 5, 6, 7, 8, 9, like that.
Right?
A very big number.
So what you can do is, you can split this number and write like this.
Long L = 1, 2, 3, let's say 4, 5, 6, 7, 8, 9.
Right?
You can split the numbers like this and the compiler won't give an error.
Right?
Just remember that this underscore should be between two numbers and should not be at the end.
Otherwise, it would throw a compiler error.
Right?
This is just for code readability and you would not encounter a lot of cases.
But make sure that whenever you do, where you have to store a very large number as a constant
in a long or integer variable, you can always separate out these numbers.
And this and this is basically the same.
But this will help in your code readability.
Right?
For example, if you're storing a credit card number, you can just write it like this.
So that would help in code readability.
Right?
So always remember, since this is the very first class, whenever you're giving an interview,
especially the FAANG interviews, they focus on a couple of things.
One is code readability.
Right?
## [08:30]
If you're storing a credit card number, you can just write it like this.
So that would help in code readability.
Right?
Second, they focus on naming of variables.
We'll come to this.
These are all covered under coding, clean coding practices.
And these are very important concepts.
These are very important practice that is followed across, like, throughout the industry.
Right?
So whenever we write code in our companies, right?
And we push it to production.
This clean coding practice is something that has been, that has been fundamentally taught
to us.
And these companies, one extra step and also check in the interviews that whether you are
also following the coding practices or not.
For example, I will give a very small example.
Right?
I was talking about this.
I was talking about this.
And I was talking about this.
I was talking about this.
And I was talking about this.
And I was talking about this.
So I was talking about this.
Right?
So for example, let's say I'm writing int x is equals to two.
## [09:00]
Right?
Normally, the way you should write is when you will be typing it out.
I will show you int x then a space equals to then a space and then two.
Right?
So this will help you in better code readability.
And this should not.
Right?
So this is just one of the ways.
Right?
Second comes your naming of variables.
Third comes your naming of functions.
Right?
Second, then another thing can be, like, if you code redundancy.
Right?
So let's say, if you code redundancy.
Right?
So let's say, if you can do this.
Right?
And then you can do this.
You can do this.
You can do this.
And then another thing can be, like, if you code redundancy.
Right?
So let's say, if you are duplicating code.
Right?
## [09:30]
That should not happen.
You should always make functions for it whenever you find that there is a chance of duplication.
So these all comes under clean coding practices.
These are just, you know, we are just looking at around 10,000 feet from the top.
But there are a lot of things.
And don't worry.
From the DSC perspective, as we go along, you would learn this.
You might not take a separate class for this.
But as I code along, just follow me.
Because normally, when we are doing CPP, let's say competitive programming, or let's say,
I mean, especially when we are doing competitive programming, and you go and see the solution.
You would see people naming variables like XX, FF, and any, you know, variables which doesn't
make any sense.
So that doesn't help in code readability.
## [10:00]
Right?
The code might have a lot of, like, tricks and stuff.
Right?
But at the end of the day, if the code is not readable, it is not considered to be a clean
code.
And if it is not a clean code, then your interview is, you might get rejected.
Even if you come up with the algorithm, you might get rejected.
Especially in the FAANG interviews.
They are very picky about all these things.
Right?
Cool.
So now coming back, I hope this is clear.
So now, this is all.
So, like, so, till now we saw what?
Till now we saw char.
We saw int.
We saw the corresponding version of it float.
Then we saw long, for storing long values, like larger values, greater than 10 to the
## [10:30]
power 9.
Then we saw double.
Right?
The corresponding version of long.
We also saw boolean.
Okay?
And what else?
We also saw, we didn't see string as of now.
But, yeah.
Did we see anything else?
No.
Okay.
Cool.
So these are all called primitive data types.
Again, this is not a Java concept.
This is a programming concept.
C++.
You would find the same thing.
Right?
Now, in Java, there's another special thing that you can do.
Right?
All these primitive data types have something called a reference type.
Okay?
Now, what exactly is a reference type?
So, now I have not taught you objects and classes.
## [11:00]
Right?
We have not covered it.
In this class, when we actually see classes and objects, you would be able to figure things
out in a better way that what exactly reference types are.
But for now, you can just understand that in C++, in C++, I think also have a class.
Right?
So, in C, we used to have a struct.
Right?
Then in C++, we had a class.
Right?
In Java, we also started having a class.
Right?
So, these are all concepts of oops.
And a class was never a physical entity.
It was a blueprint.
Right?
And you can use this class to physically instantiate an object.
So, in Java, you can consider, for now, you can consider these objects only as references.
## [11:30]
Right?
Though, it is not a right thing to say.
Because, but yeah, I mean, for now, let's think like that.
And we will see how it goes.
So, what is the difference between a primitive type and a data type?
And a reference type.
Okay?
So, for example, let's say, this is interesting.
This is also an interesting question that you might also get asked in interviews as well.
Because there are a lot of companies like Goldman Sachs, for example, all the bank companies
like JP Morgan.
Right?
They have had specific Java rounds.
Like when I was interviewing for Goldman Sachs, there are two rounds on Java itself, apart
from BSI.
So, these questions are very common.
Right?
I mean, this is a very basic question.
## [12:00]
But, I mean, just saying since we are learning Java a little bit, you also got to know that
sometimes people, there are companies who have Java specific interviews.
I'm sorry.
So, now, let's say, we have a number.
Right?
Int x equals to, let's say, 2.
Right?
And now, we have another int, y, is equals to x.
So, if I print x, by the way, in Java, if you want to print something.
So, let's say in C++, how do you use to do?
Cout, right?
In Java, the corresponding syntax is system.out.println.
Right?
Instead of Cout, it will just do system.out.println.
And it's exactly the same.
We will write code.
So, we will see.
These things will get familiarized.
## [12:30]
Right?
So, I'm here not writing system.out.println fully.
I'm just writing s out.
Just to give a short end.
But over there, you have to write system.out.println.
That is probably the only, one of the major topics of Java, because it will write a lot
of code.
So, now, let's say if you want to s out x, right?
So, this will print 2, 2, right?
Because your value of x is 2.
And now, your y's value, you copied x's value to y.
So, both have the same value, right?
Now, what if, here, you change x equals to 4.
And now, you again, s out x plus, you separate by a comma, and you print y's value.
What do you think should happen?
X is now changed to 4, right?
## [13:00]
But y's value is still 2, right?
So, it should print 4, 2.
X value is now changed to 4.
But y's value is still 2, right?
So, it should print 4, 2.
X value is now changed to 4.
But y's value is still 2.
Okay?
Now, this is about int and this is about primitive data types.
Now, we would take a reference data type.
Now, what do you mean by reference data type?
Any object.
Any object.
For now, we just consider any object as a reference data type.
Okay?
So, let's say there is an object or there is a class in Java called point.
Right?
So, point P is equals to P1, is equals to, understand this very carefully, this is important.
New point, let's say, 2, 3.
Okay?
Now, we again make a, just very similar to this code, very similar to this code.
Okay?
So, let's say there is an object or there is a class in Java called point.
Right?
So, point P is equals to P1, is equals to, understand this very carefully, this is important.
New point, let's say, 2, 3.
Okay?
Now, we again make a, just very similar to this code, very similar to this code, we are
## [13:30]
creating a point P2, which is equals to P1.
Now, let's say, we S out P1 and P2.
Okay?
What happens?
P1 is printed as 2, 3.
Okay?
And P2 is also printed as 2, 3.
Fair enough.
So, we go and change points, point 1's coordinates.
And we make it, let's say, 3.
And we make it, 4.
## [14:00]
So, now, point, P1 is 3, 4.
And we will see what P2 is.
Right?
So, we'll S out P1 plus P2.
Now, P1 will obviously print to 3, 4, because we just changed it to 3, 4.
What do you think 3, 4 should print?
I mean, ideally, it should print to 3.
Right?
It should print to 3.
Because here, it was happening like that.
Because here, the excess value was 2.
We copied excess value to Y.
We printed it.
It was 2, 2.
Fine.
Then we changed excess value.
The excess value got changed.
But Y's value didn't change.
## [14:30]
Because we didn't go and explicitly changed Y's value.
Right?
And it didn't change.
Here also, we did the same thing.
We created a new point object.
Right?
Where point's value was 2, 3.
P1's value was 2, 3.
P1's coordinates were 2, 3.
Then we copied P1 to P2.
We printed and we got the same value.
Because both have the same value.
Right?
Now, we suddenly went and changed P1's coordinates.
Right?
They are 3, 4.
Now, if we go and print as P1 and P2.
Obviously, Mood's value would be 3, 4.
But P2's coordinates should be 2, 3.
Right?
It makes sense.
Because we haven't changed P2's coordinates.
Similar to this.
Right?
So, what do you think?
would it be two three what do you think yeah exactly so uh okay one thing
## [15:00]
uh cad is actually two bytes in java i'm sorry uh uh cad is of two bytes uh uh in c plus plus
cad is a one byte okay uh now now let's come here okay so no this is wrong because this would be
three four so this is the difference between different types and data types primitive
## [15:30]
data types and reference data types and you'll see exactly why okay so when when we are copying
a primitive data type like let's say for an example an integer or a float so what ideally
is happening is let's say let's say this is a primitive data type okay and we have a x right
so there's a value of x which is two okay and now when we say y is equals to x what happens is a
copy of x is made and now this is also two so when we change x's value to something called a four y's
## [16:00]
value still remains intact right so always remember when you are making a copy or making an assignment
like this in a primitive data type you are actually making something called as a deep copy deep copy as
in you are copying it by value right you're making a separate place for that variable in memory as a
result if you change x your y value doesn't change but let's say when in a reference data type
in a reference data type let's say you have this p1 right which is which is now which is which is
pointing to a value called 2 3 similar to pointers so references is something you can relate with
pointers in c plus plus or c right so here let me just uh
## [16:30]
yeah so p1 is being pointed by p1 points to 2 3 right now when you do p2 is equals to p1 okay so
ideally now what will happen is your p2 would also point to the same object in memory so consider this
as an object right it's the same memory address and your p1 was initially pointing to 2 3 and now your p2
is also pointing slash referencing to the same memory object hence if you change p1's value it is if it
## [17:00]
if it is it would change 3 4 in memory and since p2 is pointing to the same memory location p2 would
also print 3 4 similarly if you had let's say p1 is pointing to 2 3 right so if you had changed p2's
value this would have changed 3 4 and if you had gone ahead and printed p1 this would have given you
both the p1 and p2 would have given you 3 4 only so this is what we called a shallow copy
where where when you are copying two reference types you are not copying their values right you're copying
the addresses so for example in behind the scenes let's say this p1 has a memory address of this
is something of 1 8 0 0 2 for example so when you do p2 equals to p1 you are not copying 2 3 you are
## [17:30]
copying this memory address so now basically p2 will think okay p1 has a memory address of 1 8 0 0 2 so
p2 should also point to this memory address and hence when you go ahead and change any p1's value p2's value
also changes so it is like an implicit change right now if you don't want to do that if you don't want
to do that if you want to avoid this right in primitive realize you don't have this problem because
primitive realize anyway uh an inbuilt deep copy is already being done whenever you're doing y
equals to x i'm a new memory address for y is already being created right so if you go ahead and change
x's value nothing is going to happen but we saw any of the reference data types that doesn't happen cool
## [18:00]
so now if you want to avoid this we have to perform this deep copy right we have to not just copy it
by uh address we have to make a new memory address first and then we have to uh like copy the values
okay so not to do that let's say we have this point class point p1 equals to new point
two three right so for p1 now points to this memory location now if you want to copy p2 and ensure
that a memory new memory address is also allocated for p2 itself and it is not pointing the same memory
address for p1 we have to also create a new memory allocation we have to also allocate memory for p2
## [18:30]
and for that we would use the new keyword again and here we would pass p1.x comma p1.y now when we do this
when we do this what id happens is and use a new keyword this is important and use a new keyboard
new means we are allocating a new object and we are allocating a new memory allocation we are
allocating a new memory for this particular object that is p2 now p2 will point to a different memory
location and since you have passed in the p1 values the values would be the same but now both p1 and p2
would be pointing to different memory locations very similar to this y primitive right and now if you go
## [19:00]
ahead and change p1's value to 3 4 p2 will still retain the original value because now their point
they are in different memory locations right p1 has a different memory location of its own p2 has a different
memory location of its own so this in this way we achieved deep copy there are multiple ways to do
it but i just showed you how one of the ways that you can do it right and uh yeah okay so to sum
it up to sum it up in primitive data types right uh whenever you are assigning or copying something
a deep copy is always being done so as a result if you're changing x's value your y's value will
still remain retain the old value but in reference data types if you are not explicitly explicitly
## [19:30]
doing a deep copy just as i did over here right it's what would happen is there would be a shallow copy by
that it means that if you're doing something like a p2 equals to p1 your memory address is copied p1's
memory address is copied to p2 and not p1 value is copied to p2 as a result p2 will point to the same
memory address as p1 and as a result if you change any of p1's or p2's value it is going to reflect on
the other variable as well because because both are pointing to the same memory location so you are just
using p1 or p2 as a reference to change the values over here very similar to what we were doing in c or
c plus plus it is that simple right so are things clear so far
## [20:00]
cool i see 90 of them are clear so no point in wasting time here cool so now if this reference
data type and primitive data type is clear and we will learn like we would have a feel of it as
we go along right i mean we're going to solve probably hundreds or 200s or even 500s of
problems in our entire course so like these things will get bread and butter for us it's going to get
## [20:30]
like it's going to get in our muscle memory right we'll do it day in day out so don't worry if you
not everything is clear to you but you will slowly get there right cool so now let's come here and
again let me just okay let me just clear this out
cool now
how many of you are aware of stl and c plus plus there's a thing called stl and c plus plus right
where you can create a stack you don't need to write a code for stack you can create a queue you
can create a map all these things we're going to see right don't worry uh but yeah i mean these things
## [21:00]
are there in c plus plus right so in java the corresponding uh corresponding package that you have
got or a framework that you have got is called what you call a collection right so within collection
it helps you to create an inbuilt stack a queue right a map uh a set write a priority queue because
imagine you're creating a priority queue in an interview right for solving a something for solving something which is
complex because algorithm is complex in itself and it requires priority queue to solve that problem so
it is not expected out of you to go and create a priority queue for that problem itself right so
you should either you should probably need some inbuilt functions where you would treat the priority
queue as out of box and you would use the priority queue to solve the main problem right similarly for
## [21:30]
a map set right because ideally in an interview no one would expect you to create a map uh by itself
yeah i mean obviously you should know the internal workings of it we will discuss that later but for
now we got to understand that in an interview in a dsa interview or uh in any when we are
solving dsa problems we are not expected to create these data structures from scratch we should know how they work we will see
there but day in and day out we are not expected to create all these on our own right so as a result
we need some sort of framework or some sort of package that will provide us with this inbuilt
frameworks so when you are coding in c++ you the stl is that framework that gives you this out-of-the-box
uh implementations of all these important data structures that would be required to solve these
## [22:00]
problems in java you have the collection framework right so now let's say uh let's take an example of
a set so now in java when you want to write let's instantiate a set or create a new object of a set
you'd write like this so you must have seen right set of integer set because i said i also posted one
video last day of my java collections video i'm not sure how many of you have gone through it but if
you had gone through it uh you must have seen that right if you're not seeing that don't worries you
can check it out later okay so let's say like when we instantiate a set right uh or let's say a stack
let's let's forget that that would be too complex to relate to let's say a stack stack of integer
## [22:30]
stack next equals to a new stack okay and in this way we create a new object of a stack and here we
get out of the box all the methods so let's add one add two you can also peak elements from the stack
i'm very sure you're aware of all these things right in c++ also have this so i think corresponding
method for a c++ stack and stl would be a push right so in java you have got add right uh then you
have peak right that will give you two because let's say if you're adding one and then you're adding
two on the stack you're picking picking basically gives you the top element right uh in c++ this would
be corresponding to our top right at this peak function basically you have a top just the syntax change
## [23:00]
nothing else then if you want to pop out right so it is like stack.pop it will remove this too right
and now if you do stack.peak your top element is is one right so this will return one similarly if you
want to check whether your stack is empty or not there's a method called stack.is empty it returns a
boolean right so you can understand that this is basically just an example working example of how
we can use a stack data structure out of the box where you don't have you don't need to create a
separate stack class uh or a struct if you are going in c and then you don't need to add these
methods at the add method peak method pop method you don't need to implement the stack data
structure on your own right i mean when you would be doing a data structures lab in your college you
## [23:30]
have to build a develop i mean write code for a stack from the scratch that's understandable but when
you're solving these problems no one would expect you and uh to create that stack out of the scratch
right because you would be solving a much bigger and complex problems with stack would just be a
tool to solve that problem right so so therefore if someone writes you with an inbuilt stack and you
can use it but you don't have to worry about hey whether this add method is correctly
implemented or this pop method is correctly implemented right you don't need to worry about this
so there comes your c++ stl or javas collection right so stack is a part of a javas collection
method similarly you have methods for q priority q maps and so on so on all the data structures are
## [24:00]
there so whenever uh you would be trying to instantiate a stack object or any collection
framework object right let's say you want to create a stack of int like and stack that would hold
integer objects it can be of any object right it can be of let's say an object of point class as well
you can also define a stack of point class any custom object that we create that can also happen
right so here you can see when we want to create a stack of stack of an integer int right
we don't write like this you'll see later in the video we'll see later in our post when we go on
go on about learn collection thing book but for now just to give you an insight that why uh why the
wrapper classes are going to important and don't worry what is that class i'm just getting it right
## [24:30]
now okay so we can't write like this stack of int right why we can't write like this no need to go
and no need to get into that as of now right we always have to write like this similarly we can't
write like stack of double we always have to write stack of capital d double right this will these
two will give an error similarly if you want to instantiate uh uh let's say a set right we have
we cannot write a set of int where int being the primitive type we always have to write like this
set of integer if you ever come across collection framework any code in java you would always see
like stack sets always are implemented uh always are written written like this pick any code and you
## [25:00]
will see right so now why is it so is it it is because all these collection frameworks they expect
within these brackets they expect the data type to be of a reference type and not a primitive data type
right again they expect the reference to expect this this data within the data type within the brackets
to be of a reference data type and not a primitive data type okay no need to understand why is it so
as of now you'll get confused so we'll take baby steps but for now just know when you'll be solving
collection we will be using collections eventually right and because we just saw why would we need
## [25:30]
collections because we get all these methods out of the box and what do you not to use these uh
data structures out of the box and not use or leverage the power of the collection framework we have to
understand that we cannot use primitive data type we need a reference data type of this primitive
data type and that's where we have in java something called a wrapper class right now what is a wrapper
class so wrapper class is basically uh basically you can understand a reference implementation of
this primitive data type so for example all these primitive data types has their corresponding reference
type so car let's say this is a small c this is a capital c similarly for int we have an integer with
## [26:00]
a capital i so in wrapper class the first letter is always capital right in primitive type the first
letter is always small similarly for float you have a capital f called a float for long you also have a long
for double you also have a double i mean uh it's just basically for boolean you also have a capital
b while a boolean so the idea is in a primitive the first letter is small you just convert the
first letter to a capital letter and you have the wrapper class that is that is the reference type of
its corresponding primitive type right only for int it is a capital i an integer right and you got to use
these reference types as in in your collections right so and other functionalities are all the same
## [26:30]
other functionalities are all the same but again please remember that these are reference type and not a
primitive primitive right again uh like just wanted to tell this put it out there this wrapper class
thing because you would be requiring it uh uh when you when i would be showing you collections right
uh you don't need to go too much depth into it as of now but just know for a fact that wrapper class
exists right and it is nothing but a reference implementation of all the primitive if i had not
told you this then you would have asked me that hey why are we not writing like this stack of int
and instead we are writing like stack of integer why we are not writing like stack of double but instead we're writing
like this right the wrapper class it is because in collections they say that whatever data type you
## [27:00]
should be using you should always use a reference type and if you now want to use a primitive
data type if you want to use a primitive data type we have to use the wrapper class because
primitive data types are not supported so are things clear so far i mean at least able to get where
where we are getting too cool i see 90 percent of you have understood and again for the rest nine
## [27:30]
percent eight percent or not still not getting you would eventually get there don't worry anyway
it's a lot of information for the first class but yeah
say this is clear this is more about data types right also one thing uh uh in c or c plus plus
what we used to do was let's say for a while condition or any of the fall condition i'm not
getting into what let's for let's let's stick to while only you see inside while uh if you give
any boolean value bool and c plus we have a bool right it used to work right also even if you give
## [28:00]
use to give any integer value this is only for c c plus people who have like have knowledge rest you
guys can ignore so remember if we write while true in c plus plus this will also work similarly if you
also write while one this will also work right in c this is all about c c plus plus because according
to the c plus plus logic inside of while or inside of for condition anything which is boolean or anything
which has a non-zero value is treated as a true in c or c plus right any non zero value is treated as a true
right uh and then uh any zero value is treated as a false so there was this very fun question in my
## [28:30]
very first semester remember uh though not really related to this class but uh there was this question
where uh in my very first semester in c that write a c program right write a program to print your name
uh without using any semicolon so ideally what we would do you would have ideally used the printf
with d and uh i just forgot and see it's been a long while i've actually called it but yeah i think
printf was a command right you guys would know better than me now so printf right but you are used
## [29:00]
to use a semicolon now how would you print your name without using a semicolon so the idea was
use the if condition and then inside the if put this printf with d as a condition right and you know
that if in the if statement it doesn't require any semicolon right even in c even in java forget about
java let's stick to c so in inside if you don't need any semicolon right so now first of all you
have written a code that doesn't include any semicolon so your first thing is done now whether this code will
compile or not yeah it would compile and also print my name i will tell you why first what it
will do is it will execute the function within the if so there's a function so printf will first
## [29:30]
print with the on the screen so my first job is done right second what printer would do is
what printf does is in c it returns the number of characters that is printed so first printf is
executed it prints with d on the screen and now it returns the number of characters that was
being printed on the screen for example this would be one two three four five six so now
this printer function returns six and now this if condition is actually converted to if of six
right so if of six means what it is true right but anyway that doesn't matter because if you
because anyway inside the condition you have nothing but if you wanted to have anything
you could have also done that right so yeah so that that was the hack so instead of writing
## [30:00]
printf and using a semicolon if you want to like uh if you want want to write a program without using
the semicolon what you got to do is you got to put the printf inside an if function right and what
this printer function and therefore the semicolon is not required because you're writing an if function
and uh what this printer would do is you can go and print the riddhi and it will return six because
it returns the number of characters that has been printed on the screen and uh yeah and if you
would if since it's a non-zero value if you treat it as a true value and uh then it will exit out of
the program so it's a compile it's a it's a it's a correctly compiled program and also gives us the
desired output and we don't need a semicolon um i still don't know what is this use case in real
## [30:30]
world but colleges love to give you universities love to give you these type of questions so these
are these are some of the tips and tricks that you can do in c c++ but you cannot do this in java
this program would fail in java because java is a strongly typed programming language strongly typed
programming language right so in java you have clear rules you know within an if or within a while
whenever there comes a condition it should always be of type bool right so in c++ or c right you can
write something like a while of one and it works but in do the same in java it will throw you a compiler
error saying that we inside this while condition we expect we only expect a type of boolean so if you
## [31:00]
want to write like this always write while true and then do is it clear so this is very important because
since you will be using a lot of while for as you go along we in c++ we could have usually used you
know any of the integral values and treated as a it as a kind of a hack kind of a hack right but it's
it's not since java is a strongly typed language because see these things at the end of the day are
confusing you should know okay uh uh c c in c any non-zero value is taken as a as a positive value
right so it is it is like people who doesn't know or doesn't have an understanding of the c they
won't be able to just figure it out right but that so because ideally inside a condition you expect a
## [31:30]
two or four it's not a number right so java goes an extra step and says no we won't allow this type of
hacks because it is very confusing to the someone reading the program and then you would just say
no we would inside any condition be it if be it while be it for we would only accept a boolean
value if it is not a boolean value it's straight away through a compilation error right so this is
also an important thing that you should know there's a small difference in java so if you wanted to do
this the same thing in java uh if you wanted to do something like an if s out ridhi this would have
thrown an error because first of all system out of printer doesn't return anything i guess if i remember
## [32:00]
correctly but it definitely doesn't return a boolean value and as a result this would have thrown a
compilation error cool is this thing clear because this is this is an important concept and you should know this
while writing code
cool 97 cool i think they're good now let's quickly jump um not and i don't want to take much of your
time quickly jump to the next section that is the arrays again we are uh only focusing on the things
that would help you to get started because i know if i start teaching you java right from the scratch it
## [32:30]
would you would get bored in the first place and you are here for learning java so how do you define an
array it's not that different from a c plus plus so if you want to define an array it is basically
like int array new int five where let's say five is the size of the array and now you can and it
is a data type it can be also of long float whatever data type you want to write but this
should be ideally a primitive data type and then if you want to include values error of zero is
equals to one error of one is equals to let's say 15 right if you want to print out this value
you can do it by error of one it will give you 15 right very simple very intuitive similar to c
plus plus not much difference if you want to do error of 10 is equals to let's say 233 this will
## [33:00]
give you an error because this will give you an exception that you call index out of bounds exception
and this is because this is because you have created an array whose size is five right and
uh there is nothing called 10 right because the array size itself five so there is no end index as a
result it will give an index out of bounds and i'm very sure you guys might be knowing uh that arrays
are zero based right so when you are creating an array of size five so the first index is zero then it's one two three four
right so therefore uh to check let's say you want to check whether you have reached the end of the
array or not we would check e okay first one thing couple of uh we will come to that but first let's
## [33:30]
understand a couple of uh functions that these arrays provide so first of all we have to understand
that array is a reference type it's not a primitive thing array itself this array itself is a reference
okay not we don't need to really get into the depth of it but just know this one now that array is a
reference type this this one right uh now uh so now since here we created an array of int we can
similarly go ahead and create an array of float float f array equals new into five right and like
that so couple of functions that you got to know an array so the first of them is f dot length so this
## [34:00]
will give you the length of the array so this will return you five right uh i don't think in c plus plus
i don't remember correctly whether uh you had a function for the length of the area i don't remember
it because i've been out of touch uh but yeah i think java you have this dot length right and this
is not a function right this is an uh okay let's let's not get there because i'm not taught you classes and
methods right otherwise you would get confused right so yeah so if you want to get a length of this array just do
f dot length right now there is also another class called arrays with a capital a with a capital a
right and this array has a couple of utility functions so let's say we want to sort this array
uh so you can just pass f right so let's say we will be created this array right in era
## [34:30]
so if you want to sort this we will just pass arrays dot err uh what is the name of this era
sorry that is that sort that is that sort err and it will just sort the array uh sorry sort
there in a sending comment right and uh what else okay another thing which is different from c plus
plus uh but before jumping there uh let's also let's say you want to create an array here though
we are explicitly uh putting like assigning numbers for each index but let's say we don't want to do
that and we already know that an array is going to be like this one two three four five so you can
also create an array like this int numbers uh is equals to one two three four five you can also do
## [35:00]
like this this is also correct right and this is also correct where you just define the size
right and then you explicitly start assigning values by the indexes and you can like always
access any index by that index value uh but make sure to access the index which is like within the
bounds within the size of the array and the index being zero based and you can also like assign
arrays like this there are other ways to assign arrays as well you can go and read the javadocs but
i think knowing these two would be fine for now okay now another important thing which is a bit
different than c plus plus when it comes to arrays and i think it is important to know so in c or c plus
## [35:30]
plus when you are when you are uh when you are basically accessing an array index sometimes we do now
the error of i right equals to let's say we want to print error of i or something
right so in c plus plus if this i was an integer it worked if i if this i was a long it also worked
for example let's take an example let's say for int i equals to zero i less than n i plus plus and let's
say c out the error of i this is this is correct this is this will compile and give you the correct
output similarly let's say we for some reason we had to take i as long for some reason we would encounter
## [36:00]
such cases it might happen right you might ask that hey why are you taking unnecessarily uh l as long
but within a let's discuss within a course of a problem you would find a come across problems
where you have to define this as long okay in that case also c out error of l uh would also give
you the correct answer but it is not the case in java for java if you write like this for int i
equals to zero i less than n and i plus plus and you do an s out error of i would give you the correct
answer but whenever you want whenever you're using a long right long l equals to zero and so on and you want to s out
## [36:30]
error of l this will give you a compilation error because this array index this array index will only
accept an integer and nothing else so even long would be rejected integer will be accepted long
will reject it right so and it makes sense as well because ideally uh when you are uh playing around
with arrays in in a competitive programming world or a dsa world your array size maximum that you can
assign is around 10 to the power six maximum sometimes 10 to the power seven but mostly it is going to
around 10 to the power six right you cannot have an array more than these sizes and you see both these
10 to the power six and three power seven are less than 10 to the power nine which is which is almost
## [37:00]
equal to the integer range that we saw here right so we saw that integer can store values of around
minus 10 to the power nine two plus 10 to the power nine right so therefore java people thought it
doesn't make sense to support the arrays index of long time because anyway we are not going to store
more than 10 to the power six or 10 to the power seven in the memory so therefore uh let's keep it on the
integer because the value that you can the because we want to go and create an array of size 10 to the power nine
most most most of the time you're going to run out of issues right so i think the the same space where
the maximum that you can create is around 10 to the power six we want that it just gets slightly
## [37:30]
trick right depends on your memory so therefore since this comes in the integer range java says that
when you are indexing an array this index variable should always be your type int and always your
type int and not long right now let's say if you come across cases like i was telling you here you
sometimes you might come across cases where you have taken a long variable you have to take a long
variable and you also have to use that long variable as the array index itself so what then what you
would do right so in that case what you would do is you would you would cast this let's say your long
l so you would just type cast it into an int and use it as a result what will happen is this long
would be explicitly type casted to int right and then it would be it would be of type int and this
## [38:00]
would pass right so is this thing here next we'll read about now we'll learn about type casting just
after these ideas but is this thing clear
yeah
you need also take a look at multi-dimensional
## [38:30]
cool so this is about a 1d array again i'm not really going to the depth of 1d 2d arrays
because i'm very sure you might be conversing with it uh this is not a programming class
this is just to teach you the differences to make you compatible with java so this is how we
define a 1d array right and you want to do the same with 2d arrays what you would do is very
similar to c plus plus int let's say numbers is equals to you would define the array int 2 3
right and then you would do it in the same way as you were doing for c plus plus 0 0 would point to
this let's say this is a 2 by 2 into 3 matrix kind of thing right so this will be this 0 0 so
## [39:00]
this 0 1 2 0 0 would point to this 0 1 2 point to this 0 1 0 2 would point to this and so on very
similar right so you can either create like this or if you want to create like this as well this will
also work numbers is equals to new int and then you can write 0 1 2 this will be your first first row
then 1 2 3 this will be a second row similarly 3 4 5 or whatever this will be a second third row right
and so on okay and also you always think like this that whenever you are getting a 2d array don't get
confused you will always think that this is an array right this this sign means that this numbers this
## [39:30]
numbers is an array is an array so start from the right okay start from the right and take the first
bracket whenever you see there's a third bracket like this this is bracket like this this means it's an
array it's a type array right it's a it's an array of type what all the things that are to the left
so this is an array of type integer array okay so now let's let's again let's rewind let's say we
write int x sorry also you can write like this as well you can also write like this as well these
both are right okay so now let's write like this i generally prefer like this when i'm declaring so
## [40:00]
let's say we are writing like int array of x so this denotes this is a bracket right i take this take
this first bracket out which denotes that x is an array now all the all the things to the left i would
take that would be the type so it is an array and what is the type of the array the type of the array is int okay
similarly now if you write like this integer integer of x right so first x isn't what an array because
let's take the right right most black at first so that denotes it's an array now what is the type
everything to its left so it's an array of type integer array so this ideally means that x is an array of
arrays so x is an array of arrays so consider this is an array so this is index zero this is one and this
## [40:30]
is two and each of these individual indexes are arrays in itself so you can again have indices for this
as well so this is basically what a 2d 2d uh metrics or 2d arrays are right this is nothing specific to
java this is very specific to your c uh i mean programming stuff right and also in some in java
you also have something called a jacked arrays you can read about it but not really important
uh where you can have an array of different sizes when it comes to here it's not really important i
won't recommend it now if i'm not very comfortable also one thing also remember in java you can
instantiate an array it is interesting of size zero yeah so if you want to do x of zero equals to
## [41:00]
something this one compiler header because this has this is a size zero right so you can't do that but
yeah you can initialize it to size zero right so these are just things you need to know but uh in
case if you see it somewhere don't get confused but not very useful uh as of now so yeah this is all
about arrays i don't uh yeah i think this uh so is there any doubt so far
i've talked about the length i think i have talked about the indexing
yeah
## [41:30]
it depends why you have like in dsu won't find any purpose but it uh like uh it has purpose but right
now i i won't recommend going too deep into that i would just recommend to just know the things and
how it works because this class is not about big decimal is a bit different big decimal is where uh
you have a very big so big decimal big integer is basically a very big number which you can't store in
an integer or long and that's where those big integer object or a big decimal object comes in the picture so
ideally basically you store it in a string and perform the from the computation yeah javascript
## [42:00]
also works like c plus plus that's true yeah we would be coding something tonight uh so first of
all is everything clear long area long area is simple right similar to an integer long err of five
equals to new long one two three so see okay let me give you a template it's just similar to c plus
plus here so this would be a data type this would be a data type and this sorry this okay let me write
it again i wrote it wrongly long err equals to new long your size whatever your size it can also be
an n where n equals to five there's no need to hard code it you can also give the a dynamic value as
## [42:30]
well right so this you can replace by int double whatever according to your choice but this part
this part will be constant this will be an array name you can give whatever name you want to right
yeah yeah we would explain type first and then uh we'll jump to some coding right otherwise it
could get a bit boring cool uh we have not covered strings yet uh okay but we'll get into some coding
first type casting
do you want to jump okay let's let's do one let's see another concept and then uh we will see
## [43:00]
let's let's do let's learn one more concept of typecasting and then we will you want to take a
break for one two minutes feel free to do it i think it's been quite a lot of things we learned
or else we can continue
yeah we'll take a break for one two minutes fine let me want to grab a bit of water
yeah sure
## [43:30]
we will resume after exactly two minutes fine
so
so
so
so
so
so
## [44:00]
so
so
uh
uh no not really i don't think uh we can use lambdas in our course but if you want to learn
lambdas there's a very nice youtube video uh on my channel you can go and check it out but covering
lambdas or if you see i mean i would be covering the basics so that you get started with dsa but if
## [44:30]
you want to get into depth uh for your java specific interviews and all i would suggest to go and check
out those videos because uh here it won't be possible to cover in so much depth because we are
not teaching learning java we are just learning dsa right so yeah another thing which i missed
so we talked about this wrapper classes right so uh let's say we have anything in string let's
say string s equals to one two three and we want to convert this into a number so this integer
wrapper class has a method called integer dot parse to int you just pass this takes a string object
and as an end it returns an integer object right so therefore you can like do like this integer x
## [45:00]
equals to integer dot percent right also you can convert an integer variable
into an primitive integer variable right this is this concept this is the concept called boxing
unboxing right so whenever you box whenever you box or wrap
just a second yeah whenever you like wrap a primitive uh type into an reference type or a wrapper class
let's say an ink to an integer this one this concept is called boxing right or wrapping and the reverse
## [45:30]
is what you call unboxing where you have the reference type or the integer that is being unboxed to an
int and this happens automatically example you can write like this let's say integer x equals to three
or new integer three yeah because you have to write like this so index is equals to if you do let's say okay
let's consider this y so we do like this the compiler would not complain and it would print x's value as
three because behind the scenes what the compiler would do is it would unbox it will come it would
## [46:00]
convert this integer it would cast this integer and convert it into an indeed right so this is this
is just unboxing so you can you can like write like this similarly if you do integer dot
parse int right by the method is parsed and not parsed print and you pass a string so this string value
in c plus plus i think you have this atoy function if i'm not wrong so in java you have integer
percent you have similarly have long dot pass long double dot pass double right all these functions take a
string value and they convert into your primitive or in the like basically your yeah you can consider this
primitive data so this you can write like this because this returns an integer type and this integer
## [46:30]
type is unboxed into your primitive data right but yeah the main thing is this function is going to
be extremely important you can whenever there would be a string where you have to pass that string into
a number an integral value or any double value then this this functions are very important the other
parts in double dot possible all of them takes a string function okay you will see more of it in
action don't worry just just do just putting in these things out there so when you do writing code
you don't get you don't feel too alien about it right obviously when you do writing code you would be uh more
confident right cool so now now let's look at the typecasting of it and then we will jump into some
code so in typecasting uh i'll just try to keep things simple not really complicate a lot of stuff
## [47:00]
so let's say you have a byte right let's say let me take an example uh let's say we have a double okay
double x equals to 1.1 and now let's say you're writing into y is equals to let's say x okay so now
this and now if you print y this would print one okay uh
## [47:30]
because you have a double right and when you are trying to
okay we have to type first difference sorry see so this is this is a type double right and
here it is a type int so obviously your int cannot store 1.1 right so this this is going to give you
a loss of data right this this is going to like result in a loss of data and compiler is always
bothered about loss of data so whenever it will find that hey there is a chance of a data loss it will
always complain so therefore when you would do this into y equals to x it will throw a compilation error
## [48:00]
so now you have to explicitly tell the compiler that hey no no no i'm okay with the data loss but i want
it to be we convert it to int so therefore this 1.1 would be converted to one right and then if you
print one y it would be one right so this is what you call explicit casting right because there's a
chance of a data loss when you're converting it from a double to an int or double to a long or a flow to
a int right there's a chance of data loss and it's a compiler which comes in therefore you have to
explicitly mention it as int similarly for long to int see when you have a long right long l equals to
2 okay and now you want to do int x equals to l the compiler would complain why because long can store
## [48:30]
more data than int so when you're trying to convert a long to an integer value the compiler is thinking
hey we are we are converting a bigger variable into a smaller variable there might be a potential
chance of a data loss therefore it won't allow you to do so so therefore you have to explicitly
mention hey no no it's fine i want the data loss it's fine absolutely fine with me but please
convert this long invariant and then the compiler won't like will let it pass or let it go with
the program to run right so always remember whenever you have a chance of a data loss you have
to express explicitly typecast it right explicitly typecast it but let's say now you have int x equals to
two and you don't want to do long l equals to x there you don't need to explicitly typecast it because
## [49:00]
the compiler would implicitly typecast this x into l it will implicitly convert the int into a long
because here it is opposite here you are you're storing a smaller thing into a bigger thing so that
is fine there's a there is no chance of data loss right but when you're trying to store us accommodate
a bigger thing into a smaller thing obviously there's a chance of data loss right so compiler won't
allow that and in those cases you have to explicitly typecast it but in cases where you're trying
to store a bigger thing a smaller thing into a bigger thing that is fine there is no chance of data loss so
compiler won't complain and explicitly implicitly typecast things on your right so yeah that's about it
## [49:30]
also uh remember this other thing let's say we have a short value right short let's say x equals to
one and let's say now we are at we're trying to add two to this number let's say x plus two
right and we are trying to store in another short variable so and now we want to print let's say y
uh what do you think should be the output like just see this tree should it would just tell me
this thing with the compiler pass or would the compiler let it let this program pass or would
the compiler not let this program pass just writing down in chats a couple of you guys say pass
## [50:00]
50 50 50 some of you have already got the correct answer yeah it won't let it pass now why is it so
see in your writing short x equals to one it means that x is of type short and we know that short can
hold a lesser value than it because it can hold a much larger value it can hold around my 10 to the
one up to 10 to the one nine well short can only hold comparatively lesser uh in lesser range than it
so now x is of type short no issues with that now you are trying to add x plus two right
## [50:30]
so x is a short that's fine what is this two what is this new constant the compiler would treat this
constant or any constant as an int right because so so this two so example let's say short x equals
to one short y equals to two short z equals to x plus y and then you print z this is that this is
fine no issues with that because here both x and y you have explicitly defined it as a short variable
so therefore x plus y 3 would be stored in a short variable 3 that is fine no compiler won't
throw any error but here this 2 is a constant value this is not held any variable right so compiler would
## [51:00]
then think that okay this constant is of type int right and therefore this is of
type int this is of type short so now while doing the addition the compiler would x implicitly type
cast it to the bigger uh data type that is in over here because see when you're performing an
operation between a smaller number a smaller data and a bigger data obviously and you want to store
the result the compiler would what it would do is if you store the result in a bigger box right because
if you have a smaller box and you have a bigger box right and you want to like combine these two
boxes to order to store this according to common sense you need a bigger box right so therefore what
the compiler will do is it would treat this obviously it would treat this to zint and therefore while performing the
## [51:30]
calculation it would the result of this calculation would be an int right because again the compiler
doesn't want data loss so therefore if and you have a smaller box and a bigger box you're adding
these two so obviously the compiler was stored in a bigger box so therefore the result of this
operation would be an int so therefore this would fail because now x plus 2 since the result of
this operation is an int and now you're trying to store an int within a short you're trying
to store a bigger box within a smaller box the compiler won't allow it it will think there is a
potential chance of data loss as a result it will throw a compilation error similar to what we just saw so
therefore you should write like this short y is equal to x plus sorry uh short right cast it to
## [52:00]
short and then x plus 2 right so the result what would happen is this would be an int
right and it would be converted to short you're explicitly telling the compiler hey i want it to
be short okay now if you want this to be treated as uh not an int but a long just append an
l to it and then the compiler would treat this two constant as an l similarly when you're writing
1.43 this would be treated as a double but if you want to explicitly want it to be a float you
just have to write f capital f and it would treat the compiler so we should see a couple of these
things when you write the code is this thing cool and i will quickly touch up on java strings as well
## [52:30]
um before we jump into some coding the last half hour we'll keep for a few easy quotes that would
be helpful but yeah let's touch upon strings there's not much to cover so strings in
java this was a revolution when because java when it initially came it revolutionized strings because
people were coding in c c plus plus you know that it was a pain point to code in strings and i'm not
## [53:00]
sure how many of you would know this but this is a very interesting story which dates back to my
college life so i started my coding in c and by that time people who had and i didn't have any coding
language in my board so c was my first programming language in first semester completely new to
programming no idea about how programming works right and then there was a lot of my classmates were
from uh central i was from a state background right i mean west bengal i'm from kulkata so yeah
uh now where people who were from let's say a central board background right they had c plus plus java
some of them had python as well in school right so they used to tell me whenever we used to write
code in c in strings when you write strings code in c they used to tell me here uh c in c is so complex
## [53:30]
uh because uh strings are not very well defined in c uh there are so many there's so much error prone
right uh even if you want so let's say when uh i remember when we used to quote uh strings in c we
have to we have to search this end of the line character right like basically we are not like
let's say you are given a string right in c or uh you don't know the length of the string beforehand
right so you have to keep on checking till you run at the end right so uh in java you don't have
these things even in c plus now you uh they had a string class but what i want to say is java
actually revolutionized strings and strings in java is to operate strings in java is actually very easy
## [54:00]
in c or it was not that so c plus plus later on they had the string class which made life easier
so this string class and the strings in java is almost similar the only difference is this is
small s and this is capital s right so how to write a new string so string s equals to riddhi
right again remember string is a reference type not a primitive type
it is basically an array of characters where each uh is a character right you must be knowing this
right and uh you don't you should not write like you can write but it is not ideal to write like this
new riddhi you should not write like this you should always write string s equals though given
## [54:30]
the fact though given the fact that uh it is uh actually a reference type so you should ideally
use a new keyword to like generate a new string in the memory but this is not ideal it should work
right uh you should always uh define a string constant like this if you want to know more about
why you should not use the string new keyword all the time there's a video on my channel but i would
say don't go and watch it yet i mean it would just complicate it for now just thinking
string s equals riddhi or anything you want to any string you want to define just don't use that
string a new keyword right uh now let's say one to print this string right so what you would do is for
end i equals to zero i less than s dot length and please note there's a difference between this array
## [55:00]
length and strings length arrays length is not a function it's a member field so that is why we
don't have this opening bracket but strings length is a function it's a member function that's there
inside the string class and you would learn about oops classes objects these things will get more
clear but for now always remember era dot length never put it's not a function so don't put brackets
but length inside for string is a function so always put a bracket because you are making a function call to
calculate the length of the string and here in c plus plus what you what we used to do we used to see
we used to write c out s of i that would print the individual character in that particular string
## [55:30]
right here in java you have you have to just write a separate function for this this doesn't work so
you have to write s of s dot care at and your i that is a particular position so in java you cannot
write s of i this would give an error you can do this for arrays but for strings class you cannot do
like this you always have to write s dot care at care at is a function c is small a is capital right so
s dot care at i and this will print the but that content of the string right so for example if this
is the index 0 it will print r if it is index 1 it will print 1 basically this will go around printing
the string length right um okay another thing is let's say two more important functions which i
## [56:00]
should talk about let's say i have this right now i want to create a string or let's say which will
be ddhi right so i want one one i only want this part of the string so i want to basically create a
substring out of a string so there's a function for this so let's say this string s is stored inside
this so we can do s dot substring the starting point from where we want our substring to start
so the starting point is 0 1 2 so we will provide 2 right and so basically this is the substring
function says give us the starting point and give us the ending point plus 1 this is important guys
so why ending point plus 1 because this end is not inclusive so this start is inclusive that's why
## [56:30]
we write like this but this end is not inclusive so therefore if you want let's say 0 1 2 3 4 5 right
so if you provide 5 here it would not consider the fifth index so what you do is it will start from
2 so it will print it will take d it will take d uh 2 3 4 h and it will not include 5 which is wrong
so therefore always when you want to create a substring from start to end inside the substring
function always pass start and n plus 1 because remember that only this n plus 1 won't be considered
## [57:00]
one index less than till one number one index less than that would be considered so therefore always
remember that first substring always pass start comma n plus 1 because the last the end the exact
index which you pass is not considered right because i think inside this substring function what they
have done probably is for int let's say position equals to start position less than end plus plus plus
something like this these are done and then inside this they have done the copied logic copy logic so
therefore this end is not counted and therefore they always advise you to pass n plus 1 inside instead
of the exact position which you want and this s dot substring will return you another string object
## [57:30]
s1 where if you print this this will print to dbh right this is the substring class in a caret i have
already discussed and what else also let's say if you want to compare two strings like s1 is equal to the end
s2 let's say is equal structure so if you do s1 equals because s2 this will give you a wrong answer
because this will be basically checking the equality of the reference which is not ideal you want to do
because you want to check the equality for the contents of the string so for that we have an equals method
## [58:00]
s1 dot equals s2 when you use this equals method this basically checks the contents of this true string in
this case it would be false it returns a boolean value okay so always remember when you are doing
when you are checking for equality for integer character boolean long right you can use double
equals two because these are primitive data types so double equals two will always check for value
they won't check for reference but whenever using a reference data type and you want to check for value
always use the dot equals method here string is of type reference as i told in front told in the
front of the video i started the start of the video so it always equals the dot equals method
where it says s1 dot equals s2 so one string you put here and one string you put here everything
## [58:30]
clears so far let's take a pull before we jump into some code
so what we have covered let's see we have covered strings in java we have covered quite a bit today
we have covered strings arrays type casting reference primitive types uh what else i want to cover
casting is also important math function probably we'll do next time
## [59:00]
yeah let's do a couple of questions
language though when it comes to obviously i would say java hands-on it's the best language to learn oops
which topic uh strings yeah see in strings in when it comes to equals always remember if you want to
compare the contents of two strings use this as uh use this equals method instead of doing like this
this is wrong for now just follow this don't need to get into too much of depth
yeah i will teach you teach manipulation manipulation is a very important topic i would give you the
syllabus just give me a few like give me some time i am preparing the syllabus uh i i would give you
## [59:30]
the syllabus but first let's get on to this uh initial couple of classes because i was not really
ready to teach you the basics of java and all but then i understood that it needs to be covered it is
important uh so yeah once you get into the after three or four classes once you get into like the
structure where you start from arrays strings and then we would i would give you the syllabus but
everything would be covered whatever is asked right arrays is there we have strings we have sorting we have
we have obviously recursion which we covered and then once we learned we are only learned recursion we
would we would get into backtracking we can get into dp we can get into trees trees there are bsts
## [60:00]
and b tree binary trees a lot of things a lot of things
Thank you.
## [60:30]
In sorting, we have cyclic sorting, we have merge sorting, there are individual questions
that we will solve on each of these, then there is quicksorts, quicksorts, inside quicksorts
## [61:00]
also have questions, right, that I would cover, so yeah, yeah, yeah, immutability of strings,
it's not confusing, I would give you a video in case you're interested, let me see if I
have that video, just go to my channel, you can find it on YouTube, and there I have covered
a couple of Java concepts, if you're very interested, you can see it, but people who are not very
conversing with Java, don't go and watch it here, I don't want you to confuse you.
## [61:30]
I'm not able to find the video, but yeah, you would find it in my Java playlist, okay, if
you're interested.
Okay, cool, let's now stop this, and let's jump into a bit of coding.
Okay, let's jump into a bit of coding now, so sharing screen, which now, which problem
we should, we will take very easy problems, yeah, we'll take very easy problems, just to
get you familiarized with Java, able to see the screen, yeah, so this is a problem, I mean,
## [62:00]
it's a very easy problem, where you are given an array, no need to go to the problem and waste
time, I'm telling you the problem, just to save out your time, and let's test you, I don't
think any company is going to ask you this question, these have asked you, Adobe and Amazon, okay,
Amazon is asking such easy questions these days, anyway, so, I mean, I don't think you, there's a high
probability of you getting asked this question, because it's a very extremely easy question,
where, basically, it says that you have, you're given an array, right, and you have to basically
## [62:30]
return the count of those numbers, which are greater than target, right, or greater than
equals to target, so, basically, the story is like, there are employees in a company, where
each employee has worked for this number of hours, so, every element in the array is basically
denotes the number of hours that element has put, that employee has put, now, you, now,
you have a target, like, the company has set few target hours, that their employee needs
to full pay, at least it needs to full pay, so, now, this requires, now, this program,
or this question asks you to return the number of employees who met or exceeded this target,
is this question clear, quickly, these are easy questions, so, let's quickly take a poll,
## [63:00]
why this question is not clear to 14%, it's such an easy question, okay, see,
Thank you.
## [63:30]
Thank you.
## [64:00]
I mean, see, you're given an array, right?
And all you got to do is, you got to say, okay, how many numbers in this array or how many
elements in this array is greater than equals to this target?
That's it.
Nothing else.
It's that easy, right?
## [64:30]
So what we would do is, we would loop through this array.
So you would write the Java code.
First, we'll take a count variable.
Okay?
Now, please note, right from the first class, how am I writing code?
I am not writing like this.
This is wrong.
This is not readable.
This is better readable, right?
I'm now not writing like int c equals to zero, right?
I'm giving proper variables name, variable names.
Now, these variable names for you, it might be, you might think that there's a better name.
That is fine.
But at least try to put in an effort.
It should show.
It should not write like cc or something like this, right?
Which people generally does.
So yeah.
Int count equals to zero.
Now, what we'll do is, we will loop through this array, right?
## [65:00]
So for int, i equals to again.
I'm not writing like this.
I'm writing, giving a space.
Learn these things.
This will make your code better looking and better readable, and your interviewer will
appreciate you as well for this.
Int i, you see, again, I give a space.
Equals to zero.
I give a semicolon.
Now, I again give a space.
I'm not, I could have written like this as well, right?
I could have written like this as well, right?
I could have zero, i less than hours dot length, and i plus plus.
This looks better, or this looks better, where I put a bracket, a space, space here,
space here as well, right?
Space here as well, right?
Now, this looks much more readable, right?
Because it's much more spread out, okay?
Now, I need to take the element.
So, I need to, let's say, if powers of i, right?
If it is greater than, equals to target, right?
## [65:30]
Again, I'm not writing like this.
I'm writing like I'm giving a space between the operators.
Please don't give a space between this, otherwise the compiler will show an error,
because the greater than equals to is one operator in itself, and the compiler doesn't
expect any space.
So, just remember that.
Don't do this mistake.
But yeah, within variables, you can definitely do it.
So, if powers is greater than equals to target, what we'll do is, we'll just do count plus
two.
Again, I'm not doing this.
I'm putting a space to make it more readable, right?
And at the end, I will get an account.
That is it.
Nothing else.
So, I'm going down to the code.
This should run.
And yes, it is accepted.
Now, if it is clear to you, I'm very sure this should be clear to you.
## [66:00]
Let me teach you another very easy, not easy, another new concept in Java.
I'm not sure.
I definitely have it in C++.
But I think this came late in C++, but this came in Java earlier, right?
Because C++ has also made a lot of changes after looking at Java, right?
So, here, instead of writing like this, because, see, do you really require
the index, the array index here, over here?
No, right?
You need the array elements.
So, instead of writing like this, instead of writing like this, I would just comment it
out, okay?
We can use something called a for each loop, where basically, instead of doing this, I
call zero, and then accessing each element with that particular index, what we can do
## [66:30]
is, we can simply write int, however, from hours.
This is what you call a for each loop.
So, basically, what it does is, the compiler would convert this, behind the scenes, into
this.
So, consider it like this.
At every iteration, it will give you this element.
That's it.
Here, you are doing I++, I less than hours.lend, I equals zero, and then you are accessing this
element as this.
The compiler, you don't need to do this.
The compiler, the Java compiler would implicitly convert this code into this line of code.
You don't need to worry about it.
All you need is this element, right?
So, what you do is, you are saying that, okay, from this array, give me each of this element,
## [67:00]
and now, you would take this hour, and you would check if hour is greater than equals
to target, or plus, that's it.
Run this code, submit it, works, right?
So, you see, this part of the code is way more cleaner than this part, isn't it?
Because the number of lines that you wrote is less, right?
So, here, what we did was, this is what you call a for each loop, where instead of writing
like this, and accessing the elements based on the index, you just get rid of this index
logic, and you just tell, say, to the compiler, with the column, that, hey, give me each
of the elements, one by one, in each iteration, give me each of these elements,
## [67:30]
one by one, from your array, and I would use that element to do my computation, I don't
need to care about the index, right?
So, whenever, whenever inside a fault loop, you just need the element, and you don't care
about the index of that element, always use a for each loop, but when you do care about
index, right, there would be certain index, there would be certain instances, where you
would care about the indexes.
So, like, for example, let's say you probably needed a condition, like, let's say, if i
mod 2, index is even, then only you would do something, then you have to do like
this, then you cannot use a for loop, for each loop, because you can see, in for each loop,
you don't have access to that index, you have no idea to understand what is this, you have
no way to figure out what is the index of this particular, of this particular number, right?
## [68:00]
Another thing is, let's say you want to change the context and contents of this array, for
example, let's say if I want to do something like hours of i is equal to, let's say, something,
something, let's say 2, right, or 3, you want to change the value of that particular area
or particular index, then also you cannot do for, use for each loop, because if you do
something like this, hour is equal to 2, this won't have an effect on the original array,
right, because this integer is basically a copy, right, so it's a deep copy, so therefore,
if you change this variable to 2, it won't have any reflection on the array, so you can
just do that, just to check, so let's say we do this, and then we print arrays dot, let's
## [68:30]
say, let's say, let's say, let's say, let's say, you want to print this array, you would
either, let's say, let's print this array, so all we are trying to do is, we want to
## [69:00]
print this array, okay, so we want to print this array, and I'm just going to say, system dot,
how dot printl print, how was I, so here, what we did was, we took each of the elements
in the array, and we changed its value to 2, so let's see whether, now, after this, after
doing this, after running through this loop, whether all elements of the array is 2, or
## [69:30]
it is like the previous value, it returns the previous value, okay, let's return something,
right, let's return the count, let's forget about this program now, let's try to run, it
will give wrong answer, that's fine, but you see, if you see this array, std out, it prints
the array in itself, right, so there's no change, so therefore, you can see, if you're
using for each loop, and you want to change the contents of the array, you don't have
that power, you can't do it, right, because if you're trying to change this hour's value
to 2, since, I mean, you are just changing this variable, hour, right, but you're not changing
the array contents itself, if you want to do such an operation, if you want to, let's say,
change all the value of the contents of the array to 2, then you have to take, use this
## [70:00]
indexing, and you have to do this, you have to change, you have to take, you have to point
to that particular index, and then you have to change the 2, now, if I go in on the code,
you will see every value.
You will see every value.
You will see every value.
## [70:30]
So, if you want to change the 2, then you will see every value.
So, if you want to change the 2, then you will see every value.
So, if you want to change the 2, then you will see every value.
So, if you want to change the 2, then you will see every value.
So, if you want to change the 2, then you will see every value.
So, if you want to change the 2, then you will see every value.
So, if you want to change the 2, then you will see every value.
So, if you want to change the 2, then you will see every value.
So, if you want to change the 2, then you will see every value.
So, if you want to change the 2, then you will see every value.
## [71:00]
So, if you want to change the 2, then you will see every value.
So, if you want to change the 2, then you will see every value.
You see, now everything is changed 2.
So, please remember, when you feel that you don't require any index,
then feel free to go and use the for each loop.
But remember, when you use the for each loop, you don't have access to that index,
and when you don't have access to the array index, you cannot change the contents of the array.
Right?
Only use the for each loop when you don't require the index of the array,
and you only just need to work with the values of the array one by one,
## [71:30]
and you don't need to change the values of the array.
When you need to change the values of the array, or you need to have access to the index of the array,
you need to go to this conventional way.
But when you just need the elements of the array,
then you can go to the for each method way, just what I did for this particular program.
Is it this thing clear?
Yeah, I mean, memory architecture is all about Java, JVM and JRE and all those things.
Those are from a development perspective, you don't require that indication.
I mean, it doesn't make sense.
It doesn't make sense.
But yeah, you can read about it.
I think 97% of you are with this.
For each is something you are going to use a lot.
## [72:00]
So you should be...
Not really, not really any performance impact.
So at least in terms of DSA, there's nothing.
Right?
But now just consider in terms of DSA, DSA problem solving.
Right?
So yeah.
This is done.
Let's solve another problem.
Another problem related to arrays.
Let's see where was this problem asked.
This was asked a couple of times in Amazon.
But it's an easy problem.
So here we are given a...
So we solved a 1D array problem.
Right?
Now we are going to solve a 2D array problem.
So this 2D array problem says that...
You can read the problem.
But what exactly this is 1672.
Lead code number 1672.
So what exactly this says is...
## [72:30]
It's a 2D array.
Right?
And you need to sum up each elements.
Sum up...
Sum the elements of each row.
Right?
So for example, you see they have summed up 1 plus 2 plus 3 equals 6.
So what exactly this says is...
It's a 2D array.
Right?
And you need to sum up each elements.
Sum up...
Sum the elements of each row.
Right?
So for example, you see they have summed up 1 plus 2 plus 3 equals 6.
For second, they have also summed up 1 plus 2 plus 3 equals 6.
For second, they have also summed up 1 to 3 plus 2 plus 1 equals 6.
And at the end, what you need to do is...
You need to take a max of each of these rows.
The max of sum of each of these rows.
And then you got to return that max sum.
So for example, max of 6 and 6 is 6.
## [73:00]
Let's take a look at this.
1 plus 5 is 6.
7 plus 3 is 10.
3 plus 5 is 8.
What is the max of each of these rows?
Max sum of each of these rows.
That is 10.
So return 10.
Right?
Now they are given a story behind it.
They say...
Each row denotes the customer's wealth.
You have to find out what is the maximum wealth of a particular customer.
So for that, what you have to first do is...
You have to traverse the entire row.
Calculate the total wealth of that particular customer.
Right?
And you do this for all the rows.
All the customers.
And then find out which customer is the richest man.
This is the story.
But at the given.
But I do have to do this only.
Similarly, for this, 287 is the sum.
If you do the sum, it's 17.
If you do this, this is like 7 plus 1, 8 to 11.
## [73:30]
So 17, 11, max 17.
And 9 plus 1, 10, by 15.
So 17 is your maximum.
Right?
So basically, maximum of row by sum.
It's as simple as that.
Is this thing clear?
Yeah, I will explain.
I mean, again, we are using...
Going to use for each year as well.
So you would figure out here.
But is this question clear?
Next day, I think this is going to be the last problem.
Next day, we are going to touch on a couple of string problems.
And I would cover one more 2D array problem to start off with next day.
Then we would cover a couple of string questions.
One easy string question.
And one very important string question.
And one very important string question.
And one more 2D array problem to start off with next day.
Then we would cover a couple of string questions.
## [74:00]
One easy string question.
And one very important string question.
So next class, I'm going to actually cover an interview problem.
And that is a very interesting problem.
So that is frequently asked in interviews.
So yeah.
Next class, I'm only going to keep on problem solving.
I was thinking of starting, oops.
But I think it would be better not to start it just now.
Let's focus on a little bit of problem solving for arrays and strings a bit.
So that you get familiarized with the syntax.
Instead of throwing out a lot of theory, I think that it's better that you put that theory into practice.
Get accustomed to it.
And then again, learn a bit of theory.
So that would be better.
This problem is clear, right?
I mean, I was expecting around 99% at least to understand this question.
Because this question is that simple.
## [74:30]
But yeah.
So again, basically, all you got to do is you got to basically understand.
Okay.
So basically, you got to figure out that what is basically some of each of the rows, each
of the elements in the rows, and then you have to take the maximum of that rows, right?
Very simple problem.
Nothing much to it.
So what we'll do is, again, we would use a for each loop.
Why would you use a for each loop?
Because here we don't require, there is no concept of indices, right?
We don't need required to access the index index of the array, right?
Also, we are not changing the contents of the array.
So no indexing is no accessing of indexes required, and we are not changing the contents of the array.
## [75:00]
So therefore, we can easily go ahead and create a user for each loop.
So we'll write accounts, and here we will access each of the customer accounts.
Now, what is the data type of this account?
It is of type int array, right?
Because as I said, in a 2D array, each of this is an array.
So this is a 2D array.
This account is this entire 2D array, which is an array of arrays.
With each individual element, you see, each individual element is an array itself, right?
So therefore, the type of this account is an integer data type, right?
Now, what I'm going to do is, I need to take a sum of this array, okay?
Here, we are also going to learn two more things.
One is, we need the maximum width, right?
## [75:30]
So maximum wealth is equal to zero.
Here, zero works.
But we could have also wrote, like, int maximum wealth is equal to integer dot min value.
Like, initializing your maximum to the least minimum value possible.
In C++, I think you have something called, I don't remember, I think there is something called int mean or something, right?
If I'm not, if I remember correctly, I have to check.
But in Java, you have integer dot min value, which gives you the lowest possible value in integer.
Similarly, you have got long dot min value.
I also got integer dot max value.
## [76:00]
And you also got, this would be important when you would be trying to find the minimum, right?
Minimum of an array or something.
Similarly, you have got long dot max value, right?
Here, since all the numbers are positive, so therefore, just initializing your maximum wealth to zero is fine, because the least number that can be possible is zero, right?
But yeah, if you are trying to find out a maximum of an array, where you also have negative numbers included as well, and an answer can be negative as well.
In that case, you should have initialized it to integer dot min value, right?
Just to show you how to write that in Java.
Okay.
Now that we have got our maximum wealth equals to zero, what we would do is, we will first take the sum of this array.
We will first calculate the sum of this array.
So, int sum, initialize the sum equals zero.
Now we have to calculate.
## [76:30]
Basically, we have to take this account, this account array, and we have to calculate the sum of this array.
Again, can we use a for each loop?
Yes.
We don't need, we just need the values of that array.
And we don't need the, we don't need to change the contents of the array.
We don't need to change, access the indices of the array.
We just need the values.
We just need to work with the values.
We just need to add the values.
As a result, int wealth, in from account, right, sum plus equals to wealth.
So now I have got the sum of wealth for each individual customer.
Now what I would do is, I would just try to take the maximum.
So my maximum wealth is equals to math dot max.
This is the function in Java inside math package, right?
## [77:00]
That is your current maximum wealth and the sum that you just got, right?
In C++, this I think you have a max function and a min function.
In Java, that same function, you have to write like this, math dot max, right?
And once you are done with this, come out of this loop and return the maximum wealth.
That's it.
Here also we learned two more things.
One is integer dot min value max value, those things.
We also learned how to calculate the max of two variables in Java.
Similarly for min, it will be math dot min, right?
This will be essential when you are trying to find out the max of an array, min of an array.
And obviously we saw a 40 loop in action inside a 2D array.
So let me go and run this program.
## [77:30]
Now what is the compiler error?
Okay, this is accounts.
Oh, sorry, this is account.
Cool, this is accepted.
Let me go ahead and submit it.
This is accepted.
Cool.
Okay.
Is this clear?
Is this code clear?
Is for each clear?
Whatever.
Things that I taught you.
Are everything clear?
Any doubts?
It's a good time to ask because I don't think we have time to solve other questions from here.
Next class, we are going to continue.
We are also going to solve a couple of questions.
We are going to solve a couple of questions.
## [78:00]
But next class, we will also solve one or two actual good questions.
I would say.
It's in 87%.
I have answered this.
We are going to solve a lot of questions.
Don't worry about that.
See, someone was asking about dry run.
So what we are doing is this is a 2D array, right?
So we are traversing.
So let's say this is a 2D array and we are traversing each element of this 2D array.
Now when you are traversing each element of this 2D array, what you would get?
## [78:30]
You would get an array again, right?
That is one, two, three.
Now you have to sum this array.
So what you would do is, this part is all about summing all the elements of a 1D array,
right?
So that's what we are doing.
We are taking each well from an account and we are summing it out, right?
Now once you have got the sum, you have got the sum, we now need a max of all the sums
of this individual array.
So that's what we are doing.
It's basically finding out max of an array.
So we are doing maximum build that we have already initialized, a max of the maximum build
and the sum that we just calculated from here.
That's it.
It's that simple.
No, mat.max is fine.
I mean, it's not, I mean, you're getting things out of the box.
## [79:00]
Why would you need to complicate things?
Yeah, class is done.
Lead code problems and contracts should do because even when I cracked Google, I was not
doing CT.
So yeah, I think lead code, if you know to use lead code effectively and if you cover all
the important topics, then it works.
So I am working in Google right now.
I had worked for Amazon and Salesforce before.
Salesforce was a very less stint, just for nine months.
But yeah, Amazon, I was for two years.
## [79:30]
I started with a service based company.
I was there for one year.
Then I joined for Amazon for two years.
And meanwhile, I was in Salesforce for nine months and then I joined Google.
I'm in Google Cloud.
You can go to my channel, Sankeet.
Everything is there.
Google interview experience and everything that goes out there.
I don't want to talk about it in this class because there's a lot more about learning
years.
Yeah, in Google we write Go mostly.
Even in Google for the last nine months I have worked mostly in Go.
Even I am out of touch with Java a little bit.
But right now I'm working in Java.
## [80:00]
Just started.
Next project we will be doing in C++.
So in these big tech companies, we are not language agnostic.
We are just thrown up a project.
And whatever be the language, we just start to learn it within one or two days and start
working on it.
I mean, that's why I was saying don't get very focused on the language part because when
you will be joining these companies, these companies will hardly give you time to learn a new
language.
If your fundamentals are correct, the switching between two languages is just like switching
of syntaxes.
It should be that easy and smooth.
So you saw with Java, right?
There is nothing much difference.
Not much difference.
Let's say for Go.
I had no idea about Go, right?
And the syntaxes.
But I learned Go a little bit.
## [80:30]
Contributed.
Yeah.
That's how it works.
Cool.
Great.
I think.
Yeah.
I mean, yes.
I mean, anything that you are making a project on, you would be drilled on it.
Cool.
So I think, yeah, that's a good poll actually.
Is the pace fine?
Perfect?
Slow?
Should not be fast.
But I think some might find a bit slow.
Because people who already know Java, this would be very basic for them.
## [81:00]
But the next class would be a bit more interesting.
We would be covering more questions.
We would start with some easy questions.
We would focus a bit more on string.
And we would solve a couple of actual interview problems.
Because now that you know a lot of things.
So, yes.
You are good to solve a few more problems.
So next class.
Yeah.
Feel free to try that.
Cool.
I think.
Good night, guys.
I think we can end this session now.
We will see you on Monday.
And till then, have a great weekend.
Cool.
And yeah, give me some time.
Any more questions?
Like, yeah.
I just started two things.
I'm also ramping up.
So good night, guys.
Bye.
## [81:30]
Thanks.
Bye.
## [82:00]
Bye.
