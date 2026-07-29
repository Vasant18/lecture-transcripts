# Generics, enums, imports, exports | Cohort 2

## [00:00]
quickly recap from the top what all we have discussed until now. Number one, we have discussed
the various types of languages, specifically strongly typed versus loosely typed, Java CC++
being strongly typed languages and Python and JavaScript being loosely typed. Because of the
loosely typed nature of JavaScript, TypeScript was introduced as a new language to add types on top
of JavaScript. What is TypeScript? It is just a language, almost specifically it is a strict
syntactical superset of JavaScript and it adds optional static typing to the language. What this
means is it is just all the original JavaScript syntax that you can write plus some things on top that
## [00:30]
give you type safety. In the end, JavaScript is what reaches the browser and the Node.js. TypeScript
is just a language in which you write code that eventually gets converted into JavaScript. The TSC
compiler or more specifically TypeScript compiler is something written by the folks at Microsoft that
lets you convert the TypeScript code into JavaScript code. So if I write some basic TypeScript code here,
const x colon number equal to one. If you run the TSC command, it will convert it into this JavaScript
code, which as you can see, does not have the TypeScript bits that you see here. This conversion
is done by the TypeScript compiler. And there are a bunch of other famous popular compilers that I've
## [01:00]
mentioned somewhere here. If not in this slide, there's a different one. The famous ones are ES
build, there's one called SWC or SWR, I'm forgetting, and a bunch of others that let you do the same
thing, convert TypeScript to JavaScript. Then we understood some basic types, numbers, strings,
booleans, nulls, undefines, and did a bunch of practice problems. Would urge you to try these yourself
if you haven't yet. Understood the TS config file and some standard configurations that you can change
here to change your output from the TypeScript to JavaScript conversion. Lastly, we discussed interfaces
## [01:30]
and types, differences between them, why are they used, what are the things that interfaces let you
do and types don't, what are the things that types let you do and interfaces don't. And usually what
should you use? Wherever you can use interfaces, you should use interfaces. If there's a place where
you cannot use interfaces, which is specifically things like unions and intersections, is where you
should use types. This is all we've done until now. Now let's get into arrays and typescript. I think
we've done this as well. Let me quickly recap this. It's just how would you represent arrays in
## [02:00]
TypeScript and the answer is you add the array annotation right next to it. If you know there's a function
called max value that needs to take an array as an input and return the maximum value in that array,
the type of this array will be number followed by the array notation right here. Another good example
here was if you want to filter all the users, where a user is of type, user array. So if you have to
filter all the users that are above the age of 18, find all the legal users who can vote in a country,
then the argument to this function is user, which is this interface right here, followed by the array
annotation. So that's how you can do filtering or that's how you can use array types in TypeScript.
## [02:30]
That's a brief of what we've done until now. Next, let's understand this thing called enums.
Enums are not a JavaScript or a typescript specific concept. They exist in many languages.
They stand for enumerations. Enums in TypeScript are a feature that allow you to define a set of
named constants. This part is important. Let's try to understand what that means.
The concept behind an enumeration is to create a human readable way to represent a set of
constant values, which might not, which might otherwise be expressed either as a number or as
a string. Too many things have been written in these two lines. Let's understand this better with an
## [03:00]
example. Let's say you're asked to write a game where you have to perform an action based on whether
the user has pressed the up arrow key, down arrow key, left arrow key or right arrow key. So the user
will be expected to press one of these four arrow keys and that arrow key will reach this function.
The question I have for you is what should be the type of key pressed? Should it be a string?
Should it be a number? What should the type of key pressed be? Again, logic does not matter.
We are not worried about the logic. We're only worried about what should this argument be? Given we
know it can either be up, down, left or right. How would you represent these four values? Should
## [03:30]
it be a string? Key pressed can either be up or down or left or right? Should it be a number?
One means up, two means down, three means left, four means right? Or should it be something else?
Let's try to maybe code this quickly locally. There's not much to code. I can copy this
and paste it here. As you can see, it gives me an error that says its value, it's implicitly has
any type. So I have to give it a type. The type I'm going to give it for now is let's say string. So now I can
call it like this up or do something down so on and so forth. What is the problem in this approach?
The first problem is I can give it any random value and TypeScript won't complain. TypeScript
## [04:00]
won't be like an array. I cannot accept down random g as an input. TypeScript feels like
okay, I expect a string. It has been given a string. And of course, your logic will fail. Your
logic will eventually be something like, you know, if key pressed equal to up, then do something
so on and so forth. There will be like four if checks here. And this does not lie in any of
those if checks. Wouldn't it be nice if TypeScript upfront tells you, if TypeScript during your
compilation step only tells you, okay, there is some bug in your code base. Do something,
cannot accept this as an input. How would you enforce that? There is one way to enforce
## [04:30]
that, which is without using enums. Way is, you can define a new type here, call it whatever,
key input. And you can say, this will be either up or down or left or right. And you can say,
this is not a string. It is either of these four values. And now as you can see, TypeScript
begins to complain. TypeScript is telling me, you cannot give this as an input. And we have
found a bug in our application. If a developer wrote something bad here, we can in the compilation
step itself tell them, something is wrong. So this is great. This is one way to get rid of
## [05:00]
the problem. Okay, this needs to have a more constrained set of inputs, up, down, left and
right. Not a string. But what are these? These are sort of constants, right? Up is up is a
constant, d-o-w-n is a constant, left is a constant, right is a constant. And what are
enumerations? Enumerations in TypeScript are a feature that allow you to define a set of
named constants. This you will see across languages. The other line is also important. The
constant, the concept behind an enum is to create a human readable way to represent a
set of constant values. You might say, this is already human readable, up, down, left,
right. Why do I need to add more human readability into this? Yes, you have a good point. Let's
## [05:30]
look at the syntax of enums and then see why enums might be slightly more human readable than
what we see over here. You can make it string, you can make it numbers, you can also make
it much more strict like we have over here. But what should you make it? You should make
it an enum. The best thing to make it is an enum. And this is how you define an enum.
Rather than writing type something equal to these four values, you can write enum direction,
whatever name you want to give it, has four types up, down, left and right. Notice the
syntax. It's very different from the syntax of type. There is no equal to here. It's simply
## [06:00]
enum, the name of the enum and the values that this enumeration can take. Enum stands for
enumeration, which means you can iterate over some constant values. In our case, we only
have four, we could have two, we could have one, we could have a hundred values. You can
define all of these here. And you can say, do something will not accept key input. It will
accept direction. Isn't this much more readable? Keep as direction either up or down or left or right. And whenever
you are calling it, you will call it with direction dot up or direction dot down, so on and so
forth. And you're happy also, here also, you will check direction dot up, direction dot down.
## [06:30]
So on and so forth. So we have just made things slightly cleaner to read compared to this. Does this
## [07:00]
still work? It still works. You can always use enums and types interchangeably, but this is better for a
few reasons. Number one, okay, you know, you don't, you can always over here, type direction dot, and it'll
give you nice suggestions. Okay. This can be down, up, left or right. Versus, you know, when you're
trying to write it like this, then there's no suggestion. I mean, you can still get suggestions if I'm
being honest, if you hover over it, and if this was, you know, key input, you could argue, you know,
## [07:30]
there is a way for you to read through the code and eventually reach here and then understand you have to write up.
But it's much better for you to just, you know, write direction here. And then ESVS code gives you a bunch
of suggestions, you can choose from one of these four values. That's one of many benefits of using
an enum over a type like this. Cool. So what is an enum? Something you use when you know that there are
limited set of inputs to this specific function. And these are like constant values. They can either be
up, down, left and right. Cannot, you know, be a randomly generated value, like diagonal, top left,
## [08:00]
bottom right or something like that. Cannot be west, east or, you know, random value. It can be only one of
these four values, so you can define them in an enum. Cool. Now, let's see what the JavaScript code of
this looks like. This is the TypeScript code for it. If this is the TypeScript code for it, let's look
at what the JavaScript equivalent of this code would be if I run psc-d. If I open the a.js file,
notice something. Actually, let me do one more thing. Let me do a console.log direction.down. It's
always very difficult to read these JavaScript files because as you can see, there's too much code here.
## [08:30]
But let me do one thing. Let me log direction.down and direction.up also.
Okay. And let me run dsc-b. And then let me run the final a.js file.
What do you think will get logged on the screen? What do you think direction.down is, direction.up is?
It's, as you can see, 1 and 0. Direction.down
is 1 and direction.up was 0. Can you guess by this logic what this might be? It'll be this,
and right would be this. So, in the end, enums have no vajood. It's not like they will ever reach your
JavaScript code. Even though you see where direction here, there is no concept of an enum here. And
## [09:00]
finally, when the if checks are happening, this direction.up is effectively just 0. So, it'll be
very hard for you to read the JavaScript code and understand that direction.up is 0. But if you
looked at it, direction.down, what did it log? It logged 1. Direction.up, what did it log? It logged 0.
It comes to tell you, in the end, it's just creating a new direction object here, where direction of up is 0,
direction of down is 1, direction of left is 2, right is 3. These are the values that it assigns to these enums. So it's just a
virtual concept in TypeScript. It never translates to anything here. It's not, enum does not exist as
a keyword in JavaScript or something that JavaScript even understands. Enum can only be used in a TypeScript
## [09:30]
file and in the end, under the hood, it converts these values into 0, 1, 2, 3, or like if you have
another value here than 4, so on and so forth. It's just much easier to read when you're writing TypeScript code
because you can pass values like this, this can do if checks like this, so on and so forth. You can always look up
direction.left, which makes sense. This is what the one of four variants of direction is. All right,
cool. That's what enum is. This makes code slightly cleaner to read out. The final values stored at
runtime are still a number 0, 1, 2, and 3. We tried logging direction.up and what did we see it got
## [10:00]
logged? 0 got logged. Again, if you log down, 1 will get logged, so on and so forth. Question you might
have in your head is, what if I want to change these values? If I don't want them to be 0, 1, 2, and 3,
I want them to be a string at runtime. If someone logs direction.down, I want down to get printed here,
up to get printed here, so on and so forth. I still want the TypeScript developer, the person
who's writing the TypeScript code to use these annotations for them to write this clean code.
But I want kaha runtime day, this actually becomes down. This becomes up. So you can write
basically code like this when you're defining your enum. Kaha bhai, up represents up,
## [10:30]
up, the string. And as soon as you do this, as you can see, it tells you, if you've changed the first one,
then you have to give all of them some string value. You cannot just give one thing a string value,
and then TypeScript cannot infer what this might be based on that. So either you give num1 a value,
then TypeScript will be like, this will be 0, this will be 1, this will be 2, this will be 3,
or if you've given one of them a type, you should give all of them a type. Now, if I read on this code,
you will see down and up gets logged, because now at runtime also, if I open a.js,
direction of up is being set as up, down is being set as down, so on and so forth. So what did we
## [11:00]
learn? This is how you can define an enum. And if you want to give it a value, you can explicitly give
it a value. One more thing I'd like to point out here, you can also do this. If you want,
I still want them to be numbers, but I want it to start from 1, and this be 2, and this be 3,
so on and so forth. So you can be like up is 1, and it will automatically make this 2, 3, and 4.
So there's one special case here, if you want them to go from 10, and then 11, and then 12,
and then 13, you can give the first one a value, and the rest of them will get value automatically,
or you can give all of them values if you want, 10, 100, so on and so forth. I'm not even sure
what the value will be in this case. We can always log and see. But if I make this 1,
## [11:30]
and then if I rerun tsc-d, I see this becomes 2, this becomes 1, that's what gets logged here.
If I make the first one 10, then they'll probably become 11 and 10, let's see. Yeah, 11 and 10.
If I make the first one 10, the second one 20, then I don't know what will happen, probably be 10,
20, 30, 40. Yeah, 10, 20, look right, let's also log left. No, it's 10, 20, and 21. So 10, 20,
and then here onwards, they're all going incrementally. You will never do this, by the way,
## [12:00]
you'll never partially give it values and not give it values later on. You'll either let them be 0,
1, 2, 3, like this, or you will make them strings. Usually you will see one of these two things
happening. When you're making it a string, you have to give all of them a value up, down, left,
and right. All right. In the end, this value does not matter because throughout your codeways,
you are using direction.down, direction.left, type is direction. You are never using up. You can,
you of course can do this, but then that takes away the purpose of introducing the enum. The purpose of
introducing the enum is now, everywhere you use this, you write this clean syntax, keep as equal to
## [12:30]
direction.left, call it with direction.right, log direction.down, so on and so forth. You don't
ever use constant literals. You don't ever use this. Yeah, equal to left. You use this. Yeah. All
right. That's what enums are. Let's see if I'm missing something here. Yeah. A common use case in
express. So this is one code I wanted to take you through really quickly. We have written express many
times now, const app equal to express. And in express, let's see, there you go. In express,
we return various status codes, right? If there is some issue here, we return some 411 status code,
## [13:00]
and then if everything is right, we might return some, you know, 200 status codes, so on and so forth.
If it is 200, you don't have to give it a value itself. You can simply do s.json. By default,
the status code is 200. You know, there are some standard status codes you will send back, you know,
200, 404, 411, 500, so on and so forth. So here also you can create an enum. Okay. By response,
status is an enum. SuccessPay returns 200, not found 400, and error 500. And rather than putting
411 everywhere, or 404 everywhere, you can simply put this, status.notFound. What benefits does this
## [13:30]
give you? Benefit number one, much easier to read this than, you know, 411. No one knows what 411
represents. But a developer can read, okay, response status.notFound, enum.notFound. This
probably represents the not found status code. That's benefit number one, easier readability of a
constant. Benefit number two is, let's say you have two routes, and both of them use notFound,
and then suddenly the notFound status code changed from 404 to 411. Then you can make that change in
just one place. You can be like, notFound is 411, and then all of these will start to return 411,
versus if these were constant littles, then you would have had to look through your code base. Okay,
## [14:00]
where am I using 404, and make that code change everywhere, versus now you can make that code change
in a single line. Cool. That's what enums are. A popular use case you might want to build, or you will see,
is this key. The standard status codes that your application returns are usually created as enums,
similar to this one that you see right here. That's all I had for enums. Would urge you to try all of
these one by one. All right, next up comes the most interesting and hard concept of TypeScript, called
generics. Generics are a language independent concept. They exist in C++ as well, you'll see them across
## [14:30]
many languages. Let's learn them via an example. All right, slightly hard concept, bear with me for some time.
Problem statement. Let's say you have a function that needs to return the first element of an array.
Array can be either of type string or an integer. How would you solve this problem? I repeat,
what is the problem? Okay, given a function max first l, which takes an array as an input,
which is of type array of either number or string. And it needs to return arrow of 0. All right,
## [15:00]
this is the function that you had to write. You can write it in a different way. You can create a type,
input equal to number or string and make this an input array. This is a slightly cleaner way to write it.
Given this, let's see what the problem statement says next. What is the problem in this approach? Can
you guess already? Given this code base, given this TypeScript code base, what is the problem in this?
Let me share a few. Const value equal to first element of one,
harkirat_sync. I give it two values. It should return me the first value, which is harkirat. What
## [15:30]
will happen if I log value here? As you might have been able to guess, harkirat gets logged. What is the
problem in this approach? Let me share that. Let's say I want to print the final thing in uppercase. So I
want to call value dot two uppercase, which is a function that exists in JavaScript. If I go to my
console here and I type harkirat dot two uppercase, it gives me harkirat in the uppercase. So you can
always call two uppercase on a string. And here, if you look at it, I have given it two strings as an
## [16:00]
input. So what should the type of this thing be? If TypeScript was really smart, it would have known
string came as an input. Two strings came as an input. So what this will return will probably be
a string. And hence the value of this would have been a string. And TypeScript wouldn't have complained
here. What is the complaint that's happening here? It is property two uppercase does not exist on type
input. More specifically, property two uppercase does not exist on type number. You cannot do one dot
two uppercase. You can do harkirat dot two uppercase. You cannot do this. And TypeScript, even though it
## [16:30]
should have been smart enough to know, this returns a string. But if you hover over it, you can clearly see
TypeScript says, bro, I got input array. I feel like this will return input. Could be a string,
could be a number. It's not necessary that this returns a string. You might argue,
I have clearly said, both the things are strings. How does TypeScript not figure out, given two
strings, the value that it should return should be a string. The answer here is because TypeScript
cannot run any code. As I've said this many times, TypeScript is just looking at what are the types of
## [17:00]
everything. And it understands given array input array, return arrow zero means this guy returns input,
which could either be a number or a string. And hence, if you try to call
dot two uppercase on this, TypeScript doesn't let you run this code or compile this code. TypeScript gives
you an error. If you try to compile this code, it clearly says there's an error. You cannot call
two uppercase. Well, you can either be a number or a string, which, well, you cannot call two uppercase
on a number. That is a problem. How can you fix this problem? Think, you can't really think about it.
If you don't know about generics, if I'm being honest, you just have to study here with me. But I hope
## [17:30]
you understand the problem. Okay. Ideally, this should not return you an error. If you wrote just
JavaScript code, there wouldn't have been any error because, well, there is no type checking there. But here, there is type checking. And even though
you would think TypeScript would be smart enough to figure out, given this input, it should return
a string and TypeScript would be smart enough to figure out, this is a string. It is not. TypeScript is
like given input, output is going to be input. And since input can either be a number or a string,
I will prevent you from calling two uppercase. I'm TypeScript. I'm a strict person.
Strictness check is failing here. Number pay, you cannot call two uppercase. How can you fix this
problem? This is one of the problems. Let's see if there's another problem. I saw two things here.
## [18:00]
User can send different types of inputs. This is another problem. Ideally, you want whoever is
calling this either gives you only strings in this array or gives you only numbers in this array.
You don't want to allow someone, they can give you a mixed bag. Numbers are also here
and string is also here. But as you can see TypeScript is not complaining because what have you written?
Arrays of type input array, which is either a string or a number array. Can be numbers,
can be string. You can send in a mixed bag here, which is something you don't want.
## [18:30]
You want either it is a number array or it is a string array. You might argue here,
then I can do this. String array or number array. Yeah, you can probably do that. That is one
way to fix this problem. But let's say, yeah, there's one way to fix this problem. You can totally
fix the problem like this. Now, as you can see TypeScript begins to complain. You can either give
it three numbers or you can give it, you know, a few strings. You cannot give it a mixed bag of
strings and numbers. TypeScript will complain because I said either a string array or a number array.
Value that it returns is still string or number. So the first problem still persists.
Second problem we were still able to fix by doing this. But is there a better way to solve this
problem? What are the problems again? Let me quickly recap. First problem was,
## [19:00]
if you use it like this, you can send in a mixed bag. And ideally this should only,
the problem statement is the first element will expect or you want to send in only a single type
of inputs. Either all numbers or all strings. You don't want to give in a mixed bag. And secondly,
the value that it returns, it's not able to infer it correctly. If I'm giving it three numbers,
it should be able to infer KR. This is a number only. This will return a number only. This will never
return a string. Basically this type should be inferred correctly. If it's not inferred correctly,
it can give you problems later on. For example, we saw if you are passing in a string,
it infers the return type as input and helps you weren't able to call value dot two uppercase.
## [19:30]
As you can see, even VS code doesn't give me suggestions because VS code is like row,
you cannot call two uppercase. This is either a number or a string. This is not just a string.
How can you fix this problem? The solution of this is generics. Generics enable you to create
components that work with any data type while still providing compile time safety. That's a pretty
X book definition. Let's understand this through an example. More specifically,
this is a small example. You can look at this. It's like the smallest example of a generic,
which is if you know there is a function called identity, which let's say can take a string as an
## [20:00]
input or a number as an input. So rather than doing, you know, what we did in this code right here,
you can do something like this. The problem statement is, let's say you have to take something as an
input, which could either be a string or a number and then return that as such. That's what this identity
function over here is. Let's try to copy it and bring it in our code base. Let's try to explore this.
It says that identity will take, let's look at how we have called it first. Let me remove this.
I am calling this, let's forget all types of bits for now. I am calling identity either with a string
## [20:30]
or with a number. And I have to give this a type. I can either be like this thing that we did until now,
string or number. We can do this. Almost works. What is the problem? Does not know if I've given a
string, return value of the string. Still feels like this can be both string and number even though
it should be able to figure out that this is just a number. How do you fix it? You say that identity
can be called with anything. That's what this t represents. You have to add this syntax for a
generic, that this can be called with a generic value, with any value. And that's what the argument
will be. The input argument is generic. Can be a string, can be a number, can be something else.
## [21:00]
Identity will take something as an input, which could be anything, could be string, could be number,
I don't know. The person who has defined the function does not know. He said, whoever is calling the
function can tell, identity is being called as a string or identity is being called with a number.
That is what a generic is. During definition, I don't know the type of this. It can be anything.
It is a generic function. Anyone can call it. And when they are calling it, they should just define,
I am calling this with t set to string. And this guy can say, I am calling this with t set to number.
That way, you can think of it as you have created two variations of the functions, an identity one
## [21:30]
function that is taking number as an input and an identity two function that is taking string as an
input. And the first one we'll call identity one. And the second one we'll call identity one and
identity two. Yeah, that looks right. So you can think of generics as being able to create multiple
variations of your functions, one for number, one for string. And I can keep going here. I can give it a
more complicated type if need be. Let me revert the code back to what it was.
## [22:00]
There we go. That's what the code looks like. And how has it changed? Rather than it being this,
argument can be either string or number. It says argument can be anything.
And this is what that anything can be. Whoever is calling me, tell me the type, give me a generic
value. Could be a string, could be a number. And that is what the first argument is. The first argument
is this, generic value. And when it's being called, the person who's calling it with a string,
give string as the template here. Number, number the template. Why is this beneficial? Number one,
what is the return type? String. It was able to figure out that this isn't string or number anymore.
## [22:30]
Since it's being called with a generic, which is a string, it will return arg, which is the thing
that was got, that went in. And hence it is returning t. I can also explicitly say that this returns t only.
But TypeScript can infer that as well. Okay, argument was t, returned argument, which means it will return
t. It will not return string or number. It will return string here. It will return number here.
That's how we got rid of the original problem. I can now very clearly do dot 2 uppercase.
And no type errors come because output 1 is of TypeScript. I can hover over this and it is of type
## [23:00]
string. And output 2 is of type number. Try to pause here and marinate this code.
Let's try to solve the original problem as well.
The original problem, if you remember, was this right here. I would urge you to code it yourself,
I'm being honest. Yet first element will now not take string or number as an input.
It will take by generic value, can be called with a string, can be called with a number,
can be called with whatever, whatever. And whoever is calling it, the array of that template is the
input and the return value is arrow 0. If you want to make it more explicit, you can,
## [23:30]
oh, this still returns t, but again, this can be inferred. You don't need this part.
When you're calling it, you can explicitly say, okay, this is a t for when I'm calling it a string.
And if you want to do another call with numbers, then you can put number here.
Even if you don't do this, TypeScript can automatically infer,
I knew it was a t array. Person gave a string array, which means t is string for this one.
So you don't have to explicitly provide string over here. TypeScript figures that out as well.
Even if you do, either way, the benefit here is, as you can see, two lower cases is no longer
editing out. And why is that happening? Because l is of type string. It is no longer of type number.
## [24:00]
In fact, if you look at this code base, you don't see number anywhere right now.
So if you don't see number anywhere, how can number be inferred as a type here?
Does that mean we don't have number functionality anymore? No, you can still do this.
And now what will the type of l2 be? It will be number.
Keep calling this. I can call this for a Boolean.
And what is the type of this? Boolean. Type of this? Number. Type of this? String. Cool.
That's how you can, and still the other problem also goes away. I cannot give it a mixed bag.
## [24:30]
Try to give it a mixed bag. I can give it a mixed bag. If I, because it will just feel like,
this is a string or number template. It will just assume, that this template is string or number.
So if you want to prevent the problem of a mixed bag, you should explicitly tell,
that here the template is a string. So that the person cannot give you something other than a string.
If you don't give it this, it will not give you an error, because it will assume,
that the type is string or null. This can be a very complex type. You can also give it the user type here.
If you define an interface, user, name, string. You want to give it a user type here.
## [25:00]
This is an array of users. So this does not necessarily need to be a primitive value,
like a string or a number. It can be a complex value. What is the benefit?
L cut type, you know, is user. So you can do whatever you want. L dot, you know, name.
Because you know, okay, the first element, or this returns a T. And T in this case is user.
In this case is number. In this case is a Boolean. All right.
That is what generics are. And you will see these quite often in open source code bases,
bigger code bases. So always good to clear this out, what this syntax means, because this boggles
heads a lot whenever people see this for the first time. All right. That's it for generics.
## [25:30]
Let's move on next to exporting and importing modules. All right.
One last thing to discuss before we end it is another way to import and export modules.
Until now we've been doing this const express equal to require express. Even though this is
good slash one way to, you know, import modules, there are better ways. More specifically,
TypeScript follows the ES6, which is like a more modern system using imports and export statements
to share your code between files rather than doing this. Can you still do this? Yes. But is it better
## [26:00]
for you to see import like this? Yes, this is slightly better. You see type errors right now,
because I haven't installed NPM express. And also when you're installing express and you want to use
TypeScript, you have to install at type slash express as well. We'll discuss this in more detail
as time goes by. But you can do either one of these syntaxes. Which one's better? This one's better.
Slightly more cleaner. This is the new syntax to import modules. And what is the syntax to export
modules in case you want to export them? It is this export const a equal to one, let's say. We've done
## [26:30]
this in react. So this might not be very new to you, but generally even in backend applications now,
if we are using TypeScript, which is what we will use from now on, follow the ES6 module system and use import and export
statements to share code between files rather than using the module.exports equal to a:1. This
syntax, this is the better syntax. One more thing to know here might be default exports, which is,
okay, if you export like this, export const a equal to one, export const b equal to, let's say two.
And then the way to import it in another file, for example, a.ts is this import a, b from dot slash
## [27:00]
b.ts of this file, but if you export default a equal to one, let's say, export default const a equal to one,
export default a, sorry, this is the syntax. If you export like this, then the way to import it in
the other file is this import a from dot slash b. Basically, you don't have to destructure the object,
you can import it by default and you can name it whatever you want.
harkirath if you want, console dot log. harkirath would give you what, what is this file exporting
## [27:30]
by default, it is exporting a, which is one. So even though I import it as harkirath over here,
it will still print one here.
harkirath still prints one. If I exported const b equal to two here, I can still import, you know,
harkirath by default and b as a constant.
If I rerun this, you will see one and two gets logged because b is imported as a constant.
## [28:00]
harkirath, or if you want to call it a, a is imported as default. This might bring back some
memories from react. You can do import use effect from react or you can do import react from react as
well. Sometimes you want to use this. For example, if you might remember, we used react.memo. So you
can do this or you can do this, so on and so forth. Just another syntax to do imports and exports in
TypeScript. More details. At present here, specifically, the thing to know is how to export
constants and how to do default exports in TypeScript. That's it for this one. And I think that covers
## [28:30]
pretty much all the types that we need. I think the only thing that's left to do is a lot of practice.
So I'll try my best to put out a video this week, if not this week, then next week on a full end-to-end
project, but that uses TypeScript for the backend. Everything else is the same. Only thing the
language is going to be TypeScript and for front-end react, that would be used TypeScript as well.
All right. I'll see you guys in that video. With that, I think that ends TypeScript. I'll see you guys
next week in the next offline video. Bye-bye.
