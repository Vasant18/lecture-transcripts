# DSA 27 | Binary Search Tree - 1

## [00:00]
Okay, so we'll wait for a few more people to join for a couple of minutes, it will start at 8.10.
## [00:30]
Cool, so today's class is going to be on binary search sheets, it's going to be the first class, and again, it's a very important topic and a concept, so a lot of sheets are used, so one sheet I remember I gave for homework before I went on a holiday, so I'm not sure how many of you saw that sheet,
but it contains a lot of problems, around 70, 80 odd problems it has.
## [01:00]
Is there anyone here who has attended my class right from day one, day one of this entire course?
Yeah, so if you guys have attended this class, can you do one paper in your free time, can you compile a list of all the problems that are being solved in the class, and maybe send out that list, it'll be better, send it out over to my Instagram,
I don't have any idea, just give me one sec.
## [01:30]
Yeah, I'm back.
I will check it out, I have the Instagram, let me open my Instagram.
Krishna, can you ping me once again?
## [02:00]
Oh, you can't ping me, okay, I've already texted, okay.
Just drop me an idea, I will search.
Previous lectures after Friday Q, I know trees and quicksort are not uploaded, out of which trees is something which is, the first class of trees we didn't cover much, because anyway my internet got messed up, so we didn't cover a lot, like there was this diameter of the tree which we started right from scratch on the second class, right?
And there were some basic concepts of trees, like in-order, post-order, pre-order, and level-order traversal, which were anyway solving, while we were solving the problem, so that is fine, right?
## [02:30]
I mean we can make up for it, that is not a big issue.
Quick sorting lecture, yes, that's a concern, we will see what we can do about it, okay?
Later on if we feel, we can take that class again, that's not a big issue.
Okay, Krishna, I will text you, I will search you, and I will reply back.
Just let me open my Instagram, K-R-S-H-X-X-N-A, okay?
Let me search it up, okay?
Let me search it up, okay?
Let me search it up.
Okay, let me search it up, okay?
Let me search it up, okay?
Let me search it up, okay?
Okay, let me search it up, okay?
Let me search it up, okay?
Okay, let me search it up.
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
## [03:00]
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Okay, let me search it up, okay?
Let's start the class now, it's 8:10, and I guess 87 people are there, so we'll start now.
Cool.
So, we are going to learn binary search trees, and it's going to be the first class for binary search trees.
So, so far we have learned binary trees, okay?
So, what is a binary tree?
A binary tree is simple.
It is basically every node, right?
Every node has two children.
## [03:30]
That's it.
Two children at max.
I mean, not exactly two children.
There can be sometimes one children, there can be no children, but at max, it will have two children, right?
Now, binary search trees.
Binary search trees is still a binary tree, but it's a specialized version of binary tree, right?
So, see, you still have this binary tree word within binary search tree, so that means it's still a binary tree, okay?
But there is an extra word called search here, right?
Well, what does this search denote, okay?
Now, I know we haven't covered Bsearch yet, we haven't covered binary search yet in our class, and we will do sometime later.
But I'm very sure you already know the concept a little bit about binary search, right?
Like, if you have the array sorted, then it becomes very easy to search in that sorted array in login time.
## [04:00]
I mean, you must be knowing the basics, right?
For example, if there's a sorted array, like, let's say, 1, 2, 3, 4, 5, 6, 7, 8, something like that, you know?
And if you have to search for a particular element, let's say, let's say you have to search for 3, right?
So, ideally, what you can do is, you can do a linear search.
Like, if the array was not sorted and the only option was to do a linear search,
then you would be comparing one element one by one right from the start.
And if it is equal, then you just return, hey, the element is found at this particular index, right?
But in case I binary search, you don't have to do a linear search.
You can simply perform this operation in login time by doing a divide and conquer and breaking the array.
## [04:30]
How do you break the array? You first target the middle elements.
You first find the middle element. That is 4, right? In this case, okay?
So, let's take a better example, actually. Let's make it a midpoint. Let's make it an odd element.
So, that would be easier for you to understand. So, we get the middle element. That is 4, right?
And then you say, okay, I have to find 3. So, is 3 equals to the middle element 4? No, it is not.
Then, okay, then the element is not equal to the middle element. That's fine.
But now, we have to take a decision. Like, whether we should go to the, we should search in the left part or we search in the right part.
Now, we clearly can see that 3 is less than the middle element. That is, 3 is less than 4.
That means what? Our search space is reduced to this part because there is no point in checking on the right part of the middle element that is 4
because all the elements that will be greater than 4. But our search key that we have the element that we need to search is 3, which is less than the middle element.
## [05:00]
So, therefore, we have to shift our focus to this particular sub-array, right? And therefore, we will ignore this array, right?
Now, for this array, our middle element is 2, right? Now, we see key is the first one last. Is the middle element equals to our element that we want to search? No, right?
So, in that case, we have to see key in which part. Like, because this array can again be broken down in this part, left part and right part.
So, now we see that for this array, 3, the search element is greater than 2. That is the middle element, right?
So, therefore, we can say we have to search in the right part, right? We have to search in the right part.
So, we come arrive at this juncture, at this sub-array, right? Which only contains 3. So, the middle element is also 3.
And then we try to check whether the middle element is equal to the search element, which is true in this case.
## [05:30]
Therefore, we say, okay, we found our search element at this position, at this index or whatever it is, right?
So, this is how binary search works. And therefore, at every instance, what we do, we break down the array into two parts and we traverse only one part of the array, excluding the other part of the array.
So, therefore, our time complexity reduces from O of n to O of log n.
But remember, this is only possible if the array is sorted. If the array is not sorted, if the elements are in random order, then the binary search obviously won't work because you cannot take a decision now whether you should go to the left or whether you should go to the right.
Here, you can take this decision because you know the array is in a sorted form.
Now, binary search, we will cover more problems on this binary search later when we solve binary search problems.
But for now, why I wanted to introduce you to this binary search concept is binary search trees are basically dependent on this binary search concept, right?
## [06:00]
So, basically, if you want, if I want to write this array again, right, you see, you can form a three out of it, like, that will help you to visualize and take decisions, right?
For example, you see that four is the middle element. So, I can take four as the root because four is the middle element in this entire array, right?
Now, what I can do is I can put all the elements to its left and I can put all the elements to its right, okay?
So, now, this, in turn, is an array in itself. So, what I can do is I can break down this array, but two is the middle element, and I can put one in the left and three in the right.
## [06:30]
Similarly, I can put six to its mid, five in the left because it's smaller than it, and seven at the right because it is greater than the root, that is six.
Now, to sum up, I can write the entire tree like this, four, two, one, three, and five as six, five, and seven, right?
So, this is how we can write it. Now, this is exactly what a binary search tree is.
So, what is the first important property of a binary search tree that you keep in mind?
Looking at a binary tree, how will you determine whether it's a binary search tree or not?
The first important condition that you have to check is, all the elements, for example, this is the root, this has some value, right?
So, you see, all the elements, all the elements to its right sub-tree is greater than the root, and similarly, all the elements to its left sub-tree is smaller than the root.
## [07:00]
So, you see, two, one, three, they're all smaller than four, five, six, seven, they're all greater than four.
So, that is basically what the concept of binary search tree is, right?
Okay, now, let's say, okay, so, are things clear so far? Are things clear so far?
Let's say, yeah, we can have repeated values, that's fine, don't confuse, don't get concerned about repeated values and all, that would be anywhere taken care of, right?
You can take an example, and you can take a look.
So, for example, if there was an extra four, instead of a six, or let's instead of a five, this four would have been here, right?
So, it works, like that way.
Okay, what is the other thing which I want to cover?
## [07:30]
By the way, are things clear, or do you have any doubts so far?
Let me store it back to the original condition so that things are clear.
Cool, so this is very, basically, okay, now, we look at, there's an important problem, that is, how can you insert in a binary search tree, right?
So, insertion is pretty simple.
For example, let's say, you're given some random, so, this is like, basically, you know, I know, so, if you have the DSA coursework in your college,
often, teachers would give you this two-month question, where they would give you a random set of, a tree in a random form.
For example, they would give you a tree like, you know, two, three, five, one, eight, six, and something like that, and they would ask you to, you know, form a binary search tree out of it.
## [08:00]
So, what you would do is, maybe you would take this first as the root, two, and then you see, okay, three is greater than two, so, three would go here, then you have five, so, you will see, okay, two is greater, so, five, five is greater than two.
So, just try to understand how am I creating this binary search tree out of this tree, right?
So, let's say this is a tree, right?
This is the tree that you've been given.
So, you'll be, okay, so, I might not have discussed this, but tree can also be represented as an array, right?
So, let's say, this is basically the tree, right?
And the elements are coming one by one, okay?
So, two is coming first, then three is coming first, then five is coming, then next answer, and so on, right?
So, now you have to create a binary search tree considering that this is the insertion order according to the order of the array.
## [08:30]
So, two is coming first, so, therefore, you will make the two as root, right?
Now, three comes.
So, where would you insert three?
You would insert three to the right of two because three is greater than two, because they're trying to form a BST here.
Now, five comes, right?
So, when five comes, you see, two, five is, five will lie to the left of two because it is greater than two, then five, then comes three.
So, three, five will go to the right of three, so, two, three, five, right?
Now, one comes.
One will directly go here because one is to the left of two, one is going to be, one is less than two, so it is directly going to be at the left of two.
Now, let's take this interesting, now, instead of four, let's keep, instead of eight, let's make it four, just to make things a bit interesting, right?
So, now four comes.
Four is greater than two, right?
## [09:00]
So, it will go here, it will come here.
Let me take two point five, just to prove my point, okay?
So, two point five is greater than two, okay?
Very fair enough.
Now, it comes to three, so, two point five is lesser than three, right?
So, two point five will go here, okay?
And now, let's say six comes, so, six is greater than two, so, it will come here, six is greater than three, so, it will come here, six is greater than five, so, it will be ultimately inserted here.
So, this is how you would create a binary search tree.
So, basically, it will start from the root and it will check, okay, if the element is greater than the current element, I will go to its right and the element is lesser than the current element, I will try to place it to my left.
## [09:30]
So, this is how you will form a binary search tree, because always remember, the basic concept of binary search tree is that if the element is greater than root dot val, greater or greater than equals to, if someone was asking about the equality concept, right?
So, for equal elements, you can choose to either put it in the right or left, but normally, generally, we put it on the right, but it's up to you.
So, if it is greater than equals to a root dot val, put the element, put the element at the right subtree, okay?
Else, if it is lesser, if the element is lesser than the root dot val, put the element into the left subtree, that's it, cool?
Are things here?
## [10:00]
So far, this is the basics of binary search tree.
Cool.
So, now, if this is clear, I will give you a homework, this is this I am not going to solve, insert an element in a binary search.
Write the code for this.
If you can't let me know, but this is going to be a straightforward code, and this is not even asked if you set up.
But still, that's the reason you are not going to write the code here, but the logic you understand, right?
So, its logic is very simple.
If it is greater than the root, code is right.
If it is less than the root, code is right.
If it is less than the root, code is right.
You can solve it, I guess.
Just write the code, face any issues, let me know.
We will solve it in the next class, okay?
Similarly, you are able to write for the insert.
Delete is going to be slightly tricky.
Delete an element in a VST is slightly tricky, but okay, we don't need to write it yet.
## [10:30]
We will see in tomorrow's class, right?
Okay?
For delete to happen, we have to see some other property, which we are going to learn in today's class itself.
Okay, so just forget about delete, forget about delete.
Just focus on this, right?
This is your homework.
Insert an element in a VST, right?
This is something you can write.
I have already given in the logic.
Now, if things are very, very clear to you, let's now try to focus on our first problem of today's class,
because I normally don't like to teach a lot of theory, or throw out a lot of theory,
and I always try to solve problems so that things are entertaining.
So, now, the problem that you have to solve is that you are given a binary tree, right?
You are given a binary tree.
## [11:00]
Again, from now on, since that you have learned binary trees, binary search trees, always remember,
always remember that binary search tree has some special property,
and what is the special property that we already learned, right?
So, always remember, whenever you are given a tree question,
always make sure to understand whether it's a BST or just a binary tree.
A lot of students, a lot of students, what they do, the problem, the mistake that they make is,
they check a binary tree, and they see, I mean, they find a binary tree,
and they don't even ask interviewer the question whether it's a BST or not,
and they think that it's a BST and solve the problem accordingly,
and make up errors, or eventually when they understand that the error, the time is gone, right?
Or vice versa also happens.
Like, they, they, I mean, let's say the interviewer has specifically mentioned it's a BST,
## [11:30]
which means the BST has some certain property, but they consider the problem as a generalized binary tree.
They don't use the property of the BST, right?
So, I mean, these are the things we would learn, you would see, right?
But yeah, always remember, just a general tip, key, or a word of caution,
you always be very mindful of these things.
Okay, is this a BST?
Okay, then if this is a BST, I have to treat this problem in a BST way,
because BST has certain properties.
But if it's a binary tree, it's a general binary tree, then I cannot use those properties,
so I would treat the problem in a different way.
So, you know, these are the patterns that you have to vary.
Okay, now having said that, our first problem is, given a binary tree, given a binary tree,
again, I'm not saying it's a binary search tree.
## [12:00]
It's a binary tree.
Given a binary tree, you have to figure out, you have to figure out,
it's a very famous but an easy question that whether that three is a binary search tree or not.
Okay, before we solve this question, there is one thing which I missed telling you.
So, what is the advantage of a binary search tree?
What is the advantage of a binary search tree?
Why is binary search tree invented in the first place?
So, binary search tree makes searching an element efficient.
Makes searching an element efficient.
This is important.
Let's first try to focus on this, learn this for five minutes,
and then we will focus on the problem, right?
## [12:30]
So, binary search tree helps us to search an element efficiently.
Let's take a look at the binary tree.
If there is a simple binary tree, right?
It's not difficult to delete.
I mean, there is one problem that you need to solve.
When you understand that problem, delete will become easier, right?
There's a problem that you find is not a successor of a binary search tree,
which you are going to solve tomorrow, right?
So, once you solve that problem, I will keep the delete as homework.
Delete is going to be a cakewalk.
So, don't worry.
Nothing is difficult.
Don't have those prenonsive notions in your head.
This is difficult.
This is easy.
I mean, just treat a problem as a problem.
That's what I always tell it to you guys.
After solving the problem, you find something is difficult,
then it's a different thing.
Then that means this is something you can,
this is something you're finding hard to tackle.
So, you have to practice it again and again.
But when you have not done it before,
## [13:00]
don't have pre-consive notions, okay?
Okay, cool.
So, coming back.
So, let's say this is a binary tree, right?
This is a random binary tree, just a normal binary tree, right?
And this is something like very random, right?
I'm drawing a very random example, right?
And now, I'm asking you to find me,
or return me a node which has value 2, right?
Okay?
Binary trees are given as an array input.
We have already solved the code, right?
So, you see how the binary trees are given.
They are given as an input, as an array, right?
Okay.
Now, I think you're being asked to find,
or return the node,
return the node which has a value 2, right?
## [13:30]
So, basically, it's like a search.
So, basically, you're saying you search this node,
which has a value 2, and then return it.
Basically, it's a search, right?
So, now, how would you search this node?
What do you would do?
You would do any form of traversal, right?
You would either do an order, post order, pre-order,
or level order, any of the code traversals that you have learned, right?
That's what you're going to do.
And to do that, because you have to basically scan the entire tree,
because if you're not scanning the entire tree,
you won't be able to figure out that,
hey, where is that node, right?
Similarly, when we are searching for an element in an unsorted array,
we were getting, we were searching one element,
every element of the array linearly and then returning,
very similar to that.
So, therefore, the time complexity of that is O of N, right?
## [14:00]
But in case of a binary search tree,
this is clear, right?
For a binary tree, it is very similar to an unsorted array,
because the elements are in random order,
so you have to basically scan the entire tree,
very similar to what you were doing in an array,
in an unsorted array,
that you have to scan the entire array.
And the time complexity for that,
the worst-case time complexity for that is O of N, right?
Now, coming back,
if you have a binary search tree, right,
where you have a special property here,
you know that, let's say this was the tree, right?
4, 2, yeah.
So, let's say you have a very special property,
where you know that, hey,
if I have an element,
the element is greater than the root,
then the element is for sure going to lie to my right,
and if it is not,
it is for sure going to lie to my left.
Just exactly what we are doing for the array, right?
## [14:30]
I mean, if you compare this tree with this array,
right, whatever we are doing, right?
So, this is like whatever we are doing, right?
We are just taking the middle element,
and then we are trying to go to the left
because tree was lesser than 4,
then we are trying to go to the right
because tree was greater than 2, and so on.
That's what we are doing, right?
I don't tell you this,
but this is something that I have figured out,
and this is the better way of understanding things, right?
So, binary search tree
is basically the visual representation of binary search, right?
So, that's what, if you just see, okay,
what you are doing in that array,
you first search for 4,
you saw that 4 is, you know,
## [15:00]
3, so you are searching for 3, sorry.
So, you checked out the middle element,
which is 4, which is the root,
then you saw 3.
Oh, 3 is on the left of 4
because 3 is lesser than 4.
So, you came to 2, right?
So, you came to 2.
Just try to relate this to the example.
You came to 2, right?
And then what?
Then you saw 3 is not equal to 2,
so, you are sure that 3 is going to lie on the right.
So, you see, 3 went to the right,
and that's what exactly you are doing here.
You are going to the right.
Okay, right part.
And then you saw 3 is a middle element
and the 3 is equal to 3.
So, you just return this element.
So, therefore, you can see for a binary search tree,
when you have a property,
the property being that the element greater than the root
always lie to the right
and the element lesser than the root
always lie to the left, right?
In that scenario,
in that scenario,
## [15:30]
what you are doing ideally is,
when you are searching for an element 3,
and this is not equal to the root element
or the middle element,
you are saying practically,
that means 3 is lesser than 4,
that means my search space is reduced to this,
and I am completely excluding this right search space, right?
Similarly, when you see that 3 is greater than 2,
you are excluding this search space.
You are excluding one half of the search space,
and you are just incorporating,
and your search space is not reduced to the right search space.
So, therefore, at every instance,
you are reducing your search space,
and therefore your time complexity
comes down to O of log M from O of N.
So, remember,
whenever your array is unsorted,
your array is unsorted,
then time complexity is O of N
because you have to search for the array.
Similarly, for a binary tree,
## [16:00]
where all the elements can be in random fashion,
binary tree, okay?
The elements can be in random fashion,
then also searching an element is O of N.
But, whenever you have a sorted array,
then searching for an element is O of log M
because you can apply binary search on it.
Similarly,
for a binary search tree,
where the trees are in sorted fashion,
not sorted fashion,
but, I mean,
in the fashion which basically follows the property of binary search tree,
then the time complexity,
the search space,
the search element in binary search tree,
time complexity comes down to O of log M.
Right?
Make sense?
So, again, there is another homework for you.
Insert and search an element in a binary search tree.
These are very basic problems.
But, yeah.
So, now you understand that
why a binary search tree is important.
Binary search tree helps you to efficiently
## [16:30]
search for an element in a tree, right?
But, you can only do this,
you can only do this if it's a binary search tree.
You cannot do this in a binary tree.
Because, always remember,
in a binary tree,
like an unsolid array,
elements are in random fashion,
but in a binary search tree,
the elements are not in a random fashion,
and therefore you can search it in a log in time.
So, you can search an element in log in time,
and that is why,
this binary search tree,
there's this word search in it,
and that's exactly what it is,
that it helps to efficiently search for an element.
One last thing,
before we take a minute pause,
that, you know,
here,
here,
in this,
I just told you, right,
that binary search tree is going to be log of N.
This is because,
this is because,
you see,
## [17:00]
that the number of elements in the left subtree,
and the number of elements in the right subtree,
of four,
is kind of balanced.
Like, the number of elements,
you know,
to the left,
the number of elements to the right,
is kind of same.
That means,
both have a similar height.
Okay,
so that is why it is log in.
Right?
But, consider this example,
where you get a tree like this,
where you let's say,
this is an element,
this is basically your insertion order.
So, in this case,
if you try to create a binary search tree,
it will basically be like this.
binary search tree.
This is what you called a skewed binary search tree,
where,
the height of one part,
is greater, greater, greater,
than the height of the other part.
Right?
Now, let's say,
if you have to search for the element seven,
## [17:30]
in this type of binary search tree,
you know what will happen?
What will happen is,
you have to first check for one.
Okay, seven is greater than one,
then seven is greater than two,
seven is greater than three.
In this way,
you will reach all the way to seven,
and as a result,
you would end up performing a linear search itself.
So the problem,
in a skewed binary search tree is,
the time complexity is no more log in,
it is O of N.
Because,
see,
in a balanced binary search tree,
in a balanced binary search tree,
where the height was less,
right,
because both the,
both the,
like,
the left sub-trailments
and right sub-trailments are kind of equal.
So in a balanced binary search tree,
this,
this,
this is coming to be log in,
because the height of the tree was kind of log in,
right?
The height of the tree was log in.
And you see the complexity,
## [18:00]
the search complexity in a binary search tree
is dependent on its height of the tree.
Height of the tree is important,
right?
So in that case,
the height of the tree was log in,
so therefore,
your time complexity was coming out to your log in.
But in case of an unbalanced
binary search tree,
your height of the tree is itself o_n,
right?
Since your height of the tree is o_n,
your search complexity is no more log in,
it's o_n,
and therefore,
even if it's a binary search tree,
but since it's a skewed binary search tree,
your time complexity comes out to be o_n,
right?
Because now you have to sort,
search all elements.
Two,
so to get rid of this problem,
to get rid of this problem,
there is something called a balanced binary search tree,
or you can also,
there are avial trees,
## [18:30]
I mean,
you're not going to read about this,
even I don't know a couple of them,
because these are not really important,
but you can read about it.
I read about avial trees,
and I think read back too,
a couple of them as well.
So yeah,
there are a couple of these balanced binary search trees,
and primary job is,
what they do is,
they make the,
they maintain the balance of this binary search tree,
right?
So whenever there's an element getting inserted or deleted,
they ensure that the tree overall is balanced,
right?
That's what they do,
right?
So,
so now,
having said that,
so that's what they,
so that's what,
so that is why balanced binary search is very important,
and,
if you remember,
## [19:00]
in C++,
if you have ordered a map,
right?
or a map,
or a tree set,
right?
Tree set.
All these,
I told you,
right,
the keys are sorted.
I just was mentioning this the last day,
that in a tree map,
tree set,
ordered map in C++,
these,
the keys are sorted,
and the complexities of log in.
This is because they use a balanced binary search tree.
Even when I was talking,
I was explaining hash maps in one of the classes,
I don't know,
like cohort three batch might not have,
like attended it,
but I think cohort two people would remember it,
when I was talking about hash maps,
right?
And I was talking about buckets.
These are actually pointed to a balanced binary search tree,
## [19:30]
right?
So,
you don't have to really know the implementations as of now,
these are very complex,
right?
And they're not really asked.
But always remember,
the tree map, tree set,
all of them uses a balanced binary search tree,
not just a binary search tree,
use a balanced binary search tree,
just so that they ensure that the height of the binary search tree,
because what is happening?
In a tree map,
you're inserting the keys and deleting the keys.
Similarly for a tree set,
you're inserting the keys and deleting the keys,
right?
So therefore the height of the tree might get disbalanced,
right?
And if the height of the tree gets disbalanced,
it increases from O of login to O of N,
to search for that key.
Just imagine,
for a tree set,
what do you do?
When you check whether an element,
whether a tree set contains a particular element or not,
right?
Then what happens?
## [20:00]
You're basically searching for the element first
to check whether it contains or not,
right?
So then the problem reduces to searching for an element
in a binary search tree,
right?
And if the binary search tree is skewed,
then the time complexity won't be O of login,
right?
It would increase to O of N,
right?
And it's the number of elements.
That is why this tree map,
tree sets,
they all use a balanced binary search tree.
They ensure that the height of the tree is balanced,
right?
And therefore we,
though I mean,
this is something that you need to know,
to know working behind the scenes.
However,
you really don't need to worry from an interview perspective,
right?
For a balanced binary search tree,
but the concept is going to be important,
right?
Because, yeah.
So therefore you can understand that there is also a concept
of a balanced binary search tree that helps to keep your trees balanced
in case there's a lot of insertion and deletion,
## [20:30]
right?
So that you are able to perform in login time.
Now,
when it comes to solving interview problems related to binary search trees,
right?
There,
we would just be given a tree.
I mean,
just be given a balanced binary search tree,
right?
So there would be no insertion or deletion over there,
therefore we don't need to worry.
Okay.
The tree is balanced or not.
So we only need to use the property of balanced binary search tree,
binary search tree,
and we need to solve the problem.
And we will know for a matter of fact,
it is going to be O of login,
right?
In case where there's an insertion and deletion,
and we need to use a balanced binary search tree,
then we can go for a tree map,
then we can go for a tree set,
or whatever is it,
because these are inbuilt balanced binary search trees,
right?
In case,
## [21:00]
you can also go for an ordered map,
or a set,
or a multi-set in C++,
right?
Cool.
Lot of things,
lot of theory.
Let's take a poll now.
Okay.
Cool.
Now, let's try to understand this question,
that whether a tree is a balanced binary search tree or not,
right?
## [21:30]
Okay.
So let's take,
let's take this example.
Which example?
Okay.
Validated binary search tree is the problem name,
lead code.
We're not going to solve the problem in code editor,
because it's an easy,
you know,
it's an easy code.
So I'll just write it down in iPad,
but I'll let me explain it.
Okay.
But yeah,
the problem list is 90,
the problem number is 98,
validated binary search tree,
asked in companies like Microsoft,
Amazon,
but this is an easier,
this is an easier version.
Like if you're asked this question,
consider yourself very lucky.
If you're asked these questions in these companies,
because there are very hard questions like this.
Okay.
Cool.
So let's take one more example.
## [22:00]
Five,
one,
four,
three,
and six.
Is this a binary search tree?
Okay.
So we have five as the root,
no issues.
One,
two,
three,
three,
one,
two,
one,
two,
three,
five,
one,
four,
three,
and six.
Okay.
So we have five as the root,
no issues.
One,
two,
three,
to the left of five.
## [22:30]
Fair enough.
Four to the right of five.
Fair enough.
Not fair enough.
Okay.
Not fair enough because four should have idly been here.
Four should have idly been here because four is lesser than five.
So therefore this is not a valid binary search tree.
Let us take one more example.
So that things were clear.
The other example being this one.
Okay.
Let us take one more example as in just to be a bit clear.
Okay.
So let us say he,
this is six.
Okay.
And this is three.
Yeah.
And this is 60 something.
Okay.
So let's say this is the example.
## [23:00]
Now,
let's start again.
Let's start again.
So we have five.
Cool.
Fair enough.
No issues.
One element.
That's anywhere valid binary search tree.
And now we have one to the left of five.
Fair enough.
We have six to the left of,
to the right of five.
That is also fine.
No issues with that.
Now we have three.
Okay.
The left of six.
So it's fine.
And 60 is to the right of six.
So it is fine.
So it's a valid binary search tree.
But hang on.
You missed one thing.
Three for this particular element.
It's true that it is lesser than the root.
So it is lesser than its parent.
So therefore it's lying to the left of its parent.
It is lying to the left of six.
Fair enough.
## [23:30]
No issues.
But also try to see this,
that three is on the right sub tree of its ancestor.
That is five.
But ideally three shouldn't have been here.
Three shouldn't have been in the right sub tree in the first place.
Because consider if you're trying to find three in this tree,
what do you do?
You would go to its root.
You would see three is not equal to five.
So three is less than five.
So we try to go and search in the left sub tree.
Right?
So that means what?
People would expect three to be in the left sub tree,
not the right sub tree.
So that is why it is very important that three should not lie.
Three should not lie in the right sub tree,
because three is lesser than its ancestor.
So what I'm trying to say is,
if you just check,
## [24:00]
if you just check that whether a particular element is,
it's lesser than the parent,
then it should be in the left.
If it's better than the parent,
it should be on the right.
If you just do this comparison based on the,
with its parent,
then you're definitely going to get a wrong answer.
And that's why I showed you this example.
Right?
Because people normally would make this issue,
like make this mistake that,
you know,
they would check with the parent.
Like if,
if,
you know,
if they,
if you find that it's,
you know,
if they make the comparison with the parent,
and they try to derive the answer from that,
it is not always going to give you the right answer,
because this is this problem.
This is this example,
you know,
exactly that proves exactly that.
Therefore,
therefore,
## [24:30]
how are you going to check that?
How are you going to check the validity of the speed,
whether it's a binary search tree,
it's a valid binary search tree or not?
Cool.
Let's,
okay.
So just checking with the root and parent,
would that work?
So this is another test case,
where,
let's say,
this is not the root.
And let's say this is five.
Right?
So let's say,
this is four.
Okay.
So this is good.
This is four.
Okay.
Not even four.
They have to formulate a test case in that scenario.
We're just trying to prove.
Okay.
Not to come off with test cases.
So let's say this is 15.
Let me take a bigger number,
100.
Okay.
## [25:00]
And this isn't 20 something.
And this is 50.
And let's say this is,
okay.
Let's say there is another,
something called 200.
Okay.
that consider this.
Okay.
So,
yeah.
So in this case also,
okay.
I'm trying to formulate this.
Okay.
We'll see.
We'll see.
Instead of like me wasting time and trying to formulate a test case.
But yeah,
what you're saying,
that's,
that's not going to like,
I mean,
it's true.
What you like,
what would be the comparison?
## [25:30]
Like,
so basically what you have to ideally do is you have to.
So,
you know what?
Okay.
Let me draw a tree.
Let me draw a tree and explain it.
So that would be easy.
So let me get an example.
13,
10,
15,
14,
17,
16.
Okay.
9,
8,
and 12.
Okay.
It looks like a valid binary search tree.
13,
15,
17,
16.
It's fine.
14.
Yeah.
So all the elements are right.
And 10,
## [26:00]
12,
7,
9,
8.
It looks like a valid binary search tree.
No,
it's not.
See this example.
Oh,
no,
it's a valid binary search tree.
Yeah.
Cool.
But if,
if there was a six.
Yeah.
Now I got,
now I have the example,
right?
For you.
So we're asking me if I just check with the root.
Right.
But still it's not a valid binary search tree.
Because six should have been ideally here.
Not here.
Because six is lesser than seven.
So therefore,
therefore you have to check with all the ancestors.
You have to check with all the ancestors,
which is not a good thing.
## [26:30]
Which is not a good thing.
I mean,
that will increase the time complexity.
If you search,
so basically you know what is happening.
But every root,
whatever you have to go upwards.
First of all,
you don't have a parent pointer.
That's the first problem.
You don't have a parent pointer.
You know,
like we saw that in history.
We saw that in history class.
You don't have a parent pointer.
Second problem is,
you have to go up all the way.
Right.
Whether they are greater or lesser than all the elements.
And it's going to make things very complex.
Right.
But this problem is not that complex.
This problem is not that complex.
It's easy.
Right.
It's only one thing you have to figure out.
Right.
It's only one thing you have to figure out.
And that will make the problem very easy.
See,
## [27:00]
for every node,
if I can figure out the permissible range
within which this node can lie.
Right.
Then we are done.
Now what do I mean by this?
What I mean is,
when I have 13.
Right.
So what is the range within 13 can lie?
Just 13.
No other element.
It is minus infinity.
Or integer the mean value.
To integer the max value.
Right.
And 13 can lie within this.
Fair enough.
Because, you know,
13 is literally the root.
So it's the first element.
So first element.
If it's only one element,
it's always the value in binary search.
Right.
## [27:30]
It's only one element.
Right.
Now,
what is the permissible range?
What is the permissible range?
What is the permissible range for this particular node
that lies just to the left of 13?
That lies just to the left of 13.
Can I say it's minus infinity to 13?
Right.
With an open...
Okay.
I'm not sure whether this can...
There's one inclusive bracket and non-exclusive bracket.
I think this is...
If I remember it correctly,
this is the exclusive one.
Like 13 is not included.
Right.
So what I'm trying to say is...
Okay.
Let me simplify it.
Let me simplify it.
This is actually what I mean to say is minus infinity to 12.
This is the range.
## [28:00]
Right.
But I think this is the...
So there are two brackets.
But yeah.
I think this is...
This one is exclusive.
That means the upper range is not exclusive.
Right.
So that means minus infinity to 12.
Right.
This is the permissible range for this node.
Right.
What is the permissible range for this node?
The permissible range for this node is going to be 14 to infinity.
Right.
14 to infinity.
So 15 must lie between 14 to infinity.
Right.
Now.
For this node, what is going to be the range?
Permissible range.
The permissible range is still going to be minus infinity to 10.
Exclusive.
Right.
Similarly, for this,
## [28:30]
it is going to be...
It is going to be...
What?
It is going to be...
10.
It is going to be 10 as this.
10 and...
7 ka right.
So it is 8.
So 9 can lie between 8 and 10.
Right.
This is the range.
Right.
Similarly, this is going to be...
Because it's on the right.
Right.
Similarly, for this node, it is going to be...
It can lie between 8 and 10.
So it is to the left of 9.
So 9 will come here.
So it has to be lesser than 9.
And the left limit will be equal to here.
Right.
So the permissible range will be between 8 to 9.
So it can only be 8.
Right.
Cool.
Because for 14, it's going to be...
## [29:00]
It's less than 15.
So 15 would be the upper limit.
It has to be lesser than 15.
And this will be...
The lower limit will be as it is.
Right.
The lower limit will exactly this.
But this exactly...
The 15...
It has to be greater than 15.
So it has to be 16.
Till whatever limit it has got here.
So 16 to infinity.
Right.
Now it is to the left.
So left means it is lesser than 17.
That is not exclusive.
That is exclusive 17.
And the starting limit is exactly going to the same.
Right.
So now if I have to...
So if I now have the ranges.
If I now have the ranges for each of these nodes.
If I have the ranges for each of these nodes.
I can just simply check that whether each of these node values lies in this range.
That whether that number...
## [29:30]
Whether the number's value is greater than this lower value...
A lower element.
And it is less than this element.
That's it.
That's it.
I'm done.
So now...
How do I define the range?
Right.
So the range is going to be...
For left...
For left...
The range is going to be...
The...
The...
Left...
Range...
Of node...
The...
Node.val...
Right.
Node.val...
And the right range is going to be...
The...
Right range of the node as a starting...
No, sorry.
Not the right range.
It is going to be the value of the node itself.
The node.value.
## [30:00]
And the right range of the node.val.
Right.
The left is going to be the left range because...
The left range is going to be similar.
But it cannot be greater than node.val.
So for its left node.val.
So for its left node, the range is going to be the...
The right range of the node.
The right range of the node.
Right.
The right range of the node.val.
Right.
The right range is going to be similar.
But it cannot be greater than node.val.
So therefore node.val is going to be the upper limit range.
And for right...
For right...
It cannot be lesser than node.val.
It has to be greater than node.val.
That is why node.val is the lower limit range.
And the upper limit range remains the same as the node.val.
Right.
So now if I have to write the code...
If I have to write the code...
Public boolean.
The code is very simple.
Public boolean.
It is valid.
## [30:30]
BST.
Right.
And we would be given three things.
Three node node.
The upper limit.
Right.
We will call it long L.
And we will call it long R.
Or LU.
Whatever is it.
Like upper limit.
Low limit.
Right.
So now the first thing.
Edge case.
If the node.
Is equals to null.
That means we have reached the end of the tree.
Right.
That means no violations were found.
So we will just return true.
Anyway, just think like this.
Now if it is an empty tree.
If there is nothing in the tree.
Then anyway it is a valid value substitute.
It is an empty tree.
It is not violating any concerns.
It is not violating any rules.
Right.
First of all.
## [31:00]
Weather.
Weather.
Three things.
First thing is.
If nodes value.
Nodes value.
Lies within.
The range.
That.
The permissible range.
Second thing is.
Left subtree.
Of the node.
Because if the nodes value just lies in the range.
Doesn't mean it is a valid value search tree.
Right.
There are other two conditions that needs to be met.
The other two conditions are.
The left subtree of the node.
Also needs to be a valid BST.
And the right subtree.
The right subtree of the node.
Also needs to be a valid BST.
So all these three conditions.
Has to be in unison.
For that.
We can say.
That the tree is a valid BST tree.
## [31:30]
Right.
So what we'll do is.
The first condition is.
The nodes value lies in the range.
So for that.
What we'll do is.
We'll check.
If E dot value.
Is.
E dot value.
Is greater than L.
Right.
And E dot value.
Less than R.
Right.
So if they lie within this particular range.
Then.
This condition is true.
Now we have to also check.
Whether.
Left subtree of the node.
Is a valid BST.
Or not.
And for that.
What we'll do is.
And.
Is valid BST.
This would be reduced.
Right.
So this would be reduced.
To this corresponding values.
## [32:00]
Where.
The left value is going to be.
Your.
L.
I mean.
The left value is going to remain the same.
But the right value is going to be the node value itself.
Right.
Because it has to be lesser than the node.
Current node value.
Right.
So this is like.
I mean.
Okay.
It's a bit hard to write off it on the screen.
So let's make me name this node.
Okay.
And.
Now this is done.
We have to take this.
Take this.
Now we have to also check for the right.
So is valid.
BST.
For the right.
And what would be the.
Range for the right.
It will be.
For the left.
It is going to be a dot value.
## [32:30]
Because it has to be greater.
Than the right dot value.
And R.
Right.
A dot value.
Right.
And.
That's it.
That's it.
Okay.
So.
To check whether a node is a valid BST or not.
First.
I mean.
This is the edge case.
This is an easy case.
That's fine.
I have to check three things.
One.
Whether that particular node value rise in the range.
And whether your left sub 3 is a balanced value.
Is a minus of 3.
And your right sub 3 is a balanced value.
If all of these three conditions are met.
Your.
I mean.
It's a minus of 3.
Okay.
Doads.
What's wrong guys.
## [33:00]
In the chat.
Why are you guys.
Why are you guys fighting.
Okay.
Everything good.
Okay.
Okay.
Everything good.
Okay.
Let's take a quick poll.
Hmm.
Okay.
It's a good question.
So the element repeats.
In this question.
I think.
I consider the element is not repeating.
So in that case.
What you can do is.
As I told you.
Right.
You can consider that the element can be.
Like normally what I do is.
Or I've generally seen people doing is.
They put the duplicate element to the right.
You can also put the left.
But you can also.
Generally put it to the right.
So in that case.
## [33:30]
You would update this.
You would update this.
You would update this.
You would update this.
Okay.
Okay.
Okay.
You would update this.
You would update this.
Right.
And you would also update this condition.
So in that case.
It should be basically.
Like.
This, this variety condition.
Which changes.
We're putting this to the right.
Okay.
So then.
You would update this.
Like a dot.
Val.
Can be greater than equals.
Well.
But it has to be less than that.
Depends.
Right.
Because there you would be passing that.
Think like this.
So if it's a valid BC.
## [34:00]
Right.
Clear.
What is.
What do you mean by the second return.
Second return is basically.
Nothing.
Okay.
Let me just first clear this code out.
Yeah.
So.
Second and third.
Don't think like this.
Okay.
Just think.
There are three things we are checking.
One.
One.
Is this part.
What is this part.
Checking whether this node value.
Nodes value.
Lies within a particular range.
Number one.
Second.
Second is.
Just updating your.
Just updating your range.
That's it.
For the left subtree.
Your range will be updated.
## [34:30]
And that's what you're doing.
Right.
And the range will be from L2.
Your current nodes value.
And then you're checking for the right subtree.
Pass the node dot right.
And you're updating the values.
The range values for your right subtree.
And what is going to be the range values for the right subtree.
It's going to be your current nodes value.
To your right.
To your right range.
Whatever you have.
Right.
Just practice this one more time.
Things would be clear.
Right.
Or maybe take an example.
Things would be clear.
It's not a very tough problem.
You're dealing with ranges.
That's it.
Pass on the ranges to every node.
So that to check.
Whether these nodes.
Are within a particular.
In a particular range.
And also.
You propagate the ranges.
To your subtree.
## [35:00]
And checking.
Whether they are also valid.
Sessions.
Recordings are available within one day.
Which session is not uploaded?
Let me know.
As far as my understanding.
As my knowledge goes.
Quicksword and freeze one are not uploaded.
Freeze one.
Yeah.
I told you.
Because freeze three.
Trees three is this class.
Right.
Trees one.
Trees two.
Binary trees one.
Binary trees two.
Okay.
Trees three is yesterday's class.
Okay.
## [35:30]
Trees three is not uploaded.
Yeah.
Okay.
I will let them know.
Trees three is Binary trees two.
That is yesterday's class.
So let me.
I'm just sending it right away.
Not right away.
I mean asking them to upload.
Because I don't take.
Upload trees three.
Actually.
They would upload it.
They would upload it.
They would upload it.
Don't worry.
So trees two.
Trees two is.
Binary trees one.
Okay.
And trees three is binary trees two.
And we have a tree.
We had a trees one class.
Which is not a very long class.
It was just for an hour or so.
Where we just discussed.
What are trees.
And what are binary trees.
And how to.
## [36:00]
The four ways of traversing a binary tree.
That is in order post order.
And that's it.
But it's fine.
Even if you have missed that.
The recording is not there.
I'm sorry for that.
There was some issue.
From someone's end.
I'm not sure.
But that's fine.
Like you can live without it.
That is not going to be a big thing.
Don't worry about it.
Just follow the class.
If there's anything you are.
Like finding tough to follow.
Then let me know.
And there's another lecture which is missing.
That is quick sort.
This is a point of concern.
But we will see that about later.
This is just a topic in unison.
So we will see what we can do about it.
If needed we will again.
I will record it offline.
And you know.
Teach it for you.
We will see that.
No, no, no.
Depends.
## [36:30]
Normally they don't.
We will see one of those.
As well.
In today's class.
If you have time.
Cool.
Is this thing clear?
All good.
We can move on to the next question.
Right.
So let's move on to the next question.
Okay.
So.
In this question.
In this question.
We are going to.
Learn an important property.
Very, very important property of my research.
Some of you are.
Some of you already know it.
But yeah.
We have for the sake of the class.
We have to read.
So.
This.
I don't know how many of you remember.
The two sum problem.
Where we.
## [37:00]
You know.
So basically.
Where we said that.
If an array is sorted.
Right.
That array is sorted.
We can use the concept of two pointers.
To find out.
To find out.
Whether the.
Like the two sum.
Right.
I mean.
Whether there is.
There are two pairs.
Which sum up to a given element.
Hash maps.
And all these things.
Right.
Long back.
And the quote.
Two people would definitely remember this.
So this is.
This problem is very similar to that.
But it's like two sum.
Where the input is a BST.
The problem number is 653.
Lead code 653.
You can go and check it out.
It's an easy problem.
## [37:30]
Asked in companies like.
Meta.
Microsoft.
Samsung.
But not very frequently.
Because I feel it's a very easy problem.
So again.
Consider yourself lucky.
A lot of companies.
A lot of companies are going to sit for.
So this problem is something that is being asked.
Right.
One of my friend got asked this question in Goldman Sachs.
So.
Lead code 653.
To sum.
Input 4.
Where input is a BST.
Right.
So.
This problem says.
That.
You know.
Given a root of a binary search tree.
Let's say that this is a binary search tree.
Again.
This is a binary search tree.
Okay.
Because input is a BST.
I'm just drawing an example from the lead code.
And you're given a root of a binary search tree.
## [38:00]
And an integer key.
That's it.
Now return true.
If there exists a pair.
Or if there exist two elements in the binary search tree.
Such that the sum is equal to K.
Or false.
Otherwise.
Right.
So.
What it is trying to say is.
That.
You know.
You have this binary search tree.
Right.
And you have to return two elements.
Such that.
Such that.
There are the two elements.
Sum up to a given value that is K.
So in this case.
Let's say K is 9.
So you can see that.
You can sum up.
This element.
Because this sums up to 9.
K is something different.
Let's say 28.
Then it would be a false.
## [38:30]
Because there is no elements.
Which sums up to 28.
Right.
So basically you have to say.
Okay.
If there's any element.
If there's any element.
That sums up to.
If there's any two elements.
That sums up to a given value that is K.
Right.
Then.
Then.
Then you have to return true.
Else return false.
Right.
So.
The brute force you are solving the problem is.
Just.
Just.
Flattening this tree into an array.
Take this tree into an array.
By doing any order.
By any traversal.
Be it a BFS.
In order.
To have this tree into an array.
For example.
If I just do a level order traversal.
So my tree would look like this.
## [39:00]
Right.
My tree would look like this.
Okay.
If I do a level order traversal.
So once I do a level order traversal.
Once I have this into an array.
Right.
Then my sum.
Then my problem.
Converts into a two sum problem.
Which we have already solved.
Then the problem becomes easy.
Okay.
Now.
Let us try.
To.
Do all sorts of traversal.
To this problem.
Right.
All sorts of traversal.
Once.
One is level order traversal.
But if it's a level order traversal.
I mean.
Okay.
It's fine.
But let's see other traversals.
Left.
Right.
I think this is the root level order.
## [39:30]
Pre-order traversal.
Right.
So it is also a bit.
Like.
Of no use.
Looks like it is of no use.
Because.
Yeah.
It's random.
Right.
Let's look at.
In order traversal next.
Right.
So in order traversal is going to be.
Two.
Four.
Three.
Five.
And then.
Left.
Two.
Three.
Four.
Five.
Six.
Seven.
Can you see.
Can you see.
Any pattern here.
When I draw this.
## [40:00]
View this.
In order traversal.
Anything that you can see.
Which was not present in the level order.
The pre-order traversal.
Or the post-order traversal.
If I draw it.
Yes.
Sorted.
Sorted.
So whenever.
Always remember.
An in order traversal.
In a binary search tree.
Is always sorted.
Just.
Just get it into a head.
You should never forget it.
In order traversal.
Of a binary search tree.
Is always sorted.
And that's where its beauty lies.
Right.
So now.
So now.
Therefore.
Therefore.
What you have to do.
For this particular problem.
Is fairly simple.
## [40:30]
Just perform an in order traversal.
Just perform an in order traversal.
Just perform an in order traversal.
Of this area.
Sorry.
Of this tree.
And keep it into an array.
Right.
Just perform an in order traversal.
And keep it into an array.
Right.
Right.
And once you have an array.
Just perform.
The two sum.
Problem.
Where you basically keep.
Two pointers.
And you get.
And you know that problem.
Right.
I mean.
That problem is.
We've already done that.
Can someone paste that problem.
In chat.
Because I don't have it in handy.
But it would be useful for people who don't have it in handy.
Right.
So basically you don't have to do anything.
Right.
You have to do an in order traversal.
And just store it in the array.
Right.
Again.
I'm not going to write the code for this.
Because it's going to be fairly simple.
## [41:00]
Just do nothing.
Just perform an in order traversal.
And keep it into an array.
Right.
And once you have an array.
Just perform an in order traversal.
And keep it into an array.
Right.
And once you have an array.
Just perform an in order traversal.
And keep it into an array.
Right.
And once you have an array.
Just perform the two sum.
Problem.
Where you basically keep two pointers.
And you get.
And you know that problem.
Right.
I mean.
That problem is.
We've already done that.
Right.
Can someone paste that problem in chat.
Because I don't have it in handy.
In order traversal of the array.
Into an array form.
Right.
And then in that array.
Just use the two pointers.
## [41:30]
That I've already taught you.
To solve this problem.
And basically it's the same problem.
Once you have it in an array.
Then it's very easy.
Right.
Then it's nothing.
Right.
But the reason I chose.
To choose this problem.
Is to show you.
In a binary search tree.
In order traversal.
Is always going to be an element.
In solid form.
And how you can leverage this property.
To solve a couple of problems.
Right.
Cool.
In order traversal.
To validate binary search tree.
Okay.
I've never tried it.
But I personally feel.
What if.
By chance.
What if.
By chance.
That tree is not balanced.
## [42:00]
That tree is not a binary search tree.
But.
Okay.
I'm trying to think of a case.
Where.
You know.
If the binary search tree.
Is.
By chance.
Sorted in its in order fashion.
Right.
So.
It is going to be a case of a.
False positive.
That's what I'm thinking.
I mean.
You can think about it.
But I don't have the.
Answer.
Concrete answer for this.
I have to check.
I mean.
The only concern that I have is.
What if.
Yeah.
If it's in.
Unsorted fashion.
Then the first year.
You will never get false negatives.
Because.
If it's an unsorted fashion.
Then the first year.
## [42:30]
It's going to be.
Not.
It's going to be an invalid binary search tree.
Can you still say the.
Valid binary search tree.
Can you still say that.
Something else.
But I think.
Yeah.
You should be correct.
Yeah.
I think.
You know.
It should be correct.
I'm 99.9% sure that.
It is going to be a valid binary search tree.
So yeah.
You can.
You can try it out.
And let me know.
Okay.
Yeah.
Actually.
This will work.
Yeah.
Right.
This will.
Right.
This will also.
This will also work.
## [43:00]
So you can also.
Instead of the range.
This will work.
Guys.
Whatever concerns you have with classes.
Genetic period doubts.
Yeah.
So.
Like.
There's always a buffer.
Right.
At the start beginning of the class.
And at the end of the class.
I always keep five minutes.
So try to discuss.
That.
If there's any recording not being uploaded.
Or you want to know the syllabus.
Or whatever has been done.
We'll discuss during that.
Otherwise the flow gets broken.
And if you have any other generic doubts.
Career related or anything.
You can reach out to me on my Instagram.
And I will try to cater to you.
If I don't reply to direct me.
Just try to.
I run a Q&A session every weekend.
So you can just.
Post your questions on that.
## [43:30]
Cool.
Because.
You know.
If you ask random questions like this.
Suddenly.
Which is not related to the problem of the class.
And the flow gets a bit.
Broken.
Or disrupted.
Cool.
Okay.
So are we good so far?
Are we good so far?
Can we move on to the next question?
Can we move on to the next question?
What is the next question?
Can we solve this question?
Can we solve this question first?
And then if we have time.
We'll solve the other question.
This is a nice question.
This is actually the first.
Medium, medium, hard problem.
Okay.
Cool.
92% says yes.
Which is good.
So now.
## [44:00]
Let's move on to the next problem.
Lead code 99 problem.
This is a very nice problem.
This is not.
This is not an easy problem as well.
This is something that you can actually get asked.
Lead code 99.
Recover binary search tree.
Okay.
So again the root of a binary search tree.
Right.
Which is like.
Obviously old becomes the root.
Where the values of exactly two nodes of the trees were swapped by mistake.
Okay.
So it is saying.
There was a binary search tree.
But the values of the two nodes were swapped by mistake.
So it is saying.
There was a binary search tree.
But the values of the two nodes were swapped by mistake.
So it is still a binary search tree.
But just the two nodes were swapped.
Making it an invalid binary search tree.
Right.
So now.
You have to figure out.
Those two nodes.
You have to figure out those two nodes.
Not figure out.
## [44:30]
Don't just figure out.
But also swap the values of the two nodes.
So that it again results in a valid binary search tree.
Okay.
So let me see.
If I can grab some examples for you.
Do I have an example.
Let me check.
Grab an example.
Okay.
So.
There is one example.
10, 5, 8, 2, 20.
So this is like.
Almost valid binary search tree.
But there were two nodes that were swapped.
And those two nodes being 20 and 8.
Right.
So if you now swap these 20 and 8.
This is not an.
This is an invalid binary search tree.
Because it is invalid binary search tree.
Because you see.
20 should have been on the right of 10.
And if you now swap these 20 and 8.
This is not an invalid binary search tree.
Because it is invalid binary search tree.
Because you see.
## [45:00]
And 8 should have been on the left of 10.
Right.
So if you just now swap 20 and 8.
So you will get.
A valid binary search tree.
Right.
So this is one example.
So basically you have to figure out these two nodes.
Right.
Basically you have to figure out these two nodes.
Which are incorrect.
Which are swapped.
Among each other.
And then you have to swap the values.
And that will give you.
Then that will recover.
The binary search tree.
For you.
Right.
So there is a question.
You guys have understood the question.
Have you guys understood the question.
Cool.
Yeah.
Right.
Use in order traversal.
## [45:30]
So that's going to be the first thing.
So what we can do is.
What we can do is.
We can just use an in order traversal.
And keep that in an array.
Right.
We can just do an in order traversal.
And keep that in an array.
So this would be 2, 5, 20, 10, 8.
Right.
Keep that in an array.
Right.
Now.
What we can do is.
Now what we can do is.
Basically.
We can sort it.
We can simply sort it.
Right.
Now once we sort it.
We will get.
2, 5, 8, 10, 20.
And now when we have the sorted array.
From the array.
We can again try to make the BST.
Fair enough.
Right.
This will get us the BST.
Right.
## [46:00]
From an array.
You know how to make a B3.
Right.
A BST.
The problem is.
That.
Not only you are taking an extra space.
To keep that array.
To me.
To keep.
Like to perform the in order traversal.
And storing an array.
That's fine.
There's an extra space involved.
Of when that's fine.
But you're sorting this entirely.
Just because of the fact.
Only two elements.
Only two elements.
Only two elements.
Only two elements.
You're ending up.
Sorting the entire array.
And your complexity will increase to.
O of n log.
Which is very bad.
So you get this array.
Sort it.
And then form the BST.
Right.
## [46:30]
But with this approach.
The problem is.
That you are increasing the time complexity.
To O of n log n.
So.
Therefore sorting is definitely not an option.
Sorting is definitely not an option.
And then we have to see.
That you know.
What else can we do.
This is something we cannot do.
Because this is increasing our time.
Okay.
So.
Then how can we figure out.
Which are the two values.
That we're being sorted.
Right.
So let's take this example.
Let's take this example.
Just a second.
Just give me one second.
I'm getting a call.
I'm sorry.
Okay.
Cool.
So.
## [47:00]
Okay.
So.
See.
Let's consider.
We have done an in-order reversal.
And we have kept it right.
And the array looks like this.
Right.
So.
Two.
Five.
Twenty.
Ten.
Eight.
Right.
Two.
Five.
Twenty.
Ten.
Eight.
Two.
Five.
Twenty.
Ten.
Eight.
Now.
This is an almost sort of fashion.
The only thing.
The only thing.
The only problem is that only two elements are being swapped.
That's it.
Consider an array.
Now.
Forget about binary search trees.
Forget about trees.
## [47:30]
Everything.
This problem is now converted into an array problem.
Just think like that.
Okay.
Because I've done the in-order traversal.
And you have kept it in an array.
Right.
I've done the in-order traversal of the BST.
And you have kept it in an array.
Right.
And now the problem is reduced to.
That hey.
You are given an almost sorted array.
Right.
Just that the two elements are swapped.
To destroy or disrupt the order of the array.
The sorted order of the array.
So.
How would you deal with this.
Okay.
So.
Now.
Again.
The reason this problem is important.
Because this is not only a binary search tree problem.
The interviewer can also give you just an array.
And say hey.
This can also be a problem in itself.
Right.
Hey.
There's an almost sorted array.
## [48:00]
The two elements are solved.
Define me the two elements that are solved.
And turn the array into a small fashion.
So.
This can also be a problem in itself.
Right.
So.
Now.
For this.
There are two cases.
First of all.
Let's try to understand.
Since this array is almost sorted.
Can I say.
The previous element is always going to be lesser than.
My next element.
Or the current element.
Right.
And whenever.
Whenever this is violated.
Because this is a property of an array.
Right.
A sorted array.
Right.
And whenever there's a violation of this.
We can say.
Okay.
The two elements are potential elements.
You know.
Potential elements.
Which were swapped.
## [48:30]
Right.
So.
Here.
Two cases might arise.
Two cases might arise.
The adjacent elements.
Were swapped.
We'll see both the cases by the way.
And.
The non-adjacent elements were swapped.
Okay.
So.
In this case.
We are going to look at.
First.
Case two.
Right.
Where.
Twenty and eight.
Were swapped.
Right.
Okay.
Let's first look at this case.
Let's first look at this case.
Let's take an array.
Two.
Five.
First.
Let's have the adjacent elements.
Right.
## [49:00]
So.
Let's say seven and five.
Let's say this is solid.
Okay.
So.
Let's say this is the.
There was a BST.
Whose in order traversal looks like this.
So.
Forget the tree.
Just think of an array.
Right.
I told you.
Forget the trees for now.
Just consider it on the array.
So.
You now have this array.
Right.
So.
You can check like this.
Is the.
Is the previous element lesser than the current element.
So.
For example.
For two.
There is no previous element.
So this case.
Come to seven.
So seven.
Two is lesser than seven.
## [49:30]
So it's fine.
So far.
So good.
So.
Therefore.
What we would do is.
You would have two variables.
And we would consider.
These are the two values.
Right.
But we are still not sure.
That these two values.
These were the two values that we saw.
We are still not sure.
Right.
Why you are not sure.
We will see that.
In the next example.
But for now it's continue.
So eight is greater than five.
Fine.
Nine is greater than eight.
Fine.
So we can say.
That these are the two elements.
That we saw.
Now let's come.
So this is one example.
But the adjacent elements.
Right.
## [50:00]
But let's not take a look at this example.
Two.
Five.
Now.
Ten is not greater than 20.
So here.
We say.
That these are.
My two potential elements.
That we saw.
Right.
These are the two potential elements.
That we saw.
But we are still not saying.
We are still not saying.
We are still not coming to a conclusion.
That these are the two elements.
Right.
They are not saying.
These are the potential elements.
That can be solved.
Right.
Now we come across.
Eight.
Right.
Now eight.
Was supposed to be greater than.
And what it is not.
So therefore.
## [50:30]
We will keep a as it is.
And we will update our.
And then we can destroy.
These two values.
And that will recover.
All right.
So what does remember in this question.
I showed you two examples.
That one.
The adjacent elements can be.
And the second example can be.
The non adjacent elements can be.
So that is why.
Just because of this case.
The non adjacent elements can be.
So that is why.
Whenever there is a first contrasting elements.
When there is.
When there is a contrast in the logic.
Right.
When we find that.
The previous is supposed to be.
The current was supposed to be getting.
We just don't jump to the conclusion.
That hey.
These are the.
These are the two elements.
That was.
Because.
If the non adjacent elements were.
Swapped.
## [51:00]
If the non adjacent elements were.
Swapped.
This would give us a wrong answer.
Because we have to wait for.
An element which was.
Swapped at a farther distance.
And that is going to be.
Our second element.
A more deeper explanation.
Okay.
Let's take a quick poll.
Things are clear.
So see.
Two things.
One is.
The adjacent elements were.
Swapped.
And non adjacent elements were.
Swapped.
Right.
So.
What you have to do is.
You have to keep a previous.
And the current pointer.
Right.
And you have to check.
That if the previous pointer.
Is lesser than the current pointer.
Then it's fine.
Then it's.
## [51:30]
There's no violation.
Because.
That's the.
Because.
That's the.
Concepts are increasing.
But if there's a violation.
Then the previous element.
Will be equals to a.
And the current element.
Will be equals to b.
Right.
But you don't stop there.
You don't make a judgment.
That hey.
These are the two elements.
No.
You continue.
And then again.
If you find.
There's another violation.
Then what you do is.
You make the current element.
Equals to b.
You update the bagu of b.
That means.
That means.
That in that case.
Non adjacent elements.
But again.
## [52:00]
If you don't find two.
Violations.
If there's only one.
Violation.
Okay.
Now this is thing.
If this thing is clear to you.
If this thing is clear to you.
So now you don't have to sort the array.
One thing we have.
Which we have figured out.
That even if you are converting.
In order traversal into an array.
And then you don't have to sort the array.
Basically you can transform this logic.
You can make use of this logic.
Right.
And you can get.
And you can just sort the array.
Using the sorting.
And then you can put back the base.
Right.
But still you're using an auxiliary space.
And still using an auxiliary space.
To convert the.
In order traversal.
To make the in order traversal into an array.
Right.
Can we do it better.
And can we not use the array.
## [52:30]
In order traversal in the binary search tree.
And you just keep a track.
Of what was the previous element.
That you have seen.
And the current element.
You would anyway know.
Right.
And you just do an in order traversal.
You can easily do it.
You don't need to like.
Form an array.
Right.
You don't need to like.
Put the elements in an array.
Then sort the array.
And then put back the elements into the BST.
It's going to be a lot of work.
Right.
Instead.
While you're traversing the binary search tree.
In order.
The variable to keep a track.
Or you can just pass the previous element to the recursion.
Whatever way you wish to do it.
Right.
You can keep a track of the previous element.
## [53:00]
Right.
And you can just compare it to the current in order element.
Right.
And you can figure out.
Right.
And you can also keep the two values.
And all those things you can do.
But all that I'm trying to say is.
You don't need to make.
You don't need to like.
Put it into an array and do it.
You can do it.
While traversing in an order fashion as well.
Right.
Okay.
How to know.
If you should modify.
2, 5, 20, 10, and 4.
First of all.
Have you made this.
By swapping.
2, 5, 20, 10, 8, 4.
I don't think they have to stop just two elements.
Right.
Because if there's just two elements.
At most there can be two violations.
If the elements are non-existent.
That's a property that cannot be changed.
So 20 is greater than 10.
## [53:30]
Right.
So 2, 5, 2, 5, 20.
They are in sync.
20 is greater than 10.
So A is 20 and B is 10.
Then you move forward.
So 8 is greater than 10.
Right.
8 is greater than 10.
That means now your B is.
Sorry.
Here for sure you have to stop more than two elements.
You have to stop more than two elements.
For sure.
You can see that.
Right.
If this is sorted at A.
This will be like 4, 8, 10, 20.
Right.
Now if you have to convert this, you need more than two subs.
Right.
Because either you have swap 20 or 4 or 20 or 8.
Right.
You have swap 20 and 4.
That's fine.
But you have also swap 8 and 4 then.
So it is more than two subs.
So that makes.
That doesn't fall within the jurisdiction of this problem.
You get it right.
## [54:00]
Right.
So whatever you have to test case that you're coming up with.
That's not just two.
That's not just two.
That's not just two values.
You don't need to handle the condition.
This logic will work.
You don't need to separately think.
Oh, the elements are adjacent or not.
No, you don't need to separately think like that.
You just need to check if the previous and the current element are equal.
If they're not in unit, if they're violating.
If the previous element is greater than the curve.
Just update these two values.
And again, if there's a condition.
Second time you face this.
Second time you have this condition.
Then just update b.
You'll see that how we do it.
So basically it's like initially keep this as null.
And then these two values are null.
You know it's the first time you're doing it.
So in that case, update a and b both.
And if you're facing a second time, then you will see the non-null.
So then in that case, you won't update a.
You will just update b.
And you will have your answer.
Right.
So let's just do the code.
And I think things will be much more clear.
## [54:30]
Right.
So let's do the code.
Let's do the code now.
You can see the screen, right?
See the screen, guys?
Can someone let me know then?
Okay.
Huh.
Okay.
So we have to keep a track of a few things.
Okay.
So we have to keep a track of a few things.
So we have to keep a track of a few things.
Okay.
Okay.
So we have to keep a track of a few things.
Okay.
So we have to keep a track of a few things.
Okay.
Okay.
So we have to keep a track of a few things.
Okay.
Okay.
So we have to keep a track of a few things.
Okay.
Okay.
Okay.
Okay.
So we have to keep a track of a few things.
One is the node that is A, which is equals to null.
## [55:00]
Anyway, they're going to be nulls.
In Java, that's the property.
So I'm not defining them like that.
And then there's going to be a previous node, which is also going to be null.
So I'm keeping track of them as a global variable.
You can also pass it to the recursive function.
So whatever you want, however you want to deal with it.
Right.
Cool.
So we have to print node.
Right.
Now what we have to do is we have this recover tree function.
Right.
So let's have a function, a helper function, recover helper.
We're going to pass the root.
Right.
This will basically give us this, this, this, this recover helper will basically
update these two values of A and B, then which, which, which, which two values, which two
## [55:30]
nodes needs to be swapped.
Right.
Once we have these values, all we will do is we'll simply swap the values.
So we'll do A dot val, A dot val is equals to B dot val, and B dot val equals to temp.
Right.
So A dot val, temp is equals to A dot val, and we are basically swapping the two values.
And this recover helper function is basically what is going to do the bulk of the job.
Right.
So let's write this function.
Public void.
Because this can also be a private function, but yeah, whatever you want.
Let's make it private.
Yeah.
Yeah.
Problem.
There's some problem with my key role when I need to take my left.
## [56:00]
Okay.
Private void recover helper tree node root.
Okay.
So now what we'll do is we'll first check if curve is equals, truth is equal, sorry, let's
make it curve current node.
That way it will be simpler.
So if curve is equals to equals to null.
Right.
Then I will just not do anything.
I will return.
That means I've reached the end.
Right.
Okay.
Now, first I will do an in-order traversal.
So I will do recover helper curl dot left.
I will first go left.
Then root, that means the current node, that's now I have to check whether the previous is
less than curl.
So in the previous, not equals to null, and previous dot val is greater than current dot val.
## [56:30]
That means there's a violation.
That means there's a violation.
Right.
Then in that case, what we'll do is we have to first check if A is equals to equals to null.
That means if A is equals to null, that means the values are not filled up yet.
And this is the first violation.
So in that case, what we'll do is A will be equals to the previous value and B will be
equals to curve.
Right.
This is the first violation.
So that is why it is null.
Right.
Else.
If A is not null, that means these values are filled up.
So that means the second violation, in that case, you only have to put B equals to,
we have to only update B, so we'll only do B equals to curve.
Right.
Alternatively, we can also do, just to simplify it, you can also write it like this.
## [57:00]
Because B equals to curve is always going to be filled up.
So it has to A equals to curve.
That's it.
So we'll only fill up A if A is not null.
We'll just be filled up.
Whenever there's a violation.
Right.
And if there's no violation, then it's fine.
We don't need to do anything.
And we need to update the value to curve.
And then we need to traverse to right according to the inorder helper.
So it is going to be curve.right.
That's it.
That's it.
So recover.
So left.
Left.
Root.
And right.
And we're just updating the previous value.
Right.
And then once we are done with this, we have these two values filled up.
## [57:30]
We will just swap them.
And that will be your answer.
Let's run it.
Any code, right?
Cool.
Done.
Okay.
Let me paste the code.
Any doubts so far?
Any doubts?
Let's run up with poll.
Any doubts so far?
Any doubts?
Let's run up with poll.
Any doubts with the code?
I don't get line 24.
Yeah, line 9.
22.
What is 22, man?
It's just return.
You mean this line?
It's just the swapping that we're doing, right?
What I told.
So, see.
It is the validation.
Violation of the condition.
Now, I told you the validation can happen at my time.
Okay.
So let's run up with poll.
## [58:00]
Any doubts so far?
Any doubts so far?
Any doubts?
Let's run up with poll.
Any doubts so far?
Any doubts?
Let's run up with poll.
Any doubts with the code?
I don't get line 24.
So, this is the validation of the condition.
Now, I told you the validation can happen at max twice.
Twice because if the non-adjacent elements were swapped.
Right?
The non-adjacent elements were swapped.
Then, the violations would happen twice.
Now, in the second time.
Now, if the violation is happening for the first time,
we have to update both A and B.
But if the violation is happening for the second time,
then you only have to update B.
So, that's what the code is doing.
No.
No.
It's not for backtracking.
So, we have to keep a track of the previous node as well.
## [58:30]
Otherwise, we are checking previous and curve values.
We are comparing these two values.
So, that is why we are keeping on updating the previous values.
Right?
Because, you are calling for the right.
So, the recover helper will call for the right.
So, when it goes to the right, it should have the updated previous values.
Because then the right recursive call needs the previous values.
Right?
Because when it goes to the right,
the current value of the previous should point to the root.
No.
Okay.
So, when you declare like this in Java,
when you are not assigning any value to any of this variable,
explicitly, it is defined as null.
So, A, B, and previously, they are all contained null.
Okay.
Cool.
## [59:00]
Okay.
Things are good.
So, we can move on to the last question that I have.
The last question.
Why is that?
Violation can occur only twice.
If it's a larger tree.
No, no, no.
Rakesh.
So, that's the property.
So, if that's a rule.
Okay.
You can try it out on your own.
Size of the area of the tree doesn't matter.
If the adjacent elements are swapped,
violation happens only once.
If the adjacent elements,
if the non-adjacent elements are swapped,
violation occurs only twice.
That's it.
Only twice.
## [59:30]
Not less, not more.
You can take an example.
You can understand.
Also, I know.
You can figure out why it is happening.
Why is it this case?
You can also figure it out.
Why is the violation going to happen twice?
You want, I can explain it,
but I want you to figure it out on your own.
Because it's a very intuitive thing.
Right?
Because if the violations are happening on an adjacent basis,
now,
only those two elements will be affected.
And the other elements will still be greater than that.
So, that is why the violation is only once.
One for the adjacent element of first element that was swapped,
and one for the violation for the second adjacent element that was swapped.
That is why the violation is exactly two.
But if the adjacent elements were swapped,
the violation will only be limited to them,
and that is why it is one.
Just take some examples,
and things will be clear.
Just take some examples,
and things will be clear.
## [60:00]
Asha, what?
Oh, Asha.
I don't know.
Sorry.
So, yeah.
What else do you want to use?
Do you want to, like,
do an iterative traversal?
That's fine.
You can do it.
I have not taught it yet.
Cool.
Moving on to the next question.
This is the last question we are going to solve today.
So, probably not going to write the code for this.
This is just finding the kth smallest element in a binary search tree.
Just finding the kth smallest element in a binary search tree.
Tell me how I'm going to solve it.
It's easy.
Now you should be able to solve it.
How are you going to solve it?
## [60:30]
Simple.
The question is very simple.
Just find me the kth smallest element in a binary search tree.
You already know how to solve it.
Already done it.
Yes.
Do an in order.
Store it in the array.
And you will get the,
just get the kth index.
You don't even need to store it in an array.
You just do a simple in order traversal.
And every,
when you're,
instead of printing,
just increase the count.
Increase the count.
And whenever you get the value of k.
Right?
## [61:00]
Whenever you get the value of k.
Sorry.
Whenever the,
the count is equals to equals to k.
Then just return the value.
That's it.
Whenever you get the count of k.
Just return the value.
You can also do it like that.
Right?
Okay.
So,
I don't think I have to write the code for this.
But there's one thing.
There's a very nice solution.
There's a very nice iterative solution to this.
If you want to,
you know,
do it in an iterative way.
Right?
This recursive solution can be transformed into an iterative solution.
Right?
So,
yeah.
Obviously the easier solution is to use a space complexity of O
and like to store it in an array.
And then you know,
printing the kth element.
But,
you can do it iteratively.
You can do it iteratively as well.
## [61:30]
So,
I mean,
it's not really important,
but yeah,
I mean,
I will just write out the iterative solution using a stack.
Because,
in that way,
you would have a different approach to solving this problem.
Right?
And you would like also understand how to write in all in an iterative fashion.
So,
we'll just do that quickly.
Okay.
Can you see the screen now?
You can see the case on the screen now.
Okay.
Cool.
Okay.
So,
I'm not going to write the recursive code,
because that's going to be fairly simple.
So,
let me create a stack.
So,
stack of integer.
Okay.
Stack of not integer.
Stack of a tree node.
Stack of a tree node.
Stack is equals to new stack.
## [62:00]
Okay.
Now,
what you're going to do is,
this is just the algorithm.
This is how it works.
Just doing it iteratively.
This is the beauty of it.
Right?
So,
while true,
while,
and then a nested while loop,
while root not equals to null.
So,
see what we're doing.
See what we're doing.
While root is not equals to null,
what we're going to do is,
we're going to go as left as possible.
Because in order,
we always print the leftist node first.
Leftist node first.
We traverse recursively to its left
till we reach null.
Right?
And then we print that leftist node.
So,
that is why first what we're going to do is,
we're going to traverse as left as possible.
## [62:30]
We're going to traverse as left as possible.
And,
before traversing to the left,
we are going to store this root in a stack.
We'll see why the storing of a stack is going to be important.
So,
we push this to the stack,
and we keep on going left.
Right?
Now,
once we have done with this,
that means we have reached to the leftist node.
So,
now,
this is the root.
Like this is the middle element which you want to print.
Right?
So,
we pop it from the stack.
Root equals to stack dot pop.
Right?
Because we have reached null.
So,
therefore,
we need to get the last element that was not null.
root equals to stack dot pop.
## [63:00]
So,
that will give us.
So,
it will put three at the stack,
and then it will go to one.
So,
it will put one at the stack,
and it will go to null.
Now,
it is a null.
Right?
So,
it will come out of this while loop,
and then it will do a stack dot pop,
which will give me one,
which is like the first in order element.
Right?
The leftist element.
Right?
Okay.
Cool.
So,
now,
what we'll do is,
we'll decrease k by one,
because now we have found one element.
So,
if minus minus k,
minus minus k is equals to zero.
First,
we'll just return root dot pop.
If it is not the case,
## [63:30]
then what?
Then what we will do is,
we'll have to go right,
we have to go and check the right,
because that's what,
so basically this was about the leftist element,
then it was the,
then it was the root element,
and then what we do is,
we recursively call the right.
In this case,
we go to its right,
and then,
once we go to its right,
this while,
the outer while loop will get activated.
It is also the,
this is also the iterative fashion.
Someone was just mentioning iterative now.
This is the iterative way to do in order.
Right?
So,
then we'll go,
we'll again fall back to this while loop.
Right?
We'll make a quick right run.
So, this is three, right?
## [64:00]
So, three will be put at the stack.
Right?
Then one will be put at the stack,
because here we are trying to go as left as possible,
and then we get null.
Right?
So, when we get null,
we come out of this while loop,
and then we pop the,
this one from the stack.
Right?
And this one is equal to one.
So,
we print one,
and we don't,
then we don't continue,
but let us do the complete in order traversal,
just to understand this,
this is working.
Let's print one.
Now we have three other stack,
but before we print three,
what we do is,
we don't have to,
we have three other stack,
but before we print three,
what we do is,
we need to print this two.
So, for that,
we go root.write.
## [64:30]
So, we go to the root.write.
So, now root is equal to one.
So, we have printed one,
and now root is pointing to two.
Right?
So, now you go,
try to go as left as possible from two.
So, while root not equals null,
you push two here,
and then you go root.left.
Now root.left is null.
So, you break out of this while loop,
and now you do a stack.pop.
So, you print two here.
It's not printed anything.
So, it comes here,
and now we pop out three,
that means this root,
right?
And three is printed,
and stack is empty.
Okay?
Now, once we are done with this,
we have to go to the right.
So, we go root equals root.write.
## [65:00]
So, now root is four.
Okay?
Now, comes here, while two,
root not equals null.
root not equals null means,
right?
We go to four.
root not equals null means what?
root not equals null.
Yeah, root is not equals null.
So, we pushed four to the stack,
and then we go left,
and then it becomes null.
So, we pop out this four from the stack,
and then four is empty,
where four is four,
and then we are doing the inorder traversal.
Right?
So, this is a very cool way.
This is a very cool way.
I will just paste the code.
Now, this is a very cool way of,
you know, doing the inorder traversal,
and for this problem,
we can find out the easiest.
Inorder.
I take it.
Cool?
This is a very cool thing.
## [65:30]
Like, we can code it out to the integer.
The integer would be impressed.
Otherwise,
you can also give the recursive solutions.
Cool?
Are things clear?
So, tomorrow,
we will have the class at the same time,
around 8:10, 8:15-ish,
right?
So,
this week's quota would be completed,
and tomorrow we are going to do
so you would be a bit ahead,
right?
Because we missed a couple of classes.
So, one week's class would be
neutralized.
And then we will see
what happens in the next week.
Next week I am trying to do,
let's see how many classes we can.
We are going to continue,
we are going to finish trees and tries.
That's what my agent does.
At least finish trees and tries.
Then we can focus on DP,
## [66:00]
graphs and binary search.
Three major important topics.
Okay, 87% says yes.
So,
burning tree problem.
Okay.
Noted.
A lot of people ask.
What's the problem?
Okay.
So,
a little early though,
it is not possible.
For multiple reasons,
a lot of people have office.
So, that's the reason.
Anyway, guys.
Let's go.
I think we are done.
So, we will see you tomorrow
at around 8:00 to 8:00,
between 8:00 to 8:00 and 15:00.
Probably they will schedule the class at 8:00.
Maybe I will have 5:10 minutes
because I am meeting till 8:00.
So, I will have 5:10 minutes before.
But yeah,
## [66:30]
you can join by 8:00 and you will see.
Okay.
So, take care guys.
We will see you in the next class.
If you have any doubts,
you can reach out to me on Insta, right?
And any class related doubts,
I mean, the sessions are not recordings
on upload and all.
You can reach out in Discord, right?
Because these are the guys
that take care of the recordings.
I don't take care of that.
So, that is not under my responsibility.
Cool, guys.
That's it.
Thank you so much, guys.
Let's see you tomorrow.
Chill.
Thank you.
