# Week 23.1 - DSA | Linked List - I | 16/06/2026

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
We have learned about pointers, right?
## [02:30]
Today we will be progressing ahead.
Today we will be starting with linked list, okay?
So before we start with linked list, let's discuss some benefits of arrays and let's
revise some things about arrays, right?
Okay.
Let's say we have an array.
Let's say we have an array of some elements.
Let's see the array has some elements 10, 20, 30, 40, 50.
This is the array given to us, okay?
Now, what is special about arrays?
In arrays, data is stored at continuous memory locations, right?
We are already aware of this.
What does this mean?
What does this mean?
Can we say, let's say if the first element is stored at address 100, can you guys tell me
## [03:00]
where this 20 will be stored?
What will be the address for this 20?
If the address of the first element is 100, yes, that will be 104, that will be 104, right?
Because integer will take how many bytes?
Integer will take 4 bytes, so this will be 104, right?
So this will be 108, this would be 112, this would be 116, right?
We have discussed this already in the previous classes, right?
If you are not sure about this, I would recommend you go and check out these classes after the
previous class, okay?
All right.
So we know about this array, right?
## [03:30]
So data is stored at continuous memory locations.
We are already aware of this one, okay?
Then we have discussed, let's say, can we write a of i equal to star a plus i as well?
How many of us can understand what is written here, right?
What is meant by this?
Screen not shared, okay?
Is my screen visible to everyone?
Yes, okay.
All right, good, good.
Okay, okay.
Then I've written here, a of i equal to star a plus i.
That means to access the i-th element of the array, i-th element of the array will be present
## [04:00]
at where?
a means 100, the base address, 100 plus i, right?
So let's say we want to find the value at a of 3, right?
We want to get a of 3.
Now a of 3 will be same as value at 100 plus 3, right?
What is meant by this expression?
It means from 100, you go three steps ahead.
So 1, 2, 3, right?
So this leads you to 1, 1, 2.
This leads you to 1, 1, 2.
So it is basically saying you need the value at address 1, 1, 2.
That is what?
That is 40.
That is what.
So internally, internally, this is how this a of i gets evaluated.
## [04:30]
This is how a of i gets evaluated.
So guys, can we say to access any i-th element of the array?
It will just take, it will just take over one time.
Yes or no?
Because to reach the i-th element, internally, only this operation is being performed.
It is nothing but a simple addition, right?
Simple addition.
Yes?
So can we say to access any i-th element of the array?
It will just take order one time.
I hope this line makes sense to everyone.
Yes?
## [05:00]
Right?
So you can access any i-th element of the array?
## [05:30]
So you can access any i-th element of the array?
So you can access any i-th element of the array?
So you can access any i-th element of the array?
So you can access any i-th element of the array?
So you can access any i-th element of the array?
So you can access any i-th element of the array?
So you can access any i-th element of the array?
So you can access any i-th element of the array?
So you can access any i-th element of the array?
So you can access any i-th element of the array?
So you can access any i-th element of the array?
So you can access any i-th element of the array?
So you can access any i-th element of the array?
So you can access any i-th element of the array?
So you can access any i-th element of the array?
So you can access any i-th element of the array?
So in the array, you can access any i-th element of the array?
So you can access any i-th element of the array?
## [06:00]
So you can access any i-th element of the array?
So you can access any i-th element of the array?
So you can access any i-th element of the array?
So you can access any i-th element of the array?
So you can access any i-th element of the array?
So you can access any i-th element of the array?
You can randomly access any i-th element of the array in just order one time.
In just order one time.
So this random access in order one time is a very strong point of arrays.
It is a very strong point of array.
It is a very good point.
Right?
Okay.
Now let's discuss some problem with arrays.
## [06:30]
Some problem with arrays.
Okay.
Let's tell me one thing.
Let's say once we have created the array.
Once the array has been created, is it possible to insert or remove some elements?
Let's say I want to insert 60 here.
So can I directly insert 60 here?
Let's say I want to remove this 40.
Can I directly remove this 40 from this array?
Think internally.
Think in depth.
What will happen internally if you do this?
Even if you're using, say, python or any other language.
If you write a.insert or a.append, right?
Something like that.
Or you do a.erase.
Something like this.
Or you do a.erase.
## [07:00]
So do you think the changes are happening in the same array?
Or internally, a new array is being created?
Guys, what do you think about this?
A new array will be created?
Same array or new array?
Okay.
So let's divide this question into two parts.
Okay.
Okay.
Okay.
So let's divide this question into two parts.
Okay.
Okay.
So let's divide this question into two parts.
Okay.
Okay.
Okay.
Okay.
Okay.
So let's divide this question into two parts.
Okay.
Okay.
So let's divide this question into two parts.
Okay.
Okay.
But this question into two parts.
Okay.
So one thing, let's say we're using normal C++ Java type language, right?
## [07:30]
Compile type language, right?
Let's say you have created one array like this.
Int a of size n.
Now the answer is no.
That now you have already created one array of size n.
Now you cannot change its size.
You can change the content.
You can make this element at 60.
You can make this element 40.
That's not a problem.
You can update the content.
Size will remain 5 only, right?
But if let's say you want to insert one new element, that is not directly possible
with normal arrays in C++ and Java, right?
If you want to do some insertion removal, instead of normal arrays, guys, what will you use?
## [08:00]
Instead of normal arrays, what will you use?
You will use either a vector, right?
You can use a vector here.
Or in Java, you can use an array list here, right?
You can use these type of things.
Basically, I'm saying you can use dynamic arrays, right?
With dynamic arrays, it is possible.
Dynamic arrays, it is possible, right?
It is possible with dynamic arrays.
How many of us already know that how dynamic arrays work under the hood?
How dynamic arrays work under the hood?
Are you aware of this?
Yes, Ravidra.
## [08:30]
Yes, Ravidra.
They internally also use this array only with doubling size logic.
With doubling size logic.
Okay.
So, I'll just give a very quick brief overview of this.
So, I'll open code Chef ID right there.
Okay.
Let's say I'm using C++.
I create a vector.
Let's say I call it A.
Okay.
So, guys, there are two things in a vector.
One is its size.
Let's say if I initially print the size of this vector.
So, what should be the size of this vector initially?
Size will be 0, right?
## [09:00]
Because, size will be 0 because we don't have any element in this vector right now.
Now, there is one more term that is known as capacity.
If you look at capacity, if you hear this term for the very first time, you may think they
both should be same, but actually they both are not the same.
They are not the same.
Let's discuss that.
Okay.
Let's say I do A.pushback1.
When I do A.pushback1 or I do A.pushback10.
At this point, initially, array was empty.
Then we did a pushback.
It became 10 now.
Can we say now the new size will be 1?
New size will be 1, right?
Let's print capacity also.
## [09:30]
Okay.
At the same time.
All right.
Let's say I do some pushback.
Pushback 20.
Pushback 30.
Pushback 40.
Pushback 50, right?
Then we'll print size and capacity.
Let's see what we get.
I think size is very easy to figure out.
At this time, this became 10, 20.
It became 10, 20, 30.
It became 10, 20, 30, 40.
This became 10, 20, 30, 40, and 50, right?
This is how this will keep on going, right?
## [10:00]
Okay.
So size, here it was 0.
Here size was 1.
If we print size here, the size would be 5, right?
We have 5 elements in this vector right now.
Okay.
Let's try to print this stuff.
Let's try to print this thing.
Let's see what we get.
So initially you can see when the vector was empty, size was 0.
Great.
Capacity was also 0.
So they both are same here.
No difference.
Then we say a.pushback 10.
So size becomes 1 and capacity also becomes 1.
Again, no difference here.
Then we have pushed back some elements here, 20, 30, 40, 50.
## [10:30]
At this point, we can say size is 5, which is perfect.
But why do we get capacity as 8?
Why do we get this capacity as 8?
Does anyone know the logic for this?
We have discussed this already in the last class.
If anyone remembers.
Why do we do this?
Because internally what is happening is, internally a vector is nothing but an array only
that is created inside the heap memory.
Yes.
So when you do a push back, we know, let's say if the size is right now n, then you will
## [11:00]
need a new array of size n plus 1.
Right.
So what I'm saying is, let's say currently you have an array with like this, 1, 2, 3.
Right.
And now you need one more element.
So the idea is you cannot insert anything in the same array.
So you will create a new array of one more size, of one more size.
Right.
And you will copy this content.
1, 2, 3.
And then finally you put the new value at the last.
So you copy all the elements.
So you create the new array.
First of all, you copy all the elements for int i equal to 0, i less than n, i plus plus.
## [11:30]
You say new array of i will be equal to array of i itself.
Right.
You copied the elements.
And then you said new array at last, that is the index n now would be this x, what you
want to push back.
And then you do n plus plus size has increased.
And you can say this old array, this old array now can be deleted.
So you say, delete this array and make this array equal to point to this new array.
That's how push back works internally.
If you do the brute force.
I hope this push back idea is clear to everyone, that if you do this push back, if you implement
## [12:00]
push back in a naive way, this is how it will work.
Right.
The problem here is that every push back, every push back here will be order of n.
Yes or no.
Yes or no.
Currently, if you do this, every push back would be order of n.
Right.
So can we optimize?
Can we somehow avoid creating new array at every function call?
Can we avoid creating a new array for every push back?
That is the purpose.
That is the purpose.
This capacity solves for.
This is unoptimized.
## [12:30]
So how it generally works?
Okay.
How it generally works is.
So vector says, initially you can look at this point.
Initially size zero, capacity zero.
Right.
So let's see what will happen at every step.
Let's say initially a was empty.
Right.
I'll write two things.
Size as well as capacity.
So we say, push back.
10.
So the array becomes 10.
So the array becomes 10.
10.
So the array becomes 10.
So the array becomes 10.
So the array becomes 10.
So the array becomes 10.
So the array becomes 10.
So the array becomes 10.
## [13:00]
So this is 1.
You say, push back 10.
Array becomes 10.
At this point, size is 1.
Capacity is also 1.
You say, push back 20.
Array becomes 10.
20.
Size is 2.
Capacity is also 2.
Right.
Then you say, push back 30.
Now the array becomes 10, 20, 30.
And we have some empty space for an incoming element in the future.
So what do we say?
At this point of time, size is 3.
And capacity is 4.
## [13:30]
Yes.
Now the good point is, when you say push back 40.
Push back 40.
Push back 40.
Now you don't need a new array because you still have some space in the same array itself.
You can just put 40 here.
Now size becomes 4.
Capacity is still 4 only.
We used the same array at this point.
Then if you say push back 50.
Push back 50.
So because now the array is already full, we cannot accommodate 50 directly here.
So this time we need to create one new array.
So the new array will be of how much size?
The new array will be of size, the double of the current size.
That is 4, right?
Now the new size will be of capacity 8.
## [14:00]
And we can say, you put 50 here and the remaining three spots are unused and will be useful for the upcoming pushback calls.
So at this point, size is 5.
Now when you do push back 60, 70, 80, at those moments, at those moments, no new array will get created.
No new array will get created, right?
I hope this idea makes sense to everyone.
So 60 will just come in the same array itself.
70 will come directly in the same array itself.
80 will come directly in the same array itself.
And size will grow like 6, 7, 8 and capacity remains 8.
## [14:30]
Next time, if again you say do push back, again, now you will do a copy, make a new array of size 16 and the same process is repeated, right?
So if you look at this picture, right?
So can we say new array was created at this point, at this point?
So new arrays were created at these points.
At pushback 40, we use the same array itself, right?
At 60, 70, 80, we use the same array itself.
Yes or no?
Next time, so next time you will do push back, you need to create a new array and so on, right?
## [15:00]
So that means you are kind of saving that thing.
You are kind of saving that thing.
So whenever your array is full, you need to create a new array.
Whenever your array is full, you create a new array of double the size, right?
Copy the content and save future pushback calls.
Is this idea clear to everyone that internally how it is working?
## [15:30]
Yes, you can say it's making 2x.
Is it a waste of space?
But as we have discussed earlier also, right?
If given a choice, what will you optimize first?
Time or space?
What will you optimize first?
Time, right?
So time is more precious.
Time is more precious, right?
So first we need to optimize on time, right?
If we optimize on space, then the problem is on every pushback, this will be order n.
That is not good.
That is not good, right?
Okay.
Can you think about this?
Let's say at every step, whenever the array is full, we are kind of doubling the size of the array.
## [16:00]
Can we say on these red points, you are technically making a new array and then making a copy.
So that is order n.
When you are making a copy, when you are making a copy, right?
And it is simply order 1.
If you already have space available in the same array.
Yes.
Right?
Yes.
Can you tell me in the worst case, in the worst case possible, how many times would you need to double the size of the array?
Or let me put it like this way.
## [16:30]
In the worst case possible, how many times would you need to create a new array and copy the content there?
Think upon this for a couple of minutes.
In the worst case possible, how many times would you need to create a new array and copy the content there?
Okay.
Let's analyze like this.
So we will create a new array when the array is full.
That means at the powers of 2, kind of creating a new array.
Yes or no?
Yes.
So when the size was already 1, and we need one more element, we create a new array.
## [17:00]
Size 2, we need a new array.
Right?
Now we already have, so when we double this, so let's make it a little easy to understand.
So we said, we made a new array at this point.
We made a new array at this point.
We made a new array at this point.
We made a new array at this point.
Right?
We made a new array at 1, 2, 4.
Right?
Then till 8, we don't need any array, any new array.
Right?
So it is kind of working something on powers of 2.
Yes or no?
It is somewhat working on powers of 2.
So can you think first array would be of, this will be size 1.
## [17:30]
Right?
Size 1.
Then you will say size 2.
At size 1, when the array is full, you will double it.
And the new array will be of size 2.
Right?
Then now the array is full.
Again you will double it.
Now size will become 4.
Then size will become 8.
Then again you double it.
Size become 16.
Right?
Okay.
Guys, can you tell me like what is the upper limit?
How big array you can create?
How big array you can create?
Is it 10 to the power 9?
10 to the power 18?
What is the maximum size of the array that you can create?
## [18:00]
Yes, it is 10 raise to power 7 globally.
And if you create in the main function or some function, it will be around 10 to the power
6 size.
So can we say that this double process, that this doubling can happen at most 20 times?
So can you tell me like what is the upper limit?
How big array you can create?
How big array you can create?
How big array you can create?
Is it 10 to the power 9?
10 to the power 18?
What is the maximum size of the array that you can create?
Yes, it is 10 raise to power 7 globally.
And if you create in the main function or some function, it will be around 10 to the power
6 size.
So can we say that this double process, that this doubling can happen at most 20 times?
## [18:30]
Yes or no?
Is everyone getting this point?
That this doubling can happen at most 20 times?
Yes or no?
Yes.
Okay.
So can we say for 10 to the power 6 elements, the order n happened only 20 times.
Let's say you had 10 to the power 6 elements, you have done 10 to the power 6 elements.
## [19:00]
You have done push back 10 to the power 6 times, right?
So first let's say we'll take how many steps?
So array of size 1 then 1.
I think when the size is powers of 2, let's say 2, then it will take some time.
So 1 plus 2 plus 4 plus 8 plus 16 plus 32 plus 64 plus 120 and so on, right?
All of this, all of this in the middle, we'll just take one step.
We'll just take only one step.
Something like this.
Only one step in the middle and so on.
That's how things will work, guys.
Again, in between these two, some people just do order one step, order one step, order one
## [19:30]
step, order one step and so on.
So you can say the costly operation happens only 20 times in the worst case possible, right?
And majority things are order one only, majority things are order one only, right?
So we say this pushback operation, this pushback operation is order one amortized.
This pushback operation is order one amortized because of this doubling logic, because of this
doubling logic.
Because you can say if it happened end times, if you take the average of this, if you just
## [20:00]
take the average of this, that any operation, overall, how much time this took?
This took just only order one amortized step.
Okay.
Just give me a second.
Is this clear to everyone?
Any doubts?
Any questions in this?
You can say 20 is constant.
It will be order one, right?
20 n is same as n.
So 20 n.
All good at this point?
## [20:30]
Yes.
Okay.
So we can say that pushback amortized on an average will work in order one time because
of this doubling logic, because doubling can happen at most 20 times.
That's good.
Right?
That's how this vector works.
So guys, can we say, let's say if you're using vectors, if you're using vectors, if you're
using vectors, okay, then again, first of all, the random access, random access can be done
in how much time?
## [21:00]
Random access can be done in just order one time, right?
Okay.
If you want to do pushback, pushback, will pushback also work in order one on an average?
Yes.
If I talk about popback, that removes the last element of the array.
Again, you don't need to create any new array.
Let's say I say, pop back here, pop back here.
You can just go to this stage.
Just go to this step.
Right?
Just say this memory is now unused.
Maintain some pointer here.
This is the last element of the array.
Right?
## [21:30]
So pop back can also be done simply in order one time, simply in order one time.
Right?
So push back and pop back works really good.
Push back and pop back works really good.
Guys.
What if I need to push something in the front?
What if we need to push something in the front?
Is there any problem here?
Let's see.
Let's say we have an array like this 10, 20, 30, 40 and 50.
Okay.
Let's say in the front, push front, this 30, push front 30.
Hmm.
Let's say, even if the capacity is there, even if you have some space available with you,
## [22:00]
can you perform even if you have some empty space available in the same array?
Can you insert an element at the front in order one time?
Is it possible?
What do you think?
Not possible.
Right?
We need to shift all the elements.
Even if you have space available, the problem here is the problem here is that you need to
## [22:30]
shift all elements one step towards the right.
And then finally put this 30 here.
Correct.
So that can, this has become, this will be index 0, index 1, index 2, 3, 4, 5, 6, 7, 8.
And same thing will be there as well.
Now.
Should be seven.
This is not it.
All right.
So even if you have some empty space available, can you insert an element at the front one time?
## [23:00]
The answer is no.
No.
We still need to shift the elements.
Right.
Okay.
Similarly guys, if I say pop front, that remove the element from the front.
Again, you need to go back to this state from here.
Again, will you need to shift all the elements once again?
You need to move elements like this.
Move it here.
Move it here.
Move it here.
## [23:30]
Move it here.
Again, even if you want to pop front, this will again require shifting.
Okay.
Can we say now both push front and pop front would take order in time.
So these both are very costly.
They both are very costly.
Is everyone clear at this point?
Is everyone clear with this table and how everything is calculated?
## [24:00]
Yes.
For a dot size.
Manish, a dot size is very easy, right?
So let's say you are writing your own vector.
You have already this n available with you.
When you do push back, you can just do n plus plus.
When you do pop back, you can do n minus minus, right?
And if someone asks you the size of this array or vector, you can just return this value n, right?
So this size function is order one only.
Because you are always maintaining a count here.
Correct?
Does this make sense?
## [24:30]
Yes.
Okay.
If you, let's say, want the size.
Let's say you want the size.
The current size, that will just take order one time only.
Order one time only.
So all these are the good points of array, right?
Random access is good.
Push back is good.
Pop back is good.
Push front, pop front are bad.
Size is also good.
Right?
Okay.
Similarly, let's say we want to, uh, insert something in the middle.
Insert at any random index.
Insert at some index.
Again, will that be ordered in, let's say, uh, we have this array with us.
Right?
## [25:00]
Let's say I ask you that, Hey, please insert 60 here.
Please insert 60 here.
So if you want to insert 60 here, that means you will say, that we need to shift this 50 here,
shift this 40 here, and then put a 60 here, then put 60 here.
So in the worst case, again, we're doing some shifting.
Right?
Let's say shifting.
If I wanted to insert at this point, right?
We would have shifted almost all the elements in that case.
So that is simply order of n.
Right?
So inserting at some random index will also be order of n.
Okay?
Similarly, we want to delete an element from a random index.
## [25:30]
Again, that would be order of n.
That would be order of n.
I hope this table makes sense to everyone.
Right?
Now we'll see something.
We'll study a new data structure using which we can do push friend and pop friend in constant time.
We will learn something new today through which we can do this push friend and pop friend in just constant time.
In just constant time.
Yes.
So this brings us to linked list.
This brings us to linked list.
Okay?
Now let's talk about one more thing before we start with linked list.
## [26:00]
Let's say we have some memory diagram available here.
This is a memory diagram.
Okay?
Let's say we have used this particular space.
We have used this particular space.
We have used maybe this particular space.
We have used this particular space.
And this particular space.
Right?
Okay.
Now let's say I want to create.
Now I want to store.
Let's say we want to store 100 elements.
## [26:30]
We want to store 100 elements in the memory.
Right?
In the memory.
So for that we will create one array of size 100.
Right?
Let's say this array of size 100 is something like this.
Now tell me.
Is it possible to accommodate everything here?
Because in an array everything is continuous.
Can we store 100 elements here?
No.
It will overlap.
This memory is not available.
Can we store it here?
No, we can't.
Can we store it here?
No, we can't.
Can we store it here?
No, we can't.
Can we store it here?
## [27:00]
No, we cannot.
Yes?
So, we do not have memory available to store 100 elements together.
What I am saying is, we don't have enough memory to store 100 elements together.
But we have 100 elements.
We have memory for 100 places.
If we want to store them separately.
Let's say I can store one thing here.
Second one here.
Third one here.
Fourth one here.
Fifth one here.
Fifth here.
Sixth here.
Seventh here.
Eighth here.
Ninth here.
Tenth here.
Eleventh and so on.
## [27:30]
So, in continuous fashion, we have them in separate places.
Yes.
What is we do not have enough memory to store 100 elements together.
But, we have enough memory to store 100 elements at separate places.
Yes.
So, what we can do is, here, so we cannot store 100 elements together here in this case.
So, creating an array is not possible.
Creating an array is not possible.
So, what we can do is, what we can do, we can create a list kind of structure saying that,
## [28:00]
this is the first element of the list and the next element is stored here.
Second element, next element is stored here.
Third element, next element, maybe let's say stored here.
Fourth element, next element is maybe let's say stored here.
Next element stored here.
Next is here.
Next is here.
It's next is here.
It's next is here.
It's next is here.
Maybe it's next is here.
It's next is here.
Here and so on.
Yes.
Now what we have said, we have made a list kind of thing.
## [28:30]
Yes.
You can think of like this is that, if you and your friends want to sit together,
there is no complete bench that is available.
But if you guys are okay, sitting at separate places, you guys can get some accommodation.
You guys can get some accommodation at different places.
You just need to know.
First person is here.
Second person is here.
Third person is here.
Fourth is here and so on.
With this kind of structure, this kind of structure in which data is stored, in which
data is stored at random memory locations.
Yes.
This is kind of a linked list approach.
This is kind of a linked list approach.
## [29:00]
I hope this intuition makes sense to everyone.
That why are we even starting linked list?
Yes.
Does this make sense to everyone?
The intuition behind linked list?
That because arrays are continuous, we may not have a space for an array available altogether.
But if we are okay creating data at different memory locations, maybe one at .
100. One at 200. Then 300.
## [29:30]
Maybe 350.
## [30:00]
Okay, so Alphith says, what about adding or inserting a friend?
Yes, I will discuss about it.
So Alphith is using quick repeat.
So which part do you want to repeat?
Did you understand this part?
That if you want to create an array to store 100 elements,
you see, we do not have enough memory available,
because this memory is not with us, right?
Array will be always like a bench.
It is a continuous memory.
1 0 8 and so on.
Correct.
If you put here, you cannot use this space because data is available.
Memory is available, but not in a continuous fashion.
There are also memories available, but not in a continuous fashion, right?
## [30:30]
So we cannot create an array of size 100.
But if we are okay, that our elements can sit separately in the memory like this,
and we can kind of have some linking that this is the first element, second element, third element,
fourth, fifth, and so on.
Then we can accommodate these people.
Then we can accommodate these people.
Yes, Magesh.
That is perfect.
That is perfect.
Okay.
Alphith, I hope this is clear now.
Great, Alphith.
Nice.
Okay.
That's good.
That's good.
Now, guys, the good point about this is let's say we create a list kind of structure,
right?
## [31:00]
So let's say we have the first element having value as 20.
Okay.
Maybe next element, what's wrong with this?
So the next element we have is, it is created at address 200.
Okay.
Let's say we have one more element, somewhat here.
The value, let's say, is 10 at address 150.
Then the next element is somewhat here.
Let's say the value is 30.
Address is maybe 250.
Next, let's say this is 50.
Address is 49.
Address can be any value, right?
Okay.
## [31:30]
Now, let's say we wanted to create four elements.
So we have created four elements in the memory.
But we wanted it like a list, like an array, right?
That we should have some indexing.
The first element, second element, third element, fourth element.
It should be like a list, right?
We can see this is the first element.
Its next element may or may not be at 204 like an array.
So we need to maintain that the next element of this is present at 150.
The next element for this is present at 250.
The next element for this is present at this.
## [32:00]
And we can see after this, we don't have any other element.
So there is no element after this.
So it is null.
No one is after this.
This is the last element of the list.
This is the last element of the list.
Right?
Does this make sense?
This is how now we'll store the elements.
We'll create this data point.
We'll create this entry.
This thing, this circle, guys.
This thing is known as a node.
This thing is known as a node.
N-O-D-E.
So node will basically store two things for us.
One is, it will store one value.
## [32:30]
That is this 20, 10, 30, 50, right?
And along with the value, this will store the address.
This will store the address of the next node.
Okay.
So guys, if we want to store the address of some node, right?
So we need to create a pointer.
We need to create a pointer of node type only.
What does this line mean?
This line means that we want to store address of a node.
We want to store address of a node.
That's it.
So a node will look something like this.
A node will look something like this.
## [33:00]
Okay.
Let's not tell me one thing.
Tell me one thing.
Let's say I tell you that I give you these two things.
Okay.
Okay.
That I give you the starting address.
I give you the starting address.
That my list starts from 200.
My list starts from 200.
Is it possible for you to cover all the elements?
Yes or no?
If I provide this 200 to you, can you cover all the elements one by one?
By a loop or something?
Yes.
What can you say there?
What can you say?
## [33:30]
You can say.
So in general, in every linked list problem, in most linked list problem,
you will be given the starting point.
You will be given the address of the very first node.
You will be given this, just this 200.
So if you have this 200 with you, right?
Can you say you can print the data or the value at 200.
That is 20.
You print this 20.
And then from 200, where do you go?
Do you go to 204?
Will you go to 204?
No.
Because next node may or may not be 204.
Next node will be at, address will be stored at this location.
This value, right?
Next.
We'll move to this 150.
## [34:00]
We'll move to this 150.
Now you will print the value at 150.
That is 10.
So you print this 10 and then you move to its next.
Next of this node is stored at 250.
So you move to 250.
Right?
Then you print this 30.
You are at 250 right now.
You print this 30 and then you move to its next.
Next is stored at 49.
So you go to this 49.
## [34:30]
So you go to this 49.
You print this 50.
You print this 50.
Right?
You are at 49 now.
You print this 50 and then you say go to the next node.
Next node is at null.
Null means there is no one.
Null means there is no one.
You can eventually stop.
You can eventually stop.
Like is this traversal idea clear to everyone?
That given only the address of the first node.
You can cover the entire list.
So if we are given the address of the very first node.
We can cover the entire list.
## [35:00]
That is the idea behind linked list.
That is the idea behind linked list.
Everyone clear till this point?
Yes.
Okay.
Good.
Now let's say guys if I ask you to figure out.
Let's say can you tell me the third element from the list?
If I have given you just this 200.
If you already.
If you only know about this 200.
Can you directly figure out.
That what will be the third element of this list?
What is the third element of this list?
Or will you require a loop for that?
Yes.
We will need a loop for that.
Right?
We will need a loop for that.
Apparently I am asking about the third element.
Let's say.
## [35:30]
But if I ask you any kth element.
Any random access we want to write.
Any i-th element.
I-th element.
Of the list.
To reach to the i-th element.
This time we need a loop.
Yes or no?
Because the current node knows only about the next node.
And this node only knows about the next node.
And this node only knows about the next node.
And this node only knows about the next node.
This node only knows about the next node.
Right?
So this first node is only about the next node.
Right?
So this node only knows about the next node.
Right?
So this node only knows about the next node.
Right?
So this node only knows about the next node.
Right?
So this node only knows about the next node.
Right?
So this node only knows about the next node.
Right?
So this node only knows about the next node.
Right?
So this node only knows about the next node.
Right?
## [36:00]
So this node only knows about the next node.
Right?
So this node only knows about the next node.
Right?
So this node only knows about the next node.
Right?
So this first node is only aware about the next node.
Not the future nodes.
We will get to know about them once we reach to the node just before them.
Right?
But in Arrays.
But in Arrays.
I think the first element already knew that where everyone was sitting.
Yes or no?
In Arrays, everyone, this first element knew that where everyone is sitting.
Correct?
But in this, the first node only knows about the next person.
## [36:30]
Only the next person.
Right?
So can we say, because of this, because of this, one thing has become bad.
Right?
So in linked list, we can see.
In linked list.
Can we see the random access has now become order of end?
To access any ith or kth node, you need to do a traversal till that point.
That will cost you order end time.
Is that clear to everyone?
Yes.
So, okay.
So traversal time here, it is now costly.
But what is the benefit of this?
Benefit you will see in these points.
Push front and power front.
Okay guys.
Let's say, now you want to insert 40 at the front.
Can we say, just create a new node.
Just create a new node.
Let's say the back of the back of the back of the back of the back of the back of the back.
Okay.
So, okay.
So traversal time here, it is now costly.
But what is the benefit of this?
## [37:00]
Benefit you will see in these points.
Push front and power front.
Okay guys.
Let's say, now you want to insert 40 at the front.
You have this list with you.
Look about them in a minute.
Now let's say, you want to insert 40 at the front.
Can we say, just create a new node.
Just create a new node.
Let's say the value is 40.
And the node gets created at address 700.
And what you can say, the next of this node is nothing but the current starting point.
Can you just add this link here?
Let's say, let's say the value is 40.
And the node gets created at address 700.
And what you can say, the next of this node is nothing but the current starting point.
Can you just add this link here?
And you can simply say now, that your list, instead of starting list from this point,
## [37:30]
you can start the list from this point.
Yes or no?
So can we just simply insert a new node or a new element in just order one time?
Isn't that great?
You can easily, very easily insert at the front in order one time.
Just create a new node and say, its next would be the current starting point.
## [38:00]
And move the starting point here.
That's it.
That's good.
Similarly, if you want to remove something from the front, can you say, my list starts
from here.
List starts from here.
Move your starting point to its next.
That is this 200.
That's it.
And delete this node.
Again, push and pop front can simply work in order one time.
Can simply work in order one time.
Is this clear to everyone?
Is this clear to everyone?
Yes.
Yes.
Insertion will become order one, but accessing will become order n.
## [38:30]
Alright.
Now, the next point is, next point is, guys, what about pushback?
What about pushback?
Let's say I want to push back 40.
I want to insert 40 at the last.
We want to insert 40 at the last.
Let's say we create a new node at 700.
So point is, to insert 40.
First, you need to travel till this point.
Till last.
And then, say its next would be this new node.
And the next of new node will be this node.
Right?
So again, you need to travel till the very last.
To insert a new node here.
Right?
So pushback, can we say pushback will become order n.
Pushback will become order n as well.
Right?
Similarly, pop back.
To do pop back, you again must reach till this point and say now its next should be null,
not this node.
Okay?
So that will again take order n time.
## [39:00]
So that will again take order n time.
Order n time.
Okay?
So that will again take order n time.
Okay?
So that will take the next of new node.
And the next of new node will be this node.
And the next of new node will be this node.
Right?
So again, you need to travel till the very last.
To insert a new node here.
Right?
So pushback.
Can we say pushback will become order n?
Pushback will become order n as well.
Right?
Similarly, pop back.
To do pop back, you again must reach till this point and say now its next should be null,
not this node.
Right?
So that will again take order n time.
Order n time.
Okay?
You can see pushback and pop back have become order n.
## [39:30]
But there are some ways through which we can make them order n as well.
So point is if we use a doubly linked list, we can make them order n as well.
Now what is a doubly linked list?
Doubly linked list means that you will store address both ways.
So you know its next is this, you know its previous is this.
Next is this, previous is this.
So you can move both ways.
You can move both ways.
Okay?
We will discuss about this in the future classes.
Okay?
Till this point.
This much intro should be fine.
This much intro should be fine.
Okay?
## [40:00]
Everyone good till this point.
This is basically singly linked list.
Singly linked list.
All good till this point.
Yes, correct.
Yes, sir.
Can you maintain a tail node?
Yes.
We will maintain the tail node only.
We will maintain the tail node.
So if you maintain tail node, we can do pushback in order one time.
That is perfect.
But pop back will still be a problem.
Even if you have maintained tail here.
Okay?
And it is said pop back.
But you can move the tail up.
This is the new tail now.
And you cannot go back.
Right?
If you want to have the feature to go back as well.
Then you need a double linked list.
That was what I was saying.
With double linked list, we can make both of them order one as well.
If you maintain a tail, you can only do pushback in order one.
But still pop back will again be in order end time.
Right?
Okay?
All right.
Yes.
So if you maintain a tail node, we can do pushback in order one time.
## [40:30]
That is perfect.
But pop back will still be a problem.
Even if you have maintained that tail here.
And it is said pop back.
This is the new tail now.
And you cannot go back.
Right?
If you want to have the feature to go back as well.
Then you need a double linked list.
That's what I was saying.
With double linked list, we can make both of them order one as well.
If you maintain a tail, you can only do pushback in order one.
But still pop back will again be in order end time.
You know?
Great.
Okay?
All right.
With that, let's start solving some problems based on linked list.
Okay?
Let's start solving some problems.
Okay?
So first of all, first of all is that how we can create our own linked list.
## [41:00]
How we can create our own linked list.
Okay?
So we discussed about this node, right?
We discussed about this node.
I have drawn these nodes with circles.
With circles, right?
But in reality, how you can visualize them is like this.
That you will have, in a node, you will have two fields.
One is this value.
Right?
What value this node is storing.
Second thing is the address of the next node.
Address of the next node, right?
Let's say the current node is created.
Let's say I'll write value next here.
Let's say the current node.
So this is at address 200.
So 200 comes here.
## [41:30]
The value is 20.
The value is 20, right?
Initially, we can say the next for the first node is null.
Let's say you create five nodes here like this.
So it is value 10, value 30, value 50, value 40.
Right?
First node at address 200.
Next is at address 150, address 250, address 49, address 700.
Right?
Currently, we have just created these five nodes in the memory.
Currently, they are not linked.
They are not linked.
Right?
To link them, let's say you want to add this link like this.
## [42:00]
What will you say?
That this node, the next for this node is what?
Is stored where?
It is stored at 150.
So you make this thing as 150.
This is the address of the next node.
Next for this node, 150 is stored at 250.
So you are basically storing 250 here.
Next is at 250, 250.
Next of 250 is at 49.
We will store 49 here.
Then we say this node, 49 at 49 value is 50.
## [42:30]
And the next node is stored at 700.
So 700 is stored here.
700 is stored here.
At 700, the value is 40 and next node is null.
Next node is null.
Because internally, we don't have any links like this.
In memory, this is how the data is getting stored.
The data is getting stored.
I hope this makes sense to everyone.
And you will be only given this 200.
You will only be given this 200.
## [43:00]
Right?
This is only known as the head node.
Right?
The starting point of the list is known as the head node.
It is known as the head node of the linked list.
You will only be given the head node or the address of the head node of the linked list.
Is this part clear to everyone?
And how this will be stored internally in the memory?
This is just for our visualization, right?
This is for us to make things easy.
Because writing this is like very complex, right?
It is easier to visualize like this.
Correct?
Yes.
Perfect.
## [43:30]
So we have value and we have next pointer.
So this time we need to store two things together.
Right?
So we have discussed this already in the sorting class.
When we want to store multiple things together, what do we use?
We use a struct or we use a class there.
Right?
You can create a struct or you can create a class.
Both are fine.
If you create a struct of type node.
Yes?
So in the node, you will store two things.
One is the value.
One is the value.
Second thing is the address of the next node.
Address of the next node.
By default, you can make this thing as null.
## [44:00]
Make it null by default.
I hope this part makes sense to everyone.
You can make this as a class also.
That is also fine.
That is also fine.
That is also fine.
Okay.
## [44:30]
Thank you.
Thank you.
Thank you.
Thank you.
## [45:00]
All right?
Okay.
That is good.
Okay.
So let's start solving some problems based on linked list.
Based on linked list.
So in majority linked list problems, the linked list would already be created.
Okay?
Now, we need to solve some problem based on that.
## [45:30]
Like if I open the assignment, if I open the assignment, let's start with the first problem.
First problem says, we need to print linked list elements.
Right?
So one linked list is given to us and we need to print the list like this.
Okay?
Yes.
## [46:00]
Now, the good thing is you don't need to worry about the input.
You have been given these starter codes in the question itself.
Right?
So if you are coding in C++, Java, Python, JS, you can use the starter code.
Let's say I am coding in C++.
I will open this code.
You can see here, you have a struct node here which stores a value and as a next pointer,
this is the constructor of this node.
If you know, oops, this is good.
Right?
If you don't know, you can just see when you are creating an object or a variable of
type node, then you are setting this value as V.
Right?
And you are making next as the null pointer.
That is the null pointer.
And you can ignore this stuff, linked list.
## [46:30]
This is for the input and purpose.
You can just focus upon implementing this function that is print list.
Okay?
You will have some starter codes.
No need to worry about the input.
Just focus on writing the code in this function.
In this function.
Okay?
If this was in C++, we are coding, let's say in Java, Python, JS.
We will get the starter code for them as well respectively.
Again, just write this function.
Again, just write this function.
Just write this function.
So, if we have provided them in four languages right now.
C++, Java, Python, JS.
If you need any other language, let us know.
We will add that as well.
Alright?
Okay.
If we look at the problem or the code.
## [47:00]
Right?
So, in this problem, the list has already been created.
And we need to print the linked list.
We need to implement this function.
We need to implement this function.
Right?
Yes.
If you see here.
In this function.
What we have been given.
Have we been given the entire list?
Or we are given just the address of the starting node.
What we are given?
We are only given the address of the starting node.
Right?
Right?
We only have the address of the starting node with us.
So, that means.
That means.
If you look here.
## [47:30]
So, this is the problem statement given to us.
We only know about this.
200.
Right?
We only know about this.
200.
Now, using this 200.
How we can fully cover this list.
How we can print this.
These elements one by one.
Let us discuss about that.
So, can we say initially.
Head will be at this point.
Head will be at this point.
Okay.
So, can we just print this 20.
And now move to its next.
That is 150.
Right?
Print this 10.
And move to its next.
That is 250.
## [48:00]
Print this 30.
And move to its next.
Add 49.
We move here.
Print 50.
Move to its next.
That is 40.
Print this.
Move to next.
We reach null.
So, can we say.
As soon as we reach null.
We can stop.
Yes.
As soon as we reach null.
We can stop.
Right?
Correct.
So, how can we code this.
How we can code this.
We can say.
We need to implement a function.
Void.
Print list.
We are given the starting point of the link list.
That is the head node.
So, we have this head node with us.
## [48:30]
We have this head node with us.
Right?
Okay.
Alright.
So, this time we need a loop.
We will say.
While.
Our head node is not null.
While our head node is not null.
What we can do here is.
What we can do.
We can print the value.
Present at this head node.
Okay.
Here is how we can print the value at this head.
So, let's say you are aware about this.
200.
How can you reach this value?
How can you print this 20.
From this 200.
Any ideas?
Okay.
## [49:00]
Yes.
We can use pointers.
Right?
So.
We have 200.
We want to know the value at 200.
Right?
So, we can say go to 200.
And we need the value.
We need the value.
Right?
So, in C++ guys.
We use.
We use.
This arrow operator.
We need the value present at this address.
Okay?
Print this down.
And we can say.
Initially.
Currently.
Your head is 200.
Right?
Now you should move to which point?
You should move to 150.
Go to 150.
Right?
So, I can say.
## [49:30]
Head now should be equal to.
Head now should be equal to.
Head is next.
Head should move to its next.
So, head goes here.
Again.
Head is still not null.
Head is 150.
Head is 150.
Head is not null.
So, we print the value at this address.
And we say.
Move head to its next.
Move head to its next.
Again.
Here.
What happens?
You say.
You are at 250.
Print the value at 250.
You print it.
And now you go to its next.
You go to its next.
Now you are at 49.
You print the value here.
It prints 50.
And you say.
Go to its next.
You go to its next.
## [50:00]
Now.
Head becomes null.
Head becomes null.
You come out of this loop.
And we have successfully printed the list.
And we have successfully printed the list.
Is this idea clear to everyone?
Any doubts?
Anything that is not making sense?
Yes.
I'll pick it up.
Right?
Either you can use the star operator.
Or you can use simply do this as well.
Yes, Ravinder.
So, Ravinder, can we not do head dot value directly?
Yes.
Okay.
So.
Let's see one thing.
Let's see one thing.
Right?
Okay.
Let's say you have a struct node here.
Right?
Let's say you have a struct node here.
Right?
Okay.
Let's say it has a value.
Then you have its next point.
Right?
## [50:30]
Let's say I create one node here.
Node temp equal to.
Maybe node gives some value 10.
Right?
Hmm.
Now, Ravinder tell me one thing.
What is this temp?
Is this temp storing the address 200 in it?
No.
It is the object itself.
It is the object itself.
It is the object itself.
So, I can access it using temp dot data or temp dot value.
And I can do temp dot next.
This can give it for me.
Right?
Right?
So, let's say it has a value.
Then you have its next point.
Let's say I create one node here.
Node temp equal to.
Maybe node gives some value 10.
Right?
Hmm.
Now, Ravinder tell me one thing.
What is this temp?
Is this temp storing the address 200 in it?
No.
It is the object itself.
## [51:00]
It is the object itself.
So, I can access it using temp dot data or temp dot value.
And I can do temp dot next.
This can give it for me.
Right?
I can use dot operator here.
But.
If let's say.
You create a node.
In the heap.
Let's say you create node temp 2.
New node 20.
Right?
Now, in temp 2.
You will have an address.
That is this 200 address with you.
Okay?
You have this 200 with you.
Right?
So, one thing you can do is.
If you do.
Let's say.
Star temp 2.
Now, this star temp 2 is the full object.
It is the full object.
## [51:30]
Same as temp.
Same as temp.
Same as temp.
Now, you need the value at that point.
You can do.
Star temp 2.
Value at temp 2.
And you need.
Dot value.
To do this.
And you can do.
Star temp 2 dot next.
This is the one possible way to write this code.
Or you can write the same thing nicely also.
If you have the address with you.
If you have the address with you.
You can write it directly like.
Just with this app.
This second version is much cleaner.
I hope this makes sense.
Just one doubt.
By the end.
We print l.
Head equal to null.
So, node head pass value only.
Address of head is shared.
Yes.
## [52:00]
Yes, Manish.
Correct.
So, Manish has raised a very good point.
Sir, that if you start moving this head pointer.
Okay.
Just tell me one thing.
If we start moving this head pointer.
Okay.
Just tell me one thing.
If we start moving this head pointer.
Will we not lose access to the given list?
Yes or no?
Just tell me one thing.
If we start moving this head pointer.
Will we not lose access to the given list?
Yes or no?
Just tell me one thing.
If we start moving this head pointer.
Will we not lose access to the given list?
Yes or no?
Just tell me one thing.
Let's say this head has reached at this 50.
Okay.
## [52:30]
So, if we start moving this head pointer.
Will we not lose access to the given list?
Yes or no?
Just tell me one thing.
Is this 50?
At this location 49?
Is it any way to retrieve?
Or to go back?
Is there any way to go back?
Is it possible that we can go back to the original starting one of the list?
What do you think?
No, right?
So, if you start moving this head pointer.
You will lose the access to this given list.
Right?
So, it is never a good practice that you keep moving head.
A good practice is that you maintain head here always.
## [53:00]
Okay?
Always maintain head here.
And you create a temporary variable.
You can create let's say.
One node star.
10.
Or you can call it PTR.
Which is same as head in the beginning.
So, what we are doing is.
Head is initially what?
It is 200.
Head is storing 200 inside it.
So, what do you say?
Create a new variable PTR.
And store 200 in that.
And now use this PTR to travel over the list.
So, head will always be standing here.
And this PTR will keep on moving.
Okay?
So, now we will say while this PTR is not null.
You can say print PTR's value.
And move this PTR ahead.
Move this PTR ahead at least.
Initially PTR is equal to 200.
Great.
You print the value present at 200.
You print 20.
And you say go to its next.
So, next will be this point.
## [53:30]
150 you reach 150.
At 150 you print the value that is 10.
Go to its next now.
Next is at 250 you print this.
You print this 30.
And go to its next.
So, now you print this 30.
And go to its next.
So, now you print this 30.
And go to its next.
So, now we will keep on moving.
So, now we will keep on moving.
Okay?
So, now we will say while this PTR is not null.
So, now we will say while this PTR is not null.
You can say print PTR's value.
And move this PTR ahead.
Move this PTR ahead.
Move this PTR ahead.
At least.
Initially PTR is equal to 200.
Great.
You print the value present at 200.
Go to its next now.
Next is at 250.
You print this.
You reach it.
Now you print this 30.
And go to its next.
## [54:00]
Next is 49.
You reach here.
49 again is not null.
So, you print the value here.
That is 50.
Go to its next.
Next is at.
We are at 49 right now.
Next will be at 700.
You print the value at 700.
That is 40.
You do PTR equal to next.
Next is null.
PTR becomes null.
And now you are finally out of this value.
We have covered all the elements one by one.
Is this part making sense to everyone.
That how we are traversing over the entire list.
Yes or no.
## [54:30]
You never have to write that starter code from scratch anywhere.
Okay.
But still I will discuss this in the next class.
That how we can create our own linked list from scratch if ever required.
Okay.
In CF context you will never get a linked list question.
This is mostly for interviews.
Yes sir.
We can do that as well.
But ideally it is better that you create one new variable and traverse through that.
Traverse through that.
Okay.
It will always be standing at the starting point only.
So that in future if you want to access it again.
## [55:00]
You can access it.
You can access it.
Okay.
Is this code clear to everyone?
That technically how we are traversing over this linked list.
Yes.
Internally this thing is being stored like this.
Correct.
So your PTR would be 200.
Then you say print this value.
Go to 150.
You reach here.
You print 10.
Now go to 50.
Print 30.
Go to 49.
Print 50.
Go to 700.
Print 40.
Go to null.
Null means stop.
Our process ends.
Our process ends.
That is how this thing will be stored in the memory.
## [55:30]
Okay.
All good.
In interview it is not asked to create a linked list.
No.
Very less chances.
Even if you are asked I will discuss in the next class.
Don't worry.
Okay.
Okay.
Guess we can do one more thing here.
Instead of writing node* here.
We can use the auto keyword as well.
We can use the auto keyword as well in C++.
It will determine automatically the type of this PTR.
It is of type node*.
This will also be of type node*.
This will make our life much easier.
## [56:00]
You can write the same thing also.
That is also fine.
If you want you can use the auto keyword as well.
You can use the auto keyword as well.
Okay.
Let's say now if you wanted to write the same code in Java, JS or Python.
What will change there?
What will change?
Guys only one thing will change.
In Python, Java or JS.
Only one thing will change.
That is wherever I am using this arrow.
You can simply use a dot operator.
## [56:30]
Okay.
Replace this arrow with a dot.
The dot will work perfectly fine.
With a dot.
So, if I am writing the same code in Java.
What I will do?
What I will do?
I will just make this thing as dot.
Make this thing as dot.
That is it.
And you can just check how to write null in your language.
So, you can let's say in C++.
There are three ways to write null.
In C++ you can write null like this.
All caps.
Or you can write it like null PTR.
In small.
NULL PTR.
Or you can just write zero also.
That is also fine.
Address zero is given to null.
Okay.
So, here not equal to zero.
Not equal to null PTR.
## [57:00]
Everything will work.
Everything will work.
Okay.
I think in other languages.
You can simply write null in small.
This should be fine.
I think in other languages.
Okay.
I hope the code makes sense to everyone.
The logic makes sense to everyone.
So, whenever you need to traverse the linked list.
You can always use this kind of loop.
You can always use this kind of loop.
Good to go?
All good?
All good?
Okay.
Now, let's go.
Let's go.
Python, I think it's none.
Python, it's none.
Python, it's none.
In Python, you write none.
Thanks for the correction.
In Python, you write none.
In Python, you write none.
Thanks for the correction.
In Python, you write none.
Alright.
## [57:30]
In Python, you write none.
In Python, you write none.
Thanks for the correction.
In Python, you write none.
Alright.
Everyone can solve the first question very easily, right?
Okay.
Now, if you look at the problem statement, we need to print the elements in this fashion.
But the code that we have written, that will just print 1, 2, 3, 4, 5 for us.
## [58:00]
So, let's also print this arrow.
Let's also print this arrow, right?
Instead of a space, give a space, print an arrow, then do this.
Okay?
So, this will now print what?
This will print 1, then arrow, 2 and arrow, 3 and arrow, 4 arrow, 5 arrow.
And you can print this null or x after the loop.
You can print this null or x after the loop.
Okay?
I hope this makes sense to everyone as well.
Just to match the expected output format, we can make these small changes.
## [58:30]
We can make these small changes.
Alright?
Okay.
So, let's take a quick 5 minutes break, then we will continue with the remaining set of
problems.
Okay?
It's 9:55 right now.
We'll continue from 10.
So, we have now a small break till 10 PM.
Okay?
If you want, you can quickly go through these notes and let me know if you guys have any
doubts.
So, I'll see you guys in 5 minutes.
Thank you.
## [59:00]
Thank you.
## [59:30]
Thank you.
## [60:00]
Thank you.
## [60:30]
Thank you.
## [61:00]
Thank you.
## [61:30]
All right, everyone.
## [62:00]
Is everyone back?
Shall we continue?
Yes, all good?
Great.
So, before the break, we just discussed that if we have to print all linkless elements,
how we can do that?
The idea was very simple.
The idea was very simple that you create one temporary or this PTR, right?
Using this PTR, we can cover the entire list one by one, right?
PTR is here.
Print 20, go to its next.
Print 10, go to its next.
Print 30, go to its next.
Print 50, go to next.
Print 40, go to next.
## [62:30]
Oh, now it became null.
We can finally stop the loop.
So, loop will always look something like this.
Something like this.
So, even if I have to code and submit this right away, let's try to submit this as well.
It's not very hard.
It's very easy.
Okay, let's see if I can log in here.
Yes, finally, let's open the group again.
## [63:00]
Already solved some of them.
Okay.
No problem.
Let's just open it.
Print link list elements.
Okay.
So, I'll copy the starter code.
Let's have some popping from C++.
So, you can paste this code here, right?
And now, no need to worry about the starter code.
Just worry about writing this function, right?
Print list.
So, we'll receive one head node in this print list function.
## [63:30]
So, what we can do?
We can say we want to print this entire list.
So, first of all, create a PTR.
Auto PTR equal to head.
Okay.
We need to cover the entire list.
So, we'll say we need to write a while loop while PTR is not null.
First step is to print the value at this PTR, PTR's value.
Print a space.
And now, move this PTR to its next node.
To its next node.
That's it.
And you can eventually do whatever is required, right?
This is how you can cover the entire list.
Cover the entire list.
Let's test it for a sample.
## [64:00]
So, input is this.
Let's copy the input.
Okay.
So, guys.
If I try to submit this code, will this work?
Will this get accepted?
Or will I get a wrong answer?
What will happen?
Wrong answer.
Why?
Because if you see here, output format is not matching.
So, let's fix the output format.
So, we need to print an arrow after every element and a space.
And we need to print one X also at PTR, like this.
## [64:30]
Now, let's see if this works.
I put one extra space.
Let's remove this space from here as well.
You know, this looks fine.
One in this.
Yes, looks fine.
Let's submit this code.
Let's submit this code.
Easy, right?
Now, our life would become more easy.
Life would become easier.
Because we don't have to worry about the input.
We just need to implement.
Just need to write this simple function.
Link list is already created for us.
Yes, this works.
Everybody is clear to everyone?
Easy, right?
## [65:00]
Okay.
Now, let's try to solve the next problem.
Next problem is what?
Let's see.
This next problem says we need to find the length of the link list.
So, given a list, we need to find the length of the link list.
Alright.
So, if you look at the starter code, we have this find length function that we need to implement.
That we need to implement.
Okay.
There is any idea on how we can find the length of the link list?
How we can find the length of a link list?
## [65:30]
Is there any inbuilt way available through which we can print the length of the link list?
Count heads, count plus plus, right?
Yes, Ravinder, perfect.
So, yes, Ashish.
Can we just take count and traverse, right?
We can keep increasing the count as soon as we see the notes.
Right, Rishikesh, that is perfect.
Yes.
Okay.
Naresh says just print the input N.
So, Naresh, it is not allowed for us to change this code.
So, you cannot change this code.
Keep it same.
Keep it same.
Just focus on writing this function.
Now, you don't have access to N.
That was in the main function, right?
You just can change the code here.
## [66:00]
So, we need to count the notes manually one by one.
So, I can say, I can write the same loop to traverse, so auto, ETR equal to head, while this ETR is not null.
We were printing the elements right now.
Now, we need to count them.
So, I will create one length equal to zero variable.
I can say length plus plus, right?
And move to the next one.
ETR equal to ETR.
Next.
And return length from it.
Return length from it.
That's it.
Let's test it out.
So, we get 5, that is perfect.
Yes.
So, this should most likely work only.
Let's try to sum up this.
## [66:30]
I hope this makes you super easy, right?
Instead of printing, just count the number of nodes.
That's how we can traverse through the entire link list.
This works as well.
This works as well.
All right.
Great.
Let's move to the next problem.
Next problem says, we are given a link list, head of a link list, and one integer x.
We need to count how many nodes in the link list have value equal to x.
Is it also easy?
So, in this, we are given this list.
## [67:00]
We need to count how many times 2 appears in this list.
So, 2 appears 3 times.
So, 1, 2, and 3.
We need to find this value 3.
We need to find this value 3.
The count of x.
So, let's look at the starter code.
In this code, we just need to complete this function, which is count how many times x is appearing in this list.
So, it's what we can do.
How we can count how many times x is appearing.
Simple, right?
Just traverse the link list.
Just simply traverse.
So, you do auto ptr equal to head.
## [67:30]
While ptr is not null.
To print that, you can just do see out ptr's value.
But, here we need to count, right?
So, we will maintain a counter.
We will say, if the value at this point is equal to x, do count plus plus and always move one step ahead at every step.
And return this count at the end.
Is this code clear to everyone?
Like, what we are doing here?
So, 1, 2, we have 6 elements.
We need to count double time.
2 is appearing.
## [68:00]
Easy, right?
We can easily now solve traversal-based problems on link list.
Simply traversal link list, right?
The template is same.
The template is same, right?
To write code like this, you first of all create a ptr.
While it is not null, while you have not reached the end, print the value and move to the next one, move to the next one.
The template is same.
Guys, next problem is, next one is that we need to find the minimum element present in the link list.
## [68:30]
Guys, how we can find the minimum element on the link list?
Just run up, it's correct, it is perfectly fine.
Just we can do simple comparison, right?
Simple comparison like arrays, just traverse, right?
Okay, perfect.
Again, copy the starter code.
Start writing from there.
Guys, can you see?
Because we have this starter code with us, right?
The whole, like, the mess of input-output is now fixed, right?
## [69:00]
We just need to focus upon this part only.
That is so simple.
Now, given a link list, we need to find the minimum element from the link list.
So, to find the minimum, we need to traverse to every node one by one, one by one, right?
So, we can create auto ptr equal to head.
We can have the same loop, right?
While ptr is not equal to null, we will have ptr's value, right?
And we can do this comparison.
All right.
Now, guys, very first thing.
Let's say I create one int answer.
We want to find the minimum, right?
So, initially, what value we should keep here?
What value we should keep here initially?
## [69:30]
Can you even tell me?
If we are finding the minimum, what value we should keep here?
Head's value.
Can we just keep head's value here?
Right?
Assuming the first element is minimum.
And here you can do the comparison, simple comparison, right?
You can say answer is equal to minimum answer, ptr's value.
And move this ptr to its next.
And then return answer at the end.
I hope this code makes sense to everyone.
I hope this code makes sense to everyone.
## [70:00]
What if negatives exist?
Okay, Narish.
So, let's do one thing.
Let's say the given list was minus 7, minus 8, minus 10, 5, and 3.
So, Narish, in this list, in this list, what is the minimum element here?
In this list, what is the minimum element?
Minimum is minus 10, right?
So, what will happen we're seeing?
Initially, we've assumed the answer is minus 7.
Great.
Ptr is at this minus 7.
Go to its next.
Compare.
So, still at this point, minus 7 is the winner.
Minimum element till now.
Go to the next element.
Minus 8 is even smaller.
Answer becomes minus 8.
## [70:30]
Minus 10 is even smaller.
Answer becomes minus 10.
5 is bigger.
So, it gets ignored.
3 is bigger.
It gets ignored, right?
We stop.
We have answer as minus 10.
So, this should take care of negatives also.
Right?
This should work.
This should work, right?
Let's try to submit this.
Let's try to submit this.
Let's see what happens.
Guys, we got a runtime error on test 4.
## [71:00]
We got a runtime error on test 4.
Why did it happen?
Why did this happen?
If we look at our code,
I think we are still using the same loop only
that we already used in the previous problems.
So, this should not be a problem.
This should not be a problem, right?
What different thing we have done here is
we have done this part.
This can be a problem.
Is any idea that why this can be a problem?
## [71:30]
Yes.
Yes, correct.
Yes, it is possible.
It is possible that the given list was empty.
And it says,
if the list was empty,
return minus 1.
Okay, that is fine.
That is fine.
But guys,
if the list is empty,
if the list is empty,
that means,
that means,
what will be the given value of this head
if the list is empty?
Head will be equal to null.
That means,
there is not,
there is not even a single node
in this list right now.
Head is null.
So, when you reach here,
you're trying to access null's value.
## [72:00]
You're trying to access null's value.
This is a problem.
If you try to access any property of null,
if you try to access
any property of null,
that will lead to a runtime error.
That will lead to a runtime error.
Is this point clear to everyone?
That's why we're getting a runtime error here.
Because we cannot access any property of null.
Null means nothing.
So, if there is nothing,
how we can access its value
or anything,
any property?
## [72:30]
Right?
Now, the problem is,
problem is this, right?
Now, the question is,
how can we fix this?
How we can fix this problem?
We know,
our code is failing
when this head is null,
when the list is empty.
So, we can have
one edge case.
We can just check at the top.
If head was null,
if head was null,
if the list was originally empty,
return minus one
as mentioned in the problem statement.
This is the edge case
that we are handling.
This is the edge case
that we're handling.
If the list was empty,
just return minus one.
If the list was not empty,
apply this logic.
## [73:00]
Apply this logic.
Right?
Now, this code should work.
Now, this code should work.
It should most likely work.
Yes, this works.
Looks good.
Is this concept clear to everyone?
Whenever you're solving
linked list problems,
always be careful.
Always be careful
## [73:30]
that list can be empty.
And if you try to access
any property of null,
that will lead to a runtime error.
So, be very careful of this.
Be very careful of this.
Okay.
We have some questions.
What not,
why not,
can we put answer as intmax?
Anurag, we can do that as well.
That is also fine.
You are saying
you can put intmax here
because you want to find
the minimum element.
This will also work.
This will also work.
If you try to submit this,
this will also work.
This should also work.
There is no problem.
## [74:00]
Okay.
But if you are saying
that you can remove
this edge case altogether,
then this will not work.
This will again lead
to a wrong answer.
Can you tell me
why this thing
will give us a wrong answer?
What's wrong here?
Yes, Narex, exactly.
It is same as arrays only,
but the way to traverse
has changed, right?
We cannot have a normal for loop.
We have to use pointers
to traverse the list.
## [74:30]
That is the whole point.
Okay.
Is any problem here?
Any problem in this code?
Like, tell me one thing.
Will this code give accepted?
Will this give a wrong answer?
Or will this give a runtime error?
Okay.
Many of you feel
this will give runtime error,
but this will not give runtime error.
Why?
## [75:00]
Let's discuss that.
Accepted it will not give accepted.
I'll come to that.
It will not give runtime error as well.
Why?
Run, you will say that
you can get runtime
because head can come null.
Okay.
Let's say head is null.
Any problem with this line
if head is null?
No problem.
Any problem with this line
if head is null?
No.
What you're saying is
you're saying that
PTR will become null.
That is not a problem.
You come into this while loop.
It says why PTR is not null.
PTR is already null.
So you will not enter this while loop.
You will not enter the body of this while loop.
You come outside.
Return intmax directly.
Right?
So if the input is empty list,
## [75:30]
if the input is empty list,
I think we will not get a runtime error.
Correct?
But we will get a wrong answer.
Why will we get a wrong answer guys?
What is the problem?
Because it was mentioned
that if the list is empty,
if the list was empty,
you need to return minus one.
So can I make this answer
as minus one directly?
Will this code work?
Will this code work?
What do you think?
No.
This code will again not work.
Why?
## [76:00]
Because let's say
if I give you a list like this.
One, two, three, null.
Now you want to find
the minimum element here.
You have assumed
answer is minus one.
Then you will compare
this answer with this one.
At this point,
answer will remain minus one only.
Answer remains minus one only.
Answer remains minus one only.
You come at the end,
answer remained minus one only.
But the minimum element
of this list was one,
not minus one.
Right?
There is a problem
with this as well.
Yes or no?
Yes, you cannot
initialize answer
with minus one as well.
So how do you fix this?
Exactly.
## [76:30]
So what is the thing
that is causing us a problem?
That is the null point.
Right?
That is the empty list condition.
So just handle
that empty list condition
separately like this.
And then at this place,
you can either use
intmax
or you can use
heads value.
The value of the
very first node.
Both are equally good.
Both are equally good.
Is this point clear to everyone?
That how we can find
the minimum element
of the linked list?
We have learned
a lot of things
by solving this problem.
Very important thing here
is the empty thing.
## [77:00]
You cannot access null property.
You cannot access
any property of null.
That will lead to
a runtime there.
Please be careful of that.
Always be mindful
that what will happen
if the given list was empty
and how to handle that.
Handle it separately
and solve separately
for the remaining cases.
Okay?
All good?
Any doubts in this part?
Any doubts in this part?
Most of the times
you will need that in this case.
So just be careful for that.
## [77:30]
Okay.
Sure.
I think we can now
easily solve
these traversal-based problems.
We can simply print the elements.
We can find the length.
We can count
how many times
x is appearing in the list.
We can find minimum also.
Okay?
Now let's solve the next one.
Next one is quite interesting.
Okay.
So this next problem says
that we are given again
the head of the single linked list.
We are given the head node
and one integer k.
Now we need to find
the value of the kth node
in the linked list.
All right.
So let's say
we are given this list to us.
So I'll just draw this quickly.
## [78:00]
Let's say we have this list with us.
This is 10.
We have 20.
We have 30.
We have 40.
We have 50.
Okay?
Address list is 100.
Address 90.
Address 60.
Address 56.
Address 99.
Or maybe let's make it
25.
Okay.
Let's add the links here.
The next for this would be null.
## [78:30]
Next for this would be null.
Okay.
So you are given the head node.
You are given the head node.
This thing.
This thing is given to you.
This thing is given to you.
Along with this head node,
you are given a value k.
Here k is given as 3.
That means you need to find
the third node of the linked list.
So third node of the linked list
would be this 30.
So return 30.
30 is the third node
of this list.
So is there any direct way
like arrays?
Like we can return something
like a of k minus 1.
We could have done this thing
in arrays, right?
## [79:00]
But this time we have a linked list.
So this head node
is not 100% aware.
This head node only knows
where its next element lies.
It doesn't know
where its third element lies.
Is that clear to everyone?
So we need to reach
the third element step by step
in this step by step
fashion using a loop.
Okay.
Is this pointing to everyone
that we need a loop
to reach that kth point?
Right?
Right.
Okay.
Now how we can write that loop?
How we can write that loop?
What we can say?
Let's say,
## [79:30]
can we say
if k was given as 1?
If k was given as 1,
then head was the answer itself.
Then head was the answer itself
if k was 1,
that means
we do not even require
to run the loop.
So loop should run
we can say 0 times.
And we can return the 10 directly.
Yes.
Guys, if k was 2,
if k was 2,
then initially our PTR
will be here
to reach the second node.
How many times
we should run the loop?
## [80:00]
One time?
Move here.
If you want
to find the third node,
that means
can we say
you have to take
two steps,
1 and 2.
So loop should run
two times.
Is everyone getting this point?
Can I say
if we want
let's say any kth node,
we need
to run the loop
k minus 1 times.
Yes or no?
So can I write
some code like this
that we start
from head node.
## [80:30]
I can write a loop
that will run for
k minus 1 times.
And I can simply
do here
PTR equal to PTRs.
Next.
And once you
come out of this loop,
you can return the
value at this PTR.
How many of us
are able to understand
this solution?
This code?
That how we can find
the kth node
given in the link list?
Great everyone.
## [81:00]
Any doubts with this?
Any doubts in this?
Let's say you wanted
the fourth node.
To reach the fourth node,
you need to
move this PTR
three times ahead.
One jump,
second jump,
third jump.
You have reached
your destination.
Return the value from it.
Return the value from it.
That's it.
So sign is clear
about the other people.
Is everyone else also clear?
Yes?
Okay.
So this code
should most likely work.
Let's try to submit this code.
## [81:30]
So find kth.
So we say
auto
PTR equal to this head.
So we need to run this loop
k minus one time.
So for int i equal to one,
i less than equal to k minus one,
i plus plus,
PTR equal to PTRs next
and return
PTRs value.
That's it.
Simple code.
Let's try to
submit this.
This is problem E.
Again,
## [82:00]
we have got a runtime error
on test two.
On test two.
Okay.
So whenever you get
a runtime error,
what is the first thing
that should come to your mind?
That what if the list is empty?
Yes.
What if the list is empty?
So it is mentioned
that if the kth node
does not exist
parent minus one
or return minus one,
right?
Yes.
## [82:30]
If you look here,
you have said that
the number of nodes
can be till 10 to the power 5.
But the kth node
that you have to find
can be till 10 to the power 9 also.
What does this mean?
It means,
let's say we have
this linked list with us,
right?
Guys,
what if I ask you
that you have to find,
let's say,
the 7th node
from this linked list?
Is it possible
to find the 7th node
of this linked list?
No, right?
If you look here,
you only have how many nodes?
You have
1, 2, 3, 4, 5 nodes.
You only have
these 5 nodes with you.
So the 7th node
will not exist.
## [83:00]
In that case,
you should return
minus one.
You should return
minus one.
So what we can say,
what we can say,
while we are traversing,
while we are traversing,
if we have reached null,
so at this point
what is happening is,
so to reach 7th node,
we are saying
take 6 jumps.
1, 2, 3, 4, 5, 6.
Here is the problem.
We are saying
PTR equal to
PTR is next.
So can we say,
as soon as
the PTR has become null,
as soon as this PTR
has become null,
we can stop
and return minus one
from there.
Yes or no?
Yes.
## [83:30]
Can we say here,
if after this step,
if PTR
has become null,
just return minus one
directly.
Is this check
clear to everyone?
Otherwise,
we can keep
on doing this process.
That is completely fine.
Yes or no?
Yes.
Okay.
Let us try to submit this.
Let us try to make
these changes.
So we are saying,
if at any point
PTR became null,
return minus one
from there,
return minus one.
That is it.
## [84:00]
All right.
Can there be
any other problem?
We have reached
test case 4.
Okay.
Okay.
Again,
run time error
on test 4.
Again,
as we are getting
a run time error,
that means,
again,
we are trying to access
some property of null.
Some property of null.
Guess which case
we have missed?
Did we check that
empty list?
Let's see what happens
if we get one empty list.
Head is null.
Head is null.
## [84:30]
We come inside,
we say,
PTR is equal to null
ka next.
Oh,
this can be a problem.
This can be a problem,
right?
But we know that
this code will work fine
if head is not null.
So let's handle that
separately.
We can say,
if the list was
empty initially,
if it was null,
just return minus one.
So as I said,
always be careful
of this null check,
this empty list check.
Now this should be fine.
## [85:00]
Now this works,
right?
Is this clear to everyone?
How we have handled
every case
in a proper way?
In linked list,
you will see this very often.
Getting runtime errors.
So don't get disheartened,
right?
Just think that
where can your code fail,
right?
It is for trying to access
something that is null.
So trying to access
some property of null,
that is causing violation.
So we need one empty list
check here
and we need one null check here.
That's it.
Repeat last part sir.
## [85:30]
Is it clear?
Should I repeat once again?
You mentioned it
last two minutes ago.
Just want to confirm.
So we'll keep it
till here only for today,
right?
We have discussed
the first five problems
we've discussed
the intuition that
why do we even
need linked list,
right?
There are some more
applications,
some real like use cases
that we'll discuss
in the upcoming classes,
okay?
There'll be two more
classes for linked list.
One will be on Thursday
and one will be next week
on Tuesday, right?
Now we will,
in the next class
we'll solve
the remaining three problems
as well.
You can try them out
on your own,
you can solve them
very easily
by finding some length
## [86:00]
and all, right?
But we have some
better solutions also
without finding the length.
That we'll discuss
in the next class.
I hope everyone
was able to understand
that how we can solve
the first five problems.
They're simple
some traversal
paste problems only.
You only need that
while loop.
That will be enough
to traverse
the linked list, right?
So please make sure
you complete the assignment
at least till five problems.
If you have time,
try to attempt
the next three problems
as well, okay?
Now take some doubts
for the next five minutes
then we'll call it.
Okay,
## [86:30]
I suppose you haven't
said anything
so I'm assuming
that you are clear now.
She says yes,
that's correct,
that's correct.
Yes,
using slow and fast
pointer we can solve
the middle one.
Yes, we'll discuss
that in the next class.
Okay,
so nowadays
I'm not able
to attend the classes
live but I'm watching
every recording
and have also
waited to the assignment
so far also contest.
Preparing for placements
only to strengthen
DPN graphs.
Okay,
so there's some
best practice resource
for DP and graphs.
So you need
practice questions
or you need
some YouTube playlist
## [87:00]
to let's say
learn those topics.
What are you searching for?
Practice questions
you're asking for?
Okay,
DP and graphs.
So DP and graphs
you need practice questions.
All right,
so I've covered
DP and graphs
in the offline bootcamp.
Okay,
I've covered DP
not completely covered
till now but yes,
I have some starting questions
so if you want
I can share that.
You can start from there.
Okay,
and once you are done
with that
you can let me know
I can give you
the rest of the
problems.
If you want to learn
from scratch DP and graphs
## [87:30]
it will take us
some time to learn that
because then we still
need some weeks
to complete the current
slavours.
You can check out
Stryver's playlist
that is also good
on YouTube
that is also fine
for interviews and all.
So you told CF contest
don't have link list
question.
There is any reason
for that?
So link list
like as you have
seen on CF,
right?
So on CF
I'm not asking
you guys
to create your own
link list.
What I'm asking
is that you are
already given a link
list
and you need to
solve some problem
based on that.
Whereas on code forces,
right?
So on code forces
generally
how you are given
## [88:00]
problems?
You are never given
a starter code
on code forces,
right?
You are always given
a story based problem
that you have a story
given to you,
right?
Now use whatever you
want.
Use arrays,
use graphs,
use trees,
use segment trees,
whatever you use,
whatever.
Just try to solve
this problem.
Okay?
But bear as on lead
code.
So you go to lead
code,
link list,
lead code.
You will get
those proper
questions that are
as in interviews.
So there,
what will happen?
You will be given
the starter code as
well.
You will just be
asked to write
the function,
complete the function.
Like remove
## [88:30]
nth node from
the end of the list.
Right?
So given the link
list,
you will remove
this node
and return
this new list.
Right?
So you will be
given link list
kind of problems
on lead code
or GFG
or in your
interviews.
You will not
get these problems
on link list.
Whereas I have
personally used
link list on
code forces to
optimize some
of my solutions.
So that is
still possible.
Right?
So having
knowledge of
link list is
still useful in
some of the
problems while
doing CP as
well.
I have used
on code forces,
I have used
on ad coder
as well.
But we have
some different
ways to solve
that as well
without link list
so that is
completely fine.
## [89:00]
But for
lead code and
interviews link
list is
like compulsory
for CP it
is like
something that
is obsolete.
For learning
you can check
out stipers
playlist that
is good for
DPN graphs
you can check
that.
If you want
to learn it
right away
but we will
cover that
in much more
detail.
Q&A.
Very big
question.
I want to
share something
asking a
question.
Nice.
Very good
## [89:30]
research.
For the
remaining
problems
I couldn't
even
understand
the
approach
or
get
the
gist
of
them.
Similarly
on 12
June
I couldn't
leave graphs
what was
going on.
Later I
tried to
absolve
those problems
what I
noticed
was most
problems
after B
were based
on graphs
DP and
segmentary.
So
on lead
code
second
problem
was also
required
segmentary
or DP.
both are
good.
You can
check out
any of
them.
Both
are
good.
CF
CF
you got
second
problem
on DP
or
## [90:00]
graphs
in
div
3.
That is
not
possible.
It should
be easy.
I'll just
quickly check
what did
you get
in
last
div
3.
Lead
code
sometimes
is messing
up.
Right?
Sometimes
they
get very
tough.
But
CF
is quite
consistent.
They
should
not
give you
second
problem
DP
graph
or
something
So
say
about
div
3.
If I
open
editorial
second
one
says
this
## [90:30]
doesn't
look like
DP.
It looks
like
some
simple
like
some
counting
problem.
Some
simple
modulo
and then
some
counting.
First
one
should
be
simple
simple
type.
Third
one
again
some
math
space
problems.
Then
maybe
from
D
you
can
get
some
DP.
That
is
what
I
feel.
On
lead
## [91:00]
code
I'll
check
for
lead
code
as
well.
What
did
you
get
in
the
last
contest?
So
what I'm
saying
is
there
can
be
some
solution
with
DP
also
but
without
DP
also
we
can
solve
these
problems.
Frequency
balance
I.
What
is
the
given
problem?
Let's
see.
frequency
balance
subarray
contains
only one
distinct
value.
It
is
frequency
balanced.
Okay.
## [91:30]
We
have
all
same
elements
in
the
array.
Otherwise
there
must
be
a
positive
integer
f
such
that
every
distinct
value
in
the
subarray
occurs
either
f or
2f
times and
both
frequencies
occur
among
the
distinct
values.
Longest
frequency
balance
subarray
constraints
10
to
power
3.
So
as
soon
as
you
see
constraints
10
to
3.
What
does
that
mean?
What
can
you
do
here?
Can
you
do
n
square?
Right?
So
you
can
see
like
as
soon
as
I
saw
the
problem
first
thing
I
checked
was
the
constraints.
## [92:00]
It
is
10
to
power
3.
So
you
can
simply
apply
the
carry
forward
idea.
You
can
simply
write
a
loop
like
this
for
int
l
equal
to
0
l
less
than
n
l
plus
plus
plus
you
can
create
a
map
sort
of
something
right?
You
can
create
a
map
here.
Then
you
can
start
extending
the
current
sub
array
from
l
r
plus
plus
you
can
say
map
of
nums
of
r
plus
plus
plus
right?
And
you
can
check
## [92:30]
that
if
everyone
is
taken
f
times
if
everyone
is
taken
either
f
times
or
two
f
times
then
we
can
do
answer
plus
plus
equal
to
so
we
would
want
that
everyone
should
have
either
f
frequency
or
2f
frequency
and
we
need
to
find
the
longest
such
sub
array
it's
not
that
difficult
if
I
spend
5-10
## [93:00]
more
minutes
I
can
solve
this
problem
right?
Just
start
from
this
side
that
n
square
is
still
possible
to
solve
this
problem
again
we
don't
need
any
dp
here
right?
that
simple
set
maps
are
enough
that
already
covered
in
the
classes
side
yes
maybe
from
c
what
is
let's
look at
c
as
well
2d
ra
units
ij
capacity
ij
rating
of
device
in
all
units
choose
device
i
not
in
use
before
some
sys
## [93:30]
then
maximum
possible
sum
of
devices
constraints
10
to
about
5
okay
m
unit
dot
length
n
is
units
i
dot
length
okay
m
into
n
is
this
so
we
need
to
find
maximum
possible
sum
of
the
ratings
so
rating
has
many
questions
all
its
units
I
didn't
understand
the
question
I
need
to
read
it
again
device
0
it
is
3
device
1
sum
of
ratings
is
this
so
we're
## [94:00]
trying
to
find
some
maximum
possible
sum
right
I
have
not
it
properly
but
what
I
feel
is
we're
trying
to
find
maximum
something
right
so
there
are
three
possibilities
in
this
either
this
will
be
a
DP
problem
this
will
be
a
simple
greedy
or
sorting
kind
of
problem
or
this
will
be
a
binary
answer
problem
I
think
with
these
three
techniques
we
can
solve
this
problem
if
I
read
it
carefully
spend
some
time
I
read
it
when I
am
fresh
so
I
think
one
of
these
three
should
work
here
this
is
what
I
feel
this
will
come
with
experience
for
short
can you
## [94:30]
share
those
offline
yes
yes
share
that
just
ping
me
on
discord
I
share
the
link
with
you
or
maybe
let's
check
offline
videos
if
possible
okay
I'll
check
that
as
well
okay
last
two
questions
my
concern
is
that
while
I
don't
have
any
pending
class
I
also
don't
have
much
extra
time
to
independently
learn
an
entire
new
terms
from
the
course
okay
so
what
I
would
suggest
is
that
you
follow
the
course
what
is
going
on
right
and
whenever
you
get
time
try
## [95:00]
to
give
contest
try
to
solve
as
possible
if
let's
say
the
question
that
you
were
not
able
to
solve
was
from
the
topic
that
you
already
covered
then
you
must
up
solve
that
but
if
it
is
something
that
we
have
not
studied
right
now
you
may
choose
to
skip
it
for
now
and
try
to
revisit
later
once
we
have
learned
that
topic
is
that
fine
but
I
would
still
recommend
you
give
the
contest
because
that
will
## [95:30]
we
have
diff
2
educational
and
those
kind
of
contests
so
for
that
as
I
recommended
that
do
not
rely
on
CF
too
much
better
would
be
that
you
start
taking
part
in
the
ad
coder
contest
they
happen
regularly
on
Saturday
530
PM
530
PM
to
710
PM
their
level
is
same
as
a
diff
contest
so
these
would
be
the
good
contest
to
participate
in
so
what
I
would
recommend
that
you
should
aim
to
solve
at
least
3-4
problems
in
most
contests
if
## [96:00]
the
contest
is
easy
you
can
target
the
fifth
one
as
well
consistently
give
these
contests
and try
to
solve
one
problem
you
should
be
learning
at
a
very
good
pace
so
apart
from
contest
where you
grinded
the
topics
let's
say
I
want
to
make
my
topic
strong
let's
say
I
want
to
make
my
DP
strong
right
have
you
guys
heard
of
CSES
this
is
a
great
resource
very
good
questions
on
CSES
if
you
have
time
you
can
solve
some
problem
from
CSES
they
have
very
good
## [96:30]
ideas
very
good
standard
ideas
that
very
frequently
repeat
in
many
contests
these
kind
of
problems
let's
say
I
want
to
make
my
DP
strong
so
what
I
will
do
is
I
come
here
and
try
to
complete
this
problem
set
for
graphs
I
can
solve
this
part
for
sorting
searching
I
can
solve
this
part
for
range
query
segment
you
have
problem
set
topic
wise
that
is
why
it
could
apart
from
CSES
I
want
to
do
more
DP
so
we
have
ad
coder
DP
contest
as
well
this
is
again
a
very
good
space
to
practice
DP
so
## [97:00]
I
practiced
on
ad
coder
I
practiced
on
CSES
I
but
if
you
have
time
depending
on
the
goal
let's
say
if
you're
just
targeting
interviews
not
CP
or
ICPC
you
can
just
stick
to
lead
code
and
solve
try to
solve
the
problems
from
lead
code
that
would
be
good
and
on
lead
code
do
not
solve
a lot
of
easy
problems
solve
more
medium
and
hard
problems
it
is
generally
said
that
on
lead
code
always
maintain
a
ratio
of
## [97:30]
if
you
have
time
targeting
CP
ICPC
you
can
practice
on
CSES
you
can
practice
on
ad
coder
you
can
practice
on
CSES
these
three
will
be
the
good
platforms
to
practice
at
so
targeting
just
interviews
practice
on
lead
code
that
is
how much
chances are there
that current
contest
questions are getting
asked in interviews
nowadays
so
depends on
the company
right
so
if
## [98:00]
you talk
about
the
fine
companies
they're
mostly
still
asking
the
standard
questions
so
there
are
two
aspects
right
so
let's
say
you
apply
to
a
company
so
first
thing
that
can
be
there
is
an
online
assessment
this
is
same
as
the
contest
that
we
give
these
are
same
as
the
online
contest
that
we
give
on
code
forces
you
will
be
asked
to
give
a
contest
maybe
hacker
rank
hacker
earth
let's
say
you
will
be
given
around
1 hour
30
minutes
and
## [98:30]
you
get
let's
say
some
3
4
problems
to
solve
and
the
cutoff
can
be
you
need
to
solve
at
least
3
plus
problems
if
you
clear
this
round
then
you
make
it
to
the
interviews
and
in
interviews
you
will
be
most
likely
asked
some
standard
questions
that
we
are
doing
in
classes
right
like
we
will
do
reversal
linked
list
and
we
have
done
the
end
going
problem
those
kind
of
questions
can
be
asked
in
interviews
and
so
on
right
whereas
in
the
online
assessment
part
you
will
be
asked
more
CP
style
questions
## [99:00]
that
you
get
in
these
contests
so
we
need
to
go
through
these
both
stages
because
you
can
only
sit
for
interviews
once
you
clear
these
ways
that
people
say
that
it
is
good
that
you
do
CP
so
that
you
don't
miss
out
on
these
opportunities
if
you
get
a
referral
at
some
places
so
this
round
may
get
skipped
and
you
can
directly
move
to
this
interview
part
also
but
this
can
happen
also
so
it's
good
that
if
you
have
time
practice
for
this
as well
this
will
be
sometimes
happen
sometimes
not
happen
but
this
will
happen
always
so
better
to
maximize
your
time
here
and
if
you
have
time
if
you
are
currently
in
## [99:30]
so
if
you
have
your
round
coming
up
what
I
would
recommend
is
that
you
check
out
the
past
year
interview
problems
that
what
they
generally
ask
in
interviews
you
can
get
them
on
geek
for
weeks
and
## [100:00]
if
you
have
your
friends
or
some
network
who
are
currently
interviewing
for
the
same
role
you
can
ask
those
people
as
well
what
kind
of
questions
are
coming
nowadays
what
they
are
getting
asked
you
can
just
spend
more
time
on
that
no
need
to
practice
anything
randomly
right
now
yes
so
what
you
mentioned
is
more
towards
the
cb
side
not
the
dsa
side
so
## [100:30]
we
don't
cover
the
first
priorities
to
cover
the
things
that
are
important
for
interviews
right
like
first
priority
is
this
part
let's
say
once
we
have
covered
that
and
you
guys
are
still
interested
we
can
do
some
cp
classes
as
well
again
I'm
okay
with
that
I'm
up for
that
as
well
but
let's
first
complete
this
part
we
already
have
two
classes
in a
week
so
my
schedule
is
quite
packed
right
now
I
cannot
add
a third
class
for cp
but once
let's
say
towards
the end
of
this
## [101:00]
great
I
think
with
that
we
can
call
it
right
so
I'll
see you
guys
on
Thursday
now
please
make
sure
to
complete
the
assignment
as
much
as
possible
and
we'll
continue
from
there
bye bye
everyone
good night
next
## [101:30]
bye
## [102:00]
bye
## [102:30]
bye
## [103:00]
bye
## [103:30]
bye
## [104:00]
bye
## [104:30]
bye
## [105:00]
bye
## [105:30]
bye
## [106:00]
bye
## [106:30]
bye
## [107:00]
bye
## [107:30]
bye
## [108:00]
bye
## [108:30]
bye
## [109:00]
bye
## [109:30]
bye
## [110:00]
bye
## [110:30]
bye
## [111:00]
bye
## [111:30]
bye
## [112:00]
bye
## [112:30]
bye
## [113:00]
bye
## [113:30]
bye
## [114:00]
bye
## [114:30]
bye
## [115:00]
bye
## [115:30]
bye
## [116:00]
bye
## [116:30]
bye
## [117:00]
bye
## [117:30]
bye
bye
## [118:00]
bye
## [118:30]
bye
## [119:00]
bye
bye
## [119:30]
bye
bye
## [120:00]
bye
bye
## [120:30]
bye
bye
## [121:00]
bye
bye
## [121:30]
bye
bye
## [122:00]
bye
bye
## [122:30]
bye
bye
## [123:00]
bye
bye
## [123:30]
bye
bye
bye
## [124:00]
bye
bye
bye
## [124:30]
bye
bye
bye
## [125:00]
bye
bye
bye
bye
## [125:30]
bye
bye
bye
bye
bye
## [126:00]
bye
bye
bye
bye
bye
## [126:30]
bye
bye
bye
bye
bye
bye
bye
bye
## [127:00]
bye
bye
bye
bye
bye
bye
bye
## [127:30]
bye
bye
bye
bye
bye
bye
## [128:00]
bye
bye
bye
bye
bye
bye
## [128:30]
bye
bye
bye
bye
bye
## [129:00]
bye
bye
bye
bye
bye
## [129:30]
bye
bye
bye
bye
## [130:00]
bye
bye
bye
bye
## [130:30]
bye
bye
bye
bye
## [131:00]
bye
bye
bye
bye
## [131:30]
bye
bye
bye
bye
## [132:00]
bye
bye
bye
bye
## [132:30]
bye
bye
bye
bye
## [133:00]
bye
bye
bye
bye
## [133:30]
bye
bye
bye
bye
## [134:00]
bye
bye
bye
bye
## [134:30]
bye
bye
bye
bye
## [135:00]
bye
bye
bye
bye
## [135:30]
bye
bye
bye
bye
## [136:00]
bye
bye
bye
bye
## [136:30]
bye
bye
bye
bye
## [137:00]
bye
bye
bye
bye
## [137:30]
bye
bye
bye
bye
## [138:00]
bye
bye
bye
bye
## [138:30]
bye
bye
bye
bye
## [139:00]
bye
bye
bye
bye
## [139:30]
bye
bye
bye
bye
## [140:00]
bye
bye
bye
bye
## [140:30]
bye
bye
bye
bye
## [141:00]
bye
bye
bye
bye
## [141:30]
bye
bye
bye
bye
## [142:00]
bye
bye
bye
bye
## [142:30]
bye
bye
bye
bye
bye
## [143:00]
bye
bye
bye
bye
## [143:30]
bye
bye
bye
bye
## [144:00]
bye
bye
bye
bye
## [144:30]
bye
bye
bye
bye
## [145:00]
bye
bye
bye
bye
## [145:30]
bye
bye
bye
bye
## [146:00]
bye
bye
bye
bye
## [146:30]
bye
bye
bye
bye
bye
## [147:00]
bye
bye
bye
bye
## [147:30]
bye
bye
bye
bye
## [148:00]
bye
bye
bye
bye
## [148:30]
bye
bye
bye
bye
## [149:00]
bye
bye
bye
bye
## [149:30]
bye
bye
bye
bye
## [150:00]
bye
bye
bye
bye
## [150:30]
bye
bye
bye
bye
## [151:00]
bye
bye
bye
bye
bye
bye
bye
## [151:30]
bye
bye
bye
bye
## [152:00]
bye
bye
bye
bye
## [152:30]
bye
bye
bye
bye
## [153:00]
bye
bye
bye
bye
## [153:30]
bye
bye
bye
bye
## [154:00]
bye
bye
bye
bye
## [154:30]
bye
bye
bye
bye
bye
bye
## [155:00]
bye
bye
bye
bye
## [155:30]
bye
bye
bye
bye
## [156:00]
bye
bye
bye
bye
bye
bye
## [156:30]
bye
bye
bye
bye
## [157:00]
bye
bye
bye
bye
## [157:30]
bye
bye
bye
bye
## [158:00]
bye
bye
bye
bye
## [158:30]
bye
bye
bye
bye
## [159:00]
bye
bye
bye
bye
bye
## [159:30]
bye
bye
bye
bye
## [160:00]
bye
bye
bye
bye
## [160:30]
bye
bye
bye
bye
## [161:00]
bye
bye
bye
bye
## [161:30]
bye
bye
bye
bye
## [162:00]
bye
bye
bye
bye
## [162:30]
bye
bye
bye
bye
## [163:00]
bye
bye
bye
bye
## [163:30]
bye
bye
bye
bye
## [164:00]
bye
bye
bye
bye
## [164:30]
bye
bye
bye
bye
## [165:00]
bye
bye
bye
bye
## [165:30]
bye
bye
bye
bye
## [166:00]
bye
bye
bye
bye
## [166:30]
bye
bye
bye
bye
bye
## [167:00]
bye
bye
bye
bye
## [167:30]
bye
bye
bye
bye
## [168:00]
bye
bye
bye
bye
## [168:30]
bye
bye
bye
bye
## [169:00]
bye
bye
bye
bye
## [169:30]
bye
bye
bye
bye
## [170:00]
bye
bye
bye
bye
## [170:30]
bye
bye
bye
bye
## [171:00]
bye
bye
bye
bye
## [171:30]
bye
bye
bye
bye
## [172:00]
bye
bye
bye
bye
## [172:30]
bye
bye
bye
bye
## [173:00]
bye
bye
bye
bye
## [173:30]
bye
bye
bye
bye
## [174:00]
bye
bye
bye
bye
## [174:30]
bye
bye
bye
bye
## [175:00]
bye
bye
bye
bye
## [175:30]
bye
bye
bye
bye
## [176:00]
bye
bye
bye
bye
## [176:30]
bye
bye
bye
bye
## [177:00]
bye
bye
bye
bye
## [177:30]
bye
bye
bye
bye
## [178:00]
bye
bye
bye
## [178:30]
bye
bye
bye
bye
## [179:00]
bye
bye
bye
bye
## [179:30]
bye
bye
bye
bye
## [180:00]
bye
bye
bye
bye
## [180:30]
bye
bye
bye
bye
## [181:00]
bye
bye
bye
bye
## [181:30]
bye
bye
bye
bye
## [182:00]
bye
bye
bye
bye
## [182:30]
bye
bye
bye
bye
## [183:00]
bye
bye
bye
bye
## [183:30]
bye
bye
bye
bye
## [184:00]
bye
bye
bye
bye
## [184:30]
bye
bye
bye
bye
## [185:00]
bye
bye
bye
bye
## [185:30]
bye
bye
bye
bye
## [186:00]
bye
bye
bye
bye
## [186:30]
bye
bye
bye
bye
## [187:00]
bye
bye
bye
bye
## [187:30]
bye
bye
bye
bye
## [188:00]
bye
bye
bye
bye
## [188:30]
bye
bye
bye
bye
## [189:00]
bye
bye
bye
bye
## [189:30]
bye
bye
bye
bye
## [190:00]
bye
bye
bye
bye
## [190:30]
bye
bye
bye
bye
## [191:00]
bye
bye
bye
bye
## [191:30]
bye
bye
bye
bye
## [192:00]
bye
bye
bye
bye
## [192:30]
bye
bye
bye
bye
## [193:00]
bye
bye
bye
bye
## [193:30]
bye
bye
bye
bye
## [194:00]
bye
bye
bye
bye
## [194:30]
bye
bye
bye
bye
## [195:00]
bye
bye
bye
bye
## [195:30]
bye
bye
bye
bye
## [196:00]
bye
bye
bye
bye
## [196:30]
bye
bye
bye
bye
## [197:00]
bye
bye
bye
bye
## [197:30]
bye
bye
bye
bye
## [198:00]
bye
bye
bye
bye
## [198:30]
bye
bye
bye
bye
## [199:00]
bye
bye
bye
bye
## [199:30]
bye
bye
bye
bye
## [200:00]
bye
bye
bye
bye
## [200:30]
bye
bye
bye
bye
## [201:00]
bye
bye
bye
bye
## [201:30]
bye
bye
bye
bye
## [202:00]
bye
bye
bye
bye
bye
bye
## [202:30]
bye
bye
bye
bye
bye
## [203:00]
bye
bye
bye
bye
## [203:30]
bye
bye
bye
bye
## [204:00]
bye
bye
bye
bye
## [204:30]
bye
bye
bye
bye
## [205:00]
bye
bye
bye
bye
## [205:30]
bye
bye
bye
bye
## [206:00]
bye
bye
bye
bye
## [206:30]
bye
bye
bye
bye
## [207:00]
bye
bye
bye
bye
## [207:30]
bye
bye
bye
bye
## [208:00]
bye
bye
bye
bye
## [208:30]
bye
bye
bye
bye
## [209:00]
bye
bye
bye
bye
## [209:30]
bye
bye
bye
bye
## [210:00]
bye
bye
bye
bye
## [210:30]
bye
bye
bye
bye
## [211:00]
bye
bye
bye
bye
## [211:30]
bye
bye
bye
bye
## [212:00]
bye
bye
bye
bye
## [212:30]
bye
bye
bye
bye
## [213:00]
bye
bye
bye
bye
## [213:30]
bye
bye
bye
bye
## [214:00]
bye
bye
bye
bye
## [214:30]
bye
bye
bye
bye
## [215:00]
bye
bye
bye
bye
## [215:30]
bye
bye
bye
bye
## [216:00]
bye
bye
bye
bye
bye
## [216:30]
bye
bye
bye
bye
## [217:00]
bye
bye
bye
bye
## [217:30]
bye
bye
bye
bye
## [218:00]
bye
bye
bye
bye
## [218:30]
bye
bye
bye
bye
## [219:00]
bye
bye
bye
bye
## [219:30]
bye
bye
bye
bye
## [220:00]
bye
bye
bye
bye
## [220:30]
bye
bye
bye
bye
## [221:00]
bye
bye
bye
bye
## [221:30]
bye
bye
bye
bye
## [222:00]
bye
bye
bye
bye
## [222:30]
bye
bye
bye
bye
## [223:00]
bye
bye
bye
bye
## [223:30]
bye
bye
bye
bye
## [224:00]
bye
bye
bye
bye
bye
## [224:30]
bye
bye
bye
bye
## [225:00]
bye
bye
bye
bye
## [225:30]
bye
bye
bye
bye
## [226:00]
bye
bye
bye
bye
## [226:30]
bye
bye
bye
bye
## [227:00]
bye
bye
bye
bye
## [227:30]
bye
bye
bye
bye
## [228:00]
bye
bye
bye
bye
## [228:30]
bye
bye
bye
bye
## [229:00]
bye
bye
bye
bye
## [229:30]
bye
bye
bye
bye
## [230:00]
bye
bye
bye
bye
## [230:30]
bye
bye
bye
bye
## [231:00]
bye
bye
bye
bye
## [231:30]
bye
bye
bye
bye
## [232:00]
bye
bye
bye
bye
## [232:30]
bye
bye
bye
bye
## [233:00]
bye
bye
bye
bye
## [233:30]
bye
bye
bye
bye
## [234:00]
bye
bye
bye
bye
