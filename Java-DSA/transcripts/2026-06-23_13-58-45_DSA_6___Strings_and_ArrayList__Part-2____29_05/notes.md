# DSA 6 | Strings and ArrayList (Part-2) | 29/05

## [00:00]
hey everyone
we will wait for a few people to join and then we will start
## [00:30]
uh i didn't manage the mattress for another finished which problem i didn't get you which
problem are you talking about
## [01:00]
um
shivansh uh you mean that you didn't join any of the lectures before this
## [01:30]
it's okay so let me uh just sum up a bit so today in today we are going to learn um
mostly analysts in java that is basically a dynamic area very similar to vectors in c plus
plus i will also tell you that what is the similarity of parallels with vectors so that
in case you are coding in c plus plus you would be also aware of it and uh in the previous classes
so far we have mostly covered a couple of two pointers problem but don't worry we are again
going to revisit two pointers currently i'm just trying to get you conversant with uh the collection
framework in java slash stl because collection framework and stl in c plus is kind of similar
## [02:00]
so if you know understand how this collection framework works c plus plus is just a change in
syntax right um once that is done i will start topic wise uh right uh so yeah i mean in the previous
classes uh we have covered a couple of two pointer problems a couple of string problems we also saw
that uh a couple of java specific things like how like how do you work with arrays and strings in java
you also saw wrapper classes uh which we are again going to cover today like not cover as in but we
will take a quick recap of that yeah but there are recordings for that so you can go and like
check it out uh if majority of you guys have issues with that you can again have a doubt session class
## [02:30]
uh it's dependent on the class right uh like normally it usually takes six months but it also
depends on where you start right uh how conversant are you with the very basics right so if you're not
very conversant with basics then it might take up to a year if you're conversant with basics three to six
month should be good depends on your action it's very subjective very subjective
wrapper classes we did cover so uh again like it's not a see a wrapper class uh is basically
an object implementation of the primitive data types that you have in java right
## [03:00]
yes this class is about data structures and algorithms uh so i mean i was just teaching java
a bit because anyway you would be taught java in your college it would be like a lot of companies
would ask you java as well so that would be a bonus points bonus learning topic for you plus
if i'm coding anything you would be able to understand and convert that into a different
language so yeah
now two pointers we would again go and two pointers would like actually go and solve the
important problems we have just barely scratched the surface when it comes to two pointers
cool so before starting off um again you can always go and check out the lectures so that's
## [03:30]
completely fine uh what okay so i think you can start uh before starting off i wanted to understand
uh why i work in google uh so before starting off i want to understand that i think i gave a few
homeworks right at the end of this class uh so like last class not yesterday so how many of you were able
to solve it
i didn't get this what this is all about
## [04:00]
yeah it's not about language at all right uh when it comes to data structures and algorithms it's very
language agnostic right so you are not using any frameworks or sort right so i mean if you if you just
read and touch it to the java code you can easily convert into c plus plus and python it's that simple
right and i will tell you how you can convert that as well as we go along um for example i am out of
touch with c plus for quite some time right but what i can do is i can show you that how if i have
## [04:30]
to do it now after being out of touch for quite something how would i do it right with the help
of internet or just checking out the syntax and stuff so yeah those things we'll be taking care
those are very futile things okay what were the questions that were given in the last class i remember
giving one question that was a palindromic substrings there were a couple of other questions as well
can someone paste it in the chat uh maybe we can cover those questions at the end uh if there is any some issue
uh maybe we can start with added list first because that is going to be important
and someone uh if you better like not just now but someone can paste the question link so you can see
to it and let's say the last half an hour of the class okay cool okay so let me share the screen
## [05:00]
and let us all the first question that i have in store for you today
okay so this is a read code easy problem so let us see which companies are asking this okay amazon
was asking this anyway so it's a very easy question right so this is that you're given a zero index
edit of string words right so it's basically a area of strings and you're also going to character
x right so what you do is you have to return an area of indices representing the words that contain
the character x okay so basically let's say you have this uh word right so there is an area
## [05:30]
of words that is given as input right and the target character is e so that's l uh so now you have to see
that okay does l contents so what is it returns an area of indices representing the words that contain
the character x okay so does lead contents x sorry does lead contains the character e yeah it contains
character e right so um you capture the index of it right and put it some array right then code code
also contains c so you're getting zero and one you just return the index of those words which contain
the letter e and since it can be multiple indices you have to return it as a form of array or a list okay
## [06:00]
so right now let's take a look at this so abc so the target character is a so abc contains a
a obviously contains a but these two doesn't contain so your index is zero and two right so that's what it is
right so more test case um z so here you can see none of these strings contains the late character
z so you return an empty string or an array right so is the question clear let's take a quick poll
okay let's take a quick poll at the questions
## [06:30]
uh go up last question modified with the two element allowed the same number
i i actually lost the context for which question was that we'll take a look at it later okay
okay so you're considering uh you're talking about the two-pointed approach
anyway let's not switch context uh abuse and then we'll see
is the question clear guys uh
## [07:00]
cool i think the question is clear uh 85 percent uh question number you can see on screen right uh 2942
okay so without this is an easy question right there's nothing much to explain you can pretty
much go to the question yourself if you haven't i haven't understood yet so now uh
we have a string or like array of strings so how would we approach this problem we will take you
okay let's go let's use the for each loop no we can't use the for each loop because we need the
index right so we need the index of this character so therefore as i told in the very first class
itself that if you need the index of the characters index of the index of the index of that particular
## [07:30]
array or you need to work with the index of the data you cannot use for each loop so what we'll do is
we'll take the generic approach to traverse to this right so this is you're traversing the area and
now you have a string right so string let's say s is equal to words i okay uh let me give it a better
name string word equals to website right now let us traverse each character let us that covers each
character and you can do it using a 42 right so basically if you write like this ch uh so basically
a string contains of characters right so basically you are traversing each character you can also do it like
## [08:00]
int i equals to zero i less than word dot length and i plus plus and all here you can take that character
ch is equal to s dot sorry word dot carrot i in c plus plus the corresponding code is directly typing
word of i right second good now just give me a second here okay good so uh here instead of doing that
instead of writing so many things what we can do is we can simply say for cat ch from uh what right so
## [08:30]
that basically we are traversing every character in that word using the 42 now we have to check if my
character is equals equals to this letter x right then i need to add then i need to add this index to
our array okay so we need to create an array for that so int r equals to new end now we have to define
the size of this array let's say this is the result okay okay okay and here we will return the result
no problem okay but wait what we would define the size of this array like what would be the size of
this area generally when we define the size of this array we know the size of the array beforehand right
## [09:00]
but here do we know the size of the array beforehand like we don't know right that in this array of words
how many characters or how many you know uh how many words would have that particular character we know
that we don't know that beforehand right if we had known that beforehand then we could have easily
uh written like if we could have easily created an array result of the same size but we don't know that before
before turning this ball loop we don't know that what is going to be the size of this array right so
now what we would do because an array is something that has to be defined an array is something that
has a fixed size an array is defined uh like predefined okay with some fixed size okay so we know we
## [09:30]
need to before so before declaring an array we need to know what is going to be the size of the array
so now we have a problem so how do we solve this problem so whenever we know that okay we cannot
create an array of fixed size because we might not know the size of the array we create something
called an array list right a very similar concept in c plus plus is vectors in python anyway you got a
list so in python the concept of arrays is not there so python it's a bit different let's not go to
python but in java to solve this problem so whenever you have a fixed size you know the size of the
array beforehand go for a generic array right like what you are doing so far but when we need a dynamic
## [10:00]
size array right where we don't know where we don't know what is going to be the size of the array
beforehand right then then we have something called an array list okay so in c plus plus it's instant java the
corresponding uh same same data structure in c plus plus this is what we call the vector right anyway
we're going to focus on uh error list now see vector anyway you can get it online right this is going
to be the same syntax is going to be different the concept is going to be the same i will talk about
both okay so now we know that we can't define an array so we need an error list because we we can't
define an array because we don't have the size uh beforehand so that we can't declare right so now
## [10:30]
what we would do is we'll declare an error list and how do we declare an error list we declare an
error list like this list of integer result is equal to new what does this mean so list of integer for
okay so since you don't have any concept of oops yet what i would suggest is uh so basically there's
this concept of inheritance right so list is an interface and array list is a class that implements
this interface or so let's not get there right now so just consider it like this that whenever you have
to define an array list this is the way you do it right this is the way you do it when we learn about
oops concepts we would get you would get to know about it but for now just think like this that
## [11:00]
error list is a type of list right so it is a type of list you can also define it like this
but generally it's not a good convention to do it like this and anyway you see that the function is
returning a list so this would give you an error again you don't need to understand this right now
you're not learning oops or collection framework here you're just trying to learn that part
which would help you to solve these problems and trust me knowing this part is more than enough for
you right now okay so whenever you're going to define an array list just remember this that
error list is a type of list also when we want to create a link list you can also do it like list integer
is also new list right that also works or whenever you are looking to you know create a queue that also works
right anyway you will see to that when you cover stack in saxon choose you will also see that so for
## [11:30]
now this just think like this that whenever we are creating a new array list right this is the syntax
right where where basically uh this command denotes that we are creating an array list of type integer
okay this can also be you can also write like this but since java 1.7 i guess this you don't need to
write on if you have already declared on the left hand side the data type you don't need to declare
on the right hand side right so this is the syntax right just know the syntax that's it once you start
writing code this would get into your muscle memory right nothing fancy so this basically means that we have
created a narrow list of integer okay now in our very first class we talked about some wrapper classes
## [12:00]
right so i'm not sure whether you remember it or not that in java in c++ you don't have it but in java
we have primitive data right so let me just quickly give a recap in case you haven't attended it so let's
say in java we have these data types like int boolean float double right in c++ you also have that but
in java for all these primitive data types you have this corresponding wrapper classes so these are primitive
data types right these are not classes or objects right but the corresponding object or corresponding
object of this integer primitive data type is something that we call an integer for boolean it is
## [12:30]
boolean okay for float it is float capital just remember for int it is integer and for the rest of
the primitive data it's all with the first letter as capital and the rest is same right so whenever
you see okay it's a small b boolean then it's a primitive data but if it's a capital b boolean then
consider it as a blackboard class simple no need to over complicate it right now okay so
now the thing is that these are all objects okay these are all objects in java okay so now what is
collection framework all the data structures that are there in the collection framework they say that
you know this data type must be of type object okay so if you write something like list of int
## [13:00]
this would throw a compiler error right this would throw a compiler error because the data type of any
of the data structures or let's say the data structure the data data type of this list or analyst data
structure cannot be cannot doesn't accept any primitive data type like int boolean float double so if you
say this is a list of type primitive integer primitive boolean primitive flow this would result in a
compiler error this is a java specific thing right in c plus it's very simple in c plus you can simply
write vector and it works because in c plus you don't have that right this is okay in c plus
plus but in java you cannot do this this is wrong okay this is wrong so therefore java has created a
## [13:30]
corresponding objects of or corresponding classes of this primitive data types which comes in object
flavor and these are classes right so this is what i discussed in the first class and now you can see one of
its use case so just thing like this whenever you are going to create any data structure which forms which comes in this
collection framework or let's say when you are creating when you are trying to create an array
list right or a list right always remember that you have to give the wrapper class you can as the
data type and you cannot give the primitive primitive uh data type otherwise it would run into a compilation
error and that is why we are using an integer if you have to use a boolean then it would have been a
boolean with a capital b that is this right so if this is like a bit overwhelming don't worry just
## [14:00]
remember the syntax as of now just remember that this is just an array list of type int okay now we have
defined and instantiated this array list and this array list is empty note that we haven't given any size to this
analysis so right now this error list result is basically is considered like an empty array only
okay underlying it's an area okay so it's an empty array of size zero okay later i would come behind
the scenes and how does it work but for now let's understand that this is just like considered like
this that this is the result people who have worked with python they would maybe slightly able to relate
with it like how it works so this is a result whose size is zero okay now we see that okay coming back
## [14:30]
to the question that if a character is equals to that particular character or target character then we need to add to this
result so what we would do is we have this function right so in in a is how we used to do it was we
used to point to the index right and then we used to add the element right here since it is since we
doesn't have the index what we would do is we have this function called add right in python here the
corresponding thing is effect so result dot add i because we're adding the index and this this what we
would do is this would simply add this index to i okay so to the result so let's say now you have let's
## [15:00]
it's right on this orbit so let's say these two words right so first it will traverse the word lead
code okay uh sorry right and then it will traverse to all the characters uh one by one and it will
see okay you have this character e right so if you have this character e what you would do is it would
add the index to this result so the index of this is zero right and it would be it would break out of
this follow right it would now it would try to process the next word and now it will also find that
okay this character this this word also contains the character e so add this to the result right and
break out of the loop and in the end return this result right this is exactly what it is so now
## [15:30]
this result area was initially of size zero when you add the first character
when we add the first character right this
so when you add the first character this result will now contain uh zero and then you add the second
index this result will contain one right and here you don't need to uh declare any fixed size you
won't run any into any index out of bounds exception you can add elements into this error list infinitely
## [16:00]
right i mean until you have memory uh in your machine that's different but like in array what
used to happen since you had used to have array of fixed size so therefore if if you are trying to
add an element outside your index right it used to give an array out of bounds exception but in case of
error list it is very simple because you can simply go on adding elements because
uh here you haven't uh defined predefined any fixed size right so you can keep on adding elements and
you can add elements by using this add function right and at the end you'll return the result right so
let's quickly go and run the code there is some compiler okay it says that for each one applicable
## [16:30]
okay so that i think i in my understanding i think this was one two two string right okay what is there
okay it says that it is okay you cannot in my opinion i think what you do is it is saying that
you cannot iterate over a string right so you have to convert it into an array or an iterable
we haven't covered iterable yet so we won't look into this so we have to convert it in an array right
because for each only works for these two things so what you will do is you will convert this string
into an array so when you're trying to convert a string into an array so basically you're trying
## [17:00]
to convert into an array of characters so there is a method for that to carry in string if i if i
remember it correctly and yeah it works okay so basically this string got converted into a character array
cool uh this is a method in java now quickly when someone is it works okay now this question is
simple right i mean i don't think there's there's any doubt for this question but so far did you
understood like what we did with a list what we tried to achieve with a list and how like we faced
a problem where we were not able to define an array because the size was not given to us or we had no
idea about what is what would be the size of a resultant array and how errorless helps us to help us
to solve the problem is this thing clear there are a lot of things that have to cover when it comes to
## [17:30]
errorless but whatever i covered so far is this here
in notes um you can paste it on it i think 91 percent is things up here right it's cool
so now let's let's take a look at other other stuff about address okay so first let's take a quick look
at the methods that you get now okay so um this is about the add method right so where you can add
## [18:00]
an element to the list so basically this is this add method is basically an uh you can consider it
as an appending sort of thing so in python you have that append function right in the list so this
exactly works like that so what do you mean by append so let's say you have this arraylist right
arraylist looks empty so when you dot so let's say when you do this result dot add one so it adds one
here now if you let's see if you do result dot add two so it will add two at the end right so always remember
the elements are added at the end when you use this add function right so let's say now if you want to
add another element let's say seven so it will add at the end okay again 10 so it will add at the end
so this is how the add method works so it always keeps on adding elements to the end at the end
## [18:30]
okay now let's say we want to uh traverse this okay we want to traverse this list so in order to
traverse this analyst there are two ways one is using the iterable way right which we haven't covered
in our class but but if you're interested there is one video that i've covered uh on my youtube
channel where i have taught collection frameworks from scratch like as a beginner if you want to learn
about those things you can go and check out that video i would send the link later that is a very
exhaustive video but don't watch it now after i have covered all the basic data structures and then
you want to learn more in depth that how these things work behind the scenes work behind the scenes
and how i did it what i did it was that's that's a good video to you know understand those things in
## [19:00]
depth but for data structures dsa class perspectives perspective i don't want to get too much into it
right but if you want to know that's that video is definitely there okay so coming back we we saw that
how we can iterate over an array right so how do you iterate over an array list there there are three ways
one way i'm not going that is the iterable way let's look at let's take a look at it two other ways one way is using the
for each loop it works the same as it works for right so system dot out dot print x plus this right this
is one way you can edit over the address this is using the for each loop another way is
the generic for each method right generally for each method uh you can also have print
## [19:30]
using for each and you can also
using convention for okay so here in array used to have an array dot length uh property right here we
don't have that since it's a list so here we have something called result.size remember this this
result of size okay that will give us the length of the current length of the address and i plus plus
and now we want to print the individual element right so in for that is we used to do like ai result i
## [20:00]
plus uh is that right to access a particular index but again this is an array list so you can't do it
like this so for that you have to use a method called get method and this will so this is in the
get method you pass the index of the index which which you want to process or which you want to
access and it would return your value at that particular index so let's run it so both of them
you should have print the same output right it's just a different way of traversing the address
okay so there is some issue index okay let me change it to something else because it's already defined
## [20:30]
yeah yeah so use okay let me give a print here as well that will be
yeah see using for each you print zero one using conventional for you get the same design right
now and fun fact this is this is not a fun fact so this is you saw that you like how you can you
know uh traverse to an array list how can you uh get the total size of the current size of the
array list how can you get access to a particular index of an array list or particular element of
an array list using the get method right so i have to create a chart for arrays uh if you have to
## [21:00]
traverse let me create a chart you can take a note of this so let's say this is the operation this is
the arrays and you would get all of this in the internet but still if you want to make it for you
that's an array list and let's say for vectors though i don't remember all the methods of vector so
probably take a look but i will just give you a introduction so to traverse you can use a for each
right or the conventional for for array list same also you can iterative iterative as well but let's
not get there because it could be confusing for you right it's not required uh vector also i think you
## [21:30]
can use for each and for right i think for each is also there in c plus plus you can use that okay
uh to access an element access an element access element uh you need to use the a of i like this
right with the third bracket here it is going to be a dot get i right and for vector i think the same as
the i is in java right so in vector i don't think there's any other different but again please
confirm with vectors because i don't work with vectors sometimes but yeah this is like that okay
uh then let's say vectors is a c plus plus right here here arrays is for java this is also for java and
this is for c plus plus okay okay then we also saw that what else length of the array right length of
## [22:00]
the array this is a dot length okay please don't that you don't have this bracket because it's not a
function it's a member right it's a field right um then we have here a dot size i think for vectors
is also similar a dot size only okay a dot size or a dot length i'm not very sure but you can get it
over in ten it easy okay you will see it with uh size of a vector size yeah size size is the method
## [22:30]
okay so size okay cool now what else we saw the how to calculate the length how to access an element
how to traverse an element uh if you want to remove an element okay you want to remove an element you
can't do that in arrays you don't have a particular function for this for example let's say you want
to remove a particular uh uh let's say let's say your arraylist contains this okay the arraylist
is of size now this looks like this now one two three four five okay and you want to remove the
element at index three uh sorry at index two that means this okay so in order to do that in arrays
there is no direct method for it so basically what you need to do is you need to go to this index
and then you need to basically shift these elements and and then but still if you do still if you do
## [23:00]
that array would look like basically like this one two four five and then this element will
contain something this element will also contain five right uh because you cannot cannot
decrease the size of this array right because i've already declared the size of this array
and now you're deleting one element but at the end the size of the array is going to be same
right similarly to what we just saw in the last uh class where you know we were doing that remember
we were solving that two pointers problem that we were trying to remove duplicates so when we
remove the duplicates we return the variable k which defined the size of the actual size of the array
but if you if you had seen the actual size of the array was still the same as it was before removing the
## [23:30]
duplicate so that's how that's a drawback of generic arrays so in arraylist what you can do is you can
simply say uh for arrays if there is no method right that is not available but for uh
arraylist there is a method a.remove right and you can pass the index in vectors also i think there's
a similar method a.remove and you can just pass the index i'll just take a look remove and index in
vectors c plus plus just google search it i think it's an erase method or something i don't know i forgot
yeah erase or something yeah i think there's an erase method just take a look it's not that tough right
## [24:00]
e.edays and just pass on the index okay cool um okay just remember this when you're trying to remove
an element from an arraylist the time complexity is going to be over n in the worst case because
if you're removing an element right let's say you're removing the first element so it has to it has to
resize that array and it has to like basically shift elements right so that that would be over n
complexity in worst case um so let's let's come let's uh comment this for a while and let's take a look
at this method quickly so let's say uh we have this result right so let's say um let's say we have
## [24:30]
this let's also comment on this okay let's let's comment out this one okay so for this test case we
run this test case this will this will contain zero and one right now let us remove the first element
element at index one okay now what we'll do is we will use um result dot remove one that means we are
removing this element so now let's print this um after removing element at index one yeah so let's print
## [25:00]
this um why is this runtime index okay um what does this issue okay so this is len 0 okay
okay i i got uh i think it failed for this this case because these are running all the test
together right so it failed for this test case look at this test case uh okay so this is a lead code
problem let me do one thing let me run
i don't want to wait let me
## [25:30]
i forget about the wrong answer let's look at this so basically what we're doing is uh you're
using for each to print right and then we got zero and one and now we are removing the element at index
one so after removing the element at index one we are only left with zero right so straight forward so
## [26:00]
forget this line so basically you can use this remove function to and pass the index in at which
you want to remove a particular element so this is like pretty straightforward okay now uh another
method is add right so we forgot that so add is another method so for arrays you already know that
how do you do it using the index here it is basically a dot add the element and in c vector it is a dot
pushback the element this is method pushback right like this okay uh but yeah for at least it's add okay
and what else what else what else is there and add see if there are other useful methods okay there are
## [26:30]
two more methods you will take a loop so now let's say that you are printing the individual elements of
an error list like this like for using a follow there is one hack which you can do instead of doing this
like instead of using a fall loop and trying to print all the elements of the error list because you
might need to print elements of the error list sometimes maybe to debug that you know sometimes what we
do is when we try to debug our code we tend to print the array right that whether the array is getting
filled up properly so instead of writing a fall loop like this what we can do is we can simply write
and we can simply write result okay and this would print out the array list for you can we do this
## [27:00]
for an array let's also check that so let's say um let's create an array new int one two three four
five okay and so this is an array list we are directly trying to print an array list and we are trying
to print and let us see the difference okay uh cool you learn it so here you see when you print it when
you're printing an array there is some weird stuff that is getting printed on screen so this is nothing
but the memory address of that array or the reference value of that right but when you're trying to
## [27:30]
print an array list it actually prints the physical array list it actually prints the uh elements of the
address so that is the beauty of the collection framework anyway you're trying to print a particular uh
uh particular uh data structure for example an analyst in this case it would directly print out all the elements in that
address but in case of areas you cannot do that right so always remember that so therefore you
want to print for debugging purposes you cannot do this in java you have to use a for each loop or
to use a traversal to print this array but for array list you can directly go and print it you can do
## [28:00]
it using system right one last method before we move on to doubts uh that is
set setting a particular element right so let's say uh i have this array right and i want to change the
element at index to to something else called 10. so i can easily go and write it like this this would
simply go and overwrite 10 in place of 3 at this index how would you do it in place of in case of
error list right so let us create an array list okay instead of okay let's let's use the only this
array list only okay now if i if i use this array list this will give wrong answer and stuff so it would
be hard for me so let's create a new array list only okay so let us create an array list okay so let's say
## [28:30]
list of integer that is t is equals to my list error list sorry so it's a new array list and let us add
the other list dot add um one and let's say one more that looks like three okay so this array looks
like one two three okay now let's say we want to set this element at index one to hundred so what
we'll do is we'll use the set method error list set where the first element is the index where you want
## [29:00]
to set the value of a particular element so this will be one and the element right that you want
to replace it with so let's say that is hundred so now if you go so let me also print it here
so this will be the error list uh let's say before
right and this is let's say after
okay this is not required we don't need to print the array okay so error list yeah also we don't need
this so we have an array list we added few elements this array looks like this now we just set this
## [29:30]
index to 100 and let's take a plan this and see what happens yeah so before it was one two three then
we set 100 at this index so now it becomes 103 cool okay so set uh you you can easily do it in areas
you know that error of i into is equal to the index we want to set one element and for this this would
be error dot set your index and your element update it back okay that value okay cool these are the methods
methods that i wanted to cover also let's say now let's say now let's one last thing that i'm going to cover
let's you have an edit
## [30:00]
you
you
you
you
## [30:30]
you
you
so now um you want to create an array list from this arrays right so how would you do that i like
## [31:00]
one thing what you can do is you can use you can traverse this array for int x from error right
that means this error and you can simply do arl list dot add x but if this sounds too much of work
we can avoid this and instead what we can do is we can write here there's a function within arrays itself
arrays dot as list here and this what we'll do is it would convert this array into an array list right
and this array list this new array list is basically a constructor so it takes and it can also take
## [31:30]
an array list as an argument right so what i'm trying to say is okay let's let's let's take a step
back let's take a step back let's look at this let's say that you have an array list okay let's say
an array list it's of this integer um arl let's give an old list again new array list
and we have some elements here let's add one uh old list dot add two two hundred and
let's say something like this okay okay cool now uh what we want is we want to create an array list
## [32:00]
right we want to make a copy of this old list into this new list okay so one thing obviously what we
can do is you can traverse through this array list and add uh the elements one by one into this new
list instead of doing it what we can do is you can simply pass this old list as a parameter into
this constructor and now if you go and print it you will see that this new list has a copy of this
new list is being created so when on this um is this show okay this let me this doesn't exist right
so let me move this and on this yeah so see you got this array list right so this was the oldest
## [32:30]
we didn't print the oldest what we did was we created a new list from the oldest how we did it
we passed and this this object this list inside the constructor inside this brackets of this analyst
so what i did was it created a new copy of this old list and assigned it to new list so when we go and
print this new list it gives us the same contents as we have in the as we have in the uh this oldest
right okay uh now now we know that we can create an analyst we can create a list from an existing
analyst right so now let's say forget this and now we have that problem we had we are an array and we want to
## [33:00]
create an analyst from this area so how we do is here we need to pass out so we want to create an
array list from an array so first we want to convert this array into an array list how would we do that
there is a method i just showed you arrays dot as list that is error right so this basically what
it would do is it would convert this array into an array list so this is a function right inside the
arrays and this takes a normal generic java array and it returns an array list right so whatever
array list it returns right with the same contents of this array we can pass this array list into here
## [33:30]
right because we just saw that an array list can be created from another array list so what we are saying is
this array is not as list of your r will basically return an array list created from this array right
so whatever else is returned from here we can pass it to this service and this would give us the new
list which would basically be the contents of this so this is like one way this is a very generic way
of creating an array list from an array in any case let's say java you want to create an array
from an array you want to create an array from an existing array this is the way to do it so let's quickly run
um okay there's some issue sometimes it creates an issue indeed what i've seen this this method
doesn't work previously it has happened to me as well but you can go and search in the internet this
## [34:00]
is the way to do it okay um okay there is some issue sometimes sometimes i've seen that this address
not as this method doesn't work right but yeah but this is the genetic convention so let's just take
doubts because i think i covered a lot of things uh so let's take talks and all of these things are
covered in that youtube video that i just shared but you can go through it now or then go through it
later it's fine because those the all these things are covered in depth there or if you want to take
a quick provision but let's take a look at it out first
## [34:30]
meanwhile i want to do this this array is not as this didn't work so what i would try is just to show
you that you can also convert an arrays array as in getting into a list so let me please print this
## [35:00]
also yeah i'm not sure why this week one has this problem but i would probably share an article see
this is one article i'm sharing so you can see you can read about it uh how can you use that is as
list right here um no new is not required right why would you need this at least will take care of
it right so yeah anyway uh this this this method sometimes gives issues in the code i don't know
## [35:30]
why it gives an issue in the code uh i'm not really sure why i have faced this as well this
side is not as this method sometimes creates a bit of an issue anyway that's fine uh but did you
understand other things let's take a quick how to do array to vector directly in c++ this i'm not
very sure but you can search these things i mean these are syntactical things so okay let me let me
search it for you let me search it for you how to convert an array into vector in c++ or you can ask
chat gpt as well now things are more better right so chat gpt will give an answer see this is this is
## [36:00]
what i found oh it's the same process i think in vector they have a constructor where they take an
array into account right so you can you can do like this in c++ yeah these things you would find on
the net so once you know the algorithm once you know the basics and facts it's very easy to convert it
i'm just telling you that
yeah that also works this also works that also works but in equal sometimes it gets an issue
## [36:30]
okay i'm not able to solve the code problem i mean you need to attend the classes right
so you would be able to solve
so these are just methods okay uh there's nothing much fancy to learn over here we would be using
these methods day in and day out so this and also you would be practicing so these methods would get
embedded in your head in your muscle memory so it is nothing very much to it right so what i would
suggest is you can take a note of this this would be helpful um i'm not removing this but someone can
## [37:00]
take a screenshot or something like that right okay but anyway all these things you can find it on the
internet as well okay so now let's understand how an arraylist or a vector works behind the scenes like
arrays is something that you know that where we had to have to define a fixed size right so the compiler knows
that okay we are creating an array which has a fixed length right but here in arraylist or a vector
we are not defining any fixed size right so how does this arraylist works like magic so
basically what happens in an arraylist is
an arraylist basically is like an array only okay the homework for today would be like i would be
## [37:30]
explaining it like how an arraylist works try to implement an arraylist of your own right
in whatever language you want right arraylist or vector i implemented it back to my college
days when i first learned that this is fun so basically how is it happening is
arraylist works with arrays only behind the scenes right i'm just giving you a general conception
right there are far more optimizations that are actually there but just a general conception right
so let's say you define you write this link right let's you write this thing
so here what you do is you define an array list right where you are where you're saying there is no
size where you're thinking like you're not pre-defining any size so here if you go okay let's not type
## [38:00]
result let's type something else let's type let's move all of this
okay so let's say we are writing the error of list so if you go and print
the size of this arraylist round
the error list is going to an empty list and the size is going to be zero we're going down this the
size of it is zero okay but but how this is happening right so what it does is inside when you create
## [38:30]
and when you go and create this new arraylist what it does is it creates an array it creates an array
behind the scenes okay inside this class i'm talking about the business it creates an array
of some fixed size already because remember when he this person this guy is creating an array it it
## [39:00]
cannot give zero there but it has to uh basically pre-define some size like the same problem we were
having when we're creating an array right so here what this guy does is behind the scenes it creates
an array of some size let's say uh which is defined by capacity right so let's say this capacity is 10
right so understand this there is one thing called size which denotes the number of elements
that are there in this area there in this error list this is one concept and the other concept is
## [39:30]
capacity so capacity basically denotes the size of the underlying array which this arraylist is using
behind the scenes so these are different terms okay so at this stage when you just created this
arraylist and you just created this arraylist the size the size of it is zero the size of the arraylist
is zero okay but the capacity the capacity is let's say let's say for i mean i don't know how it is
implemented like what is the capacity that is the like the default i don't know the default capacity
you can like get it on online right but let's say the capacity is three okay so that means an array
## [40:00]
of size three is being created behind the scenes which this arraylist is using to store the elements
right so now let's say here you have an empty arraylist right so the size of the arraylist is zero but
the capacity is three it can now it can store three elements so now let's say you do and you go and
add i think there is a method as well arraylist dot get capacity you can see the default capacity
these things are like exposed like you'll see that later so now if you go and add errorlist dot add
one what happens inside this underlying array this is the normal java array you can one is added size of
the arraylist is now become one and the capacity stays as three okay now you go and add errorlist dot add two
## [40:30]
so now it's one two your size has become two your capacity is still three right now you repeat the process
you add another variable let's say 100 so now it contains 100 your size is three and your capacity
is three but hey now there is a trigger point now this arrayless function sees or at least class sees
that hey my array my underlying array is full so if now someone comes and tries to add another
element 300 i would be getting index out of bounds exception because the initial array i created is of
capacity three and this and the size is also three that means my array is exhausted so what this
## [41:00]
array list would do is it would create an array of bigger size it would create an area of bigger size
so in c plus plus the new array that has been created is double the size so if it has three
elements right it would create an area of six elements i think in java it is 50 in an analyst it
is 50 percent of more than the current size so let's consider it will double this let's keep it simple
so let's consider that now the capacity is three so what it would do is it would create an array of
capacity equals to six the size would remain as three let's say this is not done yet again this this
proposition is not done yet let's move it here right and size is still three and this whatever array that we had
## [41:30]
would be copied to this new array and this would be empty like there would be still pieces for this
right so let me this would be empty okay now when you add 300 your size would become four your analyst
would look like your analyst would look like this 300 would be filled up and our capacity is six right
now in this way you keep on adding two more elements so let's you add another 300 so this would be 300 your
## [42:00]
size becomes five and you add another 300 or let's say 700 500 800 this is 300 this is 800
the size has become six now again the analyst sees hey my all my elements inside this underlying array is
full so next time if the customer or the client wants to add another element the user wants to add
another element it i would run into trouble because i don't have any space so again let me double the
size so whenever it sees the size and the capacity is equal what it would do is it would double the size of
the array right so now the size would remain the same the capacity would be equal to 12 and this new
## [42:30]
underlying array would now have say uh 12 elements like would have the capacity to hold 12 elements
and uh and it would simply copy the older elements into this newly formed there so now the tying
complexity of this generally is considered as constant because in the worst case since there's a copy
operation involved like since there's the operation of creating a new array and then copying the elements
back from the original array so in the worst case this complexity can go to o of n
right so an analyst because it has an overhead over arrays right it has more overhead over it is
because in areas we had fixed size this concept of copying and doubling the array size and all these
## [43:00]
things are not there but at least has some extra overhead so therefore if you if you want to
uh like uh compare the type performance in terms of time before an area and that list an array will
always perform better right but at least has the other advantages where you don't have to define the
size and stuff right so an analyst sign complexity in the worst case can be many like can be o of n
for for a basic add operation right but but here for nowadays we generally consider the average case
complexity and therefore we say adding an element into an analyst is constant operation right because
the idea is that you're not going to double the size of the array and you're not going to you know
## [43:30]
copy the elements uh in each iteration right it is going to come very rarely so for example here we
chose a very small capacity to start up with but ideally this capacity is very bigger let's say the
capacity they generally you might use is 100 or let's say they might use is 200 right so in that case the
this process of doubling the array size and copying the elements back is going to be very there right
so that is why the average case comes out to be constant okay now if you want to know so
first of all let's understand is this is this particular like how this concept of
arrayless and vectors work behind the scenes
then i will show you that how can you get the capacity and change the capacity
## [44:00]
there is this method that you can use to get the default capacity of your diary list
i just caught it online i never checked it myself but yeah
## [44:30]
now you see the copies of the array uh analysts perform this operation based on whether the size
and the capacity like whether the size has reached the capacity right size is basically the number of
elements that contained in the address and the capacity is basically the size of the underlying array
like the space it has used or space it has created right now to store the elements
uh everything is for capacity team just to show you capacity because default capacity you can also
declare the capacity as well let's say in java constructor you can pass the capacity
## [45:00]
your size yeah you can you can do this uh like this yes i will show you uh where it will go yeah so
let's say here we were trying to create a new array right so let's see you want to create an array
list of size 10 so you can pass it like this so this would mean that an array list of initial
capacity 10 is created you can sometimes use 100 as well and a list of capacity 100 is created so you
can pass the capacity as well otherwise it would take the default capacity and the default
capacities value uh how you can get that i just posted it in comments or you can just search the
internet i haven't i never checked it but yeah
## [45:30]
by mistakingly 300 no right okay this no i mean i was trying to explain that this capacity can be
anything right but yeah this is supposed to be three
okay cool uh any doubts any further doubts or i will like move to the next thing
so you learned a new thing today so this is all about our list it's a very important concept in java
and also i think probably learn vectors uh so always remember uh like an analyst
## [46:00]
you you are this capacity increases by 50 percent of your current array size and in vector it is double
data size and uh you would get asked a lot of questions in an interview when you will be sitting
for placements that what is an analyst how is it different from an array what is the difference
in an analyst in java and c plus percent vector you would get asked these questions right so these
are very common questions so right now you don't need to prepare because we're learning dsa but
at the point of time you need to okay
## [46:30]
yeah i think uh when you solve more problems but this this concept is clear right i mean how this
array list is working behind the scenes so again just taking up with keep up an array list
maintains a generic array behind the scenes and it defines an array of some capacity now when
and whenever we are keeping going on adding elements to that array list when it sees that that predefined
capacity is reached what it will do is it will create a new array of a double the size of the
current array that it has and it will copy the elements from the old array to the new array
and the rest of the space it would use to accommodate the new elements that it would be adding to the
array list now as an user you don't see these things these things are happening behind these things
## [47:00]
the array list class takes care of it you as a user are simply going on adding the elements
and you feel you are able to add elements infinitely that's it that's the concept and you also don't
need to define the size of the array uh uh beforehand i don't get like what do you mean by still
function yeah there are some couple of java videos uh there's just multi-threading and uh collections
lambdas couple of advanced concepts cool now let's move on um so we covered a list uh this thing
probably in the next class i'm planning to cover queues and stacks and stuff we'll see to that uh but yeah
cool so this question is also done let me see what next question
## [47:30]
okay do you want now want me to okay so the primary objective was for me to solve uh
like teach you a list uh you would like face more problems uh when it comes to a list as we go along
uh but for now do you want me to discuss a couple of problems in the homework from the last class or you
want to want me to solve a new question let's take a quick poll uh if you want to solve a new question
order you want me to take a couple of questions from last class
## [48:00]
68 percent audience is he knew
and then we will see if we can stop the problem so three problems right
it was a two-pointed then there was one uh on the palindromic substring
so in the first class i taught you transpose matrix right so he wants to transpose and every row
## [48:30]
reverse and that will do the job it's that simple it's just observation skills so you basically
transpose that matrix and then you reverse the rows of each matrix and it will be the answer anyway
let's solve this problem this is a very commonly asked problem uh and an important one as well
spiral matrix okay we have covered 2d iris right so this would be a good revision of that and also
here we have to use an address as well so that is another motivation to get this problem because
first of all it's an important problem uh and second is that here you also have to use atlas
so atlas was really not required here i don't know why the lead code people has given it like that
## [49:00]
uh generally no generally when you're working for like when you're writing code for input for
production in production for companies we hardly use arrays to be very honest i don't know why what is this
obsession but we always always used list right we are not using it we rarely use it again so at least
that's what i've seen in my personal experience in all the companies that i work for um sometimes
in lead code also instead of asking you to return an array it asks you to return a list right so
that is why i thought it's very important that i get you conversing with that list otherwise you
would get bewildered i mean here for example this is basically this question says that you have
## [49:30]
to print this matrix in a spiral order right so instead of an array list you can return an array as
well because here you know the size of the list that you want to return right the size is
going to be the elements number of elements in the array in whatever order you print it as different
but this number of elements is going to be same right so here you could have also written an array
but like they want you to return on the list right so yeah anyway anyway you could define an array and
like basically like then at the end you can convert into a list i showed you that but yeah that's fine
anyway uh so this question says that given an m into a matrix so m and n are different values so this
## [50:00]
is not a square matrix okay you have to return the elements in the matrix in a spiral order so this is
the matrix so what it does is you have to traverse in a clockwise direction so you start from this first index
and you traverse like this this this and then you end it here okay so one two three six nine eight
seven four five let's take a look at this one two three four eight twelve eleven ten nine five six seven
that's okay uh there any more no not really is this question clear or do you want me to show you some
## [50:30]
other examples let me now take get into my ipad explaining this question
this is a very cool way of solving it it's actually easy
okay so this question says that meanwhile we do the question if you have doubts
uh just a second
there is some just give me one minute let me put the charger on i have less battery
## [51:00]
okay okay so this question says that you give me a matrix right so let me take a bigger matrix so
let's say one two three four five six seven eight nine ten eight seven 12 13 14 15 16 17 18 19 20
## [51:30]
let's say we take a four into five four plus five matrix okay now how are we going to traverse this so
we are going to traverse in a spiral way like this like this that is why it has been called
a spiral because it is a spiral fashion so we're in somewhere like this okay so let me now take a
different color so what we do is understand this pattern this these type of questions are all about
figuring out the patterns there is no real algorithm for this it's about observation
we start from here right so we start from here and we print one then we come to this right so
we cover this we cover this right so we print two we cover this we print three we cover this
## [52:00]
we print four we cover this print five so we traverse from left to right for the first row
now let me take another color let me try to come to color or no let's say this this we continue with
this color now let's say we come down right okay we forgot to print five and we print 10 okay now we
come down again 15 so we are now just traversing the corners we are trying to traverse the corners right
we traverse 15 we come down to 20 we write 20 okay
## [52:30]
now we cover 19 we cover 18 now we're traversing from right to left so we started from left to right
then up to down right we are basically trying to traverse the corners then from right to left now
we're going left right so 18 comma 17 comma 16 right i'm deliberately doing it slow so that you
get the pattern okay now you have to go up you have to go up right so 11 6 and we are done
traversing all the corners okay so all we did this while we started from the top we went right as much
## [53:00]
as possible we can came down as much as possible then we went left as much as possible and then we went up
as much as possible remember when you went up you didn't you only went till six you didn't go till
one because one was already painted right okay so let me jot it down left to right then up to down
then down sorry then again right to left and down to up very simple right like this left to right
see the screen right left to right uh up to down right to left and down like this okay now this part
## [53:30]
is simple now the corners are done so that means this part of the matrix this part of the matrix is
done and now you are left with this part of the matrix this part of the matrix right so let me remove it
and now we have to do another processor let me take a different color stay green okay so now we have to
start with seven first because again this matrix is eliminated and now we are only bothered with this
matrix okay so seven but the logic now would again be the same left to right so keep on traversing from
## [54:00]
left to right seven eight nine and different colors means different right seven eight nine then what
up to down so nine is done just do 14 so 14 right come down now this is this part is done right to left
that means 13 and 12 13 and 12 so this is done and down to up but down to up because seven is already
printed so we are not going to go any further right okay so this is the basic pattern that we are going
to follow left to right up to down down right to left and down right is this clear any doubts with this
## [54:30]
this right on is clear right how are we printing it where is the chat yeah cool so now let us see how
we approach this we can so we know so let's say we know that we have to print m into n elements
because these are the total elements in the area and we are printing elements only only uh once okay so
now we have a let's say we maintain a count initially this count is zero this count is basically equals to
## [55:00]
the number of elements that are printed and we will simply do while this count is less than m into n
this would denote that hey we need to continue doing this count is basically the number of elements
printed so the number of elements printed should be equals to m into n right since we are starting
since we are using zero based indexing so that is why it is less than m into n but basically we are
trying to say that we are we at the end we would stop when we have printed m into n elements right
because we like you cannot print more than one like those number of elements if you're printing more
than those number of elements basically means you're printing duplicate elements or you're printing one
element more than one which is not accepted right now so we know that we have to perform this operation
## [55:30]
this many number of times now what are we doing we are going from left to right up to down right to
left and down right when we are doing left to right what we are doing is we are starting from
extreme left right we are starting from uh uh zero zero index zero zero index of the matrix that is left to be
printed so for the red walla matrix it was zero zero for the green walla matrix it is one one right similarly for up to down
for up to down it will start from zero to n minus one right for the red walla matrix then later on
## [56:00]
sorry uh for the red walla matrix it was uh n into m into n matrix right so it is uh m into n
0 comma n minus one right so in this case for the red walla matrix this was zero comma what is the value
of n five right five is four zero comma four so this is zero comma four right okay now one mistake
let me move this first this is not starting from zero to n minus one because the reason it is not starting
from zero to n minus one is we have so when we did left to right we have covered this part right so it
needs to start from row one okay row one and n minus one right so in this case it is one comma uh four
## [56:30]
right uh for the yellow matrix uh for the green matrix uh it is one comma three right similarly for right to
left it is it is going to start from here right and from from down to up it is going to start from here
right okay let us let us quickly dig up so what we're going to do is we are going to take four
pointers okay we're going to take four pointers these four pointers are going to be up down up left
## [57:00]
right and down okay so initially since we are starting uh let me write it down here okay let me
again write this matrix one two three four five six seven eight nine ten eleven twelve thirteen fourteen
fifteen sixteen okay so our first iteration would be this
okay so in order to do this let's just consider this only one iteration okay so let's have an up
pointer okay so this up pointer would point to zero okay let's also take a left pointer okay
## [57:30]
because we need up left down and right so let's have up equals to zero right our left would also be
equal to zero because we are starting from here right so we are starting from here so we are at
zero throw i mean our up index is zero we are at zero throw and our left index is also zero because
we're starting from here right so up is equal to zero left is equal to zero right and your right
what will be your right right will basically so consider like this this is left this is right
this is up and this is down okay so left is zero okay right is rows minus one initially initially
## [58:00]
that is n minus one that is n minus one i mean let's give it close only otherwise right and what is
going to be down your down is going to be your uh sorry this is columns minus one very sorry this is
columns minus one
this is columns minus one right so left is zero initially and you have to go to right so right
initially this column minus one okay and your left is uh zero yeah and your down is
rows minus one right so this is your down so this should be two minus one your up is zero your left
## [58:30]
is zero and your right is right so this is basically going to be your initialization initially okay
let me now remove this let me just write it here let me write again one two three four let's say five
six seven eight nine ten eleven twelve thirteen fourteen fifteen fifteen seventeen eighteen nineteen twenty
twenty twenty twenty twenty one twenty one twenty two twenty three twenty four twenty five okay and this is
## [59:00]
left to right and you're up to down okay so first reversal is going to be left to right then up to down down down
to right left right to left and now you're down to up okay now let us take this that our count is
initially equal to zero okay while count is less than rows into columns we are going to traverse this
right matrix so in our first iteration in our first iteration what we do is we are going to traverse from
## [59:30]
left to right okay i want to do that for int i is equals to i is equals to or let's let's take this
let's name this in a better way int column because left to right means what we are standing at the same
row but we are only traversing the columns so therefore columns is equals to this is the left
columns is less than equals to right and columns plus plus right and what are we going to do is we
are going to print or we can add it to a result matrix as well let's let's just print it here
## [60:00]
matrix matrix this is going to be called what is going to be the row number the row number is going to be up
right okay also we have to define some stuff here right so up is zero down is down is rows minus one
again up is zero up is zero down is row minus one left because we are only considering the extremes
left is zero and your right right is columns minus one right so again you're traversing from left to
right we are traversing from left to right so left so your up is this is the up index that you're currently
traversing so therefore this up will be constant but the column will change and the column would be from
## [60:30]
left to right so basically you're traversing the columns from left to right now once this is done
the next step is to traverse up to down that means traverse downwards that means this part is done this
part is done now we will traverse downwards so in order to do that we have to now traverse row-wise
whenever we are traversing from up to down or down to up it is always row-wise and we are traversing
from left to right or right to left it is column-wise so here here we would be traversing
column-wise right under column sorry row-wise and the column will be same okay so now we will start
## [61:00]
from row equals to up plus one this is important because we cannot start from up right because we
have already printed five so there has to be a shift by one so hence we are starting from this number
because we've already printed one two three four five this is done right so one two three four five is
already being printed right so we have to start from ten right and we have to go all the way down
right so row equals to up plus one okay and row less than equals to down we will continue till down that
means down value is currently those minus one so it will continue to 25 right and row plus plus and
we will simply print mat of matrix of uh this row value is what it is what is going to be the up value
## [61:30]
the up value is basically going to be uh your uh row right sorry uh yeah uh this is going to be row
this is going to be row and your column sorry so now you're traversing row wise right you're traversing
from up to down so this is going to be a row right and your column is going to stay constant so column
is going to be uh right right is basically your column minus one so this is your right okay so now
## [62:00]
you're traversing downwards so you started from up plus one and you went all the way down here so that
is why you traversed it row wise right from up to down so where your row is equals to up plus one
row less than equals to down and row plus plus and you did an s out of mat of row and your column was
constant that is right okay here your up was constant that was because you were traversing column wise your
you're traversing now row wise from up to down your columns are constant right now now you have
to traverse i will traverse what this part is done so we can print 10 15 20 25 now we have to traverse
## [62:30]
this part that is from right to left so again we have to traverse column wise right so again we have
to traverse column wise so column equals to now what it is going to be it is going to be right minus
one because this is already printed this is already printed and what is right right now right is
false minus one right is false minus one so right it is going to be right minus one so columns equals to
right minus one right columns is greater than equals to my left that is left is what left is currently
zero so till here right so left and calls minus minus right one print the matrix the column the row is
## [63:00]
going to be constant what is going to be my row my row is going to be my down right this row right down row
right so it is going to be down and columns right one thing we have to ensure one thing we have to ensure
that okay this we'll see later we'll come back to this otherwise you'll get confused okay now this
part is done this part is done now we have to traverse upwards the only part that is left right
that is down to up okay so traverse down to up okay and now for that down to up horizontal so again
you have to traverse column wise right now sorry row wise right so for row equals to row equals to
## [63:30]
you have to traverse till this so you have to traverse from here so it is going to be down minus one your
down is row minus one that means this this this is pointing to this so it has to be down
minus one right so row equals to down minus one row is till what point will traverse will traverse till
left so we have already covered this these these are already printed these are already printed right
these are already printed so we'll start from row minus one and we'll go till we will go sorry we
will go we'll start from down minus one and we will go till uh up plus one right so therefore
## [64:00]
row is greater than up and row minus and we'll print out s out mat of row and columns is going to be this one
that means column is going to be left right this is this one which is here right so left is zero right
okay so we have completed one iteration where we have printed all these elements okay so the corner
of the matrix is done now we need to update the matrix so that we can cover this part of the matrix let
me change the color now now let me have to cover this part of the matrix so in order to cover this part of
the matrix we have to change our up value because now our up value will be one right because this part is
## [64:30]
done right this this matrix is done so delete it delete this matrix forget about this matrix this part
is done don't need it right so you can simply delete it so for that what you need to do is you need to
increase your up value by one because this row is deleted so therefore up will be plus plus so your
up will be plus plus right next your down also would be minus minus because this part is also done
right so your down would be minus minus right and uh your left this part is done so left will be plus
plus plus and your right is also done so right would be minus minus right left plus plus right minus minus
## [65:00]
so that ideally means now that your up left right and rows will now be changed to your uh your up was
initially zero so it would be one your left was initially zero it would be now one as well so down
was initially four in this case it would now be three but right would also be three no sorry three okay
so now it will start from here again it would repeat the same process it will again traverse from left to
right so it will start from here what is your left your left is one right and the right is three so
it will start from here it will be the same process then it will start from up plus one right that is
## [65:30]
from here it will come to here right then it will come from here to here and then it will come to
here to here once this is done once this is done so this part this part this part and this part is
also printed now again we will shift our one uh shift our up right we'll again do these shipments
because we will increase our up by one so now our up would be two
up would be two our left would be also increased by one so it will be two and your down would be
decreased by one it will be two and it will be two so basically we will be left with only this
element right and again if you just follow this pattern it will just print 13 and then you'll be
## [66:00]
done with printing all the elements you also have to do a count plus plus here okay now this part is
clear how this thing is happening so it is all about following the pattern from left to right right to
down down to left and down to up right it's just following these four patterns and adjusting your up down
left right pointers basically you're shifting your matrix one thing you'll take a note of is when you're traversing when you're
traversing uh from uh this part uh you're um down to up right when you're traversing from uh
sorry you're traversing from right to left okay when you're traversing from right to left you have to
check your okay first of all let's understand is this part here like is there in doubts
## [66:30]
there's one hk that is still left to be covered but yeah things done
let's take a quick poll
## [67:00]
let's take a quick
see what are we doing is
we are traversing like this left to right right to left right up top to down down to left and down to up
## [67:30]
right okay when this part is done just delete this matrix just delete this matrix
and focus on the this matrix right and then you traverse the corners of this matrix and once this
matrix is done focus on the underlying matrix so now the thing is key when you have when you are
traversing the borderline matrix i think this part should be clear right there should be shouldn't be
any issues with how are we traversing the borderline matrix from left to right right up to down down to
right and down to left so you type it up and down to up right this part is clear how we are doing that
using portfolios right once that is done what we are doing is we are saying that this part of
## [68:00]
the matrix is done this corner of the matrix is done so we are shifting our matrix to the inner matrix
how are we doing that so to shift the matrix from this matrix to this matrix we have to come
one row down that is why we are doing up plus plus we have to come one row we have one
column left that means that is why we are doing left plus plus consider this is a diagonal now
so see this now so this is like uh let's say this is like again let me write it one two three four five six seven eight nine ten
twenty twenty again so once you are done with this corner right we have to shift the matrix to this
matrix the underlying matrix so what are we doing we are coming one row down that is why we are doing
## [68:30]
up plus plus we are coming one column left that is the way we are being left minus left plus plus
also we are shifting or right by one so that is why we are doing right minus minus also we are
shifting on down to one that is why it is down so that is why we are doing these four operations the
next time we are sure that we are focusing on this matrix only that's it so now if you take take a
care or take a take this fall loop into account you can take for this fall loop into account you will
see that this will now start from seven then eight then nine then we'll come down 14 13 12 and then
it would go up right and again this is done this iteration is done so again this would now i mean
## [69:00]
now we have to focus on the next matrix underlying matrix so that is why you do up plus plus left plus
plus right minus minus anyway there is no matrix that we have created all the elements so it will
simply come out of the value simplest any specific question yeah you can think like whatever way you
want to think it you are just reducing the boundary so you are traversing the boundaries of the
matrix once the boundaries are done then you're covering the nested boundary so for that we are
doing this for that we are doing this it's very intuitive it's actually very intuitive this i mean
it's just about observation if you have any specific doubts please let me know that which part you
## [69:30]
didn't understand but there's still one h case which is missing which i won't tell now we'll see when
we code it let me write the code for this okay so that way it would be better there would be again
another recap so let me share the screen
and if you still don't understand practice it with the algorithm dry run it dry run the algorithm right
you will understand what is happening again i mean it's fine it's completely fine if you don't
understand it one go don't get demotivated right and simply what you do is whatever the code whatever
## [70:00]
code i'm writing just write on it with test cases take an even man take an even you have to just pick two
test cases together one an even length matrix one an odd length matrix another test case can be an empty
matrix another test case would be a matrix of size one that's it let's run with these four test cases
you would consider the crystal clear right but let me write down the code so let me get the rows
rows is equals to matrix dot length you're able to see the screen right matrix or length all of this
equals to matrix zero dot length okay we'll have a count and we'll run this while loop till our count is
## [70:30]
is less than close okay now we need the four pointers up down left
right up would be this one zero down is what domain grows minus one the last one last row right
because initially we are trying to cover the first boundary of the matrix left would be zero
and right would be minus one right because right is the this boundary the this boundary right this one
this boundary right cool now traverse from left to right traverse from right uh up to down traverse from
## [71:00]
right to left traverse from down to up these are the four things we need to do once we are done we
would do up plus plus uh down minus minus left plus plus shifting right minus minus like basically
making the next boundary to account right okay now what are we going to do is left to right so
left to right is a column traversal so foreign call equals to left call less than equals to right
## [71:30]
call plus plus right and okay we have to create this array list right because we need to add the
okay so list integer result is equals to right list yeah okay so result what we can do is instead of
having this count uh so results result right result dot add uh what is this matrix right matrix of
matrix of this this row right this row is what this row is up up and what is the column column is this
## [72:00]
plus plus plus okay now this is done now up to down right that means from here that is not from here
okay because this is already this part is done now from here to last right so for in now we are
traversing row wise so row okay row is equals to up plus one remember this is up plus one because
we've already considered this so it is up plus one row is less than equals to my down and row plus plus
## [72:30]
and result dot add matrix of row column is going to be right okay down plus plus right because this
this column this column is fixed we are traversing row wise okay now traversing from right to left so
again right to left is column wise so column is equals to column equals to uh your right minus one
right because this part you have already covered so it is going to be right minus one from here right
so right minus one column is greater than equals to my left and all minus minus same thing result dot add
matrix uh this down right this is down this row and my all compresses okay
## [73:00]
now left for down to up right for end down to up is row reversal so row is equals to down minus one
because i've already covered this right so it is going to be down minus one uh down minus one right
row greater than not greater than equals to greater than the up because up i've already covered that
is why it is not going to be greater than equals to again this is just observation this is just
observation greater than equals to would have mean that it would go all the way till here which is
not good right because we have already covered one so that is why it is row greater than now
## [73:30]
row minus minus so solve these type of problems pick one test case and try to ensure that
other test cases are also working right so row minus minus and result dot add matrix of row uh column is
going to be this that is left and and at the end when this all of this is done we would return
okay cool is the screen clear so i think i was also able to because this is very hard to debug thing so
yeah i think this is good yeah plus plus right minus minus all equals to left to right okay and we did
## [74:00]
add up and call then we did was we traversed from up plus one to down we're going to draw and right
then right minus one to left add it down and call and then we did down minus one to up minus minus and
we did it cool so this thing is clear this is this is going to run into some trouble i'm telling you
but let's see if it passes few test cases okay it ran into one problem what is it one two three four
## [74:30]
five okay this is and for this this case is passed okay so one two three four five six seven eight nine
for the odd uh matrix uh it passed right so but for this case that means this case it gave me an
error okay what is that error so it was printing one two three four uh okay so you can see clearly
that we have printed one element twice yeah so why is it so so it printed one two three four eight twelve
eleven ten nine five okay done now we shifted our left right up and down so now what is our left
our left is one that means this right that means this sorry up is one that means this row left is
## [75:00]
also one because we shifted it by one so this this row this column right down is minus one that
means down is also this right and right is minus one right so so we have done this we have printed
this so now this these two these two six and seven right so it prints six and seven fair enough now
it is done right now okay i think i have to again check the screen for this otherwise you won't be able
okay so let me take this one two three four are able to see this one two three four five six seven eight
## [75:30]
nine ten eleven twelve yeah so what is your up your up is uh initially zero left is initially zero right
## [76:00]
is initially zero one two three and down is initially zero one two yeah so you perform the traversal in
the very first day this this this this this this this this this this this done okay now time to
update your up values rough value is now going to be shifted so your value now becomes
up value now becomes one your left value becomes one right your right value it was two initially so it
becomes right where is this so it comes it shifts to this column right so it now becomes uh three
minus one two and your down column it was initially two it becomes one right so up to down that means
## [76:30]
only this row only this row and left to right that is only this columns that is this matrix it is
considering okay now let me take another color so what it does is it tries to go from left to right now let's just
debug according to the code again so now what it what it would do is it would try to go from
it would try to go from left to right so left to right okay so left to right so what is my left left
is one two so what it does it it prints two it prints six it prints seven right now what it would
## [77:00]
do is it would try to go from up to down up plus one till down so what is up and down so up plus one till
down so up is up plus one is two and down is one so it is not less than equals two right so it is this part
skipped right right to left it is right minus one to left right so right minus one to left is uh right
minus one so right minus one is two okay so right that is two right minus one is one right so right
minus one is one left is one and here we are saying we are traversing from traversing from uh right
minus one to left there is an equals two that is why that is why it is printing this extra sticks because
## [77:30]
right minus one is basically your one and your left is one so basically what it is printing is it is
printing this extra sticks again because it is printing matte off if you go here right if you go here it is
matte off down right so what is your call your call is your call is one and your row is your row is
basically your uh down right down right so down is the value is one so it is again printing this so it
printed six from right to left and while doing that down to so right to left it printed six seven
## [78:00]
down to up to down didn't happen now when it is going to trying to go from right to left it ended up
printing six so this is the problem this is the problem so in order to solve this what we need to do and
this problem is from printing so see left to right up to down this is fine this problem happened by
printing right to left okay that we ended up printing a duplicate this problem can also happen can also
happen if you're printing down to up you will see another case right but first let's fix this test
case right so when we're doing from left to right this problem is not going to happen when you're trying
to print from up to down this problem is not going to happen this problem is happening from right to
left so not to ensure that we have to make sure that we are not traversing a duplicate case right we are not
## [78:30]
traversing a duplicate case that is why we have to check that my up should not be equal to down here
in this case okay i think i've not shared the screen but in this case if you see your up is equal to
down right your up is equal to down that means you're in the same column so consider it like this if
you're in the same column that is your matrix is now converted into a one cross cross matrix and if
you traverse from left to right do you need to traverse from right to left because if you traverse from
right to left this would this would invariably print duplicate elements right try to think again your
matrix is now a let's say one cross n matrix not one cross one your matrix is now converted into one into one
## [79:00]
cross n matrix or one cross n matrix yeah so therefore if you have already traversed left to
right right there is no need to cover right to left again right so therefore you have to check that
your if your up is equal to down that means what that means what you now just have only one row left
to traverse you just have you just have one row left to traverse so if you have one row left to traverse
if you're already traversing from left to right you don't need to repeat right to left because it would
print up it would end up printing in uh duplicate elements right okay similarly when you would come at a case
where your right will be equal to left that means what now we have a m cross one matrix that means
## [79:30]
your your matrix basically looks like this that means you have only one column but some rows so therefore
if i've already traversed from up to down if you again do down to left down to up this would print
duplicate elements again recapitulating here what we were doing is here what we were doing is here
the metric size initially like when the when you start when you started traversing the matrix initially
we had multiple rows we had multiple columns so that is why we traverse like left to right
down to uh up to down when we did right down now when we did the right to left since it has multiple
rows and columns we were sure that when we did left to right it was this was in a different row and
## [80:00]
this was in a different row as well when we did down to left but now when you have only one row
when you have only one row right there is no point of doing left to right and right to left again
either do right to left or do left to right here you're doing left to right okay so if you're doing
left to right where your up is equal to down that means you have only one row there is no point of this
you're and you're doing left to right there is no point of being right to left again similarly when you have
only one column and only one column that means your right is equal to left and you're doing up to down there is no point in doing down to up
so that is why you have to add these two conditions let us quickly take over the screen here and uh
so again if you're traversing left to right and up to down that's fine but when you're traversing right
## [80:30]
to left that means the middle opposite of this and and there is only one row right there is only one
row it doesn't make sense to again do this operation so we'll simply do up not equals to down
we won't not here if up not equals to down then only we do this if up equals down we would skip this
there similarly similarly when we are traversing from okay let me put this here
okay similarly when we have only one column that is left is equals because left not equals to right
right left not equals right then we have multiple columns then we can do this it's fine this will
## [81:00]
ensure that you can do this but if you have only one column that means this this condition is reached
right there is no point in doing this again because you have already done it here when you did up to
down right this is already taken care of because there's only one column right so you don't need to do this so
do you need to add these two conditions if up not equals to down then only you traverse on right to
left and if now and if left is not equals right that means you have more than one column then
only do this otherwise you can simply skip this now let us run this and this passes both the test
cases one submit and it accepted cool i think did i solve this problem before oh it's already back in 2021
## [81:30]
long time at that time i was preparing for my interviews but anyway uh is this clear why those extra conditions
was required uh and also many people are asking me to recap see i can pick up so what i can do is i can
go and write on but this this is a such type of a problem where you need to take four cases odd length
even length size matrix of size one matrix of size zero just take these four cases and write on the code
just take this case and write on the code you would understand why and what it is happening now if you
## [82:00]
ask me how did i come up with this approach i simply saw patterns i start from row to left
and when then we are coming traversing from right minus one to left and then we are traversing from
left minus one to up plus one so this is exactly just observation this is just observation and
intuition this is nothing else this is not a tiny programming problem or a recursion problem or any tv
problem where you you can think of an approach or something like that this is just an observation
problem like we didn't use anything fancy over here right this is just basic basic programming this is not
even algorithm right so i hope things are clear homework question i would say he um you can like
## [82:30]
i gave you homeworks in the last class you can probably go with it else uh you can read about
a list you can get your hands dirty with that list you can also write on this question if you are not
familiar with it there are a couple of more questions um you can do this question there is there is another
question that is called spiral matrix two wait i will share it an interesting problem i will provide the photo
there is an interesting problem spiral matrix two and spiral matrix three you can solve this question
## [83:00]
this this once you are clear with this one solve one two solve two three there's also
spiral matrix four question i didn't solve that but uh let me see if that is yeah there's also
spiral matrix four as well so this will further the more relatable problems you solve that would
further strengthen your concerns okay so one just remember it like this spin matrix one we solved two
three and four is what need to solve no you can log out now uh just take a quick poll that if things
are clear you are able to follow my class and uh then we will go let's take a quick poll and yeah
yeah code uh code code code code code yeah just a second let me just leave the code
## [83:30]
right here let me just leave me one moment i'm sharing the code okay submissions
yeah this is the vote
check good 96 people are comfortable which is very pleasing to see so yeah cool uh we will end
## [84:00]
the class here i guess yeah i think we'll end the class over here thanks guys so next class
will be on monday so we are going to keep monday and wednesday around this time uh monday can we
can do it around it uh no monday monday like we will keep the time around 9 to 11. uh next class
would be on monday and uh yeah so till then practice all the questions if you have any doubts you
can reach out to me uh you can reach out to me on discord or instagram i'm available both okay
thanks guys cool it's late almost 11 past 11 so have a great weekend practice all the
questions and you'll see in the next class with a new topic probably we are going to cover hash maps in
## [84:30]
the next class so yeah thanks
thanks for joining us we are going to cover our next class with a new topic
## [85:00]
and we are going to cover our next class with a new topic
and we are going to cover our next class with a new topic
and we are going to cover our next class with a new topic
and we are going to cover our next class with a new topic
and we are going to cover our next class with a new topic
and we are going to cover our next class with a new topic
and we are going to cover our next class with a new topic
and we are going to cover our next class with a new topic
and we are going to cover our next class with a new topic
and we are going to cover our next class with a new topic
and we are going to cover our next class with a new topic
and we are going to cover our next class with a new topic
and we are going to cover our next class with a new topic
and we are going to cover our next class with a new topic
and we are going to cover our next class with a new topic
## [85:30]
and we are going to cover our next class with a new topic
and we are going to cover our next class with a new topic
and we are going to cover our next class with a new topic
and we are going to cover our next class with a new topic
and we are going to cover our next class with a new topic
and we are going to cover our next class with a new topic
