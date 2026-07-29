# Week 9 - AI&ML | RAG from the Ground Up - Part 1 | 13/03/2026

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
## [02:30]
Good evening.
Sorry, sorry, sorry for the demo.
We have a little bit of rescheduling and I think, yeah, in our late of class.
Yeah.
So we are late class today.
I mean, I was caught up in work.
Instead of web dev class, we're having a endless day because, yeah, Akira is busy somewhere else.
He's not able to take the class.
So instead of missing a session, we just reshifted it.
Recent discussions where the rag is needed.
I mean, yeah, ideally not today because today we are just going to build up what are rags, why are rags needed.
And I think in the later part, we'll discuss why, you know, cloud code codecs are not using rag.
## [03:00]
Well, cursor, if you say, is using rag and indexing a code base.
What are the trade-offs?
What are they doing?
What should you do for your agent?
So we'll discuss all of that.
Today we'll discuss more about how a rag will build up.
What's the problem?
What rag solves?
What is the basic pipeline for rag?
Right.
And then, you know, what are some common things you should keep in mind while doing?
Sound good.
Okay.
Okay.
I hope the audio is good.
Let me start recording.
Recording is started.
## [03:30]
Cool.
Let me share my screen.
Is my screen visible?
Just checking.
Cool.
I think, yeah, let's start.
I'll turn off the chat for now.
Cool.
Yeah.
So today's topic, as I think, yeah, title is already rag, which is, it stands for retrieval
augmented integration.
We'll, yeah, a general idea is build something like, okay, you have a prompt and you have a
language model.
And in between that, we have added something named as document.
## [04:00]
And yeah, this document store and retrieve document and post that, the response.
So other than just prompt and a language model, we now have one extra step.
And this extra step is basically what the whole thing is.
The whole rag thing is, which stands for retrieval augmented generation.
So basically we retrieved from something, we retrieved some data and are now using that
data to further generate using an LLM.
That is the basic idea of a rag system.
Let me see.
Yeah.
So before we start, or, you know, move into slides, we know about an LLM, right?
Yeah.
Let me make this a bit here so you can follow.
Yeah.
Yeah.
So, uh, is it starting here?
## [04:30]
Yeah.
We have an LLM.
Let's say the idea of rag emerges, you know, we studied the internals of LLM.
We studied how it is trained and you know how then that pain model is out.
And now when the pain model is out, it's no longer, you know, updating, it's no longer in
training.
It's just a static, you know, piece of weights that sitting in many servers and are just,
you know, your query is passed and they give the response.
So what is the problem here?
This LLM that is sitting in some server that is already trained is frozen, right?
It's frozen in time.
So it has all the data, which it was trained on, but let's say a model was trained a month
back, two months back, three months, or an year back.
So it might not have the data.
I mean, the latest data, right?
## [05:00]
That's the first problem.
Since it's frozen in time, it won't always have the latest data unless, you know, a new
release of the model comes.
It won't always have new data.
What's the second step?
It won't have anything that is either private or personal.
So the first problem is since LLM are trained on specific set of data and then that trained
model is used to serve you for your request.
So it basically tells you that this LLM, right?
## [05:30]
Whatever this LLM is, whatever model you are using is basically frozen in time.
It doesn't know.
It doesn't know.
## [06:00]
What happened after it was trained?
## [06:30]
Some libraries, new version came in, let's say, or some method of using an API change.
It does not know about that.
Why?
Because, you know, when it was trained, it has the data and those API documentation and
those, whatever documentation were based at that point of time.
Since now, some time has passed, some new things have came.
It has no, you know, no ability to use those things while answering.
So RAG basically is a solution to solve this thing.
That how can we make sure that even after, you know, a model has released for some time,
how can we make sure that we can use it for our data or, you know, for latest data?
Imagine if I'm building a company in legal tech, which is, you know, lawyers and dealing
with all the legal stuff.
All those data is very private, right?
## [07:00]
And all these big companies like Harvey, Harvey is one example.
There's another example.
I forgot.
So companies like Harvey, they have, you know, a lot of, they hire, they hire a lot of lawyers.
And what there is lawyers, basically making personal, private data.
So basically Harvey has a lot of lawyers or a lot of these attorneys.
Why?
Because they want the most precise data for a case so that that data can be, you know,
passed in the RAG pipeline.
And then their LLM, whichever LLM they are using, can query this, can use this data,
which they have made using human experts, right?
These, you can say human experts data.
## [07:30]
So they do this in order that, okay, now I've hired the best people out there.
I've given them tasks to generate or, you know, make the best data for a legal case.
You know, make sure nothing is correct or make sure nothing is wrong.
And basically after this data is built up, they use this, several thousand documents,
many, many thousands of these documents they have in their database or wherever they have
the store.
And from there, they have built up this RAG system.
Because why?
Because the LLM they are using does not have information about this data, which
they have just made, because it does not have anything access to their private data,
personal data, or the new data that is released after it.
So this is the problem that RAG solves.
## [08:00]
Let me open up chat quickly.
I will go in chat.
Is it open?
RAG?
Okay.
RAG.
RAG stands for retrieval augmented generation.
RAG is a technique in which, okay, we understood LLMs, right?
How do, how do they work and how are they trained, right?
When training happens, right?
We have a set of training data and this data is something we train our LLM on.
## [08:30]
Imagine I trained my LLM two months back, right?
Two months back.
I trained my LLM.
Two months back, I trained my LLM.
Now the same LLM won't make much sense.
I mean, it would make a lot of sense in a lot of things, but imagine in current times,
let's say what happened, an API name changed, or what can happen, an API name changed, or
some API had died, some new way of calling a function came in.
## [09:00]
Imagine these things happen from two months when the model was trained.
And now some of these things have happened.
This LLM of mine won't have, you know, any information that, oh, these things are changed unless we give it this information.
How will you give it this information is that, okay, let me ask you, you have some information that you want to pass the LLM.
Prompt, correct, correct, prompt, you will pass it in the prompt.
That's the exact same, same thing that's going to happen.
## [09:30]
This info will be passed into the prompt, and this is one of the core reasons, you know, when to use RAG and when to not use RAG.
It starts from very basic things, that if you understand this very basic principle, you can easily understand when to use RAG.
If the information that changed is less, no need of RAG, if you have thousands of docs, text, whatever, RAG kind of makes sense.
## [10:00]
So this is the basic principle that, okay, if you have some information that changed, let's say specificity and API name change, and that's the only thing that has happened.
Since you can pass this very small information in the prompt, better do that in building a RAG system.
This is very small information, this won't have much, you know, this won't stress the context window too much, and you can easily pass this LLM won't get confused, since all these are very different kind of things.
And even if you just pass them in the prompt, they'll work the best, and doing RAG for them is basically a bad choice, since it's not giving you anything extra and you have to build a whole lot of system for it.
But imagine if you have thousands of documents, and each of those documents looks very similar to each other, but are very different.
## [10:30]
Imagine there's like two very similar legal cases, both cases can be, you know, can be looking like they are very similar.
But when you go into deep intricacies of it, you will find out that okay, this is very minutely different from this, that's why a different judgment was passed for this case, and a different judgment was passed
For such cases, for basically to handle these very complex cases, in which there's a very high similarity for some point, and then suddenly the similarity goes out, to handle such cases, you can not just rely on prompt, right, because it can either look up and basically forget those information, or hallucinate, since it might see that both of these are very close to each other, they must be seeing the same judgments we passed.
But when we checked out that, oh, different judgment were passed for case A and case B, and that's how we have to build a RAC, that okay, it has to very minutely identify that, oh, what happened in this, why are even there two different documents, if they are the same thing, and based on these different things, we basically build up a RAC system, which is able to solve these kinds of problems, and can give you very precise results, even on the very big data set, or even in 1000s or 10,000s of documents, do you understand now?
## [11:00]
Yeah, we'll discuss on RAC starts hallucination and all of that.
## [11:30]
Yeah, I mean, whatever model you are using, at the end, you will hit that endpoint, and yeah, that is not, so these companies either use their own LLM, which they have, you know, fine tuned or open source, or they have, basically a close, whenever they start using a complete model, let's say they are using OpenAI, so they have a very detailed close, I mean, imagine, Harvey's itself a legal company solving legal stuff, so it always have a close that data that I pass will never be used for any training, or it will not be used anywhere outside of us.
And they basically have a contract with both OpenAI and Harvey's science, and that is how they make a relationship.
I mean, you can use any framework, it doesn't matter.
## [12:00]
Cool, so this is the basic principle, that okay, we have an LLM, that LLM is phased in time.
How can we pass it new information? By giving it access to these new information, basically passing them into the prompt.
Now, RAC is more than just passing them into the prompt.
When the documents are like 10,000, 100,000, at the scale, it's not very simple to just pass it, because first, the model does not have that much context, second, it will hallucinate, even if we can pass it.
Third, we have to, you know, why even pass unsimilar or dissimilar data to a query, when we can, you know, pass very similar, very precise data.
So RAC will basically solve all of these, it will basically find out that, okay, what is the piece of information from these 10,000 different docs that I need to share for this, with this particular question that the user is asking me.
## [12:30]
That is basically what RAC will do.
Looking at here, so LLMs are frozen in time, LLM only know what was in their training data, they lack awareness, or basically anything recent that has happened.
Again, they have no private knowledge, they don't know about your slack message, they don't know about internal docs.
Imagine if I ask ChatGPD right now that, who asked the most question in the last class of AIML in bootcamp 1.0, it will not be able to answer because it does not have access to this information, right?
Same thing.
And the other part, the other worst part of LLMs is, is that it won't, it hallucinates very bad, as written in the third point, the confident hallucination.
## [13:00]
This is basically like, it knows only its training data, but it will, you know, tell you like, oh, this is the correct answer for it, even if it doesn't have any context.
And that is seen a lot with these LLMs.
And this, there are, you know, multiple steps that you take to make sure that it is never hallucinating.
And if it is hallucinating, it's never hallucinating confidently.
So these are some things that, you know, RAC kind of solves.
And basically these were the problems because of which RAC came into the picture.
So you have LLM that is frozen in time to pass it the decent information, the new information.
You have some, you know, database or some chunk of documents that contain those information.
Now you pass this information in some manner to the LLM so that it gets the most relevant, most similar kind of information for the certain prompt.
## [13:30]
No, local, yeah, correct. Local, local LLMs have private data.
No, none of the LLMs have private data, but if you fine tune it on your private data, then yeah, it would have the fine private data.
Okay. So yeah, how RAC work is basically, you have a user that basically ask a query or a prompt, you can say.
## [14:00]
We retrieve the similar docs plus LLM user prompt plus these docs response.
This is if you define the RAC pipeline very, you know, simplified way that, okay, a user asks a prompt.
If there are similar documents related to that prompt, those are fetched and passed into the prompt with the user prompt.
And basically LLM then gives you a final answer.
## [14:30]
I do understand the concept, but how should we cope up with writing their implementation?
I mean, I explained that in the last class that, okay, if I have to implement something like this, I will think that, what do I need?
Okay, I need this. I make this. I need this. I make this. I then join them.
I mean, it's more about understanding the concept than understanding how, I mean, you should know how to implement, you should practice that.
But yeah, don't we first convert the query into, I mean, we'll get into it, but I'm just defining what the basic pipeline looks like.
We'll get into the details of it in a bit that, okay, there's something known as vector embeddings.
We already have discussed embeddings when we were, you know, discussing about internals of model and that will basically help us here and kind of ease out the process.
## [15:00]
So the RAG workflow is something like this. There's a user question we retrieve, we pass it with the prompt and then generate the answer.
We have already defined this when, when you have, you know, small database, very less data.
It doesn't matter if you use RAG. I mean, you should not use RAG in that cases.
And if you know that, okay, these are very 10,000 different documents, very much sure that these are not any training data of LLM.
I need to make RAG. And then there's also a concept of fine tuning it.
What if I just fine tune a local LLM or any model with my private data? What are the nuances of that?
When should I do that? When should I not? So we'll also take that in order.
## [15:30]
I mean, the general idea is that it's basically your decision at the end, fine tuning, right?
You basically use that lot of data.
You can also use fine tuning for that, but need to retrain every time new data comes in, just add new data.
## [16:00]
So you use both of these when you have a lot of data or you want the model, you want model to generally be better at a certain scale.
So if there's a lot of data and if you want the model to be especially very, you know, precise or very better at a certain scale, fine tuning is the option to go for it.
But with fine tuning, there comes a point that, okay, whenever there's new data, whenever there's something you want to add to the LLM, you would have to redo the fine tuning of the whole model.
## [16:30]
And yeah, basically that's a headache kind of, but in case of RAG, you can just add that new information into the database.
And yeah, RAG will pick it up and it will do whatever it does.
And then, yeah, basically these two, three things come that either you pass it directly in the prompt or you use RAG or you use fine tuning.
Yeah.
Cool.
Yeah.
So context window, basically passing into the prompt, are they fine tuning as a RAG?
We are discussing RAG today.
I mean, yeah, in fine tuning, there's different methods of fine tuning that.
Okay.
How do we fine tune a small model?
What libraries to use?
What technique to use?
What are those techniques?
But we are not discussing fine tuning today.
We are discussing RAG.
## [17:00]
Now we'll discuss each part of RAG pipeline.
There's like ingestion, then there's removal.
In later parts, there comes a re-ranker and then combining everything, basically seeing what a full pipeline for RAG looks like.
Then yeah, that part.
And in the second class, into the second part of this class, which will be next week, we'll discuss different types of RAG.
There's like graph RAG, there's like Raptor.
There's very new stuff that's been happening to the RAG, I would say research side.
So we'll discuss all of that.
Then we'll discuss why cloud code or codex does not use RAG, but cursor uses RAG.
You know, what are the downsides?
What are the upsides?
What are they doing good in?
What are they doing bad in?
So the first part of the RAG pipeline, I would write it here, is ingestion.
## [17:30]
Ingestion, as the name suggests, basically passing in your data.
As the name suggests, ingestion means passing in your data.
So whatever data we want our system to basically build a RAG system on, we'll first have to, you know, bring the data, correct the data, and then basically start the whole pipeline of ingesting and retrieval, then yeah, whatever you do.
So first thing is basically, part one is document loading and parsing.
So first of all, whatever documents you have, we have to load them and parse them.
Now, what is the, what are the poems you can think of here?
## [18:00]
Let me open chat.
Yeah, I'll close it.
Is it RAG dependent in Langchain or can it, you can do it without any libraries also?
False, wrong information, large context, low, large data, context size, fast, so much data.
Cool, cool, cool.
Yeah, a lot of different answer, we'll see.
So yeah, first of the thing is that, you know, imagine if you are passing it a lot of PDFs, right?
They might have, they might have tables, images, et cetera, et cetera, graphs, you know, whatnot.
## [18:30]
Do you think a simple PDF parser can just parse this information?
Simple parser fails here.
It won't be able to parse images or graphs or tables, because those things are meant for human to read them easily.
They're not designed for machines, right?
So that is the first problem we feel.
Then what else we see in the slides?
Yeah.
If, imagine if you're dealing with HTML, then, oh, now the data is very well structured, but it's too much.
Like, you know, HTML becomes too vague and et cetera, et cetera.
It becomes slow, context window increases.
## [19:00]
You cannot just parse anything.
You have to make sure that, you know, data you are passing is actually good.
Cause the principle of garbage in, garbage out still follows here.
That if you pass it the, if you pass it bad data, then, oh, then you cannot wonder that I pass it all the data.
And now why am I not getting the results?
You have to make sure that, oh, you handle the cases of images, you handle the cases of table and all of these stuff.
You handle, you know, how vague information is of stuff like HTML, XML, or these different things are, you know, passed on to the model.
So first step is this, that, okay, you have to make sure that the data is in the very right format.
## [19:30]
You have passed everything correctly.
And that's the only way you can, you know, go ahead.
I have given us structure or basically an image here.
Imagine you have a book.
So this is basically how you do this chapter one and the section of it.
Then there's first paragraph.
So this is how you structure or pass something.
And this is just an example of it.
I mean, I have listed some tools that, okay, there's these tools, which solve these of your problems.
And you can, you know, try these tools out and see what do they offer and not.
But yeah, the first point is of ever building a rag system is making sure of your data.
That is the, you know, Holy grail of this thing.
## [20:00]
That is the first part in addition.
Cool.
Now the second part is chunking.
I'll write it here.
As a name physicist, we chunk these data.
Basically whatever information we are passed with.
Imagine we are passed with 10,000 different books or thousand different books.
We do not pass it as it is, right?
Because at the end we have to make embeddings out of these.
Imagine I take entire book and just make a single vector embedding of it.
I'll put an example here.
I take a thousand page book.
## [20:30]
Convert it.
Convert it to a vector.
So this is how we do, right?
Whatever information we have, we converted it to vector.
But what have I written here?
Imagine I have a thousand page book and there's thousands of these books.
Right?
For one book, I make one vector.
For another book, I make another vector.
And for 10,000 books, I'll make 10,000 vectors.
Do you think this approach is correct?
Or this is the way we should do it.
That, okay.
You have a thousand page or 2,000 page book.
First of all, you convert into a vector.
Is that the correct thing?
Let me open up chat quickly.
## [21:00]
No, no, no.
Correct.
Correct.
Yeah.
Why not?
Someone asked.
Why?
Why?
This is wrong.
Because this vector need to then compress a whole load of information into a single vector.
First is this problem that our vector will be very compressed out.
And it might not have anything, you know, anything making sense.
Cause it's just one vector for entire book.
## [21:30]
It does not know that.
Okay.
For section one, this is very specific thing that happened.
For chapter two, there's something very specific that happened.
That's first thing.
Now, imagine someone asked a question that is just asking something about a chapter two.
In that case, it does not know cause we have a single vector.
So whole vector gets passed.
What that correlates to?
Basically whole book being, being passed.
So this is what it correlates to, right?
That, okay.
You just have a single vector for entire book.
Imagine if someone asks a question about first chapter, instead of just passing the information
## [22:00]
about the first chapter, we are passing it the whole book.
What's the point of doing this, right?
This is why this approach is wrong.
And that's why the whole idea of chunking income.
Chunking is basically breaking your data in two parts.
And then embedding it.
So this, this is the idea behind chunking that, okay, you have to break your data into
## [22:30]
parts.
And then each of these individual parts are converted into embeddings.
So now that you can very precisely call a single part, right?
If you have to just call chapter one, you can just call 10 embeddings of chapter one.
And that will just convey you the information about the first chapter, instead of, you know,
using a single vector for an entire book, you'll be very lost.
You'll not be able to find very precise things.
And that's why the idea of chunking income.
For the people, if you're still not able to understand, but you know, chunking is referring
to, imagine this.
Okay.
We'll discuss that later, but yeah.
Let's see.
Let's just first see what are the slides are.
Okay.
These are ingestion.
Okay.
These are chunking strategies.
## [23:00]
So let's discuss these strategies first.
And then we'll see why these strategies basically, you know, make sense or why do you use different
strategies and why not to use this one.
So I've written, you know, two, especially one is fixed chunking.
One is recursive chunking.
And then there's, you know, structure-based, paragraph-based, parent-child-based, or LLM-based
chunkings.
That is something new.
So this thing, let me write types, fixed, recursive, LLM, AST.
What else?
## [23:30]
So yeah, different types of chunking you can, you know, focus on.
What does fixed refer to?
You basically assign it a fixed number of, you know, lines or lines of code or number of
paragraphs that, okay.
In each of your chunks, just contain one paragraph in each of your chunks, just contain thousand
words, stuff like this.
So this has a fixed limit, limit, either words, paras, et cetera.
So this is the fixed chunking.
Well, because it was like at the end, you know, if there's like 10 different paragraphs
in a single chapter, it will be like, you know, I'll just take one para in a single chunk.
So LLM-based chunking is basically passing the info to LLM and asking where to chunk.
## [24:00]
And imagine if you're just dealing with code, you can do AST parsing.
AST stands for abstract syntax tree.
There's something used to, you know, abstract, basically identify different parts of your
code.
So you can use this for code applications.
So these are different types of things, right?
That, okay.
First one was, you know, just give it a fixed number of words that, okay.
At each thousand words, just use fixed chunking.
That after every thousand words, create a new chunk.
After every thousand words, create a new chunk.
Recursive is more like, you know, split between either on sentences or characters or paragraphs,
## [24:30]
and basically go as a natural flow of the web, natural flow of the data.
And then, you know, we discuss the other different techniques.
My question before, you know, moving forward is why is fixed bad?
Opening up chat for it.
Why is fixed bad according to you?
It might lose context.
It may cut main info.
It is limited.
Cut the info.
Cut the info.
Correct.
Correct.
## [25:00]
Correct.
Correct.
Correct.
Because it will cut the info.
Then there's someone asking this.
There is no word by word chunking.
What will be the answer to this?
Why is there no word by word chunking?
Opening chat again for this.
Correct.
So much chunks and so much time.
Why even chunk have these different words?
And if you're chunking everything differently, I mean, imagine how hard it will be for you to retrieve.
Because now you're just looking at a single word and your vector is just a single word.
It's same like passing information.
As same as, you know, just in a prompt.
So it doesn't make any sense.
## [25:30]
I don't know where did that question even come into your mind.
But yeah.
Why is fixed bad?
Because it cuts info.
That's the major thing.
That, okay.
Imagine I have some paragraph and it randomly cuts off even when the main part of the paragraph is going in.
And then the next chunk comes in.
Now imagine I have these two chunks that, okay.
One has half information.
The other has the other half information.
My reg pipeline thinks that, okay, I'll just pick the second chunk and pass it to the LLM.
My LLM is now confused that, oh, this is only the half of the information.
What do I do about the other half?
It then hallucinates and just generates the first half itself and answers the question.
That's why fixed is bad.
Because it kind of solves it that, okay, I'll go with the flow, whatever the natural flow of this documented.
## [26:00]
If it's either by paragraph, if it's, you know, different paragraphs again and again, again, again, again, I'll then chunk it by paragraph.
If it's different line.
If it's different, you know, paras.
Yeah.
I'll do it based on that.
Passing it to LLM, same thing.
If you pass the whole doc or pass the whole para, LLM will tell you that, okay, up till this point, make one chunk, up till this point, make second chunk.
It will basically use its attention and tell you, and you know, we know how LLM does it.
And then for code applications, it's AST.
And there's a lot of different techniques that people use for the specific use cases.
You can find one, two for your specific use case.
If we zoom on this image, this is a part of it that, okay.
What is the fine tuning?
What is fine tuning embeddings good for?
Someone has asked this query and from document one, you know, these three things, these two things are very important to answer this question.
## [26:30]
Same for document two and document three.
There's two paragraphs from there that are very important.
And this is basically, instead of passing this whole and making this a single vector, we basically made this as a single chunk.
And you know, then these things are retrieved and asked to basically help you answer that query.
Cool.
I mean, yeah, we'll come to this later, but yeah.
So this is basically the type of chunking.
Now to explain this even more clearly.
Imagine you have, imagine you have different.
Oh, I did.
Yeah.
## [27:00]
Yeah.
Imagine you have three different papers.
And I basically ask you, I basically cut them based on, you know, imagine I'm using fixed chunking.
And I basically cut them off at random places.
You know, these have some information written on it, right?
Same.
I break this into four parts as well.
This as well.
Right.
So I have three pieces of papers.
In each of these papers, some things, some information is written.
Now I randomly take and take a scissor and chop off into four pieces.
These are the four pieces of first.
These are the four pieces of second.
These are the four pieces of the third.
## [27:30]
Now the problem with that is, and then I mix up these pieces and give it to you.
And then I ask you a question that, okay, from this, you know, what was the name of the character?
Now you do not, now you can not just simply, you know, look at it.
You will, you will be having a hard time finding, you know, which is the best chunk to basically use for this query.
And imagine, you know, the name of the character is divided into two chunks.
Then it is even very hard.
And you have to find which of these two chunks contain first half of the information and the second half of the information.
And this is why chunking is very important.
If your rack system is not working well, this is the number one problem that is find out that, okay.
One, the problem with the system was that their chunking was very bad.
## [28:00]
And this is where, you know, most of the rack system fails.
And people give quite decent amount of time to find which chunking actually fits the best for us.
Now I think majorly people are using LLM based chunking.
So that is one part.
Looking at chat, if everything's okay.
Everyone gets what is chunking, what are the different types of chunking?
Yeah.
Overlapping to previous chunks, et cetera, et cetera.
Correct.
Yeah.
LLM based will be costly, but you are then, you know, saving some time that, okay.
Kind of making sure that chunks are, you know, basically even some, not contain all the information in one, not divided and all of that, not overlapping.
And you basically bear that by some higher costs.
## [28:30]
Cool.
Let me quickly open up Colab.
I think I'm connected.
Yes.
Let me share.
I think you'll not be able to run it with me because I have not used open router this time.
I've used, you know, opening and dropping directly.
You'll have to, you know, change it to use open router, change it to use open router.
And what else?
And what do you find the right model to use for?
I was, you know, having the class early today.
So didn't go time to find it out and do that.
But that is something you guys would need to do and might not be able to follow along.
## [29:00]
Share the link in the chat.
Hope everyone gets it.
But yeah, there's nothing much on code here today, right?
I'll basically explain each of these things that I'm telling you verbally or in Excalibur.
I'll basically teach these things via the code and see if it is, and basically show you that, okay, this is the right thing.
This is the thing that we use it to implement.
So basically here I've given it some documents that, okay, this company report, there's remote work policy, there's authentication system, some random information, some five, 10 different documents.
I've given it.
## [29:30]
So I've loaded 17 different documents.
This, this, this with, you know, this number of words, this is very small, right?
I can even use in simple context to pass it.
Yeah.
Definitely you're correct.
But just imagine this is, you know, imagine this is 1700 documents instead of the 17 documents.
And these are the cases in which you, you know, you use that, but just to show a demonstration of what the actual pipeline looks like.
I just have chosen to go with a fair amount of things.
And then we can see some examples between why one approach is bad and another approach is better.
We'll see those.
I hope chat is open.
Let me know if there's any query and then we'll continue.
Sounds good.
Cool.
Yeah.
## [30:00]
So first we learned about chunking and white matters.
So I've defined here, you know, chunk.
So here I've exactly written two things.
One is fixed size and other is, you know, uh, recursive.
I load them both in fixed size.
I've, you know, given it 200 size.
Okay.
After 200 words, just open for, uh, recursive.
I've told it that.
Okay.
You want to either after full stove or either after new line, basically create new chunks.
So we compare these things.
So you can see clearly that.
Okay.
Chunk one is a hundred for the fixed size.
These are the comparisons that.
Okay.
Each chunk is 100 words.
And at the third chunk, you know, the doc itself was over.
So there was only 78 words.
While in recursive chunking, you can say that.
## [30:30]
Okay.
First chunk is 61 words.
Second chunk is 44 words.
Third chunk is 44 words.
It is basically not 100, you know, it is not something fixed, but it itself decided that.
Okay.
A paragraph ends here, you know, a line ends here.
There's a full stop.
So I should, you know, based on these different characteristics of recursive, basically going through the paragraph recursively,
just found out that, okay, this might be the correct place to just go on.
And let me thinking, you know, would definitely be better than both of these.
Cool.
Now let's get into these.
I mean, yeah, this is something of anthropics approach, which basically the anthropic approach is like before passing them or before doing embedding.
Do you basically pass them through an anthropics API?
## [31:00]
And that basically attaches more information to your documents that, okay, I'll basically summarize the document and put this information on top of this chunk.
So that at the retrieval time, or even at the time of embedding, it will be quite easy.
It's not something to jump in, but yeah, just, you know, I'll share a blog about this rather than me telling.
So you'll have fun reading that and understanding that.
But yeah, let's just currently focus on the React pipeline.
Cool.
So now it comes about the part of vector storage and embeddings.
Now, first question is why vector storage, right?
Let me go back to Excalibro.
Why vector storage?
## [31:30]
Why embeddings?
I mean, we already know about embeddings, so we can find similar stuff.
Dogs retrieval.
Right.
So we store them and query based, similar retrieval, etc.
Right.
So we basically store them in a vector storage.
What is a vector storage?
vector storage. Vector storage is something which stores your vector. Basically vectors are embedding.
So basically we convert these documents which are in different chunks. So each chunk is converted
## [32:00]
into a vector or converted into an embedding. These embeddings are stored in a vector storage.
So a vector storage can be this, right, and then there's this, this, this, this, this, this, this, this, this, this, this, this, this, this, this, this, this, this, this, this, this, this, this, this, this, this, this, this, this, this, this, this.
And these points that I'm making here are the embeddings. So similar stuff is grouped together, you can see, right?
Similar stuff being grouped together. And, you know, other stuff being far away. So this is the whole idea, the same idea we learned about embeddings earlier is followed here, you know, there might be some overlapping. Let me make that as well.
## [32:30]
Yeah, so this is basically an idea of vector store. And in there, you can see different embeddings, same similar things are grouped similarly. So they can, you know, find what is the very similar thing to them. And, you know, based on that, find the most relevant documents. And that is what's happening inside a vector storage. And that's why, you know, a vector storage is the right thing to go here, so that you can very easily find similar stuff, you know, and we later deal with it.
You know, how, even in the similar stuff, there can be very nuances, very things, things can vary at the end, or, you know, something like that. But yeah, we'll discuss.
## [33:00]
So this is, this basically answers that, oh, why vector storage and why embeddings? So this basically solves similar documents might be very similar in position, you know, in vector space. So they can be, you know, very easily find out by the vector math.
Quickly opening up chat. Do we understand? Ingestion, that, okay. First part, you need to parse your documents very correctly. You need to take an order that, okay. If I have images, this is the way of parsing them. If I have tables, this is the way of parsing them.
And making sure that the data you are passing into your rack is very good and not just garbage. Second thing is basically chunking that, okay, I'm not just making a single vector or embedding of the whole document that I'm passing, but I'm basically making different chunks of it, which contains some information, but you know, I'm making sure that chunks are very good.
## [33:30]
I'm not just using something as fixed chunking, not just using, you know, just number of words as a filter. So, you know, you decide based on your use case.
The third thing is to store these chunks. Basically, each chunk is converted into a vector embedding and this vector embedding is stored somewhere known as vector storage.
And this vector storage is what, this vector storage solves this similarity problem. And this is what it looks like. Do you understand this? Any questions here?
## [34:00]
Which vector DB is mostly used? Pinecone, I think is the best one. According to my case, I don't know what I have used. I have not done very much stuff in drag.
HydroDB is something that's launched recently, but yeah, same thing, vector storage, you know, you know, a few more things, they do more LLM things.
So they, even in your vector embeddings, they can use LLMs to find what's similar, but not.
Mongo or NoSQL, no, no, no, no, this is vector databases, right? So you store them in, this is vector information.
So there's different storage known as vector databases, and that's where you store them.
Why the number of words decrease in the different types of chunking? Because it is not just, you know, doing based on number of words.
It is doing based on either a paragraph ends, either a sentence ends, and based on that, it chooses to either swap here or make another chunk, and that's how it's done.
## [34:30]
How will we know which is good for us? You look at the chunks that generated and see, is the information complete?
Is it breaking information between different chunks?
Right, sorry for the delay. But yeah, how will we know which is good for us?
You basically, you know, basically, first of all, choose what technique you are going with, and then do a testing of it.
That, okay, I generated 10 different chunks. Let me verify them. You can either use, you know, your agents or your LLMs or yourself that, okay, let me look at these 10 chunks and see if they're making sense.
## [35:00]
If they can, if each chunk is independently containing all the information or making sure that there's no over passing of information and all of that.
You can, you know, very easily do that. Vector storage is where we store all the vectors. Yeah.
Decap, recap. Okay.
So if we go back here, this is what rag pipelines look like.
You give a user passes a query. That query is also converted into embeddings, right?
This query gets converted into embeddings.
And then there's documents that are already converted into embeddings.
This user query and these documents embeddings that we have are then, you know, find that, okay, what is the most similar thing that's, what is the thing that is very similar to the user prompt?
Based on that, you give it the information that, okay, user asks us about remote policy.
## [35:30]
So from all the docs, I am giving him the chunk of remote policy and these two information then gets passed together.
For this, we have basically understood three steps that, okay, first is ingestion in the, even in the ingestion, first is, you know, data preparation.
In data preparations, you make sure that, okay, I know what type of data I'm passing in.
Does it have tables?
Does it have images?
Does it has HTML?
Does it have, you know, code or what else, whatever you make so that you are, you know, passing it in a very structured format.
Nothing is garbage.
Everything is understandable.
So that LLM can easily work with it.
You know, our chunking can easily work with it and we can easily make good vector embeddings out of it.
## [36:00]
The second step is chunking that, okay, now that I have this good structured data, good data, whatever it is, I have to break this down into different chunks.
We have already discussed that, okay, why not just convert each document into a single vector?
We have discussed it here.
You can read it out, but chunking would break the documents into different parts.
Then we discuss different types of chunking.
And, you know, we discussed why it's bad, you know, just use chunking by this paper cut example.
I'll write it here for the people, paper cutting example.
Yeah.
Cool.
And then we store whatever embeddings we generate for each of the chunks we generate in embeddings.
## [36:30]
And then we store all these embeddings into vector storage.
This is what it looks like and imagination of it and visualization of it that, okay, there's a vector storage.
Each of these points is different embedding.
And, you know, close things are very closely sitting together while the similar things are far from each other.
And this is what a vector storage looks like.
And this is what we have discussed up till now.
Cool.
So let's see what we have written in the slides that, okay, embeddings turning text into high dimensional vector, similar meanings, nearby endpoints.
We already know what embeddings is.
Then there's vector DBs that we have discussed.
These stores different of, these stores different, you know, these stores embeddings, millions of embeddings.
## [37:00]
It basically gives you the top key messages based on your query.
And yeah.
The ecosystem, you know, I've written chroma of ISL production.
We use pinecone, VVA, coderont.
I mean, pinecone is generally preferred by people.
And then there's, if you are using Postgres, there's also PG vector, Postgres vector database that is used.
And yeah.
So this is the second part that, okay, you have data, you chunk those data, each chunk is converted into embeddings.
And these embeddings are stored into a vector database.
Cool.
Now comes, now, yes, first of all, solve the ingestion part.
Now the second part is retrieval that, okay, now my data is stored.
My data is stored in a vector database.
How do I bring the best data out relevant to my query?
## [37:30]
Next part will be that.
I'll just have some water.
So we have discussed what your ingestion is.
Now we'll be discussing about retrieval.
So let's go back to the slides.
So first of all, see what we have written there.
Then if there's any, you know, struggle in understanding, we'll go back and grow if possible.
If not, we'll post this, we'll see what the product says and all of that.
So first of all, we have hybrid searching and filtering.
## [38:00]
So we have two things here.
One is semantic search.
The other is keyword search.
What is semantic search?
Basically, whatever in the user query, we semantically search in the documents that we have stored that, okay,
find the closest given meaning or concepts that when I'm given here is that, okay, if the user query contains, you know, car,
the other might contain, in the documents, there might be auto vehicle, automobile vehicle.
Just a second.
This is like somebody's calling, let me just see that.
## [38:30]
Opening up chat to answer something while I answer this one.
## [39:00]
Yeah, and looking at the chat, why is mcp getting ditched?
## [39:30]
I mean, if you look at it, I'm calling an mcp server or getting information from it, it
basically dumps a whole lot of information with a lot of metadata and field name and all
of that.
And that basically fills up the context window and people find out that, okay, now the agents
can do a call request and get the same data in a more structured manner.
## [40:00]
So why not do that?
And then there's some part of it.
How does RAG know that car refers, I mean, when we learned about embeddings, that's the
thing, that's the thing that we found out that, yeah.
Similar things will be grouped similarly, right.
So automobile is very closely related to car.
So embedding for it would be very close to it.
What is graph, RAG and page index?
That's for the later part.
We are just trying to understand RAG for now.
Do we generate chunks for every query?
Yeah.
For every user query, first of all, that query is converted into embeddings and then that
embedding is used to, you know, search in the vector DB, what is more similar to this.
Good resource for fine-tuning, unsloth.com, they are a good library for fine-tuning.
## [40:30]
So yeah, now discussing the retrieval part.
So we have first hybrid search, in hybrid search we have written two things.
One is semantic search.
Another is keyword search.
We have, you know, talked about semantics as that, okay, similar information can be easily
find out.
Keyword search, which, you know, BM25 if you've ever heard of, sparse search if you've
heard of that.
If you have to find exactly, you know, a keyword, imagine if you have to, imagine if you are
a life insurance company and you have to find an exact policy number, this is what you use
that.
Okay.
I'll pass this exact policy number and find out the exact, you know, information related
to this.
I'll find out the exact dog or chunk that is, it is presented.
## [41:00]
That is basically keyword based chunking that it finds exact terms.
It can either be names.
It can either be, you know, different terms.
It can add different numbers, IDs and all of that.
And both of these, you know, solves one, semantics solves one problem, keyword solves
one problem.
People discuss these a lot.
Some use only semantic, some use only keyword.
Then there's a best of both world that's like using semantic for the stuff that makes sense.
And if there's, you know, user query is more about finding exact ID or finding exact, exact
term, then use keyword search.
And then there's a hybrid of it.
And that is basically used for this.
I've written here, revenue of books from 2024, right?
## [41:30]
So it will start, the query will be like, first of all, it will be 2024.
So this will be a keyword search and everything related to 2024 will come up and that will
be passed to this element of context.
So this is basically two parts of, uh, two parts or two types, you can say one is semantic
searching, one is keyword searching.
And yeah, getting next retrieval part two.
I mean, yeah, let's keep it here.
And I think, yeah, anything to write, let me think, uh, semantic keyword.
And then there's, yeah, best of both worlds is hybrid.
Let's go back to Colab and let's look at it.
## [42:00]
So yeah, I'm using open AI.
The model is fact embedding three small, this basically takes in your text data and convert
it into embeddings.
And then I'm using chromaDB.
Yeah.
So we are using chromaDB as a vector store and that's where all the information will get
stored.
This is the information, uh, get embeddings that for each chunk will generate embeddings.
And yeah, get embeddings will return the embeddings for their text.
Generating this, so yeah, you can see that my first document is converted into five different
chunks.
My employee handbook second document is converted into five chunks, six chunks, five chunks, six
chunks.
## [42:30]
And this is how my different chunks are made.
And my each document is stored.
Now, what will I do?
I'll generate each different embeddings of it and I will store them into my chromaDB.
So here I'm initializing my chromaDB and basically passing all, getting all the embeddings,
get embeddings for all my chunks.
And I'm adding them to my data vectorDB.
So I've stored 90 chunks in my chromaDB.
Now comes the first part of, you know, retrieval, simplest rag and it is just using semantic
search.
Just a second guys, the goal.
## [43:00]
Yeah.
Sorry.
So I've, you know, a naive approach which we'll be using just semantic search.
So we'll see how we do that.
You can see for the given query, we are, for the query, we first of all converted into embeddings
## [43:30]
and get the, you know, most relevant stuff out here.
And yeah, we are fetching the documents, the metadata and the distances between them.
So these are the three things we're fetching from the vectorDB.
Let's try it.
And you know the model I'm using is GPT-4 or mini and the system prompt is answer based
only on the context.
If the context does not answer, say, I don't have enough information, cite your sources.
This is the context.
This is the question.
And you have to give the answer.
This is my prompt.
Now let's see this.
First example.
I've talked about ECME, total revenue.
I'm asking a question.
Right?
Do you see any information?
I mean, just opening chat to see nothing is wrong.
## [44:00]
Seems good, good, good, good.
You can handle, you know, size of query in the input box.
You can basically say that amount of word you can pass.
Cool.
But yeah.
So first, in my naive lag, I'm just doing semantic search.
And my query is what was ECME's total revenue in Q3, 2024?
You will see the model made a mistake.
The first chunk, you know, the chunk it was most confident in, it find out Q2, 2024 financial
report.
Instead of Q3, it find out, you know, a report of Q2.
But it still gave me the correct answer because the other four chunks it find out are basically
## [44:30]
correct.
The second chunk it found out the correct thing.
And the third thing it found the correct thing.
And then you know, more correct thing about Q3.
But the chunk that it has the most, you know, confidences, you can see the distance is the
minimum here.
Distance is very minimal here.
This is 0.2, this is 0.208.
The model shows that, oh, my rag shows that, okay, this is the most relevant information and
that I can use.
Imagine if I was just using a single retrieval query or not query, if I was just using the
first result from the retrieval, I would basically give the wrong answer.
And this is why you can say that, you know, naive rag is best, naive rag is bad, not best.
And it gave us Q2 instead of Q3.
## [45:00]
Now, what could we have used here?
My second question is, my question is basically instead of naive rag, or, you know, just semantic
search.
What could we have used?
Keyword, keyword, keyword.
Correct.
Great.
And that basically tells you that, okay, each has its, you know, down and bad size, good
and bad sides.
And you basically, you know, then this is another example, you can run it, but you know, the
main example I've given now getting to the hybrid rag, there's different questions for
naive rag to find out where it breaks.
Yeah, here I've used BM25 and I've initialized a hybrid search, I've defined hybrid search
## [45:30]
that use BM25 and use semantic search.
And then, yeah, this is the hybrid rag, the same prompt.
Now let's see.
Now it will search for 2024 9:15.
It will search exactly for this date, and you know, see, you can see, it is fetching the
right information.
The docs exactly contain this date.
This doc exactly contains this date.
This doc exactly contains this date.
Now it has answered the question correctly, because it can now look at both semantic context
and the hybrid context, or basically keyword context.
In the previous example, if you have used the hybrid approach, it would have searched for
Q3, right, as a keyword, and it would have found Q3 instead of finding Q2 and giving the
most confidence.
## [46:00]
And that's how you solve something.
You know, you either build a hybrid of systems, you know, you can see that, okay, this A system
works well for some of my use cases, this B technique, you know, works well for some
other of my use cases.
What if I use them both?
And that's basically, you know, you basically trial through trial and error, and basically
understanding these things that, you know, that this thing works best for this and
having this knowledge helps you a lot.
And these are the different questions.
This is the context retrieval part, let's understand what it is.
As I told you that for every chunk, what this does, it basically
attaches some information, right, you can see that earlier, my chunk was this, let me take
this to Xceledro.
This is something like, yeah, off I would say, off topic, I would say not contextual retrieval,
## [46:30]
entropic, but this is the approach they came up with that, okay, imagine if you have this
chunk, this data, that the company revenue grows by 3%, there's some information, what
this technique does is that it takes your data, it takes your this whole chunk, and it passes
through its pipeline, whatever they have built, and basically it attaches something like this.
That okay, this is basically, it attaches something like this in front of your chunk.
That's from ECMECORP, Q2, 2023, SEC filing.
From all the, after reading the whole chunk or whatever the paragraph or the chunk is, it
## [47:00]
basically compresses the information and use that compressed information at front of the
chunk.
And basically it's a summarization that, you know, at the time of retrieval, my semantic
searching and my keyword searching will be very good based on this.
And you know, this came out, this was very good.
And you know, it's still used for people that, okay, this is good to attach, you know, summarize
information in front of my chunk because it will be very easy.
Makes it easier for retrieval time.
Yeah, basically at retrieval time, it won't have to, you know, find out in the whole chunk,
but it can just look at the first part.
It will be very easy.
The document is compromised.
## [47:30]
The main information is reflected at the very first.
The document is compromised.
The main information is reflected at the very first.
So at the retrieval time, it makes sense to sometimes make sense, sometimes not.
But yeah, this is the whole idea behind contextual retrieval.
If you see it in the code, that's the same thing.
And it's not, you know, you take, write a two, three short sentence chunk.
This is basically just a prompt.
And then you append this prompt in front of your current text that, okay, I'm contextualizing
chunks for each of my chunk.
I have 90 chunks, right?
The data will be contextualized and something like that will be added in each of my chunk.
We'll see after it, you know, completes, this takes a bit of time, but till then opening
## [48:00]
up such as opening up chat, is BM25 a graph rag?
I will, we'll talk about graph rag.
We are just trying to understand what a rag is, what are different parts in it.
You know, we discuss advanced techniques, graph rag, raptor, and there's different types
of different rags.
And then the whole discussion about cloud code and cursor, we'll have that.
Wait for it.
Not in today's class, I'll say.
Cool.
Opening.
Yeah.
Last part.
Going for the last part again, contextual retrieval.
It's just a name given man's topic.
They basically done a research and find out it worked well that, okay.
I'm going for the last part again.
Contextual retrieval.
It's just a name given man's topic.
It worked well that, okay.
## [48:30]
Imagine you have this chunk, right?
The company's revenue grew before, grew by 3%, right?
And then there's a whole list, a whole different words I had telling that, okay, this results
is from the Q2 quarter two, and it is from 2023 and SEC filing, right?
This, this is the chunk.
This is the whole chunk.
What this contextual retrieval does is basically it's a problem that, okay, for this whole chunk,
understand it completely.
And then give me a five, six or 10 words summary of it that contains, you know, the most information
that can help me in retrieval.
And then it takes that information and put that up in front of this chunk that, okay, you know,
the chunk is exactly starting same in both places, but in the second part, after this contextual
retrieval is done, it basically adds that info in front that it will make it easier for
## [49:00]
us to, at retrieval time, you know, why semantic or, you know, keyword matching will be easily
able to find that, okay, this is the right thing to find for, or, you know, to retrieve.
And that is the whole idea behind contextual retrieval.
You can see it is correctly contextualizing my 90 chunks.
And this is basically what it's doing.
If we see that, okay, this was my chunk before contextualization, revenue and growth, ACME
corporation reported a total revenue of 4.2 billion for Q3.
After this except is from, you know, it added this, that, okay, this except is from ACME
corporation Q3 2024.
And yeah, this whole thing.
And then the main paragraph is starting from here, the main, the earlier chunk.
And this is basically what's happening.
## [49:30]
Now do we understand, how do we understand chat, chat, chat, cool.
Yeah.
Just waiting for this to complete.
And then we'll see.
Let's see.
She will then contextualize.
We'll basically after this again is done.
Now, since our data has changed, we are re-embedding it and storing it again into our
RectorDB.
So it is just for updating that this is context hybrid search.
And then we'll run this thing again, the same examples, questions again.
Then we'll come to re-ranking, which is, you know, a very best part that happened to,
## [50:00]
I would say rag, it was found out very later.
When the rag actually came in, it was found out much later.
So we'll see what re-ranking is.
And then, yeah, that's the full rag I would say.
But yeah.
Going back to the slides, making sure we have not missed anything.
The machine is slacking, I'll say.
Is my video okay?
Is my screen okay?
Is my audio okay?
Yeah.
Thanks.
Thanks.
So first part we have done off retrieval, that is basically finding the relevant chunk,
either semantically finding it or using keyword search, or you can, you know,
develop your own kind of search and use it for your use case.
## [50:30]
And that is it.
And now the second part is re-ranking.
And then there's compression.
You have found the right data.
Imagine your retrieval system gave you the correct data.
You have the correct data, but then you want to, you know, confirm it if it is correct or not.
And that is basically re-ranking that, okay.
But my first part, that is my, you know, searching.
My first part, if I talk about that is, you know, hybrid search and filtering.
Imagine it gave you like a hundred different chunks, you know, said that, okay,
these are the hundred chunks that are very relevant for users query.
Do you think I would like to pass these hundred chunks as it is that, okay,
I will just, you know, pass these hundred chunks and my, let my LLM figure out what
## [51:00]
each of these chunks contain the best information.
No, right.
But instead I want to do that.
Okay.
I'll run a second pass on it.
And this time I'll figure, and I'll, you know, just run it on top five.
I'll basically run it on top hundred, but it will just return me the best five thing.
The best five.
It will basically kind of re-ranking.
That's where the name comes from that.
Okay.
From the first pass, I have these hundred.
I have these hundred, you know, chunks that searches or certain filtering has given me.
Now I'm doing a second pass to make sure, you know, to basically re-rank, re-rank my chunks
and make sure that the most element, most information chunk is at the top or is in the top five.
## [51:30]
And that's basically the whole idea behind re-ranking is.
And yeah, it is done by a cross encoder.
So basically what happens is that your query and your, whatever the docks are gets attached.
They are passed through a cross encoder in there.
It's a transformer.
This transformer, same does the attention thing, same transformer.
Does the attention thing find out similar stuff.
And based on that, you know, finally it gives out the top five chunks.
And that's basically re-ranking.
Compression as the name suggests, these retrieve chunks in most of them, there's noise and only,
you know, top five or you can say top 10% just contain the actual data.
So you use an extra LLM pass to compress this data down to make sure that, you know,
there's no too much data for LLM to worry about.
## [52:00]
And if it basically compresses all that 90% noise and just passes that actual 10% data as,
you know, in full-fledged way.
So I think the code isn't.
So yeah, you can see that we have contextualized 90 chunks.
So after the contextual retrieval, which is basically attaching a summary infernal.
In front of every chunk.
We have done this.
It is what it looks like.
Now we'll pass it again to our vector DB and we'll store them up.
So now if we search for it, what is ACME's AI strategy and how does it continue to current
products?
It has given me these things that, okay, this is from October 2024 board meeting.
These are the board meeting minutes.
And it has given me the very relevant information.
Cool.
## [52:30]
Now let's see what the ranking is.
So first of all, we download a cross encoder.
We have talked about cross encoder.
If not, I'll open up an image.
Would you be able to understand this?
Yeah.
I would say.
So, yeah.
Bi-encoder is like just taking a word A and word B and doing a cosine similarity between
that.
That's a bi-encoder.
You have two things and you are encoding them based on the similarity.
Cross encoder is like you have a sentence A and sentence B. You pass that through B.
## [53:00]
BERT is, you know, bi-directional transformer.
So basically, yeah, it's, it's, it's based on transformer, but there's, it's, it's basically
working with embeddings and giving you embeddings out.
And that is basically what BERT is.
There's, you know, a whole detailed stuff for reading about, if you want to read about
BERT, but yeah, we'll just keep it here.
Let's open up.
Yeah.
You can see this.
This is basically what bi-encoder does is.
I should have used this in the, yeah.
So you have a query.
Sorry.
You have a query, different queries in each query.
You can see that.
Okay.
What am I saying?
Yeah.
For each query at the end, you do a dot product.
It's basically cosine similarity.
## [53:30]
And you get a similarity score.
While close attention is like, okay, not in just my document A, not just in my document B.
You can see that.
Okay.
Imagine this is, let me just take a screenshot and take this back.
Yeah.
Let's see here.
Document A is in itself processing, right?
It's just processing document A itself.
This is document B.
But in close encoder, if you can see, both of these documents are, you know, processed
together that, okay, some, you know, this, uh, uh, for me to answer user query, I might
need to, I might need to look into these two docs.
And these two documents can contain information that is correlating.
## [54:00]
So other than passing them individually, which is what by, by encoder does.
And at the end, it's just using our dot, uh, dot product to find similarity between document
A and document B.
What this close encoder does, it takes both of these document as a single one, runs a transformer
between these things, same stuff as we did, same transformer that we learned about.
And then from that, it gives a similarity score.
This similarity score is basically the output of the LLM that, okay, you know, the product,
uh, the probability distribution it gives at the end, this is the same thing.
And this is the similarity score from close encoders.
Are you able to understand this?
Let me open up that quickly.
## [54:30]
Yeah.
Okay.
Yeah.
Little bit.
That's fine.
Why are we doing this?
Okay.
Let's address this from the start.
So first of all, user passes as a query based on that query from a vectorDB, we're going
## [55:00]
to add a little bit.
Okay.
Okay.
Okay.
So first of all, user passes as a query based on that query from a vector DB, we're going
to find, you know, a thousand chunks that are, you know, correlating with it.
And yeah, my question is, do we want to use these chunks as it is?
That's my first question.
Cause in the example, I just showed you, you know, upside a bit up that, you know, instead
of Q3, found out Q2 and placed it at the first, you know, a lot of that stuff can happen.
But my question is, let's say it retrieved thousand chunks.
Do you want these thousand chunks to be passed to LLM as it is?
As a human, what is the answer?
## [55:30]
No thousand.
Yeah.
Great.
So what we want is a second pass that, okay.
My LLM gave me thousand from 10,000 different docs.
My first retrieval, my first pass, I would say gave me thousand.
First pass.
I will name it first pass.
Gave me a thousand chunks.
Now, as me to make a better system, I'll do a second pass that based on these chunks,
based on these chunks that it has retrieved, I will now rerank them.
Reranking basically means making sure we're checking these chunks again and checking the
UX query again that, okay, what relevance, what is actually most relevant?
## [56:00]
I'm doing a second pass.
I'm checking them again.
Right.
And that's basically a second pass.
From these thousand, I pass, we look again and rerank based on that.
Now, after looking at the second pass, I have, you know, much more, let's say 20 chunks now
that are ranked again.
And these are ranked in, you know, priority of very high confidence, less, less, less, less,
less, less, less, less.
But now from 1000, I have, you know, these 20 chunks and these 20 chunks I can easily pass
and get my response out.
Right.
## [56:30]
Now, an analogy for this, what I can currently think of is that job application.
Right.
Imagine there is a job application.
10,000 people applied.
So my first pass would be, what would be the first pass?
Imagine this is a Python job, which requires AI expertise and, you know, five years of experience.
## [57:00]
So keywords, I have different keywords, five years, AI, et cetera, based on these keywords.
And, you know, my semantics search, I will, let's say, come up with 200 relevant joinings,
but I don't want to hire 200.
I just want to hire, let's say two people.
What will I do?
My first pass gave me 200 relevant joinings that were five years of experience or, you know,
working in AI and all of that.
Now I'll do a second pass.
And this is exactly what re-ranking is that.
Okay.
Now a human can easily look at it.
## [57:30]
A human can never look into 10,000 different resumes.
Right.
But he can look at 100 or 200.
Let's say this is 100.
And now a human will look at it and it will be like, okay, this person has three years
of experience.
And it's just three years of experience.
I would say in startup coma, the second candidate has seven years of experience.
In a managerial post.
Right.
Since in my second pass, a human is reviewing these 100 relevant joinings.
So he found out that, okay, for two people, this has worked for three years, but this other
## [58:00]
person has worked for seven years, but the other one has worked in startup, another worked
in a managerial post.
So basically a human will conclude that, okay, I would want a person who has worked three
years in a startup rather than someone working for seven years in a managerial post.
Since we all know that, okay, what these people are doing in a seven years or, you know,
at big positions or a manager, basically it will not be good for a startup to hire these
people, but yeah, for an MNC, it makes sense to handle these different people.
But for a fast going startup, you need someone who can build fast.
So, you know, based on their, whatever the expertise they need, they might go and choose
the three years of experience startup ones.
But while in the initial ranking, this seven years of experience must be placed, you know,
higher than this three years of experience in startup.
## [58:30]
But after re-ranking after the second pass, this three year old experience person will
now be ranked higher than a seven year old.
This is exactly what happens in re-ranking.
You basically look at the data again, look at every relevant information.
And based on the user's query, since my query was job application, right?
Based on that, I re-ranked it.
And now I'm, I'll pass these five or two people that I found out.
And basically they will join the company.
Now do we get it?
Great.
Yeah.
Great.
So this is what was in the slide that, okay.
There's a fast and rough.
This is a slow and precise, slow and precise.
## [59:00]
Yeah.
And then we compress it out.
Okay.
That is, let's see the code.
So we download the cross encoder.
We basically re-rank it for questions and we are selecting top three.
So we basically getting three results.
And then there's the full drag pipeline.
You pass in the hybrid.
You basically convert, you know, query into embedding such for the relevant top three
after re-ranking.
And then this is the prompt that, okay.
Same prompt, you pass context, you pass question and wait for answer.
And this is what the final thing looks like.
That after re-ranking, this is my top three.
And these top three are then used to pass for the other information.
And you can see this has nine points, nine confidence.
## [59:30]
But now you can say two confidence and one confidence.
And these are the top three.
And then you would to answer this user's query.
Same.
Now I'll first do my fast and hybrid search.
From that we'll do re-ranking.
Re-ranking give us the top three results.
Since you have selected it for three and made it to give us three results.
And now based on these three results and the user prompt, my IDLM will finally answer
this question.
So this is basically what, you know, I mean, yeah, this isn't, you can see nuances between
this, but it will be hard to find since the data is very small, but this is a slide
to slide comparison.
But yeah, if we look at it, this is, I mean, let's go back to the slides.
So we have done the four steps.
## [60:00]
First of all, making sure that the data is correct, then checking it correctly using
the best technique, then storing it in vector DB, then retrieving it.
In retrieval, we learn two phases.
One is fast and, you know, searching and filtering, which is you can use semantic search,
hybrid search, or any type of search that you have developed for different code search.
You can say the second pass is basically from these searches or from these things that
we are going to go from the first step.
Now we do a second pass.
The second pass will be very much focused and will be very precise to find out the best information.
And from there, we'll select the top three or top five after re-ranking.
And then those things are then passed to the final LLM.
And that will basically do your query.
Yeah, these are some things or some basically things to keep in mind, right?
## [60:30]
Transforming a messy user quotient into clean.
Imagine if you have messy data, you basically use an LLM to first clear it out and, you know,
make it better.
So it becomes easier at the rate of real time.
And yeah, generate three, five phrasing of all.
This is done to basically make sure that LLM never misses.
Even if it, let's say, missed the first phrase, it catches the second and third.
So you basically make different copies of the same phrase.
And you basically want hypothetical answer.
You do not want hypothetical answer.
So you basically, you know, use fake answers and make sure that if this is, you know, used,
then you basically just say that we don't have enough information to pass.
Then yeah, these are some things that are used.
## [61:00]
So what we have seen is that, okay.
I mean, yeah, these are some to make sure that only answer from the provided context.
If you don't know, say so, because LLM can hallucinate very badly and confidently answer wrong stuff.
Cite your sources.
This is one thing that is done to make sure LLMs are not hallucinating.
It asks them that, okay, you got this information, but also tell us where did you get this information?
So this is another part that is done.
And people generally do it to make sure the drag is not hallucinating.
So if we look at it, we have three stages.
One is ingestion.
One is retrieval.
And the third is generation.
Right.
Let's see how much we have done.
So I'll ask what comes under retrieval.
What comes under ingestion?
Chat is open.
Embedding, chunking chunks.
Correct.
Correct.
## [61:30]
Correct.
Correct.
Correct.
right my let's see how much we have done so i'll ask what comes under retrieval what comes under
ingestion chat is open embedding chunking chunks correct correct correct then what comes under
retrieval what comes under retrieval searching ranking correct cool yeah people do seem to
## [62:00]
understand the basic wrap pipeline so in ingestion there's you know parsing then there's chunking
then there's embedding and then there's storing all these things in retrieval what comes query
transformation so you basically take user query first of all and convert that into embeddings
searching phase one retrieval
## [62:30]
re-ranking compression so these are the things that we learned about retrieval part
in generation yeah basically llm passing correct info
llm generates final
so these are basically how a rack pipeline a very basic rack pipeline look we have even covered
## [63:00]
covered something like you know re-ranking and contextualize retrieval contextualized embeddings
for anthropic the idea they gave even if we remove those two things you can say that is the very basic
rack but you know we have done some improvements we have used going to like we have used contextualized
uh chunking that is the first improvement that we did then we did re-ranking and compression and we
understood why that is important and gave a good i think analog was a good one to understand it okay from
these job applicants i phase when i you know past these filter these out phase two i filter you know
what i want and that is basically re-ranking and then we compress so we make sure that uh information
which has you know low re-ranking score gets compressed and while the one with the high compression
## [63:30]
score a high re-ranking score gets passed to make sure that noise is you know reduced as much as
possible and the correct info is passed to the error and that that correct info is used to basically
answer this and we answer the citations we learned a lot of different things one curious or fun thing i would like to tell
is that there's uh a long time i would say some years back there's some study from which we know that
there's a u-shaped dependency i will try to get the graph next time but it's something looks like this
so lm follows this patterns of you can say a u-based things they pay attention to the things that comes
## [64:00]
first into the context and things that comes last into the context but they do not pay much attention to
the context that comes in the middle so you know u-based llm understand better at
## [64:30]
so this is a finding from a paper this is something you can use while building a rag system and make
sure that okay you know that my rag which is let's say you're using something 256 kit open window so
like you can say like initial 50 and last 50k of the context window are the one that my lm is going
to pay the most attention to so i have to optimize that i have to make sure that the i'm passing the
information that the lm wants it and these are some you know minor things that you can tune in there's
a whole paper based on this and why this is exactly happened it basically relates to some attention
patterns these attention patterns you know gets activated at the first at the initialization of the
context and at the you know end of the context or end of the context and the middle these attention
## [65:00]
patterns are not that strong there's a whole study comes under the mechanical mechanistic interpretability
theme which basically understands and tries to understand what's really happening inside these
attention patterns or these lm's and this is the resource that team out on based on this a lot of
good rag-based systems follow this they try to optimize for this make sure that you know they pass the
information or pass the context at the right step and making sure that they are you know using and
optimizing the use of their context window or the lm understanding they have and basically give better
results opening up chats we have run the code we have built a full rag system very basic
that system i would say in later class next class i would say we'll discuss about graph rag raptor and
## [65:30]
then there's you know through two three different types of rag and then why rag is that is you know
kind of happening here that's how human paid attention because very correct okay any questions before we let
me do a quick poll first
great great before ending this i would go back to the collab
and i've listed some homework here so you have to replace this with you know your data i have listed
only 19 documents you can use you know 500 or 1000 different documents and then you have to try two
## [66:00]
different chunking and show us and you know put up you know uh results from chunking one results from
chunking two and which actually perform better and you have to find your failure case in between
i showed you right when i when i asked it that okay give me the report about q3 of 2024 my first
the first thing it was it chose was q2 i was able to find it very fast i want you to find the
failure cases in your cases in your based on your documents and that is basically how you will run
that's basically how you how i think i need some water but yeah that's basically how how you will learn
how you will learn about you know finding these incapabilities of model and making sure that you
## [66:30]
know you found find it at the right time and then there's this blog the link of the blog is in the
collab and it basically is about the contextual retrieval that we used and why that worked and why how
did we find it out and all of that that was the last part yeah cool now yeah i paint it on your yeah
college documents on you it will be a good thing to you know prepare while ensemble and all
cool yeah i mean yeah short class we are you know done 30 minutes prior i mean i completed these
slides at the change of schedule so that was a bit but i just wanted to make sure that i do not
cover too much and make sure that everyone's learning right and in the next step you can
## [67:00]
cover advance of rags and different techniques but yeah with that i'll see you in the next class
next class will be mostly about discussing different advanced techniques of rag and then why there's
the debate between code code and cursor why one uses rag or kind of rag indexing your code base and
all but yeah that's just using tools and all so we'll discuss that cool with that i'll see you
okay bye bye guys good night already late yeah good night bye bye i'll share the link of this i mean
you already have the link of this i mean you already have the link of this i'll share the docs uh slides
cool bye bye good night
