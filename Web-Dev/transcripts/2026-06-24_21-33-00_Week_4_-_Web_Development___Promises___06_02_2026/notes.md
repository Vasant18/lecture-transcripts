# Week 4 - Web Development | Promises | 06/02/2026

## [00:00]
hello hello who's everyone doing today how are you guys doing are you having a fun what is it
friday oh boy just stop to work uh full time i forget the relief that you get when you're
you know when it's friday night and you get to go out or whatever uh it is indeed cold i'm back
home uh and boy is it cold tell us about the ai india summit oh i have don't have enough context
i just know someone from the team reached out and eco are here can you guys hear me well hello
hello can you guys hear me well hello hello all right uh today will be only coming promises yes
uh what was i saying uh it's just happening in our campus but i don't have any idea or too much
## [00:30]
content i think it's like a bunch of ai people like smart people who are you know meeting uh i think
it's more for me to bless of a talk situation but i'm unsure um all right uh exam is coming on 15th
of february there are no updates it's going to be a little surprise maybe you guys will see if you're
prepared um uh so yeah uh what about the solana dip is a beautiful question um where is it now has
it reached 60 already um i don't know man when was that 200 i told my friend to max buy um and then
thankfully he didn't and now it's at 84 now now i've told him not to max buy so you know my good
investor instincts are kicking in um and as always i i'm going to sell low and then eventually buy
high all right uh what's the final process in which niche getting more placed um uh let me see i mean
## [01:00]
i can give you a rough idea mostly full stack very honestly uh for us it's full stack in web 3 some
gen ei companies uh but if i look at the super 30 placement stocks let's start from the top full
stack company mobile engineer in a full stack company um gen ei company gen ei company um full stack
company little bit of ai full stack company crypto company full stack company crypto company uh crypto
company full stack weird not full stack like iot but full stack company crypto company full stack
this is full stack full stack full stack full stack rush the nature is like crypto
## [01:30]
pavitraki was full stack this is crypto hermanis crypto imran is again iot full stack iot full stack
iot full stack iot full stack um nikhil was ai company but again a full stack incident mostly um
ai um crypto uh she case is i think like anytime so like slightly ai mostly full stack with an ai
company full stack um front end in like a crypto company um full stack as you can tell me full
stack mostly it's like a lot of good uh timeline of how people got placed um but yes it's mostly
## [02:00]
full stack um but a lot of full stack basically you might join a full stack company in a company
that's doing heavily something on top of gpt apis um a lot of people in crypto companies also doing you
know non-crypto stuff mobile engineer or front-end engineer um some very specific solana roles of you know
uh mostly indexing some defy some um what is through like hedge fund stuff validator stuff
uh three people went there um and uh yeah so basically if you're optimizing for probability
probably optimize for full stack um that's what you need engineers right like today even smart
contracts are very easy right i was talking to someone yesterday who works like consulting jobs for
uh two three crypto companies he consults as a uh you know what you call it smart contract
## [02:30]
engineer and he said most of my job is now you know yeah and you know thankfully i'm uh i have a
position in solana which is why people pay me this much but yeah they probably shouldn't um
so i would still say you know full stack is the most the place we need a lot of engineers why because
that's the thing that's changing very quickly um compared to you know um yeah research oh yeah you
know um smart contract writing oh yeah um in these two places you don't need a lot of engineering
expertise because you have to do it once uh and you know release cycles are really long
improvement i got to the validator or you know um there'd be a better model but other than that
the thousands of companies are built on top of this base layer is where a lot of hiring happens i would
optimize for that with that we kick things off today is promises um i will start off with a
## [03:00]
question and then we will proceed uh the question is going to be how many of us already know this is going
to be a mostly difficult class uh never an easy topic uh especially for complete
beginners a lot of times skipped um and you know gotten into later but how many of us already know
what are promises what are async functions uh maybe what are our first callbacks but you need to know
that um mostly promises um hey beautiful uh the ratio here is much better than the ratio in the web 3
um you know whatever quote um if you already know this i have might have an assignment for you um
mikey can you post the yesterday's super 30 assignment here so people can do that um mikey will post
that in the chat um mikey if you're here please post yesterday's full stack assignment super 30
## [03:30]
assignment here so the people who do no promises can probably just focus there for the people who don't
let's kick things off it's not an easy concept um starting from classes and then diving into what
our promises um we will go slow and hopefully i'll only optimize for the last 50% now i think 50%
already know this um so for the other 50% let's understand what is asynchronous programming we
understood a little bit of this last week what are classes in javascript which has nothing to do
with asynchronous programming it's just a general concept that that's used in not just javascript
it's used in java it's used in many other object-oriented languages um it's also a concept in
## [04:00]
javascript so we're going to start with that barring asynchronous on the side
asynchronous one slightly simpler concept to learn is classes in javascript there are many
primitive types in javascript we've understood a few of these let me open a fresh folder here
um this one right here let me write some basic javascript code that hopefully all of us understand
by now um let me delete this file i have an index.js file inside which i can write you know a bunch
of code for example i might write something like this let a equal to one let b equal to two
## [04:30]
function sum a comma b return a plus b and then i can console.log sum of whatever a comma b here
or i can just do this hopefully this is like very easy to digest what i'm doing over here if i run
node index.js um the code will execute and print what on the screen it will print three on the screen
i can also write this code like this let answer equal to this and then log just the answer variable
or i can do the other thing which is you know um simply write console.log of sum of one comma two
this is code that we understand here we're using primitives like integers we're using primitives
like integers integers are numbers or you know even decimal point numbers are fine but either way
## [05:00]
these are numbers in javascript we understand them we understand strings we understand boolears
these are the simple primitive types in javascript there are also complex types in javascript like
objects and arrays hopefully you remember these from the existing classes what is an object
something that looks like this let user equal to name harkirath age 21 and then if i log
user.name what gets printed on the screen is harkirath if i log user.age what gets printed on the screen
is 21 that is one thing the other thing is an array that looks something like this let r equal to one
two three four five and then i can write some code you know there are common dsa questions you might
## [05:30]
have heard of for example find the maximum value in this array find the minimum value find the second
minimum value so on and so forth um you know hopefully these are you know dsa questions you've
already done you understand what an array is what an object is there are also more complex types like
an array of object or object with arrays for example let user equal to name harkirath age 21 and then
you know my addresses can be an array or you know the cities that i live in can be an array i live in
deli chandigad and you know whatever mumbai let's say so here we have an object where one of the
values of these keys user.cities is an array so if i log user.cities it will print an array on the
## [06:00]
screen if i log user.cities of 0 it will print the 0th element in this array so user.cities is an
array user.cities of 0 prints you know deli on the screen over here for people who are looking for a
challenge actually here is a small side quest try coding the promise class yourself code the promise
class yourself this is like a good challenging problem to do you also have the soup 30 assignment
you can also try to code this for everyone else we understand primitive types let's understand
a slightly more complex type called classes in javascript not a javascript specific concept
used in many other languages classes in javascript or otherwise are a way to define a blueprint for
## [06:30]
creating objects but when i say objects here i don't mean these objects when i say objects here
i don't mean these objects yeh a different type of objects okay when you create classes then
also you create objects these are different type of objects they let you define blueprint for creating
objects but what if you know okay you know i want to create something like a i want to build
something like flappy bird what does the flappy bird game look like in the flappy bird game there
is a bird over here and then there are a bunch of rectangles that come right in the way there are a
bunch of rectangles that come on the way and you have to navigate through these rectangles that is
## [07:00]
how the flappy bird game is written each one of these rectangles if you look at it has like a x the x location it is at for example it might be at x
equal to 300 has a height for example the height of this you know rectangle might be 400
and you know has probably another variable is it at the top or is it at the bottom so is at the top
true so if you look at it any rectangle over here will probably have these three properties it might
also have a property like a width but the width is sort of constant for all of these rectangles let's
say it wasn't constant so in this case this could be a slightly thicker rectangle with a width of 20 this
## [07:30]
can be a thinner rectangle with a width of 10 for this rectangle x is a little more it's not at 300 it's at 500
height is a little less so height is not 400 but 200 this top is still true it's still at the top
the width is you know in this case 10 equals a slightly thinner rectangle what about the rectangle
over here what are the properties this rectangle needs same properties x is a little less than 500
so 400 height is you know somewhere around 250 i would say is top is it at the top no it is at the
bottom so is top is false and then finally the width is you know in close to the width of this one which
is 20 that's how i would define these three rectangles or many such rectangles these are the properties
these rectangles need to hold now it might happen my rectangles are also colored this one is red
## [08:00]
this one is green and this one is blue if that happens then of course you know you add another
property over here called color notice every rectangle has a bunch of properties it needs
to have you also want to over time this rectangle keeps on going to the left right that's what flappy
word is right use in flappy word you can either say the bird is moving forward or you can say that
the rectangles are moving towards the back let's say we say the world is moving towards the bird the
bird is not moving towards the world in that case you want this x2 degrees over time you want
this x2 degrees over time you want this x2 degrees over time so we sort of want we sort of want
here wherever i am storing all of these details for this rectangle it would be nice if i also get access to a
## [08:30]
function called move left that would move this to the left the function would be pretty simple it would
just decrease my x by one and you know that's how we move to the left but it would be nice if all of
these rectangles i can attach a function all of these rectangles i can attach a function that moves
this rectangle to the left which means the function body will be the same the function body for these
rectangles will be the same the function name will be the same but when i call that function on this
rectangle this rectangle will move to the left when i call that function on this rectangle it will move to
the left when i call the function on this rectangle this rectangle will move to the left when you want
## [09:00]
something like this a bunch of properties and functions attached to an object that is where you
create classes classes are used primarily when you want to not just create key value pairs x300 height
400 is top to width 20 but you also want to attach functions on top of these variables that add some
functionality to these variables this whole object actually represents a rectangle in the real world
it represents a rectangle over here over here over here and in this rectangle we want to attach functions
to it this is where classes are used in javascript classes are a way to define a blueprint for creating
## [09:30]
object a blueprint for creating object a class is a blueprint kyaar jo bhi is class ke object honge
whatever objects will exist on this class all of these objects will have number one an x variable
number two a height variable number three is top variable number four width variable and also every
object of this class will have a move left function that will decrease the x for that specific object by
can we do all of this without classes we can we can just create normal objects and we can define a
separate function called move left that will take that object as an input decrease the x by one we
## [10:00]
can do it but if you use classes it is much cleaner agar a classes use karte ho to you can define all of
this logic in one place here jo bhi class bane ki jo bhi object bane ga whatever objects are created
from this class there might be more rectangles in the future there might be hundreds of them and every
rectangle will have an x and a height and stop a width and will have a move left function that will do
something like this wouldn't it be nice if i can define a class called rectangle that looks something
like this that has some sort of a blueprint like this and then from this class i can create various
## [10:30]
objects object one object two object that is what classes let you do the syntax looks something like
this that's how you define a class this is how i sort of wrote it kyaar is class mein yi char variables
and there will be a function that looks like this to actually define a class in javascript the syntax
looks like this you write the keyword class followed by the name of the class in our case the name of the
class is rectangle because all these are various rectangles that we want class rectangle where
you always have to define a first function called constructor always is a wrong term there are also
classes that don't have constructors but generally whenever you define a class you define a constructor
## [11:00]
along with it us class ke andar aap ek function likhte ho called constructor now you might ask kya this
doesn't look like a function aapne function space constructor nahi likha hai you have simply written
constructor followed by the arguments and yes that is how you can write functions attached to classes or
inside classes you can simply write kyaar yeh raha constructor that exists for every class
every class that you are defining be it a rectangle class in the future a shape class a people class a dog class an animal class
you will number one attach a constructor to it and the constructor will take all the initial values of this
rectangle in this case yeh jo function hai is ka kaam yeh ki whenever a new object is created from the class
## [11:30]
whenever from this class a new rectangle is made the constructor will get called where the initial values will be passed as arguments
whenever an object is created from the class the constructor is called which attaches jo aapne width height color in this case
their rectangle only requires three things width height and color it does not actually require you know
is top variable jo hamne likhe hai normal rectangle just has a width and a height may be a color in flappy bird it might have ten different properties but generally if you want a rectangle it will need these three things let's say their use case is not flappy bird it's something else where what they do is kyaa constructor me jo width height or color milen hai hai
## [12:00]
those will get attached to a this variable ab yeh bhot kompikent hai this variable kaan se ha kya we have to learn about class we have to understand this new thing called constructor and then we also have to understand about this this variable yes these are the three things we need to understand kya this is how you define a class
this is how you define a class every class will have a constructor the goal of the constructor is kya this constructor gets called whenever a new object is created whenever I create a new rectangle the constructor function will get called it is supposed to construct the object it is supposed to create the object from this class and how does it create it attaches jho width height color aapne di hai hai to a this variable such that whenever area is called on this function this dot width would represent jis width se aapne osko initialize kya thai i repeat if you look at this class
## [12:30]
let's put replace this definition with you know the class that is created over here if you look at this class what does this class say kya jab bhi naya rectangle bana na hai whenever you want to create a new rectangle you will create it like this let r1 equal to new rectangle aap kod me isko ase likhoi let r1 equal to new rectangle where you will pass the initial width height and you know whatever in this case width height x is top in this specific use case the width of the rectangle 100 let's say you want to initialize a new rectangle with the width of 100 or 10 height of 10 and color of red that is how you initialize a new
## [13:00]
object r1 from this class is this object the same as the earlier objects you were learning about no j object is an object of a class versus something like this let r1
equal to you know something like this width 10 height 10 and then you know color red that's another way to define an object but when do you use classes you use classes in for many reasons there's a very important concept of you know not important but sort of
## [13:30]
necessary to learn concept of classes called inheritance we will learn about inheritance very soon but there are some benefits that come out of creating an object from a class rather than creating a raw
object like this what is one such benefit one such benefit is here when you have initialized r1 as a new rectangle object now you can call all the functions that are attached to that class r1 dot area if i log this what will it do it will
call the area function with this set to r1 object here r1 object dot width was set to whatever width was passed to the constructor that was 10 r1 object dot height was set to whatever height was passed over here that was 10 r1 object dot color was set to whatever color was passed over here that was red so r1 dot width is now 10 r1 dot height is 10 r1 dot color is set when you call r1 dot area this area function gets called with this set to r1 and hence what would r1 dot width and r1 dot height return it would return something like 100 which is exactly what we want as the area
## [14:00]
i had to define a function once and now i can call that function on various objects of that class this is just one object of the class i can create multiple objects of this class r1 is the first rectangle let r2 equal to new rectangle let's say this rectangle has a width of 100 height of 100 color of yellow then r2 dot you know whatever area would return you the area of the second rectangle so on and so forth it's a different way to write something that we could always write with these objects i can always define a function area that takes r1 as an input and does the same thing but this way the r1 object sort of has you know area function attached to it so i say it looks cleaner
## [14:30]
than doing something like this area of r1 this r1 dot area looks cleaner than writing an area function alike say that takes you know a rectangle as an input and returns whatever r1 dot width into r1 dot height you can still do it without classes most things that you can do with classes you can do without classes and with objects it's another syntax or cleaner syntax to create objects such that those object functions are also attached why are we learning about this the reason we are learning about this is because promise the actual thing we have to learn today is also a class the thing that we're learning today promises is also a class that someone has written just like we just wrote the rectangle class there is another
## [15:00]
class called the promise class that someone has already written that's the assignment that i gave but someone has already written this class to be able to use this class we would need to understand what classes are which is why that's exactly what we've done over here so if i take this code and you know paste it over here what have i done class rectangle has been defined it has a constructor the job of the constructor usually is this much only okay whatever initial values have been passed in this case notice i forgot to pass the color let me pass the color over here red the example that you see does not have the color passed it will still work but what will happen is this dot color will get set to undefined if i don't pass color over here it's not like it will complain or anything javascript is loosely
## [15:30]
typed you can always call a function without passing the third argument but what will be the problem this dot color will be set to undefined and hence whenever the paint function gets called it will print painting with colors undefined which is something we don't want and hence
## [16:00]
i pass the right color over here red and now i can call r1.area i can call r1.paint the paint function right now is very weird it is simply logging something but ideally you know in a game like
what is this flappy bird the paint functions job would be to paint the rectangle on the canvas which is you know something we can get to i have a video on youtube where i covered how flappy bird works and you know you can draw some inspiration as to what the paint function should do but obviously you know another function might be perimeter here
someone who defines area or a rectangle might need to know the perimeter of that rectangle which is simply
2 into this dot width plus this dot height hopefully that's simple enough r1 dot area and you can now also call r1 dot perimeter if i log this what should it log what is the perimeter of a rectangle with width 2 and height 4
## [16:30]
it's 12 so if i run this i see 12 on the screen this is a class that i have defined rectangle this is how i have used that class
const rectangle equal to new rectangle const rect equal to new rectangle and then i can log i can call the perimeter function attached to this class which will get
this rectangle with and multi added with this rectangle height and multiplied by and that is what this will
return over here what is returning is the perimeter so i should also name the variable correctly what i'm
## [17:00]
getting from here is the perimeter if i want i can also log the area of the rectangle
that is us defining our own class there are also classes that javascript provides you by default
and you know we have to write a constructor function a bunch of attached functions
what promises are or a bunch of other classes javascript provides you by default for example
there is a date class in javascript const d equal to new date ye syntax ham ne kaha dekha hai
const variable name equal to new something what is this this is again a class just like a while back
## [17:30]
we had created a rectangle class and called called const r equal to new rectangle similarly here i've defined
i've not defined the date class it already exists i've simply written const d equal to new date i have
used the date class what is the purpose of date class again it is a class it probably exposes a bunch of
functions to you just like area was a function exposed by us in the rectangle class this will expose functions
like dot get day as constant in here today it is sixth of february so d dot get day would probably return
you six or five based on you know zero base indexing it has zero base indexing hence it returns five
## [18:00]
if i do a d dot get month what do you expect it to return it returns one i think which is your month
number one that's february month number zero is january then similarly if i do d dot get year
what do you expect it to return it'll return something like you know 2026 so there is a date
class that is already defined that's how you use the date class and similarly there is a rectangle
class that i defined myself the syntax looks something like this hopefully that makes it clear
just another syntax that we have to remember but why did we introduce classes because it has some
properties um that make it sort of useful in a very big project one such property being inheritance and
## [18:30]
you know implementing interfaces which we come to when we reach interfaces um but asa kaha jata hai
it's probably true in a very big code base if you use classes in a few places it will make your code
cleaner to read compared to if you don't use classes even though a class is basically creating an object
and attaching functions to it you can always do it without a class but introducing classes will make
your code more readable in the long run key concepts there is the class declaration you declare a
class by using the class keyword constructor a special method inside the class that is called
when you create an instance of the class whenever i create an instance of the date class when i call
new date this date class ka jo constructor hai that gets called when we did the same thing in our
## [19:00]
rectangle class whenever you do const r equal to new rectangle this thing right here what actually is
happening is the constructor that is supposed to construct the object is getting called and what is the
constructor doing it is attaching to this rect the width height and color that were passed as arguments
over here methods functions that are defined inside the class can be used by all instances of the
class so you can always call you know rect.perimeter rect.areas or and so forth inheritance yeah
concept have we come to very soon static method is a concept we come to very soon get us in setters
again a concept we're coming to very soon do we understand itana do we understand creating
classes and creating objects on top of these classes let's do a poll
## [19:30]
90 percent understood anything specific that you did not understand i'll try to answer in q a
this variable is not clear that is a beautiful question always a confusing thing what does the
this variable do is this ka kya pun hai the this variable takes the shape of the object on which
functions are being called takes the shape takes the shape is a very wrong way to say it but
when you create a new object of a class when i say new rectangle what is happening is something like
## [20:00]
this is being stored in memory kya there is a new rectangle whose width is something you know
whatever the properties are that we have width is something height is something color is red and it
has these functions available there is a perimeter function available there is a area function available
now you can create many such rectangles ek rectangle to hai ni aasa aise kaafi saai rectangle hai
all of these rectangles have a perimeter function all of these rectangles have a area function
notice the perimeter function does not take any rectangle as an input agar classes nahi exist karti
## [20:30]
how would you create rectangles you do something like this let r1 equal to width 20 height 30 color
red let r2 equal to width 10 height 20 color green that's how you would create you know objects
you would create a separate function called area that would take the rectangle as an input and return
r.width into r.height that way if i call area with r1 it logs you know the area of the first rectangle if
i call area with r2 it logs the area of the second rectangle this we understand we have done it many
times not many times like in three classes but you get the idea defining an object calling a function
## [21:00]
that takes that object as an input is an easy thing what is the harder thing the harder thing is what we
are doing which is we have defined a class and this class ke andar we have an area function we have a
perimeter function notice in these functions we are not passing a rectangle as an input we are not
passing r1 just like i was passing r as a variable here so when you move from objects and creating
methods on top of those objects to classes which is what is done over here what you do is you define
a constructor whose job is to construct the object yeah jab banda let r1 equal to new rectangle karega
## [21:30]
he will give you the initial values ke width is one height is two color is right take those initial
values and attach it to a this variable ke jose ne initial value width ki di wo is rectangle ke
saath attach the this variable is equivalent to this r1 variable you know that's technically the wrong
statement but aisa mahan sakte ho ke r1.width ab one ke equal ho this dot height is equal to
whatever height the user passed as the input this dot color is whatever color the user passed as the input
what this will do is ki so r1 object bana hai is ke saath width height color are 1 2 and red just like
## [22:00]
ya haan pe width height color are 200 300 and red if i define a new object r2 which has a width of 100
height of 200 and color of let's say blue then this is the second object r2 jis ke saath the width
that is attached is something else height is something else color is something else but both of them
can call r1 dot area what would that print you know 1 into 2 that's 3 r2 dot area what will that print
100 into 200 when you print these two the area function gets called it doesn't get called with
r1 as an argument that i have access to here no i simply called r1 dot area which doesn't take any
## [22:30]
arguments but gives you access to this variable which will represent that specific object in the first
case when you call r1 dot area this would be the r1 variable and hence this dot width would be 1 this
dot height would be 2 in the second object when you call area this dot width would be 100 this dot height
would be 200 if you multiply them whatever you get the right thing so what does this mean it means
that this variable takes the shape of the current object on which the function is being called when
you're constructing this variable helps you construct the r1 object the r2 object when you're calling
## [23:00]
functions the this variable assumes the shape of whatever variable you're calling it on rather than
passing r1 as an input and doing r1 dot fit into r1 dot height what you do is you don't pass any arguments
and this variable takes the shape of whoever whichever object you're calling you know that specific
function on do we now understand what are classes in javascript while the poll runs there is also a
specific method known as a static method that you can describe over here 95 is good static methods
this area is what's called a non-static method this perimeter non-static method what does that
## [23:30]
mean you can call them like this you can also define a static method something like this who am i
you can't call r1 dot who am i you can't call r1 dot who am i as well on this it throws an error it says
r1 dot who am i is not a function aisa kaisa ho gaya r1 dot area is a function very well defined over
## [24:00]
here r1 dot perimeter if i call it will still work it is a function that exists on the class but when
i call r1 dot who am i which is this method right here it doesn't work if i remove static of course it
will work if i add static it doesn't work so what are static methods and why do you use them static
methods are methods which are attached or internal objects attached a static method you can call like
## [24:30]
this rectangle dot who am i this will not throw an error which means if you're calling it on the class that
means there are no attributes there is no width there is no height that has been created on an
object you are calling it directly on the class those are called static methods used in very specific
use cases if you've heard of singletons we have used we'll come to when they are used what is their
purpose but what are static methods in classes static methods are methods that are called directly on
the class what are non-static methods methods that are called on objects i can't call
rectangle dot area rectangle class dot area you can't call it because i have not created an object of the
## [25:00]
rectangle class yet there is no width height attached to an object in fact if you call it rectangle
dot area what would this variable be this variable banna hi there is no object that has been created
and hence calling rectangle dot area makes no sense calling creating an object let r equal to new
rectangle giving it a width height and a color and then calling r dot area does make sense so this is
correct what you saw before was incorrect you can't call area directly on the class but you can call
static methods directly on the class basically if you want to attach 45 methods to a class that you
## [25:30]
don't don't need an object for there are like some metadata functions that are just attached to the
class there are static methods used specifically it has two three use cases that you know we'll see
eventually great classes have a very specific you know it's like a very textbook definition of you
know why should you use classes and you know what is object oriented programming and you know what is
inheritance so we just have to understand it once let's quickly go through it um rarely will you create
classes that need inheritance in typescript i have almost never used it but like there are some
use cases where you can write modular code where you do use inheritance um but you know you don't
use it very often still something you have to learn so if you understand classes if we understand how
## [26:00]
you know this rectangle class was created let's quickly understand inheritance also um so let's say
i create the rectangle class which you know which has an area function and a whatever you know a
perimeter function and then it also has a paint function this car you know obviously the job is just to log
console.log painting with color whatever the color is which is distort color this class we can read i
have defined the class called rectangle the class has a constructor and now has three methods area
perimeter and paint let's say there is another class i create called the circle class let's say
## [26:30]
we are creating flappy bird where there are circular obstacles and rectangular obstacles here you would
probably need a constructor so you need a constructor which takes what as an input for a rectangle
does width and height make sense no what makes sense radius the only thing that makes sense is
radius because you know it is a circle circle clear that's the only property you need to define a
circle and then you know it should ideally also have an area function so you know area which would
you know in this case return something like 3.14 into this dot radius into this dot radius
hopefully this is like textbook math and you understand the area of a circle is this
and the perimeter of a circle is whatever 2 into this dot radius sorry what is it like 3 point
## [27:00]
this i totally forgot 2 into 3.14 into 2 pi r you then i think i think this is right i could be wrong
do you know i might be wrong like this is why i remember pi r square into pi r i think this is
fine and then lastly it will also need a function called paint which would again simply do whatever
the rectangle function did yeah functionality very common here both the shapes have a color both the
shapes have a method that looks very similar both the shapes should have a color sorry glass circle
should also have a color and both the shapes will have a paint method where if you log where you know
## [27:30]
the same thing is happening ideally something different would happen here you know rectangle gets painted a
certain way circle gets painted a certain way but assume it's the same for now let's say there's a
third class you have to define called square again there's a constructor what would a square have
it just have a side and the color this dot side equal to side this dot power equal to color
a function called area returns this dot side into this dot side a function called perimeter returns
three or sorry returns whatever two or four into this dot side and a function called
uh color which is the same as the function defined below sorry paint which is the same in all three of the
## [28:00]
classes which simply logs something so effectively i now created three classes the rectangle class has
width height color circle class has side color square has you know side and color circle has radius and
all three of them have one functionality that is very common so if you really look at it if you compare
the three classes let's open class number one let's put it over here the rectangle class let's open
class number two circle put it over here the circle class let's take class number three put it at the end
## [28:30]
which is the square class if you take these three classes is there some code that is sort of repeated
in all three for sure this paint method is exactly the same in all three in tino may paint method is
common also every shape that we create will have the same paint method every shape that we create will
always have a color variable set this is like incorrect i hope you guys understand this part is incorrect it
should be this dot color equal to color something like this though all three classes that i have
## [29:00]
defined have some code which is sort of repeated you know this code right here should be the same
as this code right here but i i forgot to write it then lastly this also has the same thing so
effectively this line of code is exactly the same in all three this dot color equal to color this
all classes take a color as an input all classes have a paint function what is one of the fundamental
properties in cs which is the dry rule which is don't repeat yourself if there is something
that is being repeated in your code again and again that's bad practice and you know you should avoid
## [29:30]
doing that we did that earlier with functions and now with inheritance we can do the same thing
inheritance in javascript classes allows one class to inherit properties and methods from another class
one class to inherit properties and methods from another class now we have three classes rectangle
circle and square and all three of them have some common functionalities which it would be nice
if they are all written in a single place in a parent class wouldn't it be nice if i could define
another class called the shape class kya rectangle circle and square are all shapes so what if i could
## [30:00]
define a shape class where i can have the paint function written only once the paint function written
only once and even jo color ko set karneka logic it's very simple logic but wouldn't it be nice if the
shape class has a constructor which takes color as an input and simply sets this dot color equal to
color something like this wouldn't that be great that is what inheritance lets you do it lets you define
a constructor and a bunch of methods a bunch of properties and a bunch of methods that are common
amongst all three of them inheritance in javascript class allows one class to inherit properties and
## [30:30]
methods from another class these three classes can inherit the color property and the paint method from
the shape class this mechanism enables code reuse exactly the example that we saw if the code is
being repeated in all three places versus it would be nice if i don't have to define it in three places
and only define it in one place making it easier to create new classes that are based on existing
ones without having to write duplicated code would it be nice agar may ne ye tino classes jo manai hai
rectangle circle and square i can define a class called shape where i can define a constructor which takes
## [31:00]
a color as an input sets the color to be whatever color is passed and has a paint method that we had
already defined in the above classes that i can remove from here i can remove from here i can remove from
the rectangle class paint method in here i will simply have it in the shape class that way this
common logic moves to the shape class and all three of these the rectangle the circle and square don't
need to have the method written over there secondly this dot color ki jo set karna hai that also i am
## [31:30]
doing in the parent class so i can also remove this from here i can remove this dot color equal to color
from here i can remove this dot equal to color from here it is already happening in the parent class
the way to attach these child classes to the parent classes is class rectangle extends the shape class
class circle extends the shape class class square extends the shape class what have i done i've said
this rectangle will inherit properties from the shape class shape class has a color a way to set the
color variable has a paint method i want to inherit those properties here the other thing is notice the
## [32:00]
color variable over here is disabled one more thing that you have to do is whenever the constructor is
called for a base class a child class aakoski parent class ka bhi constructor call karna pata hai something
like you know shape dot constructor with whatever inputs this constructor expects this constructor
expects color as an input and hence i have to call the parent class ka constructor with whatever
arguments it expects in this case the third argument is the color in this case the second argument is
the color so you need to extract the right argument that the parent class expects and pass that to the
parent classes constructor the way to do that is not shape dot constructor it is calling this super
## [32:30]
method super ka mata hai mera jo parent class hai us ke constructor ko call kardo with this color
property similarly in circle call my parent class with the color property similarly in square call my
parent class with the color property so what have we done there was one method that we offloaded to
the parent class kyunki this method is the same in all three the method is the same in all three which
is why we could move that function to the parent class if of course the method is different area is
different for rectangle square and circle hence unka logika ko hi lena paadega but the common
functionality can be extracted to a parent class that is what has happened here class shape has a
## [33:00]
constructor has a paint method that you can call class square circle rectangle have you know
extend the shape class constructor still takes the same thing but passes the color to the parent
class the parent class is go upset it is still getting set on the same this variable just like
this dot width and this dot height are getting attached to an r1 variable if i do like r1 equal
to new rectangle similarly this dot color also does the same thing but that codes the common code has
been moved to the parent class so if i now do const r1 equal to new rectangle which takes you know
width height and color as an input const c1 equal to new circle which takes you know radius and
## [33:30]
color as an input and then lastly const s1 equal to new square which takes you know side and color as
an input i can call r1 dot area that would call rectangle class me so area method which is this
thing right here to take the width and height of that rectangle multiply it and return i can call c1
dot area i can call s1 dot area i can also call s1 dot you know uh whatever the paint method i can
also call c1 dot paint method and now this paint method is defined in the parent class and not individually in
## [34:00]
the three cases so what did we do we basically moved this you know duplicated code yeah we moved
it to the parent class the parent class has a constructor the child classes don't set this you
know this dot color this dot color set logic and we moved it to the parent class the other extra
thing we did was in all three of these places we called you know super with whatever the color
argument was in this case the second argument in this case the third argument in this case the second
that's what inheritance is what is the benefit code reuse similar thing done over here you know
## [34:30]
there's a base class where there's a paint method you can still define area method here in the base
class but what does it do it throws an error base class me aap area method ko define to kar
if i want i can also define the area method here but what does the body do the body says area method
whoever inherited from me they should have implemented it so if i want in the shape class i can define the
area but whoever extends the shape class needs to override the area method yeah the shape class area
method is a very unusable method that just throws an error the square class actually overrides that
area method and you know returns something more substantial over here so if you want you can write
## [35:00]
this the area method here it's just throwing an error in this case kyunki agar the base class forgot to
implement it then you will see a very descriptive error like this agar may area manlo defined from
here from here and from the circle class now if i call you know dot area somewhere let's say here and
here it will throw a very clear error from the base class kya whoever has implemented me forgot to
implement the area method whoever has extended me forgot to implement this method uh another error comes
that i have to move the shape class to the top then i will define the rectangle class then i will define the
## [35:30]
circle class then i will define the square class all three of them extend shape shape has area method
defined but it expects the base classes to override it it expects whoever is extending me please override
the area method if you don't override the area method then my method will get called and i will
ensure i throw an error so that i tell the developer that if i now call node index.js it
throws an error that says the area method must be implemented by the subclass
and then you'll go you actually implement it return this dot width into this dot height and that way
## [36:00]
whenever area is now called on a rectangle this error doesn't get thrown the area method in the
base class actually overrides it so the subclass actually overrides the base class do we understand
the concept of inheritance not used as much sort of you know use a little bit good thing to know and
also good thing to use to eventually optimize code in various places um but you know not something we'll
touch for a while basically um all right do we understand this 95 percent is good slowly going down
to 89 percent very small quick five minute not in five minutes like two minute q a then i'll proceed
is is class still used in js yeah it is it is you'll find it in a few places mostly for you know this
## [36:30]
only case there's some functionality that you can extract out in a base class you do it um but
generally you know um it's not used as much the dot then promise is static uh no it isn't right
you define a new object let p equal to new promise and then you call p dot then so no it is not
static uh it is a non-static method uh use case classes in inheritance
actual when we actually you know see it in action um we can try to create something like flappy bird
where we see rectangles and circles as obstacles and there we can you know sort of force it in but
it's not as obvious right now because we're not hitting a case but there's a lot of common
functionality between two classes um but you will find you know use cases like these um please explain
## [37:00]
the super keyword the goal of the super keyword here is whenever the constructor is called for
one of these classes when you call super what it does is it calls the parent classes
construct this logic is not present here this dot color set if you want to be added here but either
way whenever a constructor is called for a class the first thing you have to do is call the constructor
of the parent class with the right arguments in this case the right argument is the third argument
here it expects the color and sets the color to you know whatever the input that the user gave and
## [37:30]
hence you need to call super at the top of your class with the exactor then and you know if you
do something like this it's fine it sort of works but you know the way the reason it was done
in javascript ke nahi bhai aap shape extend kar rahi ho sab se upa you have to super ko call
cat lines because there will be a constructor in your parent class that constructor might you know
require some arguments and you need to clearly specify what those arguments are you know if
let's say it took color and you know i don't know uh let's say it's like a 3d shape which has you
know width height and a depth and depth all of them will have right a square will have a depth
the rectangle will have a depth circle will have a depth in that case if you take depth as an input
then you know you need to tell the parent class ka instructor ke haa bhai jo inputs hai hai unmei the
## [38:00]
third argument was depth and the fourth argument was color to wo color depth expect kar rahi
haa pe depth kar rahi so you have to clearly tell it right you have to tell the parent class
ke kim ke sat call kar rahi whoever has written the parent class doesn't necessarily follow the same
conventions that you did here you wrote depth color he expects color depth that is why at the top you
always have to call super you're basically telling the parent class ke you know whatever this dot color um
and this dot yeh color mujeh user ne diya yeh depth mujeh user ne diya let's actually extend this more
let's say we do add the depth functionality let's say there's a shape class and you know we've added
depth here so hence we need to add depth to the circle class as well radius and then maybe depth and
## [38:30]
then color pass color and depth here square class again side depth and then color pass color comma depth
what if i have to define a new variable called a new function called volume what is the volume area
into depth right where should i define the area function agar mujeh area function define
so volume function should i define it individually in rectangle class like this square the volume
function is going to be return this dot width into this dot height into this dot depth then in square
## [39:00]
n in circle you could do that but effectively what is it it is this dot area function that already exists
into this dot depth and the same logic would be in the circle class this dot area is coming
but whatever you know return 3.14 into this dot radius into this dot radius the volume function
will effectively be the same in all three this dot area into this dot depth we can also move the volume
function again there's an area function here that should be this dot side into this dot side
the depth has been moved to the parent class because all shapes will have a depth now
## [39:30]
circle has a radius but depth is something that's common in all three of them whatever you want to call it
width you get the idea this is a shape the radius is sort of different for this and you know this
rectangle this rectangle has your width height this has radius but depth don't make common
it is just a variable that is you know whatever few centimeters here and few inches over here
so that is sort of common functionality that every shape will have hence the depth can be moved to the
parent class and the volume can also be moved to the parent class this dot area function into this dot
## [40:00]
depth now you might ask here this dot area yes but again it will get overwritten in the base
class rectangle area function and hence the volume function will call the area function of the
rectangle multiplied by that's the benefit of using you know um this class maybe you know here's another
good benefit the function can be moved you know to a common parent class than being an individual
base class i look at some more questions
then what do we need to do if use two different objects in a function then you'll define a function
let's say there's a function you know uh who has more area that can take you know shape one and
## [40:30]
shape two as an input and you can simply check you know s1.shape is greater than s2.shape or you
know if s1.shape is greater than s2.shape return or console.log first sorry not shape dot volume
is greater than s2.volume then you can say you know first shape has more area and then else you can
say something like second shape has more area and you know you can call who has more area with a new
rectangle which has you know 10 comma 10 comma 10 comma red and then new whatever uh circle with you know
## [41:00]
radius of very big a depth of very big and color of green of course you know the second shape here
has more volume and you know if you have a method that means both of them you can't create a connected
class with this one or these two that was your question you have to define a normal method that
will take both the objects of the classes and input and you know return whatever logic that looks like
this more questions in q a can a class have multiple parent it can if i'm not wrong let's say there is
this one and then there is this one shape two shape comma shape two can you do this i'm not super sure
## [41:30]
i think java it's possible it isn't no classes can only extend a single class and you know they are
over here is clearly stating that i think you can implement multiple classes um but what is implement
we come to you know later uh implements which it's a type of concept but i think you can implement
multiple base classes uh you know whatever something like this but to extend you can only extend
one class what is implement we come to when we each type script all right more questions before we
proceed to summarize there is this concept of classes in many languages including javascript
## [42:00]
classes are a way to define a blueprint for objects some of the common classes that we generally deal
with are the date class for example let d equal to new date so in this case date is a class it doesn't
take any arguments and you can call various methods on this object like get date and you know
get whatever day month minutes a lot of them you can call these methods on an object of the date
class this is the date class this is an object of the date class there is one more class there are
some more classes you know some commonly available classes are the date class there's a map class
## [42:30]
that you know lets you do something closer to what objects let you do objects where you can set
key value pairs get key value pairs you can also do it like this using maps um not an important
class to know right now promise is a an important sort of a class to know about um and calling
promises is easy defining your own promise is where things get hard um so in the end promise
is nothing but a class it is a class just like the date class just like the rectangle class just like
the square class you can also code the promise class yourself if you want it's like not very
difficult to code if you know async programming but what it introduces is like sort of weird and
hard to digest let's go through the official definition that looks like this a promise in
## [43:00]
a javascript class is an object the promise is a class there is a promise class or say you can
create objects so you know const p1 equal to new promise something like this let p1 equal to new
promise just like we did a let d equal to new date this is also known as a promise
ka object or you know this is the promise class this is an object of the promise class but generally
when we say promises we just mean this object a promise is an object that represents the eventual
completion or failure of an asynchronous operation and its resulting value that represents the
## [43:30]
eventual completion of an asynchronous operation and resulting value we have seen this before let's
create a new file called a.txt do remember this from the last class
const fs equal to require fs fs dot read file read file sync let you know whatever contents equal to
fs dot read file sync a.txt utf 8 if i log the contents it will print something like you know
whatever whatever i wrote in the file which was hi there file i was able to read it this is the
synchronous way of reading a file do we remember the asynchronous way we discussed in the last class
## [44:00]
there are io bound tasks and there are cpu bound tasks reading a file is an io bound task why because
when you basically call this function you ask the operating system okay please muche file the
contents they go an operating system will in its own time return you the contents that could take 10
milliseconds that could take 100 milliseconds that could take 20 seconds based on how busy the operating
system is in those 20 seconds your javascript thread remains stuck over here and hence we understood
there is another way to call it read file which is simply calling read file and not read file sync
when you do fs dot read file if you remember from the last class we give it the file that you want
## [44:30]
to read the encoding that you want to read it in and a callback function what is the third thing we
pass it if you remember a callback function you can define that function separately function after
file is read now the arguments here look weird but if you remember in the last class we discussed what
these arguments are but you can do something like this fs dot read file a.txt utf 8 after file is read
what this does is this asynchronous operation i am asking the operating system to read a file
## [45:00]
and jab bhi operating system is file co read it will through a callback queue if you remember through
the event loop eventually call this function where i can log the contents of this file why is this
complicated way of writing read file better than writing this simple way
if there are two ways you have to write file reading it is either writing it like this or writing it
like this of course the one below is so much easier to read but it is not performant because when you
## [45:30]
read a file synchronously it basically means that you ask the operating system to read to return you
the contents of the file and now whenever it returns the contents could be in 10 milliseconds could be in
100 milliseconds could be in 2000 milliseconds us ke baad you receive you know the final contents here
and for those 200 milliseconds 300 milliseconds your javascript thread couldn't do other things
apka javascript thread here atkara and us ke baad jab read how the contents read
why us ke baad if you had a for loop then that for loop runs after the contents have been read
but wouldn't it be nice if this for loop would have been running when the file was being read by the
operating system when the operating system was read by the operating system
## [46:00]
i would have been running this for loop exited the for loop and then whenever the file
contents would have been read i would have logged them that is exactly what the first
way lets you do this first way of reading the file not synchronously but asynchronously would
do what when you run this code this function will get registered fs.readfile will get called
with this file name with these encoding so on and so forth and this callback function
now the code will reach the next line and it will start to run the for loop
whenever the file is read the control will reach back to this function that is exactly what we did in
the last class everyone understands this from the last class these functions are called
## [46:30]
callback functions and what we are doing over here is an asynchronous function call of ensuring
whenever the file is read contents get printed and in the meanwhile the javascript thread is
you know doing other things that means you have not gone through the last class maybe you have
gone through the last class you've not done the assignments 90% understood 10% did not for the
10% this we have covered in the last class fairly well so please go to the last class before you
know you'll probably digest this for everyone else what was the promise an object that represents the
the eventual completion of an asynchronous operation and its resulting value a function that represents
## [47:00]
the either eventual completion of fs.readfile or if there's an error then it returns your error also
promise is an object that represents the eventual completion or failure of an asynchronous operation
callback looks like the same thing a callback function is a function that sort of represents
either the eventual completion or failure of the readfile asynchronous operation
so see promises are sort of an alternate to using callback functions before 2014 promises did not
## [47:30]
exist also callbacks were the only way to do asynchronous operations after 2015 promises were
introduced as an alternate but there is another way to read files which is the promissified way
which is a little you know better more readable bunch of benefits as to why you might want to use
promises over callbacks so promises are sort of an alternate of using callbacks slightly more modern
syntax and comes with a bunch of benefits but does the same thing definition looks very similar
what a promise does is the same thing as what a callbacks promises are used to handle asynchronous
operations more effectively than traditional callback functions providing a cleaner and more
## [48:00]
manageable way to deal with code that executes asynchronously such as reading a file doing a
database call doing an api call clocks if you remember set time out just a better way to do the same
now the question is how do you write a promise how do you use a promise
calling a promise is easy defining your own promises where things get hard so we'll start with the easy
there is a function that i have written over here you can take this function as a black box feel free to
take this function that i have written as a black box assume this function sort of exists just like if
## [48:30]
you remember set timeout is a function that you can use to call a callback function after a few seconds
console.log hi there let's say i ask you to print hi there to the screen five seconds after
the program runs so what code will you write you will write code like this you don't need to write
this i hope this part from the last class we remember if you want to call a function like callback or if
you want to print hi there on the screen after five seconds of starting the program then the code
looks something like this one two three four five hi there has been printed is set timeout a synchronous
## [49:00]
operation or an asynchronous operation let me do a poll select yes if you think it is a synchronous
operation select no if you think it is an asynchronous operation select yes if you think set
timeout is a synchronous operation select no if you think set timeout is an asynchronous operation
yes if synchronous no if asynchronous wow our fundamentals are super weak at this point
30 percent selected yes which is the incorrect answer set timeout
when you call set timeout the thread moves on to the next line of code where you might be doing
## [49:30]
whatever ctr equal to ctr plus i and then console dot log ctr something like this
## [50:00]
aisa thodi hai ki ahaan peh thread will get stuck and then after hyder gets printed only after that the
for loop will run no what would the output of this be option yes the yes option is the output would be
the counter which is you know whatever what's the sum from what a five zero five zero followed by
hyder option no is the output would be pahle hyder then five zero five zero when i run this program
will counter get printed first or will hyder get printed first let's do a poll and see how many
of us are able to understand this one if i run this program what gets printed first is it
## [50:30]
the counter variable or is it hi there select yes if you think it is the counter variable select no if
you think it is hi there
something i have 75 percent selected the right answer which was console.log counter 25 percent
selected the wrong answer or you know have missed the last class or are just answering things
incorrectly are you know bad students when you call set timeout set timeout is an asynchronous
function call this is exactly what we did last week when we were on this website and we saw the
visualization of what happens when code like this runs you guys not remember this last week we were
## [51:00]
visualizing this javascript asynchronous architecture here and you know if you remember when you run this
when you call set timeout it moves over here and then the for loop is running while the callback
function waits in the callback queue for loop keeps on running the callback function cannot interrupt
this only when the thread becomes free when the whole for loop becomes counter print
this gets pulled from the callback queue to the call stack if you don't understand this you have
missed the last class so please go to the last class but generally as you can see on the left even
## [51:30]
though the callback function hider is ready to be printed it will not get printed until the the javascript
thread sort of became free by logging counter and then hider got printed so the right answer was
this one right here and then you know hider will get printed
just like i called you know set timeout like this in the callback version which was the only way to
define set timeout or probably still the only way to know create a clock in javascript that runs a
function after three seconds there is a new syntax to do the same thing now and that is called
## [52:00]
the promisified syntax that is called the promisified syntax if you want to call it using
the more modern syntax then you know this is what the syntax looks like the only thing is this is not
a global function that is available to you this function exists in javascript my set timeout does
exist as a global variable if i write in my javascript console set timeout it is a function i can call set
timeout set timeout promisified is not a function that exists but if it did existed it would look something
like this that is why i said this is black box take this as a black box whatever is happening inside you
## [52:30]
know just paste it in your function in your you know and just close it assume this function is
accessible to you globally and javascript just gave you a set timeout promisified function it did not
because when javascript was introduced there were no promises and hence there was only the set timeout
function that we currently used set timeout promisified has not been added to the javascript spec as of yet and
hence we can define it ourselves how it is defined is a little complicated we'll come to it but
i'm just creating a new object of the promise class and then returning that object of the promise class
## [53:00]
if i call set timeout promisified with how many seconds ke baad mujhe this function ko call
and then i write dot then kya jab 3 second ho jaye or this clock is finished then call this function or
you can write it like this function call back console dot log hi there that is the simplest syntax of
calling a promisified async function what were we doing before a callback based async function we were
## [53:30]
calling what are we doing now we are calling a promisified async function how it became
promisified us pe baad me aayenge assuming this is a black box do we understand the syntactical
difference this is how you call set timeout without promises this is how you call set timeout
promisified with promises callback function eki hai aise bhi call ka sato kya kohi farak hai kohi farak
they are both calling it asynchronously they are both equally performant but this is traditionally
considered to be better syntax asa kaha jata hai yeh better syntax hai it's still debatable you know if
this is more readable or this is more readable but this is what you would expect
## [54:00]
modern javascript code to be written like this is how code was written until 2015
set timeout is something that is still written like this only but you know most other asynchronous
operations that were mentioned in the slide for example api calls or you know file io or database
calls are something that you usually write like this now and not like this what is the difference
dekha jai toh moata moata yaha be the function is called with the callback function and you know
bunch of other arguments yaha be the function is called with the other arguments and then you
cook say dot then callback kyaar jab yeh cheez ho jayegi tab yeh callback kyaar yeh kuch special
syntax hai is this like some special syntax no set timeout promisified
## [54:30]
returns you an object of the promise class yeh toh hume yaad hai it returns you an object of the
promise class so most probably whoever has defined the promise class whoever has defined the promise
class in there has a dot then function defined like this just like we had defined you know a
rectangle class and other than the constructor and everything else what was there there was a
area method in there and similarly whoever has defined the promise class that person has said
kyaar kabhi bhi koi promise hoga agar toh smek dot then function available just like i can do this
right new rectangle 200 300 dot area i can sort of call dot area on a rectangle class similarly i can
## [55:00]
call dot then on a object of the promise class just like i can call dot area on the object of a
rectangle class i can call dot then on the object of a promise class so promise class for the people
who are writing needs to look something like you know this of course it will have a constructor and
maybe other than the constructor it will have you know these two methods we'll come to the catch method
soon but kya yeh syntax samse pada jara hai do we understand how we move from slightly bad syntax to
slightly maybe better syntax okay debatable if it is better or not but agar koi apko bole ek ek
asynchronous promissified function ko call karo this is how you would call it you will not pass callback
## [55:30]
as an argument you will pass the other arguments and then do a dot then callback we can also write
if you know let's write the promissified version of fs.readfile also abhi tak how are we doing it fs.readfile
a.txt utf8 and then a callback function let's define it separately
that's how i was doing a non-promissified
a non-promissified fs.readfile ideally you should use the error variable as well if there
is an error you should log that error while reading the file why would there be an error
## [56:00]
maybe i'm writing a file that does not exist there is no a12.txt here so if i run this function with
a12.txt it will still call the callback but it will give me an error but if there is no error
then i will print data on the screen that is one way to
call fs.readfile which is now a function that might return you an error or might return your data
common question at this point is the answer is whoever wrote fs.readfile wrote it in a way
whenever the file is read the callback function will be called with error first data second so if i call
## [56:30]
this what do you expect to see you of course see error while reading the file it says fs is not defined
let me define it at the top fs now if i call this you expect to see an error or you expect to see error
while reading the file because this file doesn't exist error while reading the file but if i pass it a
write file that does exist it prints hide there on the screen which is the contents of this file so
hopefully it is clear what this does everyone understands and can read this code let's do a poll
because next we're going to write the promissified version of this code and you look
## [57:00]
at the promissified version of this code very common interview question that i asked from time
to time is convert fs.readfile to its promissified version so if eventually the benchmark for
an interview is going to be if someone is if i'm interviewing you one common question i asked is
ask is write the promissified version of fs fs readfile promissified colico
unfortunately fs library was written back in the day and you know the only function it exposed
was readfile it did not expose thiska promissified version how you write it again is a little hard
which is why you know i don't expect you to know this yet and i don't expect anyone to you know
also basically take this as a black box for now we can take this as a black box for now but
## [57:30]
eventually you should learn how these are written also file path encoding callback and then you know
return new promise
fs dot read file file path encoding
this is like a very good uh
very good litmus test of who has done a lot of javascript coding is if you ask them to create the
## [58:00]
promissified version of fs were they able to create it were they located right again i don't
expect anyone to understand this yet you can take this as a black box let me paste it in chat um
or you know in notion so you guys can just copy it from there just refresh the slides you should see
it um which one is it it is this slide right here let me also add this a function called fs file
promissified so if i now if you refresh this page you should see this code on your side as well
you don't have to understand yet what this code does so you can take this as a black box but how will you call
it fs read file promise file it it took the content the file name the encoding and the callback as an
## [58:30]
input as you move from callback based functions to promise based functions you pass the rest of the
arguments correctly same only but callback is not the third argument you write something like this dot then
if everything goes well call this callback function but a small detail the way promises made our lives
easier or you know the reason it's a better syntax is because you can actually do something like this
## [59:00]
here dot then callback function call call call call call or callback function exact data is a call
if everything went well then call callback with the right data but if something went wrong then called
you know callback error let's say another function if something went wrong then a different function
gets called function callback you know error that you can define if something went wrong
here you can define error while reading the file if everything is good you it will always be called
## [59:30]
with the right data you will not get error and data if you want you can totally change this function to
something like this and now you will you know the callback will get called with error and data but
generally the standard practice is that if anything goes well it will call
the first function that you've passed in dot then if something goes wrong then it will not call
whatever you passed in dot then it will call whatever you passed in dot catch
catch whenever you call a promissified version of any asynchronous function call if you call
basically if you call a promise you know or if you if you call a promissified function you can give
## [60:00]
it two callbacks a success callback and error callback how is it happening it's defined in this function
you don't have to understand this function yet if you use it as a black box we're able to call this
function with the right arguments if everything goes well callback gets called something goes back
callback error gets called let's confirm it when i call it with a dot txt what do we expect
it to log the data of a dot txt let me run it and it does say hi there over here if i give it a file
that does not exist then it says error while reading the file so now if there was a promissified
## [60:30]
function of fs that was written there isn't so we had to write it ourselves but if there was one that
was written i could totally define two separate callbacks yeah and i can call the promissified
function with only the arguments minus the callback
we are actually moving from callback based asynchronous function calls to promise based
asynchronous function calls which is why you call fs read promissified dot then
this is the syntax of calling a promissified function defining a promissified function whole
different discussion calling a promissified function happens like this rather than passing
## [61:00]
callback just like i can do let p equal to new rectangle i'm doing let p equal to new promise
i'm returning the promise from here effectively what i'm getting is an object of that promise
so that basically means on which i'm calling dot then dot catch what does that tell you that tells you
there is a promise class that probably has a constructor has a then method has a catch method
## [61:30]
that is exactly why i can call dot then on it or dot catch on it so do we understand how to call
a promissified async function not how to write one but how to call one let me do a poll
84 percent understood 83 percent understood i'll try to answer a few questions from q a
then i will proceed to the next section so please don't create a promise that's easier part
i know but like i mean only 84 percent understood it we can i can discuss creating
## [62:00]
problems later but not that easily um any questions later to the class
questions there's no clear benefit other than i mean we'll discuss a few downsides of callbacks
and upsides of promises um very soon uh but i prefer promises uh the website is called
in this right here latent flip.com uh any questions related to promises abhi tak
classes are not hosted as you could tell you know i had to write the base class at the top
what happens if you don't call dot then then it's the same as doing you know fs.read file a.txt you
## [62:30]
know some utf-8 and not passing a callback function or passing a empty callback function if you don't
call dot then but there is no function it can call to give you the contents so it's the same as doing
this okay you fired off a fs.read file call but you did nothing with the body that is what
happens if you don't call dot then that returns a promise is returning promise class and object of
the promise class you tell me let p equal to new promise return p so what is it returning is it
returning promise class or is it returning an object of the promise class it is returning an object of
the promise class right how are you doing data inside callback function of which not defined
## [63:00]
sorry how are you using data inside the callback function if it's not defined okay when i do
fs.read file and i give it a.txt and i give it utf-8 your question from what i can tell is
okay how am i using the data variable here when it is not defined already now again i am just creating a
## [63:30]
callback mehne a function bana diya ki jab bhi data aega isko call kate whenever data gets received
whenever this file gets read call this function that is what i have done i am not i am not defining i
have not done this let data equal to whatever like you did or something else this function doesn't return
anything fs.read file doesn't return anything it doesn't return you the data it calls this callback
whenever it gets the data that is what it does it does not return any data to you as such
when actually we apply promise in the real world application you'll just see them everywhere i
## [64:00]
mean if you open any codebase um you will see dot then in a lot of places so if i open this random
codebase and search for dot then notice yaha pe kya hai navigator clipboard dot then and you know
import notion something something dot then and you know fetch request dot then even this await syntax
that you see over here is basically you know a way to write promises what is this fetch dot then
so you will just see this in many places a lot of times or most of the times you will not have to
define them but you will have to call them and hence you need to know how to call a
promise right function which is do the function called followed by dot then and you know pass it
## [64:30]
the function where you want the control to each whenever the promise dissolves whenever the
promise finishes so we need to know the syntax of calling them because it will be used in many
places when we write you know bigger projects smaller projects if we store the promise in a variable
how does the syntax change yeah i mean it's how you would expect right let p equal to something and
then p dot then whatever if i store the promise in a variable i can you know write it like this
let p equal to something p dot then this thing dot catch this thing
can you see what is happening under the hood yes i can after we finish everything else we'll focus on
## [65:00]
using promises we'll not focus on writing our own promises today most probably so let's just finish
the rest of the things then we can see how to write them why define two callback functions when you
did resolve and reject in this in five promise five unfortunately or fortunately this is considered to
be cleaner here other sub sahih hua to callback will call we get called with the right data
agar kuchh galat hua to callback error will get called this is just traditionally considered to be
cleaner okay you know whenever you're you have very clear paths of sab sahih raha to your function
it's debatable if it's cleaner or not but it is considered to be cleaner which is why you have
to define two separate functions of sahih raha to his function control agar kuchh galat hua
## [65:30]
how does the javaset event look coordinate micro tasks becoming promises with micro tasks and
why does this ordering matter why that's a little out of my scope question um promises i don't know
if all promises are micro tasks uh oh sorry macro tasks i think that is true um but i will have to
you know look to answer this question i will take a screenshot of this that is a very good question
um but i'm unsure if promises specifically make certain callback functions you know macro or not
i don't think that is true though every promise you know when you're basically calling a promissified
function in the end you're doing some asynchronous function call like you did before right when i
wrote set time on promissified when i'm writing fsd file promissified in the end i'm calling
## [66:00]
fs dot read file um and hence i think their priority uh sort of remains the same like it would remain
before um what is promise pending um basically if you try to log promises you know let's say i wrote code
like this let p equal to something and p dot then and catch if i do you know set interval
every five seconds or every 500 seconds i log the promise something like this or every you know
maybe even faster um yeah this will always resolve something but basically if i if i log this promise
every 500 milliseconds you will notice let me call it with a dot txt
## [66:30]
it says promise either promise either promise either which basically means it's telling you
okay promise is all for you um but if the promise took really long but let me file
whatever you know if i add something like this here um let's say force the promise to resolve
only after you know five seconds how i've done that is again irrelevant um but now what i've done is
that callback function five seconds so for the first five seconds the promise will remain unresolved
the promise state would be pending okay the promise ka dot then call
after five seconds it the dot then gets called hi there gets printed over here and then the state of the
## [67:00]
the promise moves from pending to resolve the promise can either be in a pending state or in a resolved
state or in an error state pending the promise is still working resolved means everything went
good and you know error means something went wrong in the promise so if i do a you know if i read a file
that is bad then you know the state of the promise would be let's try to read this which doesn't exist
then the problem is sort of rejected as a promise is in the rejected state in this case notice what
gets long promise rejected and is rejected so the promise this p variable can be one of three states
## [67:30]
either resolved or rejected or pending pending that means that promise has neither reached this callback
nor reached this callback it is still pending more questions
yes i know i'm coming that way soon um can we do sync function to be promissified you can but there's no
point of it um yeah there's no point of callbacks in a synchronous function there's no point of a
promise in a synchronous function even though you can always write them um
someone wrote some code and said please explain this so let's try to copy it and see if we can paste it
## [68:00]
macro task micro task and script end so if you look at this code um what do you expect to be
printed there are many answers over here there is you know one followed by two followed by three
followed by four or it could be one followed by four followed by two followed by three it could
be one followed by you know two bunch of combination combinations um so here they've written
timeout is a macro task and promises at least the dumb promise resolve whatever you know you know
this is a little probably hard to read but what promise.resolve does is it returns an object of
the promise which resolves immediately basically promise almost immediately
## [68:30]
which is why what you expect to be printed is this followed by this i mean i would expect one four and
two and three but now that you've written macro micro over here i would hope maybe three comes first one
three four two comes first let's see if we run this it is one four three two one four three two yeah so
both these asynchronous options so eventually from the callback queue you know get pushed up the chain
but amongst them what got priority was three which was the micro tasks callback
## [69:00]
when there are micro tasks and macro tasks and you know one gets preferred over the other um which
again from the name i would have assumed macro gets preferred but seems like that's not the case
micro gets preferred over this the only confusing thing over here would be
so again this is you know you can think of it like a black box function you know empty promise
which returns this and what that does is what this black box function is doing is it is returning a
promise that immediately resolves the kali promise function which is very close to what's happening
here if you look at this it simply says start a clock for zero seconds which basically means you know
this code should almost immediately run that is exactly what an empty promise would do it would
immediately resolve more questions but the black box you declared resolve and reject and why declare
## [69:30]
callback and callback error again in the block whatever i've done the black box is like slightly
but basically this resolve and reject are something that whoever has defined the promise is using to
basically tell me when i call resolve over here is when you know a dot txt utf8
dot then callback when i call resolve here is when this callback function gets called so if you are
taking the task today of writing your own promise class you know this should give you some hint as
to how it should be written um okay whenever
## [70:00]
if you're writing this today this will give you some hint okay
the you it's like very complicated but i'll try to explain my best how this promise class is written
under the hood um the promise class how many arguments does it take it actually just takes one
argument which is a function so it is taking one argument which is a function which has two arguments
under it it's taking an argument as a function which itself has whenever you are going to call this
you are going to call it with two arguments you know resolve and reject um well that is why this
gets really complicated right um but yeah try to write it i won't get go more deeper into this if
## [70:30]
you want me to i can um but try writing this for the person for specifically to answer your
question resolve has nothing to do with your own callback function resolve
means that now the callback function is called reject so something went wrong and the user will
handle it on their own um you know on their own to log they want to end the software they want to
crash the software the user will decide that on their own in the catch callback um all right uh more
questions but black but callback q to fifo then two should be printed first again there's a concept of
## [71:00]
macro and micro tasks i'm sure someone will tell you um the one task might be preferred over the other
um even though you know two macro tasks will always be fifo two micro tasks will always be fifo but
amongst them there's a priority of one getting picked over the other um and someone's writing this
the promise is going to the micro task queue which is higher priority but the depths of it are not
clear to me yeah same i would have was basically yes i would assume the same thing okay one of the
reason 1432 got logged and you know the promise got logged before the set timeout was because
the promise callback is preferred over the set timeout micro tasks are preferred um can you explain
detail the concept i can if you want i can do that then we can try to write the promise
## [71:30]
class itself for the advanced people um one of the reasons promises are preferred is because
uh callbacks have this weird sort of a thing you know that you will see if let's say i ask you to
log high to the screen after one second hello after three more seconds and then hello there after five
more seconds the code would look something like this you have set timeout this function
called after one second which logs high there and then starts the second clock which logs hello
after five seconds whatever three seconds and then starts the third clock and then prints hello there
after five seconds if the question was log high after one second so you would write something like this
## [72:00]
set timeout function hi there after one second that's how you would write it but now if i say
hi there hone ke baad then start another clock that prints hello after three more seconds then the
code would change to this so on and so forth this is what is commonly known as callback hell okay
if you have to do one asynchronous operation followed by another asynchronous operation followed by the
asynchronous operation so on and so forth it you will see it gets skewed to the right over here
which is what's commonly known as uh callback hell um and there is like there are solutions to this
## [72:30]
if you write the code like this callback hell sort of goes away which is why i don't ever see the
point of you know people saying okay callbacks have callback hell so promises are better because
there is actually a way to you know get rid of callback hell um by sort of separating the functions
out like this um but either way people say you know whatever this is really bad very hard to read so
highly inundated code um and hence promises make this much cleaner um by doing something called promise
chaining um now again firstly you will have to define a promissified version of set time out
and let's say we try to solve the same problem yeah set time on promise if you have me one
second three second five second one after the other after the other what you will do is
you'll call set time on promissified with one second dot then after one second has gone
## [73:00]
the first promise resolves you want to log high on the screen then you want to start the
second clock so we will write something like set time on promissified three seconds dot then
after this is done print hello then set time on promissified again after five seconds dot then
and then you print the third thing so on and so forth this does the same thing this still has
callback hell it still has the same problem right it's still getting addicted to the right so this
## [73:30]
is like the wrong way to write uh change the promises when i say change the promises i mean
one other if you know after the first promise resolves uske baad you want to call the second
promise uske baad you want to call the third promise the better way to write it is something
like this here first promise dot then log this uh dot then start the second clock which is you know
whatever uh sorry something like this return set time on promissified three seconds dot then
## [74:00]
print hello return dot then this thing so this is another way to write the same thing what have i done
qr let me just make it even more cleaner to read something like this this syntax does not have
callback help as a right it's one below the other below the other the way i have written our promise
calls or the way i have done promise chaining is kya set timeout promissified dot then whenever it
resolves it will print either on the screen and it will return another promise which whenever resolved
## [74:30]
will print hello on the screen and will return another promise which whenever resolved will print hello
so the very long set timeout callback hell that we had this code wise this and this do the same thing
there is no difference in what is happening here and what is happening here in in terms of the final
thing they're doing there's still the same thing they would still you know print it in the same
orders at the same durations but isn't this code cleaner to read again it's very difficult um it's not
obviously sort of isn't but that's one of the you know interview question checkboxes okay what is the
back thing with callback callback health how can you improve it by promise chaining by chaining
## [75:00]
promises one after the other after the other in the same line rather than you know the way it was
happening over here do we understand what is promise chaining sorry uh what is callback hell and how
it is made better if you use promissified versions of the same asynchronous calls and chain them one
after the other rather than writing them like this do we understand the concept of promise chaining
and how it helps us you know get rid of um callback help
we'll take a pause here let me see what all is left to be covered in the slides today
## [75:30]
hmm yeah next class is probably going to be a lot of practice and async await i mean i think there's
enough we've done today sorry 10 24 um so i'll take a pause here um next class we'll give some
assignments um we have not yet learned how to write our own promises we'll learn that in the next class
async await syntax we'll learn in the next class um yeah that's pretty much the two difficult things
that are left we probably shouldn't spend a time writing our own promises abhi for complete beginners
um but if you want to still write it or you know do an offline video on it um but it's something
## [76:00]
that can come later as well without you know doing a bunch of practice which might be a little
problematic i don't mind um that is what we'll do in the next class which is async await syntax
and writing your own promises this or writing on promises the same thing writing on this
function is the same thing um callback hell i will recap one more time the reason we are
learning about callback hell is because it's a common interview question it's a very archaic thing
people might ask why are promises better than callbacks the answer is it's more readable syntax um
the second answer is it gets rid of callback hell that exists in well callback based asynchronous
functions what is callback hell when you want to call one callback function and you want to call
the second callback function after that is done you want to call the third callback function after
## [76:30]
that is then you want to call the fourth so on and so forth now then it starts to skew to the
right like this you write the first function you inundate your code and then the second
function call is you know one step to the right you write this function you inundate your code
third is on the right so on and so forth though your code becomes slightly skewed like this
to make it better you write chained promisified function that looks like this here set timeout promisified if it
existed now it doesn't and hence i had to define it myself but if it existed then i would call it
like this i would call dot then on it and return the next promise in the chain that needs to resolve
## [77:00]
which is three seconds so after three seconds the second or they will get called i will print hello
and i will return set down promise five thousand after five seconds this is a chained
way to write promises or this is what's called promise chaining basically and this is like you know
a weird way to show that promise sorry callback but you can always write callbacks in a more
cleaner way like this but again it's like very hard to read right so this is called step one then once
step one is done then this gets called step two this is step three the control is sort of going up the
chain versus if you look at this course like pretty easy to read right yeah this gets called dot then this
gets called dot then this gets called which is why promises are traditionally considered better than
## [77:30]
callbacks what we have covered today i would say the last class and today is you know last class we
discussed uh async generally what are async functions what are async function calls i would
say but include things like timers and fs.read file we also understood fs.read file
sync in the last class today we understood about classes then we understood specifically
about a date class okay we discussed a little bit about this map class that exists
we wrote our own classes like rectangle we understood about inheritance and then we sort of
started promises we don't yet know how to define promises we do know how to use
## [78:00]
promisified functions specifically dot then dot catch after this we understood something called
promise chaining and how it helps you know your code be a little better compared to callback
the next thing you have to learn is how to write your own promises maybe just maybe writing your promise
class yourself this is like very hard and not needed and then we'll understand something called
the async await syntax and then a bunch of practice that's what we'll do in week number five this was
## [78:30]
week three and four oh this was week three comma four week five is going to be this where we're going
to understand how to write promises and you know hope because you know a lot of this will come later
with practice and we can move on to writing full stack code we don't necessarily have to spend time
um learning how to write promises just yet eventually we should okay open up for q a one more time and
see if people have more questions it's not down uh oh why it's not down i don't know first time
## [79:00]
explain problems of api call um that's like explain promises in terms of food um what do you when you
say oh in terms of api calls if you want to do api call yeah um so fetch if you know what fetch is
and you know the fetch api in the browser notes yes um is all promise which basically means whenever
you want to do an api call you will call the fetch function with the url that you want to you know
whatever do an api call to and what the fetch function also returns um is a promise so whenever
you do you know whatever uh whenever you call fetch of you know whatever api.google.com what it
returns you is again a promise so on this promise you can call.then.cats on and so forth um
um yeah whenever you're doing api calls um if you use the fetch api or even if you use axios what gets
## [79:30]
returns is promises um um in the real world promise implication um i mean the only implication is
just it's sort of inspired from other languages and sort of like for example i don't know if one is
inspired from the other but you know there's a very similar concept called futures in rust that
sort of does the same thing it's all the next to something um it's just sort of a pattern that
was introduced everything was fine with callbacks as any callbacks way i think think you know people
sort of i think uh callback is like a forced example of you know why one is better than the other
but if you really look at you know big code bases and start to write the code cases it sort of feels
very natural to do promises a lot of things are people that eat things eat things that people
## [80:00]
made that they understood in the world and then they're just writing the code using those things
you know one such thing is dependency injection if you've heard of you know what dependency injection
is and you know there are forced examples of why it is better than you know non-code that doesn't
use dependency injection but it's usually a lot of elitist code that is written and you know that
may be good may not be good but unfortunately all bigger code bases are adopted and hence you need to
learn about them the same is true for promises everything that you can do with promises you can do with callbacks
but it is the more modern syntax that makes you superior as a developer which is why you need to learn
um you know other than that i can't give you good reason but yes i mean honestly over time as i've
used it i also maybe apply in the category of those leaders developers that like using it and you
## [80:30]
know feeling superior over others that's why it's my common you know interview question that i asked
um to two people who are interviewing with me um what if we get an error in between you can always
do a global catch at the end dot catch this can be about catch that you catch any of the errors that
happen in the promising um any examples of i mean we give a bunch of assignments that you can try this
week um those might be good starting points of your examples of promises uh what do we get an answer
that uh all right but we have enough batteries we're fine cool um how is our structure specifically
## [81:00]
what are the methods okay um and how they enable changing that is a beautiful question i mean i was
thinking this during the class only probably since there is changing what is happening is the then and
the catch functions if you do a class promise constructor the hardest thing is constructor you know
argument which is a function effectively or something like this dot fn equal to fn and then um what you
probably need to happen is you need to call that function with two methods of your own um let's see
i'll come to this uh firstly to answer your question how it uh implements shading is most
## [81:30]
probably dot then can then whatever logic runs runs and eventually this gets returned um and that is
why and the same is true for maybe catch um that is why when you do a you know p dot then what happens is
this returns the promise again that's the same as doing let x equal to p and then you can always do
x dot then which basically means you can say like this so what is happening is the then and the
catch function are both returning the current promise and hence when you call dot then this
also has the value of the promise and hence you can call dot then again so on and so forth so
or maybe not that's probably not true uh actually because if you remember when you were chaining
## [82:00]
so to turn whatever was present inside um which i think is fine uh return this function
coming back to this i mean it's like very hard to always
eventually becomes very obvious i wrote this like randomly a year ago and i think i was right back
then let's try it again no person is going to do something like this you know for new promise
and dot then you know a success callback and then dot catch and l callback so the user is going to
give us your success callback here so we'll probably do something like this callback equal to
whatever the user has you know pass us over here and then same is true for the this actually might have
## [82:30]
been incorrect and air callback e this dot air callback equal to e okay so when you define the promise uh
resolve reject and then something and then there's a function body um yeah you probably need to call
this function with two functions of your own the resolve function and then function which is going to be the
reject function um and then whenever the resolve function gets called is when you need to call this dot
## [83:00]
success callback and then whenever it gets called you probably need to call this dot air callback
i think this might be promise implementation i could be wrong um let's see i think this might be a
the right implementation of a promise class if i create a new promise class called promise 2
and you know try to see if this works it may or may not work let's see let me you make this use promise
2 and then let me get promise chaining but let's see if it works without chaining and you know this
## [83:30]
is how my promise to class looks so whatever i've done i have defined a promise to class it's
actually not that difficult if you look at it it's less than 20 lines of code and now my set
time on promise if i is using promise 2 class and not the first promise class um and uh let's see if
you know when i call this promise if i function using my own promise class and not the promise
class that the javascript you know maintenance have made uh does it work if i call no call no index.js
is not a function
dot then
function oh this will probably be that uh my bad let's try it again one oh still doesn't work uh
## [84:00]
this dot fn
i mean i'm just like spending time on things right now but when we are writing it might as well write it um
like we're very close um but it's not happening right now what i can do is log this and see actually
## [84:30]
let's see oh don't tell me i had a typo fuck i'm sure you guys knew um but there you go after two
## [85:00]
seconds it prints high um if i remove the extra logs i have written a promise class called promise 2
i've used the promise 2 class and nowhere have i used the promise class and it does the same thing
which is you know after five seconds prints high on the screen um the next thing to do is does it
support promise chaining i don't think it does so you know the next thing to add over here might be
how do you make it support promise chaining which again shouldn't be too difficult i think um
hello and this turn on this and now you know it has to fail because this returns you know whatever
undefined or whatever um so now we need to yeah it probably isn't this easy but let's see return this
## [85:30]
this one doesn't need to it was that easy actually um what was it and it didn't print hello did it
it did it in the right time though probably not three after one second and so wait there's like
something is incorrect in my promise implementation it's just printing hello immediately
um anyways i've given you the right track and hopefully this is like some readable code you
have over here um this code i've written works if promises did not support chaining if you
support chaining is a whole different discussion um this is what a promise function would look like
um all right hopefully that was interesting um cool we learned it here thank you everyone i'll see
you guys on sunday in our web3 class bye
