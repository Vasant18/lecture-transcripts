# DSA (1) | Problem solving on Recursion (1/2) | 13/05

## [00:00]
Hey everyone.
Let me know a couple of things whether I'm audible and also whether you can see my screen.
## [00:30]
Okay, cool.
Is my screen sharing visible now?
## [01:00]
Are we good to start?
I can see a couple of people joining in.
Okay, so a couple of things.
Good evening, Prajwal.
## [01:30]
Basically, I mean, I had a talk with Harikrath after last day's class.
So I'm going to teach everything from scratch.
So don't worry about it.
But the reason, since I don't know much about your background, right?
And I want to understand where you guys stand.
And since I received a very positive feedback for the last recursion class where I felt that
you guys were able to follow and understand the things that were being taught in the class.
So that's why I thought, okay, let's continue with recursion for a while.
And the other reason was being a lot of people, a lot of you guys are wanting to ask for recursion
problems to practice, right?
So that is the sole reason I've kept this class as an extension of the last class where we would
## [02:00]
be solving a few recursion problems.
And also at the end, then I'm going to discuss with you guys that whatever you guys feel comfortable
with that you should start, whether we should start directly from the scratch or we should
continue with recursion for a while.
Because see, when it comes to recursion, there are multiple topics you can get into, right?
So you can get into trees, you can get into DP, you can get into sorting, a lot of things
because recursion is basically the crux of data structures that I've got.
So many things can be done and taught.
So I wanted to see that how comfortable you guys are going with recursion.
And based on that, then we can, I will figure out a structure that we are going to follow
in the next couple of months and then we will see.
## [02:30]
I mean, it's fine.
At the end of the day, it's all up to you and I'm more than comfortable to keep on changing
like the structure or the classes, right?
Based on whatever is required, right?
From you guys.
And the other thing is the language.
So again, as I said in my previous class that this is a data structure and algorithm
class, right?
So don't worry about the language.
I would be mostly coding in Java, but that's completely fine because one, I would be going
through each and every line of code so that you understand what I'm doing, right?
So next up, if you want C++ or any other language code, I can give it to you guys as well offline.
Or what you can do is you can volunteer to, someone can solve that same problem in C++ and
## [03:00]
share it with others.
And that way you can also, you also get to practice the problem after the class and it
helps others as well.
Alternatively, if you want me to code the solution in 2C languages, I'm also okay to do that.
But personally, I feel that would be a waste of time because if I start coding in 2C languages,
I mean, I could have better utilize that time to like discuss more problems in that time.
So that would have been more beneficial, right?
Because at the end of the day, it's all about understanding the patterns.
It's all about understanding that how am I approaching a particular problem?
How am I developing the intuition?
So it's all about learning that art of problem solving, right?
Language, anyway, won't matter.
I am repeating it again because I have given multiple interviews throughout my career, right?
## [03:30]
So I know that at the end of the day, when it comes to DSA, C++, Java is all the same.
And for each of these problems, these are not problems that I'm making, right?
So these are the problems that are already there.
So you can get solutions easily, right?
So it's all about how are we approaching the problem?
How am I approaching the problem?
And how am I coming up to that particular approach, right?
And how am I finding out patterns in that particular problem, right?
That, hey, in this problem, I would apply backtracking or I would apply DP or this is like a counting sort problem like that, right?
So these are the things that needs to be learned.
And these are the things I want to prioritize more on rather than language.
Just for the sake of coding, I would code in one language, preferably Java right now.
## [04:00]
But if you want it in C++ also, I can also code it.
But I personally feel it's not going to be worth it.
So what I would suggest is, I discussed the algorithm, right?
I would teach you the code as well in Java.
Then someone can volunteer to share the code in C++ and you can take it up from there, right?
If you are comfortable in C++.
Yeah, thank you, Akash.
If you're volunteering in Js, that also works.
So, yeah.
## [04:30]
Thank you.
## [05:00]
So, that is fine.
Because I think at the end of the DC, if I'm discussing the problems, I'm writing the code.
After the class, I would highly recommend you guys also have to go and you also go and solve
the problems on your own.
Because that is recommended, right?
Otherwise, you would forget the problems in two days, right?
## [05:30]
But at the end of the day, you have to go and face the interviews, not me at this stage,
right?
So, that's why you have to go and solve the problems in any of your preferred language.
And then you can share it.
Even after that, if you have issues with the coding part in any particular language, let
me know.
I will take it up in the next class.
I am there.
What I want to say is it's not that I'm just teaching in one language and then I'm just moving
on to the next problem.
It's not going to happen.
I am definitely there for you guys.
But I want to better utilize this time.
And again, I want to reiterate this that at the end of the day, it's all about problem
solving.
It's data structure and algorithms.
Language is independent of this.
So, DSA is very much language agnostic.
## [06:00]
So, don't worry about language, right?
If you are able to understand the algorithm, you would be able to code it out in any language
of your choice.
That's fine.
There are a lot of resources available for it.
And if anything doesn't work out, nothing works out for you, I'm here to help you out
with that.
Cool.
So, we have picked up a couple of three problems for today.
So, we will start with those problems for today.
And then we'll see where we stand.
I am not going to keep the pace very fast, honestly, because since it's beginning of our sessions
## [06:30]
and I'm here to understand how you guys are coping up to these topics and problems.
So, we'll slowly increase the pace, right?
As soon as I get to understand you guys.
And yeah, I mean, once we understand where we stand, then we will figure out the structure.
But rest assured, I'm going to start this entire DSA session from complete scratch, right?
Considering that you know any one particular programming language.
Cool.
So, are we good?
I mean, in the last session, we discussed recursion.
So, this session is all about solving recursion problems.
## [07:00]
If you were not in the last session, that's also fine.
You would still be able to cope up.
I believe I would try my level best.
But yeah, definitely, guys who had attended previous session, I think it would be definitely
beneficial to you, right?
Cool.
So, let's start then.
So, the first problem that we are going to discuss today is what I call the, I mean, this
is the Elite Code 17 problem.
So, just take two minutes of your time to read to the problem.
And then we will discuss the problem.
And then we will code out the solution.
So, yeah.
Just take two minutes of your time.
While I'm just a bit over.
## [07:30]
Rahul, I cracked a Google interview in Java.
So, I had given interviews in C++ as well.
But I would prefer Java because once you get in the industry, Java is more widely used.
Especially if you want to get into the big tech MNC companies.
C++ is also used, but not as widely as Java.
So, anyway, you have to learn Java, right?
I mean, you cannot get into any big tech company without knowing Java.
There are especially companies who has dedicated rounds on Java.
Like, for example, I cleared Goldman Sachs because I was good in Java.
And they had dedicated rounds on Java, right?
So, especially these bank companies like JP Morgan, Goldman Sachs, you know, they focus
## [08:00]
a lot on Java.
So, I think you have to anyway know Java.
I mean, yeah.
I'm not saying it's compulsory.
But, yeah.
I mean, it's good to know Java especially if you want to get into big tech, right?
Into these bank companies because most of them are using Java.
So, yeah.
But I am not discouraging you to, you know, do it in C++ or Python.
Not at all.
Because I would still maintain that they are language agnostic.
And even I cleared my Amazon interviews mostly with C++.
So, it's fine.
Later on, as I went along, I got experience.
I used to give interviews in Java mostly because I was out of touch with C++ understandably
because it was not that used in the industry.
## [08:30]
At least in the company that I work for.
Both are important sort of.
I mean, OOPS is important in its own way, right?
And DSA is important in its own way.
But DSA is more about data structures and algorithms.
There are two aspects.
Data structures is widely used in the industry.
Algorithms are not really used in the industry.
I mean, they are used in the industry.
But 99% of the time, you are not going to get any chance to work on core algorithms
because there are research teams that are already doing it out for you.
But, yeah.
Data structures would be in bread and butter along with OOPS and whatever design patterns
and all those things that comes into the picture.
That's my experience and my friends and the people that I know about, know of, right?
So, yeah.
## [09:00]
See, even if you're tilted towards data science, you still have to have knowledge about data
structures and algorithms because there would be one round in any of these interviews, right?
Be it a data engineering role or be it a front-end engineer role or an ML or a soft engineering
role, DSA would be there.
For some, it would be a bit harder.
For generic soft engineering roles, the focus would more be on DSA where you have to solve
to be better prepared with DSA.
But for some of the other roles, DSA would be a level of the questions would be a little
bit easier.
It takes around six months, I would say, but it depends again on you.
So, let's go to the question.
Have you guys gone to the question?
## [09:30]
Okay, I think we should now go to the question.
Let me...
