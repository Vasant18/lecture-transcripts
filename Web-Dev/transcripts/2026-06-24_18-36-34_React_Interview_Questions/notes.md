# React Interview Questions

## [00:00]
story and i am a software developer the purpose of creating this video is to help you all with
the interviews so if you want to get a job in react.js this video is going to be helpful as i
have covered some important topics of react.js or you can watch this video if you want to refresh
your memory or even if you are complete beginner since this is going to be a beginner friendly
course so here i will talk about react.js, jss and react virtual dom so whenever i'm talking about
these concepts i will exactly show you the examples and i will show you some visual representation
also with the help of these things you can visualize those things and you can memorize
those things for a longer period of time then you will learn how to set the react environment
if you don't know and then we will learn about the project structure of react.js after that you will
## [00:30]
create your first react component after creating it you will learn the rules of jsx so while you are
doing your code in react there are few things that you need to know so we will be discussing everything
in detail then you will know about props after that we will learn about react hooks now there are so
many different types of react hooks but in this video we are going to cover use state and use effect
hook then i'll show you react lifecycle methods visually how exactly it works and what exactly is
this lifecycle method then you will learn how to make api requests using xios so we are going to do
uh these api requests get will get put post and delete then there's something different so this
## [01:00]
tan stack query or the react query has been used used widely with some other data fetching library so
we will be discussing this tan stack query you will learn how to install and configure it into your
project then we will take some example of use query after that you will learn about tan stack dev
tools and how to use it and what are the benefits of using these dev tools and we will take some
examples as well so these are the topics that we will be discussing so i hope you will find this video
helpful before diving deep into react js these are the topics that you should know so you should have an
understanding of what exactly is react js what is jsx and what is the concept of react virtual dome so these are the
## [01:30]
things that i'm going to discuss with you right now so let's talk about react js now
everyone knows react is a javascript library and which is used to build single page application
so do you know what exactly is the meaning of single page application don't worry if you don't know this i will give you one example i will show you one example
okay so this is the official website of react js as you can see on my screen so currently i am in this tab
learn as you can see the url now i want to switch the tabs let's click here can you please uh notice
the behavior carefully every time i will switch the tabs my content is changing but my page is not
getting refreshed but when you do this in some traditional approach with some traditional technology
## [02:00]
your entire page will get refreshed so this thing is called single page application you are able to
navigate but your entire page is not getting refreshed let us now talk about jsx so jsx stands for
javascript xml and what it is it is a javascript syntax extension and with the help of this what you
can do you can embed your js object inside the html element i know it might sound really confusing and
complicated but trust me using jsx is quite simple let me demonstrate you with the help of an example
which is given on the official website of react js so let's take this example here as you can see i
have this const variable the name of variable is element and inside this we have something like h1 tag
## [02:30]
and uh some text written over here now if you read the statement it says this funny tag syntax is
neither a string nor html it is called jsx and it is a syntax extension to javascript now what does it mean
so let's discuss this if i read it separately then this is my html tag or html element right and if
i read this thing separately then this is my javascript variable but when you combine these two
things together it will become jsx all right we recommend using it with react to describe what the
ui should look like jsx may remind you of a template language but it comes with the full power of
javascript yes while using jsx you have access to javascript so you don't need to worry about anything
## [03:00]
you have full power over it and one more thing you have to keep in mind so if you're going with the
technology like typescript then the extension then the thing that you have to use will be tsx not jsx but when you're going with javascript then you have to use the extension
jsx to use jsx so just keep in mind and let's take one more example yeah this one so here i have this
variable called name and inside this a name is code so what if i want to print this name and i want to
display this name on ui with the inside dash one tag how will you integrate it it's really simple with
the help of curly braces you can integrate your javascript variable into your html element so this is
how you can use jsx and it's quite easy and don't worry about the syntax of jsx we are going to discuss
## [03:30]
everything in detail in this video react virtual dom is actually a very important topic and this has been asked in
many interviews also so just pay attention to this this is a very
and you know when we are talking about how react is really fast and how uh when you are doing any
changes your entire page will not be refreshed so react virtual dome plays a major role in that let's
see how so this is my paint tool uh so here i have drawn something so react virtual dom is nothing it is
a replica of original dom and dom stands for document object model right so you when you are building any
## [04:00]
website with the help of some traditional methods or with the help of some traditional technologies or even
with vanilla javascript what will happen when you modify a single node your entire page will be
refreshed right or even if you navigate to different tabs or different pages your entire page will
reload but that is not the case with react so this happens with the help of virtual dome now what will
happen as i told you earlier virtual dom is the replica of original dome so let's say this is my p tag this
node is my p tag and similarly this node is also going to be p tag since these both are replica everything
has to be same i made some modification in my p tag so my react dom will uh compare the changes with the
original dome so it will compare all the nodes and then it will detect oh only one change has been
## [04:30]
made to this particular node so instead of updating the entire page it will update this particular node
and hence uh the node will be updated without your page getting reload so this is how it works and this
is what makes react work really fast to create a project on react.js you need to set up the environment
first and for that you need two things a code editor and node.js when i'm talking about code.js you might have
different preferences and that's completely all right but i like to use visual studio code and i have
provided the download thing in the description so once you open that link you will see something
## [05:00]
like this on the ui here you have different options depending upon the system the os that you are
using so once you click on the download link it will download the installer for you just follow
along with the instructions and it will be downloaded on your system if you face any issue in installing
the vs code you can reach out to me in the comment section i will help you out now another thing that
you need is node.js now why do you need node.js so basically you need npm npm is node package manager so
your react is also a library right it is also kind of a package so when you download your node.js your npm gets
downloaded automatically so again i have provided the link in description you can check out the link
and once you open that link it will look like this on the ui so here you have different versions of
## [05:30]
node.js but just go with lts version lts is the long-term support version so now let's click here to
install it so you have this download button just click here and it will ask for the location just save it
and again it will download and install it for you just click on the installer and follow along the
instructions i will show you how it is done if you want you can read the segment i don't want to
and i want this npm package manager so i'm just selecting this and press next install install
okay once your node.js has been installed you will see this pop up on the screen and hopefully
## [06:00]
it is installed for you as well so you can just click here on finish and to check whatever version
you have installed and if you want to check if it is installed in your system or not you can do
one thing you can open command prompt okay and here you can write this command
by mistake i wrote node hyphen i didn't know that it was a command i was about to write node hyphen b
to check the version and it says the version is 20.3 13.1 you can also write like this
okay so it means your node has been installed successfully
once you're done with the installation part you are ready to create your new react.js project so for
## [06:30]
that i would suggest you to create a separate folder where you can keep all your projects so for me
this is my folder the name is learning and it's in d drive so i'll navigate to the d drive
and let's okay so here i'm going to write a command that will help me to create my new react project
it's called npx create react app and here you have to write any name and it has to be small letters
if you write something in capital it won't work you can try it out it will take some time depending
upon your internet speed and you will see something like this it is going to install all the necessary
## [07:00]
packages as you can see it is installing react react dom scripts and everything so let's give it a moment
after a few seconds you will be able to see something like this on your screen if your project
creation is successful if it is not if you're getting any error do let me know in the comments
i will reach out to you and i will try to help you out so for me it is done as as you can see
on your screen uh it is suggesting me some of the commands so my app is the name of my application
which i have created inside the learning folder so it is present here and it has node modules public
src and whatever project or whatever folder which are needed in react.js project so what i
## [07:30]
will do i will simply go inside this my app folder and i will write this command to open this in my visual studio code
so this is my project and to start this project you can go here and open the terminal open the new
terminal and here you can write the command mpn mpn start so this will simply start your dev server
and you will be able to see your react project here on the browser so congratulations this is your very
first project and now we are ready to learn more about react.js and now we will be creating something
we will be learning more and we will be diving deep into the world of react.js
## [08:00]
before you write your first react code let us understand the folder structure of react.js
while react doesn't really have a strict folder structure but still there are few things that
you should know so first thing is node modules so if you expand this you will see some of these
libraries now these are helpful for your react application with the help of these libraries you
are actually running your react application but one thing you need to keep in mind that when you are
pushing your changes to github or any other version control you don't have to push this particular
module so if you open your gitignore file you will see that node modules is ignored here it is
because all your dependencies are uh mentioned here in package.json file so you don't actually have to
## [08:30]
push this node module and it is actually very heavy folder so if you push it it is going to take a lot
of time and it is unnecessary now the next thing is public directory in the public directory you will
find some images you can store some images and you have this index.html file which is the entry point
of your react application now if you expand this src in src you are going to find a lot of things like
this app.css so this is the css for your entire application so it's kind of a global css app.json so through
app.json your actual js gets triggered and then this is the root js file of your react application
## [09:00]
index.js so in this you can see they have used app component we will discuss more about component
in the coming parts so right now just understand it is the app component and app component is nothing
it is this file app.js as you can see the name of function is app and all the code that you can
actually see on the screen right now this this has been written inside app.js only so i do one
thing let me simply remove everything and let me simply write hello okay so it means you can start
your coding part from app.js and then you have index.css this is css for your index.js file and then
## [09:30]
one of the most important file is package.json so package.json holds information about all the libraries
which you have installed in your application so suppose you have installed something let's say you have
installed xios for the api request you will be able to see the name and its version similarly like this
so it is very important file and this is how you can collaborate with other developers also so suppose
you have installed that xios now how will the other developer know that you have installed something
with the help of package.json only so the developer will have to run a simple command npm install to
## [10:00]
install all the packages which have been added or which has been used over here so this is actually
very important file and when we talk about package.json it holds the locked version of package.json so even if you
delete this file nothing will happen it will create automatically so let me show you how
and let's say i have run this command npmi you will see another package log.json will be formed over
here see so the most important file for package management or the library management is this package.json file
since now you have the basic idea about the project structure we can move forward and let's create
## [10:30]
our first component let me do one thing in the src i will create a new folder so this is always the best
approach whenever you are creating any component so there can be number of components in your project right
so for that let's create a folder and in this folder you can simply stack all your components you can
have home component you can have footer component you can have left nav right nav or anything you can
simply put everything over here while we are talking about components let me quickly give you an idea
about these components so again back to the react official website so here you can see there's a header
## [11:00]
and there's a left nav and there's some content in the center right so in my header you can see i have
some tabs so for every different route the route is changing right the route is changing but the header
is fixed this thing is fixed what i can do i can create one component and i can name it header and
i can reuse it everywhere i want so this is like this is how you can create the reusability of code in
react.js so and this approach is called the component based approach similarly on your left hand side you
can see you have this left nav only the content is changing right so what i can do i can dynamically pass
these content values to my left nav so right now i think everything seems to be really difficult but as we move
## [11:30]
forward you will see how these things are really easy to implement and these things are really you
know interesting also so this was a basic idea about components but you can also break this component
into another form like you can break this into molecular structures as well for example let's say
i have this learn tab over here and this is a button so this reference is also button community and blog
these all are same buttons with different labels so what i can do i can create one component with a button
and the label in it can be a prop i can get this value dynamic dynamically right and then i can use reuse this
particular button anywhere i want so this was just an example you can play around with your
## [12:00]
creativity and you can do whatever you want to do and whatever suits the best so after getting an idea
of the components let's create a basic component and it is going to be a button component so i'm just
writing the name button dot jsx remember jsx i i'm going to use jsx over here so it will have the react
features so i'm just importing react import react from react then i'm using function and the name of
function has to be same as a name of file and then we will have this return statement we will have this
let's say a button element and here i will write click me and then we will export this button don't
## [12:30]
worry i know you don't know about all these things i'm going to discuss everything with you but first
let's see how it is going to look on ui so after you have created this button you need to import this
button uh here in your index.js so just like you have imported app let me simply import the button
component which you have created right now okay let's go back to the browser so here's your button
component this is how you can create your component so right now what i did i directly imported this
in my index.js you can also do one thing in your app.js you can import it here as well and that is
## [13:00]
the good approach don't directly import everything in index.js because index.js is like the root thing
and here we have already imported app so whenever you are importing any component try to put all your
components here in app.js okay it says button is not defined i'm already getting an error let's fix this
error it is because i have uh you know defined this button over here but i have not imported it
on the top so i will import this button from this location and if you open it again so here's your
beautiful button i know it is not beautiful but here's your first component you have already created
## [13:30]
your very first component which was your button component so if someone asks you like what is a
component you can tell them that the component is the combination of your html css and javascript
so in this example this button was your html part or these functions were your javascript so we have not
used css yet but you can use it as well now let's discuss some rules of creating these components or
let's discuss some rules of jsx so let's start first thing right now if i check the ui i can see
only one button on the screen what if i want to add multiple buttons you can have multiple buttons in
your website right so let's try to add it so i will simply copy this command and paste it but at the
## [14:00]
time you paste it you're going to get some error let's ignore this error and save this and let's see
what will be the result in ui okay so here you are getting some errors your build has failed why is that
so this is the first rule of jsx so if you hover over here it will say jsx expression must have
one parent element so right now if you see you have this parent and then this parent so these two are
different nodes but according to jsx when you are using jsx you have to follow the rule so to resolve
this error what you can do you can create a div and then you can wrap all your conference all your
elements inside this div so now if you check the ui your error is gone but there's a problem with this
## [14:30]
approach now the problem is suppose you have already added multiple divs for multiple classes or for
multiple uh you know styling or css for anything so this div is going to be the extra one so if i
inspect it and check it here yeah can you see this i have this extra div over here what if you don't
want to add this div in the node so is it possible yes it is possible with the help of fragments now
what are fragments let me show you
these empty tags these are all fragments you can simply wrap all your elements inside this and it is
## [15:00]
following the rule of jsx and if you check your ui so right now you have this single div for app and
then you have these buttons you won't be able to see that extra div over here so this is how you can
use your fragment now i have two buttons on the ui what if i want to add a text input or the image so
let's use your html elements input and i'll remove this now it is giving error why because your jsx expects
you to close all the tasks including these tags also so even if you are using these tags in html without
closing it you have to close it here in jss otherwise it won't work and it will give you error so let me
## [15:30]
save this let me try to ignore this error and save this and let's see what will happen on the browser
again you will see the project will not get built and you will get some errors like this
so you always have to close all these tags so you have many uh tasks without the closing um
tag but you still have to close them here like this so this was the second rule of using jsx
moving on to the next rule now i will i will remove this i don't need it right now so i have added a
button and i can give a class to my button right so let me just write this class thing and btn okay if i
save this it won't give me any error but here in the console it will give me a warning it will say invalid dom
## [16:00]
property class did you mean class name so this is your third third rule of using jsx so whatever
property you are using or whatever attributes you are using you have to follow this camel case so if
i use class name you will see the error will be gone now that warning that was not error sorry that was
warning and that warning is gone now so this is how your um you know react will differentiate that this
class name is for the jsx components not for html elements so this is now your jsx and you have to follow
these rules similarly the next rule is whenever you are creating any component let's say right now the
name of my component is button and inside the button i have html elements so you have to follow this
## [16:30]
your name of the component should start with the capital letter as you can see in this example and
your html tag will be the small one this is how your react will differentiate between your html element
and your react component so at the time of import your react will know that this is a component and this
has to be imported rather than your html element so these are some rules that you need to follow
whenever you are using your jsx now let's discuss one more thing this one you already know so what
if i want to uh let's take one heading h1 tag i'm taking one h1 tag i would like to show you this
uh with this example hi what if i want to show your name over here dynamically it can be any name right
## [17:00]
so how will you do it so basically the question is how will you integrate your javascript into your html
so let's see how it can be done so i'm using a const variable let's say the name of this variable is
username and here i'm writing my name okay now i want to display this name on ui so with the help of curly
braces you can do it easily so here whatever variable name you have you can simply put it here
and if you check the browser okay so this is how it can be done so these are some rules that you
need to follow and if you are good with these rules then you will be good with jsx
## [17:30]
another simple yet very important topic is props so whenever we are talking about react you are going
to hear this word a lot so props are nothing props are properties so let me show you what properties
i'm talking about so coming back to your button.jsx so here in this button i have defined a class name
let's imagine a scenario in which i want to dynamically get this class name how will you do it you will do
it with the help of props to understand this in detail let's create a new component so under the
uh component folder i'm going to create a new file and i will name this user.js6 and then i will import
react from react now whenever you are using the react uh features you have to use this statement
## [18:00]
then i will write function and since this is a functional component we don't use class component
anymore so i'm going with the functional component in this series so this is the syntax for the
functional component you will write the function keyword then you will name your function so one rule is
whatever name you have given to your file use the same name for function it will create less confusion
among the developers and then you will have this return parentheses remember fragments i'm using it
here and then i'm using a simple h1 tag and here i'm writing hello okay i'll save it let's check the ui
this is my ui right now so these are your buttons from the button component now how will you display this
## [18:30]
thing on your ui so let's import this component in your app.js just like the way you imported your button
so let me try to import it i'm not getting any suggestion so i'll simply type it here and import
user from its location user okay i will save it but once i run this if you check the browser we are
going to get some error so the error is export default was not found in this component now what is the
meaning of this error let's find out so in the button component at the end we wrote this particular
statement so we have to use the same statement in your user component as well so instead of button you have
## [19:00]
to write your components name which is user in this case and if you save this it will work now the
meaning of this statement is like your component is now available to use so if you're not writing
this export statement it means you have created the component but it is kind of a private component
you can't use it anywhere so you have to keep this in mind whenever you are getting uh something
some error like export default was not defined so you just have to define it like this all right
now i have this user component now suppose i want to display my name over here like hello and
then my name how will i do it uh let's go back to this app.js and here i will pass the property uh let's
name this property as name or you can name it like username or anything whatever you want and here
## [19:30]
i'll pass a string in this string i will write my name you can write yours okay since in this component
you have passed this property how will you receive this property and you use a user component so the
answer is with the help of props or properties so under my user function i will use these parentheses
and i'll simply write props okay let's do one thing let's console this and let's see whatever value it has
inside it inspect and and so it says undefined uh let me check why oh my bad i will remove these
## [20:00]
parentheses from here okay now here comes the name so this was the property which i passed in my
component username and the value was the name so how will you get this and display it on ui that's also
very simple remember i told you about the curly braces with the help of curly braces you can integrate your
javascript with your html so this is how you will use your props as well okay so this is called props
props are nothing props are properties and this is how you can use props okay one more important thing
whenever you are using props you don't necessarily have to use this props name you can use any other
## [20:30]
name as well like abc or anything else also it will still work so and it still be a prop so whatever
name you are choosing it is up to you let's talk about react hooks so you must have heard about react
hooks so react hooks are nothing these are functions and with the help of these what you can do you can
use react features without actually writing a class you know there are so many features in react class
component but there was a problem like how to use those features in the react function component so
that's why react hooks were introduced in react version 16.8 so there are so many different types of
hooks but in this video we are going to discuss about use state and use effect hook so use state is used
## [21:00]
for the state management let's take an example and let's see how you can use this use state hook for
the state management let us now move to the code and this is your button.jsx here earlier i had like
two buttons let's change this some scenario a little bit i will have only one button and let's change
the text as well i want to display count now the thing which i want to implement is that there's going
to be one button on the ui like this and every time i press this button a count should be displayed
on the screen and the count should increase by one or two so basically there's going to be a variable
and it will start from zero and every time you will hit this button its value is going to be
incremented by one or two anything so let's see how it can be done with the help of use state hook
## [21:30]
so let's define the state variables first you can name it anything i'm just writing count so count
is the name of that state variable which you are going to increment and set count now set count is
nothing set count is a method which will actually help you to achieve this goal i'll show you how and
then you will write new state okay so these are the different hooks uh in react so we are not going to
discuss each one of them we will discuss uh use state and this use effect in this video
and in this you can provide the default value so for me it will start the counter will start from zero
## [22:00]
so i'll write zero and you can see on top once you write use state it will get imported in react as
well like this okay now what i want every time you will click this right so i have to use the event
on click so inside the button let's define the on click event sorry
set count i told you this is a method second is method which will help you to achieve your goal
so in this you have to provide your variable this state variable count and i want it to
get increment by one so i will write plus one if you want two three or anything else you can do it
and now after everything i want it to be displayed on the screen as well so remember with the help of
## [22:30]
parentheses you can do it so i will simply write this count state variable over here now let's check the
output so every time you are pressing the button what is happening your down state variable is
incrementing by one you can do one thing right now this count is getting displayed in the button itself
if you want you can display it here in the heading or any other tag as well let's do it uh let's say
i have an h3 and here i have count count i will remove it from here i will write increment
okay let's refresh this so this is how the use state hook works
## [23:00]
so use effect hook can do a lot of things so the first thing that we are going to talk about is react
life cycle methods now you can understand react life cycle method like a cycle from birth to death so
here we are talking about the cycle of your component so when your component first gets created it will
attach to the dom and that will be the first life cycle method it will call it component did mount
let me show you how it actually works now suppose this is your dom and it has different nodes suppose
you created a new component so once you create your new component it will also get attached to dom
and at this point now you want to execute something now you want to perform some operations you can do it
## [23:30]
with the help of use effect hook now the second scenario can be uh you did some updation in this
component you modified something and you did something so at the time of update now you want to perform some
operations again you can do it with the help of use effect hook now the third thing is suppose you
don't need this component anymore so what you can do you can simply remove it and this component
will be erased from the dom now after it is in the component now you want to perform something like
some cleaning functions or cleaning operations right so in that case also you can do that with the
help of use effect and that life cycle method is called component will unmount
## [24:00]
in this part we are going to see two things first we will learn how to make an api request with the help of
axios library and then we are going to use use effect for that api call so we are clubbing these two
things together and now you will see what is the syntax of use effect and how it can be used so the
first thing that you need to do is you need to install this uh library so you can copy this command and
go to your visual studio open the terminal and in the terminal simply paste this command and it will
install this library for you so to check if it has been installed or not you can go to your package.json
and you can check let me simply close this yeah if you can see this axios with some version written
## [24:30]
over here it means your library has been installed successfully so we are all set now in this i'm
using my user component so let me just clear this out i don't need these props anymore i will simply
clear this okay now right now i don't have any database i don't have any backing server i don't
have any api so i need some api to make api requests so for that i'm using this json placeholder
it is going to give me information of 10 users so if you go back you will see there's so many other
apis as well you can use anything you want so right now i'm using this one use this one so i will simply
copy this and let's go back to the visual studio now let's talk about the syntax of use effect so
## [25:00]
first of all you will need to write use effect okay once you write use effect you will see it will
be imported in your application if not then you will have to import it now it accepts a callback
function as you can see so let me declare it and this is the syntax easy right and here let's print
something i just wrote something else okay use effect called that's it now let's check the result
in the browser use effect call use effect called so this is how use effect works see i didn't
actually call this use effect any anywhere else so whenever you are creating any function you need
to call that function to make it work but that's not the case with use effect it will get called
## [25:30]
automatically now as you can see in the browser uh the use effect called this statement got printed
twice right how will you control this behavior i don't want it to print twice so with the help of
dependency array you can do it so this is the this is this thing is called dependency array so let me
refresh this page it is still showing twice because i'll show you react strict mode if you remove these
tags you will see it will be rendered once so like this is how you can control use effects behavior
okay now this thing is called component did mount life cycle you just added any component
## [26:00]
and now after adding the component you want to trigger something uh you can use use effect this way
now now with the help of this let's make some api call uh let's remove this console thing let's use
that xios library so for that uh let me create a function first const fetch data uh and then okay
so as you know that whenever you are making any api request it is going to give you promise right
so to deal with promise i'm using async await
and i missed it okay await xios dot get and i think i just i copied it but let me just copy it again
## [26:30]
i will paste it here and i will store the result somewhere let's say const
and now console log this result what am i printing and now you will need to call this function also so
i'm just calling it inside new effect the function has been called now let's check the result in the
browser here so this is how you can make an api call inside your use effect so if you expand this
data you will see the data of 10 users let us now work on displaying this data on ui so let me clear
## [27:00]
these things so we have a lot of information on my ui uh let me simply clear it from app.js i will
remove this button now i'm left with this hello now we will work on displaying this data here on the
ui let's see how you do it so again moving back to your user.jsx now for this i need to have a state
remember state variable with the help of you state you can manage the state of your application the same
thing so let's create a state const data data is the name of my state variable and the method
to update this is set data you can use any other name as well but this is the best approach whatever
name you have uh you are giving to this state variable use the same name for the method as well
## [27:30]
now you state okay i will keep it blank for now now let's do one thing whatever result you are
getting let's load that result in this variable how will you do it set data use the method and
inside this rest.data because your data is here in the data one okay now let's check if it is working or not
hit console log this data now you will not console log this set data because set data is a method
which is helping you to do all these things so basically you are storing all the information
inside the data only so you will console all the data now if you console all the data so this is
## [28:00]
the information that i'm getting now with the help of map function we are going to display this on ui
let's see how so now when you are using your javascript inside html you have to use
parentheses oh sorry curly braces so that's why a curly braces since i'm going to use javascript
functions data dot map i'm using map and here i hope this index is correct yes now it's going to
expect two things item and key okay so item is the value and the key is basically the index the number
okay and here i will use this you will get inside this i will use my list and let's go to the browser
## [28:30]
i just want to check one thing so if you expand this you're getting a lot of information you're getting
address company email and a lot of things for now i just want to display the name so i will pick item
dot name let's see so there comes your name so this is the list of your users now if i scroll down here
in the console you will see i'll i'll get a warning the warning is that i didn't use key prop so every
child should have unique key so how will you solve this warning inside you will mention this key and key
will be the same key that you have mentioned here in the map function now if you check the console that
## [29:00]
warning will be gone audience information so while you created this state variable you need to define
the data type as well for example the data which you are getting is an array so you have to define
its type here also to avoid any future errors so right now it worked but maybe it won't work for
you so that's why it is always a good practice to define the data type also
now friends you are aware how to make get api request with the help of axios now we are going
to see how you can make a post one so for that let's make another component i don't want to delete
anything from here so let's do that uh let's name it something like i'm gonna name it api request you can
## [29:30]
name it anything you want jsx okay let's import a react from react my bad okay now let's define
our function and the name of function is going to be same as the name of file so i'm just writing this
return and then here i'm going to make h3 tags and inside my h3 i'm going to write
let me simply beautify this format
okay now let's import this also oh sorry export this also export default
## [30:00]
and now import it into your app.js and let me also remove this we don't need it anymore
now let's check the output on the ui so now this component this is my uh user component and this is my
uh api request component so for now let's do one thing let's remove this user component because we
don't need it anymore i'm not deleting the component i'm just commenting it out from here so that you will
have a clear vision of what we are going to do now now to make an api request you need some uh backend
## [30:30]
server right but right now it is not available for me so let's do one thing in the previous example
also we use some dummy data right now also we are going to use some dummy api so let me show you one
uh website so this is dummyjsyc.com so here this is a really good example so what it is going to do
it is simulate a post request and will return a new created product with a new id so basically you
will have an idea how this thing is working so without actually having a server so let's do it but in this
example they have used uh this javascript fetch method to make this api request and to resolve
the promise they have used this then syntax i'm not going to use this as we are going with xios and
async await keyword so let's convert this code and let's do it with the help of xios but this is the
## [31:00]
api that we are going to use okay so i will simply copy this let's come back to our code and yeah now
remember you have to use use effect so let's use our use effect this is the syntax okay now here i'm
going to make a function post post data it is going to be async remember to handle the promises we use
async await keyword this is what we are going to do and then with the help of xios dot post just paste
## [31:30]
the api and then put a comma all right now let's see what we are going to post so let's take this example
so they are they are posting this title so we will also post the title we will change it let's write
something else here post request i'm just putting this here and also store this response here okay
after title we are going to use this headers as well
## [32:00]
that's it now let's do one thing let's console log this response and let's see what we are actually
getting here coming back to your ui
it is not visible i think i did some mistake let's check oh yeah i forgot to call this post data
function so let's call this function here like this and also let's define this dependency array
okay now this is what we did right and here in the data you will see an id with the title that you
have posted so this is how you can make a post request with the help of axios async await syntax
## [32:30]
let us now see how you can update the data with the help of axios put or patch method again we are
going to use uh the dummy api and this time this is the dummy api and if you open this link in a new
tab you will see it contains uh some information about the product so you can alter anything you
want in this example they have only changed the title but if you want you can change many things
so uh let's do one thing let's copy these four things we are going to change these four things okay
again coming back to the code now uh i'm not going to create a new component for this example if you
want you can create a new component let me simply change few things like put method and instead of
## [33:00]
this all right coming back to your use of it so here i will change the name of function just to make
it more clear it is going to be update data and here instead of course it is going to be put and let
me simply paste my api here i think i didn't copy the api i just copy yeah okay let's do one thing
let's paste the things which i want to modify here and now let me simply copy the api
okay now let's do some changes removing these double quotes
## [33:30]
okay now let's change the data so discount percentage 30 prices something something
and an apple mobile which is nothing like an apple okay nice one i'm writing something i actually wrote
something okay okay and here let me simply update the function name i think we are all set now let's
check the response in uh the ui so instead of these four things so here the title was iphone 9
description was this this this so we will get what we did here data okay now you can see the updated
## [34:00]
information so this is the price that we set and title is iphone 15 pro and discount percentage is
30 and description is something so that was easy right so this is how you can make a put request
and that's how it is done let us now see how you can make this delete request now again we are going
to use the dummy data and in this example they are using the same api that they have used for the
code or patch method now here what it is going to do it will simulate a delete request and will return
deleted product with is deleted and delete it on keys so what exactly you're going to get here is
## [34:30]
it it won't delete anything in the server it will simply give you this it's deleted true and
deleted on and the time that's it so if you're getting this response uh in the output it means
uh your api has worked so let's do it and now you don't actually have to do a lot of changes let's
do one thing let's change the title it is going to be the deep method now you know what to do so
instead of axios.put it is going to be axios.delete right you don't need uh these things here anymore
i will remove it and let's change the name of function as well only it is going to be delete data you can
name it anything now let's console the response and let's see if we are getting these two things or not
## [35:00]
okay let me simply expand it refresh it expand it later can you see something like this yeah
deleted on so i'm getting the time and it's deleted is true so it means our api has worked
as of now you have learned some important concepts of react.js and you have also learned how to make
a request with the help of axios async await keyword now in this part i'm going to talk about
a library called tan stack query or it was formerly known as the react query now what actually it does
## [35:30]
it makes the data fetching caching synchronizing updating the state uh service state really easy
for you now this might sound confusing but it is actually very helpful and we will do some practical
and with the help of those practical examples you will be able to understand why we are using tan
stack query nowadays now there are few uh things that you need to keep in mind so first we need to install
this after installing this we need to do some initial setup and after those initial setup you can use
the tan stack query in your project so now we are going to see how you can install this into your application
now let's see how we can install this into our applications now for everything i'm going to
## [36:00]
refer to this official document of tan stack now let's copy this command first we need to install
this library now how will you install it just open the terminal like the way you installed exeos
it is going to be same just paste this command over here and it will install this for you
now how will you check if it is actually installed or not so you will get some message here also
but still if you need to make sure you will go to your package.json and here you can verify
this tan stack query so it means it has been installed in your application now if you want
to use this before using it you need to do some uh setup now let's talk about those initial setup
search option and here you will find all the steps that you need to do before you can actually use
## [36:30]
it into your application so first thing is we need to create a client so what we are doing we are
creating a new instance of this query client so let me simply copy this and let's go to your
index.js because this is the root folder so if whatever you are doing it it is going to be applied
everywhere so this is what we want so i will simply copy this and paste it here and we do
need to import this query client as well query client okay like this now let's move forward to the next
step now you need to provide this query client to your application it means now you need to wrap your
entire application inside this query client so for that there is a tag called query client provider
## [37:00]
so now we are going to use this query client provider okay let's import this query client provider
and i will remove this react strict mode and here query client provider and now let me wrap this
entire app in within this query client provider and here in the client i will provide this query client
instance which we have created that's it so these are the steps that you need to do now you can use
this stamp stack query throughout your application and now let's see how you can use it and what is
the benefit of using it
## [37:30]
coming back to our user.j6 file now this is the same file where we where we made our uh get request
with the help of axios and async await keywords now why i chose this file because this is how we can
actually compare what is the difference when we are using tan stack query now let's do one thing uh
i'll go to my app.js remember we commented these things out now i will comment this out now i'm going
to need this user component so i will simply use it and this was the output now let's do one thing since
we are going to use tan stack query to make this api call let's see how it can be done and what are the
what are the changes that you actually need to make now the first thing is uh let's remove this state
## [38:00]
i don't need this state and also let's remove this data we will display this data with the help of
tan stack now and let's see how uh use effect you know what let's remove everything and let's do
everything from the beginning first of all i will need to create a function a function that will help me
to fetch this api or directly make an api call with the help of tan stack for that we are going to use
axios only so let me just create a function so it's going to be fetch data function
and here you're going to observe some differences for example earlier we used async await keyword
but we are not doing it anymore so it means we are have to we are going to get the promise but we
## [38:30]
will resolve that promise with the help of tan stack let's see how so let's do one thing let's simply
return the response of axios dot get and for the api i'm going to use the same api which we used earlier
simply compute and paste it here that's it one liner now coming back to the tan stack so there's a hook
called use query hook so this is a hook which is offered by tan stack you are able to use it here
because you have done some configuration in index.js so that's why these steps are actually very
important without that you won't be able to use any features of tan stack into your components
okay now let's uh learn more about this hook what it actually does it accepts some parameters
## [39:00]
so in uh for example here they have used query key and query function so this is what we are going to
use so this is an object so i will use the same okay let's remove these extra curly braces
let me tell you what exactly is this query key and what is this query function now query is nothing
this is like a unique id which we are providing with every api request so for example this is going
to be my api request about users so here i can provide this id get users okay and then in the
query function so in the query function you have to mention the function that you are using to actually
## [39:30]
fetch this api that's it easy now let's do one thing now this is the main part here comes the magic
const now this is going to provide a lot of things so this is the beauty of using tan stack remember
earlier when when you actually needed to uh you know store the data somewhere we used our uh use state hook
and similarly when you are dealing with errors and when you are dealing with is loading other states
you need to use some hook but here we have not used any use state or use effect so we are doing
it without with the help of tan stack now this is my data now if i console log this data
## [40:00]
you will see the similar response that we got earlier when we did it without the tan stack query
right the same thing let us now discuss some more features which are offered by this tan stack query
so as you can see on my screen this data was undefined then here the data actually appears now how
will you handle these kind of situations so let's discuss them so there are actually a lot of things
that tan query offers but right now we are not discussing each one of them so let's discuss
few things so right now you can see the data this data holds uh the response that you are getting from
the server right it says the last successfully resolved data for the query resolved data means
## [40:30]
it it actually handles the promise for you so you see we didn't use any async await keyword
without doing it tan stack did it for you so this is the beauty of tan stack now apart from this we are
going to use is loading state and is error so these two things will hold see it is true whenever the first
fetch of queries in flight it means when the data is not there so in this case when the data is undefined
the value of is loading is going to be true and error whenever there's some error in the api whenever
api returns some error the value of is error is going to be true now let's do one thing let's print
everything here i actually like to follow this method whenever i'm developing something i like to
console everything for better clarity so let's do it okay now let's check the output in ui oh my god
## [41:00]
let me refresh this okay now you see your data was undefined you know for better clarity let me simply
write something here
okay so when the data was undefined your loading was true and when the data is there your loading
will automatically become false and error is false because there's no error which is written from the
api so it means your api is working fine now see how seamless it is to use tan stack query we have not
used any state to hold these values it is automatically done by the stance tag query so i really love this
## [41:30]
now let's use these information and with the help of these informations let's render something on ui
so let's use this if error let's return a div
and here let's print something like loading okay let's do the same for error
and here i will write error and then this will be for data because i don't want to render this when
the data is undefined so in that case i will write this this data okay there you go let's check the
output stretch the page and let's check the behavior okay can you see that loading thing so it means
## [42:00]
when your data is undefined the loading will be true and when the loading will be true you can
see that loader thing it is because of the code that we have written so this is how you can handle
these situations with the help of tan stack query
whenever we are dealing with tan stack query it is always a good option to use dev tools now the
dev tool that tan query provides is very helpful as you can see the process which is happening
behind the scenes so let's install and let's see the practical so to install this dev tool i will
copy this command and i will paste it in my terminal
after doing this again you need to do some configuration so that you can use it in your
## [42:30]
project so for that uh i will copy this command we are simply importing this query react query dev
tool and you need to do the same thing in index.js
okay now you have to use it let's see how you can use it like this react query dev tool is initial is
open false okay now if you go to your browser can you see this thing so this is your dev tool so it
means we have installed it let me simply decrease the size of the screen it's too big
here you go now let's discuss some things a few things about this dev tool i will close this
## [43:00]
inspect we don't need it anymore as of now okay first thing is can you see this get users remember
something get users get user is the id the query key which we provided for this api request so that's
why it has to be unique so that you can identify between different api requests now if you click here you will
get some more information for example here you can see the number of data so this was the data that
we are getting right user information so you are getting all that information here the status is
200 so it means your api request was okay whatever you have in headers so you will get all these
information over here and then okay let's talk about these things so stale means when your data has
been uh received and it is not updated so we didn't do any updation in this data so this is a stale
## [43:30]
data let me do one thing let me refresh this page and let's see uh whatever activity it is doing here
can you see this just focus here on the stale so when i refresh this page the stale the value of
stale is zero can you see this it is happening really fast and the value for fetching becomes
true it is one so it means when you are actually refreshing your page what is happening your api call
has been made and while uh you are making any api call it means the fetching status is true once
you have fetched that data then it will go inside this state state it means your data is not new now
whenever you do any changes the status of this fresh will change because that will be some modification
## [44:00]
in your data and that will be the fresh data and so this is how this dev tool works and this is very useful
one more thing that i really love about this dev tool is this actions now with the help of these
actions you can do a lot of things first do you remember in the last part we used this data is
loading is error to trigger something on ui but due to this api returning success response we were not
able to test this error state right now how do you test it so when you are using some traditional
approach you will call this component somewhere else and you will do all the testing but it is not
required here when you are using tan stack so you have this option to trigger this error so it will
## [44:30]
actually you know stimulate this error for you so let's try it out when i press trigger error you will see
this error on the screen so this is how you can do your ui testing now let's restore it and let's
trigger this loading thing so when you have triggered loader so uh this loader will appear on the screen
and one more thing to notice about when you have triggered this loading thing you can see the state
is fetching so it means when you are actually fetching the data when your data has not arrived yet
then only loader will be there on the screen and this is how it works so it has changed the state
of this uh you know api or this application to fetching mode and that's how you can see the loader
on the screen okay let's restore it let's do uh one more thing so earlier when i was trying to check the
## [45:00]
status of fetching and stale data i had to refresh the page but it was not actually visible very
clearly because at the time your page refreshed your status was also changing so how will you actually
check the response how will you actually check the status so you have this option to refresh it so
just press this button and this is how it works okay so that's how powerful your tan stack dev tool is
one last topic that i'm going to discuss with you all is mutations earlier we discussed what is use query
and what you can do with the help of use query hook so let's learn about mutations so here it is written
unlike use queries mutations are typically used to create update delete data or perform server-side
## [45:30]
effects now it means with the help of use query hook you can only perform get api request but what
if you want to perform post put patch or delete request for that you're going to use mutations now let's
see how it is done coming back to your code so here i'm going to use this component my api request one
i have cleared everything now let's make a helper function now this helper function will help you to post the
data so i will name it post data again i'm going to use xeos and this time it's going to be post
## [46:00]
now remember i don't actually have my backend ready so i'm going to use some dummy data so i'm using this
one some dummy api and here i can actually see a lot of things let's do one thing let's uh let's post
this title okay so the title let's write something mutations okay this is going to be my title and my
helper function is ready now let's see how you can use the use mutation hook so first of all right
use mutation and it will be exported after that again it is going to expect some object so first
## [46:30]
thing is mutation function remember it was query function for use query so similarly we have mutation
function so in the mutation function let's mention this helper function that we are using
and let's do one thing let's use mutation key as well and remember this has to be unique for every
request so let's make mutation post you can write any name and let's do one more thing so here you have
these things uh on success what you can do when you when api response is success so you can have
the data right you will get the data and now with the help of this data let's do one thing let's console
## [47:00]
lock something.
## [47:30]
Let's create it successfully something like this and if you want you can show the data as
well.
And now let's let me store everything here inside mutation.
Now how will you trigger this mutation?
So for that, let me create a button, trigger mutation, I'm just writing something.
## [48:00]
And here on on click we will call this mutation function, mutation dot mutate.
This is how you do it.
Now let's check the result on UI.
Oh my god, what happened?
Back from update.
Oh, I think I know the issue, go to your button, put these.
Now when you will click the button, then only this mutation will be triggered.
Okay, now the error is gone.
Let me simply refresh the page to remove this.
## [48:30]
Go to mutations.
Now click the button.
Now the data is undefined.
I don't know why.
Let's check out the code.
Okay.
You need to return the response, then only it will show the data.
Okay.
Now let's try again.
Let me clear the console.
Trigger.
Okay.
Post created successfully.
And if you expand this data, you will see the title is mutations, the same title that
we wrote.
Now, if you'll just click here.
Now you will be able to see the details as well.
Like inside the data, you will see the same thing that you're getting in console.
Title and ID and the status and a lot of things.
So this is how your mutation works.
And this is how you can use your dev tool to check the status of your request.
