# DSA 0 | by Riddhi | 10/05

## [00:00]
I can see people joining in.
## [00:30]
Hey everyone, first of all, just let me know that if I'm audible, I will just open the chat.
Let me know if I'm audible, my screen is visible, I am visible.
## [01:00]
Just a second, you can see a lot of allos, but I think the chat is disabled.
Just a second, oh, hit me.
Can you see the chat, oh, yes, I think now I'm able to see the chat.
## [01:30]
Hi everyone, I'm Riddhi Ratta, and today I'm going to take a session on recursion, and if
you have time, we will also try to get into the world of programming.
So, a bit about me before we get started, so I am a software engineer currently working
at Google.
Previously I worked for Amazon, and I had a brief student at Salesforce, so I have around
## [02:00]
five years of experience in the software industry.
I have also been an educator when it comes to data structures and algorithms, I have my
own YouTube channel as well.
So, today's video I am probably going to touch on recursion, though it's going to be around
an hour, one and a half to two hour session, so I would be trying as much as possible to
get you started with recursion, because what I personally feel is even when I was also getting
started with the topic, I mean, you were not very comfortable with it.
So, first of all, I wanted to understand that how many of you are really comfortable with
recursion?
How many of you are not so comfortable?
How many of you are already good with it?
So, let's take a minute for that, let me see if I can make a poll.
## [02:30]
Okay, I can see in the chat as well, not comfortable, not so comfortable, not done high level questions.
Okay, cool.
So, a lot of people are saying that, you know, they are not very comfortable, right?
Yeah, I think it's better to do a poll, give me one sec, I can't, I don't think I can create
the poll.
Sorry about that, so let's see polls, I'm not a host, do you see three dots at the bottom
## [03:00]
left of any chance, Hrithi?
Yeah, yeah, yeah, that's more, right?
That's more, and then you see a poll option there?
## [03:30]
No, I don't think so, it's only you.
Okay, let me, let me become the host just for a second, more, oh, I don't see either,
oh, there you go, I see polls and quizzes, wait, can you reclaim host?
I'm sorry?
Can you reclaim being the host, do you see a button that says reclaim host by any chance?
Not really, how?
Let me clear the poll real quick, the poll is on, are you guys comfortable, right?
Okay, I just launched the poll, it's 50-50.
I think it's also showing for me as well.
Anyway, that's fine.
Cool.
Yeah, leave it to it, the poll is 50-50, but yeah, I think you'll have to skip quizzes on
## [04:00]
this one, sorry, polls on this one.
Cool.
Cool.
So, anyway, let me disable the chat.
Okay, so what I understand is I am getting mixed reviews from you, but let us cater to the larger
audience and understand the question.
I understand a lot of people who might have already come across it, but let us see if I can further
better off your understanding and help you to solve questions.
Because normally when we think about recursion, what we are being taught is it's a function,
right?
It's a function that calls itself.
That's what we are taught, right?
## [04:30]
But how is it helping our cause, right?
And how do we ideally approach a recursion problem?
Because whenever we are approaching a recursion problem, the main problem that we come across
is what I personally feel, and I was also very new to it, that we tend to dig too much deep
into that recursive sub-problems, right?
So let's say we have people who are already conversing with recursion, right?
They might be knowing that.
You basically solve a bigger problem with the help of smaller sub-problems.
So what you generally do is you tend to try to run into the smaller sub-problems and that's
where you get confused and mess up.
So in today's video, we'll see how you can efficiently think about a recursive sub-proc,
or a recursive equation, and come up with the approach and solve some problems.
So we will get straight into it.
So I hope you're able to see my screen.
So I hope you're able to see my screen.
So I hope you're able to see my screen.
## [05:00]
I hope you're able to see my screen.
So I hope you're able to see my screen.
And I hope you're able to see my screen.
And I hope you're able to see my screen.
And I hope you're able to see my screen.
I hope you're able to see my screen.
And I hope you're able to see my screen.
So first of all, if you go by the definition, a recursion is basically a function that calls
itself.
I mean, just in case people who haven't even heard about recursion, this is the definition.
So you might be aware of functions in programming.
So what is a function?
Generally, what we are used to see is we see that a function calls another function.
## [05:30]
For example, let's say there's a function called vitamin.
From there, you call any of your user-defined functions.
But recursion is slightly unique.
It is basically a function that calls itself.
Right?
And that is why it is called recursion.
So now, let us try to understand that, you know, I mean, there is more to this definition.
Right?
I mean, it's just not like this.
I mean, why is it required?
And how is it helpful?
So first of all, we have to understand that what recursion really does is it helps us
to break the problem that the bigger problem, break the bigger problem into smaller sub
problems.
And what we're going to do is we take the answer of the smaller sub problems and we try to solve
## [06:00]
the bigger problem.
Right?
I know there's a bit of theory and you might be getting confused.
So let's just quickly jump on into a very simple use case.
Right?
And that is, let's say, factorial of n.
Right?
So what exactly is factorial of n?
Factorial of n is basically, I mean, this is not really programming stuff.
This is all studied.
Right?
So now what we did was we said, okay, let me break down this bigger problem into smaller
## [06:30]
sub problem.
And let me say, okay, can we denote this as n minus one factorial?
And all you have to do is we have to just multiply n with it.
Right?
So if we have some of the answer of n minus one factorial, right?
Then we would simply multiply that answer of n minus one factorial into n and we would get
our desired answer.
Right?
So let's say we have to write code for it.
By the way, it's, I mean, I would be writing the code in Java, but it's fine.
Like it's algorithm.
So you can like probably like keep on switching the languages.
Don't really get into the syntax stuff.
I would say, try to understand the pseudocode.
And if you want, I mean, I can write in other languages as well.
Okay.
So let's say now I have to convert this thing into a piece of code.
Right?
So let's say I will write a function that is n factorial.
Right?
## [07:00]
And this function will take one parameter that is n, like whose factorial we want to find
out.
Right?
And if we want to find out, right?
And, uh, let's say now I have to convert this thing into a piece of code.
Right?
So let's say I will write a function that is n factorial.
Right?
And this function will take one parameter.
That is n.
Like whose factorial we want to find out.
Right?
And, uh, let's say now I have to convert this thing into a piece of code.
Right?
So let's say I will write a function that is n factorial.
Right?
And this function will take one parameter that is n.
Like whose factorial we want to find out.
Right?
And, uh, then what we will do is we will simply say that, uh, return n, just what we did here,
## [07:30]
into factorial of n minus one.
Right?
This is what we are going to do.
So if we just, if you're just trying to convert this simple mathematical problem into
code, this is exactly how it looks like, where we created a function whose name is
factorial and we want to find the factorial of n.
Right?
And for that, what we are doing is we call the same function for a smaller sub problem.
And what is that smaller sub problem?
The smaller sub problem is n minus one.
Right?
And like, this is exactly what you saw here.
Right?
So what we did over here is we took a smaller sub problem.
Right?
We broke down the problem.
Actually our main problem.
Well, what is our main problem?
## [08:00]
Our main problem is to find the factorial of n.
So for that, what we did was we broke down into a smaller sub problem.
That is factorial of n minus one.
And we are saying, okay, if now, if we have the answer for factorial of n minus one,
what it would do is we would take that answer and we'll multiply it with n.
And we would get factorial of n.
Now, this is clear.
This is clear to you.
Let us understand that what we are doing in this piece of code is now we are getting to
programmatically terms.
Right?
So you see in this particular function, this function is factorial.
Right?
Now, inside this function, we are calling this same function.
Ideally, what we do is if you have a function mean, right?
Inside that, or I mean, in whatever language you used to code, there's a main function.
## [08:30]
Right?
So you can call any function.
Right?
You call some other function.
Right?
And that function within that function, you can call some other function.
So that is how you are generally used to.
But the way recursion, recursion is also a function.
But the way recursion is a bit different than your other functions is, this is a function
that calls itself, which I just told in the very first line of this class.
Right?
So then you can see that it is calling that same old function, but for a smaller sub problem,
for a smaller value of n.
Right?
So let us now understand that, let's do a bit of diagram.
Okay?
So, just a second.
## [09:00]
Yeah, sorry about that.
Yeah.
So now, let us try to understand that, let's take a very simple number.
Right?
And try to write down this code.
This code that we just wrote.
For example, let's say factor four.
Right?
By the way, if you have questions, I hold on.
I would periodically stop, and I would take all your questions, and then you would move
forward.
Okay?
So, let's try to, let's write down this code.
This is factorial, by the way.
Don't get confused.
Okay?
So, let's say we call this factorial function for the value of four.
What it would do is, it would say, okay.
So, n is four.
Right?
When it first getting called.
## [09:30]
So, it will say, okay, four into, it will call factorial of n minus one.
That is four minus one is three.
Right?
Now, this three will get passed to this function.
Right?
It's the same function.
And then factorial of three would be called.
And this three would be evaluated as three into factorial two.
Right?
And then this factorial two function would be called.
And this would be two into factorial of one.
And so on.
Right?
So, basically, whenever you are calling, let's say you are calling this factorial of four
from the main function.
So, for example, let's say this is main.
And here, you are calling, let's say factorial of four.
## [10:00]
Right?
So, a call stack would be created.
Right?
So, you call a call stack.
And here, your factorial four will get in.
Right?
And then factorial four, since it, inside the factorial four, you are calling the same function
again with a different parameter, with a smaller parameter.
So, on top of fact four, this fact three would be called.
There's one point to understand over here.
When you have called fact three, your fact four is still not out of execution.
It is, there is still, it is still left to be executed.
Right?
There is still stuff that needs to be done.
So, the problem is, you need to know the answer of fact three, and you need to get that answer.
Right?
Of fact three.
So, that you can evaluate factorial four.
Because whatever answer you would be getting from factorial three, you would be multiplying
## [10:30]
it with n, that is four.
Right?
And then, you would return the answer.
So, when you are doing fact four, fact three, fact four is still alive.
Right?
It's still not done with the execution.
Similarly, fact three will call fact two, and fact two will call fact one, and so on.
Right?
So, in this way, you can understand that what we are doing is, instead of, like, we are breaking
a bigger problem of finding a factorial four, and we're breaking it into a smaller subproblem.
So, you are saying, okay, you give me the factorial of three, and I will give you the factorial
of four.
Similarly, factorial three is like, okay, you give me the value of factorial of two, and
I will give you the value of factorial three in this way.
Now, what happens if you run this program?
Right?
## [11:00]
If you just run this program, like whatever function we just wrote, if you just copy paste
into any editor and try to call this function from main, you would run into an error called
segmentation fault.
Why is this so?
Let us also understand this.
So, now, let us just continue with this.
Right?
So, now, let's say, this factorial one, two calls factorial one, right?
And factorial one, so let us just continue with this only.
So, let's say, factorial one, factorial two is depending on factorial one for the answer.
And let's say, now, factorial one is depending on what?
It's depending on factorial of zero.
Right?
Similarly, factorial of zero will be dependent on factorial of minus one.
## [11:30]
And this would go infinitely.
Right?
This will go infinitely to a point.
And as I said, that since you're maintaining a call stack, so all this, so this will be in
the memory, right?
Because the compiler needs to store it somewhere in the memory, because how would you understand
that which function called which function and where it should return to, right?
So, this is, like, internally maintained in the memory, right, in the form of a call stack.
So, as a result, this will get filled up.
This stack will get filled up.
And soon, you will run out of memory, right?
And when you run out of memory, you get this error that is segmentation called.
So, how do you deal with it?
So, now, we have understood that if we just write this piece of code, by the way, this one
line is what you call a recursive equation.
## [12:00]
So, if you consider this part, factorial of n is equal to n into factorial of n minus one.
This is what you call a recursive equation.
Don't get too much into the theory.
I just wanted to let you know about it.
But let's just focus on whatever the main task that we have got in hand.
So, the main problem that we have right now is, our program is running into an infinite
memory leak, right?
I mean, it is running, it is going on infinitely.
So, we need to stop somewhere and we need to say, hey, hold on, hold on.
I mean, like, we won't allow our program, after a certain value of n, we won't allow
our program to go forward, right?
And how do we ensure that?
So, for that, let's say that for factorial of zero, right, we know that factorial of zero is
## [12:30]
one, right?
I mean, this is a straightforward problem.
We don't need any algorithms.
We don't need any computer compilers to solve this.
I mean, it is our trivial problem.
This is what you call a trivial problem.
So, we know that factorial of zero is always one.
That is absolutely, I mean, you know this, right?
But let's say, for find factorial of 50, this might not be an easier problem to solve.
For this, you might require algorithms, computers, compilers, right?
But zero factorial is one, we know it, right?
So, this, can we do something like this, that whenever our value of n reaches to zero,
we say, okay, we don't need to go any forward.
We know the answer that when n is zero, we can return one.
## [13:00]
This is like, this is what you call a base case in a recursion.
Base case, as the name suggests, is because this is the bottom line.
Below this, you don't want your program to be, or you don't want your function to be called
for lesser parameters.
So, below zero, you don't want your function to be called.
It doesn't make any sense.
So, therefore, now, this is basically, it's why you understood what is the base case, right?
So, base case is basically a very trivial problem or a trivial value of n for which
you already know the answer, right?
And basis on that, making that the basis, you want to write a recursive equation that would
solve your bigger problem.
A bigger problem can be finding a factorial of four or finding a factorial of 50 or 100
## [13:30]
and so on, right?
So, this, now, if you run this course, this will compile and give you the correct output.
So, now, let's, again, do a quick dry run.
So, basically, let's say, let's do a quick dry run.
So, we're trying to find out factorial of four, right?
And factorial of four was saying, okay, I depend on factorial of three, right?
And factorial of three is saying, I depend on factorial of two.
Factorial two is saying, okay, I depend on factorial of one, right?
And factorial one is saying, I depend on factorial of zero.
Now, when the value of n is zero, this condition is now triggered and it says, okay, I don't
need to go, I don't need to depend on anyone.
I already know my answer and that is one.
So, simply return one, right?
So, this returns, factorial zero returns one to factorial one, right?
## [14:00]
And now, one knows that, okay, what it has to do is, it is, it will just follow the recursive
equation.
It got one from factorial of zero.
So, it will simply do one into, factorial of zero, that is one, is equals to one and it
will return one to two.
Now, what two will do is, it will multiply two into whatever it got from here.
So, it is two and it will return two here.
What three will do is, okay, three is like, okay, what was the equation of three?
Three is like three into factorial of two.
It has already got the answer for two and it will do three into factorial of two.
That is two, that is six.
It will return here.
Four will be like, what was the equation of four?
Four into factorial of three.
Factorial of three just returned six over here.
So, what it will do is, it will simply multiply four into six.
## [14:30]
It goes to 24 and it will return 24 to me, right?
So, this is how exactly recursion works.
So, two things.
One, we break a smaller, bigger problem, that is a bigger parameter of n into smaller, smaller
subproblems, right?
And how do we achieve that?
We call the same function.
We call, that is basically what we call, we call it a recursive function.
We call the same function, but with smaller parameters.
We depend on the answers of the smaller parameters to solve the main bigger problem that we have
in n.
For example, for fact four, we are depending on fact three to solve our fact four problem,
right?
And very important, we need a base case because if you don't have a base case, our program
## [15:00]
would run into a segmentation issue, segmentation fault issue, right?
And what is base case?
Base case is a very trivial problem for which a very smaller value of n, which you can consider
for now, for which you already know the solution, right?
So any questions so far?
I mean, this is just the very basics of recursion, right?
And there are a lot of things already left, but I just wanted to understand if you have
any questions as of now.
I think I would need one more poll.
## [15:30]
I guess that would be better.
Preetam, there are real world use cases.
Oh, yeah.
Thanks, sir.
We have a poll here.
When you solve, we will start solving problems, right?
You will understand what are the real world problems that you can get.
I don't think I can see the results of the poll.
Okay, 95%.
Cool.
Okay.
So most of people, 95% of the people understood, right?
So let us now continue.
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
So most of people, 95% of the people understood, right?
So let us now continue.
Okay.
Okay.
## [16:00]
Okay.
Okay.
So now I will share a trick.
Okay.
When it comes to recursion, because normally, especially newbies who are new to this, new
to programming and especially new to recursion, I still remember that first day in my college
where I was being taught recursion and I was not able to figure out that, I mean, what
is exactly happening?
And even the main problem that I was doing, and like, this is exactly what a lot of people
do as well, is whenever we think about, you know, recursion problems, let's say we
say, you know, here fact n is equals to n into fact of n minus one.
The thing that we do is when we start the right running on code, because this is the recursive,
this is a known problem, right?
## [16:30]
Now let's say there would be, when you would be actually solving a recursive problem, you
have to come up with this recursive equation on your own, right?
This is one thing.
And also you have to come up with the base case on your own, because writing a recursive
function is all about finding out a base case and writing a recursive equation.
This is what you call this return line is what you call your recursive equation.
So now what we, like now, now I have written the recursive equation, but also I have to
figure out whether this will work or not.
So I will write on my code, right?
So what we generally do is the problem, like the major issue that a lot of people do, even
I used to do is we take a base case, you would figure it out, base case won't be an issue.
But when writing the recursive equation, what we do is we, when we try to start dry running
our code, we tend to do, get too deep into the smaller sub problems.
## [17:00]
What I need to say is just now for understanding, I told you he gave fact four called fact three,
fact three, fact two, fact two called fact one and so on, right?
This is just for understanding.
But when you start having complex, solving complex problems, there might come a case where
your recursion function, let's say this function might depend on multiple things.
Here your fact of n was just depending on fact of n minus one, right?
There can come cases or there can come problems where your recursive function can depend on
your same function, but with multiple parameters.
If there is only one value of n, right?
There's only one parameter.
But what if there are two parameters, right?
## [17:30]
Or there are three parameters that you would face such problems, right?
In that case, you see that your function might depend on a lot of things.
Like for example, your function might, this i of j might depend on i minus one j.
It can depend on i j minus one, right?
And so on.
Let's say there's another parameter.
So that in that case, it will be i j k minus one.
This can happen.
This is very common, right?
So now if you start dry running your code for all of these individual functions and go
all the way down to the base case, you will start getting confused and you would never
be able to trust the recursion because a function that you just wrote.
So the idea is what you have to do is you have to trust your recursive equation, right?
And you write a recursive equation.
## [18:00]
You have to take a leap of faith and you have to say, okay, I trust the smallest of problem,
right?
You have to tell yourself that the smallest of problem will always return the correct answer.
You would never question it, right?
What you would do is you have to now see using this, how can I use this answer of the smallest
of problem to find out the answer of the problem of the current problem that I have, but never
go and question that, hey, will this smallest of problem return me the, would it return me
the correct answer or not?
Because the moment you start questioning that you open up Android's box, right?
So all you have to do is you need to say, tell yourself, hey, the smallest of problem, I'm
very sure it will always work.
Let me just put a basis, like let me trust the answer that will be returned by the smallest
## [18:30]
of problem and try to figure out the main problem, right?
And also figure out the base case because you have to understand that the smallest of problem,
the smallest of problem, but also work on the same recursive equation, right?
So if you get the recursive equation correct, it doesn't matter whether your smallest of problems
works correctly or not.
You don't need to worry about it.
You only need to worry about the recursive equation.
And the way to do it is you need to trust your smallest of problems and you need, and then
you need to figure out, okay, using the small answer, the smallest of problem, how can I
calculate the biggest of problem, right?
So recursive basically works on the principle of mathematical induction.
I'm not sure how many of you remember.
This is something that we read in, in, in our class, where even I don't remember it properly,
## [19:00]
but I would just try to touch upon it a bit, right?
So what does, what did mathematical induction used to say?
So it used to say that, okay, if we have to prove that, let's say f n, f of n, there's
a function, right?
So f of n is true.
Let's say for all natural numbers, right?
Or for all n, for all n, right?
So one, there were three steps, right?
I don't know how many of you remember it, but there were three steps to, you know, prove
it.
One, you used to say that, okay, we have to prove that f of 0 is true, right?
So this f of 0 is nothing but your base case, right?
It's a smaller trivial problem that we just saw.
## [19:30]
Second was your something what we used to call an induction hypothesis.
So this induction hypothesis used to say that, okay, you would always say here f of k,
you will assume that f of k is true, right?
That is why it is hypothesis.
Like hypothetically, we're assuming that f of k is true and k can be any value between the
range of n, right?
Now, the third step is what we used to call the induction step.
And in this induction step, we used to say, okay, assuming that f of k is true, prove that
f of k plus 1 is also true.
So now if you compare this with recursion, this is nothing but your base case, right?
## [20:00]
This is nothing but your smaller sub problem, which I just told you that you should always
trust, assume that it is always going to be true.
And using that smaller sub problem, you will find out the bigger sub problem, right?
So this is the basic principle of mathematical induction, nothing to do with recursion in
general.
We have learned about it in our class 11, 12, both level mathematics.
And recursion basically works on this.
Recursion basically works on this principle of mathematical induction.
So again, we take a base case, we have an hypothesis where we say, okay, let us assume
that the smallest sub problem will always return the correct answer.
And based on the smallest sub problem, we would try to solve the larger problem.
But we would never question that whether this smallest sub problem is true or not.
## [20:30]
Most students start questioning this and they run into a lot of issues where they start getting confused.
So let us take a very simple problem, nothing related to programming, only related to mathematical
induction, just to try to prove to you how it works.
So let's take a very simple problem.
For example, summation of N, right?
So we know that summation of N is equals to N into N plus one by two.
Okay.
It's been a while.
I have left maths, but I think I'm still, I remember these things anyway.
So we have to prove this, right?
Using PMI.
How would we do that?
So first, what we have to do, just simply follow the steps.
First step is take a very trivial problem and try to prove it.
So let's say the trivial problem is N equals to zero.
This is step one.
## [21:00]
So what N equals to zero?
Summation of zero is zero.
We know that, right?
And we also, if you also, this is the LHS, right?
And let's say for RHS, we simply put zero here.
So it is zero into zero plus one by two, and it will give zero into one.
That is zero.
So LHS is equals to RHS.
We have proof that that our trivial problem is true.
That is F of zero is true.
Now let us assume that FK is true.
That means let's say that summation of N is equals to N into N plus one by two.
Let us assume this.
This is true.
And using this, we won't question it.
We will simply assume it key.
Okay.
This, this will always give me the right answer.
## [21:30]
Using this, we have to prove that F of N plus one, a summation of N plus one holds true
for this formula, right?
So now let us try to prove that.
So there is, there would be LHS and RHS.
So for the LHS part, what we will do is we can break this summation of N plus one into
a smaller problem.
That is N plus, N plus one plus summation of N, right?
Now, what did we say?
We would always trust the smaller problem.
That is this one.
We will never question this.
We will always say, okay.
And summation of N will always be N into N plus one by two, right?
So it will be N plus one plus N plus one by two, right?
We will multiply two on both the numerator and numerator just to, you know, this, this,
## [22:00]
this will be same.
Now we take N plus one by two common.
So this will return me, just a second.
This is N into N plus one by two.
Yeah.
So this is N into N plus one by two.
This is N plus one.
So now we'll take N plus one by two common.
So this would be your two, N plus two, I guess, yeah.
N plus two, right?
So this is your LHS, right?
Now let us try to do for the RHS as well.
So for this, we would simply replace N with N plus one.
So it is N plus one.
N would be replaced by N plus one, N plus one plus one by two.
So it will give me N plus one, N plus two by two.
## [22:30]
So your LHS is equals to your RHS.
Therefore we can using this, this simple three steps, right?
Using the simple three steps of PMI, we proved that for the summation of N is always equals
to N into N plus one by two.
So this is nothing related to programming.
This is maths, but just to give you an idea that how induction works and using those same
idea recursion works.
So the trick is find out a way is find and then write a recursive equation while writing
the recursive equation, depend on a smaller sub problem.
Never question the answer or the working or the validity of the smaller sub problem.
Just trust that take that leap of faith.
It is always going to be true.
Just as we did while solving for, while finding the summation of N plus one, we trusted summation
## [23:00]
of N.
We never questioned the working of summation of N.
And what we're going to do is we're going to use that answer of the smaller sub problem
to solve for the bigger sub problem that is N plus one.
Similarly for factorial, we did the same.
We said, okay, if you're trying to find out factorial of four, you would trust the answer
of this and we would use this answer to calculate our factorial of four.
That's the biggest sub problem, right?
So two things in recursion.
One is finding a base case and one is finding out, writing the recursive equation, right?
And again, recursion, as I said, is a function that falls itself.
So if one state works, I mean, if one parameter works, the other parameters would also work,
right?
So that is just the leap of faith that you have to take.
## [23:30]
So this should be your thought process.
This should be the only thought process that you should take while you are approaching
a recursive problem, right?
I took a very, very simple problem to make you understand it.
What is the thought process you should take?
And that is why probably I also talked about PMI and also, you understand it.
Exactly how and what exactly how should you approach a recursion problem, right?
So yeah, is this clear or are there any doubts?
I think most of them are saying clear.
Probably I think a quick poll again would help.
## [24:00]
Yeah.
Yeah.
Actually, I can't take the poll.
Kerat is helping me out with that.
So yeah, 95% says it's clear.
So now let us move forward.
So let me take, let me see if I can now actually take and set some problem to solve.
So let's see.
Okay.
So let's take this simple problem.
By the way, today we are trying, we will try to keep most of the problems pretty simple
## [24:30]
because considering like, it's a mixed class where a lot of people doesn't have any idea
about recursion, not very comfortable with recursion.
We won't get into too much of complex problems.
But if you have time, we'll also try to understand the basics of DP as well.
Because DP again is another topic which very, which very, a lot of people are scared about,
right?
And, and the reason is, what you have to understand is, I have seen a lot of my, a lot of students
directly jumping into DP because DP graphs, graphs, these are the buzzwords, right?
But you have to understand that you can't solve any dynamic programming problem
without having a thorough understanding of what recursion is, right?
Similarly, even you might have heard about backtracking, right?
These are the algorithms which, you know, which catches people's eyes.
## [25:00]
And obviously they are important.
They are important to do problems as well.
But at the end of the day, you have to understand that your concepts of recursion should be very,
very strong because that is the fundamental.
If you don't understand recursion, you won't be able to solve dynamic programming problems.
You won't be able to get a hammer on what is happening.
Then you won't be able to solve, solve most of the three problems, right?
Because all the three problems, you will need recursion.
And also you won't be able to solve any backtracking related problems.
So recursion is very, very important.
And that's why I chose this topic for this class, because if you don't understand recursion,
you probably would have a very hard time in solving algorithms, right?
Having said that, let's now quickly jump to the first problem of today's class.
Very simple problem.
## [25:30]
That is, check whether a string is palindrome or not.
Very simple problem.
I'm very sure a lot of you would be able to even solve it right now,
if you are being asked to solve this problem iteratively.
But we are going to see that how we can solve this problem recursion, right?
So I'm very sure that you guys already know what a palindrome is.
So let me give a quick example.
So for the example, this word, madam, right?
If I start spelling the word from the start, okay?
So from the left, right?
I would get ma-m-a-d-a-m, right?
If I start spelling the word from the back, from backwards, from right to left,
## [26:00]
I would get m, I would get a, I would get d, I would get a, and I would get m.
So you can see that you get same words, right?
If you're spelling it from left to right, or if you are spelling it from right to left,
it's exactly the same, right?
But let's say if we take the word called coding, is it a palindrome?
No, because if you start spelling it from the right, and if you start spelling it from left to right,
you get coding.
But if you start spelling it from right to left, it will be something gibberish, right?
G-N-I-D, whatever it is, right?
It won't be the same.
So therefore, it is not a palindrome, but this is a palindrome, right?
So your task is, your problem is that you have to check, given a string, right,
whether it is a palindrome or not, okay?
## [26:30]
So if you had to write an iterative solution to this, right?
I'm very sure a lot of people would be comfortable with it.
But we will also see that the general crux is to understand how can we write it recursively.
But first, let us understand how can we write it iteratively, right?
So I will just be writing a pseudocode, just not to get into that debate of choosing a language,
because again, I reiterate this, that when it comes to algorithms,
it's basically the algorithmic thing that matters, the pseudocode that matters,
and then just translate it to any language of it, right?
It's not a big affinity.
So don't really fall and get into the trap that, okay, this particular language key,
I have to do in C or C++, nothing like that.
We'll mostly focus on pseudocode, right?
Okay, so if you have to write this, let's say that, you know, there's a function called check palindrome, right?
## [27:00]
And we have been given, let's say, a string s, okay?
So what we'll do is, we'll take an end i equals to zero,
we'll take another integer that is length of s minus one, right?
And we will run a loop, right, while i is, let's say, less than equals to j.
So idea is, like, we will start from the, we will have one pointer that will point at the first,
the first character of the string, and another character that will point at the last character of the string.
## [27:30]
And what we'll do is, we will check the equality.
Let me write down the code first.
So if, let me show you.
If s of i is not equals to s of j, then you'll return false, right?
This will be a boolean, or bool, whatever is there in your language.
You'll return a false, because that means, okay, we will write down it.
First, let me write the code.
We'll do an i plus plus.
We'll do a j minus minus.
And at the end, if things go well, we don't encounter this condition.
We will return true.
## [28:00]
So this is basically what a palindrome function looks like.
And now let's try to write down it.
This is just an iterative.
We haven't even got to the recursive part, right?
So for this thing, madam, right?
So we have this i pointing here, right?
And we have this j pointing here.
And we're checking that, okay, this, this white condition, right?
This white condition is all about, we have these two pointers.
And till the time, these two, this, like, so basically i, you're doing i plus plus.
And we're doing j minus minus, right?
So what we're doing is, we're moving i to the left, and we're moving j to the right.
And we will keep on doing till they converge, right?
Once this j and i have already crisscrossed each other, we know that we have checked for
## [28:30]
all the characters in the string, and we don't need to go any further.
So that's what we're doing.
That's what we're doing.
So it will be more clear when we, you know, go for the, go for the right run.
So basically, we'll check, okay, is s of i, so i is less than equals to j, obviously.
So now we're checking, okay, if, is this s of i is equals to s of j?
Yes, it is, right?
So we, so we will do i plus plus.
So we will increment i to here, and your j would be incremented to here, right?
And it will now check, is a and a equal?
Yeah, it is equal.
So we would increment i and j.
Now, both i and j would point to this, and it would obviously be equal.
So now i will now point to this.
## [29:00]
Sorry, j will now point to this, and your i will now point to this.
And at this stage, i is greater than j.
So we'll come out of this while loop, and it will return true.
If you do the same with, let's say, you know, this, any non-palindrome string, for example, coding,
here you will see, i would be stationed here, j would be stationed here.
And in the very first iteration itself, it will see that, hey, they're not equal.
So it will return points.
It won't check any further.
So this is, this is basically the concept of palindrome, and this is how we do it iteratively.
But what if now you're being told that, okay, we have to, okay.
So is this, is this part clear to you?
Okay, I think this should be clear, right?
## [29:30]
I mean, there's no point wasting time to explain this.
Now, if you, if you have to do this in a recursive way, how would you do it?
How would you, so now, whenever I tell you to solve any problem in a recursive way, you
have to think two things like that.
One is your base case.
That is, or you can also call it your terminal condition at the condition at which your program
should terminate.
And the second would be to your recursive equation.
And in this recursive equation, in this, in this step, what you will do is, you have
to break your problem, a bigger problem.
Your bigger problem is, what is the bigger problem?
## [30:00]
Your bigger problem is check is palindrome for the entire string S, right?
So this is a bigger problem.
And you have to break down this problem into smaller sub problems, right?
So, what you will do is, let us now again write this function, check is palindrome.
You'll be taking a string S, and you'll be taking in two parameters here, int i and mj.
This i would initially point to the, just like this.
So your i would be initially pointing to the first character of the string and j would be
## [30:30]
pointing to the last character of the string, right?
This will return a boolean, right?
Now, we'll have the base case.
So the base case, I think should be clear.
That is, the moment i is greater than j, we will return true, right?
That means that i and j have crisscrossed each other, and we have checked for all the values,
all the characters of the string, and they are matched.
Therefore, we can return true, right?
No false condition was encountered, okay?
Now, let us come to the recursive part, recursive equation.
## [31:00]
So this recursive equation is all about the smaller subproblem and the bigger subproblem.
So we only want to find the, like we only want to find the answer for the bigger subproblem,
and we will take the help of the smaller subproblem to solve this, right?
So for that, what we will do is, we will check, okay, check is palindrome.
So, let me just write this out, write out this word, m, a, d, m.
And let's say currently, we are at the first step, that i is 0, and j is at the last, right?
So this is, this is where we stand right now.
This is the first step.
So what are we ideally going to say is, okay, we have to break this problem into some smaller subproblems.
## [31:30]
So we will say, okay, just check that whether this particular string, that is i plus 1, s of i plus 1, 2j minus 1.
Is it a palindrome?
If this is a palindrome, then, then all we have to do is, we have to check whether this character and this character is a palindrome.
So what I'm trying to say is, check whether s of i plus 1 and j minus 1 is a palindrome or not, right?
If it is a palindrome, and my s of i is equals to equals to s of j, then it is a palindrome.
Very simple, right?
So now, let us take a couple of combinations.
## [32:00]
For example, let's say x, and let's say a, d, a, and let's say y.
So when we are starting off, we are saying, yes, and our i is pointing here, and j is pointing here, right?
And we are saying, okay, let's check for this part.
Is this a palindrome?
Yes, it's a palindrome, right?
But x and y are not equal.
Therefore, though this smaller substring was a palindrome, but this entire string is not a palindrome.
So this returns false.
For mandome, we already saw that a, d, a was a palindrome.
We break down into a smaller subproblem.
And then we also saw that, okay, this character and this character is also equal.
So both of them are, if you add both of these, this will give me a logical true.
And therefore, it is a true, right?
It can also happen like, let's say mm and something like x, y, z.
## [32:30]
So it is like now, we are saying, okay, mm is equal, but is this part of a palindrome?
No, this part is not a palindrome.
So therefore, it will return a false, right?
So what we did is, we said that we have this bigger string of mandome, and we broke down the string into a smaller subproblem of area, right?
So what we did is, we have this s, we wanted to find out, check is palindrome for a string from i index to jth index.
So for that, this is the bigger subproblem.
This is the bigger subproblem.
And for that, what we did was, we broke down this problem into a smaller subproblem.
That is, for that particular string s, check if it is a palindrome from i.
So basically, what I want to say is, your i of j problem, which is a bigger problem, is depending on your i plus 1, j minus 1, right?
## [33:00]
So now, you are depending on the answer or, I mean, value of this subproblem.
And you are using this value to calculate your current problem.
And obviously, you will have a base case so that you, the program terminates in a proper way, right?
So this is your smaller subproblem, that is your i plus 1, j minus 1, right?
And using this value, this is a recursive equation, you are calculating whether your overall problem is, for that particular state is true or not, right?
## [33:30]
One thing to understand here, that when you are doing factorial of n, right?
There, your factorial of n was depending on one parameter, right?
Here, for this is palindrome function, it is depending on two parameters.
That is i and j.
So, just few things.
So your factorial of n, if you remember, was depending on factorial of n minus 1, right?
Or n minus 1 was depending on factorial of n minus 2, right?
Here, your palindrome of ij is depending on palindrome of i plus 1, j minus 1.
This is again depending on maybe, you know, i plus 2, j minus 2, and so on, right?
## [34:00]
So here, each of this is what we call a recursion state, right?
And these all boxes are recursion state.
We'll come to this later when we learn memoization on dp.
But, and how do you define, how do you uniquely identify a recursion state?
Your recursion state is identified by the value of the parameters.
In this state, your recursion state is identified by the parameter n, n minus 1, n minus 2.
Here, your recursion state is identified by the parameters ij, i plus 1, j minus 1, i plus 2, j minus 2.
Because the combination of these parameters is actually what separates the recursion state from another.
So, is this thing clear to you? Are we on page right now?
## [34:30]
This is, this is the code, right? I mean, this is exactly, this part is exactly what you would write in code.
Okay, 90% is good to go. That's good.
How many of you want me to actually code this out?
I think that this is a very simple problem I'm going to pick.
## [35:00]
Probably, let's, let's probably, okay, I don't think I can put my laptop like this.
Okay, let's just see the poll.
Okay, we should code. Let me find if there's any code problem for this.
Check this string.
This is going to be one minute. I have to find an online link to code this out.
## [35:30]
Okay, I don't see any problem actually on lead code to check this.
Anyway, I will just write down the code for you.
So, I don't think this is the right problem. Let me see.
## [36:00]
Okay, anyway, let us, let us write the code for this over here only.
So, I'm writing this in Java. You can like convert it into any language of your choice.
This is not going to be much difference. This is a syntactic difference.
So, let's say you want to take a string, right?
So, you want to take a string, right?
You want to take a string, right?
You want to take a string, right?
You want to take a string, right?
You want to take a string, right?
You want to take a string, right?
You want to take a string, right?
You want to take a string, right?
You want to take a string, right?
## [36:30]
You want to take a string, right?
You want to take a string, right?
You want to take a string, right?
And then your recursive, recursive, okay, just a second, yeah.
Yeah, recursive equation.
This is going to be your s dot caret i is equals to equals to s dot caret j.
This is equivalent in C plus plus.
This will just simply be equals to s of i like this.
s of i equals to s of j.
So, in java, you do like s dot caret i equals to s dot caret j, right?
And is palindrome s, you pass this s, i plus one, j minus one.
## [37:00]
That's it.
Return.
This is the code.
Nothing else.
So, this is your java code.
If you just paste it anywhere, this will work.
You can probably take a screenshot.
In C plus plus, in C plus plus, I think this boolean would be replaced by bool.
And this capital s of string would be small s.
And what else?
And the rest of the things would be same.
And this s dot, instead of writing s dot caret i, this would be s of i equals to j.
I mean, this would be easy.
You can easily convert it into any language of your choice.
Doesn't go in.
Should not be a big problem.
Okay.
So, is this fine?
Have any doubts?
Okay.
I think there are a couple of problem problems already being pasted.
## [37:30]
Let me see.
Okay.
I think we have one.
Do you want me to put it out?
Okay.
Let me just...
Or...
I mean, this is a code.
You can take a screenshot.
Or you want me to write down the code and read code?
You can do that as well.
Okay.
Okay.
Any questions so far?
Because I've been keeping on babbling for an hour.
So, if you guys have any doubts, you can put it up before we move on to our next topic.
## [38:00]
Yeah.
You can just take a screenshot.
This is nothing.
This is not a complex code, right?
So...
Okay.
All good.
Cool.
Another problem.
This is actually on read code.
I know.
This is actually an interview problem as well.
This problem is called climbing stairs.
Right?
So...
Now, I will just share the screen.
I will also paste the problem link in chat.
Okay.
So...
Let me share the screen off.
Just a second.
I have to switch the screen because it's on the iPad.
I have to shift it to...
Stop share.
Yeah.
Now, let me know if my screen is visible.
I can see the read code problem that I just pasted.
Yes.
Cool.
So, what does this problem say?
## [38:30]
So, let me see if I can show you.
This is actually...
I was also asked in one of the companies.
I'm not sure.
I don't have a premium right now, but this is a real world interview problem.
Right?
So, it is saying that you are climbing a stairs.
You are going to be able to do a step.
You are going to be able to do a step.
You are going to be able to do a step.
You are going to be able to do a step.
You are going to be able to do a step.
You are going to be able to do a step.
You are going to be able to do a step.
You are going to be able to do a step.
You are going to be able to do a step.
You are going to be able to do a step.
Right?
Yes.
Cool.
So, what does this problem say?
So, let me see if I can show you.
This is actually...
I was also asked in one of the companies.
I'm not sure.
I don't have a premium right now.
But this is a real world interview problem.
Right?
So, it is saying that you are climbing a staircase.
Right?
## [39:00]
And it takes N steps to reach the stop.
That means, consider like this, that you have N steps.
Right?
You have N stairs.
With the help of which, you can reach from the ground to some level.
Right?
So, each time you climb, right?
You can either climb one step or two steps.
Right?
So, at every step, you have a choice.
Either I will climb one step.
Otherwise, we would skip one step and we will directly jump to two steps.
Right?
So, now the question is, in how many distinct ways you can climb to the top?
Right?
So, there are two examples that is given here.
So, for N equals to two, the value is two.
And for N equals to three, there are three ways to climb it.
## [39:30]
So, let's again, like, get into our iPad and try to understand the problem and how these
values are coming out to be.
Right?
So, the application...
Let me stop this for a moment.
So, in case you haven't understand the problem, don't worry.
I'm going to explain it right now.
Yeah.
So, this problem says that there are steps.
Right?
And you are here.
And at one step, either you can jump to this step or you can jump directly to this step.
And so, at every step, you have two options.
So, in order to reach from here to here, what are the rotors, how many ways you can do it?
## [40:00]
So, for example, we saw that for N equals to two, that means that you have two steps.
Right?
So, this is, let's say, the first step and this is the second step.
Right?
So, when you're standing at here, on the ground, right?
And let's say, you have two steps to climb to the top.
One way is, if you do it, you have two steps.
Right?
And at one step, either you can jump to this step or you can jump directly to this step.
And so, at every step, you have two options.
So, in order to reach from here to here, what are the rotors, how many ways you can do it?
So, for example, we saw that for N equals to two, that means that you have two steps.
Right?
So, this is, let's say, the first step and this is the second step.
Right?
So, when you're standing at here, okay, I think, one, two, okay.
How do you do it actually?
But anyway, like, it's fine.
I mean, it's not complicated.
## [40:30]
So, I think like this.
Okay?
So, when you're standing at here, on the ground, right?
And let's say, you have two steps to climb to the top.
One way is, you climb one here.
You take one.
And then from here, you climb one step.
Please note that from here, you cannot jump two steps because there are not two stairs in the first place left.
Right?
I mean, there is only one step left.
So, you have to, like, take one step only.
Right?
So, one way is, this is the first way.
This is the number one way is, you are here.
You are here.
You take one step till here.
And from here, you take one step.
Again, from here, you cannot take two steps.
Because there are no, like, you don't have so many steps left.
## [41:00]
Right?
What is the other way?
The other way is, you are here.
And you directly jump two steps to reach the top.
In one flow, you just skip one step.
Just climb two steps at a go and reach the top.
So, these are the two ways in which you can reach the top.
So, for n equals to two, your answer is two.
Right?
Let's now look for n equals to three.
So, now you have three steps.
Right?
So, one way is, you are here.
You climb one step at a time.
So, you go from here to here, here to here, here to here.
Right?
So, this is one way.
Right?
Next is, let's say you are here.
Right?
You take one step here.
## [41:30]
And then you directly take two steps over here.
So, this is your second way.
Right?
Let us see if there are any other ways we can climb.
Here, let's say now you took one step here.
Let's say now you take two steps here.
Right?
And from two steps here, once you are here, you only have one option.
Right?
You can only take one step.
You can't take two steps.
Because otherwise, because you don't have so many steps left.
Right?
So, take one step.
So, this is two.
And this is one.
But I think for, these are only other three ways.
I don't think there are any other way in which you can climb these steps.
Right?
And so, when n is equal to three, your answer should be three.
When n is equal to two, your answer should be one.
Let us also check for n equals to one.
Let's say when you have one step.
Right?
So, in this case also, there's only one way.
## [42:00]
Right?
Because, there's only one way.
Right?
I mean, you just take one step.
Right?
There's no option of taking a second step.
This is because it's only one step.
So, also for n equals to one, it's one.
For n equals to two, it's two.
n equals to three, it's three.
Right?
So, now, they would give us a bigger problem of n.
Because these are trivial problems.
You can just find it out by, you know, like, doing these sort of diagrams.
But let's say now they give you a bigger problem, let's say for n equals to 30 or n equals
20.
It won't be easier for you to solve this.
Right?
So, in that scenario, how do you solve this?
Right?
So, is this question clear?
First, let us understand.
Is this question clear?
No, N steps is not equal to 10.
We don't see that.
## [42:30]
It's not that easy.
Okay.
Let us probably quickly take a call.
Yeah, someone, I think, has pasted the, like, the frequency of the problem being asked.
That's good.
But I think they have updated the parameters.
They have made it an easier problem.
But we will soon get there.
We will see.
Because I think the last time I saw this problem, the parameters were more.
In here.
Yeah.
## [43:00]
So, max step is that you can take is true.
So, either you can take one step or you can take two steps.
There's nothing in between.
Adarsh, yeah, you are on the right track.
But let's not spill the beans yet.
Okay.
So, can we quickly take a poll if this problem is clear to everyone?
Okay.
So, can we quickly take a poll if this problem is clear to everyone?
Okay.
Okay.
Okay.
Okay.
Okay.
Let's wait for the poll.
Okay.
Okay.
Anyway, let's.
No.
Actually, I can't take conduct polls.
So, some decent options.
## [43:30]
Anyway, let's assume that this is clear.
Because otherwise, if it's not clear, you can probably put student chats and I will explain
it.
So, now, how do we solve this problem?
Okay.
So, one thing we understand that.
Okay.
For n equals to zero or n equals to one, we know the answer, right?
So, that is only one way we can climb it.
For n equals to zero, this is an interesting problem, actually.
So, what do you think?
For n equals to zero, what should be the answer?
Like, this is a trivial problem.
Okay.
These are all base case problems.
For n equals to one, we saw it is one.
No, it is not minus one.
Yes.
Yes.
Some, some people are going to say, you know what?
Okay.
Okay.
So, now, how do we solve this problem?
Okay.
Okay.
Okay.
This is a trivial problem.
Okay.
## [44:00]
These are all base case problems.
For n equals to one, we saw it is one.
No, it is not minus one.
Yes.
Yes.
Some, some people are saying one.
Some people are saying zero.
Okay.
Okay.
No.
So, always try to understand this.
Well, he would be facing a lot of these problems where we have to find the count the
number of phase and stuff.
So, always remember, in most of the cases, I'm not saying for always, but in most and most
of the cases, for n equals to zero, and whenever you have a problem like this, that what
is the number of phase, the value of n equals zero is always going to be one.
Right?
So, see, I mean, when there is no stairs, there is, I mean, it's a bit weird to explain,
but yeah, just think like this, that no way is also a way.
## [44:30]
Right?
So, therefore, we have to consider that when n equals to zero, right, this is also one way.
Right?
So, yeah, it's a bit weird, but that is, it is what it is.
Right?
Because they're already there at the top.
Right?
So, that is also a way.
You do nothing and that is also one way.
Right?
And when n equals to one, it's one.
Right?
Very simple.
So, we have a base case here.
Right?
Now, let us try to write this.
We have figured out the base case for this problem.
Let's try to figure out the recursive equation for this.
## [45:00]
So, what are we trying to solve?
We are trying to solve that line stairs for a bigger value of n.
Right?
This is what ID we are trying to solve.
And this is a bigger problem.
And I told you in the question that you have to break a bigger problem.
When you write a recursive equation, you have to break the bigger problem into a smaller
sub problem.
Right?
And how can you do that?
So, now let's say, you are standing at a particular stair.
Right?
You are standing at a particular stair number.
And from there, what are the choices that you have?
You have two choices.
One is to climb one stair.
Right?
And when you climb one stair, your problem effectively now reduces to climb stairs of n-1.
## [45:30]
Right?
In other words, let's say, there are many number of stairs.
And let's say you are here.
Let's say.
And there are most stairs.
Right?
You choose to take one step and land here.
Okay?
So, now your problem reduces to what is the number of ways to climb stairs if you are standing
at here to reach the top.
This is what it is.
Right?
So, you are here.
You took one step.
And now you are here.
So, now your problem reduces to, okay, now give me the number of ways to reach from this
## [46:00]
particular step to the top.
Right?
And the other part is climb two stairs.
There is another option that you can take.
And that would be climb stairs n-2.
Right?
So, this is again, let's say you have a couple of staircases and you are standing at here.
You directly took a jump to here by climbing two stairs.
Now your problem is reduced to that from here to reach the top, what is the number of ways
that you can use it?
Right?
So, your problem is now reduced to that if I climb one stair, then my problem is reduced
to climb stairs of n-1.
And if I climb two stairs, my problem is reduced to climb stairs of n-2.
## [46:30]
And now all you have to do is the total number of ways would be climb stairs of n-1
plus climb stairs of n-2.
You have to simply add it up.
Right?
Because anything other than this, you have no other choice.
Right?
These are the only two choices that you have.
If you are standing at a particular step, you either take one step.
Right?
And if you take one step, your number of stairs, your value of n increases by one.
Right?
And from that step, if you are climbing two stairs, your value of n decreases by two.
It decreases by one.
If you are climbing one stair, it decreases by two.
If you are climbing two stairs.
And now your problem, when you are climbing one stairs, your bigger problem is being reduced
to a smaller subproblem of n-1.
And when you are climbing two stairs, your bigger problem is reduced to a smaller subproblem
## [47:00]
of finding n-2.
Right?
And if you get the answer of these two problems, you just add it up.
Because these are the two ways ideally.
Right?
Again, reiterating at a particular step, you will climb one stair, your problem would
get reduced by one.
And your number of stairs would get reduced by one.
And from that particular step, you would climb two stairs and the problem would get reduced
by two.
Right?
And you have to simply add these two answers that you would get.
Right?
So, and then, so this is a recursive equation.
You have the base case.
Like whenever your value of n will encounter zero or your value of n will encounter one,
it will stop.
So let us quickly take a diagram in case it is still hard to digest.
So let's say n equals to three.
Right?
## [47:30]
So I'm going to take a short form.
I will write CS, climb stairs.
Okay?
So CS of three.
What it will do?
CS of three will depend on CS of two when you are climbing one step at a time.
And when you are climbing two steps at a time, it will depend on CS of one.
Right?
Your CS of two will say, okay, CS of two will depend on CS of one and CS of zero.
Right?
And CS of, okay.
Now, and these are all recursion states.
Right?
I told you.
These are all recursion states.
And this entire thing is a recursion tree.
Okay?
These are the terms that you need to know, but it's fine.
So now your three is saying, okay, I take one step and I depend on CS of two.
And I take two steps.
I depend on CS of one.
## [48:00]
CS of two says, okay, if I take one step, I depend on CS of one.
If I take two steps, I depend on CS of zero.
Now CS of zero, CS of one, this won't fall any other function further because this falls
under base cases.
We've already defined this.
So CS of one will return one to CS of two.
So CS of two will return one.
Right?
This will return one.
This will also return one.
So one plus one is two.
Two would be returned to CS three.
CS of one is a base case.
Again, it will return one.
Right?
So two plus one is three.
So for N equals to three, your answer will be what answer will be your three.
Right?
So someone was confused that whether for any, for any value of N answer always equals to N.
No, it's not the case.
Let's check for N equals to four.
## [48:30]
So your CS of four will depend on CS of three and CS of two.
Right?
We just saw that CS of three is what?
CS of three is three.
And your CS of two is what?
We just saw CS of two is two.
Right?
Because any of two says there is two ways left to claim.
So this is C plus two equals to five.
Right?
Just trusting the smallest of problems, how quickly you can find the biggest of problems.
You want to find CS of five.
What you would do is you will depend on CS of four because you will take one step or you
can take two steps.
Right?
So CS of four, we just saw it returns what?
Five.
This CS of three returns you what?
Three.
CS of five is eight.
Right?
So if you have five steps, there are eight ways you can reach the top.
So think like this, that when you have five stairs, right?
## [49:00]
And you're standing at the ground, you say, okay, if I take one step, then I have four
steps left to climb.
Right?
I have four steps left to climb.
Return me that.
And let's say you're standing on the ground and you directly jump here.
You take two steps.
These are the only two options that you can take.
So now you're saying, okay, when I jump two steps, I have three most left stairs left to
climb.
So tell me what are the number of ways I can climb when I have three steps left.
So if you have the answer, when you have three steps left to climb and any of the answer
when you have four steps left to climb, you start it up and you get the answer.
And you have the base case to just to ensure that you don't run out of memory and you
program terminate somewhere.
## [49:30]
So this is, this is basically it.
This is exactly basically it is.
We just have to write the code.
So basically it will be if n equals to zero or n equals two equals to one, you will return
one.
Right?
And else you will return your climb stairs of n minus one plus n minus one.
So we'll code it out just now.
But this is exactly, this is how exactly simple the problem is.
The code looks very simple.
Most of the recursive code is very simple, but it is about finding out, coming up with
this recursive equation that matters the most.
So are we clear on till now?
Base case n equals to one, n equals two.
Yeah, that can also be the base case.
## [50:00]
But then you have to like, let's say when, okay, the reason I didn't choose n equals two
as a base case, you can also do that as well.
That's not an issue.
Yeah, yeah.
It's similar to Flimanaki.
Right?
Yeah, Abhishek.
You would get time even exceeded when you do this.
You are coming to that.
Please explain base case again.
See, it's very trivial.
Right?
All the base cases are very trivial.
It's all about common sense.
So here the base cases are n equals to zero or n equals to one.
Right?
So when your n is equals to one, you have only one stair left to climb.
Right?
So there's only one way you can climb it.
Right?
You have no stair left to climb.
## [50:30]
And your n is zero.
That is also another way.
Right?
I mean, you're just doing nothing.
That is also another way.
Because consider this.
If you think in terms of programmatical terms, if you, okay.
So let's say when you're, let's say this.
Right?
It's a CS of two.
Your CS of two is depending on CS of one and CS of zero.
Right?
So CS of two, because yeah.
Right?
So now CS of one would say, give me the answer to CS of one.
So this is clear.
Right?
That for CS of one, when you have one stair left to climb, this will always return one.
Right?
But your doubt is that why CS of zero is not zero and why it is one.
Right?
I mean, I'm sure this is, this is exactly what your doubt is.
## [51:00]
Most of the people will be doubting on this.
See, if I return zero over here in programmatical terms, this will give me a wrong output.
That is one plus zero is zero.
One.
Right?
Sorry.
One plus zero is one.
You're not even counting this particular step or particular way.
Right?
And if a CS of two gives you the wrong output, then CS of three would give the wrong output
because CS of three depends on two and so on.
Four, five, they all will give the same wrong output.
Understood?
So that is why we are returning CS of zero as one because we want it to be counted as a
way.
Got it?
So that is why, that is why we are taking it as a one.
And if you want to think in other terms, you have to think like, okay, if you don't
## [51:30]
have any stairs left to climb, you're just doing nothing.
And that is also one.
Right?
CS of zero is not returning two.
Right?
I think you're mistaking.
Yeah.
Okay.
If you try to run this code, this will give you time limit exceeded and just hang on.
But forget about time limit exceeded in running the code.
Are you comfortable with this right now?
Like, did you understand the recursive equation and stuff?
How is CS of zero turning two?
Like when I'm explaining CS of three, you're returning.
No, no, no.
I think, I think, I think you made a mistake by the way.
So see, CS of two, CS of three depends on CS of two, right?
And CS of one.
Okay.
CS of two depends on CS of one and CS of zero.
## [52:00]
So zero returns one.
CS of one returns one.
So your one plus one is two.
CS of two returns.
CS of two returns two to CS of three.
And CS of one will always return one.
So two and one, that is clear.
How many of you are clear so far?
Forget about the time you've exceeded.
Just forget about it.
How many of you are clear with this piece of code?
I think most of you are clear.
So let me just quickly code it out.
I have to again switch.
Stop the share.
Share it.
Okay.
Let me just quickly code it out.
Again, don't worry about Java C++.
It's just a syntactical changes.
Okay.
So what we are doing is we are saying that, okay.
If n, even I haven't coded Java for a long time because currently I'm using go in my current
job.
## [52:30]
So if n is less than equals to one, return n.
So this is just a cool way of writing it.
You can, if you want to simplify it, this is equals to equivalent to n equals to zero or
n equals to equals to one, return one.
So this is basically, okay.
Sorry.
This should be right.
So you can either write this or you can write this.
So I choose this.
This is a better way of writing it, right?
You can also write this as well.
Not an issue.
Okay.
But let us not confuse you for now.
Let us stick to this.
So if n equals to zero or n equals to one, we return one.
So if n equals to zero or n equals to one, we return one.
So if n equals to zero or n equals to one, we return one.
So if n equals to zero or n equals to one, we return one.
## [53:00]
So if n equals to zero or n equals to one, we return one.
So if n equals to zero or n equals to one, we return one.
Right?
Now, this is the base case.
Now, your recursive equation, right?
The recursive equation is climb stairs.
So it gives an autocomplete.
Okay.
So in a while, I haven't pulled it on before.
n minus one plus climb stairs n minus two.
This is basically when you take one step at a time.
Okay.
Let me simplify it further.
Right?
So let's say int climb one step is equal to this.
## [53:30]
Return.
Climb one step plus climb two steps.
Right?
Okay.
So let me just quickly run it.
Like run the sample test cases.
Okay.
N equals to two, N equals to three.
Can we run it for any sample test case?
Because, yeah.
I think I've changed the UI of the lead code a bit.
It's not the same.
But anyway, so this is basically the code, right?
And it is working.
For smaller cases.
I think so far, so good.
Right?
I mean, there is no issue so far.
Right?
With this piece of code, everything is clear.
Right?
Can we, can we take, yeah, I will submit the code.
Don't worry.
But so far, this, with this piece of code, everything is fine.
Right?
Okay.
So, so far, this, with this piece of code, everything is fine.
Right?
## [54:00]
So, so far, this, with this piece of code, everything is fine.
Right?
So, so far, this, with this piece of code, everything is fine.
Right?
So, so far, this, with this piece of code, everything is fine.
Right?
Okay.
Now, moment of truth.
If you try to submit the code, what happens?
I know a lot of you are waiting off it.
Waiting for this.
Okay.
This actually will run into a time limit exceeded error.
Yes.
That's what you're expecting.
Why does this happen?
Okay.
Remember that this is showing a time limit exceeded.
This is not showing a wrong answer.
Right?
So there's a difference in the wrong answer.
And there's a difference between the wrong answer.
And there's a difference between time limit exceeded.
Wrong answer.
And there's a difference between time limit exceeded.
Wrong answer.
And there's a difference between time limit exceeded.
Yes.
## [54:30]
That's what you're expecting.
Why does this happen?
Okay.
Remember that this is showing a time limit exceeded.
This is not showing a wrong answer.
Right?
So there's a difference in the wrong answer.
And there's a difference between time limit exceeded.
Wrong answer means your algorithm is wrong.
Right?
Time limit exceeded doesn't necessarily mean your algorithm is wrong.
I mean, your algorithm might be wrong, but that's different.
But essentially when you're getting a time limit exceeded, you have to think that,
okay, maybe my algorithm is correct.
Maybe my algorithm is correct, but my algorithm is not efficient.
It is slow.
Right?
So why does that, right?
How can we optimize it?
So basically you have to optimize your time complexity so that this gives you a correct answer
## [55:00]
instead of a time limit exceeded.
And this is exactly what we are going to do right now.
And we are going to learn one of your favorite things as well in the process.
So let's quickly jump into this.
Okay.
Let me again, stop sharing this and jump to iPad.
Okay.
First of all, you will see that what is the time complexity, right?
Of this particular piece of code that we just wrote.
Okay.
Cool.
Okay.
So let us first try to understand the time complexity in this code, right?
Because we have to optimize it.
So CS of n is calling CS of n minus 1 and CS of n minus 2.
## [55:30]
CS of n minus 1 is okay.
So basically, this is basically a recursive equation.
So if you just take some values of let's say CS of 6, right?
CS of 6 calls CS of 5 and CS of 4.
CS of 5 calls CS of 4 and CS of 3.
CS of 4 calls CS of 3 and CS of 2, right?
So you can understand that every step your binary tree is basically formed.
So this is what you call a recursion tree, by the way.
This is ideally what you call a recursion tree.
And at every step, at every tree, at every node, this is what you call a recursion node
or recursion state, right?
I just talked about a state.
In tree terms, in tree world, you would call this a node, right?
## [56:00]
So from every node, you are getting two branches, right?
Because there are two ways, two branches.
CS 5 depends on two things, two branches.
Again, from here, there will be two more branches, right?
So therefore, we know that when you have n nodes in a binary tree, right?
You can have two to the power, sorry, like when you have, when your value is n, right?
You can have two to the power n number of nodes, right?
When it comes, this is a binary tree formula, right?
So therefore, for this value of n, this, if you just write this recursive piece of code
that you just wrote, your complexity will come up to O of 2 to the power n, which is like
exponential, which is like huge, right?
## [56:30]
For larger values of n, this would run into trouble, right?
And that's why we're getting this time of an exceeded error, because O of 2 to the power n
is exponential, which is pretty bad, which is pretty bad stuff, right?
So, okay, so to find out the complexity, what I generally do is, this is an easy hack.
It works most of the time, but sometimes it doesn't, but it works most of the time.
The easy hack that I follow is, I see that my recursion state, right, is getting branched
out into how many branches in every step?
Here, it is getting branched out into two branches, right?
So therefore, this is two and raised to the power n.
So let's say, if my recursion state was depending on four different states, right?
It was depending on four different branches.
So in that case, the complexity would be, because in that case, in that case, there will be
## [57:00]
total four to the power n recursion states possible, right?
And in each recursion state, now you have to find out what are we doing in each of this recursion state.
In each of this recursion state, this piece of code is running, right?
And here, we are not running any loop.
We are doing nothing.
It is just a constant operation.
It's constant, right?
It's constant, right?
So therefore, we have two to the power n nodes, right?
Two to the power n nodes into, and in each of these two to the power n nodes or two to the power n states,
we are doing constant work.
So therefore, the time complexity comes out to be over two to the power n.
Similarly, if you were having four branches, in each of these branches, so there would be,
there would have been four to the power n number of nodes or four to the power n number of recursion states.
Then we have to check, we have to check, okay, what is the time complexity of each of these states?
## [57:30]
Like what, are we running any follow-up?
Let's say if you were running in a follow-up of n, let's say for one i equals two.
Here, let's say, if you are doing something like this, for i equals two one, two n, let's do something.
In that case, our time complexity would have been n into four to the power n, right?
Here, it is constant.
Here, this is not there.
We are doing nothing.
We are just doing constant work.
Therefore, it would have been four to the power n.
This is just a time complexity hack that I am teaching you.
Not really related to the problem, but normally, again, students get confused when you have
to find out the time complexity of a recursive equation.
This is how it works, right?
So, two things you have to find out.
One is, how many branches from a particular recursion state, how many branches are getting
## [58:00]
diverged?
How many recursion states are being created?
So, that value, if it is two here, it is two, right?
So, it is two, this to the power n.
And then you have to check that for each of these recursion states.
So, that means what?
That means there are two to the power n recursive states possible.
For example, let's say if the value of n is three, then there are eight states possible.
Eight states you would visit, right?
And then we have to see that within each of these states, what are we doing, right?
So, now, we understood that this is actually exponential, and we have to optimize it, and
we have to bring this down.
So, how can we bring this down?
But I think this time complexity plot is clear, right?
## [58:30]
Okay.
Let's try to understand that how can you optimize this.
This is interesting.
Now, this is going to be very interesting, right?
Okay.
And just understand this part very carefully.
It's easy.
It's very easy.
But just try to be a bit of attention, okay?
Let's take CS of 50.
Now, let's take CS of, okay, let's take a bigger number, okay?
Let's take, what?
5,000 or 500.
Chalo.
Okay.
CS of 500 is depending on CS of 499 and CS of 498.
Cool.
CS of 499 is going to depend on 498 and CS of 497.
## [59:00]
Okay.
Again, CS of 497 and CS of 496.
CS of 498 is going to depend on 497 and CS of 496 and so on, right?
Again, 497 is going to depend on 496, 492.
And this is going to be a long recursion tree that is going to get formed.
Cool.
Now, this 500 calls 499.
Okay.
So, 500 and 500, this is the call stack that I just dropped.
500 will call 499.
499 will call 498, right?
And then 497.
## [59:30]
And it will try to compute in for the lower, for this lower bottom parts, right?
For all of these nodes, right?
And then we will get the values for 498, 497.
It will return both these values to 499, 499.
We'll add those values up and then it will come back to 500.
And then 500 will call 498.
And then the right part of the tree will be executed.
That's how it will go, right?
Now, understand this carefully.
That when we go to 499, right?
Or, yeah.
So, let's understand this.
So, let's say we go to 499 first.
From 500, we go to 499.
And from 498, we go to 497, right?
498.
And this part, this part is solved.
## [60:00]
And it returns the answer to 499.
So, now, CS of 498 is being calculated.
And we return the answer to CS of 499.
And now CS of 499 is, okay, now let me call CS of 497 and get the answer.
Okay?
Get the answer.
498 is already calculated.
Now we want to calculate CS of 497.
But note, note one thing over here.
That CS of 497 is already calculated somewhere here.
Right?
When CS of 499 called 498, 498 called, already had called 497.
And, I mean, if we had somehow memorized this answer or, I mean, I mean, yeah.
## [60:30]
If we had somehow memorized this answer of 497, was there any need to calculate this 497 again?
Because one thing I have to understand is, this 497 is again going to call 496, 495.
496 is again going to call 495 and 494.
And, again, this entire huge tree or the recursion tree is going to be executed.
So, this is like a repeated computation in a very large number.
Right?
And, also, if you just carefully watch this recursion tree, you would find something that we called
overlapping sub-problems.
Or, I call it repeated, repetitive sub-problems.
Sub-problems, you know, these are all sub-problems.
Right?
## [61:00]
Smaller problems.
Right?
And, why is it overlapping?
Because, you see, 498 is called here once.
Okay, let's forget about 496.
Let's consider 497.
You see, 497 is called here once.
It's called here once.
It's called here once.
It's called here once.
Right?
If you talk about 496, you see 496 being called here once.
It will be called somewhere here once.
Here as well.
Again, this will CS of 497 will again called 496.
So, you can see that there are repetitive sub-problems.
There are sub-problems for which or whose values we are calculating again and again.
And, there is absolutely no need to calculate those values again and again because it is
simply increasing our time complexity.
So, a better way would be, let's say, again, let me write it down.
## [61:30]
CS of 500 is depending on CS of 499, depends on 498, depends on 498 and 497.
And, let's keep it till this.
Okay?
So, now let's say CS of 499 calculated the values of CS of 498 and 497.
And, somehow, stored it in some memory or something.
Like, let's say we remembered this.
Let's say once we calculated CS of 498 and 497, we are going to remember this.
And, we are not going to calculate it again.
So, CS of 499 calculates on the basis of these two values.
And, it remembers it.
It comes to CS of 500.
And, CS of 500 is like, okay, I've got 499.
Now, I have to calculate for 498.
But, since we have already calculated 498, prior to calling this function, we are not going to
calculate it again.
## [62:00]
And, we are going to simply return the value.
Right?
So, let's calculate this value.
Let's consider we are storing it some cache or somewhere.
Like, let's say we have an array, right?
Or, some map.
Where we are simply storing the first time we calculate an answer for a particular state.
Let's say we are storing it.
So, for example, let's say that I'm not sure whether you are conversing with maps.
But, so what is it?
Okay.
So, I'm not sure whether you are conversing with maps.
So, let me just write it down like this.
So, let's say map is basically you can consider like a directory.
Right?
It's a key value pair.
Right?
So, let's say this is the value of n.
So, for example, the first time when you are encountering 498 and you calculate its value
to be let's say something as 2385.
Let's just consider for example.
Right?
So, the second time you encounter 498 you are going to check this.
## [62:30]
Hey, is there any value for 498 that already exists?
If it exists then simply get this value and don't need to calculate for 498.
Because calculating again for 498 would mean to go to that same process all over again.
Like traversing that tree all the way down to the base case.
Which is like a clear waste of time and a lot of computation power.
Right?
So, this is exactly the idea.
Right?
So, now if I want to like modify this piece of code.
Right?
Where is the code?
I will just do like this.
Let me write down the code and then things will be more clear.
So, base case will remain the same as n equals 0 or n equals to 1.
Return 1.
Now, we will just check.
## [63:00]
Is this particular state.
And how do you define a state?
It is defined by cs of n.
Right?
So, int cs of n.
And your state is defined.
I told in the very first beginning of the class that your state is defined by the value
of n.
So, let's say we have a cache.
Right?
Let's call this cache or directory.
I think you are comfortable with what a cache is.
Right?
It is basically something that like stores some value for your key.
Right?
You can consider it like that.
So, if you find that hey.
Is your value of n already present in that cache?
So, let's say if.
Let's say.
The ideal way of doing it is map.
## [63:30]
So, let's say if this cache contains.
This is a pseudo code by the way.
It contains the value of n.
Then I simply return the value from the cache for that particular value.
And I don't need to compute it any further.
Right?
Because it's pointless.
Right?
So, again calculate it.
If you have already calculated before.
And how do we know that we have already calculated before?
Based on the cache.
If it is present in the cache.
That is the proof that we have calculated before.
And if it is.
Then we will take the value from the cache and return it.
Right?
So, now.
Let's say.
Now the cache says no.
We haven't calculated for this value of n.
Right?
## [64:00]
So, then what we will do.
We will calculate it.
Right?
That means you haven't even encountered this state.
We are going to encounter this particular recursion state for the very first time.
And then we have to calculate it.
What we will do is.
We will say cache of n is equals to cs of n minus 1 and cs of n minus 2.
Previously what we were doing is directly returning this value.
Now what we are doing.
We are calculating the value.
And first we are storing it.
And then we are returning it.
Right?
So, what are we doing again?
Let's try to understand this.
Base case remains the same.
No change.
But, now.
When it comes to your other recursive states.
What are we doing is.
We are saying.
Have we encountered this particular recursion state before?
## [64:30]
Yes.
Simply return that value from the cache.
Okay?
If not.
That means we are encountering this state for the very first time itself.
That means we have to calculate the value for this particular state.
Therefore, we calculate it.
We calculate it.
And we store it in our cache.
So that.
And then we return the cache.
And the idea of storing is.
The next time.
I again encounter this sub problem.
Which I would eventually.
That is what we saw from the recursion tree.
That multiple states are being repeated.
And that's what you call overlapping sub problems.
If we find.
That.
## [65:00]
Okay.
This problem is being.
This recursive state.
Is already being calculated before.
The value for it is already calculated before.
And how would I understand that?
How would I figure out that?
If there is some value for that.
And for that recursion state in the cache.
Right?
So again to reiterate this.
If I find.
So if I find any entry.
For that particular recursion state in the cache.
I simply return the entry.
I simply return the value.
I don't need to do the computations.
I don't need to go around the recursion tree.
And increase my computation time.
If not.
I calculate it.
Right?
I calculate it.
And then I store.
The answer.
In that.
In the cache.
## [65:30]
For that particular value of n.
So the next time.
I again visit the recursion state.
I am simply going to take the value from the cache.
And return it in constant time.
And don't need to.
Do this step.
Again.
Right?
What it does is.
Previously.
If you see this tree.
This was giving me an O of 2 to the power n complexity.
Because.
We were visiting.
Because 2 to the power n recursion states were being possible.
But now.
With this.
With this introduction of cache.
With this introduction of storing the values for each recursion states.
We are bringing our complexity to O of n.
Why?
Because.
We are visiting.
One.
We are visiting.
A particular recursive state.
For a particular value of n.
Only once.
## [66:00]
If I have already visited CSR 498.
Never.
I am going to visit CSR 498 again.
I mean.
I may visit.
But I am never going to calculate the value of 498 again.
So if I visited CSR 498 here.
Every time I encounter CSR 498.
Anywhere down the recursion tree.
I am going to simply.
Return the value from the cache.
And I am not going to do any operation.
Similarly.
Let's say for CSR 496.
If I encounter it the first time.
Yeah.
I have to calculate.
But once.
It has been calculated.
The next time.
I encounter CSR 496.
Any part of the recursion tree.
I would simply return.
That value from the cache directly.
And I don't need to do any operations.
What does this mean?
This means.
That.
For a particular value of n.
## [66:30]
For a particular.
Value of n.
Uh.
Which defines the recursion state.
Right.
So for a particular value of n.
Which defines the recursion state.
This.
Is visited.
Just once.
Is this clear?
It means.
For a particular value of n.
You know.
We are only visiting that state.
Only once.
For that particular value of n.
As we go along.
And do our computations.
But we are not going to.
Calculate for those values again.
## [67:00]
And those would be constant operation.
Because then it would just be about.
Taking from the memory.
And returning it.
This memory.
This cache.
Can be a hash map.
Can be an array.
Whatever you are comfortable with.
That's up to you.
But for now.
What we just did.
By storing the answers.
For each of these states.
Is.
We saved.
Our computation time.
Is it clear to you.
And.
And this is basically.
What you call.
Memoization.
And.
This is also.
You can call dynamic programming.
## [67:30]
So.
This is.
Essentially what dynamic programming is.
Dynamic programming is.
All about.
Ensuring.
That you don't.
Once the problem is solved.
Again.
Right.
So the first time.
You encounter a sub problem.
You store it.
In a cache.
In memory.
And the next time.
You encounter it.
You just take the value.
From that cache.
To get used.
But you don't.
Again.
You don't solve that sub problem.
Again.
Because.
Each of these sub problems.
Also.
It takes time.
It takes memory.
Each of these sub problems.
## [68:00]
Because these sub problems.
Are essentially bigger as well.
As well.
Because if you see.
For 500.
500 has a sub problem.
Of 499 and 490.
These 499 and 490.
Also bigger problems.
Your lot.
Your computation power is saved.
And you.
From here.
You see.
From exponential time.
You're bringing down.
Your time complexity.
To linear time.
And this is exactly.
What DP does.
I mean.
There are a lot of things in DP.
But this is.
Basically.
Your crux to DP.
Right.
I mean.
This is the.
This is like.
The first step.
To DP.
## [68:30]
And yeah.
This is the.
And.
I talked about overlapping.
Some problems.
What else.
Okay.
Your recursion state.
Is defined on one parameter.
That is why.
It is one DDP.
When a recursion state.
Will be defined by two parameters.
It could be two DDP.
And so on.
Right.
Three DDP.
It is three parameters.
Also one more thing.
Now.
I would always be able.
To optimize it.
By using the help of a DP.
Or with the help of memoization.
By storing the states.
No.
That is wrong.
I'm sorry.
That doesn't.
That is not how it works.
## [69:00]
DP will only work.
In case of recursion.
If you have an overlapping sub problem.
Or if you have repetitive sub problems.
You would encounter.
A lot of problems in recursions.
Where.
Each of the recursion states.
There.
Memoizing it won't make any sense.
Right.
I mean.
What would you do.
By storing the values.
For each recursion state.
Because anyway.
You are not going to visit.
It more than once.
And there is not going to be.
Much of repeated sub problem.
So.
Remember this.
Some of the recursion problems.
Only recursion problems.
Which has.
Repetitive.
Overlapping.
Sub problems.
This can be solved using DP.
Or this can be solved using memoization.
## [69:30]
There is another way of doing this.
Tabulation.
I am not going to.
Today.
We don't have much time for that.
Tabulation is a bit hard.
It is an iterative way of doing it.
Like.
I am not going into that.
Maybe we will cover up in some other class.
But.
All you need to understand is.
Recursion problems.
Which has repetitive sub problems.
Overlapping sub problems.
They can be solved using DP.
But there would be problems.
Where there is no repetitive sub problems.
Then you can't apply DP.
So.
Don't think like this.
Don't be under this impression.
Hey.
Recursion.
Then we can always optimize every DP.
No.
Recursion sometimes.
Can also be used using backtracking.
But the time complexity.
Would be exponential.
Right.
## [70:00]
So.
I mean.
Is there any doubt.
Okay.
First let me code this out.
And then we will take up doubts.
Get a right answer about this.
Okay.
So.
We need a cache.
So.
Let us take.
An array or a map.
Let's take a map.
Not sure if the map would be too much for you guys.
But if it is too much for you.
Let me know.
I can also take an array.
But map is ideally the way to go.
Yes.
A new integer would be impressed.
So.
This is the key.
And this is the value.
And this is a cache.
So.
This is a hash map.
Don't really bother about the syntax.
This is a way of creating a map in Java.
In C++.
## [70:30]
This would be an unordered map.
Right.
Okay.
I'm sorry.
I think I have to share the screen.
Sorry.
Just a second.
Yeah.
Yeah.
Yeah.
I'm sharing this in my bed.
Yeah.
So.
What I was saying is.
That.
So I have to create the cache.
Right.
Where I have to store the value.
And in a key value format.
So map is the right way to go.
You can also have an array as well.
To store it.
Where your index of the array would be the key.
And the value would be your.
Your value would be the.
Like the answer of that particular.
Subproblem.
But.
I would suggest map is the way to go.
## [71:00]
And if you are facing this problem in an interview.
You should always code it using map.
That we would be able to.
Like.
That is.
That is.
That is a good way.
This.
Again.
Reiterating.
Not much.
You don't need to get too much into this.
Syntaxes thing and all.
If you want.
To do it in C++.
There is something called an unordered map.
The same thing.
Right.
So just check unordered map in C++.
And you would be able to code this out.
Right.
There is nothing much better.
Syntax.
Syntactical changes.
Try to focus on the algorithm.
Syntaxes.
You would anyway unlearn.
While you are unlearning programming.
Right.
So we are taking a map.
## [71:30]
Right.
For this cache.
We created this.
And now.
What we will do is.
We will check here.
That is already solved.
How do we do that?
If.
Cache.
Dot.
Get.
N.
Not equals to.
Null.
Null means.
There is no value.
Right.
So if it is not equals to null.
That means.
There is some value.
That means.
The problem is already solved.
So we will simply take that value.
And return.
That's it.
This dot get means.
Basically get the value of N.
So this is basically.
We are saying.
## [72:00]
Okay.
If this value of N exists in the cache.
Right.
If it exists.
That means.
We know that the problem is already solved.
We don't need to solve it any further.
If not.
If not.
Then.
We need to solve this.
The problem is exactly the same.
Client says.
N minus one.
N minus two.
Here.
What we are doing.
We are simply.
Returning it.
Right.
You are not storing it.
Now.
We have to store it.
Because.
The next time.
We encounter this.
A problem.
We don't want to calculate it again.
Right.
So therefore.
## [72:30]
Cache.
Put.
The next time.
You again.
Encounter this particular value of N.
You return this.
On the cache.
And here.
You return.
Total.
That's it.
Store this.
In a cache.
So the next time.
Encounter it.
You don't need to calculate it again.
And this should be good.
Let me just.
Run this.
And see.
It passes the.
Basic case cases.
Cool.
It is accepted.
We submitted.
I hope.
This runs.
Yes.
It is accepted.
It beats hundred percent.
## [73:00]
That is not really important.
Needcore is anyway.
Faulty with this.
But.
Yeah.
I mean.
The time limit.
Exceeded problem is solved.
We were able to optimize the problem.
Restoring.
The answer of the recursive state.
By ensuring.
We don't end up.
Visiting the same problem.
Again and again.
And we use a simple map.
To do this.
And.
As a result.
Ensure.
We are visiting only one.
Subproblem.
Only once.
Hence.
This is a problem.
And we got a solution accepted.
And.
This very simple thing.
This one simple hack that we did.
There is a fancy name to it.
## [73:30]
That is memoization.
Or dynamic programming.
Or whatever you want to term it.
But yeah.
It is what it is.
It is this simple.
You can do it.
See.
I mean.
People who are asking for.
C++ or other.
Python or other languages.
If you want.
I can give you the code.
After the class.
I mean.
It's again.
Again.
This is the thing.
That you guys have to understand.
Try to understand.
The pseudo code.
The pseudo code.
Or the algorithm.
Right.
Converting that algorithm.
Into code.
Is.
Is dependent.
On that particular programming language.
The syntax.
Of that particular programming language.
## [74:00]
And that you can do it.
On your own.
Right.
If you have.
If you are conversing.
With a particular programming language.
See there are two things.
To learning TSI.
Right.
One is.
First you have to be very conversing.
With a particular programming language.
Right.
So.
I mean.
If I give you any algorithm.
You will be able to code it out.
In a language that you are confident with.
Right.
And the second thing is.
Second phase is.
And here we are assuming.
It is already conversing.
With one programming language.
Right.
And.
When anyone is teaching you.
Data structure algorithms.
He is teaching you the algorithm.
He is teaching you the data structures.
He is not teaching you that particular language.
## [74:30]
Right.
So that here.
What we are giving you is.
We are trying to.
Make you.
You are trying to teach you.
The intuition.
Like how can you develop the intuition.
To solve any problem.
How can you put a problem in a particular pattern.
How can you use data structures and algorithms.
To solve that particular problem.
Right.
So we are giving you the algorithm.
We are helping you to build an intuition.
To solve a particular problem.
Once you have that intuition.
Once you have that algorithm.
So you have to understand.
That if you want to understand.
Learn data structures and algorithms.
You have to be very good.
With a particular programming language.
And you have to be good to an extent.
Where if I give you the algorithm.
You would be able to code it out.
In your language of your choice.
Right.
So that is the reason I am telling you guys.
## [75:00]
That don't really bother about.
In which language.
It has been coded out.
I keep on telling this on my YouTube channel.
Or anywhere I go.
Right.
And I think.
Every people who have been there.
Or given interviews.
Will all say the same thing.
That.
When it comes to algorithms.
And it comes to data structures.
Language is not important.
It is up to you.
To understand the algorithm.
And you have to develop the intuition.
That how can code it out.
Right.
So.
I mean.
You have this code.
Right.
I mean.
Think of it as an algorithm.
Forget it as a Java code.
Think of it as an algorithm.
Like what is an algorithm.
Algorithm says that there is a base case.
Right.
If not.
## [75:30]
And solve this problem.
By using these steps.
This is the algorithm.
Right.
Now.
Convert it into any language of your choice.
It's that simple.
Right.
If you are conversing with C++.
You would be able to use an unordered map here.
Right.
If you are conversing with Java.
You would be able to use a hash map.
Right.
So that's the idea.
Yeah.
I mean.
Okay.
I can.
I can code it out in CPP.
Like.
I have.
I'm.
I have a syntax.
Yes.
Okay.
Do it.
Okay.
N equals to 5000.
You can easily store it.
## [76:00]
I think.
In the world of CPP.
You can store up to 10 to the over 6.
You can easily do it.
N equals to 5000.
It's not a big number.
When it comes to memory.
Okay.
I think we are already.
10.
Yeah.
CSR 497 is repeating.
Is this what we call?
Yeah.
Kind of.
Because it's an overlapping support.
Right.
Okay.
Let's take a poll.
That.
How.
How.
I mean.
Whether things are clear or not.
Or do you want anything.
Time complexity of this algorithm.
Is overfine.
Right.
Because we are visiting one.
## [76:30]
Only one time.
Suggestion.
You can solve.
Recursion problems.
Like.
I can share a couple of.
Recursion problems.
I think I have.
Okay.
Let me send you a link.
There are a couple of.
Recursion problems.
That I.
Had.
Let me check.
I can get that.
Let me check.
If I have that.
Oh.
In hand.
Yeah.
So here.
In this.
This is a video.
Right.
In this video description.
You would find a sheet.
Right.
And.
In this sheet.
## [77:00]
You would.
Get a couple of.
Recursion problems.
You can use that to practice.
Though.
There are a couple of.
Backtracking problems as well.
Those are.
Being stated as.
Backtracking problems.
No need to solve.
Backtracking as of now.
Okay.
I think.
I have.
Pasted it.
To the panelist.
Only.
Just a second.
Okay.
Yeah.
I think.
Uh.
Okay.
Just a second.
Let me.
I.
I don't think.
I'm going to.
Yeah.
## [77:30]
Just a second.
Let me.
I.
I don't think.
I'm going to.
Yeah.
I mean.
The class is over.
We're waiting for a poll.
If things are clear.
But.
You can also.
Write it down in chat.
So.
Do you like the class or not.
Or.
Whether.
Is there anything.
You need to know.
Yeah.
I mean.
The class is over.
We're waiting for a poll.
If things are clear.
But you can also.
Write it down in chat.
So.
Whether you like the class or not.
Or.
Whether.
Is there anything.
You need to know.
Yeah.
## [78:00]
I mean.
The class is over.
We're waiting for a poll.
If things are clear.
Yeah.
I think.
There's a poll.
Thanks.
Yeah.
Okay.
So there's one link.
If you can.
So there's a link to the.
Recursion problems.
The students are asking.
So can you.
I can't paste it to the students.
Maybe you can paste it.
Yeah.
## [78:30]
I have asked them to share it with you.
Because I can't share it with you.
I don't have the permission.
But yeah.
Anyway.
Or what you can do is.
You can search.
Riddhi Datta.
Backtracking sheet.
Recursion and backtracking sheet.
On YouTube.
And you would get the video.
And just directly go to the video description.
They would find a drive link.
There you would see a couple of recursion questions.
Other than that.
Anyway.
If you just type recursion questions on Google.
You would get it.
Right.
So.
There's nothing much to it.
Anyway.
I think we are good guys.
I will take a leave now.
So.
All good.
Thanks guys.
Thanks.
Take a leave.
Bye.
## [79:00]
Bye.
Bye.
Bye.
## [79:30]
Bye.
Bye.
Bye.
## [80:00]
Bye.
## [80:30]
Bye.
## [81:00]
Bye.
## [81:30]
Bye.
## [82:00]
Bye.
## [82:30]
Bye.
## [83:00]
Bye.
## [83:30]
Bye.
## [84:00]
Bye.
## [84:30]
Bye.
## [85:00]
Bye.
## [85:30]
Bye.
## [86:00]
Bye.
## [86:30]
Bye.
## [87:00]
Bye.
## [87:30]
Bye.
## [88:00]
Bye.
## [88:30]
Bye.
## [89:00]
Bye.
## [89:30]
Bye.
## [90:00]
Bye.
## [90:30]
Bye.
## [91:00]
Bye.
## [91:30]
Bye.
## [92:00]
Bye.
## [92:30]
Bye.
## [93:00]
Bye.
## [93:30]
Bye.
## [94:00]
Bye.
## [94:30]
Bye.
## [95:00]
Bye.
## [95:30]
Bye.
## [96:00]
Bye.
## [96:30]
Bye.
## [97:00]
Bye.
## [97:30]
Bye.
## [98:00]
Bye.
## [98:30]
Bye.
## [99:00]
Bye.
## [99:30]
Bye.
## [100:00]
Bye.
## [100:30]
Bye.
## [101:00]
Bye.
## [101:30]
Bye.
## [102:00]
Bye.
## [102:30]
Bye.
## [103:00]
Bye.
## [103:30]
Bye.
## [104:00]
Bye.
## [104:30]
Bye.
## [105:00]
Bye.
## [105:30]
Bye.
## [106:00]
Bye.
## [106:30]
Bye.
## [107:00]
Bye.
## [107:30]
Bye.
## [108:00]
Bye.
## [108:30]
Bye.
## [109:00]
Bye.
## [109:30]
Bye.
## [110:00]
Bye.
## [110:30]
Bye.
## [111:00]
Bye.
## [111:30]
Bye.
## [112:00]
Bye.
## [112:30]
Bye.
## [113:00]
Bye.
## [113:30]
Bye.
## [114:00]
Bye.
## [114:30]
Bye.
## [115:00]
Bye.
## [115:30]
Bye.
## [116:00]
Bye.
## [116:30]
Bye.
## [117:00]
Bye.
## [117:30]
Bye.
## [118:00]
Bye.
## [118:30]
Bye.
## [119:00]
Bye.
## [119:30]
Bye.
## [120:00]
Bye.
## [120:30]
Bye.
## [121:00]
Bye.
## [121:30]
Bye.
## [122:00]
Bye.
## [122:30]
Bye.
## [123:00]
Bye.
## [123:30]
Bye.
## [124:00]
Bye.
## [124:30]
Bye.
## [125:00]
Bye.
## [125:30]
Bye.
## [126:00]
Bye.
## [126:30]
Bye.
## [127:00]
Bye.
## [127:30]
Bye.
## [128:00]
Bye.
## [128:30]
Bye.
## [129:00]
Bye.
## [129:30]
Bye.
## [130:00]
Bye.
## [130:30]
Bye.
## [131:00]
Bye.
## [131:30]
Bye.
## [132:00]
Bye.
## [132:30]
Bye.
## [133:00]
Bye.
## [133:30]
Bye.
## [134:00]
Bye.
## [134:30]
Bye.
## [135:00]
Bye.
## [135:30]
Bye.
## [136:00]
Bye.
## [136:30]
Bye.
## [137:00]
Bye.
## [137:30]
Bye.
## [138:00]
Bye.
## [138:30]
Bye.
## [139:00]
Bye.
## [139:30]
Bye.
## [140:00]
Thank you.
