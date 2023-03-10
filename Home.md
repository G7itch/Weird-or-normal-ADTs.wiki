Welcome to the Weird-or-normal-ADTs wiki!

An overview of the weird ADT's that I have written is given below:


## Extended Boolean
*************************************************************
This is an extension of regular Boolean inspired by real life electrical
circuits and how they behave. It has 7 states (I think? I haven't counted)

## Pocket
*************************************************************
An implementation of a "pocket" datatype built off of the primitive list.
It has a number of key differences that set it apart from a regular list: The length function has the chance to return one more of less than the actual length of the list (because your never quite sure how many things are in your pocket); `__getitem__()` has been overwritten so that you can "fumble" (try and pull the item in index 1 out and accidentally return index 2); It is partly ordered because big things fall to the bottom; finally, sometimes when making a comparison you forget what's in your pocket and just return True

## ReNumber
*************************************************************
The numbers but in alphabetical order. All replacements are done internally so the user doesn't do it manually and performing operations between a ReNum and an int, casts them to be a ReNum too before performing the calculation

## UnorderedString
*************************************************************
Strings but they don't have a predefined order (i.e anagrams are considered equal). Simples

## newFloat
*************************************************************
All newFloats are rounded to an arbitrary degree of precision before performing any calculation (although they are still stored correctly so the rounding isn't compounded each time)

## undefined
*************************************************************
It's not defined.

## wordStack
*************************************************************
Strings are stored as lists of lists, with each list being the same string in a previous iteration. For example creating a "hello" string becomes: `[["h","e","l","l","o"]]` then concatenating " world" to it becomes: `[["h","e","l","l","o"],["h","e","l","l","o"," ","w","o","r","l","d"]]`. You can call `wordStack[-i]` which deletes the anything above the i-th row. Printing a wordstack returns the top list in string form

## Dripping list
*************************************************************
Every time an operation is done on it there's the chance for the list to leak out the first element (which deletes it)

## Faker
*************************************************************
Lies. If you pass it `False` it returns True and Vice-Versa. Also comparing it (when given an integer) compares it as a string, as well as the other way round. Horrible thing

## Infinite list
*************************************************************
God knows. I think it uses linear algebra to return an predicted element even if you try and reference an index that doesn't exist. It will essentially guess that, if the list were that long, what that element would be.

## Shy data
*************************************************************
Cannot be interacted with too much otherwise it hides away and if pestered raises an exception to crash your program. Adorable

## Sock
*************************************************************
A sock holds 5 digits

## Unit Matrix
*************************************************************
Inspired by some YouTube video I once watched, provides a mediocre way of representing units on equations - it has basically no functionality because I got a bit bored of it and moved on, but feel free to open a pull request to work on it

## Couple class
*************************************************************
A 2 element tuple. Has very few functions - most notably divorce, which splits the tuple into a list of two lists each holding one of the elements


