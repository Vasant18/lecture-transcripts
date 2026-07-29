# Week 8 - AI&ML | From APIs to Agents | 07/03/2026

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
Thank you.
## [01:30]
Sorry for a bit of delay.
Hi, hi, hi, hi.
Yeah, we are going to look into what, basically, how agents were built from first principles.
Is my voice okay?
Is it too low?
Let me increase it a bit.
Is it okay now?
Hello, hello, hello, hello.
Mic testing, mic testing.
## [02:00]
So, I will look at how agents work from first principles before getting into, you know, any of the libraries.
So, we're going to build that, okay, with these simple things, we can build a simple agent.
And the general idea in the industry is currently that you should be, your agent or whatever your orchestration is, should be very simple.
It should not be complex.
More simpler, it's more easy to, you know, scale it at big production level.
## [02:30]
And it's very much easier to scale a simple thing than a very complex thing.
So, that's the, that's one thing that we're going to focus on today that, okay, what are the first principal ways of building an agent?
How was it?
How did it first came into the picture?
And that.
Let me just close this, start the recording.
Cool, cool, cool.
Open my slides up.
Open collab.
## [03:00]
Alright, for the last lecture, you have to, you know, watch all the previous lectures in order.
So, we'll build every concept one by one.
And, and the last one, we just coded out whole, trained the model.
Oh, by the way, I forgot to ask.
Did you guys train your model on some other data?
And what were the results?
## [03:30]
Let me change the microphones.
Is it better now?
Yeah, sounds good.
Sounds good.
When we start, yeah.
This is basically the introduction to, you know, how we learn that, okay, what goes behind the scenes?
What are the internals of, you know, building LLM?
## [04:00]
What do they do in, you know, internally?
Now we'll see how these big companies provide it to us.
How do we use those models?
And based on that, what is the concept behind agent?
And you'll see it's a very simple concept.
But, but yeah, share the answers.
Okay.
I wanted to try JLLGPT.
Yeah, I'll just get some transcripts.
Yeah, today we're going to look into API keys first.
## [04:30]
And then how do we call LLM via API?
And then why API?
Why not, you know, general models?
Why not host our own model and all of that?
Cool.
Okay, let's get started.
I'll share my screen.
There are not much slides today.
Very basic stuff.
So I think it's five, six slides only.
And then most of the other part is just, you know, collab and doing some code.
Looking in some Excalibur.
## [05:00]
So I'll just open Excalibur as well.
So yeah.
Getting back.
Yeah.
I mean, yeah, everyone must have heard of Claude code.
And, you know, let me just.
Yeah, sounds good.
Sounds good.
Sounds good.
Yeah, I'll share the link.
I'll close the chat.
Oh, wait.
I cannot.
I'm not able to.
## [05:30]
Just a second, guys.
Oh, last to do's were you just to train your own model.
On basically any data you like.
That was the to do for the last class.
Today will be a bit more of the agentic side that, okay, we have learned update list now.
## [06:00]
And now add this feature, add this feature, add this feature.
No, not really.
Today's class is more on the, you know, application side of things.
If you want to learn about the internals, then that's the last class about.
Okay, let me close the chat for now.
Sounds good.
So, yeah, we know.
There's most of the people today knows about Claude code, codex, cursor at the least.
## [06:30]
What are these?
They are basically, you know, cursor is encoded data.
While Claude code and codex runs in your terminal or in a website or on cloud.
What they basically do is they have your code.
So, you give them your GitHub access, right?
So, let's write it out here.
What codex does or why is this?
Yeah.
So, first of all, they have your GitHub, right?
## [07:00]
So, from that, they can choose any repo to work on.
Any repo you want to work on.
Then, codex uses OpenAI models.
They recently released 5.4, right?
So, that's the latest one they were using.
On the same way, Claude code uses, what?
## [07:30]
Anthropic models.
But, what are these things?
They are basically agentic coding kind of thing.
So, they are agentic coding, coding agents.
What do they do?
It's very simple, if you understand.
Is that there's an LLM, right?
There's some tool goals.
We'll get into what tools are and why do LLMs need them.
So, first we have an LLM.
Then, we have our tool goals.
Now, and then, yeah.
This response based on that.
## [08:00]
And this thing.
That's basically, you know, very high level of how this works.
Of how these coding agents work and how are they doing so well.
So, if you just do these three things in loop.
So, you have an LLM.
Either by an API or you are self-hosting it.
You have some predefined tools that, okay.
You can read a file.
You can write a file.
You can, you know, see the directories.
List all the files.
See the packages.
Install.
Run Python and all of that, right?
So, tools include what?
## [08:30]
Read file.
Ride file.
Read ls.
Mkdir.
CD, etc., etc.
Run Python.
Run JS.
DS.
So, this is basically what some of the tool calls are.
Of course, for cloud code and codex, there's, you know, much more tools that are available
to them.
## [09:00]
But this is just to give you an idea of what tool calls are.
Tool calls at the very core are just functions.
So, they are just functions.
Like any, in Python, you define a function via this, right?
So, they are at the very least this.
So, there's a read file function.
Yeah, function I've already written.
So, there's a read file function in which they have, you know, defined something, something,
something, that, okay, you have access to, oh, from the OS, you can read the directories,
read the, read directories, read files in that file, right?
## [09:30]
Read.py, etc., etc.
So, this is what's defined in the function.
Let me enclose this down.
Now, what happens is, you might wonder that, okay, we have some tools, we have an LLM,
but how do we make them, you know, how do they even talk to each other?
So, let's see what happens.
In earlier classes, we learned that, okay, LLMs are autoregressive models.
## [10:00]
They predict one token at a time, and so on, so on, so on.
They, you know, continue doing that.
So, first of the things that any one building agent or any agentic system
is they are going to need a system prompt.
What is this?
It's basically a prompt that is injected initially whenever you start a conversation with chat,
GPT, cloud, cloud, code, codex.
There's something that's pre-written by Anthropic, by OpenAI.
If you are building your own, there's something you are going to write, right?
## [10:30]
And this defines that, okay, I am a, you are a, you are a coding agent.
You have, okay, you have, let me enlarge this just a second.
You have these tools available, and then we give them the list of the tools that are available.
## [11:00]
This is how you invoke them.
Invoke them, and all the instructions that are necessary, right?
All instructions that you want your model, your base, you know, base agent to follow that,
okay, this, this, this.
Now, what will happen is that, say, you made something like a coding agent, let's say.
Let me, this is more, you know, we'll get a lot of things.
## [11:30]
So, let's say we are making a coding agent.
What we want is to, you know, read files, write files, run the code, and test it out, right?
These are the, let's say, three, four tools that we have given our coding agent,
and we have defined the system prompt for it.
Now, whenever we start, let's say, my first thing, let's say, cloud code codex.
I enter, I go to the interface of cloud code codex.
I ask, okay, let's write a file in Python that sums up two numbers, right?
## [12:00]
Imagine I gave this prompt to cloud code.
Now, what do you think will happen?
I mean, this, just response would be like, okay, something, something.
It will say, okay, we'll generate, we'll generate.
And in there, it will, you know, start with read current status of directory.
So, it might call the read directory tool.
## [12:30]
And LLM will write something like this.
This is what I want to focus on.
LLM would, you know, by its autoregressive nature, it will write read, then underscore, and direction.
Of course, these are the, these exact things are the tools that we have defined.
If, you know, instead of writing this, they write something like read directory.
Then the function will not invoke, right?
A function only invokes when you mention the function's name correctly.
And if there are any parameters, like, okay, imagine this was a search tool instead of read directory.
## [13:00]
So, search, and it would then need a query, right?
Like, what's something query, something, something, right?
Like that.
So, that's how basic functions work.
And LLM should need to follow that.
So, whenever we ask something, this is the first thing.
This is how the response gets written.
And whenever this thing gets written by LLM, read directory, read file, write file, it gets,
## [13:30]
what happens is that, okay.
Now, on the other side, in the backend, what will happen is this tool is gold.
And we have already written, you know, what def, read, underscore, directory is.
So, this is already written, this does something, something, something, right?
And this gets gold.
So, it will, it will output something like, output, src folder, imagine there's an src folder.
## [14:00]
And then there's a package.json in our current folder structure, right?
Let me just, so, yeah, imagine we, I asked my cloud codex to write a file that sums up two numbers.
So, first, it, you know, it thinks of, let's check what the current status of the directory is,
what the current status of the whole project is.
It says, okay, let's read it directly first.
## [14:30]
It calls the read directory function.
Read directory functions get gold, gets invoked in the backend server, either OpenAI, either Enthropic.
Cool.
It runs on the same directory that I am on.
And, and outputs me that, okay, these are the things that are available in your root folder
or whatever your project folder is.
One is the src package.
And another thing is, what, sorry, yeah, package.json.
What happens is then this output is then returned.
This is returned to, you know, codex or cloud code, whatever we are using or whatever agent
## [15:00]
we are using, and this gets added to their, you know, next query that, okay, I read the directory.
These are the next thing.
Then codex internally, you know, things and reasons that, okay, these are the things available.
I will create another file, right, and it will call write file or create file, whatever.
## [15:30]
And in here, it will pass the query name of the file.
Let's say name is add.js, add.py.
So it first send the, okay, let me read what the current directory is, what are the things
that are available.
Let me list all the things and, you know, get a sense of what the current system looks like.
Then if that output is, you know, recalled from our tool call, then that tool call is given back
to the LLM, okay, then this is the response from your last tool call.
## [16:00]
Now continue further that, okay, I read these, that these are the things that are available.
Then it looks back to the user query that, okay, users wants me to write a function or write a
file in Python that sums up two numbers.
So it will call the write file function with basically the name of the file.
Now what will happen is that again, let me highlight this.
This will get called again, that there's a function that's predefined
in their servers or whatever the thing they are using.
So write file, whatever the name is with the name.
## [16:30]
And this basically creates a file output and in the output, this says
file created
successfully.
The file is created successfully.
Again, this response goes back.
## [17:00]
Now, what do you think will happen?
Now, basically, if you think about it, a lot of things can happen, right?
Okay.
Let me first of all, fix this.
Yeah, so now we know that.
Okay.
It first said my directory, then said that, okay, let's create another file that's named
add.py.
Now the file is created successfully.
Now, what will my agent say that?
Okay.
File is created.
## [17:30]
It can do a lot of different things from this point, right?
Either what's first thing it can do is write the code user requested.
That's the main thing it want to do.
And it can directly start executing them.
But do you think this would be a good agent?
Or do you think we should focus or, you know, add some more harnesses or some security points
or something else just to make sure that our agent performs very well, doesn't fail too much,
## [18:00]
and basically delivers what it asks for.
Let me open chat quickly and see, can we do anything else here?
Or is it just the best thing to, you know, just do what the user said after you've created the file.
Ask to user.
I mean, yeah, it can do a lot of things.
Either ask user, but basically there's no point of asking user in this course.
## [18:30]
I have well defined that.
Okay.
You have to write a file in Python that basically adds to number up.
So I don't think that would be the best option or best choice, right?
To ask the user if they want to continue or not, because they have already defined.
So if I was building such agent, what I would do is to basically add a
checklist kind of thing that, okay, is the file created?
After, you know, my tool called return that, okay, file was created successfully.
## [19:00]
My agent should be, you know, very skeptic that, okay, did the file really create?
And can I check it out?
You know, can I again list all the directories and all the files which are present there?
And basically that that's what I would like to do.
So what will happen is it might, you know, again, the directory, it might call the directory.
Or it can, you know, just write code.
## [19:30]
In the dot py file.
And after, you know, these multi turn things are done,
then the finally at the last my codex or my cloud code agent would say that, yeah,
file created, you can run via Python, add dot py, and then pass the argument, whatever.
Right?
This will be the final response.
My agent would say all these things, you know.
## [20:00]
It's cloud code code codex.
This is what my agent would say.
And we can classify all these things into the thinking kind of thing, right?
That okay, this was the place my model was thinking.
So this is basically how you can design something like, or you can understand, okay,
this is what really goes behind building these things.
Why do we need tool calls and why all these tools are so necessary.
## [20:30]
And basically, tool calls are what powering the agent together, or whatever these things are.
Now, my question is that, okay, cursor was available, cloud code was available,
let's say for some time, and codex was available for some time.
My question is, what did OpenClo, you might have heard of, right?
MaltBot.
OpenClo, what other name was it, CloudBot.
We have, we seen, we saw these three things, you know, get a lot of popularity.
## [21:00]
What extra thing, this one, there's just one extra thing they did.
Can anyone answer that?
Let me open the chat quickly.
Multi-agent, I mean, no, run locally, cool.
It can run inside your high memory, fine, fine, fine.
## [21:30]
Cool, cool, yeah, a lot of mixed answer, but the correct answer is
CronJobs.
It basically allowed, you know, all the agents, all whatever the things are,
to basically, you know, run scheduled tasks.
That, okay, after one hour, run this again.
So, it basically allowed them to run CronJobs, and that, you know,
with a lot of multiple optimizations of context of memory, and all these things,
## [22:00]
that became popular.
But the correct answer for this would be, you know, CronJobs, that addition of things,
to, you know, run periodically, and then, yeah, that was one major thing that CloudBot,
OpenCloud, MaltBot introduced us, and now, you know, Codex and CloudBot has also introduced
something like Loop.
If you call the Loop function, it will basically, you know, create a scheduled task for you that
will run in some hours automatically.
And this is how the current companies are moving.
## [22:30]
Another question I heard was that, how is this tools running on Anthropic server?
Great question.
If you're using CloudBot, if you're using CloudCoder Codex, it can run on a system.
If you are using locally hosted model or something like you're doing things locally, cool, it can.
But what happens for, you know, cloud systems, when you are remotely working,
that on and throw, let's say this is OpenAI server, right?
## [23:00]
It basically,
first thing, it has cloned your repo, cloned repo,
either in a temporary directory that, okay, after the operations or after the session is done,
I'll delete them.
So temporarily, it has cloned your repo, and it's sitting in
some sandbox, right?
Some sandbox it is sitting in so that, okay, as soon as the sandbox dies, there's no, you know,
## [23:30]
trace of your repo available on OpenAI server, just to make them, you know, secure and all of that.
So it's sitting somewhere in that sandbox.
And since it can access, since it has cloned your repo or cloned your current directory or whatever
things, this is how the cloud side thinks of work that, okay, they have cloned your repo.
Now they are running it inside the sandbox.
They can list, okay, this is your project.
These are all the files.
This is a Python project, Django, fast repair project.
But things were not running locally.
## [24:00]
Yeah, they'll just look at, okay, if I, you know, open up my terminal
and I write CWD, sorry, PWD, it will say that, okay, I ran this command and give this out.
If codex or cloud code would run the same command, it will give the same command.
So this is the difference that, okay, if something is running on cloud,
or something is running locally, this is the difference that, okay, they can access, you know,
bash or this terminal of your local machine.
And then, you know, give a query that, okay, give, if I run this query on your local machine,
## [24:30]
what is the output I get?
And from there, it builds up these things.
So these are the basic things, right?
That, okay, I'd be very simple.
What agents are?
Agents are basically a loop.
You can take any library, Lang chain, Lang fuse, not Lang fuse,
Lang chain, Lang graph, crew AI, and all of these things.
If you know that deep into down, this is just, they are just an abstraction of these things.
So they have created multiple tools.
So this, you know, list of tools that they already provide.
## [25:00]
So you don't have to sit and write basic tools that you might need.
That's the first thing they provide.
And then there's other things like you can connect multiple agents, you can do multiple things,
so that you don't have to go through the asset of building all those things from the,
you know, rebuilding the wheel kind of thing.
But then you depend on them too lot.
So it generally, it's now okay to use, you know, outside providers,
but it's generally a choice to build your own agent or orchestrator.
If you are, you know, building something in the agent side of things
## [25:30]
and not rely too much on this Lang graph, Lang fuse kind of thing.
But yeah, the crux of all these things that we've gone through that,
okay, there's LLM, there's tool call, there's response.
Then that response is again fed to the LLM.
Then if it wants, then it another tool call.
If it not, then directly give the response.
So this is how it works.
These are the some tool calls prior to any agent.
There's a system prompt kind of thing.
That's always going in.
And then in multi-turn conversation, each of these things, you know,
at each turn, whenever there's, you know, new chat, the previous,
## [26:00]
all the context is also getting passed into the context window.
That's how, you know, agents not forget things.
And that's why we are also hitting a lot of context limits, like 256,
258 K whatever that was.
Now it has, you know, increased up to, uh, what?
1 million context window.
But if you really, you know, dug deep into it, the only effective context window
you get is around 300 K out of that 1 million.
After that, the model starts to forget why.
That's why there's a lot of, you know, memory startups.
## [26:30]
That's trying to optimize this, that that's okay.
That, okay.
You know, how would a memory kind memory starter would work?
Is that zoom up on this first?
Let's write the question.
It needs to store conversation, right?
This is the first thing they need to do.
It somehow needs to pass the most relevant ones.
## [27:00]
It somehow need to make,
need to make sure that it uses as less tokens
as available, right?
## [27:30]
So these are the basic things I would.
I can just right now think of that.
Okay.
If I'm building something to, you know, increase the memory of my system,
these are some things I can do.
So basically I can store all these conversations and build, you know,
specific kind of graph out of them.
But okay for this, this, this, this, this, this is my graph.
And all that connected information will be provided via graphs, right?
I can build kind of that system.
I can run a small
LLM to compress this info.
## [28:00]
And then basically pass this.
Compressed.
Relevant info.
Info back.
This is how, you know, a very simple idea of memory systems can work.
That, okay.
They need to store some information.
They need to store some conversations, some tool calls, some results.
Right.
And they then need to pass the most relevant ones according to the user's query.
So that, you know, context window is not filled up by passing the whole thing.
## [28:30]
And then, okay, there's, I let, rather than passing it as it is, let me compress it down,
bring the token, you know, as less as possible.
And then pass it out.
Do we get this?
Is everything clear up till now?
Let's recap on anything if needed.
Yeah.
Crone jobs.
Sandbox orchestrator.
Okay.
## [29:00]
Cool, cool, cool.
Basically, you know, the one person asked, what is Lang graph?
Lang graph is basically a library, which gives you all these things built up.
So it gives you a basic agent architecture that, okay, this is something that we have
already built.
These are some tools that we have already built.
You can use them.
You can use our library to, you know, build your own language systems.
So if you go to Lang graph.
## [29:30]
Let's see, let's see.
Let's see.
Yeah, this is the website.
Let me find Lang graph.
There it is.
Or let me just.
Okay, sorry.
Lang graph can't find.
## [30:00]
Okay.
Let's just go to the GitHub.
Am I?
I think I got stuck links.
GitHub.
So this is the library.
Lang chain AI in there.
We can find Lang graph.
If I go to repos.
Search Lang graph.
## [30:30]
So this is Lang graph.
So it basically gives us a lot of tools.
So, and with this simple thing, we can create our agent.
And basically, you know, Lang graph as the name suggests this graph.
So we can connect different things via node and kind of make the whole agent,
agent architecture look like graph that.
Okay, from my main node, there's three extra nodes that coming out.
These three agents are working on something else.
Then combine their information, all of that.
So basically, the graph in Lang graph means that.
## [31:00]
Okay, this is based on graphs and kind of do the things.
I'm stuck.
Am I stuck?
Am I stuck?
I guess I am.
Am I stuck?
Let me open chat quickly.
## [31:30]
Is everything okay?
Am I visible?
Not stuck?
Yeah, sounds good.
But yeah, let's go over the things and basically recap it once.
I'll open my Excalibro.
So basically, at the very core of anything,
agents are basically LLM calls, API calls with tool calls over a loop.
So we have an LLM, right?
It has some already information available.
If it needs more information, we give it tools like, okay, if you are a coding agent,
## [32:00]
or if you are a coding something like a code reviewer or whatever, coding agent,
you have these things available that you can read a file, write a file,
list all the things, read our directory, run code, and all of that.
Then running these, I get the output.
You pass the output back to the LLM.
Then LLM decides that, okay, is this enough information that I need?
Or do I need any more information?
If I need any more information, it will again call a tool.
If not, it will, you know, go and run, give the user the final response.
## [32:30]
This is what, how a tool call is created.
It's basically a function which defined that, okay, if you are given this query,
do this with this query and all of that.
It can, you know, read file can use the OS library to read the current directory and output whatever
there's present.
The next thing we discuss that whatever agent you build, whatever system or application you build,
there's a system prompt that you align with it or, you know, assign with it that, okay,
before any conversation start, or as soon as the first conversation start,
## [33:00]
this is the prompt that goes in first with the user's prompt.
The system prompt goes in always with the user's prompt.
And basically it tells that, okay, you are this coding agent.
You have these tools available.
You can do this, this, this, this, this, you have these, this, this is powers.
There's some examples of, you know, things that it can do and all of that.
And that's basically what system prompt does is basically gives an out outline of, okay,
this is what, this is the information for you.
This is the agent you are.
## [33:30]
These are all the things that are available to do and use them freely.
And, you know, things that are restricted number of token, number of, you know,
whatever information they want, they can give in the system prompt.
Then we discussed on how will we, how a real world agent works, right?
So imagine if I'm on cloud code or codex, I'll send a message like,
let's write a file in python that sums up two numbers.
The first thing it will, you know, start with my agent will, you know,
okay, let's look what's in the current directory of this person is, right?
## [34:00]
Okay.
This person might already have a .py, right?
And if there's already a .py file available, why should I create one more?
I should just report that there's already a file available and you can run it via this.
So just to make sure that there's no duplication happening in, you know,
users directory, it will first check that.
Okay.
Let's let me read the directory.
Let me confirm.
There's nothing like that already present.
It reads it directly.
It runs this, you know, redirect retool.
This tools runs on a backend, you know, background process.
## [34:30]
It gives an output that, okay, these are the things that are available in this directory.
One is a source folder.
One is a package notation.
It comes back to cloud code or codex.
It said, okay, great.
Add.py file is not available.
Let me create one file named add.py.
And then yeah, right file goes and output file created successfully.
The output comes back to the cloud code that, okay, file is created.
Now it can do, you know, either write down the code in the file and run and test it out.
Or it can, you know, first check that, okay, is the file really created?
## [35:00]
And basically make sure that, okay, the file is created completely.
And then I can proceed to write the, what, write the code in it.
And then finally, after creating the code, it can say that, okay, file add.py is created.
You can run via Python add.py and whatever arguments you're going to pass.
You can edit it via this.
## [35:30]
You can edit it via the code.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [36:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [36:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [37:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [37:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [38:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [38:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [39:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [39:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [40:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [40:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [41:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [41:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [42:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [42:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [43:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [43:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [44:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [44:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [45:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [45:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [46:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [46:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [47:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [47:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [48:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [48:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [49:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [49:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [50:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [50:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [51:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [51:30]
you can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [52:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [52:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [53:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [53:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [54:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [54:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [55:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [55:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [56:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [56:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [57:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [57:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [58:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [58:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [59:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [59:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [60:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [60:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [61:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [61:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [62:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [62:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [63:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [63:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [64:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [64:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [65:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [65:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [66:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [66:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [67:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [67:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [68:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [68:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [69:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [69:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [70:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [70:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [71:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [71:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [72:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [72:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [73:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [73:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [74:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [74:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [75:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [75:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [76:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [76:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [77:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [77:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [78:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [78:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [79:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [79:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [80:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [80:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [81:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [81:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [82:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [82:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [83:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [83:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [84:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [84:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [85:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [85:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [86:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [86:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [87:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [87:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [88:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [88:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [89:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [89:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [90:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [90:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [91:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [91:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [92:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [92:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [93:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [93:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [94:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [94:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [95:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [95:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [96:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [96:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [97:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [97:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [98:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [98:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [99:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [99:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [100:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [100:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You should run this.
You should comment these two lines.
## [101:00]
And you should run these models.
OpenDouter/free.
Because you might not have any credits in your account.
So you might not be able to run these paid models.
But you can run and change this.
OpenDouter/free.
And then you'll be able to use many free models.
So yeah.
You can edit it via Python add.
You can edit it via Python add.
## [101:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [102:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [102:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [103:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [103:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [104:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [104:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [105:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [105:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [106:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [106:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [107:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [107:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [108:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [108:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [109:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [109:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [110:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [110:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [111:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [111:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [112:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [112:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [113:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [113:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [114:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit via Python add.
## [114:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [115:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [115:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [116:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [116:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [117:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [117:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [118:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [118:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [119:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [119:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [120:00]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
## [120:30]
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
You can edit it via Python add.
does not need any parameter so we passed the description already to the system prompt. Format
issue because LLM ran into some problem it was via printing in a particular fashion right if you see
if there is a thought we pass it out that okay LLM thought so let me print it out LLM then the
next step is out LLM thought of doing something else so we were not able to pass that out and
print it out and that's why there was a formatting issue. Free open router not working just yeah you
## [121:00]
can see I'm using also the same free one. Yeah but out of the guardrails you can this is just a very
simple system prompt you can you know do very much things like don't run RMRF if you're a recording
agent and all of that don't directly push to GitHub ask user for permission and all of that and yeah
we can restrict it put guardrails on it but that's just you know kind of an upgradation over it this
is just a basic part of how the stuff works. Where did you fix iteration? Iteration is fixed yeah
to 10 here currently but yeah you know you can say this is max iteration that is fixed
## [121:30]
Python library is hard to understand not really how to create a prompt just English
Langchain is a what framework to do these things where are you running the tool currently on this
collab can we store memory in the form of video not sure syntax really yeah because I have to print
out this stuff a lot of stuff in this fashion right that there's question then this emoji then what is
the and all of these things which you don't have to do so that's why it will be much easier for you
guys to just remove this printing and just see the main logic the tool function we defined is also
using LLM or just weather API it's just using a weather API right now I have inputted fake data but in
## [122:00]
real life it uses a real API real weather API
when it is done in second iterations why many because in the second iteration
again think react is basically thought action and observe what happened in second iteration is it
first thought that okay I need to call calculate then it called calculate in the second in action
observation it's so that okay the tool ran directly and the finally gave me the response now it goes to
iteration three iteration three sees that we close that first iteration three in iteration three it
sees that okay the calculation is already done the calculation shows that one twenty three multiplied
## [122:30]
by one twenty three equals to one five one two nine there's no more that I have to do so I can just
return the final answer that way it went to third step third iteration but didn't do anything there
it just you know compressed or thought of everything that okay everything is there I can go and now
respond to the user and then again search wikipedia for Wakanda my wikipedia tool failed but yeah it gave that
okay in a Marvel fictional history Wakanda is depicted a technologically advanced nation and all of that
multi-hope reasoning who was born first again I have the same agent is created I'm just using different
prompts now that who was born first the person who wrote Romeo and Juliet or the person who painted the Mona Lisa
## [123:00]
so what is that it goes to wikipedia search Romeo and Juliet gets a date for it
and then yeah it is not running right now the wikipedia API so it basically answers on it on that okay
it was painted in 1415 April 1452 by William Shakespeare while Romeo and Juliet was painted much later and yeah that's why
now this is again you might see this is again a very odd syntax but this is not something you have to do
right this is just so I can show you the traces of how these work that okay at action one thought tool
result action thought tool result action thought tool result just to print these in a very specific
fashion I have just done this so let's look at the agent race for an example I need to find out how
## [123:30]
long Albert how long both Albert Einstein and Isaac Newton lab I need to search for their birth and
you know that date so basically it called you search wikipedia tool with the query Albert Einstein the result
given error page not found because the wikipedia API might be hitting is not the correct one but if it
was the correct one or if I was using you know a different search API it would have given me that
answer then it starts for you know Albert Einstein failed so it is looking for Einstein then it also
failed so it went on to look for Isaac Newton that also failed Newton that also failed and then it says
that okay all the tools failed I'm apologize but I'm unable to answer yours rather than so it is saying
my since I cannot use tool I cannot give you a proper response so instead of giving it from my
## [124:00]
knowledge I'll just say that okay I cannot give you the correct information because I'm I cannot access these tools
now we'll see a kind of you know very simple coding agent giving it these tools that okay run read
file write file run python list files but yeah before that I'll just open chat quickly to see if
everyone's on the track yeah not all the scenarios but a way that okay if you are not sure about
something then don't do this my API key is not working use the open router slash free route that is
working for me I'm using the same thing no doubt really interesting great great great yeah I can define my
## [124:30]
own tool if I'm creating some things if we add tools then bound and answer if the tool fails I mean yeah
you need to create your system prompt and all of these things guardrails that okay if tool fails
it's better you don't respond right what is this yeah if the tool fails it's better to not give user a
fake answer or anything so it's better to admit that okay tool fail not able to answer at this time and
all of these things comes under the category of guardrails sounds cool great great great so now let's
see how we'll be to build the same agent but not for coding so as I mentioned we are defining four tools
one is reading a file one is writing a file one is running python and then another is listing the file so we have
## [125:00]
printed right a function that okay read file basically opening the path f dot read it will give me the
output and then I'm returning a json which basically contains the uh all the file content again for
writing I'm creating the os using the os directory making sure that exists then opening f dot write
my f dot write I'm writing the content that 11 gave us so this is the content 11 gives so right if
you can see directly see that right files ask for two parameters one is the path that this is the file
I want to write in the second is the content this is the content I want to write in so first of all
it checks that the path exists then if the path exists inside the content and then finally gives that okay success
this path is written and number of this these are the bytes or the amount of data that's written
## [125:30]
the third is running python that we are doing by the sub process which is you know something
so it is running python code inside a process python 3 c code so basically when python asks for one
parameter that is the python code and we run that out another one is list file that is basically os
to slash direct if we call this it gives us all the things that are present in the directory and
then we are returning a json of that so if we define this then we have defined this you know dictionary
that okay for this tool or for this tool this is the description for this tool this is the description and
this is basically what will go into our system prop now let's look at the system prop you are a coding
agent you write run and leave a code these are the available tool and then we pass the tool description
## [126:00]
this is basically the tool description right for each tool read file can do this write file can do this
right cool then we pass it the format that it has to use which is react thinking thought act and
reasoning when the format is done this is the final answer that you give us these are the rules that you
have to follow while answering and then we define again the run previously we defined a run agent now
we are defining the run code agent very similar we give it the two descriptions we initialize the system prompt and give it the two
descriptions as well first thing that goes in is the system prompt second is the user query and then
these things have to basically print out stuff so you guys can see if i run this now that is done
cool now let's see how does that work write a python function let me see yeah write a python function
## [126:30]
called is prime and that checks if a number is prime save it to prime.5 then write the test yeah let's
see if our agent is able to perform this it has to create a python file which is prime.py then create
its prime function in it which checks if the number is prime or not i need to create okay at iteration one it failed
iteration two i need to create and save it after i write a test script let's see if that happened or if
our model is just bad seem like it did not happen let's run it again the model sucks that's why i was
## [127:00]
using anthropic so now you can see i need to create two python file one is i'll write is prime so it will
write the is prime function to prime.5 then it will create a test prime because then write a test script that's
important test with it right so it does these three things the function is prime and has been
implemented in prime.py and test scrims test is output these are the outputs so one two two four
13 true 15 poles and all of these things it has done that and finally gave us the final output that came
out of it it's done it in single iteration uh no thanks it is asking yes by permission but we can
## [127:30]
directly run this in this we are asking it again create a csv file add 10 random data print it at
random deserts and all of that so you can see if i go to files see employee.csv created successfully it
actually created the employee.csv if i open the csv it has the data which is the exact data that i
mentioned that three department engineering sales and marketing engineer sales and marketing with
some salary with some names so great our agent is able to do a lot of things
so you can see employee.csv created successfully then in the next step it will write a script to
## [128:00]
basically pass this csv and give us the final report again write a python program using this is
something random it tries this on cf.py it gives us a final answer this is native tools some tools that
models are already providing with and yeah same thing let's just wait for this to run and then we
can quickly jump onto to do's and some questions after that so yeah csv file has been created and
we can see in the files that the csv file is indeed created then it you know created and read some
employees or csv and printed everything out that we asked for this is how basic coding agent is made it
can write file it can read file execute code basically you know do these calculations now all these
## [128:30]
things are for you to explore but yeah a lot of excitement or you can say a lot of to do's to basically
continue building on this first is context management our agent resends everything each iteration you
have asked that question i've answered that so you have to add one thing that after and step summarize
this down so basically the context is saved so that is the first to do you have to add a summarization
kind of thing the second is basically before anything starts before it starts you know execute or create
files or any agent that you're creating first should be a planning stage that okay these are the five
actions that have these are the five to do's that i need to complete then each time that is done it
creates a check mark check mark check mark so that is the second thing second to do you have to add in this
third is this is multi-agent if you are you know curious to just vibe around without using any
## [129:00]
language and lang graph you can just create it with python simple that basically it will just be you
know a researcher dot a researcher deaf researcher and then it will create this deaf coder to create
this so you can create a multi-agent with research with wikipedia or any search tool coder with this
exact things that we have created researcher will tell us okay these things you can you know these
are the things i research on you can write code on in a bit add up web browsing this is you can do
simply via any of the api that is available then yeah model comparison i think we might not be able to
do since we are only able to run a few models on open router but these are the general four to do's
now the chat is open let's discuss anything that is not clear yet
## [129:30]
can okay can we tell it to create a combined tool using provided tool like first degree that's
basically what's happening right it runs fast then passes the second one runs first that's passing
the second information but you found out very one one very good thing people also found out recently
which is you know recursive language model if you have heard it's kind of the same thing let's not
go into that but basically what people currently find out is that instead of you know at each step
learning tools differently what happens or what if at the first step i create a code environment and then run all the
## [130:00]
necessary coding or whatever tools are at one time only so rather than you know waiting every time
for tool call i just at the start then whatever tools that might be needed for this final answer
and then just keep them that is something people discover and are people doing that they are
basically at the start creating a record environment where you know can execute all these
tools it needs to get to the final answer and then use it directly instead of at each step calling
another tool another tool how to practice yeah that's why these tools are there so you first of all go
through this collab again that okay these are the things that we did and this is how an agent is created this is how system problem this is how the tools are created these are the to do's now that okay i have to manage context how do i do that i summarize it after
do i do that i summarize it after n steps so first thing you do that second is i have to add a planning
## [130:30]
stage so it creates a markdown third is you have to create multi-agents so one is one can so one agent
can just research and give output second can just code out based on that research get it let me just do a quick poll
sounds good if any questions the chat is open i'll be happy to answer yeah 90 that's great
the chat not open oh yeah sorry fine tuning i mean yeah we'll discuss some agent day uh applied
## [131:00]
data topics for now we'll get back to fine tuning a bit later not currently no not mandatory to remember
the code but basically how to call an lm which is client dot response dot client dot chat dot completion
dot create then yeah how to initialize a client those things you yeah definitely
goes you can clearly see that right tool it called get current date dot pool which gave us the result
## [131:30]
you can directly see if the model used the tool or not great thanks class was very good thanks thanks
give xledo link yeah
i'll share it with mikey as well so he can share later and i'll paste it here as well
what are genii models in a model such and ready by model something which can generate which are images
model lllm you can also categorize them
## [132:00]
just do it a bit of time then you'll be very much able to understand systems but yeah start getting
into it do these to do's and basically create some kind of a small agent something which can do your
work or something which you are doing repetitively and you know solve you
thanks thanks different between ml models and i mean lllm is also machine learning model right so
again same thing but machine learning models you can machine learn agents comes under machine
learning models that's the easiest thing correct algorithms are reactive sequence
## [132:30]
processor they only respond when prompted hold context how to fix didn't get your question
classical ml is basically dealing with you know tabular data or different kind of data
not lllm is not a part of classical ml so stuff like you know knn's or nearest neighbors and all of
those things can nearest those comes under classical ml but are knowledge graphs basically graphs in
in which those are connected based on the knowledge that okay this is a corresponding to this corresponding
to this this is just build a graph out of it this is just a very simple explanation of it
i mean yeah it would work i think you just have to remove the three from the last and then gpt uss
would work what are some solid projects in gen ai some basically something which can you know
## [133:00]
which uses a lot of google calls and does not get hallucinated i cannot think of an exact idea
but definitely you can think of something like load code right but put it in for a different use case
that sales board you can create which you know finds relevant people on linkedin such research is about
them okay this person studied here you know worked here previously and calculate or gather all that
information then give or generate a sales pitch and you know stuff like that you can be creative and
## [133:30]
this uh you're on yeah rcai model will work you just have to see tool call will work or not
i mean you were able to understand previous lecture previous to this were more about the internals of
parallel this is the first time we interacted with the api and see what can we build on top of the
api which are agents and different api goals and how agents first came into the picture so yeah if
you want to learn about the internals of how stuff works behind the api what an element
internal is go check out the previous videos just after from the to do's read a few general things on
agent you'll check out laying off if you want to classical yeah price tracker from also an amazon
## [134:00]
product so yeah these kind of things which are you know feature selection or named entity recognition
comes under the classical ml kind of thing i mean you need both right if the internals were not clear
you would never be able to think that okay tool call can still fail if the model generates you know
wrong token in the next sequence that's why everything is important equally but yeah you can do a lot of
stuff without understanding internals of parallel cool that was it i hope you like the class there's no more
## [134:30]
question that can we reuse existing tools like web ci you can reuse thanks a lot thanks thanks i'll just
do a quick poll to see if everything's good
great great great 50 excellent sounds good one percent average okay okay okay cool we'll see
i'll see you guys in the next week with you know next sometime i play a topic but for now complete
these to do's learn get into any library you want to any framework you want to and yeah we'll see
## [135:00]
i'll type my id here for people who don't know cool see you guys have a good night bye
i'll type my id here for you guys in the next week with you guys in the next week and we'll see you guys
## [135:30]
see you guys in the next week we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
## [136:00]
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
we'll see you guys in the next week
Thank you.
