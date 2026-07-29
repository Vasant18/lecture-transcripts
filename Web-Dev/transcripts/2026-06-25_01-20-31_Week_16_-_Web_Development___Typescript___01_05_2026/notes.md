# Week 16 - Web Development | Typescript | 01/05/2026

## [00:00]
Hello, there are 120 people that we decided to say 80 people
are getting the price. List is with Mikey, we will announce soon enough. More frequency
## [00:30]
of classes, well, we'll see. I don't know, maybe. I don't mind doing like a sprint before
Super 30 starts, like, you know, a sprint of two, three live classes, starting one way
to move forward to, you know, Super 30 might be a little freer. But we'll get there when
we get there. Let me quickly open OBS. Let's see. I have too many things here, which I think
we are good to delete now. If we get to delete, we should be good to delete.
## [01:00]
Yeah, I'll do an offline video sprint because seems like not enough people are coming to
classes. I don't know what's up. Any questions before we start? Any questions before we start,
guys? How are types of types different from type languages like Java, C#? Well, there is a big difference. I'll share soon once we reach the glasses. You're lagging behind. Ethan is
slow.
How are types of types different from type languages like Java, C#? Well, there is a big difference. I'll share soon once we reach the glasses. You're lagging behind.
Ethan is slow, bro. Have you done React in the cohort yet? Have we? Have we? We haven't. Man, we're like really behind them. There's a lot to do. It's already been three and a half months, I think.
mid-January to Feb, March, April. Yeah, three and a half months. We should speed things up. All right, when we announce, uh, soon. We'll probably
## [01:30]
like to see it again.
Yeah, we'll be like to see it again.
Yeah.
We'll be like to see it again.
How are types of types different from type languages like Java, C#?
How are types of types different from type languages like Java, C#? Well, there is a big difference. I'll share soon once we reach the glasses.
You're lagging behind.
Man, we're like really behind them. There's a lot to do. It's already been three and a half months, I think. Mid-January to Feb, March, April. Yeah, three and a half months.
We should speed things up. All right, we begin. When we announce, uh, soon. Probably like this week. We also have to do the next contest for this month. This week we should announce. All right, we begin.
## [02:00]
Web3 we have, I don't know what that means. Statement makes no sense to me. Uh, one second. Hello? All right. We begin today's class. How many of you already know TypeScript?
Yes or no. Have you already done TypeScript? Are you already comfortable with TypeScript? All right. Same old, same old. 4060. Cool. I'll go slow, but not too slow then.
Let's get into TypeScript today. Let's try to wrap the whole thing up. I think it should be simple enough. Let's also introduce Bungees today. I'll go a little fast, but let me know if you know. I'm going too fast.
## [02:30]
Strongly typed versus loosely typed languages is the first topic for the day. The term strongly typed and loosely typed refers to how programming languages handle types.
The first thing you need to understand is what are types. Hopefully you guys have done some level of C++ before. So if this is C++ and this is JavaScript, how do you do a simple, you know, create a variable printed in C++?
You write subsequently int main. Then you write something like int a equal to one. And then you do something like cout a. This is the syntax for creating a simple variable printing it in C++. In JavaScript, what do you do?
## [03:00]
Where a equal to one? Console dot log a. Hopefully we can read through both of these. We understand what's happening over here. This is a strongly typed language. This is a weakly typed language, or loosely typed language, y. Notice this line of code and this line of code.
Do you see a difference between the two? The difference is we clearly specify the type of a over here. It is an integer. We do not specify the type in JavaScript, y, because JavaScript is loosely typed. C++ is strongly typed.
What other languages exist over here? Java is another example. Go is another example. Rust is another example of languages that are strongly typed. What is a good example here? Python is a good example of a language that is loosely typed.
## [03:30]
In both JavaScript and Python, there are ways to introduce types. There are ways to make it strongly typed. And in case of JavaScript, that way is TypeScript. That is what we are learning today. How do you make your JavaScript code strongly typed?
But why, Hakirath? Why do you do it? The answer is, it makes your code more strict, which is a good thing. Hakirath, what does it mean to be strict?
It means that this code in C++ would fail, which is mostly a good thing. You might say, why is it a good thing?
If I want to convert a number in the string, why can't I do it? C++ in C++? In C++, if you have specified that A is an integer, you can't change the type of A to be a string.
In JavaScript, can you do that? Yes, you can. This code will work perfectly. If I copy this code, right-click, click on Inspect, go to the JavaScript console, and paste this code.
## [04:00]
You see sync printed on the screen correctly. These three lines of code do not throw an error. Specifically, this line of code does not throw an error. Why?
Because A can be a number, can be changed to a string, can be changed to a Boolean, can be changed to an object. Anything you can change it to.
Unless you do const. Const makes it a constant. Then you can't change type also, you can't change value also.
If I do const b equal to 1, I can't even do b equal to 2. That is constant for the type as well as the value.
But here, the type is strict. Here, the type is not strict. To make the type script, you need type script. To make the type strict, you need type script. What a beautiful line.
## [04:30]
The term strongly loosely type refer to how programming languages handle types. Oh, I forgot slides.
Particularly how strict they are about type conversion and type safety.
Strongly typed languages like Java, C++, are strongly typed. They care deeply about type conversions and type safety.
What does type safety mean?
This code does not work in C++, but this same code, equivalent code, if I call the main function here, works in JavaScript.
It is just an unfortunate standard for C++. You have to define a main function. Same is true for Rust.
## [05:00]
If you want to write Rust code, you have to define an entry point function.
JavaScript and Python are not like that.
You can start to write this code directly from line number one.
Here, you have to define an entry point function.
People realize that JavaScript is a very powerful language, but lacks types.
And hence, came TypeScript, which was introduced as a new language to add types on top of JavaScript.
So, is it a new language? Sort of.
Is it too different from JavaScript though?
No, it's fairly backward compatible.
A lot of code that works in JavaScript works in TypeScript also.
So, it's not like you have to learn a lot of new syntax.
The only new thing to learn are the topics mentioned over here.
And you know what exactly is TypeScript.
Let's begin.
You might have to refresh as well.
## [05:30]
What is TypeScript?
TypeScript is a programming language developed and maintained by Microsoft.
It is a strict syntactical superset of JavaScript and adds optional static type to the language.
Strict syntactical superset.
What does that mean?
Whatever syntax is valid in JavaScript, is valid in TypeScript.
But a lot of syntax that is valid in TypeScript is not valid in JavaScript.
If I write a.ts file like this, let n number equal to one.
And we come to what this syntax is.
The same is not valid JavaScript syntax.
If I write this in JavaScript, it will start to complain.
I will say the syntax is not valid.
But this syntax is valid.
Syntax on the left, valid.
## [06:00]
Valid TypeScript, not valid TypeScript.
Valid JavaScript and valid TypeScript.
Valid, whatever code in JavaScript is valid, TypeScript is valid.
You can add some strictness to make it sort of invalid.
But mostly, whatever code in JavaScript is valid, that TypeScript is valid.
Whatever code in JavaScript is valid, that TypeScript is valid.
Specifically, TypeScript is a superset of the JavaScript syntax.
Whatever syntax works over here, may or may not work over here.
Depending on what code in JavaScript is valid.
Hopefully, the statement syntactical superset is obvious.
Which syntax is valid.
Hence, TypeScript is a superset.
That syntax is valid.
And adds optional static typing to it.
What is optional static typing?
Optional static typing.
That is where the word static comes from.
That is where the word static comes from.
It is optional static typing to the language.
## [06:30]
Is it an optional static typing to the language?
It is optional.
It is optional.
But usually, you will add it.
If you are writing TypeScript code, that's index is not valid in JavaScript.
One very important thing to do, is that it is not valid in JavaScript.
It is an optional static typing to the language.
It is optional.
It is optional.
It is optional.
But usually, you will add it.
If you are writing TypeScript code, that's index is not valid in JavaScript.
One very important thing to know.
Where / how does TypeScript code run?
If today, I create a file a.ts.
I don't even know.
If I go to projects, I go to bootcamp.
And I create a new folder called, you know.
And I create a new folder called, you know.
Class, or whatever, week, whatever, 15, 16, 16 TypeScript.
And if I do a npm init dash by here.
And if I do a npm init dash by here.
And I create a new folder called, you know.
I create a new folder called, you know.
Class, or whatever, week, whatever.
15, 16, 16 TypeScript.
And if I do a npm init dash by here.
I create a new folder called, you know.
## [07:00]
And then I create a new folder called, you know.
And then I create a new folder called, you know.
I create a new folder called.
I create a new folder called, you know.
And then I create a new folder called, you know.
And then I create a new folder called, you know.
And then I create a new folder called, you know.
If I go to projects, I go to boot camp.
And I create a new folder called, you know.
Class, or whatever, week, whatever.
15, 16, 16 TypeScript.
And if I do a npm init dash by here.
## [07:30]
I have created a new, you know, folder.
I have added an index.ts file here.
Whenever I write some TypeScript code.
Let n number equal to 1.
Whatever this code is.
We'll understand the syntax.
And you know, console.log n.
What happens when I run this TypeScript file?
What happens when I run, let's say, node index.ts?
You can't run node index.ts.
Oh, you can.
Wow.
Node may also, you can write directly.
But what happens when you run node index.ts?
This is, this version of node supports this.
24.11.
Like, if you go back to a version like 21 or 20.
## [08:00]
You couldn't even run node index.ts.
TypeScript file to node.
Now it can do it because they're trying to be compatible with one, I would assume.
So, one index.ts become primarily node index.ts become primarily.
But what exactly happens when I run node index.ts?
What happens is.
What happens is.
## [08:30]
The TypeScript file gets converted to a type script file.
## [09:00]
If the syntax is valid, specifically the types are valid.
Static analysis is valid in all the files, all the files are checked.
It is ensured that this is valid TypeScript syntax.
If it is, your TypeScript code is JavaScript code.
And then that JavaScript code runs either in the browser or in Node.js, depending on if you have written browser JavaScript or Node.js JavaScript.
Example, let's say this code is valid for some reason.
## [09:30]
But let me write some invalid code.
N equal to Herkirat.
Now this code is invalid.
Why?
Same example of C++ we took in the beginning.
What did we say in the beginning?
That this C++ code is invalid because we have a string converted.
JavaScript me, it was valid.
C++ me, it was invalid.
TypeScript me, it will be invalid.
Agar N number hai, if you have clearly specified N is a number, you can't change its type like this.
You also see a red screen that is telling you.
String is not assignable to number.
Aapkuch galat karvai ho.
If I have node index.ts, this is because of, you know, tsc config or just something.
## [10:00]
But if I do it, let me see, npx tsc dash b.
I am doing some extra steps just to show you a few things.
Npx tsc.
Ek command me ne ran kari.
I reached that command through a few steps.
But the command is npx tsc.
Node package manager executable.
Type script compiler.
Is command ka kaam hota hai.
The job of this command is to convert this TypeScript code into JavaScript.
## [10:30]
What did the slide say?
Kiya aapka TypeScript code ek command ke thuhu JavaScript file ban jata hai.
That JavaScript file is what eventually runs.
Just like how do you run JavaScript on the back end?
Node index.js.
How do you run JavaScript in the browser?
Aap html make script tag la ga dete ho.
Through which you are able to link a file.
To ye wala step to remains the same as before.
One extra step gets added.
If you start to use TypeScript like we have over here.
I am using TypeScript.
Whatever it is.
Let n number equal to one.
This is like invalid syntax.
Hopefully it's obvious why it is invalid.
My number ko string me kan what we ra ho.
TypeScript is not allowed that.
TypeScript is strict about types.
## [11:00]
We are adding static type checking.
We are making our language strongly typed.
JavaScript loosely typed, TypeScript strongly typed.
Since this is a strongly typed language.
It will not allow us to convert types like this.
The error will also clearly tell you.
Que string is not assignable to number.
Aap yaha pe number to assign kar sate ho.
Then there is no error.
But if you convert its type.
That will be a problem.
If I change this from number to a string.
Or number to an object.
Or number to an array.
That is a problem.
Java statement was not a problem.
Let me write some valid code now.
Now that this is valid code.
I can actually run npxtsc.
And this will convert the TypeScript code.
That I have written.
## [11:30]
Into a JavaScript file.
There are some extra lines over here.
Ignore for now.
Let n equal to one.
N equal to 33.
Console.org.
Kya ye valid JavaScript syntax hai?
Is this valid JavaScript syntax?
Yes.
Harqiyat.
Where did the extra thing go?
Dono files me kya farak hai?
If I open them side by side.
What is the difference between the TypeScript and the JavaScript file?
The difference is.
Kya the TypeScript file.
Has types mentioned in one place.
JavaScript file doesn't.
When you write a TypeScript file.
Jabaab a TypeScript file.
You convert that TypeScript file to JavaScript file.
If everything is correct.
Agar sab kuch sahih raha.
## [12:00]
Right now everything is correct.
And hence.
This TypeScript file gets converted to JavaScript.
And then you run JavaScript like you should.
Node.index.js.
Jsm.pjrnk.
You run JavaScript like you used.
Now before.
Yehi hoota tha.
Like up until last year ago.
These were the steps you would follow.
Aap TypeScript file liek hooghe.
Aap usko JavaScript convert kare hooghe.
If everything is correct.
Then you run the JavaScript file.
Now.
Node by default supports TypeScript files.
Under the hood.
Well he is over here.
This thickness is slightly lesser.
Which is why you know.
Invalid code was also working.
Even invalid code liek hai.
Tab bhi run kar dhe raha hai.
Errors ko ignore kar raha hai.
Because.
It is not as strict right now.
Usko am strict bana sakte hai.
By changing tsconfig.ism.
But it still works.
## [12:30]
The compiler is still telling you.
The LSP is still telling you.
Khi yeh galath hai.
But run kar dhe raha hai.
Khi chalo khi ka apne kalti kari.
I nipko dikha hai.
It is still running.
But if you actually compile the code.
If you run NPX-TSC.
Tab bha akko bata raha hai.
Khi mein compile nahi kare hoogha.
There is an error.
Something went wrong.
Isko pahle fix karo.
So you can fix it.
So what is the benefit of using TypeScript?
It adds static type checks to your code.
That's the reason everyone uses it.
Open any code base.
You will see TypeScript is being used.
Rarely if at all.
You will never write JavaScript code.
You will always write TypeScript code.
You know from here onwards.
The TypeScript compiler.
TSC is the official TypeScript compiler.
That you use to convert TypeScript code to JavaScript.
Yeh chiz kar raha tha mahi ha.
NPX-TSC ran raha tha.
To convert TypeScript to JavaScript.
There are many other famous compilers.
## [13:00]
Like ESBuild, SWC.
One probably has its own.
This is a guess from my side.
But most probably has its own compiler.
So on and so forth.
Ab there are many various ways to convert TypeScript to JavaScript.
Just like there are many C++ compilers.
There are many JavaScript engines.
Chrome ka lag hota hai.
V8 engine.
Firefox ka lag hota hai.
SpiderMonk engine.
Similarly, TypeScript compilers bhi bhoat saray hain.
TSC is the original one by Microsoft.
But there are other people that have written, you know.
Compilers that convert TypeScript to JavaScript.
This is a sort of a compiler or transpiler.
Transpiler ya compiler kobe term use ki jasaphi.
Because it converts TypeScript code to JavaScript.
It converts one set of a file to another file.
TypeScripts ko JavaScript mein convert kar raha hai.
Teek hai.
## [13:30]
Abhi tak samaj raha hai.
Throda throda waks a gaya.
But let's see if you know, we're able to digest.
Do we understand TypeScript kya hai?
We have to do a bunch of things.
But high level do we understand ki, you know, what it is?
What does the file look like?
JavaScript is the final thing that runs in the browser, in the servers, on and so forth.
Beautiful.
95% is good.
Ye file number skip people have.
Well, this is probably not super relevant anymore.
Because you will never use the TypeScript compiler.
Now, you will mostly use BUN or Node.js.
And they support TypeScript.
Toh, you can simply run Node.index.ts, it will work.
Before BUN, you first had to convert it to JavaScript and JavaScript.
## [14:00]
Then BUN was introduced that supported JavaScript by default.
So it types it by default.
And then I'm Node.js around a bit aldia.
Because Node and BUN are competing.
So now, I would just probably skip this file.
If you do want to see the errors,
you can, you know, use the TypeScript compiler.
Npx.tsd-v.
To actually build and see,
if a file is not.
Or you can see the errors directly over here.
So you will probably do some sort of a build process.
To see, if you have a code is not across multiple files.
But no longer do you need to go through two steps to run a file.
It was like that.
You first converted your TypeScript file to JavaScript.
Run the JavaScript file.
That is not true anymore.
Now you simply run the TypeScript file.
Be it in Node.js and JavaScript.
It is still getting converted to JavaScript.
## [14:30]
And then being run, you don't see it anymore.
You actually used to see the conversion from TypeScript to JavaScript.
DX has gotten better over the last two years.
The developer experience of writing TypeScript and
building TypeScript and running TypeScript has just gotten better.
Which is why this file is skippable.
Alright, let's get into the syntax next.
Let's open index.ts.
Let's do something else before we proceed.
I would strongly, very strongly,
suggest everyone to move from Node to Bun.
Suggest everyone to move from Node.js to Bun.
They are both JavaScript run types.
They both take a TypeScript file,
run it into JavaScript, run it,
or take a JavaScript file and run it.
## [15:00]
Bun sort of was introduced three, four years ago.
Ended up going really fast, got acquired by Enthropic.
Has a lot of performance benefits over Node.js.
And now Node.js is sort of catching up.
But I would assume,
most projects that you will open over time,
and most code that you'll write yourself,
you should write in Bun now and not in TypeScript.
Sorry, not in Node.js.
So you should run your code using Bun and not Node.js.
So what have I done?
Made the folder empty.
And now, first thing you guys need to do is install Bun.
So just go to, you know,
search for install Bun,
search for installation,
and you'll find something like this.
Run this command locally on your machine.
You should be able to install Bun.
Nahehoi applicable, it is fine.
Whatever I'm doing in Bun, you do in Node.js.
Only thing that changes is the command that you run away.
## [15:30]
But I'm super comfortable with Bun now.
I would urge you to be super comfortable in Bun as well.
Because most, you know,
projects companies will now use Bun and not Node.js.
And it's a legacy company.
Bun in it is the equivalent of NPM in it.
When you run Bun in it,
it asks you,
let's start with a blank project.
And then it created a bunch of files for us.
It created a .cursor folder.
Added some rules in there.
Used Bun instead of Node.js.
Added .gitignore,
which, you know,
hopefully the people who know Git know this already.
Added a Bun.lock,
which is equivalent of a package log.json.
If you don't know what log files are, it's fine.
Claw.md,
because they're, of course,
acquired by Anthropic now.
## [16:00]
TypeScript code over here
and understand the syntax of TypeScript.
Let's start off with
the basic types in TypeScript.
For a simple hello world,
write a function that greets a user
given their first name and last name.
Given their first name, sorry.
Write a function called greet
that takes a first name as an input
and greets the person.
So it does something like this.
Console.log, hello, first name.
Now notice,
as soon as I write this code,
it reads quickly again.
It will still work if you use, you know,
Bun.
Chali ya, firmi jai ga.
## [16:30]
It sort of works,
but if you try to build it,
it will throw an error,
kya haa bhai,
kuch-kuch error hai.
Kya error hai?
Parameter, first name,
implicitly has an any type.
Abhi, any type kya hota hai?
Implicitly ka kya matlab hai?
This error basically means,
kya joh first name hai,
aapne isko type nahi di.
Isko ma any type assume kya hota hai?
Basically, as the name is just,
kuch bhi ho sata hai.
Woh kya raha hai,
aapne isko implicitly any type di di hai.
Ya to explicitly do,
either give any type explicitly
or give the right type.
What should the type be for first name?
Is it a number?
No.
Is it a boolean?
No.
Is it an object or is it an array?
## [17:00]
No.
What is it?
It is a string.
That is how you can give
types to functional arguments.
Iska equivalent C++ mein kaisa hua?
If I create a a.cpp file
and I ask you to write a similar function,
what would you write?
You would write,
you know,
void greet
and, you know,
string first name.
Whatever this type is got.
It's like kya raha,
I don't know.
Whatever the right type is.
And then, you know,
cout,
it's been like eight years
I've written C++.
It's probably wrong.
But you get the idea.
First hand is coming.
You will give the type like this.
Which, you know,
I think string hota hiya type
if I'm not wrong.
## [17:30]
And, you know,
cout here I'll probably have to
I say hota hiya?
Something like this.
So, this is the equivalent code
in C++.
Equivalent code in JavaScript
looks something like this.
Function greet,
this is how you give the arguments.
Greet,
this is how you give the arguments.
Consider a law,
that is the first thing to learn
that functional arguments
ko b types dene hai.
Just like C++ me diya jate hai.
What can those types be?
That type can be
most primitive types are number.
For example,
if I ask you to write a function
called sum,
that takes two numbers
returns the sum of them.
What will the types be?
A number, B number.
What will it return?
## [18:00]
To return A plus B.
I can call sum with 1, 2.
I can console or log it.
So on and so forth.
Now the type is number.
Simpler primitive types are
number, boolean, string.
Now we'll understand
some more complex type.
Simpler types hopefully
we'll have to understand.
If I write variables here as well,
let A equal to 1,
let B equal to 2.
And I pass
A equal to 1, B here.
Or if you want to keep
pretty much simpler,
X equal to 1, Y equal to 2.
I pass X, Y here.
Here, notice I have not
given a type.
I have not given it a type explicitly.
It still works Y.
## [18:30]
Kyunki,
TypeScript in first type also.
This is called type inference.
You have to explicitly give the type.
Functional arguments explicitly give it.
But here you don't have to explicitly give it.
You can simply be like,
Akira,
and then it will understand
that this is a string.
X is a string,
Y is a number.
If I try to pass XY,
it throws an error.
Kyun?
What is the error?
Argument of type string
is not assignable to argument of type number.
Some function,
kya expect kerta hai?
A is a number,
B is a number.
May ne kya pass kiya?
X, which is a string.
## [19:00]
So is the TypeScript compiler helping us?
If I write the same code
in JavaScript,
if I write the same code,
in JavaScript,
the TypeScript compiler,
the JavaScript compiler won't complain.
There are no types.
Usko farang nahi patta,
aap string on number pass kar rahe ho.
But logically we understand na,
kya adding a string on a number
makes no sense.
What would this output,
kya aayega string ke?
It will print something like Akira 2,
which is not like valid.
It's very weird, right?
It needs to be two numbers that get added.
And JavaScript will not help you catch that error.
TypeScript will.
One thing to know is developers are lazy,
getting lazier over time.
Woh yeh galti karega.
Developer will make this mistake.
TypeScript compiler will help catch that mistake.
That is the point of TypeScript,
## [19:30]
kya types add karne se yeh mistakes joh hai,
pakdi jah di hai.
That is why,
you've added yon types specifically over here,
explicitly over here.
JavaScript ne mochees miss ho jah di.
So hopefully we understand the primitive types
in TypeScript.
Number, string, boolean.
Number, string, boolean.
Null and undefined do or hai.
If x is null for some reason,
you know,
a good example of null might be,
let's say I ask you to,
let me give assignment,
it means assignment ho jah hai.
Write a function,
first underscore element,
that takes an array as input,
## [20:00]
returns the first element,
if it exists,
if it doesn't exist,
then returns null.
Thik hai?
Simple question hai.
Define a function,
first underscore element.
What does it take as an input array?
What should it return?
If r of 0,
or if r dot length,
is greater than 0,
return r of 0.
Else,
return null.
That is what the question said.
And I can call first underscore element with mt array,
I can call it with 1, 2, 3,
so on and so forth.
Now the question is,
## [20:30]
kya type w ha ha?
Parameter r has any type,
implicit any type.
Ya to isko explicit karo.
But any kind of matlab ho ta,
kuchu bhi ho sapta hai.
Then the benefit of TypeScript goes away.
If you start to use any type,
generally you should avoid using any as much as possible.
Dik na hai ni jayi code ni kahi.
Any kind of matlabh javascript kodi dikhi.
Agar type any kar diya,
you're not specific a type,
you're just saying kuchu bhi ho sapta hai.
When it means kuchu bhi,
it means kuchu bhi.
My number bhi pass karo ma,
toh di chalega.
My object bhi pass karo ma,
toh di chalega.
We don't want that.
We want it to be an array of numbers.
To iska type array of numbers,
kaisi likho ma hai?
It is written like this.
Number array.
Number array.
Kya input is going to be an array of numbers.
## [21:00]
Now if I pass it an array of strings,
throws an error.
If I pass it an object,
throws an error.
Pass it a string,
throws an error.
Only if I pass it an array,
does it not throw an error.
Thick ya?
Is function ka return type kya ho ga guys?
If I write this,
let x equal to this thing,
x ka type kya ho ga?
Notice there is no type errors.
Voha ko nii kya raha hai ki x ka type,
muzhe batao number ho ga,
ki null ho ga,
ki kya ho ga.
Kya ho ga type as.
First underscore element function ka return type kya hai?
Return type.
What does it return?
It either returns a number,
or returns null.
And agar ma x ka inferred type kya ho ga?
x is number or null,
## [21:30]
or undefined.
Undefined kya hai?
Mujhe summajh nahi aya.
Let's do this.
Oh.
Hmm.
So return type kya hai?
Either number or null,
or undefined.
Mujhe explicitly kya nahi bata na pada?
Kya type 5 compiler smart hai?
Woha summajh ta hai kiya,
ya toh code yaha hai gha.
If it comes over here,
then it will return either number or undefined.
Aby type 5 compiler ittna smart naihi hai,
kya woha ye code kya run kya samajhpa hai,
kya length is greater than zero.
Matlab ye number hi ho ga.
Yichhi samajh da rhi hai.
Type script compiler,
## [22:00]
even though I have written right code,
it will either return a number,
if control reaches here,
toh pakka pakka yaha se number return ho ga.
Length is greater than zero.
If length is not greater than zero,
matlab it is equal to zero,
toh pakka pakka null return ho ga.
Toh ideally,
its return type should be null or number.
Ya toh number ho ga,
ya null ho ga.
But unfortunately,
Type script compiler is not as smart,
kya it reads kya,
achha array dot length is greater than zero,
ke baad hi r of zero return kya hai.
That means hi number hi ho ga.
Usko laktaar air of zero toh undefined bhi ho sakta hai na.
It feels that air of zero can be undefined.
## [22:30]
Kya agar air kya length zero ho hi toh,
ab type script compiler itna smart nahi hai,
kya wou is if check ko samajta hai.
It can't run javascript.
The compiler can just do static analysis.
So, wou statically code ko padhta hai,
is line ko alakse padhta hai,
that air of zero can be null or undefined.
Sorry, can be a number or undefined.
That is why,
the return type it feels can be either undefined,
or a number,
and if control reaches here,
that means it can be null as fine.
So, what can we do?
We can either do this, null.
We can say,
kya achha,
vise toh hum sure hai.
If control reaches here,
matlab arrow zero will exist.
Matlab return do number hi ho ga.
But just to make type script happy,
we can add a fallback to null.
## [23:00]
Ta ki undefined in our z type.
Now,
the return type
is
number or null.
Khudbius ne infer kar liya,
type script na padhta is smart enough to infer itself,
or I can explicitly tell it also,
okay, return type is
number or
null.
This is how you specify
return types in type script.
How do you specify return types in C++?
Ye,
int sum,
int a,
int b,
return a plus b.
Int sum me,
int is the return type.
This is the type of argument a,
this is the type of argument b,
this is what the function returns,
which is an integer.
## [23:30]
Type script also needs something like this,
ki ye function hai,
argument is this number ka array,
return type is colon ke baad joe likha ho ta hai,
which in this case can be a number,
or it can be null.
We can explicitly tell it,
or it can understand it also,
itana smart ho hai,
kya achha,
dho hi branches hai,
yaha se yaha number will return,
or null will return,
yaha se null will return,
so the return type is number or null.
This thing right here.
Do we understand
array arguments
and return types,
and more importantly,
composite return types,
number or null.
What is this?
This is a composite type dekha jae to.
Even,
## [24:00]
let x equal to 1,
ko agar mein composite type de du,
number or string,
to I can make a string also.
I can make x back a number also.
I can make x again a string,
kiunki x has a composite type,
number or string.
If I don't give it a composite type,
then x can only be a number.
If I try to make it a string,
it will throw an error.
Another thing we have to learn now is,
composite types,
we will see them more very soon.
And also we saw,
return types of functions.
So,
agar mujhe function sum likhna hai,
with a number,
b number,
return type mein chaa hoon,
toh likh sakta hoon,
## [24:30]
number,
or the type of compiler is smart enough to know,
toh the return type will of course be a number.
Usne kudhi hi infer ker liya.
We don't have to tell it.
If we want,
we can explicitly tell it as well.
Do you understand,
yahaan tak,
the primitive basic types,
null,
undefined,
boolean,
string,
number,
and you know,
function,
sum function hiya hume samajh aata hai.
Return type hume samajh aati hai.
Return true or false,
based on if a user is 18 plus,
iska function kaisa dikhe ga?
Function is legal,
which takes a number as an input.
If a is greater than 18,
return true,
else return false.
Iska return type kya hooga?
Boolean hooga.
## [25:00]
This is type inference,
who infer ker lieta hai type khud ba khud,
ki haa bhai,
ya toh true return hoora hai,
ya false return hoora hai.
That means the return type is boolean,
even though I have not specified it explicitly.
Ye chothha wala thoda,
dhekhte hai hai bhi.
Iska type thoda difficult ho.
Yahaan tak sab ko samajh a raha hai.
Do you understand the primitive types in TypeScript?
Return types, primitive types,
array types bhi thoda bhi thoda bhi dhekhi li hai hamne.
Great.
Ismae aate hai,
not too difficult,
but thoda difficult,
ye bada jara hai.
## [25:30]
Even if you don't understand,
this is fine.
We can come back to it,
but a function called delete call,
that takes the other function as an input.
We understand arguments.
So,
you can also give the type as a function.
Okay.
The argument over here is a function,
which takes zero arguments,
return void,
returns void,
which is this thing right here.
This function,
if I define it separately,
function x,
iska type kya hai?
It takes zero arguments,
returns void.
So,
I can specify that over here,
and I can call this with x.
Can I call it with a string?
No.
Can I call it with a number?
No.
I can only call it with a function,
that doesn't return anything,
and doesn't take any arguments.
That is,
you know,
## [26:00]
another type that you can specify.
Type can be string.
Type can be number.
Type can be boolean.
Type can be number array.
Type can also be a function like this.
Okay.
Let's get into the next slide.
You can see it.
It's a little bit less relevant over time.
You used to spend a lot of time in this file.
If you see over here,
there is a tsconfig.json file,
which,
as the name suggests,
is your type script configuration.
It has a bunch of things.
Lib,
target,
module,
jsx,
allow javascript,
module resolution,
## [26:30]
strict,
no implicit override,
no implicit any name here.
A lot of types here.
You used to touch a lot of these,
I haven't really touched any of these,
ever since I started to use,
one and type script.
The defaults are usually good enough,
but if you do want to understand some of them,
target is sort of an important one.
The target option,
in tsconfig.json,
specifies,
the ECMAScript target version,
to which the typescript compiler,
will compile the typescript code.
If you write some typescript code,
let's say,
you know,
this,
you know,
function,
some a number,
b number,
returns number,
## [27:00]
return a plus b,
something like this.
You have written this typescript code.
Whenever you compile this typescript code,
you can compile it,
into javascript,
from back in 2013,
a.js.
You can compile it,
like javascript back in 2013.
For example,
if I have written,
let x equal to 1,
then this will get converted to,
where x equal to 1,
because back in 2013,
there was no concept of let and const.
Let and const,
came later.
That's why it was just that.
So,
## [27:30]
the target in tsconfig.json specifies,
that you can compile it in ECMAScript version,
or in javascript version.
You might want to compile it on the most latest one.
In which case,
this will look something like,
this.
Let ka let here.
But,
if you want to compile your typescript code,
into very old javascript,
like I was before.
Why would you want to do this?
Your users might be using Internet Explorer.
Internet Explorer still works on 2013 javascript.
It does not understand let.
Your users might be,
you know,
on some hardware that doesn't,
has the latest version of ECMAScript,
latest compiler of javascript.
So,
one side benefit that comes out of typescript is,
you can write the most modern typescript code.
## [28:00]
You can convert it into some old version of javascript.
Javascript,
what versions do they have?
ECMAScript version,
you know,
ES6 hota hai,
ES2013 hota hai,
ES2020 hota hai.
The better and better versions of javascript.
Ismae saaih promises nahi ta hai.
Ismae promises were introduced.
Ismae let cons was introduced.
Javascript keeps on getting better over time.
Javascript,
the compiler,
the specification,
what javascript supports.
Promises jasai pehle nahi hoote tha,
ab hoote hai.
Let cons,
pehle nahi hoota tha,
ab hoote hai.
The internet IETF foundation,
makes the javascript compiler better over time.
Or whoever owns javascript,
I think it is them only.
Wohar saalik nia spek nikalati hai.
Kye all javascript engines should now support let and const.
## [28:30]
All javascript engines should now support promises.
Every year there is a better version.
You can decide,
kye aapka,
joh typescript code hai.
Which target of javascript should it compile?
ESNex is more latest,
and you know,
ES whatever,
2013 I think might be one.
NPX,
TSC dash V.
Isse builder ke dikhte hai,
2020 nahi hai,
sorry,
let's do 25,
ES5 karate hai,
khaafi old version.
If I compile this,
typescript code to javascript,
typescript code asa dikha raha hai.
Let's make it simpler.
Let x equal to 1,
let y equal to 2,
let z equal to x plus y.
## [29:00]
Am I using let over here?
Yes.
Did let exist in ES5?
It did not.
So now when I compile my code,
the final javascript file,
the final,
how do you spit out the,
javascript file,
I don't know,
build index.ts.
## [29:30]
If I run one build index.ts,
kyaar is typescript ko convert karna,
javascript me,
what output comes out?
Where x equal to 1,
where y equal to 1,
where z equal to x plus 5,
why?
Kyunki back in ES5,
let const did not exist,
where existed.
But if I do ES next,
which is the more latest version of typescript.
If I now run one build,
I still see where.
ES 2020 one build.
One build is not even touching this file.
## [30:00]
Even if this file is wrong,
it is working.
Let me see what is the best way I can show you the output.
Okay,
let's do this.
Let's rename this to tsconfig2.js1 for now.
npx tsc dash dash net,
npx one,
sorry,
node,
index.ts,
agar tsconfig.json main,
## [30:30]
agar tsconfig.json main,
target is ES next.
What do I see in the final compiled file?
I see let, let and let.
Original typescript code has let,
final javascript code also has let,
because the target here is ES next.
But if I make this some old version of javascript
and compile again,
now what do I see in index.js?
I see where, where and where.
Because tsconfig.json main,
target now I have made it,
it means to target an old version of javascript,
because my end users are on internet explorer or wherever.
So what does this target field over here specifies,
it specifies that your typescript code,
## [31:00]
which version of ECMAS script,
which version of javascript will finally transpile.
If you select ES5,
which is an old one,
you see where over here.
If you select ES next,
which is a new one,
you will see let over here.
Because ES next does support let,
ES5 does not support let and where,
let and const.
So that is the side benefit
that comes out of typescript,
you can compile to older versions of javascript.
Modern typescript code and you can just change the target field over here.
Do you know,
compile to an old version of javascript.
Great.
There are more such fields.
These two are again,
not very relevant anymore.
Rooted in and outed in.
You used to write,
## [31:30]
you know,
typescript code,
convert it to javascript code,
and then run the javascript code.
You don't do that anymore.
And hence,
you know,
I would just ignore these two fields now.
No implicit any is probably a good one.
I think it defaults to true.
Or false,
I would say.
It defaults to true.
If I do add no implicit any false,
if I do add no implicit any false,
now,
if I write a function,
you know,
sum,
notice,
even though I haven't given the types,
because I've said no implicit any false,
no implicit any false,
## [32:00]
which means implicit any true.
But if user has no type,
then give it implicitly any type.
Is it a good thing?
No,
it is a bad thing.
Ideally,
the default value which is true is good.
But you know,
another flag that you can add
to make your typescript code less strict
for whatever reason.
Sometimes you're migrating your javascript code
to typescript.
And hence,
you can add no implicit any false.
Just change the name of your javascript file
to typescript file.
And it will work for now.
Then eventually you can make it better.
You can add the types over here.
You can add the types over here.
And finally flip this back to true.
So that is,
you know,
the sort of things that you can flip
in tsconflict.json.
## [32:30]
Remove comments,
you can guess what it does.
It removes the comments
from the final javascript file
if you set it as true.
If you set it as false,
then you can add the typescript file
in the javascript file.
Generally,
comments don't make sense
in the javascript file.
No one is going to read the javascript file.
People will only read the typescript file.
So you don't really need
the comments in the javascript file,
but if you want,
you can add them.
Cool.
Let's understand how many of us,
let's see how many of us
understood everything
until this point.
Do we understand
tsconflict.json
and everything else around it?
How does ts infer types
## [33:00]
without explicit mentions?
How does it calculate?
Good question.
What is the point of array of number then?
Array is a separate type
which uses generics
which is why you see them,
but you can use them
interchangeably.
One second.
One second, guys.
## [33:30]
The question was,
## [34:00]
let's start with this one,
which is a good question.
The question is this.
If array dot length
is greater than zero,
return array of zero,
question mark, question mark,
question mark, null.
Is it return null without else?
If add,
oh, yeah, you're right, actually.
I can simply do this.
Function first underscore element
takes an array
which is a number array as an input.
And I can simply actually
do return array of zero
or null.
Or, you know,
either one of these is fine.
It would do the same thing.
Actually, this would not do the same thing.
## [34:30]
Sometimes the array would look like this.
So, array of zero will be falsely
because zero is falsely.
Even though we should return zero
and we end up returning null.
Which is why
what I did was correct,
which was
if add dot length
is greater than zero,
then you do this.
Now, the good question
that should come at this point
is that
if add dot length
is greater than zero,
then it's another null.
In fact,
another null is sort of incorrect.
Because again,
if add of zero is zero only,
then null return
when it shouldn't return null.
So, why did I add
or null over here
## [35:00]
at the end?
And the answer is
that typescript compiler is smart.
It can infer return types.
It can infer return types.
It unfortunately is not very smart.
It's not very smart.
forgets this line,
## [35:30]
forgets this line,
which is perfectly fine.
Maybe this is a better way to put it.
Let answer equal to this thing,
return answer.
So, what is the type of answer?
Ideally, it would be number.
Because add dot length is greater than zero.
But typescript compiler is not that smart.
Because it only sees this line,
it can't relate the meaning
of this line and this line together.
It can't relate
that add dot length is greater than zero,
so the answer will definitely be a number.
## [36:00]
Because it can't see these relationships.
It feels that return type number
is undefined or null.
Then, our return type function is
number or null or undefined.
Ideally, it should be number or null.
But if you look at it,
it is incorrect.
If array looks something like this,
then this will return null.
That was wrong on my part.
Hopefully, this part is clear.
What does question mark, question mark, null mean?
It just means that if there is nothing over here,
## [36:30]
then you see over here.
There is a nuance of or or question mark, question mark,
which I think is around this only.
Let's see.
Node zero, question mark, question mark, null.
Return zero.
But zero or null returns null.
Here, question mark, question mark,
zero ko true samashta hai.
Or, zero ko false samashta hai.
So, actually, it is equivalent to or,
which basically means if this is false,
then fall back to this.
But, question mark, question mark,
zero ko true samashta hai.
Or, zero ko false samashta hai.
Tabhi, iska output is zero,
which is great.
That is why question mark, question mark is good over here.
Iska output is null,
because it is zero ko false samashta hai.
And hence, it fall back to null.
## [37:00]
This considers zero to be true.
And hence, it sort of remains that zero
does not fall back to null.
Do I need to install typescript to run or what?
You don't if you're using bun.
You just have to do a bun in it.
And that is it.
Write the typescript file, run the typescript file.
Bun in it.
Then bun index.ts2, run the file.
JS can do everything,
except for typescriptness.
That is the only thing typescript provide.
JS can't do a lot of things.
JS is not multi-threaded.
C++ is Rust is.
TypeScript doesn't add that.
JS is loosely typed.
TypeScript adds typescript.
How can I debug typescript more effectively?
What does that mean?
You will see an error.
LFV will tell you, you will fix it.
## [37:30]
If not, what do you use, bhaja?
I mean, you don't have to use anything.
You are no longer in the pre-bun era.
You would first convert your typescript file to JavaScript.
That time, it makes sense to have a separate folder called this,
where you would build your typescript file to JavaScript.
Now, during development and sometimes or most of the times in production also,
you will simply have the typescript file there.
You will run the typescript file.
You will not worry about converting this to JavaScript and then running it,
which is why the root and root are not valid anymore.
If we already have ZOD for validation,
why do we need typescript?
Good question.
## [38:00]
Does ZOD provide compile time or run time type checks?
What does ZOD provide run time type checking?
Does not provide compile time type checking?
ZOD code, if you remember, app.post slash signup.
Const signup schema equal to Z dot object.
Username Z dot string, password, Z dot string, something like this.
## [38:30]
And then we did const body equal to dot save pass.
Elect dot body.
Something like this we did, everything else.
This line of code actually runs to figure out types right.
So you basically run the JavaScript file and during runtime these checks.
TypeScript is for compile type checks.
Even before the code runs,
it will check the whole code, you will see,
that statically everything is right.
That is what typescript provides you.
ZOD provides you run time type check.
If node is ignoring the type errors,
it doesn't defeat the purpose of typescript.
## [39:00]
Yes and no.
It is for your convenience kit is ignoring those errors.
It's like HTML changes in text error there.
But during your CICD pipelines,
during your build process,
before you push to productions,
you will always build your code.
You will ensure what typescript are running here
before you actually push your code to production.
It is for your convenience kit is ignoring those errors for now.
And it is running.
Like in folder,
a lot of files get created.
We not use source,
then you can use it.
Let's create a folder called source.
Who is stopping you?
Move the index.ts file over here.
Let me read this index.ts.
As you have one more files,
keep them here.
Just change the start command to
## [39:30]
one source slash
index.ts.
Something like this.
That is,
there is no one stopping you
from doing the root there and out there.
You don't have to explicitly mention them anymore
in your tsconfig.json.
When working with API calls,
how do we define the types of statements
in which we store the API data?
If we store the API data,
particularly,
which type should we use?
You mentioned any type,
not good.
And more often,
API contains objects
and further keys value pair.
Correct.
That's a good question.
We are coming very soon
## [40:00]
to the next slide
which covers interfaces
which will answer your question on.
As you have more complex types,
what should I understand your question?
Question is,
what is the type?
What is the type?
What is the type?
What is the object?
Let user equal to name
Harkirat age 21,
whatever.
Iska type kya hula?
The answer is,
you know,
basically something very simple.
But we can do this very soon.
If JS is adding new features
every year than giving types
for the future,
does TypeScript give more than types?
If JS is adding new features
every year,
will they give type support
in the future?
I think the question is,
if Node.js
is adding more features
every year,
not JS,
## [40:30]
Node.js,
will they give type support
in the future?
They will probably not write
their own type system.
TypeScript does everything already.
It's a very nice,
long spec created
over many years.
They have started
to support TypeScript now,
which Bunda does
and Node.js also does now.
Pahle,
Node.js did not understand
TypeScript files.
You use the TypeScript compiler.
Now it does.
You still are using TypeScript.
You are just not using
the TypeScript compiler anymore.
The TypeScript compiler
is sort of integrated
inside Node.js.
Pahle,
as I said,
Node.js did not
understand TypeScript code,
couldn't compile TypeScript code.
Now it can compile TypeScript code,
compile TypeScript code itself.
The final file
will still look the same.
A .ts file syntax
No one is going to create
## [41:00]
their own new type spec
in JavaScript.
How does T.js infer TypeScript
or explicit mentions?
I mean,
I think that's all that.
It is,
it does static analysis.
It understands
that the code of two paths
can be done.
You know,
it understands
that the code is
there are only two paths
over there.
Either it is going to
return over here,
which I know for a fact
is number or undefined,
or it is going to return
over here,
which I know for a fact
is null.
that can get returned.
You have a type
was null,
that can get returned.
And hence,
the function's return type
## [41:30]
is inferred to be
number or null or undefined.
In this story,
number or null.
Because here is the number
where it is null.
So it does static analysis.
That's it.
It does static analysis.
That's it.
That is how it
for the final file type.
Like,
more questions.
Why use Zord
if types of checks
types before running?
Question.
Why do you use Zord?
Because
when people are going
to hit your endpoints,
that will happen
at runtime,
right?
It is,
you don't know
## [42:00]
if the user is going
to send something valid
like this.
Or if they're going
to send something invalid
like, you know,
this is like invalid syntax.
This is not what
you expect the user to send.
But this check can only
be done during runtime.
Some checks can be done
during compile time.
But your end user
is sending Rekt.Body
unless the code
is actually running.
You will never know
the user
and you can never
do runtime checks on it.
That is the difference
between runtime and compile time checks.
Some checks can be done
on compile time.
Sometimes some checks can't.
If the end user
is sending you data
on runtime,
you will have to do
## [42:30]
type checking at runtime.
That is the whole premise
of Zord.
Zord introduced
these days ago.
That is the whole premise
of Zord runtime type.
How to use typescript
browser HTML?
Your browser does not
understand TypeScript.
Only understands JavaScript.
So you can link
a TypeScript file
which eventually gets compiled
to JavaScript.
But browser
what typescript
can't be
samajh nahi.
Browser ko JavaScript
he samajhata.
Node ko bhi
up until a few months ago
set of JavaScript
he samajhata.
Now Node has added
support for TypeScript.
Maybe in the future
browsers add support
for TypeScript.
They don't understand
TypeScript right now.
Browsers will never
access support for TypeScript
by the way.
Because no one wants
to spend the browser
capabilities on doing
runtime compile checks.
Back in said TypeScript
file like that
browser so compile
## [43:00]
no one is going to do that.
That makes no sense
for whoever creates
a browser specifications
for browsers to support
TypeScript.
Browsers will always
only support JavaScript.
Can a context-free
grammar generate
a regular language?
Can you elaborate
can we use
using these things
Let's read the project
and so I'm happy
how to know
that I should use
runtime or compile time.
You should cover
all your cases
in compile time.
Some things can't
be covered by compile time
which is unused
runtime.
That is the one.
1 plus easier
## [43:30]
remote speed
then why we are
using stress plus 1?
It's easier.
Alicia has
early learning curve
as a new framework.
So Rust is
100 times better.
C++ is even better.
Why does everyone
not use C++?
Because it's harder, right?
There are pros and cons
using everything.
If static type is
so good
the dynamic type
then why
do not make
Tt
typed version
of Ts
or title
typed version
of TypeScript
every big org
will use TypeScript
and not use
JavaScript.
It is 100 times
better.
You will never
see any code base
that uses
JavaScript
any big code base
that uses
JavaScript.
Can we have
## [44:00]
one project
separate class
on 1.js
and we can use
Zord
in Rust also?
Zord
in Rust also?
We can have
separate class
on 1.
There's no need
for separate
class
on 1.
It's just
another runtime.
It just runs
the same code
using a different
command.
That's all you
need to know.
And hence
the need of
another class.
Hopefully
can we proceed
already?
Next things are
hard guys
and it is
almost an hour
down.
Can you understand
all of us?
Okay.
92% is good.
I will proceed.
What was the other
question?
Interface
type of object?
Here comes the
## [44:30]
answer.
Interface.
So
let me give a
better example.
I think it will
help you guys.
Let me do a
one add
express.
And now
we are writing
an express
server in
TypeScript.
Import express
from express.
One thing about
TypeScript,
it will come
eventually in
this slide also.
If you are
using TypeScript,
you can use
this modern syntax
for importing.
Import express
from express.
Rather than
using const
express
equal to
require express.
Rather than
using this,
you can use
this.
Const
app
equal to
express.
app.post
sign up.
## [45:00]
And
app.listen
3,000.
Hopefully
all of us
can read
this code.
One thing
I would
like to
tell you
is
express
is a
very old
library.
Express
is a
very old
library.
It was
written in
JavaScript
and not
TypeScript.
Whoever
wrote
express
did not
write in
TypeScript
even
today.
If you
go to
express
you will
see
all the
express
code base
is
written
in
JavaScript.
It's
like
six
JavaScript
files
and
not
TypeScript.
So
effectively
it is
not
really
compatible
with
TypeScript
products.
Express
## [45:30]
doesn't
work
directly
with
TypeScript
projects.
So
someone
has
written
its
types
in
a
separate
project.
You also
have to
add
its
types
that
thankfully
someone
has
written.
Whenever
you see
this error
cannot
find
a
declaration
file
for
XYZ.
That
means
that
library
was
written
in
the
pre-TypeScript
world
in
JavaScript
and
hopefully
it
will
happen
when
you
add
Mongooos
in
the
future.
If
you
try
to
import
it,
if
## [46:00]
you
add
JSON
web
title
in
a
TypeScript
project
it
says
could
not
find
a
declaration
file
for
JSON
what
does
that
mean?
TypeScript
types
in
TypeScript
hence
you
always
have
to
add
at
types
slash
JSON
web
token
and
then
it
will
be
compatible
with
your
TypeScript
project
in
our
case
we're
doing
this
now
the
record
body
key
const
body
equal
to
what
shape
do
you
want
to
your
## [46:30]
body
should
look
something
like
this
let's
call
it
sign
up
input
interface
sign
up
input
username
string
password
something
like
this
then
you
will
do
whatever
you
know
push
to
DB
and
then
you
will
do
s.json
whatever
message
signed
up
something
like
this
this
is
what
your
end
point
would
look
like
now
technically
we
have
added
a
type
over
here
which
is
great
now
I
can
do
you
whatever
## [47:00]
username
equal
to
body
dot
password
username
I
have
made
my
life
very
easy
as
a
developer
by
adding
this
type
over
here
sign
up
input
type
which
is
an
interface
a
more
complex
type
string
is
a
simple
type
number
is
a
simple
type
null
is
a
simple
type
undefined
is
simple
type
this
is
if
you
want
to
create
an
object
interface
sign
up
input
and
whatever
fields
it
now
you
might
think
I
## [47:30]
have
added
types
over
here
I
don't
need
anymore
because
I
have
added
this
type
over
here
if
the
user
sends
me
username
complex
object
and
then
no
password
you
might
think
that
but
you
have
to
remember
TypeScript
only
works
during
compilation
if
I
run
bar
index.ts
TypeScript
coding
now
what
is
running
JavaScript
code
does
not
have
this
does
not
have
this
code
## [48:00]
hence
you
need
sort
over
here
type
script
type
type
type
request
of
any
that
is
why
type
is
not
complaining
but
this
can
cause
problems
in
production
which
is
why
you
need
a
runtime
object
of
sort
to
actually
check
things
if
body
dot
user
name
is
not
equal
to
string
if
type
of
this
thing
is
not
equal
to
string
then
throw
## [48:30]
an
error
and if
type
of
whatever
password
is
not
equal
to
string
then
throw
an error
if
password
length is
2003
so on
and so forth
and so on
provides
run
type
checking
what
I'm
doing
over
here
is
compile
time
which
just
helps
me
in
this
user
input
username
string
password
string
only thing
this helps
me
is
body
dot
key
two
extra
things
are
password
it
makes
my life
easy
as
developer
if
I try
to write
something
else
but
these
are
all
compile
## [49:00]
time
checks
this
is
not
a run
time
check
hopefully
that
is
fear
coming
back
to
interfaces
how
can
you
assign
types
to
an
object
for
example
an
object
like
this
the
answer
is
interface
user
first name
string
last name
string
age
is
number
so
and so
assignment
one
create
a function
is
legal
that
it
has
to
or
false
above
18
takes
user
as
input
let
user
one
equal
to
first
name
last
name
sing
email
age
money
do
let
say
I'm
young
question
## [49:30]
is
function
is
legal
we'll
take
a
user
as
an
input
type
will
be
user
if
user
dot
age
is
greater
than
18
return
true
else
return
false
is
the
return
type
inferred
yes
what
is
inferred
to
boolean
can I
return it
write it
myself
I can
and
you know
I can
call
is
legal
with
user
one
and
user
two
and
so
yes
it
returns
two
because
user
one
age
is
22
if
I
change
user
one
is
11
it
returns
false
so
hopefully
you
## [50:00]
understand
how can
you define
an
interface
how can
you provide
the type
to be
an
interface
how can
you take
an
argument
type
to be
an
interface
assignment
number
two
one
thing
about
interfaces
that
is
usually
very
irrelevant
but
it is
a good
interview
question
and hence
good to
know
which
is
interfaces
have
another
special
property
never
will
you
use
it
I have
never
seen
this
being
used
but
you can
implement
interfaces
as
a
class
what
## [50:30]
if
I
define
a
person
interface
with
two
variables
and
a
function
I
can
write
a
class
manager
implements
person
I
can
say
which
basically
means
name
which
will
be
attached
to
this
class
this
dot
name
equal
to
name
this
dot
age
equal
to
age
number
and
## [51:00]
create
function
define
the
class
that
implements
person
you know
manager
we can
greet
him
better
you know
hi
there
picture
phrase
versus
I can
create
another
class
for
employee
which
you know
## [51:30]
I can
write
what
have
I
done
I
have
created
an
interface
and
then
I
have
implemented
that
interface
as a
class
which
is
a
feature
that
it
provides
which
you
rarely
use
what
you
actually
use
interface
exist
in
Java
as
well
and
then
implemented
the
classes
very
similarly
but
if
you
want
something
like
this
you
generally
use
abstract
classes
which
is
you
know
an
abstract
class
is
also
abstract
## [52:00]
class
class
class
shape
name
but
abstract
function
abstract
and
this
is a
concrete
non-abstract
function
you can also
implement
these
but
this
is
a
JavaScript
feature
abstract
class
is
just in
Java
as well
interface
is a
type
feature
interface
is
in
Java
as well
you
can
create
an
interface
and
you
can
implement
classes
on top
of
an
interface
what
does
it
mean
to
implement
a
class
there
should
be
an
associated
age
then
then
error
will
say
manager
incorrectly
implements
person
## [52:30]
name
attached
and
hence
we need
an
age
here
as well
if I
remove
the
grid
function
then
person
may
grid
function
here
if you want
to create
a blueprint
of a
class
which already
is a blueprint
of an
object
you can
use
interfaces
to create
a blueprint
that is
followed
by
class
on
and
class
a
special
property
of
interfaces
you can
implement
classes
on top
of
interfaces
or
interface
exact
term
use
for
the
same
thing
90%
would
help
88%
## [53:00]
good
here
in the
next
slide
which does
something
very similar
which is
types
very
similar
to
interfaces
types
that you
aggregate
data
together
rather than
writing
let
p1
equal
to
name
age
22
let's
say
t2
name
Raman
age
25
let's
say
something
like
this
I can
also
change
this
syntax
to look
something
## [53:30]
like
this
type
person
equal
to
a
interface
person
or
type
person
equal
to
a
both
do
the
same
thing
interface
person
type
person
equal
to
something
but
this
may
equal
to
other
the
question
is
why
would
you
use
type
over
interface
or
interface
over
type
interface
person
to
name
string
age
number
this
and this
are doing
the same
thing
why
would
I
use
interface
when
would
I
use
type
when
would
I
use
type
type
you can't
type
you can't write class
## [54:00]
manager implements
person
this
implements
only works
for
interfaces
and not
types
second
difference
is
types
it lets
you do
a few
other
things
it's
very
similar
to
interfaces
but
they
let you
do
a few
other
things
which
are
number
one
unions
type
## [54:30]
string
or
number
equal
to
either
string
or
number
let
pin
code
can be
a string
or
can be
a number
let's say
this is my
pin code
let's say
Canada
pin code
but
India
pin code
it is
something like
this
and then
you know
pin code
can be
either
string or
number
if you want
such an
aggregated
type
you can
write
type
pin code
equal to
string or
number
and here
you can
## [55:00]
lose
pin code
you cannot
write
interface
pin code
equal to
you have
to do
a union
and it is
very confusing
why it is
a union
an intersection
because it looks
like an intersection
but it is actually
a union
these are called
unions
when it is
or
it is
why this is
called a union
is a good
discussion
we can get
into
but this is
called a union
then you have
## [55:30]
to use a type
no way to do it
via interface
second thing is
intersection
which is
type employee
equal to this
thing
and type manager
equal to this
thing
you can write
something like
type super
manager
equal to
employee
and
which in this
case would be
basically it's
the same as
same type
super manager
equal to
name
string
start date
department
state
name
start date
## [56:00]
department
but this is
called an intersection
only allowed in types
you cannot write
interface
super manager
equal to
have to be
attacked
hopefully that is
clear
very close to
interfaces
differences
types
like you do
unions
and intersections
interfaces
can be implemented
by classes
other than that
both can be used
interchangeably
user
## [56:30]
which has a
first name
string
last name
string
you can
make it
an interface
you can
make it
other than
the fact
types
why
is this
called
a union
and why
is this
called
an intersection
because
this
actually
looks like
a union
looks like
## [57:00]
an intersection
is a union
if you know
this contains
everything that is
## [57:30]
just of type
employ
that includes
something like
this
name
start date
this
is also
valid
employee
employee
when
diagram
if I write
type
user
if I write
let you
equal to
user
oh sorry
you
user
equal to
first name
last name
something
and then
## [58:00]
age
but
this
is
considered
a valid
set
there
will be
some
portion
here
which
will
have
name
start date
and
department
this
among
all
the
possibilities
there
exists
one
such
possibility
or
one
such
section
which
has
all
the
possibilities
of
names
all
the
possibilities
of
start
dates
all
the
possibilities
like
infinite
and
similarly
for
manager
this
## [58:30]
is
a valid
manager
name
department
but
somewhere
there
is
a valid
thing
that
looks
like
this
this
means
there
is
name
and
department
but
there
is
also
a
start
and
if
you
really
look
at
it
intersection
which
is
this
thing
and
this
thing
the
intersection
is
the
final
subset
right
the
final
thing
team
lead
is
which
is
effectively
## [59:00]
the
intersection
of
this
even though
it
looks
like
a
union
team
lead
is
actually
the
intersection
of
this
which
is
everything
that
has
name
started
and
department
and
everything
that
has
name
started
and
department
over here
the
question
is
how
was
this
valid
for
an
employee
but
name
started
random
1-2-3
name
started
ASD
name
started
department
among
the
all
subset
of
values
that
exist
which
are
valid
employees
there
is
a
smaller
subset
that
exists
that
## [59:30]
is
what
the
final
team
lead
type
which
is
why
we
call
this
an
intersection
and
you
know
if
this
is
all
the
valid
booleans
which
is
true
and
false
and
this
is
all
the
valid
numbers
which
is
1-2-3
dot
dot
infinity
path
then
what
is
number
or
boolean
it
is
the
if
I
write
let
x
equal
to
this
thing
then
even
though
it
looks like
intersection
it
is
actually
the
union
of
this
and
this
side
x
can
be
anything
over here
x
## [60:00]
is
the
union
of
this
and
this
which
is
why
even
though
it
looks
like
an
intersection
it
is
actually
a
union
even
though
this
looks
like
a
union
it
is
intersection
versus
union
typescript
confusing
reddit
i think
it was
this one
i remember
the earlier
it was
white
if you
## [60:30]
want
i think
i forgot
this one
if this
was
confusing
cool
this is
how you
specify
max value
now i can
pass
you can
also
write
an
interface
user
filtered
users
as a
function
that
takes
an
array
of
users
as
an
input
returns
an
array
of
users
whose
age
is
greater
than
equal
to
18
copy
this
code
basis
here
what
is
it
doing
one
## [61:00]
has
age
of
21
one
has
age
of
16
you
know
input
is
user
array
which
is
valid
user
user
user
interface
user
array
as
input
and
if
it
turns
another
user
array
if
you
look at
it
input
type
user
array
output
type
also
user
array
just
filtered
set
of
users
whose
age
is
greater
than
equal
to
18
but
do
we
understand
everything
until
this
point
including
arrays
good
## [61:30]
92%
is
very
good
last
three
difficulties
enums
are
imp
unless
you
already
know
generics
from
our
rust
discussions
you
will
not
be
able
to
understand
generics
in
the
last
next
30
minutes
we
can
pause
here
if
you
have
gone
through
the
rust
classes
they
are
almost
exactly
the
same
as
what
we
have
seen
in
rust
and
come
to
next
week
off
line
video
hopefully
## [62:00]
in
the
last
time
which
is
how
do
you
import
export
in
typescript
using
the
more
modern
syntax
you
know
whatever
models
dot
yes
import
mongoose
from
mongoose
cost
user
schema
equal
to
mongoose
dot
schema
username
string
password
string
and
const
user
user
model
user
## [62:30]
model
user
schema
how are we exporting user schema user model until this point we were exporting it like this module dot exports equal to user model
how do you export it using the modern syntax import user model equals require dot slash models this is how we export it this is how we import it hopefully how do you export like this how do you export like this how do you import like this
this is how do you import like this how do you import like this how do you import like this the more modern syntax to do it is export as a second export const user model you can also write it like this export cost user model
this is how do you import like this how do you import like this how do you import import import user model from dot slash this is how you export this is how you export this is how you import
## [63:00]
This is how you import. I can export multiple things here.
Just say, you know, user schema, I can have, you know, to do schema.
## [63:30]
Which has a whatever, you know, title, description, you get the idea of user ID.
I can export another thing here, export const, to do model, equal to mongoose.model, to do, to do schema.
And I can import it here like this.
So that is how you can export multiple things. This is how you can import multiple things.
Then you can return it by default. Export default user model.
## [64:00]
If you export something by default, you import it also by default.
When you import brackets from express, is this a default export or a constant export?
Because we have brackets in the middle, brackets in the middle, we import it.
User model default export.
So not a default export, a constant export. How do I import it like this?
If you have a constant, then you have brackets in the middle.
If you have default, then you have default.
## [64:30]
If you have default, then you have default.
How do you export and import not using the older syntax, but using the more model?
TypeScript syntax.
TypeScript the wrong word for it, but that's fine.
That's fine.
Beautiful.
Now we have two things, guys.
Enums and generics.
This is a little bit of a digestible.
If you have done Rust class 3 or 2, we have covered generics and enums in that.
Class 2 is the enums and class 3 is the generics.
TypeScript generics and enums are very similar.
But I will cover it in either next week, and then after we do this, we can start a project.
## [65:00]
Backend project.
Next week, let's do this and backend project, and then next week, we will start React.
Or if I make an off-end video on this, enums and generics, then next week also we will do just a project.
Now I will open it up for Q&A.
Two things I will say in the next.
Enums and generics are the rest.
Q&A open.
To simplify the developer side, it only checks the code and not the inputs the user is actually sending.
That is correct.
That is correct.
Also, can you please add some more off-end videos on code 3 for understanding?
One more stop.
One more time, Mikey will tag me.
## [65:30]
Beginner should build frontend in AI or not?
I don't know.
Probably not.
I mean, yeah, probably not.
How much will you skip the process?
Don't do that.
Do you use PM2 on VPS or other services?
I use Kubernetes for everything, but for a beginner, PM2 or VPS is fine.
What is the function of TS config?
Fine.
It dictates a lot of things.
When you are compiling your typescript code to JavaScript, when you are running it.
It is a configuration of my typescript.
If I open this on this one and allow implicit any code false.
## [66:00]
Now, my index.ts can be written in this code.
Function sum a, b.
Return a plus b.
No implicit any.
No implicit any.
Yes.
Now this, this error went away.
But otherwise, I could do that.
Error comes back.
Based on these configuration variables.
You can do a lot of things.
One of the things.
How strictly you want the compiler to secure types of code.
How often you use types or just interfaces?
I don't even remember.
Use either.
Well, yeah.
Types have certainly.
A lot of times, you can't use interfaces.
Because you have unions and intersections.
So, you have to use types.
Otherwise, it doesn't matter.
## [66:30]
I use them very interchangeably.
Next, you want to offer techniques.
Sure.
If you want to offer techniques.
If you want to offer techniques.
So, you have to use types.
Otherwise, I use them very interchangeably.
Next, you want to offer techniques.
Sure.
If you want to offer techniques.
If you want to offer techniques.
If you want to offer techniques.
Sure.
If you want to offer techniques.
So, today's class will be cool.
You'll probably have YouTube.
If you don't come here.
If you don't come here.
So, I have a code model.
Nice class.
It will be like a very simple class for some of you also.
Should I go to your school head preparation?
I don't know.
Probably not.
I mean if you have already enrolled in superintendent,
just take access from Mikey.
Why title not doing error?
Because we are not mentioning the type of.
Beautiful question.
## [67:00]
Your question.
When I am writing this code.
Report express from express.
Const.
App equal to express.
App.post.
Flash sign up.
The second function.
I have given it.
I have given it.
I have given it.
So, I have given it.
I have given it.
Because you are calling a function.
You are calling a function, which is already defined. It knows that this function will return. It knows that this function will return. It will return. It will return. If I add it separately.
## [67:30]
If I add it under it, it already knows that the app.post is a second argument. It already is a function which has request, request and response.
## [68:00]
You don't have to give it in. Good question. Should I learn system in depth or back-end? What do you mean system in depth? Approach of learning. I have no idea what your question is.
Should I learn system in depth or back-end? Confusing in thing. I am building assignment. I am not generating code by address.
How could it be solved but not learning? Turn off GPT. It is pretty simple. People used to be quoting before GPT also. Maybe it took them longer.
How could it be solved? Do you have limited time in your life? How busy are you? You have to choose one. I think both are very interesting to me. I would know both. If you are crunched on time, I want to do one system in depth. I think. If you are crunched on time, that will require a lot of attention compared to system design.
## [68:30]
is a lot of dumb making. Generally, the best way to learn system design is to build back-ends, push them to production, users come, you fail and then you realize that we should fix it.
That is the best way to learn system design of anything. That is not feasible because you will not have users. And hence the second option is that you go through videos, whatever you learn it to do.
## [69:00]
Not practical, but passive system design. Unless you see that issue in production, you can just assume that you are reasonable as well.
But arriving at that at first is what is actually system design. I would urge you to just go back in the process. We end it here. I will see you guys Sunday where we will finish Rust.
Last set of topics in Rust. Next week, we will move on to smart contracts. I will leave it here. I will see you guys next one in the next one. Bye-bye.
