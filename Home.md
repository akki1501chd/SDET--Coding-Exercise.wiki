Welcome to the SDET--Coding-Exercise wiki!
> We have an array of numbers. Your task is to sort ascending odd numbers but even numbers must be on their places. Zero isn't an odd number and you don't need to move it. If you have an empty array, you need to return it. How would you write unit test for this method? What would you use as an assertion library?
SOLUTION:
Writing unit tests involves checking whether individual parts of a software application (units) work as expected. In this case, you want to test a method that sorts odd numbers in an array while keeping even numbers in their places.

For this scenario, we can consider using the Mocha testing framework along with the Chai assertion library. Mocha is a flexible testing framework, and Chai provides multiple assertion styles to choose from.