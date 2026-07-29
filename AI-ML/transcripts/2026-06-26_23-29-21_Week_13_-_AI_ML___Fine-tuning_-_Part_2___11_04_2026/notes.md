# Week 13 - AI&ML | Fine-tuning - Part 2 | 11/04/2026

## [00:00]
Thank you.
## [00:30]
Hello, hello.
Can you guys hear me?
Am I audible?
Cool, cool, cool.
We'll start in a minute.
Let's wait for some more to join.
Any questions before that, before we start?
Happy to answer any questions.
Let me know.
I have great full-stack experience.
## [01:00]
Should I do Core AI or Applied AI?
Applied AI would be the most, you know, easy to learn path for you.
It would directly help you to, you know, apply your full-stack skills along with the Applied
AI skills.
So I think, yeah, first go for Applied AI.
If you want to develop interest and, you know, want to understand how deeper things work,
then you can enter Core AI.
But the first thing you should do is, yeah, definitely Applied AI.
Couldn't attend previous class, any prereqs.
Prereqs are basically, you know, yeah, last class, what is fine tuning, different types
for fine tuning, last class, we did continual pre, continual retrain, fine tuning, right?
CPT.
## [01:30]
Today, we are going to do SFT, which is supervised fine tuning.
And we're going to understand what type of, how do we make these language models, which
are, you know, just next token predictor into something like chat, CPT, cloud, which answers
to our question.
Right now, if you look into, I would say, yeah, just make a full-fledged agent orchestration,
I would say, that's the most basic things to start with.
And I can share some project ideas, but yeah, the best way to, you know, find project ideas
## [02:00]
is either look for some hackathons project, which, you know, won some recent competition,
or you can look at, you know, LangChain or LangFuse, not LangFuse, LangChain and LangGraph.
These also do a lot of, you know, projects like, yeah, if you go on the GitHub, you'll
find a lot of different, you know, projects they've made using LangGraph or LangChain.
You can try building that using your own, you know, whatever you have learned, and that
would be more helpful.
What about OpenClaw?
OpenClaw is, you know, fun thing to build.
I would say OpenClaw would be, yeah, something like OpenClaw, but for your very personal things.
## [02:30]
So like not, it doesn't have to, you know, work with every plugin, everything available.
It should work with your WhatsApp or Telegram, and should, you know, capture your old
data from whatever data source you want.
So that's also a good project idea.
I'm building a second brain system based on Kapathi tweet.
Can you suggest how should I manage this old artifact?
I think in that graph are the data cells, data structure that makes the most sense.
So you can look into graph rags.
If not, you can build, you know, different chaining, or you can even make different markdown.
## [03:00]
Very simplest thing is, you know, different markdown, one top line markdown, which tells you
different things that, okay, in this A.MD, I store my, all the instructions and everything.
In B.MD, I store my personal information in C.MD and stuff like that.
That's the easiest way to start.
And most people are doing like that.
How to fine-tune text-to-text transformer?
Yeah, we are doing fine tuning.
So we'll learn that.
Okay.
We have a base model, you know, and we know transformer is the next token predictor.
So it knows to just, you know, give it a sequence and it will start predicting the next token.
What we want it to do is actually answer our questions.
## [03:30]
In the last class, we saw that it was not, you know, answering our question, but just keep kept on continuing and never stopped until it's, until it reached the max limit tokens, you know, and hit that limit.
Now we want to make sure that, okay, we want it to stop when it has given the answer because for every yes, no answer.
We don't want to wait for that long.
Right.
So we'll see how that is done.
Can you suggest some free SDK like GPT is paid in use Google SDK?
Yeah.
You can use Google SDK.
That's free for, you know, your student plan.
Other than that, we can use some free models for, from open router.
Other than that, yeah, some small models to 3 billion for 8 billion parameters, you can run on your laptops.
If, if a Mac, yeah, you can run.
If you have a GPU, then you can run.
## [04:00]
Yeah.
Will we see Indian based element near future?
If not, why, where do we lack?
I think, yeah, we have some companies working on that.
I guess the biggest hit we have right now is Servum.
They got some three, 4,000, access to three, 4,000 GPUs.
They have made some progress in Indian languages, voice models.
So that's the highest up right now, but if not, I mean, yeah, where do we lack?
I think, yeah, most researchers do not.
I mean, yeah, some researchers are even working in India, but yeah, the, what do we say that, the resources are not enough.
## [04:30]
You know, every, if you want a researcher to be able to, you know, make something good, you need a lot of experimentation.
And for those experimentation, you need compute, which is the limit, right?
So the researchers here are given very less compute.
They just work on very toy models and, you know, can't scale their ideas to see if it works or not.
While other, other countries have, you know, much more amount of GPU.
They can, each team, you know, inside, even in a company, each team can focus on very different aspects of, you know, does this work?
Does this work?
And they can, you know, scale it to some level to, you know, make sure that, okay.
And we train our model with this.
It will definitely improve it.
## [05:00]
Hmm.
Oh, that hackathon is related to Solana.
I don't, you can do a lot of AI stuff over there, but I don't have any context about Web3.
So better to ask him about this question.
Cool.
Cool.
Cool.
We'll start.
Let me share my screen.
Start recording, share screen.
Okay.
Stop.
Turn off the chat for now.
No one.
Cool.
## [05:30]
So today, yeah.
The topic is we are continuing the fine tuning series.
We learned about CPT in the last class.
Today, we're going to learn about SFP, which is supervised fine tuning.
As the name suggests, it's somewhat similar to supervised, supervised learning and machine learning, right?
You give, you have a certain data set.
You want the model to mimic, or, you know, mimic some kind of rules of it.
And that's what SFP is, right?
We want our auto-completer.
What is that?
We learned that, you know, transformer or all these models at the very base are just a next token predictor.
Let's go to a shelly drop.
Let's start.
I'll move this down.
We'll see what these are in a bit.
So all models, all base models, right?
## [06:00]
I hope you're able to see this.
All base models, be it GPT, be it Cloud, be it Gemma, right?
All of them, when they're freshly trained, you know, just after pre-training.
Just after pre-training, they are just our next token predictor.
They have all the knowledge which they have gathered from, you know, different data sources which they have been trained on.
But they are just the next token predictor.
So you pass it a sequence of sentence.
## [06:30]
It starts to output whatever the next sentence is, right?
And then continue, continue, continue.
And it stops when it reaches the, you know, max output token that we have set in our configuration.
And when it hits, the generation stops.
But when we chat, you know, when we talk or when we send a message to chat, GPT, Cloud or any of the models on the website or wherever, does that happen?
Does the model, you know, write a lot of things and after a limited stops?
No, right.
In chat, GPT,
when we ask a question, it just answers it and then stop and wait for any new input from the user.
## [07:00]
That happens, right?
It does not go, you know, keep going on until it reaches the token limit or anything like that, right?
So that's what we're going to learn today.
So let's say that after pre-training, after pre-training, what we have is we have an autocompleter, right?
Autocompleter is just that whatever you pass it, it will just keep on continuing and generating your next token.
## [07:30]
What we want, we want our assistant, right?
That we ask it a question, it answers the question, you know, all the details related to it.
If it's just a yes, no question, it just answers yes or no and nothing more than that, right?
This is what we want.
Does a base model do this?
If I ask you, does a base model do this?
The obvious answer would be no, right?
Because why?
As we just saw, as we just know, right, from all the previous classes, whatever we learned,
that transformer at the very base is just a next token predictor.
So the base model of whenever a chat GPT model is trained first, you know, the pre-training completes,
## [08:00]
either for chat GPT, either for cloud, either for Google or any company, right?
They have a base model and that base model is just an autocompleter.
It does not know how to respond to your messages, right?
It does not know, it doesn't, it doesn't have any personality and anything like that.
It's just an autocompleter at this point.
A lot of steps are taken after, you know, pre-training, which involves CPT, SFT, then,
you know, RLHF, then RLVR.
These all happens and then at the final stage, you get a model which you see on these websites.
So we are at, you know, second step of what happens after pre-training.
Today, the goal is to make this autocompleter an assistant, right?
## [08:30]
We have to go from autocompletes, which our base model is, right?
And we have to make it an assistant.
And the whole method of doing this is known as SFT, that is supervised fine-tuning.
Is that clear?
Are we good?
Great, 85%.
I'll continue, because people, you know, in recording, it might, and after a point, I'll
stop, look for a question, ask for a question, if anything, answer it, and then we'll move
forward.
But yeah, yeah, we've only talked about it.
We have a base model, which is just a next token predictor.
## [09:00]
We have continued pre-training, which teaches it a domain, like it can be coding, it can be
mathematics, it can be science, it can be physics, anything like that.
Now, in SFT, we teach it to follow our instructions that, okay, you have to behave like an assistant.
Whenever a user asks you a question, you just answer that question and stop, it doesn't
keep on going.
We'll see how we do that.
Then we'll have, you know, we'll teach it human preferences, then we'll teach it reasoning.
The reasoning that happens before the model answers and all the models that are available
today, we'll see how that happens and how that is, you know, put into a model, which
is just an extra competitor.
But yeah, for now, this is the problem.
When we ask this base model or, you know, any base model, a question, right?
## [09:30]
Let's say in the previous class, we were working on some financial data, right?
So according to that, if I ask any base model, a question, what is EBITDA, right?
It would answer the base model on the left.
You can see it will just generate the next token from all the pre-training it has done.
EBITDA is a major of companies operating performance.
EBITDA stands for earning before interest, tax, depreciation, amortization.
EBITDA is used by analysis to compare that dot, dot, dot, dot, dot, and go on until
it reaches the limit.
This is the, this is what a base model does.
It continues, doesn't know when to stop.
It does not know that, okay, I was asked the question and I just need to, you know, give a response.
What SFT does, it teaches it to answer the questions.
## [10:00]
It teaches it a format to answer.
It teaches, it teaches it to behave like an assistant.
So for a question, for a prompt, like what is EBITDA, our model after SFT would be very
much concise, would be very point to point.
And it will answer something like EBITDA stands for earning before interest, taxes,
depreciation, and amortization.
It measures companies operating profitability by excluding non-operating expenses.
Investors use it to compare companies across different tax and capital structures.
Very concise, stopped after it, you know, it thought that, okay, this is enough info
for this simple question.
If anything, the user will ask again.
So this is the problem with base model and this is what SFT solves.
It basically teaches it, you know, that you have to, you are given a question, you have
## [10:30]
to produce a response for that.
And when you are done producing or generating that response, stop, don't keep continuing,
act like an agent, right, act like an assistant and don't overdo things, don't behave like
just an auto-completer.
You are more than that, you are an assistant now.
That is what SFT will teach it.
So now what is SFT?
SFT stands for supervised fine-tuning.
So we train these models, right?
We fine-tune these models on a specific kind of data set, which is question answer pairs,
instruction response pairs, right?
We can write it down.
## [11:00]
Let's, we fine-tune on data set like instruction slash response pair, what else?
QA pair, user assistant pair, and you know, all these pairs, which, you know, teaches it
to, given a instruction, you have to respond it like that.
Given instruction, you have to produce a response.
Given a question, you have to generate an answer.
Given a user's query, you have to generate an assistance answer.
## [11:30]
So this is the type of data we train or, you know, fine-tune on.
In SFT, oh sorry, in CPT, what we did was that we can, we generally, you know, found our
domain data set that, okay, this is a very big domain data set.
It contains, you know, and just a lot of paragraphs of that domain, and we just input that
and continue our training.
But in SFT, we need a certain kind of data set, certain kind of data set, which is instruction
response pair, question answer pair, user assistant pairs.
Why?
Because we want the model to learn these technicalities, right?
We wanted to learn that given an instruction pair, you have to generate a response.
Given a question, you have to generate an answer, and nothing more than that.
So this is what it is.
## [12:00]
In CPT, there was raw text, like different number of paragraphs, and all of it was just
raw text.
In SFT, it's like, you know, instruction followed by a response, instruction followed
by a response, instruction followed by a response.
The second thing I mentioned here is where is the loss computed?
In CPT, the loss is computed over all tokens, because it's just like training.
In SFT, we only, you know, calculate compute loss on the response token.
Why is that?
We'll see.
You know, it's very much like how a student-teacher relationship works.
Like, teacher, you know, asks in a paper or whenever teacher asks a question, and you
read the question, and then, you know, write answer for it.
The teacher grades you on the answer you wrote, not on the instruction, right?
## [12:30]
So you need instruction for, you know, building the context.
But while computing loss, we only focus on, you know, responses.
The teacher only focuses on what you answered for that particular question.
Not that if, you know, rewrote that instruction, or, you know, also learn to write instruction.
We'll see how that happens.
But for now, what is SFT?
SFT supervised fine-tuning.
It is just fine-tuning.
It is just continuing the training of the model on a certain kind of data set that are instruction-response pair,
caution-answering pair, user-assistant pairs.
Why?
Because we want the model to learn this structure that, you know, whenever an instruction is given,
you have to produce a response for that.
Whenever a question is given, you have to produce an answer for that.
## [13:00]
And that is why this whole kind of data set makes sense.
The training loop is the same.
This forward pass, we compute loss, this backward pass, and then we update the gradients.
Cool.
Before, yeah, let's just do this slide too.
Why does SFT work with so few examples?
That is the very first question.
You know, people come to that, you know, we train the model on so much tokens in the pre-training stage.
But in SFT, we need so few tokens compared to pre-training.
Why is that?
The answer comes from a paper, a study, or, you know, just a general intuition.
That model learned most of its capabilities while pre-training, right?
## [13:30]
While pre-training, it learned a lot of stuff, you know, it saw a lot of stuff, it did use a lot of stuff.
In SFT, it's not learning anything new.
It's just learning a format to answer.
You know, in pre-training, it has gone over a lot of Reddit AMEs, a lot of quotient and answering type of situations, a lot of instruction and response.
It has done, it has gone through those in pre-training.
It just doesn't, the base model is just not aware that we want it to function in that way.
And that's why we need very few examples of this data set while doing SFT, because we are not teaching model anything, you know, we are not teaching it a complete new skill.
We are just forcing it, you know, always follow the skill, always follow this pattern, always follow the structure.
## [14:00]
The paper, there was a Lima paper in 2023, so they gave it a name of superficial alignment hypothesis, which is exactly this.
A model's knowledge, capabilities are learned, you know, are everything, whichever, whatever a model can do, everything is learned during pre-training.
The only difference is in SFT, we teach it to align, right?
We align it to our instruction, response, question, answer kind of things.
In pre-training, there's trillions of tokens that teaches, you know, very different types of knowledge, very different types of domains and everything.
In SFT, we have only thousands to millions of tokens just to teach it a pattern.
And that is why we need very few examples.
## [14:30]
Cool.
I think a good point to stop before we continue.
So I'll just open up chat to see how we are doing.
Or, you know, before even asking, opening chat, I'll just do a quick poll to see if we even need to wait or not.
Oh, the poll is not ending.
End poll.
I can't seem to end this poll.
Failed to end poll.
Zoom is...
Hmm.
Let me check just a second, guys.
## [15:00]
The poll is not ending.
Yeah, I'll just open chat.
The poll seems to be stuck.
Open chat.
Everyone, any questions up till here?
Yeah, for the loss calculation thing, we'll go over it again.
Don't worry about it now.
Is this the difference between the chat endpoint slash completion endpoint in OpenAI?
Also, while SFD is there forgetting?
This is not the difference between chat endpoint and completion endpoint.
That is not the difference.
So the second question, while SFD is there forgetting?
## [15:30]
There is no forgetting in SFD.
What a lot of different stuff can happen.
The model can, you know, over, overfit on these and forget different stuff.
In CPT, you know, when we taught it as such a domain, it might result that, you know, on the other domain, it might have, you know, lowered performance.
That can happen in CPT, in SFD, you know, if you continue after CPT and then you do SFD, that same pattern will follow, but, you know, the, let's say on financial data, it will get very better at answering questions.
You know, even the domain, domain knowledge will be much better.
The other knowledge, the other general knowledge can do take a hit while doing CPT followed by SFD.
So yeah, CFD, CPT and SFD fine-tuning depends on data.
## [16:00]
We sue to fine-tune or both have different style of training.
Yeah, because the data set is different, right?
In CPT, there's a slow text, same as like pre-training, right?
In SFD, there's a certain format that we want our data set to be.
And that's the difference.
If you, if you're talking about the algorithm, it's the same that, you know, you do forward pass, you get the loss, you do backward pass, and then you update it over.
What should you prefer, RAG or CPT?
I mean, easiest thing is to start with RAG.
No one goes to the hassle, even in current era, no one goes to the hassle of doing CPT.
All the base models are, you know, trained much better if needed in very specific domain.
You know, if you want a very small model, you want very low cost, you don't want very high, very low latency.
## [16:30]
In that case, you pick a very small base model.
You teach it all domain knowledge for your product, for your domain, you are working in.
So for those cases, yeah.
What's the basic difference?
The basic difference is CPT is just continued pre-training, right?
Let me just write it here.
I'll move this down.
In CPT, there's just raw text.
multiple paragraphs of financial data, A paragraph, A paragraph, B paragraph, C, right?
## [17:00]
In SFT, there's a format of data set.
Because in SFT, we are not teaching it any domain specific things, right?
In SFT, we are not any domain specific things.
What are we teaching in SFT?
In SFT, we are teaching that there's a pattern that you should follow to behave as an assistant.
That's what we are teaching that, okay, in CPT, in pre-training we have taught you enough, you know enough, right?
## [17:30]
You know, you have trained over enough data.
Now we want you to act like an assistant.
If you have seen the last class, when I asked it any question, right?
It started answering and then it kept going, it kept going until it reached the max token limit.
We don't want that, right?
Imagine in chat, GPT, you go that, okay, this is my question and I think this is the answer.
Is this correct or not?
Just give me yes or no.
Instead of just giving you a yes or no, the model say yes.
And then, you know, continue going on until it reaches its limit.
## [18:00]
That's not what you want, right?
We want better things.
We want it to stop after, you know, just figuring out yes or no.
We want it to follow our instruction if you are just asking it to output a single token and then stop, which is either yes or no.
So to make the assistant, this assistant kind of behavior, we want our base model to learn a certain way, right?
To learn how to answer to following, how do you even answer to instruction?
What do you answer?
How do you construct that answer, which is very concise and to the point?
How do you answer question?
When do you stop, right?
So all these things are what we teach in SFT.
## [18:30]
CPT is done to teach it domain knowledge.
SFT is done to teach it a pattern to behave like something.
Hope the difference is clear.
If SFT is in the part of pre-training, yeah, SFT is not a part of pre-training.
Pre-training happens after that, SFT happens.
Because after you have the base model, only then you can train it to, you know, behave something like an assistant.
How much data do we need?
Depends, right, on the model size you are taking.
Then a small amount of data is enough to teach SFT.
Can you explain the internal bugging of SFT?
Yeah, go, go, go, we'll see that.
We'll see the code and everything.
## [19:00]
Any other question?
Can you explain?
CPT, SFT, and then you are followed by human preferences, then reasoning, which is RLVR.
And then, you know, then you get a model which is on your chat GPT, on your plot endpoint.
You know, SFT, we do not teach it how to behave.
That is mostly done via system prompts, domain knowledge, or, you know, that RLVR stage, RLHF stage,
## [19:30]
to, you know, how to behave to a human, how to answer that, you know, human prefer.
Those all behaviour kind of things are learned during RLHF, RLVR kind of stuff.
In SFT, we are teaching it a pattern, we are making it, you know, follow a certain pattern,
which is how to answer question answers, how to answer instruction response, and all of those things.
SFT is not an improved version of CPT, right?
CPT is a different thing, SFT is a different thing.
CPT is continued pre-training.
So there's a pre-training, right?
And then you just continue pre-training.
Why?
Because there's some domain data, either financial data,
or either your personal data, right?
Which you want this base model to know.
The data which it has never seen in pre-training, let's say, right?
## [20:00]
You want that knowledge to go in the base model.
That's when you do continued pre-training.
SFT, on the other hand, teaches it to answer in a certain way,
how to answer, how not to answer.
Cool, cool, cool.
So yeah, all these different models you see, chat GPT Cloud,
go through pre-training, go through continued pre-training,
which teaches a domain, right?
Like coding, or, you know, many different domains.
Then SFT, which teaches it to, you know, on chat GPT,
this is how you behave.
Then RLHF, which teaches it behavior, RLVR,
for reasoning and all that stuff.
Cool, we'll continue.
## [20:30]
So we know what is SFT, we know what is CPT,
we know the difference between them.
We know why does SFT work with software example.
Cool, we'll continue.
So let's say the format we are taking is the Alpaca format.
This is a format which came through,
came from Stanford while they were doing some research.
This format consists of three things.
There's an instruction, there's a response,
there's an instruction, there's an input, there's an output.
If you see, the instruction is like,
you know, what is EBITDA?
Input is, you know, any extra information if you want to give.
And then the output is EBITDA stands for this, there's this.
## [21:00]
This data set, this is the data set, right?
This is the format of the data set.
This is turned into a training problem,
which looks like below is an instruction that describes the task.
Writer responds that appropriately complete the request.
Then there's an instruction starter,
which is what is EBITDA.
Then there's a response starter, right?
EBITDA stands for learning.
And then there's something named as EOS.
EOS is the thing which teaches the model when to stop.
EOS stands for end of sentence.
During the SFT stage, we teach the base model to output EOS token
whenever it's done answering.
Whenever we see this EOS token, you know, while inferencing,
we just stop the generation there.
That is how this, you know, stopping happens for base model.
## [21:30]
This is how the model learns to stop.
There's a special character, you can say,
a special token, which is EOS token,
which is at the end of a response.
At the end of every response in our data set of SFT,
we have an EOS token.
What this token teaches the model is that whenever you output this token,
you mean that you have answered the response and you want to stop.
And, you know, after SFT, when we, you know, after SFT is done,
when we ask the model a question, it, you know, answer, answer, answer,
and then it outputs an EOS token.
We see that it outputs an EOS token and stop the generation there.
And that is how this, you know, ending of a model's output work.
## [22:00]
We have a data set which consists of instruction input output.
This is Alpaca format.
We have many different formats, chat format,
QUEN format, right?
Different formats we'll see.
This is the most basic one, not the basic one.
This is, this is just one out of them, you know,
use most mostly in the industry.
I know you're famous, I would say.
And then the main thing to learn here is that after every response,
at the end of every response, there's an EOS token.
At the end of every response, there's an EOS token.
Whenever SOTA model learns, right, to output this EOS token,
## [22:30]
whenever it's done answering.
This EOS token behaves like a breakpoint that whenever we see this model, we stop degeneration.
So this is why this EOS token is very important.
If this EOS token is not done, the model will never stop.
## [23:00]
And this is the whole, you know, this is, you can say the main thing in SFT that is done,
that we teach it to output an EOS token, which is why the model learns to stop.
And this is why we can, you know, after an answer is complete, we can ask the model to stop.
The model learns that, okay, whenever I think I'm confident that I've answered the question,
and it is enough information, I'll output an EOS token.
Whenever we'll write, you know, in the code, we can clearly write while generating that,
whenever the model generate EOS, after that stop generating.
Cool.
You know, this is a different format, which is chat format used by all the chat models, right?
## [23:30]
ChatGPT, cloud on their, you know, websites.
This chat template, which consists of a system and a user.
There's a system role and there's a user role.
The system role is like, you know, at the start, there's a system role,
which is you are a financial analyst, blah, blah, blah, blah.
Then users ask a question, which is role user content, what is EBITDA?
Then assistant gets that question, assistant then starts answering.
Each model has its own, you know, special tokens.
So, you know, small lm has this kind of token.
Lama 3 have these kinds of tokens.
Quen have these kinds of tokens.
This is something which the developers of these models have picked, right?
That at the start, I will use this imstart, small lm picked that.
While Lama 3 picked that, okay, I'll start with start header id, which is user,
## [24:00]
and header id, and you know, so on.
Quen, imstart, user imn.
So, all these different kinds of, you know, companies building these models,
they build these special tokens to start or, you know, not start.
Do not mess with them.
We'll see in the code, we, you know, use tokenizer.applychat template.
We do not do this manually.
We, you know, just use this to make sure that we are not missing anything
and all the template is, you know, tokenized correctly.
Now comes the main, and you can see the key difference between CPT and SFT.
In CPT, you know, let's say we ask it a question of what is EBITDA?
## [24:30]
And then the response is EBITDA stands for blah, blah, blah, blah, blah, blah.
In CPT, you know, this is loss masking or, you know, a concept name is loss masking.
We'll see what it is.
In CPT, the loss is, you know, all the tokens it generates.
So, as soon as the model starts generating and, you know, generates every token one by one,
one by one, one by one.
For every token it generates, you know, a loss for that token is calculated, right?
Just like pre-training.
That does not happen in SFT.
And that is the main difference.
We'll see why and, you know, we'll be able to understand it.
So, if you look at it, the SFT loss, let's look at this.
There's a three, you know, this instruction starter, which we see, you know,
which is how the data is formatted, right?
## [25:00]
Which is hash hash has instruction, followed by the instruction, hash hash has response.
And then the response starts.
If you see, until the response starts, everything is mentioned as minus 100.
Minus 100 is a special thing in PyTorch.
Whenever the PyTorch sees minus 100, it skips that.
It does not calculate loss for that.
But if you see, after this, you know, if I take after this, when the response starts to generate,
you can see the loss starts to, it starts to calculate the loss.
But before the response generation, everything is, you know, skipped for loss computation.
Why is that?
## [25:30]
Let me clear this out.
Why is that?
Because if you think about it, we are not, we only want to teach the model how to respond.
We do not want to teach it how to instruct, right?
How to write instructions.
At this SFT stage, we want the model to learn how to answer or how to, you know, generate a response.
And that's why we're only computing the loss at the response that, okay, we are given an instruction.
We'll see what that instruction is.
But for that instruction, we'll never compute loss because why, right?
I want to only calculate loss for the thing that I'm, you know, going to be dragged on,
which is my response.
## [26:00]
Same a teacher student behavior.
You know, your teacher gives you a question paper containing, you know, five questions.
You know, these questions, let's say instructions that, you know, what is a beta?
What is that?
You know, blah, blah, blah.
Does your teacher grade you on the, you know, the, after reading the instruction,
you write another instruction and then the response, the teacher only grades you on response, right?
Same behavior is followed here.
We only grade, we only compute loss for this SFT,
only for the response it generates, nothing before that.
That's why all the thing before the response generation has skipped.
So, and in CPT, every token is, you know, computed loss because, you know,
## [26:30]
we are not teaching it an instruction there in CPT.
We are not teaching it to answer something.
We are just teaching it domain knowledge from raw text.
That's why there's no concept of this loss masking in CPT,
while there's a concept of loss masking in SFT,
which is why, you know, for all these, you know, famous formats, like Alpaca format,
chat format, QN format, they are all handled by, you know, different, you can say, unsloth,
or if you train by some different, you know, library, that too.
But why we are talking about this is that, you know, whenever, if you are training,
if you are writing, you know, raw code without using unsloth, and, you know,
you're using a very different format than chat format, Alpaca format,
## [27:00]
you're, you know, using completely different format.
You have to keep an account of this loss masking that you make sure that, you know,
you are only computing loss for the response you want,
not for the instructions or anything that you are giving in your format.
And why is that?
Because you want to grade the model, you want to assess the model,
you want to make the model better at generating the response,
not at generating the instruction.
If you compute the loss or instruction as well,
the model will also start to learn how to, you know,
generate instructions, instruction, instruction,
and then it will start by generating instructions followed by a response.
Whatever, whatever, what we want is that after instruction is given,
the model directly starts to output a response.
And why are these -100?
## [27:30]
Because this in PyTorch means that you want to ignore this computer,
you want to ignore this token in loss computation.
This is, this -100 has a special place,
which is, which, you know, signals PyTorch,
that we don't want to compute loss for this token.
And that is why these are, you know, all mentioned as -100.
And as soon as the loss starts, as soon as the response starts,
we start to calculate the loss.
We start to compute the loss.
Do you understand it?
The poll is still not working.
Something is bad with the poll.
I can't even launch a new poll.
## [28:00]
Fail to end poll, fine.
I'll just open chat to see if you understand or not.
Do you get the loss masking?
Understood. Great, great, great, great.
Cool, no questions.
So I'll turn off the chat and we'll continue.
This is the key difference.
Now you understand that, okay, why is CPT so different from SFT?
## [28:30]
Because in SFT, we only grade it on the thing we wanted to learn.
And that's why, whereas in CPT, we grade it, you know, same as pre-training.
For every token it generates, we calculate the loss.
And for that loss, we do black propagation and update the weights.
While SFT, we only do it for the response.
Cool.
Great.
Anyways, yeah, the poll is not working, we'll continue.
## [29:00]
So yeah, we'll see it in the code again as well.
But you know, let's see the loss marking implementation.
You know, this is the text.
Let's say instruction.
What is the revenue?
Followed by hashes as response.
Revenue is dash, dash, dash, dash.
And at the end, there's an US token.
First of all, we tokenize this whole test, this whole text.
So the tokenizer, you know, takes this whole text and generate input IDs for that.
Then we generate label, which is just, you know, we clone the input IDs.
Then what we do, this is the main part.
We find the hashes as response because wherever this ends, just, you know,
wherever this hashes as response ends, after that, the model starts to generate the response.
Right?
So we found, we find where this ends.
So find response start.
## [29:30]
You know, this function finds where the response starts.
And, you know, before that, before this response start, everything is marked as minus 100.
And for everything, which is marked minus 100,
PyTorch will skip that token and will not compute loss for it.
And for every other token, the loss is computed as well.
Unslots SFT trainer, you know, which the Unslots library, which you are using,
the SFT trainer, you know, for all the famous templates, it automatically does that.
But if you are, this is a good question for interview, you know, for fine tuning interviews,
which comes under, you know, which have been asked is that, you know, imagine you're building,
uh, imagine you're doing an SFT for something, for some new kind of template.
## [30:00]
What is the crucial thing?
What is the one most crucial thing you need to take care of, which is loss masking?
Cool.
Now comes the, another interesting thing, which is just, you can say an optimization,
which is packing with multiple SFT examples.
So without packing, you know, there's two diagram with packing, without packing.
We'll see what this is, but yeah, let's first try to understand the problem is that,
you know, this very, the instruction is small and then the response is small, right?
They're not too big.
So the problem with that is they can, they can imagine the whole token window,
or the whole sequence length you have allowed the model is 1024.
But that question, you know, instruction response pair only contains, only, you know,
## [30:30]
consists of 180 tokens.
So your 800, you know, some kind of tokens are getting wasted.
So they'll all get padded, as you can see, right?
Without packing sequence one, QAPR one, and all of them are padded because,
you know, it has to fill the rest of the context window.
And it can now just pass that same for sequence two.
To solve this, we do packing that, you know, in one sequence, we include multiple pairs,
followed by question answer pair one, EOS, question answer pair two, EOS, question answer
pair three, EOS.
Let's understand it much better.
We have a very good diagram for it, right?
So this, we have a sequence length, right?
For every, you know, sequence length of whatever we can pass in.
## [31:00]
This is what happens without packing.
Instruction, take some, instruction tokens, take some space, response token, take some space,
and EOS tokens take some space.
The whole padding, the whole left of the tokens in the sequence length are wasted.
Same for sequence two, same for sequence three, right?
We don't want that because GPU, our computation, whatever the computer is,
it's processing every sequence length, every token there.
And these padding tokens are not eating anything new or not, you know, anything helpful.
So we don't want to waste our compute on these padding tokens.
And that's why with packing, which makes it much more efficient, is that, you know,
in a single sequence, we include different batchs.
We make a batch of instruction pairs, right?
Instruction, response, question answer pair.
So like we can make three examples in one sequence so that, you know,
## [31:30]
GPU process lands and nothing is wasted in padding tokens.
This is what packing is.
Let's say, oh man, this seems to be stuck.
Just a second guys.
Yeah.
So this is what, without packing, why, why is without packing so much wasteful and what packing does?
Here comes an interesting question, which is, but you know, when we do packing,
I'll answer from pair two, can attend to pair one, right?
## [32:00]
Because they're in the same sequence and, you know, in attention that can happen, right?
Because as the, you know, token increase, right?
The masking we have done, the triangular masking, as the sequence get to next, next, next token,
the pair two question, the pair two answer, the pair two response can attend to pair one answer
or pair one question and it can learn wrong thing.
What do you think will happen?
Like, I can't do a poll, I'll just open chat.
What do you think?
Would this happen or would this not?
Do you understand this?
First of all, do you understand what I'm saying?
When we include, you know, different pairs in a single sequence, wouldn't the pair two
attend the pair one?
Because we have learned how attention work, right?
## [32:30]
Let me open chat.
EOS will separate them.
No.
EOS is not the answer.
Somewhat is the answer, but not exactly.
Padding is nothing, right?
Cool, cool.
I'll explain, but yeah, a good, I would say a decent answer.
I was not expecting this, even this.
So yeah, cool.
Yeah.
For the people who are saying what is padding, right?
So, you know, a sequence length for every input, there's a sequence length, right?
## [33:00]
You can input a limited amount of tokens in the model at once, right?
Imagine those are 1024.
But our question answer pair is not 1024 tokens long, let's say.
It's only 100 tokens long.
So those 980 something kind of tokens are getting wasted, right?
What do I mean by wasted?
Is that the model needs to send the full 1024 sequence length in, right?
But our question answer pair only contains, only consists of 100 tokens.
So all these left tokens, right, are just padded with pad tokens.
These are pad tokens, which are just to fill the space.
And that's why, so this is, that's just the padding.
Padding is just to fill up the space and the GPU will process these padding tokens,
## [33:30]
but we learn nothing because they are just to fill the space.
To save this, to be more efficient with computation.
In a single sequence, we, you know, use multiple pairs.
So pair one, us, pair two, us, pair three, us.
And that's what padding is.
And that's what packing is.
Now comes the question, but doesn't pair two attend to pair one?
No, the answer is right here.
The trainer uses attention masking, right?
There's a masking, which there's a masking that happens in attention, right?
Which we know that, you know, all the triangular space, even if I show you,
this is the masking, right?
Which is standard causal mask that, okay.
## [34:00]
For token one, it can only see token one.
For token two, it can see token one, two.
For token three, it can see token one, two, three.
So you can see, this is what will happen.
If we are just passing the sequence as it is.
So you can see that instruction response three can attend to response two,
can attend to response one, right?
We want to stop that.
How that is done?
EOS.
EOS helps us.
EOS is not the answer, but EOS creates a boundary.
And whenever we see EOS, we start a new masking.
Whenever we see EOS, we start a new masking.
To understand it more visually, this is what it looks like.
This is instruction one, response one, EOS.
## [34:30]
As soon as we hit EOS, we know that first instruction pair has ended.
So this is a strict boundary.
And that is how we start this.
Rather than starting from the very start, we start from here.
And this is how we create, you know, we make sure that any of these pair
never interact with each other.
And that is how we save them.
So this is block diagonal mask.
Every example only sees its own token and nothing else.
You can see example one can attend, example two can attend, example three can attend.
Well, this is blocked.
Rows which, you know, you understand what this diagram means, right?
Cool.
So the answer is EOS acts as a boundary.
And we all, we already understand what padding is,
## [35:00]
which is just filling up the empty space.
And why is packing done to be more efficient with the GPUs we are using?
And the biggest question here was, you know, whenever we passing it as a single sequence,
it will attend to everything, right?
The pair two can attend to pair one.
We don't want that to happen here.
The US will save us.
It will act as a boundary and we'll start another masking.
Cool.
The US token.
It is what it is basically teaching the model stop after the end of every response.
This is, you know, they are in the training, every training example.
And with the US tokens, the model learns complete response, then stop.
And you know, without US training, it will continue, keep continuing, keep continuing.
With US, it will stop.
## [35:30]
It will just answer what is revenue.
Revenue is the total income of a company that generates so much present operation in US.
It will not continue further.
We have already talked about it.
We'll see in the code as well.
This is just the config that we're going to use.
So yeah, the data set we are going to use is this, we are financial QA.
This is financial question answering data set, which consists of question,
which is what was the total revenue?
Followed by a context.
This is the, you know, same like Alpaca, which is instruction input answer.
So we'll see what we'll do.
We have this data set.
We'll first convert it to Alpaca, which is what we'll do to convert it.
We'll name this portion as instruction.
We'll name this context as input and we'll name this answer as output.
So we have the 7,000 financial QA pairs.
## [36:00]
We'll train on it and we'll see.
Cool.
Anything I missed?
Nothing, nothing, nothing.
Yeah.
So we have a base model.
We have done CPT.
Today, I'm just going to do SFD.
Then we, yeah.
Cool, cool, cool.
We'll go into the code now.
Anything that you guys don't understand here is the right way.
I mean, right time to ask before we just, now we'll go into the code.
We'll see, we'll, we'll train as SFD model.
We'll see how it looks before training, how it looks after training.
Cool.
Opening up the chat.
I'll get the water.
## [36:30]
I'll get some water.
Thank you.
## [37:00]
Back, back, back.
I'll see.
The fan is moving as it was.
Cool.
How does the model learn to change paragraph using EUS?
What do you mean to change paragraph?
## [37:30]
How does the model learn to change paragraphs?
What do you mean by that?
How is masking done?
Whenever a US token is hit, it creates a separate boundary for the next instruction to start.
So the next instruction starts in its new boundary.
Right here.
Whenever the EUS token hits, this is the first boundary ends.
So the first masking is done.
Then it starts a completely new pair of matrices, pair of tiles to do the second stage.
Won't pair to attend, right?
That's because if you have doubt, you know, why will this happen?
You have not done or you have not listened to the earlier classes, which is in a sequence.
Whenever you pass a sequence in transformer, this is what happens.
## [38:00]
There's something named a standard causal mask, which is, you know, as input by input, the transformer can see much more.
It has to predict the next thing, right?
Before predicting, it cannot see any of the next thing.
So everything ahead of it is masked, which is, it cannot see anything.
It has not generated yet.
So as it moves over, instruction one, response one, instruction two, response one, you know.
So here at response two, it can attend to all the previous things it has seen.
So at response two, it can, you know, attend to response one, attend to instruction one.
And that's a problem because we don't want a question answer, you know,
for a different pair of question answer to attend or, you know, talk with our different question answer pair.
## [38:30]
How does the US mask the QAPS?
Like what does it do such that it does this.
So as soon as we see a US, we create a new boundary.
We start a new, we start a new masking, right?
That, okay.
Whenever I use it, we mask these old tokens.
So it cannot see, right?
It cannot see even these tokens.
Similar to for the third, it cannot see any of these tokens.
So if it cannot see these tokens, it cannot attend to them.
While, however, if we did not do this masking,
## [39:00]
at instruction two, it can see, you know, the instruction one thing.
At instruction three, it can see the instruction one and two things
and can attend and talk to them.
Because here, it can, you know, clearly see them.
Wherever, if you mask them, it can no longer see them.
At instruction four, it cannot see instruction one, instruction two, instruction three.
That is how it's done.
What is the biggest limitation of SFT in a line?
Okay, like we hide them.
So it can't, yeah.
If you have done a basic thing when in that back mask.
Yeah.
Back masking, if you want to say.
Cool.
No other questions.
## [39:30]
Are we good to go ahead?
Yes or no?
In the chat, sorry, the poll is not working.
Can you explain the masking?
Please look at the previous classes, right?
Else people will think we're just wasting time.
Cool.
Cool.
Cool.
Cool.
Let's go.
Let's look at the code.
Same thing.
Most, we are using the same libraries.
Same thing.
A few minor differences for SFT.
So let's just go at it.
We are, first of all, as it is, we are installing the unsloth, which is library we are using for fine tuning.
Then we are installing data sets, which cause we need to data sets is a hugging face library.
## [40:00]
We are installing importing towards.
Then we are loading this model hugging face small LM 135.
How do we load?
We from unsloth, we import this fast language model.
And then we, you know, download model and tokenizer.
So we give the model name, the max sequence length.
And, you know, we want to load a quantity version of all the content.
And then we load this model.
So this model gets downloaded.
Then we write this to the data text, which is, you know, when we pass the problem that is tokenized, given to the model, we get the output.
Same thing that we have done.
So now comes the alpaca, which is this below is the instruction described followed by instruction input and response test.
## [40:30]
Let's see if the model can directly attend to it.
So we have, you know, these three test questions, and then we ask the space model to answer this.
So the first question is, what was the revenue?
What was the company's total revenue?
And, you know, we have given it correct context.
So the model answer based on this information, we can conclude that the company has achieved its goal.
They increased their profit, increased their sales by $76 million from January through June and decreased it in October, December, from which data is not provided enough detail.
They also made increase every month, except the model never stopped to answer.
It kept on going, right?
Because the space model has no concept of EUS, end of sentence token.
## [41:00]
And that's why an answering, it just kept on answering.
And it's not even responding in a proper manner.
Even if you see, you know, what is EBITDA and why is it important?
The model answers something very different.
EBITDA has been described as a measure of performance based on earning.
It was used by KPMG in the annual report, which is not a great answer.
There's two reasons for this.
Opening up the chat.
There's two reasons for this.
Can anybody tell me?
Yeah, first of all, it has no context.
## [41:30]
But the second thing is, in the previous class, we trained a base model, right?
We did a CPT.
We taught it about financial things, right?
Here, we have just taken a base model and asked it a financial question.
It seems to hallucinate very badly.
It read EBITDA, EBITDA, and then go on to say something else and then use KPMG to answer that.
They use a bit time in their report.
But if you do CPT followed by SFT, the model will be much better at this.
Cool.
So that's not trivia.
So now we download the data set, which is Virat Financial 10QA.
The data set size is 10K, 7K examples, which contains question, answer, context.
## [42:00]
We want these three things.
This is what it looks like.
Question is, what area did NVIDIA initially focus on before expanding?
Two other computational intensive fields, there's a context which is there.
And then there's an answer.
NVIDIA initially focused on PC graphics.
Very small answer, right?
Very precise answer.
There's another example.
What significant invention did NVIDIA create in 1999?
Then there's a whole lot of context.
And then there's an answer.
NVIDIA invented GPU in 1999.
We want our system to behave like that.
So first of all, we take this data set and we convert it into Alpaca format.
One more important thing is that we also are generating US token.
So for US token, we use our tokenizer to generate a US token.
## [42:30]
And then we format this financial data into Alpaca format, which means that we are changing the name for
question to instruction, context to input, and answer to output.
And then we do it.
So the US token looks something like this for our tokenizer.
The ID for that US token is zero.
And this is now how our data looks like.
Below is an instruction described a task paired with an input that provides further context.
Write a response that appropriately completes the request, right?
Where has it gone?
Yeah.
Followed by the instruction, which is this instruction, then the input, and then the answer.
So we have downloaded it.
## [43:00]
What we did?
We downloaded the dataset.
We converted it to Alpaca format.
One more thing that we did is that we generated US.
And you can see that, you know, we appended US at the end of every response.
Cool.
Then we convert it into two splits to, you know, evaluate, which is train and test.
So 6650 trainings and 350 for evaluation.
We delete the model, download a fresh model to do SFP.
So let's see.
First of all, we get the model.
We use get theft model, which is parameter efficient model.
We pass in the model name.
We pass in the rank.
We know what rank is from previous class.
We pass in the target modules.
Everything in attention and everything in FFN.
## [43:30]
We do not pass embed tokens and LMHEAD, which we did in CPT.
Because here we are not teaching it anything new.
We are not teaching any knowledge.
We are just changing behavior.
And in the previous class, we learned that what is embed tokens?
What is LMHEAD?
Why do we even need to, you know, train these for doing CPT?
While doing SFP, there's no longer need to train these.
And that's why they are not included.
We only are training FFN and attention.
Fine tuning.
Then all the other things for gradient checkpointing by using unsloth.
We've already talked about gradient checkpointing.
And then here comes the real data set.
So this is the total parameters in our model, which is 86 million.
Using LoRa, we are only training 4 million, which is 5% of this whole model.
## [44:00]
And even that is enough, right?
We already know why even LoRa works and, you know, from the previous class.
Then we started training.
We, you know, it took me like, what, three minutes.
You can increase data set to train much longer.
Increase the amount of, you know, number of epochs.
And then, yeah.
Same thing we did.
Now let's see the model answering something.
Now for the same question.
What is a bit time?
Why is it important?
Every time represents earning before taxes, appreciation for organization.
Operating, blah, blah, blah, blah, blah.
Let's look at another question, which is.
## [44:30]
What, what, what?
What, what, what?
Cool, cool, cool.
Yeah.
Got an assignment idea.
After this class.
Assignment.
You have to first do CPT.
Go, then SFT.
See all the difference it makes.
You have to first do CPT, then SFT.
See all the difference it makes.
Okay.
Cool, cool, cool.
Cool, cool.
Cool, cool.
Yeah.
Got an assignment idea.
After this class.
Assignment.
You have to first do CPT, then SFT.
## [45:00]
Go, then SFT.
See all the difference it makes.
And try to understand.
Why?
It will be much better if you already know why.
Because it will know much more information about financial data.
It will be much more concisely able to answer every question.
So one assignment to do.
Cool.
Now let's ask it some out of domain question.
Like what is the capital of France?
What write a poem about ocean?
How do I make pasta?
So let's see.
## [45:30]
What is the capital of France?
France has one of the Europe's largest airports.
Paris.
Also Paris is cultural hub.
So rather than answer.
But you can see it stopped after.
It does not continue.
So we know it learned to output US token.
And it stopped after, you know, it thought that okay, this answer is enough.
Why it didn't follow the question correctly?
Because the model is small.
Like 100 million parameters.
Very small model.
Tiny, tiny model.
And even on your iPhone or your Android.
So we let it pass.
How do I write a poem about ocean?
I love ocean.
They are beautiful to me.
They also give us so much employment.
I can't imagine life without them.
## [46:00]
It stopped.
Our model has learned to use US token.
Just the model is small.
That's why it's just making some, you know, silly here mistakes.
But if you look at, you know, is it able to stop?
Is it following a question answering pair?
Yes.
How do I make pasta?
I know how to make pasta by following these together ingredients and equipment.
Follow recipe of the instructions for preparing noodles based on package provided in the packaging.
Or online resources.
This is a part of meal plan.
Blah, blah, blah, blah.
Cool.
So we know our model learned to output US token.
It learned to stop when, you know, answer is complete.
And it learned to answer to a specific format without behaving like an autocompleter.
So our main goal of NSFT is done.
## [46:30]
And then this is just to, you know, evaluate.
Does the model stop?
We just ask it to, you know, does the model stop?
This is a test to see if it outputs US behavior or not.
And yeah, you can see $10 million it outputs in US token.
Token generated 5.
US token found true.
US had position 4 out of 5.
Model learned when to stop.
So we just, you know, wrote this to see if the model stops or not.
The question was this.
What was the, what is the net income?
Net income of fiscal year was $2.3 billion.
Cool, cool, cool, cool, cool.
This is basically how do we save the model.
You can see this.
So there's just, you know, as model.savepreprainmarge.
Then it saves it to your directory.
## [47:00]
Then this is to load the model, load the saved model.
So, you know, if you have saved the model on your disk,
this is how you load it.
And this is just a test to see if the loaded model is well.
So we loaded the weights and then we ask what is the total revenue?
The total revenue of by 1924 is this, this, this.
And then it stopped here.
Cool.
Here are the side by side comparison for the same question.
What drove the increase in operating expenses?
And then there's the context and let's see the difference between base and, you know,
just by the looks of it.
Yeah.
Nothing much I can tell by the looks of it.
What is the company's debt to equity ratio?
I don't think it has the answer.
## [47:30]
Yeah.
Nothing we can tell from here.
But yeah.
There comes the next part, which will, which is, you know, but here we found that, you
know, there was a dataset names as Virat Financial QA dataset.
But what if for something you are training and there's a not publicly available dataset?
What do you do?
How do you make your own dataset?
We'll see that.
But before that, I just wanted to make sure everything is good.
You understand SFT at the very least.
If not, good time to ask question.
Everything we did in the slides is just represented in the code here.
We'll see what we basically see clearly in the code is that it learned to output US token.
If you do CPT followed by SFT, it will be much better at answering these questions because
## [48:00]
it will have much more domain knowledge.
Right now it does not have.
And that's the only reason why it's not able to answer correctly.
Opening up the chat.
Yeah, I didn't answer the question correctly.
That is why I'm saying you should, that is what your assignment is.
You have to first do CPT, then SFT.
## [48:30]
And, you know, one more assignment.
Let me write it here.
This is first.
The second is what happens when you do SFT followed by CPT.
So these two things would teach you much more.
That, you know, this is basically, it will make sure to answer everything correctly.
## [49:00]
Because right now a hundred million parameter model is nothing right.
Even it's answering something like this.
I consider it, I consider it very good.
That's why I wasn't able to answer Abita because it does not have that much knowledge.
Very small model.
So do CPT.
It will be much more able to answer the question correctly.
And then also do SFT, then CPT to see what difference it makes.
I won't tell the answer right ahead.
Good thing to learn.
I just picked financial training set because I saw it available on hugging phase first.
If I saw it, saw something else, I'll do it.
How model decides it's better answer as EOF breaks in short.
I don't understand the question.
## [49:30]
Like right now we just need to learn the concept rest of the code AI should write for us.
Because it is super hard.
Yeah, you should understand the concept.
You should understand the main things, right?
That how, you know, why US token?
Where do we add US token?
That's one thing to learn.
Then what is loss masking?
Since Unsloth handle loss masking, we didn't see it here.
But if someone asks you that you should be able to tell it that in SFT, the main concept,
or, you know, the main difference between CPT is loss masking,
then able to explain them why loss masking and whatnot.
Can you show us one time how to train your models on Kaggle?
Same way.
Just start a new notebook.
Write the code there.
Let me see if I have the Kaggle not logged in.
## [50:00]
So what, you create a new notebook.
In here, what?
You select the GPU.
How do you select the GPU?
You go here.
In the accelerator, you can choose GPU P100, GPU T402.
## [50:30]
So you turn on GPU T402.
It gives you 30 hours of quota.
And then same way.
You can export your notebooks here.
So I can upload my notebooks or import directly from CoLab.
Everything like that.
Everything else is the same.
How 100 billion model is small.
This is not 100 billion.
This is 100 million M.
This is even, you know, LAMA78BR, 8 billion.
This is 100 million with an M.
How the model is understanding when to apply the US in store?
Because that's what the format taught it.
There's an instruction.
There's a context.
There's a response.
At the end of the response, there's an US token.
The model picked up from that training dataset that,
## [51:00]
okay, after every response, it has an US token.
I have to learn that over the 6,000 examples, it did the training.
That's how it learned to output an US token.
Any more question?
Can you suggest some other data set?
Some other data set.
Let's see.
QA.
This medical data set.
There's what?
## [51:30]
Game data set.
Financial.
Adversarial.
Cosmos data set.
Covid data set.
Covid question answering.
What else?
Let's search for more.
SFT.
SFT data sets.
These are all the SFT data sets.
Coding data sets.
Yeah, a lot of coding data sets.
So you can pick agentic chain of code data sets.
Time data set.
So you can, you know, explore these medical reasoning, crisis detection.
So you can, you know, explore these medical reasoning, crisis detection.
## [52:00]
A much more, a lot of, a lot of data set.
If we have a better model, will it give an absolute basic thing?
Yeah.
If I've used, if I, if you just change the model to QN4B and do the SFT, you will get much,
much better answer.
But we have to use a small model just because it is very fast.
You can use a 4 billion parameter.
You'll be able to train that in 30, 40 minutes.
And that is cool.
You know, other thing you can do is basically first do CPT on this model and then do SFT.
And then see the difference.
The second thing you have to do is first do SFT, then do CPT and see what difference it makes.
## [52:30]
What is the difference between both and all of that?
You should be in SFT interviews.
They usually ask you to build something or solve coding problems.
How does it work for AI?
How, what does their, uh, interview process looks like?
For Applied AI, it's mostly, you know, the projects you have built with full stack plus AI agents or anything like that.
So stuff like, you know, anything, if you have seen, if you could make a clone of it, or if you make a clone for, let's say, open close.
So those are the projects to show.
Other than that, a lot of the questions are basically very, you know, computer science based in SD mostly.
## [53:00]
In SD or you can say AI engineering roles, but for research roles, which are, you know, the research engineering roles, research intense role, a lot of, you know, these stuffs are asked.
So if you go and, you know, different fine tuning roles, there are, you know, fine tuning roles, RL roles, pre training roles.
So basically all the new companies that you see, right?
Like prime intellect, RC or what, hugging face.
So all these models companies have three teams, pre training, mid training, post training.
Post training has for RL, SFT, mid training also has somewhat SFT of engineering experts.
## [53:30]
Pre training hire, what pre training data to do, how to evaluate and all those information.
Mean CPT then SFT and no, no, no.
So two assignments, two assignments I've mentioned here.
One is you first do CPT, then you do SFT.
The second assignment is you first do SFT and then you do CPT.
Cool.
Cool.
Now we continue or the next class or not, not the next class or the next topic, which is how do we create data set?
You know, when there is not a public data set available for your, you know, for whatever you need.
## [54:00]
Let me close the chat.
Yeah.
So let's say your domain or you've got some, there's some domain you want to do SFT.
There's some different format you want to do SFT in, right?
And then there's no publicly available data set.
What do you do?
What happens is people do synthetic data generation, which is they use LLM to generate data set.
So we'll see how that is done.
This is what it looks like.
We take some raw domain text.
So it can be, you know, if you're making some domain data, so your company's internal data, your Slack messages, or, you know, anything like that.
## [54:30]
You take those, you chunk them into different messages.
For each message you take, you ask LLM to generate QA pairs, instruction pairs, some, you know, adversarial question answer pair and all of that.
And then you filter the quality based on that.
Format them to help our chat, whatever template you want or something.
If you have a new template to that, and then you follow it by SFT.
The main thing here is again prompt engineering.
So, you know, you mentioned as exactly in the prompt that, you know, what type of different questions you want.
What should they contain?
How should they be?
How should the answer be?
It should cite the responses.
Where has it picked up numbers and everything like that.
So there's an example of what a good data set versus a bad data set looks like.
## [55:00]
What was the year over year expense?
Answer is operating expense increase from 1.1, 15 over a year.
And then it has cited all the resources.
Whereas the bad model is, you know, gives you wrong number.
Answer is just copy pasted.
Three paragraphs for a simple question.
Missing the EOS token.
And very inconsistent formatting.
These are, you know, some bad things.
Then we have mentioned some, you know, failures in these models, which are the model, you know, even the right context is passed.
It act like, you know, it does not have the right context and say even use a hundred billion dollars.
And then there's hallucination, which is a famous thing.
The third famous thing is, you know, format overfitting.
## [55:30]
The model overfits on the format and only learns one format.
So the fix for this is to not just train on a single format.
So we can train it on multiple formats.
Like first train it on alpaca, second train it on, you know, some, take some alpaca questions, take some chat template format, some row questions and mix them up and then train over it.
So it teaches it to not overfit onto a single format.
I think that's it for the slide.
In the code, we can see we have used open router free model, which is ZI GLM 4.5 here free.
So we have used some, you know, chunks, long chunks of data.
Here's our generation prompt.
## [56:00]
You are an expert, blah, blah, blah, blah, blah.
Generate four question answer pay.
Factual analytics synthesis unanswerable.
These are the tools you have to follow.
Yeah, blah, blah.
And then this is the, how do you generate question answer?
It generated seven examples.
Example one, what was the total operating income of fiscal fiscal year 2023?
Answer is this.
What did operating income increase despite revenue?
Operating income increase due to improved operating leverage in cloud businesses.
Third question, generate a factual question with precise answer citing.
How much did foreign country exchange rate?
Fluctuation, you know, generated a question.
Generate an analytical question, blah, blah, blah.
And this is how you do it.
So this is basically how synthetic data generation works.
## [56:30]
There's much more than synthetic data generation we can do.
You know, you can do is, you know, all of the synthetic data, even it is not correct.
You know, you need to be much more precise in the domains you care the most about.
So, you know, in synthetic data generation, which is a whole research field in its aspect.
You know, there's a different kind of studies happening.
You know, how do we generate the best synthetic data, which looks like real world data, different techniques over there.
You know, different techniques of generating synthetic data and all those things.
But this is the very basic things, very basic.
You know, you can say this is the dumbest way to generate synthetic data, which is following.
You have a big chunk of data.
You make it into multiple chunks.
And then for every chunk, you generate some questions out of it.
## [57:00]
I think that completes our slides.
And then we have talked about some failures.
We have talked about the assignments.
Yeah.
And you have to train it.
Yeah.
Something I mentioned here.
Mix synthetic data public test all three failures on the model.
Selpaca.
Correct.
What else to change here?
Adding.
First do CPT, then SFP.
And next is first do SFP, then CPT.
## [57:30]
And notice differences.
Cool.
Cool.
Opening up the chat.
We have a question.
We have some question time.
So I'll be able to answer any of the question you have, any problem you're facing up till
now.
If you didn't understand anything, that too as well.
First question.
I can't do polls.
I'm sorry for that.
For some reason I cannot do polls.
But yeah.
I hope you understand SFP.
If not, ask me any question you have.
I hope you understand all the technologies.
Lowest masking.
Lowest masking.
Why CPT, SFP difference.
You know, how does it, attention pattern is masked.
Backmasking someone said.
## [58:00]
You can name it that.
But yeah.
Do we understand that?
Yes or no in the chat please.
So I know it.
Cool.
Now we can do a Q&A.
Any questions you want to answer.
You want to ask.
Feel free to ask.
I'll be able to.
Yeah.
I have talked about the contest.
There's some other work going on.
But yeah.
Making it.
I'll, you can say two weeks.
I can do it in two weeks.
So yeah.
We have talked about the contest.
There's some other work going on.
But yeah.
Making it.
I'll.
You can say two weeks.
I can do it in two weeks.
So yeah.
We have talked about the contest.
The contest.
There's some other work going on.
But yeah.
Making it.
I'll.
## [58:30]
You can say two weeks.
I can do it in two weeks.
So yeah.
We have talked about the contest.
There's some other work going on.
But yeah.
Yeah.
I can do it in two weeks.
So yeah.
We have talked about it.
I didn't forget it.
No worries for that.
Just thinking about how do we,
you know, do this.
Like what kind of questions to involve?
How do we best judge it?
And everything.
Happy to answer any question.
Chat is open, guys.
Feel free to answer.
Feel free to question.
I'll be happy to answer.
Any good questions I have.
## [59:00]
Hmm.
If you have no other question.
Should we only know concept?
No.
Muscle memory of code.
I don't think that is relevant.
You can have that for, you know, your dev.
If you want at the max.
But not for these stuff.
I can say that for 100%.
Right.
For your dev kind of thing.
You can still say that some kind of memory.
Muscle memory for code is required.
But for these, no.
The answer for that is no.
So yeah.
Most of it is about context.
## [59:30]
Not context.
But the concepts.
And then, you know.
Some crucial things.
I don't know that Super 30.
But Super 30 scholarship contest.
I don't.
I think that is done.
I don't know.
But what we were talking about is that.
Just the context.
Contest for this.
AI/ML thing.
Any good platforms where we can.
Full stack applied.
I think.
A quick hack would be to.
You know.
Look at some VCs.
VCs are the people who invest into companies.
Look at their websites.
Look at the startups.
They have recently invested in.
Basically small rounds.
A million dollar to 10 million dollars.
Find it from their profiles.
## [60:00]
That you know.
This VC has invested into this company.
That is the best way.
To find out that.
Okay.
These are the companies that recently got.
Funding.
They are definitely hiring.
So why not reach them out.
A quick hack.
For anyone looking out for the job.
Flowrated.com.
Let's see guys.
The co-founder for this company is here.
Hello sir.
Let's see.
Every campaign.
Every channel.
One AI marketing team.
What does this do?
Let's see.
X.com.
And something went wrong.
I think something messed up.
My friend.
I can try a different website.
What website should I try.
## [60:30]
Could you tell me more about image generation.
In what manner.
But yeah.
What website.
Hugging face.
Dot com.
Let's see what this does.
Yeah.
For anyone who does not have any question.
Feel free to leave.
We are just answering question.
I got this very well.
Discord.
People shared that.
They need a Q&A at the end.
So yeah.
Let's do that.
Some other MP front end.
One virtual tab.
Let's see this as well.
Master any topic in just one hour.
Get started.
I'll log in.
Okay.
Okay.
Okay.
Let's see.
Okay.
Let's see.
Okay.
## [61:00]
Let's see.
Okay.
Let's see.
Okay.
Let's see.
Okay.
Let's see.
Okay.
Let's see.
I'll log in.
I'll log in.
I'll log in my friend.
And I'm back to the login page.
For some reason I cannot log in.
I think your oath with Google is broken.
I don't think I can log in with Google.
## [61:30]
Yeah.
I can't log in.
Sorry.
This is also still taking time.
But yeah.
So all the ad books we have on different.
Are they based on drag?
Or they.
Most of them are based on drag.
People don't go through the .
Are you planning anything for Super 33.0?
I don't think so.
But yeah.
It will be project savvy.
And building a lot of concepts.
That's what I know.
I need to know how to train an image model to generate ads.
## [62:00]
I think my machine is lagging.
I guess.
Machine is stuck for some reason guys.
But drag every time you're adding documents.
But yeah.
You can see the problem itself.
Right?
It's easier to add documents in drag than to fine tune every time you have new documentation.
You answered your question yourself.
Is this bad?
Let's open this.
What is this?
## [62:30]
I have a guy left Gemini alone to fix a bug and came back to this.
I am a failure.
Disgrace, disgrace.
Oh yeah.
This happens while reasoning.
So yeah.
A lot of these tokens get stuck in reasoning.
So yeah.
A reasoning failure.
Or you can say yeah.
Fine tuning failure.
Definitely.
I have built backend projects also.
Integrated LMM API.
How to showcase.
Okay.
Either you build a scrappy front end.
But yeah.
You know the problem right now is everyone can build very decent front end with AI.
So yeah.
I have built backend projects also.
Integrated LMM API.
How to showcase.
Okay.
Either you build a scrappy front end.
But yeah.
You know the problem right now is everyone can build very decent front end with AI.
So yeah.
I have built backend projects also.
Integrated LMM API.
## [63:00]
How to showcase.
Okay.
Either you build a scrappy front end.
You know the problem right now is everyone can build very decent front end with AI.
So either do that.
Or if you don't want to do that.
What you can do is you can build terminal based projects.
These are the new projects that are taking hype.
You know.
Things that just work in your products.
In your terminal.
Like you know.
Cloud code, open code, code, codex.
These are some terminal apps for example.
If you can do your kind of version in you know.
Terminal.
That would be a good way to showcase it.
Hey.
What are your thoughts on new Muzepark?
Really like.
I don't like the model as such.
But the thing I like.
It's trained on very less compute.
And even though it's trained on very less compute.
It's.
## [63:30]
You know beating some models at some benchmarks.
But yeah.
I think waiting for the next models.
Also it's not open source.
And from that I didn't expect that.
So what I know.
I think is that.
They are making two series right.
One is Lama.
One is Muse.
Lama will be mostly open source.
While I think Muse will they'll keep it private and production based on.
For their products.
I'll take more classes.
Yeah.
Yeah.
I mean yeah.
I.
At the start of.
I think before previous week.
I did a poll asking for.
Do we want to continue.
Applied AI which was.
You know.
Observability instrumentation.
Or do we want to do fine tuning.
Fine tuning with 70% of the votes.
So yeah.
Any other question guys.
## [64:00]
Happy to answer.
Did I miss any.
Did I miss any.
I need to know how to train an image model to generate ads.
I'll show you some.
I'll show you some blogs.
You know.
And dogs for it.
And that will be enough for you.
Just message me on Twitter.
That will be the best way for me to share.
Just DM me on Twitter.
Yes.
Yes.
## [64:30]
Right.
What projects to start building.
I really don't know any projects on the top of my head.
Yeah.
Please.
Feel free to message me on Twitter.
I try to reply to most of it.
I've replied to most of them.
If there are sensible questions.
Sure.
What projects to start building.
If you want to start applying.
What projects.
Let me think.
You know.
Yesterday.
We were.
We were going over this Pika.
I think.
If you can clone any of it.
That would be wonderful.
This is Pika.
So they create your 3D avatar.
And then that's 3D avatar.
And you know.
Join your Zoom calls.
## [65:00]
Hostapol explore this website.
Very cool project to do.
Very ambitious project to do.
Any scrappy version of it.
Would be even better.
You know.
It can join a course like this.
So figuring out how this works.
They use something named as recall.ai.
So they use this for their gmeet kind of thing.
So you know that.
You know.
This is one thing to use while building this project.
The other thing.
The second thing is just to take a user's image.
And converting that to a 3D image.
And then creating a model out of it.
One good project.
One good project.
Very good way to.
You know.
If you can make a decent.
It's very good way to apply to PKI as well.
Cool.
Cool.
## [65:30]
Cool.
Cool.
Any new questions.
Any other questions.
Before we.
End this class.
MCP are not kind of making hype.
MCP have gone down badly.
Because MCP.
You know.
Gives a bulk of data in your context.
And fills up your context very fast.
So people have moved over it.
And they are just using tools directly.
Rather than making an MCP server out of it.
MCP are not kind of making hype MCP have gone down badly because MCP, you know, gives a bulk of data in your context and fills up your context very fast. So people have moved over it and are just using tools directly rather than making an MCP server out of it. So people are just directly calling API calls, making the agent do that rather than doing an MCP server. But we'll let you know. Can you tell me what you think of this idea? Let me open it up. Yeah, cloud mode is definitely better than MCP in some way. Yeah.
## [66:00]
Doc verify once trusted forever. Every time someone changes jobs in India, their entire career is re-verified from search. A slow, expensive, repetitive process. Doc your chain introduces the BGV chain. Each document is verified once. Anchored by Polygon, Blockchain, and Ryu. The idea seems great, not lying. I think the only worry is about the regulations behind these. So these are very legal stuff, right? So just, I think that is the only aspect of worry. Other than that, definitely makes sense to verify it over the blockchain. It keeps check of it and not make you do
## [66:30]
So, yeah. Chain everything again. So definitely, yeah. Love it. Just be on X. You will be automatically aware about latest stuff. Can you please check out this project? Okay. It's your stuff. Can AI engine find parts inside your pages? My page, huggingface.com. What does this do? Enter a URL.
## [67:00]
Adds.com. What is the idea of enders? Okay. I get it. You look at if they have, you know, done everything to save up their project like robot.txt. Cool. Cool. Okay. Yeah. I mean, I don't know what anyone can do with this. But yeah, it's a way to see if they have everything in a particular manner or something, you know, as industrial standards, you can say. But yeah, depends if the company wants that or not.
## [67:30]
So, can you share your life? You can find it at Rishabh. At Rishabh. 10x. Everyone.
Claude Mythos is at some, I mean, I have obvious reasons to not believe into it. It's definitely better than Opus. But I don't think it's something like,
it's not something like what it is. What it is. Oh yeah. It's not something which is, which, what they're marketed danger or something like that.
## [68:00]
That is not what I believe in. It's definitely better at the benchmarks. Definitely better than Opus. But yeah, you know, they go, they have it from the start of that.
So, you know, the Cloud Code lead happened after that. So they had Mythos. That could never happen with it, right?
And then also the, if you see the status page of Anthropic, which is status.anthropic, you know, if, if it was better, they will not have these kind of issues with their models every day.
So every day they have some kind of issues with their model. Elevated errors, elevated errors. So that is the first thing to get solved.
Yeah, RAGF's specific use case is not completely dead.
## [68:30]
Cool. Yeah, I'll check that out. The Jyoti. Thanks for sharing.
Cool. Any other questions? If not, happy to, yeah, we'll end this class.
Did you understand everything? That is the only question I have.
Last time, yes or no, before we end the class, it would be great to get, I can't do polls, else I would have.
Cool, cool, cool. Thank you guys. I hope I answered every question. How much depth to learn? Good enough, I would say.
## [69:00]
So you can answer basic questions.
Cool. I'll see you in the next class, continuing over the coin tuning, and then until, and then we'll move to the new topic.
Till then, good night. Have a great week ahead. I'll see you guys. Bye-bye.
Bye-bye.
