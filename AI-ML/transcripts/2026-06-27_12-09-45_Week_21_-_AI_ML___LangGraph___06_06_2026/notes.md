# Week 21 - AI&ML | LangGraph | 06/06/2026

## [00:00]
Thank you.
## [00:30]
Hey! Can you guys hear me? Can you guys see me? Hi, hi, hi. How am I audible?
Good evening, good evening, good evening. Yeah. Cool, cool, cool. How am I audible? It seems possible.
Okay. Waiting for anyone to join. If there are any questions before we start, feel free to ask.
## [01:00]
Basically, what we're going to discuss today is, you know, we have already discussed what an agent is and, you know, what the agent loop looks like.
Today we're going to discuss, you know, how, you know, what LandGraph adds it to it.
So, like, we will be able to easily see, right, what is the thing that LandGraph is providing us.
And then you guys will be able to figure out, you know, how the agent loop we discussed, you know, the bare, while, if-else loop,
how it connects to LandGraph and, you know, what extra things LandGraph provide or not.
So, I don't know. I'm still in the US. That's why, you know, we're a bit late to get up.
## [01:30]
Can we know about the harnesses? We have already talked about harnesses and harness engineering, like, yeah, in, yeah, in a class.
Yeah, classes done on that. Basically, if you want to look more into harnesses, I would, you know, ask you guys to look into Pi,
which is a very good framework and is an open source harness, which you can customize according to your needs.
You know, that might be worth taking a look at. It's Pi, the name is Pi.
Cool, cool, cool. I guess we'll start. I'll share my screen. Just a second.
## [02:00]
Okay.
I'm looking to build a model as an injecting different encoders. We should have looked at it.
The best place you find, you know, if you want to find code and something that worked is to look for Kaggle solutions.
Kaggle solutions, you know, most of them uses ensemble methods.
So, you'll be able to find how they combine different models and, you know, build around on top of that.
And if you want to just build a different encoder, just look at, you know, a few research papers, you know,
## [02:30]
which are directly related to encoders with, you know, only the ones which have a data link attached to them.
So the code link attached to them, and then you can, you know, cross-refer to the paper and the code provided.
So you'll be able to figure that out very quickly.
Cool.
Is my screen visible, guys?
Can we grab a job based on what we have learned?
## [03:00]
Yeah, I have gotten like five, six messages on text from the people who have gotten an intern or a job.
Some people, a person also got an internship in a research lab.
So definitely, you know, if you're just dependent on the code, like, you know, one on one thing,
you just watch a class and, you know, shut down the laptop, then definitely not.
It's, you know, that's something that cannot happen.
But if you know, after some, any specific topic is taught, if you know, just go on top of that,
if that interested you, go very deep into that, not even, you know, look more after the class, you know,
what it is, how it is, what else there is to, you know, learn in that, you know, that might be a good point too.
Yeah, start.
## [03:30]
Cool.
So, yeah, we have discussed agents, right?
What are they, what is the bare agent loop looks like?
What's the while agent loop, right?
Basically the thing, reason, act.
So, you know, and there's a while loop on top of that.
We make, we'll, you know, we pick a model, we make, give it a question.
We ask it, you know, think first.
And then if we have tools based on the given tools, we ask it, you know, if you want any of these tools, feel free to use them.
And we give you back the tool result that is added to the model tool models again, that this is the result of your question you asked.
Now, can you, now are you done?
And can you, can you finally answer the user question?
## [04:00]
If yes, then, you know, we get the final output.
If no, then more tools go around, more thinking happens.
And basically this loops is basically what I did.
It's very much similar in any framework.
It's just, you know, how much opinionated they are.
So, you know, what things they add on top.
So what I've written here is state lived in local variable, control flow lived in if and break.
Yeah, very vague statement.
So what I'm trying to say is, you know, when we build our class six, you know, whatever while located.
It was just in a RAM, right?
We define different variables.
## [04:30]
And yeah, the data was in those variables.
And if, you know, we, some, some, for some reason we restarted, you know, the data was lost.
If there was no reason for us to, you know, interrupt the data or, you know, do anything with that.
So there was no transparency between the steps.
We cannot do anything between the steps.
So that is basically what it meant when I say, you know, state lived in local variable, control flow lived in if and break.
So if and break, if, sorry.
If, while, break, what are the control flows?
And, you know, everything else, other than these, was basically everything stored in a local variable, in RAM, you can say.
## [05:00]
And those were getting lost again and again overwritten again and again.
There was no point for me to, you know, basically interact with the stuff that is going on between different interactions and agents.
It can be, you know, model asking, model trying to run a tool call.
I cannot, you know, interrupt between that, you know, do I want to run that tool or not?
So I did not have that option.
And for some reason, if, you know, my machine, you know, malfunctioned and restarted, my whole agent history state was lost.
So that was the biggest problem, or you can say, the major problem, a loop agent or while loop agent had.
## [05:30]
There's a very clean solution to this, right, if you think about it.
What if we just have a state which we build on top of?
So we have a very defined state, structured state, in which we store every turn, every data, every tool call, and, you know, whatever the agent is doing.
That is basically how we move towards the framework, which is the LangGraph.
LangGraph says that, you know, there's nothing you can do with a while loop agent, nor you can interrupt, nor you can use him in the loop, nor you can, you know, go back in time or, you know, do checkpointing, do memory or any of that stuff.
For that, LangGraph says, I will help you to do that.
## [06:00]
And that, you know, you can read LangGraph code as well, and, you know, document as well, to get more sense of, you know, how they came up with it or, you know, what was the decisions behind it.
But the ultimate thing that matters is that they created a shareable state.
Shareable state across all variables, you know, across all phases of the agent.
And that was the, you know, major part of solving this out.
What this does is that this allows, okay, to start, can anyone tell me just, but since I've, you know, given a breakdown of what our agent was and what LangGraph provides?
Can anyone tell me, you know, what will, what are the stuff that changed and, you know, what we'll be able to do now since we have the state or, you know, we are storing some kind of state.
## [06:30]
More context to the agent.
Hmm.
Not really.
Memory based for the agent.
Somehow.
Yeah.
Context between the agent.
Restart the agent.
Yeah.
Hmm.
Stop count.
What do you mean by stop count?
Okay.
Yeah.
We'll discuss, you know, we'll come up to know what things come, what LangGraph provides after this, you know, after.
## [07:00]
And at the end of this class, we'll be basically able to know this.
Multiple agent can work together, dual execution analysis, communication between agent.
Yeah.
Cool.
So let's get back.
So this is basically what, you know, we are trying to do.
LangGraph suggests a graph.
So we'll basically be dealing with nodes and edges.
We'll see what these different nodes are, basically what a node in LangGraph is, what an agent in LangGraph is, right?
And we'll see what they'll do.
So this was our, you know, basic, while you think, pick a tool, run tool, observe, you know, repeat this thing again and again until that thing is done.
While the graph looks, you know, very much, you have an agent, which is a node.
We have a tool, which is a node.
Agent thinks and asks to run a tool.
## [07:30]
The tool, you know, runs, if there are tool calls to run, it gives back to the agent, it gets back the results of the tool call.
And then based on that tool call, the agent sees that, you know, is the question, you know, the question asked by user, is it done or not?
If that is done, then that's great, right?
Okay.
I no longer need to call a tool call and then I can directly handle this loop.
If not, you'll be calling the tool and think reason about.
That's basically what this graph is saying.
And it's very much, you know, easily understandable just by looking at it.
So what are nodes?
You know, we definitely know what are nodes in a graph, but what are nodes conveying in the lang graph or this framework?
Node basically means the work, you know, work.
## [08:00]
LM coal, coal in a tool, you know, whatever.
This basically is doing some kind of work.
All the nodes do some kind of work.
Either, you know, one node can be LM coal, one node can be tool coal, one node can be, you know, whatever.
Extra stuff, get weather, you know, all these different kinds of tools.
So every node in lang graph is some kind of work that is being done.
That is what a node in lang graph is.
If we, if we now talk about edges, that edges are basically the route.
Route that connects different nodes.
So, you know, yeah.
Nothing to explain what edge is.
## [08:30]
There's some work happening.
The work is happening in nodes.
And to connect different nodes together, we have edges.
Now edges can be of two types.
Edges can be, you know, fixed edges and conditional edges.
We have already seen what a conditional edges is.
We have, you know, go over it again.
What is a fixed edge?
Fixed edges.
If A happened, then move to B.
If A is done, move to B.
Right.
What it would look like is a fixed edge.
A fixed edge would be, this is a node, let's say.
And we name it A.
## [09:00]
And this is a node.
B.
B.
Okay.
Yeah.
So these, these are basically two nodes.
And what a fixed edge does is basically it connects these nodes together.
That if A happened or if A is done, then do B.
If A is done, move to B.
That is basically what a fixed edge is.
Now, what would be a conditional edge?
You know, I can copy this again here.
## [09:30]
And it would be pretty similar, but there would be just a condition.
And this condition is basically what is bringing back the if and else.
Remember, if you go back, if you see here, there's no if or else you can see.
Right.
But here there's definitely if this happens, if that happens.
So like we need some control flows in an agent.
Right.
And that is basically what these conditional edges are for.
So if, you know, if tool call, and then we can check if tool call happened in A or not.
And if there is tool call, then only execute that tool.
If no, there's no need to execute that tool.
## [10:00]
So that these are basically conditional edges.
Right.
Similar to what is there.
Right.
So we have an agent.
And an agent is basically an LLM.
Let's say for now, it's just, it's just a user question, which is passed to an LLM.
It has given, you know, it is allowed some list of tools.
We, and then the LLM says, you know, the user asked for some weather.
So to get the weather, it would need a tool call.
Get weather tool call might be defined.
So if that tool call is called by model, then we go to the next node of tool.
Right.
If there was no tool call called by the model, there's no point of us going to the next tool
node and running a tool, which the model did not even give.
## [10:30]
That is basically what a conditional edges.
Do you understand?
Is this clear?
I suppose.
85.
That's good.
Any questions in the chat?
Cool.
No question.
So now, you know, what was the point of the state?
What is the state even doing?
What does, what are the nodes and it is doing to the state?
So imagine the state is a whiteboard, right?
In a room.
The whole philosophy of Lang graph is that, you know, there's a whiteboard in a room.
There are different nodes that are doing some work.
So to maintain a state, what we're going to do, everything that we do, we're going to write
on that board.
Anyone can go read that board and understand what is happening.
Okay.
That's good.
Okay.
That's good.
Any questions in the chat?
## [11:00]
Cool.
No question.
So now, you know, what was the point of the state?
What was the point of the state?
What is the state even doing?
What does, what are the nodes and it is doing to the state?
So imagine the state is a whiteboard, right?
In a room.
The whole philosophy of Lang graph is that, you know, there's a whiteboard in a room.
There are different nodes that are doing some work.
So to maintain a state, what we're going to do?
Everything that we do, we're going to write on that board.
Anyone can go read that board and understand what is happening.
If there's, you know, node A, node A does something, it outputs a return.
If node B, node B does something, it writes on whiteboard.
If node C, it does something, it writes on, you know, whiteboard.
No one is erasing, you know, what the other did.
They're just adding what stuff they did.
## [11:30]
So like, I will add my contribution that, you know, this is what I got.
And this is what I returned.
This is what he got.
And this is what he's returning.
Whatever we are returning, we are adding that to basically the whiteboard.
Now, since we have a whiteboard, you know, a lot of stuff can happen.
Whiteboard is basically the state.
You know, we have a very well-defined state.
We have a very well-defined whiteboard.
Now we can do a lot more stuff, which we'll see, you know, what are all the stuff we can do with it.
And we'll see, you know, everything in code as well.
Oh yeah, let's go back.
So we have talked about three things, three most basic things that are there in LandGraph.
One is state.
## [12:00]
The second is node.
And then we have edges.
State is basically the shared snapshot that, you know, this is a state.
This is a very structured state.
We all are going to follow.
We all are going to report back to.
The nodes are basically, you know, the functions that we write.
You know, whatever things that doesn't work is basically a node.
And, you know, these edges are basically deciding between, you know, if what, you know, which node we want to connect to which node.
So basically how do we want to route this whole thing?
That is basically the edge.
So I think we have written and defined all three of these down.
A state is basically a whiteboard.
It basically is a shared snapshot and anyone can look at it and see what's happening.
Nodes are basically all the work that is happening.
## [12:30]
It can be calling a tool, calling a function, you know, function you have written.
So any work that is happening is a node.
And node, you know, does some work and returns something to state and that is added to the state.
Edges are basically what decides, you know, what happens after node A, what happens after node B, you know, which nodes connect to what, what happens after node A, you know, what happens if, you know, there are conditional edge and all that stuff.
That's basically, you know, three primitives of what, or you can say foundation of what a land graph is.
Or basically the land graph framework provides us.
Apart from, apart from tool code, what would be the other examples of a conditional edge?
## [13:00]
A conditional edge would be, you know, imagine we ask for the human in the loop.
So if output input by user, that would be conditional edge.
Will we just return tool output or the model will route output enough?
So basically what happens, you know, model, model level runs the tool code.
We, instead, what it does is that it gives us that I want to run this get weather function.
Or, you know, I want to run this get score function with parameters, you know, team name, date, etc.
## [13:30]
And then this is passed to the tool call node.
And this tool call node takes in this, you know, has this get score function well defined.
It takes in the team name, you know, team name one, team name two, whatever.
Team name two, date, and returns back what the access score was.
## [14:00]
This is then fed back into the model.
And this is how it works.
So model level calls the tool call.
Yeah.
Answered your question.
Answered the other question as well.
But yeah.
Are we clear on, you know, what are the three primitives?
Do we understand them very well?
There should be no confusion here.
Cool.
Just for the sake.
And this will be local.
Okay.
So now we'll see, you know, in DPUB or not in DPUB, just what state node edges are.
## [14:30]
And then how do we connect them and write them in a code?
So basically, you see how simple and how in very few lines, we can create, you know, we
can write the whole API structure of lang graph.
So basically a state is a dict.
Dict is shareable.
And that is basically what our whiteboard is.
Whiteboard, you can assume.
For intuition, I've cited a whiteboard and, you know, in code, it basically is a dictionary.
Nodes return partial update.
The graph merges them.
These are the three things happening, right?
There's a whiteboard that's there.
There's some nodes that are doing the work and just returning or, you know, just writing
what the node done and, you know, not changing the stuff of other nodes are written.
## [15:00]
And then there's a final graph, which merges all of these things that, you know, a
happened, b happened, c happened, you know, this adds to them and, you know, whatever.
However, we define the graph.
And that's basically what the after merge graph looks like.
What are reducers?
Reducers are basically, you know, a new thing.
So basically when a node does a work, after a node, whenever it does something, you know,
we have two choices.
## [15:30]
Do we rewrite something or overwrite something on the whiteboard or do we append to whiteboard?
So basically these two things can happen.
You know, either we go, either, you know, a node bug on some previous node's work and then
say, you know, this previous node's work, you know, needs to gain something and it overrides,
you know, whatever that previous node returned.
Or the second thing is it can just append to the whiteboard.
You know, this is the new stuff that I'm providing.
This is, this should be added to the state.
And that is basically what appending to a whiteboard means.
## [16:00]
And basically, I know reducers are basically the things that Langrath uses for them.
By default, you know, it is configured to override stuff.
But yeah, you can, we can very well define, you know, when to use it for append.
So if we say that, you know, in this list append it, we'll basically just append whatever the
work that is done.
It can also append by the ID, you know, if we want to particularly add it, you know, append
to some thing in the whiteboard.
So that is basically what reducers are.
Message state is basically a pre-built state that, you know, Langrath gives us.
It has one message, this key, subclasses, you know, whatever.
It's the starting point.
Cool.
So nodes, basically how do we define a node?
Any function can be, you know, we can define any function and, you know, use it as a node.
## [16:30]
Basically node does some work.
So if any function we define is doing some work that we can classify as a node.
It could, and you know, it should return a state update, not the full state.
Because we are not, we do not want to rewrite the full whiteboard again and again, again.
We just want the node to, you know, do its work and return, you know, what's the output
for the work it has done.
That is what we want the node to return.
And that is what is, you know, a node is supposed to return.
Not the full whiteboard of the whiteboard and, you know, just returning everything new.
We just want it to update some and update the only thing that is at work done.
So just its state update.
That's what we want from a node, you know.
## [17:00]
Okay.
So for edges, we will describe, you know, what a normal edge or a fixed edge is.
It's just a simple edge between A and B. A conditional edge is something, you know,
from A to B, if router, you know, whatever this router can be.
There are two vague, or, you know, you can say default edges in, what it is, a land graph,
which are, you know, start and end.
This basically marks the start of a graph and ends of a, end of a graph.
So you'll see it in most of the land graph or, you know, graphs you build.
You'll always start with the start and you'll always end with the start.
## [17:30]
This is just a way of telling that, you know, this is the starting point.
This is the entry point to my graph or, you know, my agent.
And this is where I, you know, finally returned the users, finally returned to user.
That is my end state.
So these two states are default.
And then, you know, we can run in parallel.
So there's, you know, we can fan out.
So from a particular edge, we can fan out to multiple options and, you know, explore
and come back to something.
That is also something you can do.
Cool.
The next thing is, you know, when we are done building that, you know, I've thought through,
these are the nodes that I want.
This is how they connect to the edges, either fixed, either, you know, conditional,
either fanning out, whatever.
After we have decided that, we finally build this graph, which basically means we compile this graph.
## [18:00]
What this does, it basically, you know, checks the structure and checks everything is done.
Attaches check pointer and store.
We'll discuss what check pointer and store are.
But, you know, for now, I assume it attaches something to it.
And then basically it gives us a final verifiable running state of this graph after doing every check.
So that is basically what compiling a graph means.
It's basically, you know, the final state, you know, that we have done all the edits we want to.
Now we just want to run this graph.
You know, want to submit this graph and run it.
Cool.
Any questions here?
Do we always need to have a predefined workflow for the lang graph?
Okay.
What do you mean by that?
## [18:30]
Like, is your question?
Do we need to, what exactly?
Do we always need a predefined workflow?
You have a workflow, right?
And that's how you have some workflow in mind.
And that's when you will start building an agent, right?
You cannot just build an agent for something or anything.
You need some sort of an idea, you know, this is what I want my agent to do.
And this, and then first of all, you need a, you know, this is what I want my agent to do.
And then you discuss and then you go and think, you know, for this to be done, these are the different edges or these are the different functions I want.
These are the different tools I want.
And then you start building.
So you need an idea at least to start with.
## [19:00]
How do you build long running agent?
Is lang graph dynamic?
Is lang graph useful?
Where the work is dynamic, not predefined?
Hmm.
Yeah.
Very well.
When you say long running agent, what do you mean by that?
Long running agent is also defined, right?
What do you mean?
It's not defined, not predefined.
Any, I mean, while I wait for it, anyone else, please?
Any questions you can ask?
Like one agent can decide it needs four parallel tasks.
Yeah.
But those four parallel tasks might be, you know, just for each node is an LLM core.
## [19:30]
So, you know, one, two, three, four.
But from this upper node, these four are fanning out, right?
That's what you're saying.
Yeah.
You can very well do that in lang graph.
That is also, you know, somewhat defined.
That is what fan out is.
You obviously don't know what the output would be, but you obviously know, right?
What other steps it would take to get to the output or not get to the output.
Does building and apply agent and board skills positive?
Yeah, definitely everything.
Mostly in companies are agentic.
Yeah.
Can we have multiple tools?
Yes.
Can we use multiple LLM for different tasks?
Yes.
## [20:00]
Definitely.
Yeah.
Can I start from any node?
You know, start where you have defined your entry point is, and then you know how it connects
to the next thing.
That's what edges are for, right?
You start from the starting node.
You connect the start node to something, right?
Let me go back.
Let me, you know, depict this.
So you have this start thing.
Start thing.
And then you can say you can have a node, b node.
So, you know, these, this is very fragmented.
So you definitely will start somewhere and you definitely will end somewhere.
## [20:30]
And in this in between, you can connect them.
Anyhow, you can make this conditional and you know, either you can make this condition or
not.
Just keep it fixed.
Whatever depends completely on you.
But yeah, you need a start point.
Then it goes somewhere.
It does something, something, something.
And then finally, this is done.
Some if here.
If condition.
And then this final, if that is fulfilled.
If everything is there, then you finally understand.
That is basically what, why you need to connect everything up.
Hmm.
If I have to build an agent that takes an input from frontend react app and produces output
## [21:00]
that needs to be shown on the react app.
Sure.
For human in the loop flow where reviewer can accept, edit or reject the output, which can
initiate.
Does it make sense to do this with LangGraph?
Or does an API goal?
Yeah.
So in LangGraph, there's an interrupt function you can use.
And that very much solves your problem.
Interrupt function is basically what human in the loop is.
So after a tool goal is, you know, about to go, you can interrupt that and wait for
the human output.
And if that is yes, no, you can command a LangGraph to, you know, that the output for, that the
## [21:30]
input from human to run this tool goal is either yes or no.
And based on that, you know, decide your next step.
We'll see the interrupt command as well.
When we'll be building.
Okay.
Yeah.
Mostly I'll record a few offline videos for the project, but there's this project in LangGraph
AI, which is open SWE, which is something you guys can, you know, go after this class and
try to understand.
Basically, you know, very LangGraph based, LangSign based thing, very actively developed by the
LangSign team.
So it's an open source, either you can contribute to it, but I would, you know, suggest you
to start building one of your own based on this idea.
## [22:00]
So just try to, you know, mimic this and see how much better you can make it or, you know,
what, how differently you can make it.
Maybe a different architecture, maybe some different ways of calling, you know, or compiling
a graph or whatever.
But this is a good starting point.
I have given this to a lot of people who have asked, you know, starting project and, you
know, worked out great.
Cool.
Are we clear on everything?
Most edges, nodes, reducers, you know, whatever you've done, compile, message state, reducers,
state, all these things, compilations.
So the next thing is, you know, how, what are the most common starting point in LangGraph?
## [22:30]
So basically we have already talked, there's a starting edge, there's a starting node, ending
node, starting edge, ending edge.
And then there's some node that is doing some work.
So how will we define this in code?
It will start that, you know, this will start with the state graph that will contain the
message state.
Message state is what we're getting, something predefined, right?
Now we add a node.
So, so these are graph.
In G graph, we are adding a node.
The node will give the name to the node and, you know, what that node does, the function,
which will, you know, what will happen in this node.
So function for that.
Then we'll add edge, you know, start and node.
There's an edge between them.
So there's the direct connection.
So start and node connects.
## [23:00]
Then we'll add another edge.
So start node and end.
So we'll add an edge between them.
And then finally we'll compile.
So this is, you know, in six lines, you've seen that, you know, how to add nodes, how
to connect edges and how to compile your graph.
That is basically the whole API surface of LangGraph, you know, the six lines of code,
which is very readable.
That is basically what, you know, starting for the hello world, hello world in LangGraph
can be.
Yeah.
So command is basically what we'll use.
This will come after interrupt.
Command is basically something LangGraph provides us that, you know, update this thing based
## [23:30]
on this.
So, you know, based on the human in loop, if the command is yes, we'll go and update that
thing.
And it replaces the router and the edge, sort of.
It basically is, you know, allowing something and not.
So basically a command, you know, very literal meaning of a command.
Now comes the fun part, you know.
Now everything will connect back, right?
So there's something known as persistence, or you can say check pointer.
This is what LangGraph provides us, which are, you know, old agent will definitely have node.
And it would struggle to provide us that.
What is the snapshot?
What is the check pointer?
Check pointer is basically, you know, at any point in the agent's execution, I can look
at, you know, what happened at what stage and, you know, either can go back to it and,
you know, start from, start from a previous instance again.
## [24:00]
So basically like time, time traveling back and started from somewhere.
That is something I can do with checkpointing.
I can use checkpointing as memory, you know, a lot more stuff.
But it's basically just a snapshot at every step.
At every step, we take some snapshot and it's, you know, basically how do we define,
you know, when it is, you know, what, you know, what step is what.
So there's a thread ID which is attached to every snapshot.
And that's what tells us, you know, this snapshot was taken first, then this, then this,
then this.
There's a different snapshot we can take.
Either we can, you know, take a snapshot at each step and, you know, or take some snapshot
after some execution is done or whatever.
That is basically what check pointer is.
## [24:30]
It's very well used for debugging.
So, you know, before and after a node or before and after some function, we can add checkpointing,
right, so what happened, what was the thing, what was the whiteboard and all that stuff.
State before this thing, what state after this.
We can clearly check, you know, what change and debug stuff easily if something is failing.
So a lot of use cases.
And all of these points back to this state.
Because this is the only thing that is allowing us to happen.
There's a whiteboard in a room.
What check pointer means is that, you know, I'm going to that whiteboard and clicking a photo of it after every step.
I go and click a photo of it after every step.
That is basically what my checkpoint is.
## [25:00]
Right.
Because that is basically what, you know, looking at it, I don't go back at any point of time.
You know, oh, this was the state looking back.
Let's go back there and restart.
That is basically what checkpointing is going.
So if you are assuming the state to the whiteboard, clicking photos of it.
So just to make sure we remember what happened at each stage is what a checkpointing is.
In a photo, you know, a key can be, you know, time when the photo was taken.
That is basically a very intuitive way of understanding what a checkpointing is.
Now, right.
So checkpointing or snapshot is, and, you know, we can take this after every node execution.
You know, after every, after we move from one node to another.
So we can decide, you know, when to take the snapshot.
## [25:30]
When, what do we want to keep by basically thread ID, but also, you know, we can.
Yeah.
Thread ID basically means, in my photo, it will mean that, you know, there's some time attached to it.
Okay.
True.
So what persistence or what?
Checkpointing and logs.
There's a conventional memory, human in the loop, time travel, fault tolerance.
You know, all these four stuff, just because we have some state, you know, we have a persistent state.
We have a shareable state.
And that is the reason we can allow these all four things to happen.
Can anyone tell me, how is it possible to, you know, allow memory, human in the loop, and time travel with checkpointing?
Since I've explained checkpointing, can anyone do that?
## [26:00]
And, you know, tell me, you know, how will we unlock memory?
How will we unlock human in the loop?
How will we unlock time travel?
How will we unlock fault tolerance?
While I leave the questions?
Yeah.
And basically, we update state based on, you know, just what that node does.
If the agent is stuck, can we?
Yeah.
That is basically what fault tolerance is, right?
We shall ask, you know, if the agent is stuck, can we resume from a particular node?
Which basically means, can we resume from a particular checkpoint?
You know, my agent got stuck at this thing.
So I can definitely move back, you know, just to the previous snapshot and start continuing from there.
## [26:30]
That is where checkpointing helps us.
So, you know, we have already found a solution for that.
In the checkpointing, can the checkpointing and perform persistence in database?
I mean, is it extendable?
I can write a custom function to say, yeah, you can save it in Postgres or whatever.
Yeah, in the state.
Where are these checkpointing are storing?
Where are these checkpointing are storing?
What do you mean by that?
In memory, right?
It's very, very well written here.
So in memory, then either you can save in SQLite, which is our local thing.
And then, you know, Postgres if you want to.
So, unlock memory by reading that was checkpointing.
## [27:00]
Sure.
Okay.
That is correct.
We can save our state and point, but we can resume.
Correct?
Okay.
Still waiting for answers, for memory, for human in the loop, for time travel and for fault tolerance.
I've already explained, you know, given an example of fault tolerance as well.
Human in the loop can be done by checkpointing a state where we ask a human to proceed or not.
Correct?
Human in the loop conditional and see all the checkpoints for time travel.
See all the checkpoints for trial travel trace.
Correct?
Okay.
That explains.
## [27:30]
And for memory, yeah, we can definitely use it.
Cool, cool, cool.
Everybody seems to understand that.
And then, you know, definitely we already understand what a thread versus a store is.
We don't, but yeah.
State within a thread, checkpoint, checkpoint is basically that store is memory across thread.
So only storing something for a thread is check pointer and storing something across threads is a store.
So these are the difference between them.
Just storing the thread and just storing it in the memory for a lot of threads.
That is the difference between a check pointer and a store.
Based on our needs, we can decide, you know, either we just want this node or particular nodes to access that, whatever checkpoints,
or we want the whole thing to access that checkpoint depending on the use case that we are building it for.
## [28:00]
Cool.
Now we are into the human in the loop thing.
What lang graph provides us for that is basically an interrupt function.
Right?
It could be approve.
You know, it could be decline.
It could be yes.
It could be no.
What we need for that is a check pointer.
Right?
Because, well, I'll tell you some interesting stuff about interrupt as well.
But yeah, we need a check pointer because we'll see, you know, okay, something is running, then it hit a point and then it asks for a human in the loop.
Now it can wait for, you know, either a human can reply in a day, in a second, in a minute, in a week, in a month.
## [28:30]
Right?
Time doesn't matter, right?
Because we already have a snapshot.
You know, whatever happened before this, we know.
And now we're just waiting for the human output for it.
If it gives us, it's fine.
If it knows, then the process keeps hanging.
That's basically what an interrupt is.
So with interrupt, we can decide, you know, with interrupt is basically how we provide human in the loop ability to,
uh, to our agent.
And we can easily understand why the need of checkpoint is there.
One, another cool thing with interrupt is, imagine.
Ah, so basically interrupt will not refresh or restart from the point.
Ah, so imagine, you know, I'm running an agent.
## [29:00]
I hit an interrupt.
And then I give it, you know, yes, continue.
It will not start continuing from there.
That is not what LangGraph does.
What LangGraph does is that it stores my response and it restarts from the last checkpoint.
So that is basically, because, you know, can anyone tell me why is that?
Let me, let me repeat.
Imagine we are.
Yeah.
We are running an agent.
Right.
We hit a point.
And human in the loop.
Let's interrupt.
Oh.
Comes in.
Comes in.
Comes in.
Now, when I give back response to human in the loop, it does not continue.
## [29:30]
From that particular...
From that particular.
But, he starts from the last checkpoint with my answer.
So, yeah.
So, this is the question.
So, we are running an agent.
We hit an interrupt or human in the loop.
I give it back the response.
Either yes, either no.
It stores my response.
But now, what LangGraph does.
It does not, you know, it does not, you know, restarts from that particular point.
So, we are running an agent.
We hit an interrupt or human in the loop.
I give it back the response.
Either yes, either no.
It stores my response.
But now, what LangGraph does.
It does not, you know, restarts from that particular checkpoint.
But that particular instance of, you know, whatever the thing was running.
So, you know, whatever the thing was running.
So, that particular instance of, you know.
Whatever the thing was running.
And then, you know.
So, let's see.
Let's see.
So, let's see.
## [30:00]
Let's see.
Let's see.
Let's see.
Let's see.
Let's see.
Let's see.
Let's see.
Let's see.
Yeah.
So, this is the question.
So, we are running an agent.
We hit an interrupt or human in the loop.
I give it back the response.
Either yes, either no.
It stores my response.
But now, what LangGraph does.
It does not, you know, restarts from that particular checkpoint.
Checkpoint.
But that particular instance of, you know, whatever the thing was running.
And waiting for interrupt.
Now, if I give my answer here.
It does not start continuing from here.
It goes back and, you know, restarts everything.
And when this time it hit interrupts, it has my answer yes.
And then it continues.
## [30:30]
That is what happened.
You know, that's what happened when LangFuse meets an interrupt in its process.
Now, my question is, why does LangGraph do this?
It's very Python, you know, based.
If you know it, you know it.
If you don't, you know it.
Not Python.
You know, whatever you can think of.
Human in the loop is a feedback or validation that it needs to accept as an input and make
the process again.
Yeah.
Why do we need to run the process again and not just, you know, continue.
Wait.
Imagine this.
The agent started from here.
It hit interrupt here.
Why not just continue here?
Because it can't.
It only starts from the last checkpoint.
It has not stored the activities it has done.
## [31:00]
No.
At every step we are storing.
No.
Imagine like at every step we store.
Then what?
Cool.
Yeah.
Basically the point is that, you know, interrupt is not like a Python data function.
Basically the data function, you know, can easily resume from a particular point of time,
from a particular point of input.
But that is not the case for any other function.
To rerun any other function, to resume any other function, there is no resume in a function.
## [31:30]
So, first time it hit interrupt.
Function completed.
With output.
Ask human.
Right.
The function completed.
That was the output.
You know, ask human.
And wait for it.
Now, we respond back.
Yes.
It restarts.
With my input to the input.
Okay.
So, let's see.
Okay.
So, let's see.
Okay.
Let's see.
Okay.
Let's see.
Okay.
Let's see.
Okay.
Let's see.
Okay.
Let's see.
Okay.
Let's see.
Okay.
Let's see.
Okay.
Let's see.
Okay.
## [32:00]
Let's see.
Okay.
Let's see.
Okay.
Let's see.
Okay.
My input.
To be.
Interrupt.
Saved.
And.
When we hit.
Interrupt.
Again.
This time.
Yes.
We put.
This.
We get it.
This is basically.
What happens.
Do we get it?
Very.
You know.
Very.
Very.
Non-trivial thing that happened.
But.
We now know why this happens.
## [32:30]
Yeah.
I just woke up.
Sorry for that.
Now.
Do we get it?
With this.
Whatever I have written.
Let me move it up.
If you are not able to read it.
But.
Yeah.
Any questions.
Or do we get it in the chat?
Okay.
Okay.
Whenever we hit an interrupt.
We say.
No.
Everything needs to be restarted.
Because we cannot resume a function.
We have to restart a function to rerun it.
That is basically why.
Let me do a quick poll for this.
Okay.
Okay.
Let me do a quick poll for this.
Okay.
Okay.
Let me do a quick poll for this.
Okay.
Let me do a quick poll for this.
## [33:00]
Okay.
Let me do a quick poll for this.
Okay.
Let me do a quick poll for this.
Okay.
Let me do a quick poll for this.
Okay.
Let me do a quick poll for this.
Okay.
Let me do a quick poll for this.
Okay.
Let me do a quick poll for this.
Okay.
Let me do a quick poll for this.
Okay.
Okay.
85.
Yeah.
Growing.
For the 10% of the, you know, rest of the people.
## [33:30]
If you don't understand it, it's the right time to ask rather than, you know, complain
in artist code.
I don't know what that is getting you because, you know, people who want to work are working,
you know, learn and want to learn and are learning.
And then there's some bunch of people who just wants everything in hand, which cannot,
which is not possible.
I would love to do that.
But, you know, there's some things that cannot be done.
Okay.
Cool.
No questions in the chat.
We'll continue.
So that is basically what a checkpoint is.
What an interrupt is.
So yeah.
No reruns from the top one.
Resume.
And there are four rules.
So like, you know, since, since, okay, what are the side effects?
## [34:00]
What are the side effects of interrupt?
Can you tell me that?
Now, since you know, you know what happens when you call an interrupt, can you tell me, you
what are, what are, what are its side effects?
Very, very beautiful thing.
If you understand this, try to think of it, what can happen, what can go wrong?
Waiting for it.
LLM goes fine.
## [34:30]
More usage of tokens.
Sure.
Sure.
Sure.
Okay.
Imagine, you know, before you hit an interrupt, okay, let me make something.
Imagine this was a whole whatever thing.
This was our whole agent timeline.
And this is where we hit an interrupt.
And mark it as red.
Interrupt.
Now, whatever we say, you know, yes to it.
Yes.
Imagine we responded yes.
Now this needs to be run right.
It will start from the top.
Oh, I need.
It will restart from.
And this time the output would be yes.
And the first time it only ran until.
Okay.
No, no, no.
This is not what I wanted to do.
So the first time it ran until here, it hit an interrupt.
## [35:00]
For that interrupt, I said, you know, yes, continue.
And then in the next time it, you know, completed the whole thing.
This, you know, this thing.
This part of the execution.
Okay.
Okay.
Okay.
Okay.
So the first time it ran until here, it hit an interrupt.
For that interrupt, I said, you know, yes, continue.
And then in the next time it, you know, completed the whole thing.
This, you know, this thing.
This part of the execution.
Can anyone tell me now?
I'm just going to tell you.
Incomplete workload of content.
Re-resuming of task is done.
The task will take more time.
Repeated function goal was it?
Definitely.
Okay.
Okay.
Okay.
So the first time it ran until here, it hit an interrupt.
For that interrupt, I said, you know, yes, continue.
And then in the next time it, you know, completed the whole thing.
This, you know, this thing.
This part of the execution.
## [35:30]
Can anyone tell me now?
I'm just going to tell you.
Incomplete workload of content.
Re-resuming of task is done.
The task will take more time.
Repeated function goal was it?
Definitely.
This part of execution is repeated.
I'll check who answered that.
It's repeated.
So you want to make sure, you know, there's no crucial stuff.
Major stuff is happening before you hit an interrupt.
Or if there is, you handle it very gracefully.
Because, you know, imagine if you send an email before you hit an interrupt.
Right?
You send an email to something in your agent pipeline.
Now, when you interrupt, you know, now when you hit an interrupt and you get a response
back to it, this thing is going to run again.
And there's a new email that's going to be sent out.
So there's, you know, spammy things that can happen to your agent.
And, you know, these are the things that you can get.
And you know, these are the things that you can get.
You might, you know, overlook.
But, you know, you definitely should not.
Do you understand it?
So, these are some rules.
There should be no problem.
There should be, no problem.
## [36:00]
Okay.
So, if you send an email before you hit an interrupt, right?
You send an email to something in your agent pipeline.
Now, when you interrupt, you know, now when you hit an interrupt and you get a response
back to it, this thing is going to run again.
And there's a new email that's going to be sent out.
So there's, you know, spammy things that can happen to your agent.
And, you know, these are the things that you can get.
You might, you know, overlook.
But, you know, you definitely should not.
Do you understand it?
So, these are some rules.
There should be no bear to accept our interrupts.
There should be same order every run.
So, you know, everything should be the same.
There should be no changes.
Everything should be JSON seriesable.
## [36:30]
So, you know, we can easily pass through it and then make the minor button.
So, these are the things you need to solve for these stuff to not happen.
Cool.
Well, you know, to solve something like this, you can, you know, didn't think, you know,
come to an engineering solution that, you know, you can store some extra parameter
that, you know, if interrupt is called.
And then when you rerun your agent pipeline, you can use that parameter.
You know, if that interrupt is, you know, if interrupt is called for the second time,
you won't run some things or something like that.
Well, you can definitely come up with different solutions to it.
But the thing that I wanted to share is there.
There's something that, you know, this definitely happens and you have to very well be aware of it.
## [37:00]
So, these are some very quirky things inside.
Land graph.
Cool.
And then static was a dynamic interrupt.
So, basically interrupt before and interrupt after something.
I'll use this again.
I'll use this again.
So, imagine we hit something in this agent, there's a node here.
Right.
Node.
And, you know, there's some wrong stuff that is happening.
There's some error here.
So, how can we debug this?
It's basically, we can have two points before and after.
This is before.
Before.
This is after.
## [37:30]
So, we put up an interrupt before and after to see, you know, what things are happening and, you know, what changes after this node runs.
So, any particular function run and see the difference you would have to basically, you know, debug it out.
For debugging.
That's basically what these things are for.
And, yeah, simple interrupt basically dynamic.
This is basically the real human in the loop.
Cool, yeah.
So, then we have time travel.
## [38:00]
We already know what that is.
We are storing some kind of set points with some thread IDs.
So, there's a function we can, you know, use getStateHistory in which we can pass, you know, thread ID for that particular conversation.
Give me this.
So, based on that function, we can, you know, restart from or replay from any point of time, any checkpoint we want.
And that is basically what time travel is.
There's two stuff, you know, there's two things that you can do here.
I need to go back to this, yeah.
So, time travel.
Two things can happen.
One is replay.
## [38:30]
One is fork.
So, you know, another way of thinking it, you can assume this checkpointing.
Checkpointing.
As in Git.
So, since, you know, Git is very well defined.
You know what Git is, what timeline, everything is.
Basically, replaying means checking out.
Check out at some point of time.
Which we can clearly do via whiteboard.
And another thing you can do is fork.
So, you can branch off of something.
## [39:00]
These are, you know, the two things that we can do.
These are basically the two things we can do based on time travel.
It is very much like, you know, Git.
So, you know, check out and, you know, create a new branch, create a new fork of something.
So, you know, from some particular thing, you know, branch off and do something else.
Or we can replay or, you know, go back somewhere and check out in time.
That is basically what time travel, or, you know, what I mean by time travel is.
So, now, yeah.
That is basically, you know, if you go to docs.langraph.
You'll be easily able to see, you know, what all things they provide.
What, you know, production systems you use.
## [39:30]
How to test.
How to, you know, backward.
There's a UI now, which you can use.
You know, all these things.
There's two different APIs.
Graph APIs and Functional APIs, which you guys can read into.
And then one thing I'll ask you guys is to T pages.
These are, you know, the latest thing that LangSane has come out with.
So, I'll not tell you what this is.
But, yeah.
I'll ask you guys about it.
We'll definitely go through this.
But, yeah.
Coming back.
Now, let's see some code and see, you know, how easy it is to write the LangGraph.
So, basically, you need LangGraph, LangSane, whatever Python, OpenAI package you use.
We are going to use a free model from Jemma, from OpenRouter, which is Jemma 31 billion.
## [40:00]
Pretty, very, very good model.
I love this model.
Very small and very capable.
I ran it locally in my machine as well.
You know, do stuff while I'm away or off the internet for some time.
Or, I want to, you know, explore these different things without spending money in APIs.
Cool.
Before that, are we, you know, cool with everything?
Cool, cool with me.
So, basically, state node and edges.
## [40:30]
Let's start with that.
You know, and this is basically the hello world.
We have a eco function, which is returning some answer to the AI.
So, human asks something.
We, users say hi.
And we call this eco function.
And eco function is an AI, which is returning us hello world.
So, let's see how we build this.
We'll start by defining a graph.
And, you know, this is basically what our graph is going to look like.
And this is basically our whiteboard, the message state.
Let's map everything out to everything we have learned and see how easy it is.
So, right.
We start building our graph.
We define, you know, what our state is, what our whiteboard is.
And then we'll start adding edges.
We'll start adding, you know, what do we want to do?
So, I'll add, you know, eco function.
## [41:00]
So, you know, this is the eco function that I'm doing.
I can give it a name as well if I want to.
But this is just the function.
What this function does, is it returning something.
And I've already mentioned that nodes return and update, not the whole state.
So, this node is only returning its update.
You know, what it is going to do, what it is, what it's going to be.
And not anything else, not the whole state reunite.
And then we'll start building that, you know, there's a start edge, which we know what it is.
Basically, we import this from line graph.
Start and end.
This marks the start of the graph.
We connect this to our eco function, our eco node.
And then we connect the eco node to the ending.
That marks the end of the thing.
And then we finally compile this thing.
So, let's see.
## [41:30]
And then, you know, starting the graph with initial message of user saying hi.
And then seeing, you know, what.
So, basically, humans said hi.
And AI said hello world.
That is basically what.
The easiest way of writing, you know.
We have explored every stuff.
Nodes, edges, compiling, invoking.
And you can clearly see how easy it is to navigate the line graph API.
And why it is so, you know, why it makes sense to use a particular framework for some stuff you're building.
Yeah, you can basically, you know, visualize any of your line graph code to see how it looks like.
With, you know, very simple Python.
To see, you know, what the graph is looking like.
Since it's a graph.
It's getting compiled.
## [42:00]
There's nodes, edges.
Similar stuff.
So, this is basically what it will look like.
You know, try to visualize it.
Now, how do we define a tool?
We would, we use this decorator.
And then we, you know, define a function of what the tool is going to be.
This tool is getWeather.
And then we make, you know, how do we make an LLM user tool?
So, we, there is something known as bind tools.
This bind tools is basically which, what attaches the different tools that are available to our LLM.
Since the only tool that is available is getWeather in this list.
You know, getWeather is get appended to make LLM.
So, whenever an LLM is called, it knows, you know, that these are the tools that are available with.
Now, if we use this again, it will, you know, show us that, you know, forgetWeather and if you pass the city to Tokyo.
## [42:30]
And, you know, we'll get some output.
So, let's see.
This is our agent.
It is returning LLmbTools.invoke state messages.
So, it is going to call LLmbTools with, you know, whatever state it comes in.
And then this is the route that, you know, if last state messages minus one, return tools.
If last tool calls, and this is basically a conditional edge.
If there was tool calls in the last thing, you know, then continue.
If there was no tool calls, then else end, right?
So, if there was tool called in the last turn, which means agent asked for tool calls and tool calls are called.
I need to go back to the agent first before I end.
And if there were no tool calls that were called, you know, we can end this thing.
## [43:00]
That is basically what this whole, this is a conditional edge and this is our LLM tools.
So, let's see.
Again, we start building a graph, we define our message state.
You know, we start from our message state.
We add the first node, which is our agent, which is basically this LLmbTools.
We add another node, which is basically the tools, you know.
Since I've already explained that LLM is not, LLM does not, never runs the code, never runs the tool.
It just tells you, you know, what tool it wants to run and with what arguments it wants to run,
with what parameters it wants to run this.
That is basically what an agent or an LLM will do.
Then we'll add this tool called tool node, which will basically execute that particular tool.
## [43:30]
And this is basically what Langrath provides us, which is, you know, default tool node.
In this tool node, we can pass any tool which we want to run.
So, we'll have our agent, we'll have the second node as our tools, and then we'll start building the edge.
That, you know.
We start, we go to the agent, then agent with a conditional edge around the tool,
and then tool to the agent, and then finally compile.
Let's see what it's going to look like.
We start, we go to the agent.
Agent, you know, if there's any tool called, agent goes to the tool node and goes to the, you know,
the tool gets executed here and gets back to the agent.
Agent checks again that if it still needs to call a tool called.
If no, then it goes back here.
## [44:00]
So, this is basically what our conditional edge is.
And, you know, we can clearly see what the, you know, this is basically what I mean.
We can, you know, look into this, the state and everything.
What human said, what's the weather in Paris, Tokyo today?
AI said, name, get weather, arg city, Paris.
Basically, what our AI did is called out, you know.
Okay, I want to call a tool call since I don't know what Paris is.
And then it called another tool call in Tokyo.
Since we asked, you know, what is the weather in Paris in Tokyo?
The tool call returns 80 degrees Celsius clear and 24 degrees Celsius clear.
And then finally the air it unders, the weather in Paris is 80 degrees Celsius clear.
While the weather in Tokyo is 24 degrees Celsius and raining.
That is basically what I mean, you know, when we can, with state,
## [44:30]
you can look over, you know, whatever is happening.
Can you please share the notebook link?
Can you explain the syntax of the conditional edge?
Yeah, yeah.
So, we are looking at, you know, the last message that happened.
Basically, you know, looking over an array, you can say.
We are looking at the array of messages and, you know, what's the last thing that happened.
If at the last, there's a tool call that happened.
You know, if the last is a tool call, then we go back to the tools node.
If there is no tool call, then we go to the end node, right?
Look here.
If there is a tool call, we go to the tool node since we want to execute the tool node.
If there is no tool node, we go back here.
That is basically what this conditional edge is.
## [45:00]
This edge is conditional, right?
You can see, like if I can, basically what's happening, agent is, agent have tools.
Conditional edge is, if tool was called, only then I need to run this tool node, right?
Because this tool node is executing that tool.
So, I need to check if there was any tool call by the agent.
If there was any tool call by the agent, then I'll run the tool, return the result
and check again, you know, what the response of agent is.
If there is again a tool call, then I'll again run.
If there is no tool call, then I'll end this up.
That is basically what it is.
I'm looking at this state, you know, whatever my state is, you know, whatever happened to
it at the last, that is what -1 is.
And then seeing if there is any tools.
If there, at last, if there are any tool calls.
## [45:30]
If yes, then go to the tools node.
If no, then go to the end.
Do you understand that?
Cool.
So, now how do we do memory?
It's very, you know, we use this, whatever the thread id we want to use.
And then in memory graph graph in work, we can pass this config, you know, start from wherever
the config we want to.
Basically, how do we store checkpoints is whenever we compile a graph, we'll add this checkpoints
as, you know, in memory saver, you know, whatever memory, wherever you want this checkpoints
to save.
So, when we compile this graph, we pass in a variable check pointer, where, you know,
wherever we want to store it.
And that is basically how we, you know, start checkpointing.
## [46:00]
And then we can, you know, use wherever we want to see it, whatever thread id you want
to see it.
And that is how we do.
So, there's no syntax that is hard here.
And then there's this invoke, you know, sorry, interrupt.
So, let's see that.
Interrupt approve tool call.
Yes.
So, yeah.
I have to find a function since I have to, you know, auto approve this.
So, this basically approve it, assuming that I'm a human.
So, I've written that, you know, decision.
If this is this.
If no, yes.
Yeah.
This is basically approved.
If you get a yes, then continue.
If you get a no, yes.
Tool cancel by human.
And then it understated.
This is basically what's checking if there was any, you know, if human accepted yes or
## [46:30]
no.
And we can see, you know, we give an agent.
We'll give this approve tool.
And then we'll see, you know, if the tool, for the tool to get executed, we'll again use
a tool node.
Because, you know, whenever you want to run a tool, it gets executed in the tool node.
That's why a tool node has added.
Then it connects everything.
For this approved thing, there will be a conditional edge.
Because, you know, if I said yes, then this.
If I said no, then these two things can happen.
When we compile, we'll use this check pointer to see, you know, what happened.
That is basically what's happening here.
Final, the current weather.
This is again configurable.
Then they'll check our time points.
There's zero check points.
I'm just, you know, going through and seeing if there's anything hard just left.
## [47:00]
The main thing was, you know, one thing was, how do we check, or how do we, you know,
write conditions like this.
So we'll check the last message in our state.
And based on that, we'll decide, you know, what happened.
Yeah.
One other thing is subgraph and multi-agent.
So right now, we're just assuming a node to be just a function.
But what's fun about LangGraph is that your node can also be another agent.
Because that agent is also a function, right?
And then you can, you know, have supervisor.
You can have, you know, a big supervisor agent.
And in that, you can have a worker, you know, whatever, engineer, researcher.
These different nodes can be that.
And they inside, inside of each of them could be another agent, which has their own nodes and edges defined.
## [47:30]
So that is also a case for this.
Like we have this supervisor who have these weather agent and math agent.
So look, a supervisor calling these math agent and weather agent.
And whenever that work is done, it ends.
That is basically, you can define any node in LangGraph as, you know, an agent.
So you can, very configurable.
Yeah.
Execution, fault tolerance.
We have discussed checkpointing.
We have discussed X functional API.
Yeah.
And structured output, basically.
Yeah.
There's nothing else I think there.
Here.
Let me check on the other page.
There's nothing here.
But yeah.
Do you understand that?
## [48:00]
Right?
Yeah.
Okay.
Okay.
Okay.
Okay.
How easy do you think LangGraph syntax is?
Right?
Very, very, you know, whatever English we are talking in, that's basically what this syntax is.
Is that easy?
Syntax and the understanding.
Now do you get it?
What LangGraph is?
And how it is different than, you know, a simple value agent.
Cool.
95.
Great.
I'll quickly check if there's anything with this.
## [48:30]
Yeah.
We can steam response.
Yeah.
There's nothing here.
LangGraph does these a few things for yourself.
So you can deploy along the need and the studio.
If you want to, you know, visualize every node, what it looks like.
LangGraph provides your studio on their website, which you can use.
There's an agent server, which handles your checkpointing and storing.
So we know on top things which LangGraph provides.
Uh, what else?
So you can use structured output, LangGraph, LangGraph, DeepAgent.
I'll tell you, you know, please go and explore DeepAgent yourself.
If stuff happens, if I find a lot of messages there, I'll be happy to explain that as well.
But yeah.
Very obvious.
When, what do you want for free?
What do we want for free?
Durable state, posing, resuming, inspecting, rewind.
Right.
Okay.
You know, basically Git.
We basically got a git with, you know, a very nice little whiteboard.
That is what LangGraph provides us.
But we definitely not want to use it for one short prompting or if there's a linear change,
## [49:00]
right?
Linear change.
Basically, yeah.
It's your choice, right?
If you want, if there's a linear flow in your agent, why use something nonlinear or
only?
Or if there's a linear flow in your agent, why use something nonlinear?
Or if there's a linear flow in your agent?
Or if there's a linear flow in your agent, why use something nonlinear?
Or if there's a linear flow in your agent?
Or if there's a linear flow in your agent?
Or if there's a linear flow in your agent?
Or if there's a linear flow in your agent?
Or if there's a linear flow in your agent?
Or if there's a linear flow in your agent?
Or if there's a linear flow in your agent?
Or if there's a linear flow in your agent?
Or if there's a linear flow in your agent?
Or if there's a linear flow in your agent?
Or if there's a linear flow in your agent?
Or if there's a linear flow in your agent?
Or if there's a linear flow in your agent?
Or if there's a linear flow in your agent?
Or if there's a linear flow in your agent?
Or if there's a linear flow in your agent?
Or if there's a linear framework or write it yourself?
If you need, you know, conditional stuff to happen?
That is when you decide it.
## [49:30]
Yeah.
So visible the graph is the program.
I think that is what I have for today.
Langchain for linear flow, yeah.
Please share.
Okay.
Sorry, sorry, sorry.
Please share Collab.no.do.
Yeah.
Just a second.
You guys get the link.
Can you please tell me that?
Anybody got the link?
Yes, yes, yes, yes, yes.
The link to Collab.no.do will be there on 100 side as well, yes.
## [50:00]
Can you please explain again annotation?
What do you mean by annotation?
I don't think I know it at the top of mind.
What's annotation?
Oh, okay.
I mean, yeah, I get that.
But there's really, I don't think there should be, you know,
that's not where the, where people get stuck at.
It was like, it is very much opinionated, I would say.
Right.
## [50:30]
I think everyone would agree to the fact that it is very opinionated to,
you know, define how, how you want to annotate stuff.
I don't think I have a way of doing that.
I, for me, it's just ad hoc.
So I don't know if that explains that.
But yeah, okay.
Yeah.
What is next to be covered?
I'll share some links that I want you guys to, you know, start building.
And learning.
Yeah.
## [51:00]
I'll show up on SWE and the deep agents thing.
Have you gotten all the links?
These links will also be shared on what?
Yeah.
On this code as well.
So I'll really look from there as well.
But with the chat, before that, I think everyone, I try to explain in a very different way.
So I tried to explain first, then go into the slides and see, you know, all the stuff that is there.
It's already an escalator to understand, you know, how it happened.
Ideally, what the whiteboard is, we are clicking, us clicking a photo of the whiteboard and all that stuff.
But yeah.
## [51:30]
Just one more thing.
Any questions you want to ask me, please feel free to in the chat.
Cool, cool, cool, cool, cool.
Looks good.
Looks good.
Okay.
Now, yeah.
Any questions you want to ask?
Is Langraf free for all production?
Yeah, yeah.
But yeah, not the services you got to pay for them.
Like if you use the agent store or, you know, the visualization layer or whatever.
I mean, like what?
Two weeks?
## [52:00]
Two weeks?
I'll be mostly full.
One more month here before.
Yeah.
I decided, yeah.
I recently joined a survey based company.
Heather shipping heavily on agent on Langraf for the clients.
Great.
Well, that, you know, these things, they will basically help you a lot.
You know, tell you that.
Even, you might know all of this, if you are already working at a company, which is Langraf.
But yeah.
It's really used in production.
I would, that's what I'm saying.
And if you know, go out and tell someone that, you know, oh, I know what happens when you call
this.
I don't know how it works internally.
That is what, you know, impresses them.
Not just saying that I know how to.
How does it compare to anything?
And it is, and it is not an agent framework.
## [52:30]
It's a website, you know, it's a no code, no code tool.
So it's based off of some agent framework.
Might be Langraf.
What is all recommended to be covered in the next class?
The links are shared.
You have to go, first of all, understand, you know, what Langraf is.
If you want to go to the docs of it, then look at, you know, OpenSWE and see, you
know, how they build, how Langtain build the OpenSWE.
Very good project.
And then how differently would you build it?
And then try building that first.
And then looking at, you know, what deep agents, which is the new thing by Langtain, what they
are, how they differ from Langtain and Langraf.
Basically, these are some few steps we are going to move forward.
## [53:00]
Is there, if you have any good resume template, can you share?
No, I really do not.
I've been taking a lot of interviews recently.
But yeah, the thing, yeah, no interviews, you know, looks good.
And then when you talk to the person and, you know, stuff changes completely.
So a lot of that stuff happens.
So, you know, don't focus on optimizing the wrong thing.
But if you know the stuff, you know, resume is the least thing, you know, least, the least
priority you should be, you know, giving to us too.
Any other question, guys?
Yeah, it was, you know, a short class.
I think this got covered up early.
## [53:30]
Cool.
Okay.
I see no questions, but yeah, cool.
I hope you were able to understand these things.
I hope, you know, you do the whatever I ask you.
I'll share the collabs.
I'll share the slides.
Slides are not needed as that.
But yeah, I'll share the collabs.
I'll share the slides.
I already shared the link.
I'll share them on Discord again.
But yeah, it was nice.
Yeah.
Sorry for, you know, missing the last few last classes.
I was busy traveling, you know, didn't really have time to, or was it a place to start this
class?
But yeah, I'll see you guys in the next class.
What will be the plan of upcoming weeks for the project?
You know, the project I'm mostly going to record locally, which basically that would
be a recording.
But yeah, for any different things I get planned, any Q&A or, you know, any stuff, any, you know,
## [54:00]
any, you know, I'm not able to understand these things.
I'm not able to understand these things.
I hope, you know, I'm not able to understand these things.
I hope, you know, you do the whatever I ask you.
I'll share the collabs.
I'll share the slides.
You know, any Q&A or, you know, any stuff, any major thing you want to discuss.
I'll definitely, you know, be there type class.
I was traveling to SF.
I'm currently in SF for a few weeks, been two weeks.
But yeah, I'll be mostly a month or something like that.
Then I'll be back.
Yeah.
Then I'll be back.
Yeah.
What is your experience there?
## [54:30]
Oh, it's very clean, very, you know, fun to live in.
People are very nice.
All the stuff that happens, you know, whatever you see on Twitter happens here.
You know, it's very much accessible on random states.
You can, you know, meet anyone randomly.
That's the fun part.
But yeah, a lot of everyone's building something.
Every second person is a founder here.
So, you know, a lot of that energy, a lot of building energy.
So a fun place to be at.
I really don't like the food here.
I miss the food back.
But yeah.
Cool.
Okay.
I'll see you guys in the next class.
Hope this.
Hope you know, you'll able to understand something new about Lang Graph.
## [55:00]
If you didn't, if you didn't know already of it.
But yeah.
Currently staying at an Airbnb.
Okay.
See you guys next week.
When you say here, where are you?
I mean, SF.
I already said that a few times.
USF.
Okay.
Cool.
I'll see you guys.
Have a good night.
It's a good morning to me.
See you guys.
Bye bye.
You'll get that on Discord.
Bye bye.
See you.
Have a good night.
Bye bye.
See you.
Have a good night.
