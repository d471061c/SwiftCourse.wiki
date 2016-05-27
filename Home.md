# Welcome!


# Deadline for every exercise is 1.6.2015 23:59

### Submit answers via email to (abcbelmo@cs.helsinki.fi)

## Monday 16.6.2016 - variables and if statement, simple arithmetics (Basics of REPL)
1. Output'Hello World!'
2. Create variable called 'Taylor' which has value "Swift" and output it.
3. Create variables 'a' and 'b' that are integers with any value and output their sum
4. Create variable called age, and if the age happens to be 18 or over output "You seem like an adult" if not print "You don't seem like an adult"
5. Create variable called lunch. If it's 'pizza' output 'Woah! Amazing!' if it's "burger" output "So tasty! Yummy!" and if happens to be something else output "I'm not feeling hungry anymore."

## Wendesday 18.6.2016 - More about variables, For-loop, array and dictionary
1. Create variable which value is nil. Then if the value is nil output "Value not set", else output its value (without using if statment)
2. Use for loop and code [fizzbuzz](https://en.wikipedia.org/wiki/Fizz_buzz) algorithm. Iterate through numbers from 1 to 20, if the value is divideable by 3 output "fizz", if it's divideable by 5 output "buzz", and if it's divideable by both output the value itself.
3. Create an array list containing different numbers. Then output the quantity, sum and the average
4. Create dictionary containing different animals and their latin names and output them in the following way:
    * name of animal --> latin name of the animal
5. Create dictionary containing keys and values as integers. Output the sum of odd keys values and even keys values.

## Friday 20.5.2016 - Functions and pointers
1. Create function that takes in the radius of a circle and outputs it's Area (Hint: M_PI, by importing either Glibc or Darwin)
2. Create function that takes in two integers and returns true if the first integer is divideable by the second integer.
3. Create function that takes in any amount of Integers and returns the sum
4. Create function that takes in String and reverses it and returns the reversed version
5. Create function that takes in a String variable and changes it's value to nil

## Monday 23.5.2016 - Classes and structs
1. Create class "Cat":
	* Give it two variables: Name and age.
	* Give it a method called "Meow"
    * Create variable which type is cat and call the Meow method

2. Create class "Item"
    * Give it two variables: Name and Weight
    * Give it a method "get_weigth" which returns the weight of the item
	* Give it another method "get_name" which returns the name of the item

3. Create class "Box"
   * Give it two variables: 
       * one which is an array (where you'd like to put the items) 
       * another variable that measures the size of the box
   * Give it two methods:
       * add_item, adds an item to box
	   * get_weight, returns the weight of the "Box"

4. Create class "Notebook"
    * Give it two methods:
        * add_note, which allows you to add note (string) to notebook
	* view_notes, which will output the notes in the notebook
			
5. Create struct "Currency" that has variable "value" (in euros, dollars or pounds, free choice)
    * Give it following methods
    * get_euros() return value in euros
    * get_dollars() returns value in dollars
    * get_pounds() returns value in pounds
	
## Exercises Wednesday 25.5.2016 - Superclasses and Inheritance
1. Create super class Animal. Add method "make_sound()" to Animal class. Then create subclass that inherits it. Add to subclass some methods (including make_sound()) and variables.
2. Create class Person with multiple constructors (inits)
3. Create class Creature then create another class called "dragon". Then make the dragon inherit the class Creature. Add some methods to that dragon!
4. Create class Food and then create a subclass that has a method called "deliciousness()"
5. Create class Vechile and then create subclass that inherits it, add some methods and variables to subclass 

## Friday 27.5.2016 - Enums, protocols and extensions
1. Create enum for moods and add method "value" which returns the value of the mood as an integer (the negative mood to negative value and the more positive to positive)
2. Create enum for opinions (likes, dislikes and so on) and add method "get_value" which returns the value of the like (the likes to positive integer and dislikes to negative integer) as an integer
3. Create protocol for the [living](https://www.youtube.com/watch?v=giWqEPNLtBo) and create class that adopts this protocol
4. Create extension for an integer that returns true if the integer is a [primenumber](https://en.wikipedia.org/wiki/Prime_number)
5. Create extension for string by using subscript which return n:th character of the string:
     * // Example
     * var word: String = "google"
     * print("\(word[0])") // outputs "g"

## Material:
1. [Swift website](https://swift.org/)
1. [Install swift on ubuntu](https://www.twilio.com/blog/2015/12/getting-started-with-swift-on-linux.html)
1. [Swift book](https://swift.org/documentation/TheSwiftProgrammingLanguage(Swift2.2).epub)
1. [Swift guided tour](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/Swift_Programming_Language/GuidedTour.html)
1. [Learn swift during an hour](https://www.youtube.com/watch?v=6Zf79Ns8_oY)
1. [REPL](https://developer.apple.com/swift/blog/?id=18)
1. [SANDBOX](https://swiftlang.ng.bluemix.net/#/repl)

## Links to powerpoints
1. [Monday 16.5.2016](https://github.com/d471061c/SwiftCourse/blob/master/Lecture%201.pptx)
1. [Wednesday 18.5.2016](https://github.com/d471061c/SwiftCourse/blob/master/Version%202.pptx)
1. [Friday 20.5.2016](https://github.com/d471061c/SwiftCourse/blob/master/Version%203.pptx)
1. [Monday 23.5.2016](https://github.com/d471061c/SwiftCourse/blob/master/Version%204.pptx)
1. [Wednesday 25.5.2016](https://github.com/d471061c/SwiftCourse/blob/master/Version%205.pptx)
1. [Friday 27.5.2016](https://github.com/d471061c/SwiftCourse/blob/master/Version%206.pptx)

## About credits
The more exercises you do, the more credits you get.

* 10 exercises --> 1 credit
* 20 exercises --> 2 credits
* 30 exercises --> 3 credits

## About lectures
Lectures are optional, material will be available in github.