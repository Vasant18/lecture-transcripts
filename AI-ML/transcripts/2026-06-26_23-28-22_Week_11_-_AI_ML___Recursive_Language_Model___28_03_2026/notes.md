# Week 11 - AI&ML | Recursive Language Model | 28/03/2026

## [00:00]
Thank you.
## [00:30]
Hello, hello, hello, guys.
Can you guys hear me?
Can you guys see me?
Let me open up chats.
Yeah, chat is open.
What is up?
How's everyone doing?
Is my voice good?
Let me just input it.
Yeah, it should be better now.
## [01:00]
Now it should be fine, I guess.
Sounds good, sounds good.
So, yeah, today we'll be learning one of the latest paradigm, I would say, a most recent
idea that has been changed or introduced in this whole LLM marketplace or whatever you
want to call it.
And people, a few companies are going fully bullish on it.
They are training their next model completely based on this paradigm, in putting every effort
to make it work.
So, we'll understand what that is.
It's named as recursive language models.
So, it has to do something with recursions and language models, obviously.
## [01:30]
That would be the main part.
We'll try to code up a small demo and see how that works.
How is it better than traditional LLMs and just prompting?
One note is that this approach is right now just an inference paradigm.
So, it has nothing to do with training right now.
It is just working on the same LLMs that are still present.
It's just a scaffold.
Do you know what a scaffold is?
Let me, yeah, I'll do polls.
I think chat is a bit hectic for you guys.
I'll do polls.
## [02:00]
Do you know what a scaffold is?
Okay.
So, since these many, many of the LLM techniques that we use, most of them just used in inference,
and it has nothing to do with training.
So, ultimate model remains the same, right?
You pass it around and it returns back to an output.
A scaffold is something that you can, you know, arrange and play with it.
So, you prompt it in a certain manner.
You can use tools.
So, you make those tools in your scaffold.
Cloud code, you can say is a coding scaffold.
Cursor is a coding scaffold.
Codex is a coding scaffold.
So, that is what a scaffold is, right?
You have a particular way of dealing or interacting with an LLM, which is just
## [02:30]
when you're prompting it and getting the response back.
But how do you structure so that, you know, you can prompt better, you can use better tools,
or you can even start using tools and then do a lot more stuff.
RLM is also one of a scaffold here.
So, that is what a scaffold is, a commonly known term in the market right now.
Now, do we understand it?
Let me just do a quick check.
Relaunch poll, relaunch.
Sounds good, sounds good.
Any questions here?
Opening up chat quickly.
## [03:00]
Quick, somebody just joined.
It's like building on top of a model correctly.
Why to go for RLMs versus LLMs?
RLM still uses LLM under the hood.
It is a scaffold, as I just told.
So, what is a scaffold again?
Scaffold is something which gives you a proper way with interacting in LLM.
So, rather than just prompting and getting the response back, you can do a lot more stuff
with a scaffold.
Cloud code is a scaffold.
Codex is a scaffold.
They give you certain tools.
They give you certain web searches, right?
They treat your prompt in a manner.
They send it to different sub-agents to work on it.
And those, these all things together is known as scaffold.
## [03:30]
Will RLM approach surpass RAG?
I personally think so, yeah.
Because we'll see why some examples, why it can happen and why it should happen, right?
And I've seen a lot of companies internally, after just the introduction of this paper and
this whole technique, have kind of shifted to using RLMs.
Not at really large scale, obviously, some startups only.
But yeah, I think that people are, you know, really going bullish on if you know about
a company named Prime Intellect.
They are training their next model on this approach.
Yeah, we'll do, explain the RLM first and then go through the code, go through the slides,
everything.
That's the class today.
When you say RL fine-tuning, what do you really mean?
Is it RLHF?
## [04:00]
RLHF is again, you can say it's a method of fine-tuning RLMs.
It was done earlier, right?
When there was, when you wanted, so you have to make sure that a human sits and review every
A answers.
That is not done now.
What's seen after RLHF, RL AIF, so that's reinforcement learning via AI feedback.
So AI generated the answer, then AI, you know, selected which one's better.
Now it's RLVR, which stands for reinforcement learning via verifiable rewards.
What is verifiable rewards?
Something that you can verify programmatically.
Math, coding, language, some kind of language.
These all things can be programmatically verified.
I'll share the paper link.
I think, yeah.
## [04:30]
Do we cover RL soon?
We'll cover RL fine-tuning and sloth and all.
How to approach AI labs?
Ah, okay.
How to approach AI labs?
First, what are the problems they are solving that the first goal should happen and how can
you contribute to it?
They don't care about, they really don't care about your past or what you have done.
If you can give them a solution to a problem they are working on, if you can convince
them that, okay, I have some ideas of why this can work and if you can, you know, have
a conversation with them that, okay, you are doing this, you might be doing this.
What I suggest is doing this.
And if you really, you know, resonates with the idea of the lab is taking a baton, that's
kind of a good, you know, sign to go reach out to the lab, send emails, send messages to
## [05:00]
the people working in the company and try to get a first intro call or something like that.
But first thing is you have to make sure that you're not wasting their time.
By that, what I mean is that it's not just, you know, a vague job application that, okay,
I worked at this, this, this, I want to change and, you know, work with your, you really
need to tell them why this lab, what you can contribute and all of these information.
I mean, being a beginner, we have very less knowledge.
How can we start contributing to them?
You cannot really start contributing to them.
Most of the work is private.
So you have to devise that, okay, this might, this is what they might be doing.
## [05:30]
And let me try a small scale experiment of, can I try to replicate?
Can I try to do something, you know, novel in this field?
That's usually a good sign.
If you want to approach a lab, let's say some lab is doing environments for RL training.
So you kind of try to make an environment for something that is not yet available.
What it can be.
It can be anything like browser environments were one thing that are now, I think browser
base is solving them.
But yeah, many of these environments are still open.
A lot of companies are bullish on hiring people who can build better environments and
think in that direction.
So that is one thing you can focus on.
And there are a lot of things that you can focus on other than environments or
different types of environments and whatnot.
Cool, cool, cool.
## [06:00]
We'll start the class.
I'll just share my screen, start the recording.
Start recording.
Yep.
It started.
Mike is okay.
I'll try to explain every code block, most of the things, yeah, line by line, but yeah,
## [06:30]
it just makes stuff easier.
How to study for AI research and you know, same thing.
I just told it.
Okay.
If you want to apply, if you want to understand what a company is working on, understand the
direction, see how you can contribute, try to build a small scale experiment, small scale
project soon enough, either a scrappy version of it doesn't matter, but something you have
to put out to make sure the company sees you and if you even email them or, you know,
chat with them on X or wherever they have, you have something to show and not just,
you know, hire me or kind of that vague job application, something that shows them,
## [07:00]
okay, you are really dedicated to them.
You have looked what the team is working on.
You have given some time to build something like that tool.
So topic for today, I'll turn off the chat and then yeah, you'll see cool.
So what we are going to understand today, primarily is recursive language models.
What are they?
This is a new paradigm introduced by Alex.
Alex, you can even try to reach him out on Twitter.
I won't say to just message him.
You can write if you don't understand something, but there are a lot of interviews of him.
You can go and check them out before, you know, tagging him and all of that.
But yeah, Alex Jang is the author of this paper, along with Omar Khatab, who works at MIT, CSAI lab.
## [07:30]
And these are some people who are really doing, they're the same people who are working on Omar Khatab,
who is also responsible for DSPy, which is again, a very good library.
And other than that, he worked on late in the, what is it?
Oh, what was the thing that you were doing in the last time?
I forgot, but yeah, one more thing that he has worked on and a lot of other things.
But yeah, the new thing that we're talking about today is recursive language models.
As a name suggests, we are recursively using LLM calls to complete a certain task, right?
RLM, short for recursive language models, is an inference-only paradigm.
For right now, companies are taking a bet to train their model in a certain way
## [08:00]
that, you know, ends up being helpful for RLMs in longer term.
But for now, RLM is an inference paradigm.
What do you mean by inference paradigm?
Inference paradigm is something that, you know, doesn't deal with training or, you know, any evals or anything.
It's just a way you can prompt an LLM and it's basically a technique or you can say an agent.
RLM, you can say an RLM agent, right?
It's the same thing.
So it's a new scaffold.
It's another way to interact with an LLM and get better results than all the current approaches.
VTRAG, V8PageIndex, you know, all of these have different things, different pros and cons.
## [08:30]
But this seems to be out that, okay, this can be used in multiple of the applications and can give you very good results.
We'll see some applications of how it works in real life use cases, how it will be better and all of these things.
Yeah.
So let's understand, try to get a, you know, point or we'll see some visualizations as well.
So let's just make clear what traditional LLMs and RL paradigm is, RLM paradigm.
So what LLMs you pass a prompt, you get output back and it suffers from a lot of different stuff that we've already talked about.
Context, context, what was one thing that as the context amount of the size of context increases, it forgets what happened in the past, what reasoning it did, what outputs it made.
## [09:00]
And all of that context, what that we have learned in the last class.
What is RLM paradigm?
RLM paradigm, RLM paradigm is basically, it gives your language models a Python environment.
So it can run Python code, that's first thing.
And it gives it accessibility to, you know, we never pass full context to this RLM.
We only pass the variable named context or whatever.
So it can interact with that variable.
Okay, let me see this variable, what it is.
Let me manipulate this variable by using Python code and whatnot.
We'll see what it can do.
Since it only interact with a small amount of the context by, you know, writing better code and only seeing first 500, first 100, first 1000 characters, the context is very, you know, managed.
## [09:30]
And then recursive nature, it can recursively call many of its sub agents and each works on specific part of the prompt.
So that automatically resolves context route.
We'll see how this works in code and why this is so helpful, why it was in all of these things.
But right now, just get a sense that, okay, in traditional LLMs, there's a prompt that goes in, the transformer in the whole works out and gives you every token through attention back and back and back.
And then you get a final answer.
In RLM, we mostly work on the code, all the variables and everything that is stored in it, right?
All the answers are stored as a variable and our Python code can access those variables.
## [10:00]
And then finally, it can ask the final answer as a variable that we can see.
That is a brief, brief summary of what it is.
So let's see how RLM works, right?
We'll just go through this quickly.
We'll see some questions and then we'll see.
How the LLMs is not able to do a particular task, which the RLM can.
## [10:30]
So you can think of RLM as a new agent architecture.
That is your new scaffold to interact with an LLM.
Now let's see, it contains three major things or three, four major things.
There's one root LLM, root as in the main LLM, right?
And then there's sub LLMs that it can call.
There's a Python environment, which is known as REPL environment.
## [11:00]
Do you know what a REPL is?
You should know, but do you know what a REPL is?
I mean, you might have dealt with it.
I know.
You might just not know the name.
Do you know what a REPL is?
Cool, cool, cool.
Nothing big thing.
REPL is just read, well, print, loop.
So, you know, whenever you type a node in your terminal or Python in your terminal, a REPL
opens a node, you can type JavaScript code and run it directly on terminal.
In Python, you can run Python code directly.
That is what a REPL is.
You can read the answer.
Eval means run the code.
Print means print the group and basically loop all this.
## [11:30]
So that is what a REPL is.
Nothing major.
It's just, you can say a Python or a Node.js environment that you can write a Python code
and directly execute and store the variables.
So, yeah, you can access the previous variables that, okay, I entered a context, right?
Context is equal to some, some, some, some large string.
And then in the next line, you can say what is the length of context and you can get the
length of the context.
So, yeah, it works.
So, RLM, first is a root LLM, root LLM, sub LLMs, the REPL environment, which is the
Python environment for now.
And then the tools that are available to this agent, right?
So, what is it?
Let's see everything.
Root LLM, since RLM never gets the full context, we'll see why and we'll see how does it
## [12:00]
get the context in.
It only gets the query, the question that we want to ask and a variable name context.
In that variable context, everything is stored, whatever the whole data set or whatever it
is.
Right now, just, just get a grasp of it.
We'll see everything, everything will get, you know, better as we see code, as we'll see
it running.
This root LLM is basically, you can say the master controller of everything.
It decides, you know, what to see, what subagents, when to use a subagent, when to use what
and all of that.
All of this, all of this code that this LLM generate runs in the REPL environment of,
runs in the Python environment.
You can execute different codes written by root LLM and then you'll get the response back
after the code runs in the Python environment.
## [12:30]
These are the tools, right?
It can use this slicing to read first thousand characters.
It can use rejects to find a certain pattern.
It can use slicing.
And then this RLM agent is that you can, you know, recursively call different subagents
with a particular query and a particular data size.
So what does the agent loop look like?
You write a code, you see the output.
Ah, sorry.
You write the code, then it gets executed in the, what, Python environment.
You see the output.
And then based on the output, you further reiterate that, okay, do I need more thing?
Do I need to write more code to find my answer or not?
And based on that, you continue on the loop, same like the agent loop.
Cool.
Now let's, I think, yeah, come here.
## [13:00]
Before this, let's just, yeah, look at this.
Okay.
So again, same thing that we do every time we are getting some model from open router.
You can even use free models, right?
I'm using a very small Gemini 3 flash model, which is not very, you know,
not very smart model, you can say.
So what am I doing?
In this code, I've given some first names.
I've given some cities and I've given some professions.
And then I've written this generate data set.
What does this do?
It randomly picks out a name from first names, a city from the cities and the professions
and construct a string, a string like Uma D, whose age is 37, is a chef and is based in
## [13:30]
New York, right?
And I've generated 55,000 such entries, right?
That, okay, I have 5,000 entries, each containing a name, a last name, the profession and the city
they live in.
And I've made a ground truth.
Ground truth is what?
I want my LLM to answer back.
And I want my LLM to answer back.
I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
## [14:00]
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
## [14:30]
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
## [15:00]
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
## [15:30]
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
I want my LLM to answer back.
## [16:00]
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
And I want my LLM to answer back.
Can you guys see me?
## [16:30]
Uh, the wifi seems to be bad.
Let me just quickly turn on chat.
Is my voice, is my video everything.
Okay.
Sorry for the panic.
Sorry for the hustle.
Where did we left off?
What were the last thing that we were on?
Okay.
Yeah.
So we were basically seeing how the dataset is updated.
Right?
Yeah.
Okay.
We'll continue from there.
## [17:00]
I'll just share my screen.
Again.
Share.
Sounds good.
Is everything fine?
Good, good, good, good.
Yeah.
I'll share the link for the collab as well.
Let me just quickly do that.
I'll copy the link.
I'll put it in the chat.
Share it to Mikey as well.
## [17:30]
But yeah.
So we basically have some names, first names.
We have some cities.
We have some professions.
And then we made a function that, okay, choose a person's name, choose a age, choose a profession
and all of these.
And then, yeah, we made a dataset, right?
With 5,000 entries.
And the golden truth is that how many of the engineers are in Tokyo?
So the ground truth is 40 engineers are in Tokyo.
Now let's try simple LLM call and pass it the entire dataset and ask it the same question
that here is the dataset of people.
Count exactly how many engineers are based out of Tokyo.
Return the only number, nothing else.
## [18:00]
And then I have here pass the dataset text.
That contains the whole dataset.
Let's run it.
This is the total character's length.
Then we ask the LLM.
It returned 12.
While the correct answer is 40.
So our vanilla LLM, which is a small model, fails here.
But can the same model with RLM fix my problem?
We'll see.
Now to start with, we'll build the REPL.
That this is the REPL.
This is the environment my RLM agent will work in.
And then we'll run this approach in the RLM as well.
Is this good?
Let me just, attendees can chat.
Let me just do a poll rather.
## [18:30]
Poll, Poll, Poll.
Poll relaunch.
Why LLM failed?
People ask, right?
A lot of reasons.
It sees 5,000 entries.
It goes through everyone, goes through everyone.
It doesn't know, right?
It cannot remember.
It's not exactly storing that.
Okay.
One count, two count, three count.
Same problem.
It happens when a big context has passed and we answer.
We ask for one single thing.
Hallucination is a single word that you can say for it.
Yeah.
That's, I'm explaining.
How did it go at well?
Cause it thought that, okay, in this 5,000, whatever entries are,
## [19:00]
quickly search, whatever the transformer thought that I'll do.
It ran over the whole dataset.
Looked for what I asked in the prompt, which is how many engineers are based out of Tokyo.
Right?
And it thought that, okay, I think 12, it outputted 12 while the correct answer is 40.
How do we know it's 40?
Cause we made the dataset and we then find out that, okay, for the specifications, engineers
and Tokyo, how many entries are there, which are 40.
engineers based.
Okay.
I'll have to reconnect.
Let's see.
Someone said, if you remove based, will it still give the wrong answer?
Let's see.
Let's check my friend.
I'll use open router.
generate 5,000 entries.
Okay.
Okay.
## [19:30]
I'll have to reconnect.
Let's see.
Now I've removed the base from the engineers.
It's still returned 12.
Okay.
So I definitely would have solved this.
My internal reasoning and going over every entry and making sure that it marking every
entry, but since it's a small model, it's not that smart.
And hence the wrong answer.
Engineers based.
Okay.
I'll have to reconnect.
Let's see.
Someone said, if you remove based, will it still give the wrong answer?
Let's check my friend.
I'll use open router, generate 5,000 entries.
And let's see.
Now I've removed the base from the engineers.
## [20:00]
It's still returned 12.
Same answer.
So it's not about the prompt.
It's that my small LLM, Gemini 3 flash is not just, it's just, it's just hallucination,
nothing else.
Yeah.
Sounds nice.
Now let's start building our LLM.
Let's go by every code block, every line, but it does.
And then we'll see.
First of all, we are defining a REPL, which is an environment, right?
The main thing here is this the namespace.
What is the namespace?
It is everything that is allowed inside the REPL, inside the REPL.
## [20:30]
First of all, we have defined a variable named context.
What is the context?
What is the context here?
The context is the whole input that is being passed to LLM.
So in the same example, this whole dataset text would be the context.
And it would be stored inside the context variable.
That's the first thing that we have inside our REPL.
Second is this final thing.
What is this final thing?
Since the RLM, it's a recursive language model, right?
It will auto recursively search, you know, use different agents and get to the final answer.
So we have to give it something to, you know, get something to give it a sense that, okay,
when you call this word final, that's when you say that, okay, I've reached the final answer.
And this is what the answer is.
## [21:00]
So whenever it uses this final call, that's when we know that, okay, the RLM agents wants to finish his answer.
But the next third thing, you know, the third main thing is the LLM query.
This is what it used to, you know, call a sub LLM that, okay, I will give this task off to a sub LLM and it will do it for me.
So these are the three main things inside our namespace.
Namespace is just an environment, a Python environment.
First thing is the context.
Second thing is that, okay, there's a final word that it will use to basically tell that, okay, I've completed my answer.
I think this is, I've reached the final answer I want to finish.
And this is what the answer is.
Third is the LLM query.
Third is the LLM query, when it wants to, you know, call sub agents or recursion, whatever the name, as the name is recursive, recursive language model.
## [21:30]
So it is recursively calling these sub agents, sub LLMs.
And it uses this LLM query inside the zip, you know, whatever the query you want to ask or want the sub LLM to work in.
That is what the query is.
Below are some common Python, you know, library that it can use.
Rejax.json, Lens, print, flow object, range, whatever, all the Python libraries that it can use.
So we have defined the namespace that these are the three main things that it has.
Other than that, it has some generic Python names, Python variables, right?
Cool.
We have defined the final word here.
Let's see what it is.
It's just that, okay, whenever there's final in the root LLMs response, we'll know that, okay, this is the time to cut it off.
## [22:00]
And it has given the final answer.
Let's see the sub LLM.
First of all, whenever we call this LLM query, the sub call count gets plus one.
So we know how many sub LLM calls it has used.
That's just a counter, right?
Then the prompt is the query.
And then, okay, if the sub context is passed, the prompt becomes the query plus the sub context.
Okay.
This is the sub context that the root LLMs wants to work on.
And this is the query that you have to work with this, you know, sub context.
And that is, you know, just how this LLM query is written.
Basically it will call a sub LLM that will be given a query and a small amount of dataset to work with.
Third is this execute.
This is where, this is basically what will execute the code.
## [22:30]
You can see this line exec code comma self dot namespace.
Exec is a Python, you know, native variable function.
What it does, it executes the code.
So LLMs return a string, right?
It executes the string as a code.
So, and where is it executing?
The namespace we defined.
Cool.
This is the main thing from this whole thing.
That, okay, it will capture the input, capture the output, capture the errors and all of that.
And it will, you know, that after all the error handling, this is the main line.
That, okay, we are using the exec function with the code that we want to execute.
And where do we want to execute?
Which is our Apple environment, right?
The namespace that we have made.
What does the namespace contain?
## [23:00]
Namespace contain the context, right?
The final goal, the LLM query and all the generic Python functions that we are available.
And that's basically the whole thing or basically everything we need.
A quick test for it that, okay, I called my RLM REPL with the context.
And then I've asked it to REPL dot execute print context.
So it will take this print context 30.
The execute function will take this.
And since we have passed it namespace, it will just take the code and run it in the namespace.
Let's see.
Okay.
It printed, hello world.
This is our test code.
And it stopped after 30 since you're sliced, right?
The second test is we have imported rejects.
Find all the matches from the context for this word and finally return the length.
## [23:30]
So it has finally returned the length.
That's correct.
The third is that, okay, when the final is called, does it work?
So we executed the final 42.
Since final is called, it basically means that the final answer is 42.
Hence the final answer is 42.
Now do we understand what a REPL is?
Like we already understood, right?
Now do we know it better?
That we have defined some things that are already present in the environment.
We are using it.
And yeah, all the Python things that are available.
I'll open chat quickly to basically see some questions.
If there are any, please repeat.
## [24:00]
Okay.
Yeah.
I'll repeat.
I'll repeat.
Okay.
So from where did you get these codes?
Yeah.
The whole idea behind RLM is that we don't want it to generate the final answer.
We want it to generate the code, which we can execute and get the answer.
So that's why the RLM is generating the code and we are executing it inside this REPL.
Basically, it's an environment which allows RLM to execute code.
Right.
Cool.
Let's repeat this.
Our REPL environment for RLM, that's, you know, just.
## [24:30]
So we'll see.
We have defined a namespace, self-clote namespace.
The final answer, the max output character, you know, the 5,000 that we have given.
And the sub-LM calls that we are counting recursively.
Right.
How many sub-LMs it, you know, invoked.
Let's see the namespace.
What is the namespace?
Namespace is where the models generated code runs.
Right.
So models, the root LLM, the sub-LM generates some code and that is run inside this namespace.
What is the namespace?
It contains some things initially loaded so that, you know, the context is initially loaded in
this namespace.
And we tell our root LLM that there's a REPL in which there's a variable in context in which
all the input is passed.
You can play with it.
## [25:00]
You can manipulate it and get to the final answer.
This is the answer that you have to get.
And you know, how many engineers are there in Tokyo?
This is, you have to find.
This is the whole dataset that is stored inside the context variable.
So this is a preloaded thing that REPL has.
So context.
Then we are given in the final code that, okay, whenever you want to finally finish your answer,
this is what you call.
And then there's the LLM query, which is used to invoke the sub-LLMs.
So if a root LLM wants to use sub-LMs to do a particular task, it will call these sub-LMs.
And then there's some standard Python libraries, rejects, length, sort, min, max, tuple, zip,
true, false, and all of these things.
Then we have defined what the final is, that whenever the final is called, you will see
that the final answer submitted is the answer that is, you know, final contains.
## [25:30]
And the LLM query is basically what the query is and the sub-context the root LLM gives
the sub-LM to Archon.
The execute function is again, it uses the exec function, which is a Python native library.
Python natively supports this, which runs the string, you know, LLM generate.
And where does it run it?
In this self.namespace.
So it already has the context pre-loaded.
It can directly start working with the context.
It can see what it looks like.
It can, you know, manipulate it and then finally get to the answer.
So what this whole idea is that, okay, instead of generating answer, let LLM generate code.
And from that code, let it, you know, reach towards the answer.
We'll see how that works.
And when we build this whole, we'll read on the same example in which the simple native
## [26:00]
RLM call failed.
Let's see if the RLM can succeed.
So we've built our apple.
We have built, we have tested it that, okay, when I call our apple.execute, it can print
from my whole context of 5,000 dataset that, okay, this is what it is.
And then, you know, it can do length of the words.
And then whenever the final is called, it will return something like this.
And yeah, we can.
So this is how we build our apple.
Now, let's see what the system round for this agent looks like.
What the agent is?
Agent is recursive language models.
You are an RLM.
You are recursive language model like agent.
You have access to Python REPL environment.
The user's data is stored in a variable context.
## [26:30]
So we have already told it that, okay, you will only be given a query.
And nothing other than that, there's a namespace.
There's a Python environment, which is available in where the whole input is stored, whole dataset,
whole chat, whatever we want you to work on is stored in a variable name context, right?
It might be very long.
It can be millions of character.
You cannot see the context directly.
You must write Python code to explore it.
There exists a variable name context, which you can see.
But to actually read it, you need to write Python code, right?
You will write a Python code context first slice for first thousand characters.
And you will see first thousand characters and like that.
We then tell it, these are the available tools.
## [27:00]
Context is the Python variable that you can use print to see the output.
You can use LLM query.
LLM query we have already defined, right?
You pass it to the query.
You pass it to the subcontext to call a sub LLM to analyze a particular chunk.
The sub LLM response is written as a string.
It does not enter your context.
The final answer is when you finally want to finish your answer.
And then there's, you know, standard Python library that exists that you can use.
And we have defined or we have given it a basic strategy to follow, right?
First check the length of the context.
Then print first 500 characters to see the structure.
And then use the code to search, filter, count, slice data.
For complex tasks, use LLM subquery to call subagents.
## [27:30]
And when done, finally, you can call this final to finally submit your answers.
We have strictly defined rules to only write Python code since we only want this agent to write code that we can execute and get the answer out.
You will write code in this back text that we can, you know, extract.
And then, yeah, whatever the, be systematic, all these common rules.
That is our system problem.
We have defined what an RLM is.
We have defined that, okay, there exists a Python environment in which the context is stored.
And this is the basic strategy.
These are the basic tools that you can use.
Let's see.
First of all, we'll extract the code since encoding every LLM gives you code with these back text, right?
## [28:00]
And the Python JavaScript, whatever it is.
So we have to first extract it out.
This block is just doing that.
Okay.
It will search for these patterns and then remove the strip of this pattern and will only return the final code.
This whole code block is just doing that.
So since LLM returns code like these, right?
Back text and Python like this, it will search for them, remove them, strip them out of the LLM response and then pass it further.
Now, here is the main function that runs this whole LLM agent, RLM agent.
What is it?
First of all, it is invoking the RLM REPL with the context, right?
The context is what contains everything.
Then it's maintaining a history of what the root LLM has, you know, different stages of root LLM.
## [28:30]
Here comes the user message.
Task.
This is the query that user passes.
The date and then we pass the data is in the context variable.
This is the length.
Write Python code to explore and solve the user's question.
This is the whole thing that gets passed to our root LLM.
Root LLM never receives the full context, right?
Since like what, like we've seen, we've seen in the vanilla prompt, right?
That we give the user's query, same like this, but then we pass the whole context.
Here we are not doing that.
Here we are just passing the user's query.
And then there's a Python environment which contains a variable in context, which contains all the data.
You can write Python code to explore it out.
Else.
This is only what you are available.
This is what only is that is available to you.
## [29:00]
And then there's a loop that, right?
We defined a max iteration, right?
There's a 10 max iteration.
So you can, you know, recursively go in this loop for 10 times.
What can you do?
You will call this open router model with the user's message.
You will use the code, right?
The LLM will generate code.
First of all, you will extract the code from the assistant's message from the LLM's message.
And then you will pass that code, right, to REPL dot execute code.
That code will get run.
And you will get the final answer.
And then you move off, move off, move off.
This is how you run an LLM agent.
Do we get it?
Let me open up the question quickly.
## [29:30]
This is a good thing, right?
If I break my flow again and again, it would be bad for people who will look at the recording and be like,
okay, here again, start for answering.
Let's now look at the question.
What if we ask somebody or something like that?
Good question.
We'll see how that happens.
It will, first of all, basically, let's talk about how that happened.
It will first basically see what the whole passage is.
It will try to, you know, read first 500, first 1000 characters.
Then it will see that, okay, this is, these are, this is multiple paragraphs, which the user
want the summary about from the query.
What it will do.
For every paragraph, it will call a sub-agent to summarize, right?
That's something better than summarizing everything at once.
And then all these sub-elems will return the variable back that, right, to root LLM.
They will return back the variables that, okay, summary for para 1, summary for para 2,
## [30:00]
summary for para 3.
The root LLM will return the final response.
They will return the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
## [30:30]
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
They will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
## [31:00]
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
## [31:30]
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
## [32:00]
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
## [32:30]
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
We will return to the final response.
This is what I can pass to my LLM.
If I have defined a function named LLM.
I can pass it context.
Which will be my prompt.
This is how a prompt is a variable now.
And my LLM then can write print context.
To basically see what it is.
And it will see that this.
Oh, this is what context contains.
So this is how it is.
## [33:00]
How does root LLM know?
Basically we pass it the query.
And then we tell it there exists a context variable.
These are the tools you have.
This is a simple strategy you can follow.
You have defined that in the root LLM prompt.
This is one basic strategy that you can use.
If not, then further go expand your trajectory.
And do something until you find your answer.
So the logic behind this.
And REPL and REPL.
I don't know what website you are talking about.
If it's REPLIT.
REPLIT is not what I am talking about here.
REAG versus this.
Again, every technology versus something.
Good to choose your own use case, right?
Cool.
So we now know what REPL is.
## [33:30]
We already see.
We even saw it in our terminal.
So let's go back to the code.
So I have defined my RLM agent loop.
I have defined what my system prompt is.
Okay, you have this.
There is a context variable.
These are the tools.
This is the strategy.
These are the rules to follow.
We have also made a REPL which can execute our code.
Store the context variable.
I have defined a final call.
And all these standard Python libraries.
Now let's run.
So how am I running it?
I am calling the run RLM function that I have defined.
In which I am passing the query.
Count exactly how many engineers are based in Tokyo.
Return just the number.
Same prompt that I passed to my native LLM.
Along with it, the context is the dataset text.
## [34:00]
I am only allowing it 8 iterations.
And verbose is true.
Which basically means I want to see every step of what you are thinking.
So let's run this code.
Iteration once.
Let it finish.
Cool.
Now it's something you should pay attention to.
Let's see.
What LLM wrote for the first time.
First, let's explore the structure of the context to see how the data is formatted.
It made these lines.
Context.
It first got the length.
And then printed the first thousand characters.
Let's see.
Then it ran this code in my Python REPL.
This is the REPL output.
It returned that this is the length.
And let's see.
First thousand entries.
And then the first thousand entries are printed.
## [34:30]
Cool.
Sorry.
First thousand characters are printed.
Let's see.
In the second iteration.
My LLM imported rejects.
Imported rejects.
The data follows a consistent pattern.
Entry X.
Name.
Age.
Y.
Profession.
Based in location.
I will use a rejects regular expression to file own instances.
Right.
It shows the context.
It shows some examples.
And it follows a basic pattern.
That there's a name.
There's an age.
There's a profession.
And there's a city.
Why can't I just do a reject search and find these?
Engineer.
Based in Tokyo.
These are the two things.
If identity contains this.
It is a golden truth.
## [35:00]
And then it finds all the matches in this whole context.
And then basically count the length of the matches.
And then it called the final.
Which basically means.
It wants to submit it output.
That okay.
I am so confirmed.
I have so much confidence that I wrote the correct code.
And this is how I found it.
And then it ran the code.
And this is what it found.
Found 40 engineers based in Tokyo.
Final answer submitted.
40.
Since it called the final count.
So the final answer is 40.
Used two iterations.
And it didn't even call any sub-ELEM.
So this was just a root 11 by looking at first thousand characters.
I was able to solve it.
How it has done wonders.
A very simple approach of giving that.
## [35:30]
Okay.
Since LLMs are becoming so good at writing code.
Generating code.
It can write so many good features.
Every company is just using code code.
Codex.
Why not just make the queries like that?
React plus RLMs.
You can do so many things with RLMs.
Work with unstructured data.
Work with whatnot.
We'll see.
What would happen if there are no engineers in the first?
It doesn't matter.
It doesn't matter.
Because in the first thousand characters.
If you go back to the trajectory.
What did it see?
It see that there's a name.
If you go here.
The data follow a consistent pattern.
Entry X.
Name.
Age.
Profession.
## [36:00]
And the location.
It didn't even search for Tokyo yet.
It only looked at the data.
And it was.
It is so intuitive.
If you are an engineer.
I pass you this data.
What you'll do?
You'll basically do a reject search.
Or do some kind of search.
Find these two things that.
First it should contain an engineer.
And then it should contain Tokyo.
It does the same thing.
That okay.
This is so obvious to me.
That why do I need to waste the transformer token?
Why not just write simple Python code.
Imagine the amount of tokens you are saving.
Imagine the amount of reasoning you are saving.
Such a cost effective method.
By just writing simple code.
Will this work on?
That's what I'm telling.
Right.
In the original paper.
They used GPT-5 mini.
Which have which bet.
Which you know.
## [36:30]
Beat the big model.
By a whole margin.
So yes.
Cool.
Now do you understand?
Looking at the chat.
RLM is not similar to Kathati's autosearch.
I don't know where he was bringing that from.
What if Patton changed after 1000 characters.
One good thing.
Right.
It will then see.
Oh.
This is the only thing.
And then it will explore more.
To see.
And confirm.
If you are using a very dumb model right now.
For even an RLM.
Which can even write.
You know.
Good code for this small use case.
But with better models.
It will use better tool goals.
You know.
## [37:00]
Better thinking.
Better everything.
Yeah.
Sounds.
Good.
If you have browser automation.
It will definitely use it out.
It will.
It can route.
Right.
Right.
And directly visualize.
See some elements in there.
So good thing to try in your project.
Cool.
Let's move ahead.
What just happened?
It checked the context.
It peaked at some format.
Understood the format.
Wrote a rejects.
And then final.
Right.
Now let's do a harder task.
Let's see how some elements.
Or you know.
We can kind of work with unstructured data.
So we have some review template.
Like the dish was quality.
We have some dishes name.
## [37:30]
We have some good qualities.
We have some bad qualities.
We have some mid qualities.
Some service.
Good services.
And the restaurant names.
We again.
Make fake data set out of these.
We make 200 fake data set.
From this positive negative.
We make out a data set.
Which looks like this.
There's 200 reviews.
Ordered the tacos.
Amazing quality.
Great ambient.
Staff was outstanding.
Spice route.
Ocean.
And these are the restaurant names.
Ocean plates.
Chasmeri.
The sushi was fantastic.
Service was friendly and fast.
Would definitely come back.
So we have the data set.
Right.
Now let's see.
What is the query that we are trying to solve.
Analyze these restaurant.
## [38:00]
For reviews.
For each restaurant.
Provide me.
How many reviews it has.
Now again.
The native LLM would fail here.
And then we have passed the context.
Which is the review text.
And we have a lot more iterations.
Let's see.
First.
Let's explore the structure of the context.
Total length.
First thousand characters.
Again.
It printed the first thousand characters.
Then LLM wrote.
Pass the context to group by restaurant names.
It is writing.
Basically.
We are seeing what the LLM thought to do.
Yeah.
So it basically passed the context.
And group reviews by restaurant.
Right.
Second thing.
We have made a summary result variable.
Where it will store every review.
Whatever it wants to.
And then the format final answer.
## [38:30]
So let's see.
And it called sub LLM number one.
Analyze these restaurant.
Return only JSON.
With the sentiment.
Sub LLM return JSON.
Sentiment mixed.
Most mentioned this burger.
So for every restaurant.
It invoked a sub LLM.
This sub LLM.
Will go through.
Review of this restaurant.
But how many there are.
And basically give you a final review.
That okay.
These are the.
From the oral data of this hotel.
This is a mixed.
The sentiment about the food.
Is neither positive nor negative.
It's mixed.
For the different outlet.
For the different second.
What is it?
Second restaurant.
The oral sentiment is positive.
And the most mentioned is choosing.
And so on.
## [39:00]
And finally.
If you see.
Right.
The final answer.
Spice route has 23 reviews.
Where the sentiment is mixed.
And the most mentioned is burger.
For the ocean plate restaurant.
There are 29 reviews.
Sentiment is positive.
Most mentioned is.
So see.
Rather than working.
A single LLM.
Working on a big.
Very big data set.
It broke that.
Okay.
The second thing.
That okay.
Each LLM.
Will work on a single restaurant.
And will get out.
The sentiments.
The oral reviews they have.
And the most mentioned is.
And this is how it returned.
The final answer is.
The name of the restaurant.
The reviews they have.
## [39:30]
And the sentiment.
And the most mentioned is.
Right.
It called 10 sub-LMs.
To review these 10 different.
Restaurants.
Again.
Peaked hair.
Use rejects.
To group reviews.
By restaurant names.
For each restaurant.
Use LLM query.
To ask sub-LM.
To analyze sentiment.
What that sub-LM got.
Is that okay.
Now.
Let's scale this to 20,000 entries.
Right.
Our initial model failed.
On even 500 entries.
Right.
Now let's see.
On 20,000.
Will this approach succeed.
2,000 entries.
100.
Almost a million characters.
## [40:00]
And the ground root is.
There are 146 engineers in Tokyo.
The context increased by almost.
What.
Uh.
How much it increased by.
You know.
50x.
500,000.
50 times.
500 times.
Again.
But to our RLM agent.
It looks the same.
That okay.
I'll see the data.
Oh.
It follows a certain pattern.
Right.
It follows a certain pattern.
I'll write.
This is the same LLM.
Which was used in the native LLM call VC.
It failed brutally there.
It thought there are only 12.
Person like that.
Who worked as an engineer in Tokyo.
But there were 40.
## [40:30]
Now that same model.
That same small model.
Is doing something that.
Even a big reasoning model.
Would take time to.
How to make fake data sets.
It's just random thing.
Right.
I'm giving some random names.
Random reviews.
And then matching up.
Iteratively.
Picking up random things.
Do we understand how good it is.
What would happen.
If it gives something like.
Which doesn't require.
Code say to give react.
Code to X, Y, Z.
Right.
So now.
Yeah.
So performance of this model.
Depends on LLM code generation.
Very much true.
But since the only thing.
That has been improving over time.
Is the code generation ability.
Why not focus on that.
## [41:00]
Right.
If cloud code is so good at generating code.
If we use that coding ability.
To answer general things.
Wouldn't it be better.
For 10 tasks.
It might underperform.
But for tasks like these.
Right.
Where you have to evaluate.
Such a big data set.
And it might have obvious data.
Which you have not even seen.
It can do wonders.
And there are a lot more things.
RLM curve work on.
Imagine you are building a code.
It will do.
Is my screen.
Is it okay now.
Internet connection is unstable.
Yeah.
## [41:30]
Yeah.
You missed nothing.
I was saying that.
Okay.
Since it worked on the code generation ability.
It can do so many wonderful things.
Like this.
It worked on this.
1 million character data set.
So fast.
Right.
It didn't even take a second to answer it.
If you are.
If I ask the same.
If I pass this 220,000 entries.
To chat GPT.
And then ask the same question.
It would take at least.
Five minutes reasoning over it.
With the best model.
And still might not get the correct answer.
Or might get the correct answer.
But the time we are saving.
The tokens we are saving.
The cost.
The money we are saving.
Now look at it a bit.
Can we train this model with it.
That's what a few companies are betting on.
## [42:00]
Prime intellect is one.
That's training the next model using this.
So let's see.
Just for people who didn't understand.
There is.
There's a user query.
Can I get laser pointer.
Yeah.
So there's a user query.
And then the root LLM.
Root LLM only sees the query.
And then writes code.
So let's say it wrote some code.
Right.
This is our whole repl Python environment.
And let's see.
It contains a context variable.
Entire input stored here.
Never sent to an LLM.
Right.
This is the variable which stores our whole context.
Our whole data set.
Or whatever the input that we are passing.
And it exists inside our repl.
The Python environment that we have created.
Right.
So let's see.
It contains a context variable.
Entire input stored here.
Never sent to an LLM.
## [42:30]
Right.
This is the variable which stores our whole context.
And it exists inside our repl.
The Python environment that we have created.
What it does.
Right.
It contains.
It exists there.
Root LLM writes code to see this data.
To change the data.
To manipulate this data.
Right.
You can see here.
It writes context dot.
You know slicing.
Rejects dot finding.
So it can do whatever it can do with Python.
Searching.
Finding.
Sorting.
Zipping.
True/false.
Booleans.
Whatever.
What not.
Then if needed.
It can call an LLM query.
Which is a second function.
Which is used to call a sub LLM.
## [43:00]
It takes in the query from root LLM.
Root LLM wants me to work on a certain problem.
This is the problem.
And this is the data set root LLM given to me to work with.
So a chunk of data set will be received by this.
Along with the query.
This can further call sub LLM.
So it's a recursive thing.
This root LLM gives tasks to the sub LLM.
This sub LLM.
If it thinks that it needs.
You know multiple things to work on.
It can break this down to multiple sub agents.
Okay.
This sub agents can.
You know small another three sub agents.
Which can spawn another three sub agents.
Which can spawn another three.
So it can really go deep.
Really work with.
You know.
Very minute things.
And what it does.
Finally.
Results are stored as variable.
## [43:30]
Right.
And root LLM can choose what variable it wants to see.
And then finally call the final answer.
When it wants to submit.
And this will be the final answer.
Now.
We'll see the long.
If this is the major common thing.
Right.
Stuff everything into the prompt.
And that's basically what we talked about.
Then RAG is basically this thing.
You decide what's relevant.
Index go to steal.
RLM is this.
Query root LLM.
Repl.
Sub agents.
Any final.
No context.
Scales.
Right.
Scales.
We have seen it practically.
That it worked on 500.
It worked on 5000.
It worked on 20,000.
With the same time.
With the same tokens.
## [44:00]
Nothing changed.
Even though the data set increased by 500 times.
Oh sorry.
Data set increased by 4 times.
Right.
That number of characters increased by 50 times.
Look at the.
What?
Print first 400 character.
Then writes code.
To basically group them by name.
Grouped by.
Then.
Delegates these to sub LLMs.
To work on particular things.
That analyze sentiments.
Return positive negative.
Then the sub LLMs returns you this whole thing.
And then you have returned the final summary.
LC has a.
It's calibre as well.
But do we understand.
Do we.
Can you build an LLM.
Right.
Query.
Root LLM.
Sub LLM.
## [44:30]
Running inside a Python environment.
Do we understand it?
Then why is it not used by LLMs.
Since it was only introduced two months ago.
And.
How can you use.
Something.
So cloud code is an RLM.
Not really.
Cloud code is.
Made to work on code.
So it will obviously return code.
Right.
This RLM approach.
Is to generalize.
Code generation for everything.
What else.
This can be used from this.
It can be used on so many things.
I'm.
Almost everything.
If you prompt it correctly.
If you.
Make sure.
If you give it a good.
Start off script.
Okay.
For my case.
I gave it.
## [45:00]
How is the billing done for sub LLMs.
Same way.
The billing is done for any LLM goal.
I'm not sure about.
analytics.
But.
Prime intellect's new model.
Will contain RLM.
You can go to.
Prime intellect.ai/blog/rlm.
What is RLM.
Someone asked.
Please.
Re-watch the lecture.
Any good questions.
I'm looking for.
What do you mean by RIM.
Who defines LLM query functions.
We defined it.
My brother.
If we go here.
This is the LLM query.
It can recursively call sub LLM.
With a query in a sub context.
We told our RLM agent.
That.
You have an LLM query function.
That you can call with a query in a sub context.
Which will call LLM.
When RLM was introduced.
Two months back.
## [45:30]
How do we evaluate it.
Like.
I evaluated it right.
I wanted the ground roots to be exact number.
It returned the correct number.
And I kind of evaluated it.
call sublm with a query in a subcontext we told our rlm agent that you have an rlm query function
that you can call with query in subcontext which will call lm rlm when rlm was introduced two months
back how do we evaluate it like i evaluated it right i wanted the ground roots to be exact number
it returned the correct number and i kind of evaluated it you can do it for much larger scale
much different applications how would you approach to implement and understand these things as a
beginner i read the paper i really didn't understand much of it okay how everything so i
## [46:00]
know apple if i don't know apple i go to chat gpt what an apple is build this tested this that okay
saw its trajectory that what it's thinking first stage what you think it's step two what does it
do at step three and now i know what it does and now i'm telling you what it does and the paper is
if we go i think i posted the link yeah this is the paper decursive language models by alex
right so they basically gpt5 and this is rlm this is normal gpt5 this is rlm gpt5 you can see the
performance of it on this benchmark as the context increases goes down but with this it kind of stays
## [46:30]
the same even at a million context while it was already you know getting to 0 at 206 context this
is how it improved gpt5 so imagine what you can do with it for a very long context it can do wonders
and yeah they have defined it okay there's a language models there's a root lm there's a python
environment in which the prompt get it uses python code to print out different stuff right
this is a paper now if you're really able to understand
since you know how it works you'll be able to see how they evaluated it that okay this is a simple
gpt this is the gpt5 they trained this is a simple queen 3 this is a queen 3 8b see the improvements
## [47:00]
in the rlm version rlm version for each of these models they have trained in rlm version these are
the benchmarks like code question answering browser competition oolong is a benchmark which has very
long context and ask you a simple question based on that very big context so if you see the rlm approach
is best in everyone the rlm approach completely is the best one across all these different benchmarks
and you can test out in in all in your own application someone made that okay they're building a browser
right so this is something some kind of data set that tells you that okay it will work better on browser applications
okay any good questions now rlm with fine tuning you can try but nothing you good it can write
## [47:30]
general code from where do you follow and get the latest papers x mostly for battle lm i came up with
this latest preparator lambda calculus not heard about it sorry any project and i mean you can do literally
in it doesn't agent already do this with bash commands to you no they they always runs it inside
gets some answer returns them i mean they use gpt5 right which has all these tools and all everything
available and it still performed bad on all these data sets but with lm rlm it performed better so this is
influenced from idea of rag i mean not really it is not indexing not creating any vectors how is it
## [48:00]
influenced from drag what do you think would be the best thing to build and showcase online that people
actually use something that you know solves a problem solves some problem of yours right we discuss
almost every day some project idea and ask what to build it up and then see if it is a good idea to
further follow up or not you can do so many fast iterations of your ideas now so just build on keep building nothing to think
we can make an aid bugger yeah good idea so we can have a context for applied a contest for it would
be super helpful contest i'll i'll think about it i really don't know what it would look like any ideas
## [48:30]
would be good memory you had a variable storing all the context and what's the memory i mean it's
better you know than wasting money on tokens is it not
if you know that it's gonna deal with a heterogeneous data set you can you know tell it better strategy to
follow right i just gave away strategy right a very simple system prompt if i go here
i give it a basic strategy right check the size and then you know you can give it a much more
sophisticated to work on very generalized things what is the best ai subscription 20 dollar cloud code
## [49:00]
i think open code go is good enough it lets you try a lot of different models opinion on how google
reduced kvcash by force i mean that's a whole different thing to talk about the turbo point thing and all
it's a very naive idea from linear algebra so it's very it's just a math thing they did
which no one thought was you know no one even tried well i don't think it's much relevant here
why why is rlm no subcalls working better let's see yeah i saw that a few times
## [49:30]
rlm no subcalls is working better for these cases right in code way i i don't know it top of my head
but what would be good for you to try and you know see trajectories of what it gave out we'll see okay
why subcalls were not better here but what better here you know i really don't know what i could be a lot of
things it might have hallucinated it might have given not use the variables correctly what if it
has to read a whole document to write the appropriate code so won't it lose context no
context which is like super 30s color it had rag workspace api building okay something like that
yeah you can build up a little data analysis yeah so when we are moving moving to second
## [50:00]
element goals sub elements how is the state intact since it's a python environment right every variable
would be the same it can reuse the old variables right like if i open my environment persist if i open my
uh and go open a python purple i write context
i write some random in my context and then go on to talk line of context
it gives me the line of context what else print context between all these loops my state is you know
## [50:30]
same i can do anything with it
mostly most of the time it's just agent orchestration that i'm doing at my job making agent
introducing new tools trying new tools if they can help better and different approaches if they can
work solving customer's problem most of that in the recursive nature of rlm what is the feedback to root
lm is it the code it's the variable that okay sublm returned that my final answer is stored in this
variable so that the root lm on text also doesn't get context wrote right it only receives a variable name
which if it wants it can see right if not it's fine why i can replace compiler and interpreter
## [51:00]
i really don't know compiler interpreted by single rl model what do you mean there but it it writes
codes through the query input yeah are you building some cool projects in this cool projects define
cool projects context contest i think if you know a simple something like you have said i kind of try
can try to make it out and instead of a class you can have a context for one day any good question
yes what projects can we build to implement this someone said they're building a browser automation they
## [51:30]
can definitely use this if you want to try building a code reviewer using this approach if not i can say
that yeah posting it out on x would be so much better people really want to alex yang gave some
examples that he wants if you go to his profile and you know scroll he gave some example that what he
would want rlm to see on so you can follow those here minimax ai whatever as is it recursion it doesn't
infinity and use up tokens and return no result no since we have given it you have you can define the
system prompt is basically the holy grail it can call subagents you can define max iterations that okay
these are the iterations you are allowed to do in all of whatnot what which library we have used heavily
## [52:00]
here general python packages that are available cool cool cool cool we know we checked the paper we
checked the code we understood the code we see some examples the power of recursion human-like search
it scan it narrow it deep dives and it synthesize scalability 10 million tokens 100 million tokens no
problem we saw that no context or infinite scale active exploration so you can do much more in this field
from the really so this is what they got from their benchmark that okay rlm with rlm gpt5 mini was able
to beat gpt5 right which is a bigger model than gpt5 mini but it got beaten up by rlm with 34 points
## [52:30]
the aquin model with 8 billion one did 30 better the 70 billion vanilla rlm lama model did 20 points
better a mini model using rlms beta full models with raw context that is somebody that we get out of this
now the next thing we can talk about is code code cursor codex cursor right cursor still uses index
cursor still indexes your root uh code and all while cloud code does what
uh agentic stats right globe ls grabcat cool cool cool cool chat
## [53:00]
yeah i pasted the link for the uh notebook in the chat as well and i've shared to mike you might
have got an order in this code you have claude mythosia some data from anthropic was leaked and
there's named and there are a few names of model from claude internally mythos and kpbara they are uh
what they are currently the models not released by claude but you know what we go to see the names in
the dogs that are being leaked that leaked from some you know some place what they are is basically
they are the best model out there which the dog says and they're much bigger than opus opus is their
## [53:30]
biggest model right now so something bigger than that would obviously be more smarter and more
better so that's what cool cool cool let's quickly check this out and then i think yes lights will
get over so the idea behind or you know inspiration behind cloud code is that boris journey the creator
of cloud code now at anthropic previously what is was that instagram and you see the pattern that
engineers did that okay at instagram they have some tools right some tooling internal tools they made to
you know look for the code look for the bug that has been happening and fix that sometimes those
will break and was not able to give them the correct answer so they can fix the user issue and that's when
## [54:00]
engineers got in the code themselves and tried to fix it out what they did was that they looked for
certain patterns that okay this is the code that's breaking let me grab where is this where are
all these variable defines so they looked then navigates to the function narrow down the approach
and you know finally goes to the root cause of it through using simple listing global searches
wrapping the exact pattern or you know finding the exact pattern grabbing the exact names and that
is what the engineer said instagram followed he thought what if i give bash tools to an llm and
that's when the whole idea of cloud code started he built it as a side project which is now one of
the good doing projects in cloud for anthropic so this is what a basic toolkit would look like
## [54:30]
like and this is what the agentic process that okay you discover first you navigate you inspect and then
you you know start to work on it
also when asked to boris sunny he says that why agentic search is better because it is very precise
grep either returns imagine there's a function named error 401 exception and that has been causing
error if you grab that exact word if that exists you know that's right if that does not it's bad
so using grep exactly tells you that okay gives you very precise result if it exists this is where it exists and
## [55:00]
blah blah blah think about indexing it gives you similar things to it so exception 402
exception 403 we also get listed and also come in your topic query and that is how you know stuff
start to deteriorate so one is precision second is freshness that you have to know re-index all the
file changes and all which in agentic says you have not because there's no there are no indexing and
you are just searching all files and yeah no chunking no embedding and it's also secure there are no
database where the data is stored or you know embedding is stored and all of that so these are
something that you know what you certainly gave out let's see what cursa does so they
use these are chunking and all one other thing they use is that you know instead of re-indexing
## [55:30]
all the code base they use merkle trees merkle trees basically you know stores hashes of each file
and whenever any file gets updated only that file has changes so that file is re-indexed so to say
to make sure that no uses merkle tree to detect exact file changes re-imbeds only modified files
instead of keep instead of you know indexing everything and they also you know across an organization 92
percent of the code is same so it's you know in their case they're awesome because i did very well
with it and they're still doing very well so it's basically you know neither is perfect each has
on their trade-offs this this was the only thing that okay what was the idea behind cloud code and
how simple ideas you know can do when does when they are done right and why people still you know
## [56:00]
indexing is better in some cases gives you better things and all of that and did i miss something no
yeah quick interactive work best for semantic whatever yeah so you understand how one thing is better than
the other and what happens in one but it doesn't happen in another how one manages how other
manages how one was developed what was the idea behind others and the main thing that we learned
is rlm looking let's open chat and now see questions are they working on rlm they will if it improves
basically everyone will what publicly is known is that most of these startups are working on it
prime intellect is fully bullish on them they even you know gave a talk with alex
## [56:30]
how to showcase ai projects right i agree showing showcasing full-step project is easier what you have
to showcase in ai projects is not the project itself but how are you managing complex data how are you
managing this complex orchestration right rlm was also project he showed that okay it bugs it does
wonders it is not any training method it is not any something it's just a way to prompt right
showcase okay questions are open let's do it for a bit i think yeah
before that do we understand rlms the main thing of the class that okay what's the ripple how the code
## [57:00]
executes and what rlm does if that then that's very good you know what to do next play with rlm at least
integrate at least make something out of it make it work for your case
oh yeah now chat is open for questions i'll go to yeah i'll share these things
soon after the class and the slides as well i think that collab is already shared diet cook
chat is open guys if there are any doubts any questions feel free to ask
## [57:30]
can sub-agents call its own sub-agents and what will be the total you can define the total depth and
sub-agents can call different sub-agents right if i show you this here we call the sub-agents
using lm query which is calling the three different sub-agents which reads and this one reads and
k this one reads and b this one reads and c and we can define the max iterations which is 8 10 whatever
it's it's just that i don't there's no way to show you exactly what it is right
in for an upcoming class not really thought about it we'll go off we'll think about it after the weekend
## [58:00]
do we ever go for the context i won't say 100 but i'll definitely talk and think if i can make one
but mostly yeah would rlm be used for sentiment analysis i just did a sentiment analysis in the
code as well so yeah if input is heavy it's input heavy and uses less token yeah i am doing mtech
unable to get idea about mtech thesis never done it mtech thesis no doesn't no idea my friend and then
colleges i really don't know just talk to one of your professors in whatever branch you are in and
## [58:30]
just do one of the projects integrate something with it that would be good explain how sub-agents
talk to each other in cloud they don't i don't think so they do you don't
give some rlm project ideas rlm project ideas i mean just go through when i told that alex has given
some example on twitter you can go basically the ideas you want to see rlm integrated in other than
that anything literally code reviews is one thing browser automation is second thing what do you work
look like i wrote paper in previous company not in the current current one its current one is mostly
## [59:00]
about researching on the agent architecture and how it can be made better for large scale companies
and then solving resolving customer queries i'm facing same issue please research paper reading try to read
the rlm paper after this class if you are able to go through that then we'll go through some korea
paper as well so that would cover it in yeah whole context is stored as a variable and then rlm plays with
the variable token usage is very less correct is coding these things as important no coding is not like
typing if you want to type that's not relevant i won't say that is relevant anymore i have not seen
anyone who i work with or even here you know if it's completely fresh do us do some startup right
## [59:30]
i mean do some short coding runs but yeah because no one is using no one is typing majorly behind
major tech stack python python can sub agent share results yeah imagine a sub agent resulted
result underscore agent result underscore stop underscore one and it stored that the final result in this
variable or sub agent two can you know the root lm can see that this sub agent returned this variable
another sub agent return this variable it can launch another sub agent to see between and validate
these two different variables are there frameworks to implement rlm i mean look for it
## [60:00]
in discord someone said you were participating in ai context i mean you can uh ai contests you
can look for kaggle other thing i think parameter golf is the one that's being currently open
a that's just an open source effort not like a context or a contest or anything you're not winning anything
that's just an open source effort to see how fast a model can be trained just using a lens and all
right kaggle has a different list of context that you can participate in
graph rather than rlms yeah it depends on the use case completely yeah
didn't why didn't got why we were comparing cloud coding cursor i mean yeah it was that okay
## [60:30]
one is just doing indexing in uh code using tools and searches agentic searches while one other is
indexing nothing major to learn from there it's just that okay there exist two billion dollar
companies going on two different approaches kind of getting to the same one but yeah
drawbacks of rlms not that i can think of there can be like relations working different relations
or relational stuff or something like that rlm getting to self-recation and infinite no infinite
loops since you define the max iterations it can take yeah i'm running on edge so many things why we
ask sub agent to note store answer as context rlm stores its final sub agent stores its final answer
## [61:00]
in some variable which is which can be named anything that's a very that variable name is written to the root
rlm root lm and then root lm knows that okay this sub agent written with this variable which stores its
answer let me peek at it see what it is if it needs more work alone another sufficient
no rlm is not similar to lang graph lang graph is an agent architecture what are you saying man
do you think loveable vault is already yeah i very much true yeah
yeah it can hallucinate in relational stuff as i said something where you that is where if you know that
## [61:30]
with this agent relation with this rlm i'm only going to work on relational stuff you can
prompt the system from such that it you know uh peak look and store the data such that in that manner
so it kind of makes a chain that this relation one connection relation two connection relation three
that will make your rlm work with relational data set
cool let me do one quick poll and then we see off happy weekend saturday friday yeah saturday what are
your plans for saturday guys saturday night now topic for next class i don't know yet i'll share on i'll share
## [62:00]
share with mike and he can share you up ipl like oh i'll start that i don't watch cricket
re-watching this class definitely
no i don't follow cricket much
i really i don't follow any game as such
yeah boomer i would say boomer yeah
okay what do you do then nothing man what do you do the whole day then it's mostly sleeping eating
## [62:30]
working coding random things with cloud code
i haven't graduated saturdays
eat sleep quarter beta i'm a new joinee currently i'm in lecture four do i need to complete no rlm is
something you can go without watching the previous lectures travel sometimes i do have classes
you can find it on i've shared the blogs i'll have to return you can find the handle and everything in
## [63:00]
there in the collab as well any alternative code code open code you can try open code cool how about the
session just a quick poll
great great great great great okay sounds good with that i think yeah we'll call it off
good class i think yeah everyone understood what rlm is
SLM lectures i don't know what do you mean by that but yeah cool yeah thanks for that but yeah happy
## [63:30]
saturday or happy saturday night hope your favorite team wins in ipl with that i'll see you in the next
class yes i'll with that i'll see in the next class next week and we'll yeah we get into some fun topic
again okay cool bye see you guys next week goodbye
