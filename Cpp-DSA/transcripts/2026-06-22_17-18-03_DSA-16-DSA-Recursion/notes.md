# DSA-16-DSA-Recursion

## [00:00]
Hello. Can everyone see this recursion? Yes. Okay. Let me just change. Can you see the
next page also? Is everything good here? Can you see phase one, phase two? Yes. Great.
Okay. Amazing. So guys, till now, till now, we have completed our phase one and phase two.
## [00:30]
So these many topics have already covered. This is the midpoint of the bootcamp. We have
covered phase one and phase two. Today we will be starting from phase three and the most
important, most crucial topics are there in phase three and phase four, which are super
important for your interviews, right? So phase one, phase two has built a strong foundation
for us. And now we'll eventually move to the problems that are the most important for interviews.
So with that, let's start with today's topic. Today's topic is recursion. Okay. So guys,
## [01:00]
what is recursion? So recursion is a function calling itself, a function calling itself, right?
If you Google, what is recursion? It will say function calling itself. So can you guys try
this? Can everyone open, open Google and type recursion there? Type recursion on Google?
Go to Google and open type this recursion. What do you see there? Google will show you, did
## [01:30]
you mean recursion something like this? And if you click on this again, see what happens if
you click on this again? I'll give you a demo as well. Let's say right recursion here. So it's
a did you mean recursion? If I click here, it again open the same page, again open the same
page, again open the same page, right? So there is a function that is calling itself, a function
that is calling itself, right? So, but if function keeps on calling itself again and again, so what is the
## [02:00]
use case of that? So correct definition of recursion would be that function calling itself with a smaller
input till a stopping point. Till a stopping point. This is case, this window keeps on shrinking, keeps
on shrinking until you hit this final point. Have you guys seen this graphic before? Have you seen this
## [02:30]
thing happening before with you? Can you even give me an example? You can't even give me an example
You can see the same thing as well. Right? Barbara? Okay, nice.
Okay, so you can see the same thing as well, I can see the same thing as well, right?
So, you can see the same thing as well, right?
You can see the same thing as well, right? Barbara, you can see the same thing as well, right?
You can see the same thing as well. Right, you can see the same thing as well, right?
## [03:00]
So, you can see the same thing as well. Right, you can see the same thing as well, right?
So, let's understand this with the help of an example, okay? So, I'll open an online ID.
So, I'll open code shifts. Or maybe I'll just share another screen.
Guys, give me a second. I need to switch my screen. Let me know if you guys can see the new one.
## [03:30]
Okay. Can you guys see this subline? Can you see this ID?
Yes, great, great. Okay, I'll write a simple code here. Okay.
So, I'll write some code hash include bits.
## [04:00]
cd c plus plus dot h. Okay, I'm writing in c plus plus, but you can use any language.
This is just for demo purposes. Okay.
So, we have main function. Okay.
Let's say we want to write, we want to take a demo of recursion. Okay.
So, what was recursion? Recursion was function calling itself.
Okay. So, let's write a very basic function. Let's write a very basic function that prints hello.
Function that prints hello. So, I'll write void f. This is a normal function called f. I'll say cout hello.
## [04:30]
cout hello. And do a handle. Okay. And once it gets printed, the recursion was function calling itself.
So, I am in f function right now. I print hello. And let's say I again call this function.
Right. And from main, I call this f function.
Can you guys make a guess, this case me, what will happen in this case?
## [05:00]
If we keep on calling function itself again and again, what will happen?
Yes. Correct. So, this hello will get printed infinite times.
This is just getting printed infinite times. It will never stop.
It will never stop. Right. So, let's stop it manually for now.
Okay. I'll remove this input. Okay. So, this prints the in hello infinite times.
## [05:30]
So, infinite time, it's of no use. So, instead of printing hello infinite times,
let's put a limit to that. Let's say we want to print this hello five times.
So, I'll pass five here. I'll receive n here. Okay.
That I want to print hello n number of times. So, what we can say that I have printed hello once.
Now, we want to print hello n minus more times, n minus more times.
## [06:00]
Yes.
We wanted to print n times. Once we have printed, now print n minus one more times, n minus one more times.
Okay. Guys, any guesses? Again, if I run this, what will happen?
Again, it will give us the infinite. Hello. Correct. Hello doesn't stop.
So, what is happening? What is happening?
So, what is happening is, so we printed hello and this function get on calling itself again and again.
## [06:30]
So, let's put what is the value of n right now. So, let's say cout n, then I print a hello.
Just to debug here, what is happening? To understand better.
Okay. Okay. Can you see what is happening here?
First, we passed, we have to print hello five times. So, we passed five here. We printed five and hello got printed.
## [07:00]
Then we said, call for n minus one. Print hello, n minus one more times. So, we printed four hello.
Okay. Then, then it called f of three. Then printed three hello.
Similarly, two hello, one hello. Then zero hello. Guys, do you think that we should go beyond this point?
We wanted to print hello five times. So, we should have just printed till this point.
Yes or no? Should have stopped here. Yes. Correct. So, can we say as soon as our n becomes zero,
## [07:30]
as soon as our n becomes zero, we should stop there. As soon as n becomes zero, we have to stop.
Guys, how to stop in regression? So, can I put a break here? We will be, we are seeing break.
Break is used with loops. What we have to use here? Yes, we have to use a return statement here. We have to
use a return statement here. That if n is zero, then you stop here. If n is zero, you stop, do nothing,
## [08:00]
do nothing. Let's see if this works. Now, this looks fine. It prints hello five times. Let's try for 10 as
well. Let's say if I pass 10. Will this function print hello 10 times? Yes, looks like so. That is
great. So, I can remove this n for now. I can just print hello. I can just print hello from.
## [08:30]
So, are you guys getting the basic idea of recursion? That if we do not put a stopping condition,
this will keep on calling itself infinite times. It will keep on calling itself infinite times. That we
don't want. We should use it for some purpose, right?
All right. Great. So, this covers our first part that what was recursion, right? Okay. Now,
before I move to the next part, I just want to, let's say, do a quick revision of how things work,
## [09:00]
how function calling works, for example, right? So, let's say I have three functions.
Void A. In A we say, I am in A. In A function. Or I am in function A.
And then, let's say we have a B function. And this prints, I am in function B. Let's say we have one
more C function. And that's here. So, I am in function C. Okay. Now, guys, if I, from the main function, I
## [09:30]
call A, then I call B, then I call C. Okay. Guys, what will happen in this case? How function
calling will work? How function calling will work? What we will get here? Yes. Correct. So, what will
happen? So, first, you will go to the main function. Our program starts from here. Execution starts from
here. Then we call this A function. So, what will happen? This main function will wait.
## [10:00]
Complete karo. Then when you come back, then execute these statements, right? So, A
pe call hua. You print it. See out this. You come back. This is completed. Now, make a function call to B.
You print this. I am in function B. You come back.
C call kiya. Print karaya. You come back. And then it eventually ends. So, we get I am in function A,
comes back. I am in function B, comes back. C, comes back. Okay. Very simple example. Everyone
## [10:30]
should be fine with this, right? Let's make this a bit interesting. Let's say I make a call
to A from here. And I make a call to B from here. Let's remove this part. I will just let's say call
directly C. Let's say just call C function from here. Now, can you guys tell me what will be the
output in this case? Output kya, guys, case ma?
## [11:00]
Will this people are saying it is CBA? Let's verify. Let's verify. So, what will happen?
So, we are on C. C se hum jayenge. So, it prints I am in function C. Great. Then a function call to
B has been made. So, we will reach here. I am in function B. A function call to A has been made.
You reach here. You print I am in function A. Then you return back here. It is completed. Return back
here. It completed. Return back here. Done. So, if we have printed function C, function B and function B.
## [11:30]
Yes, it is working as expected. Okay. Guys, tell me one thing. Let's see if I call a function C here.
Can you predict what will happen?
So, it says we are not able to find C. So, I remove that. I'll just declare it first. I'll write void C
that it exists in the future. It will come later on. Okay. Now, let's read this part. Let's focus on this part.
## [12:00]
So, now from C, we make a call to this point. I am in function C. Then B calls. B is being called.
We print in function B. Then A is called. You print in function A. Then again C is called.
Can you see a cycle here? Can you see a loop here? That C calls. What is happening?
C calls B. Then B calls A. Then A again call C. And this will keep on repeating again and again,
## [12:30]
again and again. So, what will happen in this case? Again, infinite kind of stuff.
So, what will happen? We'll get. This will be the case of infinite recursion.
Or guys, this is famously known as stack overflow. Have you guys heard of this website stack overflow?
Nowadays, it's kind of declining, but people used to use people used to use it a lot before AI times.
Okay. So, why it is called stack overflow stack overflow? We'll discuss that in a minute.
## [13:00]
Okay. So, I hope everyone is fine with this care.
It will keep on repeating itself. Okay. That's great. That's great.
Next is guys, why we're calling this stack overflow? Why we're calling this as stack overflow?
So, how many of you have heard of call stack?
Have you guys heard of call stack?
## [13:30]
Yes. So, I'll give you a demo of call stack as well.
Okay. So, I'll have to again share my screen to a different tab. Okay. Just give me a second.
Guys, if you want to do a tagline video, I have a great website for you. So, I'll share that.
So, let's focus on this. Okay. Yes. Can you see this white screen? Python tutor.
## [14:00]
Yes.
Second. Okay.
Can you see this code I've written? Void C and all this stuff. Can everyone see this?
Yes. Cool.
Okay. So, let's see what will happen.
So, in this case, I've removed the function called C from here. So, I want to just make you visualize
how things will be working. Okay. Let's visualize what will be happening.
## [14:30]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
Okay. So, let's see what will happen.
Okay. So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [15:00]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [15:30]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [16:00]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [16:30]
So, let's see what will happen.
So, let's see what will happen.
## [17:00]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [17:30]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [18:00]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [18:30]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [19:00]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [19:30]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [20:00]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [20:30]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [21:00]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [21:30]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [22:00]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [22:30]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [23:00]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [23:30]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [24:00]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [24:30]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [25:00]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [25:30]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [26:00]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [26:30]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [27:00]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [27:30]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [28:00]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [28:30]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [29:00]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [29:30]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [30:00]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [30:30]
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
So, let's see what will happen.
## [31:00]
This A will get removed from the call stack.
A remove ho gaya.
Then you go back.
Jahan se ye A call hua ta.
You go back to this.
Point agi.
So, here haan per bhi A remove ho gaya.
At the same point.
Then, this B is also finished.
What will happen?
What will happen?
B will also get popped up from the stack.
So, ye B b yaan se remove ho jayega.
B b yaan se remove ho jayega.
Great.
We come back to this.
So, call gaya ta.
She called it.
Let's see haan per kuch or bhi ho ta na.
## [31:30]
It would have been executed right after this.
He jabe b complete ho gaya ta ta.
Right.
So, it gets completed.
So, it gets removed from the call stack.
Great.
We come back to main.
So, main be completed ho gaya.
So, it will also get removed from the call stack.
And our program is completed.
It is completed.
Did everyone got the idea that how this recursion call stack will be working?
This is not recursion.
This is just call stack.
It is call stack, right?
So, now coming to stack overflow.
That why it is known as stack overflow, right?
Can you see this call stack is keep on stacking function as we are calling them one by one.
Let's say main function call, right?
We start with the main function.
## [32:00]
So, I'll write it now actually.
So, we start from the main function, right?
Hame start main se kiya.
Let's say main was calling function f.
So, f call hua.
Agar f khud ko hi call gar raha.
So, stack pa fix if f hai jayega skipper, skipper fix f hai jayega.
Again f, again f, again f, again f, right?
So, after point of time, there will be no memory left.
So, that this function call can come here.
Or we can say this stack would have overflown.
This stack would have overflown.
That's why this condition, this infinite recursion is known as stack overflow.
## [32:30]
It is known as stack overflow.
Okay?
Does this make sense to everyone?
Simple name, but you should know that why it is called in such a way.
Why it is called stack overflow.
Okay?
We will learn about stack in much more depth in the upcoming classes.
But now the call stack concept is important.
That's how it does work.
Okay?
Alright.
So, let's do one more example.
Let's do one more example.
Let's say we have a main function.
And in the main, in the main, we call a function f.
Again.
Or let's call function a from here.
In function a, we print that we are in a right now.
## [33:00]
We are in a right now.
And we call function b.
And then again, we print we are in a.
After coming back.
This is an a function.
Let's write b function also.
So, b function is that it says print b.
And it stops it for example.
Okay.
Can anyone tell me what will be the output of this code?
What will be the output for this code?
What will be the output for this code?
A, B, right?
Yes.
What will happen?
First, in the call stack, we will have the main function.
So, main country here.
Here we go.
Okay.
Great.
From main, we call this a function.
This is a function.
This is a function.
There is a function.
Let's write b function also.
So, b function is that it says print b.
And it stops it for example.
## [33:30]
Okay.
Can anyone tell me what will be the output of this code?
What will be the output for this code?
What will be the output for this code?
A, B, right?
Yes.
What will happen?
First, in the call stack, we will have the main function.
Okay.
Great.
From main, we call this a function.
I'll write one more statement here.
Let's say, I print here, back in main.
Then I'll again call b function.
Let's make it a little complicated so that we are able to decide properly.
I'll write here, print, calling a, back in main.
Then I'll print here, calling b.
## [34:00]
We call b.
Then we'll again print back in main.
Let's see what will happen now.
This is like an interesting case that we should be aware of.
So, initially we are in the main function.
We are on this line.
We print calling a.
So, this calling a gets printed.
So, on the screen, we have this calling a right now.
Okay.
Then, execution goes to this line.
So, a function will be called now.
So, function call will be made to this a.
We reach here.
Now, this line.
This will wait until this part is completed.
Now, we print a from here.
So, this a gets printed.
Great.
Now, we call b from here.
So, here we call b.
## [34:30]
So, here we call b will be called here.
Right.
In the stack, we will have b.
Now, in the stack, we will have b.
In the stack, b, we print b.
Great.
Okay.
Now, this b is completed.
So, the call stack will be removed.
And we go back to the point where it was called.
So, we reach here.
Back again.
We reach at this point and execute the next time.
Again, we print a.
Again, we print a.
Great.
Now, this a is also completed.
So, we remove this from the call stack.
And go back from where it was called.
So, .
Now, we print back in main.
Back in main.
Let's write calling b here.
So, now we will call b.
## [35:00]
Calling b.
Okay.
Now, we call b function.
So, we directly go from here.
And this main will wait until this b is finished.
So, we call b here.
In b, we print b.
Completed.
We go back from where it was called.
Remove b from here.
So, we come back at this point.
We print back in main.
Okay.
And main is also completed now.
So, we remove this main also from the call stack.
Okay.
This is a little complete example.
But I hope this would have made sense to everyone.
## [35:30]
Yes.
Simple.
Great.
So, that's amazing.
That.
How we are able to understand the call stack.
That's good.
Okay.
Now, coming back to this recursion.
Coming back to recursion.
So, recursion was function calling itself.
With a smaller input till a stopping point.
Till a stopping point.
Okay.
Great.
Now, let's start with the first problem.
First problem is print decreasing.
So, what I will give you.
I will give you a number n.
And you have to print.
Numbers from.
If n is 5.
Print from 5 to 1.
If n is 6.
Print from 6 to 1.
If n is 7.
Print from 7 to 1.
But the condition is.
## [36:00]
You cannot use a loop.
You are not allowed to use a loop.
So, if you are not allowed to use a loop.
How will you solve this problem?
How we can solve this?
Yes.
Can we use recursion here?
Can we use recursion here?
Yes.
We have discussed the similar thing just now in sublime text.
We have discussed.
Here to print.
To print from n to 1.
What we can do?
That we have discussed that hello case.
That I can write a function f.
I can write a function f.
Maybe I will write it here.
I can write a function f.
That accepts a parameter.
## [36:30]
Int n.
So, you will say.
Instead of hello.
We can print directly n.
Just print n here.
Print n here.
Do n l.
Okay.
And now call f of n minus 1.
We print it n.
Now call f of n minus 1.
And stop when you reach 0.
So, we will say if n is 0.
You should return.
You should return from.
And let's pass maybe 5 in this case.
So, in actual code we will take input of n.
And then pass it.
But yeah.
This is just for demo.
So, let's see what happens here.
Okay.
Exhibition starts from here.
We call f of 5.
## [37:00]
Okay.
So, what do we check.
Is 5 same as 0?
No.
5 is not 0.
So, come down.
Do not return.
Come down.
You print this n.
N is 5 right now.
You print 5.
Now, you make a function call to f of 4.
So, this f of 5 will wait until f of 4 is completed.
So, you can see the call stack what is happening.
Well, main call was f of 5.
F of 4 call.
So, 4 again 0 nahi hai.
You come here.
You print 4.
You call f of 3.
So, yahan per call stack me 3 ki call lak jai ghi.
Here it.
3 is again not 0.
You print 3 here.
You call now f of 2.
Now, n is 2 here.
So, 2 is not 0.
You come down.
## [37:30]
You print 2.
Great.
You call f of 1.
Again, 1 is not 0.
So, you see out this 1.
Great.
You will call f of 0.
Now, 0 is equal to 0.
Perfect.
So, we eventually stop from here.
So, this 0 call is completed.
So, you go back.
Right.
Now, you are on f of 1 back.
f of 1 me, aapne already f of 0 call kar diya ta.
You execute all the lines.
This is also completed.
You return from here.
2 is also completed because aapne f of 1 call kar diya ta.
Again, it is completed.
Again, it is completed.
You go back.
3 has already called f of 2.
All lines have been executed.
You go back.
Return.
Return.
## [38:00]
Return.
Completed.
You go back.
It is also.
See, did everyone understand how cost tag is working?
And how it is returning one by one?
How it is returning one by one?
Yes.
Yes.
So, this was kind of an easy problem we have done just now.
Right?
Return also for this case.
So, printing from n to 1 is super simple.
Right?
Printing from n to 1 is super simple.
Guys, what if?
What if?
I flip the question.
I flip the question to that given an integer n.
Now, print from 1 to n without using anything.
Without using anything.
## [38:30]
So, people who have not done it before, I will give you two minutes.
Just think that how can you solve this with recursion.
And after two minutes, I will tell you the solution.
That is what we can do.
Okay?
So, people who already know that how can you solve this.
You can open assignments.
So, I will share the assignment link.
So, I will share with this everyone.
I am stopping the chat for a moment.
Okay?
Now, I am sharing the link.
This is the assignment link guys.
If you already know that how you can solve.
Print increasing.
You can submit your code on code forces.
Okay?
And if you don't know.
Give yourself two minutes.
Write it down on pen and paper.
And try to figure out how you can solve.
Print increasing.
You can submit your code on code forces.
Okay?
And if you don't know.
## [39:00]
If you don't know, give yourself two minutes, write it down on pen and paper and try to figure out here how we can print elements in increasing order.
## [39:30]
Thank you.
## [40:00]
Thank you.
## [40:30]
Okay.
So time is up.
If you have solved it, that's amazing.
If not, do not worry.
It is like a little hard problem to start to solve in the beginning.
Okay.
So we'll learn a framework.
We'll learn a framework that can help us solve any recursive problem, not just this one.
Okay.
So let's run a framework that is like super important going ahead.
Okay.
So your code is correct.
Your code is, uh, this code will print N21.
This code will print N21.
We have to print, uh, Oh, sorry.
This is correct.
This is it.
This is perfect.
That makes sense.
Okay.
Good.
Can you please repeat regarding these links?
Uh, which link you're talking about?
The assignment you're talking about assignments.
Uh, you can find this on discord as well.
## [41:00]
Discord may this announcement.
This will be available.
You can open from there as well.
Okay.
So let's learn a framework guys.
That will help us solve any recursive problem, no matter how hard it is.
Okay.
So let's learn that golden rules.
There are three golden rules to solve any recursive problem.
Okay.
Everyone can see the slides.
Yes.
Okay.
Okay.
Okay.
So there are three golden rules to solve any recursive problem is first is that define a clear
cut responsibility for the recursive function.
So before printing one to one, I'll again go back to print N21.
Okay.
And see what we have done here.
What we have done there.
Okay.
So first says define a clear cut responsibility for the recursive function.
## [41:30]
So before printing one to one, I'll again go back to print N21.
Okay.
And see what we have done here.
What we have done there.
Okay.
So first says define a clear cut responsibility for the recursive function.
So before printing one to one, I'll again go back to print N21.
Okay.
And see what we have done here.
Okay.
The responsibility for the recursive function.
Okay.
So guys we have to print N21.
That means you have to write a function F that receives a parameters N that receives
a value N and the responsibility, the responsibility of this function is to print.
When I give N, this function has to print N21.
## [42:00]
This function has to print N21.
So we have assigned a clear cut responsibility to this function that aapka kam ke ek N aega
and you have to print N21.
You have to print N21.
So first step is done.
First step is done.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
## [42:30]
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
## [43:00]
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
## [43:30]
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
## [44:00]
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
## [44:30]
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
## [45:00]
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
## [45:30]
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
## [46:00]
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
## [46:30]
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
## [47:00]
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
## [47:30]
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
## [48:00]
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we can go back to print N21.
And see what we have done here.
What we have done there.
Okay.
So first says define a clear get responsibility for the recursive function.
Okay.
So guys we have to print N21.
That means we have to write a function F.
That receives a parameter N.
That receives a value N.
And the responsibility.
The responsibility of this function is to print.
## [48:30]
When I give N.
This function has to print N21.
This function has to print N21.
So we have assigned a clear get responsibility to this function.
And you have to print N21.
You have to print N21.
So first step is done.
First step is done.
## [49:00]
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
## [49:30]
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
## [50:00]
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
## [50:30]
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
## [51:00]
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
## [51:30]
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
And then we have to print N21.
## [52:00]
And then we have to print N21.
And then we have to print N21.
What we can say.
We can print this N ourselves.
We can print this N ourselves.
And then this thing.
This entire thing.
Can be replaced with F of N minus 1.
Because that's how we can see here.
This whole thing is nothing but F of N minus 1.
F of N minus 1.
Correct.
This was the second step.
That break it down recursively.
And next part is the most important part.
That you will struggle for some time.
## [52:30]
But if you believe.
Trust.
Have a leap of faith.
That this function will work automatically for smaller inputs.
When we are trying to write this function.
Do not visualize.
The first part is that.
You just write the code.
Then you can write after that.
Because if you have to write the code.
Then what will you write in?
Correct.
Okay.
So first step.
You define a clear cut responsibility to this function.
That you print N.
You have to print from N21.
Next step is.
That break it down recursively into smaller inputs.
Can be N minus 1.
So I will make a call to either.
F of N minus 1.
F of N by 2.
Something smaller.
Here N is small.
## [53:00]
But eventually it is small.
Then it will end up.
That is our purpose.
That is our purpose.
That is the purpose.
Okay.
Great.
Guys.
Now we have written code to this part.
Here we have small.
And if related recursively.
This thing is nothing but same as.
F of N minus 1.
This is same as.
F of N minus 1.
This is great.
You can replace this entire thing.
Entire block.
With F of N minus 1.
That's it.
And we can write the code like this.
Here we have F of N.
We print N ourselves.
And then make this function call.
Make this function call.
And.
It is not part of our.
As we know.
If we do not add a stopping condition.
If we do not add a stopping condition.
## [53:30]
It is also known as base case.
So if we do not add a base case here.
This will keep it.
This will keep it.
If we do not add a stopping condition.
If we do not add a stopping condition.
It is also known as base case.
So if we do not add a base case here.
This will keep on calling it infinite times.
And eventually lead to.
Stack overclock.
So last step would be.
That you figure out the base case.
So how to figure out the base case.
You have to do.
Hidden trial.
Do a dry run.
So in this case.
It makes sense.
When you reach zero.
You have to stop.
When you reach zero.
You have to stop.
## [54:00]
When you reach zero.
You have to stop.
Everyone understood.
The same thing.
But let's see.
How this framework.
How this framework will help us.
Solve difficult problems as well.
Solve difficult problems as well.
Solve difficult problems as well.
Do not worry Neresh.
You will be able to understand step two.
I will repeat all steps again and again.
For every problem.
Eventually that will happen.
Do not worry.
Eventually that will be understood.
Okay.
Where is my screen.
Okay.
This is my screen.
Okay.
This is my screen.
Okay.
Now this next task.
Is to print f.
## [54:30]
Print from one to one.
Print from one to one.
Right.
Print one to one using recursion.
That means.
We have to write a function.
Because recursion what happens.
You call a function itself.
Right.
Function calling itself.
That means we have to define a function.
Okay.
Makes sense.
Then.
Let's say we write a function f.
Step one.
You define clear responsibility to this function.
So it will take one input N.
And the task.
Of this function.
Or the responsibility of this function.
Is to.
Print.
One to one.
That means.
Let's say if I give it.
N equal to five.
## [55:00]
This will print from one to five.
If I give it.
N equal to six.
It will print from one to six.
The task function.
Yes.
Great.
So next step is.
That break down this recursively.
Break it down recursively.
So I can say.
What will be f of N.
How this will work.
You print one first.
Then you print two.
Three.
Four.
And so on.
This is how this will work.
Right.
If I ask you.
What will be f of N minus one.
F of N minus one.
What will be f of N minus one.
That will be what.
Till this point.
Till this point.
Till this point.
Till N minus one.
Right.
## [55:30]
Now.
Guys.
Can you relate.
Can you replace.
Something from f of N.
And relate it to f of N minus one.
Can you guys spot.
F of N minus one.
Somewhere in f of N.
Yes.
I think this.
Red box.
Is same as f of N minus one.
It is same as f of N minus one.
Yes or no.
Does everyone agree with this.
That.
That.
Is same as f of N minus one.
Is same as f of N minus one.
It is same as f of N minus one.
Yes or no.
Does everyone agree with this.
That.
This part is same as f of N minus one.
So now.
How we can write f of N.
How we can write f of N.
So what do we say.
## [56:00]
So f of N.
What do we say.
So f of N.
So first.
You make a call to f of N minus one.
And it will print this entire thing.
F of N minus one.
Will print this entire thing for you.
I know.
It will work.
Step by step.
But now.
Just have a leap of faith.
Have trust.
Believe.
F of N minus one.
Will print this entire stuff.
Last step is to.
Print this N.
Print this N.
So I print this N manually.
I print this N manually.
Right.
This will be the code of this function.
And when do we stop.
When do we stop.
## [56:30]
Again by the same logic.
When you reach zero.
If you reach.
When you reach zero.
You will eventually return from it.
You will eventually return from it.
Are you guys getting a bit of idea.
That what we are trying to do is.
First.
Responsibility.
Next is.
To break it down recursively.
You will get good with this.
As we do more and more practice.
Important part is that.
You have to believe.
You have to believe.
You have to believe.
You have to believe.
You have to believe.
We will learn this in more depth.
In the next class.
But let's do a small dry run.
How this code will work.
Let's do a small dry run.
How this code will work.
And spending a lot of time.
We have strong fundamentals.
## [57:00]
So it is.
I think the same code.
I have just moved this line before.
I have just moved this line before.
Take that code.
So execution starts from here.
Main function.
We call f of 5.
Great.
So here we call f of 5.
Great.
So here we call f of 5.
So here we call f of 5.
So here we call f of 5.
So here we call f of 5.
So here we call f of 5.
So here we call f of 4.
So here we call f of 4.
So here we call f of 4.
So here we call f of 4.
So here we call f of 4.
So here we call f of 4.
So here we call f of 4.
Great.
If we call f of 4.
Nice.
Then 4 0 not here.
Then you call what?
f of 3 from here.
We call again 3 0 not here.
## [57:30]
You call f of 2 from here.
Again 2 0 not here.
You call f of 1 from here.
f of 1 finally calls f of 0.
Done.
And 0 is 0.
And 0 is 0.
So we return from here.
So this will go back to now this 1.
Okay.
Now 0 is completed.
Now we print.
Now we print this 1.
Now this 1 gets printed.
Amazing.
That's exactly what we want.
Want it right?
1 is also finished.
We go back to 2.
2 we call f of 1.
That means we have printed till 1.
Great.
Now we can finally print 2.
## [58:00]
We can finally print 2.
Great.
So 2 is complete.
Go back to 3.
3 called f of 2.
Print till 1.
Print till 2.
Amazing.
Now.
And go back to 4.
4 is printed all these 3 things.
Great.
You can finally print 4.
So we have called for f of 4.
What f of 4 has done for us.
It has printed all this stuff.
Great.
Now we can just print 5.
And return.
Print 5 and return from it.
Print 5 and return from it.
Okay.
Great.
Everyone understand this?
How did this work?
How this is working?
But the tricky part is.
## [58:30]
We have done a dry run here.
Right?
But dry run before reading the code is not possible.
Right?
You have to believe guys.
You have to believe.
That this function will automatically work.
Now.
Given a recursive code.
How do you read it?
How do you read it?
How do you read it?
How do you read it?
How do you read it?
So f of n.
I know.
Eventually, it will call n-1.
Then it will call n-1.
Then it will call n-2.
Then call n-3.
And so on.
And so on.
But you don't do it.
How do you read it?
How do you read it?
How do you read it?
How do you read it?
Imagine it like a single box.
We'll focus on that later on.
## [59:00]
Think from the bird eye.
How do you imagine this is?
Here f of n-1.
It's a task.
Imagine it like a single big box.
We'll focus on that later on.
Think from the bird eye.
What will happen?
What will happen?
What will happen?
The task is to print numbers from 1 to n-1.
So it will print.
We have to believe every thing.
Faith is very important in recursion.
And this will develop with time.
Trust develops with time only.
But believe me that it will work.
Small inputs function will work.
So this prints from 1 to n-1.
Great.
It is printed.
Now when we come back.
## [59:30]
We finally print n here.
And we solve our task.
How do we print from 1 to n-1.
So this code.
I'll just put it here as well.
This will do this entire job for us.
This whole box cover.
And at the end we print this.
That's how we write recursive functions.
That's how we write recursive functions.
Do not worry.
It's fine.
But with time.
You practice more.
You understand more.
This will get very easy.
Now the question is.
When we can do the same loop loop.
How many of you think like this?
## [60:00]
When we can do the same loop loop.
So what do we do?
Yes.
The point is.
But in future.
There will be some problems in which.
Writing the iterative or the code using loops.
Will become very difficult.
And writing recursive code.
Will be super easy.
So eventually we reach there.
We reach there.
That's why we are learning this.
It's a problem.
That is tower of Hanoi.
You can try this problem.
Before the next class.
If you try using solve.
If you try to solve with loops.
It is very very difficult.
But if you try using recursion for that.
It is super easy.
We will discuss it more.
When we reach there.
But abhi kele.
Idna sammalu.
Recursion is the backbone.
## [60:30]
Recursion is the backbone.
So I will.
Recursion is the backbone.
Of lot of concepts coming ahead.
Like if you want to understand trees properly.
Recursion is super important.
If you want to understand heaps.
Again.
Recursion is important.
Try again.
You need recursion.
Graphs.
Graphs.
Dp.
Right.
So everything coming ahead.
Will be dependent on recursion.
I missed backtracking also.
Because whatever topics you have seen.
Next phase.
Upcoming phase.
Recursion.
Like will be extensively at all places.
But.
If you keep on doing this daily.
If you keep regular.
If you are consistent.
If you keep yourself regular.
So you will eventually be able to understand this.
## [61:00]
Okay.
So.
all places. But if you keep on doing this daily, if you keep regular, if you are consistent,
if you keep yourself regular, so you will eventually be able to understand this. Okay. So, coming back.
So, we understood regression is super important. So, let's solve more problems on that. Let's
understand and solve more problems on that. Now guys, next problem says we have to print zigzag.
We have to print zigzag. We have to print this zigzag kind of pattern.
## [61:30]
So, let's say we get n as 5. So, first we print from 5 to 1, we print from 5 to 1 and then
we go back to this 5 from 1 to 5. If n is 4, we print from 4 to 1 and then print from 1 to 4.
Yes. So, this is our next problem. But if you think, if you look carefully,
can you see it is kind of a mixture of both the problems that this part is print decreasing.
This is print decreasing. And this part is print increasing.
## [62:00]
Yes. Can we break down into two different functions?
That first we print from 5 to 1 and then we print from 2 to 5.
Yes. We can do this. We can break down into two different functions.
But if I ask you, can you solve this with one single function? Can you solve this with one single
function call? We will call two functions first to print decreasing. We will say print decreasing
So, this will print all numbers from 5, this n to 1. Now, you say print increasing. Again n. This will
## [62:30]
print from 1 to n. Now, instead of printing from 1 to n, we have to print from 2 to n. So,
somehow we can remove this one. We can stop a bit early. So, in print increasing, we can stop,
let's say, at 1. So, in print increasing, we can make that simple change. We can do that.
Okay. But here, we are dependent upon two functions to print this zigzag pattern for us,
to print this zigzag pattern for us. So, the challenge is, the challenge is, can you solve this?
Can you solve this with one single function, one single recursive function? Not two functions.
## [63:00]
So, to solve it with one single recursive function. So, let's understand. Let's again go step by step.
So, we could write a function f that accepts, that takes input of this n. We receive one n here.
This function by task here. Responsibility by assumption. Let's say, if I give n,
the task is to print zigzag pattern. Print zigzag pattern is the task.
If I give n, it has to print n, n minus 1, n minus 2, n minus 3, and so on.
## [63:30]
Till one. And then, one, you print 2, 3, and go till this n.
Anyway, you will have n minus 1, n minus 2, and so on.
I know this, just for clarity. Okay. Right?
So, this will be the responsibility of this function.
You have to print zigzag pattern. Okay? Now, if I ask you, what will be f of n minus 1, what will be f of n minus 1?
## [64:00]
So, in f of n minus 1, you start from n minus 1. You print n minus 2. You go till 1. And from 1 again,
you start increasing 2, 3, till n minus 1. Yes.
But this will be f of n minus 1. Correct? Now, can you find, can you find this f of n minus 1 somewhere in f of n?
Yes. If you look at this part, guys, what is this part? This part is exactly same as f of n minus 1. Yes.
## [64:30]
That means, I can replace this box with f of n minus 1.
With f of n minus 1. And I can write code something like this.
Okay? F of n. Okay.
Then, what do you do? First step is that you print n. You print n from here.
You print n here. Then, what is your red box?
This can be replaced with f of n minus 1. Because it will be the same.
It will be the same. Right? So, you write here, f of n minus 1.
Okay? So, this function will be the same. When we come back, next step is to print this n.
## [65:00]
Print this n at the last. That's it, guys.
This is how simple it was.
This is how simple it is.
It will be the same steps.
First, what do you do?
Next is, you break down recursively.
Okay, f of n is here.
So, it will be f of n minus 1.
You write this, then you relate them.
Okay, it will be exactly full of f of n minus 1.
## [65:30]
So, you can replace this box with one function called that is f of n minus 1.
And, whatever that happens, you call it, call it, call it.
So, let it happen. Do not worry about that.
Just, you can see on a high level, okay, here we can replace it with f of n minus 1.
And, eventually, once that is over, you print this n, you print this n, okay?
Yes, the last step here is that, if you see here, we have not put a stopping condition.
We have not added a stopping condition till now.
So, this will be kind of an infinite recursion, which eventually leads to star overflow.
So, we have to stop this recursion somewhere.
So, looking at the previous problems, is it safe that we stop at 0?
## [66:00]
That we stop at 0? Is it safe?
Is it safe that we stop at 0? What do you think, guys?
Yes, in this case, what will happen?
What will happen in this case?
One will be printed twice.
Okay, let's see here what will happen.
So, our code was that, call f first print n.
So, we print n here.
Then, we call f of n minus 1.
## [66:30]
And, this call will do this entire job for us.
It will do this entire job for us and then we just print n.
And, let's say I stop at maybe 0 and then I return.
I return.
Okay, cool.
Let's test this for f of 3 maybe, small value.
So, I'm going to the right to the end.
Guys, the output we have got is what?
3, 2, 1.
1, 2, 3.
So, 1 is being printed twice.
## [67:00]
1 is being printed twice.
Asa why is it?
Let's check for f of 1 itself.
1, 2, 3.
Why 1 got printed twice.
So, 1 call, 1 is not 0.
You print 1, okay.
Then, you call f of 0.
So, we call here.
Here, f of 0.
0 is 0.
So, you return from here.
You come back.
0 is over.
You go back to f of 1.
This is over.
You print 1 again.
Yes, you do get the problem.
Agar am 0 per stop kareenge, then 1 will be printed twice.
## [67:30]
But, in the question, we have to print it only once.
Let's say 1 kari answer is just 1, not 1, 1.
So, how do you fix this?
How do you fix this?
Yes, we should stop at 1 itself.
You should stop at 1 itself.
So, if we stop at 1 itself.
So, let's check for 3.
Now, is this code correct?
If we stop at 1 itself, is this code correct?
What do you think?
Ab kya ho ga?
Let's say, when f of 1 agar call kia hota, so 1 to 1 hota.
It will get returned.
So, I think in case of when n is 1, first you print 1 and then you return.
## [68:00]
Then you return your entry.
Then you return your entry.
This will solve the problem for us.
Then you have to print 1 only once and you stop.
And you stop.
Now, this code is perfect.
Now, this code is perfect.
Any doubts at this point?
Any doubts at this point?
No doubts, okay?
All clear?
## [68:30]
But I got a nice lightweight.
How to handle negative numbers?
So, if you open the assignment.
So, you can see here in the assignment.
Sorry, I'll open the assignment once.
Let's give me a second.
So, it is a print zigzag.
Okay.
So, in the assignment, if you see here, the given value of n is positive only, right?
It starts from 1 till 10 to power 4.
So, you will never get a negative number.
So, you will never make a call to this recursive function.
You will never make a call to this recursive function.
So, there is no problem.
## [69:00]
So, constraints are already fine.
But let's say, if there were a negative numbers also.
So, does it make sense to print anything negative times?
No, right?
I'll say print this sequence minus 2 times.
Does it make any sense?
You can have a check here itself in the beginning.
That if input then you don't do anything.
You simply return from here.
You return from here, right?
Otherwise, you make a function call to n.
Here you take inputs.
Like usual to int, n, c and n, right?
They will know the language you're using.
You can use Java, Python, anything.
But I think this will make sense.
## [69:30]
Okay.
So, don't worry about negatives.
Is there any patterns in recursion?
Yes, there are some patterns that we're discussing.
Yes, everything is faith.
Everything is faith.
You should just try it yourself.
So, you're saying cout n.
In this example, if I write return after this.
So, guys, tell me.
If I return after this.
At the last line.
Will this change anything for us?
Because of this?
Like in normal functions.
At the last lines.
## [70:00]
If the function is void.
If I just add, let's say, here on the return.
I just write a return line.
Will anything change here?
No, right?
Return to white default.
Nothing will change.
No behavior will change.
Let's say, when you return early.
You return early from here.
Now, when you hit at this line.
You return directly.
Then it will make a difference.
But, again, return of last name.
That will not make any difference.
Okay.
Make one print statement above condition.
And in condition, just return.
That is also fine.
That is also fine.
That is also fine.
## [70:30]
Great.
So, let's move to the next problem guys.
Let's solve the next one.
Trust me.
If you keep the faith.
If you keep that belief.
Things will become super simple.
Okay.
So, let's solve the next problem guys.
Next problem is.
Next problem is.
So, given a number n.
Given a number n.
Task is to print this number in reverse.
Print this number in reverse.
So, if I ask you.
Can you solve this problem with loops?
Can you use loops to solve this problem?
## [71:00]
How we can print number in reverse.
I think first or second class.
Yes.
Can you tell me the logic of this part?
Yes.
Using mod.
Yes.
Using mod.
Correct.
Perfect.
Because here.
Right.
Mod with which number?
Mod 10.
Yes.
It has been with mod 10.
Mod 10.
Okay.
Now, with loops we can easily solve this problem.
Now, let's try to solve this problem.
Using recursion.
Without any loops.
Okay.
Now, let's say I have this number.
Number is 1, 2, 3, 4, 9.
## [71:30]
This is the number given to us.
Yes.
So, I have to print this number in reverse.
Print this number in reverse.
Okay.
Now, at the first place.
Which digit will get printed?
First place.
Let's say this is n.
So, first part time.
What do we print?
Should we print this 9?
How we can extract this 9 from this number?
How we can extract 9 from this number?
We can do n mod 10.
We can do n mod 10.
Yes.
So, can I say.
Okay.
We have to print this 9.
So, we have to print this 9.
## [72:00]
And now, the remaining part is to print this thing in reverse.
Let's say we printed this 9 ourselves.
Next step.
Remaining part is to print this part in reverse.
This part in reverse.
Yes.
So, if you think about this.
Let's say f of n.
I'll zoom it a little bit.
Okay.
Let's say we add a number n.
So, we know the first step would be to print n mod 10.
## [72:30]
That you have to print n mod 10.
So, you do C out or you use print n mod 10.
So, what this will do?
What this will do?
This will print this 9 for us.
This will print this 9 for us.
Correct.
Now, what is the same task?
We were trying to print this number in reverse.
Now, because we have already printed this 9.
We have already printed this 9.
Now, we have to print this blue part in reverse.
This blue part in reverse.
What is this blue part?
So, we have 1, 2, 3, 4, 9.
## [73:00]
So, we know.
See here red part.
This 1, 2, 3, 4.
So, this 9 we have already printed ourselves.
What is this red part?
What is this red part guys?
This is n divided by 10.
So, I can simply call my function again.
That you reverse n divided by 10.
You reverse this number and print it.
You reverse and print it.
That's it.
That's it.
I will again go step by step.
So, see what is happening.
So, we have to write a function f guys.
Which is responsibility what is this?
Print n in reverse.
Okay.
Now, we have to print n in reverse fashion.
## [73:30]
You print n mod 10.
You can print this yourself.
You can print this yourself.
Now, the remaining part is n divided by 10.
Again, you have to print this part in reverse.
You call the same function but for a smaller input.
And you have to trust, believe that this will work automatically for smaller inputs.
It will work automatically for smaller inputs.
All inputs can be n minus 1, n minus 2.
It can be anything.
Something smaller than n.
It can be n by 10.
Okay.
And so on.
These all are smaller inputs.
These all are smaller inputs.
## [74:00]
Okay.
Did everyone understand this part?
And we made a call to the remaining part.
And you have to print it.
Yes.
Now, the next step is guys, the base condition.
When do we stop the recursion?
When do we stop the recursion?
When do we stop the recursion?
When do we stop the recursion?
Yes.
At 0.
Like if you remember in loops.
If you remember in loops.
Loop mayam kya kare tye tye?
Ki while n is not 0.
You print n mod 10.
## [74:30]
And you do n divide equal to 10.
Ki loop mayam ehi kare tye?
Yes.
Similarly, can we convert this to recursion?
Ki yaar print kara do.
Yeh ki yaam ni call her diya.
And when n become 0, you return.
N become 0, you return.
When n becomes 0, you return.
Let's do a small triangle for this as well.
Ki kya se tye work kare hongi?
Let's say we have a small number 1, 2, 3.
Okay.
So, first we have f of 1, 2, 3.
Or I will maybe do this there.
On here.
So, we say.
## [75:00]
See out n mod 10.
Print large digit.
Then you say achcha.
Now print reverse the remaining part.
N by 10.
When do you stop?
When n is 0.
Let's test for maybe.
1, 2, 3, 5, 1, 2, 3, 4, and 1.
Let's see.
Okay.
So, we call this function.
First step is.
It is not 0.
So, you come here.
You print n mod 10.
## [75:30]
That is 9.
9 will come here.
Okay.
Now, you will call the same function for 1, 2, 3, 4.
You call the function now for 1, 2, 3.
1, 2, 3.
You print this 3 here.
And then call f of 12.
You print 2 and call f of 1.
f of 1.
You print this 1.
Number has been printed.
Entire thing has been printed.
Great.
Now, n has become 0.
Now, do we need to make recursive calls?
Do we need to make more recursive calls?
## [76:00]
No.
I think we can stop here.
We can stop here.
And we return.
And everything now will keep going back.
Keep going back.
Because the task is done.
Task is done.
Is this clear to everyone?
That how this function call is working?
How is it working?
For base case, can we do if n less than 10?
If n less than 10, print n itself.
That is also fine.
## [76:30]
Yes, I think Tarun has also said the code, right?
Yes, in this code, everything is fine.
But there is one small problem.
There is one small problem.
What is that?
Can you tell me if I give input as 0 itself?
If I give input as 0 itself.
We make a call to this function f of 0.
And 0 is 0.
So we return.
So that means,
Jab hamar input 0 tha.
In that case, nothing got printed.
In that case, nothing got printed.
But the expected output for 0 should be 0 only.
If input was 0.
## [77:00]
So how do we handle this case?
How do we handle this case?
Yes.
So I think here, Tarun has shared the correct code.
Tarun, you have to use long, long.
You have to use long in your language.
So you can make changes here.
You can make some changes here.
But we know that this code is a break for zero.
So better do not make any changes in this recursive code.
Add a check in this main function.
What check you will add here?
What check you will add here?
We know that it is right.
That is great.
Now in the main function,
you take input of n.
You take input of n.
## [77:30]
Okay.
You can have a check straight away.
That if this n is 0.
You print 0 itself.
No need to make any call.
Otherwise, if it is not 0.
Then we have to reverse it one by one.
Then you can call f of 0.
It is the best way to handle this.
That you handle this separately.
That you handle this separately.
Because in life,
you will be giving,
you will be given these kind of edge cases.
That's how you handle them.
That main mescopic add kar do.
And then,
Bakish you do go normally tell n is this separately already.
Okay.
Is this fine with everyone?
Is this fine with everyone?
## [78:00]
Yes.
Trier.
Great.
Okay.
But still now,
we have solved some printing problems.
We have discussed here,
how we can print from one to n.
Print from first n to one.
Then how we can print from one to n.
Then we have done zigzag also.
Print zigzag.
Then we have done.
Print number in reverse.
Number in reverse.
Okay.
So we have solved some printing problem using recursive.
Because idea is same.
Idea is same.
## [78:30]
The idea is that you relate.
Let's say f of n.
With something smaller here.
Some smaller input here.
So that it becomes smaller and eventually it converges to zero.
Or somewhere it stops.
Okay.
You make to break down this.
The first step was to give responsibility.
That is the easiest part.
That is the given responsibility.
That is the easiest part.
Okay.
Then you see,
Okay.
Then you see,
Okay, n ka kya answer,
Ata hai.
Iska kya answer,
Ata hai.
You relate them.
You relate them.
Sometimes it will make sense.
Here is go up.
For example,
n minus one go.
Sometimes n by ten go.
These things can change depending on the problem and the requirement.
## [79:00]
You relate them.
Next step is,
You have a blind faith.
That this call will work.
Agar yeh work kar jayegi.
Then things are super easy.
Then the code is simple.
Just believe yeh work karega.
Right.
Now, let's move to the next section.
Next section is,
Now we don't have to print.
We have to find a clear cut answer.
We have to find one answer.
For example,
Let's start with the problem factorial.
## [79:30]
Is everyone aware what is factorial?
Is everyone aware what is factorial?
Yes.
So,
Let's say if we have.
So, I will print it here.
What is n factorial?
How it is defined?
So, n factorial is that you start from n.
You say into n minus one.
Into n minus two.
Into n minus three.
Till one.
This is how n factorial is defined.
## [80:00]
You must have learned this.
If you have done class.
If you have done math.
In class n factorial.
In p and c.
This is n factorial.
Right.
And we know.
There is an exception to this formula.
That zero factorial is one.
Zero factorial is one.
See yeh.
This is how.
Factorial is defined.
Correct.
Now guys.
If I ask you.
To solve this problem.
In the input.
And you have to find.
Its factorial.
So, 5.
We have to find.
5 into 4.
Into 3.
Into 2 into 1.
Now everyone can use loops.
To solve this problem.
Everyone can use loops.
## [80:30]
To solve this problem.
Yes.
But if I challenge you.
You cannot use loops.
You must solve it with recursion.
So, how you can solve that?
How you can solve that?
Okay.
How you can solve that?
Okay.
Can we discuss that?
How we can solve that?
Okay.
Let's discuss this.
Again guys.
Those 3 golden rules.
So, first step is.
That you define responsibility.
That task is what does function.
So, this function.
Will take one input n.
And will return us.
Will give us.
N factorial.
Yes or no.
This task is the task.
You have to get n.
And it will give us.
N factorial value.
## [81:00]
Whichever.
Return type.
Now this function.
Will return one integer.
It will not print anything.
It will just return it.
It will just return it.
It will just return it.
And it will give us.
N factorial.
So, return type will be int.
Next is.
That we have to break.
This down recursively.
Define itself.
Define f of n.
In its own term.
So, let's say we have f of n.
What is f of n?
f of n is.
This thing.
n into n minus 1.
Into n minus 2.
## [81:30]
into n minus 3.
And so on.
Till one.
This is f of n.
If I ask you.
About f of n minus 1.
f of n minus 1 would be what?
We start from n minus 1.
And goes up till one.
And we go up till one.
Can you find f of n minus 1.
Somewhere in f of n?
Yes.
Can you say this entire red part.
Is nothing but f of n minus 1.
So, can I write.
Can I write this thing as.
Here it is nothing but.
n into f of n minus.
## [82:00]
Is everyone clear with this breakdown?
How do we know f of n value?
We know f of n value here.
We know f of n value here.
Let's see f of n minus 1.
Let's see f of n minus 1.
What will happen if we compare.
If we compare.
This part will be the same.
Like f of n minus 1.
Yes.
So, can replace this red part.
With just f of n minus 1.
Simple basic math.
Yes or no?
Yes.
Great.
So, if we break down earlier.
Our 99% of our work is already done.
Okay.
Now, last step.
What we will say is.
We have to write a function int f.
## [82:30]
N is our task.
This task is f of n returns n factorial.
Now, we know to find n factorial.
If somehow, I get the value of f of n minus 1.
By recursion.
If I get this value from any way.
Anywhere.
I can find the answer for f of n as well.
Just multiply n with that.
And that will be our answer.
So, what I can say.
## [83:00]
I'll say recursion.
I'll say small answer.
That recursion.
Please give me.
The value of f of n minus 1.
And this line per.
You have to write faith.
This will work for you.
This will work.
Now, if you have your small answer with you.
If you have this value with you.
How do you find the final answer?
You just multiply.
You will say your answer will be.
N into this small answer.
Yes.
And you eventually return answer from.
You eventually return answer from.
Now, the last step is to figure out the base case.
## [83:30]
So, guys, what do you think?
It makes sense that we stop at 0, 1.
Any numbers.
So, can we say.
When input is 0.
When input is 0.
When input is 0.
Return 1 in that case.
Return 1 in that case.
If input is 0.
Right.
So, we just add the base case as well.
If n is 0.
If n is 0.
Return 1.
Return 1.
Return 1 from.
Now, if you stop at n equal to 1.
## [84:00]
So, if you stop at 1 also.
So, if you stop at 1 also.
That problem can be.
Now, we can stop at 1 also.
So, if you stop at 1 also.
So, if you stop at 1 also.
That problem can be.
That problem can be.
Here, the input input can be 0 as well.
So, if you stop at n equal to 1.
If you stop at n equal to 1.
So, in 0, what will it be?
You come here.
0.
Okay, 0.
1 is not here.
Call to 0 minus 1.
So, here is a negative call.
## [84:30]
And that will keep on calling itself again and again.
If you start at 0.
When it calls minus 2.
Then minus 3.
It will never stop.
Okay.
So, best is.
That you write stop at 0 only.
Then return 1.
Then return 1.
Okay.
Now, let's see.
How leap of faith is working.
How leap of faith is working.
Let's deep dive into this.
We believe that it's going to happen.
But, it will always work.
So, to prove this.
Start with the smallest input.
What is our code?
## [85:00]
F of 0.
Yes or no.
What is our code?
Work for F of 0.
I think we need to do that.
We need to do that.
We need to do that.
So, F of 0.
Is 0 will work?
Every one agrees?
Is 0 work?
Yes.
If I ask you guys.
Will F of 1 work?
Will F of 1 give you the correct answer?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 1 work or not?
Will F of 1 will become 2?
And I think this also works.
Yes.
I think this also works.
## [85:30]
Yes.
I think this also works.
Yes.
I think 2 will work.
So, F of 3 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Yes.
Now, let's verify.
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
## [86:00]
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
## [86:30]
Will F of 3 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
## [87:00]
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
## [87:30]
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
## [88:00]
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
Will F of 2 work or not?
## [88:30]
So if n is 0, if n is 0, in that case, what should be our answer?
If n is 0, what should be our answer in that case?
Return what?
Correct, correct, we return 0 from here.
We return 0 from here.
Or you can stop at 1 also, you can stop at 1 also.
If n was just 1, you can return 1 from here.
That is also fine, that is also fine.
Does this make sense to everyone?
Again, why work this work?
## [89:00]
Just a simple try run.
Just start the smallest input.
If n is 1 work or not?
Yes.
Check for 2.
2 what is going on here?
2, 1 is not here.
We made a call to 1.
1 work or not?
Yes, 1 work or not.
We come back.
So 1 + 2, 3 is also working.
3 is also working.
3 is working.
If n is 2 work or not?
If n is 2 work or not?
We are just adding n to that.
And so on.
This will work for every input possible.
Is everyone fine with this?
Is everyone fine with this?
## [89:30]
Yes.
Great.
Next one is that we are given two numbers.
X and n.
Now this one is little tricky.
Let us solve this.
So, we are given one x and we are given one n.
We have to find x raised to power n.
Okay.
So, how do we define this mathematically?
What is x raised to power n?
I have x here.
I have n here.
How do we define x raised to power n?
It is nothing but x multiplied with x n number of times.
So, x into x into x.
## [90:00]
I will add a dot so that it is here.
or maybe I'll use some other.
## [90:30]
Thank you.
## [91:00]
Thank you.
## [91:30]
Thank you.
## [92:00]
Thank you.
## [92:30]
Thank you.
Yes.
Great.
Next one is that we are given two numbers.
X and n.
Now this one is little tricky.
Let's solve this.
So we are given one x and we are given one n.
We have to find x raised to power n.
Okay.
So how do we define this mathematically?
What is x raised to power n?
I have x here.
I have n here.
How do we define x raised to power n?
It is nothing but x multiplied with x n number of times.
## [93:00]
So x into x into x, a little bit dot.
So that is here.
Maybe I'll use some other.
Or maybe I'll use some other.
Maybe I'll use some other.
Or maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
## [93:30]
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
## [94:00]
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
Maybe I'll use some other numbers.
## [94:30]
1 + 2 = 3. So, if this is the same thing. So, if this is the same thing, we are just adding n to that and so on. This will work for every input possible.
Is everyone fine with this? Is everyone fine with this? Yes. Great. So, this is the same thing. Next one is that we are given two numbers x and n. Now, this one is tricky. Let's solve this.
So, we are given one x and we are given one n. We have to find x raise to power n. Okay. So, how do we define this mathematically? What is x raise to power n? I have x here, I have n here.
## [95:00]
How do we define x raise to power n? It is nothing but x multiplied with x n number of times. So, x into x into x and that will be dot. So, that is here.
Or maybe I will use some other variable for more clarity. Let's say we want to find a raise to power b. Okay. So, if I expand this, it is nothing but a is getting multiplied with itself.
## [95:30]
How many times? A is getting multiplied with itself. How many times? Yes, it is b times. So, this time, we have to write a recursive function which will take two inputs. One is a, one is b.
And task would be to find a raise to power b. Okay. Now, can we make either this a or b smaller? Can we break this down recursively? Think about this. So, we are trying to find a raise to power b, right?
## [96:00]
So, we are trying to find a raise to power b, right? Yes, if I ask you, if I ask you that what will be a raise to power b minus one?
It is same thing but return how many times? b minus one times? b minus one times? Yes? So, can I say this? In the starting part, there will be a return b minus one times and at last there will be one more a remaining alone.
This is same as a raise to power b minus one, equal to a raise to power b minus one and into a.
## [96:30]
Is everyone clear with this maths? Is everyone clear with this maths?
Simple basic school level maths? Yes? Great.
Now, we have broken this down recursively. So, if a raise to power b is f of a, b.
Now, we are dependent upon what? What is this thing? What is this thing, guys?
## [97:00]
This thing is f of a same, but b, a, b minus one.
So, this will be our small answer in this case. So, we will say, what we will say?
We will say, small answer would be what? f of a, b minus one.
So, once, once you have this answer with you, you just have to multiply a with it. Just multiply a with it.
So, our answer would be a into this small answer and then you return this answer.
## [97:30]
Then you return this answer from here. That's it. All work is done. Last step is the base case.
Guys, when do we stop? When do we stop here? So, you can see, a always remains the same.
A always remains the same. A always remains the same. Only b is changing one at a time.
So, well, b tha, then b minus one, then b minus two, eventually it becomes zero.
So, when b becomes zero, when b becomes zero, what we should return?
Guys, what is any number raise to power zero? What is this?
What is the value here? Yes, it is one. It is one. Perfect.
So, return one from here. Return one in this case.
## [98:00]
That's it.
Say your idea?
That how this logic works.
Thank you.
## [98:30]
Thank you.
## [99:00]
Thank you.
## [99:30]
Thank you.
## [100:00]
Thank you.
What is this thing?
All work is done.
Last step is the base case.
When do we stop?
When do we stop here?
So you can see A always remains the same.
A always remains the same.
Only B is changing one at a time.
So B is A, then B minus 1, then B minus 2.
Eventually it becomes 0.
So when B becomes 0, when B becomes 0, what we should return?
## [100:30]
Guys, what is any number raised to the power 0?
What is this?
What is this value?
Yes, it is 1.
It is 1.
Perfect.
So return 1 from it.
Return 1 in this case.
That's it.
That's it.
That's how this logic is working.
Again, to verify this, you can do the same thing.
Check it out.
So if A is 0, then B is 0, then B is 1.
Let's say A is 2.
Let's say A is 2.
Let's say A is 2.
Let's say we want to find 2 raised to power 3.
Let's check.
2 raised to power 0 work?
Yes, 1 work.
2 raised to power 1 work?
Let's verify.
## [101:00]
So here A is 2, B is 1.
B is 1, not 0.
Come here.
Find 2 raised to power 0.
So this is 1.
So this is 1.
So this is 1.
So this is 1.
So this is 1.
So this is 1.
So this is 1.
So this is 1.
So this is 1.
So this is 1.
So this is 1.
2 raised to power 2 work.
work. We come here. Small answer will be 2 raised to power 1. So, if it works, just multiply 2 and it will work. Similarly, everyone will work from it. Everyone will work from it. Does this look fine to everyone? Is this clear to everyone? Yes. Awesome. Now guys, last two. Last two problems. Guys, now we have sum of digits. Now we have sum of digits.
## [101:30]
So, given a number, find the sum of it. Let's say we have 1, 2, 3, 4. You need to find 1 plus 2 plus 3 plus 4. This will be 10. Correct. So, what we have discussed. So, we write a function f that receives one input n. The task of this function is to find sum of digits
## [102:00]
of input, whatever input we get to it.
So, to find sum of a digit. So, can I just do a plus 4 here? I can write the same thing as 4 plus 3 plus 2 plus 1 as well.
I can add this for myself. Here, I will say, okay.
Abhi, I can say answer is 4. I can say 4. I can say 4. I can say 4. I can say 4. I can say 4. I can say 4. I can say 4. I can say 4. This n by 10. This thing we can get from recursion. We will say small answer will be
## [102:30]
sum of digits of n by 10.
We will say, this answer layao.
So, this answer will layao. That is 1 plus 2 plus 3.
If we have this answer, then we just start to add what? Our answer would be this small answer plus n mod 10.
That we add this 9 at the, this 4 ourselves and then return the answer.
Correct.
So, if you have to find sum of digits of this input, what we said, here,
just add the last digit to this, you will get your answer.
## [103:00]
You will get your answer.
And when do we stop? Yes, we stop at 0.
We stop at 0.
When the number is completed and we return 0 from.
We return 0 from.
Okay, guys.
Does it look easy now?
Say hi.
If you have a breakdown, then life will become very easy.
Yes.
Very easy. Awesome.
That is the last problem now.
Last one is Fibonacci.
Last one is Fibonacci.
## [103:30]
Okay.
So, have you guys heard of Fibonacci before?
Has anyone heard of Fibonacci series before?
Yes.
So, how it is defined?
How it is defined?
Very easy.
It is.
What is Fibonacci?
Let's see.
What is Fibonacci?
Okay.
So, Fibonacci is defined as.
So, first two terms are given to us.
So, first term is 0.
Next term is 1.
Then to find the next term,
it will be sum of previous two terms.
So, this will be 1 itself.
Next term will be sum of these two.
That is 2.
Next term would be sum of these two.
## [104:00]
That is 3.
Next term would be sum of these two.
That is 5.
Next term would be sum of these two.
That is 8.
And so on.
And so on.
Okay.
So, given a value of N.
We have to find N is Fibonacci term.
So, let's see if I give you input as maybe 0.
Then you will say 0th term is 0.
First term is 1.
Okay.
Second term is 1.
Third term is 2.
Fourth term is 3.
And so on.
So, I will give you that what term do I want?
What term do we want?
Okay.
I think loops have all easy to solve.
I am maintaining two variables.
Yeah.
It is called A, it is called B.
And you can just loop over this part.
But our goal is to learn recursion today.
## [104:30]
Okay.
If you are not sure how we can do with this loops,
we will try to solve it.
But task will be to solve with recursion right now.
Okay.
Now, first step is to define a function.
So, we will write a function F.
That takes input N.
And it is a task.
Task is to find Nth Fibonacci term.
Now, next step is to break this down recursively.
Good part is, it is already given to us.
To find F of N, you need to find F of N minus 1 and F of N minus 2.
Once you have these two values, just add them and return.
## [105:00]
And return.
So, we can say.
Our small answer 1.
What's wrong with this?
That our small answer 1 would be F of N minus 1.
Again, we have to keep a leap of faith.
Then, this is a small answer 1.
Then, small answer 2.
Again, we have a leap of faith that we have to get.
If we have to get this one, then our answer would be what?
The sum of these two values.
That's it.
That's it.
It's easy.
Now, when do we stop the recursion?
When do we stop?
## [105:30]
So, now, let's say if I just stop at maybe 1.
If I just stop at 1.
If N is 1.
Then, in that case, return 1.
But, there can be a small problem.
There can be a small problem.
Okay, it is possible.
Now, I will check.
So, N can be from 1.
So, 1 here is a big work.
Because base case.
Okay.
Now, 2 will say.
2, 1 will come here.
You will make a call 2.
2 minus 1.
Okay.
Again, here is F of 1 call.
So, that is F of 0.
## [106:00]
This is the most crucial part.
Now, 0 and 1 will come here.
Yes.
0 will call minus 1.
It will call minus 2.
So, we will again enter into infinite recursion.
Infinite recursion.
Right?
Because of this thing.
So, when you are making calls to F of N minus 1, F of N minus 2.
You must write both the base cases.
You must write both the base cases.
That's right.
Look.
N1 is 0.
N2 is 1.
N2 is 1.
So, we have to expand.
So, we have to expand.
So, it's important that we write both base cases.
## [106:30]
Otherwise, this will again lead to infinite recursion.
Because, if we have 2 cases, we have to expand.
Because, if we have 2 cases, we have to expand.
So, if we have 2 cases, we have to expand.
So, if we have 2 cases, we have to expand.
So, if we have 2 cases, we have to expand.
So, if we have 2 cases, we have to expand.
So, if we have to expand.
So, if we have to expand.
So, if we have to expand.
So, if we have to expand.
So, if we have to expand.
So, if we have to expand.
It will call F of 0.
F of 0, it will keep on decreasing again and again.
So, this is true.
So, we have to expand.
How do we have to expand?
We have to expand the question.
We have to expand two base cases.
1, 1 and 2.
We have to expand both of them.
## [107:00]
We have to expand.
If, this N is 2, return 1.
Now, we have to expand 2 code.
So, we have to expand the base case.
Let's check for 3.
Now, what are the 3 cases, what are the 2 cases?
Call at 1.
This is the 2 cases.
Call at 2.
This is the 2 cases.
If both are working fine.
This will also work fine.
So, 3 will depend upon last 2.
5 will depend upon last 2.
And so on.
Is this clear to everyone?
That how have we solved this Fibonacci?
## [107:30]
Yes, correct.
So, if we are calling it say N minus 1, N minus 2.
So, we will need 2 base cases.
Think upon this.
So, if we need at least 2 starting terms.
So, we need at least 2 starting terms.
Try to solve Tribonacci as well.
What is Tribonacci?
Tribonacci is F of N equal to F of N minus 1 plus F of N minus 2 plus F of N minus 3.
Last 3 term for some sake.
Again, again, you have to know 3 terms.
So, the 3 terms will come in the base case.
## [108:00]
And to find the current term, you just add one more.
So, small answer 3 will be F of N minus 3 and you do addition of that and then return.
So, that will also work fine.
Does this make sense to everyone?
3 base condition, correct.
This is not DP, but recursion is the foundation of DP.
If you want to understand DP in depth properly, that you want to solve hardness of the hardness of the hardness of DP, you must be good with recursion.
So, trust me here, invest as much as you can on recursion.
## [108:30]
Because it will help you a lot in almost every topic that we learn from now.
So, don't take this lightly.
This can be difficult.
But eventually, if you keep on practicing, keep on discovering, this will become easy.
Yes, correct.
Yes, we will accept this code.
No problem.
Yes, recursion is adding TC, since it is doing duplicate checks.
Yes, correct.
Abhi, we have not discussed recursive functions ki.
How do we find the time complexity?
For some time, I will avoid that.
We will discuss at the right time.
But abhi, do not worry about that.
Let's just focus on ki, how do we write recursive codes?
## [109:00]
So, as you remember, we start kiya da na.
We didn't worry too much about the TC here.
We eventually learned it here at the right time, and then used it at the right time.
So, when we are learning recursion, do not worry, yaar ki, is ki TC kya hoi.
It will become important, let's say, when we reach DP part, or graphs part.
Tab, sarayi bonnet gola part.
Usse pahle, the series phase naiya spot.
But yes, we will learn that.
Do not worry about that.
I am seeking eventually, at the right time.
Yes, valda.
That is the goal, right?
That should be able to solve hard problems of DP.
It can only happen if you keep on practicing consistently.
## [109:30]
2D DP is a nightmare.
So, Rohit, I will tell you one thing, okay?
So, my mentor told me this.
That whoever is teaching you DP, like 1D, 2D, they are not teaching DP properly.
So, I will show you one of my codes.
So, you can imagine 1D DP.
You can imagine 2D DP.
Has anyone heard of 7D DP?
There are 7 dimensions.
So, there are 7 dimensions.
Have you ever heard of this?
No, right?
5D, 3D, 3D ratio, 6D.
## [110:00]
So, do not worry about these terms.
They are very simple.
Trust me, wait for some time.
We will cover everything.
But we will not cover like this.
We will not cover DP like this.
Here, 1D, 2D.
So, how to solve DP problems?
DP for the recursive code, next step is that you just add memorization to that.
How do you add memorization?
Which means the state changes in the function of the function of the function of the function of the function of a, b, c, d.
Answer 1, let's say, is f of a plus 1, b, c, d.
## [110:30]
Answer 1, 2 equal to f of a, b plus 1.
Man, no, sab kuch, ek, ek, bar change ho raha hai.
Madhu, sab kuch, state ka paart ho na chahi hai.
In that, you will make a 4D DP.
That's it.
So, don't worry about this too much.
Bhoj easy is sab kuch.
It's sab tabhi easy hai, when you have time laga ho gai.
Do not skip fundamentals, but you will relate it later on.
So, important here, you focus on fundamentals.
Agar ye strong ho got, aapneya sab kuch strong ho na shurru ho jai go.
Okay, agar root si kam zoro ho hai, aapneya sab kuch kata hai ki.
Okay.
## [111:00]
Yes, for sure ho yi tha.
Hume classes ra jayongi DP ke liye.
30, 30, 30 klasi me chahi ho ghi, right.
So, with that here, I think, slavers joe humara hai na.
So, slavers is a lot that is spending right now.
Phase 3, phase 4 is remaining, correct?
So, as I said, we may have to shift towards ki 2 classes per week wala model.
Are we doing 1 class every week?
Okay, maybe we have to do 2 classes per week in some time.
So, is everyone fine with that?
Yes?
Yeah, no?
So, what I'll say is ki, preferably kya karna chahi hain?
Let's keep 1 class on Thursday.
That is, joh bhi hoti hai, 8.30 to apna 10.30, 11.00, joh bhi class hoti hai, right?
## [111:30]
Okay.
This is, we'll be regular, ye toho hamesha ho ghi.
This is, always.
Ye, this is, kuch change nai ho na hai valla.
Unless there is an emergency, okay?
Yo, I have 1 more slot, that is on Sunday.
Sunday, I can take class from 12 to 2.
In the noon, in the morning, okay?
Yeah, this will depend on availability.
I think, this weekend, I'm a little busy.
I have some appointment.
Mujhe bahan jana hai.
But, we can start doing this lot.
Agar that appointment gets cancelled out,
then we can do this class as well.
So, let you guys know.
So, this will be like,
sometime this will happen.
Based on availability.
## [112:00]
Seek hai.
Okay?
So, I'll let you guys know by Friday itself.
Agar, this week may.
I'll know by, let you guys know by Friday.
Here, this week class hori hai, nahi hori hai.
Depending on the availability.
I'll do a poll.
## [112:30]
Only for you guys.
So, baaki loog nahi hai,
on ke liye kai farak parata hai, na?
So, let's give me a second.
So,
poll I cannot create.
So, I have to use some existing poll.
So, I can use yes, no poll.
Okay?
So, guys,
we have two options.
Either we can do Tuesday.
That is 8.30 to 10.30 same time.
Okay?
Or,
second option is that we do on Sunday.
That is from 12 to 2.
PM.
This is in the noon.
## [113:00]
This is in the night.
I'll go with the majority.
But still, in case, let's say you are busy,
you have office or you have something else.
Okay?
So, in that case,
you have no option left.
But, what's the recording?
I don't know.
But, okay.
So, for Tuesday, guys,
you have to vote yes.
For this, you have to vote no.
You will get a poll soon on your Zoom.
Just give me a second.
Yes for Tuesday,
no for Sunday.
So, it's almost equal only.
## [113:30]
It's 51-49.
Something like that.
So, I'll check.
I think,
I think, two of them are comfortable mostly.
Right?
So, now, it's my call.
Two of them are almost equal.
So, I'll let you know, guys,
## [114:00]
my call is what's going on.
Depending on the availability.
Okay?
This will be always.
I don't know if these two can happen.
Depending on the availability.
Now, that's the most important part.
Assignments.
Okay?
You have to solve assignments.
I'll open the assignments.
This is recursion.
Okay?
Please ensure that you solve these assignments by Sunday.
In case Sunday class houti hai,
then you're expected to solve these problems.
So, start working on them.
Make sure.
Try to complete by Sunday.
If you need any help,
## [114:30]
put it on Discord.
Someone will help you.
Okay?
But make sure of concept samaj ke ne sammit ka.
All right?
Okay.
So, I'll take some doubt for next two-three minutes.
Then we'll call it.
Yes, sir.
I teach in college as well.
I teach in a school.
So, I teach DSA and CP there.
Once this course ends,
can we have one month problems on marathon?
So, you have to check.
Depends on availability.
Are there available?
Yes, we can do that.
More problems on recursion.
So,
then we'll take more classes class.
## [115:00]
So, you have no option left.
Okay?
So, start working on them class.
When you were learning learning at that time,
yes.
Postal resources come there.
So, how you learn and manage everything.
So, I did this.
So, what I did was,
this is code courses, right?
I have shared some resources with you guys.
So, I've shared some resources in the slavers.
If you go to hercules.classics.
So, I'll open that.
Can I find slavers somewhere?
## [115:30]
Then I've put some resources there.
So, mainly with that documentation,
code courses,
right CPI algorithms,
Geek for Leaks.
So, just search on Google and try to learn from that.
You can not ask GBT as well.
You can not ask GBT as well.
Yes, Abdul Bari is a great teacher.
Where do you use regression in real life?
Guys, we want to see
where we can use regression in real life.
Example,
give me a second.
So, I've had to build this
## [116:00]
as an assignment
for my internship.
Okay?
So, we have a comment system here.
Here, comments are my repas.
If I click on replies,
it's going to be a couple of comments.
It's going to be a couple of replies.
It's going to be a couple of replies here.
Yes?
Now, you render this part
on frontend
and to store this on backend.
You have to use regression.
You have to use regression here.
Yes?
You build something like this.
You should use regression in this.
You should use regression in this.
You should use regression in this.
You have to use regression in this.
You should use regression in this.
You have to use regression in this.
You have to use regression in this.
You have to use regression in this.
You have to use regression in this.
Yes?
Guys, how many of you know React?
## [116:30]
How many of you know React?
I have built this in React.
Okay?
Now, React, if you think
that we write components,
we write components,
that this component will be complete.
This comment will be complete.
What is the component under the hood?
Component function, right?
What is the component?
It is a function in React.
So, if I call
the same component itself,
if I call the same component itself,
it will become recursive in nature.
With this same, similar concept,
with this simple concept,
I have used regression here,
with React.
## [117:00]
Okay?
So, indirectly,
DSA is going to help you a lot.
Maybe not directly always,
but your mindset is,
when you have to simplify problems,
you will be able to see,
that we can improve.
This is not efficient.
Okay?
So, indirectly,
it has a lot of benefits.
You will be able to simplify
a lot of complex problems.
Okay?
I just want to tell you one more thing, guys.
Currently, we are running
bi-weekly contests, right?
We are bi-weekly doing
now,
instead of bi-weekly,
because I am seeing,
less people are participating,
## [117:30]
instead of bi-weekly contest,
I am shifting towards
monthly contest.
Okay?
Instead of bi-weekly,
we will have monthly contest
and contest will be held
at the end of every month.
Yes, abhi,
aaj 30th day, right?
Next contest will be on
31st May.
The 30th May.
Which will be last week,
meka.
And if you feel
you start taking part
in lead code contest,
lead code contest,
add code contest,
## [118:00]
code versus contest,
div 3, div 4,
you can start with div 2 also.
Div 2 with this.
Okay?
And eventually,
learn from there as well.
If you are on track,
you can do this as well.
With this,
we have got 4 questions.
Are you able to solve
the first one?
Can you first solve
the problem?
Second solve
the problem?
If you have
to solve the problem,
that is good.
Now,
third,
for example,
you can't do it.
## [118:30]
Third solve
the problem,
fourth,
we can't do it.
Our goal should be
to solve the problem.
Let's try to learn
that technique.
How do we solve
this third problem?
How do we solve
the problem?
How do we solve
Yes?
So,
then you explore yourself.
Go to YouTube
or go to GPT,
right?
That,
help me learn that.
Give me some
similar problems
on this topic.
I would be able
to solve this problem.
Similar idea.
Ideas often repeat.
So,
this strategy
can help you a lot.
That is good enough.
But,
## [119:00]
extra problem
try to solve
that as well
after the contest.
Okay.
Once I solve
one after
I forget.
So,
I have
a discussion
solution
for this
in the
orientation video.
that you can
maintain a
revision sheet.
So,
I will just
share with you
as well.
You can
maintain this
kind of
revision sheet.
And you can
keep on
revisiting it
every Sunday.
Every weekend.
You can decide
a day for yourself.
You keep on
logging.
You keep on
logging.
this link.
This topic.
This idea I have
used to do.
What I did wrong.
I have solved with
some help.
Without any help.
## [119:30]
I have not solved it.
Do I need to revisit it once again?
So,
where I revisit it,
yes,
you solve that once again.
And if you think,
if you are comfortable,
then you can mark it as no.
After some time.
So,
this sheet
maintain
easily
cut
yourself.
Okay.
Along with the office work,
sometimes it's difficult.
It happens.
It happens.
But,
on of the other area.
But,
the good thing is
trying hard.
As a class,
that means you have
intention to improve.
Jitana ho paata hai,
try to be consistent.
## [120:00]
Sometime,
in emergency,
office mein kuch
kam aagaya,
jisko mneeshoot sakte hai.
It's fine.
Jitana time
nikaal sakte nikaalou.
Woh achha dhe.
Or duplicate rows
in this Excel.
Matlab,
what kya karna hai?
You have to do it
this part.
Just copy paste.
Copy karo paste.
Okay.
So,
you want to,
let's say,
extend this part,
right?
So,
you can just copy this
and put it here.
Same here you can extend.
Alright.
With that,
let's,
we can call off.
Thak hai.
Thank you so much everyone
for joining.
Thak hai.
Please make sure
you solve assignments.
I'll see you in the next class.
## [120:30]
Next class ka poti
I'll let you know.
Thak hai.
Bye tomorrow.
But make sure you solve everything.
Bye bye everyone.
Good night.
Bye bye.
