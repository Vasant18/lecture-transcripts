# DSA 5 | Strings and ArrayList | 27/05

## [00:00]
so last day did i give any homework
hey sam i'm good how are you hey i'm sure hi then
hi face hi everyone
moshkar someone wrote ktr nice how many of you guys watched the ipil final yesterday
## [00:30]
now i'm focusing on making conversation with java so i mean we are solving these
questions but topic wise if we start anyway so we'll again come back and do this rcb fan okay
better luck next time start up twitter account uh my twitter account is this right today
hey super hard luck for you yeah we'll wait for two more minutes and we will start
## [01:00]
no i'm not into gaming anymore
uh sam it's fine you can coordinate language
um yeah uh language i got a stick so this entire
um
## [01:30]
um
um
um
um
um
um
um
um
um
um
um
um
um
um
um
## [02:00]
um
it's going to be language agnostic you guys only keep on saying the you know we need the code and
stuff so that's why i'm making a bit conversant with java so that you don't uh feel alien to the code that i
would be writing but i would be also telling you that what would be the corresponding syntax in c plus
## [02:30]
plus so don't worry and anyway i'm going to mostly spend 80 percent of the time with algorithms
and explaining the algorithms so yeah because i think you will get the uh recordings yeah you
will get the previous recordings you can do this in any language yes it's fine
language is not important however what i strongly feel is uh like i have also taken interviews uh
for amazon as well previously so in my experience what i've seen is if you are using any of these
four languages c plus plus java python javascript uh it would be more convenient for the interviewer
## [03:00]
because most of the interviewer would know languages because they are very common in the
industry uh any language apart from this no one would stop you but there would be a certain
level of friction because understand this you are coding in rust and not stopping you to
code in rust or any other languages just seeing this uh as a ground reality so if you're
quoting and if you're quoting and question right in an interview and the interview is not
very familiar with syntax but the syntax of the language so then understand what might happen
interval would ask you a few questions then you have to explain those you know certain syntaxes
which would have been very simple if you were just doing c plus plus java python because interval
would have been already aware of it so the discussion would only be on algorithms so there would be
some time you know you would be spending some time in uh making or like under making an interview
## [03:30]
understand your code and syntax and stuff so there is a certain level of friction that's why i ask
you to not go beyond these four languages but it's fine if you are too uh inclined then it's fine
and c though i definitely don't recommend because you don't have this life reason c right you need the
data structure libraries otherwise it is very hard to code that out i don't think anyone gives
interview in many coding in the agency uh for online coding rounds uh you can use any language
because there is no interviewer there is just a compiler so
## [04:00]
when i have to like cover every topic mostly
logical building uh would be improved by practice practice and just try to follow my classes that how
am i approaching a particular problem uh that's very important like how am i coming up with that
particular solution is very important for you to understand uh that you would be able to figure out
uh to solve the problem syllabus i would give you in one class or the other uh first few classes are just
## [04:30]
getting a conversion with uh the language and some basic dsa problems and uh once we start topic wise
anyway i think we're already in arrays and today we're going to solve a couple of problems and strings
i'm also going to see rls today so like anyway we are already on the like we also solve two
pointers problems we're again going to solve two pointer problems today so it's not that we
haven't started dsa yet but once we get into a more structured way uh we will share the servers
cool um let's start the class now
## [05:00]
uh so see most of the startups uh use mon jango flash these things but if you're aiming to work for
fang or big tech companies uh java is definitely going to be very important because
i have worked for three big techs so far in my five years of experience uh amazon salesforce
currently google so java is the common factor over there even if you're going for service-based
companies java is going to be there so any big mnc java is going to be there although they
won't ask you specifically java in the interviews uh but there are some banking companies
like i gave interviews for goldman sachs they had specific java rounds and they are and you
generally need to know java if you have to grab goldman sachs jb morgan and a couple of these banking
sector companies so yeah java is extremely important if you're looking to target an mc but if you're
## [05:30]
going to go for startups remote jobs then mon is definitely the way to go oh yeah but yeah i mean
at the end of the day switching from one text after another is not a big deal i will talk about it
someday like in google uh i came from a java background and suddenly they gave me go so i had
very little time to ramp up so you know just learned it in one week or so and i didn't learn it like
doing a proper course or something understood the basic syntax and just uh had the logic so just
converted the code by using the syntax and taking help of you know online tutorials and stuff so yeah
that's the place you've got to be like you have to know one or two programming languages really well
and then shift from one programming language until another is not going to be a big deal so yeah and
## [06:00]
having said that if you're targeting for fang um like frameworks are not going to be that important
because these companies mostly have their own frameworks right so for example i uh i used to
like do springboard back during like it's been three four years right and after that i never got
a chance to work with analyst springboard or any open source stuff because most of these
companies have their in-house tech so yeah you have to learn that so so it's all about you know at the end of the day
will all come down to a logical building and uh fundamentals basic knowledge system design and all
these things just the fundamental syntax frameworks these things will come and go change especially
if you're working for big tech for startups yeah they do use a lot of open source stuff so it might
have there anyway let's start um uh so i have a couple of questions in my mind today i will also
## [06:30]
give you two or three questions for homework we'll see how it goes and we also want to learn a couple
of new things today as well so let's start so let's start with uh this question first
cool so this question says let's see uh where it was asked first uh oh it was asked a lot of companies
## [07:00]
okay uh it's an easy question not a very hard question so this question says that you know even
given an integer that it knows right and they're sorted in non-decreasing order so by this time
if you have followed my previous class this this term i already explained multiple times that this
means that the array is sorted in an ascending order and it might contain some duplicate elements
so that is why it is not turned as increasing it is turned as non-decreasing right so you have to
remove the duplicates in place so now you are sure that the array contains duplicates that's for sure
and you have to do in place means that you cannot take an extra space or an extra array to solve this
problem that's the meaning of in place right such that each unique element appears only once so
## [07:30]
basically what you have to do is you have to uh ensure that if there are unique elements in the
array you only need to take the uh unique elements you will see some examples right so the relative
ordering of the element should be kept the same what do you mean by relative order so for example
let's see this so this is like one one two right so what you do is you have to remove the you have
to only keep the unique elements so you have to keep only one only once and two only once right
let's see this right so zero zero one one two two like this right so you see that one is repeated
multiple times two is repeated multiple times and so on so all you got to do is you got to keep zero
one two three four all the elements only once right and you have to ensure that all the elements
are unique so basically it's like whatever elements are there you need to have one copy of these elements in your new
## [08:00]
array and the second thing is it's it's got to be in order the relative ordering has to be saved what
do you mean by relative ordering so if zero comes before one then in your in your new array the zero
has to come before one as well you cannot do like one zero two three four because zero was coming
before one here so zero also has to come before one again similarly for two was coming before three
and four so here also two will come before three and in other words you can consider it like this
that your array this array was sorted this array is also going to be sorted and you have to do it in
place that means that you are given this nums array right you cannot create a new array to do this
operation you have to do it is within this array itself so understand one thing that when you are
## [08:30]
removing few removing the duplicate elements what happens is you're removing the zero this two ones
this one two this one three right so you would be left with some extra space right so because you're
removing elements right so what how would you fill the other elements right so you don't need to fill
the other elements it's completely fine it this these things can be complete gibberish these things can
be blank it doesn't matter because if you see this they are saying that the way they would judge your
solution is they would first create the input array that is nums right and they would have an expected
notes right now what they would do is they would simply call this function that is remove duplicates
and your job is to remove return key now what does this key means k is basically the size of
## [09:00]
this valid array or k you can consider the number of unique elements that you got in this array
because this this size is equal to the number of unique elements in the array right so you would
return the number of unique elements in the array and what this what this test case will do is
you don't need to do anything they would really could run behalf of on behalf of you so they
would just traverse from zero to k that means they would traverse this array from here till here right
so make sure that you return this value of k to be proper because based on this value of k they're going to
traverse this and then they're going to match it with the actual answer and if it matches it's
correct answer if it is wrong then it's not a correct answer and on the other hand uh like
whatever lies after k right they're not going to be bothered by it so you can have anything in
## [09:30]
this area you cannot can have nothing in this area you don't need to worry about it right
so is the question clear let's take a quick poll
cool i guess the question is clear so i am going to follow a couple of rules in this class going
forward if it is greater than 85 i'm going to move forward and still if you have any questions please
feel free to write it down in chat right otherwise if i if i don't know the specific doubt that you
have it would be hard for me to cater to that right and anyway the recordings would be there you can
## [10:00]
uh come back to me okay so i guess that 85 percent of you have understood this question so please
please be careful with this value of k because it is important that you return this value of k to be a
proper value otherwise you understand that you're even if you have done the sorting or you have
arranged this array in a resultant array in a proper way still you would run into you run into a wrong
answer because obviously because you have written a wrong value of wrong value of k so they would
you know not be able to compare these uh two arrays properly and they would give you a wrong answer
cool uh so now how are you going to solve it so you have to do it in place right that's for sure so
you just cannot do much about it so one thing which you could have done is you could have taken
## [10:30]
a hash map or a set right to count the number of elements but hey i haven't taught you a hash map
yet or a hash set yet and also on the other hand you can this this question entails you to solve
this without using any extra space right and you know if i use a hash map and asset if you know if
you don't know that's fine but if you if you know you know you might be knowing that hash map or
headset is about taking an extra data structure that would eat up some extra space you cannot take
extra space so that is why even if you don't know hash maps that's completely fine because anyway we
are not going to use hash maps to solve this problem because it is not an optimal solution so how are
we going to solve it uh do you want to take one or two minutes to come up with an approach because
this is we have solved similar questions before right so now try to understand how we're going to
## [11:00]
approach this problem so it's like basically considered like this that this array is going to be sorted this is this
is one property this is already given this array is already sorted in a non-decreasing model basically
they're sorted right so that means the duplicate elements will always lie adjacent to each other
so let me just copy this and write it over here okay let me just put a comment so that i don't have
so this is the array right so what property you can see since it is sorted all the duplicate elements
are adjacent to each other right so let's say again there was four four and five five five you see
## [11:30]
that these fours are adjacent to this four these five are adjacent to this five so can you take some
advantage of this property to solve this question in let's say a linear time when that is one traversal
single traversal and without taking any extra space single traversal this complexity that is going to
come as o of n for a single traversal with a single traversal and o of one and what you have to do is
you have to one uh arrange this array with by removing the duplicates and maintaining the sorted fashion
## [12:00]
and the second thing is return the number of unique elements that is k okay so we know that this array
sorted so we know that the the duplicate elements would always lie adjacent to this to this uh i mean
they would always lie together right so they would always lie uh at this point so can you take
uh this property and we come up with some approach we just probably give one or two minutes just to see
how you guys are thinking in which direction you're thinking compare with to compare with the previous
## [12:30]
element yeah you're on the right track you want to uh which thing is not clear to you i don't get it
hash map is not the correct way to go because hash map is going to take an extra space
okay so what we can do is since it's an easy question i'm not going to take much of time to solve this
uh so see the idea is that you will have two pointers okay one pointer so pointer one what does
pointer one is do is this pointer is going to tell you that the current position of the resultant array
## [13:00]
now what does this resultant array mean this resultant array mean the a after removing the duplicate
elements that basically the answer right and the other pointer that is the pointer 2 would basically be
used to or use basically would be used for traversal so they would traverse the current
so one pointer would basically traverse the entire array because you need to traverse the array right
that one pointer is required anyway when we are using a fall loop we have one pointer right you can
consider for i goes to 0 i less than an i plus plus and when you use i to traverse an array that i is also
## [13:30]
kind of a pointer right and it's because it's pointing to our current index so one pointer would
anyway need to traverse the current array understood and the other pointer we would use to denote the
current position of the resultant array how is it so so let's say that we have we take this example
you can so let's say that our i is one pointer or let's say i is one pointer which would be used for
traversal and j is another pointer which we would be using for uh uh keeping a track of the current
like this pointer one right so let's say what we will do is we will have let's say another uh you
can do it in multiple ways but let me let me show you the way the easy way that i thought of to
## [14:00]
explain you so we will have another uh variable that will keep off track of the previous number that
we have just encountered right or the previous unique element that we encountered okay so now in
this case when we start from this starting of the array what is the previous element that we have
encountered we have we have not encountered any element right so we can fill the previous value
by let's say anything infinity or any random stuff so let's take a look at the constraints the constraint
states that the numbers would be in the range of minus 100 to only 100 right so within this only there
the numbers will be will have right so let's use a flag let's use a flag that will denote that we
## [14:30]
have not seen any number right but we use but if we use any number between this range we would be
confused right that hey is is that a number that we've already previously seen or is it a flag so
just to ensure that we are the our algorithm doesn't get confused or if we would choose the flag
as something that doesn't like this so we can do something like let's say minus 101 right this will
be basically a flag to denote that we haven't seen let's let's keep it here
minus 101 of that we know that we haven't seen any previous number yet okay so this this concept
## [15:00]
will be useful for a lot of things going forward right so that's why i thought of introducing it
it over to you so let's say now the previous is minus okay minus 101 right so now what would happen
is we would try to see okay is this current number that is what is the current number num psi is my
current number okay so what i would do is i would check okay what is my current number my current number
is zero right so is my zero so we will ask this question is num psi is equals to equals to previous
number right if it is equals to equals to previous number so in this case is it equals to no right so zero is not
equals to minus 101 so in this case what will happen is our j okay so let me so i was pointing to here
## [15:30]
right and this is j right so what will happen is uh we know that this number is not getting repeated
so we will just increase it by one and i would always increase well i is for traversal so i would
always increase by one but j would uh increase conditionally right you will see that right so now
we will see okay is num psi equals to plus if it is so then we will just simply increase j that's it
okay now uh let's see that okay else if it is not the case then what happens and also what we will
## [16:00]
do is our previous number uh would also be updated to i'm sorry okay so now what is the value of
previous value is zero right now we see that okay is num psi equals equals to plus that means here
so yeah it is equals to play so in this case we would do nothing i would always invariably increase so
that is different but here we would do just nothing and our i would now point to here right our previous value
also doesn't need to change because they were similar right so previous value is still zero zero
and our num psi now becomes one okay because our i increased now what we are doing is we are checking
is one equals to equal to zero no right so therefore what we need to do is we need to uh put one here
## [16:30]
right so what we'll do is we will first put nums j is equals to our current number that is one so now
our one will contain here so the previous zero got replaced right so num psi would be nums j would be
equals to num side we will increase j after this because this part is done right this part is done
so now our j would be increased by this and our previous previous value would be equals to one
because now we have seen one now i would invariably increase okay uh so since we are doing nothing in
the else so we remove the else part okay so now i so i is now one right uh previous is one and num
## [17:00]
size also equals to one so it will do nothing so i would increase to here i would increase to here
and here also it will see that it is equal sorry so here also it would see that i is equals to my previous
value so it is because they're equal so it would simply uh move forward here i is not equals to the
previous value so we will do this process again where this will have two right our j would increase
by one right and i anyway would increase right so now our i would be increased to two right so now i
## [17:30]
would see okay is it equals to previous yes so do nothing and move to three three is now not equal
to two because previous value is two so three would come here j would be increased by one right now i would
again increase the one so now previous value is equal to three right so j as a previous value is
equal to three so therefore uh it would do nothing and i would increase now previous value is equals to
uh sorry now ram sai is equal to four right so now they are different so again this process will happen
and therefore this would be introduced this will be replaced by four j would move forward right j would
move forward by one i would anyway increase right so now previous is also equals to four so what happens is
## [18:00]
this this part i this this part this part this part are all going to be same so no operation would happen
and i would move to five so for five again it would find that hey five is not equal to four so do this
operation so this would be replaced by five j would move by one index right and a pre would be updated
to five okay now i moves forward it says that okay my pre value is equals to my num's i value so nothing
happens and i is and i is done so the traversal of this entire array is done and at the end if you see
you will return j so if you return j and it what it was doing is it was doing less than j so it was
doing from zero till here so if you now see this array closely you see that this array is sorted all the
## [18:30]
duplicate duplicate elements are removed and you don't care about how the elements are ordered here
so you don't care about this all you care is about this array till j so you see till j from zero to j
minus one your array is sorted right and so your array is sorted right and there are only unique elements
here right so that is it so all we did was we maintained we maintained a previous number so to track
that what is the last previous unique element that we have processed and we try to match it with the
current number so if there was a mismatch we understood that here there is a new number so we need to update
that right and if you are updating that since j was pointing to the last unique element that we have
## [19:00]
considered so we would simply add that number there increase j so that it moves the next position so
the next time we can add a new number and we update our previous and i is simply used for traversing
this area that's it so is this is it clear let's take a good poll
80 is clear okay let's just 85 it didn't touch 85 but let's take a look at the question how is
initially previous ability can you explain this okay that's cool cool so see previously when we're
## [19:30]
starting at the start right when we are starting from here let's say our i is pointing to zero and
our j is also pointing to the first element we haven't seen any previous right so our previous
how so how what what is the initial value that we need to give it to previous right so the initial
value we are giving is minus 101 it can be minus 102 it can be anything it can be integer dot
min value which i told you right so this this these numbers are i'm picking these numbers outside this
range i'm picking the numbers outside this range of num psi or the possible values of num psi so that
i understand this acts the flag that hey these this value of previous currently is outside the range of
## [20:00]
this array right now what does this mean if the value of the previous is outside the range of this
array right that means that this previous hack does not contain any value from this array which in turn
means that we have not processed any element of this array yet our ind is still pointing at zero so that
means in turn that so so that is what right so that so previous so basically that is what that this
means that we have not processed this element at all and just to process the first element just to
process the first thing for example zero right so for for this how would you process so this is num psi
## [20:30]
right so uh num psi zero but what is the previous value so your previous value has to be something
that lies outside the range so that you don't get confused so that is why you're picking some value that
lies outside this range it's very simple and if you are getting confused with this approach one thing you can do is
you can take you can start from this you can start i and j from one that also works
that also works so you can do something like this you make previous instead of making this integer
domain value you make it to nums of zero and you make your i and j point to one that you can also do
is that clear i will write down the code so things will get more clear
## [21:00]
yeah i mean anyway i'm going to write the code so then we will have a small let's write the code
first and that will give us a small recap okay so let's uh what we do is we have two pointers
right so one pointer will keep a track so let's name the point is properly one one pointer will
be a traversal point again and the other pointer would be a uh would be the value of k let's see
okay so basically k is going to point the number of unique elements so k is going to point at the
current position where uh which which contains which better but the new number uh will get into right
## [21:30]
now what we'll do is we will traverse traversal pointer less than nums dot length and traversal
pointer plus plus right this is the traversal pointer now what we're going to do is we're also going to
take a previous element so let's take this previous element as anything that doesn't lies within the
range of this area let's say integer dot okay now what we're going to do is we are going to say okay
is my current element is my current element let's let's let's let's do it let's write everything so
that it becomes more clear to you i know i can write it in a very short way but let's not complicated
## [22:00]
so let's pick up the current element and now let's check is my current element
is my previous previous element that we just seen the previous element that we have seen so far
is it not equal to the current element that means what that means that there is a new element because
if it was equal to the newer the current element let's say for example this was the previous side
and now the current element are these so that means that we don't need to consider these elements
because these are duplicate elements so therefore so therefore we need to have a uh we don't need to
do anything but if it is not equal so let's say the previous element was three so and we are
current element is at four so that means there is a new element and it is not a duplicate and we need to
## [22:30]
insert it into our resulting array right so what we do is we would insert it into a resulting array
what we would do is nums of k is equals to our current element we would do a k plus plus because
we need to increase the pointer as well and what we're going to do is we are going to uh uh
update our previous element as well and previous element is equal to the current element
right that should be it yeah and i is then you're going to always plus plus so this should be good
and at the end we return the value of k let's run the code it is accepted let's submit it yeah it is
## [23:00]
accepted so this is okay another thing which you can do is if this concept is a bit overwhelming to
you right now what you can do is you can simply use nums of zero right k as one right because you've
already picked one element you have picked the first element make this traversal pointer as one right
you're starting from the first right k is one and this will work this will also right so this but
yeah this this looks a bit bad because it is like you are making an exception for the first element and
then you're traversing from the first element to the last element so instead of doing this that is why
## [23:30]
i always prefer to not make an exception and just start uh you know uh like your algorithm should be
homogeneous for every element right so here you are making an exception for the first element and then
you're starting for it so that's why i always prefer to do it in this way but it is up to you
again let's understand is there no try to understand that why are you picking the two
pointers right i mean try to understand the significance of the use case of these two
pointers in if you understand that then things will become more clear to you and then only
you will be able to apply these uh type of approaches to other problems right so you understand this
what are these two points first of all ask yourself what are the two pointers
over here one pointer is a traversal pointer what is this use case to traverse the array what is the
## [24:00]
other pointer the other pointer is this key what does this k denote this k denote that in which
which element or the which index or current element the new element that is coming is going to go
very simple and what does this pretty note this brief denotes that uh what was the last element
what was the last unique element that i've seen why do we need this this would ensure that we don't
end up inserting duplicate elements into the new array right you can also remove this previous well i
mean this code can be done in like just a couple of one line inside this whole loop but yeah i don't
want to show you all those things because i just want to help you build a logic once you build a
logic anyway would come up with those shortcuts and stuff let's see
## [24:30]
yeah case for finding elements
yeah yeah number we can do that it's fine but that's what i just said right key you can code wise
you can further optimize it let's say for example you don't even don't even need to take this variable
let's say current element if i would have done it i wouldn't have defined it but the reason i did it
because i want you to like i want you to understand the algorithm so if i write some fancy code over here
you would get confused like people when you are starting off they would get a bit confused right
so even if you don't need to have these previous and all those things right you can do it without
## [25:00]
these things but let's do it in this way so that you understand the algorithm you can always optimize
the code you can always optimize the code you can always take less variables you can always do a lot
of fancy stuff to you know make your code more uh like you can to bring the number of lines that
your code would have or the number of variables that your code would have but the algorithm
should be understanding the algorithm should be important
any doubts
## [25:30]
so integer is the so integer and min value is the minimum value that uh that can be stored in integer so in c plus
plus the corresponding thing is int main
## [26:00]
yes
okay four because this is this is a concept of c plus plus as well right it's not a concept of java
because since we have already defined this outside so we don't need to define anything here
so this this work so we have three parts of four right one is the condition one is the initial
this is the initialization part which we've already done outside this is the condition part and this
is the uh iteration part so let's say you do the iteration here you can keep it as blank here so
this this or this code also works
## [26:30]
strictly non-decreasing is strictly increasing actually let's let's take a quick poll and we
move forward to the next question let's take a quick poll
anyway uh you can again resolve this question you can come up with a better approach
uh because yeah i will also give you another question as homework so this would be a very very
similar question if you understood this question you would be able to solve this question
i have pasted the link uh so try this question this is a homework okay
## [27:00]
this would be a similar question as well
cool so let's move forward to the next question
this is actually a very interesting question
uh this is this question is lead code 5 longest palindromic substring it's a very very famous
asked in a lot of companies you see so it's a very famous question
so this question says that you're given a string by the way i think this is the first string okay we
## [27:30]
have solved a couple of string problems but yeah this is the first string problem we are solving good
string problem that we're solving so the question is very simple given a string s return the longest
palindromic substring in s okay so let's say we are given a string right so what so okay there are two
things one do you guys understand what a substring is i think i already told about a tool this in my
first class uh the difference between a substring and a subsequence subsequence so basically substring is
let's say b a b a d right so a suffering can be a b a substring can be the entire string itself
a substring can be a blank string as well no a blank string is not a substring sorry a blank substring
## [28:00]
can be a sub sequence okay so let's not worry about subsequence but let's understand substring
the substring is basically any or any string any part of the original string where the original
order is maintained so for example let's say d a is not a substring of this string right because the
order of d and a the relative ordering of d and a is not same as here because if you see a comes over
before d so here d cannot come before i mean i mean it's not a substring right so substring is a part of
the original string where the relative ordering is maintained right and also they have to be adjacent
so you cannot make b d because b d doesn't come here right b and d are not adjacent to each other
so right so b d is a subsequence so understand this there are two things one is subsequence and one is a
## [28:30]
substring both are entirely different things like we haven't seen subsequence problem yet so you'll see
that later on when you'll be solving recursion and dynamic programming problems because when we come
across subsequence most of the time it's going to be a dp problem but when we come across a substring
problem that essentially doesn't need to be a dp problem it can be solved by a multiple number of
things right so uh yeah that's about it so the substring is basically a string a part of the original
string uh which can be the original string itself right but also part of the string where the relative
ordering of the string is maintained as well as uh yeah so the relative ordering of the string has to be maintained
## [29:00]
and uh they have to be adjacent to each other all the strings have to be adjacent to each other
and you know what a palindrome is right so let's say for b a b a d this b a b which is a substring
that is formed from here right so this is the longest palindromic substring that is forming
right uh can you like find other any other substring from here no right so if you consider b b a d what
are the what are the possible substrings that can be formed um it can be b it can be a it can be b a b a b
then another substring can be b a then a b then b a b uh a d right i'm like listing on all the possible
## [29:30]
substrings then we can have three letters substring that is b a b a b a and b a d right now let's take
a look at the four letters of string b a b a and a b a b right and the five letters of string that is
the original string itself so out of this which one are palindroms these all are palindroms so they are
one letter palindroms right these are not palindroms these are not palindroms this is the palindrom so
this is the three letter palindrom these are all one letter palindrom so anyway three is greater than
one so this is now a potential answer this is also three this is also potential answer right and uh
b a d these are not palindroms so you can either have b a b or a b because they are the longest
palindromic substring so i have to find the longest substring or the substring of the larger length
## [30:00]
which is a palindrom similarly for cvbd for cvbd let's take a look at all the substring that can be
formed one letter substring cvbd then two letter substring cvb bd then three letter substring cvb
bdd and nothing else right and four letter substring that is the entire string itself
so now the always one letter substrings are always a palindrom in itself so the answer is one
here do we have any substring palindrom yeah this is the palindrom here do be any palindrom no right
here also we don't have a number so the answer would be b because two is greater than these one so
answer is b b is the question clear or you're fine
## [30:30]
let's take a quick poll
yeah substring subarray they all are the same is the question clear
first uh make sure to understand what a substring is because substring is going to be very common across
like every question we come across is going to be a substring or a subsequence later on so you have to
understand first what a substring is that's very very important that's like a fundamental you cannot
## [31:00]
confuse a substring or a sub sequence subsequence i have already mentioned before when we are doing
the recursion class but we are again going to come to it so don't worry about sub sequence for now
make sure you understand substrings it would be better if you had if you had more test cases
one way of generating more test cases is this is actually a hack s.equals just to show you more test
cases just think about how you can solve this problem later on just meanwhile allow me to find some test
## [31:30]
test cases uh these are not good test cases to explain here ac me guy building let me see there
## [32:00]
i need better test cases ccc huh ccc is basically okay so ccc in case of ccc what are the substrings
that means possible one is c one like one in substring right uh then we can have cc and we can have ccc these
are the possible substrings unique substrings that are possible so out of this this one is the largest so
you'll just sit down ccc again but anyway i didn't get proper better test cases so i hope the question
## [32:30]
is clear 94 have understood this question brute force okay brute force is what get all the substrings
right get all the substrings generate all the substrings and check whether it's a palindrome or not
so we will have a palindrome function right which will check okay so we'll have write a palindrome
function first right so public's boolean is palindrome right and we'll have a string right so there
it will just check you know how to check a palindrome right so palindrome is basically going to be
i am not explaining this i'm just writing the code so that you're able to follow with me so in palindrome
## [33:00]
what you do is let's say your palindrome string let's say for an m madam right m-a-d-a-m okay this
is also a two-pointer if you see in that sense i there is a pointer that will point to a start and there's
a pointer that would point to an end of the string right because you're okay let me just piece it out
so that you understand it properly okay so what is a palindrome palindrome means that if you start
reading it from the front when if you start reading it from left to right the string that you get is going to be the
same as the string that you get if you start reading it from right to left basically backwards so that is
what we're going to do is we're going to have an i and a j and we're going to check that whether they're
## [33:30]
equal the characters are equal if the characters are equal we would increase i by one and we would
decrease j by one and we would go continue till we till this i and j crisscross and when this i and j
crisscross that means that we have traversed entry right now let's say there comes a condition let's say
this was x and this was a in that case here when i and j were here uh there would be a mismatch of
characters so we'll simply break out and we'll say hey this this string is not a calendar because there is a mismatch because if there's a mismatch here we know that if we
if you start reading it from left to right and right to left the strings won't match okay because the
simple reason is if you start reading it like this mxdm and if you start reading it from the back
## [34:00]
back it will be madxm so you see there's a mismatch and that's what exactly we're checking
so consider it like this let's say there's a string madm let's say mxdm so this is from left to
right and this is from now read it from the back right so this is madxm so what we're doing is we
are simply traversing the string and we're checking the individual characters at their individual
positions so that's what we're doing so i is basically the traversal of this and j is basically the backward traversal of the same string
yeah so so that's what so we're going to write the code quickly so so i is pointing to zero and j is
pointing to the last string so while i is less than equals to j right if in java how do we find a
## [34:30]
particular character we use this function s dot character i get familiarized with this in c plus
plus it's very simple this is si right so that's the corresponding sentence there's that character is
equals because there's the character j if they're equal then it's well and good if they're not equal
simply return false because there's a mismatch so this string is not a palindrome right
so if it is if it is not equal if they're not equal return false else nothing to do simply increase i by one and
increase j by one minus one right and yeah at the end if this loop if we are traversing this entire
loop successfully without coming to this condition without coming to this condition we return true
## [35:00]
that means we didn't find any character where there was a mismatch so we return false uh so we return
true so i hope this this this part is clear this part is clear this is palindrome code is clear let's
see a quick one how to check to how to check a palindrome how to check whether a number is palindrome
or not cool i think this this should be clear right i mean otherwise this would have scared me off a bit
okay so now when this is clear what we try to do is we try to generate all the substrings
generate all the substrings right so we generate all the substrings one by one and what we'll do is
## [35:30]
for each substring for each substring check whether it's a palindrome if it's a palindrome if it's if
it's a palindrome update your answer right so what i will do is
you are going to generate all the substrings right
so you'll have again i'm writing the code to generate all the substrings so let's take int len is
equal to s dot length that is the length of the string so i is less than len and i is plus plus
## [36:00]
now for int uh j equals to i j less than len and j plus plus okay and
what we're going to do is we are going to get the substring that would be equals to in java we have
a function s dot substring which i talked in the very first class that means so this basically
would give you the substring between i to j this j plus one is not inclusive that i told in the very
first class itself so for example let's say a b c d right and your i is equals to one and your j is
## [36:30]
equals to three or let's say j is equals to zero one two three so j i points to this and your j points
to d right so now if you do s dot substring s dot substring i comma j this would return you this would
return you b c because it starts from b right it and it doesn't continue and it doesn't consider j right
so this this basically is all about i equals to uh so the loop runs like this the loop runs like
p equals to i and p less than j so let's consider this dot substring as start and end okay that would
## [37:00]
be better so that so inside the substring code this i runs like this i equals to start and
i is less than and i plus plus that's what generally happens right so the substring function basically if
you have ensured that the start is all start character is considered but the end character is
not considered so if you do this this would be between start two and minus one that is why i have
given j plus one so that it considers j right this is this i already discussed in the previous class so this
will get the substring so ideally what i can do is uh i can have instead of doing this using this
substring function let's do it in a better way since we're already using to loop so let's take a string
## [37:30]
right let's take a substring and substr is equal to s dot caret okay so this is the current character right
and what is going to do is it is going to be able to start from i plus one okay and um okay
okay let's not do like this let's start from i only and let's make things substr is equal to a blank
## [38:00]
string here okay so it's a blank string right and what we will do is we have to add this character and we add a
character to a string like this okay like this okay so this means that this is a character and by adding
a blank string we are converting this into a string right and now the substring will basically append so
this was a blank string and this will append uh the current character to the substring right so now we'll
check that if is palindrome if this was a palindrome
then we need to have an answer as well right so we need to also have the longest palindrome str and
## [38:30]
let's initialize it to blank so we'll see okay if it's a palindrome and if it's a palindrome and
the law and and this substring dot length this substring dot length is greater than whatever
longest palindromic string we have found so far then update my longest palindromic string as my
current substr and at the end we are going to return on longest palindromic string okay so again let's
## [39:00]
go through it we have we are basically generating all the substrings we're using two fall loops right
and what we are doing is we are generating each substring like this okay and we are checking whether
those substring is a palindrome if the substring is a palindrome we are checking that hey is the current
substring which is a palindrome is it greater than the longest palindromic substring that we have seen so far
if yes update my longest palindromic substring at the end return it let's run the code okay that gives
a wrong answer okay we'll debug this just a second where is this a button okay
## [39:30]
okay this is a weird let me just refresh it
where did my okay okay so it gave me wrong answer let me see what did it go wrong
why is this weird why can't i see my code anyway uh output is bbb okay then it is definitely
generating a wrong substring right so we have to check our code
okay so it's like this okay so there is some issue with our substring generation let's see where it is so
## [40:00]
so substring is this and let's say we are adding substring to it right so this palindrome is a
substring and a substring dot length is greater than numbers palindrome and then we are updating that's
fine then why it is failing let's just let's talk about this code b a b a d right so if it is b a b a d
let's try to print all the substrings that we are generating right for b a b a d so that is a better way
to debug so system dot output pretend and let me print some strings that get anything right and let's
## [40:30]
say that also we print something like this just to mark the end of this first follow the nested
follow let's run this and see so it is b okay there's some issue with the substring generation that's
for sure so oh got it so this should be j wait makes sense so we run this this pass this pass right
okay uh if i run this this uh before running the final submit button let's see uh that whether you
understood the uh let's try to understand whether let's try to understand whether you have understood
## [41:00]
this bootforce solution uh what i did uh how did we generate the substrings the palindrome code
any doubts so far any doubt with the syntax so c plus plus it's the same thing c plus plus instead
of s dot cadet i this would be s dot sj that's it like this
72 percent of understood 20 percent not understood why this is our slightly lower than our 85 percent mark
## [41:30]
yeah i can use string builder but i haven't used string builder in this class right so students would
get confused okay sure see what we are trying to do is we are trying to generate all the substrings
right and when we generate all the substrings what we are doing is we are checking that for each substring
whether it's a palindrome or not because like we have to understand right whether it's a palindrome
or not so that is why these two fall loops inside these two follows what we are doing is we're
generating all the substrings right and once you get the all the one and we and then we're traversing
each of the substring right and we're checking it's a palindrome or not if it's a palindrome
that means that it's a potential answer right but hey we have to find the longest palindrome substring
so that's why you're checking that this current substring length is it greater than the longest
## [42:00]
palindrome substring that we've already got so far if it is greater then we are updating our longest palindrome substring
and it is just finding the maximum of a number you can consider it like this so initially it is zero
right so it's there to be zero so the first valid palindrome substring will be getting the longest
palindrome substring will be upgraded to that right and in this way it would continue very simple to
find the maximum of a number or a maximum length of a string something like that now you might have
a question that how are we generating these substrings so basically we are running two loops so if you
want to understand this let's say your eye is pointing at b right so here you are saying that hey if i have
if i have a substring which starts at position high how many substrings that i can generate it right so let's say your i is zero
## [42:30]
that means you're saying from position zero so zero one so let me just write it like this
zero one two three and four right so now that we are saying that hey if you're starting from
position zero okay what are the number of substrings that i can generate with b as my first character in
the substring so it can be b it can be ba it can be ba it can be ba it can be bad these are the sum of
substrings that i can generate with my b or my s dot caret zero as my first character and that's exactly
what we're doing so we are starting from zero we are initially initializing the substring to be a blank
## [43:00]
substring right and then you are running another loop that will run from here to the end of the
area right so that generates us all the substrings which starts at which starts with the character
that is at i's index right next we increase i equals to one and now we are saying hey give me the substrings
that can be generated with a as the first character or the position that can be generated with the
character that lies at the first index right as a starting character so it can be a it can be a b it
can be a b it can be a b ad and this again this j loop is helping us to do that right now i is
initialized to two and then we are saying what is the what are the all the substrings that can be generated with
this b as the first character and they can be b they can be ba and they can be ad right next all i
## [43:30]
increases to three and we are saying what are the number of substrings or what are the substrings
that can be generated with this a being the first character and they can be a itself and ad
right once this is done we go to four and now we are saying what are the number of substrings
that we can generate by having this d as a substring and we are only getting d and that's it
these are the only substrings possible right so we are saying we are going to each
character and we are saying hey with you as my first character what are the number of substrings
that i can generate with you as my first character what are the number of substrings that i can generate
so therefore in this way we are using two phonetic fall loops to generate all the substrings in a
string right and for each of the substrings that has been generated we are asking the question is it
a palindrome if yes then we are thinking okay this is a substring is a palindrome but is it greater
## [44:00]
than the longest palindomic substring that you have already seen so far if yes we are simply updating
dance and at the end we are turning so the question boils down to finding the now each finding all
generating all the substring checking whether the substring is a palindrome or not if it's a palindrome
then checking whether it is already greater than the answer or the string that we've already found
now let's turn a poll again and let's see how many okay let's say let's see if you don't add
this there's a question right so let's see if you don't add this what happens this is also fine this
also works okay this this will be good oh sorry i i had the time limit accident this is supposed to
## [44:30]
happen but yeah i was not supposed to submit this but yeah you can also write like this
86 percent so it's an increase cool so we pass the threshold
so clear right i mean the brute force is clear right
sort of wait i mean this is a brute force solution we haven't uh
done this we're not done this in this question but the good thing is that we are like one thing
which we learned is uh two we learned two things one is how to write a code for checking whether
a number is a string or not which i'm very sure most of you knew and the other part was the code to
## [45:00]
generate all the substrings in a string right so these are very basic now what is the time complexity of
this the time complexity of this is one loop two loop one square already and inside this loop we are
having this this palindrome function which traverses the entire string so which is also a linear in
itself so it is o of n for the i loop one end for the i loop one end for the j loop and the other
end for this paradigm function because this paradigm function is a time complexity o of n right i mean
the length of n is the length of the string so the time complexity comes out to be o of n cube
## [45:30]
which is like very bad space complexity wise though pk space complexity wise we are having some extra
strings are variable but space complexity is fine like it's finding it's other space which is
linear but time complexity is o of n cube which is very bad so can we bring it down can we bring it
down to something better so i say something better it can be of o of n square login or o of n square
login because there is no sorting involved at least here so can we bring it something to o n square at
least for now if not better so that is something you have to see
think about it just take two minutes of your time just come back shortly
## [46:00]
you
## [46:30]
this is not a wrong code but this is a brute force code
yeah i mean this is not a wrong code but this is a brute force code
so how can we optimize it the solution is amazing so the solution is amazing okay just so one thing is
## [47:00]
substring to generate a substring we would require o of n square right because we have to generate all the
possible substrings so that is fine okay the problem that we're happening is like if you if you have to
reduce the complexity from o n cube to one square to get started off it we somehow have to remove this is
## [47:30]
palindrome check for every substring that we generate and instead make some optimization on it
right because this palindrome check is itself o of n right and this palindrome check if you're doing
it within these two rested for loops that is actually reducing the time complexity so if you're removing
this like this palindrome check for every substring that we're generating right and kind of build our
answer or build a solution uh for the palindrome check when we are building these two substring itself
then our time complexity might come down so how is it so let's let's see this before that before that
let's try to understand the two important properties of palindrome so a palindrome can be let me again
## [48:00]
an even length palindrome and an online palindrome right so it can be neither an even length palindrome
or an odd length palindrome so now let's take a quick look at an even length palindrome an even
length palindrome can be a x x a okay so an even length palindrome and also take a look at the
odd length palindrome an odd length palindrome is m a d a m right so in an even length palindrome what
happens is if you look at the middle if you look at the middle right so if you divide this number if you
## [48:30]
divide the string into middle right these two elements are equal right these two elements are
equal and then these two elements are equal similarly for an odd length there is only one element that is
in the middle right because very simple it is self-explanatory actually so it's an odd length
right so this is of length five so five by two is two right uh with an integer precision division so you
would get this d this is this is zero one two right but if you do this but if it even for an even length
uh string right you cannot find a middle element like that right i mean the even length element uh
can be any of these two right so therefore in even length palindrome there will be two middle elements
## [49:00]
just try to just to understand try to understand this for an even length palindrome there would be
two middle elements right and for an odd length palindrome there would be only one middle end
right so for an odd length palindrome this element though tickets it's anyway uh equal to it but then
the elements on the left and the element on the right should be equal and then again the element on
the left and the element on the right should be equal and so on we would expand right so what we were
doing initially was we were having an eye pointer at the complete start and we were having a j pointer
at the end right and what we were doing is we were we were so i was at the start and j was at the end
## [49:30]
and we were slowly moving i and j towards each other to check whether they're equal or not right
and they should be equal till they reach the middle element so see i and j they're equal okay now
increase i by one and j by one so a i and j are equal so increase i and j and j by one and then meet at
the meet at the same middle element that is z so odd length palindrome is pretty straightforward
right you are like you start at the start and you start at the end right i and j pointers and
eventually converge at the middle element right so instead of having a check like this
can we start from the middle element itself can we start from the middle element itself
let's say keeping both our pointers here and then moving i to the left and moving j to the left
## [50:00]
right so for example uh if you are keeping i and j at the same position they're anyway going to be
equal right so let's say we keep i as middle element minus one and j as middle element plus one right
and now instead of doing like this instead of converging even if you do diverging like we diverge
right so we take the middle element and we keep i at the at the at the left of the middle element
the right and j at the right of the middle element right and if you keep diverging to the to its
opposite poles and we keep checking the equality it is it is also the same right it is also the same
similarly for an even length palindrome if you have i and j point to this right and we keep diverging
## [50:30]
they're also going to be the same right it might sound a bit confusing but this would get clear right
so what i'm trying to get is we have to divide this problem into two parts one is we have to consider
even length palindrome or the even length substrings and also what we'll do is we have to check for
the odd length palindrome so the odd length substrings so let's take this thing i mean if i don't take an
example it will be very hard to make you understand so first i would be checking for the odd length
because odd length is a bit easy to understand okay so now what i would tell is okay i have this substring
okay so now i would tell you okay give me or give me the odd length substring right give me the odd
## [51:00]
length substring where or the odd length palindrome substring
where this b is going to be my middle element right so i know i'm solving a problem to find
the odd length palindrome substring and an odd length palindrome substring i just saw that i can
have only one middle element remember this case madam the this there is only one middle element and the
all the elements to its left and all the elements to the right they're exactly the same so if you see
a and a are same m and m and same right you're clear so what i'm going to now say is okay i'm going
## [51:30]
to start with b i'm going to start with the first element i'm going to consider this b as the middle
element right and i am going to have my i point to this mid minus one so let's say my mid is mid
basically points to b right and i am going to have my i mid minus one my j as mid plus one and what
i'm going to do is i'm going to continue uh nums i while nums i is equals equals to nums j
i would do an i plus plus i would do a j minus minus and also till this time this condition holds
## [52:00]
this means this is a palindrome right so i would keep on updating my answer
i would keep on updating my answer okay let's let's try to write on this okay so for example
let's say this is a b a b a t this is the string right so what i say is okay let's take b as the
middle element okay so b is my middle element so let's say b a b a t okay this is the string now let's
say our mid m is pointing to this b okay so i is going to point here and j is going to point here
## [52:30]
right and we know that b is already a panoram like b is a one of length one right so what is the string
that we have generated so far our string is let's say b so far with b as the middle element right now i'm
going to say okay so this is already one line palette i've already got right and so now my i is mid minus
one and j is mid plus one okay now is this a valid string first of all no right because i is outside
this i is index is minus one which is not valid right because i is outside the loop so therefore
## [53:00]
we cannot continue this we cannot continue this right so therefore the longest palindromic string
or the answer so far is b which is of length one okay now let's say okay let's move our mid element
y1 okay and let's say okay now a is going to be the mid element
## [53:30]
Thank you.
## [54:00]
And my task is going to now going to find that keeping this a, keeping this a as my mid element, what is the, what is the palindromic substring that I can form?
## [54:30]
Keep, or what is the odd length, odd length palindromic substring that I can form by keeping this a as my mid element.
Let's see.
Okay.
So this is a, right?
So I is going to be, so I is going to be mid minus one.
That is I is going to be zero and J is going to be, so basically let's not write like this and let's write like this.
Okay.
So I, and this is going to be my J.
Okay.
So add the equal, yeah, they are equal.
That means my answer, my answer, now my current string is BAB because there are palindrom, right?
And then I would be decreased.
## [55:00]
So I, so what is, what is going to be my goal?
I am going to find the longest palindrom.
So I would try to increase my answer as much as possible.
So whenever I find, okay, they are equal.
So try to expand it more.
So that day, so there is a better chance of finding a longer string, which is a palindrom.
But here again, when I decrease I by one and increase J by one, I is out of bounds.
So I know that the longest palindromic string that I have found so far with A as my mid element is BAB.
So my, I update my answer as BAB because it is long, it is greater than B.
Okay.
Now let's come to this B and say, okay, this is now going to be my mid element.
This is now going to be a mid element.
So what is the longest odd length palindromic substring I can form with this B as my mid element?
## [55:30]
So my I would be here and my J would be here, right?
And they are equal.
They are equal, right?
So now I'm going to increase my I.
I'm going to decrease my I.
I'm going to increase my J so that I can get a better palindromic substring, but they're not equal.
So that means they are not palindrom.
So I would update my answer to this.
So it's ABA, but no need to update because the answer, the length is same, right?
So you can either update or not update.
It's fine.
So we are not going to update, right?
So we saw that keeping this B as the mid element, I can find ABA as my longest palindromic odd
length palindromic substring.
But my answer is ancient because I've already found a palindrom of the same length.
## [56:00]
Now let's take, let's make this A as the mid element.
Using this mid element, let's try to find the longest palindromic odd length substring,
right?
So this is B and D are not equal.
So my only answer is A, right?
Because B and D are not equal, right?
So my answer is going to be A only.
The palindrom is only going to be A.
See, I mean, palindrom would be of length 1 itself, right?
I mean, they are anywhere going to be equal because odd length palindrom which is of length
1 is always going to be a palindrom because any string of length 1 is a palindrom in itself,
right?
So any, so therefore, we will always have an answer for odd length, right?
Because we will start from 1.
So this is A, so we don't need to update the answer.
## [56:30]
Now we move to M, mid to D.
So making D as the mid element, this D as the mid element, what is the longest palindromic
or length palindromic substring that we can form?
So I is here, A, and J is here.
So J is out of bounds.
So the only thing possible is D, and we don't want to update the answer.
So far, we have found that the maximum odd, maximum palindromic substring that we have
found is BAB, but we only considered the odd length palindromic substring.
But we have to also consider the even length palindromic substring as well, right?
Because it's not necessary that the answer would always be of odd length.
The answer can be of even length as well, and that is the reason you have to also construct
## [57:00]
and find the even length substring.
So how do we find the even length substring?
It's pretty much the same process.
The only difference is, the only difference is, what was the original string?
This one.
The only difference is, let's write it like this.
Here, there are two mid elements, as I just told you, right?
Because in odd length, there is only one mid element.
In even palindromes, there are two mid elements.
So for that, let's consider our I as the one mid element, and Js,
other mid elements.
So now we are going to say that, hey, with these two as our mid elements, can we expand
## [57:30]
further to make it a better palindromes?
With this B and this A as our mid elements, can we expand it further?
No, right?
We can't expand it further because if we expand it further, I would be out of bounds.
So we can't, right?
Now, let's consider, let's go here, right?
And let's now say, key, let's now move this to this, right?
And let's consider Q, okay?
With, yeah, this two, these two as mid elements, these two as mid elements, can we expand it
further?
But first of all, you also have to check whether the two mid elements that we are choosing
## [58:00]
are the equal, because if they are not equal, they are not palindromes, right?
So here, A and B are not equal.
Even B and A are not equal.
So there is no point of expanding it, right?
So you would simply move I by one, right?
Again, they are not equal.
They are not equal.
We are done.
So the answer is B and B.
Now let's try to show you a case where, okay, let's show this case, right?
Let's show you this case.
So first, let's try to find out the odd length palindromes, right?
So for the odd length palindrome, it's very simple.
We would say, okay, if I choose this C as mid, right, what is the palindrome that I can
## [58:30]
generate?
So choosing C, the best thing that we can get is C itself, because I would go out of bounds,
right?
Now let's take B as the mid element, right?
So if this is the mid element, this is the mid element, and then I would point to mid
minus one and J would point to mid plus one, right?
So are C and B equal?
No.
So the maximum that we can get is B. So anyway, we have a one length palindrome, so you
will consider it, right?
Now we come to here, right?
So having B as my mid element, what is the maximum, what is the longest palindrome that
I can make?
Odd length palindrome that I can make?
I can't make any, right?
Because this is B, this is D. I can't make anything, right?
So this is still not okay.
We come to D. So making D as the mid element, what is the maximum odd length palindrome string
## [59:00]
that we can make?
Nothing, because for obvious reasons, B is there, but J plus one is going to be out of bounds.
So, so far, our answer is C, which is the maximum odd length palindrome substring that
we can generate from.
Now also, let's take a look at even length substrings.
So we copy this, and we put it here, right?
So now let's say, okay, if C and B are my two mid elements, remember in even length palindromic
substring, there are always two mid elements, right?
In odd length, we have only one element.
I just showed you, right?
So now, if I take C and B, can they be palindrome in the first place?
No, because C and B are not equal.
Now if I take BB, can they be palindrome in the first place?
## [59:30]
Yeah, they are equal.
Now can I expand it?
No, right?
Because C and D are not equal, but let's say this was, this was X and X.
In that case, I would have expanded it further.
So in that case, my answer would have been updated to the 2XBBX, but here, it is not the
case.
So therefore, we choose mid elements as BB, so our answer would be updated to BB, okay?
Now let's take this BB elements as the mid elements.
Our answer won't get updated because anyway, they are not equal.
And even if they were equal, like they were getting out of bounds.
So the answer is BB, right?
So, if I have to write this code, generate, get the longest odd length palindromic substring,
## [60:00]
get the longest even length palindromic substring, and get the maximum of these.
What is the time complexity?
So what we are doing is, we are picking, for odd lengths of palindromic substring, we are
picking each element.
We are picking each element as the mid element, right?
So we are traversing each element and trying to make them a mid element, and making them
a mid element, we are trying to traverse the entire string as much as possible, right?
So therefore, there are two loops that are going to be there.
## [60:30]
So if we find the odd length palindromic substring, it is going to be O of n squared.
And to find the even length, same concept, right?
We are trying to take two elements and trying to, we are trying to take two elements at
a time, and we are trying to expand and traverse the string as much as possible till the
characters are equal.
So it is also O of n squared.
So O of n squared plus O of n squared is O of n squared.
So we brought the solution down from O n cubed time complexity to O n squared time complexity.
I'm very sure there are going to be a lot of doubt, so let me take it one by one.
First, let's take a poll that how many of you underscore.
## [61:00]
Ask specific questions, it would be better, I guess.
Maybe 50-50.
No, I don't think it can be further optimized, but that's a different question.
First, let's try to understand this.
See, when we have a odd length string, right?
And if you try to divide this string, right?
So we can easily say that this index, so this index is the mid element, right?
## [61:30]
So you have equal elements to its left and you have equal elements to its right, okay?
But for even numbers, but for even length elements, you cannot divide it, right?
You cannot divide it in only one element.
So therefore, you need two elements.
And then you can say, okay, now, based on these two mid elements, right?
You can have equal number of elements to its left and right, right?
But in case of odd, you can have one mid element, and then you can say I have equal number of
elements to my left and right.
But in case of even numbers, even length strings, you need to have two mid elements, and based
on that, you can have equal number of elements to its left and right.
Now, if those elements are equal to each other, then it's a palindrome.
## [62:00]
Simple logic, right?
And also, instead of, so in the palindrome, what we generally do is, we try to have a point
at the start and try to have a point at the end, and then we try to converge.
We try to converge, right, by checking here, instead of converging, we are diverging, like
we are picking the mid element, and then we are diverging into both directions and checking
and continuing that till the characters are equal.
If they're not equal, we are breaking out.
So they are the same thing, right?
Instead of converging like this, we are picking the mid element and we are diverging like this.
So these are the two fundamental concepts.
## [62:30]
Yeah, see, the approach, as in, I told you that I don't want to, so here I'm generating
a substring, right?
And after generating the substring, I'm again checking for the palindrome.
And when you're checking that palindrome, they're again traversing that entire string.
So the idea is, when you're trying to traverse, when you're trying to create the substring,
right, also try to create the check for its palindrome as well.
But forget about it, forget about it.
Try to think in this way, try to think in this way, that what we are trying to do is,
we are trying to say that, okay, with me as the mid element, with me, with every character
## [63:00]
as the mid element, what is the odd length palindrome that I can generate?
What is the even length palindrome I can generate?
That's it, right?
I mean, if I have, so that will give me all the palindromic substrings that I can generate,
right?
Previously, what we were doing?
Previously, we were trying to say, with all the elements, with me as the starting character,
what are the number, total number of substrings that I can generate?
So there, in this, in the brute force approach, we are trying to generate all the substrings
first.
And then, for each of the substrings, we are checking for the palindrome checks, right?
Here, in this approach, what I'm doing is, I'm saying, with me as the mid element,
## [63:30]
what are the number of palindroms that I can generate, right?
Or no, with me as the mid element, what is the longest palindrome that I can generate,
right?
And the maximum of these, maximum of these is going to be my answer, right?
So here, I'm not generating all the substrings.
Here, I'm not generating all the substrings.
Again, in the first approach, in the brute force approach, I was first generating all the substrings.
And then, I was checking, okay, which of these substrings are palindrome?
And then, I was trying to update my answer, like, which is the longest palindrome?
So there were one extra thing that we were doing, that we were generating all the substrings.
But now, we are saying, why do we need to generate all the substrings?
We need to generate only the palindromic substring, right?
## [64:00]
And from that palindromic substring, whichever is the longest, we'll take that as an answer.
So here, what we are doing is, here, we are saying, try to take each character one by one.
And tell that character that, okay, I am going to be your mid element.
Now, with me as your mid element, try to find out the longest palindromic substring that
you can generate.
How you can generate that?
You can generate that with having two pointers on the left and right of that mid element and
trying to diverge it as much as possible.
And how long will you keep on diverging these?
Till there are two characters that are equal on both sides, right?
Because if these two characters are equal, then, no, these are palindrome in itself, right?
## [64:30]
So consider this, now, let's say I have an A.
So if you have an A, right, if you're picking this as mid element, so let's say I have an M
and M here.
So that means you can, they are palindrome, right?
So now, let's say these are X and X.
So that means you can further diverge it, right?
And that means this is a palindrome.
Again, if this and this are equal, that means you can, you were here and now you see that
it is Y and Y, so they're equal, so you can further diverge it, right?
Now you find that it's Z and something else, that's H.
Now you know they're not equal, so therefore, you're not going to diverge it further, and
this would be a palindrome, palindrome substring.
So the longest palindrome substring that is generated with A as your mid character.
That's what it says.
So pick every character as your mid character and try to find out the longest palindrome
## [65:00]
substring that you can generate.
Now there are two things to it.
If you, you have to break this problem into odd and even length substrings, otherwise this
would break because in odd length palindroms, in odd length palindrome substrings,
the mid element is only one character.
And even length, you just saw, you need two characters as mid elements.
Otherwise, otherwise, the problem is that you're not going to, you will not be able to, if
you just pick any one of these elements, let's say this or this, you won't be able to evenly
break down your number of elements on both sides.
Like the number of elements on one side would be unequal to the number of elements on the
other side, right?
Because if you do 4 by 2, 4 by 2 will come as 2, so you will pick this X, right?
Because length of the string is 4, mid element is 4 by 2, so you will pick this X.
## [65:30]
So you see number of elements on the left and number of elements on the right are not
equal.
So this would be a bit faulty.
But if you see for odd elements, 5 by 2 is 2, right?
I mean, if you do that, so that will point exactly here.
So you see the number of elements on the left and number of elements on the right are equal,
right?
So that is why for odd length substring, for odd length palindromic substring, the mid element,
the mid element is always going to be one element.
But for even length substrings, even length palindromes, the mid element, we are saying
that for even length substrings, even length palindromic substrings, what we are going
to do is, we are going to say, we are going to pick two adjacent elements.
We are going to pick two adjacent elements and we say, okay, with these two adjacent elements,
## [66:00]
right, as the mid elements, how many palindromic substrings that I can generate?
How many long, what is the longest palindromic substring?
Not how many, what is the longest palindromic substring that I can generate?
And then I would update the answer, right?
So what I am doing is, two things that I am doing.
First, I am trying to say, okay, with me as the mid element, let me find out the longest
odd length palindromic substring that I can generate.
And what I get with me as my mid element for the odd length palindromic substring, I update
my ultimate answer.
Now, this being done, if I pick all the elements individually and try generating the odd length
## [66:30]
palindromic substring, this is done.
So that means I have now got all the odd length palindromic substrings that is possible from
this string because I have given every character a chance to be a mid element, right?
So I have given every character a chance to be a mid element.
So that means I have seen all the odd length palindromic substrings that can be generated.
Now, pick two adjacent elements.
Pick two adjacent elements one by one.
M-A-A-D-D-A-A-M, right?
And picking these two adjacent elements, obviously two equal adjacent elements, that is very important.
Otherwise, they wouldn't be a palindrom within itself.
Picking these two equal adjacent elements within itself, try to generate the max longest
even length palindromic substring.
And again, update the answer, right?
So now, if you have generated all the odd length palindromic substrings and all the even
length palindromic substrings, right?
## [67:00]
So you have generated all the palindromic substrings.
And if you have updated your answer based on all the valid palindromic substrings that
you get, you have already gotten your answer, right?
That is, answer is just a maximum of all these palindromic substrings.
Okay.
Where, where now let's understand after this, where are, so see, this is, this is going to
be a bit overwhelming because this is not an easy problem.
So far, you're solving easy problems, right?
But you would get this.
## [67:30]
We'll try to figure out where all you are not able to understand.
Let's take a quick poll.
Let's paste the questions, paste the doubts that you have.
We'll try to solve it one way.
I see 85% of the poll, so like still within doubts, any specific doubt that you have, anything
or you feel that this should, this won't work or not able to trust the solution.
## [68:00]
Yeah, I'm going to code it.
Let's do the single character.
Okay.
Cool.
Let's do the single character.
Let's say there's only a, right?
So what we'll do?
We are going to say a, okay.
With this character as my mid character, get me all the odd length substrings.
So what it would get?
There's nothing on the left and right of it.
So the odd length palindromic substring that it will generate is only a and our answer
would be updated to a, right?
Now, you'll try to generate next even length palindromic substrings with this a as the mid
element.
But for even length substrings, we need at least two elements, right?
For even length palindromic substrings, we at least need two elements because odd length
## [68:30]
is one, three, five, seven, like this.
Even length is two, four, six, eight, like this.
So at least the minimum number record is two, right?
But here we don't have two elements.
It's only one element.
So odd even length, all endome substring is zero.
So the overall answer will come up to the end.
That's it.
Yeah, we have to write two different logics for odd ending balance.
How are you going to check the highest palindromic substring if just checking two letters?
You didn't get your question.
Anyway, if you have any coded questions, I'm going to quote right now.
So ABB, okay?
## [69:00]
I mean, if you have any questions, you can write down it instead of me writing it.
But anyway, that's fine.
See, for ABB, first I will try to get the odd length.
So I will ask the question, hey, with A as my mid element, with A as my mid element,
so this is odd, so you will pick only one mid element, right?
So with A as my mid element, okay, how far can I go to make it a longest palindrom with
A as the mid element?
I can only make, I can only go till A only.
So my answer is updated to A, okay?
Let's make it A because they are all human, right?
Now let's with B as my mid element, how far can I go to make it, with B as my mid element,
how far can I go with this B as my mid element?
How far can I go to make this longer palindrom?
## [69:30]
No, right, because this A and B are not equal, so it is B and we are not updating the answer
because both are of length 1.
Similarly for B, same fate, with this B as the mid element, this B as the mid element,
I cannot get anything longer, right?
Odd is done.
Anything else you can do with that?
No, there are no other odd palindromic substrings you can generate.
Even, even we need two elements, two mid elements to start off with, right?
So with this AB as my mid element, first of all, this AB itself is not a palindrom,
so we are not going to carry on.
With this two BB as my mid elements, yeah, these BB is a, isn't even, these two are equal,
right?
So there are good potential starters for an even length palindromic, but can we expand
## [70:00]
it?
Can we, with this BB as the mid element, can we get a bigger, or what is the longest even
length palindromic substring that we can get with this BB as my mid element?
It is BB itself because A and this element is not equal.
Let's say it was A, B, B, A.
In that case, it should have been further expanded to ABBA, and the answer would have
been updated to ABBA because with this BB as my mid elements for an even length palindromic
substring, we were getting ABBA, right?
But here is not equal, so we won't be able to expand it, so it will be, our answer
would be updated to BB, and that's it, nothing else.
We can't generate anything else.
More questions?
## [70:30]
Thanks, Ameer.
So what I would suggest is, let me write down the code, and after this class, if you have
any doubts, try to think of test cases, I would tell you, what you would do is, try to think
of test cases that you think might break the solution, right?
## [71:00]
So you basically have to trust the solution.
Sometimes it's also about trusting the solution, you have to question it, and then try to
write on it one by one, and you would be able to get the gist.
Why is it working?
See, there would be some DSL problems.
It is very common.
There would be some DSL problems which you won't understand in the first book, especially
while you're starting off, because you don't have the maturity of problem solving yet,
right?
So you have to sometimes think and sit down, sit back, and think about the solution on your
own.
Anyway, let's code it, so things will get more clear, right?
So I'm going to delete this thing.
This thing is not required.
And here, our logic will be, generate all the even length palindromic substring for
## [71:30]
an, for each ij, right?
Generate all the, generate the longest even length palindromic substring for each ij, generate
the longest odd length palindromic substring for each i.
Here, it is only i, because the mid element is one, because this is odd.
## [72:00]
But even, we need an ij, also, where ij is adjacent.
This is also important, right?
ij has to be adjacent, right?
So now, by doing this, what we did was, we have no tension to check whether this is a
palindrome or not, right?
Because we are generating a palindromic substring instead.
Here, what we were doing in the root force, we were first generating the substring, then
we were checking whether it's a palindrom or not, and then we were proceeding.
Here, we are saying we are generating a palindromic substring in itself, so we don't need to
specifically check for this palindrom function.
Makes sense?
So, we are first going to generate the longest odd palindromic substring for each ij.
## [72:30]
So, how are we going to do that?
First of all, let us take a string answer, which is our longest palindromic substring.
And let's say we also have the max length, just to not calculate, because this answer
dot length is, this has some complexity, right?
So, when you do substring dot length, always remember, when you do string dot length in java,
it has a time complexity of on, because it traverses the string to calculate its length.
But when you do an arr dot length, this is fine.
This is fine, because this arr dot length already has a pre-computed value.
So, it doesn't go, traverses the elements of the array again and again, right?
So, that is why, so this arr of length is of constant time complexity.
But, s dot length, that is a string dot length, is of time complexity, o of n.
## [73:00]
So, that is why you would see, what I always do is, when I'm traversing an array,
I do like this, i equal to 0, i less than arr dot length, i plus plus.
But, you would never find me doing something like, i equal to 0, i less than s dot length.
Instead, I do, i is equal to, length is equal to s dot length, outside the fault loop,
and then write, and length over here.
Otherwise, for every condition check, it would keep on calculating the s dot length.
But, here it is constant, so it's fine.
Anyway, you would learn these things, as we go.
So, for now, let's have this answer, is equal to blank, and max length is equal to 0, right?
So, now what we would do is, we would generate the odd length palindromic substrains over each i.
## [73:30]
So, for int, i equals to 0, i less than, let's also calculate the length of the string,
stop length, okay, let's calculate this, let's start.
Same thing, any length, i less than length, and i plus plus, right?
So, my id is the, let's take another extra variable, just to make things clear for you.
My i is the mid-element, right?
So, what is the current substrains that is formed?
Yeah, i is the mid-element, right?
Let's, let's take, make this as mid.
This is my mid-element, right?
Now, what I'm going to do is, so, with this as my mid-element, I would have my i, right,
## [74:00]
is equals to mid-minus-1, and my j as mid-minus-mid-plus-1, right?
Now, while i is greater than equal to 0, I have to ensure that it doesn't go out of bound, right?
i is greater than equal to 0, and i is, and j is less than the length of the string,
because I have to ensure that they're within bounds, right?
And, s dot caret i is equals to equals to s dot caret j.
Here, I'm trying to find out the longest odd length palindromic substrains.
That's why I'm trying to expand it as much as possible.
So, I would simply do, i plus plus, j minus minus, and now, since I'm generating a longer
## [74:30]
substrains, right?
So, what I would do is, I would say, okay, the substrains that is not generated, we won't
do it here, that's fine.
We'll just do it.
So, we'll keep on expanding it, right?
Now, once this is done, once this is done, also another thing, we also need to track
the length of this current odd length palindromic substring.
So, the current length is 1.
Why it is 1?
Because this main element is, so, let's say, let's say, ma, dam, right?
So, let's say we are trying to find d as the main element, okay?
## [75:00]
So, now, we are saying that i is this and j is this, but already it is of length 1, because
d itself is a one-length palindrom, right?
So, for every odd length palindrom, there is only one main element, and that one main element
is itself a palindrom in itself.
So, therefore, our current length is already 1, because the main element is a palindrom
in itself, and now we are trying to further expand, right?
So, therefore, our current length is going to be 1, because the main element is itself
a palindrom of 1 length, right?
So, my current length is equal to 2.
Why 2?
Because 2 elements are equal, right?
So, the length is increased by 2, so current length is equal to 2, right?
When we come out of the loop, we'll check, if my current length is greater than the max
## [75:30]
length that we have seen so far, we need to update our answer, right?
So, our answer would be updated to answer is equals to the s dot substring that we just
saw, s dot substring, from i plus 1 to j, right?
Because i plus 1 means that, so, when did this loop break?
This loop break at a point, right?
Where, so, yeah, this loop break at a point, right?
So, now, so, let's say, this is like, let's say this is i and this is j.
## [76:00]
So, let's say this was made, right?
And our i started from here and j started from here, okay?
So, now, let's say i and j, they kept on diverging because the elements were equal and then they
broke off at here.
Now, j, let's say, is here and i, let's say, is here, right?
And now, some certain things happen, this condition didn't mean, right?
So, therefore, this part is a palindrome, this part is a palindrome, right?
So, therefore, s dot substring, i plus 1 and, why not j minus 1?
## [76:30]
Because I just told you that in a substring, this, you should always pass this as n plus
1 because it considers till n, if you pass n, it considers till n minus 1, right?
So, therefore, if you have to consider the n as well, you have to pass n plus 1, right?
So, this is just a language constraint.
So, therefore, i plus 1 and j because anywhere, this will consider from i plus 1 till j minus
1, right?
So, that is why you're passing j, right?
So, if my car len is greater than max len, I'm updating the answer, where it will get
the substring for me, and my max len would be updated to curl len.
That's it.
So, I've got all the, we have found the longest odd len palindrome substring, right?
## [77:00]
Now, we have to find the longest even len palindrome substring, right?
So, we generate the longest even len palindrome substring for each i, j, where i, j has to be
adjacent, and i, j, because in even len palindrome substring, you need two mid elements,
right?
So, here, for n, mid 1 is equals to 0, mid 1 is less than len minus 1 because two elements,
right?
So, it makes no sense to traverse to the entire, to the, we can traverse to the second last,
right?
And, mid 1 plus less, right?
Let's become mid 2, mid 2 is equals to mid 1 plus 1.
## [77:30]
Now, while, and our car len is equals to 0 here because we have to check whether these
two adjacent elements are equal or not.
So, therefore, it is 0.
Here, it was 1 because there was one element, and one element is still a character, right?
So, now, while mid 1, again, we have to check all these things, right?
So, while mid 1, okay, now, let's not consider this as mid 1, let's consider this as i only,
okay?
So, let's say, we have an i, and this is j, right?
So, initially, i and j are the mid elements, right?
## [78:00]
So, i is 0, i less than n minus 1, and j is i plus 1, right?
So, while, i is greater than equals 0, right?
And, same logic, j is less than len, right?
And, s dot caret i, same logic, s dot caret j, same logic.
Here, there are two adjacent elements.
If they are within bounds, and if they are equal, then we will further diverge it.
To get the longest panoramic substring possible with these i, j as the mid elements.
So, i plus plus, j minus minus, try to diverge it as much as possible, sorry.
## [78:30]
This is i minus minus and j plus plus, very sorry, because this is a left pointer, that
is a right pointer.
So, this is i minus minus, this is a j plus plus, right?
Curl n increases by 2, right?
Same logic, okay?
Now, if my curl n is greater than, at the end of this loop, if my curl n is greater than
max n, again, I update my answer as i plus 1, j, and max n becomes my curl n, okay?
Once I am done with this, I will return the answer.
And, what is the rhyme complexity?
One fault loop, one while loop, nested inside, and a substring function.
The substring function also has an on complexity, linear complexity.
## [79:00]
This is linear complexity.
So, for this, to find the odd length substring, the time complexity is o of n into n plus n.
This n is for this first fault loop, inside is nested as this while loop, so this is n plus
n because of the substring function.
So, n plus n is basically n only.
So, o of n into n is o of n squared, right?
Similarly, for the even length, same, one while loop and a substring nested inside a fault
loop, so it is also o of n into n.
So, if it is o of n squared plus o of n squared, so the overall time complexity comes down
to o of n squared, right?
Cool.
So, let's run this code.
## [79:30]
Okay, so the time we've exceeded, that means we messed up somewhere.
Let's see.
i is min minus 1.
j is min plus 1.
The length is...
Okay, I think there's some issue with this, right?
I think I got it, so let's make it min only, because here I am changing the value of i and
again here I am changing the value of i, so that is why I need to make a separate sponsor
for this.
So, min is 0, min is n minus 1 and plus plus, right?
## [80:00]
So, let's make it min only because here I am changing the value of i and again I am changing
the value of i, so that is why I need to make a separate sponsor for this.
So, min is 0, min is n minus 1 and plus plus, right?
So, let's make it min only, because here I am changing the value of i, and again I am changing
the value of i, so that is why I need to make a separate sponsor for this.
So, min is 0, min is n minus 1 and plus plus, right?
So, i would be min and j would be min plus 1, right?
So, this should be okay.
Let's run this.
Now, it should pass.
Yeah, it passes.
Cool.
Okay, yeah.
So, this is the code.
Let me first paste the code.
And then we will take the questions if you have any.
So, how many problems have we solved?
Longest phalanomy substring and the other two problems have we solved.
Okay.
Two problems have we solved.
But this is a nice problem.
Let's take a quick poll.
## [80:30]
Let's take a quick poll.
CurlLendLogic is very simple, right?
CurlLendLogic is just for the current length of the substring.
Okay, okay.
So, this is the code.
Let me first paste the code.
So, how many problems have we solved?
Longest phalanomy substring and the other two problems have we solved.
Okay.
Two problems have we solved.
Okay.
But this is a nice problem.
Let's take a quick poll.
CurlLendLogic is very simple, right?
CurlLendLogic is just for the current length of the substring that we just generated.
That's it.
So, let's say you have a string like this.
Let's say ma dm only.
Let's say x ma dm.
Okay.
Let's say x ma dm.
Okay.
And let's say your d is now the middleman.
So, what is your code length initially?
It is one.
## [81:00]
I am considering the odd.
Now, a and a and equal.
So, your code length increases to three.
Now, m and m and equal.
So, your code length increases to five.
Now, it is x here and it is out of bounds here.
So, with this d as the middleman, you can only form m a dm as the longest phalanomic
sub-string, right?
Similarly, if you take even number, right?
Let's say you take, let's say this was a a and this was m a or something, right?
## [81:30]
So, now let's say you are saying q.
Okay.
With this a and a assignment elements, right?
Curl length, they're equal.
So, curl length would be two.
Then your m and m are also equal.
So, increase it to four.
And now they're not equal.
So, curl length would be four, right?
So, this is it.
This is for the even length.
80% have understood it, which is pretty nice.
i plus one basically is for the even length sub-string.
Okay.
What i plus one?
This one or this one?
Like for the sub-string part?
I plus one is basically because your i and j were diverging, right?
And when diverged, when you came into this while loop, right?
When you came into this while loop, right?
When you came into, when you broke off from this while loop, this means that there was some
## [82:00]
condition that didn't satisfy.
So, let's say i is like this, right?
And this is where your j is, right?
So, this means that your i and j is now pointing here because there are some conditions
which the i and j didn't meet and that is why it broke from the while loop.
So, let's say i is like this, right?
And this is where your j is, right?
So, this means that your i and j is now pointing here because there are some conditions
which the i and j didn't meet and that is why it broke from the while loop.
So, let's say this is where your j is, right?
So, this means that your i and j is now pointing here because there are some conditions
which the i and j didn't meet and that is why it broke from the while loop.
So, therefore, you cannot consider directly from i to j.
You have to consider this, right?
## [82:30]
So, you have to consider i plus 1 to j minus 1, right?
So, this is the substring that you have to consider.
But you know, inside a substring function, if you just pass j minus 1, it would not pass,
consider the j minus 1, it will consider till j minus 2.
So, if you have to make it consider till j minus 1, you have to add plus 1 to it.
And you have to pass, therefore, minus 1 plus 1 is j.
So, therefore, you are passing this so that it considers from i plus 1 to j minus 1
because the end is not inclusive.
Simple logic.
Even substring, Ishika, is basically where you are having two mid elements, right?
## [83:00]
So, in an even length substring, try to understand this.
If you are trying to generate the palindromic substrings,
there can be either odd length palindromic substrings or even length palindromic substrings.
In an even length palindromic substrings, if you are going by the mid-logic, right?
So, let's say we have a, b, b, a, right?
So, let's say you are starting from the start and you are starting from the end, right?
So, what happens?
So, your i is initially here and your j is initially here, right?
Then, your i is here and your j is here.
You are starting from the back.
We are just doing the normal way of, you know, finding the palindromic substring is a palindrom or not, right?
Now, after this, after this is an equal, you see j comes here and i comes here.
## [83:30]
That means you have crisscross.
So, you understand i is not less than j.
That means you have processed all the elements to be stopped, right?
So, that means that there is no mid-element because if there was a mid-element somewhere here, your i and j would have made in the mid-element, right?
So, that is why for odd length, your i and j always converges to one element.
So, therefore, you can start from the mid-element in reverse direction.
It will give you the same answer.
But in case of even length, right, there is no one element which you can consider as mid-element because they never converge, right?
So, that is why just pick the elements, just pick the last two elements before which it would crisscross each other.
So, if you are starting from i and j from the two ends, they would come close to each other and then choose those two positions from where it would crisscross each other.
## [84:00]
And what are those two positions?
Those two adjacent positions.
So, that is why we are choosing those two positions.
We are considering two elements as the mid-element because in even substring, you cannot have a mid-element.
You cannot have one mid-element.
You would need two mid-element.
Clear? Is this thing?
No, no, no, no.
No, not like that.
So, I should try to understand this.
The string can be of any length.
But your answer can have odd-length palindromic substring as the actual answer or the even-length palindromic substring as your actual answer.
## [84:30]
So, this is in, let's say for this string, B-A-B-A-D-A, this is an even-length substring.
But even for this, you would have B-A-B, which is odd-length as the answer.
So, yeah.
Don't try to overthink.
Just try to think in this way that we are trying to generate all the possible palindromic substrings.
We are trying to, one, generate the odd-length palindromic substrings, update our answer accordingly.
Generally, even-length palindromic substrings, update our answer accordingly.
That's it.
Get the odd-length palindromic substrings.
## [85:00]
Get the even-length palindromic substrings.
Why we are doing it separately?
Because in odd-length palindromic substrings, we can choose any one element as the mid-element,
but in even-length substring, we have to choose two elements as the mid-element.
Two adjacent elements as the mid-element.
Right?
I will send it to my co-host, they will send it to you.
Yeah, yeah, Viva was also pasted.
That's nice.
## [85:30]
Thanks, Viva.
Okay, cool.
We already passed our time.
So, any doubts?
I have already given you one problem for practice.
That is two pointers.
Remove element.
I would give you another problem for practice, but I would highly recommend you.
So, these two problems.
I have already, rotate image.
This is one problem.
And I think remove element is another problem I give you for practice.
I wanted to cover error list today.
Couldn't happen.
Next day, we are definitely going to cover error list.
But please make sure to solve this problem on your own.
And I would see if I will get this in your question.
You can solve this problem.
## [86:00]
Palendromic substrings.
This would be a bit clear to you.
See.
Given a string s, return the number of palendromic.
This is an easier version of the problem.
So, just solve it.
So, three problems I have given you.
I don't think so, Denise can do that.
I mean, you can.
You can do it in one pass.
But.
Stay close.
Anyway.
Cool.
I think we are good.
By the way, they call this approach dynamic programming.
I don't like this term terminology.
But, anyway.
I think we are already good.
We have passed our time.
So, we will see in the next class.
The next class will be on Wednesday.
9 to 11.
Okay.
I will let you know the time.
## [86:30]
Either it is going to be 8 to 10 or 9 to 11.
Probably 9 to 11.
And, yeah.
We will see in the next class.
Till then.
Practice this question that I just gave you.
Try to write down it with as many test cases as you can think of.
Then, also try to, you know, solve the other two or three problems that I just gave.
And, you would be good.
Next class.
You will see that if you have any doubts with the homework, you will try to solve that.
If you are good, the 80% of the class is good with the homework, you will skip that.
And, you will solve.
So, we will start getting into our list.
Cool.
Wednesday.
Class is going to be Wednesday and Monday.
Okay.
Let's take a quick quick quick quick quick quick quick quick quick quick quick quick quick.
So, we will start getting into the next class.
So, we will start getting into the next class.
So, we will start getting into the next class.
So, we will start getting into the next class.
So, we will start getting into the next class.
Bye.
Good night.
So, we will start getting into the next class.
So, we will start getting into the next class.
So, we will start getting into the next class.
## [87:00]
So, we will start getting into the next class.
So, we will start getting into the next class.
So, we will start getting into the next class.
So, we will start getting into the next class.
So, we will start getting into the next class.
Cool.
So, we will start getting into the next class.
Cool.
So, we will start getting into the next class.
Cool.
So, we will start getting into the next class.
Cool.
So, we will start getting into the next class.
Cool.
So, we will start getting into the next class.
Cool.
So, we will start getting into the next class.
Thank you.
## [87:30]
Thank you.
## [88:00]
Thank you.
