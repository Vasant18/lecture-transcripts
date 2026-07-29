# Week 10 - AI&ML | RAG Continuation - Part 2 | 23/03/2026

## [00:00]
Hey, hey, hey, hi guys, can you hear me?
Let me increase the audio.
## [00:30]
Hello, hello, hello, can you hear me now?
Is it better?
Hi, hi, hi, hi, hi.
Sorry, the class is not on Saturday, so yeah, doing it today.
Yeah, for the people who message can see the recording.
Yeah.
We'll just start in a minute or two.
Let anyone join who's still waiting.
Oh yeah, basketball was on.
Okay.
Yeah.
So we will be continuing on what we learned on drag.
## [01:00]
We know what simple drag looks like.
We'll see, you know, what are some ways to evaluate an application and why does it need drag and everything.
Post that we'll be looking into some things that we can improve.
We'll see what kind of give you an idea of what craft drag is.
And then you might, if you want to, you can try to, you know, is my voice echoing guys, or is it not?
Yeah, I think mine is okay.
I can check yours.
It might be a problem on your answer.
We'll be looking into how does this drag thing or a drag build system is evaluated.
What does the user do?
And then what we learned on drag, what we learned on drag, we know what simple drag looks like.
We'll see, you know, what are some ways to evaluate an application and why does it need drag and everything.
Post that we'll be looking into some things that we can improve.
We'll see what kind of give you an idea of what craft drag is.
And then, yeah, you might, if you want, you can try to, you know, is my voice echoing guys, or is it not?
## [01:30]
Yeah, I think mine is okay.
I can check yours.
It might be a problem on your answer.
We'll be looking into how does this drag thing or a drag build system is evaluated.
What does the use and how do you evaluate that?
Right.
You can say that drag evaluation, but it's basically, yeah, it's drag evaluation.
Then we'll look into what some techniques are to, you know, better.
So what the context that is used in drag post that will be, I'll be giving you a high level idea of raptor and graph drag,
because they are just built on the simple concept of a graph.
## [02:00]
And that is, you know, coincided with drag.
So you'll be able to learn that.
And then raptor is very much, I would say similar.
It is based on higher hierarchy rather than graphs.
So we'll just see how does that look and how does that, how does that help?
And then how does that translates to vector less lag?
I mean, yeah, vector less lag, rag, you can say page index is thing that is very famous there.
And it works basically like you would think that, okay, if you are given a big book,
how would you navigate to find the right content?
You will look into a table of contents page of the index and find out what the relevant section,
what the relevant subsection is.
And based on that, you reason that, okay, I go there.
## [02:30]
Is this the information I want?
If yes, you know, you have found the right information in the whole book.
If not, you go back to the table of contents in India.
There's multiple types of rags.
I don't exactly know how many types of rag, but yeah, graph rag.
I mean, basic rag is simple.
You can just make different types based on what you want to do.
So nothing fancy there.
Let me just share my screen.
Is my screen visible?
Sounds good.
## [03:00]
Cool, cool, cool.
I think we're good to start.
Okay.
So let me turn off the chat for now and go with stuff.
Okay.
So first thing we're going to discuss today is some basic research that was done on the topic of you can say context.
What is it?
What is it not?
Let's see.
So in the earlier class, if I go back to Xceledraw, we learned something or, you know, we kind of got an intuition that LLM follows a U-based pattern.
What is that U-based pattern?
That it pays attention to the token.
So the information that comes first into the context or the information that comes last into the context.
## [03:30]
But the information that comes in the middle is often not paid that much attention.
And that is seen over a lot of variety of LLMs and has been, you know, overly repeating.
And now it's, you know, known by everyone that, okay, LLM follows a U-based pattern.
And people now optimize so that the context or the system that they are building works or is based off on this approach.
And they try to manage, right, you know, maintain the context and engineering.
The context engineering in this phase would be like, they engineer the context in such a way that, you know, the apt amount of tokens or the context gets passed into the LLMs so that it doesn't reach the middle part.
## [04:00]
It mostly stays at the, you know, initial, I would say initial level so that all the things are paid attention equally.
But yeah, if context gets longer, stuff starts to, you know, face a lot of different issues.
So first major point that we know that I would write in LLMs, all tokens.
And that's untreated the same way.
Why is that?
We can reason about that because we, how does, uh, internally, how does that work internally?
We basically take, you know, similarity scores between the keys and values, right?
## [04:30]
And that is what it is based on that.
Okay.
When the context gets large, you have to take a similarity between a lot of stuff.
A lot of stuff might sound very similar.
You know, scores will become very, I think there's an internet lag.
Let me just open chat quickly.
Is it okay?
Is everything okay?
So this is the first reason that, okay, this is the first thing after you learn drag or everything.
You'd now get into the system that, okay, drag works in such a manner.
## [05:00]
Agents are this, context is this, that.
Now the new term, which is, you know, very popular nowadays is context engineering.
What is this context engineering?
It's basically optimizing the way you're passing the context.
So you can either pass everything at once.
You can, you know, design multiple pipelines, but how do you want to do it is to basically
you want to make sure that the system, the underlying system, which is the LLM that you're working
with is used most efficiently.
What is the way to use it most efficiently is to first understand how it works.
You know, what are the limitations or how does this work at large scale?
You notice different patterns, you know, such as someone noticed a U-based pattern.
You might notice some pattern on yourself that, okay, for my system, LLM behaves in this particular
## [05:30]
manner.
Let me tune my system so that it can, you know, be better and basically sustain my system and
not, you know, go against it.
So that is the first, or you can say the sole idea behind context engineering is that you
first understand your system that, okay, how does my system works, right?
How my system works.
And based on the system, you build the context pipeline.
## [06:00]
So when you hear the word context engineering is most of the times what it's referring is
that, oh, do you have to build an engineering or whatever system you're building agent system,
document system, whatever system you're building, you have to build it in such a manner that all
the underlying systems or the underlying technologies that you're using are used in the most efficient
manner that you can.
And that is possible for your system.
So that is what the term context engineering comes from that.
Okay.
How do I manage my context?
This, this, this, I need to understand in depth what is happening inside and post that.
I'll definitely be able to understand that.
Cool.
So now what is context wrote context?
## [06:30]
We'll be dealing with a lot of, you know, these stuff that helps you build understanding
for large systems.
So that you know that if I'm building system that, you know, takes in a lot of information,
these are the things that will definitely happen.
And since now, you know them, you'll be easily able to tackle them.
So by the name context wrote, what do you understand?
Let me open up chat quickly.
And do you understand what, do you understand what context engineering now means in a wider
manner that you have understood everything?
Context losing context is not accurate.
Yeah.
Cool.
Cool.
Okay.
So context wrote is basically something bad happening in the context.
## [07:00]
So as the context increases, as the context from a token increases, the performance of the LLM goes down.
This is the idea, but basically this is the research application.
Okay.
Okay.
After evaluating, this is what everyone concluded that.
Okay.
As the token count increase, the LLM performance decrease.
Now there can be a lot of reasons for it.
We discussed that.
Okay.
Similarity is one part of it.
The other thing is, you know, our transformer has some things that, you know, yeah, the, uh,
## [07:30]
the context window, it is limited.
It was, you know, at earlier times it was 128K and 256K.
Now it is 1 million, but from that 1 million, if you understand it.
Okay.
How was the 256K window was translated into 1 million window?
You will understand that.
Okay.
It's not exactly 1 million window.
It's not exactly 1 million window.
It's not exactly 1 million window.
It's not exactly 1 million window.
It's not exactly 1 million window.
It's not exactly 1 million window.
It's not exactly 1 million window.
It's not 1 million window.
It's not exactly 1 million window.
It's not 1 million.
It's not 1 million.
It's not 1 million.
It's not 1 million.
It's not 1 million.
So if you understand it, okay.
How was the 256K window was translated into 1 million window?
You will understand that.
## [08:00]
Okay.
It's not exactly 1 million window.
It's, it is said to be 1 million, but effective stays around 300, 400K.
And post that definitely, even in that and post that the context become bad.
Not the context doesn't become bad, but as the context get added, LLM starts, you know,
not follow the context or not give equal importance to every token, like it was given earlier.
And that is a whole summary of context.
There's a very beautiful blog post by, uh, Toma, which is, you know, a vector DB.
And they posted this context that, okay, how increasing input tokens impact the LLM performance.
And we can see clearly that, okay.
Sonet, GPT-4, Quinn, Gemini, closed source models, open source model, open AI cloud.
## [08:30]
Everyone suffers from this.
That, okay.
As the input length increases, this X accesses the input length and Y accesses the score,
which they are, you know, saying that, okay, is it maintaining that score, which is the Levenstein score.
But yeah, as the input length increases, the score goes down, which is indirectly telling us that, okay,
the performance of the LLM decreases as it input token length increases.
If we understand this, we'll find how they evaluated this.
So we'll see NIAH because, okay, let's see what they have written.
Recent developments in LLM show the trend towards longer context windows with the input token count of the reaching millions.
## [09:00]
Because these models achieve near perfect score on widely affected adopted benchmarks like needle in a stack.
It is often assumed that their performance is uniform.
They argued that, okay, there are a lot of benchmarks with every model release.
Every company says that, okay, now our 1 million model context is very good.
And it gives like a uniform weight to everything, right?
Let's go back.
So what approach they follow is NIAH.
That is to evaluate or to say that, okay, my window, sorry, my model, which is of 256K follows, you know, all the context very, in a very good manner.
And basically gives equal weight and uniform distribution of tokens to everything.
## [09:30]
NIAH stands for needle in a haystack.
This is an approach to evaluate the retrieval of an LLM.
Now let's see what needle in a haystack is by the name.
What does it suggest?
Right.
Can you opening up the chat for it?
Something hard to find finding rare stuff.
No idea.
Okay.
That sounds good.
So this evaluation, what does it do?
## [10:00]
Let me write it here.
So needle in a haystack basically contains two things.
One is a needle.
We'll see what this needle is.
And then the other thing is the haystack.
As the name suggests, it has to find that needle in a haystack.
Now, how does it test the model's retrieval capability?
Needle is something we want.
Needle is the answer we want.
While the haystack is all the context model has been given.
## [10:30]
Right.
So needle in a haystack means it basically have two things.
One is a needle.
Other is a haystack.
Needle is the answer we want.
Whatever the key or something like that, which is we want.
So whenever I ask a model to, you know, retrieve me this key, retrieve me this needle.
I want that exact answer.
Right.
While the haystack is all the other context that is passed along with the needle.
Let's see an example of what it looks like.
See this whole page.
You see, I've discovered any test for figuring out what you are addicted to.
All these lines.
Let's consider this as a haystack.
And in this, this is the needle.
## [11:00]
The best writing advice I got from my college classmates was to write every week.
Now let's see what the question is.
So I asked the question of what was the best writing advice I got from my college classmate.
From this whole page, only this was the relevant part.
And basically that is what a needle is.
But if you look closely, we'll get back to this later.
But yeah, haystack is something which refers to, you know, a big chunk of document.
While needle is something which, you know, needle is a very pinpointed line.
So you can say a chunk of document, which contains the answer to your question.
Now do you understand?
Let me do a quick poll.
Yes or no.
## [11:30]
Cool.
Cool, cool, cool.
For the people who don't understand.
Let's write needle in a haystack.
Just a second, let it open.
Yeah, this diagram aptly describes what needle in a haystack is.
So it's basically, we can consider our haystack or our context or every, you know, everything
that we are passing to our LLM.
In our case, which is the whole page that I just showed you, right?
## [12:00]
If I go back, this whole page is our haystack.
So this whole, you know, whole AUC is basically what that whole page is.
And this is where the needle is, right?
Needle is somewhere hidden inside this haystack.
And we want our model to basically be best at retrieval.
That's okay.
Even if you are thrown in a very big haystack and you have to find a very small needle, you
are able to find it.
And that is what determines that.
Okay.
Can my model handle large context?
Can my model handle and retrieve the best information at large context?
Let's write that.
Can my model handle stuff at large context?
## [12:30]
And how does that is, and how that is founded?
Is that okay.
We have something called a needle in a haystack, which contains a needle, which contains a haystack.
I asked the model a question, which is, and it has, you know, it has to find certain chunks,
which contains the exact information for that.
And yeah, if it founds it, then yeah, my model is from this whole haystack is able to retrieve
that information, retrieve that needle.
And that is basically what needle in a haystack is.
Now, if we go back to the chroma, let me just, yeah.
If we go back here, they say that.
However, NIH needle in a haystack is a fundamental simple retrieval task.
## [13:00]
That is correct.
Because it is just a retrieval task in which a known sentence is placed in the long document
of unrelated text.
The model is prompted to retrieve it while scalable.
This benchmark typically accesses direct lexical matching, which may not be represented
of lexical and semantically oriented tasks.
So there is a question that, okay, this task that you are doing is just a retrieval task.
Basically it checks that your model is retrieving the exact information that is given in the
haystack, but it is not checking if the model is able to retrieve the semantic information
correctly, right?
Or the non-lexical information correctly.
What is lexical?
Let's see.
Lexical meaning.
## [13:30]
If you don't understand.
Yeah.
Coherent sentence describes words, familiar things you can say, right?
So lexical is basically familiar things and non-lexical is semantically different or semantically
same, but might look different and all those kinds of stuff.
So what there is, is that, okay, needle in a haystack is flawed for algorithms.
That it only checks the retrieval capability, but doesn't check that.
Okay.
Can it retrieve semantically?
Can it, can it retrieve a non-lexical stuff relevantly?
And to test that, what can be done?
The answer is needle in a haystack, but the needle has to change, right?
## [14:00]
If we go back here, the needle, if you look at the question, what was the best writing
advice?
That is the exact thing that is written here.
The best advice I got from my college was this.
So let's look at what they improved and know how they have worked improved that.
Let's see.
Ooh, where is it?
Where is it?
Mm-hmm.
Just a second.
Okay.
I think I'll have to draw or show it on Excel, but yeah.
Now improved version.
What can be improved?
We have to evaluate the semantic retrieval.
Non-lexical retrieval.
Let me write it below.
Non-lexical retrieval.
Right.
Okay.
I think I'll have to draw or show it on Excel.
## [14:30]
I think I'll have to draw or show it on Excel.
But yeah.
Now improved version.
What can be improved?
We have to evaluate the semantic retrieval.
Non-lexical retrieval.
Let me write it below.
Non-lexical retrieval.
Right.
If, if we are able to kind, if we are able to convert the needle in a haystack to this thing,
## [15:00]
then we can say that, okay, whatever our LLM or whatever our scores are, they can easily,
if they have a better score in this better needle in a haystack evaluations, then, okay,
it performs better at a longer context.
But that also says that, okay, not just a bigger context, but also at things which are,
you know, it has to find semantically and which are not just a lexical matching.
So now my question can be, okay, let's go back.
I think I can find it.
Hell.
Yeah.
Yeah.
So if you look at this, now the question is this.
Let's take these two things back.
Yeah.
Now imagine the same haystack that, okay, we have a full page of information, which contains,
## [15:30]
or, you know, a story of a character, which names you key and all of that, and contains
a lot of distracting paragraphs and all of that.
Right.
My question is which character has been to Helsinki.
If in the older, uh, uh, the previous needle in the haystack evaluation, the needle was,
the needle would not look something like this.
It would look like, you know, Yuki lives in Helsinki.
## [16:00]
It can be that simple.
Right.
But now if you look at the needle, Yuki lives next to Kiyama museum.
Now, not just nothing about LLM, not just have to find out the character who lives in Helsinki,
but it also has to find out, okay, Helsinki is a big city, right?
It can contain a lot of different things, a lot of different places a person can live in.
And this Yuki lives next to the Kiyama museum.
So LLM needs to know that from this whole context, the whole page of information that have been passed.
Where does Kiyama museum is?
Where is Kiyama museum?
Is it in Helsinki?
Then good.
Now that, now that the needle in the haystack is improved and it asks the model, do you know,
it assesses the model on semantic retrieval and non-lexical retrieval.
## [16:30]
My question is which character has been to Helsinki?
And the needle to that question is Yuki lives next to the Kiyama museum.
So she must be, so she is living in Helsinki.
My LLM must now reason over the needle that, oh, she lived.
There's a character named Yuki, which lives in Kiyama museum.
Let me check where Kiyama museum is.
Oh, Kiyama museum is in Helsinki.
So Yuki is the character who lives in Helsinki.
And this is how Chroma, the research team at Chroma fixed what they call that.
Okay.
Now the needle in the haystack makes a lot much sense for LLMs.
Earlier it was just a simple retrieval task.
You can just, you know, try to find the same words written, right?
## [17:00]
You can just search for Helsinki in the whole page and find out information around it and just pass it down.
Now that the cement, now that the, now that the information is lexically different or, you know, are not the same words as the quotient.
Now it is much harder.
Now it is mimicking the real environment.
And this is how the needle in the haystack is improved.
And then the whole test is done.
And then we see the whole, this graph of that.
Okay.
With the increasing token length, you have a lower score.
And that score basically defines that.
Okay.
At a higher score, as the context increases, my score goes down, which basically means that at higher context, the performance of LLM decreases.
And how did they find it?
## [17:30]
They basically developed a new set of needles in the haystack that, okay, now I'll test all these big models on this new evaluation that I've done and see if this course goes down as I improve.
Okay.
I start from now, let me write this down as well.
How is it tested on different models?
Do you have any idea if I ask you that?
Okay.
Will you be able to tell me that?
How will you evaluate?
Let me open chat quickly.
You have to evaluate Claude, Anthropa and does it?
Okay.
No, it's given in the big chunk or big context somewhere that, okay.
## [18:00]
Helsinki Chiasma museum in Helsinki is given.
It's not finding it from its own way.
What is the difference between semantic retrieval and non-lexical retrieval?
Okay.
Yeah.
Ask an indirect question to test.
Yeah.
Okay.
Cool.
Let's look into this question.
But yeah, for the other people, yeah, it's not finding from its weight.
It's somewhere given in this big whole chunk of data.
But yeah.
But now let's see how is it tested on different models.
So let's see.
Imagine basically this is something you might have to do on your research job.
Like a research engineer is someone who's dealing with these problems that, okay.
Our team has made some efforts, improved something, but how do we tell the world about it?
## [18:30]
Right.
That is the main thing.
So let's see how one must have tackled this problem.
So if you think about the problem, it's that we have to find, we have to find a way
to test these elements on increasing context, right?
We have to, let's write the problem.
We have to test the models on increasing open length, right?
That is the whole, you can say, uh, sorry.
Yeah.
This is the whole, what is it?
This is the goal, right?
So what happens is you start passing context or, okay.
## [19:00]
Let's say, yeah.
You start with less or minimal context.
That, okay.
You start with minimal context.
Uh, let me, yeah.
So first step is, you know that, okay.
I have to test this needle in the haystack or whatever.
I built that.
Now my main goal is to evaluate the models which are available publicly, either closed source,
either open source.
But now I have to, you know, test these models on it and see how they perform or increasing
tasks or increasing token length.
So the goal is to increase token length and then to calculate the score.
## [19:30]
Right.
So you start with the minimal context that, okay.
I'll start with one page, 10 page, a hundred page, a thousand page, 10,000 page.
And yeah, one lap pages.
So this is basically how it is done at one page.
And basically, and one other thing that you have to understand here is that, okay, across
all these different, you know, we are increasing the context size.
If you, if you go this way, increasing, increasing context size, right.
## [20:00]
If you are going in this direction, the context size is increasing.
And the other thing to keep in mind is that the needle in this, the needle is the same
across all these context windows.
So even in the one page, the needle is the same.
Even in the 10 page, the needle is the same.
Even in the hundred pages, the needle is the same.
Even in the thousand pages, the needle is the same.
Even in the thousand pages, the needle is the same.
10,001,000, the needle is the same.
And we're asking the same question, right.
So we have like, you can say like, we have a set of a hundred different questions.
These hundred different questions are tested across different token lengths.
## [20:30]
Right.
First I ask it by giving only one page, but it contains the answer.
Giving it a 10 page, it also contains 1000, 10,000.
As I'm going down, I'm increasing the irrelevant information.
You can say that, okay, as I'm adding more context, I'm giving it random stuff.
That is, that does not affect the answer.
Answer is already contained there, but I'm just increasing and, you know, passing on random
things to the context so that the context length increases.
And that is what's happening across this one page, 10 page, 100 page and so on.
The needle is the same and we are asking the same question.
Right.
So we test that.
Okay.
On one page.
Right.
Is it able to retrieve?
## [21:00]
Is it able to retrieve?
Is it able to retrieve?
Right.
And this is the same thing that we ask with increasing context window.
And that is how Chroma team or you can say any other team in the world, which is, you know,
doing research on something and are validating their models or whatever they're doing.
And this is, that is how it's done.
So you basically set up whatever your goal is.
And based on that, you plan that.
Okay.
I have to test something on increasing token length.
So let me first of all increase token length.
With this increasing token length.
What do I have to test?
Now that is the second question I have to test.
Is my model able to retrieve?
## [21:30]
Okay.
Now what is it your model able to retrieve?
Is my model able to retrieve the needle?
Okay.
Now what question, what needle or, you know, to what question you want your model to retrieve
the needle?
Okay.
This is the question I want my model to retrieve the needle against and across these different
token lengths.
And this is how basically you can say the eval setup looks like.
For the Chrome ID.
Let me open up chat quickly.
Any questions here?
Pretty intuitive now that you know it, but yeah.
But if we keep the model, won't the model become biased storing it?
No.
Every time there's a new instance that running, right?
Each API call starts basically, you know, a new entity of the model.
## [22:00]
So it doesn't know that, okay, I've already been asked these questions.
But do we shuffle the pages?
Yeah, that happens.
Yeah.
Sometimes you add page in front of it, back of it.
You know, change the place of the paragraph.
If you look here, right.
It.
So you can, yeah, the needle is here and all these others, you know, paragraphs are basically
called distractors because they are the thing that are distracting the models from the answer.
So if you look here, right, what was the best writing advice I got from my college classmate?
The needle is here, but you look, that is a distractor.
Look, I think the best writing tip I received from my college professor was to write every day.
But my question is from my college classmate, my model can definitely hallucinate by looking.
## [22:30]
Oh, this looks very familiar.
It might be the answer, right?
And these are basically called distractor, which almost have the information, but to something else
and model might think that, okay, this is my information, but in the case it is not.
All this other irrelevant context that we are, you know, adding on with the increasing context
length.
We are adding distractors.
We are adding irrelevant content.
We are changing the, you know, place where the needle stays and all of that.
How do we understand?
The Helsinki is available in the data for your question.
If it's that.
Yeah.
For the people asking for a repeat, let me just do it quickly.
Okay.
Here we are.
## [23:00]
So yeah.
We, okay.
So to evaluate, we basically came across something called as needle in the haystack, which contains
two things.
One is a needle.
The other is a haystack.
Needle is the answer we want to the question we are asking.
The haystack is all the irrelevant, irrelevant context that is being passed along.
Plus the distractors that are being passed along.
Now, chroma team said that, okay, this is irrelevant.
Cause this is just checking, you know, the retrieval capability of LLM and it's not actually
checking their capability of, if they will be able to, you know, then realize that a large
## [23:30]
scale or large amount of tokens.
Why is that?
Because all the questions in the needle in the haystack was a simple retrieval.
If you just search for the similar words from the, you know, question, you will be able
to, you will be able to find the answer for it.
But they said for questions like what character has been to Helsinki?
The model needs to first, cause there's no direct answer to this, right?
It first needs to make sure and understand from the whole storybook or the, whatever the
book it is that, okay, there exists a character named Yuki, which lives in Chiasma museum,
which lives next to the museum.
And that museum is situated in Helsinki from all these different steps.
Now it will be able to answer that question.
And that is the correct needle.
But in the earlier needle in the haystack, you can say versions, this was not the case.
## [24:00]
So now it is now this improved needle in the haystack.
It is also evaluating your semantic retrieval and not just your similar word retrieval.
That is the thing they noticed and they built up a different dataset for it.
Now, how do you test it?
Let's see.
The goal they have is to test that.
Okay.
What are these different models behaving like when I increase the token length?
So first of all, our goal is to increase token length.
So we go from 1, 10, 100, 1000, 10,000.
And, you know, we increase the number of context, number of pages, but our goal is the same.
We have to find the needle for the same questions.
You know, it gets shuffled here and there, but the needle stays the same for the same questions.
## [24:30]
And that is how at every page, at every context window, they basically assess that.
Okay.
Was the model able to find with this much context?
Was the model able to find with this much, this much, this much.
And as it goes on, it basically gets better.
It basically tells them that, okay, with the increasing size.
If we say, see this, with the increasing size, you know, the score goes down.
They're not able to retrieve as much as they were able to at, you know, minimal context.
And that is what basically tells us that, okay, there exists this limitations of LLM that you need to understand.
Right?
Because if you don't understand, you think that every token is, you know, weighted effectively the same.
## [25:00]
So you just build a system that is based on that principle.
But that principle is flawed, right?
Because we have the experiment result here.
And that is a difference between, you know, building a better and, you know, an excellent context engineering system.
Now, do we understand this quick opening up of the chat?
Yeah.
Cool.
Yeah.
I'll share the link to this as well.
I just recapped it.
So you can, you know, go back and listen after in the recording, but I've already gone over this thing for two times.
## [25:30]
I guess I'll paste this here for anyone.
Cool.
Now let's go back to the slides.
The 10,000 token is not treated as the same.
This is the thing that we learned, you know, from chroma research.
And yeah, then we understood that.
Okay.
How does that happen?
And all those things, how does, yeah, same thing.
We understood the, we have discussed this, the distractors.
These are the things that, you know, things, the, the other things that, you know, looks like they have the answer, but are not in the case.
## [26:00]
We see that the distractor, the question was the advice I got from my classmate while the distractor was, you know, the advice I got from my college professors, because these are very coherently same.
The model might get, you know, confused and hallucinated between them that.
Okay.
Oh, this, this, this looks very similar.
This might be the answer.
Let me use this in the context and, you know, finally answer the user.
So that is a distractor problem.
Now, yeah.
Naive rag.
So we have built up a basic rag.
Yeah.
Next question is pretty important.
So let's look this.
Yeah.
Go through this slide.
Naive rag was a production.
Reality, nothing fancy.
So we have a query we embedded.
Now for this embedded query, we search over our chunks and find the top key chunks.
## [26:30]
Based on these top key chunks, we then answer the user, whatever that is.
So that is the naive rag that we learned last time.
But with that, we learned more stuff like, right?
Like semantical retrieval, keyword retrieval, re-ranking and summarization and all of that.
Those are improvements that we've already done.
We'll see and have a look at them again.
And yeah.
Right.
And yeah, these are the challenges we might face that.
Okay.
Top key chunks might go very big in the token brand.
And you know, that whole contextual problem.
Now, my question to you guys is a very fun question is, right?
Does chat ZPD use rag?
It knows from your past information that you are, your name is this, this, this.
If you have shared it, you stay here and this is what you do and all of that.
## [27:00]
This is the type of questions you ask and all of that.
Does chat ZPD have rag?
Most people, let's just do a poll.
No one.
Let me just do a quick poll.
80% is yes.
70% is yes.
30% is no.
The answer is.
What is the answer?
## [27:30]
Let's just go.
Oh, wait, where is the information?
Yeah.
Let's go back here and continue.
So, yeah.
Does chat.
Yeah.
Uses rag.
The answer.
The answer.
The answer.
The answer.
Is it?
The answer.
The answer.
Is it?
Is it?
No.
## [28:00]
Chat ZPD does not use rag.
That is the answer.
Let me look at a few messages because the poll was completely, you know, on the other side,
people were saying, yes, it uses, but it does not.
We'll go what it uses and what does this, what does that look like?
But yeah.
Anything in the chat.
Yeah.
We'll see what it does instead of it.
They think, yeah.
They use some kind of memory.
We'll see.
Yeah.
Cool.
So, yeah.
They basically maintain a memory, but it does not use rag.
## [28:30]
Rag basically means, you know, maintaining a vector database, doing vector retrieval.
And that is an overhead, which ChatGPT or open air doesn't want to do.
And hence they doesn't do it.
So let's see what they do instead.
I'm going back to the slides.
So yeah.
ChatGPT remembers past conversation using rag over chat.
This is the common assumptions that, okay, they store all their past information, past
## [29:00]
chats into a vector database.
And from those vector databases based on user query, it goes on and, you know, find relevant
stuff, but that is not the case.
Let's see.
It, this is, uh, uh, you can say reverse engineering or, you know, backtracking someone did.
And this is what we found out.
ChatGPT stores, uh, ChatGPT has a memory architecture and it has four layers.
One is the session metadata, which has, you know, your device, what location is, you know,
your IP, what subscription you have, how much usage you have and all of that.
## [29:30]
And that is injected as soon as you start a new session.
The second is basically, if you go back, one is session metadata.
Second is explicit facts.
Let's zoom in on this.
What is this explicit facts?
It is more over a facts.md.
So they store or they, you know, maintain a facts.md.
Now let's look what this facts.md looks like.
It is basically just a mark one file, which contains all the things that you have explicitly defined it.
Your name, your job, what you, uh, name, job, age, et cetera.
Interests.
Habits.
And all these things.
So ChatGPT maintains this instead of the vector and all those databases.
They maintain a simple facts.md that, okay.
First of all, as soon as the session starts, let me pass in the user's message.
## [30:00]
Okay.
Okay.
Now let's look what this facts.md looks like.
Now let's look what this facts.md looks like.
It is basically just a mark one file, which contains all the things that you have explicitly defined it, your name, your job, what you, uh, name, job, age, et cetera.
So this is the second layer.
Third layer is the conversation summaries.
Okay.
Okay.
So let's look at the facts.md.
Okay.
So let's look at the facts.md.
Okay.
So let's look at the facts.md.
Okay.
So let's look at the facts.md.
Okay.
So let's look at the facts.md.
Okay.
So let's look at the facts.md.
Okay.
So let's look at the facts.md.
Okay.
So let's look at the facts.md.
## [30:30]
Okay.
So let's look at the facts.md.
Okay.
So let's look at the facts.md.
Okay.
So let's look at the facts.md.
Okay.
Third layer is the conversation summaries.
For the last 15 to 20 chats that you have had with ChatGPT, it makes a summary of it.
And that is passed along at new session.
And then there's, you know, your chat window, current chat context.
Okay.
There's a sliding context that, okay.
As your chat grows, this chat is always passed to your ChatGPT.
And this is basically what ChatGPT's memory architecture looks like.
## [31:00]
No embeddings, no vector search, no vector retrieval, anything like, nothing like that.
And this is how it happens.
Right.
It is very obvious to do this, right?
Because they do not want to maintain a RAC database or vector database.
And this facts.md is for most of the users or for every users is small enough.
And you know, it's very, not, it's not very large to basically be, it is very token efficient.
And that is why they go with it.
Okay.
These are very, the number of tokens in all these four layers are not much.
And these are the things we need.
That is a trade-off we can take and not maintain a vector database.
Any questions here?
Opening up chat.
## [31:30]
Then how does ChatGPT deals with our uploaded PDF?
Those PDFs are parsed.
And yeah, when you upload a PDF, PDF gets parsed.
And that is exact as well parsed into.
There's no RAC happening over your PDF.
Cost effective, data effective, storage effective, multiple reasons.
So it's a trade-off, right?
Sir, then why we use RAC?
There are use cases for you to use RAC, right?
Many companies are not using RAC and they have made that trade-off.
But if you think about companies like Harvey, which is a legal company, right?
And deals with a lot of minute legal details.
They do need, since you know, every, we can work, ChatGPT can work with summaries of the
50, last 50 chat sessions, right?
Harvey cannot.
The court hearings or whatever the trials may look very familiar.
You know, last 15 may look very familiar.
All might have different, you know, different, you know, different, you know, different,
you know, different things, you know, different things.
Right?
So that's the thing.
So that's what we're talking about.
Okay.
Okay.
And that is where, you know, this trade-off comes that you have to first understand.
## [32:00]
Okay.
What, what is happening?
Does company like Failure?
Failure has nothing to do with RAC.
Yeah.
Where the data is, you know, very, it might, where the data is not summarizable, right?
You can not summarize legal cases or, you know, hospital data and everything.
And these things are generally treated in the RAC category.
## [32:30]
Got it.
I'll share all these, you know, links that have taken in this class.
And you can read more on the context route or, you know, vectorless RAC.
And where is it?
It's yeah.
And all of those things.
Yeah.
Yeah.
Chattoply, Anthropic, same.
They maintain your memory.md.
And based on that, they do it.
Session data is basically, you know, from entry from the API that, okay, this user is,
this is his IP.
This is the, from the backend that, okay, as you purchase any plan or not.
And yeah.
We'll talk about that later.
This, I mean, the discussion, we'll have a discussion, right?
## [33:00]
On cloud code, codex versus cursor, but that will be at the end of this RAC kind of thing.
Okay.
Now we have RAC that we improved RAC.
This is vectorless RAC.
This is recursive language models that we are going to learn.
RLM.
RLM is very, very new thing.
Not getting currently introduced, very recently introduced last month.
And that is something you would have fun learning.
But yeah, post that, we'll have the discussion that, okay, now that we understand everything,
that looks at what these systems are doing.
I mean, yeah, those Postgres instances are your simple databases.
They are not vector databases.
And those, you need, these sets need somewhere to live right.
## [33:30]
And that is where the chat lives.
There's no vector embeddings there.
Recursive language model.
We'll get there, but yeah, let's complete today's class.
And then we, you know, we can continue it.
Yeah.
Turning off chat for now.
So this is what chat GPT's memory architecture look like.
This is not RAC.
You know, as written that, okay.
Most developers or most people assume it is a RAC over all the previous chats.
That is not the case.
And we understood that.
Why is it not the case?
Why have they made this trade off?
And it works well for us, right?
Making RAC.
Yeah.
This is something generic that, yeah.
If you make better retrieval, do better chunking and do better generation,
## [34:00]
then you have a better RAC.
We have learned about this net.
Okay.
What is hybrid search?
Hybrid search is a mix of keyword search and semantic search.
Semantic search is what we do our vectors.
Keyword search is the BM25 search, right?
We have done this in the previous class.
The ranking is this crucial thing that we've done.
This is basically like a second pass, right?
To whatever you have done.
So stage one is simple retrieval from your BM25 for you.
You can say semantic retrieval that okay.
Retrieve to 100.
So you retrieve 100 to 500 candidates, right?
And then in the second step is when you take personal interviews
and decide that, okay, from these hundred, from these 50,
## [34:30]
these are the two people I want to hire.
And you can say that this is a two stage pipeline similar to most interviews
that you have two stage, multi stage pipelines.
Let me just quit WhatsApp for a second.
But yeah, we understand ranking, re-ranking.
Why is it better?
Why does it help?
Why does it make the answers better?
Now, the next thing is query transformation.
Let's first look.
I think this is something we'll just be able to understand why the slides,
we might not even to go anywhere.
So the problem is user is dumb.
Whenever you're building anything for a user,
you have to assume that if you get into a company and you know,
## [35:00]
work there, always work with the principle that user is dumb.
They might ask you anything.
They can do anything with your system.
You have to be ready for every, every case or every edge case.
And you know, do better as the product scales and all of this.
And that is the main idea here that user, imagine you build a React system.
So you have to consider the thing that user is dumb.
It can ask you any query.
It might ask you a query, which is not, you know, exactly findable.
Or even if you embed in search,
or it might not give you the best top key results.
So people realize this in the rag industry as well,
that, okay, we might have the query we get from the user might not be very good.
So what do we do?
## [35:30]
So here comes query hydrate, query transformation or hide.
What it does is it basically generates a fake answer.
So you, a user, user ask a question.
First step, first thing that happened is LLM generate a fake answer to the user's query.
That imagine user, a user, a user ask a question.
Like what is the fix to this error?
No, this is a bad query.
Why is this a bad query?
First of all, if user asks what, imagine they're working on some code base and they ask,
what is the fix for this?
## [36:00]
Why is this a bad query?
Let me open chat.
Why is this a bad query?
Yeah.
Not enough info.
Imagine if, even if, even if we pass the code he's currently working on or the code base,
even the full code base he's working on in that.
Yeah.
Vague.
Yeah, that's correct.
Vague.
Less, correct.
Less, less info vague.
And that is the correct answer that.
Okay.
Imagine you are dealing with something, name, some name error, instead of asking a better query,
which will be like, you know, how do I fix this name error?
## [36:30]
He asked, how do I fix this?
And that is, you know, what?
I meant by saying that user can be dumb and he can ask anything.
You have to assume that.
And that is where this whole process of query transformation comes.
So first thing we do is that, okay, what is the fix to this?
And we have the code that he's working on.
We generate a hypothetical answer that.
Okay.
These are the things that can go wrong, wrong, wrong, wrong.
And that is the first step.
Now this fake answer is treated as query.
This fake answer is then transformed into embeddings.
And now this embeddings is used to search over the relevant answer.
So relevant documents for the code basis and everything.
What happened here?
Why does it help that?
Now the hypothetical answer might contain that.
Okay.
This can be called to do runtime error, name errors.
## [37:00]
And now we have somewhat more idea that, okay, what kind of fixes do I need to look?
I need to look for runtime fixes, name error fixes.
Since these are the things that this is the code users working on.
These, this is the, these are the types of errors it can face.
Let me do a quick search now based on the document that, okay, what, what, what we can do.
And then, yeah, now this helps.
So we transformed the query in a way that we generated a hypothetical answer to it.
And based on that hypothetical or fake answer, we now search the vector database for the correct documents.
And from the correct documents, now they're giving the users a better answer.
So it's like searching an answer to find an answer.
Right.
And that, that is when that is, that has solved a lot of questions.
## [37:30]
And now it's very common across all the React systems.
Do we understand it?
Yes or no?
Doing a quick poll.
Cool.
For the people who don't understand it.
Let me open up chat quickly.
Yeah.
Yeah.
Generalized answer, fake answer.
I mean, I mean, I said hypothetically.
I don't know.
I don't know.
I don't know.
Doing a quick poll.
Cool.
For the people who don't understand it.
Let me open up chat quickly.
Let me open up chat quickly.
Yeah.
Yeah.
Generalized answer, fake answer.
Yeah.
Yeah.
Generalized answer, fake answer.
I mean, I said hypothetically.
I don't know.
Yeah.
## [38:00]
I don't know.
I don't know.
I don't know.
It's a fake answer.
I mean, I said hypothetical answer.
And hypothetical answer is a generalized answer.
So first of all, based on that question, generate a hypothetical answer.
And then you search based, search the document based on that hypothetical answer.
Okay.
I mean, an example can be.
Yeah.
Yeah.
Yeah.
Something like the question can be what bad, bad query.
Example.
Bad query.
What's the fix?
Good query.
How do I fix this name?
Right.
So users, user will definitely ask what's the fix without giving us, getting more into the
## [38:30]
detail, but a good query would look like how do I fix this name error.
But now what we do is we basically take this bad query.
Let me just throw it for better purposes.
We take this bad query.
We transform it and basically make a hypothetical answer, which will be like, the fixes for this.
Name fixes, dry catch, etc, etc, etc.
So we transform the query and basically generate it in a hypothetical answer or you can say a generalized
answer.
Now this hypothetical answer.
So let me just throw it for better purposes.
Name error.
But now what we do is we basically take this bad query.
Let me just throw it for better purposes.
## [39:00]
We take this bad query.
We transform it.
And basically make a hypothetical answer, which will be like, the fixes for this.
Name fixes.
Dry catch.
Etc.
Etc.
Etc.
So we transform the query and basically generate it in a hypothetical answer or you can say a generalized
answer.
It's then used to search over the documents, whatever the vector database we have.
And now we can see that.
Okay.
Now it will be able to find it.
Okay.
This can be a name error.
So how do I fix name error?
It might be written somewhere in the docs and it tells the user that answer.
## [39:30]
For this name error fix.
This is what you can do.
And this is basically how the transformation work.
Now do we get it?
It doesn't, it is not deciding that it is a good query or not for everything.
Now it is done.
If you use hide.
So you do it for all the queries.
You're not putting a check there that.
Okay.
Is it a good query or a bad query?
Is thinking transcript of ChatGPT DeepSeek a hypothetical answer?
No, no, no.
It's basically what it's exploring, how it's going through the context.
What the step it is currently taking.
What is it exploring currently?
And that is not a hypothetical answer.
## [40:00]
Yeah, it will give over at times, but it's okay.
The question is, do you want to take two, three seconds more?
Or do you want to give wrong answers?
What would you do?
Do you want to take one second more or give wrong answer to the user?
Wrong answers.
So you definitely don't want to give wrong answers to the user.
Right.
That is why the one second overhead is good.
Yeah.
We'll, we'll, we'll, we'll add our one second overhead.
I mean, yeah, that happens.
Ask user for more context.
That is the next slide.
## [40:30]
Going back to these slides.
I think it's stuck.
Just a second.
I have a message I guess.
Yeah.
So it was a message.
Yeah.
So yeah.
LLM generates a generalized hypothetical answer.
That hypothetical answer is now used over and converted to embeddings.
Then search over your documents in the vector database.
## [41:00]
And that is how you get a better answer.
Because yeah, the first principle is user is dumb.
And that is what it's solving.
Okay.
Now let's talk about graph reg.
People are interested in that.
What is graph reg?
As the name suggests, it's graph plus reg.
We already know reg, right?
We already know reg.
So what is this?
It is basically, we know that.
So what is graph reg?
It is basically relationships, but you can say reg with relationships.
This is the whole, you can say summarization of graph reg.
## [41:30]
So instead of passing information as it is light, we can have different stuff, right?
Alice.
Let's draw a better diagram.
This is a first node.
This is a second node for a graph.
This is a third node.
Let's say in this, the nodes represent entities.
Entities can be like name of a son, name of an organization.
Right?
Uh, Joan.
So nodes can be different entities in a graph.
What?
And these edges are the relationships between them.
## [42:00]
works at open AI Alice is wife of wife of John John is research head
## [42:30]
yeah we can remove this so you know we can construct a graph based on the information that user
passes us instead of storing them or that at a single or a separate vector db we use a graph
database for it what that graph database does is that okay it stores these different entities
in the node at the nodes and the relationships between the entities in the edges why does that
help or how does that help when you work with these relationships kind of tasks and you know
at snapchat my i have a friend at snapchat so they use graph right why do they use graph right because
in our social network kind of setting graphics makes a lot of sense you have a lot of information
## [43:00]
that you want the chatbot snapchat chatbot to answer that okay my friend is this this this how do i do
this do this do this and all of that that okay this is person a is connected to person b knows person c
sees their story the story is in london they are in london person a is in london so let me show them
you know whatever the same chatbot and all of that any questions in the chat yeah it can be
directional and undirectional depends on your use case no it's just a diagram to show you what it
looks like since it is not very much different than rag it is just rag same rag that we have
## [43:30]
learned but now with relationships and there's a way to store these relationships which is graph
another thing that we have heard people talking is raptor that is a research paper
i have for what is different form i forgot uh it is uh hi
this is a hierarchical based approach when enormous context comes in to the picture
## [44:00]
comma that's when a raptor makes sense what is that the raptor is basically an hierarchical approach
that you can take that okay even when the context when the context gets too large that
it is very big even for a rag system that's when that adapter comes in rector is basically
summarization actor summarizes first of all summarizes and then puts the info in categories
what are these categories they looks like you know different levels let me just do this here
## [44:30]
level one these are the information that is very important level two and so on very important
slightly important and all of at each case it is summarized even more and more and more right
so this is one level you know you can assume it like a tree that okay at the highest point is the
most important information level two level three level four and that is what raptor is so how does it
help at very big context that okay at every level context is summarized so you can track through you
## [45:00]
know different hierarchies that okay at this stage what happens and you basically have a table of
content that you can now go through and you know see what happens what is happening or not not very
much used in industry or the research application research paper mostly haven't seen it used somewhere
but yeah this is how it works just a quick look at the chat anything here
yeah even in level one side it can divide based on your complexity this is so what the idea behind
these things are they give you a generalized architecture now based on your approach or based
on your system you can decide that okay do i need multi-level hierarchy do i not yeah someone mentioned
## [45:30]
the full form recursive abstractive processing of re-organized retrieval so we are taking things
recursively that's very passive abstract is basically the summarization and pre-organized retrieval is
basically the hierarchical structure that we're talking about why we need raptor the same
reason when the context gets too big to even get you know pass through and chunk through and everything
importance of an information depends on the query don't really understand what that means but yeah
no no questions that's good but yeah very simple things nothing to worry about these are just recess
stuff things that happen raptor i haven't seen use anywhere graph lag is definitely used at social
## [46:00]
networks companies definitely i know personally used at uh snapchat yeah cool now let's go back to the
slides the vectorless frontier this is the page index we are on to page index now before that let me just
quickly take you through okay think about today i think yeah we don't have anything as such this context
flow thing is basically not working since the model i'm using is too big and it's able to answer but
for small model it will you know give you better results these are the keywords basis that we did in
## [46:30]
the last class the hybrid says that we did in the last class re-ranking that we did in the last class
this is the height right and this is how it works at first we ask write a short factual paragraph that
would answer this question don't say you don't know question hypothetical yeah so first of all
answers the user answer uh generate a hypothetical answer and that use that answer to semantically search
yeah this is the page index the main thing you can say you the main thing you will look into this
collab for today let me just get some water and be back guys till then happy to answer some question if
you have any
## [47:00]
on every query it is created or it's it's created you create the hierarchy first
means closed used it in a lot don't understand that rag stores as vector raptor stores it revised yeah correct
where are that techniques used basically when you have to bring your and go back to the first class
but yeah let's now look at the vectorless frontier how our stuff or how do stuff how can we do this
## [47:30]
rag stuff without generating any vectors doing any maintaining any vector database or doing any vector
search so let's see in vector rag we are retrieving based on similarity so yeah that is the first thing
in page index we are retrieving on reasoning we'll see how that is happening
in vector rag the structure is destroyed by chunking cause we chunk and these chunk might you know with better
chunking methods and definitely have some structure in it but mostly the structure is destroyed across
those different element goals in page index that structure is preserved and the navigation is you know
only topk things are passed in vector rag but in page index it can you know take as much information
## [48:00]
as it can these are the results basically as you know a very simple rag the most basic rag
is at 54 percent and page index by default is at 99 percent so we'll see what happens
why structure beats chunking that's the main question because page index basically
provides us a very good structure while in rag we are doing chunking so let's see what happens
the retrieval is similarity based chunking based this is done natural section yeah
now all that we have to do for the end of the class is to understand what page index does how page
index does and basically what and how is it different so let's see first of all it's you can it's free
## [48:30]
tr i'm using it from creating an account pasting in an api key from page index installing page index
what it first of all takes in a pdf or any document you want so i downloaded this paper from you know
internet saved it in this path i downloaded this so it was this and this is downloaded now
i create a pie index sorry i created a page index client here with passing the api key i'm calling
the page index client and then submit document basically submitting the document and giving it
the part to the document so that document is submitted now it process my documents and generates a tree
## [49:00]
let's write it
mm-hmm page index takes in your document generates a tree cool that is the first thing that we learned
going back to the collab it generates a tree this is what the tree looks like that okay for my
document this is the tree that okay this is doc id the status is completed let's see so if you open up
## [49:30]
any research paper this is what it looks like it has an abstract then it says section one section two
and all of like that so see what it has done it has created that okay first there's an abstract this is
the node id this is the page index that is first page index is this the whole whatever text is available
there and then there's introduction then there's part second part third part fourth part and basically
this what page index did is it generated a tree like no basically a tree like structure so you can
basically you know traverse through the tree however you want so let's say i asked you the question based
on this paper what training methodology did they use for the reasoning model the paper describes two
## [50:00]
methodologies for the reasoning models first is deep seek r10 in this so they basically use two rl
approaches first was pure rl and second was you know semi rl in which they trained a general model
first and then did the rl but on one they just did only pure rl cool it answered that question what
benchmark did they use to evaluate okay they use these mmluc well gpqa and all of these what does their
approach compare to open io1 uses novel pure research idea they use grpo and that was the basically the
main idea that was you know comparing to open io1 and it has answered everything correctly so let's speak
## [50:30]
behind the curtain to see what's happening so i asked the question what reward signal did they use during rl
training rl training rlm sorry lm reasoning auditory what happens is as soon as i ask a question
instead of searching the whole docs
it searches
for the relevant section
## [51:00]
how it does that how it does that is basically this is the question okay before that
from its toc table of content or you can say index imagine i give you a mathematics book or any book
and i ask you what is this okay what does this integration mean or what integration means imagine
it's a math book what would you do instead of going through every page and you know checking checking
checking checking checking checking what would you do open question
## [51:30]
let me index correct you will look for the index we look for the index okay chapter 7 talks about
integration and 1.1 in chapter 7.1 subsection 7.1 is what it talks about
prompt toc find relevant section
find subsection
cool it does these things so first of all as soon i ask a question it does not search the whole docs and
## [52:00]
goes to the table of content that okay i want to search this let me look at the index let me find
the relevant thing okay let me check now it gives us that okay these are the relevant chapters you can
look into let me go and look into the these now what if it doesn't find it comes back to the stage that
okay i was not able to find that information in that chapter let me look if there's other matching or
relevant section where i can find it and then this goes on and back until it finds the answer but
this is much more better because now lm can directly reason that okay these are the chapters
these are the subsection this is the question that you are asked this chapter or the subsection
most likely answer this let me go and look if not i'll look at another subsection and that is
## [52:30]
basically what happens you ask it a question it reads the toc it select a section extract the information
from it based on that information it checks that okay is this information enough for me to answer
the user question if the information is enough it answers the user question if the information is not enough
if the information is not enough it goes back to the table of contents and start searching
this is what happens now if you go back to the collab that okay to find the information about
reward signal i would look at the following sections it tells that okay i would look at these
## [53:00]
three sections one is the method section second is the experiment section and third is the any
section that is titled as reward reward or rl framework and then step one analyze what's available
the provided tree shows only abstract zero zero zero and one zero zero one these sections provide high
level overview but lack technical step two identify where reward signal typically appears reward signal
are a core component so it appears somewhere in between formulate and yeah it goes on and such this
is exactly what page index does in the neighborhood llm reads the tree and reasons about where to look
only those specific pages get sent to the answer then ratio i think this is irrelevant here
so yeah it look at the you know this is what the tree looks like that okay and there's no idea financial
## [53:30]
security start index and index and everything so in our case that we looked at i will look at these
three sections i will look at the integration chapter and the integration chapter i'll only look at the
introduction to integration and that is most possibly where i will find the answer to what is integration
and that is very human-like right you don't need any vector you don't need any similarity you just
need an llm you just need a structure you just need a loop where it can go and check in if not it can
come back this is like an agent so we have page index agent and that is basically what i've defined
doing basically an llm plus page index is a page index agent because it already has the loop that okay if not
## [54:00]
the correct answer go back and search the toc cool do we understand this let me open up questions
quickly chat quickly yeah researching is faster reduce context make it much more accurate can see
reference and a lot of stuff any questions it creates index it basically yeah goes through generates a tree
of the whole document that tree is given different node ids and that is basically your toc i mean at the
end it is only sending the signal or the chunk that is the most relevant so it doesn't need to care about
## [54:30]
of filtering the incorrect data so why use other rag ever we can always use index correct most people
know that's it i've already talked about what it uses but yeah i've already so basically many companies
are shifting over to page index because yeah that makes a lot much sense but still rag still is a very
big application in enterprises as i've already talked about it okay there are some cases where we don't
want to you know play with lives play with people lives and you know all these crucial matters which is where we want
100 accuracy not even 97 98 and that is where rag is still helpful you build a very very very accurate
rag pipeline and yeah it still happens that is i think yeah that is it for this class mostly
## [55:00]
the next thing is basically this recursive language model this is the i would say the hypest this is
the thing which is the most hyping right now people are just going crazy or it you might not see it but
internally in the research department or you know whatever research teams are working in all are very
integrated by the idea of recursive language models we'll see we'll see why it is very you know very
intuitive we'll you'll look at it and say oh this is very isn't this very common why wasn't this found
it early and it helps us to save context and everything one thing you have to do is basically
try graph rag you you already built a rag you just use a graph database instead of this right yeah you
## [55:30]
use graphs instead of this simple story so first of all try that the second thing you have to try is
you build a knife you build the best rag you can and you have the page index now compare that okay this is
the best rag system i built and this is the simple page index compare both of them do and yeah do 10 different
question c which answers the most accurately and based on that you will have your own evaluate okay
telling you that in your case is vector rag better or is page index better and then yeah we already
talked a lot about context engineering today these are the links to the things that i mentioned here
## [56:00]
right and yeah for rlm we'll continue rlm is basically a research paper that is now adopted by
different companies people are trying to train model even on rlm approach but yeah before that i'll open up
chat and now we are open to anything cool let me look at some questions rector and page index are
different yes yeah it does not summarize i'm not sure because it does not use page index as far as i'm
aware it uses merkle trees but we yeah it uses merkle trees for your code base yeah if there are too
many nodes one time group set tree and search yeah it will because based on simple tree so we first
## [56:30]
integrate the tree right and then look at the tocs and that are the kind of applications right which
differ that do i need page index or do i need simple rag not simple but yeah do i need page index or do i need
drag do i need to build my own record just page index is enough how do you know that you know that by
trial and error by different experiments for challenge four how will we score it create 10
questions right 10 20 questions you know the answers for them and that we will be able to test it
if you want to summarize the pdf is index the best not really i mean it's the best it looks like the
best but if it contains you know authentic information then sure but if it contains very minute details then
## [57:00]
no a task there are in the collab yeah tasks are there in the collab i'm like i'm making an agent that
find new jobs on linkedin and send to user can you suggest me a good way to search the linkedin just
make a search tool it queries the linkedin linkedin job section basically filter with the you ask the
user that okay all the filters that you want to put and you pass all those filters along with the search
tool that is it check out ap5 it's a scrapper yeah cool any other questions before we end this class
## [57:30]
yeah a few how to use all of this like it would be asked to abstract and basically in interviews
you'll be very good with the explanation that we have done in this class but if you want to explore
we have given some challenges that okay make a vector rag and then evaluate it you'll learn about
making a vector rag you'll learn about doing page index paging paging text is open source so you can
look at the code as well but yeah other than that you can learn about evaluations needle in the haystack
what did chromine grow how did they move i'm working on a project whose main job is to summarize a pdf create
content yeah i mean you can just do that by simply apis but yeah pass the pdf and yeah for the new
## [58:00]
section and they are mostly generic so it'll be good with index with index what you can do is with
each of the index you can create or you can add a small summary of that section and that would be
good enough for you yeah now we now it will be just rlm and then we'll be talking about the adgpd and
cursor how why cursor goes with multiple trees and all of that and why chatgpd is not chatgpd cloud code and
codex users no rag is still not over highly used in industries as i talk that when information is very
crucial you don't want any mistake right that is where rag is still happening innovative ideas to
## [58:30]
implement these in full stack i mean yeah people you have seen see someone is building a linkedin
search board he'll learn about building tools he'll learn about you know passing that to agent you
can add more complexity to it that okay not just that it will also look at users uh persons resume
persons github their contribution to open source or the work they have done based on that create better
filters even apply for them that okay this is the thing that you should apply for this with this job based
on your profile and all of that you can you know add on complexity as you want
that's all i mean is rag or inner class mostly yes yeah we'll be looking into things that are after
## [59:00]
like page index we have done we look into recursive language models but yeah someone mentioned about
onslaught we'll definitely call onslaught but yeah let's go step by step yeah i'll share the python
notebook the slides and everything cool with that i think yeah no other questions cool guys i guess there's a
if i start up with recently good yeah cool yeah okay guys good night bye-bye i'll see you in the next class
thanks for that bye-bye good night
