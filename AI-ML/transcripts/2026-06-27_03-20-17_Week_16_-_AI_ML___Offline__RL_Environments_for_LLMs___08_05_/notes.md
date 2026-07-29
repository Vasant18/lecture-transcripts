# Week 16 - AI&ML | Offline: RL Environments for LLMs | 08/05/2026

## [00:00]
So yeah, this is a recorded session.
In this, basically, we're going to cover environments.
We have already discussed, right, how environments are used.
We're going to make it much clearer what is even an environment.
Why is there, you know, sudden hype about environments?
So many YC companies or so many startups taking bets on different kinds of environment, you
know, be it coding environments, be it multi-turn tool environments, and, you know, a lot of
stuff been happening in the industry.
So we're going to discuss, you know, what layer below this, like what are even environments?
How can you create an environment?
What are some open source things you can, you know, take inspiration from and, you know,
push your work out if you, you know, go on that path and learn something from very first
## [00:30]
principles, you will see why environments are certainly making so much sense now, why companies
are spending millions to, you know, make different kinds of environments while post-training, their
model performs good in different aspects.
This is what we're going to cover today, right?
What is an environment?
Why are environment even existing?
How some companies, you know, betting on it, pushing it so ahead, and then how can we
intuitively think about an environment?
Very easy to build from scratch.
You will see that, you know, in a few lines of code, you can easily make an environment
with using no libraries, but then we'll see, you know, how these libraries, the libraries
that exist, how they help us and, you know, why at large scale, you need to depend on some
## [01:00]
kind of orchestration or abstraction, which is your library or, you know, you can write
your own library if some, if you know, if you are, if you want to, nothing else.
But yeah, they just give you an abstraction layer.
They handle the different edge cases, which you might forget and which are very bad for
any RL environment.
If it has any edge case, the model will find it and exploit it to the very bad, resulting
in wasting a lot of money while model not improving at anything.
So that's what the gist of today's class would be.
And with that, we'll start, I'll share my screen and let's see.
Cool.
So we're going to discuss RL environments for large language models.
## [01:30]
And while RL has been, you know, out for a while, for years before LLMs and environments
have been a thing for, you know, a lot of time.
If you study RL, you'll, you know, you'll meet or, you know, you'll study something with
is known as gym or gymnasium, which is basically environments for, you know, non, non-LLM
stuff.
So playing different Atari games, chess, go and all those things.
They also had environments, environments are the places where the models get trained, environments
are the places where the models get evaluated.
And that's why they are, you know, all of a sudden so important in this LLM industry as
well.
Started with a clear open source example of DeepSeek R1, used with GRPO, RLVR verifiable
## [02:00]
rewards.
So that, you know, model cannot hack around and can easily verify the results.
Either it is doing good, either it is doing bad, either it is solving a lot of good math
questions or it is not solving math questions.
With the goal of improving the score more and more and more.
But yeah, this is how we'll transition into LLM RL and we'll see why this industry is
going forward.
So many hype, so many jobs.
If you just start open source, you know, open source contributions, start building a lot
of different environments, not just basic ones, but something which people want.
And, you know, something which you really care about some environment you might just, you
know, you can think of something like I work on, I work in this, this, this, and this
## [02:30]
is how I evaluate my stuff.
What if I write my own environment, which can evaluate this for everyone?
And then everyone can, everyone can use this.
And if a model sucks at this, and if I make an environment out of it, some LLM company might
use it in the next training, and hopefully the model will get better the next time.
This is basically the general goal that training a lot of environments will basically take
the models to a new level of capabilities.
But yeah, we'll start and we'll see.
But we have done a lot of things, all of them had something in common.
So we have finally reached to what is the core, I would say, of everything, which is
environments.
So environments, again, why are they so popular?
One reason is they can be used for multiple things.
They can be used for training your, post-training your LLM.
## [03:00]
They can be used for evaluations.
They can be used for generating centric data.
They can be used, you know, if you make a hardness, you can evaluate your hardness as
well, experiment on your hardness as well.
So building an environment gives you so many different use cases that if you build a good
environment once, you'll be able to use it in so many different ways, so many different
times, and people will just appreciate a good environment.
Before anything, before we jump into LLM stuff, a quick refresher of what reinforcement learning
is.
In reinforcement learning, very simple.
We have looked over this, very intuitively understandable, right?
What is reinforcement learning?
## [03:30]
It basically has four main things.
One is an agent.
One is an environment.
Between this agent and environment, we have interactions.
So our agent does some action on based of which, in our environment, it gets some reward and,
you know, some observation.
Based on that reward, it does the next action.
And this loop is basically what reinforcement learning is.
So our agent performs some action in an environment.
Based on that action, it gets some reward and, you know, moves to our next state.
From that next state, it takes another action for which it gets another reward, another,
you know, next step.
And so on and so on.
Until and unless we want to stop it or until it, you know, fulfills its purpose.
Been there for a lot of time, right?
## [04:00]
Sartan Bartow has a famous book in reinforcement learning if you want to read.
That's the book, go-to book if anyone suggests if you want to get into reinforcement learning.
They have, Sartan has been, you know, a major role of, has been playing a major role in reinforcement learning.
And yeah.
So, yeah, that is a very quick gist of what reinforcement learning is.
Very simple, right?
Environment and agent.
Agent interacts in the environment.
Based on it, it gets some reward.
It performs some action.
Now we'll see.
Now we'll try to map this to an LLM, which we already have.
But, you know, just to continue this class.
So, in reinforcement learning, we have four or five main things.
## [04:30]
One is our state.
The state which the agent is currently in.
One is the action.
Action is what the agent is.
You know, what, how is the agent going to act in the next step?
Or what is the agent going to act next?
That is what our action is.
Environment is where our agent is performing these actions.
It's getting our rewards, you know, everything.
And then there's reward, which is basically a metric of did the agent do good?
Did the agent do bad?
If good, how good?
If bad, how bad?
And then there's the policy.
Policy is the brain of an agent.
Why, what?
You know, all the actions it takes.
Policy is the one making the agent take an action.
Agent's brain is policy.
## [05:00]
If we map these things to LLMs, the mapping is very intuitive, right?
The state, what is the state?
State is basically, let's say you are in a chat GPT window, right?
Let me see.
Let me open a chat GPT window.
Just a second.
Cool.
Let's go here.
Yeah.
So, if I start any conversation.
So, the conversation has been, you know, for some steps.
## [05:30]
Like, I asked, I asked three questions.
It asked me three questions, right?
It has been there for some time.
And we have a conversation history, right?
So, this is what my state is.
I'm in a state with this environment.
Let's say my environment is this chat GPT window.
What is the state I'm in?
State is basically how many conversations have I had in this window?
How many conversations have I had in this environment?
How many steps have I taken in this environment?
And this is what a state is.
Getting back.
What is the action?
Action is basically, I ask it something.
Basically, I give it a new state.
## [06:00]
Okay.
And whatever response it generates is its action.
So, it gives me a thumbs up.
That's what the environment chose to react.
And that is basically the next token or whatever the full response.
What is the environment?
We have already discussed.
Environment is basically whatever is sending me back the next observation and giving me a reward.
So, in here, what is my environment?
Environment is this chat GPT window, right?
Because it gave me my next observation, which is the thumbs up.
And if this, let's assume it also gives me a reward if I'm doing some tasks.
And that is what an environment is.
What is the reward?
Reward is basically, you know, a metric of did I perform good, did I perform bad on the evaluation or only anything that we are evaluating this model on.
## [06:30]
And what is this policy?
Policy, as we just talked about, is the agent's brain.
What is the brain of an LLM?
But what is the brain in this case?
In the case of chat GPT?
It is the LLM which is powering it, right?
So, it is chat GPT only.
Or you can say it is chat GPT 5.5, which is the whole agent's brain.
And this is basically how we can easily map classical RL to LLM RL.
Now comes, you know, the main part of what creates an environment.
Environment basically consists of three things.
First of all, we need a data set, which our environment can take in.
This can be anything, right?
This data set can be anything you want to train or you want to make your environment on.
## [07:00]
If you want to make an environment of, let's say, teaching and model, teaching or evaluating a model on how to draw.
And there's a drawing data set you have created.
That's, you know, create, draw a circle, draw a square, draw a human, draw a dog, draw a cat.
This is basically what your data set will be.
And this is, this is basically what the environment's input will be.
The second thing is roll out.
Cool.
Let's go to Xcelero.
So what do we have?
We have data set.
Data set is the first thing.
You know, this is basically the input.
Then we have the rollout.
Let's create a rollout.
## [07:30]
So data set rollout rubric.
Rubric is basically, you know, the function that will define how many rewards you get for this particular rollout.
So these things basically makes up an environment.
Cool.
Data set rollout rubric.
Data set is basically what you are going to input in that environment.
Rubric is basically what is going to, you know, give you a score on a check.
You know, is the response correct?
Is the response wrong?
And it's basically responsible for assigning you the rewards.
That is what a rubric is.
And rollout is the whole loop of, you know, it performing an action.
Then the environment in the next state from that, you know, the rubric will then give us the reward and then we go on to the next step.
## [08:00]
And this is basically the whole loop and which is the rollout.
A very good thinking of this is, think of it like a school exam.
Basically environment can be mapped.
Environment can be mapped to a school exam.
How is that in exam?
You get a list of questions, right?
That you have to solve.
That is basically what your data.
So you get an input data set, which are the list of questions you have to solve.
## [08:30]
Then comes the rollout.
Rollout are the answers.
The answers to the question.
These can be a rollout.
And the score you get a score is basically, or you can say, you know, a better definition would be how the teacher grades your exam.
Why, why, but basically this will be a rubric and how can a teacher grade our exam if it is a, if it is an MCQ.
Then, you know, you have to match the correct option.
## [09:00]
If it's a single word answer or just report the answer, then you've got to match the exact answer.
But let's say it's a subjective mathematics paper.
You have to write down all the steps you took to reach the final answer.
Then you have some partial marking.
And, you know, that is a different way a teacher grades your exam.
So a rubric is basically how a teacher grades your exam.
It can be different for different things.
You know, for stuff that it had to match directly, it is basically, you know, it has to exactly match the correct answer.
So, you know, in question, so you can say in MCQ, we have to exact match the correct option or in one word answer, you have to exact match the correct answer.
But in a subjective exam, we really do not care about exact match, but more about the steps we took to reach the correct or the whatever answer we reached finally.
## [09:30]
So this is how you can basically sum up an environment and this is how you can connect, you know, what a data set is, what a rollout is and what a rubric is.
This should basically make it much more clear, much more intuitive of how you want to understand environment.
Environment, very simple thing.
This is basically what your agent would interact with and based on it, it will get the next date and a reward will be calculated from this.
This three things, you can say this is the element of environment trinity.
Yeah.
Cool.
So, you know, we just talked about what a data set is.
A data set usually has a right answer.
## [10:00]
So your exam has the right answer, which you are not aware of.
If you match it, you get score.
If you do not match it, you do not get score.
So what are some real world data set or what are some real world data set on which LLM, RL environments have been made?
You know, GSM 8K, Tau Benz, Sui Benz, Browser Comp, from grade school math, to PhD level math, to GitHub issues, to web research tasks, to computer use applications in every domain.
There's, you know, so many demand of RL environments that the industry is going crazy for, you know, that's why I think almost 60% of the startups in the last quarter were around RL environment in Silicon Valley.
Cool.
We have discussed what a rollout is.
A rollout is basically how the model interact with the data set.
## [10:30]
So it's basically how the student will interact with the questions that has been given on the test.
If they are single one, so you write a single answer.
If they're multiple, multi-turn, so, you know, you write different, you have a feedback loop.
The teacher says, you know, you are wrong.
Can you write it correct?
That is a feedback loop.
This is basically how, so let's do not connect to the school exam.
It won't fit right in there.
But you can think of it easily, right?
A rollout is basically how the model will react, how the model will interact with the data set.
It can be single turn.
It can be multi-turned.
It can be tool used or it can be sandboxed, right?
Single turn is basically, it will get a single prompt.
So let's see, single turn, as the name suggests, it only has a single turn.
## [11:00]
So what happens, it gets a prompt and for that prompt, it gives us an answer.
This is basically what a single turn environment would be.
Gets a prompt, prompt or a question, and it only has a single answer, which it can reply.
So basically a single turn answer.
In case this multi-turn, what is this as the name suggests, it's not single turn, right?
You get a prompt, prompt, you use it to answer something.
Let's say you answered something.
## [11:30]
Based on this answer, you'll get a feedback.
If it is wrong, if it is wrong, you'll get a feedback.
If it is right, it is right.
So feedback.
And then you'll get a corrected answer.
Or you can, you know, again, do our own answer.
And then again, you'll get a feedback.
Depends on how many turns you allow.
So this is what a multi-turn environment would look like.
We have, you know, other environment to use in which the model is allowed to use, you know,
different tools, be it web search or calculator, et cetera, et cetera.
## [12:00]
You know, it can use different tools and you know, what not.
And then the sandbox, which basically means, you know, sandbox.
What does it mean?
It basically means it will have an access to an isolated machine.
Sorry, just a second.
So isolated machine.
So basically this model will get an access to an isolated machine where it can run code without any fear of the device.
## [12:30]
That is why an isolated machine is given.
So, you know, it can run any type of code, be it malicious, be it no valuable, but since it is an isolated machine, it doesn't affect anything.
And that's why most of these applications are done in certain sandbox.
That's the main reason for using sandbox.
And sandbox always a very good for what a great thing sandbox are.
Good thing to study about in a free time.
Yeah, this is, you know, different types of rollout of how models interact with the dataset.
Cool.
Now is the rubric.
Rubric is basically how are we going to score, how are we going to score the answer to the model is given.
It can be, again, of three types.
We have already discussed it, I guess.
## [13:00]
One is verifiable, which means either it is exact match.
So either it fails or either it pass.
There's no third option.
There's a very binary signal.
Either it fails, either it pass.
Then there's an LMS judge, which basically means there's no binary output.
It can be anything.
So it can be 0.1, 0.13, 0.57, 0.58.
So it basically, you can think of it as like a confidence score on whatever task the model has completed.
These are basically done in things which are subjective.
So imagine you wrote an essay.
There's no verifiable way you can give an essay a score that either it is good or either it is bad.
Writing an essay, writing a story, writing a poem is a very subjective task.
## [13:30]
So to judge that, you need, you cannot have something which gives you a binary signal.
And there exists LMS judge, which basically reads and it has some rules written in your system prompt.
Based on that, it gives you a score between 0 and 1.
And basically it has what it is.
And then there's a hybrid that for some users, for some users, and then weight them up.
So you can use both of these or, you know, anything different if you have thought of.
With rubric comes a very great responsibility, which everyone should, you know, care about or should be very, what?
Consider it from the very start of creating something, which is reward hacking.
## [14:00]
What is reward hacking?
Reward hacking is one of the main problems.
Let's see.
Reward hacking.
As the name suggests, the model learns to manipulate the dataset while outputting some characters.
So imagine, imagine the task is, let's say, the task is, is to judge a essay, right?
This is a task the environment has given to a model.
The model figures and start every response.
## [14:30]
Based on the style of writing, dot, dot, dot, dot, dot.
So imagine a model has given a task that you have to judge an essay.
Since it is a very subjective thing, you know, let's even rule that out.
The model, you know, goes on to that task and tries to figure it out.
It will try a different thing, try a different thing.
But since for the subjective task, we do not have a verifiable report, right?
It has either zero, either one.
It cannot be a case right for judging an essay.
## [15:00]
So let's say we are using LLMS judge.
LLMS judge has, you know, some rules that are written.
And let's say one of the rules is if the model follows a certain style of writing, give it plus three points.
The model is, you know, at start, it does not know to start outputting different stuff, different stuff.
But it figures out that, you know, whenever I'm writing based on the, whenever I'm starting the response with these words, I get a plus three point.
I get a plus three point.
It does not care about whatever I've written, you know, after these.
But whenever I'm writing these things at the start, I'm getting plus three points.
So the model starts to manipulate.
That, you know, if this starting scheme gives me plus three points, why do I not do it every time?
## [15:30]
And this is what a clear case of reward hacking looks like.
Let's move so it fits.
And this is basically what a working example, or you can say, how reward hacking looks in real time.
So what happens is that, you know, you are getting tons of rewards on your data set.
But at the end, when you check, is the capability of the model improved in writing essays, this is the ultimate goal, right?
## [16:00]
Because we made an environment to judge how the model is writing an essay.
And if it is writing wrong, based on the reward, it should get better.
So at the end, obviously you check, obviously you evaluate that, you know, let's see how the model is generating essays now.
The performance stays the same.
You figure, but the performance stays the same, right?
How is that?
Why, right?
## [16:30]
Should be a question.
Why?
Because you saw the rewards being increased.
So it is getting more and more and more rewards.
Every time it is getting reward, reward, reward, more rewards, more rewards.
But at the end, the performance stays the same.
The reason is reward hacking.
The model only learned that starting the sentence with some sequence or using some definitive words in my response will obviously give me a plus two, plus three, plus, you know, whatever points in my final reward.
So why do not exploit them?
When, you know, since my goal is to maximize the reward, that is what the goal of RL is, right?
The goal of RL is to maximize the reward and if following these particular techniques, like using some initiating, initiating scheme, using some definitive words in the answer, why do I not use them again and again, again, again, in every response since it's obviously going to give me rewards and that is what I care about.
## [17:00]
So that is what the model does.
It finds a hack, which is basically not the right way to solve the problem, but is actually fulfilling its goal, which is to give it rewards.
And that is why the performance stays the same.
But the model gives still, you know, shows that rewards are getting accumulated.
## [17:30]
And that is what reward hacking is.
So you train a model to judge thousand steps later, everything starts with great question.
That's another example.
Since it starts with great question, the model thinks, you know, it is probably going in the right direction.
Let me give it a reward so it, you know, understands that starting with this is a good way.
But models just hallucinate very badly.
Or not hallucinate, hack very badly.
There have been cases where, you know, they have hacked so beautifully that even the people who designed the environments were amazed that, you know, a model can hack like that and it's crazy.
So we have to take a lot of preventive measures to make sure that, you know, LM is not able to go out and do such wild stuff.
So a lot of things goes on in order to create an environment to make sure it cannot be hacked or reward hacked.
## [18:00]
Cool.
So now we understand why environments can be used for evaluations, why environments can be used for training, why environments can be used for synthetic data, how synthetic data.
Imagine at some point you have an environment and for certain configs, it gives you a very good set of, you know, question, answer, question, answer, basically data sets.
It picks up questions on the data set and answers them based on whatever model you're using, whatever rubric you're using, whatever rollout you're using.
So you get high quality reward, high quality data set of question answer, QA, QA or whatever type of data set you have.
And it basically creates synthetic data for you.
Hardness is basically, imagine you want to evaluate how cloud code is doing.
## [18:30]
What is the way?
A very good way to evaluate how any hardness is doing is terminal edge.
Let's see what it is.
Terminal Bench is benchmarked for AI agents in terminal environments.
So you might have seen, you know, code, explode code, open code by all these are terminal coding, all these are coding agents available both in their apps and in a terminal.
So what is the way, how can I check what is the best performing agent on terminal task?
Basically, what are these tasks?
Let's see what are these tasks.
So let's pick terminal bench 2.1.
## [19:00]
Okay.
This is not active.
So yeah, I know the, it has different questions with, you know, categories listed software, engineering, games, and the difficulty medium, hard, et cetera, easy.
So let's see what is this.
It has given us basically an instruction for the agent that you are a COBOL program.
This is where the file is located at.
You have to do this, this, this, this, this, and you know, your script must do this, this, this, and this is basically what a terminal bench question looks like.
So an environment, if a coding agent sold this, get some score and based on this whole, they have a leaderboard of what, you know, what is the best agent out there.
Currently it's codex CLI.
## [19:30]
You can select different things to see, but yeah, codex is currently what's, you know, looking good.
Then we have four scored, tong agents, agents, agents, or, you know, there's ongoing debate that these are not that good.
So people consider Droid as one of the very good harnesses and codex is also, you know, being very popular since dp5.5 has released, but yeah, that's what's been happening.
And this is basically an example of how you evaluate.
So terminal bench is used in post training as well.
These big companies buys data, buys environments from terminal bench to train their models on them.
And then they have made some private, you know, evaluation set on which they evaluate, public and private, both on which they evaluate the agents to show what the capability of it looks like.
## [20:00]
So this is how it can be used for harnesses, evaluating harnesses or evaluating a model, doing RL training and entity synthetic data set.
Now, if you just remember, I said that, you know, since the task we are, you know, since let's go back in this, the task is to judge an essay.
I said that in this, we do not have any verifiable reward, right?
We can not just say it is, we can, we can not just say that either it was good or it was bad.
Then there's no binary signal in such subjective tasks.
And that is why you, you know, that is why it is said that if, that if your task is verifiable, then it is unhackable.
## [20:30]
Because if there's a binary signal, if there's something which exactly predicts, you know, if there's an exact answer or exact situation, which you want at the end, then either it is true, either it is wrong.
That's the only two options your agent has.
But if it's the other case, if it does not have any, you can say a verified reward or an exact match it needs at the end, then your agent has a lot more space to explore, a lot more space to output an answer.
And the sample space suddenly becomes a lot bigger.
And we care about not just the final answer, how it is formulated, what does it contain, what is the language, is it readable, is it good, how do you define good, then define your good, how will you judge it, what are the steps to judge.
## [21:00]
All these left, all these leaves us in a place where we can, you know, miss out something that the agent can use to basically exploit our whole environment.
And that is why it is, you know, clearly said that if your environment is verifiable, it means it is unhackable.
Why?
One example I've just given, another is that if you think about it, verifiability is just a step function.
What is a step function?
Step function is, it increases, you know, it moves to the next step if it is correct or it is not.
## [21:30]
So by anything, but an LLS judge can be, you know, exploitable.
Why?
Because it is not, it can move up a bit, a bit more, a bit more, or, you know, it would move somehow and some not, but there's no definitive movement.
And that's why it has a gradient or you can say it is exploitable since the reward function can manipulate or, you know, has so many capabilities it wants.
It can try a lot of stuff with the answer.
And there's an LLS judge as a verifier, which makes it, you know, very hackable.
And we have to prevent for such use cases.
## [22:00]
Cool.
So here comes the question of why are these environments so popular now?
We have talked on that in the start as well.
But the main thing is that, you know, all these labs, all these models that are being made, they all are going through a stage, which is known as post-training.
Post-training is basically enhancing your model's performance as much as you can before releasing it out publicly.
Environments gives you a way to basically boost your performance so good, so much in certain domains, be it coding, be it math, be it science, and, you know, more and more and more and more stuff.
More the environment, more the better environments are there, more the agents, more the models will get better.
And that is why all these labs, all these startups are so, you know, so what I would say?
## [22:30]
Uh, yeah, that is why they are all racing towards building these environments, building these, basically, what do you say?
Different environments for different use cases, computer use, tool use, and, you know, browser use for every different use case a model can do now, there's an environment.
I haven't seen anything for voice or voice agents might be a thing to explore.
I haven't, I don't even, I haven't, I just, that just came in my mind, but there's so many things you can do.
So many startups, you can look out and basically start performing your experiments that, you know, they have done this.
What if I convert into a multi-turn environment?
## [23:00]
What if I convert into a tool and you would do a lot of stuff, you push it out, you know, interact with these companies, people, learn from them, show them, you know, this is what you're doing.
And that is one way to get hired.
But yeah, why all of a sudden, because all the companies want to boost their model and how can they boost their model is basically, you know, there's a very given, what manual, that if you have very good environments, if you train your model on those environments and it will perform good.
One example is Intellect 3, which is from Prime Intellect, this was trained on full open source, you can say a stack, they have a library named Verifier, which handles all these abstraction of an environment.
They have an environment hub, which contains a lot of different environment and they have their own RL framework, which is Prime RL.
## [23:30]
If we see what environment hub is, it is basically an open source hub for environments.
You can say kind of like a GitHub for environments, people or, you know, even Prime Intellect themselves and all the collaborators put out their environments they have made over here.
So you can see there's, you know, multiple environments there, if you make good one, you can also publish your environment here.
Cool.
Now we see our library, which, you know, started, I would say, very popular now, started by Will Brown, an engineer or researcher at Prime Intellect.
## [24:00]
Amazing library, amazing interaction, very cheap library.
Currently it has 4K stars on GitHub, but yeah, it basically gives you these things pre-made.
So like single 10 environment, multi 10 environment, tool environment, code environment, different rubrics and parsers.
So it gives you these things beforehand, so you can, you know, just plug them in and basically in three or four lines make your environments, depends on the complexity of environments, depends on something they might not have there, which you might need.
So, you know, you add it from your site and all that stuff, but this gives you a good baseline to start from, handles a lot of different edge cases, handles, you know, a lot of things which are needed at large scale trainings, handles all that stuff and gives you a very clean abstraction of it.
Then we have an open, again, an open source effort by Meta and Huggingface.
## [24:30]
This is more like a gymnasium style, which is basically, you know, classic RL type.
They have given a step reset and close type function, if you have heard of them in gymnasium, but this basically performs every task in a docker environment and basically use different type of, they do not have their own, what, RL framework.
So you use different like DRL, which is from Huggingface, QIRL, VRL, if you've heard of, but yeah.
This is basically more for higher infra, so if you have, you know, yeah, this works at scale, Prime Intellect as well.
So different sources, different things exist.
The environment sub is a public registry, you can push your environment, there, download environments from there, use environments from there to train your model, evaluate your model, evaluate your model, evaluate your agent, evaluate it, hardness.
## [25:00]
And whatever you want to do.
And that is why it is, you know, open source driven.
If you do good, your models get there.
If you do very good, someone uses your environment, some big live user environment, you get somewhere, you meet new people and you get hired.
That's just one way.
So yeah, one good thing about environment is they're portable.
So once you make a good environment or any kind of environment, environment are not dependent on the RL framework.
So you can use your same RL environment in Prime RL or in TRL or in TRL or in Tinker.
The environment is very portable and that is what makes environment so good.
And that is why it also makes so good and also a good open source effort if people want to do.
## [25:30]
Because, you know, if we make a bunch of good environments, since environments can be used by any RL infra or RL framework, it's very good.
They're portable, you'll use whatever you want.
But a different of different, these RL environments serve different purpose with Prime RL, betting one more, async, reinforcement learning, distributed training, and then the general RL and fine tuning.
We have Hugging Face TRL and et cetera, et cetera, et cetera, et cetera.
Cool.
So that is what, not even in high level, that is exactly what an environment is, how you basically think of it, understand it intuitively.
You want, why are they used, why are they not, different use cases of them.
## [26:00]
And why are they even there for first print?
Why are they even there for, you know, why do they, why do they even exist?
What, what is next?
We'll see, you know, now, since we know what an environment is, what are different parts of it?
We'll see how hard or how easy it is to create one from scratch, basically using no libraries.
And then basically seeing how libraries like verifiers help us and what is even multi-turn.
And then we'll compare when, we'll see how these environments can be used to compare different models.
So we'll see what model performs good on, you know, baseline or anything.
We'll see that, we'll go to Colab to do that.
Oh, cool.
Now we're going to go and understand basically how, you can understand basically how to, from first, from scratch, what an environment and everything, whatever, inputting the data, doing it all out, evaluating what are the rubrics all looks like.
## [26:30]
Then how do we even use verifiers?
And then we'll compare some models and then some, you know, discussion at the end of what to do next, how to build and learn more environments.
To start with, well, let's move to our Colab.
So nothing else here.
We are going to use an OpenRouter API key, you can use any of the free models available from there.
So that would be good for you.
And dataset and OpenAI basically to initialize the client and datasets to basically import the dataset.
So this is nothing.
## [27:00]
We have imported everything, assigned the OpenRouter key, and then, you know, just set that if the model is working.
So ask the model to say Pong and it's set Pong.
Now, we already know, since you've discussed what an RL environment looks like.
It has a dataset, it has a rollout, and it has a rubric.
So let's start with the first problem or the first thing, our dataset.
Here I've created, what you can say, an example dataset.
The real dataset are much bigger, contains, you know, thousands of different examples.
But, but just to give you an idea of how stuff starts, let's see, we have created a coding environment.
First of all, every task is assigned a problem idea of basically what it is, the problem to solve it, the function name to use for it.
## [27:30]
And a list of text, a list of tests to basically see if the model wrote a code, if it verifies, or if it passes all this test, then yes, else not.
We have right, you know, one for add, one for checking is the number, even one for reversing a string, one for FizzBuzz, you know, common CS problems, one for counting bubbles.
And this is basically what four or five problems in a dataset looks like, each with four different tests.
Now, this is basically what our dataset looks like.
Second, we have tried to create a sandbox.
Sandbox is what?
Where you execute your code safely.
## [28:00]
Since there's an encoding environment, right?
So our model is going to generate code.
We do not want to run code on our machine, so it can be harmful.
So we run them in sandbox for now.
This is not actually a sandbox we're using.
We're just going to run it inside sub-processes.
This basically means we're going to just use a wrapper function in Python, which basically runs this code.
So this whole blob is just for running the code inside.
You can see the process on the Python code, capture the output and with some time out.
This is basically to check if our sandbox is working or not.
And you can clearly see that, you know, our sandbox is correctly working.
It is running the code and passing us the correct output, or if it's failing, what the failure was in text, or the output was wrong and everything.
## [28:30]
So we have our dataset, we have created kind of mimic sandbox sandboxes, you know, much more complicated than this.
If you want to have a learn, go for it.
But yeah, then let's see, what is the second thing?
We have a rollout.
What is a rollout?
Rollout is basically we have to ask the model to solve the problems that exist in the dataset.
We have already generated a dataset.
Now we have to just write a function, which can pick or not even pick, which can basically given the problem text, it can write a code for it.
So we have just a very simple system prompt, which is you are a Python coding agent.
When asked to write a function, respond with only the function definition, no explanation, no markdown, no nothing else, just the code.
## [29:00]
And then basically, however, we, this is basically simply, we want 300 maximum tokens, and then we get the response back.
Now we have defined a rubric.
What is this rubric?
Scores generated against the problem test, return per result.
So for every test we have for every problem in a dataset, we'll run the code, the model generated, we'll test it against those tests.
If it passes, then good.
If it does not, then yeah, whatever that is.
And then finally, we have an evaluate function.
What is this evaluate function?
This evaluate function is doing the full rollout and score loop.
So it takes a problem, uses the rollout function to basically generate the code for that code using the model.
And the code that is generated then is using the rubric, judging it and giving it a score.
## [29:30]
So evaluate function is using everything we have created above the dataset, the rollout, the rubric, everything.
It runs them in a full loop for the whole dataset.
And this is basically the three main function.
And then finally, run the environment.
So we run evaluate for the given problems and we choose our model.
You can clearly see all of nothing of them passed.
So we have zero percent passing rate.
Very, very weird, right?
Very simple question that we've asked these models, even any model would have been able to solve this.
So let's dig in a bit deeper to see basically what happens.
Let's look at one of the transcripts.
The problem was add, this is the code generated def add a comma b new line return a plus b.
## [30:00]
The code is correct.
Can you see what is wrong?
I mean, you clearly can see if we see it in the details for the first test, which was, which was add one comma two.
The expected result was three, but the model had a syntax error.
It counted these backpicks and Python in the code as well.
And that is one of the reasons why we need parsers in our verifier, parser in our environment.
We need to parse the thing correctly, basically make sure that we're only bringing the correct thing to evaluate.
Since every one of them had a syntax error, we understand, you know, that since we have not omitted out these backpicks in Python, our model cannot, since we have no functions ripping them out,
## [30:30]
they are being directly used to run the code.
And since that is an invalid syntax, our code is not running.
So we clearly can see these things, which makes, you know, the syntax error.
So how can we solve this?
First of all, we expect the code that the model has generated and then remove out anything like, you know, backpicks with Python or, you know, if it has a different pattern than that.
And then finally use a robust metric to run that on.
If we use a robust metric, we can clearly see that, you know, now the parser is one for one for this.
It is correctly outputting true.
For this, it is correctly outputting true.
And there's no, no more error.
And this is basically why we need parsers.
## [31:00]
Parsers are very important in environment, real environments need parser components that pull structured information out of unstructured model output.
Since the model's output was unstructured, it had, you know, Python and backpicks in there, and it was not very structured.
It was not very structured, it was not runnable code.
That's why we need different parsers.
The library that we're going to use, which is verifiers, handles this for us.
It, you know, removes out the XML tags, removes out the thinking tab, if you're using a thinking model.
And you can write different parsers, different parsers you want.
It allows you to write custom parsers as well.
But this is the first lesson, you guys, if you do not, you have to, you will learn this the hard way or you can just remember this.
## [31:30]
So this is basically what we have just done was using no library, we created an environment.
We created a data set.
We did it roll out, which basically means ask the model to generate code for the given question.
And use the rubric.
What was the rubric?
That it passes the test or not.
And that is what an environment is.
In about 50, 60 lines of code, you have a working principle, you know, not one principle, you have a working example of an environment.
This is basically what environment is even, even the biggest environment, the most complex environment is just this at the very, you can say fundamental stage.
And, you know, these, this is the only thing you got to understand or learn.
## [32:00]
Now, let's see what happens with the help of verifiers library.
We get a lot of things from the verifier library, like different parser classes, different rubric classes, different environment classes, different harnesses.
And we get a hub integration.
So we can either download different stuff from their environments hub, or we can even push our environment when completed to their hub.
And it also gives a training capability, which if you want, we can use the prime RL library or the RL infra to do our RL training of our model using GRPU.
But let's see, first of all, we install the verifier.
We check its version.
First thing is to basically convert the problems we have.
The data set we created, we first of all convert it down to our hugging face data set.
## [32:30]
Because verifiers expect our hugging face data set.
So first of all, we convert it down.
The question is our prompt.
The answer is our function name.
And in info, we pass all the tests and everything.
Since this is how our verifiers want it.
And this is basically what our data set looks like.
We have three features in our data set, question, answer and info.
And we have total number of five examples.
So you can say five examples in our data set.
This is what it looks like.
This is the question.
This is the answer, which is the add function.
And the info is basically what the tests are.
Cool.
Now let's see.
We have the next step.
We have the data set.
Now we define the rubric.
What is the rubric?
First of all, it has to pass the tests.
That is the first rubric.
## [33:00]
The second rubric we have added is that it has to be passable.
So it does not, you know, have to deal with those ticks and all.
If that, then we give it more score.
Now, since we are using two rubrics, that means we are, you know, using a hybrid type of rubric.
Since we are using hybrid rubric, you can see that, you know, we have a rubric.
Verifiers.rubric.
Then we define the functions that are our rubrics.
So one is code passes test and the other is code is passable.
These two functions are rubrics.
We tell Verifiers that, you know, these are our rubrics, use them.
And then we give them a weight, which is we give five to code passes and one to code passable.
Why?
Because ultimate goal is to make sure that the code passes.
That is the first priority.
The second priority is, you know, that, you know, okay, cool.
## [33:30]
It should be passable actually, but code passing is the main thing.
And that's why we give it five points while only one to code passing.
And that is basically, we created a rubric with two reward functions.
Now we do the system round that you are a Python coding assistant, write a function that solves, respond only.
This is our rollout.
And then finally we create the whole environment.
We are creating a single 10 environment because we want the answer in just a single turn.
Give it the data set.
We give it the rollout.
Rollout basically the system prompt that you are this, you have to do this.
And this is what you are not allowed to do.
This is what you are allowed to do.
And then finally the rubric, but one, two, three, four lines.
And you have an environment.
You have created an environment and let's see, you can evaluate it very easily.
## [34:00]
Right.
Initialize configs and everything.
Use the open router key.
And then finally, end.evaluate.
You pass in the config, you pass in the model, the number of examples, how many examples
to use per rollout, and then how many output tokens you want.
And this is how you use the verifiers library to do the same thing we did in row code.
This gives you so much more, you know, way to expand and use stuff at even scale.
So this is proven.
Why not even use this?
It gives you very clean abstractions.
Very easy to understand, right?
How do you create an environment?
By passing the data set, a rollout rubric.
No fancy things.
To the point, you know, this is what a clean library looks like.
So yeah, this is basically what in 30 lines, we have a working principle.
## [34:30]
From 70 to 80 lines of row code, using a library, we can just do that in 30 lines instead.
So the same environment we created using row code.
We have now using prime verifiers library as well.
There's no difference in them.
This is just gives you, this library just gives you a bit of affection, makes your code cleaner
and everything.
And you know, as you scale, you need much more readability, much more cleanability in your code.
And that's why it's preferred.
Then there's next stuff is basically, how do you do multi-turn?
Multi-turn basically means you ask it a question, model writes the code, imagine the syntax failed.
That failure again, goes back to the model with the code it wrote.
## [35:00]
And based on that, it fixes the code.
And then again, this feedback happens until unless you want to stop it.
So we define a multi-turn rollout with the problem, the model and how many max turns are allowed.
And then there's an iterative loop.
We store the turns that, you know, what happened at turn one, what happened at turn two, what happened in turn three.
For every turn, we do a response.
We extract the code and we run the code and everything.
And this is basically what a multi-turn environment looks like.
So for any problem, if we see, so, you know, I chose this problem to count vowels.
You can see it did it in just single turn.
And it never went to another turn.
So it completed that in one turn.
So we really didn't see any multi-turn examples as well.
## [35:30]
If you run this problem, you'll see, you know, you can run this or create your own harder problem.
You will see, you know, failed at first one.
Then it's your, what was the failure?
What was the code I wrote?
And based on that, it fixes the code and we run again.
Then it might pass a turn two or turn three.
How do we write that in verifiers?
Very easy.
Again, the same thing, very simple thing.
You have to define a function of how the response would look like.
How should it take in the data set?
What else you want?
And yeah, very simple abstractions if you just read it out.
And then finally, how do you check if it is completed or not?
Either it has burned out all of its turns or it has completed anything.
It has need to be completed.
That is when you know that the environment should stop now.
So you have to define the is completed as well when using the multi-turn environment.
## [36:00]
Now comes the main thing.
We have used environments to basically judge our model, how they are doing.
So what this helps us is to basically evaluate different kinds of model.
Since we have these five problems, we can evaluate different models on how they perform
on these different models.
So let's say I want to evaluate Google, Gemini 2.0, OpenAI 4.0 and Quen 2.5.
I can just simply use this environment, evaluate problem and model ID.
For every model ID in these, I can compare each one by one by solving every of those questions.
When I do that, this is what I see.
Gemini was able to solve 100% of them.
OpenAI GPT 4.0, Mini was able to solve 60% of them.
## [36:30]
Why? Multiple reasons, different types of parsing.
Since we solve the parsing for Google Gemini, since we know that it used backticks and Python
before routing the code, OpenAI uses some kind of different format to answer MyD.
So it might need more parsing.
Quen needs much, much more parsing, you know, being an open model, small model.
It needs much more parsing, much more, you know, edge cases to handle.
And that is why these final links look like this.
And this is basically in very minimal lines of code.
You define an environment, you define the data set.
When you build an environment, let's say if you build an environment for GSM 8K, you have the data set already.
You do not create that, right? So you have only two things to do.
## [37:00]
To create a rollout and the rubrics.
These two things you do, you take in the data set and you have an environment.
You build environments for new research papers and things that people need.
You get hired or you get known.
For how do you even start it?
You start with, you know, very basic examples of environments that I'll share in a while.
But post that, you know, start posting them out on Twitter.
Start interacting with people and, you know, doing work in the RL industry or environment industry.
That, you know, this is this I'm doing.
Do you suggest me to build a new environment or, you know, try building an environment.
They might give you one.
If they do not try saying, you know, what they do not have and what others have, you know,
## [37:30]
what's something you can offer and build it out and push it out in the public.
Someone someday will definitely notice you.
So it's just a matter of time.
Cool, yeah.
So this is what the final rankings look like.
And then, you know, there's a whole lot of references you can read, which I'll share.
Cool, coming back, we have some lessons we have learned.
We have learned, you know, why we have to parse things.
It's called that very, made it very obvious that, you know, if you do not parse,
it might have, it might go into things like syntax failure and, you know, different models
have different way of parsing.
And you know how, what this library gives you.
We have, you know, seen this in real time, but it gives you doing asynchronous.
So whatever the code we wrote from scratch did not handle the async or did not have any retries,
## [38:00]
but Verifiers handles that for us, gives us different parser classes, gives us a way to share to the hub,
and it gives us a way to connect to their prime RL and directly train the model.
And that is why it's such a good library.
Now, you know, if you go on to train this, what the algorithm that is going to be used is
GRPO, which we know is very simple.
You run a rollout, you run and roll out for the same prompts from them.
You get an average and use that average to basically update your policy, which is your LL.
For multi-turn, multi-turn is basically multi-turn tool use and computer use browser use
## [38:30]
are where, you know, the real things are happening.
These are the things that are used for real RL training.
While single turns are used mostly for evaluations.
So that is just a single note.
If you want to make something very benchmark heavy, you focus on making a single turn environment.
If you want it to be used for training as well as what benchmarking, you create both versions
of it.
One single turn, one multi-turn.
So now we know what an environment is, how it can be used for training, evaluating, generating
data, and even in the hardness, you know, what are some of its problems like parsing,
reward hacking.
And we also know why verifiable rewards are unhackable and why the multi RL is used in training
while the single turn is used for mostly benchmarking and evaluating.
## [39:00]
What is next?
You might be wondering what the next class would be of.
The next class is, you know, there's, if you have seen this, you know, different coding
agents available.
Some model perform good on some agents, some model perform good on some agents.
Why is that?
We'll see, you know, same model, different hardness have different results.
We'll see what goes behind, what a hardness changes and how all these things are handled.
How does a hardness evaluation different from a model evaluation?
We'll see what it changes, what it does not.
These are some of the things you can read if you are more interested.
But yeah, at least everything down even here and in the call app as well.
Some open questions to discuss or, you know, not even discuss to think yourself after the
## [39:30]
class that, you know, what domain you should build an environment about.
I'll give you some examples right now after this, but you should think about yourself.
You know, some, it might be personal, something you have been facing, you know,
which others might not have, but if you share it out, people will know.
How do you handle non-verifiable rewards, right?
How do you handle the reward hacking?
So you read about it, you know, how people handle reward hacking.
And that is how you learn and how, what changes if your rubric runs in tens
or hundreds of seconds rather than milliseconds, what changes then?
What other things to handle then?
And you know, when should you do, and let me judge or just tool-based things.
So you should be very clear about these things.
And once you do, you'll be able to create or think, think about building an environment
## [40:00]
from very clear state of mind and very good fundamentals.
Cool.
Coming back to, yeah, we've already seen these environments up.
This is basically where you can go, see different kinds of environments,
push your own and learn from these.
If you want, you can try to, you know, recreate one of these to basically learn
and see how good you are or how bad you are.
And based on that, improve if needed or not.
But yeah.
that was basically, yeah, the class.
But what should you build?
What environment should you build?
There are many different.
You can either start with a simple one, which is reverse text.
## [40:30]
Reverse text.
Unscramble.
You know, these are some easy ones, which as the name suggests,
you have to create an environment, which asks the model to reverse a certain kind of text.
Another one is you give it jumbled word and it has to, you know, figure out what the correct word is.
If you want a bit more technicality, you can, you know, do some kind of sorting environment.
You can find some of these examples on the hub as well.
So yeah, a good thing would be to try creating some of these.
Wordl is a good example.
Wordl will teach you a lot of things.
## [41:00]
Like how do you do multi-turn and all that stuff.
NYT connections is good.
Cool.
What else?
Cool.
So you can divide this into different tiers, right?
These are, I would say, tier one.
These are tier two.
What else?
And then there can be, you know, different kind of, what?
Terminal bench.
Something like terminal bench.
Or even recreating your own terminal bench with your own different kind of questions.
## [41:30]
Tau bench.
But, you know, see the different kinds of these papers of what they are.
Browse comp.
Browse comp is basically in a data set which takes the browser capability of a model.
But you can use it for your stuff as well.
If you want to learn.
After you learn, after you get good at this, that is when you start building your own stuff.
Like, you know, when to use this, when to use that.
Or, you know, try creating something new.
Some new research paper.
Imagine some new research paper just dropped.
What do you do?
You know that, you know, I can make a data set or they give us a data set which they worked on.
What if I just create a rollout and a rubric.
Clearly test them out.
Do handle everything.
## [42:00]
Since you've done these five or six different times.
You know what fails.
You know what are the failures.
What are the pain points.
You solve them first.
You put that out in public.
You get, you know, you get the reward for your hard work.
So, you can divide this into different years.
You know, what to start with.
What to do.
And why is it so important again.
We have discussed it quite a bit of time.
People seem to not understand it.
But you got to do some work to, you know, get some money in.
So, all these, you know, I've shown you the prime intellect bounty page.
So, they give you bounties if you build an environment.
That would be a good place to start after you do these things, right.
After you understand how an environment is built.
After you push some of your test environment.
## [42:30]
And see, you know, this is what I have done.
And why not and why else.
So, they have a bounty page.
You want, you can explore that.
One day it might click you that.
I can just make this.
And go and make that.
Get those $200, $500, $800,000 in.
And that's how you start.
So many different company.
I don't know.
So, I guess.
I don't know.
So, what else.
So many different companies.
I don't even remember the name.
What else.
So many.
Oh, I forgot.
I mean, my core is even building.
My core is also building our environments.
Who else is building?
## [43:00]
I forgot the names, man.
Right.
But I am, we already know, but you know, these are, you can say a bit bigger companies.
A lot of very new startups are even doing that.
If you go to directory.
Y Combinator.
See.
Yeah.
Let's search RL.
RL environments for software engineering.
RL environments for long-rise and agents.
RL environments for data and RL environments for knowledge work.
Reinforcement learning for AI agents.
Platform for RL environments.
Anywhere else.
Scale AI.
Sunsloth.
You know, these are a bit bigger companies.
But you can see.
You can see.
A lot of very new startups are even doing that.
If you go to directory.
## [43:30]
Y Combinator.
See.
Yeah.
Let's search RL.
RL environments for software engineering.
RL environments for long-rise and agents.
RL environments for data and RL environments for knowledge work.
These are a bit bigger companies.
But you can see.
Reasoning and electronic design automation.
Building operational source intelligence.
Computer agents.
Automatic debugger.
All of these are RL environments.
Sandboxes for AI agents.
Refresh is one that is building RL environments.
So training gyms for computer use.
Gyms are basically environments.
Environments for long-rise and tool use.
Look inside the model.
Oversight.
50 startups building these.
If you get good.
You definitely know where to go.
That is why it's so important now.
So important for training the model.
## [44:00]
So important for building the infrastructure.
So important for everything that you know revolves around.
And that is why environments are such a crucial thing.
We have covered most of stuff.
Some things to open questions I already have.
But some things you should discuss on your own.
Or you know learn or read about more.
Things to read about more.
What is ORM?
PRM?
How are they different?
Good thing to build and you know intuition about.
Basically PRM is process reward models.
And ORM is outcome reward model.
We just saw a lot of examples of outcome reward model.
Which basically means.
Based on the output.
We are giving it reward.
But what if we give it rewards on every step.
Which is basically process reward model.
Imagine solving a math equation.
## [44:30]
And for every step.
It does be good a reward.
Right now we are giving it at the output.
You know it has a lot of different.
A lot of research going on.
That how do we evaluate that.
DeepSeq also had a very good paper on that.
But yeah.
I'll leave that to you.
So you have some interest left.
reward model imagine solving a math equation and for every step it does be good right now we're
giving it at the output you know it has a lot of different a lot of research going on that how do
we evaluate that deep seek also had a very good paper on that but yeah i'll leave that to you so
you have some interest left and then there's something known as elicit versus create debate
that is something you should look on your own very interesting stuff what else
## [45:00]
some extras could be since rl environments depends on sandboxes so much might work learning
if you are interested in systems one thing other than that also in good if get into synthetic data
generation and we already discussed the stem scaling and then yeah once you do these you train if you
## [45:30]
want your own reward model not only one model you train your whatever model open source model you
choose based on the environment you have created and then after training that model you can see that
you know your model capability definitely increases on that particular environment you created yeah i
think we have covered most of the stuff we have covered from rl refreshing to what how would you
how would we connect it to how would you connect your rl to a little rl different environment you
know what an environment consists of basically three main things data set rollout rubric most of the
times we just have to create rubric and rollout we know what data set is what rollout is what
## [46:00]
rubric is the school exam analogy is something you want to remember but you can you know intuitively
now know what an environment is you know why it will fulfill its purpose so creating an environment
serves you for a very long time in different stages right from evaluating from training from data
generation to evaluating your harness and seeing how your harness is doing it helps you at different stages
we then discuss why you know difference between verifiable and non-verifiable rewards what that causes
what is reward hacking why does that even happen what and what reward hackings look like
then you know why all of these is happening so suddenly and that's why so many startups eat these
are just vice startup i showed you imagine the startups other than vice you just have to start
## [46:30]
them out and you know do the right stuff to get there and then we'll discuss what verifiers library
offers us and some different ways the training can fail or you know your rewards can fail and how
you mitigate that and what we're going to do next and some open questions and some environments to
start with some questions to think about and some extra direction if you want to go into with that i think
yeah quick class small class very actionable class i would say you have so much to do after this so i
mean yeah this would be it i'll see you in the next class on saturday where we'll be discussing more
on harnesses harness engineering harness evaluation model evaluation how are the different but yeah until
## [47:00]
after then bye bye we'll see you
