# Week 2 - Web Development | JavaScript Basics | 23/01/2026

## [00:00]
Thank you.
## [00:30]
Sorry. Hello, hello. How's everyone doing? We will start in another minute. Let me start local recording. We also fix the quality here. Something is up with the local recording quality.
I think this is 9,000, 10,000, 12,000. Everything else should be fine. Videos, 1980. Right, I think we're good. Start recording.
## [01:00]
Let me just check how much storage I have on my machine. I think I have enough. There we go. Hello, hello. How's everyone doing? Interesting. And mildly easy class today. Primarily only for beginners.
But I'm hopeful. Most people know the syntax of JavaScript and hence we might just do async JavaScript today as well. These are the official slides. I'm hoping we can finish everything today even if it's a longer class.
Or if it feels a little jarring, then we'll go a little slow. And what we'll do is we will finish half of this today. We'll do async JS next week. But I'm hopeful.
## [01:30]
You guys are, you know, pretty smart. And this should be doable in OnePlus. That way we can do non-manipulation next week. And then we get into the interesting bits the week after.
So could you open these slides? Let me also share my screen here. And how many of us already know all of this? Maybe not all of this. How many of us know up until this point?
What are functions in JavaScript? Actually the whole thing. How many of us know everything that's written on the screen? That includes callbacks, which is the more difficult bits.
Async, await maybe, not promises yet, but some intuition towards promises. And the architecture of JavaScript. Have you gone to this website before?
## [02:00]
Do you understand what the call stack is? What is the event loop? I'll do a poll. And based on that, we'll decide the pace of the class.
Do you already know everything that's mentioned on the screen? Yes or no? Do we already know? Async, JavaScript, the architecture of JavaScript engine.
So that's a 60% no. Sorry, 50% no. 60% no, yeah. So we'll go slow. We'll take it step by step. But still, 40% already know this, which is pretty cool.
I would like to give you guys an assignment for the 40% before we start.
There are some assignments in the last week class. There would be more. Let me quickly talk to Rahul and see.
## [02:30]
Let me share another assignment in a bit, in like the next 10 minutes, in the middle of the class.
For people who think this is very easy, or you can drop off and, you know, I'll put the assignment somewhere, you know, in Discord, I guess.
You can try to do just the assignment. It's not, the JavaScript is not just on JavaScript. The assignment is not just on JavaScript. It's on a few more things.
But if you know this much, I'm hoping you also know Express, MongoDB, Prisma, SQL. The assignment will be on that.
Everything that's mentioned over here is probably the first three months of the school in one class. I repeat, three months for a complete beginner, squeeze down into one class.
## [03:00]
I think that's how it should be. I think, you know, for this online cohort, we expect people to be, you know, a little more actionable and not very hand-holdy.
A lot of practice you should do in the upcoming week. And if you're able to understand everything, that's, you know, three months of a sprint or, you know, whatever.
The tuition fee of 100x divided by two in a small, you know, single two and a half hour class, if you can, you know, digest all of this very quickly.
For beginners, it's usually a little hard, but I think if you practice, you'll be fine.
We kick things off with the basics of JavaScript. It's a JavaScript 101 class. JavaScript is the primary language in which you'll be writing most of your code.
Probably 99% of your code will be JavaScript, 1% will be CSS. It will be TypeScript, it will not be JavaScript, but TypeScript is a very easy curve if you understand the very first language.
## [03:30]
This is JavaScript. It will be very easy to digest if you've done coding in a different language, that is C++ or Java for, you know, BSA.
If you have not done any coding, it will be a slightly harder class. We will kick things off.
Web development, but we're learning, you know, in this specific part of this cohort, web development or, you know, full stack development,
involves writing a lot of HTML, CSS and JavaScript code for websites, for the front-end.
If you've heard of React, if you've heard of NextS, if you've heard of Pastro, all of these frameworks involve you writing JavaScript for the front-end.
We're just focusing on the front-end, let's say, in this class, even though we do a little bit of back-end also.
But generally, when you're doing a web development, and if you're doing it in the months back, then for everything, you need to write a lot of JavaScript code.
## [04:00]
Historically, and even today, to some extent, browsers only understand HTML, CSS and JavaScript.
That's the very first, you know, beginner intuition to make, even you open a browser, open any website on the internet.
It could be as something as, you know, complex as Google Maps or, you know, Google.com.
Something as complex as a website like this, which is a search engine or chatgpd.com.
Most of the website code at the very least, not most, almost all of the website code, the front-end code, the website that you see,
is three languages, HTML, CSS and JavaScript.
You can confirm that by going to Google.com, right-click, I repeat, go to Google.com in your browser, right-click, click on Inspect.
And when you click on Inspect, you will see a bunch of what are called Chrome Developer Tools, I repeat.
## [04:30]
Right-click, click on Inspect, open the Chrome Developer Tools tab.
For some of you, it will open at the bottom like this.
For some of you, it will open on the right, like it was open for me.
You can click on the Network tab over here and refresh the page.
Only to see a bunch of requests that go out, a bunch of files that we get from a server.
The first file we see over here is a HTML file.
It's a very complicated HTML file, but it is indeed an HTML file.
The second file we see over here, you know, it's a bunch of, you know, font data, so that's probably CSS.
A JavaScript file.
## [05:00]
What is the Wof2?
It is a font file.
This is a static, again, a lot of JavaScript.
Even though the syntax or the extension doesn't say .js, this is a lot of JavaScript code that is written over here.
What is this one?
A lot of CSS that is written over here.
What is this one?
A bunch of, this looks like HTML, but I would think this is HTML inside JavaScript or something else.
This is probably just some variable or probably some partial JavaScript, I would assume.
No preview over here.
Keep going down.
There's something else, ignore what this is.
These are API calls.
## [05:30]
But most of the things that you see over here, at least initially, a bunch of hundred things happened later.
But the very first request is a request to an HTML file.
A lot of code is JavaScript.
A lot of other requests go out, but a lot of these requests aren't, you know, files that are coming from the server.
The files that are coming from Google, when you go to google.com, are HTML, CSS and JavaScript files.
We understand, hopefully, HTML and CSS from the last class.
Today, what are we learning?
We're learning JavaScript.
If you open google.com, what shows up over here is a combination of HTML, CSS, JavaScript, and of course, a bunch of images.
This, for example, is an image.
This h-avatar that you might see might be an image, might be something else.
Might be a div, you know, with h written in the middle.
Or this thing that you see over here is an image, this thing that you see over here is an image, so on and so forth.
## [06:00]
Any website that you go to, HTML, CSS, JavaScript, three things that you need.
The most complicated website you can look at today, its front-end, its structure, you can recreate using HTML, CSS, and JavaScript.
You don't need a fourth language, that's what your browser understands as well.
If you write some C++ code, you can't execute it inside the browser.
There are ways to do it, but 99.9% of the websites will not execute C++ code or Java code or Rust code or Golang code inside the browser.
The browser will only understand HTML, CSS, and JavaScript, three files.
A few call-outs for people who already know some languages, you might have heard of React or Next.js.
They are frameworks.
Your browser doesn't understand React, it understands HTML, CSS, JavaScript.
## [06:30]
Whatever code you write in React or Next.js, in the end spits out HTML, CSS, and JavaScript that your browser does understand.
So, React isn't something that's built into any browser, it is not part of a browser spec.
If today you are creating a browser, you will not write code to understand React or Next or any new framework that comes today.
You will only write code to understand HTML, CSS, and JavaScript and render file.
When you run your C++ code on lead code, if you have gone to leadcode.com, tried a few, you know, DSA problems, when you click on submit.
The C++ code does not run inside your browser.
I repeat, the C++ code is not being executed on your machine.
The C++ code goes somewhere else and it executes in some other server.
## [07:00]
And if you get a TLE or a wrong answer or an accepted, this response is coming from a server.
It does not run in your browser.
If you turn off your internet and try to submit on lead code, it will not work.
What does that tell you?
It tells you, when you submit on lead code, your browser isn't running some code to execute that C++.
It is supposed to go somewhere.
And if your internet is shut off, it can't go over there, which is why.
That is another thing that tells you a C++ code does not run inside the browser.
If someone asks you in an interview otherwise, what all languages does your browser understand, interpret?
Your answer is HTML, CSS, JavaScript, and WebAssembly.
Now this fourth thing is something more important and allowed inside browsers.
A lot of languages like Rust and C compile down to WebAssembly.
## [07:30]
What is WebAssembly?
Do we understand assembly?
Your C++ code generally compiles down to assembly, which is what your operating system can understand, interpret, and run.
WebAssembly is some code that you can write in this language.
And compile it down to WebAssembly.
Your browser can understand this.
And in some specific use cases, for example, if you are doing background removal on Google Meet.
If you go to googlemeet.com and select, you know, I want to remove my background.
I want to create a fancy background behind me.
The background removal process runs in a web worker.
And a lot of times that code is written in other languages like Golang or C, and not written in JavaScript.
That background removal process is happening using WebAssembly.
## [08:00]
So there are ways to run C, C++ in some minute specific use cases.
Other than that, mostly your browser only understands three languages.
We have understood two of these languages.
Today, we are understanding three, the third one.
Before we proceed, we'll do one thing that brings Replit down every time.
I'm hoping most of you have Node.js installed locally.
If you don't, which is fine.
For the people who do, do not follow these steps.
For the people who don't,
you are coding for the first time.
Then please go to Replit.
That's Replit.com.
Go to Replit.com.
Sign up on Replit.
As soon as it starts.
And then we'll see what the next steps are.
For everyone else, hopefully you have Node.js installed locally.
## [08:30]
If you don't, do it after the class.
Today, let's do it on Replit.
There's a third way to write some JavaScript and test some JavaScript.
The practice that we're doing today.
You can do either on Replit if it opens.
Seems like it is not opening for me.
Or you can do on your own machine using Node.js,
which is a slightly tedious process.
So let's not get into that today.
Or you can right-click.
Click on Inspect.
Open Console.
Write Clear over here.
Press Enter.
Sorry.
Write Clear and then bracket open bracket close.
I repeat.
Clear.
Followed by bracket open bracket close.
## [09:00]
Press Enter.
You can also write some JavaScript code over here and run it.
Hopefully, Replit starts.
Actually, it isn't starting for me.
It did start for me.
Let me quickly create an account on Replit.com.
I would urge you to do the same.
If you want to have a smooth process, like smooth class today.
And if you don't already have Node.js installed locally.
If you have Node.js installed locally, you know what to do.
And you're probably good to go.
Oh boy.
Let me try with a different email.
Keeps asking me to verify.
Okay.
Let's try.
Actually, I have to log in and not create an account.
Maybe login works.
Let me try another email.
Okay.
Indeed worked.
I have logged in and not create an account.
Maybe login works.
Let me try another email.
Indeed worked.
I have logged into Replit.
I would urge you to do the same.
Now, comes the slightly more complicated process.
Click on create app.
## [09:30]
Okay.
Let me try another email.
Indeed worked.
I have logged into Replit.
I would urge you to do the same.
Now, comes the slightly more complicated process.
Click on create app.
Okay.
Let me try another email.
Okay.
Let me try another email.
Let me try another email.
Indeed worked.
I have logged into Replit.
I would urge you to do the same.
Now, comes the slightly more complicated process.
Click on create app.
Okay.
Okay.
Let me try another email.
Let me try another email.
Indeed worked.
I have logged into Replit.
Click on create app.
Oh boy.
These guys.
Apps.
Click on apps.
## [10:00]
Click on create.
Oh boy.
So, the thing is Replit seems to have changed everything.
It seems like it now is a very complicated UI that doesn't let you create fresh code.
So, what I would urge you to do now is chuck Replit.
We don't need Replit.
Open google.com.
I repeat, open google.com.
Right click.
Click on inspect.
Click on console.
Make it very big.
And let's write all of our code over here.
Repeat.
Where are we writing our code?
We're writing our code in.
Right click.
Inspect.
Click on console.
## [10:30]
You have a code looking.
Or, if you have Node.js installed locally, then you can open your code in.
Cursor, I hope all of you already from the last class understand, you know, how you can
open a folder in Cursor or in VS Code.
So, open your terminal.
Or, you know, open your file, whatever.
Create a new folder here called, you know, I'm calling it Class 2 because this is a second
class.
How am I creating a folder?
Using the terminal being fancy, but you can always open a folder over here.
Right click and create a new folder.
And I'm going to open this Class 2 folder in my Cursor.
You can open it in VS Code, Cursor, NeoWim, Antigravity, whatever your poison is.
I have opened a fresh folder in VS Code, sorry, in Cursor.
## [11:00]
And I'm going to click over here on the plus file icon and write index.js.
What did I do?
I wrote index.js over here.
Now, this is a JavaScript file open inside VS Code, just like in the last class.
We created, if you remember, an HTML file.
In the last class, if you remember, we created a CSS file.
Today, we are not doing HTML or CSS.
We are doing JavaScript to have a JavaScript file here.
Now, the problem is, we will write a lot of JavaScript code here.
For example, this is the simplest JavaScript code that you can write, console.loghi there.
## [11:30]
To run it locally, you have to open the terminal and run node index.js.
The problem is, you need to have node installed on your machine.
How did I open the terminal?
You can click on file, new terminal somewhere here.
Or you can just press command J or control J.
To open the terminal, press command J or control J, node index.js.
You can either write it here or you can write the same code over here,
but it's a little hard to interpret it here.
I would suggest you have the local setup ready.
How do you install node.js?
Install node.js on Mac or Windows or whatever your machine is.
Go through these steps to install node on your machine.
## [12:00]
I am going to now ask everyone if everyone is ready with this setup.
And I hope you are.
Hopefully, most of you are ready with this setup.
Only if 90% or 92% are ready with this setup.
I'll just proceed with this.
Otherwise, I'll wait a bit until you guys install node.js locally.
Are we ready with this setup?
Yes or not?
Do we have this cursor VS code open?
Oh no, no.
A lot of people.
So, 80% are good to go.
20% go here.
Playground.
For the 20%, go over here.
Hopefully, that's...
There we go.
## [12:30]
For the 20%, just go to jsrun.app/play.
You will see a few ads today, but I think that is fine.
This is a much better version of Replit.
Why?
Because you don't have to sign in and it immediately works.
For the 20%, go over here, write the code.
For the 80%, write the code over here.
This is where we will be writing our JavaScript code and understanding the syntax of JavaScript.
Before we do the following, either install node just locally, I have done it.
Or go to this website, which is runjs.app/play.
I will write my code here.
You should write it with me.
When we want to execute our code, we will click on this play icon and it will execute our code and give us some output.
Let's kick things off with some properties of JavaScript.
Before we write any code, some high-level properties, questions that might be asked.
## [13:00]
Every language comes with its unique set of features.
There is always a question as to should you use JavaScript or should you use C or should you use C++ or should you use, you know, Golang.
Let's talk about the features of JavaScript.
The first one is JavaScript is an interpreted language.
Random term I am throwing at you.
Interpreted language or more technically, it's called just-in-time compilation or JIT language.
But this means it is excluded.
Sorry, it is executed line by line at runtime by the JavaScript engine in the browser or in the server environment.
This is a slightly complicated term to digest, but let's go through it again.
JavaScript is an interpreted language.
## [13:30]
Now, there are two high-level types of languages.
Compiled languages or interpreted languages.
C++, Rust, Golang are compiled languages.
Python, JavaScript are high-level.
There are some subtle differences between the two, but generally they are interpreted languages.
What does that mean?
That means when you want to run a C++ file, you first convert this file to a binary, which means a file that you and I can't read.
Like it has a bunch of zeros and ones.
It ends with .exe, let's say.
And then that .exe file you run.
So there's a lot of checks that happen in this step of compiling your C++ code, converting your high-level C++ code that you've written into something that the browser can, or you know, sorry, the machine or the CPU can understand.
## [14:00]
There is a compilation step.
If you've ever written C++ code, you might remember here after you write your C++ code.
The first thing you do is, you run this.
g++ a.cpp -o out.
You run this command to convert your C++ file to a binary file.
And you can write i out or out.exe, whatever you want to write.
And then you actually run the ./out binary.
In my case, there is no a.cpp file, which is .exe, but if I write a C++ file, I first compile the C++ file, and then I run the C++ file.
In case of JavaScript, that doesn't happen, which basically means, let me open, you know, this is a JavaScript file, let me also create a main.cpp file.
## [14:30]
If I write some C++ code, and if I write some, you know, whatever, JavaScript code, there is a subtle difference in how both of these languages run your code.
In case of C++, I will compile this code into a binary.
So I will run, I will open my terminal, I will run this command, g++, main.cpp -o out.
I have to probably include something here.
## [15:00]
I forgot, stdio.h, probably not enough.
Which one is it, guys?
How do you import Cout?
Where does it come from?
I'm sure someone knows here.
Iostream, thank you.
Iostream.
Iostream.
Here is me writing some C++ code.
Here is me compiling that C++ code.
This command compiled my C++ code.
Here is me running that C++ code.
The C++ code when I ran, it outputted something called hi there.
You might ask Sakirath, what is this C++ program?
## [15:30]
It is a program that when you run, it prints hi there on the screen.
These are called hello world programs, the first program you should write.
If you're ever learning a new language, it is a futile and useless program and I agree.
But in the end, what is a game?
A game is basically when you run the game, you see a bunch of visuals, right?
Now those visuals are small pixels, people walking, whatever.
Mini-mini-siam, it's some person that's shooting.
In the end, it's something that's outputted on the screen.
And I've created a very small, I wouldn't even call it a game, but a simple program that
prints hi there on the screen.
But the thing to know is in case of C++, it took me two steps.
In case of JavaScript, it will take me one step.
I will simply run node index.js.
## [16:00]
And when I run this, it prints hi there and hello on the screen.
Here I've written the greeting message twice, but hopefully you get the idea.
One single command prints two things.
Two commands finally prints the one thing.
Why is that?
C++ is a compiled language, JavaScript is an interpreted language.
What does it mean to be interpreted?
It basically means, when I run node index.js, is when it starts to compile the language line after line.
This code starts to run, empty line, empty line, empty line.
This console.log.hyder is compiled just in time.
Which means, when it comes to code, it becomes 0s and 1s.
It becomes a small binary.
At that point, this got converted to assembly and actually ran on the compiler, just in time.
## [16:30]
Compilation compared to the very big file compiles once and then runs once.
Which one is better, which one is worse?
Why would you choose this over this?
There are pros and cons to both of them.
We'll read through them very soon.
The pros are, there is one less step to do before running your code.
You don't have to do two things.
You don't have to first run command number one.
Then run command number two.
If you're quickly debugging, writing code again and again.
You run a command, it runs.
You run a command, it runs.
Versus, compiling C++ code takes, you know, as you saw, some time.
It took like 300 milliseconds, 400 milliseconds.
Versus JavaScript, immediately runs.
But does it?
When I'm running JavaScript, it is also slowly, slowly compiling, right?
It is just compiling line by line.
This is compiling once and for all.
## [17:00]
So it's not necessary.
This compilation step is, you know, making you slow.
It's just doing it .
JavaScript is doing it, you know, one after the other.
But there are some downsides of JavaScript.
Upside is slow, you know, as a developer, very easy to run.
Downsides are, number one, performance overhead.
In case of C++, you compile your code once.
And if you're running it 100 times, that 100 times will run very fast.
Why?
It is already compiled.
It will run really fast if I run this again and again.
Is there any compilation happening when I run it?
No.
It is already compiled.
It is simply running, running, running, running.
Versus, if I run no index or chess.
Every time I run it, I run it.
## [17:30]
It's first taking this JavaScript high level language, compiling it to low level and running it.
It is doing a lot of compilation during runtime.
And hence, it will, of course, be slower.
Because the compiler does a lot of checks before it actually converts it to binary and runs it.
They're happening when I run this and press enter.
Versus in case of C++, compilation happens once.
One time, it took a lot of time.
In case of Rust, compilation takes very long because it's a very strictly written language.
It has thousands of checks.
So sometimes it takes two minutes to compile a Rust program.
That is one of the biggest downsides of Rust.
Why?
What?
It takes a lot of time to compile compared to C++ Go.
Because of how the language and the compiler is written.
But the upside is, when you finally run it, those checks are not rerunning.
## [18:00]
Versus in case of JavaScript, they are rerunning.
Which is why generally compiled languages are better.
And you might have heard C++ Go are better for your backend compared to JavaScript or Python.
The second thing about JavaScript is, it is dynamically typed.
It is dynamically typed.
Which basically means, there is no concept of types in JavaScript.
I repeat.
Types we will have to understand first.
But if you look at this C++ code that is written on the screen.
If you've done C++, hopefully you understand it.
If you've not done C++, then this C++ code that I've written on the screen.
What it says is, we don't have to understand C++, but high level.
There is something written at the top int main.
## [18:30]
Ignore, you know, this line, last line and this.
This is the crux of our code.
And in this crux of my code, I am defining what's called a variable.
Now, if you're going to the DSA classes, hopefully you already understand what a variable is.
Something whose value changes through the program.
But in this case, I am not just changing its value.
I am also changing its type.
This is me changing its value.
One say 2Gardia.
Two say 3Gardia.
But if I assign it to a boolean or a string, I am not just changing its value.
I am changing its type from an integer to a string.
That is not allowed in C++.
That is allowed in JavaScript.
In JavaScript, if I write the same code, it does run in JavaScript.
## [19:00]
If I write this code, variable a equal to 1.
Assign the value 1 to a variable.
Notice, I don't specify its type.
I don't say it is an int.
Or it is a string.
Or it is a double.
Or it is a boolean.
I don't specify that.
I simply say variable a is 1.
Now, I can change it to a string, a boolean, whatever I want.
This code will run.
This code won't run.
Let's see.
Let's compare.
Does the C++ code run?
And does the JavaScript code run?
If I run node index.js, it does run.
It prints true on the screen.
Which is what this should do.
Because a variable is assigned the value 1.
## [19:30]
It is changed to a string, changed to a boolean.
And then the final value that it stores is the boolean.
What is a boolean?
True or false.
That is what a boolean is.
Something that takes only one of two values.
True or false is what a boolean is.
The C++ program won't even compile.
When I try to compile it, it says assigning int to an incompatible type.
On star 6.
It is saying,
You are converting an integer to a character array?
Not at all.
Is this a good thing or a bad thing?
C++, strongly typed.
JavaScript, dynamically typed.
Which is better?
Debatable.
Very highly debatable.
There are benefits to both.
But generally, again, this is better.
You should have strict types in your code bases.
## [20:00]
And this is exactly why.
TypeScript was introduced.
TypeScript provides you some of these static type checks.
We will come to them when we reach the TypeScript section.
But JavaScript itself is dynamically typed.
It does not matter.
You can change one variable type throughout the program.
It will not erupt.
The third very core problem with JavaScript is that JavaScript is single-threaded IP.
JavaScript is single-threaded.
Now, this is a slightly complicated term.
Single-threaded.
It involves, you know, another term which is related to operating systems.
High-level pay.
Your machine that you might have bought.
For example, I have a Mac machine and my Mac machine has, let's say, nine CPUs.
CPU number one, CPU number two, so on and so forth.
## [20:30]
When you buy a machine, you decide or, you know, you pay based on the number of CPUs you're using.
If you have a lot of CPUs, you pay more.
If you have less CPUs, you pay less.
The point of a CPU is that one CPU at a time can only run one program.
The point of the CPU is one CPU at a time can only run one program.
What does it mean to run a program?
This.
When I run node-index.js, when I run, you know, ./out, it is running on one of these CPUs.
If I'm running thousands of things on my Mac, if all of the CPUs are occupied, then if I run this, it will not run.
That is the job of the operating system.
If there are 100 applications running on a machine, for example, I have OBS, Zoom, VS Code, Postman, Brave, a lot of these applications open.
## [21:00]
Let's say 100 applications.
Every application gets some time on some CPUs.
Zoom might be, you know, spending 10% of the time on this CPU, 20% of the time on this CPU.
There might be another one that, you know, let's say I started to play GTA on this machine, GTA 6.
Then 1, 2, 3, 4, 5, 6.
All six CPUs might just be running GTA.
So it depends on the kind of program you have written.
And if you really want to see which CPU you are using, there is this utility called Htop that I don't have on my machine.
But I should add because it's a new Mac.
But if you run top, it will tell you what process, for example, in my case, Zoom is using, you know, 35% of one of the CPUs.
Windows server, which I don't know, this is, I should probably stop it, is using 51% of one CPU.
## [21:30]
One of these CPUs is being used by this specific process.
OBS, where I am recording, is using 26% of the CPU on one of these CPUs, 26% of one of these CPUs.
That changes, but overall, it's running 26%.
The problem with JavaScript is that it can only run on one of your CPUs.
Because it is single-threaded.
Now, what is a thread is a whole different discussion that we can get to later.
But one term is single-threaded or multi-threaded.
JavaScript, single-threaded.
Rust, C++, Java, Golang, multi-threaded.
Rust, C++, Java, Golang, multi-threaded.
JavaScript, PHP, single-threaded.
This is one of the downsides of these languages.
## [22:00]
If you have a very big machine, if I have a very big machine also.
For example, my Mac is a 9 CPU machine.
If I run some extremely expensive CPU tasks on it.
Like find the sum from 1 to 20 million.
Or find the sum from 1 to 100 million.
Unfortunately, JavaScript will only be able to occupy one CPU.
Irrespective of how big the machine is.
But if I write my code in Golang, C++ or Rust.
And I write it the right way.
I repeat, I write my code in the right way.
In the right way.
Then I can actually do this 9 times faster.
This arithmetic of finding the sum from 1 to, you know, very big number, let's say.
I can do this arithmetic very fast compared to JavaScript.
If I'm writing multi-threaded code in Rust, C++, Go.
## [22:30]
That is why you might want to, you know, prefer these languages over these.
We'll probably do some discussion and, you know.
You should probably ask, you want to chat CPTK.
Show me the difference between the single-threaded code of JavaScript and multi-threaded code of C++.
Try running the JavaScript code and compare its performance to the Rust code.
There is a slide that I can point you to as well.
Called performance benchmarks that you can look at.
To actually compare this.
I don't know if it's here.
It's probably not here.
But I will point you to it.
In a second.
## [23:00]
There you go.
Here is a nice comparison between three languages.
Node.js, Node.js and Bun.js are both JavaScript.
But they're different interpreters.
Golan and Rust.
Try to go through these slides.
If you want, it's a good video here.
That I can also post as an offline video, a recorded video.
Where you'll actually see the performance differences between these languages.
So JavaScript is not the best language, long story short.
For you're running a bunch of these things.
Or you're running any backend application.
It shouldn't be your first choice.
A lot of times it is your first choice.
Because it's just very easy to write JavaScript code.
Compared to other languages.
Lastly, there's another concept of garbage collection.
Which is, you know.
Related to something called memory management.
High level.
As you see over here.
## [23:30]
I am writing a bunch of these variables.
I might write 20 variables and 100 variables, 1000 variables, 10,000 variables.
All of these variables are taking up some space on my random access memory.
The RAM of my machine.
From time to time, these need to be cleared from the RAM.
If A variable is not beyond a point.
During the execution of the program.
If the A variable is not needed.
It should be removed from the RAM.
So that the RAM becomes empty for other programs.
That is done through different ways on different languages.
In case of JavaScript, it's done through a garbage collector.
And garbage collectors are generally slow.
There are many ways to do memory management.
There is one way called using the garbage collector.
Which is what Java and JavaScript do.
There is a manual way which you usually do in C and C++.
## [24:00]
And there is a very specific Rust way.
That you know, we can get to when we reach Rust in Solana.
But this is again one of the downsides I would say.
The garbage collector does make JavaScript and Java slow.
Compared to Rust.
Which you know, does not have a garbage collector.
And compared to C++.
Which also doesn't have a garbage collector.
But here a lot of the onus of memory management is on you.
Here the onus of memory management is on the Rust compiler.
I have said a lot of things here.
For example, memory management.
But memory management basically means.
What variables should exist on your RAM right now.
What variables can be cleared from the RAM and removed from the RAM.
That is what memory management is.
And where in memory should you read data from.
Where in the RAM should you write data to.
That's what memory management is.
## [24:30]
Specifically, clearing the memory.
JavaScript uses the garbage collector.
Garbage collectors are generally slow.
Conclusion.
Is JavaScript a good language?
Yes and no.
It is a beginner friendly language.
It has a lot of performance overhead.
Compilation is not just-in-time compilation.
Interpreted language is.
It is generally slow based on how the runtimes are written right now.
How Node.js is written right now.
It has a garbage collector that makes it slow.
It doesn't have type checking.
BUN is trying to solve a lot of this.
This slide aged well.
Last year I said BUN is trying to solve a lot of this.
I was very bullish on them also.
They got acquired by Ananthropic.
About $250 million.
One company.
That tried to make JavaScript better.
By making it faster.
TypeScript is a very heavily used language in BUN.
## [25:00]
But TypeScript goes to Microsoft.
Microsoft created TypeScript.
But BUN created a faster compiler for JavaScript.
Faster runtime for JavaScript.
And you know.
There were a lot of efforts at least.
Until last year to you know.
Make a better JavaScript runtime.
What is a JavaScript runtime?
We will come to.
But generally.
If you have the choice.
And if you are building the most optimal trading algorithm.
You will not write it in JavaScript.
These were the properties of JavaScript.
The conclusion was.
It is not the best language.
Maybe.
Why is it still used?
Because unfortunately.
Most software today is written in either JavaScript or PHP.
Unfortunately.
These are the two popular languages.
These are easy to understand.
Most software is written by early developers.
Easy to hire.
## [25:30]
Java.
JavaScript.
Maybe Go.
And then PHP.
Are the primary languages in which most software is written.
Which is why you learn these languages.
Alright.
We keep things off with the syntax of JavaScript.
Syntax.
What code do I write.
To achieve something.
Antame.
What do I want to do.
Using JavaScript.
I want to make.
A website like ChatGBT.
Using JavaScript.
I want to make a website like Hanjes.
Using JavaScript.
I want to make a website like Golang.
You will have to write some code.
The code that you write.
Building blocks are known as the syntax of a language.
I repeat.
This is known as the syntax of a language.
The first thing.
That every language has.
Not just JavaScript.
Is this concept of variables.
The name itself is giving away.
## [26:00]
What a variable would be.
Variables are used to store data.
If you are making something like google.com.
You are going to write a search query here.
You will search for you know.
How tall is her kirath.
That thing.
That string.
Is called a variable.
Because it is changing.
I can type anything random over here.
Whatever I write.
Is stored in a variable.
These are what.
Variables are.
You create many variables.
The way to create a variable is.
Using three different syntaxes.
In JavaScript.
The first is.
The simplest and the oldest one.
Variable.
Something equal to something.
For example.
What did we write.
Variable.
A equal to one.
## [26:30]
And then I changed the type of this variable.
And the value of this variable.
To something else.
Something else.
How do you do it in C++?
This is how you define a variable in C++.
Notice.
You actually give it a type in C++.
You write.
Int a equal to one.
In case of JavaScript.
You don't give it a type.
You simply write.
Either.
Variable a equal to one.
Or.
Let.
A equal to one.
Or.
Const.
A equal to one.
Three ways you can write a variable in JavaScript.
What is the difference between the three.
Variable is what was originally supported up until.
You know.
Let's say 2013, 2014.
Uske baad.
There were.
Two new types.
## [27:00]
Two new ways to create variables.
Let and const.
Which are generally the ways you use today.
In any code base that you look at.
You will rarely if at all.
Ever see this syntax.
It is the older way.
It is not used anymore.
There are a bunch of downsides.
And it's a very popular question.
Should you use let.
Should you use const.
What is the difference between the three.
Answer is.
You should use let and const.
If there is a variable.
That is going to change.
Through the life cycle of the project.
Then you write.
Let.
Variable name.
Equal to something.
If there is a variable.
Whose value is not going to change through the program.
So something like.
This.
It should be defined as a constant or a const.
If there is a variable.
Whose value is going to change.
## [27:30]
It should be defined as a let.
You should almost never use.
Variables or where.
First assignment.
Create a variable for each of the following.
Your favorite color.
Your height in centimeters.
And whether you like a pizza or not.
Use appropriate variable declarations.
Let where a const.
Try to log these variables.
Using console.log.
So what are the three things you have to write.
Number one.
Your favorite color.
What is my favorite color.
It is black indeed.
So what will I write.
Let.
Color.
Equal to black.
What is the second thing.
My centimeter.
My height.
Height in centimeter.
Is 176.
I think.
## [28:00]
Or 182.
Whatever 510 translates to.
I'm not very tall unfortunately.
And whether you like pizza.
So you know.
Let.
Like pizza.
Equal to.
I would say.
I do like a pizza.
The answer is.
You don't like a pizza.
You can write false.
Now the.
Second thing over here.
Should not be a string.
Should be a number.
Height can never be a string.
You can always store a number in a string.
You can always store a boolean.
In a string.
But.
Should you do that.
And.
You know.
Why should I not do this.
I will make everything a string.
I will make everything a string.
Why should I.
Make this.
A number.
## [28:30]
And this.
A boolean.
The answer is.
In our class from Solana.
This year.
This last week.
What did we discuss last week in Solana.
We discussed.
Charger.
Assignment.
There we go.
The assignment is here.
I will.
Send it to myself.
On where.
Okay.
Give me a second here.
Let me quickly get the assignment for everyone.
The assignment.
Is coming.
So let me answer this question.
The answer is.
Okay.
This only takes one bit.
To store.
This only takes 32 bits.
To store.
The height variable.
If you are using.
If you are writing a number.
Versus strings can be really long.
## [29:00]
And you know.
The size is variable in memory.
That's the reason why.
You should give the right types.
With that.
Give me a second here.
Let me send the assignment.
For all the advanced people.
So they can.
Just do the assignment.
I will open WhatsApp.
Hopefully everything is off screen.
I will.
Open WhatsApp.
I will copy.
Basic assignment.
For selling API.
So difficult people.
We will do this.
I will copy.
Basically.
The assignment.
For selling API.
So difficult people.
We will do this.
I found the difficult assignment.
Let me.
There we go.
## [29:30]
Reopen.
Zoom here.
Share my screen.
And for all the advanced people.
For the 40%.
Here is.
Pretty solid assignment for you.
The goal should be.
To code it without AI.
I repeat.
Don't use AI to code it.
Time bound yourself to two and a half.
To three hours.
Then there are tests.
That I can share on Discord.
Run those tests.
And see how many that you got.
All right.
Defining the variable.
Have I pasted the thing I have?
This is the assignment.
Slightly more advanced assignment.
All right.
These are called variables in JavaScript.
Colang.
Every other language.
Data types.
There are four common data types.
That you would use.
Numbers.
## [30:00]
Strings.
Booleans.
Actually these are three.
And then there are more complicated types.
That maybe you have learnt in DSA already.
That include.
Arrays and objects.
We will get into.
Arrays and objects later.
But I'll be clear.
Hopefully we understand.
There are three types.
Numbers.
Strings.
And Booleans.
Doing all of this.
This is just going over my head.
The answer is.
Any code base you open.
You are going to write.
And create a bunch of these variables.
This is a very common statement.
In most programs.
Why they become useful.
Why do you need a variable.
If you have done DSA.
You already know.
If you have not done DSA.
Then you have to bear with me.
Data types.
## [30:30]
Three types of data types.
There is.
One more complex type.
Called areas.
But we will get to eyes.
In a bit.
Before that.
We move to operators.
There are.
Many operators.
The simpler ones.
Are the arithmetic operators.
In any language.
They exist.
They look the same in every language.
You can add two variables.
You can subtract them.
Multiply them.
You know.
Divide them.
There is the.
Is equal to operator.
That is using if statements.
Once we reach a file statements.
You understand it.
There are logical operators like this.
For example.
A double and would be.
Resolved to false.
And then.
## [31:00]
There is this concept of.
Functions.
I am hoping.
All of you have done this.
In the.
All of this was already shared.
Very simple.
Are we good to go?
Yes.
You know.
It's like.
95% understand.
Great number.
Operators.
Hopefully.
As you write code.
You will understand it more.
But functions become the first.
Slightly more complicated part.
If you have not done them before.
Functions.
Are used to.
Group.
Logic.
Together.
I repeat.
Some and statements are there.
And you are rewriting them.
Three.
## [31:30]
Four.
Five.
Six.
Ten times.
It makes sense to create a function.
To encapsulate that logic.
Code.
Let's understand this with.
A little bit of code.
Functions are very important.
Because unless you understand functions.
You will not understand.
Functional callbacks.
Which are very important.
So let's say.
I was writing some code.
To find the sum from.
One to hundred.
I repeat.
What is the code.
That will find the sum from.
One to hundred.
This could be the first assignment.
For everyone.
We cannot share that assignment.
Because we have not learned.
For loops yet.
To.
Say.
Hello.
## [32:00]
To a variable.
Hello.
Name.
Variable.
First name.
Equal to.
Hakirath.
This is me.
Defining a variable.
First name.
This we already understand.
We understood.
You know.
Variable instantiation.
How do you create a variable.
We said.
We should not use.
Where.
You should use.
Namaste.
To the same guy.
And then say.
You know.
Shikal.
Or you know.
Something like.
I don't know.
Something like this.
You give them a bunch of greetings.
Including you know.
## [32:30]
Very nice.
Sick greeting over here.
What if.
You have to do this for.
Multiple people.
Abhi.
What would this code.
Print on the screen.
Can you guess.
If I run this.
What do you think.
It will print.
Hello Hakirath.
Namaste Hakirath.
And the.
Sick greeting for Hakirath.
But what if.
I want to do this for.
Another person.
For Raman also.
Three times.
Okay.
If I run this now.
Three greetings for Hakirath.
Three greetings for.
This needs to be.
First name one.
For the second person.
Not the first person.
If I run this again.
Three greetings for Hakirath.
## [33:00]
Three greetings for Raman.
Now you have to do it.
For a third person also.
This is where.
Things get.
A little ugly to look at.
Let's say the next person's name is.
You know.
You will change the variable name.
You will create a new variable.
You will log this greeting.
For the third person.
If I run this.
I see three greetings for the first.
Second and third.
The problem is.
My code became really long.
Here called.
Don't repeat yourself.
There is a.
General rule framework in.
Computer science.
Called the dry rule.
Or don't repeat yourself rule.
Which states the same code.
Don't repeat the code.
Am I repeating the code?
Yes I am.
Are very similar to these three lines of code.
Are very similar to these three lines of code.
## [33:30]
Which is why.
It makes sense to put them inside.
A function.
It makes sense.
To put them inside.
A function.
What is a function?
A function.
Has a name.
Let's say my function name is going to be great.
It accepts some.
Arguments.
It accepts some.
Arguments.
For example.
The name of the person.
Name.
Of.
Person.
It is supposed to run.
Some logic inside.
These curly bases.
Function.
What happens?
It is a code block.
That is used to run.
Some repetitive task.
## [34:00]
Inside an abstraction.
A repetitive task.
Which I have written three times.
I will run that repetitive task.
Once inside that function.
Sorry.
I will write that repetitive task.
Once inside a function.
Notice.
As soon as I opened the.
Curly brackets.
In class.
In class.
In class.
In class.
As soon as I.
Open the curly brackets.
After this.
The code is not.
At the left most.
It is slightly to the right.
This is called.
Inundation.
In languages.
## [34:30]
Computer science.
JavaScript.
This is called.
Inundation.
Whenever you create a function.
Whatever you write inside.
To make it easy to read.
You put it a little to the right.
I can totally write it like this.
It would still work.
But this is a little more readable.
The function logic.
Is these three lines of code.
And this exists outside.
The function logic.
If I call this function.
Greet.
With the first person.
First name.
And then I call the function.
What is this?
Calling the function.
This function.
I have defined this function.
And now I am calling this function.
Three times.
I am calling this function.
Three times.
Once for the first person.
## [35:00]
Once for the second person.
Once for the third person.
This function.
Accepts an argument.
It runs some logic.
On that argument.
It runs some.
Logic on that argument.
And generally.
Functions also return a value.
For example.
In this C++ file.
This main is also a function.
Notice.
It looks very similar to.
This.
I write function.
Greet.
And one argument here.
It says.
Int.
Main.
And no argument here.
I repeat.
This is also a function in C++.
This is a function in JavaScript.
A function has a name.
## [35:30]
A function accepts.
One of many arguments.
You can accept.
Many arguments here.
I have only had one argument.
A function does something.
On those arguments.
In this case.
Logs that argument.
Three times.
With some greeting.
And a function.
Can.
Return a value.
A function can.
Return a value.
For example.
This is the return.
Type of this function.
What does this function.
Return.
Something like this.
We will come to the return value.
Soon enough.
When we write some more functions.
Abhi ke leh.
I made my code more readable.
I made my code more digestible.
By.
## [36:00]
Writing a function.
And encapsulating.
The repeated logic in here.
The logic repeat ho raha hai.
The logic I have here.
If I run this.
The output is still the same.
But the code.
Is much more readable.
If a new developer comes.
He can read.
Greet function was called for this variable.
So three times log.
Greet was called.
It's very easy for a new developer to read this.
Compared to.
Hele Likha tha.
Which was.
All three of the lines.
Nine lines of code together.
Versus.
This is well.
Well encapsulated.
Especially.
If the number of calls increase.
If you have a hundred such calls.
Or a thousand such calls.
Then.
Writing three three lines of code.
Is much better here writing.
## [36:30]
Just one line of code.
That is why.
You create functions in JavaScript.
That's how you create a function in.
C++.
That's how you create a function in JavaScript.
There are two assignments here.
You should probably go through them.
After the class.
And finish them.
The next thing is conditionals.
Now.
What if.
I ask you to write.
A function.
The argument that is passed.
Which is the age of a person.
Function.
Is legal.
That is supposed to log.
Either.
You are allowed to vote.
Or.
You are not allowed to vote.
Based on if this person is.
Greater than 18 years of age.
For example.
If I call is legal.
With the age of 66.
Then it should print something like.
## [37:00]
You are allowed to vote.
But.
If I ask you to write a function.
Or.
If I call this function with an age of 2.
Then it should print something like.
You are not allowed to vote.
How do you write this code?
We know how to create variables.
We know how to.
Create functions.
We know how to.
Call functions.
We don't yet know.
Conditionals.
What are conditionals?
Based on a condition.
Do different things.
If age is greater than equal to 18.
Do something.
If age is less than 18.
Do something else.
That is.
The way that is.
Achieved.
Is by writing what are called.
Conditionals.
If.
Age.
## [37:30]
Is.
Greater than equal to.
18.
Then.
Run some code.
Else.
Run.
Some different code.
Notice.
Jayse hi brackets kule.
Ek or.
Line aagya aagya mein.
I well inundated my code.
Do you have to do it?
You don't have to inundate your code.
But it is a good idea.
To always.
Inundate your code.
You are allowed.
To vote.
And.
Are.
Wait for it.
Not allowed to.
To vote.
If I want.
I could have also written this code like this.
But this is so hard to read.
Compared to.
This is much more easier to read.
## [38:00]
Yeah.
This is a function.
This is a conditional.
This is what happens inside the conditional.
This is what happens inside the.
Else conditional.
These are called.
Conditionals.
They exist in C++.
They exist in every language.
They exist in JavaScript.
There is also else if statements.
You probably already know what they are.
Generally not needed anywhere.
I am not going to cover them.
But they are very simple.
Feel free to google them.
A function is legal.
Now prints.
The age of 18.
And then.
Not allowed to vote if you are below.
So what do you think this program will print on the screen.
Let's do an exercise.
What will this program print on the screen.
When you run this program.
Sab se pehle.
The control reaches this line of code.
When I say control reaches this line of code.
I mean.
## [38:30]
This line of code.
Begins to execute.
What does this line of code do.
It defines a function.
It.
Understands.
Keh ye ek function ban gaya hai.
It does not.
Call the function.
Jab ye program ran hoga.
Immediately.
The control will not reach this if statement.
In fact.
If I delete these two.
The control will never reach this statement.
The program will start running.
It will register.
Keh ye ek function hai.
It will skip this function.
Move to line number 8.
Nothing is happening.
Line number 9.
Nothing is happening.
The program will exit.
Nothing happens.
Because.
The program is just defining a function.
Not calling it.
It is when I call this function.
## [39:00]
With some arguments.
In this case one argument.
In this case one argument.
Because it only accepts one argument.
Then.
Sab se pehle control reaches here.
Then the control reaches here.
Then the control reaches here.
Then the control goes inside the function.
Jab ye function call hota hai.
To iso control hai.
Function keh andar chala chala.
It feels very weird.
It feels like programs were supposed to go from.
Top to bottom.
Programs were supposed to run from top to bottom.
But that doesn't happen in any language.
There are breaks like these that happen.
If you do a function call.
To ye control yaha ya.
Function register hua control yaha ya.
Function got called.
And hence control reached here.
Is the first person 66 greater than 18?
Yes.
So this got logged.
And then the function exited.
## [39:30]
It did not reach the else statement.
It will either reach this line of code.
Or run this line of code.
Or it will run this line of code.
It will not run both of them.
If age is greater than or equal to 18.
Which is indeed true.
It prints this.
If age is less than 18.
That is true for the second one.
The control will reach here.
If it will fail.
If statement will say.
Yeah age is not greater than or equal to 18.
Control will reach here.
So what do you expect it to print?
You are allowed to vote.
That is exactly what you print.
That is what are conditionals.
Here are some assignments.
You should practice them after the class.
The last thing is loops.
Then I will do a poll.
To make sure.
Again if you have done coding before.
Very simple.
If you have not done coding before.
You have probably done this in DSA by now.
If you have not done this in DSA also.
## [40:00]
Then.
A lot of times.
You have to write.
The same logic.
Again and again.
That is why you use functions.
What did we say?
Functions are used.
When you want to.
Encapsulate some logic.
I need to run again and again.
But there was a problem there.
The problem was.
If you remember.
The code that I wrote.
This is the code that I wrote.
Now let's say.
You want to check.
Does it work?
So I want to check this.
For all ages from 1 to 100.
I repeat.
I want to call this function.
For all ages from 1 to 100.
Just to make sure.
What will I do?
I will first call it for age 1.
Then call it for age 2.
Then call it for age 3.
## [40:30]
Then call it for age 4.
5, 6, 7, 8, 9, 10.
A lot of ages.
The problem is.
This is still a lot of code to read.
There are many lines of code.
When we know.
That we just want to call this.
Again and again.
With 1, 2, 3, 4, 5, 6, 7, 9, 10.
When we know.
This is what we want to do.
Shouldn't there be an easier way?
And indeed.
There is an easier way.
The easier way is.
Writing for loops.
For loops.
Let you.
Loop over a certain logic.
Usually based on a variable.
They let you.
Loop over certain logic.
This for loop.
You can call that again and again and again.
## [41:00]
If you have written some logic inside of for loop.
This specific for loop says.
For.
Let i equal to 0.
A new variable define.
I.
Whose value is 0.
I less than 5.
Until the value of i is less than 5.
Run this code.
So.
i gets initialized to 0.
Is 0 less than 5?
It is.
It logs this.
After this.
It moves to this third section of the for loop.
I repeat.
It runs the first section of the for loop.
It checks this condition.
Is this condition too?
## [41:30]
It initializes i to 0.
It checks is i less than 5.
Indeed it is.
It runs this logic.
Prints 0 on the screen.
Then.
It moves to this section.
It increases the value of i.
What does i plus plus do?
It increases the value of i by 1.
And then it again goes to this conditional.
Is 1 less than 5?
Indeed it is.
Logs 1 to the screen.
Then it again goes here.
Increases the value of i.
i becomes 2.
Then it again checks.
Is 2 less than 5?
It is.
So on and so forth.
So.
Then it runs this.
Then it checks the condition.
Then it runs the logic.
Then it goes here.
Then it checks the condition.
Then it turns the logic.
Until.
## [42:00]
i becomes 5.
Is 5 less than 5?
No.
5 is.
Not less than 5.
5 is equal to 5.
And hence.
The for loop will.
Break.
Control will.
Go outside this for loop.
So this specific for loop.
If I.
Remove all of this code.
And paste it here.
Will print.
From 0 to 4.
If I run this.
It prints 0, 1, 2, 3, 4.
Only one line of code.
Three lines of code.
Prints everything from 0 to 4.
In fact.
If I make this a very big number.
Let's say 50.
And if I run this again.
It prints every number from 0 to 49.
i is less than 50.
If I make it.
## [42:30]
i is less than equal to 50.
Then it will print every number from.
0 to 50.
In just.
Three lines of code.
What was the other way to do it.
Without for loops.
You would have had to write.
Console.log 1.
Console.log 2.
3456.
Much better.
Is to write a for loop.
Coming back to the original question.
I know I want to write this logic.
For.
A variable i.
Starting with the age of 1.
i is less than equal to 100.
Up until 100.
And I want to increase this number by.
One in every iteration.
Every time the for loop runs.
It is called an iteration.
I want to run this once.
Every iteration.
Should I write it after a tab.
Or should I write it after a tab.
I should write it after a tab.
Whenever curly braces start.
## [43:00]
You should write the code.
After a tab.
This is called inundation.
In every iteration of this.
I want to call.
Is legal.
With that specific i.
I should write it after a tab.
Whenever curly braces start.
You should write the code.
After a tab.
Every iteration of this.
I want to call.
Is legal.
With that specific i.
In the first iteration.
I want to call it with one.
In the second iteration.
I want to call it with two.
In the third iteration.
I want to call it with three.
So on and so forth.
You are allowed to vote 18 times.
For age 1 to 18.
1 to 17.
Actually 17 times.
And then it will print.
You are allowed to vote.
For the rest.
You know whatever.
## [43:30]
82 times.
83 times.
If I run this.
Substantial it says.
You are not allowed to vote.
For a few ages.
Then it says.
You are allowed to vote.
That is.
For loops for you.
Let's you loop over logic.
What was that logic?
It was this function.
In which we were passing.
What argument?
We were passing an age argument.
That is what.
For loops let you do.
Most of these things.
Including data types.
In every language.
The syntax in every language.
Which is different.
The way to write a for loop in Golang.
Is different from the way to write.
For loop in Rust.
Is different from the way to write.
For loop in JavaScript.
JavaScript syntax here.
But these concepts.
## [44:00]
Repeat in every language.
Every language is code based.
That you look at.
You will find functions.
You will find conditionals.
You will find loops.
There is also another loop.
Which is an assignment.
For you to understand Karzaki.
It's very simple.
Rarely used.
But you should understand this.
Karzaki yourself.
You should also do.
The assignment after the class.
I will do a poll now.
Do you understand.
The basic types of JavaScript.
And.
Loops.
Do we understand this.
Yes or no.
The answer is yes.
We will move on.
To some more complex types.
98% is great.
We will move on.
To more complex types.
In JavaScript.
Again.
## [44:30]
These concepts exist.
In every language.
Including objects.
And arrays.
There are two things.
We are learning.
In this slide.
Objects and arrays.
Both of these exist.
In every language.
They are called different things.
In different languages.
Generally there is a generic term.
For them called.
Key value stores.
I repeat.
There is a term called.
Key value stores.
They are called objects.
In JavaScript.
They are called.
Hash maps.
In Java and Rust.
The second thing.
We have to learn.
Is arrays.
And arrays.
Are called arrays.
In every language.
Exist in every language.
## [45:00]
Objects.
Collection.
Of key value stores.
Where each key.
Is a string.
And each value.
Can be.
Any JavaScript data type.
Like strings.
Numbers.
Or it can be.
Another object.
Let's understand this.
With an example.
Let's say.
I want to store.
Multiple things.
About harkirat.
Somewhere.
You might have someone.
Who signs up on your website.
When they sign up.
They give you.
Email password.
Let's say.
Date of birth.
Or your email.
Password.
Username.
1.
## [45:30]
Equal to.
30.
Password.
For.
User number.
1.
Equal to.
1.
2.
3.
Age.
For.
User number.
1.
Let's say.
22.
Hypothetically.
And then.
There's another.
User.
User 2.
User 2.
Name.
Is.
Raman.
Is.
Raman.
Is.
User 2.
Password.
User 2.
## [46:00]
This is totally fine.
This works.
Now let's say.
I tell you.
That prints.
If that specific user.
Is allowed to vote or not.
Let's say.
Is younger.
Write a function.
That will take.
A user's name.
And age.
As an argument.
So two arguments.
It will print.
If that person.
Is allowed to vote or not.
So the function.
Will look something like.
This.
Thank you.
## [46:30]
What have I done?
I have defined a new function called isLegal.
It takes two variables.
Name of the person, age of the person as inputs.
It checks if age is greater than or equal to 18.
## [47:00]
It prints that person's name.
So that variable is allowed to vote.
It is different from writing this.
If I write this, then it will always print name is allowed to vote.
I want to print the name of the person and not the literal name.
So I will write name the variable is allowed to vote, name is not allowed to vote.
And I will call this function twice.
One with the user one, second time with the user two.
If I run this, it works as expected.
But again, something feels a little ugly.
If there is not allowed to vote, Ramajir is allowed to vote.
The ugly thing over here is,
if this person had 20 properties,
like name, age, date of birth, address, city, country,
you know, whatever you might want to store,
## [47:30]
then that's a lot of lines you are using for the same variable.
For the same person, you are defining 10 different variables.
For the same person, you have defined three variables.
For the same person, you have defined three variables.
For person number two, you have defined three variables.
Wouldn't it be nice?
If I can write something like this,
Where user one variable, user one is not a string, not a number.
It is an object or a hash map or a key value pair.
What if I could write something like this?
User one ka name hai, har key hat.
## [48:00]
User one's age is, whatever, 17.
And user one's, whatever, the third thing, which was password,
is whatever, you know, like this.
Now, which one of these seems easily readable?
Fairly debatable.
But if you have 100 variables, this becomes much more readable.
Writing a combined variable is better than writing three different variables.
That's user one for you.
And similarly, you can define user two.
## [48:30]
Something like this.
What did I have to pass to the isLegal variable?
Function, sorry.
I had to pass the name of the first user.
Now, I don't have a name one variable.
But I have a user one variable, jiske name key, key value is a key hat.
This is a key, this is a value.
Hence, it is called a key value store.
A collection of key value pairs.
This is called a key value pair.
And this is a collection of a lot of key values.
And hence, what was the definition?
An object is a collection of key value pairs.
## [49:00]
This is one key value pair.
This is the second key value pair.
The question is, how do I extract the user's name from this complex object?
And the answer is, you write the name of the object, user one.
User one to object hai.
User one is not a string.
This function expects name to be a string.
User one dot name will actually extract the user's name and pass it as the first argument.
User one dot age will actually extract the user's name and pass it as the second argument.
The same is true for user two.
So, I will pass user two dot name over here and user two dot age over here.
## [49:30]
Hopefully, that makes sense.
What have I done?
I have done the same thing.
But now, I have used objects instead of simple primitive variables.
If I run this, it still prints the same thing.
But now, the code looks different.
It has objects.
Isabel Weaver not using objects.
You can also change the argument type to be an object.
You can also say, yaar, mujhe doh alag-alag argument nahi lene hai.
I just want to take the user as an input.
And I will print the user's name over here.
I will print that specific user's name over here.
I will print or check with that specific user's age over here.
## [50:00]
I can change the function signature name of the function and the argument that it expects and the value that it returns.
I can change it to accept a user object as an input.
And rather than passing, you know, two different arguments, extracting the name and age here, I can simply pass user one.
I can simply pass user two.
User one, user two have been passed.
If you run this code, you will see.
Prince, Harkir is not allowed to vote.
Ramanji is allowed to vote.
This is a different way to write the same thing.
Why?
Because you were able to encapsulate things together.
That is what an object is.
This is called the key.
This is called the value.
Harkir says is user dot age.
## [50:30]
Or in this case, you should write user dot names.
Age is user dot age.
Three assignments.
You should do it in your time.
One big caution I would give.
Objects can get very complex.
By which I mean, you can also have something like this.
User one name, age, password.
And their address type can also be an object.
Something like this.
Key to always string hogi.
But the value can be anything including another object.
So you can have a very complex object that looks something like this.
City, whatever the city the user has.
## [51:00]
House and, you know, country, so on and so forth.
And, you know, more data about them.
Metadata, which would be another object.
You know, I don't know.
The things that he likes or likes preferences.
You know, he likes, if this is a dating app, then likes girls.
And, you know, so on and so forth.
So, the single object value can be strings, can be numbers, can be another object.
It is not necessary.
Values will be simple primitives.
It would be more complex objects like this.
In this case, how will I print Kharkirat city?
I will print it by writing.
User one.
Console dot log.
## [51:30]
User one dot.
User one dot address dot city.
Something like.
This is how I would print the user city.
Metadata dot likes would print girls on the screen.
Something like this.
Or women, I mean, I think.
Aries is the next thing we have to learn.
Do we understand objects well?
Do we understand objects well?
Let's do a yes or a no.
5%.
Slowly dwindling down.
For anyone who is waiting for AsyncJS, I don't think it is happening today.
It is already one past one hour.
## [52:00]
The only other thing we will learn today would be.
I already know that slide.
You know what?
We will probably finish here.
And we will probably do some assignments.
We will do Q&A.
We will call it.
I don't think we are going to learn the rest of this today.
We will probably learn this in the next class.
Yeah.
We will probably learn everything from synchronous, asynchronous codes.
If you are waiting for all of this, I would say.
Yeah.
I don't think you will have the attention for three hours to continue through all of this.
Feel free to call it if you are waiting for all of this.
For everyone else, let's do some practice.
And ensure we totally understand complex types well.
22% is decentish.
There are some assignments to do.
## [52:30]
You should do those assignments.
We will practice this a little bit more after this.
There will also be a bunch of offline videos on some object and array functions.
Probably, you know, tomorrow or day after.
Let's get into the last thing for today.
The last thing for today.
Arrays in JavaScript exist in every language.
Not just, you know, specific to JavaScript.
Arrays let you group data together.
Arrays let you group data together.
This is a more complex object.
We will take this example later.
But, you know, I was doing something like this.
Where users equal to.
There is Akirat, there is Raman, there is, you know, whatever.
There are three users in my website right now.
This is one way to write that.
This is another way to write that.
## [53:00]
User 1 equal to Akirat.
User 2 equal to Raman.
User 3 equal to Akirat.
I can define three different variables.
I can define three different variables.
And store kia user 1 ka naam ye hai, user 2 ka naam ye hai, user 3 ka naam ye hai.
Or, I can define a single variable called users.
Which is an array.
It is an array of strings.
Matlab, ye same data mein, is tari ke se bhi store kata haun.
The same data I can store like this.
The question is, to log user number 2.
I know how to log it using normal variables.
Users of, sorry, user 2.
That is how you log this user ka naam.
## [53:30]
If we are using an array.
If we are saying, kia, this user's array is much better than writing user 1, user 2, user 3.
And, you know, this is a more elegant way to write multiple things together.
This is a more elegant way to group data together.
How do I print ye user?
Raman 2.
If I print users, then it will print the complete array to the screen.
I don't want to print the complete array.
I just want to print this guy right here.
How do I print it?
I open square braces.
And I write, khaonse index ka user muze print karna hai.
Do I want to print the user at the zeroth index?
Computer science, standard question.
Or standard thing that you should know.
This is known as the zeroth index and not the oneth index.
## [54:00]
This is the first index.
This is the second index.
So, if I want to print a 1, I will write users of 1 and not users of 2.
Because this is 0.
This is 1.
Generally in computer science, this is true for arrays.
The first index is called the zeroth index.
So, if I print this, it prints Raman on the screen.
So, if I want to, you know, print all the users, what would I do?
I would do users of 0G, users of 1, and users of 2.
Is there a better way though?
If I want to print all 3 of these users in my array, this is one way.
It works.
But what if there are 5 users?
What if you have more signups on your website?
You have another user.
And then you have a fifth user.
## [54:30]
Should you log this again two times?
User 0, 1, 2, 3, and 4.
Or is there a better way?
Do we remember for loops?
Whenever you are dealing with arrays, very high probability you are going to deal with for loops right after.
In this case, this code will print all my users on the screen.
Great.
Let's say, whatever reason, you know, you have a dating app where you want to see all the users.
Unfortunately, it's a sausage fest.
All our guys, you will use this function to print all the users on the screen.
But a better way would be to write a for loop.
Notice, amongst all of these, what is the one thing that changes?
## [55:00]
It is this index.
0, 1, 2, 3, 4.
This is the rest of it looks exactly the same.
So what if I write the following code?
For I equal to 0, or let I equal to 0, I less than, equal to, less than 5, I plus, plus, console.log users of I.
This would print users of 0, and then in the second iteration users of 1, users of 2, 3, 4.
It will not print users of 5, which is a good thing because there is no users of 5.
This is users of 0, 1, 2, 3, 4.
## [55:30]
It is 0 based indexing, but the 5th index has nothing.
4th index has this, 3rd has this, 2nd has this, 1st has this, 0 has this.
This 5 lines of code, and this 1 line of code, would do the same thing.
If I comment all of this, and rerun the code, it still prints these 5 things.
If I uncomment this, and comment the for loop, it still prints the 5 things.
Which one is better?
Of course, the for loop is better than the other one.
That's how you create arrays, that's how you print 5 things, you know, sorry, iterate over an array.
This is creating an array, this is iterating over an array.
Arrays can also be very complex.
You can have an array of strings, you can have an array of numbers, you can have an array of booleans.
## [56:00]
Let's say, you want to, you know, create something similar, where users equal to Harkirath, Raman, where ages in both users is going to be 22, and you know, 31, let's say.
Something like this.
And you know, where passwords for these 3 users is going to be 1, 2, 3 random, and then you know, for these guys, I love Raman.
Something like this.
So, what if we had a database or an array of 100 users?
This seems like an okay way to store their name, ages, and passwords.
## [56:30]
But if you remember, we learned about objects.
We said here, you can group data for the same user together.
You can write, where user1 equal to, you know, whatever.
Name, Harkirath, age, something, password, something.
So, we can make the variable together.
Now, we are saying here, if you want to use arrays, let's create 3 different arrays.
What if we could combine arrays and objects together?
I said, objects can be very complex.
Objects can have objects as a value, which can have objects as a value.
And arrays can also get very complex.
You can also have, you can have an array of strings.
You can have an array of numbers.
You can have an array of strings.
## [57:00]
Or, you can have an array of objects as well.
You can have an array of objects that looks something like this.
That is an object, not a string.
So, the first index of this array has a name.
Harkirath has an age.
Whatever, and then has a password, which is, you know, whatever.
And the second user of mine has, again, age, name, password.
So, age is whatever, name is Raman, so on and so forth.
That way, I now have an array of objects.
## [57:30]
Everything is combined together.
I have an array of object number one, object number two.
This is called array of objects.
How do I print the first user's name?
First user ka name gets a print number one.
Remember, users of zero will give you the first value of the array.
So, what will users.zero have?
Will it have a string?
No, it will have an object.
So, if I write, let x equal to users of zero, that is the same as writing, let x equal to this.
So, x variable, which is users of zero, contains this full object.
If I want to print that user's name, I will have to use users of zero.name.
## [58:00]
That is how you print the first user's name.
So, if you remember the original question.
Function is legal.
We'll take a user object as an input and do something like this.
If user.age is greater than or equal to 18, you will write console.log.
User.name, this user is allowed to vote.
Else, you will write, this user is not allowed to vote.
I have written a function.
It takes an object as an input.
## [58:30]
And now, I will call this function twice.
Is legal.
For the very first user, that's users of zero.
For the second user, that's users of one.
I have called this function for this spell a.
And then this.
If I run this, it prints.
Halkir is allowed to vote.
Raman is not allowed to vote.
Ideally, you can have, you know, more than one users.
That's the first user, second user, third user.
Ideally, you should not do this.
You should put this inside a for loop for variable i equal to zero.
i less than three.
i plus plus.
Is legal of i.
That is how you should ideally write the code that defines an array of objects.
## [59:00]
And calls the is legal function on every individual object.
One by one.
Inside a for loop.
What have I done?
Defined an object.
Sorry.
Defined an array of objects.
Defined an array of objects.
Called a for loop.
To iterate over each and every object.
One after the other.
I iterate over these three objects.
And call the is legal function on the first object, second object, third object.
The function, of course, takes this object as an input.
Does its, you know, logic.
And based on the logic, prints this on the screen.
If I change the age of the third person to be six.
Then the log of the third person also changes to.
## [59:30]
Kirath is not allowed to vote.
So our function does work as expected.
Our JavaScript file is working as expected.
I'm calling the is legal function.
One after the other inside a for loop.
Which is a slightly more complex logic.
Because we have an array of objects.
And this can keep on getting, you know, more and more complex.
For example, a single user can have multiple addresses.
In case of Flipkart, you don't store one address.
You have multiple addresses.
So the addresses over here also becomes an array of objects.
My first address is in city.
Chandigarh.
And, you know, whatever.
Building number.
60.
And, you know, pin code.
## [60:00]
Whatever.
You know.
1256.
And my second address, let's say, is in Delhi.
And my second address building number is 60.
And, you know, pin code is whatever.
So now I have an array of objects.
And this object has a key.
Which is an array of objects.
I have an array of objects.
And every individual elements.
But I can also add, you know, addresses here.
This user, let's say, for now has no addresses.
So it's an empty array.
This user also, for now has no addresses.
So it's an empty array.
## [60:30]
Only Hakirath has two addresses.
And finally, if you look at the final variable that we're creating, this variable is an object, which has a key called addresses, which is an array of objects.
So an array of objects, which has an array of objects inside it.
If I want to print Hakirath's first address, would I write over here?
I would say, yeah, console.log.
The user's array.
Ka jo zeroth element hai.
Uski jo addresses ki hai.
Uska jo zeroth element hai.
Dot city.
This will print.
Chandigarh on the screen.
User's object.
## [61:00]
Ka jo users array.
Ka jo pehla object hai.
Users array is first objects, dot addresses, first object, dot city.
Would print this Chandigarh on the screen.
You can similarly have, you know, arrays of objects, or objects which have arrays, of objects, of arrays of objects.
The inundation does not end.
Here are a few questions.
There will be more assignments that we will post this week for, you know, practicing a bunch of this.
But here is a simple example.
Create a function that takes an array of objects as an input and returns the users whose age is greater than 18 and male.
Beautiful, that's a great question.
Let me solve this one for you and then we'll call it.
Create a function that takes an array of objects as input.
Okay, let me define a function.
## [61:30]
Called is legal.
It takes an array of objects as input.
Let me write ARR here or users here and returns the users whose age is greater than 18.
So, I will have an array, const users equal to, array of objects, name Akirat, age 22, name Raman, age 23, name Akirat, age 12.
What does it say?
Create a function that takes an array of objects as an input.
That is exactly what we have done.
This is an array of objects.
This is my name or age.
I've written this function.
Let me call this function.
## [62:00]
I've written the function.
I've called the function.
I am yet to write the logic of the function.
What should the function do?
Returns the users whose age is greater than 18.
Here comes the concept of returning from a function.
Abhi takhan function may sirf log kar rahi te.
We were only logging inside a function.
But the function can also return.
The way to return from a function looks something like this.
What is the logic?
It should return an array of objects, of only the users, in case 18 is greater.
So, it should basically return an array that looks like this.
It only has the first two elements, not the third element.
The third element is not legal.
So, what would you do?
You would write the logic over here to create a new array from this individual array and return that.
## [62:30]
You have a new array.
Let array, let's give it a better name.
Let legal users equal to empty array.
I iterate over the original users array.
Notice, I have written, i is less than users dot length.
Users dot length returns you, is array ki length ki te ni hai.
In case of this array, it will return you three.
Which is exactly what we should store over here.
You should not hard code this number.
This number should be dynamic based on the length of the array.
In this case, the length of the array is three.
## [63:00]
And hence, I have written users dot length over here.
I want to check, if users of i dot age is greater than equal to 18,
then this person is a legal user.
Then, I will put this user in the final legal users array.
In the final legal users array, I will push.
Push means add, append.
Initially, the array is empty.
I will only append the users whose age is greater than equal to 18.
So, notice, I did not put an else check here.
I only put an if check.
If it is greater than equal to 18, legal users array in the array.
Finally, the function says, legal users go return.
## [63:30]
This is called returning from a function.
If you remember, we said C++ function, this function returns an integer.
Every function has what it is supposed to return.
In our case, now the functions we wrote did not return anything.
This function that we had written, because the assignment said,
create a function that takes an array of objects as an input,
and return the users whose age is greater than equal to, greater than 18,
and are male.
Eek or condition hai, waneh bhi dali nahi hai.
Let's make it a simpler problem.
But ideally, you should have a third field here called gender.
Male, female, binary, others.
And then only the people who are male, you should return them in this legal users array.
So, the people who are female, you know, something else, whatever.
## [64:00]
The logic you want to write.
The logic means ki, jab apne function call kia,
is mein se kuch value ban ke a rahi hai.
Something is being returned.
And hence, you can get whatever is being returned from this function in a different variable.
Is function ne bohat kuch mahinat karii.
This function worked really hard to figure out something.
To figure out all the users that are legal in age, to vote.
It returned those users, so that your final code looks so clean.
Legal, allowed users.
## [64:30]
Your final code, if I make this function an encapsulation.
So, code looks so clean.
Legal, allowed users are these.
Console.log.
Legal, allowed users.
Something like this.
What has this done?
It prints the legally allowed users to vote.
Through a function called, inside which I have written a lot of logic.
And also returned this legal users array.
When this function gets called, legal users gets initialized to an empty array.
We iterate over all the users.
We find the users whose age is returning to 18.
We push only those users here.
And then we return those users.
We get that value here.
We log it on the screen.
So, what do you expect to be logged on the screen?
## [65:00]
You expect only the users.
We don't see the third user.
If I add a fourth user who's 40 years of age, you will see them here.
If you add a fifth user that's one year of age, you will not see them here.
So, that's the first assignment for you.
You will receive 20, 30 such assignments this week.
Please try to do them yourself.
And, you know, understand the concept of functions, loops, arrays, objects, objects of
arrays, arrays of objects.
And, you know, most of these questions will be somewhere in this direction of, you know,
slightly more complicated.
Poll time.
Do we understand objects, arrays?
You need a lot of practice if this is the first time you're doing it.
But, generally, do we understand objects and arrays?
95% is beautiful.
## [65:30]
You will receive a bunch of practice questions.
You should do them.
Next week, we're going to understand.
What is synchronous code?
How is it different from asynchronous code?
What are IO and CPU heavy tasks?
What are functional arguments?
What is asynchronous code?
What are callbacks?
And the architecture of JavaScript specifically for asynchronous code and not asynchronous code.
That is going to be next week.
The week after that is going to be promises.
Next week is going to be async.js.
Us ke baad is going to be promises.
Us ke baad, we will start DOM and DOM manipulation.
The next two weeks are going to be, next week is going to be all of this.
The next week after that is going to be promises.
The next week after that is going to be DOM manipulation.
## [66:00]
That calls it for the video.
I'm going to open it up for any questions that you might have.
If you don't have any questions, please do.
Please do the assignments this week.
And, you know, then you might have some questions.
All right.
We look at the questions here.
All right.
Please explain how to write a function definition in the argument of another function.
That will come when we reach functional arguments.
For example, I mean, this is how you write.
What was your question?
Please explain how to write a function definition in the argument of another function.
I'm assuming you mean how do you pass a function inside a function.
And this is how you do it.
This is how I have defined a function.
And this is how I pass that some function to another function called doOperation.
That takes that function as an input and, you know, calls that function.
## [66:30]
We will discuss this next week.
But this assignment covers it.
I'm sure there's a warming up video where you'll find it.
The JavaScript event loop again comes next week.
That's going to be the last slide for next week.
Or if you want, you know, I'll do a poll.
I'll do a poll.
If you guys want it to be offline, then I'm sure there's a video that I can find where I've covered all of this.
I'll just post that video for you to watch.
And then we can move on to promises next week.
I'll do a poll based on that we will decide.
Yeah, I'm happy to do a recorded lecture.
So, I mean, there is probably a recording lecture covering these slides that I'm happy to share.
So, let me do a poll.
If everyone says recorded is good, then I will cover all of this in a recorded session.
## [67:00]
There is no backlog.
If you join the code, today's just one class.
So, finish it up quick.
And then, you know, do your thing.
All right.
List of all the Notion assignments with direct links.
Yes.
It will all be up on projects.hundredexterbs.com soon enough.
A quote for bootcamp 1.2 section 1.2 where you'll find all the assignments.
I'm trying my best to get it by next week.
Along with, you know, links on ad.health.com.
That'll be very easy.
No advice yet for the 15th web hackathon.
Go to the Solana classes.
I'll say, you know, some photography things like this.
I'm doing project for my company in which I want some network data.
## [67:30]
Router based on something.
And volunteer binary to get basic network data.
Websockets and Rust to stream data to my backend.
There might be a lot of resources for it.
I don't have my any video on this on YouTube.
But I do have a video on this in Super30.
There is a video in Super30 where we've covered how to do Websockets and Rust.
It seems like exactly what you need.
So, somehow ask Mikey to give you access to that specific video.
How are you on the Superteam?
SuperDevs is coming next month.
I'm announcing it, I think, end of Feb-ish.
That's the easiest way to get into SuperDevs.
Sorry, Superteam.
And this time, it'll be called something else.
## [68:00]
But basically, the SuperDevs, you know,
or whatever, cohort, call it, we did last time.
It's coming again.
As the Solana bootcamp, I think you'll see what to name it.
But if you get into that, then, you know, it should be easy to get into Superteam.
These are the top people from there, you should get into Superteam easily.
All right.
I think that's all the questions.
Simple enough class.
Hopefully, very simple stuff for most people.
I would suggest you practice a lot.
Class will share the assignments.
Please do the assignments.
And because the next two weeks are basically really hard.
Once Express starts, things are easy.
But I know this because three cohorts and then school members have seen this many times.
So the most confusing bit is coming, which is asynchronous JavaScript and promises.
## [68:30]
So if you're not up to speed up until this point, that will become really hard to try.
So, you know, tests for assignment.
Posting assignment will be posted by Mikey Mikey.
Ask Rahul.
Rahul will give you the tests.
Post them on Discord.
So you guys can try.
And let me know how many points you got.
I can tell you the Superteam scores.
Like somewhere in Discord only.
Okay, how much you got?
I think the highest was 65 or something.
Same guy wins every time.
Siddhant.
This time he got 65.
If you got 65 or above, that's really good.
If you got 30 or above, that's really not bad.
If you got 10 or if you got less than 30, it's not great.
All right.
We call it here.
Thank you, everyone.
We'll see you tomorrow in the Blockchain class.
We'll understand private keys and creating our first wallet, webbase wallet.
Fairly simple stuff.
Hope we should be a simple class tomorrow as well.
A lot of the what we've done today is a pretty good set for tomorrow.
## [69:00]
So I hope, you know, you have some JavaScript basics done before you join tomorrow's class.
With that, I will end it.
See you guys tomorrow at 8.30 p.m.
Bye-bye.
