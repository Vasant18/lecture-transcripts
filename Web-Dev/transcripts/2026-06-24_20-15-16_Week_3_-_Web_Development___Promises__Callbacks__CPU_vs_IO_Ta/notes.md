# Week 3 - Web Development | Promises, Callbacks, CPU vs IO Tasks | 30/01/2026

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
Hopefully you guys are having a fun Friday evening, night, it's 8.30 already.
I need to do an internet check.
Not the best Wi-Fi right now.
So let's do, you know, two minutes of an internet check.
If it's bad, I'll answer a few questions for the next half an hour.
And then in the next one and a half hours, I'll record the video offline.
If the internet is good, then we will continue with the live video.
These are the slides, same slides from last week.
We did a poll.
The poll said we need a live video for this.
And hence, we're covering this live.
Ideally, we have two, three variations of, you know, these slides covered.
Once in the school, once in the school, once in the school, once in the school, once in the school.
There are a few videos that sort of cover this.
I'm happy to post those as well.
So, but, you know, you guys want to do it live.
## [01:30]
So we've tried to do it live.
I just want to do an internet check.
So I'll just share my screen and check if you guys can see it.
Mikey, if things go bad, let me know.
But I think everything looks fine for now.
Are we good to go?
Can you guys hear me?
Can you see the slides?
Can you guys hear me?
Can you see the slides?
My testing went to three.
Yes, slightly laggy, some lag.
I should record this locally in that case.
If there is some lag so that you guys have a HD video ready.
At the end, for that, I will need to clean my machine up a bit.
I have too many things here.
While I do that, let me talk through my day.
I had an interesting day, early flight this morning.
I had to come to Kerala.
## [02:00]
I don't know how many of you guys are from south.
But there's this college in Kerala that's incredibly supportive around, you know, upskilling their kids.
So next year at the 100X school, we're sort of, you know, basically I won't call it two separate.
What do you call it?
Branches.
It's not like we're opening a branch here.
But we're doing some sort of a collaboration with them for which I had to sign an MOU.
You will probably see it soon enough somewhere on LinkedIn or something.
That's why I'm here.
I had a red eye flight.
I haven't slept much.
I had to record a few videos with the folks here.
And then another podcast tomorrow.
And then I go back to Delhi.
## [02:30]
And then I have my birthday on the 1st.
So tomorrow is going to be, probably going to spend my birthday in the flight.
But it's like, you know, I'm very old.
So it doesn't really matter.
We kick things off.
I think I have enough space on my machine.
Let me start OBS.
Hello.
Hello, hello.
All right.
That looks good.
We kick things off.
I should, we should stop the reactions somehow.
Mikey G.
I don't know how to stop the reactions, but I would urge you to do that.
While you figure that out, I'm going to kick things off with a slightly more complex part of JavaScript.
But a very, you know, language independent concept.
Very nice.
First difficult thing to learn, I think.
## [03:00]
The very first difficult thing to learn for a beginner is the syntax.
HTML, CSS, almost everyone understands like this.
JavaScript syntax gets a little tricky.
We did that in the last class.
And in this class, we're doing some things.
You learn these things much later in life sometimes.
For example, I didn't immediately for the first probably one and a half years of my coding journey know what are single-threaded languages.
And, you know, what is synchronous code and what is asynchronous code.
This difference between synchronous and asynchronous for me came much later in my journey.
For you guys, we're trying to, you know, make sure that you know the difference earlier.
It is an important difference.
Eventually, we're going to learn how asynchronous is different from concurrent.
But right now, JavaScript doesn't really have the concept of, you know,
## [03:30]
sorry, asynchronous, concurrent, and parallelism.
What is the difference between the three?
JavaScript specifically, when you're learning, you probably need to understand what is concurrency
and what is asynchronous versus synchronous.
You don't need to understand parallelism because unfortunately, JavaScript does not support parallelism.
That is something we will cover in the Rust videos in the Web3 cohort when we, you know,
the syntax of Rust eventually multithreading.
With that, this is what we did until the last class.
Hopefully, you guys understand what are functions.
Here is a very nice simple example of what functions are.
And hopefully, this is very simple to understand.
If it isn't, this is the first time you're coding and get very comfortable with functions as quickly as possible
because you're going to see these from time to time in many languages.
The syntax is different in various languages.
## [04:00]
But the concept of a function remains the same.
There is a specified in JavaScript called a function or a keyword called function
after which you write the name of the function after which you describe a bunch of arguments.
Could be one argument, could be zero arguments, could be 20 arguments.
And then you write some logic inside your function body.
You return something from the function.
Whatever is returned from the function, whenever you're calling the function, you get that value over here.
For example, in this case, the control flow, the control flow would look like this.
Subsequently, the control would reach here.
This function would get registered.
This function will not get called, Abhi.
When the control starts, when I run this program, control will reach just this line.
This function will get registered.
It will immediately skip over here.
This function would get called is when the control would reach here with A set to 2, B set to 3.
## [04:30]
It will return the sum of those two.
That is five.
That will get stored over here.
That is what gets logged on the screen.
If you run this in any JavaScript environment, a bunch of you had Node.js running locally in the last class.
In this class, you can again, you know, use.
Most websites opening over here.
But while this opens, hopefully you guys can run this code locally.
The simplest way to do it is go to runjs.app.play, paste the code over here and click on the run function on the left.
## [05:00]
What do you expect to be printed?
Something really bad because this code is incorrect.
I am printing sum, which is a function.
What am I supposed to print?
Answer, which is, you know, the actual value that should store 5.
So if I print answer, it will store, it will log the value 5.
If I print sum, like I was doing before, what does it print?
It brings, this is a function that you have logged.
I don't want to log the function, I want to log the final value that is received when we call the function.
Hopefully this everyone understands.
I will not re-explain this.
But I will do a poll to understand how many of us have done the last class.
Here is another example of a function.
A function that returns the sum from 1 to a number n.
For the people who have done math, you know that the sum from 1 to n is nothing but n into n plus 1 divided by 2.
## [05:30]
So ideally you could simply return n into n plus 1 divided by 2.
Or if you want to practice for loops, then you initialize an answer variable to 0.
You iterate from 1 to n.
You add 1, 2, 3, 4, 5 until n to the answer variable.
You return answer from here.
You get stored in this variable, you log it on the screen.
How many of us already understand this?
I will proceed irrespective of, you know, how many people understand.
Because this was covered in the last video and I am hoping, you know, most of you have practiced it enough to know what are functions.
Now we are going to get into slightly difficult parts of functions.
We are at 97% which is good enough for me.
For the 4% now, I would strongly suggest you go to the last class or, you know, very common concept.
Just Google or YouTube, what is a function, you will understand.
## [06:00]
Now comes the concept of synchronous versus asynchronous code.
Generally when you are in college, you don't deal with these concepts.
You start to solve lead code questions.
You are using functions left, right and center.
You will never understand the concept of asynchronous codes because you never deal with asynchronous code bases in DSA.
When you are doing DSA, you don't, you don't ever touch asynchronous code.
But when you are writing backends in a full stack application, you do touch asynchronous code, which is why we need to understand the difference between synchronous and asynchronous code.
Let's start off with synchronous code.
Any code that we have seen until now, any DSA problem that you might have solved, the code that you are writing is synchronous.
That is a very bad definition that I am giving, so I will take you through a few examples.
## [06:30]
But what is synchronous code?
Synchronous code is executed line by line in the order it is written in.
Each operation waits for the previous one to complete before moving to the next one.
This is, might feel like a slightly incorrect statement because what does it say?
Synchronous code is executed line by line.
But we just discussed, okay, when the code looks like this, number one control reaches here and then all of these lines are skipped for once.
Control reaches here, all of these lines are skipped, you directly reach this and now the sum function is called, so the control reaches here, you do a for loop.
Then you come out of the for loop, you log on, then again the function is called, the control reaches here.
So synchronous doesn't necessarily mean that you can't have breaks like this.
## [07:00]
You can't go from one code block to another.
What it means is, okay, this is actually a very bad sort of a definition executed line by line.
When we see asynchronous code, we will immediately understand what is synchronous and how is it different from asynchronous.
But abheetak, whatever code we have seen, for loops, if else statements, while loops, we didn't discuss them, but you know, hopefully you googled after the class.
All of these are synchronous code, which basically means, ek bari me ek line chal rai hai.
During, at one time, one line is running and they are being executed in order like this.
So control reaches here, here, for loop here, here, so on and so forth.
That is what synchronous code is.
Code definition, pranaga fayda ni hua, no real benefit of learning the definition because it's just code that we've been writing until now.
Let's understand asynchronous operations.
## [07:30]
Asynchronous, synchronous, what does the statement tell you?
What is synchronization?
Line 1 runs, line 2 runs, line 3 runs, for loop chal gaya, function call hogaya, line 5, 7 runs, line 8 runs, line 9 runs, return hogaya, line 30 runs, line 31 runs, line 32 runs, function call hogaya, line 7 runs, line 8 runs, line 9 runs.
Whenever this is happening, it is synchronous code.
But, real life backends, real life computer science programs are not always for loops, they are not always while loops, they are not always if else statements.
A lot of times, the backend code that you are writing or even the frontend code that you are writing involves IO heavy operations.
## [08:00]
This is where we have to understand the first jargon for the day.
IO or input-output heavy operations.
DSA problem when you are solving, you never deal with IO heavy operations.
You deal with CPU heavy operations.
What is a for loop?
A CPU heavy operation.
If a for loop is running from 1 to a million, the CPU is constantly occupied running the for loop.
It is running it really fast.
But it is running the for loop, the CPU is occupied in running the for loop.
A lot of times, you have things to do in a program where the CPU is not required.
Very, sounds might sound like a very dumb thing.
## [08:30]
CPU is not necessary, so what is it necessary?
Why do I need a machine?
You are saying, Hakira, there are tasks to do in a program where there is no CPU involved.
Yes.
Let's see what those tasks are.
They are called IO bound or IO heavy operations.
IO heavy operations refer to tasks in a computer or things that a computer needs to do or a program needs to do.
They are first two tasks in a computer program that involve a lot of data transfer between program and external system or devices.
That involve a lot of data transfer between programs and external systems or devices.
What is a good example of this?
Let me think of a simple one.
A simple one is reading a file from a program.
## [09:00]
I repeat, let's say you're on a Mac machine.
I'm on a Mac machine.
Let me quickly create a Mac machine over here.
You could be on a Windows machine, doesn't matter.
Here you might write some JavaScript code, right?
We understand JavaScript code now.
We can write for loops.
We can write if-else statements.
Let's say the JavaScript code that you're writing.
If it has for loops, while loops, if-else, it is synchronous code.
But if this JavaScript program is supposed to read another file, manlo, there is another file in your machine called a.csv.
Let's say there is a CSV file or a TXV file or a binary file or an Excel file or a PPT file.
## [09:30]
You might have to write the code to read a CSV file, clean up the CSV file, write back to the CSV file.
You might have a program like this.
There are a lot of, you know, compression programs.
When you download a compression program, it cleans up space on your machine.
So that program, the cleanup program or the compression program is supposed to delete files from your machine.
It's supposed to find the files that are idle and let's say delete them.
Or it might have to read the files in a variable over here.
Do something with that.
Make it smaller, compress the file and then write back to the file.
So a lot of times, not in DSA, you will never see a DSA statement that says read from a file and then clean it up.
## [10:00]
You might see a DSA problem that says, given you already have a CSV file in a variable, then clean it up.
That is a standard DSA problem.
There is no reading or writing of another file that is happening.
But if in a program of yours, you have to read a file, that becomes an asynchronous or an IO-heavy operation.
That becomes an IO-heavy operation.
Because, what does IO mean?
It means, input-output.
That means, I don't know how long it will take for this file to get read.
I don't know how long it will take for this file to get read.
Here, you have to understand another concept of an operating system or an OS or, you know, kernels.
## [10:30]
Do you think, if you write a random program or if you download a random program on your machine,
it should have the power to read files from your computer.
Let's say, download a random file, some random website, download a file, click on it.
What is a file?
It is effectively a lot of code that is written.
Should that file by default have access to read from your file system?
Ideally not.
Should that file have access to write on your file system?
Ideally not.
Otherwise, I will create such a file, put it in the chat, you all will download, you will click.
You will double click.
It will delete everything from your machine.
It will fill your machine with random garbage.
So, whenever you download a program from the internet or if you are writing any program yourself, there are permissions that your OS might ask.
## [11:00]
Your operating system, Windows will give you a pop-up.
Okay, are you sure you trust this program?
Only if you click on allow, will it be allowed to read and write, you know, programs, read and write other files, so on and so forth.
The same is true for this index.js file.
When you run this file on your Mac machine, when you run this command node index.js, unless node has access to everything on your machine, this file should not be allowed to read the other file.
Generally, when you install node.js on your machine, you do give it access to, you know, do whatever on your machine.
Because the code base of node.js is, the node.js runtime is, you know, very well audited, so you in a very trustless fashion download the Java virtual machine on your machine.
## [11:30]
Or you download the Rust compiler, or you download the Go compiler, or you download node.js, or you download BUN.
Because you know that something good is there.
When you run this program, the program might be a cleanup program, whose job is to find a file or read a file, do something with it, clean up the file a little bit, decrease the space, rewrite to the file.
When you read a file, you actually ask the operating system,
Yaar, yeh file mujhe read karnei dhooghe please.
A program can't simply read from the file system.
## [12:00]
Usko operating system ko poochna padta hai.
It needs to ask the operating system, can I read the file?
The operating system checks, ke haan, this node program does have access to read the file.
The operating system checks, is this a valid file or not?
It checks, is this file being read by someone else?
Is this file being written to by someone else?
Is this file logged right now by a different program?
And after all of those checks happen, is when the OS will, you know, return you the file that you asked for.
Agar aapko file read karnei hai, you can simply ask the operating system and the operating system will, in its own time, could be 1 millisecond, could be 10 milliseconds, could be 100 milliseconds, could be 1 second.
In its own time, return you the contents of the file.
## [12:30]
This is called, a IO heavy task.
Why?
Kyunki, all you can do is ask the operating system, ke muji hai file dhe do.
If it returns you the file in 100 milliseconds, you are stuck here for 100 milliseconds, and your CPU is not really being used.
You are not running a for loop, you are not running a while loop, you are not doing anything.
You have simply called one function, you know, read function.
Let's say there is a read function, that reads a specific file.
You simply called that function, with a path to a file, you have simply called that function, this asks the operating system for the contents of the file, and then this node.js, this index.js, is just waiting.
## [13:00]
Operating system will depend on when it returns, if it returns in 200 milliseconds, the JavaScript thread isn't doing anything.
Agar maanlo, iske baad ek for loop hota, there is a for loop after this, from you know, whatever, 1 to 20,000, the control will never reach the for loop.
Even though, it would have been nice if it did.
Agar, kyunki file reading to us ne operating system se pooch liya, right, it asked the operating system, kya ye file read kar doke please.
Now, while the operating system is figuring out, ke does index.js, does node.js have access to read the file, is this file logged, while it is doing these checks.
Wouldn't it be nice, if the control reached to this for loop, you were able to run your for loop logic, and whenever the file was read, the control reached back over here somehow.
## [13:30]
I repeat, wouldn't it be nice, jab ye asynchronous function call hoa hi hai, when there is this asynchronous function call, the JavaScript run time, the JavaScript thread could do other things.
The only reason this question comes up is because this is an asynchronous function call, jahampe, the JavaScript, this node.js binary can only ask the operating system, kya bhai, mujhe file deto.
And now it is completely dependent on the operating system, kya bho kab lotaayega, ho satta hai, 10 seconda bho ta hai.
The operating system might return the contents after 10 seconds.
## [14:00]
Now, for those 10 seconds, wouldn't it be nice, if the control reaches the for loop after that, the while loop after that, and you know, does a bunch of other things.
And whenever this file is read, the control can somehow reach back here.
Now, you might have a lot of questions, kya kirat, if this happens, kya I fire off the event to read, and then I do a for loop, and then I do a while loop, and then the file is read, so the control reaches back here.
Then the for loop run again, the while loop will run again.
That is a good question, we'll come to answer that question very soon.
But do we understand what is an IO heavy operation, examples of IO heavy operations include, reading a file, we'll understand what it means to start a clock, but starting a clock.
A good example of this is, let's say you want to print 1, 2, 3, 4, 5, like this on the console, like a countdown.
## [14:30]
How can you write the code, to print a countdown over here, from 1, 2, 3, 4, 5, 6, 7, like that.
We'll come to that, that's also an asynchronous operation.
What are HTTP requests, what are database requests, we'll understand when we reach there.
Abhi Klay, no, these are also asynchronous operations, but the one that we immediately intuitively understand, is reading a file.
Let's try to write some code, that does an IO heavy operation, I repeat.
Ab, we're going to write some code, that does an IO heavy operation.
Abhi Klay, we've only done CPU heavy tasks.
This code is going to do the very first IO heavy task, you can't do this task here, or can you, you unfortunately can't do this task here, you will have to install node.js locally, unfortunately.
## [15:00]
So if you don't have node.js locally, then I think you're sort of out of luck today, let me see if I can find something else.
JS Fiddle might work, actually JS Fiddle might work, you can also go to JSFiddle.net, I might be speaking too soon I say, because this is like HTML, CSS, yeah.
This might not work either, unfortunately, you will need to have node.js installed locally.
For those of you who don't, try the same things later on when you have node.js installed.
For the people who do, open a random, a new folder on your machine, and put a JS file over there.
## [15:30]
So let me create a new folder called class 3, because this is the third class of the cohort, and let me open this in, I'm opening this in Cursor, you can open this in Visual Studio Code, or whatever your IDE of choice is.
What is an IDE, you should go through the warming up videos and you will understand.
What IDE do I use these days?
I use Cursor most of the times, so let me open Cursor locally on my machine.
Let's try to see what this asynchronous code is that we're trying to write.
Because the goal of the class was to understand what is asynchronous code, we're trying to write our very first asynchronous function call right now.
## [16:00]
Let me open a new empty folder over here.
Let me close all the AI agent windows, and let me open the file system over here, add a new index.js file.
What did I do?
I created a new index.js file locally.
This everyone should be able to do, but if you want to run this, you have to have Node.js installed locally, which I'm assuming a lot of you do, most of you do, most of you do, some of you don't.
Let's look at the code.
Kya code hai?
That was written over here.
This is fresh syntax for us.
We have written if, else, for loop, variable creations, things like these, functions.
## [16:30]
We have not yet seen this code.
What exactly is this code?
Let's try to understand.
Go back to the slides.
You will see something that says, we're going to introduce imports and requires next.
A require statement lets you import functions exported from other files or modules.
In Node.js, in Go, in Rust, everywhere, a lot of developers have written a lot of good code in libraries.
A lot of developers have written a lot of code in various libraries.
If you want to call a function from their library, if you want to call a function from their library, you have to import their library like this.
For example, what does the first line of code here say?
## [17:00]
It says, constfs, a variable name that I wanted to create, equal to require the fs module, the file system module.
What is this?
This is a module come package that someone has created called fs or file system.
And what does this line of code do?
This line of code gets the code of that file system module in this variable.
When I wrote for loop, while loop, then I didn't import anything.
Yes, because they're part of the standard JavaScript syntax.
You don't have to import anything for that.
But this fs.readfilesync function, this function right here, is unfortunately exported from a separate module.
## [17:30]
So you have to import that module to your file.
In my case, the file is index.js.
This is an internal package.
This is an internal package, which means it comes shipped with the node.js runtime.
It comes shipped with the node.js runtime.
That is not true for a lot of external packages.
We'll come to later what external packages are.
But if you've heard of Mongoose, if you've heard of Express, if you've heard of Hono, these are external packages.
We'll come to them later.
This is an internal package.
I imported it.
I wrote this line of code, which called the function fs.readfilesync.
fs.readfilesync, which says, what does the function name sort of tell us?
## [18:00]
Try to read the contents of this file.
And this is the encoding in which the contents of the file are present.
I don't have a a.txt over here right now.
Let me add it.
Let me add a a.txt over here.
And in it, let me write, you know, some random UTF-8 code.
Hi there.
For those of you who don't know what UTF-8 is,
the three classes we have covered.
Basically, when you're calling this readfile function,
it doesn't know that it's in English.
It doesn't, how does it know that this code is English code,
or is this binary code, or is this, you know, Spanish code,
is this Russian code, is this some random, you know, encoding or language,
## [18:30]
which is why you have to tell it.
That covers a lot of languages, Latin, Spanish, English.
We are telling it,
that this is the encoding in which you should read the file contents.
They are written UTF-8, for those of you who don't understand,
Web3 class, we have covered in coding, same thing.
When I log it, what do you expect?
You expect to see the contents of the file.
So if I run this code now,
which the people who do have Node.js should be able to,
I pressed Command-J or Control-J to open the terminal.
I can run Node.index.js here to actually run this program.
What will it do?
Read the contents of this file, log them on the screen.
If I run this, I see, hi there has been, printed, beautiful.
The code seems to do what it was supposed to do.
## [19:00]
It was able to read the file, log it to the screen.
But notice, the function name says something.
fs.readfilesync.
Read file synchronously.
Abhi thodi der phele, Harkirat said,
examples of IO-heavy tasks, asynchronous tasks,
tasks that are not CPU-bound is,
reading a file.
Reading a file should be an asynchronous task.
Asynchronous ka matlab kya hai?
Ke while the file is being read,
I am not using the CPU to do something.
The CPU is free.
The JavaScript thread is not doing anything,
it is sitting and waiting for the operating system to respond,
which can respond in its own time.
## [19:30]
That is what an asynchronous operations.
But here, I called fs.readfile synchronously.
So, I am doing an asynchronous operation,
synchronously over here,
which basically means,
ke fs.readfilesync will ask the operating system,
ke hai ye file read karna.
And until the operating system responds,
this, the JavaScript thread will be stuck over here.
It will not move after this.
If there was a for loop,
that was trying to calculate something important right after,
if there was a for loop,
that was trying to calculate something important right after,
this for loop will not run,
until the file is read.
So, if this file reading took 300 milliseconds,
## [20:00]
for those 300 milliseconds,
we did nothing.
Even though,
it would have been nice,
if we could have jumped to the for loop,
done the for loop,
and then read the contents and logged it.
I repeat,
it would have been better,
if we could have fired off an event to the operating system,
please read the file.
While the operating system is figuring it out,
I could have moved on to the for loop,
run the for loop.
Whenever the operating system returns the file contents,
I could have come back here and logged the contents.
This would have been better,
because I would have used time more optimally.
If you are supposed to boil water on one side,
and do dishes,
and wash your clothes,
will you go to wash your clothes,
and just stare at them while they are washing?
## [20:30]
Or will you go,
turn on the machine,
go to the gas,
turn on the boiling water,
go to the dishes,
start to do them,
come back to the washing machine,
check is it done,
it is not done,
okay,
come back to the water,
is it boiled,
it is boiled,
turn off the gas,
go back to the dishes,
start to do the dishes,
keep moving between the washing machine and the dishes.
This is more optimal way to do three tasks, right?
It is like staring at the washing machine while it is,
you know,
if you know for a fact,
the washing machine is going to take 10 minutes,
there is no point staring at it,
it makes sense to move your javascript thread,
to do something else,
in this case,
to run a for loop over here.
## [21:00]
Doing the dishes,
is a CPU intensive task,
because you are constantly involved in doing the dishes.
Washing machine is an asynchronous task,
you have to turn it on,
and then the washing machine will do its thing,
it is like asking the operating system to do something,
operating system will do its thing.
Boiling water,
is an asynchronous task,
you will turn on the boil,
you can move on and do other things,
you can come back to it later.
So there are two asynchronous tasks here,
one synchronous task.
But,
even though this is an asynchronous task,
we are not calling it asynchronously just yet,
we are calling it synchronously.
So do we understand,
how this is ideally an asynchronous task,
but we are doing it synchronously,
for some reasons,
we will get to what those reasons are,
and how we can make it better eventually.
## [21:30]
Do we understand,
asynchronous operations,
and how we are doing an asynchronous operation,
synchronously right now,
but very soon,
we will see how it can be,
somehow,
parallelized this.
It is not actually parallelizing,
but it is actually me,
you know,
just staring at the washing machine,
while it is washing,
you know,
whatever,
my clothes,
and then coming back to the dishes,
after the washing is done.
Do we understand asynchronous operations,
we will understand them more,
when we understand HTTP servers eventually,
and you know,
databases,
things like these.
94% is good,
I will proceed,
92 ho gya,
91 ho gya,
but I think,
most people have voted,
91 is good,
I will proceed,
come back to this video,
## [22:00]
there are other videos that we have done,
that cover the same thing,
I will post those videos.
Alright,
this is the first code,
if you understand this code,
you can probably understand this code as well,
what does this code do?
Read A dot TXT,
log it,
read B dot TXT,
log it.
Here again,
can you see an unoptimality?
Can you see how this code is unoptimal?
I am firing off a read file request,
but then waiting for it to respond.
Then I am firing off the read file request,
it's like I have two washing machines,
but I am putting clothes in one,
turning it on,
and staring at it,
and when it finishes,
I take the clothes out,
then I go to the other one,
put the other sets of clothes in,
and start.
When I can run these,
sort of parallelly,
parallelly is the wrong word,
but if,
it ideally makes sense for me to go to the first machine machine,
## [22:30]
turn it on,
go to the second machine,
turn it on,
and then wait.
Then when the first one is done,
go back to it,
go to it and take back the clothes.
That's the ideal way to do it.
This code is reading the first file,
operating system returned you after two minutes,
let's say,
it was a very big file,
or the operating system was busy doing other things.
Then,
for those two minutes,
you never really ask the operating system to do the second thing.
It would be nice if I can fire these requests,
one after the other after the other,
and I don't care when the operating system returns,
that is out of my control.
But the operating system depends on how long it takes to return.
Hopefully you understand IO-heavy operations,
how are they different from synchronous operations.
A simple comparison of IO-bound tasks versus CPU-bound tasks.
CPU-bound tasks are operations that are limited by the speed and power of the CPU.
## [23:00]
These require significant computation and processing power,
meaning that the performance bottleneck is the CPU itself.
This is a CPU-intensive task.
If I'm on a very fast,
you know,
Razer,
CPU by Mac,
then this for loop might run faster,
because the CPU is more optimal,
can run for loops faster.
If I'm on a very old machine,
this for loop will run slower.
But,
every second when this runs,
every millisecond when this is running,
it is using the CPU to compute something.
That is what this for loop is doing.
There is no IO-bound task here.
There is only one,
many CPU-bound tasks here.
Declaring a variable is a CPU-heavy task.
Running a for loop is a CPU-heavy task.
## [23:30]
Logging is a CPU-heavy task.
A real-world example of CPU-intensive tasks are running for three miles.
Your legs,
I mean,
once I was doing a mile at my college campus and learning Node.js,
and a very weird,
you know,
comparison came to my head.
This is that comparison,
but it's a very bad comparison,
so ignore it.
IO-bound tasks are operations that are limited by the CPU's IO capabilities,
such as its disk IO.
You might have heard of,
you know,
when you deploy your databases,
you're very worried about disk IO.
When you are talking to a database,
you're worried about network input output,
how much,
you know,
bytes per second,
kilobytes per second can I get from this network?
How much,
how much is the disk IO,
how many bytes I can read and write from the file system of my machine?
## [24:00]
These are things that limit,
if you're reading a file,
even though CPU is sort of involved,
the JavaScript thread is not involved in,
you know,
reading the file.
The read file is being done by the operating system on a separate thread.
The JavaScript thread can ideally do other things.
In this case,
the read file function that you see is an asynchronous function call
or an IO-bound function call.
These tasks spend most of their time waiting for the IO to complete.
These tasks spend most of their time waiting for the input output to complete,
which means they're waiting for the operating system to return something.
Or, you know,
many other examples of HTTP requests,
database requests that we'll come to later.
Real world examples,
I hope you understand,
## [24:30]
you know,
if you're supposed to do three things,
boil some water,
do some laundry and send packages via mail.
Would you do them one after the other?
I'll start to boil the water,
keep staring at it,
wait for it to finish.
And then once it is done,
then start the laundry,
look at all the clothes,
keep staring at them.
Once they are done,
then move on to going,
you know,
to send the package.
Or,
would you context switch between them?
Would you?
You would start the water,
move on to the first package,
quickly driving the package,
coming back,
seeing the bottle white,
so on and so forth,
you will paralyze these.
Sort of paralyze,
that is the wrong word in JavaScript,
## [25:00]
which is why I'm avoiding the word paralyze.
I can come to later why I'm very heavily avoiding the word paralyze in JavaScript.
The real word is,
you're running these things concurrently.
Would you start all three of these requests together
and wait for them to finish?
The one that finishes first,
gets kitted to first.
The third example seems,
like two and three,
but three seems like a good one.
Fire off this,
fire off this,
move on to,
you know,
whatever,
give your package and you know,
whichever one finishes first,
you tend to that one first.
This code that we have written,
is similar to doing these things sequentially,
even though,
reading,
you know,
whatever,
boiling water can take 10 seconds,
for those 10 seconds,
you could do other things,
you are still not doing it,
you are stuck over here,
waiting for the operating system to tell you,
## [25:30]
this key content is made.
Hopefully that analogy is sort of,
you know,
works and we understand that analogy.
Before we proceed,
and we provide,
or we understand,
how to write,
or convert this synchronous function call,
to asynchronous,
before we do that,
we need to understand something else called,
functional arguments,
we need to understand something called,
functional arguments.
Concept is simple,
but can get harder to digest,
so let me start with,
you know,
a simple example.
Ignore all the code that we have written,
we understand this code,
let me delete it for now.
A simple example is,
let's say I describe a function called,
## [26:00]
sum,
and another function called divide.
Divide.
Actually subtract is a better one,
for now,
return a minus one.
I have written two functions,
the two functions,
do what they are supposed to do,
I can call them,
I can log their outputs,
so on and so forth.
Now let's say,
I can write another function,
called,
do arithmetic,
do arithmetic,
whose job is,
to take two numbers as an input,
a comma b,
and take what to do,
subtract karna hai,
ya add karna hai.
## [26:30]
So you know,
a third argument called,
what to do.
Let's say it is a string for now,
let's say I write code,
that looks like this.
So I can call do arithmetic,
with you know,
something like this.
Or I can call do arithmetic,
with you know,
something like this.
So answer one,
should contain three,
answer two should contain,
minus one.
I can log answer one,
and answer two.
What would the function body,
of this guy be?
It should be simple enough.
It should be,
if,
what you want to do is,
sum,
then call the sum function,
## [27:00]
with a and b,
and return it.
Then call,
the sum function,
with a and b,
and return whatever that returns.
a, b.
Else,
if it is sub,
then return sub of you know,
a, b.
Hopefully that's digestible,
the code that I have written.
There is nothing crazy,
that I have seen here,
written here yet.
There is no functional arguments,
that have passed here yet.
If this feels complicated,
you can also write it like this.
Let s equal to this thing,
and return s.
Let s equal to this thing,
and then return s.
I have written a function called do arithmetic,
why I just feel like it.
There are already two functions,
that have the meat of the logic,
## [27:30]
that sum karna hai,
subtract karna hai.
I have written a first function,
let s say,
I force you,
ke aap sum sub ko,
seedha call nahi kar sapke.
You cannot call sum or sub,
directly,
you can only call the do arithmetic function,
which can call sum if need to be,
which can call sub if need to be.
So,
I call do arithmetic,
if I call it with sum as an input,
then the sum function is called,
and its value is returned.
Sub as an input,
sum function is called,
its value is returned.
Hopefully this is digestible,
readable,
kuch karna hai hai,
its just an if statement,
that we have seen many times.
It's just,
you did a function call,
which again did a function call,
which is not recursion,
if you think,
with something else,
just one function calling another function,
functions can call other functions,
and you know,
the function depth can keep going up,
until the point,
that's what I have written over here.
This does not yet introduce,
## [28:00]
the concept of functional arguments.
But one thing to know,
in JavaScript at least is,
ke functions are,
what are called first class citizens,
which basically means,
they are like any other variable.
Just like,
you know,
one can be a variable,
I can write let a equal to one over here,
and I can pass a around,
as variables here.
Just like I can pass,
a as a variable to a function,
I can pass,
you know,
b as a variable to a function,
I can also pass,
a function,
as an argument,
to a function.
This is very,
you know,
slightly hard for beginners,
slightly hard for beginners,
but one more time,
you can try to understand.
Rather than passing,
a string as the third thing,
## [28:30]
I can pass,
what I want this function to do,
as the function only.
Kear,
do arithmetic,
ye sab function ko call her day na.
Please call the sum function inside.
Or,
do arithmetic,
I am giving you two numbers,
I am also telling you,
what function to call.
meiapko bata raha hun,
kear ye sab function ko please call ka day na.
Now,
why would you want to do this?
There is no good reason to do this.
There is no good reason to write code like this.
We will see good examples of when functional arguments are passed.
And they are very heavily used in,
you know,
asynchronous code.
But,
what have I done over here?
Kear,
the third thing that I am passing,
is no longer a string,
but a full ass function.
Meine poora function,
nikaal ke isk mei dalg viya.
## [29:00]
I am not sending a string over here anymore.
I am literally sending the function as an argument.
To this third variable,
that I have written what to do.
But ideally,
I should give it a name like,
you know,
fn.
Eek function tere andre pass hoega,
and you have to call that function with the two arguments,
jo satmei apko pass hoi hai,
and return its value.
This is what this function is now supposed to do.
Now,
dual arithmetic becomes a very complicated function to look at,
because it is not just taking two numbers as an input,
it is also taking a full ass function as an input.
Which basically means nothing.
It means,
if you have sum passed,
this fn variable inside this function body becomes this sum variable.
## [29:30]
That is all that it means.
It is a little complicated to digest,
but really what is happening is,
the third argument that you are passing,
the fn variable becomes equivalent to that function.
It's like,
function ka naam ab fn ban gaya hai,
until this function body ends.
When I pass one over here,
a becomes one right,
b becomes two right,
so similarly,
fn becomes this sum function.
And if I call fn,
it is equivalent to me calling the sum function,
jab a function call for hai.
When the first function call is happening,
sum is being passed in fn,
so it will return,
basically a plus b.
When this dual arithmetic is called,
## [30:00]
sub will come into this function,
so this will basically get replaced with sub,
and hence,
what will be returned would be the subtraction of a and b.
So what have I done?
I have passed a function as a third argument.
I have passed number as the first argument,
number as the second argument,
a function as the third argument.
What happens if I pass 55 as the third argument here?
fn becomes 55,
so it is equivalent to doing,
you know,
55 and calling it,
which basically is an error.
So if you run this code,
of course it will break,
because you can't really call a function after 55.
There is no function whose name is 55.
But if I pass it a real sum function,
fn becomes the sum function.
When I call it,
the real sum function gets called.
These are called functional arguments.
## [30:30]
You can pass them.
There are usually no good reasons to pass them,
unless we reach asynchronous code.
They are very important in asynchronous code.
fs.readfile,
where we will see very soon,
but they are very important in asynchronous code,
not super important in synchronous code.
Here is a similar example.
Write a calculator program that adds,
subtracts, multitudes and divides two arguments.
You can divide four functions,
and you can create a third,
and you can ignore this do operation function over here.
You can define four functions,
you can simply call those functions,
or approach number two,
passing in what needs to be done as an argument.
Sum, multiply, subtract, divide,
char function, divide.
## [31:00]
But there is a fifth function that I have written.
Do operation that takes AB,
and literally the function operation as an input.
Here sum drama hai.
So, over here I am calling do operation with 1, 2, and
this whole function.
So, it's kind of op becomes this whole function.
So, when I call op,
it is equivalent to me calling the sum function with
whatever inputs were passed here,
which is 1 and 2.
So, it will return 3.
We will log 3 on the screen.
We can do more examples of this,
but these are all very forced examples.
We will really see this in action in asynchronous code.
So, can we move on to asynchronous code?
Do we understand?
Function as a first class citizen.
Just like you can pass a string,
a number, a boolean, to a function.
You can also pass another function
## [31:30]
to a function as an argument.
You can pass a function to a function as an argument,
which is why they are called functional arguments.
They are called functional arguments.
Very surprising, 95 people are understanding this,
96% are understanding this,
because it's not easy to digest the first time.
But maybe I am a great teacher,
or you guys are already very smart.
Probably that.
Functional arguments we understand.
So, we move on to.
We come back to, actually,
we don't move on to.
We come back to asynchronous code
and really writing asynchronous code.
Actual me asynchronous code likhen ge ab.
Until now, we were doing an asynchronous function call.
Synchronously, paagal hai ham toh.
What were we doing?
We were doing something not great.
We were calling an asynchronous function.
## [32:00]
Synchronously,
we were naam me hi likha hai.
In fact,
ek baar,
maynay video ma na di thi,
youtube pe.
Jahan pe,
maynay galti say daal diya,
to some other youtuber picked it up,
and you know,
said,
ha ha ha ha,
ye kiya ho hai.
Which is, you know, bad.
Probably fair.
This is not something you should gain,
because of performance,
ke,
while the file is being read,
aap file ko read kar rahe ho,
bat ke,
to,
your javascript thread can do other things,
you know,
run a for loop,
while loop,
whatever logic you have right after,
so why should you make your thread,
stare at the washing machine,
while the file is being read,
while the operating system is doing its thing.
So question is,
ke,
bhaiya,
read file is an asynchronous function ha ha ki rat,
we understand it's an IO bound operation,
how can I call it,
## [32:30]
asynchronously here,
and here comes,
another function in FS.
Ye FS library,
general external libraries,
ithnei cool hodhi hai,
ke,
you plus dot,
it shows you everything that you have here,
and notice,
there are two functions here,
read file,
and read file sync.
We were using the unoptimal one,
ganda wal,
youtube pe,
gali padhe ki,
why have you written,
read file synchronously,
when it is clearly an asynchronous operation,
because it depends on the operating system,
not the current process,
and similarly,
read file,
is going to call this,
you know,
read this file,
asynchronously,
vajiva,
toharkirat itna hi change karna tha,
all I had to do was call read file,
and not read file sync,
not really,
not exactly,
kyu,
kyu ki what did we say,
## [33:00]
kye let's say I write some beautiful code after this,
CPU bound code,
I am writing,
CPU bound code is ke baad,
my CPU wala code li diya,
which is a very big for loop,
let's say suppose to find the sum from 1 to 100,000,
let s equal to 0,
s plus equal to i,
and then,
console dot log,
s,
now,
are you telling me ke ab,
read file is being called asynchronously,
so this will get fired,
and then the thread will do the,
you know,
whatever,
for loop,
and you know,
do its thing,
log s,
and whenever the file is read,
the control will reach back here,
and you know,
contents mein wala jayega,
## [33:30]
sort of,
but can you clearly see the problem in this,
is me ek problem hai,
ke agar aisa hurra hota,
if this is a real asynchronous function call,
and you know,
the javascript thread,
can move on to do other things,
how does the javascript thread know,
ke mujhe iso skip carna hai,
ideally,
the javascript thread needs to skip this right,
ye to bhi aa raha hai operating system se,
the javascript thread needs to move on,
to this for loop,
by loop,
whatever logic exists after that,
and then come back to this,
and this line of code,
ab javascript thread itna smart so nahi hai,
ke ho samaj pa hai ke,
javascript thread can't understand,
ke agar these four lines I have to skip,
kyunki ye toh contents ko use kar nahi hai,
which is currently being read from the operating system,
this is an asynchronous function call,
I need to directly move on here,
to the CPU intensive task,
## [34:00]
unfortunately the code isn't as similar,
but we have just learnt a concept of functional arguments,
hum ne kya padha avi,
ke agar when you are calling a function,
you can also pass it another function as an input,
what if,
such a syntax was valid,
ke agar a.txt read kar nahi hai,
utf8 mein read kar nahi hai,
aur jab read ho jayai,
whenever it is read,
then this function ko please call kar dhe na,
please call this function,
whenever the file is read,
it will get a little confusing,
don't worry,
we will understand it very soon,
but if let's say the code look like this,
the code looked like this,
## [34:30]
toh at least does the original problem go away,
ke agar read this file in utf8,
and whenever it is read,
operating system,
please call this function when the file is read,
toh these three lines are automatically skipped,
e.txt,
we just call the read file function,
and we pass the third argument as another function,
I can describe this function alakse ava,
just yam pahele kar rahati,
yamne sam alakse likha tha,
let me write this alakse,
let me call this function,
file read callback,
let me call this function,
file read callback,
this index though we wrote a while back,
## [35:00]
what did we write a while back,
sum function alakse likha tha,
and then do something,
we were passing sum as the third argument,
but that was synchronous code,
somewhere in the,
somewhere in the,
do's operation function,
we were automatically and clearly calling,
joe be third argument pass ho raha hai,
this function was called,
and then is ke agar we were calling the sum function,
fs.read file,
whoever has written,
whoever has written fs.read file,
which as you can see is an internal library,
whoever has written is probably the most,
maintainer of node.js,
or you know,
maintainer of chrome,
whoever wrote v8,
in this case it's a maintainer of node.js,
usne asa kaha,
## [35:30]
kya our functional arguments exist,
it's not necessary,
kya apne agar ek function argument diya hai,
if you have given a function as an argument,
it needs to be called immediately,
mein kya karun ga,
whenever read file is called,
I will fire off an event to the operating system,
and you can do your own thing,
is ke baad,
aapko joo karna hai,
aapko forlook karni hai,
different file read karni hai,
different file read karni hai,
different file read karni hai,
you do whatever you want to do after this,
whenever the file is read,
tab mein ye function ko call karni hai,
aapko control yaha se,
yaha jai ga,
you can log whatever you want,
three times you want to log contents,
three times you log contents,
if you want to log it once,
you log it once,
just changing the syntax a little bit,
made this much more performant,
kya ye code or performant ban gaya,
bilkut ban gaya,
kyunki,
kyunki hamne sirf operating system ko bula,
we just asked the operating system,
## [36:00]
kya whenever this file is read,
this function ko call karni hai,
okay,
call this function,
it's the same as me,
starting my washing machine,
and telling my washing machine,
after five minutes,
do a very loud beep,
while my washing machine is washing,
I am going to do other things,
while the operating system is actually reading the contents of the file,
figuring out my permissions,
I am doing other CPU intensive tasks,
of finding the sum from zero to a hundred thousand,
and whenever it is done reading a file,
it will call this third function as an argument,
do we understand why,
function arguments make sense,
heavily for asynchronous functions,
asynchronous functions ke le,
these function arguments,
or what are also known as callbacks,
call back,
this function ko baad mein call karni hai,
that is what a callback is,
## [36:30]
that is why,
they make a lot of sense for asynchronous function calls,
kya jab ye cheez ho jai,
tab this function ko call karni hai,
because if we don't do it,
do you remember how the code looked like before,
it looked like this,
and here again the problem is,
how does the node.js runtime know,
kya inti no lines ko skip karke,
this is the code that I have to actually run,
and whenever the file is read,
then contents variable will come,
and then these two have to store,
versus,
if I write this code,
then the node.js runtime understands,
kya ha,
I have to call this function,
whenever I am done reading the file,
the thread moves on to the next thing,
where you know,
contents variable is ke baad kai ni dikha hai,
only when the function is called,
do you get access to the contents function,
the contents of the file,
that you can log over here,
this code will run,
## [37:00]
it will work as you expect,
which is,
it will fire off the read file event,
and it will start to do its own thing here,
and then it will log you,
the sum of 1 to 100,
the common question you might ask here is,
Akirat,
ye error kya hai,
shouldn't it look like this,
shouldn't it look like this,
file read callback hai,
whenever the operating system is done reading the file,
it should simply call this function,
with the contents of the file,
why are you writing,
error coma contents,
because it's not necessary,
ki ye file wahan exist bhi kati hai,
it's not necessary the file exists,
it's not necessary the node.js has permissions,
to read from your file,
it's not necessary the file is available right now,
it might be that the file is very big to be read,
and hence,
there are a lot of things that can go wrong,
if things go wrong,
## [37:30]
the node.js runtime will tell you that,
in this ERR variable,
this ERR variable will tell you what went wrong,
if everything went fine,
ERR will become null,
and you will get the actual contents of the file here,
another question is,
Akirat,
why is it ERR first,
and then contents,
why is it,
not something like this,
kya gara sab sahih hai,
then contents,
if something goes wrong,
then error,
now these are just commonly known as,
error first callbacks,
if you have ever done golang,
if you have ever done golang,
just a pattern,
of error first callbacks,
whoever wrote fs.read file,
really liked the pattern,
really liked the error first callback pattern,
## [38:00]
and hence,
he wrote the code like this,
kya gara main,
jab operating system ujje lota dega,
when the operating system will tell me,
the file has been read,
I will call this function,
first with an error variable,
second with the contents variable,
so if there is no error,
I will tell you null over here,
I will give you the contents of the file,
so what do you expect to be logged in this case?
Logically sochte hai,
what do we expect to be logged in this case?
Does the contents of the file get logged first,
and then s variable gets logged,
or does the s variable get logged first,
and then the contents get logged,
trick question,
logical question,
puzzle for you guys,
this is the code that I have written,
I am first doing fs.read file,
## [38:30]
then I am doing this for loop,
and you are printing s,
so will s come first,
will contents come first,
or will it be vague,
will it be vague,
kya aisa hoga,
ke kabhi kabhi s will print first,
kabhi kabhi contents will print first,
let's do a poll,
and let's see how smart the audience is today,
what is the poll,
which one of these three things would happen,
let me quickly create the poll,
the first thing is,
s gets printed first,
then contents,
the second thing is,
contents gets printed first,
then s,
and the third thing is,
vague,
sometimes s will print first,
and sometimes contents will print first,
what do you think,
## [39:00]
happens amongst these three cases,
when I run this code on my machine,
all seem like plausible answers,
right,
if the file reading takes really long,
then probably it will,
so vague seems like the better answer,
over here,
you know,
first,
vague seems like the better option,
you don't know how quickly,
this callback will get called,
it might get called immediately,
it might take a really long time,
to get called,
so you know,
this s variable,
this for loop,
might get interrupted in the middle,
if this function callback happens,
so it seems like vague is the right answer,
38% say vague,
17% say contents comma s,
and then 45%,
the majority is smart,
with already knows this,
so I won't say smart,
I think,
## [39:30]
logically you should arrive at,
that vague is the right answer,
but the actual answer is,
first s gets printed,
and then contents,
why is that,
for that we have to go to the next slide,
we will go to that slide very soon,
which is,
the architecture for javascript and asynchronous code,
now we see this one,
but yes,
s gets printed first,
then this comes,
why,
because the way the javascript run time,
specifically the javascript asynchronous run time,
asynchronous architecture works is,
if there is a callback that is being called,
if there is the operating system telling you,
the file read how it is,
it can't interrupt,
it can't interrupt the current CPU task,
if the CPU is busy doing a task,
it will keep doing that task,
## [40:00]
irrespective of,
the operating system waiting to call this callback,
if I make this really,
let's see does this work,
and you know,
were the people in the audience correct,
first s,
then contents,
that is true,
first s gets printed,
then the contents of the file get printed,
the second question is,
you know,
another very good question is,
if I make this,
like a really big calculation,
now this calculation,
might take five seconds,
you know for a fact,
in five seconds,
file read does not take more than five seconds,
the file can be read in,
you know,
one second at max,
it's a very small file,
so again,
the common thought that comes is,
here,
this will take five seconds,
and the first second itself,
the operating system should call this callback,
## [40:30]
and then after the first second,
contents should get logged,
and then for the next four seconds,
this for loop should run whatever,
but no,
you will still notice,
if the javascript thread is busy doing the CPU task,
it is,
why is it not printing anything,
because it is busy doing this for loop right now,
if it is busy doing this for loop,
it does not matter,
that the operating system is ready,
to call this callback,
it does not matter,
if the operating system is ready,
to call this callback,
the CPU task will keep on happening,
after it prints,
the CPU task becomes free,
the javascript thread becomes free,
then it will check,
is there some callback waiting,
and if it is,
then it will call that callback,
## [41:00]
so if the CPU is busy somewhere,
if the javascript thread technically is busy somewhere,
it will remain busy,
and no asynchronous callback can,
interrupt it,
it cannot be interrupted by an asynchronous callback,
we will see this in action very soon,
before that,
let me introduce another,
asynchronous operation,
let me introduce another asynchronous operation,
what if,
I tell you,
kiaar print 1,
on the screen,
let's do something similar,
simple,
a simpler asynchronous function call,
if I say,
kiaar print,
let's have two labels,
a equal to 1,
equal to 2,
I say,
kiaar pehle print a,
b,
after you have printed these,
## [41:30]
wait for 1 second,
and then,
print their sum,
let's say,
this is a question that I ask you,
kiaar print two labels,
a, b,
wait for 1 second,
then print their sum,
is this program doing what it says,
it doesn't,
it will immediately print,
a, b and their sum,
a, b and their sum,
what code can I write here,
such that it waits for 1 second,
Hakirath you can write something like this,
write an empty for loop,
that you know,
## [42:00]
hopefully you know,
this is long enough to run for maybe 900 milliseconds,
maybe 2000 milliseconds,
I don't know,
but there is some delay,
there is some artificial delay,
I added between,
printing a, b and you know,
whatever,
there is some,
if I run this again,
notice 1, 2 is printed,
and after,
not 1 second,
but you know,
3, 4, 5, 6 seconds,
3 is printed,
you can make this,
exactly 1 second also,
by doing something like this,
now,
this index some of you might not understand,
but bear with me for a second,
let current,
or you know,
before time equal to,
date dot now,
if,
let current time equal to date dot now,
## [42:30]
if current time minus,
before time is greater than equal to 1000,
break,
now the code that you see on the screen,
will exactly wait for 1 second,
very close to 1 second,
before the for loop,
you know,
breaks,
what does break do,
it basically stops the for loop right there,
and moves the control out,
for loops can stop,
when this condition is not met,
at some point,
or they can also be stopped by this break statement,
so,
the code that I have written,
might be a little hard to digest,
but basically,
gets the current timestamp here,
in some variable over here,
and then inside the for loop,
as time passes by,
this current time variable will keep on increasing,
as the for loop is,
you know,
progressing,
and there will be a difference between the time,
## [43:00]
that we tracked before,
let's say,
you know,
9.34 p.m.,
and then the current time,
which will,
you know,
9.34.01,
9.34.02,
9.34.03,
when the difference between them,
is greater than or equal to,
1000 milliseconds,
or 1 second,
is when we can break the for loop,
so,
this code,
would exactly,
after 1 second,
or almost exactly after 1 second,
print A, B,
and then there's some after,
almost exactly 1 second,
if I run this,
notice,
1 second ke bad,
mota mota,
3 gets printed,
so,
here,
I have accomplished,
what I initially wanted to accomplish,
which was,
print A, B,
wait for 1 second,
print there's some,
but,
doesn't this smell,
like an asynchronous operation,
doesn't this smell,
like an asynchronous operation,
## [43:30]
why?
if you're supposed to do nothing,
for 1 second,
you're supposed to do nothing,
might as well run a different for loop,
if there's some code right after,
that is a very expensive CPU task for loop,
that you want to run,
wouldn't it be nice,
that until 1 second,
wait for 1 second,
we'll run another for loop,
because during this 1 second,
you're literally supposed to do nothing,
but you're forcefully,
making the CPU do something,
you're telling the CPU,
to literally do nothing,
and just check it,
1 second,
1 second,
wouldn't it be nice,
if over here,
you could tell the operating system,
that 1 second,
## [44:00]
I'll call back,
you could tell the operating system,
after 1000 milliseconds,
or 1 second,
call this callback function,
and in this callback function,
I can log a plus b,
I can log a plus b,
in this callback function,
and there's a for loop,
expensive for loop,
that is running,
this set timeout,
is another asynchronous function,
call you can do,
that will start the clock somewhere else,
there's a separate thread,
that's taking care of the clock,
and your thread can move on,
to doing other things,
it's the same thing,
as reading a file,
## [44:30]
asynchronously,
what was I doing before this,
I was waiting for 1 second,
synchronously,
it's also commonly known,
as a busy wait,
I am forcefully making the CPU,
busy in a for loop,
versus here,
I am just starting the clock,
somewhere else,
and moving,
to doing other things,
in the CPU,
that's what set timeout does,
so set timeout is another example,
of an asynchronous function call,
and hopefully you understand,
why it makes sense,
for it to be asynchronous,
because during that 1 second,
now,
the operating system,
the Node.js runtime,
can run other things,
versus the code that I had written before,
there the function,
I couldn't run any logic after that,
which was bad,
I was busy waiting,
using a forceful for loop over here,
## [45:00]
so hopefully you understand clocks,
if you remember,
a while back,
that is what I mentioned here as well,
examples of IO heavy operations,
reading a file,
and starting a clock,
which is exactly what we did over here,
we started a clock,
but we delegated the tracking,
of 1 second,
to something else,
we were not ourselves tracking,
for 1 second,
now,
I mean,
let's do a poll,
do we understand set time out,
and you know,
general things,
that we have discussed until now,
which is you know,
asynchronous versus synchronous,
busy waiting samaja gaya,
forceful for loop,
you know,
whatever,
do something,
versus an asynchronous operation,
to do the same thing,
ye thoda kam samaja gaya,
ye thoda uber uber samaja gaya,
which is why,
we will discuss this again,
## [45:30]
I am sure there is one,
two common questions,
that I have missed,
but I am going to answer some questions,
it is only 80%,
which is not great,
for such an initial class,
though,
looking at Q&A now,
specific questions,
related to what I have said here,
I would love to answer,
opening Q&A now,
another five minutes,
I will open Q&A,
and we will move back to slides,
why await not working,
fs.readfile,
don't know why,
how to know that function,
is async or sync,
what do we call the function,
with async,
but take callback instead of dot then,
yeah,
so,
a lot of these functions,
set time out fs.readfile,
were written before promises were a thing,
promises became a thing,
when I was doing my very first gstock,
because I remember clearly,
the promises were taught to be,
by my very first maintainer,
back in 2016,
we probably were introduced in 2014,
## [46:00]
fs.readfile is older,
they don't want to change it,
which is why,
fs.readfile is not promissified,
it is whatever,
it uses a callback,
but there is an fs slash promises that we can use,
that has promissified versions of fs.readfile,
does prompt also act like,
a synchronous function call,
now,
that's a beautiful question,
I think prompt also is,
ideally an asynchronous function call,
that is forced to be synchronous,
let's see how it works,
prompt will probably,
let the user ask for a variable,
prompt message,
what do you want a to be,
let a equal to this thing,
and then you know whatever,
let b equal to the second prompt,
## [46:30]
now both of these,
should be asynchronous ideally,
but this prompt function,
it's all written synchronously,
let's look at it,
great question by the way,
beautiful exercise,
which is a prompt function here,
which basically is a function,
that will take input from you here,
I don't know what the syntax is,
prompt,
what am I missing,
oh,
is this not available in Node.js,
I think it's readlined in Node.js,
but you get the idea,
prompt exists in the browser,
and not in Node.js,
## [47:00]
which is why we did not see it,
but let's say I write,
you know,
prompt here,
what is your name,
like you know,
prompt me to answer this,
I will answer this,
and ideally,
while I am answering this,
the thread should do other things,
but it will,
from what I can see right now,
block the thread,
so there should be a promissified version of this,
if it does exist,
I don't think it does,
we can google it,
let's google,
is there a promise,
async slash promissified version,
of prompt,
no,
prompt,
yes,
there are several ways to make it asynchronous,
there are libraries,
like there's a prompt,
JS library,
## [47:30]
prompt async library,
that will let you run prompt asynchronously,
but the prompt of a function that we generally,
you know,
write is not asynchronous,
unfortunately,
I'm even not sure if this is correct,
I also think this is incorrect,
I don't think this will actually,
you know,
do what it proposes it will do,
because the thread will sort of get stuck over here,
so I think this is like,
this is like,
classic example of AIS law,
where it is telling us something,
which is 99% I'm sure wrong,
because it is getting an asynchronous function,
which under the hood is still using a synchronous function call,
which will change nothing,
so basically,
yes,
it should ideally be asynchronous,
it is usually synchronous over here,
and you use synchronously,
just like fs.readfilesync,
## [48:00]
but there is a library prompt async,
so let's see what these guys are doing,
to actually hopefully make it async,
the example that these guys gave us,
was incorrect,
I wouldn't say it makes prompt asynchronous,
but we can read through the code base of this,
and see what these guys are doing,
this looks actually correct,
but I can't read its code over here,
so let me quickly try to read the code here,
if it is readable,
it is not,
it is not readable,
let's see,
prompt function,
this looks right to me,
the real question is,
what is this unpatched function,
equal to prompt of this thing,
## [48:30]
yeah,
this might be asynchronous,
I could be wrong,
it's like the ugly code that is written,
but this seems like this actually might be,
using a,
you know,
a callback based approach,
and promissifying it,
this library might actually make prompt asynchronous,
we can have deeper if you want,
this is a slightly more off topic question,
why callbacks,
clock repeat,
I will repeat clock,
and what are callbacks,
why callbacks very soon,
someone asked a,
very nice long question,
Basanthi,
Basanth naam,
sorry,
Basanth,
so how do I copy this,
so I will start with Basanth,
and I will recap a few things,
and we will proceed,
this is the code that Basanth has pasted,
he says,
const fs equal to require fs,
## [49:00]
and,
I mean,
it's,
you are saying,
which is expected,
because a.txt does not exist for you,
or something like that,
okay,
and then this code you are saying,
it is outputting,
so,
beautiful question Basanth,
on windows machines,
or even,
you know,
here,
let's see,
you might see this error from time to time,
he has written simple code over here,
readify sync,
dot slash a.txt,
which is a.txt file here,
utf8,
it should work,
it does work for me,
it might not work on some operating systems,
for many reasons,
for example,
if I do this,
and then if I run,
## [49:30]
node class 3,
slash index.cs,
do you think this will run?
no,
because,
you will start to find a.txt in the class 3 folder,
that is,
you know,
what might be happening for you as well,
so if I run this,
I receive the same error,
k file does not exist,
q key,
it is in class 2,
that's probably what you are doing,
but if you want to write generally a more generic solution,
the solution that you had written was correct,
which is,
use the path library,
because the path library that is being used over here,
when you do a path dot jine underscore name,
this thing,
actually this also looks,
## [50:00]
will probably not work in this case,
if you assume the name will become the root directory,
and there is no a.txt here,
so for you,
the reason you are seeing this case,
some operating systems may,
some,
you know,
terminals may,
you can't simply write dot slash a.txt,
you have to give the full path,
which in my case will be,
you know,
slash users,
slash akirat,
slash class dash 2,
and then slash a.txt,
in some operating systems,
some bash version that you are using,
some terminal that you are using,
you have to write the full path,
in my terminal,
thankfully I did not have to write the full path,
which is why you are seeing the error,
either way,
this will fix the error,
what path dot join underscore name does is,
it files a full path,
you know,
underscore underscore name,
it's just a variable you have access to in Node.js,
## [50:30]
it will print the current directory,
so if I print underscore underscore name,
and you know,
run node index dot js,
oh sorry,
what was the class called,
class 3,
node index dot js,
it returns me the current directory,
underscore underscore name returns this,
so you can just,
you know,
do this also,
but path dot join is a better way to do it,
because the path library will,
you know,
sort of,
this also works,
but if you,
this path library sort of,
you know,
merges these together,
which is usually a better way to,
you know,
join direct these together,
the bigger thing is,
in your case,
underscore underscore name gives you the full path,
versus here,
you are not using the full path,
and in some operating systems,
you do need the full path,
## [51:00]
and not just,
you know,
dot slash a dot txt,
that is why you might be seeing the error.
People said recap,
the clocks will apart,
so let's start with a very simple question of,
you know,
let's create a stopwatch,
stopwatch,
let's create a stopwatch,
what is the stopwatch supposed to do,
it is supposed to,
print one,
after one second,
two after two seconds,
three after three seconds,
here comes,
another function called,
set interval,
please call it every one second,
there is a function called,
callback,
you can name this whatever you want,
you can name this,
you can name this interval,
callback,
you can name this,
## [51:30]
callback,
call this function every one second,
I am telling someone else,
while I am free to do other things,
like a for loop,
or whatever I want to do,
I can do other things,
while someone else keeps,
calling the callback function,
every one second,
and what I can do over here,
is simply print a variable,
something like this,
let counter equal to,
zero,
console dot log counter,
counter equal to counter plus one,
so what will this do,
you will print zero the first second,
one the second second,
two the third second,
which is you know,
what you expect from a stopwatch,
you expect from a stopwatch,
it will turn zero,
then one,
then two,
then three,
## [52:00]
whatever,
I have written,
a stopwatch in Node.js,
but,
the bigger thing to know is,
that in our stopwatch,
the node.js thread,
is free for that one second,
if I want,
I can write a for loop,
after this,
that does you know,
whatever,
finds a sum from 1 to 100,
and it will still run,
while the clock is being maintained,
by someone else,
and you know,
every one second,
is telling me,
callback or call,
it's time to call the callback function,
it's time to call the callback function,
but I am not necessarily,
maintaining that clock,
using a busy wait or a for loop,
I am simply,
you know,
doing whatever,
you know,
what happened to your mind,
the thing can do,
## [52:30]
I can do,
I is less than,
whatever you know,
I can find the sum from,
you know,
1 to 400,
while someone else,
maintains the clocks,
in every one second,
calls the callback function,
that's the benefit,
of using set interval,
rather than writing a busy wait,
for loop yourself,
which is a completely,
synchronous way,
but in that case,
your thread,
will be busy running,
a busy loop for loop,
again and again,
and figuring out,
versus,
in this case,
someone else is maintaining that clock,
you are free to do other things,
as you want,
one again,
trick question for you guys,
this is a very long for loop,
## [53:00]
where I am doing nothing,
just finding the sum from,
1 to this very big number,
and then printing s,
do you think,
1 second back,
print it,
2 second back,
print it,
3 second back,
print it,
and you know,
after 10 seconds,
let's say this gets printed,
or you know,
does something else happen,
what did we discuss a while back,
when you call an asynchronous function,
give it a function to callback,
but if I am busy doing my thing,
I will not listen to him,
I will still do my thing,
## [53:30]
of running the for loop,
and I don't care,
if one callback is piled up,
or two callbacks are piled up,
or three callbacks are piled up,
so if I run this,
again,
notice,
1 second back,
but nothing got logged,
only after,
you know,
the whole thing ran,
for a very long time,
is when the clock started,
so if I run this again,
now 1 second back,
2 second back,
3 second back,
but nothing is getting logged,
why,
because the operating system,
is telling me,
here callback to call,
after every second,
but I am busy doing my own thing,
it's like if I have 5 washing machines,
that I have started,
but I am now busy dancing,
so I will dance,
irrespective of the 5 washing machines,
## [54:00]
beeping after every,
I will come to them,
when I am done dancing,
and similarly here,
when I am done running the for loop,
don't you guys laugh,
you haven't seen me dance yet,
when I am running the for loop,
it doesn't matter,
if someone else is telling me,
callback to call back,
I will still do my own thing,
keep on dancing,
or in this case running a for loop,
and when the for loop is done,
all the callbacks will get called,
all the callback number 1 will get called,
now I will print count and freeze it,
callback number 2,
all those prints will happen together,
because all of those callbacks are waiting,
which takes us,
to the last section for the day,
which is,
the architecture for asynchronous JavaScript,
it will be clear,
why exactly it behaves this way,
## [54:30]
why is it,
that I keep on dancing,
even when,
3 washing machines are waiting,
for my attention,
the answer is,
how the JavaScript runtime was written,
specifically the async runtime was written,
whoever wrote this decided,
they could have decided,
to write it a different way,
if the clock interrupts,
then the callback should get called,
and it should return over here,
but the way they have written it is,
if the CPU is busy doing something,
it doesn't matter,
how many people are standing in line,
telling the CPU to do other things,
telling the CPU to call a callback,
the CPU will keep doing its own thing,
eventually line 14,
the CPU will get free,
when the CPU can move on to callback 1,
callback to callback,
let's see this in action though,
let's copy this code,
## [55:00]
and the code that you see over here,
is very well visualized over here,
that if a code run,
some asynchronous code runs,
how does it move across the JavaScript stack,
the asynchronous JavaScript stack,
notice the things on the right,
there is a call stack section,
most languages have stacks,
there are two types of languages,
stack based languages,
and register based languages,
most languages we deal with are,
stack based languages,
so they have this concept of a,
call stack,
if you have done compiler design,
you might have seen this,
this work is,
as functions are getting called,
they keep on getting,
pushed to this call stack,
so if I don't write any asynchronous code,
let me write very simple synchronous code,
## [55:30]
function sum a,
return a plus b,
function sub a,
return a minus b,
function that's it I guess,
simpler thing,
I call sum 1,2,
I call sum 1,2,
and I let's say you know,
let a x equal to this thing,
let y equal to this thing,
console.log x,
console.log y,
when I write this,
only synchronous code,
there is no fs.read file here,
there is no set timeout here,
there is no set interval here,
so yeh teeno kisi kaamke nahi hai,
the web APIs section,
the callback queue,
and the event loop,
web API section,
## [56:00]
callback queue,
event loop are useless,
and not used at all,
for normal synchronous code,
so jam maa isko run karo huma,
what will happen,
the sum function will get pushed to the call stack,
this function will actually run,
it will get popped from the call stack,
then the sub function will get pushed to the call stack,
it will run,
it will get popped from the call stack,
the console.log function will get pushed to the call stack,
it will actually execute and print the thing,
popped of the call stack,
so on and so forth,
so if I do this,
notice,
sum function gets pushed,
a plus b run hota hai,
sub function gets pushed,
a plus b minus b run hota hai,
console.log gets pushed,
popped, pushed popped.
I have only called functions one at a time,
but let me make one function call another function,
so it becomes a little more,
we can see the call stack actually filling up as functions,
## [56:30]
or calling functions,
so if I write something like this,
like we did before,
or let's just do some random calls here,
let's say sub for some random reason,
call sum with a and b,
it does nothing with the return value,
as he calls it,
sub call ha ha hai,
to randomly sum ko call ka de raha hai,
sum is returning sum value,
but we are not storing it anywhere,
just you know,
wake us function call,
to when I run this,
ab jab sub yehaan pe push ho ga,
sub ke an under sum function call ho hi hai,
to sum uske baad push ho ga,
as a function calls another function,
you will see them getting added to this call stack,
as that function executes completely,
you will see it get popped from the call stack,
if I run this,
sum call hua,
a plus b call hua,
## [57:00]
katham, pop ho ito no,
sub call hua,
usne sum ko call kya,
usne a plus b hua,
wapas haya,
wapas haya,
usne a minus b kya,
wapas haya,
and then you know,
console.log, console.log,
so the call stack's job is,
to track the current function that is being executed,
and the full stack of the functions that came before,
if function a calls function b,
calls function c,
you will see c, b, a in a line,
the function c is currently executing,
when done,
it will pop off,
b will execute when done,
pop off,
a will execute the bacha kucha code,
that is what the call stack does,
only thing that is needed,
if you are writing a synchronous language,
if Node.js or JavaScript was completely synchronous,
if you are reading file synchronously,
and running clock synchronously,
this is all that you would need,
you would not need to answer a complicated question,
of what are callback queues in an interview,
## [57:30]
other language is simple hokey,
but unfortunately language is complicated,
it is complicated for good reasons,
making it asynchronous,
you know,
freeze up your CPU to do other things,
while you are,
you know,
asynchronous tasks are running separately,
you know,
a function called callback,
sol.log,
callback called,
let's call callback after one second,
let's also call callback after two seconds,
let's also call callback after three seconds,
and let me write a for loop,
## [58:00]
assume this is a very long for loop,
this code executes slowly line by line,
so that we can visualize it,
but assume this was a very long for loop,
what did we saw a while back,
this is a very long for loop,
doesn't matter how many callbacks are waiting,
to be executed,
they don't get executed,
until the thread becomes free,
until x gets printed,
and the thread becomes free,
then it starts to print,
the first callback,
second callback,
third callback,
let's see it in action,
what actually happens,
when you click on run is,
the first set timeout,
starts to run separately,
## [58:30]
here,
it is not on the main javascript,
call stack or thread,
its job is simply,
to see kya ek second ho gaya,
has one second passed,
and as soon as one second passed,
it can't push,
it can't push directly to the call stack,
that's not how the architecture was written,
for this javascript run time,
web apis section,
the separate section,
it's called web apis,
because you know,
basically set timeouts,
is not part of the standard javascript spec,
or you know,
fs.read file,
javascript ka part ni hai,
language ka part ni hai,
it's something that is needed for websites,
for browsers,
not fs.read file,
but set timeout,
which is why this is called the web api section,
## [59:00]
whenever you call set timeout,
yaha pealak se clock chal rahi hai,
and when the clock ends,
it can't interrupt the current call stack,
it can't say,
it can't say,
stop running what you're doing,
run this,
all it can do is,
push to a callback queue,
and hope,
that eventually the call stack here becomes empty,
eventually all the synchronous code finishes,
and then when it finishes,
the event loop,
pulls the next thing from here to here,
pushes it here,
and then that function starts to execute,
## [59:30]
when that is done,
pulls the next thing,
so on and so forth,
that is why when I run this,
first clock is being maintained,
done,
second clock is being maintained,
but the callbacks are waiting in the queue,
this for loop will run 10 times,
once it is done,
as I said,
it's running slowly,
which is why,
you know,
ideally toh ye bhajaldi ran ho jae ga,
but if this was a very big for loop,
it will keep on running,
and you know,
on the call stack,
and the three set timeouts are waiting in the callback queue to be run,
they are not directly moved from here to here,
they are moved from here to here,
and when this condition is met,
then the first callback is pulled,
first callback is called,
## [60:00]
khali ho gaya,
second thing is pulled,
second is called,
khali ho gaya,
third thing is pulled,
third is called,
that is why,
they wait,
and you know,
what might feel like,
khali ho gaya toh ye function call hoga,
you might feel,
khali ho gaya,
after one sentence pass,
this function might get called,
it doesn't happen,
because,
the javascript run time,
you know,
is written in a way,
khali ho gaya toh ye functions have to wait in a queue,
and don't directly get to interrupt the call stack,
similarly,
if I write a set interval,
like we had written a while back,
khali ho,
every one second,
you know,
call this callback,
the set interval will,
okay,
this doesn't visualize set intervals,
otherwise,
it would have been nice for us to see,
## [60:30]
a bunch of,
you know,
callbacks here,
but ye website only works for set timeout,
and not set intervals,
which is why we don't see,
anything here,
but there's a lot,
of questions that come out of this,
you know,
mostly questions around,
what will run first,
will this run first,
will this run first,
you know,
and what happens when I do,
you know,
this,
set interval,
callback zero,
now I've set zero,
but still asa,
okay,
since it reaches the web API section,
it checks,
it is only able to push it back to the callback queue,
and hence,
x will get printed first,
even though,
I'm only waiting for zero seconds,
which is almost equivalent to me,
just calling callback,
but since I've written set timeout,
it will reach,
the web API section for a second,
and then,
## [61:00]
we'll get pushed to the callback queue,
and only when the thread becomes free,
we'll get pulled over here,
so even if it says zero over here,
still,
first x print will be,
then callback code will get printed,
there are a lot of assignments,
that can be given on this,
we'll try to give those to you guys,
soon enough,
how many of us understand,
why asynchronous operations work the way they do,
what are the benefits of doing this,
and you know,
the general architecture of async,
now one thing that's left is promises,
but do we understand callbacks,
do we understand,
callback based asynchronous function calls,
which is what we've learned today,
what we have not learned is,
promise based asynchronous function calls,
that are going to break your backs,
and make you leave computer science forever,
that we'll do in the next class,
88% understood,
## [61:30]
open to questions after this,
I think we can obviously end the class,
yeah,
nothing more,
one thing you guys want to see,
we're slowly reaching the end of super 30,
and placements have been great,
so you know,
keep at it,
and do keep doing what you're doing,
let me show you the placements until this point,
I was very anxious in this super 30,
because we did not have the best filtering right in us,
but interviews weren't as good,
but people have been doing really well,
I suddenly remember,
so I'll try to not scroll,
because they're on the trials,
they didn't want to share,
let me zoom in a bit,
so that these names are a little older of the names,
but this number has reached 40,
and you know,
## [62:00]
average median is really high,
even the lower ones,
even the 9 lakh per start,
even the 9 to 11,
so on and so forth,
so everyone's doing well,
the list is long,
but I will stop here,
they've told me not to share yet,
because the trial is still on,
but basically all you know,
closer,
greater than 10 Lp for sure,
average much higher,
I think,
average is $2,000 a month,
median is $1,500 a month,
because they're starting,
you know,
mostly entry level,
like almost no one had any experience,
almost everyone is in college,
or very recently graduated,
very less people have,
you know,
some experience,
so you know,
it is sort of possible,
the only thing you need is a lot of proof of work,
and in depth fundamental knowledge,
a lot of interest,
and maybe you know,
some network to get into that company,
or you know,
whatever,
a referral,
## [62:30]
but you're very possible,
and you know,
I become very overly bearish,
when I see a tool come out,
and then you know,
things just stay normal,
and I talk to founders,
and you know,
it becomes very open,
same only,
if I feel like you develop,
probably stay that way,
but I don't think I would say,
there's an opinion today,
now tomorrow God knows,
AJ comes and you know,
some tool comes,
it changes,
but you know,
again,
it just hasn't changed at all,
I mean,
every month the numbers sort of,
remains the same,
we're able to maintain decent frequency,
in super 30,
we're aiming for 50,
we'll probably cross that very easily,
by the time super 30 ends,
so it's not fairly possible,
I think,
if you guys keep at it,
with that,
I will end the class officially for everyone,
and for people who have questions,
I'm open to answering them,
I'm looking at Q&A for the next 10-15 minutes.
## [63:00]
Thank you.
## [63:30]
Sorry about that,
I'm back,
hopefully you guys can see me,
can you guys see me,
hello,
mic testing,
can you guys see me,
okay,
bunch of questions pulling in now,
in the chat,
so just look at them here,
assignments,
I mean,
this is the time to do a lot of assignments now,
and you'll get comfortable with the syntax,
## [64:00]
you will see,
a bunch of assignments come,
you said,
some thread checks the time,
given in set time,
on JS,
JS is in the thread,
but notice the web API section,
it's different,
so the JavaScript thread,
is not the thread,
that is doing this,
there is another thread in the CPU,
in the browser,
in Node.js,
that is actually maintaining these things,
so now you might say,
here JavaScript is multi-threaded,
but no,
over here JavaScript is single-threaded,
when they say it's single-threaded,
they compare it to multi-threaded languages,
like Java,
or you know,
Rust,
where you can actually spawn a bunch of threads,
and synchronize data between them,
versus JavaScript doesn't let you do that,
but yes,
if you really look at it,
you can say it's,
you know,
dually threaded,
yes,
there is a different thread,
## [64:30]
that is separately doing something,
but the actual code execution,
is being done by single-threaded,
versus in Rust and Java,
the code execution,
can actually be parallelized,
amongst multiple threads,
so there is a nuance to the statement,
of you know,
it is a single-threaded,
assignment for advanced people,
can come,
there was a two-threaded assignment,
that is not released yet,
but it is released on Tuesday,
so on Tuesday,
we can send it to you as well,
Mike in mind,
or just ask Rahul,
and share it here,
the question states,
if I have an HTTP server,
## [65:00]
that is receiving a bunch of requests,
one after the other,
but JavaScript is single-threaded,
does that mean,
make time,
make requests handle,
it is exactly what we learned today,
happens on what is happening inside the request,
now,
if inside the request,
you are running a for loop,
from one to a million,
then yes,
the first one will come,
control will come,
it will run a very long for loop,
from one to a million,
after it is done,
it will respond,
and then it will move to the second,
request,
it will run a for loop,
from one to a million,
after it is done,
return the second request,
then the third request will start,
but if you are not doing a CPU intensive task,
which is generally what happens in backends,
what you are actually running,
is not a CPU intensive task,
but an IO intensive task,
which is talking to a database,
and retrieving data from there,
## [65:30]
talking to a Redis,
or a queue,
putting data there,
retrieving data from there,
that is why,
you can handle multiple requests together,
because,
most operations that are happening,
when the request comes,
are not CPU intensive for loops,
but IO intensive DB calls,
and Redis calls,
and maybe 5 system calls,
generally DB calls,
which you know,
are IO heavy,
but yes,
if they are CPU heavy,
or even if you send a million request,
on NodeJS server,
yes it might break,
because,
irrespective of how big the machine is,
if it has 8 CPU or 16,
all the CPU tasks,
are running on a single CPU,
and a single thread,
and you know,
there are ways to make it better,
than you running on all threads,
but that is not technically multi-threading,
it is something else,
we will learn that when we reach,
you know,
cluster module,
## [66:00]
and you know,
how to make NodeJS more optimal,
let's say there are other requests coming to your server,
what happens,
and how will the server maintain context,
state of these requests,
again,
CPU intensive tasks,
doesn't matter,
IO intensive tasks,
every task might start together,
right,
the JavaScript thread might send a DB call,
in the first request,
and then move on to the second request,
after all three of these requests are done,
even a request coming,
is sort of a synchronous function,
we see this on which express,
in the end,
there is a callback function,
that gets called,
whenever a new request comes,
so you know,
basically all of these requests,
## [66:30]
then yes,
you have to scale yourself,
there is nothing much,
you know,
you can do in a,
in a single server,
if we have a,
four core machine,
should we run four NodeJS processes,
to run this automatically,
that is correct,
that is,
I mean yes,
100% true,
if you have an eight core machine,
you should ideally run eight different processes,
for NodeJS,
for Rust or Go,
you should write multi-threaded code,
that runs,
you know,
eight different,
not threads,
but you know,
there are various terms for these things,
in various languages,
for example,
in case of Go,
you should run,
you know,
thousands of Go routines,
or millions of Go routines,
in case of Rust,
you should run a bunch of,
you know,
async tasks,
or Tokyo tasks,
## [67:00]
in various threads,
but a single process,
cannot use all of your cores,
in NodeJS,
you have to start multiple processes,
at the OS level,
you have eight processes running,
in case of Node,
but at the OS level,
you only have one process running,
that is starting multiple threads,
or multiple tasks,
in case of Rust,
that's the difference between the two,
when you use Super3 start,
it most probably will start 1st of April,
yeah,
15th of April,
something like that,
do we have to remember,
predefined functions,
async functions,
yes,
you do,
that is exactly what we'll be asked,
in interviews,
if you're planning for Super30,
what is the use of readfile sync,
## [67:30]
then when readfile is what's better,
I mean,
sometimes,
I actually have a good answer to this,
that I'm not remembering now,
in some cases,
it might make sense,
but what is that case,
there's actually no case,
where it might make sense,
to readfile synchronously,
honestly,
just clean a code,
I guess,
if you have to read three files,
then this is just a little more,
cleaner to look at,
const fs equal to,
require fs,
const file1,
equal to fs.readfilesync,
a.txt,
utf8,
## [68:00]
and then after file1 is read,
then you know,
file2,
and then that's b.txt,
file3,
that is,
c.txt,
and you know,
whatever,
you can log them as well,
this is very easy to read,
compared to,
fs.readfile,
a.txt,
utf8,
I mean,
now I'm just writing the function here directly,
to just make it look more ugly than it is,
let's say the requirement is,
to pehle puri write for file1,
then puri file2,
then puri file3,
let's say the requirement is like this,
then you can write a more optimal code like this,
you know,
or you can write a less optimal code,
## [68:30]
that you see above,
because you can automatically tell,
the one above is,
you know,
much more easier to read,
compared to,
the one below,
this thing that you see over here,
is called callback help,
that we'll understand with these promises,
but,
you know,
ease of reading,
this is so much easier to read and write,
compared to,
you know,
what is happening over here,
that might be,
probably the only reason,
you might want to use,
sync versus async,
some resources to learn about SMTP,
I don't think there's any video,
do you want to create one yourself,
there's this self-hosting SMTP service,
called Hiraqa,
if you want to really deep dive into how SMTP servers work,
## [69:00]
I forgot the name,
there's like an open source SMTP server,
or you can,
I mean,
if you just have to use SMTP server,
it's much easier,
but creating one is difficult,
because again,
deploying one is easy,
but then there are reputation metrics on,
if Google thinks your SMTP server is very good or not,
if it isn't,
it will put your,
you know,
mail in spam,
to making sure all email providers like you,
it's another challenge,
what level of domain expertise are required to,
with these other month,
and what's aggressive high impact stops,
must not take to achieve,
I mean,
starting off,
it sounds like very ambitious,
I think starting off,
1.5 lakh a month,
or 1.5 trillion dollars,
is a good starting month for anyone,
that's a slightly steep jump as your first offer,
## [69:30]
it's a little more possible,
you know,
salary bumps or whatever,
but basically if you're unemployed,
then you know,
it's just easier to take a 1.5k offer,
you don't have enough negotiating power for 3k,
you know,
you probably shouldn't also pay for 3k offers,
I would just optimize for that,
and then you know,
if you're at 1.5k a year,
and doing the same thing for 1.5k,
you can receive 3k,
like another year or two,
are callbacks acing a weight,
then same,
no,
they're very different,
callbacks and promises are very different,
we'll understand promise,
we'll understand if we do two,
which code word is better,
telegram or ledger nano,
telegram or tan game,
if three functions are in callback queue,
## [70:00]
how does it order?
this is another concept of macro and micro queues,
that we can get into,
if you want to eventually,
but right now first come for serve,
does internship encompass it,
get a job,
10NLP as a fresher,
or not just enough,
generally enough,
if you're in college,
it's just easier to crack an internship,
convert full time,
compared to get a full time offer,
which is why it's easier out,
six months intern for a full time,
I don't think,
if you,
basically if you've graduated,
## [70:30]
it's been a year,
doesn't matter,
intern may or may not help,
most of all you will not help,
you can,
after graduation and it's been six months,
getting a full time offer is probably
as a full time internship,
hey my stream gets paused when I,
suddenly playing on the fmpec command,
oh boy,
I don't know,
let's see,
my stream gets,
I will have to look at the exact inputs
and outputs to debug,
your command,
it's not very easy for me to read,
you have too many flags in there,
one thing,
I mean,
does it not convert only,
or it does convert and then does not,
you know,
what is the fmpec command,
let's see,
it's like very hard to read bro,
scale 256x144,
## [71:00]
god,
it's been like a while since I've written these
and seen these,
yeah,
it's like very hard for me to read honestly,
from what I can tell,
you have creating an M3U8,
from the looks of it,
it looks fine,
then like,
there's probably a much simpler command
to create,
whatever,
convert to a 256 ratio
and,
you know,
whatever,
create an M3U8,
this is slightly more complicated one,
every time I've done it,
and I've seen,
you know,
these systems being deployed in production
for videos that are being uploaded,
you know,
thousands of videos a day,
and it just works,
there's no simple reason
for why this might not work,
although,
okay,
I see it now,
you have an RTMP input,
this is where things get tricky,
## [71:30]
actually,
no,
I'm sorry,
I'm wrong,
yeah,
bro,
what you need is Nginx,
sorry,
there's an answer,
what you're doing might work,
but,
you know,
basically,
easier than debugging,
it might just make sense to use the Nginx RTMP package,
this is your question,
you know,
this right here,
and what you're doing is,
you're taking input from an RTMP,
here,
in mediamux.net,
and you're operating to an M3 U8,
which is fine,
but then,
there is,
this Nginx RTMP module,
that,
pretty much does the same thing,
## [72:00]
it's very well battled,
I've seen in production,
you know,
in many cases,
but what happens is,
you create an Nginx server,
you put a config file,
you start a bunch of flags,
it exposes an RTMP URL for you,
so rather than,
you know,
taking input from here,
wherever you are passing in this input,
you would pass the input of the specific server,
receive the RTMP data,
converts it to M3 U8,
MPD,
multiple resolutions like butter,
and it just works,
it's more of a suggestion on where to move,
compared to,
you know,
debugging your command,
so yeah,
I mean,
this should just,
should take you less than half an hour to set up,
should just work.
Right,
any other questions,
we have the assignment on X,
## [72:30]
let's see,
oh, you created a browser extension only,
oh yeah,
you did,
that's really good,
shout out to Neil Contractor,
this is not your real name,
is it?
looks pretty good man,
I like what you've done,
but does it do,
yeah,
it doesn't,
I mean,
sorry,
let me show you my screen,
this actually did the,
the,
you know,
whatever,
wallet with the extension,
but it doesn't,
does it pop up on dApps,
it doesn't,
otherwise you would have showed,
that's the difficult part here,
otherwise just any website that's,
## [73:00]
you know,
stored as an extension,
that's not the point of making an extension,
the point is,
that any website should be able to,
you know,
if I go to,
if I have your wallet installed,
and I go to tensor.trade,
and I click on connect wallet,
your wallet should appear automatically over there,
for example,
if I go over here and click on connect wallet,
notice it shows me phantom,
soulfare backpack,
and the third one,
because I have soulfare,
phantom,
and backpack over here,
I'm also logged into tip link,
which is why it shows it here,
yours should automatically appear here,
which I'm assuming does not happen right now,
so you know,
you need to add that logic,
basically you know,
become wallet adapter friendly,
which I don't think you've done,
else you would have shown it in the video,
that's a difficult bit,
otherwise you know,
it's just a website,
that you can create an extension,
but there's no extension,
but I'm surprised we were able to get through this class,
## [73:30]
without any internet issues,
if you did see internet issues,
there's a local recording,
posted by tomorrow at max,
and there'll be a lot of assignments this week,
so you know,
expect a hundred,
at least fifty questions,
one after the other that you should try to solve,
and you know,
paste it inside you to get the solution,
or if you want,
you know,
Plast can do the same,
give you the solutions,
but generally try to solve them yourself,
and you know,
if you've not done coding before,
and not done judging before,
probably makes sense,
to spend a lot of time doing it,
like doing these problems by hand,
alright,
I call it here,
contest is coming in fifteen days guys,
it'll probably be syntax heavy,
maybe someone slightly DSC heavy,
we'll see what happens,
but yeah,
I'll see you guys then,
during the contest as well,
but mostly I'll see you on Sunday,
in the Web 3 class,
have a good night folks,
bye bye.
