# MegaPrime

This program was made to find the mega prime numbers up to any given int32 value.

## Main
The Main method will prompt the user to input a number. It will then try and parse that number into an integer. If it fails, it will re prompts the user informing them the number was invalid. When a valid integer is passed it will run this through the static method from the PrimeFinder class called GetMegaPrimes. 

## GetMegaPrimes 
The GetMegaPrimes method will loop from 0 to and including the number passed. It will run the number through the IsPrime method to check if it is a prime number first. If that is true it will then check each digit individually. It does this by converting the number to a string then counting how many chars are prime numbers and comparing that to the length of the original string.

## IsPrime 
The IsPrime method takes an int and works out if it is a prime number returning a boolean based on the result. It does this by manually checking if it is 1 or 2. It will then check if the number is even. If a result has not been returned yet it will then find the square root of the number passed rounded down. This number will be the last number that the passed integer can divided into. This stops any unnecessary iteration in the for loop. We will then loop through what is left from 3 up to the square root of the passed number incrementing the number by 2 every time to stop the unnecessary even iterations. If in any of these iterations, the passed number is divisible by the iteration number, false will be returned. If you get to the end of the method, it will return a true as the number will be a prime number. 