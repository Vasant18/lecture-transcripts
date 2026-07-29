# Week 22.2 - DSA | (Part 1) Pointers and Memory Management - II | 11/06/2026

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
Thank you.
## [01:30]
Hello.
Hello.
Hello.
Good evening, everyone.
How's everyone doing?
All good?
Hello.
Hello.
Hello.
Hello.
Good evening, everyone.
How's everyone doing?
All good.
Hello.
Hello.
Hi, Harry Potter.
Hi, Draco.
Where I can find all previous lectures.
So from where you have purchased the course, classics, right?
You will find all lectures there.
You will find all lectures there.
Just go to my profile section.
You will find everything there.
Can we start with linked list?
Yes.
So we'll start in the later half.
So we have some things.
We have some internal that we should know before we start linked list.
Because what happens generally is that people study linked list.
But they do not know that why the hell I'm studying linked list.
What is the point of this?
Okay.
We'll understand it deeply that why linked list is important for us.
Okay.
Good evening.
Good evening, everyone.
We're in the same aspect.
Okay.
## [02:00]
So if you guys feel you can start, you want to start with linked list, I can, if you want,
you can drop off.
You can watch the recording.
I'll see you in the next video.
So we'll see you in the next video.
So we'll see you in the next video.
So we'll see you in the next video.
So we'll see you in the next video.
So we'll see you in the next video.
So we'll see you in the next video.
So we'll see you in the next video.
So we'll see you in the next video.
So we'll see you in the next video.
So we'll see you in the next video.
So we'll see you in the next video.
Okay.
We'll understand it deeply that why linked list is important for us.
Okay.
Good evening.
Good evening.
Good evening everyone.
We're in the same aspect.
Okay.
So if you guys feel you can start, you want to start with linked list.
I can, if you want, you can drop off.
You can watch the recording after the class.
Okay.
No motivation today.
## [02:30]
So I have no motivation today.
Today's like a hard topic.
So we'll learn.
To learn hard things, you don't, you should not need any motivation.
That is what people don't want to do anything.
Okay.
So can you guys see my screen?
Is my screen visible to everyone?
Yes.
Good.
Good.
So let's start with some basic questions.
Let's do a quick revision.
What we have learned in the last class.
Okay.
So let's tell me one thing.
Let's say I have, I'm writing a main function here.
And in the main function, we have variable X as 10.
Okay.
I pass this X into a function.
If I come back and print this.
Okay.
And in this function F, we receive this integer X.
## [03:00]
Okay.
And here we do X plus plus.
Guys, in this case, what will be our output?
Will it be 10 or will it be 11?
Yes.
This will be 10.
This will be 10.
Why?
Is this pass by value?
Or is this pass by reference?
Or is it pass by address?
What is it?
Yes.
It's pass by value.
We're just passing the value, right?
It is just simply pass by value.
It is pass by value.
Okay.
What if guys, if we want the value should actually change.
If we wanted the value should actually change.
In that case, what change we should make here?
What we should do?
Should we pass by reference in this case?
Should we pass by reference?
## [03:30]
Yes.
How do we pass by reference in this case?
Do we make any change in the main function?
Do we make any change here?
No.
No change required here.
We just put one ampersand here.
We just put one ampersand here.
This is like pass by reference.
This is pass by reference.
This is pass by reference.
This is pass by reference.
Okay.
I'll come to pass by address in a bit.
But I think everybody remembers this from the last class.
Yes.
All good.
Great.
Okay.
Let's move to the next question now.
Let's say in the main function.
Let's see how many of you remember this.
In the main function.
If I create one variable int x equal to 10.
Okay.
Now let's say we want to pass by reference.
Do we make any change here?
Do we make any change here?
No.
## [04:00]
No change required here.
We just put one ampersand here.
We just put one ampersand here.
This is like pass by reference.
This is pass by reference.
This is pass by reference.
Okay.
So we create one variable int x equal to 10.
Okay.
Now let's say we want to print the address.
You want to print the address of x.
That's what we can use to print the address of x.
Yes.
Perfect.
We can do cout, cout ampersand x.
So let's say when we create this variable.
So when x equal to 10 got created here.
Right.
It had address 100.
So this 100 got printed here.
## [04:30]
This 100 got printed here.
Alright.
Next thing.
So we get the address.
Okay.
One more thing.
We have one variable x with us.
We have one more variable y with us.
Y is ampersand y is x and in z equal to y.
Right.
Okay.
Now let's say we want to print address of x, address of y and address of z.
So I'll give you some options.
Try to think which of them can be the correct answer.
Let's say the first option is 100, 200, 300.
## [05:00]
Second option is 100, 100, 200.
Third option is 200, 300, 300.
Fourth option is 100, 200, 200.
It's out of these four options, which can be the correct answer.
Which can be the correct answer.
Second option.
Sure.
Yes.
Why second option?
Because if you look here, if you draw the memory diagram, what will happen?
When you create one variable x equal to 10.
So this thing will get created.
This thing will get created.
Yes.
Perfect.
Then when you write this part, this creates.
Does this create any new variable?
Does this create any new integer in the memory?
No.
It just says the existing memory, which is x right now, that is at 100, can also be named
## [05:30]
as y now.
It's just given one more name to the same memory location, to the same memory location.
Then we do z equal to y.
So in this case, will any new integer be created?
Yes.
It will get created because there is no reference.
So there will be a new integer that will get created.
Right?
So we get here, z value will come out to be same.
That is, value will be copied.
Right?
And address will be surely different than this.
Will be surely different than this.
## [06:00]
I hope everyone is clear till this point.
We have done this in the previous class.
Already.
Right?
Okay.
Good.
Next thing.
Next thing is, let's say now we want to, now we want to store this 100 in some variable.
Right?
Let's say we have this code.
Now we want to store 100 in some variable.
Okay.
So till now we have written this code.
Int x equal to 10.
Because we need to store this 100 somewhere.
So can I write like this int ptr equal to address of x.
Like will this syntax work?
Will this work?
Yes or no?
No, this will not work.
When this will work, we should put a star here.
## [06:30]
We should put a star here.
We should put a star here.
Right?
We should put a star here.
Now we will be able to store.
Now we will be able to store.
Now we will be able to store.
Now we will be able to store.
This 100 in this ptr.
So 100 gets stored here.
Right?
And because a new variable is being created.
Right?
A new variable is being created.
It will also have some new address.
Let's give it address as 200.
200.
Okay.
## [07:00]
Alright.
Now let's try to print some stuff.
Let's try to print some stuff.
Yes.
Can you tell me if you want to print this thing?
If you want to print this thing?
How can you print that?
Can you print that?
Can you just do cout x?
Will that print 10 for you?
Yes.
That will print 10 for you.
If you want to print this 100.
Now there can be two options.
Either you can do cout and percent x.
That is the address of x.
So this will print this 100 for you.
Or you can directly print this address from ptr also.
From ptr also you can just do cout ptr.
So cout ptr will give you 100.
## [07:30]
This will give you 100.
Okay.
And now if you want to print this 200 by any chance.
Okay.
How can we print this 200?
It is nothing but the address of this ptr.
Right?
You can just write.
See how?
And percent ptr.
That's it.
So the first line will give you 10.
It is just x.
Just ptr will give you the value that is 100.
Return into that.
Address of x is 100.
So it gives you 100.
Address of ptr is 200.
So to store address in a variable we need pointer site.
We use something known as the concept of pointers.
## [08:00]
So pointers are nothing but are variables.
But special variables that are used to store address of some other variables.
I hope this code also makes sense to everyone.
Right?
Okay.
Alright.
Now let's say guys, let's say one thing.
We just let's say address.
We have address with us.
And from address.
Let's say if I give you 100.
I need you to decode the value at 100.
From address you want to reach the exact value.
Okay.
Now let's say we have address with us.
And from address, let's say if I give you 100.
I need you to decode the value at 100.
From address you want to reach the exact value.
So in this case, what can be used?
## [08:30]
So in this case, you know, PTR is what?
PTR is 100, right?
So can you print the value at 100 using this PTR?
What can we use here?
What can we use here?
Yes, perfect.
We can use the dereferencing operator.
So to print 10, you can do this also.
You can do C out star PTR.
What is meant by star?
Star means value at this PTR.
What is PTR?
PTR is 100.
So value at 100 would be value at 100 would be this 10.
So this 10 gets printed.
This 10 gets printed.
This 10 gets printed.
## [09:00]
Yes.
Is this part also clear to everyone?
I hope now you guys should be comfortable with this star and ampersand rate.
It's not that difficult.
Yes, you are saying?
Okay.
So Ravinder has given us a question.
Let's try to solve that as well.
Okay.
So Ravinder has given us a question.
Let's try to solve that as well.
Okay.
So Ravinder has said, sir, what if we do value at address of PTR?
Can we try solving this?
Let's do it.
So first this bracket will be resolved.
So it is address of PTR.
What is address of PTR?
It is 200, right?
So we need the value at 200.
So at 200, we have 100.
## [09:30]
So this will print 100 for us.
This will also print 100 for us.
This will also print 100 for us.
This will also work.
Okay.
Looks good.
Everything looks good.
Okay.
Amazing.
Now it's like a very tricky question.
I have asked this in the last class also.
So, can you tell me how much space or what will be the size of this integer variable?
How many bytes this integer will take?
Let's see how many of you remember this.
Yes, it will be 4 bytes.
## [10:00]
It will be 4 bytes.
It will be 4 bytes.
It will be 4 bytes.
Okay.
Okay.
So what about this PTR?
What about this PTR?
How much or how many bytes this PTR will take?
Yes, this will be most likely 8 bytes.
This will most likely be 8 bytes.
Okay.
Let's say we want to create maybe a pointer for something else.
Let's say I have some variables with me.
Let's say we have 1 int a equal to 10.
Okay.
Then we have car B equal to Z.
Then we have long long C equal to 100.
## [10:30]
Right?
Thousand maybe anything.
Okay.
Now to store address of A.
We need an integer pointer.
So we will write int star PTR equal to address of A.
To store address of B.
We need a character pointer.
So car star PTR 2 equal to address of B.
To store address of long long we need a long long pointer.
So long long star PTR 3 would be address of C.
Alright?
Okay.
So what this will do?
It will create kind of three variables.
A is this.
B is somewhat smaller than this.
C is somewhat bigger than this.
Right?
So A, this is B.
This is C for us.
Okay.
So let's say it is at address 100, address 200, address 300.
## [11:00]
Okay.
Values 10.
Z.
So in reality we will not be storing Z here.
It will be the sky value of Z.
But for simplicity I am just writing Z here.
Then where we have 1000.
There we have 1000.
Okay.
Then we create PTR.
Integer pointer.
Let's say it is at address.
Maybe 400.
500.
600 itself.
Right?
And this PTR will store.
This 100.
This will store.
This 100.
This will store.
This 100.
Okay.
So let's say it is at address.
Okay.
So let's say it is at address 100.
Okay.
## [11:30]
So let's say it is at address 100.
Address 200.
Okay.
Okay.
So let's say it is at address 100.
200.
This will store.
Okay.
So this is PTR.
PTR2.
PTR3.
Right?
I hope this part makes sense to everyone.
This diagram makes sense to everyone.
Okay.
Now guys let's say we print.
The size of everything.
Let's say we print.
Size of A.
Size of A.
Size of B.
C.
Then size of PTR.
PTR2.
PTR3.
PTR3.
So I think int will take how much.
So this is PTR.
PTR2.
## [12:00]
PTR3.
PTR3.
So I think int will take how much space?
4 bytes.
4 bytes.
Then we will have this character.
1 byte.
Then C is long, long.
So 8 bytes.
Guys what about these pointers?
How much space these pointers will occupy?
Will it be same for everyone?
Yes.
So this will be same for everyone?
Yes.
So this will be same for everyone.
So everyone will be occupying how much space?
8 bytes.
Everyone will occupy 8 bytes.
Why?
Because all of them under the hood are just storing addresses.
Just storing addresses.
## [12:30]
So here you write int char.
It just means that the address is of which kind of variable?
Address is of an integer.
Address is of an character.
Address is of a long, long variable.
That's it.
Have everyone remembered this stuff?
Yes.
Cool.
Okay.
So now we understand some basics of pointers, right?
We understand reference variables.
We understand addresses, dereference and so on.
Now let's understand about pointer arithmetic.
Let's understand about pointer arithmetic.
Okay.
So let's say we have this kind of corvulus.
## [13:00]
Okay.
So for this we have this kind of memory diagram.
Right?
We have this kind of set up till now.
Hmm.
Okay.
Guys, if I do x plus plus, what will happen?
If we do x plus plus, what will happen?
This x will become 11.
This x will become 11.
Right?
Okay.
Perfect.
But guys, if we do PTR plus plus, if we do PTR plus plus, what will happen?
What will happen?
## [13:30]
If you do PTR plus, will this become 101?
Will this become 101?
No.
What this will become?
This will become 104.
So this, when we do plus plus, this will become 104, not 100.
Why?
Can anyone explain that?
Why this will become 104 and not 101?
This becomes 104, not 101.
Yes, because integer is of 4 bytes, integer is of 4 bytes.
## [14:00]
Right?
When we say plus plus, it means go to the next memory location.
Go to the next memory location.
So in pointer arithmetic, in pointer arithmetic, right?
Let's say you have a PTR.
And somebody says you in the code, do PTR plus plus.
But in reality, under the hood, what will happen guys?
It will say PTR plus the size of this type, size of integer in this case.
So if it was at 100, for example, it will move to the next memory location.
Because this x will occupy 4 bytes.
It will occupy spaces 100, 101, 102, 103.
## [14:30]
Because it is a 4 bytes, right?
We just write a starting address.
It is a 4 bytes.
So it starts at 100, ends at 103.
So when we do PTR plus plus, it will say, okay, you can go to the next one.
Go to the next one.
So this will become 104.
Right?
Similarly guys, if we would have done PTR plus equal to 2 here.
After this step, if we do PTR plus equal to 2, guys, what will happen here?
What will happen?
Will it go to 106?
Will it go to 106?
No.
This will say go to the next two memory locations.
Take two steps.
So if it is at 104, it will now go to 108 and 101, 112.
## [15:00]
It will now eventually go to 112.
That's how this will work.
Plus one would take this to 108.
It says plus two, so go to 10, sorry, 112, 112.
Is this pointer arithmetic making sense to everyone?
That how pointer arithmetic works?
How pointer arithmetic works?
Looks good.
Nothing complex, right?
Guys, tell me one thing.
Tell me one thing.
Let's say we have made these changes.
We have made these changes.
And now I do star PTR.
I do star PTR.
I do star PTR.
Hmm.
## [15:30]
Do you feel there is a problem in this code?
Can this cause any problem?
Because PTR is now 112.
It is 112.
It is 112.
It is 112.
Like if you see we have just occupied 100 till 103.
Hmm.
Can we access 112?
What can happen here guys?
What can happen?
There can be some problem.
Yes, after you are right.
Yes, Naresh.
So there can be two possibilities in such situation.
Because this 112 is not allocated to us.
So either you can get some garbage value.
Some garbage value can get printed whatever was there, right?
## [16:00]
Or you can get a run time error as well.
Okay?
So generally because both of these things can happen.
So we generally term this as undefined behavior, right?
Anything can happen.
It is an undefined behavior.
So never access what is not your memory.
So never access the memory which is not yours.
A very important factor.
Clear to everyone.
Very intuitive.
Undefined as.
Okay.
So you know undefined means.
Undefined behavior means.
So you know undefined means.
Undefined behavior means.
Here kbhi toh garage value print ho jayegi.
Kabhi random error jayegah.
Right?
So anything can happen.
So we call this other.
## [16:30]
It is undefined behavior.
It is not certain.
It is undefined behavior.
So it is undefined behavior.
That makes sense.
So chance.
Anything can happen.
Right?
Depending on what has happened.
So imagine.
If you have to lock it.
That can lead to run time error.
If you have to lock it.
Free memory.
Then some garbage value can get rented.
So depending on what is happening inside our machine.
So you can get any of these two things.
Okay.
Alright.
So now we understood the pointer arithmetic as well.
Okay.
So if we have to plus the pointer arithmetic.
Can you tell me.
One application of this pointer arithmetic.
That where this pointer arithmetic can be useful.
Where this can be useful.
Yes.
Perfect.
This pointer arithmetic.
Can be useful for arrays.
This can be useful for arrays.
## [17:00]
Right?
So let's say.
We create an array of size 5 like this.
So int.
A5.
A5.
A5.
A5.
So let's say.
So let's say.
We create an array of size 5 like this.
So int.
A5.
A5.
So let's say.
So let's say.
So let's say.
We create an array of size 5 like this.
So int.
A5.
A5.
So let's say.
So let's say.
So let's say.
So let's say.
We create an array of size 5 like this.
So int.
A5.
I'll give some random values here.
7.
## [17:30]
10.
3.
4.
6.
Okay.
So what this will do.
It will create an array of size 5 for us.
So this first will be 7.
10.
3.
So I'll get this.
4 and 6.
4 comes here.
6 comes here.
Let's give the indices.
So this is.
Index 0.
Index 1.
Index 2.
Index 3.
Index 4.
Right?
Okay.
So what will happen?
If we say cout a, what will get printed?
Will it print the entire array?
## [18:00]
Or will it print something else?
Yes.
This will print the base address of the array.
This will print the base address of the array.
So in this case, let's say this thing was a.
This thing was a.
Right.
This is 100.
Address 100.
Next will be at which address?
104.
Then 108.
116.
That's how this array will be behaving.
That's how this array will be behaving.
Right?
Correct?
Okay.
Looks good.
Looks good.
Looks good.
So this will print what?
This will print 100 for us.
Hmm.
## [18:30]
Now guys, whenever we write.
Let's say I want to access the element at index 2.
Element at index 2.
So we write very simple code.
Just cout a of 2.
Cout a of 2.
Right?
Cout a of 2.
Now.
And we get finally what?
We get 3.
That is the value at index 2.
But under the hood.
How did we reach at this place?
We just knew 100.
Right?
So what it says.
That a means 100.
So you start from 100.
And go two steps away from that.
Start from 100.
Go two steps away from that.
Okay?
So what is the formula that we should know?
Is that a of i.
## [19:00]
Can be written as.
Star of a plus i.
A of i.
Can be written as.
Value at a plus i.
Okay?
So a is what?
100 here.
100.
Plus.
I.
I is 2 here.
So guys.
If you do 100 plus 2.
If you do 100 plus 2.
Where this operation will take you.
Will this take you to 102?
Will this take you to 102?
Answer is no.
Why?
If they were normal integers.
Then this would take you to 102.
But.
This is an address.
This is an address.
Right?
So when you do address.
## [19:30]
And you add something.
It says move those proper blocks forward.
So from 100 you will say move two blocks forward.
So it will lead to 104, 108.
So technically.
If you are solving the same thing on pen and paper.
You will say.
It will lead you.
To the base address.
Plus.
I into.
Size of.
Whatever.
In this case.
We are using int here.
It may be char.
It may be long long.
Based on whatever array.
Has been created.
If I would have created.
Basically.
Let's say an array for.
Long long.
Long long.
So long long would take 8 bytes.
So 1 1 6.
1 2 4.
## [20:00]
1 3 2.
This is for long long.
Right?
So if it was long long.
So every step.
Will move it by 8 steps.
Move it by 8 steps.
Is everyone getting this point as well.
That how pointer arithmetic is directly useful.
In terms of arrays.
In terms of arrays.
Yes or no.
So star A plus I is fundamental logic.
A of I is just a short hand expression.
Like which we use.
In our day to day life.
But very few people know about this.
That how.
These things work under the hood.
Okay.
Okay.
So now we understand this.
Now.
Can we also understand this thing.
## [20:30]
That.
To access any array element.
To access any array element.
It will just take.
It will just take.
Order one time.
Yes or no.
Do we understand this deeply now.
That to access any array element.
It will just take over one time.
Why.
Because.
Let's see.
If I give you the address of the first guy.
Using this address.
Can you not determine.
Everything that you want.
Let's say you wanted the element at index 4.
So you can say.
We are at 100.
Index 4.
That means.
Go 4 steps forward.
So.
If we go 4 steps forward.
If we apply this formula.
We will reach.
So this is 100.
## [21:00]
Plus.
I will write it.
It is 100.
Plus.
4 into.
This size of.
Int.
It is long long.
So it is 8.
So this will.
Sorry.
I miss.
Oh my god.
This is.
This is the long long.
This is the long long one.
100 plus.
Index 4 element.
Into 8.
So this will lead to.
132.
This will lead to.
132.
For.
This long long.
Now.
Do we also understand.
That.
Why.
Array indexing.
## [21:30]
Starts from.
Zero.
Not one.
Because.
We already have the.
It is the first element.
We don't need to move forward.
We don't need to move forward.
This is the answer itself.
This is the answer itself.
This is the answer itself.
This is the sole reason.
That.
Why.
Array indexing.
Starts from 0.
Looks good.
I'm not sure about this.
I'm not sure about this.
This was taught in my college times.
In Microsoft.
But I don't remember it.
I left it there only.
Zero index logic.
Y.
Okay.
So.
By A of 2.
What do you mean by A of 2.
It means.
## [22:00]
You are.
A means 100.
Right.
You are at 100.
Move two steps forward.
Move two steps forward.
Right.
One and two.
You will reach this place.
If you wanted the first element only.
The first element only.
How do we access it.
We say.
C out.
C out.
A of 0.
C out.
A of 0.
So it says.
We are at 100.
Move.
Zero steps forward.
No need to move.
This is the reason.
Array indexing.
Starts from 0.
Because A is nothing but.
The address of the first element of the array.
And using that.
## [22:30]
We can find anything.
We can find anything.
Alright.
Clear to everyone.
Not that complex.
Right.
These two things.
You must remember.
These are very very important.
Okay.
Okay.
All right.
So as I described in the last class also.
If A of i is this.
Right.
So because we know.
Addition is.
Commutative.
I can write the same thing.
As i plus a also.
Yes or no.
I can write the same thing.
As i plus a also.
Yes or no.
I can write the same thing.
As i plus a also.
Yes or no.
I can write the same thing.
As i plus a also.
Yes.
## [23:00]
And if we write i plus a.
Can the same thing be.
Again written back in this form.
I of a.
This will also lead to the same thing.
Why?
Because.
Your compiler.
Will convert this expression to this thing.
Will convert this to this.
And they both are same.
And they both are same.
And they both are same.
That's why both of them will work.
That's why both of them will work.
Think Joy has asked me in the last class.
Fund discord.
So if you are here.
Is it clear to you now?
Does this make sense now?
If you are here.
By any chance.
Yes.
You can do i of a practically.
Yes.
Let's run the code for this.
We have done this in the last class.
Also.
I will write it quickly.
Let's say we have an array.
## [23:30]
5.
1, 2, 3, 4, 5.
Any random elements you can keep here.
Then.
Okay.
Let's say you print a of 2.
This will give you 3.
You can also write same thing as 2 of a.
So if you are here.
Is it clear to you now?
Does this make sense now?
If you are here.
By any chance.
Yes.
You can do i of a practically.
Yes.
Let's run the code for this.
We have done this in the last class also.
I will write it quickly.
You can also write same thing as c.
How 2 of a.
This will also give you 3.
Let's see.
## [24:00]
Let's do it internally.
It is just same.
* a + 2.
What is a?
The starting address.
100.
So, 100 + 2 will take you here at this point.
It will print that value.
2 + a also same thing.
This makes sense to you.
How these things are working.
No, it is not good to write.
Okay.
So, talking about the actual code that you should write.
## [24:30]
You should never write code like this.
You should never write code like this.
But you should know how things are working internally.
If someone asks you here, this code is going to work.
Then you should work.
But you should write.
No.
Not a good practice.
Because people will be able to understand this part very easily.
But people may get confused in this part.
Or this part.
Or this part.
So, it is better that we write in the first way only.
This is just for your knowledge.
For the deep knowledge.
How every element is being accessed.
Or can be accessed in order one time.
Yes.
Now the reason is.
The reason is.
## [25:00]
Now can you say guys.
The sole purpose.
Why array elements are continuous.
Why array elements are continuous.
Why array elements are continuous.
Why array elements are continuous.
Why array elements are continuous.
Why they are stored in a continuous memory location.
Because if it is not.
Then how we can access everyone in order one time.
Then we cannot directly apply this formula.
## [25:30]
We can apply this formula.
We can apply this formula.
We can apply this formula.
We can apply this formula.
We can apply this formula.
We can apply this formula.
We can apply this formula.
Then we can apply this formula.
We can apply this formula.
Because it is just addition.
But if it is just addition.
Then we won't be able.
To reach elements in one time.
In one time.
Yes.
You are perfectly.
You are right.
It is just a custom operator.
That is defined.
It is just a syntactic sugar.
Okay.
Now can you guys see.
Because of pointers.
Because we have learnt pointers.
It gives us a lot more clarity here.
Why things happen in a certain way.
That is continuous.
Index zero.
Order one time.
That's why it was important.
We will learn about pointers.
Then I decided to take two classes.
Not one class.
## [26:00]
I could have just covered it in one class only.
But you won't be able to get this much depth knowledge.
This much deep knowledge.
Right.
All right.
Now you can see.
There is a lot of things.
Trust me.
Trust me.
Trust the process guys.
Okay.
Clear to everyone.
Yes.
Good.
Now we understand arrays also.
We understand array also.
Now in pointer arithmetic guys.
There is one more thing.
That we should understand.
Very simple thing.
Not complex.
Not complex.
Hmm.
That's why it was important.
That's why it was important.
We will learn about pointers.
We will learn about pointers.
Then I decided to take two classes.
Not one class.
I could have just covered it in one class only.
## [26:30]
But you won't be able to get this much depth knowledge.
This much deep knowledge.
This much deep knowledge.
Right.
Let's do one thing.
Let's say I have cout a of 2.
Let's print 3.
Right.
Let's say we want to print address of everyone in the array.
So I can write a loop for that.
I5.
I++.
Right.
Cout address of a of i.
So now I am pretty sure whatever will get printed.
Will be continuous in nature.
Right.
So 20.
24.
28.
This would most likely be 32 only.
It is an extra decimal right now.
We can convert if we want.
But all these locations are continuous in nature.
## [27:00]
Right.
Okay.
I store the address of the index to element.
That is address of a of 2.
I store this in an integer pointer.
Now when I do ptr++ guys.
If I print ptr.
What this will print.
So currently it was 28 at the end.
Will it become 29?
No.
This will not become 29.
This will become this thing.
It will go to the next memory location.
Let's verify that as well again.
Okay.
So now if you see.
They both give you the same things.
It will take you to a of 3.
So that's how addition works.
That's how addition works.
So basically what you can do is.
Let's say you have an address.
You add some index or i into that.
## [27:30]
It will eventually take you to address plus i into whatever is the type of variable.
Okay.
Now I will be doing one more interesting thing.
Okay.
Let's say I have int* ptr1 equal to address of a of 1.
Okay.
And int* ptr2 equal to address of a of 4.
Let's ignore this for now.
## [28:00]
Let's take very simple i.
Okay.
So let's say it is address 100.
So addresses will be simple, right?
100, 104, 108, 112, 116.
So these will be our addresses.
Right.
These will be our addresses.
Okay.
Guys.
What if we print cout ptr2 minus ptr1.
One operation we could have done on point addresses is this thing.
Let's take addresses now.
Right.
Second operation is.
Addition.
First of all, addition.
Right.
Next is subtraction.
Let's say you have 1.
Addresses will be simple.
Right.
100, 104, 108, 112, 116.
So these will be our addresses.
Right.
These will be our addresses.
Okay.
## [28:30]
Guys.
What if we print cout ptr2 minus ptr1.
One operation we could have done on point addresses is this thing.
Let's take addresses map.
Address subtraction.
Let's say you have two addresses.
Address 1.
Address 2.
When you subtract them, it will tell you how far they are in the memory.
Or how many steps are they far away in the memory.
So now in ptr1, what will be stored?
Address of a of 1.
That is this 104.
Then we have address of a of 4.
## [29:00]
That would be 0, 1, 2, 3, 4, 116.
Now when you do 1, 1, 6, minus 1, 0, 4.
You can expect here we should get 12.
We should get 12.
But that is not the case.
That is not the case.
When you subtract two addresses.
So it is 1, 1, 6, minus 1, 0, 4.
Right.
Because both are integers.
So this tells you how much they are far away.
So how much they are far away.
So it tells you basically.
So you are at 1, 0, 4.
So 1, 0, 8, 1, 1, 2, 1, 1, 6.
So there are three steps away.
There are three steps away.
Right.
So how to calculate this.
## [29:30]
So this gives you a raw value of 12.
You need to divide this by size of whatever type is being used.
Here we have integer pointer.
So size of int would be 4 in this case.
So this will become 12 by 3.
12 by 3.
12 by 3.
So this gives you 3.
This gives you 3 irrespective of whatever address we assume.
This will always give you 3.
In this case.
Because we know both of them are three steps away from each other.
There are three steps away from each other.
We can do here PTR1 minus PTR2 also.
Guys, what will get printed here?
## [30:00]
What will get printed here?
Any guesses?
Sorry, 12 by 4.
This will give you 3.
My bad.
So what is PTR1?
PTR1 is 104.
So what is PTR1?
So, what is PTR1? PTR1 is 104. 104 minus PTR2 is 116. Then you subtract them, raw value
is minus 12. But this is not how it works. So, you have to divide this by 4, size of
the data, it will become minus 3. This will become minus 3. So, I will just comment this
## [30:30]
stuff out. So, you get minus 3, you get minus 3. Is this subtraction of two addresses clear
to everyone? If you subtract them, please ensure the last step is to divide them as well with
the type of data which is being used. In this case, it is integer. So, we are dividing it
by 4 here. So, it just tells us, like in memory, how much they are far away from each other.
But, why does it divide internally also? Because, you can see what happens here. So,
## [31:00]
when we are adding, it is multiplying. When we are minus, it should divide also. It should
work both ways. Got it. Now, there is a lovely application of this part. Let's talk about that
function. So, I will just take a snapshot for this, then we can proceed further.
## [31:30]
So, let's say you want to search a value in this array. So, we have one inbuilt function. We have
one inbuilt function known as find. So, in this find function, you pass a. So, you say start from a,
go till a plus 5. This is exclusive. Okay? And we have to search what? Let's say we have to search 3.
## [32:00]
So, basically in this array, in this entire array, we are trying to find element 3. Element 3. Okay.
So, there is any ideas what this will return you? What this function will return you? Any ideas on this?
Will this give you the index? Answer is no. This will not give you the index.
This will give you the address that where this will be found. So, if let's say we know this
## [32:30]
should be found at this place. Let's verify. See out. A of 2.
I think that both should come out to be same. So, this find function gives you address.
Address sahih mil rahe hai. Amin address sahih mil rahe hai. Right? This find function gives you the address.
## [33:00]
You can say find gives you the address. Okay. Guys, what if we wanted the index? Is this address of any use for us?
We needed the index, right? Ki ye kaha milega ye value? Where we can find this 3? That is our goal.
So, any ideas? How we can get to the index from this address? How we can get the index from this address? What we can do?
Yes, perfect. Can we just do minus a here? This will be the index. That's why you will see people writing code like this. Minus a. That's why this minus a is important guys. Because this gives you address.
If we take let's say address as the normal thing. So, let's say address was 100. 104, 108, 112, 116. Right? So, this find gives you 108. You wanted index. So, you say 108 minus 116. So, this find gives you 108.
## [33:30]
So, this find gives you 108. You wanted index. So, you say 108 minus 100. So, 108 minus 100. That's how we subtract into addresses now. This gives you how far they are from each other. Right?
So, they are 8 upon 4. That is 2 blocks far away from each other. Yes? That's how you can get the index. That's how you can get the index.
## [34:00]
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
## [34:30]
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
That's how you can get the index.
## [35:00]
So Vishal says, sir, what happens if given element is not present?
Let's say we search for 20.
Let's say we search for 20.
So what will happen internally with this find first?
It will start at this address.
This is 100.
This will give you the next address of this, which will be 120.
## [35:30]
Which will give you 10 upon 4.
That is fine.
You can clearly see index 5 will not exist.
Index 5 will not exist.
Index 5 is not going to get the index.
That value was not found. Is this late everyone? Looks good. So can you see so many things are dependent on pointers? Right? Okay.
## [36:00]
Guys, you can use the same thing in vector also. But before we go there, let's say you just wanted to search in this part.
You just wanted to search in this part. That element is not. So you will say start from which address?
## [36:30]
Start from address A+1. That is 104. And go till address 112.
Because 112 be bhi check hona chahiye. So we will stop at 116. So you pass this stopping place.
You have to stop at A+4.
You can search for 3. So if you search for 3, where is it?
108. If you have indexed exactly, just subtract from A, the base address. And you will get again 2.
## [37:00]
Exactly what we wanted. Right? That is how this thing is working. Right?
So in C++, the functions like find, like reverse, town functions. Right? All are dependent on addresses.
All are dependent on addresses. Like we have seen find. Let's say I just want to reverse this part.
So I will say, aap reverse kardo. Start from index this, right? 1. A+ na start kardo.
Means start from this 104. And reverse till this.
## [37:30]
Ami ye bhi chahiye pohara da ga ye reverse hojai.
So we have to stop at 116. So, am ko jo nahi chahiye pahala, excluding wala bohda na hai.
That is A+4. Now this will reverse this part for you. This will reverse this part for you.
Similarly, if you wanted to count something in this range, you can do the same thing.
Count A+1. A+4. And send the value that you want to count. This will give you one.
That 3 is present only once in this range. Clear to everyone.
So whenever you see this A+1, A+ this, right? Generally what people say is, here it is something.
## [38:00]
So if you just observe it, it will say, find takes A+ start index, right? A+ end index, plus 1.
If you want to search between the inclusive range, start to end.
Yes? And let's say the value X you want to search. Reverse says, again, A+ start index, A+ end index, plus 1.
Count says, again, same thing. And send the value also.
So people tell you, they are indices. But in reality, all these are addresses. All these are addresses.
## [38:30]
Reversing A+ end index is order n only, right?
It is used exact same two pointer rows that we have discussed already.
Got it.
Parag, in most languages.
In most languages.
Parag says, can you imagine, I think you understood, right?
Looks good.
Good.
Now, we have learnt about pointers, right? We have learnt about pointers.
Have you guys heard about iterators?
Iterators.
If you have learnt vectors, you would have seen iterators there.
## [39:00]
Right?
Okay.
So, let's say instead of this array, I will just take a snapshot of this.
Okay.
Let's say, if this thing was a vector, not an array.
Now, let's say, again, you want to use these functions, right?
You want to use find reverse count.
So, all these things works in arrays.
But in vectors, what changes?
## [39:30]
Does anyone know?
What changes in a vector?
Instead of a, what do we write?
We write a.begin.
a.begin.
a.end.
Here also.
a.begin.
a.begin.
a.begin.
a.begin.
a.begin.
a.begin.
a.begin.
a.begin.
So, you can see a got replaced with a.begin.
a got replaced with a.begin.
a got replaced with a.begin.
Right?
## [40:00]
That is the main change.
That is the main change, right?
Okay.
So, let's say you search for, let's say you say find function.
Find will say, find, let's say you want to find a.begin.
In the entire array, we can write a.end in that case, search for 3.
Guys, what this will return you now?
What this thing will return you?
What does find returns us?
An address.
It gives us an address.
Right?
Now, like when we were using arrays, right?
The addresses were getting stored in pointer variables.
In pointer variables.
Right?
When we use vector, the addresses will get stored in iterators.
## [40:30]
Iterators is like one more thing.
It is like some wrapper over pointers that are being used to store addresses.
Okay?
So, I can write here auto it equal to 5.
If you try to print it, let's see what happens.
Will this even run?
Let's see.
Okay.
So, it says you cannot print this iterator.
That means vector or iterators are not allowing us to print the address.
## [41:00]
Whereas if it was normal pointer, we could have printed address as well.
To keep things more safe.
To keep things safer, we are saying this is now not allowed.
But this will for sure give you address only.
For sure.
This will give you address.
Because find gives you address.
Okay.
If you wanted, let's see the index.
You can just subtract this with a dot begin.
So, in index and with this one.
## [41:30]
Same thing.
Right?
So, can we say.
Arrays and vectors.
These inbuilt functions work same.
There is one minor change.
In arrays we write a plus start index and a plus n index plus one.
In vectors we use begin.
A dot begin and a dot.
A dot begin only.
A dot begin use.
So, replace a with a dot begin.
For vectors.
Difference which is mainly what is.
We can print pointers.
We can print, change, manipulate.
## [42:00]
Right?
But we can't do the same with.
Iterators.
We can change.
Change is allowed.
This is printing allowed.
We can print pointers, but we cannot print.
Iterators.
Alright?
Does this part also make sense to everyone?
Iterators are more safe.
They are safer than pointers.
They are.
They are.
They are.
Abhi kelly you can just think of like.
They are the same here.
They are the same.
They are the same here.
They are the same.
## [42:30]
They are the same.
They are the same.
They are the same.
Iterators are basically used with.
STL.
Let's say with sets.
Maps.
Right?
So, all this will be.
Highly based on iterators.
Vectors.
And so on.
One last thing.
I will discuss here is.
Okay.
So, I write.
Auto IT here.
I say.
Find.
Begin.
End.
End.
This part.
We know this thing is an address.
Right?
So, we should be able to store this in an.
Integer pointer.
Yes.
But.
## [43:00]
Is this allowed?
Is this allowed?
It is not allowed.
It says.
We cannot convert.
Normal iterator.
To pointer.
So, we need to write.
Auto.
We need to write.
Auto.
Let's let's say.
If we get the iterator for this.
So, technically we are getting the address of this thing.
So, address.
This is 100.
1 0 4.
1 0 8.
1 1 2.
1 1 6.
Right?
Tell me one thing.
What if I do.
See out.
Star IT.
What does this line.
What does this line means?
## [43:30]
What does this line means?
This will give you 1 0 8.
What this will print for us.
See.
Perfect.
This will give you 3.
Right?
It is saying that.
We want the value at this address.
Address is what?
Address is 1 0 8.
At 1 0 8 we have 3.
That is the answer.
That is the answer.
That's it.
Like we have used the find.
Reverse count.
We can do sorting also.
From a plus start index.
And a plus.
End index.
Right?
That's one.
Or we can sort vectors also.
Just put a dot beginning.
Just put a dot beginning.
Just put a dot beginning.
Just put a dot beginning.
Remember one more thing.
## [44:00]
Let's say when you use the inbuilt functions.
None of them are order one functions.
To do finding in an array.
Internally also this will be running a loop.
To compare here.
Yeah.
Yeah.
So, this will be running a loop.
To compare here.
Yeah.
So, this will be running a loop.
To compare here.
Yeah.
So, this will be running a loop.
To compare here.
Yeah.
So, this will be running a loop.
So, this will be running a loop.
So, this will be running a loop.
So, this will be running a loop.
So, this will be running a loop.
To do finding in an array.
Internally also, this will be running a loop.
To compare here.
Yeah.
Yeah.
So, find will take order n time.
Okay.
Find will take order n time.
## [44:30]
Similarly, reverse will also take order n time.
Count will also take order n time.
And sorting will take how much time guys?
We have done already.
It will take n log n time.
So, do not get too much confused or too much worried about iterators.
Just remember, they are similar to addresses only.
Iterators are similar to pointers which store addresses for containers like vector, sites, maps, etc.
Okay.
So, reverse will be n by 2.
So, when we talk in terms of big O, we remove constants from that, right?
## [45:00]
So, that will become order of n only.
Okay.
So, there is map logics also why sometimes take order instead of order 1.
So, Parag will discuss that when we learn about the map internals.
Okay.
Just wait for that for somewhere.
Today we will not learn that.
That is out of scope of today's class.
So, in case of Array's we can apply inbuilt functions.
Yes.
Yes, Rishabh.
Okay.
So, in case of Array's we can apply inbuilt functions.
Yes.
Yes, Rishabh.
Okay.
So, in case of Array's we can apply inbuilt functions.
Yes, Rishabh.
Okay.
So, in case of Array's we can apply inbuilt functions.
Yes.
Yes, Rishabh.
Okay.
So, in case of Array's we can apply inbuilt functions.
Yes, yes, Rishabh.
Okay.
So, Rishabh.
So, in case of Array's we can apply inbuilt functions.
Yes.
## [45:30]
Yes, Rishabh.
Okay.
So, Rishabh.
But in Array's we can apply inbuilt functions.
Yes, Rishabh.
Okay.
So, in case of Array's we can apply inbuilt functions.
Yes, yes, Rishabh.
Okay.
So, Rishabh.
But in Array's we can apply inbuilt functions.
Yes, yes, Rishabh.
Okay.
So, Rishabh.
But in Array's we can apply inbuilt functions.
Yes, yes, Rishabh.
Okay.
So, Rishabh.
I'll take some examples.
So, I'll just take a snapshot here.
And then I'll take some examples also.
## [46:00]
Let's say we have a vector here, right?
Let's say I just want to.
Let's put some random values at 11, 13, 14.
And to 2, 18 or something.
Okay.
Let's say we just want to sort this part.
I'm going to sort this part.
And as it is right.
Then what we can do?
I can just say, sort a.begin.
Start from this address.
a.begin plus 1 is this address, right?
And we have to sort till this point.
So, do a plus 1 of it.
Because we have to mention exclusive here.
## [46:30]
This will be a.begin plus 0, 1, 2, 3, 4, 4.
Now this will sort only this part of the array.
Let's just print it as well.
For int i equal to 0, i less than 5, i plus plus, c out, a of i.
Let's see.
If this has been sorted or not.
So, if you look here.
This part has been sorted.
And the remaining part is still untested.
## [47:00]
Remaining part is still untested.
Yes.
Did everyone understood this point?
That we can apply these functions on some specific range also.
We have to just provide a start index and end index.
In reality.
They are not indices.
They are addresses.
We give them a starting address.
And ending address.
And this thing is exclusive.
This thing is inclusive.
Keep where to start.
And where to stop.
So, shudu karo ap 104 se.
End karo yaha par 116.
Click everyone.
We can use sort.
We can do reverse.
We can do counting.
We can do anything that we want.
## [47:30]
Whatever is available.
We can find some also of these numbers.
counting, we can do anything that we want, whatever is available. We can find some also
of these numbers. Okay. That's why people say C++ is like very good, like in this DSA
part, because if you're coding maybe in Java or any either Python or JS, right, the functions
that are available, let's say sort hojaya, reverse hojaya, that are available for the
entire array, not some specific part. Here I can just make changes to a specific part
also. That is so powerful in some cases, right? Does that make sense to everyone? All good.
## [48:00]
Yes, I have. Because we have too much control over a lot of things, right? Like, okay, so
I'll give you a very small example. So let's say I write a swap function, okay? Let's say
we have, I'll just take this also. So let's say guys, we want to swap two variables. So
int a equal to 10, int b equal to 20, right? I write a swap function a, b, I come back and
print the value of a, b, right?
## [48:30]
So we'll write the temp logic, temp equal to a, a equal to b, b equal to 10. Guys, when
we come back, kya ye swap values, hoi hongi swap, ya value same rehengi? Actually me swap
hoa hooga, nahi hoa hooga, right? Because we have passed them by value. Swapping siraf
yahaan par hoi hoi hogi, this function mein. Yes? Okay. But let's say if we want, here
hum chaathe dik swapping ho jai, swapping ho jai. What we'll do, we'll just pass this
by reference. We will just pass this thing by reference. Yes or no?
## [49:00]
So you have this control with you, sometimes you pass with reference, sometimes you pass
the value, right? As you have same code, let's say java, you have no such control.
It doesn't function. It doesn't function. It doesn't function. It doesn't function.
It doesn't function. It doesn't function. It doesn't function. It doesn't function.
## [49:30]
using a function. Let's see. Let's see. What do you think? No, right? Life is so easier. If you want change
no, no, no, reference. This is a very basic example. When you will be solving hard DSA problems,
CP level problems, then you will want, I can do whatever I want. That's the reason people
prefer mostly C++ for DSA. You will turn into these small issues sometimes.
## [50:00]
I would say, let's say we're developing some production level application. There it can be useful.
We can write code in a better way. But for CP, I would say C++ is like the best you can do.
## [50:30]
And I do Cout A of 5. Now, index is not. So, what happens here is garbage value?
It will just say segmentation fault. Okay? But in Java, it will clearly show here index out
## [51:00]
of bound. So, in those cases, it can be helpful. Everything has its pros and cons. The main
pro of C++ is you have more control over things. You can do whatever you want as per your need.
Sir, why didn't C++ improved in dev? Yes, C++ is also used in dev.
You can search. Does any company use C++ for development? Google, Microsoft,
## [51:30]
Apple, Meta, Adobe, right? Everyone using C++. So, depending on the use case, they do the
framework. Right? You have heard of HFTs. To be trading
trading, most likely that algorithm is written in C++. So, it is very fast. Game dev
is also used in C++. Now, let's say, if you have a server. Let's say, how many of you
know Express? How many of you can write HTTP server of your own? You can read it? Yes? So,
create HTTP server. Yes?
## [52:00]
How many of you can do it? You can use Express also. Now, what if we want to create a server in C++?
Now, what if we want to create a server in C++?
Now, what if we want to create a server in C++?
Now, what if we want to create a server in C++?
Now, what if we want to create a server in C++?
Now, what if we want to create a server in C++, what if we want to create a server in C++?
Now, what if we want to create a server in C++, what if we want to create a server in C++?
You can see, code is very complex. Not very easy to understand.
## [52:30]
Whereas, in JS, things are pretty simple.
So, depending on use, if we want to create a server, we want to create a server in C++.
Then, this is much better choice.
If we want to create a server in C++, then it is better to go with C++.
Whatever makes our lives easier.
Yes, Ravinder, correct.
Yes, Ravinder, correct as well.
Let's come back to the topic.
## [53:00]
Now, let's see one interesting thing about pointers.
Guys, what if I do print size of A?
Can you guys guess, if we print size of A?
4, okay?
8, okay?
4, okay?
8, okay?
This will print, let's see how much this will print.
This prints 20.
## [53:30]
Now, I am talking about arrays versus pointers.
Arrays versus pointers.
This is the discussion now.
Okay?
If I do print size of A, this prints 20.
Even if I know that A is 100, right?
But actually they are array, right?
So, how much size this full array is occupying?
It is 20 bytes.
It is, let's say, 4 bytes and 5 integers.
That is 20 bytes.
Is it clear to everyone?
That why this prints 20?
Because this A is an array internally, right?
Let's look at the interesting part now.
Let's say I pass this A into a function.
## [54:00]
Void, F, I receive an array here.
Okay.
And I print size of A.
Now, no.
A to array.
A to array, right?
So, this will print 20.
Yes or no?
This will print 20.
Yes or no?
It prints 8.
Yes, it prints 8.
Yes, it prints 8.
It prints 8.
Yes, it prints 8.
Yes, it prints 8.
Yes, it prints 8.
It prints 8.
## [54:30]
Yes, it prints 8.
Yes, it prints 8.
Yes, it prints 8.
Yes, it prints 8.
Yes, it prints 8.
Yes, it prints 8.
Yes, it prints 8.
It prints 8.
Yes, it prints 8.
Yes, it prints 8.
Yes, it prints 8.
Yes, it prints 8.
Yes, it prints 8.
Yes, it prints 8.
Yes, it prints 8.
Yes, it prints 8.
Yes, it prints 8.
It prints 8.
Yes, it prints 8.
Yes, it prints 8.
is nothing but the address of this integer one so that's how things work
## [55:00]
so please make sure
basically passing this starting address and how much space is required to store that address
8 bytes yes 8 bytes is enough for the address store so if my array is very big array was of size 50
## [55:30]
or 1 lakh or 10 lakh right so does it make any sense to fix it 10 lakh size
no right it's just enough to address then we can directly access the original array itself
the original array itself got it when ampersand it will fall right okay so you're saying
that you're saying that it is expecting an integer which will be collected with reference
## [56:00]
right right so this will not work i hope this makes sense
arrays are not passed by reference guys how arrays are being passed
f of a and i'm basically writing int
how we're collecting the data how we're collecting the data
## [56:30]
how we're collecting the data how we're collecting the data
this is not pass by reference or pass by value some people say it can be called as pass by value also
because ame value but technically it is better that which it is possible it is not possible
## [57:00]
no rajan that will also not work that will also not
how array dot size works with just base address
i have never written here array dot size anyway can you see
array dot size anywhere written this no
that's why if you remember if we're working with normal arrays we always have to pass
that's why we always send the numbers of elements
## [57:30]
that's why this n is mandatory this is not option in c++
does that make sense
okay all right
so now we discussed about the
concept okay good
now i want to dive more deep into arrays vectors and some dynamic memory allocation that is
## [58:00]
stack memory heap memory okay but before we go there let's take a small break for a few minutes
then we'll continue with that so that you get a little break from that this part just have
some water we'll meet in five minutes from now so let's take a small break till 10.02
five minutes this class can go up till 10.40 because i want to cover
we have some concepts in 30-40 minutes so i'll share these
notes
## [58:30]
Thank you.
## [59:00]
Thank you.
## [59:30]
Thank you.
## [60:00]
Thank you.
## [60:30]
Thank you.
## [61:00]
Thank you.
## [61:30]
Thank you.
## [62:00]
Now, let's say you want to insert, you want to insert one element at last, one element
at the last.
Let's say you want to insert any value x here.
So you want to insert, you can't do this stuff.
## [62:30]
You can't remove any element from the array.
So you can't do this, you can't add or remove elements, you can't insert or remove elements.
The answer is no, you can't add or remove elements.
## [63:00]
You can't insert or remove elements.
You can't do this, you can't add or remove elements, you can't add or remove elements.
You can't add or remove elements.
You can't add, you can't add or remove elements, you can't add or remove elements, you can't add or remove elements.
You can only update, you can't add or remove elements.
You can just change them, you can just change them whenever required.
So, first draw by, we cannot insert slash remove elements from an array.
## [63:30]
Done.
Okay.
Is that enough?
Guys, what if, this is not possible, but we can create a new array b of size 6, then you
copy, you write a loop for int i equal to 0, i less than 5, i++, you say b of i.
E equal to a of i.
So basically, we have copied the existing elements of a, so all of b and at the last place of
## [64:00]
b, you put the x.
Let's say x in this case is 12 for example.
So we put 12 here.
Okay?
We can definitely do this.
We can have a new array bina, and we copied this data, existing data, and we can have a
last.
But we should have changes in a.
So can we do a equal to b, can we write this syntax a equal to b?
What do you think?
Are we going to charge it till now?
Yes?
What do you think?
Will this thing work?
## [64:30]
Will a equal to b work?
No.
This cannot work.
If you run this, let's see what this will give us.
It says incompatible type in assignment.
We cannot assign int array 6 to int array 5.
That is not allowed.
That is not allowed.
Right?
We cannot reassign the arrays.
Okay?
But if I remove this line, will this work now?
Yes.
Till now there is no problem.
But you cannot do this.
Second point is, you cannot reassign the arrays.
Once it has been created, you cannot do anything.
You cannot do anything.
Right?
Can you do address of b of 0?
What do you think?
What do you think?
What do you think?
What do you think?
What do you think?
What do you think?
That is not allowed.
Right?
We cannot reassign the arrays.
Okay?
But if I remove this line, will this work now?
Yes.
## [65:00]
Till now there is no problem.
But you cannot do this.
Second point is, you cannot reassign the arrays.
Once it has been created, you cannot do anything.
You cannot do anything.
Right?
Can you do address of b of 0?
What do you think?
Well, this is not allowed.
This is not allowed.
This is not allowed.
This is not allowed.
So, we cannot reassign the array as well.
But guys, can we do the same thing as vector?
Yes or no?
But can we do this?
Yes or no?
Yes or no?
Yes or no?
Yes we can.
Yes we can.
We can.
Now let's discuss under the hood.
How things will be working.
## [65:30]
Under the hood, how things will be working.
So, to understand that, this is not allowed.
It is not allowed.
So, we cannot reassign the array as well.
So, we cannot reassign the array as well.
We cannot reassign the array as well.
But guys, can we do these things in a vector?
Yes or no?
Yes we can.
Yes we can.
We can.
Now let's discuss under the hood, how things will be working.
Under the hood, how things will be working.
To understand that, we need to learn one more concept.
That is, dynamic memory allocation.
That is, the dynamic memory allocation.
## [66:00]
So guys, if you have heard, there are two kinds of memory.
So one we have is the stack memory.
And one we have is the heap memory.
It is generally said, heap is much bigger than the stack memory.
It is much bigger.
It is little smaller as compared to heap memory.
But good thing is, stack is little faster.
It is a faster memory.
Right?
It is little slower.
Not very slow.
But as compared to the stack memory, it is little slower.
## [66:30]
This is the stack memory.
This is the heap memory.
Now guys, whenever you write some code, let's say I write some code in the main function.
Main function I write, let's say int x equal to 10.
So guys tell me, this variable x will get created in which memory?
In the stack memory or the heap memory?
What do you think?
Yes.
So this x will get created in the stack memory.
## [67:00]
So here is the variable x.
So address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
And so on with this.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
## [67:30]
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
## [68:00]
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
## [68:30]
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
## [69:00]
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
## [69:30]
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
## [70:00]
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
## [70:30]
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
## [71:00]
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
## [71:30]
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
## [72:00]
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
## [72:30]
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
## [73:00]
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
## [73:30]
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 and all that stuff will remain the same.
Address 100 for example.
So this gives you 800.
Now again you will store.
What is 800?
It is the address of the first element.
Again you store this in a pointer.
## [74:00]
Int a star a equal to this time.
And you will say this a will now get created in the stack memory.
Address 800 will be stored here at this point.
Address 100 and all that stuff will remain the same.
Is everyone getting this point?
Clear.
Jabh bhi hum heap me data bana raha raha yun.
Whenever we create in the heap.
We have to use the new keyword.
So jabh bhi hum new use karhengi.
It will give us the address.
Ki wo kaha par create hoa hai.
And we have to store this address in a pointer.
## [74:30]
So that hum us ko access karsak.
So that we can access data.
Yadha clear.
Looks good.
Okay.
Now.
Ab.
Hame ne heap me create to ho kar diya.
Let's verify.
Heap mein ban bhi raha gai nahi bhan raha.
Kya ho raha yaha hampa.
Let's see.
Yadha saku stack me tha.
That is fine.
Let's say now I write int star a.
So if let's say we want an array of 10 indices.
So I write new int 10.
This creates in the heap memory.
Let's show the address here.
In a pointer.
Khi kai store ho gya.
Badiya hai.
See out hello kari diya.
Gekhen kya ho guys pa.
Dekhen kya ho guys pa.
Dekh ho.
Ab.
Ab.
Dekh pa raha yu ab.
## [75:00]
A bana hai stack me.
The pointer variable.
Or actual array kaha bana hai.
Ho bana heap memory.
Heap memory.
In a heap memory.
So if let's say we want an array of 10 indices.
So I write new int 10.
This creates in the heap memory.
Let's show the address here.
In a pointer.
Khi kai store ho gya.
Khi kai store ho gya.
Badiya hai.
See yadha.
See yadha.
See yadha.
See yadha.
See yadha.
See yadha.
Bana hai stack me.
This is pointer variable.
Or actual array kaha bana hai.
Ho bana heap memory.
Is this what?
Khi hao we can use the heap memory.
Not very difficult.
## [75:30]
What was pointer ajay ka bas.
Achcha.
Guys tell me one thing now.
Let's say we want to change.
We want to change.
Or we want to access.
The second element of the array.
Let's say I want to modify.
Here array ka second element 3 ban jai.
So can we again use the same syntax.
Let's say a of 2 equal to 10.
Something like this.
Will the syntax work?
Yes or no?
What do you think guys?
Kaya yadha work karega?
Yes.
This will work.
Why this will work?
Because.
## [76:00]
When we write a of 2.
What does that mean?
Star a plus 2.
It would be to be a plus 2.
It would be to be a plus 2.
A plus 2 per jau.
Uski value 10.
A kya sati address hai.
This should work.
So point is.
Agar ek bada array create ho gaya.
Then we can use it like a normal array itself.
Yes or no?
So heat mein kya change hua?
Only one step got changed.
What was that one step?
Ki when we create that array.
Tab ap kya garu?
Just write a new keyword.
Just write a new keyword.
With this.
Data will be now created in the heap memory.
## [76:30]
In the heap memory.
Say hi lag re?
Things are not difficult till this point.
Easy hai.
Ab karte interesting kize.
Let's tell me one thing.
Agar ek normal array bada.
Let's say I will just remove it for now.
Let's say I create this normal array.
Of size 10.
And I do some work here.
A of 2 equal to 10.
A of 3 equal to 7.
And so on.
Let's say at line 15.
I said here.
I no longer.
Need a now.
Okay.
Or we can say.
The array.
Array a.
Is not needed anymore.
Okay.
## [77:00]
We want to kind of remove that.
From the memory.
And then do some remaining work here.
Okay.
Guys.
Now tell me.
Is there any way.
That we can remove array a.
From the memory.
Before this function ends.
Abhe normal array a stack me bana hai.
So, ab kya hooga.
Ki johska deletion hai.
Wohh automatically hooga.
Jai se uska scope katham hooga.
Now we don't have control.
Now we don't have control.
We don't have that option.
We don't have that option.
We don't have that option.
Hame wait karna bada hai.
Jabhe function complete hooga.
Tab ja ke bo remove hooga.
Yes or no.
Is everyone getting this option.
Okay.
Now we don't have control.
I can remove array a from the memory.
Before this function ends.
Abhe normal array a stack me bana hai.
Abhe normal array a stack me bana hai.
## [77:30]
So, ab kya hooga.
Ki johska deletion hai.
Wohh automatically hooga.
Jai se uska scope katham hooga.
Now we don't have control.
Agar hama chate nye ki.
Now we can remove array a.
We can remove that.
We don't have that option.
We don't have that option.
We don't have that option.
Hame wait karna bada hai ga.
Jabhe function complete hooga.
Tab ja ke bo remove hooga.
Yes or no.
Is everyone getting this point.
Ki deo location apne aap hooga.
Hame nai kar pangos right.
Aap yahaan pa delete nye likh bau ga.
If let's see you write delete a.
Dekhme kya ho terega ye.
So, kya boodh raho.
## [78:00]
Expected primary expression before token.
Let's remove this.
Let's say delete a.
Aap delete ho jayega.
Let's see.
I'm not sure.
Invalid free delete reallocation.
Please fix your code.
Masla bhi toh nahi chav raha hai.
Delete toh work nahi kar raha hai.
Yes or no.
Delete toh work nahi kar raha hai.
Correct?
It is not working.
Not working.
Thik hai.
Then we are making stack me.
In stack memory.
It is not possible.
## [78:30]
It is not possible.
Right?
But yes.
Can we control this part.
For the arrays which were created in the heap memory.
Yes we can.
We can create.
An array like this.
Int star a equal to new int 10.
It is not needed anymore.
I can just say delete a.
What's wrong with this.
Oh.
Ye syntax na kya?
Shait.
Something like this.
Thank you.
Thank you.
What's wrong with this.
Oh.
It is syntax na kya?
Shait.
Something like this.
Thank you.
Now.
Create hoa.
Change is hoa.
Nain chai yeh.
Delete hoa.
Delete hoa.
Now we can set it.
We can set it.
We can set it.
## [79:00]
A is not needed anymore.
I can just say delete a.
What's wrong with this.
Oh.
Oh.
Ye syntax na kya?
Shait.
Something like this.
Thank you.
Ha.
Ab dekho kya hoa.
Create hoa.
Changes hoa.
Nahin chai yeh.
Delete hoa.
Delete hoa.
Delete hoa.
We can delete as per our need.
We don't have to wait for the function to get completed.
This makes sense.
We have more control.
Nahin chai delete hoa.
No problem.
Ab dekho.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
## [79:30]
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha hai.
Yahan par hoa kya bool raha kya bool raha hai.
That is 100 right? So here we have 100s to go. Yes. When we said remove the array starting from 100. So it removed. Now we have 100 in this point of time. But tell me, should we now access that 100? Yes or no? That is not ours. That is not ours. Now we have null made it. Now we have 100. Because we have not changed A anyway right now. Now we have 100. So we try to access this. This will cause a problem.
## [80:00]
You can change also. You can write this also. Int star A. A can be new int 5. You said you make a new array of size 5. You can do it. Create. Delete. Now you say create a new array in the heap of size 5 and put the address in this A.
## [80:30]
If this was 200. Right. So basically this idea. See how this delete is working. Yes. Okay. Now guys one very important thing here to remember is like with great power. You must have heard right. With great power comes great responsibilities.
## [81:00]
Right. So. If let's say. We would have forgotten.
If let's say. We would have forgotten.
कि इसको हमें delete भी करना है.
ठीक है. There can be a problem.
ठीप में क्या होता है. हमने create किया ने इसको.
अब देखो. मैंने यह क्या लिखा. A equal to new int 5.
तो जब मैं लिख रहां. एक नया array create हो जाएगा. But there is one small problem.
कि जब पुराना array था. वो अभी भी memory में created होगा. वो delete नहीं होगा है.
## [81:30]
ठीक है. So data that we create is not removed automatically. Yes. Very important point.
Data is not removed automatically.
Data is not.
We have to delete it manually.
We have to delete.
This manually.
Using delete keyword using delete keyword. Is this late everyone?
## [82:00]
कि वो अपने नहीं होगा हम डिलीट करना पड़ेगा उसको.
इसके फाइदे भी हैं बहुत सारे.
We will look in the link list part. Link list में किसी समाजाएगी. कि link list में इसका फाइदा क्यों हो रहा है.
Yes. So that array will stay in the heap.
So I heard someone told me.
कि क्या होता है.
What happens is.
So when you do not clear.
When you do not delete this from the heap.
So let's say using some app on the iPhone.
So some memory will still be occupied by that data.
And this data will keep on growing.
And eventually the app will become slow.
अगर इसको आप क्यार नहीं करोगे तो.
## [82:30]
Because your app will not get enough RAM.
To execute it properly.
So you must have heard that clear आप क्याश को.
When let's say clear cache option होता ना phone में.
Clear cache app android.
Can I see any picture here?
So let's see open this app right.
Some data is being used.
Data heap memory में होगा.
When you say clear that.
That gets removed.
तब जाके वो delete execute करते हैं वाप तो अगर आप delete नहीं करोगे.
Eventually app will become slow.
App will become slow.
## [83:00]
चीक है?
Because if everything is in stack memory में होता.
So that could have been deleted as soon as the app is closed.
Because function तब चल गया होगा, function बंद होगा.
Function gets completed.
If everything is in stack memory, it cannot persist.
If we want it to persist, we need to use heap memory.
We need to use heap memory for that.
Clear available a point?
Is this point clear to everyone?
Yes.
Now, do you guys want to learn about vectors?
कि internally, vectors कैसे implement होते हैं?
जो vector बनता है, वो कहां बनता है?
## [83:30]
Yes, what do you think?
अगर vector में बनाना है,
तो where we will make that vector?
In the heap memory or the stack memory.
In the heap memory, right?
तभी तो उसको हम grow है, उसना उसको कर पाएंगे.
Yes?
So let me explain how vector works internally.
Do we understand classes and objects?
Do we understand classes and objects?
कैसा को बड़ाबत आईए आईए class object में बारे में?
बड़ाबत तुम सबको पता है?
So let's say we want to write our own vector class.
Let's say for now we make everything public.
## [84:00]
Just for the purpose of it.
But actually में vector क्या है?
Internally vectoric array ही तो है.
जो heap में बनेगा.
Like this.
जब a sector call होगा for example उसका.
What will you say?
You will say array equal to new int.
Let's say we have given some size here.
Size कुछ दे दिया हमने उसको.
That's how vector gets implemented internally.
वो अंदर एक array है जो heap में बना हुए.
Now when you say pushback करो,
कि एक element हमें last में add करना है.
So पते हो क्या करता है?
## [84:30]
It creates one new array.
New int.
Of how much size?
Let's say we store size also here.
Size.
We say size would be the size itself.
So we want the new array of one more size.
Of one more size.
We copy the old data.
New array of i.
Equal to array of i.
Yes.
And we say new array of the last index होगा हमारा.
Which will be the size.
## [85:00]
Z.
Will be equal to X.
And now increase the size.
We can call them an element all डाल दिया हमारे vector में.
And do what?
Delete कर दो आख existing array को,
जो यहां पड़ा होगा है.
And make this ARR,
जो actual array है हमारा,
equal to this new array का.
So address basically copy हो जगा नहीं आरे का.
That's how this pushback works.
Is everyone getting this code?
Is everyone getting this code?
हम कर के आ रहे हैं यहांपर.
## [85:30]
Let's look at this.
Yes, you are right.
This will take one order in time, right?
Then we pushback करें तो तो order in time ले ले ले ले ले लेगा हो.
So in the past, just do a diagram देऊ, क्या होगा?
Let's say we create an array like this.
हमारे पास ही है, ठीक है?
यह heap में बड़ाओगा.
This will be in the heap memory, right?
When we pushback करो,
तो आप आप ही क्या करो?
Heap में ही एक array बनाओगा और,
of one more size.
Now, you will copy this data here, one by one.
So you are copying this data,
and at last you put this x.
## [86:00]
Okay?
You increase the size variable कि size एक जयादा हो गया पहले से.
And आप कहते हो कि इसको अबाग remove करो memory से,
हमारा ही ultimate आ रहे है.
क्या कर रहे हैं कि क्या कर रहे है है?
Got it?
Now you will say, sir, अगर हम यह करेंगे,
तो pushback तो हमारा order end time लेगा, yes or no?
Pushback will take order end time.
If we do this, yes or no?
कि हर pushback पर हम क्या कर रहे हैं?
नए array बना रहे हैं?
Correct?
In reality, ऐसे नहीं होता है.
## [86:30]
मतलब यह part सही है.
Actually में क्या होता है?
What happens is, this is like we can design the separate class altogether,
कि क्या होता है, देखो.
अगर मानलो, शुरू में array से just one है, for example.
हमें बोलते हैं कि आप pushback कर दो.
तो वो एक नए array बनाएगा,
of double the size.
Copy all this data here and put x here.
अब, अभी size was, let's say size.
There are now two terms we need to understand.
One is size and one is capacity.
Initially we are saying,
## [87:00]
इसका size भी एक है, capacity भी 1 है.
When we pushback, हमने pushback की एक बार.
हम इसका size double कर देंगे.
Size becomes 2, capacity also becomes 2.
अगर फिर से बोलता है कोई pushback करो आप,
तो now we will double the size of this array.
उसका size 4 हो जाएगा.
Technical limit से size 3 हो जाएगा
because we are just using the first three elements.
But, जो capacity है, वो इसकी 4 होगी होगी.
कि अभी हमने बना दिया, next time को use कर लेंगे.
ताकि next pushback पर हमें वापस नया array ना बनाना पड़े.
## [87:30]
फिर से कोई pushback बोलता है हमको.
So we say, we already have this array.
No need to create any new array.
We can say use the same array.
Size is 4, capacity is also 4.
It is not full.
Again, let's say कोई बोलता, pushback करो आप.
So now what it will say, we will make a new array of double the size.
अब capacity इसकी हो जाएगी 8, size हो जाएगा 5.
We will only use first 5 places.
अब for the next 3 requests, कोई बोलता, pushback करो आप.
We can use the same array.
## [88:00]
No need to copy.
कोई बोलता, pushback करो, use the same array.
No need.
अब size 27 हो चुका है.
Pushback करो, size 8.
Again array is full.
अगर तो फिर से pushback बोलेगा.
Now we will make the array of size 16.
We will use only 9 values, 9 places for now.
And 16 is the capacity.
कैसे सब को थोड़ा बोत समझ आ रहे है?
कि हाओ वेक्टर को जो pushback हो, कैसे work करता है internally?
A little bit.
Do not worry समझ याना, तिसको हम फिर सचे से करेंगे.
We will build our own vector class अचे से एक बार.
## [88:30]
We will build our own hash map class, विशने फिल चीज है हमारे पास.
जयसे हो, hash map हो गया, hash set हो गया, vector हो गया, stack, everything.
We will code this on our own, कि प्रपर हम scratch इसको लिख सके, ठीक है?
So, internally vector कुछ यही है, vector अटर दौट एक array ही है,
which is managing all this stuff.
So, everything is based on pointers.
Memory management, right?
Delete करना पड़ेगा, सब्सक्राइब करना पड़ेगा.
If you do not understand these concepts, then how will you be able to implement all this stuff?
यह नहीं नहीं पाऊ गया.
Yes, Ravindar, correct.
So, that's why it was important to take two classes, तभी लिए लिए दौट ग्लास यहा, ठीक है?
## [89:00]
Okay, ठीक है?
We got some gist of vector as well, vector as well, ठीक है?
Now, I'll just give a very small intro for linked list and then I'll wrap it up, ठीक है?
Now, guys, like we have discussed about stack and heap memory, है न?
Now, we know that arrays are continuous in nature, ठीक है?
Arrays are continuous in nature, तो यहर अगर मालो हमको बहुत बहुत बहुत आरे चाहिए, like this.
ठीक है?
Now, can you make such a bigare?
## [89:30]
Can you make such a bigare?
Itनी हमारे पास continuous memory ही नहीं है, yes or no?
Memory मालो हमारे पास है, but we don't have together.
कि मालो हम बहुत नहीं बहुत बहुत.
## [90:00]
Thank you.
## [90:30]
Thank you.
## [91:00]
Thank you.
