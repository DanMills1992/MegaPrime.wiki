# MegaPrime

This program was made to find the mega prime numbers up to any given int32 value.

The Main method will prompt the user to input a number. It will then try and parse that number into an integer. If it fails, it will re prompts the user informing them the number was invalid. When a valid integer is passed it will run this through the static method from the PrimeFinder class called GetMegaPrimes. 

The GetMegaPrimes method will loop from 0 to and including the number passed. It will run the number through the IsPrime method to check if it is a prime number first. If that is true it will then check each digit individually. It does this by converting the number to a string then counting how many chars are prime numbers and comparing that to the length of the original string.

The IsPrime method takes an int and works out if it is a prime number returning a boolean based on the result. It does this by manually checking if it 1 or 2. It will then check if the number is even. If the result has not been returned yet it will then find the square root of the number passed rounded down. This number will be the last number that the passed integer can divided into.  