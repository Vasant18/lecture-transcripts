# DSA-7-mixed-problem-solving

## [00:00]
the sum of digits so let me share my screen
okay are you guys able to see my screen the sum of digits this code is everything working fine
as expected yes great so guys today's agenda would be that we won't be learning any new topic today
## [00:30]
the focus would be to solve some tricky problems from the already covered topics
okay for example let's start with a very simple problem sum of digits so if i ask you how you can
find sum of digits for a given number n so if you have this input one two six if you have this input
one two six then the result for this will be one plus two plus six that will be equal to
## [01:00]
nine correct if we want to find sum of digits for this number the result would be seven plus
two plus five plus three so this is nine plus eight nine plus eight would be 17 this will be 17.
so we will we will be given this number and we have to print sum of sum of its digits now do you guys
remember that how did we solve this problem what technique did we use to solve this problem
## [01:30]
yes correct we do mod 10 we do mod 10 which will help us find the last digit and we keep on doing it
so first we'll find three we will add three to the answer then we will add five to the answer then we
will add two to the answer then we will add seven to the answer the logic was we can maintain let's say
a sum variable equal to zero we can write a loop while this n is not equal to zero do what
## [02:00]
do on do this sum plus equal to n modulo 10 and then do n divide equal to
i hope everyone understands this code but first we will find this large digit this is three we will add
three to our sum and we will change then we will remove this three from this number then we will add
five then we will remove five from this number then we will add two remove two from the number then we
## [02:30]
will add seven remove some of the number and finally number becomes zero i hope this makes sense to
everyone and at last we can just see out this sum see out this
okay okay so let's write the code for this part that first we take one input n
then we find some using this while loop while n is not equal to zero sum plus equal to n mod 10
## [03:00]
this is the last digit and then remove the logic by doing n divide equal to 10 and print sum at the last print
sum at the last yes so for this number we just get one which is expected right let's try for 126 and let's try
for 7 253 as well let's run it so we get 9 and 17 as expected i hope this makes sense to everyone we
## [03:30]
have already covered this in the loop section yes okay now so this code will work if the numbers are small
okay so integers can store integers can store numbers still around 10 to power 9 around 10 to power 9
right so let's see if i give a number 10 to power 9 here so 1 2 3 4 5 6 7 8 9 so for this number the sum of
## [04:00]
digits should be 1 1 plus all 0 so it should be 1 working perfectly fine but what if guys if i give
a number more than 10 to power 9 let's say if i give a number 10 to power 10 now do you think we will get
the correct answer for this input 10 to power 10 will integer be able to store this 10 to power 10 in
this variable let's try
## [04:30]
if you clearly observe we get 46 here is this 46 the correct answer no it is not so what is the problem
here we have put a number which is more than integers limit so guys how do we fix this problem
how can we fix this problem what we can do to fix this yes we can use long long we can just make this
long long and the issue will be resolved issue will be resolved right okay fine now similar to integer
## [05:00]
long long also has some limit okay long long has limit around 10 to power 18
10 to power 18 so it is currently 10 to power 10 so let me add nine more zeros
working perfectly fine till 10 to power 18 whereas what will happen if i add let's say two three more zeros
now will this give me a correct answer will we be able to find the correct answer using this logic
## [05:30]
let's run this again can you see a problem here if we try to give input more than long long limit also
this logic will fail this logic will fail why the logic fails because if let's say i try to print n itself
if the number was smaller if number was around 10 to power 18
then we get get get this same result perfect let's increase this a bit let's put one more zero
## [06:00]
now if you see if it exceeds the limit it takes a garbage value and then finds the answer for this garbage value
but that's not what we want we wanted to find some of digits of this number
also what if i give a very huge number like this
now will long long be able to store such a big number no it won't be now for such cases for such
## [06:30]
cases how we can find sum of digits okay now is the problem clear to everyone that what we are trying
to do is we are trying to find sum of digits for a number that cannot be stored even in a long long variable
is the question clear to everyone that we are focusing upon very big numbers very big numbers
## [07:00]
that even long long cannot store
long long cannot store
any ideas what can we use apart from long what we can do here
yes or a perfect we can use strings we can use strings here let's see how strings can be helpful in this case
so if input is such a big number it is clear that we cannot store this in an integer or even a long long
## [07:30]
can it take this input in a string let's say create one string s and do c in s and then print s itself
now what will this s store this entire thing let's try to run this great we are able to store this
huge number in a string in a string okay great now storing part is done once we have stored this number
## [08:00]
once we have stored this number how we can find sum of digits how we can find sum of digits let's see
what will happen let's see what will happen let's see what will happen here for example the number was
let's take this small example first
okay so what we are doing is we are storing this number in a string like this
yes so at index 0 we will have 7 at index 1 we will have 2 at index 2 we will have 5 at index 3 we will have
## [08:30]
3 correct okay now how we can traverse over this string how we can traverse over this string similar to arrays
perfect how we can first of all find the number of elements in this string yes we can do int n equal to
s dot size okay then we can run a loop over this for i equal to 0
## [09:00]
i less than n i plus plus and we want to find sum of digits so let's create a sum variable as well let's
create one sum variable as well i'll just write it here itself n is s dot size and sum is 0 sum is 0
here what we can do can i just write sum plus equal to s of i
## [09:30]
and then print sum and then finally print this sum at the end okay does this logic makes sense to
everyone that we go to every one that we go to every digit one by one and add it to our sum add it to our sum
so it will be 7 plus 2 plus 5 plus 3 okay let's write this code let's write this code
## [10:00]
so we say n is equal to s dot size so we say n is equal to s dot size then you traverse over this tray
like this and you do sum plus equal to s of i at the end you print the sum sum equal to z
perfect let's see if this code works let's try for a smaller example first i will bring this example back
let's try for this example so for this example the answer should be equal to 19 9 plus 8 sorry 9 plus
## [10:30]
8 would be 17 should be 17 let's see what output we'll get
oh we are not getting us 18 it should have been 9 plus 8 17 but we are not getting 17 we have got 209
we have got 209 can anyone tell me what is the problem here is something wrong
wrong with our code have we done something wrong yes s chi value guys s chi value
## [11:00]
okay so let's see if i just give one digit one in the input the other should be equal to one itself
we have only one digit one so some should be one only but if i run this we get 49 we get 49 so it means
we know s is what s is what s let's say is this 7 2 5 3 okay if i ask you what is s of 0 s of 0 is
## [11:30]
this character 7 s of 1 is this character 2 s of 2 is this character 5 s of 3 is what this character 3
yes so this character 7 means what value if we go back to the sky table this guys this character 7 means 55
## [12:00]
this character 1 means 49 yes this character 0 means 48 now a very important question to ask how we can convert
how we can convert this character 0 to 0 how can we convert a character 1 to a 1 how we can convert a
character 2 to this integer 2 similarly how can we convert this character 9 into this 9 what can be done here
## [12:30]
what can be done any ideas guys what can be done type casting type casting s to y okay yes we can do minus 0
perfect it is simplest approach that you can follow okay so we know 0s s chi value is 48
i want to convert i want to convert this 0 to this integer 0 what if i do minus 48 the sky will become 0 itself
## [13:00]
it is equivalent to 48 right if i just subtract 48 from this i will get this it's s chi value is 49 if i
subtract 48 we will get this too does this make sense to everyone we can just subtract 48 from each of these guys
## [13:30]
to get the required value to get the required value that's it we can just do s of i minus 48 s of i minus 48
that's it now we'll get the expected result now we'll get the expected result instead of 48 you can
even write this character 0 because because both are one in the same thing because both are one in the same
## [14:00]
thing itself okay is this logic clear to everyone that if we have very big numbers very huge numbers in
that cases in those cases we can use string to store the number and find the answer the only thing there
to take care is these sky values there you will not get digits by default you will get these characters
and in that case we have to convert them into actual integers and how we can do that by subtracting
## [14:30]
either 48 or subtracting this character 0 subtracting this character 0. i hope it is clear to everyone
is everyone clear with this
so this question i have already added the assignment questions on code forces
## [15:00]
so if you want to give it a try you can go to code forces
and submit it here in this bootcamp group we will find assignment for mixed practice
okay so we have solved this problem first this is sum of digits to chicken the first four problems are
fairly simple so starting from the fifth one we'll cover these first and if time is late then we'll cover
## [15:30]
the remaining one also okay great now let's move to the next problem next problem is
compress strength next problem is compress strength okay let's see what is given in this problem
so we will be given a string we will be given a string and we have to compress it in some format
so a format can be something like this so if you see we have three consecutive a's so we can rewrite
## [16:00]
it as a 3 okay then we have two consecutive b's we can write it as b is coming twice then we have d
coming twice so d 2 then we have c coming twice so we can write c with a 3 okay perfect let's see the next
example let's see if we have this example we have x coming only once so we just write x we do not write
## [16:30]
one with that okay then we have y coming only once so we write y here we don't write one as it coming
only once then z is coming thrice so we write z is coming three times z is coming three times okay let's
try to figure out the output for this so here g is coming twice g is coming twice then t is coming four times
t is coming four times then f is also coming four times
## [17:00]
then r is coming twice so r2 then e is coming thrice
let's say again we have four g's at last so we'll write now g is also coming four times together
okay so we compress it so we have three a's we write a3 we have two b's we write b2 we have two d's we
## [17:30]
write d2 we have three c's we write c3 here we have two g's we write g2 four t's t4 four f's f4
two r's r2 three e's e3 four times g g4 see we have x only once so we write x only we have y only one
so we write y only we have z3 so we write z3 we write z3 is the problem great everyone that for a given
## [18:00]
input what should be the expected output let's take one simple example one more example
let's say we have a b c d e okay here everyone is coming only once everyone is coming only once
so the output will be same as the given string that is a b c d a b c d
is everyone clear with the question
## [18:30]
let's check if it is fine yes great okay now how we can solve this how we can convert this input into
this format into this format let's think about it let's focus upon this first example
okay first we need to process this all these a's then we need to focus upon these two b's then we need to
## [19:00]
process on this next chunk that is two d's then we need to focus upon these three c's right okay so
so the very common strategy you can use here is that first you create one i variable here
you start your string from this you start your journey from this index zero element the first element
## [19:30]
okay at the same time at the same time you create one j variable which is initially
at this point at this point only this is initially at this point only here you also create one counter
variable initially count is zero okay now does this s of j the element at j matches the element at i
## [20:00]
so are they both same yes they both are a so we increase our count and move the j pointer forward j
pointer forward perfect again we compare the element at i and element at j again they both are same perfect
so we increase the count and it becomes two it becomes two again do j plus plus
now here again we compare the element at i and element at j they both are same again increase the count
## [20:30]
and move j forward move j forward now if you see the elements at i and elements at j element at j
they do not match anymore they do not match anymore they do not match anymore what does that mean that
means the current group is completed the current group is completed and we can safely print
a3 we can safely print a and this count perfect once this processing has been done for the first group
## [21:00]
now we need to process the same thing for the remaining part for the remaining part so now where this i
pointer should go now where this i pointer should go yes it should go at this j it should go at this j itself
and here again we'll repeat the same process we again create a counter that is zero
## [21:30]
we start our journey from here we check element at i and element are j are they both same yes they
both are same so increase your count by one and move your j pointer for it again compare the element
at i and element at j they both are same perfect increase the counter and move forward and move forward
## [22:00]
now you compare again element at i and element at j they both are not same they are not same anymore what
does that mean it means the current group has been completed now we can print the element at i that was
b with its count that was two with its count that was two and this group is also completed now repeat the
same thing for the next group how to move to the next group yes move this i pointer to j move this i pointer
## [22:30]
to j with this i think we can write some code we can write some code okay so i'll write some code and
continue the dry run after i have written the code so we need to create two pointers first let's say i create
only i i create i equal to zero we need to cover the entire string yes let's say n is the length of this
string so n is equal to s dot size s dot size okay i'll write a while loop here while i is less than n
## [23:00]
because we need to cover all the indices need to cover all the indices right at this point i create one
variable j that is equal to i with that i also create a counter variable count is also zero right now
then i write a loop to cover the current group so initially what will happen
## [23:30]
till now what we have done we have said i will be at index zero i will be at this spot index zero
okay here n is equal to how much n is equal to
one two three four five six seven eight nine ten so n is equal to 10
i is at zero right now okay then if this zero is less than 10 so we enter this loop
## [24:00]
okay then we create a variable j at the same location as i and we create one counter equal to zero
counter equal to zero now we need to process this current group so we can write a while loop
while this j is inside the string
and it matches s of i if elements at i and j are same so we can do count plus plus and we can do j plus
## [24:30]
plus also j plus plus also okay let's see how this loop will behave okay so j is here j is here right now
element at i is a element at j is also a so they both are same increase your counter counter becomes one
## [25:00]
and j moves here j moves here again you compare elements at i and j they both are same perfect increase
so increase counter and move forward move forward now as soon as you reach here what will happen j is still
inside the string but are they both matching is this a equal to b not anymore so we come out of this loop we
## [25:30]
come out of this loop we have this count available with us we have this count available with us so what
we can do we can print this s of i element at i with this count so we can say
c out s of c out s of c out s of i with this count and once you do this now we have to move to the next
## [26:00]
group this b so we just need to move this i to this j move i to this j that's it so we do i equal to j i equal to j
to j that's it let's complete the dry run so i will reach here i will reach here
again what we do i is still inside the string we create j at i perfect we create count equal to zero
## [26:30]
count is zero awesome then we compare is j inside the string yes are they both matching they both match
increase the counter so count will become one and move this j forward again compare these two they
both match increase the counter move j forward now they both are not the same anymore so we come out of
## [27:00]
this loop we print this b along with this count so we print this b2 we print this b2 so this part has
already been printed that's amazing then we move this i to j then we move this i to j awesome again we
create j at the same location and count is zero and count is zero so here also again the same thing will
happen count becomes one count becomes one j moves forward count becomes two j moves forward they both
## [27:30]
aren't same anymore so we come out of this loop print that this d appeared two times so we have printed
till this point great now move this i to j now move this i at this location j okay same thing here
you create j at the same location and count is zero again they both match so move this forward increase
## [28:00]
the counter again they both match move it forward increase the counter again they both match move it
forward increase the counter now you can see j is not less than n anymore j has reached n j has reached n
so we come out of this loop so we come out of this loop so element was c and it appeared three times so we
did do this and we move i to j now i also reaches n at the end so we come out of the outer loop as well
## [28:30]
is this logic making sense to everyone that how we are able to solve it so easily by maintaining this two
pointers i and j so we are processing every chunk every chunk one by one every chunk one by one using this
## [29:00]
two pointer logic using this two pointers logic is it clear to everyone yes great so let's write the code here for this
so we have let's say triple a double b double d then triple c what we do n we have to create like this
then we'll create one variable i equal to zero while i is less than n you create a variable j equal to i
## [29:30]
you create one counter also while j is less than n and they both match
do count plus plus and j plus plus here you print s of i
with the count and you move your i at j you move i to j the next group all right let's see if it works or not
## [30:00]
yes so i feel it works as expected it works as expected okay now guys is this correct
or we have missed one single case is something missing from this
yes yes count one case is missing right what if i give a double b triple c and d let's say five six
times six times now we get a1 b2 c3 d6 what is wrong here we shouldn't have printed one here
## [30:30]
it should have printed one here so how can we make sure we never print one we never print one
so instead of printing this count always can we have a check before
that if this count is more than one then only print it then only print this
## [31:00]
then only print this card
okay now if any chunk has only one element the count will not be printed the count will not be printed
it will be printed only if it has more than one elements it has more than one elements
clear to everyone easier
yes great so i think this question is right now not on code forces in your assignments
## [31:30]
so i think f is missing so this will be added by the end of the class so you can solve it once
the class is over all right now similar to this similar to this we have the next question next question is
that we will be given a string which can have multiple spaces so spaces
so there can be any number of spaces between any two words okay okay so first of all guys how will you take
## [32:00]
input for this kind of string how can you take input for such kind of strings will cn s work here will this work
yes or no will this cn s work
no this will not work what we should use what we should use yes we should use get line we should
use get line so we'll use get line cn s for such kind of strings which can contain spaces which can contain
## [32:30]
spaces okay once the input part is done the question here asks us it asks us to find the length of the
longest word so if we check first word first word is just i length is one this second word is am it is
length is two learning will have length of eight it's eight right one two three four five it's eight right
## [33:00]
one two three four five six seven eight and dsa will have length three okay so what is the length of
the longest word longest word is learning having a length of eight hence we print eight here we print
eight okay similarly in this example we have improving myself every day so improving has how many letters
one two three four five six seven eight nine so nine one two three four five six six one two three four
## [33:30]
five six seven eight so again here the length of the longest word will be nine hence we print nine hence we print nine
so is the question here to everyone that what we are trying to solve we have to find the length we have to find the
length of the length of the longest word length of the longest word yes
now how can we solve this problem how can we solve this problem yes can we use a similar logic that we just
## [34:00]
discussed let's say we are at this improving we'll keep one i here we'll create one j here we'll process this chunk
until we hit a space and we can maintain a counter
right once this chunk is completed we can compare this current length with the maximum length
## [34:30]
and then move to the next chunk and repeat the same steps there
okay are you guys getting the hint that what we can do we can do a similar kind of strategy we can follow a
same kind of strategy to solve this problem
okay so let's say we are at
## [35:00]
so for now i'll remove spaces from the beginning i'll tell you how to tackle them
properly okay let's see we start our journey from here i is here right we need to process
this chunk first then process the next chunk then process the next chunk we create one variable i
here and j at the same location right we create a counter
## [35:30]
count is zero initially right we check is the element at j is the element at j equal to space
is this a space no it means we are still on the same chunk so increase the count and move forward
is this a space no it is not so increase the count and move forward
is this element a space no so increase the count and move forward
## [36:00]
is this element a space no so increase the count and move forward
is this element a space no it is not so increase the count and move forward
is this element a space no so increase the count and move forward
## [36:30]
is this element of space no increase the count and move forward
is this element a space no increase the count and move forward
is this element a space no increase the count and move forward
now is this element a space yes it is a space a space means this word has been completed this word has
## [37:00]
been completed yes what is the length of the current word it is length it is nine it is nine so can we have an
answer variable out of this loop answer initially can be zero here we can check if this count
is more than the answer we update our answer to count we update our answer to count that's how we find maximum
that's how we find maximum yes okay now once this step is done once this step is done we should move our eye to which place yes move your eye at j
## [37:30]
where we will have a space where we will have a space where we will have a space okay fine
now the last thing to tackle here is what we do with spaces what we do with spaces so guys if the current
element is a space will any word start from there if this current element is a space will any word
## [38:00]
start from there no so if if at this location i we ever find a space can we just do i plus plus and move forward
again we have a space so do i plus plus move forward again a space i plus plus move forward at the next
place we have m so again repeat the same logic create a j here do the same thing with count and j you keep
## [38:30]
on moving this forward you reach here okay the word ends move your i here at this j
and then you say again at i you have a space just ignore the space and move forward move forward move
forward move forward we reach here again repeat those same steps again repeat those same steps so i'll
write the pseudo code for this it is exactly similar problem that we have just solved so we first of all
## [39:00]
create n that is s dot size we create i equal to zero we write while i is less than n
let's make it capital n first check if s of i is a space if it is a space
## [39:30]
then what do what then do what just do i plus plus and continue from here and continue from here guys
what does this continue do what do we mean by continue continue means the remaining part will not be
executed and directly go here we directly go here yes okay if it was a space do this otherwise you come here
otherwise you come here you create a j variable at i you create one counter equal to zero write the same logic
## [40:00]
while this j is less than n
and s of j is not equal to a space it means we are in the same world we are in the same world
just do count plus plus j plus plus perfect once this word end once this words end we reach here
## [40:30]
we can just say if this count is better than our answer
just update our answer to this count
that's that's it and where now i will go i will move to the j point to the j pointer that's it
we have just added this next condition that if we see any space just ignore that move on
## [41:00]
otherwise if you see we're doing more or less the same thing itself the same thing itself
okay is this clear to everyone is everyone clear with this
yes
can we just use you can use split but split is not available by default in c plus plus
okay an interviewer might ask you to solve it yourself completely without using any inbuilt
## [41:30]
function you should be capable of doing that as well
by this simple logic it's not that difficult just maintain these two pointers and it should be good
enough okay so very easy to code very easy to code so if we move here what will change in inner code
let's say i give you upper i am learning c plus plus okay first how to take input we have to use get
## [42:00]
line for that get line c in s we get this entire string we create a size variable we create one answer
variable as well then just one more part if s of i is equal to space you just continue
and before continuing make sure you do i plus plus otherwise you will be stuck in this at the same
spot forever that do not want okay then you create j at i you process the current word s of i
## [42:30]
or we can say s of j s of j is not equal to a space till then you are stay in the same word increase the
counter here you can just say if this count is better than the answer update your answer to this count
and then you can move i to j that's it at the end you print this answer
## [43:00]
learning contains eight perfect it is matching with the answer let's check the other example also
other example was improving myself every day let's give multiple spaces in between
to ensure this logic works fine doesn't matter right because this condition will handle everything for
us no matter how many spaces we get they will still be ignored they will still be ignored
so get nine as the answer which is the expected answer itself
## [43:30]
easy guys that how we can process chunks one by one
there are some more ways to solve this but i feel is the easiest way with which you can solve any type
of problem of this category chicken you won't have to handle any h cases separately if you follow this approach
after what skip continue
## [44:00]
no max space cannot be the answer we have to ignore spaces that's clearly given in the
question we have to ignore spaces words means there should be some letters there should be some alphabets
right i think someone was asking what's the use of this continue so i'll quickly complete the dry run
for this case and it should be crystal clear to you okay so we start from this location i
okay okay is this i a space is it a space no it is not a space so this block will not be executed
## [44:30]
we come at this point we come at this point we come at this point so you haven't
per kya hooga j create hooga which will process this entire word one by one
achcha process hoa go forward go forward at the same time count will also keep on increasing
this will stop once you reach a space so this is space where you will move this i to j as well
## [45:00]
chicken okay okay perfect and you will do the comparison that is required that's fine chicken
up now see what will happen i par kya rakhau hai i par a space hai so space means
go forward and continue so you do i plus plus
so you do i plus plus and you move here again i bar kya rakhau hai space rakhau hai again do i plus
## [45:30]
plus and continue i plus and continue what continue will do is it will skip the
the bottom part and directly move here the execution directly moves here okay that's exactly what we
want so this will this will keep on happening until there is a space as soon as we reach here as soon
as we reach here this is a non-space so again the same process will be followed to find the length of
## [46:00]
this one to find the length of this one i hope this makes sense
easier now would you guys be able to solve these kind of problems in which
we need to process items in chunks items in chunks
yes great
now we have solved three problems based on strings based on strings now let's solve some interesting
## [46:30]
problems based on 2d arrays based on 2d arrays okay okay here we are given a n cross n 2d array
chicken n cross n means number of rows number of rows are three in this case first row second row third row
and number of columns also are three so they both will be the same they both will be the same we have to
find the sum of diagonal elements by diagonal we mean the primary diagonal we have to find
## [47:00]
sum of sum of these elements so in this case what will be the answer the answer will be
5 plus 5 plus 6 that will be equal to 16 equal to 16 what will be the answer for this case
we have to only cover the diagonal elements this will be 1 plus 6 plus 8 plus 9 this will be equal to
so 9 plus 1 will be 10 plus 14 will be 24 will be 24 i hope the question is near to everyone
## [47:30]
right what we are trying to solve we given a 2d array we are trying to find sum of diagonal elements sum of
diagonal elements sum of diagonal elements sum of diagonal elements
okay now there is a very interesting property about diagonal elements so let's write the indexing so
row number zero row one row two column zero column one column two row zero row one row two row three
## [48:00]
column column zero column column one column two column three guys can you tell me one interesting property
about these diagonal elements these diagonal elements so what is the coordinate for this element it is 0 comma 0
## [48:30]
the coordinate for this cell is what 1 1 the coordinate for this cell is what 2 comma 2
okay what are the coordinates for this cell
0 0 0 this cell has 1 1 this cell has 2 comma 2 this cell has 3 comma 3
## [49:00]
so can you observe a property for diagonal elements can we say if any element want to lie at a diagonal
row number should always be equal to the column number can we say that
row number should be equal to the column number
right okay so in this case we have to find the sum at 0 0 sum at 1 1 sum at 2 2
## [49:30]
in this case we have to find sum at 0 0 1 1 2 2 and 3 3
so it means we just need to cover these elements just need to cover these elements
so once the input has been taken once the input has been taken can we say we create two variables
let's say i and j i will be at 0 j will also be at 0
## [50:00]
row number is 0 column is also 0 from here you move here so if you want to move here how the row number
changes if you want to move in this direction row number increases by 1 and at the same time
column also increases by one so both of them both of them increases if you want to move from this spot
to this spot again row number will increase by one column also will increase by one so can i say
## [50:30]
our sum is equal to 0 we can write a while loop while i is less than n and j is also less than n
just do sum plus equal to a of ij
and move both of them forward move both of them forward so first we add zero zero then we will add
## [51:00]
one one then we will add two two we will add three three until they go outside the array so first we do
plus one then plus six then plus eight then plus nine and then they both reach here and we stop and we
stop is this logic making sense to everyone is this logic making sense to everyone that how we can find
## [51:30]
some of the diagonal elements sum of these diagonal elements yes like if you want you can solve this
with a single variable also because in this case we have a n cross n 2d ra so you can do like this also
we can remove this variable j if you want because both of them will stay same forever you can put i also here
## [52:00]
this will also be fine you can remove this condition also so this code will also work
in the same fashion okay but now you may ask if this code works why did you write this in the first place
## [52:30]
the reasoning behind this is currently in this question in this problem you are finding the sum of
these diagonal elements what if what if we were asked to find some of the other diagonal
what if we were asked to find let's say the sum of this diagonal elements
## [53:00]
how will you find some of these diagonal elements so first see from which point you will start your
journey first is this cell okay i will be at zero row will be at zero
where will be your j j will be in the last column what is the last column last column is three which
is same as n minus one same as n minus one it is a n cross n 2d ra so it is n minus one okay now
## [53:30]
first add this element eight into your answer and then move like this then add two then move like this
then move like this okay now the question is how we can move like this how we can move like this so to
move in this direction see what is changing first look at row is your row increasing while you move in this
direction yes row is increasing so it every step we will do i plus plus i plus right now look at your column
## [54:00]
how column is changing column is decreasing column is decreasing while at every step from here you go here
first column was three now it became two then it became one then it became zero right so j should be
decremented at every step chicken does this make sense to everyone that we start our journey from here
## [54:30]
do i plus plus and j minus minus we reach here again do i plus plus j minus once we reach here again do i
plus plus we reach here j minus minus we reach here okay so same loop can help us
same loop can help us now j is decrementing so we should write j greater than equal to zero so that we're
always inside the 2d array so we have just changed
## [55:00]
these two things this is a generic idea which covers all type of problems so whenever i'm solving any problem
no my goal is to solve all category of problems not just one single problem chicken with this template
with this code you can solve any kind of problem based on diagonal if you want to travel like this you
can use this template if you want to travel like this you can use this kind of template just change the
## [55:30]
starting point and the step and the step is this clear to everyone that how this code will be executed
is this clear to everyone
yes yes even if it was a rectangle this code will work this code will work the only change
for rectangle will be that this will become m minus one this will become m minus one okay remaining part
## [56:00]
will remain exactly the same exactly the same okay so very easy to just take the input of the 2d array
so i just let's see if we can put this diagonal sum okay so we take input of this 2d array and just add
these elements just add these elements okay super easy so let's try to code it first take input n
## [56:30]
let's try to code it then create a 2d array of n cross n
great now take the input i hope everyone knows how to take input
let's write two loops
first take the first row in the second row third row and so on to take input row wise
here do c a a a of ij or array of ij once the input part is done now we just need to find some diagonal
## [57:00]
element so we can create answer equal to zero okay create i equal to zero j equal to zero
while i is less than n and j is less than n do answer plus equal to array of ij and move your i forward move
your j that's it and the answer let's try for the sample
## [57:30]
yes it works as expected as we discussed we can remove this j also from here
specifically for this problem you can do i comma i as well this should also be fine this should also work
all right let's submit this
## [58:00]
so okay so this was easy this was easy
the next problems on 2d arrays are quite interesting let's discuss about them okay
in the next problem we are again given a square or a n cross n2d array a n cross n2d array
okay our goal is to rotate this 2d array by 90 degree clockwise
## [58:30]
we have to write clockwise like this so this will become this will become
seven seven seven seven seven seven seven four one then we will have eight five two
eight five two then we will have nine six three nine six and three so we have to print it like this
to print it after rotation let's see what will happen for this example
## [59:00]
if we rotate it clockwise like this first row will be this thing
eight ten five one then we will have sixteen five six two then seventeen six seven three then twenty
nine eight and four
right okay so first of all is everyone clear with the problem statement that what we have been asked
## [59:30]
given a two d array we have to rotate it by 90 90 degree clockwise
and we will get this will be seven four one eight five two and nine six three and nine six three
okay is everyone clear with the problem statement
yes okay now let's discuss how we can solve this problem how we can print this 2d array in this
## [60:00]
clockwise fashion after rotating it by 90 degrees clockwise okay so guys if we focus on the high level first okay
first we are printing this column
seven four one then we print the next column
then we print the next column in the bottom up way in the bottom up way right so first i'll just copy this
## [60:30]
so first we are guys printing column zero
then we are printing column one then we are printing column two now in which direction we are printing it
it from bottom to top from bottom to top
okay bottom to top where is the outer loop so kind of we are fixing the column number first
## [61:00]
so first we are fixing a column number to the outer loop or the first loop should be for column so we'll write
for j equal to zero j less than m i am solving it for generic n cross m2dr
## [61:30]
okay so let's say column number is m so we do j plus plus first print column zero then print column one
then print column two okay okay once we are on let's say column zero
we need to print all elements from bottom to top from bottom to top so initially row number or i will be at this last spot
## [62:00]
n minus one and will go up like this will go up like this we'll write a loop
of i of i that starts from n minus one and goes to the top
and here we just print
array of ij array of ij
i think someone asked me on discord key why did i write this j loop first why i didn't use i
## [62:30]
here in j the reasoning behind is very simple reasoning that is very simple key whenever i want to refer a
column i will use j to refer a column i will use j to refer a row i will use i so that i always write
array of ij i will never write array of ji okay so here i am referring to a column that first column
row number is zero row number is n minus one you print this go up print this go up print this go up
## [63:00]
it is completed move to the next column print this go up print this go up print this go up print this over
go to the next column print this go up go up over we come out of this
and just do an endel here just do an endel at this location that's it so
## [63:30]
it's this simple chicken now i will see a lot of people what will do what they will do is they will
try to modify the input they will try to take input in some other way like that's not what i would
recommend first in almost all 2d array problems the first step should be to take this input
do not make any alteration with this part up input hello as it is then decide how you want to solve
## [64:00]
this problem now to solve it we just need to write this code to print it in a rotation fashion in a
rotated fashion okay first print column 0 like this then column 1 like this then column 2 like this
so very easy to code as well j equal to 0 j less than here n and m both are same so i can i use n
only here j plus plus and print this column now in the bottom up fashion so i will be n minus 1 first go
## [64:30]
to 0 i minus minus here you do see out array of i j
and you do and
yes i think it matches with the expected output 7 4 1 then 8 5 2 and 9 6 3 perfect let's test for one more
example let's say we have 4 cross 4 grid that is 1 2 3 4 5 6 7 8 10 5 6 and 9 8 16 17 20.
## [65:00]
i think this works as well i think this works as well 8 10 5 1 then 16 5 6 2 perfect 17 6 7 3 29 84.
i hope this makes sense to everyone is it clear to everyone that how we are printing this in the
## [65:30]
required fashion in the required fashion
okay now if you think from the interview perspective now what they can ask currently we rotate this
clockwise they can ask anti-clockwise yes they can say rotate by 180 degrees make it 180 so these kind of
## [66:00]
questions can be asked right so if you know how will we solve this properly conceptually you can solve
the other ones as well right you can try them on your own you may find a similar question in the contest as
well okay is it clear to everyone can we move forward
yes great now the next one next one next one is very fun to solve it is a very famous problem as in a lot of
## [66:30]
companies it is spiral matrix okay now given a 2d array we have to print its element in this spiral fashion
first print first print this then go inside this layer and print these elements
the output will be 1 2 3 4 5 6 7 8 9 10 11 12 13 14 then move here 15 16 17 18 19 20.
## [67:00]
we have to print in this order let's see this example we'll cover first this line this this this this
okay i think something is wrong here okay first we cover this then we cover this layer then we cover
this layer this should be our answer we should cover elements in this order and here the result will be
1 2 3 4 5 6 then print 12 18 24 30 36 35 34 33 32 31 25 19 13 7 then print 8 9 10 11 17 23 29 28 27 26 20 14
## [67:30]
15 16 22 21 right to cover elements in this order and we have to print them in a single line in a single line
like this. Is this question clear to everyone that what we have to solve for? What we have to solve?
## [68:00]
Yes, correct. Guys, have we solved a similar problem before? Have we solved a similar problem
before? I think we have solved a problem known as boundary traversal in which the focus was only
upon the boundary elements like this. So, let us quickly revise that, that how did we solve the
## [68:30]
boundary traversal problem? Let us say we have 1, 2, 3, 4, 5, 6, 7, 8, 9, 10,
11, 12, 13, 14, 15, 16, 17, 18, 19 and 20. Let us say it is the input given to us. It is a rectangle now.
## [69:00]
Okay. If we just want the boundary elements, if we just want the boundary elements, then we said we
will divide our problem into four smaller sub problems. So, first we will print these elements.
Then we will print these elements. Then we will print these elements.
## [69:30]
Then we will print these remaining elements. Yes. So, it was the boundary traversal problem.
It was the boundary traversal problem. Okay. So, let us write again the code for this boundary traversal.
And with the help of this, we can solve the spiral also. With minimal changes, we can solve this problem
also. First, let us quickly write the code for boundary traversal. The first step was to print the first
## [70:00]
row or this starting row or this starting row. You need to print this first row.
Print this starting row. It is starting row. So, it is row number 0, right? 0, 1, 2, 3, 0, 1, 2, 3, 4.
Okay. Starting row means
i will be equal to 0. I will be equal to 0. I will be equal to 0. I will be equal to 0. I will be equal to 0.
## [70:30]
And j will go from 0 to this last cell, last column. I is 0 and j will go from 0 to m minus 1, 0 to m minus 1.
So, we can easily write a loop for that. So, for j equal to 0, j less than m, j plus plus,
plus, you print c out, array of, here row number is 0. So, we write 0 here and column number is changing. That is j.
## [71:00]
So, this loop, this loop will cover this green part. This green part will be covered by this loop.
Yes. Now, how we can print this yellow part? This yellow portion.
So, now we are on the last column or the ending column. Yes. We are on the ending column right now.
## [71:30]
Ending column. Yes. Ending column means j will be equal to how much?
Yes. J will be equal to m minus 1. J will be equal to m minus 1.
J will be equal to m minus 1. And your row. I will start from 1 and go till last. And go till last.
## [72:00]
So, I will be equal to m minus 1. So, very easy to write the code for this as well.
So, here your row will change. Row will start from 1.
We will go till last. That is m. We do i plus plus chicken. We see out
array of i. So, i is changing and for all of them, j is fixed. What is j? J is equal to m minus 1.
## [72:30]
J is equal to m minus 1.
Perfect. So, this loop will cover this yellow part. This yellow part. How do we cover this red part now?
So, now we are on the last row. The last row or the ending row, we can say. Now, we are on the ending row.
Ending row means ending row means i will be equal to n minus 1. i will be equal to n minus 1.
## [73:00]
And column will start from the second last column and will go till 0.
will go till 0. So, j will start from m minus 2 and go up till 0. And go up till 0.
Let us write the loop for this as well. So, here column is changing. Starting from m minus 2.
## [73:30]
Going up till 0. Going j minus minus. And we print again the same thing.
So, row is here n minus 1. And column is j. Column is changing here.
So, this loop will cover this red part. This red part. Now, only these elements are lit. Now,
only these elements are lit. So, it is the first column or we can see the starting column.
## [74:00]
So, starting column. Okay. Starting column means guys, j will be equal to 0.
j will be equal to 0. And we have to cover these rows.
These rows. So, we start from the second last row and go up till the second row or this index 1, row 1.
So, we start our row from n minus 2 and go up till 1 and go up till 1.
## [74:30]
So, let us write the code for this as well. So, here i is changing.
And then 1, i minus minus. So, we see out array of i is changing and j is 0 and j is 0.
j is 0. I hope everyone has clarity on this. That's how this code will work.
## [75:00]
Right? How this code will work. If you don't have clarity on this, I would recommend that you again
was the 2D arrays part. We have discussed this problem in much detail there.
And to solve this spiral one, this boundary traversal is a prerequisite. You need to know this
to solve the spiral matrix. So, people who attended the 2D arrays class, is everyone clear at this point
that how we can print the boundary? How we can print the boundary elements? Yes. Boundaries are clear.
## [75:30]
Now, if we go back to the spiral problem. If you see here, if first we cover the boundary
elements with this logic, I think, all these elements will be printed. Once these elements
are printed, now we have to repeat the same process, but for the inner layer. But for the inner layer.
So, we need a mechanism through which we can move into the inner layer. Let's understand from this
## [76:00]
example. So, if you see the first layer, that is the red one. This red one covers these elements.
I think we can very easily cover these elements using boundary traversal. Yes. Now, we need a
mechanism so that we can move into inner layer, into this part and again print the boundary there.
Once this is printed, again move inside the inner layer and apply the boundary traversal once again.
What we are trying to do is, first print boundary, then go into inner layer, again print boundary,
## [76:30]
go into inner layer, again print boundary. Now, the only challenge is, how we go inside the inner layer,
how we can move in the layers, how we can move inside in this layer. That is very, very simple.
You just need to maintain four variables. Just maintain four variables. Those four variables are
start row, end row, start column, and ending column, end column. Okay.
Guys, initially, initially, your layer is this one. You are on this outermost layer. Yes. So, start row is 0,
## [77:00]
ending row is n minus 1, starting column is 0, ending column is m minus 1. Right? So, we start from these
initial values, that initially starting row is 0, starting row is 0, ending row is n minus 1, start column is 0, ending column is m minus 1.
We created these four variables. Now, we do the boundary traversal on this layer.
Once it is done, now, starting row was at this point. I will just draw them here. This was our starting row,
## [77:30]
ending row, starting column, and ending column. First, we do a boundary traversal on this part.
Once it is done, once it is done, now, this row is completed, this row is completed, this column is completed,
this column is also completed. Okay? So, do what? Do start row plus plus.
So, your starting row now will be at this point. Ending row will be here.
## [78:00]
Starting column will be here, and ending column will be here.
So, now, if you see, we are focusing only upon this layer, this part. Starting row here, ending row here,
starting column here, ending column here. Okay? So, this will do the boundary traversal on this part,
and we are done, and we are done. Let's look at here also.
We say, starting row here initially, ending row here. Right? Starting column will be here.
Let's do some other color. And ending column here. Okay? First, we do boundary traversal on this layer.
## [78:30]
Once it is completed, we have to go to next layer, into this green part. Okay? So, this layer ke liye,
starting row must be here, ending row must be here, starting column must be here, ending column must be here.
So, can you guys understand the transition? What we will do? We will do, start row plus plus, end row minus minus,
start column plus plus, end column minus minus. So, now, starting row will be here, ending row will be here,
## [79:00]
starting column will be here, and ending column will be here. Amazing! Repeat the same steps here.
And once it gets completed, we have to move into the next layer, into this blue part.
For that, again, for the same step, start row plus plus, end row minus minus, start column plus plus,
end column minus minus. So, now we are focusing only upon this part. Okay? If we again do,
if we try to go into the next layer, what will happen? Start row plus plus will reach here,
end row will go above this. Hence, they cross each other. As we know, we have discussed in many
## [79:30]
problems now. If they cross, we stop the process. Same key now, the process has been done and now the
layer is empty. Now the layer is empty. Is this idea somewhat making sense to everyone? Right? What we are
trying to do? What we are trying to do? Yes. Right? Okay? So, once we have these variables, right?
Now for every layer, we will write a while loop. While this start row is less than equal to end row.
And this start column is less than equal to end column. Correct? Now for every layer, for every layer,
## [80:00]
do a boundary traversal. This is the code for boundary traversal. So, I will just copy this code
and plug it here. And plug it here. Okay? Now, here if you see, in the first loop,
we are saying here, i is equal to zero. But now, instead of putting i equal to zero,
what we should do? Yes, we should do i equal to this start row. Just make this i equal to this start row.
Okay? And replace the zero with this starting row.
## [80:30]
Okay? End column. So, first, end column kya tha? M minus 1 tha? Replace it with end column.
The current value of end column. Yaha bhi you change it to end column.
End row. So, first, ending row misha n minus 1 tha? Now, it can change. So, we will replace it
with end row. Similarly, earlier starting column was fixed. That was zero. Now, we will replace it with
## [81:00]
starting column. So, once the initial boundary has been printed, this is normal tha. Zero, zero,
n minus 1, m minus 1. Once that gets completed, here do the transition. You go into the next layer by doing
start row plus plus, end row minus minus. Then you do start column plus plus and do end column minus minus.
## [81:30]
That's it. That's how you move into the next layer.
Okay? So, for this problem, boundary traversal must be known before. Then only you can solve it.
If you know boundary traversal, you just need to apply that for every possible layer, starting from the
outermost layer. Then go in the inner layer and do the same process there. Then do the same process
there. Is this logic and code making sense to everyone? That how we are able to do the spiral
## [82:00]
traversal using the same logic of boundary traversal? Yes. Great. Now, there is one case that we have
to handle. So, I will code this on sublime first. And then we will see there is one case remaining.
We will discuss it once we turn the code here. So, we can get a 2D array of n cross m. So, let's take a 2D array of n cross m.
Okay? Now, we have to do the spiral traversal. So, create 4 variables
first of all. Start row, initially 0. End row, initially n minus 1. Start column, 0. End column,
## [82:30]
m minus 1. Now, traverse on every layer. So, while start row is less than equal to end row,
and start column, it is less than equal to end column. Now, apply the boundary traversal for this layer.
So, first cover the, I will just see the code from the nodes. And then we will just write it. First cover the starting row.
So, for j. Okay. This, do we have to change anything here? 0 and m.
## [83:00]
Will this always be 0 and m? Let's discuss about this. I missed this thing. Okay. So, let's say we are on the first layer, the outer most layer.
Now, we are on the starting row. What we plan to cover? Everything from starting column till the ending column.
Yes. So, we should not write 0 and m here, but they should be replaced with starting column and ending column less than equal to.
## [83:30]
So, the first loop will cover this part. The next loop will cover this part. It is the ending column from
starting row plus 1 to this ending row. So, this will be
starting row, starting row plus 1 till the ending row. Okay. Let's remove this. Okay. Till the ending row. Right.
## [84:00]
Then we have to cover this next part. It is on the ending row from ending column minus 1 to starting column.
Ending column minus 1 to starting column.
So, this loop will cover this part. And the last loop should cover this remaining part.
## [84:30]
Then in the starting column, we have to cover from ending row minus 1 to starting row plus 1.
Starting row plus 1.
To starting column.
Starting row plus 1. Starting row plus 1. I have just plugged in these values. Why they were important?
So, because the layer will be changing. Right. So, first we cover this part. First we cover starting row.
From starting column to the ending column. This part. Then we cover the ending column.
## [85:00]
From start row plus 1 to this ending row.
Then we cover this part. Okay. This is the ending row. From end column minus 1 to starting column.
So, we cover ending row. From ending column minus 1.
To starting column. So, this will cover this part. Then we cover this remaining part. It is the starting column.
From ending row minus 1. From ending row minus 1 to starting row plus 1.
## [85:30]
Okay. Okay. Now, how these values are beneficial? Because once we change the layer.
Once we change the layer. These values should also change. Now. These values should also change.
Again, the same steps here. Print starting row from starting column to ending column.
Right. Then print the ending column. From start row plus 1 to ending row. This part.
Then print the ending row. From ending column minus 1. To starting row. That means this part.
Then print the starting column. From ending row minus 1 to starting row plus 1. That means this part.
## [86:00]
Okay. Is this change clear to everyone? Right. What we have changed and why we have changed it?
Yes. Great. So, let's just make a change here. Starting row. From. I'll just call it SRER.
So, print starting row. From starting column to ending column. Then print. The ending column. From start row plus 1.
## [86:30]
To ending row. Then print the last row. That is ending row. From ending column minus 1. To starting column.
Then print the starting column. From end row minus 1.
So, 1, 2. Starting row plus 1. That's it. Sure. Let's now write the loops for this.
And then we'll be done. So, after this boundary traversal is done.
May the transition that is starting row plus plus. Ending row minus minus. Starting column plus plus.
Ending column minus minus. Okay. Let's write the loops for this. So, here. Column is changing. So, I'll write a loop with J.
## [87:00]
Starting to ending column. See out array off. So, row will be starting row only. So, SR. Column will be changing.
Just give us space. Perfect. Then here. Row is changing. Column is same. So, I'll write a loop with I. Because row is changing.
From starting row plus 1. Till this ending row.
And print array off. So, I is changing. Column is always same. That is ending column.
So, give it a space. Perfect. Then here. Column is changing. So, again. I'll write a loop with J.
## [87:30]
We'll start from ending column minus 1. We'll go to the starting column. J minus minus. See out.
Array off. Row is same. That is ending row. Column is changing. So, I'll write it like this.
Okay. Then last part is here. We're on the first column. So, row is changing. So, I'll write a loop with I.
Start from ending row minus 1. And go till. Starting row plus 1. Do I minus minus. See out.
Array off. I is changing. J is always same. That is starting column. Just put it here.
## [88:00]
Okay. That's it. That's how we can do this spiral traversal for a given 2D array. Okay. Let's
try for an sample input. Okay. So, where's the question? Question should be here. Okay. Let's try for this input.
Okay. So, let's see if it is working perfectly fine. So, first we print 1, 2, 3, 6, 9, 8, 7, 4. Perfect.
And a 5. Right. It covers this spiral part as we wanted. Let's try for the other example.
## [88:30]
Is it working fine for this example? Let's see. So, 1, 2, 3, 4. Say. Then, 8, 12, 11, 10, 9.
5. Say. Then, 6, 7, 6. Why do. Why we're getting 6 multiple times?
Why we got this 6 multiple times? What is the issue here?
Before telling you this, let's try for a bigger example. Let's say that we've just written in the iPad.
## [89:00]
That was, let's say, a 6 cross 6. Right. 6.
Is this working fine? Let's see. 1, 2, 6. Fine. Then, 12, 18, 36. This is also fine.
Then, 35, 31. Fine. Then, 25 to this, 7. Perfect. So, this covers the first layer.
Next, is this 8, 9, 10, 11. Then, we will have 17, 23, 29, 28, 27, 26, 20, 14.
## [89:30]
Here, last will be 15, 16. This is working perfectly fine. So, but it is failing for this case.
What is wrong here? What is wrong here? What is wrong here? Can you tell me? What's the problem with this code?
So, the actual reality is, okay. Let's try for a simple example. Let's say, if I give you just 1 DRM.
Let's say, it has only one row and five columns. 1, 2, 3, 4, 5.
## [90:00]
What should be the answer for this case?
If it is just, let's say, a 2 DRM with only one row. If you get the same output only, 1, 2, 3, 4, 5.
But, let's see what we get. We are getting some extra elements. Similarly, if there was only, let's say, one single column.
If we get the same output only, 1, 2, 3, 4, 5. But, let's see what we get.
We are getting some extra elements. Similarly, if there was only, let's say, one single column.
## [90:30]
5 rows are in one column. Like this. 1, 2, 3, 4, 5. This only. But, let's see what we get.
Again, there is something wrong here. There is something wrong here.
So, what is the problem here? What is the problem? As you remember, in the boundary traversal problem,
if we just had one single row or one single column, then it can print multiple elements.
So, let's try for this case. Initially, 0, starting row is 0.
## [91:00]
Ending row is also 0. Because, 1 row is here.
Okay. Starting column is at 0. Ending column is at 4. At this location. Okay. Fine. Then, we print the starting row.
All the elements in this row, from starting column to ending column. So, this will already cover the entire part.
So, this is already false. It is already false. It will not enter this loop. This loop is skipped. Now, what this loop will do?
## [91:30]
Now, what this loop will do? It will cover the ending row. It will cover the ending row, which was same as the starting row. It will not same thing, right?
It will print all elements from 4 to 1. Yes. Can you understand the issue here?
Yes or no? This loop will again print these elements, which were already printed. Because, now the given 2D array has become 1D. We have only one single row or one single column.
So, I think this loop should only run if start row is not equal to end row. Then only this loop should run.
## [92:00]
Similarly, in case of column, this loop should only run if starting column is not equal to ending column. Otherwise, the elements will get printed twice.
That's it. Now, this works perfectly fine.
## [92:30]
Okay. Is this condition clear to everyone? Why did we add this condition? Because if only one row or one column is remaining at the end, elements can be printed twice because of this next loop, because of this next loop.
Yes. Great. We can submit this code as well. Let's submit this code as well.
Okay. Spiral methods.
You might feel this is quite hard if you have not done boundary properly, but if you understand the logic for boundary traversal, this shouldn't be very hard. It should be easy.
## [93:00]
Okay. It is boundary traversal only, just we have plugged in these four values, these four variables.
That's it. It has worked as well. Okay. So, I would like to keep it here only. We have covered all the hard problems
from this assignment. Okay. If you guys have any doubt, you want me to solve any of the other problems.
Let me know. We can take doubts for next 10 minutes and then we'll wrap up.
Okay. Just give me a minute. I'll be back. Just give me a minute. You can put your doubts in the chat.
I'll be back in the back in the back.
## [93:30]
All right. So guys, let's start with first key. Does anyone want to discuss the problems from the big starting problems?
## [94:00]
Any problem you want to discuss from the starting ones?
No, sir. Easy. It is easy. Okay. So you can attempt them once. Attempt them once. And if you need any help, let me know on the discord channel. Okay.
I'll share my solutions or I'll tell you the approach for them. Okay. I think some people are saying from the last class. So let's open sorting searching. Okay. Okay.
## [94:30]
Okay. This class is over. I'm just taking your doubts for 15 minutes. Then we'll wrap up.
Also there will be guys, as I mentioned already, there will be a contest this weekend on Sunday. Okay.
Consisting of full flavors that we have covered till now. Okay. So if you see what all topics we have covered,
We have covered introduction to C++ like basic operators, uh, how do we do additions, subtraction and all that stuff.
The last digit thing. Okay. Loops, pattern printing, functions, arrays, 2D arrays, strings, sorting searching.
## [95:00]
So the syllabus will be the entire thing that we have done till now. So make sure to revise everything
and give the contest in a serious manner and try to identify gaps from that. Okay.
Contest date will be on Sunday. So I'll just show you. Sunday is what? Sunday is 1st March.
Contest will be from 5:00 PM to 7:00 PM. Okay. Most likely contest will be on code forces.
But in case if code forces is down, we will conduct the contest on HackerRank.
So you will be shared the link and the announcements. So very soon before the contest.
## [95:30]
Contest time change. Okay. So Samik, can you do, can you please do a poll on the discord channel
with the preferred timings that what you guys want? And we can decide based on that. Okay.
Is any problem from the previous assignment you want me to solve?
I think I've solved this last one already in the recording. Okay.
Traces when I would recommend that you solve them yourself to build more clarity.
This one, if you want, I can solve. It has the least amount of salts. So if we can solve, if you want.
## [96:00]
Thank you. Thank you, Robin. Uh, yes, yes, we'll be covering STL as well.
STL will also be covered. Do not worry about that. Okay. Talking about guys in the next class.
So I'll just open the slavers or these slavers would be here. Okay. So we've covered,
I think the first five things. Yes. So next thing we have to cover is memory management.
That is pointers, pass by reference, pass by value and all that, right? So this is,
this thing is quite language dependent. So let's say if you're coding in Java or if you're coding in Python,
## [96:30]
I would recommend that you learn them on your own key about the memory management that how,
if you pass and add it to a function, is that pass by reference or pass by value? It is. Learn about that.
So I will share what all things you need to learn for C++. I will share an offline video with you guys
within next one, two weeks for this six part. We will not have a live class for six. This will be
a recorded lecture. And in the next week, that is what date is that? It is fifth, fifth of March,
fifth of March. We officially start the DSA part. That is time and space complexity. Okay. So phase one
will end. We'll conclude on this Sunday with the contest. Next week will be the next phase,
## [97:00]
phase number two, in which actually DSA starts. That is from time and space complexity. Okay.
All right. Last two, three minutes. Okay. Go with me saying, sir,
I need more questions. So please ping me on discord. I'll share more questions with you.
sir. Can you please contact contest only to hacker rank? Sure, we can try hacker rank this time.
## [97:30]
But a small problem for that would be, if we conduct the contest on hacker rank,
here you have everything in the single group itself. So if you open your group here,
you can find everything here that you want to practice and revise. But other
context hacker rank, you need to keep them separately. Okay. So I would prefer connecting the
contest here first. If it is not possible because of any technical issue, we'll move it to hacker rank.
I'll share that update with you guys one day before the contest contest. Okay.
How to start CP? I wish now, if you want to start CP, I would say you can start taking part in
## [98:00]
contest, like addcoder beginner contest. And you can also participate in code forces div three or
div four rounds. Do not start with div two right now. I would say wait for a couple of weeks more,
then start with div two. And if you want, you can do lead code contest contest also.
You can ping me on group. I do not check the person messages very frequently. Just ping me on the group.
Sir, contest ki rating show nahi hoti hai after. Okay. Okay, Mr. Pushing.
Contest ki rating show nahi hoti hai, mas the contest ends. So, uh,
## [98:30]
so you're seeing contest rating show nahi hoti hai in the contest section. Why does that happen? So,
to ensure ki aakhi contest rating visible ho. You should participate in contest first.
It will not be shown. It is zero in the beginning. Okay. You must take part so that your contest rating
starts showing.
Sarthak is asking sir, can you share one DSA sheet? So, Sarthak, in the first session itself,
I have told this very common mistake that stop chasing sheets. Do not chase one single sheet.
There is no like, there is no one. It is not like that. Okay.
## [99:00]
What I can do as a beginner assignment and contest? No, just do that only. That should be enough.
Lead code is necessary. No, it is not necessary. Not at all.
Okay. So, I'm stopping the chat. Just last two, three minutes more. Then we'll wrap up.
So, now I shared some code ki, uh, we have a code here, get line. Okay. I think this question is,
I'm not going to know what you're trying to solve here. We're trying to erase a space from here.
## [99:30]
So, are you solving the, uh, trim spaces problem? So, in the trim spaces problem, you do not need to
alter the string. I'll just share my code. I think you're trying to solve trim spaces.
So, here, if you see, you have a string like this, you just have to ignore spaces.
So, you just iterate over the string. If you see something that is not a space, print it,
print A, print B, print C. If you see something is space, do not print it.
So, at the end, you will just get this output, which is required. Okay. So, I think I've solved this.
## [100:00]
Let me see. No, I have not. So, I'll quickly code this. Not very difficult to code.
Just create a string. Take input using get line by, because there can be spaces.
Okay. Now, iterate over the string. N is equal to S dot size.
And you see, you will only print those characters. If S of i is not a space, then just print S of i.
## [100:30]
That's it. And we are done.
And we get our desired output. We just ignored spaces by printing.
Okay. Not that difficult, okay? All right.
## [101:00]
8 to 10 is Web3 class on Sundays. Do not worry. We will not.
We will ensure here overlap. So, that won't happen. Do not worry.
I think I've taken all the questions. All right, guys. If you still feel your question was missed,
because there are a lot of questions, you can put them on Discord. I'll help you with that.
Okay. Make sure you complete all your backlogs, if you have any, and complete all the assignment
problems. Okay. And prepare for the contest. Well, if you need any help, let us know on the
Discord assignment. With that, we'll call off. However, everyone, see you next week. Bye. Good night.
## [101:30]
Bye.
Bye.
Bye.
## [102:00]
Bye.
## [102:30]
Bye.
## [103:00]
Bye.
## [103:30]
Bye.
## [104:00]
Bye.
## [104:30]
Bye.
