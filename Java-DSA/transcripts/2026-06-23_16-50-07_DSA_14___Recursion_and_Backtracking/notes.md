# DSA 14 | Recursion and Backtracking

## [00:00]
Hey everyone, hi, good evening.
## [00:30]
Okay, I think the chat is disabled, let me enable it.
Thank you.
## [01:00]
Cool, I know the chat is disabled, actually, someone from the team is supposed to join,
## [01:30]
I don't have that option, I don't need an option, I don't need an option to run a poll and enable
the chat, but let me also try.
Okay, I think now we'll be able to see the chat.
Yeah, cool, I think.
Let me also check if I can run the poll as well.
## [02:00]
Cool, I think.
Okay, so, cool, I think we're good, so good evening everyone.
So, okay, first things first, today we are going to start off with recursion.
And not just recursion, we're also going to, this will be starting off backtracking as well,
because, I mean, just simple recursion doesn't make any sense, because no one is going to
ask you, power of NI, all those basic questions that you've been taught in schools and colleges.
So, recursion is actually going to, if we use that as a tool, so you will learn recursion
so that, you know, you can do a lot of other, solve problems on a lot of other topics, one
## [02:30]
of them being backtracking, then obviously when we go into link list, trees, dynamic programming,
graphs, right, link, I mean, DFS, right, recursion is everywhere, okay.
So in case people who missed the last two classes, it's completely fine.
We covered bitwise manipulation, we had two classes on bitwise manipulation, so this class
is not related to that, so it's completely fine if I missed last class.
However, I'm not sure whether you were being notified, I specifically asked my team to,
like Thurkirath's team to notify you that before you're coming to this class, please go through
the introductory session that I had on recursion, the very first class that I had on recursion,
## [03:00]
that would be helpful, but in case if you haven't done that, that's also fine, because
today we are going to solve a little bit harder questions on recursion, and some questions
on backtracking, right, okay, so that's, that's that, which question away, okay, so one,
that's one thing, second is, okay, that's one thing, second, what I want to say, okay,
I'm not sure how many of you attended the last class, so in the last class, we shared
the syllabus with you, the love syllabus.
So we are mostly following that, so just go through it, I think it's already shared in
the Discord group, so yeah, just go through it once, and with manipulation, you can always
## [03:30]
go and check out the lectures, right, in case you feel you're stuck anywhere, I mean, first,
obviously, what do you do, like, when you get stuck in a question, right, so first things
first, try to read the editorials, YouTube lectures, that's available, I also made a couple
of editorial videos, you can go through that, there are a lot of thousands of plethora, there's
a plethora of them, in them, lying around, if you still can't take help from the Discord
group, try to, because you have a community, right, you're very lucky to have a community,
I didn't have that at that time, I was pretty much on my own to understand things,
that, in spite of that, if you guys still are struggling with anything, let me know, you
can see, if you can take a few questions, any of our backlog classes, or maybe, you can
always reach out to me on Instagram, though I really can't, like, I mean, I would suggest
## [04:00]
reach out to me on Instagram, only if you have any guidance-related question, but not just
with any specific question, like, don't ping me on Instagram and say, I can't solve this
question, help me out, yeah, I mean, that's the thing, anyway, Monday class recording
should be available, if it is not, I will ask my team to, you know, make that available,
cool.
Single element 3 was basically all about where, you know, you had two, like, you would, if
you take the ZOR of all the numbers, right, you would get A's or B, like, the two or one
out number, so you need something to separate out the two numbers, right, so you're trying
to find out the right most set bit, right, that would separate out A and B, and based on
## [04:30]
that, because if you're finding out one, because we know that ZOR result will only come
out to one if the two bits are different, so you're trying to find that differentiating bit, and based on that, you're trying to find out the two numbers.
Cool, that's fine, well, let's start with the question, I think, let's not wait more, otherwise, you won't be able to finish this class as well.
Don't worry, in case if you have any doubts, we will come back to stuff, but let's continue.
So, I have covered recursion and depth previously, so I am, like, there's an introductory class video that's already there, so I'm not going to go too much into depth for that, but I'm just going to tell you a very, two very basic things before I get started with recursion, in case, just in case if you haven't, you know, come up, revising that, but yeah, one thing, when I say, like, come revising the, like, when I ask
## [05:00]
you to revise a particular thing, please make sure that you come prepared before the class, that will help you to follow around in the class, right, it will be helpful for you.
So, when I taught you recursion in the very introductory class, obviously, I told you about the PMI and what is the basic ideology behind recursion and all these things, I'm not touching that, you can anyway go and check that out in that video, but the only one thing which I want to tell you guys, that I just told in that class as well, and also I'm repeating here, that recursion is all about two things, one is, finding the base case, like the terminal case, where your recursion will terminate, right, which can be a very trivial case, for example, what if n is equals to one, then it is something, right, so a very small problem which you can just solve on your own, right, you don't need computer algorithm to solve that for you.
## [05:30]
And if you don't have the base case, you would run into an infinite group, right, second is, finding out the, writing the recursive equation.
Now, this is where you guys face issues, so when you write a recursive equation, what you generally do is, you tend to, like, go too much deep into the recursion tree, for example, let me give you a small example, let's say you are trying to find out Fibonacci of n, Fibonacci of n, so you know that Fibonacci of n depends on Fibonacci of n-1 and Fibonacci of n-2, right, and by the way, we told that this is, these boxes are recursion states, right, which are defined by parameters like n-1, and this entire thing is a recursion tree, right, I mean, these are just theories, it's fine, you will get it with time, right.
## [06:00]
So now, what you guys tend to do is, when I ask you to find, let's say, Fibonacci of 5, right, you know that Fibonacci of 5 will depend on Fibonacci of 4 and Fibonacci of 3.
What you guys tend to do is, when you try to write the equation for Fibonacci of 5 or Fibonacci of n, you tend to say, okay, Fibonacci of 5 called Fibonacci of 4 and Fibonacci of 3, oh, and then Fibonacci of 4 called Fibonacci of 3 and Fibonacci of 2, and you tend to go too much deep into it and understand how things are working.
Well, for a smaller number for n equals to 5, it's fine, you can do the try run, but for bigger numbers, right, for complex problems, which I'm going to solve today, right, you would understand that you would get lost if you try to get into the depth of recursion and try solving it in that way.
## [06:30]
That is not the way to quickly solve recursion. The trick is that you need to trust, what you need to do is, there's a bigger problem. What is the bigger problem? The bigger problem is finding the recursion for all your functions, the recursion for recursion answer for a state, let's say, n, right, and let's say your recursion state, this depends on few other parameters.
For example, let's say in this case, it depends on recur of n minus 1 and recur of n minus 2. It can depend on other parameters as well. It can depend on combination of parameters as well. For example, your recur of ij, there are two parameters here, and it might depend on recur of, let's say, i minus 1j and recur of ij, ij minus 1, something like that.
## [07:00]
It can have most states, right, it can depend on another parameter, recur of i plus 1j, something like that. So this is just an example, right. So what you need to do is, you only need to think, okay, recur of ij depends on these three parameters.
That's it. That's it. You don't need to again compute, okay, what does this state do? How does this state get computed? How does this state get computed? No, you won't do that.
You could only take a bigger problem. This is a bigger problem. You divide it and you try to solve your bigger problem with the help of smaller subproblems. These are your smaller subproblems.
But you would never question the authenticity of small subproblems. This is something I would keep on reiterating whenever I'm teaching recursion. Otherwise, you would never be able to grasp recursion.
## [07:30]
This is the major mistake that students do, okay. So what you have to do is, there's a bigger problem that you are solving, right. And then how is the bigger problem defined? There will be a recursive function, right.
And there should be a recursive function. Let's call it recur. And there can be multiple parameters that define your recursion state. For example, in Fibonacci of 5, the recursion state is defined by the value of n, right.
So there can be multiple parameters. In this case, we had only one parameter. There might be more than one parameter. That's completely fine. And now this bigger problem that you have will depend on multiple states, right.
It will depend on multiple subproblems. In case of Fibonacci, your Fibonacci of n was depending on Fibonacci of n minus 1 and Fibonacci of n minus 2, right.
## [08:00]
In case of factorial that we solved, factor of n was only depending on factorial of n minus 1, right. So, I mean, this will depend on a combination of parameters.
But always remember that you are always trying to write the recursive equation for the bigger problem, right, with the help of smaller subproblems, which is Fibonacci of n minus 1 and n minus 2 in this case.
But make sure that you never question that how the smaller subproblems are working, right. Because just remember this, if you write the correct recursive equation for the bigger subproblems, using the smaller subproblems, using the answers that you get from smaller subproblems, and you write the proper base case.
These smaller subproblems will also work correctly. Because these smaller subproblems are also working in the same way your bigger subproblem is working.
## [08:30]
Because a thing like this, when you call the smaller subproblem, then this problem is treated in that recursive stat, then this problem is treated as a bigger subproblem, and then they are depending on further smaller subproblems.
So, therefore, you don't need to question the smaller subproblem that you have. You only need to write the base case and write an equation to solve the bigger problem with the help of smaller subproblems.
That's it. Never question the authenticity or smaller subproblems. And another thing is, whenever there's a concept of recursive stat, so, for example, what happens is when you call, let's say, factor of n, right.
When it calls factor of n-1, this is executed first, right. And then when factor of n-1 calls n-2, then n-2 is executed first, right.
## [09:00]
So, first, n-2 would be computed. So, this is called bottom-up approach. So, basically, factor of n-2, this will be pulled off from the stack first. So, this will be executed first.
Then this will be executed, and then this will be executed, right. So, you know what a stack is, right. So, the top of the stack is emitted first. So, that's why your recursion stack is, a call stack is what you call a call stack.
A call stack is maintained. And this makes sense, because, you know, for factor n to be computed, it depends on factor n-1. And for factor n-1 to be computed, it depends on factor n-2, all the way till 0 or 1, right, whatever the base case is.
So, it's very important that n-2 is computed first. The function of n-2 is done first, because your n-1 is dependent on n-2. So, n-2 should finish executing before n-1. And then, also, similarly, n-1 should also finish executing before factor n, right.
## [09:30]
Because the factor n similarly depends on n-1. So, therefore, recursive functions are always maintained in a call stack, because we know in a call stack, in a stack, what happens is, it's a last in, first out concept.
So, before, right, you will solve stack problems, you will see that later. But this is what it is, right. So, last in, first out. So, the function that was called later, that will be executed first.
And that is pretty straightforward, because, you know, like the bigger problem depends on the smallest of problems. So, the smallest of problems needs to be executed first. And that is why this concept of call stack comes into the picture, right.
So, yeah, this is the basics of recursion that we covered. I just gave you a brief outro. If you want to understand in-depth, you can obviously go and check out the introductory video.
## [10:00]
I solved a few questions on recursion as well. But any doubts? Any doubts so far? All good? Let me take a quick poll.
We're actually going to solve problems, real problems.
Hmm, cool. So, I think pretty much things are clear. So, let me jump to the problem.
Okay, 92% are clear. So, let us, let me share the screen.
## [10:30]
Okay, so, this is the problem. First, to give you some motivation, because I know, without this, you don't get the motivation. It's asked in so many companies in the last six months.
Okay, now, what does this problem say? So, this is a keypad, right? There's a phone keypad, right? And there's a mapping.
So, for one, there is no mapping, right? So, if you just open the, I mean, this Nokia, what do you call it? Now, we have smartphones.
But in previous, you know, like, in our previous generation, probably also, we, in our childhood have used this Nokia phones.
I don't know what exactly they were called these smartphones or whatever is it. So, you had these keypad phones, right? Yeah, keypad phones, right?
## [11:00]
So, there you had this, this two, if you, like, try to press, if you, like, imagine, like, you were trying to type a message, right?
Like, say, if you were typing with D. So, what you would do, you would press seven, three times, then you would press four, three times, then you would press three, one time, then press three, one time again, right?
And then H two times, sorry, four, two times, and then four again, three times, right? To type out the name with D, right? I mean, this is pretty straightforward.
So, what it is saying is that you are giving this combination, right? And you're given a string, right? So, let's say the string can be two, three, right?
So, now, it is saying that, let's say that if you type, if you type two, three, right? So, what are the possible combinations that can be generated?
## [11:30]
Now, what does that mean? That means is, let's say that, okay, let me just try to explain you in this way.
So, let's say two is, two can be, when you type two, right? It is not telling you that how many times you type two, right?
It is the same key, okay, you type two, okay? So, you can, so, when you type two, or use two, or you press two, right?
You can either type A, you can either type B, or you can either type C, depends on how many times you press two, right?
And they're not saying, they're telling you that how many times you press two, right? So, you don't know that.
So, it can be anything of A, B, C. And then there is three, right? So, then you press three for this output, right?
And for three, it can be D, E, F, right? So, now they're asking is, you don't know how many times we press two or three, but you know for a matter of fact that two and three were pressed.
## [12:00]
So, give me all the possible combinations that can, all the possible outputs, all the possible strings that can be generated, knowing that two and three were pressed at least once.
It can be more than once as well. So, you have to tell that, right? So, let's say if two, so, what are the combinations?
One combination can be A, A, D, right? This can be one combination. Why? Because you press two, so you press two once, and then you press three once, right?
So, that is why A, D. Then another combination can be A, E, because you press two once, but you press three twice.
## [12:30]
Then another combination can be A, F, because you pressed two once, but you press three thrice, right? These are combinations.
These are combinations. Next can be, you press B. First character, you press B. Okay, and order of characters is important, because one thing is for sure that you press two first, and then you press three. So, that is for sure.
So, it cannot happen that you press three first. This order is maintained. This order is correct, right? So, now, let's say you pressed, let's say now you pressed two twice, right?
Because you've already seen for all the combinations where A was pressed once, two was pressed once. So, now, let's see if two was pressed twice. So, in that case, B will come, and similarly, the output will be BD, BE, and BF, right?
## [13:00]
Similarly, let's say two was pressed twice. So, the output would be CD, CE, and CF. And what does the other example say? The other example was the digit was MP. So, if the digit was MP, the output would be blank, because no digit was pressed, so no output. Is this question clear?
Let me again take a quick poll. Is the question clear before we jump onto the solution?
90% says clear, but still, I will give, like, probably one or two more minutes to read to the question. And I think I will also share the links, links, links, links, links, links in the chat.
## [13:30]
Read to the problem. Just two minutes of time.
This is actually a very easy problem. I don't consider it as a medium level problem, but yeah.
This problem will help you to grasp your, strengthen your grasp on recursion, actually.
## [14:00]
Power of three combination. Hmm, not really. Seven and nine have four digits. Check the mapping. That's why. Read the question first. Look into this very well.
And, uh, okay. You don't need to consider just a hint. You don't need to consider one or these three buttons.
Because these three buttons doesn't make sense because you have to, like, map two letters.
So, two, three, four, five, six, seven, eight, nine. These are the only things that comes into the picture.
Just read it while I catch a bit of water. Yeah. Just read it. I will just give you one minute.
I'll just give you one minute.
I'll just give you one minute.
I'll just give you one minute.
I'll just give you one minute.
I'll just give you one minute.
I'll just give you one minute.
I'll just give you one minute.
## [14:30]
I'll just give you one minute.
I'll just give you one minute.
I'll just give you one minute.
I'll just give you one minute.
I'll just give you one minute.
I'll just give you one minute.
I'll just give you one minute.
I'll just give you one minute.
I'll just give you one minute.
I'll just give you one minute.
I'll just give you one minute.
I'll just give you one minute.
I'll just give you one minute.
I'll just give you one minute.
I'll just give you one minute.
Okay.
Let me switch.
Yeah.
First, let's try to understand what you guys are thinking.
## [15:00]
That's also important.
I'm setting.
I'm switching my pen.
But let's see what you guys are thinking.
Order is maintained, right?
I think you're almost on the right track, but pick or unpick thing will not come here.
So recursion is not always about pick or unpick.
## [15:30]
Pick or unpick comes when you are, it's a hint actually.
So pick or unpick comes when you are trying to solve for a subsequence problems, or combination related problems.
Because in combination, what happens?
The question of picking or not picking actually comes in combinations or subsequences.
Because I believe a subsequence.
Subsequence is all about combinations, right?
What is subsequence?
Subsequence is kind of a combination.
So in combination, what happens is the core logic, the core definition of combination is all about whether I pick you in this particular combination or not.
So then this concept of pick not pick comes, right?
But here, I mean, okay, the question says that it's combinations.
But think about it, right?
I mean, okay, let's try to understand this, okay?
## [16:00]
Let's jump to this.
One thing which you guys have done really well to figure out, since I've already taught to HashMap, is you guys have understood this, that you need some sort of mapping.
What is that mapping?
That mapping is, if I say 2, that maps to these characters.
Because I need to store this mapping somehow.
And storing this mapping is going to be of constant space.
It's pretty straightforward.
Because.
What is this?
And there's some weird subtitles that are coming.
Anyway, yeah.
So this map, storing this mapping is going to be pretty straightforward.
Because it's constant, right?
There's a few keys that we have to store.
Two, three, four, five, six, seven, nine.
Hardly six, seven keys that we have to store, right?
## [16:30]
Eight keys, right?
For one and other keys, we don't need to store.
And we just need to score this.
Like D, E, F, this is like, we have to hardcode this.
Which is pretty straightforward.
Because this mapping would be required.
Otherwise, because when we have the digit string, right?
Let's say 2, 3.
In order to process the possibilities of two, I need to come to this mapping, right?
And see that what are the possibilities that I can get.
So this would be a map, right?
Of what?
This would be a character.
So a map of character to an array of characters.
This is a character, by the way.
These are characters.
Either to an array of characters, to a character array.
Or you can also do a map of character to a list of characters.
Whatever you wish.
Whatever you wish, right?
So basically, I mean, if you want to go the array way, I would prefer the array way.
Because it's straightforward.
But if you want to go the array way, I would prefer the array way, because it's straightforward.
But if you want to go the array way, I would prefer the array way.
Because it's straightforward.
But if you want to go the array way.
If you want to go the array way, I would prefer the array way, because it's straightforward.
But if you want to go the array way.
## [17:00]
Either to an array of characters, to a character array, or you can also do a map of character
to a list of characters.
Whatever you wish.
Whatever you wish, right?
So basically, I mean, if you want to go the array way, I would prefer the array way, because
it's straightforward.
But yeah, you can also go the list way as well, right?
So either it's a map of a character, map of a character, right?
Because this two will come as a character, right?
Because it's a string, right?
And each, you're going to process each character in the string.
So a map of character to a corresponding list of characters.
Straightforward, right?
This is easy.
This is the easiest part of the problem.
Now, once you have this, once you have this map, how are you going to solve this?
How are you going to solve this problem?
## [17:30]
So let's see that.
So let's take a example.
Let's take a good example.
I am very disappointed with examples, sample examples, which GeekCode provides these days.
Anyway.
So let's see, two, four, and three.
Let's take this example.
Okay?
So now, when you have pressed this two, right?
When you have pressed this two, okay?
What happens?
There are two combinations.
I will obviously always refer to this map, right?
I will always refer to this map.
So let's say I will also write it down for, okay, let's not go for four.
Let's go for, what is seven?
Seven is PQRS, right?
PQRS.
## [18:00]
So let me pick two, seven, and three.
Interesting.
Two, seven, and three.
Okay?
Okay?
Now, what I am going to do is, when I pick two, okay?
When I pick two, what are the combinations?
I will go to this map.
It can be A, B, and C, right?
But initially, that's the initially, I have an empty string.
Initially, I have an empty string.
I have an empty string.
I have not picked anything.
So that's our first initials, right?
Initially, I have an empty string.
Now, from here, from this empty state or this empty string, right?
There's an empty string.
There's nothing.
There's an empty string.
There's nothing.
There's an empty string.
There's an empty string.
There's an empty string.
There's an empty string.
There's my starting place.
There's my starting place.
Right?
From here, now when I have two, I have three possibilities.
What are the possibilities?
Either I pick A or A or A, or A, or A. So what I'm going to do is, what I'm going to
do is, when I pick two, okay?
When I pick two, what are the combinations?
I'll go to this map.
It can be A, B, and C, right?
But initially, that's the initially, I have an empty string.
Initially, I have an empty string.
## [18:30]
Initially, I have an empty string.
Now, from here, from this empty state or this empty string, right?
There's an empty string.
There's nothing.
There's an empty string.
There's an empty string.
There's nothing.
There's an empty string.
This is my starting place.
This is my starting place, right?
From here, now when I have two, now when I have two, I have three possibilities.
What are the possibilities?
Either I pick A or I pick B or I pick C. So what is the resultant string?
The resultant string is A. The resultant string over here is B.
The resultant string over here is C, right?
Now, this is one recursion state.
This is one recursion state.
This is one recursion state, right?
## [19:00]
And this was a starting recursion state.
Fine.
Fair enough.
From here, from here, right?
Again, how many choices I have?
For that, first we have to find out then what is my next digit.
My next digit is seven, right?
So for seven, how many possibilities we have?
We have four possibilities.
So there can be four branching possible, right?
Four branchings.
And that is why I was saying combination of three is not fine.
So four branchings.
So either I can pick P, Q, R, S, right?
So either I can pick P or I can pick Q or I can pick R or I can pick S.
So if I pick P, the string will be AP.
If I pick Q, the string will be AQ.
## [19:30]
If I pick AR or AS, right?
Similarly, for this and this as well, I am not going there for now.
Okay?
Now, seven is done.
Similarly, for B and C, same thing will happen.
I am not explaining this.
Otherwise, the picture will get very dirty.
Now for three.
You are at this recursion state, right?
So for this recursion state, three, you can have three combinations.
D, E or F, right?
After that, do you have any more digits left?
No.
No, right?
So therefore, you know that, okay, this is my terminal state.
These all are my terminal state.
How do you know if it's a terminal state?
When the length of the string that is being formed, right?
That is being formed in this recursion state is equals to the length of the digits.
That is pretty straightforward.
That is pretty straightforward.
Right?
## [20:00]
So if I want to see that how this APD was formed, we started from here.
So let me just take a different color.
So we started from this here.
So we picked A, right?
So this state was formed.
Then we picked P, this state was formed.
And then we picked D and this P was formed.
Right?
So this is the way we generated it.
Right?
So this is the way we generated it.
Okay?
So this is the way we generated it.
So this is the way we generated it.
So this is the way we generated it.
So this is the way that we generated it.
So this is the way we generated it.
So this is the way we generated it.
So this is the way we generated it.
So this is the way we generated it.
So this is the way we generated it.
So this state was formed.
Then we picked P, this state was formed.
And then we picked D and this P was formed.
Right?
So this is the way we generated one, one string.
## [20:30]
Right?
One possible string.
Next, what we did, we picked A again.
Right?
We picked A, this state was formed.
Then let's say we picked Q, AQ was formed.
Right?
And from AQ again, we have here what we will pick.
Here we will pick this one, this three.
Right?
Because this A, picking A was for two.
This picking Q was for seven.
Right?
For three from here, from here, from here, we can pick three choices.
Right?
For seven, for three.
That is D, E or F.
So let's say if I pick D, the resultant string that will be formed is A, Q, D.
Right?
## [21:00]
Similarly, it can be AQE or AQF.
Right?
I am not showing that.
So, I want to see the path to get AQD.
We picked A first.
Then we picked Q.
And then we picked D to get this string.
In this way, and this is where we generated it.
In this way, we will get all the strings at this depth.
Where my depth of the tree will be three.
Why depth of the tree will be three?
It's very straightforward because the number of length of the register is three.
Right?
The length of the register is three.
So this is my recursion three.
And each of these are my states.
And all the states that lie at the depth, at the last step.
That is the depth is equal to my length of the string.
Here are my terminal states on my answers.
Right?
Okay.
Now, how do I?
So I can understand that there is some sort of recursion involved in all.
## [21:30]
Now, how do I put this into recursion?
How do I put this into recursion?
How do I put this into recursion?
Okay?
So what is recursion?
One is base case.
And writing a recursive equation.
These are the two things that constitutes a recursion.
Nothing else.
So what is the base case?
The base case for this is pretty straightforward.
Right?
The base case for this can be, let's say, your, okay.
Let's say that.
Okay.
Now, before going to the base case and writing a recursive equation, let's try to understand
how can we define each of these recursion states?
Like what defines this recursion state?
It is very important to understand that.
Right?
So there will be two things.
There will be two things that define this recursion state.
What are they?
That uniquely separates two recursion states.
Right?
Because this recursion state, for example, is the recursion state.
So what is the recursion state?
## [22:00]
So what is the recursion state?
So what is the recursion state?
So what is the recursion state?
So what is the recursion state?
So what is the recursion state?
So what is the recursion state?
So what is the recursion state?
So what is the recursion state?
So what is the recursion state?
So what is the recursion state?
So what is the recursion state?
Right?
So there will be two things.
There will be two things that define this recursion state.
What are they?
That uniquely separates two recursion states.
Right?
Because this recursion state, for example,
these things are very important to understand.
Otherwise, you won't be able to understand any problems later on.
So let's say this recursion state, this recursion state,
this recursion state, this recursion state.
These all are very different entities.
Right?
These are all different, different recursion states.
## [22:30]
And how are they different?
What are those parameters that differentiates these recursion states?
That's what we want to see.
That's what I'm talking about.
So one is, one is, so the differentiating factors is,
so this is, let's say, the recursive equation.
The parameters that distinguish them are,
one is the index.
What is the index?
Sorry.
What is the index?
The index is, what is the index?
The index is, this depth of the tree.
Like at what depth is this recursion state at?
And that is basically nothing but the index of these digits.
Right?
Because you know if you're index one, you are picking this two.
## [23:00]
If you're index two, sorry, if you're index,
if you're index zero, you're picking this two.
If you're index one, you're picking this seven.
And if you're index two, you're picking this three.
That's what, that's how we did it.
Right?
One thing which is going to be very important is that index.
Right?
At what index?
We are, index is, I mean, at what index you're standing right now?
Accordingly?
Because if you, if you know that what index we are standing right now at this state,
we know, okay, from this state, where should we go next?
Right?
So let's say if you're standing at index one, sorry, at this state you're an index, this
is zero.
This one, this, sorry, this is zero.
Let's not consider this because this is just a blank string.
Right?
So this is just starting.
## [23:30]
So this is zero.
This is one.
So now when you know you're starting at index, you're standing at index one.
Right?
Okay.
No, sorry.
My bad.
My bad.
Okay.
So this is zero.
This is your depth zero.
Right?
This is your depth one.
And this is depth two.
Right?
Okay.
Now I have to pick from here, from this state, I have to pick.
What is my, what I have to pick?
Three.
That lies at index two.
Because I've already picked two.
I've already picked seven.
That is why I've reached this high depth of two.
Right?
And now I have to pick the next, from here, I have to pick that digit, that digit, which
## [24:00]
lies at index two in my original string.
Right?
And now when I see I have a three, I will go to this map.
I will go to this map.
Right?
And see, just tell me, tell the map, ask the map.
Hey, give me what are the combinations?
What are the options that I have?
And based on these options, I will branch out.
The three gives me the F.
So I know, okay, from here, from here, I can go either D, I can go either E, or I can go
either F.
So one thing which is very important that uniquely identifies is that what index we are currently
standing based on which we can decide that what is the next character?
What is the, what are the next set of characters we need to pick?
That's one parameter.
What is the other parameter that unique identifies?
## [24:30]
Right?
The other parameter.
So let's say these all.
Okay.
So now only index is not going to uniquely identify because if you, if you look carefully,
look, this all lies at index one.
This all lies at index two.
So what separates AP and AQ?
Because they all lies at index two.
Right?
So another, we need another differentiating factor.
We need another differentiating factor to separate out all the recursion states.
Right?
And the other separating factor is what?
The string that is formed so far.
I call this S string STR FS.
F something like that.
I call this string that is formed so far.
That means that what is that string?
What is the string that has been formed so far yet?
## [25:00]
In this case, that is AP.
In this case, that is AQ.
And in this case, it's KR.
Right?
So even your, yeah, I mean, you can just do a little bit of hack and you can say, okay,
I don't need the index.
I can calculate the index from this.
Is the string formed so far variable itself?
And how can I calculate that?
I will get the length of the string.
I will just get the length of the string.
Right?
I mean, that is not a programmatically good choice because for, again, you have to keep
on calculating the length of the string at every recursion state and that will increase
the complexity.
So that is why it is good to pass around the index as well so that you don't always need
to go and calculate the length of the string.
Right?
Because the string can get big.
Right?
And you don't always want to calculate the length of the string because calculating the
## [25:30]
length of the string is not a constant time operation.
So this thing is clear.
Right?
That your recursion, your recursion state is defined by two parameters over here.
One is the index at which you're standing right now because that will define that.
What is the next character?
What are the next set of characters I'm going to pick?
Right?
What is the next digit I should look into?
Or what is the next digit that was pressed based on which I can pick the next set of
characters?
And the other thing is the string that has been formed so far.
Right?
Because why also another reason why this is important?
Because when you are at AP, you know what is the string that has been formed so far.
You exactly know that.
That's it.
## [26:00]
Now you're standing at index 2.
Right?
And you know that the three characters, that options that you have is DES.
But you need to append D.
Right?
Or you need to append this E.
Or you need to append this F.
Right?
To some string.
So what do you would append to?
You would append to this AP.
And that's what we are doing.
So we are appending D to AP.
We are forming AQE, APE.
And we are appending F to AP.
We are getting APF.
That's what we are doing.
Right?
So that is why we are, our recursion state primarily depends on index at what we are standing
right now and the string form so far.
Let me take a quick poll.
Let me see if things are, you are like able to follow me so far.
But these are very basic concepts.
## [26:30]
These are very basic concepts.
If you don't understand this, things are going to be hard.
And also in the meantime, let me know what is it you are not able to understand.
So 70%, 65%, I can still expect a bit of more clarity.
I mean, it's fine if you are not able to think of FC.
I mean, if you are able to think everything on your own on the very first time, you won't
be attending this class in the first place.
So that's fine.
How will you get index of map?
Why would I need index finish?
I would have a map of character to a set of characters.
Forget about backtracking and all these things.
## [27:00]
Just focus on the question and what we are doing.
Forget about, I have always said this.
Don't think when you are solving even DP problems, don't think about DP and all.
Unless I specifically tell you to think in that way.
Especially when you are learning.
Don't think because the names always intimidate you.
Okay, you would understand the map working when I code.
That is fine.
But just try to understand this part.
Just this part.
What is a recursion state?
And how are the parameters?
How are these parameters helping us to uniquely identify a particular recursion state?
This is important to understand.
Map and all you would understand.
You would get it.
If that's easy.
This part is clear.
## [27:30]
Right?
Cool.
So many doubts you can still ask me.
I am happy to answer.
So now, you have understood one thing.
That this is our recursion state.
So if I have to write the recursive equation, I will probably keep on passing these two parameters.
Right?
Okay, one second.
What did I do?
Yeah, I think this one.
Okay, cool.
Now, another thing.
Okay, that's fine.
Let's not get there as of now.
Okay, cool.
So these two parameters are important.
Right?
Okay, so now having said that, having established this recursion state or how we are going to,
you know, like what are the unique parameters that are going to define a recursion state,
## [28:00]
let's take a look at the base case.
What is going to be our base case?
So the base case is going to be very simple.
So this index, if my index has reached my digits dot length, digits as in the original string
that was being provided.
Right?
That is 2, 3 or whatever it was in that case.
I think 2, 7, 3 in this case.
Right?
So if my index is equals to equals to digits dot length.
Right?
What I need to do?
I will have a global result variable.
What is this global result variable?
This global result variable is basically nothing but the list of all the strings that has been
formed so far.
So if you go and see the question, you see that, if you see the Java code or the C++ code,
in Java code, you are asked to return a list of strings.
## [28:30]
In C++, you are asked to return a capital of strings.
Right?
So you are asked to, so this list of strings is basically your result array that I would
store as a global variable.
I will write the code, don't worry.
And I will store as a global variable.
Right?
That will contain all the results.
All the results.
That means what it will contain?
It will contain all the strings that are formed at this terminal level.
Right?
AQD, AQD, and so on.
Right?
So, so what I need to do is whenever I know that, okay, if my index is equal to digits.length,
that means I've reached the, I've reached here.
That means I've reached here.
I've reached this state.
Right?
That means it's now time to add this string to my answer.
So what I would do is result dot add.
## [29:00]
What string I would add?
This string.
The string that has been formed so far.
So this is my base case.
This base case is very simple.
If my index is equal to digits.length, that means I know I have done, exhausted all the
digits.
Now is the time to add the string form so far to my design.
So this is my base case.
This is very simple.
Now I am left with writing the recursive equation.
Right?
So what will my recursive equation be?
Okay.
So now, let's say, this is the point.
Now I will have an else or something like that.
## [29:30]
Right?
So when you come to this else, this means that, okay, your index is still not, has still not
reached digits dot length.
That means you are still, I mean, you still have to perform the recursion.
Right?
You still are left.
You are somewhere in these stages, in these depths.
Right?
So what are you doing in these stages?
What exactly are you doing?
So let's say you're standing at, let's say you're standing at AP.
Let me again, write it somewhere here.
Okay?
So let's say you're standing at AP.
Okay?
And your digit, let's say 273.
So AP means you have checked out two and seven.
Right?
There were some trees.
I'm not getting there.
Now at AP, your index is two.
This value of the index is two.
## [30:00]
Right?
This value of the index is two.
Right?
So now you, okay, you see, okay.
What is my digit that was being pressed at index two?
So you basically do digit index.
That will give you this three.
Right?
Now, the next thing would be to get, okay.
You know that three was pressed.
Fair enough.
From, from this code.
But now you have to understand if I press three, what are the combinations or what are the,
what are the possibilities that I can have if I had to press three?
## [30:30]
Right?
That your map would help you because your map contains that.
Okay.
If you had pressed three, then it would, it would be either D, E or F.
Right?
So basically what you would do is you would ask your map to give you all the combinations
of three.
Right?
Because your map already contains that, you will hard code it.
And this will return you a, let's say a, it depends whether you would take a character
array.
So if you take a map of character to list of characters, it will be a list of characters
here.
If you take a map of character array, it will be a character array here.
So let's, let's take a character array only.
Let's say you have a map of a character to a character array, somewhere around that.
## [31:00]
Right?
So let's say it's a character array.
And let's say possibilities.
Let's term this as possibilities.
Right?
So you get this.
Right?
Now, what you would do is you would traverse each character from this possibilities array.
Right?
And what do you do?
You would call the same recur function with index plus one, because now you want to check
for the next index.
So see, again, again, here, you had AP, right?
You had AP.
Okay.
So at AP, you have, you're already seen two, three, sorry, you're already seen two, seven.
That's why your AP was formed.
And now you see three and you see, and you check and you get from the map, your map.
## [31:30]
And now you call this map that, okay, give me the possibilities for three.
And the map returns your character array, which basically tells you, you can either have
D, you can either have E and you either have F.
So now what do you got to do?
You got to tell the map, okay, call for three different states from here, because from here
I can go to three different states where the index will be obviously plus one because if
this was index two, here it will be index three.
So therefore we are doing index plus one.
Right?
And also have to pass this string form so far.
Right?
And what would be the string form so far?
It would be D appended to AP.
So it will be APD.
So therefore it will be string form so far plus this particular character.
## [32:00]
Right?
So therefore you see, you traverse all these characters.
So you see, you traverse D and you try to append D to AP.
Then you traverse E, you try to append E to AP.
And you traverse F and you try to append F to AP.
Right?
And you are done.
Right?
So basically what it will do is in the next iteration, this index, since it is three, it
will come to this base case.
Now it will come to this base case.
And we'll check, okay, now we have reached the end of the digits.
So now all these, this, all these APD, APA, whatever we're being formed, we need to add
this to the design.
Right?
So the code is pretty simple.
The code is that this is the base case.
And if it is not the base case, if this index is still left, then your else would be this
## [32:30]
piece of code.
This piece of code.
I'm going to write the code.
Things will be more clear.
But any issue with the working.
So if you want to like quickly run me to run through the two, three case, we start with
an empty string, right?
We now tell you, okay.
At, so this is at index zero, right?
So at index zero, what are the possibilities?
Aha.
Okay.
So second.
At index zero, what are the possibilities?
## [33:00]
So at index zero, we have two.
So I will ask my map.
Okay.
What are the possibilities for two?
So map will tell me the possibilities for two are A, B and C.
And here I have an empty string.
Okay?
So now what I will do is I will, I will pass index one.
So all of this will be index one.
Right?
So the index one, right?
And A would be appended to this string form so far.
B would be appended to this one so far.
And C would be appended to this string form so far.
Right?
I'm done.
Now we come to this recursion state, which has a value of string form so far as A and index
as one.
Right?
From here, I will say, okay.
Now I have to check for three because index is one for this particular recursion state.
## [33:30]
Right?
So for three, what are the options?
I will ask my map and my map will say, okay, for three, you can have B, E and F.
Right?
So what I will do is I will call my next recursion state.
There can be three possibilities from here.
here and the index will be two for each of them right and d would be appended to a so my string
forms of our bad a if similarly for b it will be bd d df similarly for c cd ccf now i will come to
this ad ad will say okay what is the length what is the index two okay so my index my index is now
## [34:00]
equals to the length of the string that means what that means i have exhausted all the digits like
there is no i mean if i do and if i let's say this is right if i do digits two this will give
an index out of the exception right because the index two doesn't exist right i mean basically
you have run out of the string right we have done with the string computation so that means it's a
base case that means it will come here that means it will come here right so what does it do it adds
the result the string form so far to the result so if you have a global array it will add ad to this
result similarly when it comes to this regression state it says again it is two so we have two means
that it's a base case so add a similarly af it will keep on adding because all of them are indexed
so it will keep on adding all these to my result and i will be done now is this clear how this thing
## [34:30]
is working okay let me just code it out first so that would be an easier thing for you so i would
just to save some time i would just copy one piece of code this map wallet thing i have kept it because
this map wallet thing is very hard to code code in the sense it's very time-taking yeah this is just a
map that we have done so this map i will take it as a global variable which will be a basically a
character and a character in this case it's a character array if you want you can take a list of
## [35:00]
characters as well right this will be a map new hash map i'm taking this as a global variable new hash
map okay and also i will be making a list of string this result equals to new array list
right and i would be using this right okay the other thing is uh so this is done this is done
the other thing is i will write my recursive recursive function right so i will write public
void because it returns nothing record function let me give it a better name let me call it
helper right helper function um and this this this will contain two things as i said that uniquely
## [35:30]
identifies each recursion state one is the index and the other thing is the string that is formed so
far let me call it spsf string formed so far spsfsf string formed so far okay you can give it any
meaningful name that works okay right so now what i'm going to do is initially i'm going to call this
helper with my index right and index is zero right and an empty string because there is no string that
has been formed so far right and once this helper function is fully executed i know my result would
be populated right so i would return the result so i'm done the other thing is i need access to these
## [36:00]
digits right because this helper function would need access to the digits over here right you'll see
that later but now let's keep as it is so first i will write the base case so what is the base case
if my index is equals equals to my digits because i now you see that i need access to these digits
right digits dot length minus one sorry digits dot length in that case i know result dot add
the sfsf string form so far but wait hang on i need access to these digits but these digits is not in
this function so i also need to pass the digits to this function as well but remember one thing
## [36:30]
this digit this digits is does not this this may be a parameter to this function because otherwise i
won't be able to write there because this is because this function uh requires to access the
digits right but this digit is this digit parameter doesn't uniquely identify the recursion state
these two parameters uniquely identify the recursion state but this parameter doesn't uniquely identify
the recursion state because digits this this this digits is constant for every recursion state because
this is what this is nothing but the input this digit is just the input and it would remain
## [37:00]
same for all the it would remain consistent for all the recursion states right so we are passing it we are passing
because we need access to these digits in this in our code that's why you're passing it but don't
think okay the number of parameters for a recursive function is equivalent to the number of uh like
the number of unique parameters that uniquely identifies recursion state that's what i'm trying to get at
right these two parameters these two parameters will uniquely identify recursion state and not this one
and why am i constantly saying that what are the unique parameters that you know that uniquely identify
recursion state because later on when you would try solving dp problems and you would try to figure out
whether you're overlapping sub problems or not these parameters right that uniquely identify your
## [37:30]
recursion state will help you to like formulate that like to help you to solve dp problems because
because let's say in in case okay let's let's not get there but that would be too complex in case
you have attended first class you would be able to figure out but anyway let's let's come let's come
back here okay so this thing is clear right so we are passing digits and we are adding digits and uh we
have added the base case right cool if that is not the case we need an else now what do we need an else
what do we need in else in else we need that okay so we are standing at this index right so this give me this
would give me this two or this would give me three based on where we are standing right now okay cool
## [38:00]
now we now need the map because we need to know the possibility of characters right so we'll ask our
map hey map give me the possibility of characters for this particular key right okay let me just break
it down let me just break it down let me say key pressed is equals to business index now let me break it
further down and say okay care of possibilities possibilities which is an array is equals to map dot get
key pressed so based on the key pressed i get the possibilities of characters that i can add to this string form so
far right now what i'm going to do is i'm going to take each character i'm going to take one possible
## [38:30]
character that might have been pressed from these possibilities and i am going to call my helper
function to formulate to formulate my result but i will be passing digits this is straightforward
obviously index would be increased by one because i want to calculate for the next digit
right and i would add sf i will add uh my character's possible character sorry this possible character
to my string pomso far right and we are done right so if i go ahead and run this this should be good
it's the compiler okay this is character
## [39:00]
um okay uh this is not this is this is not c plus plus this is this is not that right next
okay let me see what is the wrong answer okay good that we touched on this case there's one wrong answer
that we'd uh okay so what happens now basically what happened yeah yeah but i need that now as well
lead code has gone pretty weird these days this ui has changed
## [39:30]
cool so why did you get a wrong answer we are getting a right answer for this and this but for this
right so for this the issue is that when we have when it is zero so what id happens is we call this
function right so we call this function with a blank string and index is what index is zero and it comes
to the base case first up and it says okay index zero zero is equals to what is the length of this
digit it is zero so it says okay okay this is the base case and i will add my sf sf and what is my
sf sf is blank string so it is my resultant output is coming out to me as this but in the question
they are saying no if the digits is there is nothing you just have to return a blank array here we are
## [40:00]
returning a black here we are returning an array which contains one element and that one element is an empty
string we can't do that so just to handle this particular case just to handle this
particular case what we will do is we'll just check if digits dot length is equals equals to zero we'll
just return result that's it that's all right so now let's run this and it is accepted and it is
accepted let me quickly discuss the time complexity and then we'll see what else we can do okay one
thing i think i didn't share the screen right did i share the screen oh very bad of me
## [40:30]
okay okay okay i think i have to go to the code again okay cool so what i did was i took this map
i took this map i created this map i take up took a global map right and uh i also created this global
array of result right then i created this uh digits uh so okay so then i checked just for this particular
## [41:00]
case right i checked that if the digits are length is zero then i'm just running an empty result right
then i'm putting this mappings into the map and i'm calling my helper functions and then i am calling
the i'm sending the digits right because this digits would be required over here so that is why because
you're accessing the digits over here over here so that is why you would require the digits right
but this digit is in no way uniquely identifying the helper class remember that these two are the
parameters that uniquely identifies this recursion state so i'm just checking for the best case that
whether it is in it is index.len then we're adding it to the result the string form so far otherwise
we are checking what is the key press that we get by digits.carat index then we are checking the
possibilities that we get from the map based on the key press and then we are traversing the
## [41:30]
possibilities and then we are calling the helper function with an increased index and we are adding
this possible character to this sfsf and we are done right i'm very sorry i would have been far
better if i was able to like show you the code when i was typing and explaining if it made more sense but
still which else condition this is the base case if the base case doesn't come then you come to this
else condition now when you have the else condition what happens first you figure out okay what is the
digits that what was the key that was being pressed how do you get that you get that from digits dot
care at the current index what i was showing you then from the key press you called you need to know now
## [42:00]
now you know that okay this let's say the three was pressed right so now you need to know what were
the possible what are the possible set of characters that can be that can be added to this sfsf right so
that you can get from this map because this map will tell you okay for three you have b e and f right
so that is that is what you're getting you're getting this character right so this this map is a
character of character that is that's what it points to so you get a character you get the
possibilities area so we are traversing the possible character from this possibilities area and we're
calling the helper function with digits this is constant and you're increasing the index plus one because now you want to
you want to calculate for the next step so that is my index plus one just try to visualize the recursion
tree accordingly and then we're adding this possible character to this string form so far
## [42:30]
that's it and this is one uh edge case that you have to handle because if you don't write this
case what will happen is you would run into a problem where for this particular case you would get
an array which has an empty string because why this is because this is because if you don't do this
what really happens is your digits length is zero right so you're calling this helper function and you're
passing a blank string over here so it comes here and it says okay index is zero so zero is equals
to digits of length is also zero so it will come here and will add sfsf and what is sfsf is a blank
string so your output would come out to be this your output would come out to be this but we want
## [43:00]
this right so what is the difference between these two it says that give me an array of length zero
and here you are given an array you are giving and returning an array of length one
and the only element that is being contained in array is a blank string right so that is why and
that makes sense right because if it's a like it's a blank uh digits then you have no
possibilities your size length of the array should be zero so that is why to handle this edge case
you are first checking whether the length is zero that this doesn't contain any digit at all in that case
just read on the blank area that is the result so quote here
## [43:30]
i explained the quote twice right i mean it's still not here let me run a poll
50 50 results are not very good
what are you not able to understand which part you're not able to understand are you not able to
## [44:00]
i wrote the code in ipad right i like write down the code i died on the code now the code is in front
of you which part you're not able to understand see this this is the base case right this is straightforward
this part is all about so let's say what is this part so let's say when you had two right
when i had this string ad so let's say for this uh two three or let's say two three four let's say okay
so now when you are at ad that means what you are at index two that is why your string form so far
has is it has a length two right so index is two right so now you know from ad your string form so
far is ad and your index is two that means at your next date you have you have to pick uh next day you
## [44:30]
have to see what are the combinations for four so what you have so so for that so for that first you get
what is what was the key pressed so you get that which from digits dot carrot two right now what
you have to understand for four what are the possibilities that you get from the map so from
four it will give you ghi right so it will give you ghi so now you know okay from ad i can form adg
i can form adh i can from adi how do you get that so you basically got ghi from in this character
possibilities that you got from the map right this this returns you this you get this in possibilities
array you're traversing this possibilities array and all you're doing is whatever string that has been
## [45:00]
formed so far you're adding the possible characters you're adding g or adding h and you're adding i
so this is and you're passing into the next recursive function and obviously index will be plus one because next time
now the length of the string has increased right it's into the string forms of parts increase so
obviously you have to do index plus one and next time there was some other digit that was being
pressed now it would be from here from adg you would try to pick what you would try to pick
five right and for five you will have jkl so from adg you will either have a dj a d g j a d g k
and or a d g l is this clear
is this now clear let me run the poll again
## [45:30]
map code is this right there's nothing i'm just putting hard coding the values i'm just putting
for two these are the possibilities for three these are the possibilities for four these are the
possibilities this is all what i'm doing now 80 percent say things are clear but i
at least try to participate in the pool guys i see 95 participants but only 58 responses so at
## [46:00]
least try to participate in the poll that will help me understand whether i've understood things or not
please write down the code in sorry please write down the questions you have got in chats because i
want you to understand this question really well it's an easy question there's nothing much to it
but if you don't understand these questions it would be very hard going forward to understand recursion
i have not gone into the time complexity yet
no that won't take extra time you can do that but why would you want to do that
## [46:30]
why would you want to do that inesh it doesn't make sense
why would you want to make a string and then do a carat a i mean
mamad this will this will come with more tolerance or experience right whenever you have to find out
all the combinations and stuff then you automatically would know you would use these
recursions i can solve this problem without using recursion as well iteratively but i'm not going
to tell you these guys tell you these things right now these are fancy stuff so just forget it
there is a concept called tail recursion it says that uh uh the recursive problems that can be solved
## [47:00]
via iteration those recursive problems are called tail iterations and the way to identify that is
if your last uh line of the recursive function uh if you're if you're if you're wherever you're calling the
recursive function if that is the last line of your recursive function so in this case you're calling
helper at the last line of this helper function then it is a tailed recursion which signifies that this
code can be written iteratively but that is not the point of this class we are trying to learn recursion
so there would be a lot of problems where you won't be able to get away with recursion but yeah
## [47:30]
i've shared the full code in chance one thing as a homework for you try to implement this problem
using string buffers and try to read about string buffers
because string buffers if i had used string buffers here that would have further enhanced your performance
not time complexity engineering but performance i don't know whether i have a string buffer video on
my youtube channel let me see
i have a video on string immutability
## [48:00]
but yeah you can check this video if you want but i'm not sure whether
this is a nice video on java strings you can check it out but yeah the homework would be to implement
this problem using string buffers take this as a homework obviously to implement this problem with
the first one the second problem would be instead of passing this string this is this string you should
pass a string buffer that should be a homework and you also read why string buffers are important
thread safe i mean why are you complicating stuff why why why we're complicating too complex concepts not
## [48:30]
required right you don't need to know this because they're not related
see i mean don't fall for names you'll get more intimidated okay any doubts with this any
doubts the code any doubts the post guys is the last chance to raise any doubts
main class how helper is working if you're just calling the helper that's it this is the starting of
the helper okay um let me shift uh just put the doubts let me try to solve it one by one
## [49:00]
okay so one question was like what was that helper right so in the main function you are calling helper
now try to keep the code sorry i've given you the code try to keep the code and understand right
in the main function i was calling what digits index plus one and this blank string so remember
## [49:30]
this this is what we are calling in the main function right so remember we started with a
blank string and then we were checking key okay from here you can go to whatever the first let's
say two three four in case it is two right so you can pick for two you would check the map that
map will give you a b c so you can apply a or b or c and this a b or c is being appended to this
blank string so in the main the main is all about this recursion state main defines this recursion
if you want to understand that way what is the other doubt
can i explain one more time when to use recursive function when to use recursive function okay
when you have to find all sorts of combinations probably then like you will figure this out this
## [50:00]
is not like there is no one general solution to this one iteration code forming a string adj returning back
okay so you are saying that i have a dj okay and okay so that means this index is three and the keys would
be two three and what is j what is there for j j is let's have to check what is here j is five right
## [50:30]
two three five and now you're saying what you're saying key
okay so you're saying that i will what if i add one more number right so let's say again i have a
two right so my index will be two index would be three right because yeah if i'm here my index would
be three right so three then i would get the digits first i will say what is the digit that was being
pressed so that i would get from digits of three so that will give me two that is the i know that what
that is the key being pressed okay now from there i would get okay for two what are the combinations
that i would get that i would get from the map so i will just do map dot key pressed right that will
return me a character area of possible characters so in this case this would be a b and c so i know so
## [51:00]
what i would do is i will call my helper function with an index plus one that is index will now be
equals to four and the possible combinations can be i will call for a d j a a d j b and a d j c now
i will go here a d j a right and now when i go to a d j a uh it will say index is four and my length
of the string is also four so it will add this to the result similarly this will this will also be added
to the result and similarly this will also be added to the result now you're saying now if i come back here
okay now if i come back here to understand this check the code check the code once in the code
and you have the last line that is that when you're calling that helper function right after that is
## [51:30]
there any code there is no code right so it will keep to see that so there's no code no code will
be executed it will keep on returning and at the end it will return get it on to the main function
when the helper was called and from there it will exit and it will return the result that's what will
happen so ideally if you want to know understand how it is happening so a d j a d j will call a d j a
right a d j b is not yet called right because you're running a fault loop here and in the first
fall loop you're running a fault loop for the characters a b and c so first you get a so you
append a and you call for this recursion state now this recursion state will see okay uh i have
reached the base case so add this to the result now it will come back to a d j and then you will run
## [52:00]
the helper function for b so then this recursion state would be called and it will be terminal state
so it will add it to the result and then it will return back to a d j then it will again it will
call for c right because the next fall loop is c uh so next character is c so it will call a d j
and it will call this recursion state whatever it is and then it is going to add it to the
result and it will come back to a d j again and now by this time this fall loop would have
exhausted all the possibilities so it will come out of the fall loop and if you come out of the fall loop
you see there is no more code so it will return to the function so it will return back to the function
which called this right which will call which called this ad and similarly that function if
so let's say this state if it has more possibilities it will go to some something someplace else for
example it can go to adk or adl or whatever is it and then those will be executed and uh yeah
## [52:30]
that's the way it will work but yeah don't go into too much of depth just try to pick one particular
recursion step again again you're going to make same mistake that i just told you not to do pick one
recursion state and try to do the write a recursive equation based on this particular recursion state and
formulate a base case that's it you will be done you don't need to do okay uh what adj called this
then this called this then this called that adj a dj cookies gonna call us nick is for call
kia is called kia fita kia so things will get messed up that's not the way you will learn recursion
okay cool let's look at the time complexity be very attentive because finding a time complexity for
## [53:00]
recursion is something that interviewers would ask you invariably because they also know it's a pain
point for a lot of people to understand right so i will show you a trick see you have these digits
right you have these digits so in the so for two you have three possibilities like from two you can
have three branches right because two is what a b c three possibilities so from two you can have three
branches here you can have three branches here you can have four branches right and this is like
the length of the string is three consider the worst case because we always talk about time
## [53:30]
complexity we always consider the worst case time complexity what can be the worst case what can be the
worst case see for two you have three possibilities but for seven and nine you have four
possibilities so it can be a string where you have seven seven seven or a nine nine or a combination of seven
nine seven in this case in this each of these cases you have four possibilities right right so now you
have to figure out how many so whenever you're trying to find out a time complexity of a recursion
recursive problem you first have to ask yourself hey how many recursive states are possible how many
recursive states are possible how many unique recursive states are possible and the answer is very simple
## [54:00]
answer lies here answer is four to the power n because at worst at worst you can have four possibilities
right if you have a combination of sevens and nines or only sevens and nines because each of them has four
possibilities and if the length of the string is three so it is four into four into four in this
case it is four to the power three if you want to generalize it the total number of recursion
state is four to the power n right now the next question is okay in each of these recursion states
in each of these recursion states what i am is there anything i'm doing so just check the helper
function for that because your helper function code is identifies runs for each recursion state right
## [54:30]
so now inside the helper function just try to understand what are we doing we are checking a base case
which is uh basically um okay we are trying to find out a digits dot length so that is o of n
operation but uh we can uh if we just hard code so let's say if we are like uh don't do this dot
length and we because since it's a constant value if we store this this is not length in the global
variable then we don't need to perform this check right then we can use the global variable so this
is going to just you know that right you can just optimize it and apart from that what you do
are trying to get uh the you are using a map which is a constant operation and then you're trying to uh
run through a fall loop but this fall loop we know at max can be of value four which is a constant value so and
## [55:00]
otherwise what i'm trying to say is inside the helper function whatever we are doing that is all
constant that is all constant right so therefore you have four to the power n possible recursion
states and you're doing constant operation in each of these possible recursion states so your time
complexity comes out to be four to the power n that's it so again whenever you're trying to calculate
recursion always remember what you do is you have to see okay what is the what is the number of
recursion states possible in this case is four to the power n and inside each of these recursion states
whatever what i'm doing what is the complexity in this case is one so it's four to the power n that is
## [55:30]
that type obviously and how do you come up with this four to the power n a very short trick that i use
is i say okay what from one particular recursion state what are the maximum branches that are
possible in this case the maximum branches that are possible is four because we saw for seven and
nine there can be four branches so therefore that will be that will be the maximum branches that are
possible that would be the base right and to the power would be the height at till what depth it
will go till what depth will go right so it will go till what depth till the length of the string so
b to the power d is what the general equation is so in this case the maximum branches possible is
four and the depth of the tree will be given to the length of the digits that is why it is so this is a short
trick so if you understand this things will become very easy i was once asked a question in that way
## [56:00]
whether they try to bamboozle me with asking the time complexity of the recursive equation but i just
use the simple trick and you know what the time complexity for that was it was o of six to the
power n o of six to the power n into n something like that because i don't remember the problem
what is the recursive problem and they and they are the interview smock and they asked me okay now
tell me that i thought i won't be able to figure it out but i figured it out very quickly and he was
surprised because you know because he has probably seen that candidates find it an issue face an issue
to figure out like what is the time complexity of a complex recursive equation so this is the trick
all you have to do is ask yourself what is the number of recursive states possible the number of
recursive state possible is what is my what are the number of maximum branches from a recursion state
## [56:30]
that can happen that is in this case it's four right maximum branches raised to the power the depth
of the tree right so that is that for the trees what in this case it's n it's it's uh it's four to
the power n right n is the length of the digits right into what i'm doing in each of these uh recursion
functions in each of these states here i'm doing nothing if i was doing n operation it would have been
four to the power n into n right anyway and what is the space complexity the space complexity is
o of n because i told you that recursion maintains a call stack and this call stack will at max run till
in at one at maximum instance of time the call stack will contain zero to index where in maximum index
## [57:00]
value can be digits dot let right so if you just go back here you see at a particular time so if you
just go back to this problem at max the call stack will contain a then ap then apd and then you are done
right so it will contain this part so at max your call stack recursion stack will contain o of n
that is the length of the string so that is why you also need to consider that and your space
complexity is open and your time complexity is over four to the power n is this thing clear
## [57:30]
time complexity is clear time is very important
no i mean mahmad if you can find a better solution let me know
obviously how can you do it better than four to the power n because the number of answers would be
like you have to check all the possibilities right
let's see but this is two very important things we learned one is uniquely identifying a recursion
state and why it is important second thing we learned how do you easily calculate the time
## [58:00]
complexity of a recursion recursive equation this is very important this is very important a lot of
people fails to do that do this then completely lose it when they try to find out the time complexity
of a recursive equation but this formula what i just told you b to the power d into the individual
time complexity of a particular recursive function this will give you right
cool we have don't have much time we have 30 minutes i had another problem in mind
but this problem i'm sure you will be able to grasp in 30 minutes
## [58:30]
that's all doubts uh or any any doubts that you have because i don't think 30 minutes this problem
would make sense
yeah we will look at the problem but uh let's clear a few doubts if you guys had or anything
i don't want to get into bitwise manipulation right now you guys would make a meal of it then
bitwise manipulation recursion
okay the next question which i had in plan for you i will again explain in the next class probably
that is nothing but uh you're you're given a nums array right and uh it's very simple actually the
## [59:00]
question is very simple you have to find all the permutations obviously this is a very quick question
like question is easy solving this is tough you're given an array right and you have to find all the
permutations so what are the permutations that can be formed one is one two three itself again then
is one three two and remember permutations and combinations are different in a way in combinations
i told you the order is important in permutations the order doesn't matter see
one three two three comes for two but here he comes after two so the order so if it was a combination
this would have been wrong because i told you that in combinations order matter but in permutation
## [59:30]
order also doesn't matter right and that makes it even more challenging to find write the quote for
permutations so one two three one three two then you have what then you have um two three one two
see order is not important see two one three and then you have uh three one two three two one yeah
so so we know that if you have n uh this you have learned in class 11 12 you have n numbers number of
permutations possible is n factorial so if you have three numbers in this case number of permutations
possible is six you see one two three four five six okay so obviously you can understand one
## [60:00]
thing for sure that there will be o of n factorial states or the complying complexity will somewhere
be around o of n factorial now if someone tells me that's inefficient that then it is i'm sorry i can't
tell because if you have to find out all the number of if you have to find out all the permutations
then you know according to formula for n it is n factorial right it's very simple so yeah time
complexity will be somewhere on o n factorial that's a hint straight away but how do you solve this problem
how do you solve this problem how do you generate all the permutations right so let me give you a quick recap quick
uh if let's see if you can solve this right uh this will take a shot at it and if you're able to
## [60:30]
solve it otherwise you will see nice so the idea is that let's say you have a one three one two and three
right so now the idea is basically that you have to okay i'm uh i've given you the link for the data
combinations now yeah okay okay yeah so the idea is that trying to solve it in a recursive way because
again you have to generate like all the things so you have one right and you're standing here you know
at one and you're standing here and you're saying okay give me all the permutations for two and three
## [61:00]
so this is so you're trying to solve the permutation for one two three right this is a bigger problem
this is the actual problem of the bigger problem you're trying to solve and what you're trying to do is
you're trying to break down so again this is the actual bigger problem that you're trying to solve
where you have one two three okay understand this so now in order to solve this bigger problem you're
trying to breaking it into smaller sub problems the question is all about that so in one of the
smaller sub problems what you're saying is okay one will lie here one will lie here what are the other
elements two and three so now one is saying dude go and find me all the possible permutations for you
## [61:30]
guys that is two and three i don't care how do you find it that is that is you have to find but what
i would do is once i know that what are the possible permutations of two and three which is in this case
two three itself and three two i will just append myself to it and i will get all the permutations
with where one where i am the starting element so i've got two permutations right this is one thing
second is another state would be okay now i would swap one or two basically and i will say okay
two is my starting element so since i've stopped two and two i subtract two and one and two is my starting
element so i will now say okay i'm left with what one and three so now i will again tell now two will
## [62:00]
tell two will tell one and three just go and find the number of permutations between yourselves i don't
care how do you find that what i would simply do is i will just append myself to all the permutations
that you come up with which is in this case one three and three one so again with keeping two as the
first element i have got two more permutations the last one will be i will swap three and one the idea of
swapping is i want to bring each element at the start i want to bring each element at the start and
what i'm saying is okay now you've got two and one so three will now say get all the permutations
between yourselves i will i don't care how you find it i will just append myself to all the permutations
## [62:30]
that you guys get and i get myself so the idea is so idea to solve this problem idea to solve this problem is
that bring every number for a particular recursion state bring every number at the start by swapping
the value with the first element right so this is one so what i will do is i will say okay
first strap one with one i mean i will be the first right and get me all the possible permutations
for two three and i will just append myself device okay i mean either i will append or i will do
something with it right i mean that's that's fine i mean i can append on that that is that we will
## [63:00]
take care of how we do that again now i say okay bring two at the start okay bring two at the start
and i can do that by swapping the first element with two two's position and then find out all the
permutations for one and three find all the permutations for you guys and what i will do is i will simply
append myself to all the permutations that you guys generated and i will have an answer where i am the starting element right and then again i will say okay
bring like make three as a starting element right and get all the permutations and then i will append myself
the permutations that you guys in it so the idea is at each recursion state i will try to bring all
the elements to the starting element and try to make the recursive call to make get the permutations for
## [63:30]
all other elements now i'm very sure in spite of telling you that hey don't get into this two three
don't get into this one three don't get into this two one you would still ask me how this two three
is working because you would be curious so let me answer that question how this two three would be working
so now we have two three state this is also state right because this state is dependent on two three
right so now let's see how two three is working so what it will do is i will follow the same approach
i will say okay two as the first element give me all the permutations for three and bring three in
the top start and give me all the permutations for two and what i would do is all the permutations for
three is three itself so two three i will append two to three and i will append three to two and that
## [64:00]
will give me two three and two two three two for this particular two three right so working for sure
similarly this will also work so the logic that i had for this the bigger problem right is working
for all the sub problems that's how recursion are if you get the right recursive equation it works for
all other recursive states right so the idea is solve for the right recursive equation for the bigger
sub problem and use the results of the smaller sub problem and try to build and invariably the other
recursion states will also work because the formula is the same now what is what is the base case the base
case is when you have just one element let's say when you have just a three in this year three and two you know for one
## [64:30]
element there is only one function and that element itself is the answer so you just return three
that's it so your base case is when you have just one single element you just return it that is a
permutation right and uh uh yeah so that is the thing right is the basic case then you just return
it right and uh if you don't have the base case uh if you have some other case where you have two
elements or three elements or four elements just try to bring every element at the start right by swapping
it with the first position and then try to call the recursive function for the other the remaining
part and that would solve right is it is it making sense is it making sense i mean
## [65:00]
everything won't be clear but is it making a little bit of sense
so what i'm going to do is i'm going to say okay add every for the bigger problem for the bigger
problem if it's one if it's one two three four let's say it's one two three four what i'm doing
is i'm saying okay this can be divided into four stages why four stages because i have to bring there
are four elements i have to bring four elements to the stuff right so what is happening is i will make
## [65:30]
one in the first as the first element and i will say calculate the permutations for two three four
then you're trying to calculate the permutations for one two three four and this permutations of one
two three four is taking help so your permutation you're calculating the permutation of one two three
four so you're taking first you're taking help of permutation two three four because what you will
do is you will append one to this result right second what you're doing you're saying okay now let me
bring two let me swap two and one and let me bring two here at the first and then let me take the
permutation of one three four so what you're doing is you're depending on another element where you're
saying two is the first element so i'm depending on permutation of one three four next what you're
doing you're bringing three you're stopping three and one right so you're saying three bring three
## [66:00]
here and do a permutation of two one and four or one two one right similarly you will depend on four
well four will be the first element you're saying i will depend on permutation i will add
the all the i add myself to all the permutations that you guys generated for two three and one that's
it that will give you the permutations of one three four now don't go and ask that how this is
calculated how this is calculated because this is calculated in the same way this is calculated
right under the base cases when you have one element just read it clear i think 87 percent is clear
which is very good so let me quickly jump to the code i still have some time this time i will share the
screen i don't i won't forget to share the screen okay let me write the code okay the code is actually
## [66:30]
going to be more simple okay uh the code is going to be very simple it's going to be very
straightforward right so what i would do is i would create a list of lists because this is my answer
so i would create a global array uh this is the result of the permutations
this should be global so let me make it global that will be helpful
now what else the permut function is there so what do i need to pass in the permut function uh i need to
## [67:00]
pass the index right so i cannot use this function because the index is going to be important that
will you need to identify my recursion state so i need another function let me call this a helper okay
and this will be an avoid function so let me call this a helper but i would be passing this num
study because i would have to like use this number and i will pass in this index because
index is going to be important now otherwise how would i know that where do i stand right so let's say
uh my so let's say my permutation when i'm doing permutation of one two three four let's say
## [67:30]
right so at this stage i am at index zero right so now when i tell key okay calculate for this two
three four calculate for this two three four that means so one two three four will depend on
two three four right one of them will depend on two three four so i have to increase my index to
one so that will not okay i have like again two three four will again go and depend on three four
somewhere down the line so at this stage the index will be two right so i have to keep on increasing
the index so that will uniquely identify my recursion state right so now first base case
so if my base case if my index is equals to equals to number nine minus one
## [68:00]
right this is the basic that means there is only one left right so in that case i know that whatever
the resultant array okay let's let's we'll see this here we'll see this later let's come to the s
we'll do something in the base case right we know that when you get the base case you will just
return the uh answer right okay so now what we are doing is we're trying to bring all the elements
at the starting position so what you want to do is and i is equal to index
i less than nums dot length till the end of the array and i plus right and that is why you need
## [68:30]
this index right so i'm going to bring every element at the starting position right and what i would do
over here is i would try to swap nums i with my index that's what we're doing we're trying to bring
every element at the starting position and what is the starting position the starting position is
noted by this index so here when we call this helper function it would be zero to start off with
right then it will be one because it will grow right then i'm going to call the helper function with nums
and index plus one obviously now one thing to note that now now this is an important thing
let's say i have one two three four okay now what i did first i pass zero right so i start zero
## [69:00]
with zero so i now so my array looks like this because i'm passing nums now so my array looks like
this so so so when when i called permute for this array right like when i called permute for this array
right um let's not okay so i called permute for index one let's say how does my array look like
my array looks like my one is the index right so my array looks like one two three four okay and this
index is one so it denotes that okay do the calculation the index is one right so it is saying okay consider
## [69:30]
this array right because this is fixed right so now let's say again it will also depend on
permute of one again but this time since i would be bringing two since i would be bringing two at the start
so this will this array will look like two one three four right so there are two things which are
uniquely defining their recursion state one is what is the content of the array and what is the index
in this case the index both is one but you see the contents of the array are different and what does
this one denote it is okay now two is at the start don't consider it consider this array consider
from index to n that is what we're doing right we are considering from index to dumps dot length
## [70:00]
right so you're saying okay now calculate the permutations for this calculate the permutations for this
right similarly it will also depend on it also depend on permute of one that will
and the array would be what array would be three will come first right so three would come first and it will be two
one and four right so now it will be saying okay calculate the permutations for this two one and four
similarly similarly permute of one again and the array would be again now four would come first
right and the rest of the array would be two three one because i'm stopping four with one so if you're
saying the one means just calculate for this array similarly then you're right here right this will
## [70:30]
depend on what this will depend on your permute two right permute two and your array would be
for the first one it is one two three four so it is saying calculate the permutations for this three four
get it then also it will also depend on then what you would do is so it was calculating for two because
two uh two was started with two itself right we'll try to bring three at the start of the array so it
will now be one three two four in this way right so don't get into like two intricate details otherwise
you would end up confusing yourself so that's why i'm not getting into but this is how it is working
so now one thing to note over here is when you swap nums of i with index right so basically
consider it come here and now you're calling permute of one with one two three four fair enough and now let's
## [71:00]
say you have calculated the permutations for two three four because after you come back from this helper function by this time
you know you have calculated all the permutations for two three four right and you somehow added this to
your result you've added this permutation to the result in the base case then we'll add the result
you haven't added it yet but let's say we have added the result right so what i'm going to do is
i'm going to simply put i'm going to create a list of integer
permutation one permutation you have a list
and i'm going to say okay for int x from nums then what is the configuration of nums because whatever
## [71:30]
configuration of nums is now that is one permutation because i've kept on swiping stuff
right so permutation dot add x right and i will add it to my result permutations permutations
dot accommodation so what i basically does is when it reaches the base case it simply knows that okay
this current state of the nums is one permutation so i add the permutation to the permutations right
so now coming back to one two three four when i call this permute one function where it will call
where it will find the permutations of two three four right i know that keeping one as the index
keeping one as the first position i have already added to my result all the possible combinations
## [72:00]
where one was the first element in that permutation right now second was two so i swapped two i come
back here i swap two with one and now i know okay keeping two as the first element once i'm come and
say return from this helper function i have added all that is all the permutations where two was my
first element right now i need to bring now i need to swap three right but there is one thing that
we need to consider here before going to this next state we have to again bring this array back to its
original state why am i saying so is when i had one here right that was the original part so now
## [72:30]
initially one was swapped with one and there was no home right now you are swapping two with one so
you're swapping two with one and then you're calling this helper function where you're saying okay
now i have two at the first starting position calculate all the permutations for one three four
and you will have the result when you use the terminal state fair enough now you come back to the
helper function now you have to bring three at the start but hang on you have to first before doing this
before performing the swapping operation you have to return this permutation into this original state
which was one two three four right otherwise it would be inconsistency so that is why what you
would do is you would again do this whatever you did in the first line whatever you did here you
## [73:00]
would do it here this is basically what you call backtracking backtracking is nothing but it's
restoring like you call the recursion you make some changes to the array then you call the recursive
function calculate the possibilities and then you backtrack and you bring back to that original state and
then you calculate for the next recursive state so here it was one two three four that's fair then you had two
one three four you start two right but before before before calling for three two one four where
you are bringing three to the start first ensure that you are bringing two one three four back to
its original state that is one two three four and then call this and then let's like okay
## [73:30]
three is the first element calculate all the permutations of two one four fair enough
then before calling this before making this four two three one ensure that okay i have to
restore three two one four back to my one two three four how do i restore that just do a reverse
operation so you swap one and three now swap one and three again and it will get back this again
and now try swapping four and one right because if you don't do that there would be
inconsistency and it would be two wrong answer so this is the entire concept of backtracking it is
recursion but in backtracking what you need to do is before after so you make a change you make a
change to the array then you call the recursive function and then after coming back from the
recursive function before making the next call before making the next helper call make sure that
## [74:00]
you restore restore the array contents to the original position where it was right so this is what
backtracking is and here we are done with the code we'll just return the permutations and i think
we haven't missed anything i think we should be good yes let me check the code ones i think
we are good yeah i think we are good okay let me run this oh i think we miss the swap functions
i think this code should work yes yeah let me run this yes accepted submit accepted okay time
## [74:30]
complexity told you o of n factorial right because there will be n factorial recursion states and in
each of this n factorial i am doing i'm running a fall loop which can be o of n so the time complexity
comes out to be o of n factorial these are the total number of recursion states possible into n because
in each of these recursion states i'm running a fall loop that can be max right and what is going to be
the space complexity the space complexity is going to be the this list of lists right because you're
storing this that is also this of n factorial into n cool space the code let me know if you have any doubts
## [75:00]
we delve into backtracking it's hard but you will get it you will solve more left tracking problems
next day backtracking will actually make your recursion thing more stronger
practice this problem guys if you don't practice these problems i will send you one practice link
## [75:30]
i had made a video i guess so try to practice these problems i will share this video backtracking
go to this video description or watch this video will find you backtracking questions try to solve as much
as you can and i think we'll solve few more problems next class
in this question you need don't need to follow that approach it's very straightforward it's over
n factorial because you know the number of factorials is over n factorial
## [76:00]
you can think in that way also you will come up with the same crop solution but it's pretty straightforward
come on i mean n for n integers n factorial is the number of recursion is possible because
n factorial is the answer right i mean if n factorial it's mathematics right so that is its own n factorial
right so n factorial states are possible and for each of these n factorial are doing n operations so
let's go ahead and break back
uh okay okay i saw a couple of texts uh
## [76:30]
uh okay i got your message
projects to make in java uh this is like again i have youtube videos on these so like scam scheme to the
youtube videos on my channel you'll find most of these questions already answered uh you don't
still don't find answer then text
can't copy code from chat okay i mean someone will share it uh
## [77:00]
yeah understand understand the approach at least i mean it's fine if you don't understand the coding
now i mean you will get in more problems just all come on guys just solve one two problems
that's it like i solved around 10 15 problems around the same so at least i'm saying so obviously
things will get better yeah i mean uh akash or whoever is there i don't know like please upload
to the video
i think you're right okay cool i think we're almost time so make sure to practice these problems also
look at the string buffer thing i've also shared a youtube video with you guys where you have a
## [77:30]
final list of homework problems you guys want to take it that way again i will share that video uh
just take a note of it practice the problems from there if you can and the next class you're going
to solve a couple of important backtracking problems and then you'll see what you can do in the next
class based on uh wherever you guys stand because this is an important topic so yeah that's it guys
cool thank you good night stay safe bye next class on monday so i think you guys are pretty much
you have a long time right so just try to practice these questions uh there are a lot of questions
there try to practice the question and uh we'll see in the next class and we'll solve some backtracking
problems on the question make sure you come revise with this class otherwise it would be very hard to
catch the next class because we are going to solve hard problems in the next class radinamines and all
## [78:00]
those problems are probably we'll see what problems that is like suit us but those are very important
n queen problems but n queen is not an ask in interview so i'm not sure whether we'll solve n queens
n queens is not really asking you so you can just keep that we'll focus on interview problems we'll see
good night thanks good night bye
## [78:30]
you
## [79:00]
you
## [79:30]
you
you
you
you
you
you
## [80:00]
you
you
you
you
you
you
## [80:30]
Thank you.
## [81:00]
Thank you.
