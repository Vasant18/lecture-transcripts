# Node.js, Bun and JS runtimes | [ Cohort 3 ]

## [00:00]
It's not mentioned in the launch video, I'm pretty sure.
Alrighty, because, you know, it's a deal that happened.
I can't just, I don't have intellectual property access
over their content.
It's only for one cohort that was done.
I can ask them if they would be open to doing it
for another one, but most of it can be very expensive
because if they, you know, if you go to buy a place
and then you say, and then you come back after two days
and they know you really want it, you get priced really bad.
So that's my guess.
That said, you know, I don't know if you want to do this,
but you know, what else can you do?
Maybe you can buy, you know, the cohort directly
from Hanun or something.
That's why you do it.
or buy a quote, a quote that's been priced down.
## [00:30]
That's the easiest way for you to know, probably get it.
But unfortunately, I cannot add it, I'll get it.
Even though we didn't do too much due diligence
slash paperwork on it, I'm pretty sure I can't, you know,
just add it to quote three or without buy.
A lot of Notion docs here.
Someone did yesterday's assignment with a token launchpad
and tweeted about it.
I will retweet, but we'll look at it in a while.
I mean, I can see it and it looks good.
What else?
So late, I was late like five minutes.
But yeah, I do, it was late today.
All right, we will start in a minute.
Let me see if there's any question
that I can help answer.
Let me also share my screen.
## [01:00]
So I can, you know, you guys can have some context
of what is being done today.
This is what we're learning today.
For mediocre-ish slash advanced people,
I will just skip the last slide
and start to do the assignments.
For beginner folks, you know,
we'll go slowly from the top and try to reach the assignments.
This one we'll try to solve in the class,
even though there's a small bug here,
which even I don't know, you know,
and I've mentioned and asked you guys to fix it.
If this code was written in TypeScript,
this would have been easier to fix.
This code is written in JavaScript,
which is why, you know,
it'll be slightly hard for you to debug.
What exactly is the issue here?
That's the first assignment.
And there's another assignment
that we'll sort of be picking up tomorrow
## [01:30]
when we get into HTTP servers.
So this will create a decent foundation for tomorrow
when we reach HTTP.
Before that, let's get a little comfortable
with node, npm, package.jsons, package logs, versions,
external dependencies.
If I'm being honest, it's like fairly simple stuff.
I would love to know,
how many of you already know this?
Do you already understand all the things mentioned
on the slides, yes or no?
Do you already know this?
Okay, it's not a lot.
Like 40% already know.
60% don't know, which is great.
That means, you know, this video is worth it
because in cohort two, we wouldn't even do this video.
This would be like expected, you know,
people would know package.json
and since cohort three is a little slower,
hopefully, you know,
## [02:00]
these classes are actually worth it for beginners,
considering we're going, you know,
so slow and so low level.
These are, you know,
eventually things that people Google as well,
that was the expectation, I guess, in cohort one and two.
But today, we'll dive a little bit deeper
and try to understand these fundamental concepts
that you should know
before you start to write Node.js programs.
TKG, let's get right into it.
Take things off with what is Node.js.
Believe it or not,
Node.js is a new technology.
JavaScript is a very old technology,
but Node.js is a new one.
What is the difference between JavaScript
and Node.js?
There is a very big difference.
Here is a timeline of events.
Could be a little wrong.
I don't, you know, read through the history
of JavaScript from time to time.
But I think the timeline looks something like this.
## [02:30]
Somewhere in 19,
again, don't quote me on this.
Make sure this timeline is right.
7, 8, closer to when I was born.
Netscape Navigator,
which some of you might not have used,
but I did back in the day.
It was one of the first browsers,
even before Chrome that existed.
If you've ever gone to a cyber cafe,
if you're that old,
where you did not have Wi-Fi back home,
you had to go to a cyber cafe.
This is the browser that you might use
to access whatever you are in a cyber cafe.
Generally, teens who are, you know,
12 going out of their home to a cyber cafe,
access fairly simple things on a cyber cafe.
But usually, you know,
after, if you're born after a point,
you probably don't haven't heard of this,
but this was one of the very first browsers
## [03:00]
that came into existence.
When it came into existence,
came the concept of JavaScript,
HTML, CSS and JS,
were introduced as browser libraries.
HTML and CSS still are browser libraries,
by which I mean,
they only make sense to be written inside a website.
You only write this,
if you want to create a website
and send it to your users.
JavaScript on the other hand,
people realized,
even though this was meant to be run inside the browser,
all three of these were meant to be run inside the browser,
JavaScript is a little special.
JavaScript is a scripting language.
What do I mean by scripting language?
I mean, it can do some real world logic
## [03:30]
on various things on your website.
If I click on this,
if I click over here and you know,
my mouse pointer gets left on the other point,
whatever I do when I'm clicking on things here,
is handled by JavaScript.
JavaScript can do more than what HTML and CSS can do.
So people realize, slash said,
it is great that JavaScript can run inside the browser,
but it would be nice if JavaScript can run on the backend also.
I repeat, JavaScript can run on a website,
but it would be nice if it can run on a server as well,
which basically means, you know,
it would be nice if it is closer to a language like Java or Python.
People said,
## [04:00]
even though JavaScript was meant to run inside the browser,
we would like to run it in the backend.
What does in the backend mean?
Basically outside the browser.
In my, let's say, terminal like this,
I can run node index.js.
People said,
for the longest time you couldn't do this.
There was no Node CLI, there was no Node.js.
You could run Python, you could run Java C,
you could run Cargo or Rust.
You could run Go.
Go game much later, but you get the idea.
Node is something you couldn't run on the backend
because JavaScript was never meant to be a backend language,
which Node.js solved.
Somewhere in 2012 or 2013,
I think again, don't quote me,
Node.js was introduced.
Node.js is an open source JavaScript runtime
## [04:30]
that allows you to execute JavaScript code on the server side.
It was built on top of Chrome's V8 JavaScript engine.
Node.js is a JS runtime.
What does a JS runtime mean?
A runtime is the environment where JavaScript code is executed.
It could be in the browser,
which was the original use case of JavaScript,
on a server, just like I showed you.
A server basically means my machine.
If I can run it here in my terminal,
then you can say that JavaScript can run on the backend.
JavaScript can run on a server.
And on a small watch, if you might, if you want,
let's say the small watch, you know,
only has very basic operating system,
does not have an operating system like Linux or Windows.
## [05:00]
A runtime or a JavaScript runtime might let you run JavaScript
in a watch.
Most popular JavaScript runtimes,
either let you run it in the browser,
or let you run it on the terminal.
Node.js is one of many JavaScript runtimes.
I repeat, there are many places
where you can run the same JavaScript code.
If I write this code over here, function sum,
which takes two arguments A and B,
and returns the sum of these arguments.
This code, I can run inside my browser.
We have done this a few times now.
Let me copy this code.
Let me right click over here.
Let me click on inspect.
## [05:30]
If I go to the console and paste this code,
this code was run where?
It was run in my browser.
If I call sum of 1,2,
it gives me an output three.
Again, this code ran inside my browser.
Can I run the same code on my node machine as well?
Yes, I can.
If I open my terminal over here,
which all the Linux folks already can.
If you have gone through the bash video,
hopefully the Windows people already can as well.
But if you are a Windows person,
you know, today's class,
and you haven't installed Node.js yet,
today's class will be a little, you know,
fast for you,
because the bash video that we already have in week two,
I think, is a prerequisite for today's video, right?
## [06:00]
The way to do that in a Mac machine is, you know,
I can create a new index.js file.
Let me create a, let's say index2.js file here.
Let me paste some contents inside,
and let me run node index 2.js.
It does nothing right now,
because index 2.js simply defines a function,
does not call the function.
If I open index 2.js again,
and call sum of two comma three,
const answer equal to this,
and then I log answer.
This JavaScript code, I can run on my machine as well.
Why is that?
Because I have Node.js installed on my machine.
## [06:30]
If I run this, it logs five.
Might be a little fast for a few people,
which is why you can also open this index.js file
here in Visual Studio code.
If I go over here and search for index.js or index 2.js,
and open it in Visual Studio code,
you can see this index 2.js file looks like this.
If I open the terminal and run node index 2.js,
it logs five.
If I change the code to something else,
and save the file and run it,
JavaScript is running on my server.
Why?
Because my Mac machine has Node.js installed.
It will not run for you.
If you don't have Node.js installed,
how can I install Node.js?
Go to the video, the bash video that's posted on week two.
## [07:00]
There's also a video to install Node.js locally.
All right?
What have we learned?
Node.js can run in various places.
Depending on where you are running it,
you are using different runtimes.
Node.js is to run it on the back end.
Browsers provide you a similar functionality.
Every browser has an engine specifically.
The engine in Chrome is called V8.
The engine in Mozilla is called Spider Monkey.
The engine in Safari is called JavaScript code.
Every browser will either use the V8 engine.
For example, you know,
if you've ever used Edge or Brave,
they are just folk of Chrome,
which is why, you know,
both of them most probably use V8.
But, you know,
Mozilla initially was competing very well with Google Chrome.
So, they have their own JavaScript engine called Spider Monkey.
## [07:30]
Which means, you know,
when you're writing some JavaScript code in Mozilla, in Firefox,
a different engine is running it.
That engine is written in Rust, let's say.
When you're interpreting some JavaScript code in this browser,
in Google Chrome,
then the V8 engine is running it.
V8, which again is open source, you can look at it.
Even Google Chrome itself is open source.
This actually interprets your JavaScript code.
This has the actual functionality to compile every line of JavaScript code
and actually, you know, interpret what it's supposed to do.
Node.js people were really smart.
They said .
They pulled the V8 engine out and brought it to the backend.
Of course, they added some extra functionalities on top of it,
which is this white space over here.
## [08:00]
Google Chrome, if you look at Google Chrome's code ever,
V8 is a small part of it.
The maintainers at Node.js,
they thought, we should run Node.js on the backend.
We should run JavaScript on the backend.
They pulled this out, added some more, you know, code on top.
And that is exactly what the Node.js runtime is.
This is how you install Node.js locally on your Mac machine, on your Linux,
on your Windows machine.
We have a video on it.
You should go through it.
If you're on Windows, you should download Git Bash generally.
Just Google download Git Bash.
If you download a terminal-like thing for you,
it'll make your life much easier if you're running Node.js locally.
Do we understand the Node.js runtime?
How is it different from the browser runtime?
Why was Node.js introduced?
Node.js was introduced because it's just very nice to have JavaScript running
## [08:30]
both on the frontend and the backend.
If I have some code that I have to write,
and if I have to create a full stack application,
then it would be nice if I can run, you know,
if I can write code using similar syntax.
My developer doesn't need to have Java knowledge separately
for the backend and JavaScript knowledge for the frontend.
My developer can understand the syntax of a single language,
and they can write both frontend code and backend code.
What is frontend code and backend code?
All HTML, CSS, JavaScript code we've written until now is the frontend code.
All Node.js code that we're going to write from now is going to be this backend code right here.
The backend code has some extra access.
## [09:00]
For example, if you remember, we have used the file system library until now.
Backend code can actually access the files on your system.
If you remember, we have written some code using FS,
which is able to access the files on the same system.
Do you think JavaScript on the frontend can do that?
Can I, inside my browser, run fs.read file?
I cannot. It says FS is not defined.
Why? You cannot give file system access inside the browser.
Can anyone tell me why?
The beginners probably can, the advanced people already know this.
Why can you, why does the FS library not exist on the frontend?
## [09:30]
Why does JavaScript security, security, security, great answer.
Hacks. If JavaScript could, I'm pasting the slides in the chat.
If JavaScript in the browser could have access to a file system library,
then if I go to google.com, the developers of Google could read a file on my machine, right?
Your browser should not have any access to your file system.
Else, any website that you open over here will start to access your file system code,
which is why there are some set of libraries or, you know, functionalities that exist inside the browser.
For example, the document object.
If I go over here, we've read about this document object now.
## [10:00]
We understood DOM last week.
This document object makes sense in the browser.
It does not make sense on Node.js.
Node.js make a document.
There is no, when I, if I'm writing this code, it is running on my backend machine, right?
It is running on my server.
It is running on my Mac machine.
It has no UI associated with it.
So there is no point of a document variable over here.
So Google Chrome has some extra things on top of the V8 engine.
Node.js has some extra things on top of the V8 engine.
The V8 engine is the core engine, which interprets your JavaScript.
Every browser has its own, but you know, slowly V8 is the only popular one.
So V8 was the, was the only popular one.
Now we have another one called Bun, which is gaining a lot of popularity.
## [10:30]
Let me take you through this slide as well, and then we'll do a poll.
Node.js is this thing on the left, which is a JavaScript runtime that uses the V8 engine.
Bun is the, you know, finally one new JavaScript runtime on the backend that is competing with
Node.js.
What do I mean when I say competing?
It's completely separate products.
Bun is not based on top of Node.js.
Bun isn't a fork of Node.js.
Bun is writing the JavaScript runtime from scratch in this language called Zig, if you've heard of it.
## [11:00]
It's like a very low level language, similar to Rust.
And the folks at Bun are creating a new JavaScript runtime.
They're trying to replace you from running Node index 2.js to something like Bun index 2.js.
They're saying, yeah, Node.js is very slow, which it is for a thousand reasons.
We are going to create a better version of Node.js.
That is going to be Bun.
There's a high probability eventually, you know.
A lot of code bases, it's already happening, but a lot of code bases move over to Bun.
That doesn't change anything for you as the developer.
You write the same code only.
You write code that looks like this.
Rather than it being interpreted by the V8 engine, it will start to get interpreted by Bun.
And which, you know, automatically out of the box will give you a lot of benefits.
## [11:30]
For example, speed being 1.
Okay, Bun is significantly faster than Node.js for a thousand reasons.
Let's see how many of us understand.
In case you want to install Bun locally, you know, this is the way to do it.
Most projects specifically, you know, most good projects depend on Next.js or use Next.js,
which doesn't work very well with Bun right now.
So I wouldn't say everyone is using Bun, maybe.
Not a lot of people are using Bun, but there's a high probability that all Node.js code bases move over to Bun to, you know,
get all the benefits of Bun, but this is still in development, it's fairly new.
So it might not happen immediately, but eventually you might see, you know, Bun become the popular choice of a backend runtime.
It might not also.
## [12:00]
There was another one called Dino, if you've heard of it, that came into the picture.
You know, tied it fairly quickly, so you don't know.
But hopefully you understand.
Anyone can create a JavaScript runtime.
It's not like Node.js is something special.
Node.js is not JavaScript.
JavaScript is something else.
More specifically, I'm not going to go too deep into this, but ECMAScript is something else.
ECMAScript is the JavaScript, what's called standard.
Don't worry if you do not understand this, but you know, these guys implement ECMAScript.
This implements ECMAScript.
A browser that you see, you know, be it Google Chrome slash, you know, Safari, all implement this ECMAScript standard,
which basically means you have a good smart look back.
And there are some smart people sitting over here that say,
## [12:30]
that console.log whenever it is written.
And you know, some hide there is written over here.
That should print hide there on the screen.
And then all of these developers implement this.
In the future, you know, the guys at ECMAScript might say, yeah, we are adding a new functionality.
This functionality is, you know, whatever, a new data type.
We have, I don't know, like structs now.
Right now we have objects in JavaScript.
We have arrays.
If these guys want, they can introduce a new concept.
And then everyone over here needs to implement that concept.
For example, someone recently tweeted, I did not, but if you guys remember promises,
these were also introduced in 2015.
If you remember in a class, I said until my second year, I did not know promises existed.
And the reason was until my second year promises weren't even introduced.
## [13:00]
They were introduced when I was in my second year.
So in 2015, these guys introduced promises and then the browser would like to add this functionality.
Here, here and here.
These guys added it to the V8 engine.
These guys will, of course, add it to, you know, the one runtime.
Google Chrome added it to the V8 engine.
Safari folks added it to JavaScript code.
So on and so forth.
This is why people say, don't use Internet Explorer.
Because no one is maintaining the JavaScript engine over there.
This is why you will see a lot of these, for example, promises, not promises, but like more and more newer ECMAScript standards are not implemented by Internet Explorer.
So whenever you go to, you know, search for any function, for example, it's a set timeout, it might say that this is not compatible with Internet Explorer 9 or 11.
## [13:30]
Because Internet Explorer never added this functionality.
For those of you who don't know, Internet Explorer was a very old browser by Microsoft.
I don't think it's maintained anymore.
Microsoft move over to Edge.
All right.
A lot of high level talk.
We'll be getting to the code very soon.
But do you understand JavaScript runtime?
Some interview questions.
Why is JavaScript runtime different from, you know, browser runtime and Node.js runs on the backend.
Some JavaScript runs on the frontend.
Great.
Sort of understand it.
88%.
We will proceed.
But I will take doubts at the end.
A lot of this is very high level abstract.
We are here professors teaching in school and, you know, we don't understand anything.
## [14:00]
Let's write some code.
When you write some code, when you see it running locally, you might get a little more confidence.
Let's understand how can you start a Node.js project locally now.
Not on Replit.
Forget Replit exists from now on.
We are going to write all of our code on our own machine.
So let's kick things off by initializing a Node.js project.
If you are ever initializing a Java project, a Python project, you know, steps remain very similar.
All of these require you to run some commands first before you can start to write the code.
The thing to do in case of Node.js is this command right here, npm init -y.
For a few of you, this will work.
For the people who have not installed Node.js, this will not work.
So for the people who have not installed Node.js, you can still go to Replit.
## [14:30]
Let me take you through the steps once.
Go to Repl.it.
Click on Create Repl and select Node.js over here.
And whatever code we are writing, you can write over here.
But I would urge you by the end of, you know, before the next class, have Node.js installed on your machine.
And trust me, no one can help you here.
You can ping a T and they will probably oblige.
But this is something you need to debug yourself locally and figure out.
By the end of it, your terminal should have Node as a command.
When you run Node, it should say something like this.
Welcome to Node.js, this thing.
When you exit out, it should exit.
Locally, when you run npm, it should give you content that looks like this.
## [15:00]
If it says npm does not exist, it means you haven't installed Node.js correctly.
So make sure you're installing Node.js correctly on your machine.
How can you do it?
Google it.
There are various ways to do it.
Alright.
Let's start Node.js project locally.
Initialize empty Node.js project by doing this.
Hopefully, some of you have gone through the bash class.
So, you know, don't blindly run this in the root folder of your terminal.
If I run this over here, if I run npm net dash y over here,
it will initialize a Node.js project in my root folder.
In this root folder of mine, which has so many things.
I don't want that.
I want a fresh folder.
I want to create a new folder.
## [15:30]
Harkirath class Node.js.
Inside this, I want to initialize my Node.js project.
So make sure you are first creating a new folder.
For example, Harkirath class Node.
Make sure you are going into that folder in your terminal.
Harkirath, how can I go into a folder?
By running this command, right?
CD, Harkirath class Node.
We discussed this in the bash video.
If you did not go through the bash video, this will be a little hard.
And lastly, the command to run is npm init dash y.
When you run this command, you should see contents like this.
If you don't see contents like this.
If you see npm does not exist or something like that.
Don't worry for the class.
Please go to replet.
## [16:00]
Create a new Node.js file or Node.js Apple.
And you will see similar contents here.
Whatever other people see on their local machine, you will see over here.
So don't worry if you are not able to run it locally just now.
For the people who are able to run it, please open this in Visual Studio Code.
For some people, you can run the command code space dot and that should automatically open it.
For other people like me who don't have this setup.
You will have to go to Visual Studio Code.
File.
Open.
Paste.
You know the specific folder which in my case is Harkirath class Node.
And open it.
Create a fresh index.js file over here.
## [16:30]
That is one extra thing you have to do.
What did I do?
There is already this package.json file that exists over here.
I added an index.js file right next to it.
For the people who are on replet, you will see something similar.
You will see package.json over here.
Index.js over here.
So you are at the same state as other people.
Don't worry if this doesn't work for you locally just yet.
We are done with step one over here.
Take a minute to do it yourself.
Or maybe like 30 seconds are good enough I think.
To recap the steps are.
Create a fresh folder on your machine.
You can do it from the terminal if you want.
Or you can go completely raw and do it like this.
Open a folder.
Right click.
## [17:00]
New folder.
Class.
Open class or whatever this folder is.
And inside this run npm init-y.
How do you do this?
Go to your terminal.
npm init-y.
That is how you initialize an empty node.js project.
And this does nothing.
Other than.
Creating this empty file over here.
So not empty file.
Slightly prefilled file.
This file was created.
When I ran npm init-y.
If you don't want to run this command.
You can initialize this file yourself.
So that command that you saw does nothing.
Other than creating this file for you.
This is an important file in case of node.js.
## [17:30]
Again, every language has these files.
In case of rust.
It's called a cargo.toml file.
In case of rust.
It is called a cargo.toml file.
In case of python.
I am not sure on this.
It has a requirement for txt.
Which probably has some things from here.
But you get the idea.
Every.
Java also has it.
Which I am completely forgetting the name.
Who will tell me here.
This is from 5 years ago.
Java also has such a file.
What is the name of that file?
That has all your dependencies.
Maven.
.xml.
Maven.xml.
Maven.xml.
So all languages have.
You know.
This file which.
Is a special init file.
What do I mean by init file?
I mean.
In it is not right.
## [18:00]
It's like a config file.
A configuration file.
If you look at the fields over here.
What does it say?
It says here.
The name of this project is.
Harkirath class node.
We will see later that this name comes.
You can name this whatever you want.
You know.
Let's say.
To do app backend.
Or something else.
Version.
This will become important.
This will come when we reach.
The external packages section.
For now feel free to ignore.
Or.
You can think of it like.
When you are writing your code.
For example.
One of AI here.
When you written some basic.
Version one of your code.
You will set this to 1.0.0.
Then let's say.
You added another function here.
Called.
## [18:30]
Multiply.
Then you can.
Rename this to 1.0.1.
Let's say.
Then.
You made some more changes.
Rename it to 1.0.2.
So on and so forth.
Harkirath.
Why 1.0.2.
What is this first section?
What is this second section?
What is this third section?
We will come to.
By the end of the class.
There is a slide that explains this.
But you know.
There is a reason.
We don't go version one.
Version two.
Main represents what is your.
Main file.
Which in our case is index.js.
This will also come in later.
All three of these will come.
When we understand about.
External dependencies.
If you are writing a simple application locally.
## [19:00]
For you it does not matter at all.
What you give.
What name you give.
What version you give.
When you are deploying this.
To npm.
I repeat.
When you are deploying this.
To the npm registry.
Which don't worry.
If you don't understand.
What this is.
But when you do this.
We later understand.
What the npm registry is.
And you know.
What are external packages.
When we understand that.
We'll understand the use case.
Of these three things.
For your local application.
It doesn't matter.
How many times.
We have written code locally.
We did not introduce this file.
Now we are introducing this file.
Because.
This is not a simple.
Index.js code.
## [19:30]
That we are writing.
We are writing a whole package.
And hence.
The name.
Package.json.
This script section.
Is important.
If I open a few.
Open source code bases.
Now you will see.
This is the most populated.
Section.
Let me quickly show you.
You know.
A random repository.
If I.
Can find it.
If you go to.
Code.json.
Amongst the many files that exist.
And I know this is super overwhelming.
But you know.
Notice.
The script section.
Has.
So many scripts.
So this is an important section.
This script section.
Represents.
As the name suggests.
It lets you add.
## [20:00]
A bunch of.
Scripts.
What does a script mean.
It basically means.
Whatever you put over here.
Let's say I put.
You know.
Start over here.
And I say.
Okay.
Whenever the start script runs.
Run node index.js.
I repeat.
I say.
I have a start script now.
And whenever the user.
Runs the start script.
This thing should run.
What happens is.
If I save this file.
A lot of people will miss this.
How do you know you haven't saved the file.
You will see a red goal.
White.
No circle over here.
So make sure you're saving the file.
I saved the file.
Now if I run.
NPM run start.
I repeat.
## [20:30]
If I'm in the right folder.
Okay.
For the people who don't know how to open the terminal.
Click on terminal.
Click on new terminal over here.
And then.
If I want to run this.
JavaScript file.
Which.
Right now does nothing.
Let me do a console.log.
Sum of 1,2.
If I want to run this file.
I can run.
Node index.js.
Or.
I can run.
NPM run.
Start.
It also outputs the same thing.
Look at the logs.
It says.
When you are starting this.
I am going to run.
Node index.js.
You can add multiple scripts.
Let me add a start to script.
Which also does the same thing.
Let's say.
Index.js.
## [21:00]
Now if I run.
NPM run start2.
What do you think happens?
Same thing happens.
Right?
Because start2 also.
Points to the same code.
What if I do.
NPM run start3.
It says.
Missing script start3.
What if I add a start3 script.
Now it runs.
So hopefully we understand.
What this script section does.
You can name this anything.
If you want.
You can do a.
NPM run.
Kirath now.
But you know.
Of course.
You should give it.
More understandable names.
Dev script.
Build script.
Start script.
Test script.
A bunch of other scripts.
You know.
## [21:30]
You should give them descriptive names.
And nothing random.
But it's not necessary.
You can write whatever you want.
Cool.
Alright.
Keywords.
Author.
License.
Description.
These four are just metadata.
These also you don't worry about.
Unless you are deploying your package.
To the NPM registry.
I keep saying this.
Deploying.
An external package.
To the NPM registry.
We will come to what this is.
But yes.
All four of these.
And all three of these.
Become more important.
You know.
This section is the most important one.
And another section called.
The dependency section.
Which you will be getting to very soon.
I repeat.
What are the two sections that are important?
## [22:00]
This script section right here.
The dependency section.
That we will eventually understand.
Cool.
Anything else in this slide?
No.
Nothing else to discuss.
To recap.
What?
When you run.
NPM init - y.
It initializes a package.json file for you.
It has a bunch of fields here.
The name field is the name of your website.
It doesn't matter.
Name it whatever you want.
Version is.
As you incrementally make your code better and better.
You should increase this version.
When should you increase this?
When should you increase this?
And when should you increase this?
We will come to eventually.
Main.
What is the main starter file of your code?
Scripts.
All the developer specified scripts.
The developer changes these to you know.
Add something.
## [22:30]
Whatever they want.
For example in our case.
Start script over here.
And a bunch of extra metadata keywords.
Cool.
Done with starting a Node.js project.
Let's get into NPM and what it does.
Before that.
I would assume this was fairly simple.
But let me do a quick poll.
Are we good to go guys?
Shall we get to the NPM registry?
The NPM CLI that we have locally.
And how to use it?
Great.
92% understand.
I think that's a decent enough number for us to move forward.
Again I'm available at the end for notes.
The full form of NPM is the Node Package Manager.
The name itself says Package Manager.
It is managing some packages of Node.
What are packages?
## [23:00]
Do you remember I kept on seeing external dependencies?
That is what a package over here means.
It is a Package Manager for JavaScript.
Golang has a Package Manager.
Rust has a Package Manager.
Every language that you see.
Usually has this.
Even Java has a Package Manager.
I'm forgetting what I've used it.
It lets you get external dependencies in your code base.
What are external dependencies you will get to?
Like in reading to this.
It is a Package Manager for JavaScript.
Primarily used for managing libraries and dependencies in the Node.js project.
It is primarily used for managing libraries and dependencies.
When we say libraries.
When we say dependencies.
When I say external packages.
All three mean the same thing.
## [23:30]
NPM Node Package Manager.
Even you know.
The P over here.
Package.
Think of all four of these as the same thing.
A package.
A library.
A dependency.
Or external.
Whatever I said.
External package only I said.
NPM allows developers to easily install.
Update.
And manage these packages.
Node Package Manager.
What is a Node Package Manager supposed to do?
It is supposed to manage packages.
Manage reusable code.
Manage external dependencies.
Let's see.
What do you use NPM for?
What do you use it for this?
Even though the name itself says Node Package Manager.
It is used for more than just package management.
## [24:00]
In this specific line of code.
NPM init.
Or NPM init -y.
We don't do any package management.
But NPM lets you do this as well.
Even though the name is Node Package Manager.
It lets you do other things.
It can be a Node Manager as well.
It lets you manage your code base.
It is not necessarily only for package management.
This is the section that actually you know.
This is what I mean when I say external packages slash package management.
But you can also let you initialize.
You can also run scripts like this like we have been running.
So NPM lets you do multiple things.
The one that we are focusing on here is this one.
NPM installed chalk.
What is chalk?
Chalk is the very first external library that we are introducing.
## [24:30]
We kept on saying packages, libraries, dependencies.
This is a dependency I am introducing to my project.
What is a dependency?
It is some reusable code that some other smart developer has written.
I am bringing it to my code base.
I repeat.
There is some smart person out in the world that wrote this chalk library.
And I want to use this chalk library in my, you know, Node.js code base.
So I want to, you know, do something like this.
Conch chalk equal to require chalk.
I cannot do that in my node.js code unless I install this dependency.
Unless I bring this code locally to my machine.
## [25:00]
That is what this NPM install chalk command does.
Let's try to run it locally.
Notice the folder structure before I run it.
There is an index.js file.
There is a package.json file.
Nothing, you know, more complicated over here.
But when I run NPM install chalk.
Which for the, you know, people on replet, you can run it over here.
Go to console.
Oh, sorry.
Go to shell.
And click on NPM.
You know, the same thing.
NPM install chalk.
People on replet will run it here.
Locally I will run it here.
What does it say?
Added one package.
It added an external package to my code base.
If you notice here, there is a new folder called node modules created.
## [25:30]
Which has a library called, or a folder called chalk.
Which has, you know, its source code, its index.js file, so on and so forth.
Chalk itself has its own package.json.
I repeat.
I have my own package.json.
Ignore this package.loc.json file that came.
Ignore this for now.
We'll come later on to what this is.
We had package.json index.js.
I ran this command.
And here comes the chalk library locally to my machine.
Now I can use this chalk library in my code base.
I can write const chalk equal to require chalk.
And let me just log this chalk variable for now.
## [26:00]
Nothing too fancy.
Again, make sure you're saving your file.
Make sure that you don't see a square, you know.
Circle over here.
NPM run start.
We cannot use require.
Let's see.
This is going to be a little bit of a headache.
Wait, why can I not use require here?
It requires.
Node index.js.
Instead of this thing, this thing too.
We cannot use import.
I also don't want to use import here.
Let's see.
Chalk.
## [26:30]
NPM.
Registry.
Now I'm doing some debugging in front of you.
I'm looking at the, you know, page of this chalk library.
Whenever you install any external library, you can see it somewhere on,
not GitHub in this case.
In this case, the NPM registry.
I just came to this NPM registry.
What is the NPM registry here?
A place where people register their external packages.
If you create your own external package in the future,
you can also deploy it over here.
The chalk library.
This is what their, you know, page looks like.
Slash.
Let's see.
How can you add it to.
## [27:00]
JavaScript.
I want to avoid introducing ES6 to the class right now.
Yep.
Okay.
What can we do here?
Also, why does this not work to begin with?
We'll take a small break.
One minute break.
Before we proceed.
So you can do a few things here.
One thing you can do is you can make this an index.mjs file.
And run index.mjs with.
What is it called?
What is it called?
Mjs.
Experimental modules.
It's probably the easiest way to start this locally right now.
## [27:30]
Mjs.
Experimental modules.
That doesn't work either.
Experimental modules
It's probably the easiest way to start this locally right now
MJS experimental modules
That doesn't work either
Oh sorry, with an import
So let's go here
Copy this
Oh sorry, wrong file
Alright, do one thing for me
## [28:00]
For a while, slowly we'll understand and debug what this issue was
This specific library works on a slightly more
Modern syntax of JavaScript
Now you can make JavaScript work
With this modern syntax as well
By making some changes to package.json here
We are not doing that, we are taking a slightly different approach
For this library, there will be other libraries that we introduce eventually
Where you don't have to do this
But for now, for using this chalk library right here
Rather than creating an index.js file
Create an index.mjs file
I repeat, create an index.mjs file
And over here, rather than requiring chalk
## [28:30]
Like this
Rather than using this syntax for requiring chalk
Use a different syntax
This more modern import syntax
That was introduced in a
If you remember I said initially
JavaScript starts
Keeps on becoming
Better and better over the years
As years go by
Promises were introduced
And similarly as years went by
This slightly more modern syntax was introduced
And to be able to run this locally
Without touching the package.json at all
What you can do is
Rather than having an index.js file
Have an index.mjs file
Where the only thing that's different is this import
All the rest of the code can still be the same
## [29:00]
So if I look at the rest of the code
Let me copy this rest of the code
And paste it over here
What does it do?
It's similar to console.log
This library that you see over here
Chalk
It just lets you log things
In a slightly more pretty fashion
Which is exactly what is happening over here
If I run this
You will see hello world gets printed
In the blue color
This is an error message gets printed
In the red color
And is bold over here
The third one gets printed
In the green color
And has underline
That is what you see over here
The only difference is
The only new thing is
Rather than doing
Const fs equal to require fs
What have we done?
We have used this other syntax over here
Which you know
## [29:30]
If you're using TypeScript
You don't have to do any of this
You know
Dash dash experimental modules
Or mjs logic
But over here we will have to do it
Unless we you know
Make some changes to package.json
Cool
So what have we done?
Number one
I installed an external package
Onto my machine
I ran the command
NPM install chalk
Which brought an external package
To my machine
Where can I read more about
This external package here?
I can read more about
This external package
Over here
On npmjs.com
Slash
Package
Slash chalk
These guys have written
You know
Some helper
Whatever
Syntax for you
You import chalk like this
## [30:00]
And if you print this
It will probably print
Hello in the blue color
World normally
And you know
Exclamation in the red color
So you can look at
The documentation of this library
And you know
How you can use this locally
Most of the important functions
Will be listed over here
If they are not
Then you know
There are other ways
To figure out
What this library does
Specifically
You can go through
The library code base
And try to read through
All the functions
But you know
Most of the important functions
Will be given on this
Page of this library
This npm registry
Has thousands of
Probably millions of libraries
You know
Chalk is one of many
Libraries that exists over here
There is express
Which is a library
You know
Slowly be understanding about
There is
You know
## [30:30]
A bunch of these
Body parser
Escape
Escape
All of these
If you look at it
Are one of many
External dependencies
That you can bring
To your code base
All of them do something
And on their npm page
You can read
How can you
You know
Require that specific module
How can you use it over here
Cool
Do we understand
The concept of external packages
Again this is not
Just in javascript
Any language
Java
Python
Rust
Will have this concept
Of external modules
Why do you use them
So that you don't have to
Write this code
You can write this code
Yourself as well
You know
You can write the code
That actually prints
The thing in blue
Slash red
Slash underline
Or green
But it's easy for you
To just use the work
That other people have done
## [31:00]
It is easy for
You to just bring
Their code base locally
If you really look at it
This node module
Slash chalk
Slash index.js
Will have all of this code
That actually you know
prints the color in blue
Slash underlines the file
So on and so forth
So you'll find
All of the code
That actually does this over here
Chalk as a library
Itself is also open source
So if you go to you know
Their npm page
You can
See there's a link
To their github page
If you go to their github page
You can actually look at
Their code base over here
If you want
You can contribute to their code base
You get the idea
This library is open source
On github
This is them
Finally distributing it out
On npm
So people can bring
Their library locally
And use it
## [31:30]
The CLI
And its most important use case
Which is
Installing external packages locally
Let me do a quick poll
Can we proceed
To the next section
Of internal packages
Versus external packages
88%
Let me look at Q1
Anyway it's sort of a break time
Let's take a small
2 minute break
Let me look at Q1
Any specific question
That led to 88%
Which isn't great
Got error while doing
Import chalk from chalk
Are you
Running it the right way
## [32:00]
The way I'm running it locally
Which is node
Dash dash experimental modules
Index dot mjs
Are you sure the mjs file
Has your latest code
That uses the import syntax
Which mernd.org
Will be done class
Is there any figma project over here
There is one
For job board
Just go to the job board
You'll find the figma over there
The way I ran the mjs code
Is by running this specific command
Over here
Chalk isn't working for me
If it is not working for you
We go to a different module
Chalk specifically
In forces
I'm sure actually
There might be a way
## [32:30]
To run this
In before ES6
As well
Using the required syntax
As well
That is what I was trying
To find over here
But then
If it doesn't work for you
Then chalk is a
Weird library
That you might have to
Spend some time
Trying to fix locally
For javascript
It will work like this
For typescript
But specifically for javascript
I'm trying to
Basically find the same thing
That you want
How can I make it work
In an older version of javascript
Using the older syntax
Usually
All the libraries will know
If they are using
This more modern import syntax
They will somehow
Someway specify
This is how you can make it
In the older version of javascript
But these guys don't
Which is why
Some of you might be facing this
Locally
Alright
## [33:00]
Recap, recap, recap
Very quick recap
Then we will proceed
Quick recap is
Any library that you see
All around the world
Be it any language
Be it java, c, rust, golang
They will have this concept
Of external modules
If you have written
Any c++ code
You have written
You know
Whatever
Hashtag include
Stdio.h
Right
It's basically
Importing code from somewhere else
If you have used
Whatever
What is this called
Rust
You have probably used
Use
Actix web
Or something like that
Bring brought an external module
To your own code base
I don't even remember
How it's done in java
## [33:30]
But you know
Most languages have this concept
Of an external module
In case of javascript
This is how you install
This external module locally
And you know
This is how you can use
Chalk specifically
Every language
Every library will have
Its own set of syntax
Alright
Cool
Let's proceed to
Internal vs external package
Hopefully you can just guess this
What is an internal package
A package that
Node.js provides
You out of the box
For example
The fslibrary
Until now
We have used
The fslibrary a lot
We have used
Cost fs
Equal to requirefs
And we have done
fs.readfile
A.pxt
And you know
Some function over here
If you remember
Air comma data
Console.log data
We have done this many times
Hopefully you see this code
And you understand
What's happening here
But remember
Did we ever have to do
## [34:00]
Npm install fs
Did we ever do
Npm install fs
No
Why?
Because this comes
Bundled inside javascript
You don't have to
Externally install it
There are some things
That javascript
Or node.js
People thought is core
To node.js
File system access
Being one of them
So they said
It's an external library
You don't have to
Bring in an external library
We will provide you this
Package
You don't have to run
Npm install fs
Just like you had to run
Npm install
Install shock
Cool
That is what
This internal package
That is what they mean
When they say
An internal package
That is exactly what is
Mentioned in this slide over here
Which is
Node.js provides you
Some packages
## [34:30]
Out of the box
Which means
Out of the box
Is a very weird term here
In the box
In the node.js library
Some common ones include
Fs for doing some
File system manipulation
Path is another
Library that you don't
Really need for most use cases
But becomes handy sometimes
HTTP is a library
That we will come to
Soon tomorrow
Which also
Node.js provides you
Out of the box
Which basically means
It comes bundled with node.js
We have used the fs
Package many times now
Specifically this code
That you see over here
Also uses this path package
Which provides you
A bunch of functions
One of them being
It lets you join
Multiple strings together
Or multiple paths together
Here again
Underscore underscore
Dername might be
Very confusing to a few people
## [35:00]
This is a global variable
You get access to in node.js
That brings the current
Directory that you are in
For example
If I go to my
Index.js file now
Let me rename
Index.mjs
Back to index.js
And here let me run
Console.log
Underscore underscore
Dername
And if I run
Node.index.js
Notice it prints
Slash users
Slash archiotsing
Slash archiots class node
So underscore underscore
Dername
Is a variable that you
Have access to in the
Node.js runtime
That will print
Ke abhi tum conced
Rectory mein hai
Which rectory were you in
When you started this command
And similarly
If I do a const
Path equal to
Require path
## [35:30]
And then do
Console.log
Path.join
Underscore underscore
Dername
Coma let's say
Index.js
Then what does it print
It prints
Slash users
Slash archiotsing
Slash archiots class node
Slash index.js
So this path.join
As the name suggests
Let's you join
Multiple paths together
Hakirath can I not do this
Plus slash
Index.js
Yes you can do this
You know
They will both print
The same thing
But the good thing
About you know
This path library is
It lets you know
Join multiple
You know
## [36:00]
Subdirectories
Future directories
Slash projects
Slash
Index.js
You know
It resolves
All of these
It resolves the path
To the simplest form
That's the best way
If I write the same
Code over here
I can totally do this
Okay go back a folder
And then you know
Go to slash projects
And then go to
Slash index.js
But what does the
Path.join function
Let you do
It resolves this
Dot dot slash
Dot slash
If you look at the
Final print
It does not have
Dot dot slash
Dot slash
It has resolved
Where this leads to
## [36:30]
What do you mean
Where this leads to
Hakirath?
I mean
What was this
It was
Slash users
Slash
Hakirath sing
Slash
Hakirath
Class slash node
I repeat
This is what
Underscore
What does
Dot dot slash
Dot dot slash
It means
Go back a folder
Go over here
Go back a folder
Go over here
So it takes out
Both of these
Folders
Takes out the
String
Then adds
Slash index.js
Slash projects
Slash index.js
Which is why
That is what
You see over here
Now this isn't
A relevant path
But you get the idea
Okay
This library
The path library
Will convert this
String into the
Simplest form
Versus
If you are just
Doing simple
String
Contrination
You know
You keep
Contrinating
## [37:00]
String
Also you know
If you look
Over here
There is a bug
I forgot to put
A slash
I forgot to
Put a slash
Over here
But in case
Of the path
Library
It automatically
Added the
Slash
Wherever it
Was needed
This path
Isn't incorrect
This path
Is incorrect
So that is
Why you might
Want to use
This path
Library
You don't
Need it
You can
Totally
Do simple
String
And continuation
As well
Alright
Third library
We will
Understand
Tomorrow
But there
Are many
Such internal
Packages
And similarly
There are
External packages
Which you
Already saw
The chalk
Library
Which is
Written by
Some other
People
Is not
Part of
The
Node.js
Runtime
And you
Bring it
Locally
To your
Machine
By running
The command
Npm
## [37:30]
Install
Chalk
Or whatever
It might be
Cool
Let's see
If this has
Something extra
No
This has
Semantic
Versioning
Format
Next
Which
Before we
Go there
Let's
Do a
Quick
Pull
Do we
Understand
Internal
Packages
I would
Do you
It's
Straightforward
And you
You
Understand
Understood
In
It
Could be
Wrong
Let's
See
Do we
Understand
This
Let's
Get
Some
More
Slightly
Extra
Things
Chalk
I got
The
Dependency
Locally
Whenever
That
Happens
Whenever
You
Bring
## [38:00]
An
External
Dependency
Locally
That
Gets
Added
Here
To
Package
Dot
Chason
Does
This
Look
A little
Different
Now
Does
It
Have
Something
Extra
It
Has
This
Section
Right
Here
Dependencies
Whenever
You
Add
Dependency
To
Your
Code
Base
That
Dependency
Gets
Added
To
This
Dependencies
Section
Right
Here
There
Are
Various
Reasons
For
Reason
Number
One
Is
You
Can
Keep
Track
Of
All
Of
Your
Dependencies
In
A
Single
Place
Here
Chalk
Is
A
Dependency
To
This
Specific
Code
The
Biggest
Reason
For
This
Is
Node
Modules
Is
A
Very
Chonky
Folder
It
Is
A
Very
Big
Folder
There
Is
A
## [38:30]
Very
Famous
Meme
That
Looks
Like
This
Node
Modules
Earth
Meme
Let's
See
If
We
Can
Find
It
There
Go
It
Says
The
Heaviest
Object
In
The
Universe
Sun
Neutron
Star
Black
Hole
And
Node
Modules
So
The
Joke
Is
Node
Modules
Becomes
Very
Heavy
Very
Quickly
For
Example
Let
Me
Add
Another
Module
Here
NPM
Install
Express
That
We
Will
Discuss
Very
Soon
What
This
Is
Can
You
See
It
Added
64
Packages
How
Were
64
Packages
Introduced
The
Answer
Express
Also
Depends
On
## [39:00]
Also
Has
Package
Json
Which
If
You
Look
At
It
Has
Some
Contributors
Some
Description
Some
Name
But
More
Specifically
Has
Its
Own
Set
Of
Dependencies
So
This
Is
Dependency
Hell
I
Just
Installed
Express
But
Unfortunately
Express
Has
So
Many
Dependencies
So
They
Also
Got
Installed
Over
Here
This
Accepts
Might
Have
Its
Own
Set
Dependencies
Let's
See
Let
Me
Go
To
Accepts
Package
Json
And
It
Also
Has
A
Bunch
Of
Dependencies
We
Will
Come
To
What
Dependencies
And
Dev
Dependencies
Is
## [39:30]
High
Level
You
Know
The
Things
That
You
Need
While
Your
Code
Is
Running
Is
Put
Here
And
Dev
Dependencies
Is
The
Things
You
Need
Only
During
Development
What
Is
During
Development
We
Come
To
But
Think
of
These
Sections
As
Similar
These
Are
Things
That
This
Is
Very
Heavy
So
Daily
Code
Do
You
See
Node
Modules
Folder
Over
Here
No
You
Might
See
It
In
Some
Person
## [40:00]
Library
But
That
Is
Bad
You
Might
See
The
Node
Modules
Folder
Here
Itself
Whenever
Someone
Commits
Their
Node
Modules
Folder
It
Is
A
Very
Bad
Thing
Why
Because
They
Don't
Have
To
Commit
This
They
Don't
Have
To
Push
This
To
GitHub
They
Just
Have
To
Push
This
Much
This
Much
If
You
Put
Then
Whoever
Is
Using
Your
Code
Can
Simply
Run
NPM
Install
I
Repeat
If
I
Delete
This
Complete
Folder
If
I
Start
From
Clean
Slate
All
I
Have
To
Do
Is
Run
NPM
Install
And
That
Will
Automatically
Understand
Chalk
Dependencies
My
Chalk
And
Express
Present
So
It
Will
Automatically
Bring
## [40:30]
Chalk
Express
And
Everything
Else
Over
Here
So
What
Are
We
Learning
From
This
Whenever
You
Install
An
External
Dependency
NPM
Install
I
Don't
Know
What
Is
A
Good
External
Library
To
Install
Let's
See
Ethers
Whenever
NPM
Install
Ethers
It
Gets
Added
Here
It
Also
Gets
Added
To
Package
.json
In
This
Dependency
Section
Why
Is
That
Done
So
That
If
You
Ever
Get
Rid
Of
Your
Node
Modules
Folder
By
Mistake
Or
If
You
You
Have
To
Push
If
You
Want
To
Share
This
Code
With
A
Friend
You
Don't
Have
To
Give
Them
The
Heavy
Folder
Called
Node
Modules
You
Can
Simply
Give
Them
These
Three
Files
On
## [41:00]
Their
Machine
If
Let's
Say
You
Should
Not
Give
Them
Node
Modules
You
Should
Just
Give
Them
This
Just
Your
Source
Code
Is
Good
Enough
On
Their
Machine
All
They
Have
To
Do
Is
Run
NPM
Install
And
## [41:30]
They
Will
Have
The
Same
Dependencies
On
Their
Machine
Let's
See
How
Many
Of
Understand
This
Part
It's
An
Important
Thing
To
Know
We
Understand
You
Don't
Commit
Your
Known
Modules
To
GitHub
You
Only
Have
Them
Locally
And
You
Have
Them
But
Beautiful
So
The
Question
Is
What
Are
These
Versions
Are
Here
And
The
Answer
Is
Chalk
Ethers
Express
Are
All
Libraries
Which
Means
They
Keep
On
Getting
Better
And
Better
As
Time
Goes
By
When
They
Get
Better
They
Increase
Their
Version
Right
Now
I
Give
Me
5.3.0
Version
Or
Specifically
This
Tilda
Whatever
This
Sign
Is
Means
Something
Else
But
I
Saying
5.3.0
In
The
Future
These
Guys
Might
Introduce
## [42:00]
A
New
Version
Then
I
Can
Just
Update
This
Now
Give
This
Version
Now
Give
Me
This
Version
Question
Is
What
Are
These
Three
Sections
When
Does
This
Get
Increased
When
Does
This
Get
Increased
In
The
In
The
Future
You
Might
Become
A
Minor
Patch
I
Think
You
Could
Have
Guessed
Express
6
Will
Be
Introduced
Whenever
Some
New
Very
Big
Thing
Comes
To
Express
React
17
Got
Introduced
React
19
Got
Introduced
Very
Big
Announcements
Come
When
React
## [42:30]
Major
Version
Changes
Whenever
React
Changes
From
18
To
19
Whenever
There
Is
A
Very
Big
Major
Version
Change
That
Means
You
Back
To
Some
Chalk
Code
Const
## [43:00]
Whatever
Import
Chalk
From
Chalk
And
Then
Whatever
That
Code
Was
Whenever
This
Major
Version
Changes
If
It
Move
To
6
It
Might
Have
A
Breaking
Change
What
Is
Breaking
Change
Means
Here
Red
Is
No
Longer
Dark
Red
The
Red
Function
Does
Not
Exist
Only
So
If
You
Are
Bumping
Up
This
Major
Version
You
Should
Check
What
Has
Changed
In
This
Library
Have
They
Made
A
Breaking
Change
What
Is
The
Breaking
Change
How
Can
I
Migrate
From
Fifth
Version
To
The
Sixth
Version
Of
The
Chalk
Library
So
Whenever
This
## [43:30]
Version
Changes
If
You
Have
Your
Own
Library
And
You
Are
Adding
A
Breaking
Change
You
You
Are
Adding
A lot
Of
You're
## [44:00]
You can hope
The developer
Does not add
Breaking
Changes
When they're bumping up
This or this
But you never know
Depends on the
Maintainer of the library
This is hoped
Backward compatible
Change
But it might happen
The developer
Doesn't
Makes a
Breaking
Change
When they have
Changed this
Very big
Announcements
Happened
Everywhere
React 15
Has been
Introduced
Next
19
Has been
Introduced
Next
13
Has been
Introduced
But more
Than
They might
Be
Incompatible
Changes
It might
Not
Be
Backward
Compatible
There is
One more
Thing
Remember
We added
This sign
## [44:30]
Over
Here
This sign
Means
NPM
Install
Any version
That is
Compatible
With
5.3.0
But
Less
Than
6
So
Basically
Means
It might
Install
5.3.1
5.4.0
5.4.1
5.4.2
5.5.0
It will
Not
Install
This
6th
Version
Any
Compatible
Version
That they
Can
Find
Which
You
That is
Why
You
Usually
Do
This
You
Usually
Write
If
You
Run
NPM
Install
Randomly
On
## [45:00]
The reason
This
Is
Done
Is
Let's
Say
Today
I
Start
This
Project
Today
I
Start
This
Project
Today
I
Run
NPM
Install
Chalk
Today
I
Get
This
Specific
Version
Over
Here
Now
Let's
Say
Tomorrow
The
Developer
Introduce
The
New
Function
5.3.2
I
Would
Want
That
Right
It
Is
Backward
Compatible
I
Want
The
Latest
Changes
Locally
But
Tomorrow
Will
I
Go
Over
Here
And
Delete
This
And
Do
A
Reinstall
Of
Chalk
So
That
I
See
5.3.2
Over
Here
No
Since
I
Have
This
Variable
Over
Here
Whenever
I
Delete
Node
Modules
And
Whenever
I
Do
## [45:30]
An
NPM
Install
Because
I
Have
Added
This
Sign
Over
Here
If
I
Don't
Add
This
Sign
Then
It
Will
Bring
The
Exact
version
If
I
Written
5.3.2
It
Let's
Go
To
Their
Page
Let's
Look
At
Their
Versions
They
Have
5.3.0
They
Have
5.1.2
Let
Me
Add
## [46:00]
5.1.2
Here
What
Happens
When
An
NPM
Install
Now
What
Do
I
See
Here
The
Chalk
Library
Package
Has
Version
5.1.2
Because
That
Is
The
Exact
Version
That
I
Pinned
To
But
If
I
Do
This
You
Know
This
Sign
5.1.2
Then
It
Can
Be
It
Will
Not
Be
6
For
Sure
Now
Let's
See
What
Comes
Chalk
I
Should
Actually
Delete
Package
Lock
To
See
The
Actual
Results
Here
I
Will
Come
To
What
Package
## [46:30]
Lock
Is
But
You
I
Have
Deleted
It
For
Now
Ran
NPM
Install
And
Now
Let's
See
What
Version
Of
Chalk
Came
5.3.0
Came
Even
Though
What
Did
I
Say
In
Package
.json
I
Said
5.1.2
Why
Did
5.3.0
Come
Because
This
Is
The
Latest
Version
And
I
Did
Not
Say
I
Said
Anything
That
Is
In
The
5
Range
As
Long
As
Long as
It
Starts
With
5
I
Will
Take
It
And
I
Got
The
More
Latest
Version
Which
Is
5.3.0
I
Did
Not
Pin
It
If
I
Would
Have
Gotten
5.3.0
This
Leads
To
A
Problem
Let
See
If
## [47:00]
It
Used
Hopefully
It
Is
Easy
To
Understand
If
You
Have
Your
One
Library
Then
You
Should
Follow
Semantic
Versioning
And
Make
Sure
You
Don't
Have
Backward
Incompatible
Changes
All right
What
Problem
Can
Arise
When
You
Are
Doing
This
Can
You
Tell
Me
This
Whenever
You
Using
This
What
Problem
Can
Arise
If
You
Have
Multiple
Developers
On
## [47:30]
Breaking
Code
Someone
Said
It
Is
Called
A
Carrot
Thank
You
It
Is
Not
Called
A
Carrot
That's
What
I
Was
Looking
For
Multiple
Version
Conflicts
Different
Dev
Versions
Different
Developers
Different
Code
That's
Long story
Short
Different
Developers
Will
Get
Different
Code
People
Did
Not
Know
This
Slash
Realize
How
Big
Of
A
Problem
This
Can
Become
For
The
Longest
Time
Eventually
People
Realized
And
This
Lock
Was
Introduced
As
You
Saw
As
I
Running
NPM
Install
This
Lock
File
Gets
Generated
Automatically
## [48:00]
What
Is
The
Goal
Of
This
Lock
File
It
Pins
A
Version
Over
Here
What
Does
Version
Pinning
Mean
It
Means
You
Asked
For
Anything
Greater
Than
5.1.2
I
Have
Pinned
It
To
5.3.0
Now
Everyone
Every
Developer
Who
Is
Running
NPM
Install
Locally
Let's
Say
Share
This
Lock
Here
We
Are
Locking
Various
Versions
You
Were
Super
Ambiguous
## [48:30]
When
You
Added
The
Carat
Over
Here
You
Were
Super
Ambiguous
Package
Lock
Removes
The
Ambiguity
So
That
Number
One
Locally
If
You
Run
NPM
Install
Both
Of
You
Get
The
Same
Version
Of
The
Chalk
Library
You
Get
5.3.0
The
Other
Person
Gets
5.2.0
Because
We
Been
Very
Ambiguous
Here
2.4
Now
Eventually
This
Might
Change
But
For
Now
We
Have
Locked
Ourselves
To
5.3.0
The
## [49:00]
Bigger
Reason
This
Is
Better
Is
Because
You
Might
Have
10
Developers
On
The
Team
And
Everyone
Is
Like
Code
Is
Working
For
Us
And
Then
You
Deploy
This
On
The
Server
You
Deploy
This
To
Production
And
Over
There
A
Different
Version
Of
Chalk
Is
Present
Which
And
No
One
Knows
Why
Everyone
Says
It
Is
Working
On
My
Machine
It
Is
Not
Working
On
The
Server
And
The
Answer
Is
Because
On
The
Server
Let's
Say
5.1.3
Got
Installed
And
For
Everyone
Locally
5.3.0
Got
Installed
So
To
Make
Sure
Everyone
Has
The
Same
Version
This
Package
Lock
Json
Gets
Auto
Generated
And
Now
As
Long
As
You
Have
Both
Of
These
Files
Locally
When
## [49:30]
If
A
Developer
Adds
A
Small
Dependency
This
File
Becomes
Huge
If
I
Add
Express
Over
Here
Then
Look
At
This
File
Now
It
Became
So
Big
I
Just
Added
One
Express
Module
But
That
Added
A
Bunch
Of
Modules
So
It
Had
To
Pin
This
Byte
Library
This
Call
Library
So
On
And
So
So
This
File
So
Someone
Will
Only
Add
Dependency
## [50:00]
And
If
You
Look
At
CMS
You
Will
Find
Package
Lock
Somewhere
Here
And
Yes
You
Should
Always
Connect
This
To
GitHub
You
Should
Always
Pull
This
On
Your
Server
So
That
Whatever
Dependencies
Are
Present
On
The
Server
Same
Dependencies
You
Have
Locally
If
There
Are
100
Developers
That
All
Getting
Their
Code
From
Here
All
Of
Of
The
Log
That
Was
Next
This
## [50:30]
Thing
Over
Here
Hopefully
That
One
Such
External
Dependency
That
You
Find
Very
Commonly
In
Various
Languages
Or
One
Use
Case
Is
Creating
A
CLI
Of
Your
Own
I
Repeat
Creating
A
Command
Line
Interface
Of
Your
Own
What
Is
A
Command
Line
Interface
NPM
Is
A
CLI
You
Know
Whatever
PWD
Is
A
Command
Line
It
Let's
You
Do
Something
Using
The
Command
## [51:00]
Line
So
I
Want
To
Create
Something
Similar
When
You
Create
Something
Similar
Node.js
How
Can
I
Write
Node.js
Argument
One
Is
Project
Slash
CMS
Slash
Something
CLIs
Also
Usually
Give
You
A
Bunch
Of
This
Helper
Text
If
I
Run
Node
Space
Dash
H
It
## [51:30]
Gives
Me
Its
Usage
This
Is
How
You
Can
Use
Node
If
I
Run
Node
Space
Dash
H
This
Command
Line
Interface
Gives
Me
A
Bunch
Of
Helper
Functions
Here
You
Can
Run
Node
Space
Some
Options
Space
The
Name
Of
Your
Script
Space
A
Bunch
Of
Arguments
These
Are
The
Commonly
Available
Flags
That
You
Have
So
Most
CLIs
If
You
Use
Node
Is
A
CLI
Over
Here
It
Is
A
Command
Line
Interface
Then
Let
We
Run
Some
JavaScript
Code
They
Give
You
This
Helper
Text
Also
How
Can
I
Create
A
Similar
CLI
That
Accepts
Some
Options
That
Accepts
Some
Arguments
That
I
Can
You
Know
Shows
The
User
Some
Helper
Text
For
As
Well
This
Is
A
Common
Use
Case
To
Create
A
CLI
Most
Languages
Rust
Node.js
## [52:00]
Will
Have
Some
Library
That
Let
You
Create
These
CLIs
One
Such
Library
Is
This
Commander
.js
In
Node.js
That
Let's
Create
This
CLI
Can
You
Try
To
Write
A
Quick
One
The
Assignment
Says
Create
Use
Case
I
Tried
To
Code
This
Before
The
Class
Without
Any
I
I
Copied
The
Code
From
Here
I
Did
Do
That
I
Made
The
Changes
I
Try
To
Run
It
This
Code
Has
## [52:30]
Some
Small
Bug
This
Code
It
Gives
This
Which
Is
Something
You
To
Debug
Take
10
Minutes
And
Try
To
Code
It
Then
I
Try
To
Code
It
Myself
As
Let's
See
If
Words
In
This
File
Whatever
The
Number
Of
Words
Is
Alright
Cool
I
Will
Look
At
Q&A
Until
Then
So
Most
Of
You
Can
Code
But
Let
Let
See
If
## [53:00]
Assignment
1
The
Code
Looks
Good
To
Me
But
We
Should
Run
This
Is
Different
It
Could
Be
That
I
Just
Run
This
So
## [53:30]
The
Bug
Says
No
Code
Looks
Right
To
Me
As
Well
But
I
See
This
Bug
Locally
I
Don't
Think
I'm
Giving
The
Wrong
Argument
Oh
Yeah
I
Don't
Give
A
File
Oh
You
Right
That
Might
Just
Be
My
Bad
So
There
Is
No
You
Right
I
Just
Forgot
To
Give
The
Argument
Node
Index
Js
Find
This
Nah
Actually
That
Might
Be
Let
Let
Me
Tie
This
Up
Okay
Npm
Install
Commander
Node
Index
Js
Dash
H
There
## [54:00]
You
Go
It
Does
Work
If
I
Have
Node
Index
Js
Dash
H
It
Shows
Me
This
Is
The
Commands
That
I
Can
Run
Which
Takes
A
File
As
An
In
Put
And
If
Node
Index
Js
Only
That
Also
Works
And
If
I
Give
It
A
Path
Count
It
Does
Work
For
Me
Locally
I
Don't
Know
Why
I
Was
Seeing
This
Sorry
Guys
Seems
Like
It
Works
I
Don't
Know
Why
It
Was
Not
Working
For
Me
Locally
All
## [54:30]
To
To
To
To
To
To
To
To
To
To
Gym
Maybe
You
Know
Add
Some
Time
Here
As
As
The
Second
Argument
And
Then
You
Know
Delete
Go
To
Gym
And
Then
Or
You
Maybe
The
ID
And
Then
Update
Go
To
Gym
To
Be
Something
Like
Go
To
Class
Another
CLI
That
Supports
These
Three
It
Is
Weird
Assignment
So
Don't
Do
It
As
Well
Because
No
One
Is
Going
## [55:00]
To
Create
A
To
Application
Like
This
The
Reason
It
Is
Because
You
Know
It
Will
Teach
You
How
To
Store
User
Data
Inside
Files
Eventually
You
Have
A
File.json
Here
Where
You
Store
An
Array
Which
Has
ID
1
And
You
To
Do
Buy
Milk
And
As
More
To
Added
This
Gets
Populated
And
If
They
Deleted
This
File
Is
Deleted
So
You
Need
To
Make
Sure
All
Use
## [55:30]
Case
To
Code
And
The
Thing
That
Will
Teach
You
Is
How
To
Integrate
The
FS
Library
Over
Here
To
Read
And
Write
To
Files
Not
Too
Difficult
So
Feel free
To
Code
It
I
Am
Looking
At
Q&A
Until
930
Then
I
Code
This
Little
Bit
And
We
Will
Doubt
After
That
So
If
You
All right
Let's
Look
At
Q&A
JavaScript
Was
It
How
Should
We
Know
JavaScript
Types
## [56:00]
How
To
Improvement
Interfaces
A
Bunch
Of
Things
That
You
Know
Are
Cleaner
Ways
To
Write
JavaScript
Syntax
Is
Good
Enough
If
You
Know
This
Syntax
You
Can
Start
To
Use
Any
Library
And
Create
Applications
So
In
Assignment
You
Have
To
Install
The
Command
Library
That
After
## [56:30]
React
Most
Probably
Yeah
After
React
We
Learn
Tell
About
React
This
Looks
Right
There's
Nothing
Wrong
In
This
I
Mean
At
Looking
At
It
There
Might
Be
A
Bug
But
First
Looks
This
Looks
Perfect
What
Different
Thanable
And
Promise
What
Is
Thanable
Thanable
In
JS
Let's
See
What
Thanables
Are
In
JavaScript
Thanable
Is
An
Object
That
Has
A
Then
Function
All
Promises
Are
Thanables
But
Not
Anything
## [57:00]
On
Which
You
Can
Call
A
Dot
Then
Is
Whatever
As
The
Name
Suggest
Is
A
Thenable
Now
Every
Promise
You
Can
Call
Dot
Then
Which
Is
Why
Every
Promise
Is
A
Denable
But
Not
Every
Denable
Is
A
Promise
The
Question
Is
What
Are
The
Denables
That
Are
Not
Promises
There's
Function
On
Fulfilled
P
P
Promise
Resolve
Denable
Right
Look
For
Simple
One
So
I
Works
## [57:30]
Sorry
I'm
Going off
Topic
Just
For
Second
You
Can
Call
Await
On
Not
Just
Promises
But
These
Things
Called
Denables
Which
Basically
Is
Something
That
Returns
Not
Then
Let's
See
It's
Called
Main
Over
Here
Node
Index
Dot
Js
On
Fulfilled
Hello
World
Huh
Seems
Like
Promises
Aren't
The
Only
Way
To
Use
Async
Await
You
Can
Use
Async
Await
If
You
Create
A
Denable
As
Well
## [58:00]
What
Is
A
Denable
An
Object
That
Has
A
Key
Call
Dot
Then
Which
Is
Another
Function
As
An
Import
Very
Similar
To
A
Promise
It
Just
Another
Way
To
Create
A
Promise
The
Only
Thing
Doesn't
Have
A
Every
Denable
Is
Not
A
Promise
And
I'm
Assuming
This
You
Can
Definitely
Call
It
Denable
Has
A
Function
Called
Then
All
This
Very
Similar
To
How
We
Been
Calling
Promises
## [58:30]
Until
Now
But
The
Cool
Thing
Is
You
Can
Also
Await
This
Even
Though
This
Isn't
A
Promise
This
Is
Just
A
Denable
If
I
Log
This
Variable
You
Will
See
It
Just
Says
It
If
I
Log
This
It
Logs
An
Object
Of
This
Promise
Class
But
If
You
Log
A
Denable
It
Just
Another
Object
That
Has
A
Key
Called
Then
That
Is
All
That
The
Denable
Is
If
There
Was
No
Concept
Of
Async
Await
Function
Then
I
Don't
Have
Looked
At
Another
## [59:00]
Object
That
Has
A
Dot
Then
Key
In
Case
This
Is
A
Function
Which
Takes
Something
That
Eventually
Gets
Words
Because
As
I
Said
Before
Async
Await
Syntax
Is
Just
Syntactic
Sugar
On
Top
Of
Promises
But
I
Think
More
Technically
Async
Await
Syntax
Is
Syntactic
Sugar
On
Top
Of
Denables
And
Not
Promises
Great
Great
Find
$50
Bounty
To
Our
Friend
For
Introducing
Me
And
To
The
World
A lot
Of
People
Our
Friend
Who's
## [59:30]
Name
I
Can't
Find
Now
But
You
Know
Who
You
If
You
Say
NPM
Is
Not
Defined
You
Will
Have
To
Install
NPM
Locally
Most
Of
The
Times
It
Comes
Muddled
With
Node.js
You
Have
To
Try
To
Install
Node.js
Locally
Latest
Slide
Is
Just
An
Assignment
For
You
To
Solve
I
Would
Ignore
What
Is
Wrong
With
This
Code
But
Try
To
Code
This
Assignment
Yourself
Same
Technology
On
Backend
Easier
To
Write
Because
It
## [60:00]
Type
Safe
Golang
Is
Better
Trust
Is
Better
They
Are
Faster
So
Pros
And
Cons
On
Using
Any
Language
All
Right
Open
A
Few
Notion
Docs
Not
Understand
The
Assignment
Question
Okay
Let
Me
Just
Start
The
Assignment
Questions
We
Go
From
There
Let
Me
Finish
The
Assignment
So
People
Can
Drop
Off
If
They
Want
To
The
Assignment
Was
To
Create
A
## [60:30]
Some
Extra
Things
For
Example
If
You
Run
Node
Dash
H
It
Gives
You
All
The
Usage
Of
This
Node
J
Library
Here
It
Is
Node
J
Library
You
Can
Pass
It
Some
Options
For
Example
We
Passed
The
Experimental
Modules
Option
While
Back
If
Remember
What
Did
We
Run
We
Run
We
Ran
Node
Space
Dash
Dash
Experimental
Modules
Index
We
## [61:00]
Similar
Command
Line
Interface
That
Looks
Like
This
Somehow
You
Will
Combine
This
And
Create
Your
CLI
But
Assume
This
Is
Your
Own
New
CLI
Called
Whatever
Count
Words
Or
File
System
Access
Or
Something
Like
That
Why
Is
It
Called
This
Because
It
Takes
Only
One
Argument
As
Input
Which
Is
A
File
Path
It
Counts
The
Number
Of
Words
In
It
So
If
I
Create
A.
Pxd
File
Which
Has
Hi
## [61:30]
There
My
Name
Is
Hakira
How
Many
Words
Does
It
Have
One
Two
Three
Four
Five
Six
Then
If
I
Ask
You
To
Write
The
Quote
Just
Read
The
File
And
Print
It
Print
The
Number
Of
Words
On
Screen
How
What
Will
I
Say
Read
The
File
And
## [62:00]
Then
Is
Data
How
Can
We
Count
The
Number
Of
Words
In
Let's
Say
Hello
Space
World
There
Are
Various
Faces
I
Can
Count
The
Number
Of
Spaces
That
Is
The
Number
Of
Words
Right
So
I
Can
Be
Like
For
Let
I
Equal
To
Zero
I
Less
Than
Data
Dot
Length
I
Plus
Plus
If
Data
Of
I
Is
Equal
To
You
That
Is
How
I
Can
Write
The
Code
That
## [62:30]
Reads
The
File
And
Print
The
Total
Number
Of
Words
Let's
See
If
It
Works
Or
Not
It
Prints
Zero
Over
Here
Data
Of
I
Is
This
Oh
I
Forgot
One
Thing
UTF
Dash
8
I
Forgot
To
Read
The
File
UTF
8
It
Was
Reading
A
Bunch
Of
Bytes
Now
It
Is
Fine
Let
Me
Move
This
It
Prints
Five
You
Look
At
It
How
Many
Words
Do
We
Have
Inside
We
Have
One
## [63:00]
Two
Three
Four
Five
Six
Words
That
Is
Totally
Right
If
There
Are
One
Two
Three
Four
Five
Spaces
That
Means
We
Have
Six
Words
And
See
Exactly
What
Should
There
Are
Also
Better
Algorithms
To
Do
The
Same
Thing
If
You
Remember
The
Split
Function
You
Can
Do
This
In
One
Line
I
I
Not
Going
There
Nine
To
Understand
This
Now
## [63:30]
The
Problem
Is
If
I
Am
A
New
Developer
Actually
The
First
Problem
Is
I
Can't
Give
The
Word
As
An
Input
I
Cannot
Be
Like
Node
Index
Yes
The
File
That
You
Supposed
To
Print
Is
Slash
Users
Slash
Harkir
Sings
Slash
Harkir
Class
Node
Slash
A.txt
I
Cannot
Give
The
File
Dynamically
I
Actually
Can
Whenever
You
Give
Some
Extra
Arguments
Over
Here
You
Can
Have
Access
To
Them
Process
Dot
Arg
V
Process
Dot
Arguments
Will
Give
You
Access
To
Whatever
You
Have
Written
Over
Here
If
You
See
The
Very
First
Argument
Is
Node
The
Second
## [64:00]
Argument
Is
Index
Node
Index
And
What
Is
The
Third
Argument
It
Being
A.txt
I
Can
Write
Something
Like
This
Process
Dot
Arg
Of
Two
What
Will
This
Do
Now
I
Can
Do
Something
Like
This
Node
Index
Js
And
This
## [64:30]
Is
What
I
Am
You
Are
Supposed
To
Count
The
Number
Of
Variables
I
See
6
Over
Here
If
I
Create
A
B.txt
File
It
Just
Has
High
There
Here
And
If
I
Place
This
Argument
With
B.txt
It
So
I
Almost
Created
A
CLI
I
Almost
This
Node
Index
Js
Now
Almost
Acts
Like
A
Command
Line
Interface
Because
I
Can
Give
It
A
Bunch
Of
Arguments
Over
Here
The
Only
Problem
Is
I
Can't
Ask
It
I
Need
Some
Help
Can
You
Tell
Me
What
All
Commands
Do
You
Support
This
Isn't
Dynamic
I
Cannot
Be
## [65:00]
Some
Easy
Syntax
Specifically
The
Biggest
Thing
It
Automatically
Adds
This
Helper
Function
Over
There
So
That
Just
Like
This
Node
CLI
Gives
You
All
The
Help
That
You
Need
In
The
World
Your
Own
Command
Line
Interface
Will
Also
Have
This
Dash
H
Flag
That
People
Can
Pass
And
See
Everything
That
Your
CLI
Supports
That
Is
Why
You
Might
Want
Use
An
External
Library
As
## [65:30]
If
I
Give
It
B
Txt
It
Print
The
Number
Of
Words
Here
The
Problem
Is
It
Doesn't
Have
Things
That
CLI
Have
If
I
Give
It
Dash
Help
If
I
Ask
Help
Me
What
All
Do
Support
Command
Line
Interface
It
Gives
Nothing
And
Starts
To
Run
The
Logic
Assuming
This
Is
The
File
That
Is
Where
A
Commander
If
You
Use
A
Library
Like
Commander
What
Does
It
Do
It
Let's
You
Create
CLI
Quickly
First
You
Import
This
Command
## [66:00]
Variable
Which
As
You
Can
Guess
It
Is
A
Class
Because
I
I
Write
A
New
Command
Over
Here
So
I
Import
A
Class
I
Create
A
New
Program
I
Give
It
A
Name
I
Give
A
Description
I
Give
It
A
Version
And
Then
I
Call
Yeah
You
This
Is
The
Description
Of
Count
Words
In
A
File
This
## [66:30]
Is
The
Single
Argument
That
It
Expects
For
Now
A
File
You
Get
Access
To
The
File
Over
Here
You
Read
The
File
This
Is
A
Slightly
Simpler
Syntex
To
Find
The
Number
Of
Words
In
A
Slide
If
You
Add
Slash
And
That
Give
The
Number
Of
Sentences
The
Original
Code
Over
Here
Is
To
Count
The
Number
Of
Lines
In
A
File
The
Code
That
I
Am
Writing
Now
Is
To
Count
The
Number
Of
Words
Which
Is
Why
I
Replace
The
Slash
N
With
Space
If
You
Did
Not
Understand
What
Is
Slash
N
What
Is
Space
What
Is
Split
You
Can
Write
The
Old
Logic
We
Had
Did
What
Let
Words
Equal
To
Zero
For
Let
I
Equal
## [67:00]
To
Zero
I
Less
Than
Whatever
Data
Length
Words
Plus
And
Then
We
Pinned
There
Are
Words
Plus
One
Words
In
This
File
So
I
Written
Very
Similar
Code
Only
I
Am
Using
This
External
Program
Library
Why
Am I
Using
This
External
Program
Library
Firstly
Does
It
Does
The
Same
Thing
Does
It
Is
It
Able
To
Do
The
Same
Thing
Let's
See
If
I
Have
Node
Index
.js
Space
## [67:30]
What
Was
The
File
Path
This
One
Right
It
Will
Not
Do
Because
It
Says
Unknown
Command
This
Thing
I
First
Have
To
Give
It
A
Command
Which
In
My
Case
Is
What
Was
The
Command
That
We
Registered
The
Count
Command
So
I
Will
Use
My
CLI
Like
This
Node
Index
Count
The
## [68:00]
Slash
N
Is
How
Does
This
If
You
Count
The
Number
Of
Slash
N
That
Will
Be
The
Number
Of
Lines
In
Your
File
But
Now
If
I
Run
Node
Index
.js
Count
It
## [68:30]
Command
Comes
Out
Of
The
Box
If
I
Have
Node
Index
.js
Dash
H
Gives
Me
A
Very
Pretty
CLI
Like
Interface
This
Is
The
Biggest
Reason
You
Might
Want
To
Use
Commander
Whoever
Is
Using
Your
Command
Line
Interface
Now
Gets
A
Dash
Help
Flag
That
They
Can
Run
And
They
Can
See
This
Is
One
Command
That
I
Can
Run
Here
This
Is
Another
Command
That
I
## [69:00]
Does
Two
Things
Right
Now
Count
Words
And
Count
Sentences
You
Can
Add
More
Things
Over
Here
Let's
Do
A
Poll
Was
This
Clear
Do
We
Sort
Of
Understand
The
Commander
Library
How
It
Is
To
Create
Command
Line
Interfaces
Sort
Of
75%
So
For
The
76%
I
Would
Say
Perfect
Time
To
Drop
Off
And
Maybe
Do
The
Next
Assignment
For
The
24%
Let
Me
Recap
Everything
I
Wrote
## [69:30]
Create
A
Node.js
Program
That
Let's
You
Read
Through
The
Files
Through
A
File
That
It
Takes
As
An
Input
And
Counts
The
Number
Of
Words
In
It
This
Is
The
Problem
Statement
That
I
Gave
You
The
Solution
That
You
Gave
Me
Was
This
We
Wrote
This
A
While
Back
Let
Just
Command
Z
My
Way
To
It
And
That
90%
Understood
That
Code
Look
Something
Like
This
This
Code
90%
## [70:00]
Understood
You
Give
It
Process
.arg
Of
Two
You
Give
It
The
Second
Argument
As
Input
If
The
Command
Was
Node
Index
.js
Slash
Users
Slash
A.txt
Let's
Say
Then
Process
.arg
Of
Two
Gets
Replaced
By
This
This
Is
Process
.arg
Of
Zero
This
Is
Process
.arg
Of
One
This
Is
Process
.arg
Of
Two
This
Gets
Replaced
With
This
This
Comes
In
If
The
File
Had
Hello
## [70:30]
Space
World
In
It
Then
You
Know
The
Number
Of
Spaces
Here
Is
One
The
Number
Of
Words
Here
Is
Two
So
You
Add
One
To
The
Number
Of
Spaces
Here
Was
Two
Then
The
Number
Of
Words
Here
Was
Three
This
Is
More
Complicated
If
You
Have
Multiple
Spaces
Here
You
Should
Account
For
Those
Use
Cases
What
Are
Spaces
At
The
Beginning
We
If
I
Run
Node
Intex
Js
Dash
H
## [71:00]
It
Just
Takes
Dash
H
As
Zero
An
Argument
That
Is
Not
A
File
Fs.read
Fs.read
Fs.read
Cannot
Read
Dash
H
Which
Is
Why
The
Command
Fails
Why
Am I
Forcing
Putting
So much
Attention
On
Dash
H
Because
Any
Command
Line
Interface
Or
Most
Of
The
Good
Ones
Would
Give
You
This
Dash
H
Functionality
They
Will
Let
See
Dash
H
Help
Help
Help
Me
What
Is
The
Usage
Of
This
Node
Library
And
Then
Node
Library
Will
Take
Some
Options
As
An
Input
That
Is
How
You
Run
Node
Js
Library
It
Also
Tells
You
You
Can
Run
Node
Inspect
Some
Options
Scribd.js
## [71:30]
Where
You
Want
To
Inspect
Your
Node.js
Code
These
Are
The
Two
Commands
That
It
Rest
Of
The
Logic
You
Can
Do
This
And
Write
This
Yourself
But
Why
Not
Use
Something
That
Does
This
Out
Of
The
Box
Why
Not
Use
A
Library
That
Does
All
Of
This
For
You
What
Is
That
Library
The
Library
Is
Called
Commander
You
Look
At
This
Our
Code
That
We
Had
Written
What
## [72:00]
Does
The
Code
Say
I
I
I
Going
To
Initialize
A
Have
An
Argument
Called
File
Which
Is
The
File
Where
I
Want
To
Count
The
Number
Of
Lines
And
The
Action
What
Happens
When
This
CLI
Is
Called
By
The
User
What
Happens
When
The
User
Says
CLI
Or
Whatever
Program
Underscore
Counter
Space
You
## [72:30]
Slash
Users
Slash
Slash
A.txt
What
Should
Happen
Controller
Reach
Here
Assignments
But
This
Basically
Convert
The
String
Let's
Say
It
Will
Convert
It
To
An
Array
And
Split
It
Based
On
This
Space
Over
Here
If
You
Take
The
Length
Of
This
Array
That
Is
How
This
Line
Of
Code
Over
Here
Gets
The
Number
Of
Words
## [73:00]
Then
It
There
Are
X
Number
Of
Of
Words
Here
You
Can
Write
The
Why
This
Is
Useful
Is
Because
You
And
Now
This
External
Library
Wrote
All
The
CLI
Logic
For
You
Now
If
Anyone
Does
Node
Index
Dot
Yes
Dash
H
They
Will
See
Here
We
Have
A
Command
Called
Count
Sentences
We
## [73:30]
Then
This
After
This
Is
CLI
Command
Line
Interface
But
I
Have
To
Write
Node
Index
Js
You
Can
Convert
This
Node
Index
Js
Into
Binary
That
Looks
Like
This
It's
Called
World
CLI
And
You
Just
Run
That
If
You
Want
To
Try
This
Very
Quickly
You
Can
Add
An
Alias
Alias
World
CLI
Equal
To
Node
Index
Js
Now
If
I
Run
World
CLI
Space
Dash
H
It
Tells
Me
## [74:00]
These
Are
The
Commands
That
It
Supports
Either
Help
Which
We
Already
Seeing
Or
Count
Sentences
If
I
Run
Help
It
Will
Give
Me
The
Same
Thing
If
I
Run
Count
Sentences
Give
It
A path
Whatever
That path
Is
Count
The
Number
Of
What
There
Alright
Cool
Let's
Do
A quick
Poll
We
Go
From
There
Let's
Do
Poll
Slash
Quizzes
Launch
A
Let's
## [74:30]
Call it
Here
Guys
For
People
Who
Did
Understand
For
The
People
Who
Have
Any
Questions
I
Am
Going
To
Now
Answer
Them
In
The
Normal
Chat
So
Please
Come
To
The
Normal
Chat
And
Please
Place
Your
Questions
Here
I
And
## [75:00]
Then
Create
Either
Way
Video
On
GitHub
Is
Coming
All right
Notion
Doc
Questions
Sign a
Two
Solution
Someone
Edit
This
Another
Notion
Doc
Notion
Doc
A few
More
Notion
Doc
Notion
Doc
Alright
Please
Upload
Bangalow
Videos
Yeah
Slowly
Being
Edited
Right
Now
Yeah
There
Are
Many
Ways
To
You
Know
It
Requires
Index
Using
For
That
Specific
Chalk
Whatever
You
Just
Post
It
Would
Have
To
See
It
Few
## [75:30]
Projects
Into
Vanilla
JS
That's
Nice
Notion
Doc
Notion
Doc
I
Love
That
You
Guys
Are
So
Organized
Now
You're
Posting
Notion
Docs
Easier
For
Me
As
Well
Why
Are
There
Multiple
Logs
Instead
Of
One
Log
I
Wish
Paxman
Should
Use
The
Latest
One
Don't
Use
NPM
Probably
Use
Yarn
Or
PNPM
Yeah
Yarn
PNPM
Either
Fine
We
Are
Slowly
Moving
All
Repos
To
PNPM
Feel
Free
To
Pick
Anyone
Alright
Few
People
Have
A
Few
Repositories
I
Love
That
There
Are
No
Questions
Really
Just
A
Bunch
Of
Notion
Docs
I'm
Just
Opening
Them
One
By
One
And
Happy
To
Look
At
All
Of
Them
Please
## [76:00]
Take
Us
Okay
Answer
That
Hi
Kira
What's
Up
NPM
Package
Registry
Like
NPM
Official
Website
NPM
Js
Dot
Org
This
Specific
Website
Yes
It
Is
Like
A
Package
Registry
Just
Like
There's
A
Docker
Registry
To
Push
Docker
Images
Just
Like
Github
To
Push
Your
Source
Code
There
Is
The
NPM
Registry
To
Push
Your
NPM
Modules
What
Is
The
Difference
Between
M
Mjs
Let's
Write
Some
Experimental
Modules
You
Don't
Have
To
Worry
About
We
Will
Not
Use
It
At
All
We
Will
Slowly
Magritte
To
Type
Over
There
Everything
We
Work
Official
Solution
Of
The
Hard
Week 2
Offline
## [76:30]
Videos
Incompleteness
Slides
Official
Solutions
Of
That
Is
Even
Is
Dash
Even
Is
Dash
Even
So
You
Know
You
Can
Use
This
Don't
Use
This
You
Can
Write
This
## [77:00]
Logit
Yourself
But
As
Someone
Said
There
Is
Another
Library
Called
Is
Dash
Even
That
You
Can
Use
If
I
Do
An
NPM
Install
You
Need
Dash
Save
Anymore
So
Open
Check
Again
Why
I
Can
Answer
That
Hard
## [77:30]
I
Thought
This
Was
Hopefully
90%
Understood
Which
Is
Not
Very
Hard
If
You
Spend
Some
Time
So
Please
Teach
Group
Posting
Using
Node.js
Please
I
Can
Ask
I
Can
Ask
Them
Let me
Ask
Them
I
Can
Be
An
Asshole
And
Just
Upload
Their
Videos
But
I
Have
To
Ask
Them
If
It
Not
Too
Expensive
I
Trying to
Look at
All the
Manila
Questions
Alright
Time
For
Some
Notion
Dogs
I
Will
Look
Let's
See if
It's
Easy
Enough
If
He
Approved
It
## [78:00]
Oh
This
One
Hmm
Why
Did
Approve
It
So
I
Haven't
Tried
It
I
Don't
Merge
It
I
Don't
Where
This
Code
Works
Who
Has
Access
To
Create
The
Events
Let's
See
Through
It
I
Don't
See
Any
Changes
In
Slash
Admin
Which
Makes
Me
A
Anxious
Can
Anyone
Add
This
Event
Event
Create
Class
From
August
To
May
What
Is
That
Function
## [78:30]
Name
Bro
Oh
It's
In
C
Yes
Never
Mind
Sorry
Event
Create
Alright
There
We
Go
So
This
Add
Event
Function
Is
Called
Where
It's
Called
Here
In
This
Calendar
TSX
Why
Is
This
Landing
Page
Not
That
It
Doesn't
Matter
It's
Very
Small
Thing
The
Point
Is
Imported
Calendar
Apps
## [79:00]
As
Calendar
Page
TSX
Okay
It
Is
That
But
Why
Is
This
Called
Landing
Page
Sir
Should
Be
Called
Calendar
Page
It
Doesn't
Matter
I'm
Being
In
Bad
I
Don't
Know
It's
Fine
I
Can
Merge
It
Like
This
One
Second
Fix
It
Is
Admin
Restricted
So
That
The
Only
I
Want
To
Check
If
I
Be
Honest
But
Usually
All
The
Admin
Pages
Are
At
Slash
Admin
So
Maybe
One
Thing
Would
Be
Not
Here
But
Here
Source
App
Move
This
To
Slash
Admin
Slash
## [79:30]
Calendar
Doesn't
That
Looks
Good
As
As
As
You
Fix
This
Before
The
Class
Examine
All right
You
Have
A few
Screenshots
What
Is
This
Feature
Full
Or
What
Is
This
Also
App
Tube
Website
All
Right
UI
Looks
Decent
I
Yeah
Let
Me
Correct
You
To
Designer
Slash
You
Know
This
Can
Be
The
First
iteration
Of
The
Code
Let's
Make
A little
Bit
Here
Just
Frase
The
PR
Really
Quickly
## [80:00]
As
As
As
As
As
Comment
That
All right
App
You
Test
Je
Will
Also
Be
Deployed
So
You
Can
See
Oh
One
More
Thing
I
Want
To
See
Where
Does
This
Render
For
The
User
Yeah
Where
Does
This
Render
For
The
User
Seems
Like
You
Have
This
On
An
Admin
Page
But
Which
Other
Page
Does
The
User
Where
Does
The
User
See
It
On
Just
Comment
That
I
Don't
See
Any
Changes
To
App
Slash
I
Don't
Calendar
Slash
User
Okay
Hold
On
Is
This
Thing
Oh
Nevermind
## [80:30]
Same
Component
Where
Is
Admin
User
Flag
Sorry
About
That
And
Based
On
This
Flag
What
Are
You
Doing
Actually
First
Thing
To
Check
Is
Your
Event
Safe
Enough
This
Will
Tell
Me
Are
You
Ready
For
Referral
Or
Not
And
Is
Sarga
A
Good
Reviewer
Or
Not
You
Are
That's
Fine
Good
Cool
Man
Just
Finishes
Off
And
I'll
Much
It
Someone
Else
Also
Created
The
J
Website
Let's
See
Don't
Over
Optimize
On
Design
Guys
Oh
Okay
## [81:00]
Let's
See
See
A
Clock
I
See
A
Few
Questions
Few
People
Have
Created
Very
Similar
UIs
Is
This
Some
AI
That
Everyone
Is
Using
And
You
Know
It
Looks
Very
Everyone
Code
Looks
Very
Ugly
Sorry
UI
Looks
Like
Not
The
Code
And
This
Also
Looks
Like
That
Are
You
Using
AI
To
Code
I
Don't
Know
Let's
See
Can
Login
Here
Already
Oh
This
Is
The
Same
One
That
I
Already
Login
Here
So
Yeah
You
Need
To
Fix
I
Think
I
Already
Told
This
But
Yeah
Maybe
You
Why
Better
What
Is
Happening
Here
I
Get
The
Idea
Polishes
Matter
More
Than
The
Function
This
Is
A
Very
Easy
Website
To
Build
The
Person
Who
Polished
## [81:30]
It
Most
Will
Himanshu
Malvia
Your
Pages
Are
Restricted
I
Answer
That
What
Is
This
Contains
Lecture
Codes
Let's
See
I
Like
It
We
Need
A
Place
Where
Everyone
Such
Public
Codes
That
You
Know
I
Guess
This
Is
More
For
You
I
Don't
Maybe
People
Do
Learn
From
This
At least
The
Solutions
People
Will
Be
To
Learn
A
Lot
From
So
Happy
To
Link
This
To
The
Website
Somewhere
And
Keep
At
It
For
All
The
## [82:00]
Upcoming
Weeks
As
Well
The
To
Do
CLI
Looks
Good
Only
To
Read
Feedback
On
3
Project
Dom
Manipulation
State
And
Components
Alright
Let's
See
Looks
Decent
Polishes
You
Get
The
Idea
The
World
Is
Moving
So
Fast
Can
And
Polishes
matter
A lot
This
Is
Great
But
You
Can
Style
Better
Other
Than
There
No
Feedback
Polished
More
Doesn't
Me
Because
I
Seen
100
Good
Applications
Now
But
Good
For
Your
Learning
Great
If
This
Is
The
First
Time
During
Dom
Manipulation
Right
Off
Topic
Please
Release
The
Sables
For
Super
## [82:30]
30
Very
Interested
Yeah
Hopefully
It
Comes
Out
At
At
At
For
3
People
Hopefully
For
Everyone
You
Know
It's
Getting
There
We
Found
A
Place
Today
So
Let's
See
Modify
The
Count
Letters
Only
Modify
It
To
Count
Letters
Only
Yeah
That
Looks
Good
Why
Do
You
Have
The
Rejects
Count
Letters
Only
Data
Replace
Letters
Letter
Count
Why
Did
You
Want
Data
Length
What
Do
You
Mean
Is
It
Like
Only
Certain
Letters
Looks
Like
Only
Filters
So
You
Just
Counting
## [83:00]
Letters
Can
I
Use
Notion
Doc
That
Like
If
User
Clicks
On
The
Slide
Button
The
User
Will
Detected
To
That
Specific
Notion
Slide
Page
Yeah
You
Can
Use
React
You
Can
Use
React
The
Thing
That
Get
Next
And
Thus
We
Have
To
Need
To
Fork
The
Repo
For
Aptitude
Test
Project
Or
We
Can
Create
Without
Forking
It
You
Will
Have
To
Fork
It
I
Mean
Create
One
Version
That
Is
Very
Good
Locally
On
Your
Own
Machine
And
If
## [83:30]
To
I
Can
See
There
Is
More
Padding
At
The
Bottom
Things
Like
These
But
Yeah
Great
Start
For
The
Advanced
People
Market
Is
Competitive
So
You
Need
To
Tuddle
Created
The
Todo
CLI
Clone
It
And
Use
It
From
Readme
Might
Have
Some
Error
Created
To
CLI
Clone
It
And
Use
It
Locally
From
Readme
Oh
This
## [84:00]
Looks
Good
Is
Exactly
What
We
Needed
I
This
Looks
Good
Answered
Answered
Please
Due to
Some
Issues
Could
You
Recap
Very
Simple
Look
At
The
Recording
Video
You
Can
Understand
Immediately
Okay
Done
There
You
Go
To
CLI
To
Dos
Yeah
## [84:30]
That
Looks
Exactly
Like
What
Was
Needed
Perfect
Alright
This
Is
A
Quite
Ambition
Institute
For
You
To
Begin
With
I
Don't
Why
People
Assume
For
Under
Depage
Students
I
Don't
Think
Finances
Have
Anything
To
Do
Who
Gets
In
I
Didn't
Write
That
I
Did
Not
Write
This
Either
Few
Assumptions
Here
In
Order
To
Make
This
Initiative
Successful
For
Students
To
Become
Capable
Why
Did
You
Write
Through
This
Activity
There
Can
Be
Scheduled
Under
Mentors
Provision
Who
Can
Lead
By
Example
Some
No
## [85:00]
Mobile
Phones
For
Students
Too
Much
Of
A
Thing
To
Do
Yeah
I
Don't
Know
If
I
Can
I
Don't
Know
About
This
Sounds
Like
A
College
I
Think
If
People
Don't
Want
To
Do
Something
They
Should
Be
All
To
Do
That
What
Is
This
Well
Sir
I
Mean
This
Might
Be
A
Good
Idea
It
Sounds
Like
You're
In
NDA
Or
Something
This
Is
Cool
But
I
Not
Myself
Organized
Enough
To
Follow
It
I
Think
Coding
Is
Something
You
Can
Be
The
Scrappiest
Most
Unhygienic
## [85:30]
Pathetic
Drug
Addict
They
Do
Very
Well
I
Don't
Think
You
Need
Restrictions
Like
These
Are
The
Best
Developers
Are
On
Adrel
All
The
Time
So
Appreciate
The
Effort
I
Met
Someone
Who
I
Appreciate
And
Admire
A lot
He
Doesn't
He
Is
A
More
Questions
Is
Next
JS
A
JS
Runtime
As
Well
Next
JS
Us
Node.js
Under
The
Hood
It
Is
Not
A
Separate
Node.js
## [86:00]
Runtime
Node.js
Runtime
Node.js
Node.js
Is
A
JavaScript
Runtime
One
Is
A
JavaScript
Runtime
Next
Is
Not
A
JavaScript
Runtime
I
Made
A
Terminal
Portfolio
Like
GitHub
So
Questions
Questions
Everyone
Wants
To
Show
Their
Project
Which
Is
Very
Cool
Why
We
Think
Zoom
Build
Your
Own
We
Can
Try
It
Expensive
That
1,000
People
Number
3
## [86:30]
Had
This
Excuse
My
Head
What was
Number
3
It's
Very
Hard
To
Scale
It
Is
Expensive
If
You
Make
It
In
A
Way
Where
It
Is
Reliable
And
Not
Expensive
Even
Though
It
Is
More
Expensive
Than
Zoom
There
Is
Very
High latency
Which is
Why
Zoom
Just does
The
Job
Trust
Me
After
I
Build
This
Many
Times
For
Many
Clients
And
Realize
This
Is
The
Most
Optimal
Way
To
Do
Teaching
My
Life
We
Can
Try
To
Build
It
I
Said
I
Build
This
Many
Times
But
This
Is
The
Cheapest
Way
For
You
This
Specific
Scale
While
Using
Zoom
Please
Check
Out
My
To
Application
How
Does
Your
Command
Line
Auto
Complete
I
Have
Some
Things
## [87:00]
I
Forgot
What
How
Do
Edit
Edit
Oh
Okay
Cool
Yeah
It's
Pretty
Cool
Man
Oh
Unless
You
Create
Collection
Pretty
Cool
This
Is
Nice
Because
You
Thought
Through
Some
UX
Which
I
Like
Collections
Sections
Yeah
Bazeled
Pretty
Cool
Alright
We
Should
Open
Source
A lot
## [87:30]
Of
These
Build
Just
In
Telly
As
Well
Yeah
That's
Another
Thing
I
If
It
Happens
In
NCR
It
Will
Probably
In
Y
Dauer
Good
Go
Alright
Please
Do
Terminal
Portfolio
Sounds
Great
Few
More
Questions
Few
More
Questions
Notion
Dot
Mint
Feature
Inside
That
Sounds
Great
Alright
Done
With
All
Of
These
Let's
Open
Them
Up
Sorry
Hello
Sorry
You
## [88:00]
But
It
Said
Recoil
Root
Not
Present
Even
After
I
Added
The
Providers
And
Check
It
Is
Being
Alt
Correctly
In
layout
TSX
Okay
That
Would
Have
Been
My
First
Guess
But
You
Said
You
Already
Done
That
After
No
Like
I
Shift
To
Zeus
10
That
Was
Not
Working
Either
I
Saw
The
State
But
The
Hook
To
Update
It
## [88:30]
We
Can
Do
Read
Through
It
Increase
Balance
How
Do
You
Increase
Balance
In
Your
Code
Let's
See
Merchant
Which
One
Of
These
Start
Locally
Increase
Balance
Balance
Mount
Equal
To
## [89:00]
Export
Default
Function
Balance
This
Looks
Like
A
Component
Which
Is
Using
A
Hook
Where
Was
This
Throne
Button
Oh
There
You
Go
That
The
Problem
Right
Here
Sir
What
Are
You
Doing
Here
Can
You
Tell
Me
What
The
Problem
Is
Here
What
Is
The
Problem
Here
What
Is
Your
Name
I
Can't
Find
It
Here
What
Is
The
Problem
In
This
Line
Of
Code
You
Are
Defining
A
Native
Normal
Function
That
Is
Using
A
Hook
You
Can't
Call
A
Hook
Inside
## [89:30]
A
Native
Function
You
Can
Never
Have
A
Function
That
Has
Use
Anything
Call
Unless
It
Is
A
Hook
Yourself
So
The
Problem
That
You
Have
Over
Here
Is
You
Are
Using
The
Use
Balances
Store
Hook
Inside
Another
Function
Which
Is
Not
A
Hook
That
Is
Exactly
What
The
Error
Here
Is
Telling
Hooks
Can
Only
Be
Used
Inside
The
Body
Of
Functional
Component
You
Are
Using
The
Hook
Inside
The
Functional
Component
Here
But
Here
This
Hook
Is
Not
Being
Used
Inside
This
Function
Component
Inside
This
Native
Function
Which
Is
Why
This
Error
Is
Coming
This
This
Thing
Should
Immediately
Lead
You
To
Thinking
This
Is
What
You
Done
Wrong
## [90:00]
Now
How
To
Fix
This
Is
A
Different
Question
But
Hopefully
You
Understand
What
Is
The
Error
Over
Here
Alright
Notion
Docs
Already
Let's
Look
At
Your
Code
The
Calendar
Code
Sir
And
You
Can
Start
To
Yeah
I
Can't
Find
It
Now
This
## [90:30]
Yours
Yeah
That
Is
Yours
Have
You
Fixed
Issues
Cleaning
Parenting
Page
Yeah
Looks
Good
Let me
Review
This
One
More
Time
You
Have
A
Schema
Update
Called
Event
And
When
The
User
Goes
To
The
Calendar
Page
Which
Is
This
Page
Right
Here
## [91:00]
You
Can
Enter
This
Component
Which
This
Isn't
So
One
Thing
To
Change
Is
This
Component
Shouldn't
Have
All
The
Admonauts
It
Is
There
Right
Now
It
Is
Fine
But
You
Have
A
Separate
Component
For
Calendar
Is
The
Calendar
And
Man
Logic
Cards
Which
Has
This
Calendar
Where
## [91:30]
Do
You
Have
These
Events
All
Right
And
Where
Do
The
Events
Come
From
Again
You
Should
Use
Some
Async
Function
Call
Here
This
Is
Fine
For
Now
But
You
Shouldn't
This
Is
Next
Next
You
Can
Just
Load
This
On
The
Server
Which
You
Have
Inside
Effect
Let
Let
See
This
First
Fetch
Events
Set
Events
So
There's
One
Big
Problem
Here
Cohort
Three
Students
Cohort
Two
Students
Other
People
Everyone
Will
Have
Their
Own
This
Is
Like
## [92:00]
Cohort
Three
Calendar
It
Fine
We'll
Merge
This
In
For
Now
But
Cohort
Two
Students
Will
See
The
Cohort
Three
Calendar
People
Who
Have
The
Web
Dev
Cohort
Will
Start
To
See
The
Web
Three
Calendar
So
The
Schema
Needs
To
Have
What
All
Courses
Is
This
Event
Relevant
For
So
When
The
Admin
Is
Adding
Events
It
Add
This
Course
Is
Relevant
For
This
This
And
This
It's
Okay
You
Can
Add
It
As
A
Follow
Up
For
Now
I'll
Merge
It
I'll
Protect
The
Space
For
Now
We'll
Not
Add
Anything
Here
For
Now
We'll
Go
From
There
You
You
I'll
Reiterate
It
$500
Bounty
There
Are
Some
Follow
Up
Which
Someone
Can
Pick up
I
Probably
Have
To
Do
Myself
There
A
Lot
Of
Very
Weird
## [92:30]
Logic
To
Separate
Code
2
From
Code
3
So
Yeah
I'll
Probably
Do
That
Thank
You
Everyone
For
Joining
Interesting
Class
I
Will
See
You
Tomorrow
Where
We
Understand
A
Little
Bit
Of
HTTP
Servers
Node.js
And
You
Go
From
There
A
Lot
Of
Slides
Okay
Notion
Doesn't
Open
From
This
Notion
Notion
One
Last
Round
I
Once
You
Can
Build
## [93:00]
Any
Feature
To
My
Project
Soul
Bounty
Based
On
A
Suggestion
Okay
Got it
Do
Have
A
Look
Alright
Let's
See
What
Is
That
How
Do
You
Have
This
Popping
Up
On
Top
Of
A
GitHub
Page
What
Is
Happening
Here
I
See
The
UI
How
Does
This
Work
Do
You
Have
A
Chrome
Extension
How
Does
This
Pop
Up
On
Top
Of
A
GitHub
Page
I
Don't
Get
This
Is
Create
UX
Even
If
This
Is
An
Extension
You
Added
Oh
Yeah
Yeah
I
See
A
Bounty
Button
Here
So
Good
So
Good
If
You
Do
This
You
Win
The
I
Don't
Know
There's
A
Better
Submission
But
Yes
Yes
Exactly
What
You
Need
You
Merge
The
PR
You
## [93:30]
Click
On
Bounty
Give
The
Bounty
And
Maybe
When
The
User
Comes
They
See
Claim
Claim
You
Know
Most
Of
It
An
Extension
Like
Chrome
Extension
Where
Right
Next
To
Merge
I
See
This
Button
Called
Bounty
That
I
Can
Click
Give
This
Person
Some
Bounty
Which
Is
The
Best
Way
To
Do
It
Because
You
What
Happens
Is
I
## [94:00]
One
What
Is
A
Bass
That
Is
I
Want
To
I
Want
The
Site
To
Have
A
Feed
Section
A
Chat
Section
I
Also
Want
To
Graduate
Okay
Can
You
Guide
Me
Roadmap
So
This
Is
A
Very
Complex
Application
I
Would
Not
Pick
It
## [94:30]
Base
So
At
The
Very
Least
You
Will
Learn
Post
Guys
And
Build
It
Up
Alright
Please
Go
Through
Any
Of
My
Project
Videos
There
Are
Many
Understand
Basic
Thinking
Of
The
Schema
Depends
On
Your
Personal
## [95:00]
Application
Your
UI
Depends
On
You
But
Don't
Build
This
If
You
Only
Know
This
Basic
Express
Wait
For
Reactive
MongoDB
And
Then
Start
To
Build
Or
Don
Wait
For
It
Learn
It
All
