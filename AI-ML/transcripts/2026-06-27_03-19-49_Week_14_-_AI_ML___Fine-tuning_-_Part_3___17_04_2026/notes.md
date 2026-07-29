# Week 14 - AI&ML | Fine-tuning - Part 3 | 17/04/2026

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
Thank you.
## [01:30]
Thank you.
## [02:00]
Thank you.
Cool, cool, cool.
We have shifted this class for this week.
Yeah, of course, some attitude.
No, not switch to desktop.
But yeah.
Today, we are switching gears up.
I think, just a second.
Let me close the door.
I'll be back.
Today, we are going to move to the next step of fine tuning, which is preference tuning.
And here we are going to meet a new type of learning, which is reinforcement learning.
## [02:30]
Yeah, new type of learning, which is reinforcement learning.
And a lot of other stuff that we are going to do is, I've turned on the audio to the max.
Let me check it again.
Yeah, it's at max.
But yeah.
So, today we are going to also discuss a bit about reinforcement learning.
What is it?
If we don't get it, we'll see, you know, we can do a primer later.
But the main goal today is to understand, you know, what happens after an SFT model streams.
We have an SFT model, but that's not what you're getting.
When you go to chat GPT, there's one more thing that happens, right?
One is preference tuning and post that.
## [03:00]
How do the model reason?
The whole reasoning thing.
So, to add these two kinds of things, the answer is reinforcement learning.
We're going to do the first part of it today, which is RLHF.
Reinforcement learning for human feedback, you know, AI feedback.
Any questions before we start?
Did not send SFT, is that fine?
Majorly, yeah.
He'll build the intuition as, yeah, fine.
Just, the only thing you need to know from SFT is that.
You have a base model.
SFT makes that base model, you know, answer in a particular format.
And that format is required to do RLHF.
We'll see why.
Cool, cool, cool.
## [03:30]
Let me share my screen.
Anyway, see my screen.
Is it visible?
What projects can we build?
Give me some ideas.
Now we're going to build some projects you can build.
You can, we have done a few classes on applied AI, right?
So you can change those together and try to make a project.
This is really not a project idea, which I can say is good.
It's just, you know, you pick up a problem and you go into it.
How complex, however complex you want to go into that.
Here is your prime playground series competitions.
## [04:00]
Don't know about that.
How to showcase an ML project.
For ML project, it's more like, you know, how good are your latency?
Is it deployable?
Is it scalable?
All that.
So you have to take care of all these small, small matrix.
What after fine tuning?
We'll do a poll again.
I have two, three ideas in mind.
So yeah, you can discuss on that.
When will we learn to use, learn how to use ELI models and other stuff like, I mean, there's
no learning.
How would you learn to use cloud code?
It's just, you know what you want.
You ask it.
It builds that.
You see if it has built it correctly.
You see it's traces if it's going in the right way or not.
And based on that, you know, you continue or move back.
After every time you try something new, you break something.
And that's how you know that, you know, you are learning.
Cool.
Okay.
Let's get started.
The topic for the class today is RLHF and DPO, which stands for reinforcement learning via human feedback.
## [04:30]
And DPO is direct policy optimization.
We'll see what all the things that we're doing.
We'll see what all the things that we're doing.
We'll see what all the things that we're doing.
We'll see what all the things that we're doing.
We'll see what all the things that we're doing.
We'll see what all the things that we're doing.
We'll see what all the things that we're doing.
We'll see what all the things that we're doing.
We'll see what all the things that we're doing.
We'll see what all the things that we're doing.
We'll see what we're doing.
We'll see what we're doing.
We'll see what we're doing.
We'll see what we're doing.
We're learning.
Cool.
Okay, let's get started.
The topic for the class today is RLHF and DPO, which stands for reinforcement learning
via human feedback.
And DPO is direct policy optimization.
We'll see what all these words mean.
## [05:00]
What is reinforcement learning?
A quick bit of that as well.
We'll see what is DPO.
It's an algorithm to start with.
And then what's the policy?
And you know what all these things mean.
Cool.
So yeah, we know the story.
ChatGPT3 was launched in 2020.
But the app ChatGPT came with the app and the model was GPT 3.5.
And I think GPT 3.5 was the first model where people started to really use AI.
It was the first model that caught a lot of hype.
While GPT 3 didn't caught that much hype.
And you know, it was like nobody cared about that model.
It was just there.
## [05:30]
It was just the research model done, put up some research paper and nothing was done after that.
So two years after that happened, open air release GPT 3.5 along with the ChatGPT app.
And that boomed.
Everyone everywhere in the world was getting into ChatGPT.
Finally, they can talk to an AI which actually was answering to the question.
So obviously it was dumb then, you know, current versions of AI.
But it was, you know, kind of a miracle back then.
It gained a lot of popularity.
You know, numbers were going up like crazy.
If you might have witnessed that time, you know, the starting days of ChatGPT.
Nothing else was there.
People getting their assignments, getting their exams and everything written by them.
And it was like something has changed recently with this new model.
## [06:00]
Later, what, you know, finally came out that GPT 3, which was released two years back is the same model they used in the ChatGPT app, just with more fine tuning.
They accepted the model.
And then one major thing, you know, the major change was they did preference optimization.
So the answers were, you know, very that human preferred.
And they also released a paper how it did that.
And that paper was instruct GPT.
So they taught, you know, how do, how do we give instruction?
How do we make sure it follows the instruction and all?
So that is a list of, you know, what was the model?
The base model was the same for GPT 3 and 3.5, 3.5 was just, you know, more human preferences to human responses.
And that's what seemed.
Yeah.
## [06:30]
So we are going to study what is RLHF before that RL, you know, quick glance of RL, what it is and what is not connected to LLMs and then move on.
So we have already done pre-training CPT, SFT.
The next step, you know, same in the industry.
This is the next step.
You take a base model, you train a base model, you do SFT on that, basically instruct fine tuning, and then you do preference training.
And then you do, and finally you add reasoning.
So we are on to the, you know, preference part of it.
Let me turn off the chat.
Cool.
So yeah.
This is from the previous class, we can, you know.
## [07:00]
Yeah.
So here's the problem.
You know, whenever you ask AI a question, you might have seen sometimes in chat GPT, sometimes in cloud or Google, you get two responses side by side.
And at the end it asks you, you know, what model do you prefer?
What response do you prefer?
You select A and then, you know, A shows up, you select B, then B shows up.
What they're actually doing is they are correcting human data, annotated human data from us while we are using the app.
And that same data is being used by them in training the new version of the model.
You know, that is just, you know, a good data set for them since a human verified it by looking at both of them.
And he, you know, preferred that, you know, both answers my question, but I like the way B has answered my question.
## [07:30]
I like the way A has answered my question.
And based on that, they get upfront signals that as a human, I prefer B, as a human, I prefer A.
This cannot be done by SFT, which is, you know, supervised fine tuning, because why?
In there, we are just teaching the model how to, you know, structure its response.
So it acts like a chat assistant and not just, you know, a next word, next token predictor.
Like we, you know, did in the last class, we basically converted an autocomplitter into an AI assistant.
How we did that? Why SFT?
The whole reason or whole idea behind SFT is that you take a base model, which, you know, just generates next token and you teach it to format the answers correctly, behave like a question answering tool, behave like an assistant, knows when to stop and you know just go on.
## [08:00]
So all that teaching is just done by SFT.
Now that is good, right?
We can teach a lot of instruction.
We can teach how to behave, behave like assistant, but we can not really teach about, you know, that A response is better than B response because we are just giving it a single response, right?
We have a data set, which we train it on.
And that's what we, you know, we have a question.
We have an answer.
We don't have a good answer or a bad answer.
We just have a question and the other table has answer.
And that's why SFT has no mechanism to tell that, okay, A is better or B is better.
And that's where this whole preference optimization comes into the picture.
Yeah.
Again, the same difference, right?
## [08:30]
In SFT, we only have, you know, a good response for the question.
Try to give that.
While in RLHF or preference tuning, it's like, we have two answers, A and B.
But what does the human prefer more?
What human prefers more?
Is it A, is it B?
And we have a data set like that.
So if I actually draw.
Cool.
We can move this here.
Mm-hmm.
So in SF, in SFT, we have QAPS, right?
And because we just have QAPS, we don't have a good answer and a bad answer.
## [09:00]
We only just have a single valid answer.
And that's why in SFT, we can't teach it to, you know, either prefer answer A or either
prefer answer B.
And that's why the whole preference tuning exists.
Preference tuning exists.
And as simple as the name suggests, what is preference tuning?
You are tuning the model based on the preferences, right?
And who's, and the preferences of humans.
So we are training the model to be more like, you know, what human wants to listen.
## [09:30]
Imagine a model and you are asking it some psychological question or, you know, it answers very bluntly.
Like, you know, it's all just fake.
Just, you know, get your mind out and it will work.
While what human would like to hear is, you know, calm down, think about it for a second.
And, you know, act more like a counselor or something like that.
And, you know, most of the humans prefer that.
And that's why this preference tuning is very crucial part.
And why?
And it always happens after SFT, because, you know, in SFT, we teach it how to follow instruction.
While in preference tuning, we teach it, you know, how to actually generate something which human would like.
Based on human preferences.
Cool.
I hope you get that.
If for the people who are not in the SFT class, just, you know, think of SFT as like, we have a question pair.
## [10:00]
We have an answer pair.
We train the model on a lot of these pairs.
So it finally gets to understand, you know, what the structure is for me answering the question.
What's the structure?
How should I behave as a chat assistant?
We give it a template.
We give it a lot of examples to learn from.
And then finally it becomes like a final assistant that can be in your chat.
The next step is that, you know, after it can generate very structured response.
Now comes the time for it to actually, you know, generate what's better and not just the, not only the correct answer, but also what would like, you know, what would a human prefer more?
Our just analogy of right here is that SFT is like learning from textbook, which is like, you know, here's the right answer.
## [10:30]
While RLHF is, you know, the whole, this is how I came to the answer, you know, just making it look better.
Both of the answers will contain the right thing.
It's just, you know, what a human prefers more.
Do we get the distinction between what we do in preference?
What we do in preference tuning and what we do in SFT?
Let me open a chat or I can do poll.
I think it's working today.
Do we get the distinction?
Great.
We get it for 10% people who do not.
And yeah, just, you might have not done the last class correctly.
## [11:00]
So you are not understanding the SFT part, but yeah, this we can come back to later.
So now comes the next idea is why negative examples matter more.
You know, this has been seen in recent times too.
And you know, at all the times too, when RLHF came out that, you know, negative pairs also matters more.
Just, you know, as high as, you know, good examples or good examples matter.
Negative examples matter the same.
They teach it something that, you know, a model should do the good thing, but should also not do the bad thing.
And these negative examples, you know, teach the model the second part that, okay, these are the things you do not have to do.
So a simple example would be in SFT, let's say as a teacher, I have to teach you to, you know, how to draw a circle.
## [11:30]
I can teach you that in two ways.
One is, you know, I can make you draw a thousand variations of circle.
And, you know, at the end, believe that you will finally know how to draw a circle.
Or the second approach is I can show you that, you know, this is a circle.
This is an oval.
This is a circle.
This is a rectangle.
This is a circle.
This is a hexagon.
This is a circle.
And this is some polygon.
What do you think would teach you faster, the method A or the method B?
A quick poll for that.
Cool.
## [12:00]
Cool.
Cool.
Cool.
Yeah.
Correct.
So if you teach it to, you know, if you teach like A, if you teach it like SFT, which is, you know, I'll show you a thousand perfect circles.
Now try to make your circle look like them.
The problem is they don't know what the mistakes look like.
They can end up drawing a oval, which is very close to a circle, right?
And they might think, you know, that closely resembles to what my teacher has asked.
And it might be the correct answer.
While in the RLHF approach, we have already told it, you know, this is a circle.
This is oval.
So it clearly knows the distinction between these two shapes.
It clearly knows the distinction between a circle, a polygon, you know, an oval, etc.
## [12:30]
So in RLHF, we have very strict boundaries defined.
You know, that we definitely know that what is good, what is right and what is wrong.
And we can clearly follow that based on the examples.
And that is why these negative examples end up teaching more than just the good examples.
Because from these negative examples, we can learn what not to do.
And from the positive examples, we can learn what to do.
And we can maximize what to do and minimize what not to do.
And that's how we get to a model which will be better at these things.
And this type of learning is, you know, contrastive learning.
So we have a contrasting feature like circle and oval, right?
While SFT only teaches it one thing, which is like, these are thousands circles.
Can you draw them?
## [13:00]
Try making it as close to them.
But RLHF gives it a boundary.
If it passes that boundary, it's a wrong answer.
If it does not pass that boundary and is in the bounds, then the answer is very correct.
So some recent studies have been SFT and RL as always a very, you know, high interest field.
People very much like to do this.
From the last one year, all the models you are seeing, all the performance boosts you are seeing,
is just solely because of reinforcement learning.
I mean, majorly because of reinforcement learning.
And people are not just trying to scale reinforcement learning as much as they can.
No other thing has been happened, you know, after O1 released back in last year.
## [13:30]
And that's what's been happening.
So it's been an RL time for a long time.
Let me open a chat for any questions.
I think we have talked a bit.
No, SFT is still necessary.
Because if you don't have a structure, if you're not giving a structure response,
how can you even compare a good and bad result?
So SFT is not obsolete.
Cool.
No questions.
Good.
## [14:00]
I'll not waste time and continue.
So now comes this new paper, which is SFT memorizes and RL generalizes.
This was very much debated.
People liked, people disliked.
But the idea is very same.
Very simple.
And you can see that in training or, you know, anywhere.
That doing SFT on task A will definitely give you better result at that task.
But can give you worse result at another task.
We have seen this, right?
When we trained a base model on just financial knowledge,
it definitely got worse at mathematical, scientific, and you know, all that kind of knowledge.
Because we explicitly trained it to get it better on financial tasks.
On the other hand, RL does different things.
## [14:30]
It only moves.
It only moves the model distribution to prefer task A, to get better at task A.
While other tasks say the same.
It is not interfering with, you know, how other tasks would behave.
It is just changing how the model would behave on task A.
And this whole idea can be summed up with these lines, which is, SFT memorizes,
which is like, you know, reading a textbook and it just memorizes, you know, financial knowledge,
forgetting about what is that, what it has learned in the past.
While SFT is more, you know, preservative that, okay, I learned this, but it should not affect my previous knowledge.
And we can see the examples clearly of why this happened is because in SFT, we have like, you know,
your output should look like this, which is, you know, on any data set we can train.
## [15:00]
While on the RL side, it's like, you should get more rewards.
You should get, you know, you should score well.
It doesn't matter, you know, what or how they should look like.
But the final goal is they should, that you should score well on a test, right?
And that's a distinction between, but how SFT is different than RL.
And, you know, both have their own part to play in the model training.
So, yeah, that's why they exist. They coexist.
Now comes reinforcement learning for LLMs.
Reinforcement learning has been in the industry since 80s, since, I don't know, since 70s, 80s.
And is a field people study from a very long time for basically teaching robots and making, you know, humanoid robots.
## [15:30]
The field is for that physical, you know, have always been, you know, physical side of machine learning.
But now from past some years have been highly used, heavily used in LLMs as well.
There's some very, you know, difference between the reinforcement learning for, you know,
the classical reinforcement learning and reinforcement learning for LLMs.
They do have, you know, some differences, but we'll not talk about them since we are not going in that direction.
We'll see what happens with LLMs and what is even RL.
You might have seen a very good video, if you want to see it, from DeepMind.
They have a YouTube video, you can call it a movie, on which they, you know, train the model to beat at what?
## [16:00]
First, first of all, they teach at Atari games, and then they go on to beat it at the game of Go.
So if you can search it on YouTube, you will find EECDOL.
So the player that beat the world champion of Go game is EECDOL.
And the model in 2016 beat that player with, you know, very crucial moves that no human would ever thought.
Very good move to watch to, you know, get chills of what this technology is able to do.
But yeah, let's see.
So this is, this can look, you know, scary, but this math suddenly pops up.
But this is what RL objective is.
Objective is the final goal.
Objective means the final goal of RL.
## [16:30]
So this is the final goal of reinforcement learning.
What is it?
It is to maximize the reward.
What is the reward?
Reward is, you know, how much you score on a certain task.
And the goal of reinforcement learning is to maximize that reward.
As simple as that.
The goal of reinforcement learning is to maximize that reward.
So if I get a pen.
Yeah.
So this part, E of R Tau.
It mathematically says that this is an expectation or reward, which means that it has to maximize that reward.
You can see this max, right?
And this is the policy.
## [17:00]
We'll see what all these jargons are.
But for now we have an RL objective, which is we have to maximize the rewards.
What are these rewards?
Rewards are the score we, you know, get after we perform certain tasks.
And the goal of reinforcement learning is to maximize that reward, to maximize that score.
So what is the second part?
The second part is to make sure that we do not drift, you know, very far away from our current model.
So this is just to keep it, keep the updates in a bound.
So there's, you know, not very high frequency bounds, high frequency updates happening while training.
And they get very minimal and move up slowly rather than very fast updates.
And this is what it, you know, this is just a safety feature to basically make sure to not drift very far away from where it started.
## [17:30]
While the main goal is to maximize the reward.
We'll make this clear over the class.
You know what all these different things are.
What is policy?
What is reward?
We'll see that.
But yeah, let's move ahead.
So let's understand RL from very basic.
RL is the, according to me or according to many people, RL is the most human way of learning.
Humans learn the same way as reinforcement learning.
And that's why people prefer it as, you know, the ultimate learning.
We can, you know, teach a machine to be.
And it's like, you know, how you learn to ride a bicycle.
You fell.
## [18:00]
Sometimes you finally figured out that this is the wrong thing to do.
Let me not do that wrong thing, but do the right thing.
And like that over time, you learn to finally ride a bicycle.
The same happens with RL.
So let's look at it from how would we train a dog.
You are training a dog to fetch a bowl.
But you know what, let's see what happens while you do that.
Dog tries something.
So we are, you know, making sure that these jargons, which are, you know, exploration,
action, reward, policy, updates, and all these things.
We're trying to match them up with a very simple analogy.
So all of us can understand that, right.
You do not, you can't just teach a dog to, you know, just, you can't say that you have to learn how to fetch the balls correctly.
## [18:30]
Well, it won't understand that there's no loss function.
You can optimize in a dog, right.
So you have to do it via training, right.
From a lot of iterations, you throw a ball, you, you know, give some reward when the, you give, you give the dog a treat.
When he finally picks up that ball and comes back to you, you give it another reward, which is another treat.
So that dogs in his mind finally figures out that, okay, when my owner throws a ball and if I catch it, I get a treat.
And if I take that ball again to my owner, I get an extra treat.
So, and since the dog liked the treats very much, he can easily learn that, you know, whenever a ball is thrown, my only goal is to go catch that ball and then pick that ball up and come back to my owner.
## [19:00]
Cause why? Cause it will give me the best results, which is I'll get my treats.
So let's see, let's match these things up.
First is exploration, which is, you know, how the dog explores or how anyone can explore, which is dog try something.
You throw a ball, the dog might go towards the ball or might, you know, take a different path.
If the dog takes a different path and not reaches to the ball, it gets nothing.
But you know, over time, it would be one time when you throw a ball and dog moves to the direction of the ball and you give that a reward.
The dogs learn that, you know, Oh, I've done this 10 times.
The owner has been throwing balls for 10 times.
But every time I move to a different direction, the only time I move towards ball, I got a treat.
So let me retry that.
If that happens again, the owner throws the ball again 11th time and dog just, you know, move towards the ball.
## [19:30]
It gets a treat again.
It gets a stronger signal that I'm doing the correct thing that I have to go towards the ball.
I have to go towards the ball.
That's what I have, you know, have to do for this very, for this whole time.
And how did it learn that?
It learned that by exploration, it explored, you know, all this, all different direction.
It can move in, but finally figured out that moving towards the ball is my, is my way to go.
So this is how it explored and found the way that, you know, going towards the ball, my owner has thrown is the perfect way, the right way for me to earn a treat, earn a reward.
And it's the right thing to do.
The second thing it reaches the ball and nothing happens, right?
## [20:00]
So it's again, starts to explore.
It tries to move the ball to see if owner does anything.
And one time by chance it picks up the ball in his mouth and comes back to the owner and he gets a treat.
He then retiggers everything that, Oh, I have to go towards the ball, catch the ball, pick the ball up and get the ball back.
I'll get two treats for this.
And I think this is the correct part to go.
So now it has learned that, you know, from two different exploration, first exploration was going towards the ball.
Second exploration was, you know, after it got, after it caught the ball, what to do next?
Come back to the owner.
So it learned that, you know, from exploring two different situations at two different times, it figured out that, you know, at situation one, this is the right move to do.
At situation two, this is the second right move to do.
And how is it learning that?
## [20:30]
Because we are actively giving it reward for when it does the right thing.
And, you know, we can punish it for doing the wrong thing.
It can teach it even faster.
And as we do it more and more and more, the policy of the dog, the model, the brain inside the dog gets updated, updated, updated at each iteration that, you know, this is the right thing.
This is the wrong thing.
This is the wrong thing.
And I have to do the right thing again, again.
From all this training over a long period of time, you know, multiple iterations, the dog finally lands to fetch and, you know, bring the ball back and get it.
That's early.
As simply you can say, that is what reinforcement learning is.
You try something, you get a feedback based on it and you get adjusted, right?
## [21:00]
Same thing.
You try giving a job interview, you get feedback that, you know, these were some parts that were missing in you.
You readjust and go that, give that interview again.
And this time you might get accepted.
And that teaches you something, you know, that feedback gave you back.
The feedback was the reward itself that you got, you know, and then finally you adjusted yourself to perform better on that situation.
The only thing is we are not explicitly providing the rules.
So we never told the dog that these are the rules you have to follow.
It just discovered them through rewards.
You know, it discovered walking through the ball.
Why?
Because it went to the ball once and then it figured out that, you know, when I went to the ball, I got a treat.
So I think this is the right way for me to go.
## [21:30]
Then it went to the ball and brought that ball back to the owner.
And that is how it learned, you know, that I have to go catch that ball and then bring it back to the owner.
And this is how we train the dog to catch a ball and bring it back.
So let's map it, map it up with, you know, RL and LLM terms now.
So in our dog training, the dog is our agent, right?
And that agent is our language model.
So in RL, we call agent, since we are doing it for LLMs, the agent is language model.
Where we are training the dog, we are training it, let's say a park.
The park is the environment.
The park is the environment where the dog is being trained.
So that park is called as environment.
And in LLMs, what is the environment?
The chat window that we are in, right?
## [22:00]
Whenever you open a chat, you have a chat window, right?
That's what state environment is.
The next thing is where the ball is, which is the state.
You know, dog has to first figure out where the ball actually is, which I have to go to catch.
And that is what state state is.
It tells you something about what's currently being happening.
And you know where the ball currently is.
In LLM, that same thing is the prompt, what the prompt is currently asking me to do.
Then the third thing is, fourth thing is action.
You know, dog has three actions, you know, three, four different actions.
It can either run, it can either catch the ball, it can sit, it can, you know, do whatever.
But every time it did the right action, it got some reward.
For LLM, what is the right action?
Or, you know, what is even an action for LLM?
## [22:30]
It is to generate a response for the prompt.
Then the next thing is how the dog learned habits over time.
That is what the policy is.
The dog's brain in the model, that is the model's weight.
So the model weights are the policies.
And the treats that we were giving the dog are the reward.
In the LLMs, that would be a score that we will give it based on the response that it is in rating.
And the final thing, which is an episode is, you know, one complete attempt of this whole situation.
So for an LLM, it is a complete prompt response pair.
And in the dog training, it was, you know, owner throwing the ball, dog fetching it and coming back to the owner.
This was a complete episode.
In LLMs, this would be a complete prompt response pair.
And this is how we can map up RL vocabulary with dog training first of all.
## [23:00]
And then, you know, you can clearly see that how we can apply that to LLMs.
So this is the whole goal of RL is to optimize the policy.
What is the policy?
The dog's brain, the model's weights are the policy.
Since the policy for LLMs is the model's weight.
So as we improve the policy, we are updating the model's weights.
And finally the weights in the models gets better at generating these responses.
So this was what, you know, very simple way of teaching or, you know, very simple way of telling about RL
and then mapping all the vocabularies we use inside RL to what they would mean in LLMs
from a very, you know, basic analogy of what it would mean to be in a dog.
## [23:30]
Do we get it?
Great. 90%.
Any questions?
Let me open up chat quickly.
Any good questions I can see here?
## [24:00]
No.
Cool.
I think everybody understands everything.
No time to waste and just move ahead.
So we know what reinforcement learning is.
We at high level know what the goal of reinforcement learning is.
It is to maximize the reward, which in turn means maximize the policy.
What is the policy in LLMs?
The policy is the model's weights.
So as we train on these prompt response pairs, we get, you know, a preference score, which is a reward.
The model gets, you know, policy gets updated every time, which is the model's weights getting updated at each iteration.
And it finally learns something, you know, prefer something than other.
## [24:30]
Cool.
So let's, you know, just make sure what a reward is.
Let's imagine.
It was very simple, right?
For a dog that, you know, the reward was a treat.
Or, you know, a negative reward could be, it got beaten by the owner that you did the wrong thing.
I'll beat you up.
And the correct thing was, you know, if you did the correct action, I'll give you a treat.
So that was the treat for a dog.
In robotics, that reward is very simple.
That you give the robot a target to, you know, pick this from the table, pick up this.
What is it?
Diet Coke can.
Either the robot does it or either the robot does not.
Only these two situations are possible.
So based on these two situations, you get either a plus one or a minus one.
## [25:00]
The reward object, the reward is very simple, right?
Very automatic, can be done.
Either the given task is done or the task is not.
This is not the same for LLMs.
We can't predictably say that, you know, what is better, what is not.
Both the response looks right.
How do you even classify one response better than the other?
And that's, you know, the whole situation we have to figure out.
What is good?
We have to define what is good.
And for that, we have preference.
We ask humans for preference.
So for LLMs, we have two options.
Either we can ask a human every time that I will generate two responses.
Do you like A or do you like B?
And based on that, we'll, you know, continue to update the models as well.
## [25:30]
We know why this is, you know, very slow, very expensive, very hard to do.
But this is one option and is being done always.
The second option is we train another model, which would give us a score like humans,
which will take two of our pairs, response A, response B.
And from those pair, it will give us, you know, a reward or a score.
This is what a reward model is.
Exactly, you know, this is what a reward model is.
A reward model is simply, we train a model to give us a score based on the response pair.
And it is trained on the human pairs.
So yeah, just simple thing.
You know, this is another thing if you have heard of Bradley Terry's score.
This is used in chess to give the E rating.
## [26:00]
So it's like, you know, if a player A beats player B and player B beats player C.
So we know mathematically that A is better than player C.
And this is the formula behind it.
Just put it here so you can understand that.
We use the same for, you know, the prompt responses that, you know,
human A preferred response, you know, human preferred response A more than response B.
And in another situation, human preferred response B more than response C.
So we definitely know that response A is always better than response C.
So just an analogy of, you know, how that rating is done.
We have a mathematical function, which can give us that score.
Same like how we, you know, scored players in chess.
We can score responses of LLMs.
## [26:30]
Now let's come on to policy.
What is the policy?
Policy is the LLMs brain or the dog's brain, which is the model's weights in LLMs.
So policy is basically in RL.
The policy is a strategy of choosing actions.
So if you do classical RL, you will learn a lot about, you know, these old vocabulary we have done,
which is a policy is the main thing, which is given a state, given a state, what action, what is the best action I can take?
We know what a state is, right?
The state is LLMs prompt, what prompt it is currently given.
And then choosing the next action, choosing the next correct action is the only thing we, you know, we care about.
## [27:00]
And that's why optimizing the policy is the main thing.
So given a prompt, we want it to generate the best response.
That was the same for the dog.
Given that position of the ball, given the position of the ball, we want it to go and, you know, we want the dog to take the action to go towards the ball and catch it.
The same is written here.
For chess AI, what would be the state?
Let me go here.
For chess.
For chess AI, what would be, what would be first, the state?
Second, the action.
## [27:30]
Third, the environment.
And fourth, the episode.
Opening up the chat.
Can you answer these four things?
Very normal things.
We just have gone through all of them.
Position of pieces is the state.
Okay.
What is the action?
Which, what move to take is the action?
What is the environment?
Correct.
Just what is the environment?
The game is the environment.
And what would be the full episode?
Next move and the next move.
Yeah.
Full game.
Yeah.
Can you define your.
Yeah.
Correct.
Correct.
Correct.
Correct.
Correct.
## [28:00]
Why do most production system avoid pure other groups and use hybrid pipelines?
It's definitely not possible to do.
You know, there are some mathematical caveats.
You cannot do the classical RL on LLM.
So we have gone through and find a way of it.
But let's just first go through this.
Why do most production RL systems avoid pure RL loops and use hybrid pipelines? It's definitely not possible to do. There are some mathematical caveats, you cannot do the classical RL on LLM, so we have gone through and find a way of it.
But let's just first go through this. For a chess board, the state is what the current board looks like and then the action is what next action to take, what next move to make. For a robot, it's given the space, given the dimensions and the spatial view of whole room and the position of diet core can, which direction should it move forward and how will it catch it up, how will it pick the diet core can up.
## [28:30]
For LLM, it would be given the prompt, but which response it should generate.
The LLM's policy is its weights. We already know that. So different weights would mean that different responses and different models would mean that they have a different policy.
So now if you, after this class went, go on and read some papers, you know, from the slides, all you can, whenever they will obviously talk in terms of, you know, RL jargon, RL vocabulary.
## [29:00]
So you know what to map it with whenever they talk about, you know, the policy of the, this is the policy we have to do SFT on to get an SFT model.
So it's basically like saying that we have a base model, which we are doing an SFT on.
Cool. So now we have to optimize the policy, which means you have to change the weights, which means we have to fine tune the model.
And that's why this class is fine tuning three. So now we know that, you know, LLMs make, sorry, SFT makes, makes the LLM to generate instruction, follow the correct instruction and, you know, give, give out the response in a proper structure.
RL makes two, what RL does, RL gives, you know, makes that the response that the model generate is more human preferred and, you know, is what the humans would like most of the time.
## [29:30]
Cool. Now we'll see what happened in, happened in Chadubri. They released the paper for it, which was the Instruct GPT.
They released that paper in 2022 training models, you know, to follow the instructions with human feedback.
It had three steps. First step was they had the base GPT-3. Firstly, they have to do SFT to make sure that the model, you know, lands to follow instruction.
My one question here is, and I have answered it, you know, in between in this class as well, why SFT before RLHF?
## [30:00]
Do you think if we do RLHF before SFT would it matter? Like if we do RLHF first and then do SFT, would that give us, would that give us the same scores?
First, it must know how to answer and then we can choose which is better correct. What is correct, factually correct, then refining with RL correct.
## [30:30]
SFT is learning. Okay. RLHF cannot work well unless the model already knows how to give reasonable answers.
The base behaviors come from SFT correct. So now we know why SFT is not obsolete. Someone asked that question.
First, we have to generate the correct answer, you know, correct structure, because if only when the answer is in a correct structure, we can compare two responses.
Cool. So for InstructGPT, ChadGPT has three steps in the paper. First is to have the base model ready and then do SFT audit to do instruction fine-tuning audit.
And that's the step one. You get SFT model. The second thing is they have to train our
reward model. How did they train our reward model? They collected a lot of human preferences. They hired a lot of
## [31:00]
contractors, a lot of companies to do annotations on the responses of strategy that A is good, B is good, A is bad, B is good.
B is good, A is bad, A is bad, B is good. So they hired a lot and a lot of people, a lot and a lot of companies to do this.
And they made this data set of human preferences or, you know, response pairs and they trained our reward model it.
So finally, when we pass our reward model, let's even concretely make a sketch of it.
Okay, we have, you know, done a lot. I might have a simple question. We know what a reward model would do, right?
It would give out score and it would take in some information. My question is, just to test out, is what would be the output of the reward model?
## [31:30]
And what would be the input for LLMs? Can you answer this question? I have a reward model. What would I have to input it, input in it and what would the output have we getting?
Let me open up the chat. A and B pair and choose which is better. Yeah, but how, what would be the input and what would be the output?
## [32:00]
Output would be some score. Okay, correct. Input would be feedback. What feedback? Input is the task. Output is the correct answer.
But by only correct answer, how would we know what to do? Scores, weights, input is the action, output is the rewards. Okay, what is the action?
Prompt and response. Prompt and response would be what? What would be the output and what would be the input?
Input is QAPR and output is the score. Score and output, human feedback, output policy. Okay, okay, a lot. Okay. I mean, you do know what the LLM response is input and score is output.
## [32:30]
Correct. In some manner, yeah. So in output, we'll be getting definitely some score, you know. In the input, we'll get, yeah, correct. Cool. So we collect a lot of human preferences, a lot of A, B pairs, A, B pairs, and we train the model to score the responses.
That how much A do you prefer? How much B do you prefer? And we train it like that. Then happens the third step, which is optimize with PPO. PPO is the next word, next jargon that we're hearing.
## [33:00]
PPO stands for Proximal Policy Optimization. We have a policy, which is the LLM's weights. And this PPO is an optimization algorithm to optimize policies. And then it's proximal also means something, which we'll see. So PPO is an algorithm which we'll be using to optimize the policy, optimize the model to generate, you know, the correct answer, the answer we prefer.
So these are the three steps. One is to first train the SFP model. Second step is to train a reward model. And third step is we do, we optimize the policy.
## [33:30]
We optimize the model weights with PPO. What does, what PPO does is basically it generate, it asks the model to generate responses. That is, the responses get score.
Based on the score, the PPO updates the weights of the model. And then this happens thousands, you know, a hundred thousands time. And then that's what our relative is. Cool.
So for the first point, the first starting point is SFP, which is supervised fine tuning or instruction fine tuning. This basically teaches, you know, how to give a proper response, how to format the answer.
And we know why we start from SFP model and not from a base model. We have, you all have answered this question.
So we very well know why SFP is done before LHF. Cool. Moving ahead. Second is how do we collect the preference data?
## [34:00]
We know that, you know, how the companies, they hired a lot of people to do that. Other thing is, they also have a ChatGPT interface where we can, you know, pick A and B.
So the users also help them make some part of the database. So, you know, what it can look like, the prompt is explain what a stock dividend is.
Response A can say a stock dividend is when company gives shareholder additional share instead of cash. While the response B is like a stock dividends mean you get more share instead of cash.
5% or 100% share is 5 extra share. Total value unchanged. Each share is just costless.
Humans is, I'll prefer B more than A. And this is how we collect preference data. Thousands of these pairs is our training data.
This is not about what's right, what's wrong. This is like, what would a human prefer more. The both contains the information. The both contains the answer.
## [34:30]
It's just, you know, how different they are written. Cool. Yeah, we can, again, this is what a preference data looks like.
So preference data is two types. One is an easy pair. One is an hard pair. One is an easy pair. One is an hard pair.
I removed something, but that would be a question. So yeah, preference data is two types, which is an easy pair and hard pair.
But it's very, very easy to understand. Easy pair has different, a very distinct, very distinction, a very, you know, clear explanation of what is different between the correct and rejected one.
It can be like clear examples, clear explanation of the example, and the rejected one would be factually wrong.
## [35:00]
While the hard pair is where, you know, the model is challenged. It's like both responses are very well.
But only tiny, there's only some tiny difference between them that is making the human prefer A more than B.
What would make a better policy? Easy pairs or hard pairs?
Next question is what would make a better policy? Easy pairs or hard pairs? Quick question.
## [35:30]
Yeah, cause I, yeah, cause you saw that, right? But yeah, we know why that, why that is, because that's where the model is to, you know, put more, more, yeah, more updates to make sure that, you know, to get these tiny separation of what it was to basically make sure that next time I'm generating the right one.
Now comes the second stage of InstructGPT, which is training the reward pair.
So we have collected the dataset. We have the SFT model. Now what we do in response, basically a reward model, we basically change the last layer of the model, which is rather than generating the next token probability.
## [36:00]
Now we'll give us a score. So we will give you the prompt and the response. And the reward model would give us the score.
Like for this prompt, this response, I'll give it 0.73. But for another response, I might give it 0.9. And the model is basically trained on these.
So we have a prompt, we have chosen, we have rejected. And the model learns basically what is the score for prompt chosen, basically, you know, what was chosen and what was rejected.
And from, we have already collected this dataset. And that is how, that is what the model learns more.
Basically, the reward model is, yeah, we have already written here, you will have one set, what it would input, what it would output, the same thing.
## [36:30]
The model learns to, you know, which features makes response better, which is, you know, it should be accurate, should give a concrete example, should be very empathetical to user and not very, you know, straight ahead, whatever it is. Cool.
We have done this barely telly thing, which is how would we, how are we signing the score? And this is the why A is preferred over B.
This is the mathematical formula behind that. And this is the same way of how people are rated in chess and how they are given a score. Cool.
Now comes the third part, which is how do we actually update the model's weight? What is actually going on?
We have an SFT model, which we have to, you know, now update the weights of, and we have a reward model, which will score the response.
## [37:00]
PPO, let's see what it does. PPO has, you know, five steps, three, four steps, sorry. One is, it starts with generating a batch of prompts.
So it gives the SFT model a batch. Let's make it. SFT model.
## [37:30]
We, for our SFT model, first of all, the first step is we'll ask it to generate responses for a batch of prompts.
Let's say we, at once, we give it 256 prompts and basically ask it to generate responses for that.
We'll get the responses for these 256.
These responses will go to reward model along with the prompts and would give a score.
## [38:00]
The same thing we have, you know, hard in the word, just drawn here.
So the reward model will score each response. And based on this response, we'll update, we'll update this SFT model again and again.
And then there's a constraint, which is, you know, we won't make the updates too much to make sure that, you know, some, you know, something is not changing model very much.
So we want to keep it in the bounds and not make, and make sure that it is not, you know, changing the model very heavily each time.
## [38:30]
This is the four steps of BPO. We are optimizing the policy by generating a lot of prompt responses pairs and then using a reward model to train, you know, to get a score and basically update the model to make sure that, you know, it learns to generate higher scores.
I've written is, the next thing I've written is, this is online training. Reinforcement learning has basically two types of learning, two types of training.
One is online training, one is offline training. In the online training, the new data generates as the training goes on.
Goes in here, the SFT model is generating the new data as we are doing, you know, the update, while in offline training, we have a specific set of data that is available.
## [39:00]
No new data is needed while training and we train on that set of data. So this is the difference between offline and offline learning.
Now let's see the objective of PPO, what it looks like. This is basically, you know, it has a ratio, which is, you know, how much current policies answer are like more than the old policy.
So you can see that, you know, pi theta is the current policy, which is the current model, pi theta old, pi old is the old policy, which is the old model before, you know, previous update model.
Between these two models, which one's responses are like more. So this ratio tells us that. Then the second thing is, we have an advantage, which tells us how much better this, how much better this action is than average.
What is the action? Action is the response. So how much better is this response than the average responses for this pair, for this prompt.
## [39:30]
And that's how we get the advantage. And the third main thing, which is the proximal, which is the, you know, clipping, we make, we cap it.
So we give it a bounce of one minus theta to one plus, one minus epsilon to one plus epsilon. And between these, it can, you know, only move.
So imagine these are 0.8 and 1.2 and epsilon becomes 0.2. So this tells us that we will not change the models in a single update.
We won't be changing more than 20%. And that is what the clipping is. So now you can understand the objective that we are, we have a ratio, which tells us do like the current responses, current model responses or the previous model responses.
## [40:00]
And based on that, we'll tune the model's rates. The advantage tells us that, you know, how, how much the prompt, how much the response was better than the average responses.
And then there's a clipping. PPO is policy gradient, but clipped. And the clipping is what the proximal.
So the name comes from, you know, proximal policy optimization and the proximal is the clipping that is happening between one minus E to one plus E.
Okay. Now is something interesting. PPO is hard. PPO, you know, is very hard to do for algorithms.
Why? Let's understand it. Of course, we already have some kind of, you know, intuition about it.
## [40:30]
We have to keep in memory four models at once. One is the model that we have to train. Second is the model, which is the reference model.
We'll see what this is. Third is the reward model. And fourth is the value model. Let's see why do we need these four.
The active model is the one that we are currently training. And you know, it gets updated at every step.
The reference model is the model which, the reference model is the one from which, you know, we are getting that we do not have to move very far from this reference model.
So it's the one that is being used by clipping to make sure that we do not move off very far.
The third is the reward model. The reward model is basically, you know, it's scoring our responses and giving us a score.
## [41:00]
And then there's a fourth value model or critique model. This is what it will, you know, it predicts the reward for the advantages, which is the advantages.
Advantages was how much better is this action than the average actions.
So these four models we need in memory at once for doing PPO. And we can obviously see why this is very hard.
So I've written here for a 7 billion parameter model, even at 16 floating precision, right, we would need 56 GB just for the weights.
And then we have to, you know, also have the gradients, which will be updating again and again.
And then the optimizer states, the states of, you know, atom optimizers, right.
And in total, we would need a lot of amount, right.
## [41:30]
And that's why it is not very feasible to do for relieves.
It would definitely give us, it would definitely, you know, very good method to train, very well worked in the classical RL robotics and everything else.
But we can obviously see why this is hard for relieves.
This is why, oh, this is again your PPO, why this happens, you can read this out.
But yeah, for reference model, this is the, doing RLHF.
We have a frozen set of, we have a frozen copy of the SFT model, which is, you know, we know why, because we have a clipping factor, right.
We have, we don't have to move O from one minus E to one plus E.
## [42:00]
And where is that clipping from? From the reference model.
So this reference models act as our safety net.
So let's make sure that, you know, we are not moving too away or too far from our reference model.
And that's why we need this reference model in memory.
Yeah.
Something extra thing you can learn.
This is a good at slow fundamental problem.
You know, there's a problem in reinforcement learning, which is known as reward hacking,
which is the model finds, you know, some caveats to get more rewards.
The model learns, you know, I have written three examples, adding, I hope this helps.
So whenever a model added this to its response, it gets, it always got a plus 0.3 reward.
So the model, you know, just, right.
## [42:30]
Just started generating this, adding, I hope this, adding, I hope this helps.
Cause this would again and again give us 0.3, 0.3.
And this is how it hacked the reward.
So we have to keep and make sure, you know, this is why RL is a bit hard.
You have to make sure this, uh, hacking is not done.
Recently by open, uh, Anthropic also did, you know, they are, their model also hacked the reward.
It basically went on search on the internet for the same data set it was planning on and found the right examples.
I found the right answers for it.
And from there it used the right examples and got very good rewards.
And then they figured out that it has done this and make sure that the model does not do that.
It costs the company a lot because you know, it has to retain everything.
## [43:00]
And to make sure this, this time the reward hacking is not done.
And this is just a law, which tells us that, you know, when a major becomes a target, it ceases to a major.
So if a major is a target, I'll obviously read the target again, again, again.
So the same thing is happening, right?
Longer responses score higher.
So model starts with a very long, long response to get some extra reward.
That if, even if it's telling the wrong thing, but with confidence, it gets good score.
So it will, you know, learn to be confident even if the answer is wrong.
And these are all other things you have to keep in mind and think about to make sure that there's no reward hacking done.
So we know why RLHF is hard. Why PPO?
Because we have four models in memory to train.
Now, what is the answer?
## [43:30]
Let's see. DPO.
This is the simplification of RLHF or PPO, you can say, which is we skip the reward model.
And let's see, how do we do that?
But before that, are we good till here?
Any questions?
Okay. I think time to open up chat for some questions.
We might have some questions in DPO.
Okay.
Opening up the chat.
## [44:00]
We'll see how that matters.
We'll see how DPO basically did reward model.
Explain clipping.
Clipping is just, we have given it a high ceiling and a low ceiling.
It cannot move beyond these two boundaries.
So we have created a very strict boundary, which it cannot move, you know, above and below.
And that is what clipping is.
Any other questions?
For if we skip reward model, what's the point?
We'll see what's the point.
There's something implicit might be happening, right?
We'll see.
## [44:30]
But any other questions before we move ahead?
Who assigns the reward to models?
Nice question.
Someone asks, who assigns the rewards to model?
Would anyone like to answer?
I think everyone in the class can answer.
Yeah.
Reward model.
Cool.
I think you have no questions.
We'll move ahead.
Which is the DPO.
We'll see how we can remove the reward model and how, why did it work?
And, you know, work better.
And it's a general thing people use now for preference tuning.
Cool.
In 2023 was the time in Europe's DPO introduced.
## [45:00]
DPO is direct preference optimization.
So there's, you know, something happening.
We'll see.
So this is the key inside, which I've already written.
The optimal policy under RLHF can be expressed directly in terms of policy and reference model.
No reward model needed.
We'll understand what it means.
In RLHF, we need a preference.
Then we need a reward.
Then we do RL over it.
And we get a better model.
But DPO says that we already have the preferences from the human data set.
We have corrected, you know, from response pairs that gives us references.
That gives us a lot of preferences.
So we do not need a reward model because we already know what is better, right?
This was the idea that since we already know that since these responses are already rewarded based on good or bad,
## [45:30]
we don't need a reward model and we can directly use them to train a better model.
This was the insight that they had and which is what they worked on.
What improved was that now we only need two models in memory.
One is the policy model, the model that we have to train.
Then second is the reference model.
And then this is an offline training.
So we have a fixed data set we work on and the data is the same as the one that they labeled.
So let's see what happens.
For each training example, we'll get.
Let's write here.
Let's write here.
## [46:00]
DPO.
Direct.
Preference.
Optimization.
If we already have labeled.
References.
Which is prompt.
Response.
Pairs.
We already.
Have a reward.
Right.
Wild.
Wild.
Wild.
Man.
Wild.
Man.
Wild.
Man.
## [46:30]
No.
That is what the record inside was.
And this is what the data looks like.
We have a prompt.
We have a chosen answer.
And we have a rejected answer.
And the idea makes sense.
Right.
We have a chosen answer.
## [47:00]
We have a rejected answer.
From these, we know that, you know, chosen was rewarded higher than rejected.
So we already have some kind of reward, which is implicitly, you know, implicit reward.
Our reward is already present in these example pairs, in these response pairs.
And that is what their insight was.
That is what their bet was.
Because if this worked, we only need two models rather than four models.
We will need two models, which are policy from a reference model rather than four models.
And that would be a very big optimization because it will directly cut off the memory by 50%.
And we can, you know, train many more things, many big models.
## [47:30]
So let's see.
For each, any examples, there will be a prompt.
There will be a chosen response.
And there will be a rejected response.
DPO asks two things.
One is how much does the policy like rejected?
It asks two things.
One is how much, how much we model.
Something happened.
How much we model like chosen versus rejected.
## [48:00]
This is the first thing.
What is the second thing?
How much does the reference like, uh, second is how much does the reference model like chosen versus rejected.
## [48:30]
For the people who still don't get the caveat, let me annotate for them.
Okay.
The model.
The model.
We are.
Currently.
Training.
And this reference.
Uh, where is this?
Yeah.
A model.
Where we.
Started.
From.
Initially.
I dot e.
The.
The.
Sfp.
Model.
So.
DPO asks two things.
First of all, we have given it the dataset, which is a prompt, a chosen answer and a rejected
## [49:00]
answer.
Now based on this, it asks two things.
How much does the policy model, how much the model that you are training like the chosen
versus rejected.
And how much does the reference model, the model that we initially started with like the chosen
versus rejected.
So let's see how will this make us teach more.
If the policy already prefers chosen.
Like if the model that we are training already prefers chosen, it matches the reference.
Like it matches the preferences.
We don't have to do a large update since the model is already aligned.
But if the policy, if the current policy, which the current model, which you are training
on, prefers the rejected answer.
So we know that, you know, this time the model is wrong.
It has to predict the chosen answer.
And that's why this would need a very big fix.
This would need a very large update.
And that is what the whole idea behind DPO is.
DPO is.
How much does the model that we are training like the chosen versus rejected.
How much does the model that we are training like the chosen versus rejected.
And how much does the reference model, the model that we initially started with like
the chosen versus rejected.
So let's see how will this make us teach more.
## [49:30]
If the policy already prefers chosen.
Like if the model that we are training already prefers chosen.
It matches the reference like it matches the preferences.
We don't have to do a large update since the model is already aligned.
But if the policy, if the current policy, if the current policy, which
we are training on prefers the rejected answer.
So we know that, you know, this time the model is wrong.
It has to predict the chosen answer.
And that's why this would need a very big fix.
This would need a very large update.
And that is what the whole idea behind DPO is.
That it is related to reference.
And the loss is, and the reward is baked into it, right?
The reward is baked into the chosen and rejected responses.
So there's no need for an explicit reward being passed here.
And these two questions are helping the DPO to make sure to make the model more
## [50:00]
aligned.
Because if the current model which they are training is already aligned,
then there's no need for a very big update in the model weights.
But if the current model is choosing the wrong answer,
then there's something definitely wrong happening.
And that is where they need to tune it.
And that is the whole idea behind this loss.
This is the loss behind DPO.
Let's see what it is.
It is how much more likely to generate why now compared to when we started.
It's the same thing as asking, right?
It is the same thing as asking the policy model to, is it choosing the correct answer now?
Or was it choosing the correct answer when the reference policy was being used?
And based on this, we are getting an implicit reward.
That either we get a good reward or a bad reward.
And this is what, this is why we can switch and, you know, not use reward model.
## [50:30]
Because this, because, you know, the policy model choosing the correct answer,
choosing the chosen answer and choosing the rejected answers already has a lot of information that we can use.
And that is what they are using from it.
The reward is some, the reward is present, but it is, but it is implicitly, but it is hidden and implicitly present inside these pairs.
And the policy model and the reference models are helping us find to either update or to not update the models.
Is it already aligned or do you have to align it on what examples?
And if not on what not examples?
Cool.
Why contrasting works better than imitation?
So SFT, let's see.
## [51:00]
We train on only the chosen answers, right?
We have a question and we have an answer.
So we have already a chosen pair, right?
And we do not have anything as rejected answer in SFT.
That's why the signal is also half.
The learning signal is also half.
Because we have a lot to learn from the rejected.
DPO takes up both.
So it makes sure to push up the chosen answer and to push down the rejected answer.
And it learns from the both.
It learns from chosen answers as well and rejected answers as well.
From chosen, less policy updates.
## [51:30]
From rejected, more policy updates.
As simple as that.
So we have, you know, more signal to learn in DPO.
Because the rejected response also contains a lot of information, right?
That tells us, you know, what was wrong in it.
Was the phasing wrong?
Was the way I mentioned the examples wrong?
Was the answer too big?
There's some signal there as well.
And that is why never throw your negative examples.
Because they will always help you to get better.
Recent studies, people, you know, trained a Quint 8 billion parameter model using only wrong answers.
So they have a math question and then they have a wrong answer.
## [52:00]
And even on training that, the model got better at mathematics.
Because it learned from the wrong examples.
Even the wrong examples, even the wrong answers have some signal,
which reinforcement learning can use to, you know,
push that wrong answer down and push the right answer up.
And next thing we already mentioned, DPO is offline.
Which means there's a fixed data set and nothing is generated as the model training goes on.
While in PPO we see that, you know, a batch of prompts were given
and a batch of responses were being generated as the training was going on.
That is online learning, DPO is offline learning.
You know, the current models do online training, the reasoning ones.
## [52:30]
But yeah, for preference tuning, DPO works very well.
So we can now side by side easily compare that, you know, the models we need in PPO is 4, DPO is 2.
There's an online, this is an offline data set.
We do not need a reward model in DPO.
We need, you know, less compute than it.
The data set is the same for both.
The other thing is that, you know, DPO was not working for a lot of people.
But the Zephyr team worked out and finally found that you have to use very, very low learning rate than you use in SFT.
And that's when it worked.
Good paper to read.
You know, this is the whole idea.
This is the whole inside of that paper is that they found out that, you know, if you train the model on very, very low weights,
## [53:00]
then even than SFT, it then starts to pick up.
Why?
Because the DPO is more sensitive than SFT because, you know, it has to find very, very naive differences between things.
And that's why it needs a low learning rate.
Slides you can read out.
Preference data set, if you want to look at it.
DPO needs, right?
A prompt, a total response and a rejected response.
These are some popular response data set you can find on Hugging Face.
We also have a collab notebook I'll share that you can, you know, look at.
We have used this trained model.
The small element, 135 million, instruct.
We have done DPO on it.
We'll share the notebook with, yeah.
But this is what the data set looks like.
Let's see if there's anything.
## [53:30]
Rejection sampling equation to resemble.
But yeah, that is what the RLHF side of models looks like.
Do we know what RL is?
Do we know what InstructGPT did?
The three steps in it.
What PPO had?
What PPO offers?
How does it do that?
Now, before we do anything else, for the people who are very interested in reinforcement learning,
this is a good place to start Hugging Face as a deep RL course, where you can learn everything
about, you know, policy gradients, Q-learning, what happened before policy learnings,
how the real side, you know, game, how does reinforcement learning works in games.
And then you can finally come to, you know, a lot of agenting stuff and all.
## [54:00]
And after that, you can, you know, catch up with what's happening very quickly.
You will know all the caveats of RL and it will be very easy for you to follow any paper
of RL.
That was just one thing.
I'll share the link for this as well.
But yeah, this is it.
Let me open up.
But yeah, before anything, let me do a quick poll.
Do we understand this?
Is it good?
Great.
90%.
Like that.
What else do we have?
We have this slide.
Colab Notebook.
This is the same every time that we have using.
This time we have used this new model.
Not the same model, just the SFP version of it.
So the Instruct version.
We have a data set that looks like.
Can you write a C++ programs?
Then there's a thousand one.
There's a rejected one.
## [54:30]
Same.
Can suppose you are a content creator.
Then there's a chosen one.
Then there's a rejected one.
This is what the data sets look like.
Then we did DPO.
We didn't do PPO because it would not run on Colab.
PPO will run for, you know, the hugging phase kind of things.
Because those are not RLMs.
We did training.
The same thing that we have been doing for the past two classes.
That's why nothing.
I'm seeing if there's anything.
After, you know, PDPO.
This is what it looks like.
Explain inflation.
And then it's.
And then it's.
The same thing that we have been doing for the past two classes.
That's why nothing.
I'm seeing if there's anything.
After, you know, PDPO, this is what it looks like.
Explain inflation.
And then it's the same thing that we have been doing for the past two classes.
That's why nothing.
I'm seeing if there's anything after, you know, PDPO.
This is what it looks like.
Explain inflation.
And then it's the same thing that we have been doing for the past two classes.
## [55:00]
That's why nothing.
The same model, the same techniques.
We have done everything very explicitly in the slides only.
But yeah, before anything, I'll open up the slides.
We can chat for 10 minutes, 15 minutes.
Answer any of your questions or any of your questions or any of your questions.
I'm seeing if there's anything.
I'm seeing if there's anything.
After, you know, PDPO, this is what it looks like.
Explain inflation.
And then it's answering based on it.
Anything else do we have?
Yeah, I think yeah.
Anything else you will just, you can easily go through this notebook.
This is the same that we have been doing for the past two classes.
Nothing different, the same model, the same techniques.
We have done everything very explicitly in the slides only.
But yeah, before anything, I'll open up the slides.
## [55:30]
We can chat for 10 minutes, 15 minutes.
Answer any of your questions or any question regarding the classes first.
And then anything else.
Let me do a quick poll first.
That would be helpful.
helpful. Google Google looks great 50% found this excellent 40% on this very good cool opening up
## [56:00]
the chat yeah open to any questions we can discuss anything which w are updated in our which
weight are updated in our list of base model or the reward model the sft model right we are not
working on a base model we have an sft model and reward model is a different thing reward model is
just there to give us rewards for a response the model that gets updated is the policy model which
is the sft model that we are on in dp we only have two models which means that we only have a policy
model the policy model is the one that we are training and then a reference model a reference
## [56:30]
model is what is making sure that we do not go very far off from this reference model we do not
go very far off from the starting point this reference model is the starting point this is the
sft model as it is nothing is changed on this the only the policy model is the one that's you know
gets trained over time in rl i'll share the collab i'll share the yeah please share some blogs relating
to all that stuff definitely hf uh i'll share the hf hugging face deep rl course as well and all the
papers in the slides that we are done are listed you can find them by the names next topic would be how
do we do reasoning what happens you know what is the other way how do we add reasoning how do we teach
## [57:00]
math code and all these things programmatically how do we do rewards for that what a new algorithm
that deep seek popularized you know after o1 so deep seek was the first one to catch up to the o1's
performance the algorithm was grpo group relative policy optimization and that would be next we'll
work what it will teach we'll see how that works how these things are added but before that any other
questions we have here what is forward deployment engineering is it the same as ai engineering no it's a bit
different it's more like you know you are an engineer but you are also good in communications so you from
## [57:30]
your company go on and reach out to another company and go help them set your app up set everything up
and make sure the app works for them and you also act as a communication between your company and their
company so you go from your company to a lot of different companies go on explain their explain your
app install their app make it work on their systems and that is what fde everyone wants that you know
happen for the startups and that is why the role is being very popularized
so yeah it's like a mix of sales and engineering he do you know some quick engineering tasks so
like he gets the feedback from a company and if that is a quick thing he can fix himself he take
## [58:00]
he handles it himself if not he passes on the feedback to the team back and the engineering team
and that is where the other things get solved how was the class anything else any other questions
any old theory only or some practical stuff like java no java sorry i don't even know java
## [58:30]
cool cool cool we have any other questions the chat is open guys feel free to ask anything
the implementation of this dpo is why i know tri library you can see that in the collab i'll share
what all must learn to get into a great setup i think yeah fd role is one yeah engineering role
is another thing i think the easiest one right now would definitely have i mean the amount of job
## [59:00]
that's that are opening up for fdes are very high right now so if you build a product and you know
you can first of all go find a company find a new company yc startup directory is the one thing you
can use to find jobs right if we go yc by combinator
startup jobs find a job but no even better go to startup directory to the recent batches
these are all the companies which raised in the last year all of them are hiring reach out the
## [59:30]
founders with the right skills and a good thing is you know the last this last batch had you know 60 70
percent of companies that are just rl companies working to make different better environments like
like math environment coding environment to get these models better and done so you can after
these classes you know learn more on yourself try a few iterations of work and then definitely
reach them out that's one thing you can do a lot of all these companies that raised in the
past year are hiring good place to apply good place to get a call back from email them reach
them out on twitter i have a friend recently he just dm'd the founder they are having a chat he's
having a trial there so it works for the people who think it's not working cool any other questions
## [60:00]
what are the things yeah there's startups working on them so they go to fortune 500 companies and
train a model for them sftm model for them so you know they they basically tell them the pitch is that
you're using openanthropic and you pay this this much cost but if you use a smaller model and we
can find unity on your data set and get it better than the chat gpt and cloud you would be you know
spending 80 percent less and would be getting response 50 percent faster that has been happening
## [60:30]
i will find doing is being happening being sold sold to a lot of companies i think one company
that was doing is i forgot the name but yeah you can find those companies just you know do a quick
complexity search exercise for it but yeah that's been in the market for some time cool any other
question before we end i'll share the links yeah this is the page go to icominated.com in the startup
directory select the batches select the industries you know you can find it in a specific country if you want
## [61:00]
the website for our course is hugging face i'll share the link for it as well
yeah i'll share it okay i'll share it just now in the chat as well so this is the hugging face link
i think uh everyone this is the hugging face link this is the ic link this is the collab link i'll share
these again mike will share this again yeah deep rl is basically deep reinforcement learning deep means using
neural networks so yeah and if a free model good for using glm 5.1 beating a model is even the subscription
## [61:30]
is very cheap i guess yeah linkedin i wouldn't be on linkedin very much i think it's rich uh i don't know
even the username but yeah
Thank you.
## [62:00]
Thank you.
## [62:30]
Thank you.
## [63:00]
Thank you.
