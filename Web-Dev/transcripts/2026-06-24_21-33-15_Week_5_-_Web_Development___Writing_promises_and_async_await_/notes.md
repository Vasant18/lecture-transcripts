# Week 5 - Web Development | Writing promises and async await | 13/02/2026

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
Thank you.
## [01:30]
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Hello.
Hello.
How's everyone doing today?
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
## [02:00]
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
were doing. Very simple things that I asked, you know, create a to-do application, back-end,
front-end, and a lot of people weren't able to do it. So happy to share that after the class,
Mikey, I mean, if people want access to that recording, please give them access to that
recording. With that, we'll keep things off with today's class. A really tough concept,
then a lot of easy things for a while, slightly tough concept to digest. I'm assuming not everyone
will be able to understand it, which is fine as well. Even if you don't understand what I'm
## [02:30]
talking about today, it is mostly fine because creating a promises is usually something you would
do if, I mean, a few places in your code races, but also, you know, something you need when you
have an interviewer like me, who really likes to see if people know this or not, you know,
makes them answer a few interview questions around this. So I'll take you through what those
interview questions are, the kind of questions I ask. Generally, what we're learning today,
if you remember from the last class, this is everything that we've done in week three and
four. There's one thing that we did not yet to do, which is how to write your own promises,
which is the harder bit to cover today. We'll probably skip this one, writing your own promise
class. If you want, we can discuss towards the end, async await syntax, and then practicing a bunch
## [03:00]
of things. That's going to be the high level for today. How many of us already know this? How many of us know?
I'm assuming people know a lot of this minus writing your own promises, which is, you know,
usually the harder bit. It's a 50-50, so we go slow. It's
actually 53%, no, 47%, yes. So either way, we're going to go slow. We'll understand how
to write your own promises. We did this last week. You guys should do a bunch of practice
of this on your side as well, because this isn't very trivial. And a lot of times this comes with
practice. So don't be surprised if you don't get it the first time. Hopefully, you get it, you know,
after a few iterations. With that, we'll start off with the basic definition of what is a promise,
## [03:30]
which again is just abstract theoretical things that don't really matter. Practice
more of what a promise is. But just to go through the theory ones, a promise in JavaScript
is an object. Harkirat. So it is an object that looks like this. Let user equal to name
Harkirat. Aisa object. No, no, no. It is a promise that looks like this. Const P equal to new promise.
Do we remember what this new something syntax means? We did this last week. What is this?
What is promise? It is a class. It is a class. This is what we discussed last week. And when we say
promise is an object, we mean it is an object of this class promise. And it is not the traditional
## [04:00]
key value pair object that we have learned until now. Promises are an object of the promise class
and not the traditional promise object that we have learned until now. It represents the eventual
result of an asynchronous operation. Represents the eventual result of an asynchronous operation.
What is an asynchronous operation? fs.readfile, if you remember, is an asynchronous operation.
SetTimeout, if you remember, is an asynchronous operation. Even fs.writefile,
if you want to write to a file, you still have to ask the operating system, which might take its
own time. And hence, this is also an asynchronous operation. There are other examples that we
## [04:30]
haven't touched yet. I'll just briefly touch on them. Just need to set one thing. Yeah, that looks
good. Database calls, network calls are also examples of asynchronous operations that we will
see eventually. These asynchronous operations we will actually deal with over our life cycle of
software development. These are not really needed. Rarely do you write to a file in real software
development in a full stack project. Rarely do you read from a file. You do setTimeouts from time to
time, but you don't do them as often as database calls and network calls, which is where this
will actually come into picture. Now, to keep things simple, the way we are doing it is this,
but ideally the way to do it is, or where you will actually see these promises is in database calls
## [05:00]
or network calls. It represents the eventual result of an asynchronous operation. If an asynchronous
operation is the final result, when you do fs.readfile, what is the result of this? It is the
contents of the file. If you remember, this is how we did fs.readfile.
Do you remember how we did fs.readfile? It was something like this, fs.readfile, the name of the
file, the encoding, and then a function that would get called whenever this actually succeeds. So this
function that I have defined at the end over here, this function gets called whenever the file is
## [05:30]
actually read. The eventual completion of this readfile call is the calling of this function.
When this function is called, that means eventually at some point readfile completed. Why did it
eventually complete? Because readfile is an asynchronous operation. When node.js you write
fs.readfile, it might take one second, it might take two seconds, it might take 10 seconds,
because the operating system will in its own time check, do you have access to this,
is someone else reading this, or the operating system might be busy. So it's not necessary
if you want to read a file synchronously, the way we would do it is const data equal to fs.readfile.sync.
## [06:00]
We have learned about both of these functions. One gets data synchronously, which basically means
that it just keeps your thread busy over here, while the file is being read. If the file reading takes
two seconds, your thread is sort of stuck here, it can't do other things, which is why readfile is
better than readfile.sync. This will make your JavaScript thread stuck over here. This will let your
JavaScript thread go to the next line of code, and eventually, this function will get called
whenever the file is read. Promises represent something similar. It is an object in JavaScript
## [06:30]
that represents the eventual completion of an asynchronous operation. Callbacks and promises
sort of do the same thing. Promises is considered to be better syntax, more cleaner syntax,
more modern syntax, to write the same thing. Promises did not exist until 2014-2015,
callbacks were the only way to do asynchronous operations. Now, promises and callbacks,
there are two ways to do asynchronous operations. We understand callbacks, we're learning promises today.
Every asynchronous operation either yields a success or a failure. When you
do fs.readfile, it might throw an error, the file might not exist, you might not have permissions
to the file. And in that case, whenever this function is called, error actually represents something.
## [07:00]
So if I write some code, if I go to cursor, and you know, if I initialize a new project really quickly,
you know, promises practice. If I open this in my cursor and empty folder, and if I write a node.js file here,
new file index.js, inside which I write, const fs.readfile, a.txt, utf8, a function that will hopefully
## [07:30]
get called whenever the file is read. If the file does not exist, which is true right now, I only have
index.js, I don't have an a.txt, then the error argument here will be something. If error, that means,
console.log error while reading file. Else, I can write something like, you know, whatever are the
contents of the file. So, every asynchronous operation might yield success, might yield failure.
In this case, what do you think it would yield? There is no a.txt here, and hence it should throw
an error. If I do node index.js, on this code right here, it indeed says, error while reading file. Why
## [08:00]
file does not exist? What if I add a.txt here, and run it? Now it prints the actual contents, because,
now, whenever this callback is called, who calls this callback? Whoever wrote the readfile function.
Whoever wrote this very nice readfile function, sends a call to the operating system, operating system tells
the function caller, this thing is done. If you remember the callback queue, event loop,
uske through, finally, this callback gets called with the right arguments based on if it was a success
or a failure. Promises do the same thing. That represents the eventual result of an asynchronous
## [08:30]
operation, either success or failure. It is commonly used for things like these: reading a file, writing
to a file, clocks, database calls, and network calls. Now let's understand, how do you create a
promise? The kind of states a promise can have, and then, how do you use that promise that you have
created? So, if I, if you remember a while back, what did we say? A promise is nothing but an object of this
promise class. So, this seems like I have created a promise. Just like last week, we did something
like this, const rect equal to new rectangle. Similarly, I've done const p equal to new promise.
## [09:00]
Let me log this promise. Let me see what does it say. When I run nodeindex.js, it throws an error.
It says, promise resolver undefined is not a function. It says, you are defining a promise,
but unfortunately, this promise expects a function as an input. It expects a function inside as an input.
What does this function do? How do you use it? We will see it very soon. Let me quickly write a promise,
and you don't have to understand how it works, are we clear? You don't have to understand how this
## [09:30]
function works, what I have written over here. You can take it as a black box for now. Okay, I have
created a new class of that, a new object of that class. I have passed in some arguments inside.
If I log it, let's see what it says. It says, promise pending. A promise represents the eventual
completion of an asynchronous task. Whatever is the asynchronous task that is happening here,
we don't care. That is what console.logp is telling us. That promise is not resolved. There
are three states promise can be in pending, the state that we just saw. It basically means
## [10:00]
fs.readfile. The file is being read. That is what pending means. That promise hasn't resolved or
rejected yet. Promise is pending. The promise is right now pending. It might succeed, it might fail,
we don't know yet, but right now it is pending. That is the default state of a promise. Eventually,
if you know, this was a fs.readfile using promise, something like this, if this promise was something
like this, and then you know, I passed it a.txt and you know, utf8 just like we did. Let's say
this is a function, it is not a function, but let's say there was another function, fs.readfile using
## [10:30]
promise. Then this promise would remain in the pending state until the file is read. After the file
is read, if you log the promise, it would log with the actual contents of the file. If the promise
rejects, which means if a.txt does not exist, the promise state would become rejected or error. So,
there are three states this promise object can be in. Pending, asynchronous operation is still
happening. Fulfilled, asynchronous operation happened correctly. Rejected, asynchronous operation
happened incorrectly. Now comes the most difficult part for the day. Creating a promise. Very standard
question that I ask every time I'm interviewing here in Super 30 is create a promisified version of
## [11:00]
fs.readfile. Create a promisified version of setTimeout. Create a promisified version of
you know, fs.writefile. Very common interview question I ask. If you answer this, you're
usually in a very good category, he knows how to write a promise of its own. His own.
So, what is the question? The question is that you can make a promisified version of it. If you
remember from last week, if there is a function that returns a promise, if I define a function, you know,
## [11:30]
fs.readfile.promise. That returns a new promise.
The arguments that this function will take is, which file do you want to read? So, the file name,
what is the encoding? UTF-8 hai, binary hai, hex hai. And that is it. It does not take a callback
function as an input. Whenever you are posed a question, ke fs.readfile aata hai? Yes, aata hai.
Write a promisified version of fs.readfile. What you are supposed to do is, number one,
create that function signature, ke haan, this is the promisified version of fs.readfile herkirat,
## [12:00]
fs.readfile promise. The arguments that it takes is, the name of the file, the encoding. It does not
take a callback function as an input. This is promises, this is not callbacks. Whoever is going
to call fs.readfile promise with a.txt, utf-8, will not pass a callback as an input. This is the old
way, the callback-val-a-way. What are we creating? The promisified version of it. The better syntax,
the modern syntax. And if you remember from last week, that's how you call a promisified, that's how you
call a promise. That's how you eventually get the state of a promise, ke resolve ho gaya, ke reject ho gaya.
## [12:30]
Pre-promise, promises se pehle, a third argument was there, which would tell you,
did something go wrong, or was everything fine? After promises, if this is a promisified version
of fs.readfile, it is not right now. It is sort of an empty function right now. But if it was a
promisified version of fs.readfile, then the way to call it would be, kya whenever this promise
resolves, promise ke teen states kya thi, the three states of a promise are pending, fulfilled and
rejected. When I write, kya I'm going to call this promise dot then. Whenever this promise does resolve,
## [13:00]
that means it reaches the fulfilled state, the resolved state, then call this function,
where I can log the contents of the file, the data inside the file. But if there is an error,
then catch that error, and maybe log that error, or log something like error while reading file.
This is how I would call a promisified version of fs.readfile. How do I define it is something we
still have to learn. How do you call it something like this? If this is implemented correctly,
## [13:30]
abhi it is not implemented correctly, so of course it will not work as expected. But at some point,
we are learning how to actually implement the promisified version of fs.readfile. I will only
proceed to that. If, you know, 90% tell me, kya you understand this syntax, which we did last week.
Last week, these contents I wrote, but I said take it as a black box. This week, we don't want to
take it as a black box, we actually want to learn how this works. So, abhi kya chupa diya hai. Do we
understand, kya if this was written by someone very smart, it was written correctly, then I am calling it like
this. Yeh syntax sab se padha ja ra hai. Everyone understands, kya calling a promisified function
## [14:00]
looks something like this. This is an asynchronous function and whenever it resolves, this function
should get called. But if it doesn't resolve, if it gets rejected, then this function should get called.
Do we understand this syntax of promises, of calling a promise, yes or no?
Yeh hamne vise last week kya tha. Toh if you do not understand this, then you've probably not followed
last week. 95% is good for me. 92% is also good. Now comes the question of how do you write it. Now comes
the question of there is someone really smart who has written fs.readfile. There is
someone really smart who has written set timeout. The you know global functions that we have access
## [14:30]
to. We have to write a promisified version on top of fs.readfile. Fs.readfile toh kisi
ne likhha hua hai. It has the older syntax. We want to convert it to modern newer syntax. The way to
write it is, kya this function needs to return a promise. Whenever someone says kiska promisified
version manau, then the function you are writing needs to return a promise. It can return it like this
or it can return it like this. Both are the same thing. Ek object hai ek class ka. You can directly
return it or you can assign it to a variable then return it.
When you define a new object of this promise class, it expects one argument inside.
## [15:00]
It says, ek function mujhe input dena. And this function ke do arguments hai. Which are also
functions. This is where things get very tricky. Okay, the promise class ka constructor takes a
function as an input. But that function itself has two functions as arguments. This can get very confusing.
So, okay. Promise class ka under to I am passing a function. But this function you are saying also has
two functional arguments. So, shouldn't I write them like this? Asa kujh shakirat. You are just giving names of
## [15:30]
the two other functions. Isn't this what I am supposed to do? So, this is where you know, you have to sort of
understand ke when I was writing, if you remember, set timeout. You know, actually this is not a good
example. Let me try to explain it a different way. If I am not able to, then I will take a more deeper
example. The way promises work is, you initialize a new object of the promise, give it a function.
Is function ke do arguments hai, which are also functions. Is function ke andar, inside this
function, you write what you are actually supposed to do in this asynchronous operation. This function
## [16:00]
is supposed to do what? It is supposed to read a file in this encoding. That logic you write inside
this function. It's the promise class's responsibility to eventually run this function. Promise class ki
responsibility hai, ki aapne jo bhi is function me pass kiya, whatever function you are passing in, it
actually executes that function. When it executes that function, the promise class only passes the
resolve and reject arguments. Whoever has written the promise class, whoever has written the promise
class, it will look something like this. Class promise, that's how every class looks like. It will
## [16:30]
have a constructor. The constructor takes a function as an input. And somewhere in the life cycle of this
promise class, this function will get called. And whenever the function is called by the promise class,
the promise class will send its own set of two input functions over here, that we are having
access to as resolve and reject. To resolve and reject, we don't have to write. Whoever has written
the promise class is going to write somebody here, somebody here, and pass them as arguments
to our custom function. Our custom function's job is to number one, write the actual logic.
Actual logic kya hai hamara? The actual logic of our fsreadfile promise function is to read the file.
## [17:00]
So fs.readfile. Normal fs.readfile. Hakirat, you toh said we are creating a promisified version
of fs.readfile. Yes. But on top of the original fs.readfile. Someone has written the ugly callback
version of fs.readfile. We are writing the prettier, promisified version of fs.readfile.
We still depend on their implementation though. We still call their fs.readfile, pass the same
arguments that the user wants to be passed. The user wants to read this file with this encoding.
So what I'm going to do is, when the user calls my function, I'm going to forward his file name
## [17:30]
and their encoding to this function. Is this function promisified? No. This is our original function,
our normal fs.readfile. So it still expects a third argument which is a function, which will still give you the
same thing as error and data. Now the question is, whenever the promise class is going to call this
function, and after that the file is going to be read, and after that the control will reach here,
how do you pass the current error to the catch block over here? How do you pass? If there is an
error, bhai, here you go. If there is no error, then bhai, then that function comes out. What we
## [18:00]
want to do is, eventually we want this function to actually read the file, and if there is an error,
then we want the catch function to get called. If there is no error, we want the then function to get
called. That is why, that is where resolve and reject come into the picture. If there is an error,
bhai, reject call. Again, this reject function will be provided to us by the promise class. Whenever the
promise class calls this, our responsibility is, if there is an error in our actual implementation,
## [18:30]
something went wrong, we can call reject, we can pass whatever error we want over here. For example,
error while reading file, and whatever argument we pass over here, will reach this catch function
argument over here. So if I just forward the error that fs.read file gave me, the reject function
will get called with the same error that fs.read file gave me. I just sent it down to the catch
statement here. But if everything went well, then I will say this promise has resolved. And then when I'm
resolving, I would like to give the user what they wanted, the actual contents of the file. That is what
## [19:00]
resolved does. So in the life cycle of this function, I said return new promise. And I gave the promise
class a function. Promise class ki responsibility hai to run this function. When the promise class runs
this function, it passes two arguments. Meri responsibility hai, if the two arguments that I have
gotten, I call them appropriately. I will do my actual asynchronous operation. I will check, was there
an error during the asynchronous operation? If there was an error, reject. If there was no error, resolve. That is
what fs.read files. That is what promises do. The writer of the promise, jo bhi likh raha hai us promise ko,
## [19:30]
it's their responsibility to the asynchronous operation. Call, resolve or reject. Calling reject means
whatever you are calling reject with, the end user, kya jo catch function hai, unhi arguments ke saath
call ho ga. Calling resolve means the end user ka dot then function will get called with the same arguments.
What do you expect to see as the response here? Again, if you take this as a black box,
then tohvi understood everything, 92% understood everything. Now we have actually written the body. We'll write a few more
return the body of the promise. First time we've created a promissified version of our own. And now,
## [20:00]
if you take this as a black box, there is an a dot txt here. So what do you expect to run? The then
function or the catch function? Of course, the then function qqa dot txt does exist. So if I run
node index dot js, it prints hi there hello, which is the contents of the file. Then, if I, let's say,
call it with b dot txt, which does not exist, of course, we expect this code block to run. So if I run
node index dot js, it says error while reading file. So how do you write the promissified version of a
asynchronous, existing asynchronous callback-based function? fs.read file is an existing old callback-based
function. We have promissified it. We have created a modern version of it. And this is the syntax to do it.
## [20:30]
Return a new promise, which takes a function as an argument. You get access to two other functions in these
arguments. Do your actual asynchronous operation. After your asynchronous operation is done, if things went bad,
reject. If things was good, then call resolve. These are just function arguments, you can name them
whatever you want. I can name this r1 if I want. I can name this r2. It's just variable names that I can give.
Generally, the names that you give are, resolve, reject. That's how you would do. fs.read file,
promissified. I will do one more example, then I'll do a poll. Let's keep this handy for a bit.
Let's write another one. The second question was, write a promissified version of set timeout.
## [21:00]
What would that look like? Okay, I have to write a function called set timeout, promissified.
It is supposed to take probably the delay as an input, that how many seconds this promise should
resolve? How many seconds should pass before this promise resolves? And it will definitely return a new
promise. Again, if we take this as a black box, how would you call it? How would you call set timeout
generally? Set timeout. The function, which is, you know, the callback function where you can write
whatever you want to be printed, and then a delay. This is how you generally do set timeout. Set timeout
## [21:30]
means there's no error state. You can always expect that after one second or, you know, a few seconds
after that, based on how big the callback queue is, set timeout will call this asynchronous function.
So there is no reject state, there is no error state, there is only a resolve state. The question is,
how do you write a promissified version of this? When we write a promissified version, we are
definitely going to do something like this. Set timeout promissified. After one second, dot then,
run this function. We understand how to call promissified functions. We have not written this one yet,
but that's how you would call the promissified version of set timeout. Always, the argument will be
## [22:00]
one less than the arguments of the callback function. The callback function had two arguments.
Function followed by number. Promissified mein hamisha ek argument come hooga, the callback is never
passed in. The same is true for fs.read5. When you do fs.read5, a.txt utf8, the third argument,
the callback, you don't pass in its promissified version. Promissified version mein sirf two arguments.
So you never pass the callback function in its promissified version. Dot then console.log,
one second has passed. That's how you would call the promissified version of set timeout. Question is,
## [22:30]
how do you define it? Should be very simple. Create a new promise. Isko ek function paas kardo,
which will take two arguments, resolve and reject. What do we want? If this promise should resolve
after one second, just say the statement. Promise should resolve after one second. That means,
I need to call set timeout. The actual set timeout callback, voila. And I need to call the resolve
function after one second or whatever the delay user has passed. If the user has passed 10 seconds,
then after 10 seconds. What will this do? It will resolve the promise after delay seconds.
## [23:00]
This is one second. Then this promise will get resolved after one second. If this was 20 seconds,
this promise would get resolved after 20 seconds, so on and so forth. So that is how you would create
the promissified version of set timeout. If I run this code now, the first one will print error
while reading the file. The second one will print whatever. One second has passed after one second.
So if I run node index.cs, notice error while reading the file. And after one second, one second has
passed. If I change this to 10, then it will first print error while reading the file. And after 10 seconds,
it will print whatever is my resolve function over here. Resolve function
has said that when the promise will be resolved, then it will call. Whenever this promise resolves,
## [23:30]
then this function should get called. And what did the promise resolve? When did the promise resolve?
After delay seconds. I returned the new promise, whose only job was that delay seconds
after delay seconds, it called resolve. So after delay seconds, then got called. These are the two sort
of timely questions that I asked that probably 90% of the people, you know, who have been doing
JavaScript are not able to answer. Do we understand fsread file promissified? Set timeout promissified,
and you know, every asynchronous operation that you can think of, you can create a promissified version
for, although now most of the functions that are present, most of the libraries are present,
## [24:00]
by default expose promissified functions. These days, you don't have to write promises yourself a lot,
because the libraries that we will be using eventually for, do you remember what we discussed
in the beginning of the class? For database calls and network calls. This is where we actually see
asynchronous function calls. These asynchronous function calls, you rarely do in a full stack
project. Whatever library you use to do database calls, whatever library you use to do network calls,
will most probably anyways be built on top of promises. And hence, we rarely have to write promises
ourselves. Most of the times, we just need to know how to use a function that is promissified.
Do we understand the promissified version of fs.read file and set timeout? Let me do a poll.
## [24:30]
Only 83% understood. So, we will take a small detour. Or should we learn async await first? Let me take
a small detour, two minutes. And you know, we'll discuss this later also. Async await syntax,
we'll read it. Come back to more questions. Any specific questions that feel confusing over here
to the 17%. But why we use promises? Great question. Why do we use callbacks? Because whenever you're
## [25:00]
calling, you know, fs.read file, if you remember, we discussed this back then. Okay, why do you need
callback functions? Why can't I simply do this, you know, utf8, let contents of the file equal to this
thing? Why do I need a callback function? Because this is an asynchronous function call. While this function
call is happening, you want that if there is a for loop after this, that for loop should keep on
running while the contents are read. Then eventually when the contents of the file are read, then we
## [25:30]
want contents here. But the problem there is, that if you want fs.read file to happen, and while it is
happening, you want this for loop to run. And then after the contents are read, you want control to reach
here. When control reaches here, it will still be for loop. Which is why, if there is ever an asynchronous
function call, it will definitely use callbacks. So that whenever the function succeeds, only this
much scope is called . Fs.read file got fired. The for loop is running. And then whenever the file
is read, control reaches here. That is why you need callbacks. Promises are just a modern way to write
it. It is not like you need them. But today they are widely adopted and hence everyone uses promises
## [26:00]
for asynchronous function calls. If you want to read a file, you will call a promissified function. If
you want to write to a file, you will call a promissified function. If you want to set time out,
you will call a promissified function. If you want to do a database call, you will call a promissified function.
It's just practice not to do it. It is not similar to closures in Rust. Not even remotely. It's more
closer to futures in Rust. Futures in Rust are closer to promises in JavaScript.
Okay. Someone wrote a nice long question. Let's try to copy and paste it here.
It is TypeScript. Let me convert it to JavaScript. Someone said, can you explain the below syntax,
## [26:30]
how it works? I have it somewhere. Sure, we will. There are two things over here. One is a
immediately invoked asynchronous function, which is, you know, this extra function call right here. And the
other is an asynchronous operation. We have to understand both. This is how you define an asynchronous
function. This is how you immediately invoke an asynchronous function. We will come to this
after we have done what asynchronous functions are. How did you write the code? Quick overview.
Okay. I'll go through it one more time and recap it. Are resolve and reject are actually the function
## [27:00]
that we call inside that and catch? No. Beautiful question though. Resolve and reject are not exactly
these functions. It would depend on the implementation of the promise class. But I don't think that is
true for many reasons, because I think, let me confirm this actually. Both of them show, okay,
they're not the exact functions. When you call resolve here, I've already written this code first,
and this function gets called first, and then dot then gets called. And hence,
Jabab resolve ko call karariya. It's not like this function is exactly this function. But yes,
whatever this function is, eventually calls whatever you have, you know, passed to then over here,
## [27:30]
whatever you have added as a resolve listener. Jabdi resolve hoja, ko call karariya. This resolve
function will eventually call it. This resolve function is not exactly this function, but it
transitively gets called by whatever this resolve function is. Can you explain line 21 ke under data
pass ho ra hai, I don't understand the calling part. Line 21 ke under, okay. Do we understand this?
This is a simple function called, just like we call sum one comma two. And this usually returns,
you know, the sum of these two numbers, which is again a number. The thing is, when you call a
function that is promissified, jo magical promissified function, it does not return a number
## [28:00]
or a string. It returns basically this, a new instance of a class. It returns an object of a class.
To the p variable that over here is not a number, not a string. It's an object of class rectangle.
On this object of class rectangle, there exists a then function that I can call.
Jiske under, I can pass another function that I want to be called, jabdi yeh promise resolve hoja.
If you read like this, it becomes very obvious, that p dot then yeh function call karariya.
Jabdi yeh promise resolve ho, yeh function call karariya. You can write it like this, or you can write it
## [28:30]
like this. Whenever fs dot read file, whenever fs read file promise resolves, call this function.
If it rejects, call this function. This is just the syntax of you know writing this,
which is nothing but whoever wrote the promise class exposed this and this as two functions.
So whenever you want, ke yeh promise ka kam hojaai sab sabi hojaai, it resolved correctly,
you were able to read the file. You tell the promise, yaar is function ko, please call karariya.
And if something goes bad, you tell the promise, please, is function ko, call karariya.
## [29:00]
Few people said I want to understand the implementation of the real promise class. We can get to it towards
the end of the class, let me finish a bunch of other things. Some people said you theoretically
understand, but you really want to understand ki are a promise class under se dikti ka si hai.
How is this promise class, you know, actually implemented? I mean, it looks like an interface
here, but effectively it's a class that implements this interface. How do you write something like
this? We can come to it again, I can, you know, if you think from first principle, it's not too hard to
design, but let's get to it when we get to it. Why do we need to put promises this way?
Now libraries are present, have inbuilt promises in them. Sometimes it might happen a library doesn't
use it. Sometimes you might want to write a function that returns a promise that under the
## [29:30]
hood calls two promise calls. So I can give you such an example, for example, you know, you might
want to write something like this, const function, fs read and write file promisified, whose job is
to take a file path and an encoding as an input. And it should read a file, maybe do something with
it, convert it to uppercase, write back to the file. Even though, let's say, let's say, fs
read file promisified existed, fs write file promisified existed. You already have these two
## [30:00]
functions, there might be a requirement that you can make this function. Now here, you will have to
return a new promise that will resolve after first calling this one, which I'm saying already exists,
even though it doesn't exist, it might exist. Let's say it did exist, then you have to call it first.
Then after you read the contents of the file,
let's say you have to convert it to uppercase, so contents equal to contents dot two uppercase,
which will convert all the small letters to capital letters, and then you're supposed to write back
## [30:30]
to the file. So then you can use the other promisified function to write back to this file,
and then you will actually resolve. So even though I am using two functions that are already promisified,
it might happen that I have to write my own function that uses two of them. That is why we're learning it,
even though libraries, most libraries return promisified functions, you don't have to write them,
but there might be a requirement, okay, one library does expose this and this, but you're supposed to create a
combination promisified version of them. In that case, you need to know how to write promises.
What does this one do? It will read the file, it will convert it to uppercase, it will write back
to the file. So if I call this with, you know, a.txt utf8, what it will do is, it will read this file,
## [31:00]
convert it to uppercase, write back to the file.
Because these functions don't actually exist, but if they did exist, then you know, it would have read
this file and convert it to uppercase. We will be doing this as an assignment very soon. Any more
questions on this? I tried promisified version of set interval. This is where it gets a little tricky.
Set interval specifically resolves multiple times, right? So it's not the best example of a
promise function. A promise is used when you want to resolve or reject once. If you want to continuously
resolve, then promises are not the best approach. Set interval is a very specific use case,
## [31:30]
well, this doesn't make sense. It makes sense on a network call, a database call, a read file,
a write file, where you will start the function call and then either resolve or reject. If you want
to do something continuously, promises are not the best way to do it. What benefit do we get by
promissifying read file, promissifying set timeout? You have to go to the last week's class. What did
we discuss last week? Fallback hell, you know, modern syntax, so on and so forth. There's a very big
reason to promissify functions, which is async await syntax, this thing right here, which we're coming to
very soon. When you write this syntax, then you will see the real power of promises.
## [32:00]
This looks like a very big benefit of using promises, because if your function is promissified,
you can actually use the async await syntax in JavaScript, which is something we're learning very
soon. Without promises, what was your question? Your question was, what benefit do we get by
promissifying read file and set timeout? And the answer is, if you do promissify them, then you can
use the modern async await syntax. You cannot use it if you have the callback based read file and set timeout.
Can we make promises mutable, like change the result after it gets resolved or rejected? I
think you can't do that. Let's try it. Can you resolve a promise multiple times? I'm unsure on
## [32:30]
this. I feel like I've had opinions on this and then, you know, been wrong. So let's do this.
Let's create a promise that resolves three times. Let's call p.then, promise resolved.
It only gets resolved one time. So even though I called resolved three times, once with one,
once with two, once with three, the data that got logged was only one. So if you do try to resolve
a promise multiple times, which is what you were doing when someone did a set interval,
## [33:00]
unfortunately, only the first time, whatever you have resolved reaches this specific, you know,
then function callback. You can't resolve a promise multiple times. Even if you do,
this function will only get called the first time. Explain finally also, yeah, there's one more detail
here. You can run something, you can also add one more thing here. A while back we wrote, you know,
let's take the simplest version of a promise function, which was, you know, fs, sorry,
setTimeoutPromicified. We wrote that a while back. Let me just command Z and reach there.
## [33:30]
This is setTimeoutPromicified. I can call setTimeoutPromicified. And you know,
this is what the syntax looks like. There is one more thing here. If you call a promise function,
you can call dot then on it. You can call dot catch on it.
You can also call dot finally on it. Can you guess what finally does?
An error came. We say that an error will never come when you're calling setTimeoutPromicified,
because if you look at the implementation of setTimeoutPromicified, I am never calling reject.
If you never call reject, catch will never get called. Finally, let me print something like,
## [34:00]
finally, after either then or catch ran. Can you guess what finally does?
Irrespective of what ran, be it then or catch, finally always gets called. Finally
I don't care if it happened or catch, finally everything happened. So when does it finally get called?
After either then or catch is called. So if you want to run something, irrespective of which one
of these got called, you write a finally block as well. Irrespective of this got called or this got
called, finally will always get called when either one of these two gets called. That is what finally does.
I'll answer that. Can you explain? Okay, we'll come to promise.a, all promise.a, raise, promise.a any very
## [34:30]
soon. They are important. Promise.all is important. Promise.race might be important. Promise.all is
definitely important. We'll come to it at some point. We'll solve some assignment questions today as
well. Before that, let me do a quick poll. How are we feeling now? I think either way, I'll proceed to
async of it, finish it up. It's very simple. And then, you know, I can come back to this. How many of us
understand this? We're good to go on promises, writing your own promises. .then.cat syntax,
90% is good. So it's building down to 87%. But we'll come to it very soon. We'll write a few
## [35:00]
questions. We'll do a bunch of practice, which is all you need for, you know, this mostly. Let me
rewrite the fs.readfile.promisified function. It will take a file path as an input. It will take
the encoding as an input. It returns a new promise, which could either resolve or reject.
I will do a fs.readfile.inactuality with the file path that the user sent, with the encoding that the
user sent. And whenever this resolves or rejects, which basically means whenever this function gets
called with error data, if it got called with error, I will reject this promise that something bad
## [35:30]
happened. File was not read. If everything went fine, I will simply resolve with the contents of the file.
This is how we have written it. Now, there are two syntaxes to call it. There are actually two ways to
call it. A promisified function. Callback function, you can only call one way. Promisified function,
you can call it. Two ways. What is the second way? The second way looks a little weird. It looks
something like this. Async function main. Let me write a main function for now. Okay. Why? We'll
come to later. I've written a main function. When I'm calling fs.readfile.promisified,
## [36:00]
I will not call it jasim.pele call correctly. How are we calling it before? Something like this.
Dot then function data console.log data. So ugly to write. Dot catch function, you know, error,
console.log error. Very complicated. If I asked you, please read three files,
a.txt, b.txt, c.txt, one after the other. Pele a.txt, readgaru. After that is done,
then read b.txt. Then what would you do? You would call this again with b.txt. Dot then function
data console.log data of the second file. Dot catch function, error, console.log error. So on and so
## [36:30]
forth. Just reading a.txt. And after a.txt is read, then reading b.txt. Let's say error
is not coming. So let me just remove all the catches to make this slightly easier to read.
Let's say we assume that no error will come. Then also read the first file. After that is done,
then log the contents of the first file, read the second file. After that is done, log the contents of
the second file. Then read the third file also. Okay, c.txt. After that is done, then log the contents
## [37:00]
of the third file. It's not a little hard to read function. Isn't this function really hard to
read? Yeah, fs.readfile.promisified. Dot then, log the rate of the first one. After that is done,
call fs.readfile.promisified on the second one. Dot then, log the contents of the second one. Then call
fs.readfile.promisified on the third one. Dot then, log the third one. If I call the main function,
it will work. Let me quickly add a b.txt, hello from b.txt. And then let me add a c.txt, hello from
## [37:30]
c.txt. I've added three files. b.txt, c.txt. The running mode index.com works. Hi there,
hello, that's a.txt, that's b.txt, that's c.txt. It does work. But the main function looks very,
very ugly. Very hard to read. What if, eventually we have to call this function and we are assuming that
this promise will never reject. It will always resolve. Wouldn't it be nice if I could write
something like this. Let file one contents equal to pahla promisified function call.
Let file two contents equal to dusra promisified function call. Let file three contents equal to
## [38:00]
tisra promisified function call. This syntax, so easy to read. But will it work? If I do a console.log
file one contents, what do you think it will print? Dego dikhne me toh very clean. Amazing very clean
syntax compared to the very complicated thing that we had written. But will this work? What does this
function return? Does it return a string? No, it returns a promise. If I log these three,
what do you expect to see? Promise pending, promise pending, promise pending. That is not what we want.
We want the actual resolved value of the promise. I want to print the actual resolved value of the promise.
## [38:30]
I can either go down the dot then dot then dot then color out. Or if this is a promisified function,
I can use the async await syntax. What does the async await syntax do? The async await syntax says,
if you are calling a promisified function, you can call dot then on it, or simply write await in front
of it. What that will do is, whatever this resolves, will come in this variable. So easy,
clean to write. One line way, we do not have to write any dot then, any, you know, inundations,
## [39:00]
any functions. Just by writing await over here, what will happen is, this function call, whenever it
resolves, it will return the contents to this, you know, variable. Same for this, same for this. If I run this
now, it does work as expected. Hello there. Hi, hello from B.txt or from C.txt. But it begs a very big
question. The asynchronous power went away. What was the power of asynchronous functions? When you
are calling an asynchronous function, while the asynchronous function is happening, a for loop
would run after that, right? There are other things your thread could do. That was the whole point
## [39:30]
of using asynchronous fs.read file, rather than simply doing fs.readfilesync. A very common thing you can ask is,
this is the same thing. This code will also do the same thing. This code uses the synchronous version of
fs.readfilesync, which we know is bad. It's bad because your thread would get stuck here. If after
the main function, I write a for loop or if I write, you know, console.log. Hi, console.log. Hello. And,
## [40:00]
you know, a bunch of other computationally expensive things. What would happen is, as soon as you call
main, main function call and thread will remain stuck here until the file is read, which could take
one second, two second, ten seconds. Then it will remain stuck here. Then it will remain stuck here. And
then three contents will be logged. Then main control will be out. Then I will write hi and hello.
That's how synchronous operation works. We wanted to make it better, which is why we created this
promissified version of this fs.readfilesync function call. But now the syntax that I wrote, where I
## [40:30]
converted this to async, and these three function calls that I did were to fs.readfile.promissified,
and I added an await in front of them. Looking at it, it seems like we're back at the same
problem. That the main function got called. And whenever it got called, control reached here.
And if I read this code, it seems like the thread would remain stuck here. And then control would
reach here, thread would remain stuck here. Control would reach here, thread would remain stuck here.
Then three would be logged. And then I will see hi and hello. So, did we lose all the benefits
of asynchronous function calls when we used this async await operation? What do you think,
## [41:00]
if I gave you two options? Does hi, hello get printed first? Or do the contents get printed first?
Select yes, if you think hi, hello gets printed first. Select no, if you think the contents of the
files get printed first. If this was synchronous, then contents of the file would get printed first.
Select yes, if you think hi, hello gets printed first. Select no, if you think the contents of the
file. It says 80, 20, 80% are right.
The thing is, even though this looks like, you know, a bunch of synchronous function calls,
they aren't. This is an asynchronous function call that we are awaiting, which would yield the
thread to this hi and this hello. Then eventually control would come back here. Whenever the callback
## [41:30]
QK through, you know, the function actually gets resolved. Async await is just syntactic sugar on
top of the dot then one syntax. Antame, what I'm writing over here is very close to what we were writing
before with a bunch of dot dens. It's not that we've added synchronous SNES to our code. Our code still runs
asynchronously. The thread will subsequently reach this main function call. It will reach here. And
because it is an async function that I'm awaiting, the thread will move on to hi, to hello. Then
eventually come back here, whenever that function resolves. So if I run node index.js, hi, hello gets
## [42:00]
printed first. And then the three async operations get printed, which is exactly what we wanted.
The thread should be able to do other things while the asynchronous operations are being operated.
That is what async await syntax let you do. It's just syntactic sugar on top of promises, which means
under the hood, it is still doing a dot then a dot catch. So your performance is not like, you know,
you're any worse or, you know, that your thread is becoming stuck over here, but it's so much more
readable compared to the code that we had before, which was, you know, like this much more readable.
It reads like synchronous code, but it's asynchronous code. It reads like synchronous code.
## [42:30]
There are three synchronous function calls, but actually asynchronous function calls that have been
awaited. I did not change this at all. This function is still the same, but the way I am calling it
has changes. I'm now calling it with async await syntax rather than calling it with the dot then syntax.
So there is to recap, callback based async functions. What is a good example of this?
fs.readfile, fs.writefile, setTimeout. The second category is promises with the dot then syntax,
which we just saw. The third is async await syntax. When you're calling functions using the async await
## [43:00]
syntax, you're awaiting them. The third is the most call it modern one, call it most used one.
The third is the most call it modern one, call it modern one, call it modern one, call it modern one.
## [43:30]
Thank you.
## [44:00]
Hello, can you guys see me?
Hello, my guest, can you guys see me?
Are you good to go?
Probably not.
Oh, yeah, I don't know, right?
Hello, Power Cut, yes, Power Cut Analytics is cool.
## [44:30]
How you guys doing, party?
All right, let me share my screen.
Not on your side, it's on my side.
Coding in the dark, guys, coding in the dark.
Let me just look at the chat until the light comes back.
Anything specific that you guys want to talk about, let me look in the Q&A as well.
Hopefully, you see everything next time will be out.
I'll do a poll very soon.
Yeah, everything else is simple.
This is the only difficult way in a lot of practice.
## [45:00]
I'll probably pick up a bunch of questions and answer them.
Do we have any questions?
Do we have any questions?
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
## [45:30]
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
I'll do a poll very soon.
All right.
## [46:00]
I think I'm back.
Let me.
My spot.
Oh.
I'll do a poll very soon.
Okay.
I'll do a poll.
I'll do a poll.
I'll do a poll.
I'll do a poll.
I'll do a poll.
## [46:30]
I'll do a poll.
I'll do a poll.
I'll do a poll.
I'll do a poll.
I'll do a poll.
I'll do a poll.
I'll do a poll.
I'll do a poll.
I'll do a poll.
I'll do a poll.
I'll do a poll.
I'll do a poll.
I'll do a poll.
I'll do a poll.
I'll do a poll.
I'll do a poll.
I'll do a poll.
I'll do a poll.
I'll do a poll.
All right.
All right.
So we proceed.
There's not much left.
I'd just like to do a bunch of practice with the questions that you guys might have been
## [47:00]
given.
There's one last slide, which is defining your own asynchronous functions.
And this has a bunch of, you know, what do you call it?
Assignments in it.
So let's try to do a bunch of these assignments.
Write a function that reads the contents of a file.
Okay.
Trims the extra space from the left and the right.
Writes back to the file.
You guys might have heard of compression algorithms.
You know, you, not compression algorithms, but you know, compression software.
You added a compression software, a cleanup software to your machine.
And after you did that, your machine lost, you know, 2gb, 3gb, something like this.
## [47:30]
The question is similar.
Okay.
Let's say there is a file called a.ext.
And for some reason, there's a lot of spaces in the beginning.
There's a lot of spaces at the end.
Your job is, your Node.js program's job is to read the file.
Remove the extra spaces from here.
Remove the extra spaces from here.
Then write back to the file.
So you're sort of writing a compression algorithm.
How would you do this in the callback approach?
You would do something like this.
Const fs equal to fs, fs dot read file.
What's the simplest approach?
Read file sync use, Carlo.
Let contents equal to fs dot read file sync.
## [48:00]
So if I log this, you will see a lot of spaces in the beginning, a lot of spaces in the end.
Let me introduce you to a function that you can call on strings on JavaScript.
There is this function called dot trim that you can call.
That would trim this string from the beginning and the end.
What would this do?
Basically what we want which is, remove the extra space from the beginning and the end.
From this variable, it will remove the thing.
## [48:30]
So if I run it again, it looks as you would expect.
So what I can do is, read the file.
Const trimmed contents equal to this.
And then fs dot write file synchronously again, a dot txt and then trim the contents.
This is the simplest way to solve this assignment.
The assignment mean, read the file, trim the contents of the file, remove the extra spaces
from the beginning and the end, right back to the file.
If I run this, you will notice all the extra space got removed from the beginning and the end.
So this is what it looked like before.
And as soon as I run my program, it gets trimmed, which is exactly what we wanted.
## [49:00]
But is this good?
No.
Why is this not good?
Because it uses the synchronous function calls.
So if my thread was supposed to do other things, it can't now.
Approach number one, sync function calls.
What is approach number two?
Asynchronous function calls.
So let's do that.
Let me read this file asynchronously, which means eventually this function will get called
whenever the file is read.
After the function gets called and I get some contents, I will trim those contents.
And then I can call read file again asynchronously.
This is the file.
These are the trimmed contents.
## [49:30]
And whenever that is done, I will simply log on the screen, something like.
Done.
This is the asynchronous way of doing the same thing, which is better.
Why is it better?
Because when you call fs dot read file and fs dot write file, oh wow, it's back.
Now, what would happen is, if your thread was supposed to do other things, it will be able to.
Of course, we are not doing anything else.
It really doesn't matter.
But if you weren't doing other things, it would be nice.
In an interview, in a bigger program, you will not just do this.
You will do a hundred different things.
And hence, you should always call it asynchronously and not synchronously.
Does it work the same?
There are a lot of spaces here.
So, this is approach number two, which is still callback-based, but uses the asynchronous function
## [50:00]
calls.
Approach to callback-based async function calls.
Callback-based sync function calls.
We have two approaches of solving the same problem.
The third approach would be a promissified approach of doing it.
So, let's see what the slides say.
In the callback approach, the function signature would look something like this.
Oh.
Okay, the question is a little different.
Not too different.
Basically, it means whatever you are writing needs to be, you know, written inside a clean
## [50:30]
file function, which takes the file path as an input.
So, the assignment says, write a clean path function that takes a file path as an input.
That's a.txt or b.txt or whatever.
And then do, you know, whatever you want to do.
So, this is how we would do it, if we were doing it in an asynchronous way.
If clean file was done using callbacks, using callbacks.
So, you would want to print, that yes, it's gone.
You would want to print.
Whenever clean file function resolves, it is doing two things.
Reading a file also, writing to a file also.
Whenever both the things are done, we would like this callback to get called.
If this was 2013, when promises did not exist, this is how you would write.
## [51:00]
The clean file function.
Why did I add a callback here?
Because we are writing a new modern function called clean file.
Whoever uses this function, would want to know that this file is read.
Whoever is, this is us writing this function.
This is someone else using that function.
That person would want to know that the file is clean.
After the file is cleaned, read, trimmed, written back to, he might want to print something like, you know, done cleaning a.txt.
Our job is to write a function, back in 2013 when promises were at the theme.
## [51:30]
That takes a file path and a callback function as an input.
Our job is to call the callback function whenever everything is done.
Whenever the file is read, contents have been trimmed, and file is written back to.
When the file is written back, then we will call the user's callback function.
So the user can call, you know, done cleaning a.txt.
This is the asynchronous but callback way approach of solving this problem.
Done cleaning a.txt, a.txt actually got clean.
If I run it again with some extra spaces, extra spaces got removed.
That's how you would write it if this was 2013, there were no promises and someone asked you to create, you know, a clean file function.
## [52:00]
Let's write this as approach number one.
You could write it synchronously also.
That would be approach number one id and this is approach number two.
If you are supposed to do this, then, you know, it would again be something like this.
Read file sync, file path utf8, and that's it.
And fs.write file sync, you know, something like this.
In this case, whoever is calling your function can be sure that your function is sync here.
## [52:30]
So this is basically something like clean file sync.
Because this function call, it will keep your thread busy over here.
Your thread will not be able to move to the next client.
So now we have become async, you know, function writers.
We are writing asynchronous functions ourselves using other asynchronous functions.
Here is approach number one that only uses synchronous function calls.
We have written a clean file sync function.
We have also written a clean file function, which is an asynchronous function call.
Which one is better? Of course, this one is better.
Both of them don't use promises.
The question was, the assignment was, write a function that reads the files of a content,
trims the access space, write it back.
I took two approaches to solve it.
One, the most ugliest approach.
Here, the function that I am writing is not clean file.
## [53:00]
It is clean file sync.
Whoever will call this function, their thread will remain stuck over here.
Only after I write back to their file, will I yield the control,
and then the control will reach the next line of code.
Bad approach.
Approach number two, slightly better.
Here, I have written a clean file function.
And it is the job of this clean file function to clean the file asynchronously.
Which is why, whoever will call me, will also give me a callback function.
So that, whenever I am done cleaning the file, I can call their callback function.
Meanwhile, if they want to do other things,
if they have written a for loop, that for loop will keep on the link.
So, just like the creators of fs.readfile, wrote fs.readfile, and fs.readfilesync,
## [53:30]
wrote fs.readfilesync, and fs.readfilesync.
Similarly, I have created cleanfilesync, cleanfilesync.
Two different variations of the same function.
Do we understand approach one and approach two?
Which does not use promises, yes or no?
86% do.
This is like not even promises.
Why does someone not understand this?
I am very curious.
Anyone, any specific questions here?
Why no callback in 3 and 5 sync?
Why no callback in readfilesync?
## [54:00]
Why no callback in writefilesync?
Because they are synchronous.
Even though they are doing something asynchronous, they are synchronous.
Which is why, you know, there is no callback here.
There is no callback here.
There is no callback in our function as well.
So, how CB open/close work?
How does this thing work?
What I have done is,
user hai,
they will give me two things.
They will give me a.txt.
That will be part of this variable.
They will give me a function.
That will become this variable.
I am calling it CB.
But I could have called it callback.
I could have called it after done.
I can call it whatever I want.
I want to call the users this function.
## [54:30]
Whenever I am done doing everything.
Jab sab kuch ho gaya.
File has been read.
Contents have been trimmed.
File has been written too.
After that, I want to call after done.
After done.
Which is basically this variable.
Which is basically this variable.
Ta ki user ko ham bata pa ki.
Aapta kaam ho gaya ji.
You called clean file.
I cleaned your file.
Everything is done.
That is when we call the users callback.
That is what CB over here meant for you.
Call done over here meant.
Is read file a promissified function of read file sync?
No.
Read file is an asynchronous version of read file sync.
Read file sync is a synchronous version of read file.
## [55:00]
There are no promises here.
There are no promises here.
This code you could have written back in 2013.
Also when the promise clause did not exist.
2013 there was no promise class.
If you would write new promise it would give an error.
Promises came after that.
This is the two approaches to solve this.
Before promises were even a thing.
There are no promises on the screen right now.
Now comes the question of the third approach.
Which is promissified approach.
What if I ask you to do the same thing inside a promise?
Whenever someone asks you to create a promissified version of clean file.
The first thing you should do is.
Okay, let me change its implementation.
## [55:30]
Let me assume this does return a promissified function.
And then write how I would call it.
Let me assume this is a promissified function.
Then how would I call it?
Something like this.
Console.log file has been read.
Catch.
Error while cleaning file.
Sorry, file has been cleaned.
That's how I would call the promissified clean file.
Now we are getting into the third approach.
Which is promissified clean file.
Promissified function I would call it like this.
And how would I implement it?
The first thing you always do in a promissified function is.
You return a new promise.
It takes a function as an input that could resolve or reject.
You do the actual thing you were supposed to do inside this function.
And if everything went well.
You call resolve.
If something went wrong.
If error.
If error.
You call reject.
And then you return the function right here.
## [56:00]
Or if you want you can also write if else.
If error.
Then do this.
If error.
Then do this.
Else.
Write file will also return you an error.
So ideally, the real approach is this.
If error.
Then you reject.
Then you will reject.
Clear.
And you don't need an after done function here.
If error.
If error.
If error.
If error.
If error.
If error.
If error.
If error.
If error.
If error.
If error.
If error.
If error.
If error.
Then do this.
If error.
If error.
If error.
Then do this.
If error.
Then you will reject.
## [56:30]
If error.
Then you will reject.
Clear.
And you don't need an after done function here.
This is the approach number three.
Now writing this was really hard.
But using this.
Hopefully we understand.
Call the clean file function with the right file name.
Dot.
Then do this thing.
Dot.
Catch.
Do this thing.
So what do you expect.
To see.
When I pass it.
A dot txt.
You expect it dot then call home.
This function.
Does work as expected.
And if I know in x.js.
It says file has been cleaned.
And the file actually gets clean.
But if I pass it a wrong file.
## [57:00]
That doesn't exist.
I expect catch to them.
Error.
So now.
I have written a much more complicated.
Asynchronous function.
Which.
Not just.
Returns a promise.
That reads the file or writes the file.
It reads the file also.
Crees the file also.
Write the file also.
Now.
I have written the third approach.
Which is.
Promise.
Applied.
Approach.
Number three.
Promise based.
But no async await.
When I am calling this function.
I am not calling it using the modern async await syntax.
I am calling it using the not then but catch syntax.
The fourth approach can be.
## [57:30]
I mean there is a bunch we can do here.
You know.
But.
Let me not complicate things too much.
Fourth.
I will just change how I am calling it.
I will write something like this.
Let.
You know.
Await clean file.
Console.log.
Done cleaning the file.
This would have been really nice.
If I can do this.
Two things feel wrong here.
One is.
I have simply done await clean file.
What if.
There is an error.
They should throw an error.
I have not catched the error.
I have not written .catch anywhere.
So even though this is modern syntax.
But.
I would like to print something like.
Error while reading the file.
Or error while cleaning the file.
## [58:00]
If this asynchronous function.
Failed.
That is problem number one with this.
Problem number two is.
If you run node index.js.
It gives you a very big error.
It says.
Cannot determine intended module for most required.
At.
Top level awaits are present.
Top level awaits.
When you are writing awaits.
You can only write them inside.
An async function.
In the approach number four.
Approach one done.
Approach two done.
Approach three done.
When we go to approach number four.
Which is.
I would like to use the modern async awaits index.
Two problems arise.
Problem number one.
You can't simply add the top level.
Call await.
You have to wrap it inside.
An async function.
And then call the async function.
## [58:30]
Problem number one.
Problem number two.
If there is an error here.
Right now this will happen.
You know.
You see a very bad.
Unhandled promise rejection.
What does that mean?
Async file.
As expected.
This file does not exist.
But it is unhandled.
And hence comes a very ugly looking.
You know.
Error.
How can you get rid of this?
In the async await syntax.
Dot thenwelle syntax.
Dot catch.
That's how you catch an error.
Here.
You have to use the.
Try catch.
Try running this code.
And if something goes bad.
If something goes bad.
Then print something like.
Error.
While cleaning the file.
If you come from the Java world.
You might already know.
What try catches are.
Same in JavaScript.
When you write this.
Try.
It means.
## [59:00]
Async code.
Try.
Try.
Try.
Try.
Try.
Try.
Try.
Try.
Try.
If you come from the Java world.
You might already know what try catches are.
Same in JavaScript.
When you write this.
Try.
It means.
Try.
Try.
Try.
Try to run the code inside.
And if there is an error.
Control should reach here.
So in this case.
This will throw an error.
And now we are catching that error.
What was the error?
Unhandled promise rejection.
Now we have.
## [59:30]
Handled the promise rejection.
If I run this now.
It says.
Error while cleaning the file.
If I pass the right file contents.
Or the right file name.
I should say.
Done cleaning the file.
Beautiful.
That is another way to write.
The fourth way.
I did not change anything here.
But I did change.
You know how.
The third.
How.
I was calling the promise.
I did not change.
How I was.
Implementing the promise.
I did change.
How I was calling the promise.
But abhi kile.
Do we understand approach.
One.
Two.
Three.
And four.
## [60:00]
Approach.
Four.
Promise based.
Does use.
Async.
Now.
Performance wise.
Two.
Three.
Four.
Almost similar.
One.
Slightly bad.
Actually.
There is no difference in performance.
Because we are actually.
Not doing anything else.
In this case.
Performance wise.
All four.
Doesn't matter.
But you know.
This.
Is the most modern.
Slightly.
Very old.
In terms of modernness.
But at least perform it.
Least perform it.
So.
## [60:30]
This slightly better.
If you were in 2013.
This would have been the only way to write it.
But now that promises exist.
You should write the promise like this.
You should call the promise like this.
This is the most ideal way to call the promise.
Do we understand.
What I have done over here.
Do we understand the four implementations.
Of.
A clean file function.
92% is good.
Beautiful.
Up.
A glass.
What if I ask you.
Given the clean file function exists.
Right.
A promise a fight.
Function.
Takes.
You know.
Let's say.
That takes.
## [61:00]
A file.
Prefix.
As an input.
Let's say.
Something like.
A.
And.
Cleans.
A one.
You know.
Prefix.
One.
Two.
A.
Prefix.
Two.
A.
Prefix.
Two.
A.
Prefix.
Two.
A.
Prefix.
Three.
A.
Let me change.
A.
Hello.
Hello.
Hello.
Hello.
## [61:30]
Hello.
Hello.
Hello.
Hello.
Hello.
Hello.
Hello.
Hello.
Hello.
Hello.
Hello.
Hello.
Hello.
Hello.
Hello.
Hello.
Hello.
Hello.
Hello.
Hello.
Hello.
Hello.
Hello.
Hello.
Hello.
Are we good to go?
Alright.
What I was saying was.
Given clean file.
Already a very nice promise a fight function that is written.
Write a new file function.
Clean.
Many files.
It takes a prefix as an input.
Let's say A.
And if it gets A as an input.
It is supposed to clean A1.txt, A2.txt, A3.txt.
## [62:00]
If it gets B as an input.
It is supposed to clean B1, B2, B3.txt.
How would you write this?
Again.
You should start with.
How would I call this?
I would call it something like this.
Dot then.
Function.
Console.log.
All three files have been cleaned.
Dot catch.
Console.log.
Error while cleaning these three files.
Something like this.
What do we want?
Clean many files function will get a prefix as an input.
And then.
Call clean file for.
Prefix1.txt, prefix2.txt, prefix2.txt.
How will you do it?
## [62:30]
The first thing that comes to mind is.
This is a promise-ified clean many files function.
So let me just write return new promise.
You know.
And then write a function.
Resolve.
Reject.
And here I will call clean file once.
With.
You know.
Prefix.
Plus one.
Plus dot txt.
No sorry.
Prefix the variable.
Then one txt.
Well I must call.
Dot then.
After that is done.
Then you know.
Function.
I will call clean file again.
## [63:00]
With prefix.
Plus two.
Plus dot txt.
So on and so forth.
The first thought that comes is something like this.
I feel like.
Harkeerat said.
This is a promise-ified function.
So I definitely am supposed to return a promise.
But.
Which is fine.
You can always do that.
Slightly better approach might be.
That return new promise.
Within which I am passing the function.
Can I make it async?
Every function you can make async.
If I do make it async.
Doesn't my life become very easy.
I can simply call await.
Clean file.
Prefix plus one dot txt.
## [63:30]
Prefix plus two dot txt.
Prefix plus three dot txt.
Then when all three of them are done.
Then I will call resolve.
If either one of them break.
Then I will call reject.
This syntax isn't cool.
This syntax looks much cleaner.
Rather than writing then then again.
I am still returning a new promise.
And I am calling.
You know.
Clean file three times.
But with the async await syntax.
I converted this function to be async.
Harkeerat said.
In this case.
This promise.
Let's see.
Does this work?
There is a better approach.
But let's see.
## [64:00]
Does this work?
Clean many files.
Let me create a one dot txt.
Let me add some extra spaces here.
Extra spaces here.
Let me create a two dot txt.
Let me add some extra spaces here.
Let me create a three dot txt.
Extra spaces everywhere.
When I run.
Node index dot cs.
All three files have been clean to Stimbola.
But nothing got clean actually.
Why did my files not get clean?
Return new promise.
Prefix plus one dot txt.
Prefix is a.
So that's a one dot txt.
A two dot txt.
## [64:30]
A two dot txt.
A two dot txt.
A three dot txt.
A two dot txt.
A two dot txt.
A two dot txt.
A three dot txt.
Oh wait.
Clean file.
Which is the same as.
Oh.
Did ya?
This would be file path.
I had a hard coded value over here.
A dot txt.
It was working because that was the only file we were testing on.
But this would be file path.
Let me try again.
Says all three files have been cleaned.
If I go to this cleaned.
Go to this cleaned.
Go to this cleaned.
Go to this cleaned.
So now.
I have written.
A very nice function that people can call.
With a prefix.
And it would clean you know.
A one dot txt two dot txt three dot txt.
## [65:00]
But there is actually.
An even better way to write it.
That even better way.
Looks something like.
This.
I have not returned a new promise here.
Still.
When I call this.
It behaves like.
Snake promise return kia.
And I can call dot then and dot catch on it.
Which is very weird.
I have never returned a promise.
I have not returned a new promise.
But.
What did I say.
Async await is just syntactic sugar on top of promises.
Antame.
This would get converted into a function.
## [65:30]
That returns a new.
Promise.
And the same logic that we wrote.
Will just be written for us.
So.
If you want to create an async function.
On top of other async functions.
If you want to create a promissified async function.
On top of other promissified async functions.
It's actually very easy.
When you want to create a promissified function.
On top of non-promissified function.
Then.
Then.
Clean file is a promissified function.
On top of a bunch of.
Non-promissified functions.
Things are a little hard.
Trade a metallic.
Returns new promise.
## [66:00]
Things were very hard.
But.
If I want to write an asynchronous function.
On top of other asynchronous functions.
Life is beautiful.
Very simple to write.
No return new promise.
No resolve.
No reject.
If this rejects.
If this rejects.
If this rejects.
If this rejects.
If nothing rejects.
I can simply return whatever I want.
From here.
Hi there.
will reach this function's module over here.
If either one of these rejects.
Then my async function or my promise will get rejected.
Control will reach here.
But.
If all of them succeed.
Whatever I return from here.
Not resolve.
Hi there.
## [66:30]
It was.
When you are asynchronous.
You know.
Callback based function.
If the function that you are calling.
Is just another promise based function.
Life is much easier.
Whatever you return from here.
Is what comes over here.
You can log it.
So on and so forth.
So this would be you know.
How you would write an asynchronous function.
In the promise.
Find syntax.
Not using the promise syntax.
But it still returns a promise.
If I do this.
Let.
P equal to this thing.
Console dot log P.
What do you expect to see.
It says promise pending.
But.
Harkirat.
I did not return new promise here.
Well you don't have to.
Write an async function.
## [67:00]
Automatically use my convert code.
Writing an async function like this.
Is the same as writing a normal function like this.
Inside which a return new promise statement is written.
Dissolve reject is written.
And then you call you know.
Whatever the first function is.
Once.
And then you do you know.
Dot then.
If everything went well.
Then.
The second function.
Then you call dot then.
If everything went well.
Then the third function.
If.
Everything went well.
Then you know whatever.
You resolve.
Something like this.
## [67:30]
Even if you write this.
Under the hood.
It gets converted to something like this.
If either one of them.
You know.
Through an error.
Then you simply call.
Reject.
Or you know.
Something like this.
So.
You can write very easily.
Thanks to the async await syntax.
It's not.
It doesn't make your life easy.
In just calling other functions.
Even in defining a function.
You can define clean many files like this.
Or you can define it like this.
Of course.
The first one is better.
Why do we ever use this.
Why do we ever use this.
The answer is.
If you are under the hood using.
Callback based functions.
Then you have to do this.
This syntax.
You only write.
## [68:00]
When the other functions.
You're calling inside.
Are callback based functions.
If the other functions.
You're calling inside.
Are simply.
Async await simply works.
Do we understand.
You know.
Whatever I've just thought.
Which is.
You know.
How do you create.
Async function.
That calls other.
Promissified functions.
Ye thoda.
Kam samajaya.
Ye thoda.
82% samajaya.
I will try to explain this.
You know.
Little more detail.
But I will first look at.
Questions.
Uh.
Why reject.
Without.
## [68:30]
If error.
Kahan pe hai reject.
Uh.
You mean.
Here.
If.
Clean file.
Dot.
Then.
Subsehera.
This gets called.
Kuts kaleth hua.
This gets called.
There's no error.
Checks you have to do here.
Right.
We're calling clean file.
It doesn't return.
An error or whatever.
Or here.
Here.
If error.
Here.
We don't have to do it.
Because.
You know.
Clean file doesn't really return.
Arguments of good and bad.
Right.
If dot catch is called.
## [69:00]
That means.
Clean file.
You reject.
Ideally.
You know.
Notice how hard this is to write.
And how easy.
This is to write.
Both do the same thing.
Uh.
Uh.
Uh.
It works in global scope.
Without a thing.
But in function.
In function.
It requires.
Async keyword.
And also.
It only works in ESM modules.
Failed in common.
Yes.
Why?
I don't have a good answer to this.
Um.
You can actually write a weight at the top level.
I mentioned.
What a good reason for that is.
Uh.
Here it doesn't.
## [69:30]
Generally they say.
You know.
You will see that.
But yes.
I've also seen them.
Work.
You're mentioning.
It does work in ESM modules.
And not in common.
I don't have a good answer to why that is.
But you know.
Try catch.
You can also.
You know.
Put on asynchronous function.
Let's say.
There is a sum function.
That you have defined.
That returns.
The sum of two numbers.
But.
If A is less than 0.
Or B is less than 0.
Then it throws an error.
Negative numbers are not allowed.
Let's say you have defined.
You know.
Or you know.
Negative numbers.
Not allowed.
## [70:00]
So this is a normal synchronous function.
When you call this normal synchronous function.
If you put it inside a try catch block.
Then also it works.
So try catch has nothing to do with.
Then also you know.
If I pass it a negative number.
Then control would reach here.
So something like this.
Try catch has less to do with.
Asynchronous operations.
It is generally.
If an error is known.
Catch by control.
Now that error.
Might come from a promise.
Might come from a normal synchronous function.
As well.
Is clean file promise based.
What do you think?
Clean file returns a new promise.
So shouldn't it be obvious.
Yes.
It is promise based indeed.
Can't we non-promisified clean file now.
Because we have used async await.
## [70:30]
Now so logically.
We made it async.
Can't we non-promisified the clean file now.
I guess your question is.
Haven't we.
Non-promisified clean file now.
Because.
We have used async await now.
So logically we made it async.
I mean.
Promisified functions are also async.
Callback functions are also async.
Async is a more general.
A promise based function.
Is an asynchronous function call.
A callback based function is also an asynchronous function call.
Just because you are calling it like this.
Doesn't make it non-promisified.
Why this isn't working.
So someone has written some code.
That this says isn't working.
So let's see what's up with their code.
This is the code that they have written.
First thing I can clearly see is they are not using prefix at all.
So maybe that's the other.
Clean a.
So.
## [71:00]
Prefix.
I mean.
A is no variable.
This is what you missed probably.
Something like this.
A is not a variable.
Unless you define it and you have not shown it.
It doesn't look like it.
But.
A is no variable.
It's like writing Hakira over here.
Unless you define a as something.
It will not work.
Or you know.
Maybe very obviously you missed.
This.
It should also be a string.
Why are we not using tie catch here in async await as well.
You should.
If I haven't.
Then that's on me.
We don't need to.
Because if this fails.
This is just returning a promise that will reject.
If this fails.
This is just returning a promise that will reject.
You can also put inside a tie catch.
And you know.
Throw one new error.
## [71:30]
So you can also do this if you want.
So you can also do this if you want.
If this fails.
This is just returning a promise that will reject.
If this fails.
This is just returning a promise that will reject.
If this fails.
This is just returning a promise that will reject.
You can also put inside a tie catch.
And you know.
Throw one new error.
So you can also do this if you want.
Throw one new error.
Error.
While you can do the same.
The error message is different.
But ideally you just want to you know.
Propagate the message.
Or propagate wherever the error happened.
Or you can.
Actually you want to put in a tie catch block.
And give it a more meaningful message like this.
But you know.
Here also if one of these fails.
There is thrown.
## [72:00]
Can be caught.
Does await stop the thread?
I think we answered that.
No it does not.
The thread can move on to other things.
That is why.
If you know.
Async.
Function.
Main.
Inside which if I do await.
Set timeout.
You know.
Promissified.
For three seconds.
And then I do console.log.
Three seconds have passed.
And then.
Await for another second.
And then.
One.
Second has passed.
And then I do a console.log.
You know.
Sorry.
If I call main.
And do a console.log.
Main does get called.
## [72:30]
Control does reach here.
But await does not block the thread.
And hence the thread moves on to the other thing.
That is why.
If I run no index.log.
Yes it gives me an error.
Because.
Oh this function is not defined.
But if I define this function.
Then the first thing it prints is.
Hi.
Then hello.
Which basically tells you.
Did not get stuck over here.
It reached here.
Started the clock.
Moved over here.
Printed these two.
Then came back here.
When it was resolved.
So on and so forth.
I meant.
Can't we use simple fs.readfile function.
To read file.
Not inside the promise function.
Because we are calling clean file function.
Through async await.
Yeah.
That's also very hard to comprehend.
I mean.
## [73:00]
Can't we just use normal fs.readfile function.
To read a file.
You could.
Not inside promise function.
Because below we are calling clean file function.
Through async await.
Through async await.
Yeah.
That's also very hard to comprehend.
I mean.
Can't we just use.
Normal fs.readfile function.
To read a file.
You could.
Not inside promise function.
Because below we are calling clean file function.
Through async await.
I have no idea what that means.
Super 30 questions.
You know.
I can just talk to that in the interview.
Right.
Okay.
What do we have to call promises parallely.
## [73:30]
What if.
We want to call promises parallely.
What if.
A while back.
We wrote a very nice.
Clean file function.
What if.
I want to call.
This clean file function.
On.
You know.
A dot txt.
And on a1 dot txt.
And on a2 dot txt.
If I write like this.
Will it be parallel or not.
Kya ye tino file cleaning.
Saat mein chalo ho jayegi ki nahi.
Or.
Will it first call clean a dot txt.
Only when that is done.
Will it clean b dot txt.
Only when that is done.
Will it clean c dot txt.
We have two options.
Option yes.
Which says.
It will first.
Clean a dot txt.
## [74:00]
After that is done.
Then it will start cleaning.
A1 dot txt.
After that is done.
It will clean a2 dot txt.
Option yes.
Option no says.
The opposite of the switches.
You know.
All three start parallely.
What do you think the answer is.
Yes or no.
Wow.
50-50 man.
That's insane.
56% say yes.
45% say no man.
That's crazy.
50-50.
The answer is.
Wait for it.
No.
It will start all three parallely.
Clean file is an asynchronous function call.
It's like doing fs.read file.
Of course.
No.
I am not writing dot then.
But that doesn't mean clean file.
It just means.
I don't know.
## [74:30]
Clean file is an asynchronous function call.
It's like doing fs.read file.
Of course.
No.
I am not writing dot then.
But that doesn't mean clean file chalu nihwai.
That's crazy, 50-50. The answer is, wait for it. No. It will start all three parallelly.
Clean file is an asynchronous function called. It's like doing fs.read file. Of course,
no. I am not writing dot then. But that doesn't mean clean file doesn't work. It just means
I don't care when it ends. Clean file call. If I want, I can wait for its response.
A.txt has been cleaned. And then same for the second one and the third one. I can do this.
## [75:00]
But either way, it's not like I said that after it has been read,
if I do this, then yes, first A.txt will be read, cleaned, written back to. After that is done,
I am starting clean file again for A1.txt. Then after that is done, I might start clean file for A2.txt.
So that, this, yes, A, then A1, then A2, sequentially. But what I have written before,
## [75:30]
all three of them will fire simultaneously. And then whoever gets cleaned first,
it's not necessary that A gets cleaned first, and then A1, then A2. You might see logs that say
A2 has been cleaned, followed by A1 has been cleaned, followed by A.txt has been cleaned.
Because one might take more time than the other. Notice, see, if it's sequentially going to happen,
then A should have been cleaned, then A1, then A2. But what are the logs? A1, A2, and then A.
What does that tell you? All three of them fired simultaneously. And the first one to get
cleaned was A1. And hence the control reached here. And this got printed. The second one to get
cleaned was A2. Hence the control reached here. The last one, even though this started the first,
## [76:00]
it got cleaned the last. Why could be many reasons, right? Operating system, busy, file is bigger,
you can think of many reasons. This will actually always be very random. A1, A2, A. A1, A2.
A2, A1, A. All three of them are firing parallel. And then, you know, whichever one gets cleaned
first, one control, then, you know, that can be different if their sizes are the same. But if
the sizes were different, one was obviously very big, then of course, it would take more time.
Alright, cool, that is done. How to fire requests parallel like this? Well, there's something else
over here that we should learn. Someone mentioned it, promise.all, promise.race. Let's not do it
today. It's really late already, 2.35. But something we should cover probably in the next class.
## [76:30]
Any more questions? Now I'm opening chat. Any more questions? And while chat is happening,
let me also do a last poll for the day. Did we understand everything? Yes or no? Did we understand
everything? Yes or no? Pausing chat. Does this problem I think makes functions more slow? Not
necessarily. I mean, the answer is no. It does not make things slow. 84%? That's not great. I'll answer
a few more questions then. In my laptop, someone has done something, a lot of things. FSREADFile only
explain how work. Let's see. This is what you gave. Oh, boy. Oh.
## [77:00]
Let me copy it. FSREADFile only explain how work. In my laptop, you should put a motion doc in here,
which has all of these things, really hard to copy, paste and understand things. While in your code,
here's my laptop. Oh, I get it. You might be on a Windows machine. What you're saying is,
this worked on your machine, you had to give a specific, you know, an absolute path compared to
a relative path. But on my machine, you know, it worked without it. And this does happen on Windows
machine. If you're on a Windows machine, you will have to give the full path. So path.join_node.txt will
## [77:30]
actually resolve to something like, you know, slash users, slash Akira, slash, you know,
projects, slash promises, slash dash practice, slash a.txt. So if you're on a Windows machine,
you will have to give this full path. If you're on a Mac machine, Linux machine,
then just the relative path also works.
Will Web3 month and test qualify for Super 30 direct entry? And what will be Web3 test?
I will not say what will be on the test. It will also not happen on 15th. It will happen,
you know, after that, 15th quarter class. And it has not to do Super 30. It's only for the,
you know, Super 30 mounties.
## [78:00]
I don't think you'll find good resources for this.
There will be a lot of hate and denial.
It will be easier things to move through.
Prisma has a lot of problems right now with, you know, they keep changing things every week.
Any more questions here?
All right, this is going to be practice week. You guys should practice a lot of promises before the next
class. It's going to be easy.
We'll understand backend next, which is like, not too difficult compared to what we've done until now.
So if you felt overwhelmed, the good thing is, you're not going to feel overwhelmed for a while now.
Next week is going to be very easy backend and express.
But basically, yeah, you'll basically solve for the next one month.
## [78:30]
We have sent a lot of assignments, try going through a bunch of these assignments
before completing the whole thing, before coming to the next class, or even the next two, three weeks.
So basically promises, even if you don't understand how to write them just yet,
I think you're fine. It will come back in like two months or so.
So it's fine if you can't write them right now, you should know how to use them.
And things will be very easy for the next three, four weeks.
So if you did feel overwhelmed today, which is 16%, I would still recommend coming to the next class.
We will not touch any of these concepts in the next class.
So you'll be fine. You'll understand everything in the next class.
In the next big roadblock, you'll probably see either middleware or React.
With that, we'll end it. I'll see you guys next week, or I'll see you guys on Sunday. Bye-bye.
