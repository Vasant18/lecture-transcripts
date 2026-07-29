# How Modern AI Agents Work Under the Hood ( Part 2 )

## [00:00]
- Can you hear me at the back?
Seems like no.
- Can you hear me at the back now?
- Okay.
-
- Cool, did anyone feel like voting or studying today at all?
I don't really feel like this situation.
Weather is like really good.
Cool, we'll keep it short, it's great.
Last class, what do you do last class?
Agent Luke.
Did anyone try writing the agent Luke?
## [00:30]
A few of you?
Great.
Then today's class should be very easy for you.
For those who didn't, you will have to code the agent Luke today.
Your feedback came from the Friday contest, it's not great.
I think no one passed any tests.
I think it was also a very tough assignment I saw yesterday.
So I just wanted to see, and the fellows that are coming,
I completely have no idea who to defer.
And hence, today there's a bit about CLIs,
and then there's a boilerplate,
and you need to build on top of it.
Shouldn't be more than an hour,
I'll give you guys an API key as well.
So basically we'll create a very basic version
of a coding agent or a CLI agent today.
You just have to build on top of it.
It's not as tough of an assignment as it was on Friday.
## [01:00]
It's not too difficult to build.
I don't know if this is at all.
One, two.
There's a difference between CLI and TUI.
I hope you guys understand.
If not, it's a very simple difference.
You'll understand that.
But basically, before TUIs became popular,
one of the first projects that came in this niche
was by the Lovable folks.
Like Lovable, before they started Lovable,
were building something else.
I think it was kind of GPT engineer.
I don't know how many of you saw that.
But GPT engineer was a CLI that, you know,
is now very close to what Devin or Floodcore do.
So we'll try to build something like that.
What we're building today is GPT engineer.
What we're not building today is Devin or Pi.
Why end up in our TUIs, GPT engineer was a CLI.
We'll try to build a CLI today.
It's not too difficult to build.
## [01:30]
Both Rust and TypeScript have frameworks for this.
TypeScript has a framework called Commander
and Rust has a framework called...
I don't know.
There's a framework called Clap.
If you've seen.
So Clap lets you create CLIs in Rust.
Commander lets you create CLIs in TypeScript.
Is there any other framework that's famous in TypeScript?
There's one called YARGS or YARGS,
which is what OpenCode uses.
So YARGS or Commander for TypeScript.
And for Rust, Clap is a framework that lets you create CLIs.
It's a very basic code model.
If you understand, it's like an express code base.
## [02:00]
It's Abbot.get, if I say, you know,
command.register.
It's not too difficult to build.
We'll understand that and go from there.
What is a command line interface?
It's a text-based way to interact with a computer
by typing a command.
As opposed to clicking buttons on the user interface.
Almost everything that you can do using the GUI.
You can do using the terminal by pressing commands.
For example, if you want to pick a backend,
how do you pick a backend or a frontend from your browser?
You enter that URL into axios.get.
But you can do the same thing in the terminal by using the command.
So curl is a command line interface.
Let's actually do the same thing.
Can you render a website inside the terminal?
Using curl, I can send a request to Facebook.com.
Facebook.com can return the HTML.
Can I render the HTML?
Inside the terminal.
## [02:30]
Yes, long story short.
It's very hard to get very rich colors.
Just like you do in the browser.
But one founder on a recently experiment here.
They rendered a website inside the terminal.
It doesn't look as rich as this.
But you can actually write a parser for HTML inside Bash as well.
You can actually open a website.
I'm not on-click handers, WebRDC calls.
All of those are terminal can't handle.
You'll have to write a browser for it.
There's no reason to do it either.
But generally, whatever you can do using the GUI,
you can do using the CLI.
In fact, eventually when you deploy your applications on a server,
on a box, you never have access to the CI.
## [03:00]
You only have access to the terminal.
To everything you deploy using these CLI commands.
So it's something you should anyways be comfortable with if you're not by now.
Is this a CLI?
Yes.
Is CD a CLI?
No different.
PWD is a CLI.
Curl is a CLI.
Is this a CLI?
Or is this a TUI?
So yeah.
Claude is a TUI.
When you write Claude,
it opens up a full terminal UI interface like a website.
And when you run this Claude-V, what does this project do?
It's acting like a CLI.
It does not open a terminal UI.
Nothing fancy comes out.
Only the final output gets printed obviously.
So this specific command is acting like a CLI.
Most coding assistants that you see right now have both.
## [03:30]
They have a CLI also.
They have a TUI also.
TUI for more.
You know, you have a lot of follow-up tasks.
You want to change the model.
The TUI interface has a bunch of, you know, UI elements.
Like a select.
If I open Devon or, you know, open code or anything.
So, you know, I can do a bunch of things.
For example, this.
If I type /model.
I can do autocomplete.
If I press tab.
If I do this, this is almost like a selected HTML.
When you select if you're a male or a female or another gender.
So all of this rich UI context is called a TUI.
But if I simply run, you know, Devon dash T a command.
I basically don't want the TUI to open at all.
## [04:00]
I'm using the UI interface.
I simply want what is the output of this.
And hence this is actually behaving like a CLI in this case.
Again, if I run this command, open code models.
Let me run it and show you.
It lists out the models that they support.
This again is a CLI because there's nothing fancy that open.
However, if I open open code.
And then I type /models and try to see the same thing.
This is a terminal UI.
So you get the difference.
This is much harder to code.
There was never a UI standard for building this.
This wasn't even a thing.
No one used to get these.
Neomim was the famous terminal UI up until, you know, two years ago.
## [04:30]
And now this is just a very popular niche.
There are very many frameworks coming up that are built on top of React,
that look like React, that let people create fancy TUIs.
So this is like a whole front-end is in a job now compared to just building a website.
Wasn't super popular, you know, up until two years ago.
All right.
What does a CLI usually look like?
Now we use them fairly, you know, blindly, but most CLIs support some standard things.
So let's understand what a standard standard is.
If you are creating a CLI, if a developer ever uses your CLI, they expect certain things in there.
For example, for most CLIs, you can expect, okay, it returns you, you know, what can you do with this CLI?
In this case, it is telling you the user of this is curl, space, the options, and these are the options that it supports.
## [05:00]
So that's how you use curl the command.
You can type curl, you can give a bunch of options arguments.
For example, you know, is it a post request?
Is it a get request?
This is the body.
And then finally the main UI.
Whenever you write your own CLI, you need to print out something similar in this format only.
This is what developers are comfortable with.
You can write yourself, you know, but that's not what developers want.
The CLI is simple.
The same is true for open code.
If I write open code, dash dash help, you see on the screen, you know, all the sub commands it supports.
So if you look at it, there are two sections over here, there are actually three.
## [05:30]
Commands, positionals, and options.
Whenever you create a CLI, you also need to similarly show the commands and the options that you support.
In case of your, let's say you create a coding assistant CLI, what are the commands you think you need to support?
If you don't have a T, you only have a CLI.
What all commands should we support?
Prompt.
Prompt.
The main one.
Providers.
If I want to.
Models and providers.
Help.
That's good enough actually for a starting point.
Help.
Models.
Providers.
And prompt.
Tools.
Elaborate.
What tools are available if you want to add in your tool in your model.
Agreed.
## [06:00]
Tools also add to the code.
Temperature flag.
Temperature flag.
Configure.
Setting the config, cooling temperature, max coexisting tokens, things like this.
Model variants.
That is what models was.
Providers is OpenAI Cloud.
Models is OpenAI GPT-3, OpenAI GPT-2, so on.
Skills is another one.
What all skills currently exist on this machine.
How do you add a skill?
How do you remove a skill?
What was that?
Which mode?
Plan mode or build mode.
Which mode do you want?
Again, now that is where we start to go into TY.
Territory K.
Always the plan mode will be followed by a build command.
So, you know, it can maybe be a flag like, you know, high effort or low effort.
That's it.
If someone says high effort, then you know, first plan, then execute.
## [06:30]
If someone says low effort, then simply execute.
If someone says high effort, then turn on a reasoning model.
If someone says low effort, then turn off the same.
What's that?
Agree.
Great.
Anything else?
Usage.
Just to get your usage.
Sessions, someone said.
Yes.
So, this is where, you know, again, we get into TY category because we're not really creating
sessions.
Sessions are long term.
You can resume them.
If I go back to my, you know, Devon and type sessions here, it can show me all my existing
sessions, which, you know, goes away from a CLI category to a TY category.
I need to resume them.
I need to focus them.
You know, if I add a conversation with an NLM, I need to go back to this point and then start
## [07:00]
conversing again.
That is where, you know, I have two untitled conversations over here, but as you have more
conversations, it will show you a good title of what you did in that conversation.
You can resume from there.
Okay.
But again, that probably leads to a TY category, not a CLI category.
But again, all of these are like great, you know, things to support.
We support a much smaller subset.
We don't want to support something as huge as this.
This is what the PI CLI looks like.
It shows me the commands that it supports and the options that it supports.
So we understand the difference between them.
PI has a concept of extensions.
So, you know, PI install extension.
For example, I created the Devon extension.
If you remember, you know, let users log in via Devon.
## [07:30]
I can publish that on their store.
And then people get installed using, you know, PI install, PI remove.
And then a bunch of other commands that they support.
These are all the CLI commands.
Of course, there's a full TY scan that you can do everything.
Notice it is divided into two parts.
Every CLI will usually divide into these two parts.
One is commands, which basically means the top level things that you support.
That could be, you know, the command itself, PI.
That could be PI install.
That could be PI remove.
That could be PI config install.
That could be PI auth config install.
So there is no end to how deep of a command you can delete.
So, Git init is a command.
LS is a command.
Git commit is a command.
Git reset is a command.
Docker run is a command.
Docker build is a command.
## [08:00]
But there is deep depth you can go into.
You can have a lot of subcommands basically.
Basically, what I mean by this is.
If you are creating a CLI, you might have the first command, which is open code.
But have you guys use the DOCTL command or EKSCTL?
The second one is for, you know, Kubernetes inside AWS.
The first one is for authentication on DigitalOcean.
So whenever you use these CLIs, you know, you'll do something like this.
Doctl auth login.
So here, DOCTL is, you know, a top level command.
Writing DOCTL will do nothing.
It will just throw an error and say, you know, command not supported.
Writing DOCTL auth will also do nothing.
## [08:30]
It will say a command to support it.
Writing DOCTL auth login will actually be a valid command.
If I press enter over here.
Let's see if I have it.
I don't, I don't have it.
But when I write this, it will ask me things like, what is your username for DigitalOcean?
What is your password?
Or it will give me like a URL I pick on the URL I log in.
Things like this.
So every CLI can have deep level of, you know, commands that it supports.
For example, let's see if that is true.
If I do open code, if I do this open code help.
## [09:00]
If I do open code GitHub.
Notice this has a bunch of smaller sub commands.
Open code GitHub install.
Open code GitHub run.
So open code GitHub is not a command itself.
Open code GitHub is not a top level command.
It has a bunch of sub commands.
Open code is a top level command.
Yes.
Open code ACP is probably a top level command.
Open code run.
Some message is the same, you know, prompt while he's .
These are all top level commands.
Open code GitHub is not a top level command.
It has a bunch of sub commands.
So open code GitHub install is a sub command.
Open code GitHub run a sub command.
## [09:30]
And there's no limit to how deep you can go.
Open code auth, GitHub, Google, Microsoft.
Better example would be get there.
Open code authentication, enterprise, Google might be one command.
Open code authentication, enterprise, Facebook might be another command so on and so forth.
So this is like a recursive function that you have to create whenever you're writing code for this as well.
You'll be writing a bunch of these end commands.
You'll write the logic of what happens when the user runs open code GitHub install and open code GitHub run.
And using these two sub commands, you'll create a command.
So eventually when we'll be writing our code, we'll write some sort of a, you know, command for open code GitHub run.
## [10:00]
And we'll write, you know, whatever the other one was open code GitHub install.
And then we create a parent command out of these, which will be open code GitHub.
And then there will be, of course, a parent command on top of these, which will be open code.
And there might be other, you know, similar to this, for example, we saw open code run.
So that will be the second top level command.
Open code run can be run independently.
But open code GitHub can not be run independently.
So if there are any questions, let me know.
Along with commands, there is a section of options, which basically is, you know, in commands,
for example, by install, and then the full source that is a path level input by install, you
## [10:30]
know, by not depth, that the sections that are created slash something like that.
That is a URL, but it also gives you a bunch of options, specifically national.
Describe what exactly national is.
Or maybe not.
That just means, you know, a bunch of options.
So by install source and I can pass one of these, you know, options as an input.
## [11:00]
There are two ways you can provide inputs to us here.
Like either path parameters like this.
For example, if you remember curl, curl method was curl and then options and then the URL.
So this is a path parameter that you have to pass.
These are optional arguments or optional options that you can pass.
Things like -t.
What is the body of the, you know, JSON -o.
CONC file input that comes from, you know, the backend.
-user agent.
Do you want to pass the user agent as a server or Firefox or Google Chrome?
So on and so forth.
Toh, every CLI will have the final CLI when you are open code GitHub.
You can pass a bunch of options.
You can pass a bunch of path parameters.
## [11:30]
Here, optionals are, as the name suggests, optionals.
But they're optional.
You don't have to pass them.
But path parameters are necessary.
Okay.
Good example of options includes.
Hit commit.
And then dash M high.
So dash M high is an optional.
If you don't pass it.
If you ever try to just commit.
Hit add dot.
What is dot?
Is it a path parameter or is it a option?
Path parameter, right?
Exactly.
It is required.
When you see plans like these, that means there are options.
And you don't see a flag like this.
Hit add dot.
Hit add dash dash path dot.
Okay.
## [12:00]
Hit commit dash M high Ls dash AL.
All three of these are options.
Our CLI is also going to support something like this.
Open code debug is a command, which has a bunch of sub commands like these.
Open code.
There is no, this command does not do anything.
It just shows you what sub commands exist.
And then you can do open code debug config, open code debug RG, so on and so forth.
These are the end level commands that open code supports.
Open code debug config.
Open code debug config is the actual command.
Open code debug is a top level command.
Hopefully you get the idea.
Open code debug config shows you the actual configuration of your open code.
This is just because of commands it supports.
How to make the CLI in NodeJS.
## [12:30]
So let's say we want to get a CLI that supports, you know, providers, models, and agents.
Think, think.
When I say agents, I just mean, you know, the command that will actually let you spawn an
agent or run an agent.
So three commands we want to support.
Providers, that lets the user sync their authentication to providers.
For example, I can go to Android and get myself an API key.
And then open code providers add, Gemini API key will add my Gemini key.
Open code models, provider, it'll basically let me list all the models.
Open code models, this will show me all the models we support.
For a specific provider.
We should also have a command that lets us change the default model.
## [13:00]
Do I want to use C25 or C254?
And then lastly, open code agents.
If you look at the final set of commands you want to support, we want to support something
like this.
Open code providers list that lists things like Anthropically Google and OpenAI.
Open code providers, login, dash dash providers, Gemini dash dash API key, the API key that
you have for Gemini.
This specific command should let the user update their API key.
There are two ways to do authentication.
We have learned that already.
This does not yet require you to do the other way of authentication, which is OAuth.
It only requires, you can do that.
Your application will not be blocked by Anthropically most probably.
And hence, you know, if you want, we can also support login via OAuth over here.
What we support right now is just login via API key.
This lets you log out, which basically clears your API key.
## [13:30]
This lets you set the default model.
This should probably be model and not provider.
What specific default model do you want to use to interact, you know, during the last
command.
The last command here, that is the command that is actually supposed to spawn an agent, write
a system prompt, give it all the context to run the loop and fix the issue.
The final command run.
The user needs to come logging to their provider, set a specific model.
Ideally it should be open code model set Gemini and not open code provider set Gemini.
And open code model just lists out all the models that they support.
This is the CLI that you want to make.
After you do all of that and run the final command, we want to see was the agent actually
able to make the changes in your project.
## [14:00]
Okay.
Maybe one more argument here should be the directory.
Like which directory do you want to run open code in here?
Because you know, you might want to run it in a different project, whatever local
project.
Okay.
Commander and YARGs are the two popular frameworks for writing CLIs.
Syntax wise, they're not too different.
Both have, you know, pros and cons to read about them.
We're going to use commander, but not very difficult to go from here to here.
In the end, logic needs to be written by you.
This just makes it very easy to expose the CLI.
We'll see what that means.
To create a CLI, these are the steps.
You initialize a new one project.
You add commander as a dependency.
You define the boilerplate for all of your commands.
So you basically write the code that you need to run the CLI.
## [14:30]
It will not do anything.
There is no logic that you have written.
But the CLI should work.
You should be able to see, you know, if you write dash dash help,
you should be able to see all the sub commands just like this.
If you go to a sub command and write dash dash help, it'll show you all the sub commands.
So we need to write the full CLI boilerplate first.
It's like defining all of your endpoints without any logic inside it.
Or HTTP endpoints without any logic.
And finally we write all the logic.
Because you know, only one command will be different.
This is how you define a top level command in a commander.
You import program from commander program dot name dot description dot version dot add command.
## [15:00]
Whatever commands you support.
For example, in our case, we need to support open code space models.
That is the first command we need to support.
What is the goal of this command?
It is to return you all the models that we currently support.
So open code is a top level CLI that we define and we add the first sub command to it,
which is this models command.
What does the models command object export?
It exports a new command.
The name of the command is models.
The description is this thing.
These are the options that it supports.
This is the one option that this guy supports.
In the future, we might have CLIs that support multiple options or commands that support multiple options.
This simply import has one option dash M.
## [15:30]
It just returns the details of that model.
It should be optional also.
Let's read through this.
Dash M or dash dash model are the two flags that you can pass.
You are supposed to pass a model name right after that.
This is the description.
What does this person see next to?
This is the description for it, right?
To make sure when the user comes on our open code models dash dash help detail.
This is the description that they should see.
And this should be more descriptive.
This should be, you know, this represents the model name that you want the details for.
And by default, the default value I'm giving us all, which means that the user doesn't pass anything.
Then options dot model would be all.
## [16:00]
And if options dot model is all, we can write logic over here to return all the models.
If options dot model is not all specific model like Gemini, then we can simply return the details of Gemini.
That includes, you know, input token cost, output token cost, context window, name of the model, slug of the models, version of the model, when it was a release cut off date, so on and so forth.
Is this clear?
Just writing this much code and running it will let you run the command open code.
We'll let you run the command open code models.
And if you want, you can run open code models, dash name, Gemini, and what you will see over here log would be models, Gemini or model, Gemini.
## [16:30]
This is clear.
Anyone have any questions here?
Not confusing at all.
Okay.
Cool.
Okay.
Next thing would be the next command, which was the agent command, which actually runs the agent.
We define another five agent, but yes.
These are options.
These are not separate.
These are this thing, dash H dash dash help dash B dash dash version.
All of these, these are eight specific command options.
These are subcommands.
Subcommands.
## [17:00]
We are getting only top level commands.
We have created one top level command open code models.
We are getting the second top level command open code agent.
Open code providers, which has subcommands.
This is the easy one.
So let's do this first.
Very simple.
Just add the same thing over here.
Define your flags over here for the agent command.
What should the options be prompt?
What does the user want?
Figure out what is the issue in this project.
You can call it dash B the prompt.
Same thing.
Open code agent dash B the prompt, whatever the user wants to use.
Any other things we can add over here.
We can add the model name.
Okay.
Whatever is the default model anymore.
It's model we use.
We can add that as another option.
If you want.
## [17:30]
Both of these, as you mentioned, are top level commands.
So this is only open code models and open code agent.
Now comes our certificate one.
If I run this, 1CI.js, which eventually we can, you know, convert into a binary.
So it looks like open code.
And it says 1CI.js, eventually you can, you know, practice this as a binary.
And hence it is simply say open code.
Then whatever the name of your thing is.
Open code agent dash B what directly I am in.
So it simply logs that.
You can actually log here.
Eventually we will write the agent loop over here.
We write the system prompt.
The full loop over here.
Okay.
Eventually the, I've not shown the other files, right?
So subcommands.
But eventually the folder will look like this.
We will have a commands folder.
## [18:00]
Which has model.ts, agent.ts.
The two top level commands.
And then all the other three commands, which are subcommands.
Open code providers, login.
Open code providers, logout.
Open code providers, set provider.
Or set model.
But set code is fine for now.
I have defined in a separate folder.
These are all single set of subcommands.
Open code providers.
So by the end, the thing should look something like this.
If I write bun.ts, dash, dash, help.
It will show me that these are the commands that we support.
We support open code models and a bunch of options.
Open code agent and a bunch of options.
And open code providers.
Which has all the provider-related information.
If I run open code models, dash, dash, help.
## [18:30]
It shows me all the, you know, how can you interact with this guy.
Question is, you know, the question that you asked.
How does this work?
I want to leave it as an open question, but as you explore the repository, but let me just show you.
It's basically the diagram that I created a while back.
If I open my cursor.
If I open my cursor.
Let's look at index.ts, which is the CLI.
Notice it says program.name.discipline.version.
Add command, modules command, easy.
Agents command, easy.
Provider command is tough, because it has a bunch of subcommands.
## [19:00]
So again, let's look at provider command.
It is just another recursive command.
Just like top, I have defined a new program.
Then added three commands to it.
Top two commands to it.
Top two commands to it.
And then there's a command to it.
So you can go to login command.
And add a bunch of subcommands there.
And then there's no end to how much to it.
What I'm saying is open code providers supports nothing.
There is no callback added for this.
If someone writes open code providers.
Open code providers supports three subcommands.
Log in, log out, separate.
So if you go to the login command.
It looks very similar to what you saw before.
Log in command.
Let the user log in.
When the user logs in, they will provide us the provider.
For example, Gemini and the API key, which is the API they have for Gemini.
And then we can log in.
## [19:30]
The name of the provider and the API key.
The name of the provider and the API key.
The name of the provider and the API key.
So if you go to the login command, it looks very similar to what you saw before.
But you get the idea.
There's a deliberate bug left over here.
There's a deliberate bug left over here.
So if you go to the user logs in.
The user logs in, they will provide us the provider.
For example, Gemini and the API key.
And then eventually we can log in.
The name of the provider and the API key.
Okay.
Same for log out, same for set provider.
I will resume.
It's simple.
Now I can also, you know, run commands like.
Bunclite.ds providers.
So if I run this, it gives an error.
It's because there's a deliberate bug in there.
## [20:00]
So you don't want to figure out.
So let me not show that.
But you get the idea.
The bug was.
There's a deliberate bug left over here.
I would have written.
You know, this provider.
So providers have information.
And then if I would have written providers.
Log in dash.
Then, you know, this.
Log in subcommand exists over here.
And then there's no end to, you know, this.
If I want, I can not add an action here.
And add by subcommand share.
It would have been like.
Bunclite.ds provider.
Log in.
Google.
And then the flags.
As deep as I want.
Open code.
Providers can be a separate command.
Open codes provider.
Log in can be a separate command.
So if you want.
You can have a couple of commands.
Any more questions.
None.
All right.
Then you need to find the boilerplate code.
## [20:30]
That I've already written.
I've already written.
I've already pushed it on GitHub as well.
You guys can see.
The last thing is writing the logic for all the commands.
So here there are a few open questions.
For example.
If the user asks.
What all models do you support?
You can write open code models.
If you remember.
If you remember.
It will be.
It will be written.
It will be written.
I've already written.
I've already pushed it on GitHub as well.
You guys can see.
The last thing is writing the logic for all the commands.
So here there are a few open questions.
For example.
If the user asks.
What all models do you support?
You can write open code models.
If you remember.
If you remember.
It'll be written.
It'll list it out all the models that they support.
So when I write.
In our command.
## [21:00]
In our CLI open code models.
A list of models need to be spit out.
Where should this list come from?
Data.
Config on one side.
Where is the conflict store?
In the project.
In the project.
So you can make separate file.
Models.
Json.
So put it.
Okay.
If I do that.
And I release this project.
People will install my project.
When they install my project.
When they install my project.
Okay.
If I do that.
And I release this project.
Okay.
If I do that.
And I release this project.
People will install my project.
When they install my project.
My model will be in their machine.
Now let's say a new provider comes.
How will I send them the new provider?
I will have to upgrade my project.
## [21:30]
And then they will have to pull my upgrade.
Then they will be able to support.
Kimi can new version.
So that doesn't sound like that.
Okay.
How does that happen?
I get it.
You're saying we can add that.
We can add some sort of, you know, check.
Whenever open code starts.
So we can give them an option.
Okay.
We want to update.
There's an update.
Sure.
But it's still a little.
If a new model comes.
I should immediately be able to release it to all of my vendors.
So one was bundle it with your file.
With your folders.
The problem there is, you know.
If there's a new model that comes.
If there's a new model that comes.
I've got a release.
Only then will they see the new model.
Database.
Database.
Database.
Database.
Database.
## [22:00]
Database.
Database.
Database.
Database.
Database.
Database.
Database.
Database.
Database.
Database.
Database.
Database.
Database.
Okay.
So you're saying I should separately host.
API.opencode.com/models.
Which is a URL that I have.
And whenever people come.
They're going to hit.
Whenever this command runs.
One zali.ts models.
It should hit one of my API servers.
And you know.
You can.
It doesn't.
His point is also fair.
You don't necessarily need to put it in.
Behind an API server.
Might actually make sense to put it.
## [22:30]
In some sort of an object store.
And put a CDN in front of it.
It's not changing very often.
It's not user specific data.
It's open data.
Can coincide the CDN if you do that.
Cool.
Any other approach?
I think it should store the user.
It should store the user.
It should store the user.
It should be bundled with the project.
Okay.
It should be bundled with the project.
Okay.
Okay.
So when I'm installing open code.
I should only during that time.
Hit api.opencode.com/models.json.
Bring it to my machine.
And just keep it there.
If you add it to api.opencode.com/models.json.
But the user will not have it.
Because the user will not have it.
Because the user will not have it.
The user will not have it.
That is true.
That should also remain.
And a file system also should remain.
So that you can add a model.
That is true.
## [23:00]
So the user should be allowed to add more models.
So there should be a model.
That should also remain.
And a file system also should remain.
So that you can add more models.
The user should be allowed to add more models.
So there should be a model.
So there should be a file as well.
There should be a cloud version as well.
It is the next list of models that you support.
Yeah, one issue.
It is a 3d.
And a file system also should remain.
So that you can add more models.
The user should be allowed to add more models.
So there should be a file as well.
There should be a cloud version as well.
The next list of models that you support.
So every provider has.
What?
So every provider has.
What?
There is a model.
And a file system also should remain.
But the user will not have it.
Because the user will not have it.
Because the user will not have it.
Because the user will not have it.
Because the user will not have it.
Because the user will not have it.
Because the user will not have it.
Because the user will not have it.
That is true.
And a file system also should remain.
So that you can add more models.
So the user should be allowed to add more models.
## [23:30]
So the user should be allowed to add more models.
So there should be a file as well.
There should be a cloud version as well.
The next list of models that you support.
So every provider has.
Will have what?
A name?
Level.
List of models.
Every model list will have.
A name of the model.
Input token cost.
Output token cost.
Context window.
But the problem is.
The moment we go.
Like we have.
Okay.
Crop dot.
Get stream completion.
So it's constantly.
Function tools.
Agreed.
If you have a new provider.
This is models.
If a new lab comes today.
Then the source code will be changed.
I agree.
But if an old lab.
I agree.
## [24:00]
If a new lab comes today.
Then the source code will change.
I agree.
But if an old lab.
Releases a new model.
Only.
Then we can use that.
Only if we guarantee.
One fixed systems.
I agree.
I agree.
If there is a new.
Lab releases a new model.
And they change their SDKs itself.
So if we support.
Google.
Anthropics and OpenAI.
If there is a new company.
Thinking machines.
Of course.
We can hit.
We can hit.
So every provider.
We can hit.
That is also fine.
Perfect.
All these are right.
## [24:30]
There is no right or wrong answer here.
We know we need to keep refreshing it.
Which means we probably need to.
You know.
Hit something.
The question is you know.
Where should the model.
It is actually stored over here.
Sorry.
Should it be stored over here.
Should it be stored on the internet.
The answer is.
It does get stored on the internet for open code.
They get it from models.dev.
But this is actually a.
Sort of latest list of models.dev.
The company supports.
You guys know what models.dev do.
They take to e2b.
What e2b does.
And a bunch of other things.
Now they do a lot of.
This is a lot of.
That includes.
Sandboxes.
That includes.
In our case also.
We can probably get it from here.
We can have a source code.
That's it.
It is.
Now.
It is.
## [25:00]
It is.
It is.
It is.
I agree.
This should.
There should be a lazy way to get that.
You know.
Whenever I start.
Fifth time open code.
But generally.
You should stay.
Stay stored in the final system.
I agree.
Even.
If the internet is up.
If the internet is up.
There will be a better list.
If not.
That or lazy.
In our case also.
We can probably get it from here.
We can have a source code.
It doesn't matter.
But you know.
This has a full comprehensive list of all the models.
Open code models.
## [25:30]
So yeah.
The next one is.
Open code login.
When I log in.
Into a provider.
Where should my.
API token be stored.
Should be stored on a database.
Should be stored locally.
Locally.
Locally for security reasons.
Make sense.
Do you think open code stores it locally?
No.
We do the login.
We do the login on the providers.
You are.
No.
No.
That is for OAuth.
I am going to have OAuth.
If you log in by API key.
It is not that difficult.
Then it says you have to provide the API key.
Question is where does it store that?
Open code locally store it.
Open code.
Open code locally store it.
Did you guys see the videos?
## [26:00]
Did you guys see the videos?
You said.
You know.
They store things on the cloud.
Open code stores it on the cloud.
I thought open code stores it on the cloud.
Because when I saw that video.
He was mentioning this.
They store API keys on the cloud.
They don't do that though.
Open code also stores your API keys locally in the file.
So I simply said.
Whenever you come and add a new provider.
They do store it in the file system.
They do not store it somewhere on the internet.
Our API key is local.
Your API key remains local.
So actually it puts it in .local//open code.
So when I was logging into a few of these things.
This might be one of my real API keys for Google.
And this is my OAuth API key for Anthropic.
For my cloud code.
This I randomly added ASD as a key.
Just to test each other like me.
And this also I added a random Xiaomi ASD key.
So as you give it API keys, it just starts to dump them in this OAuth.
JSON.
It is not elliptic.
It is in plaintext.
Then also it is in plaintext.
It is in plaintext.
It is over HTTPS.
## [26:30]
Cool.
So whenever you support this command, the user is something.
You just need to keep maintaining this JSON.
The user is overriding.
Just overriding.
Just overriding the API key.
The user is testing.
Okay.
How do you do this?
How do you do this?
You're talking into a few of these things.
This might be one of my real API keys for Google.
This might be one of my real API keys for Google.
And this is my OAuth API key for Anthropic.
For my cloud code.
This I randomly added ASD as a key.
Just to test each other like me.
Cool.
So whenever you support this command, the user is something.
You just need to keep maintaining this JSON.
The user is overriding.
Just overriding the API key for that server.
GHC.
How do you do this?
The redirect URL logic to Google.
Okay.
You know.
How do you let the user log in by OAuth?
That is actually difficult.
You need to know a bit about OAuth.
## [27:00]
You need to figure out the redirect URL for every provider.
You know.
WinServe ka redirect URL.
And let the user go there.
They will approve the app.
Then you'll get the access token.
The fresh token.
You can dump those over here.
That covers the second command, which was logging.
I'm hoping the rest are easy.
Open code.
Again, this would probably change to open code models set to Gemini.
I mean, Gemini 3 flashes the default model I want to use and not providers.
So let's change this a bit.
This will list all the providers.
I'm hoping this is also simple.
If models dot dev slash API dot JSON, it turns you all the models.
It turns you all the providers along with it.
You just filter out all the models.
And that will be done with this.
Now comes the final command, which is, you know.
## [27:30]
Oh, this also is, you know, stored in a specific file.
What is the current default model that the user wants to use?
Assume most things are stored in a file or in some sort of an SQLite database.
Open code also maintains a local SQLite database.
Do you guys understand SQLite databases?
File both of us.
If file is not data at all, you don't have to install Postgres locally.
You don't have to install MongoDB locally.
Whenever, you know, you want to store data in a database, but you don't want your end user
to have Postgres on the machine.
Just use SQLite.
SQLite just dumps everything into a file.
And, you know, you can just use an SQL client to talk with.
To have a user put extra dependency runnings with me.
So we understand that the user does not need to install Postgres.
## [28:00]
User can system a file in all the data store, and you can, you know,
run transaction with proper queries.
You know, select style from S, Y, Z, things like these.
Now comes the main command that we need to support,
which is open code is attached to the final command.
What happens over here?
This is the CLI you can finish.
You know, I have 1 to 1.5 hours.
You get the idea.
You know, I've put the pattern in the pattern.
And whoever is able to finish all of it and tweaks the last one,
just ask me for an API.
I'll share it over here.
It has credits in it.
So you can finish the whole thing.
And I hope it doesn't take you more than two hours at max.
And I hope you have that much, you know, mental capacity until 6:00 to finish this.
## [28:30]
This can be, or you're going to do something else.
I'm okay either way, but I haven't really seen you guys code.
Okay.
So this is the part of code.
It is already bugging in there.
There are a bunch of bugs, which you need to debug.
Of course, you want to use AI.
We just want to see, you know, are you able to debug things yourself or not?
So intentional bugs are in there.
One thing we already talked about here, you know, this should change.
Open code provider, set Gemini.
You must see open code models, set Gemini.
Gemini 2, flash.
Gemini 3, flash.
And that is it.
First, you should probably finish the logic for 1 to 5.
And then you can dive into the logic for 6.
the logic for six when you complete the logic from one to five to show me and we'll give you an api
## [29:00]
key um then you can try to find you know start with a single loop like don't data loop just do
an lm call after you're able to do that see something then write the tools read tool write
tool and then do the agent loop and you'll finish it off so at least the next 13 minutes
we try to finish one to five and then the last one and a half hours we can go six this is the
starter code private time
## [29:30]
just take this ask devon to convert it into python and then just go from there
## [30:00]
so the way open code does it i was using the free models
## [30:30]
or i have seen this you know if i use a free ampi key and use an extensive model i just see the google
error you know you don't have enough
but basically all the commands that i have written
all six of these
need to be supported user can come and list providers google anthropic user can come login
into google give the google api user can come uh log out from the provider they want
log out from google user can come set the default model it will not be provider set it will be model set
## [31:00]
you can set okay my default model is gemini 2.5 flash my default model is opus 4.6 you can set that
uh open code models will simply show them all the models that we support currently you can
hardware into a file you can get from models.dev then lastly the main command
which is if the user runs this command after they've logged in whatever query they have asked
we should give you to answer that query that query could be you know what is this project
going here so the algorithm is to do a read read file tool tool call read the reading.md file
tell the user category this last command is the actual agent tool this is what she
did you know what is the actual agent tool that was like two years ago a cli jhabble office can
## [31:30]
tell me if you build me a project from scratch then i will do it not a t y but a c we have to
do something simple is the problem second i'm clear to anyone
