# Hello to Pro .Net Memory Management


## Chapter 1: Basic Concepts 

Question 1:
    How to represent integer values in binary?

    example -> to represent 6 in binarry
              [1, 2, 4, 8, 32, ...]
              4 is maximum fit to 6, so we need (1*4) + (1*2) + (0*1) = 6
              binary of 6 is = 110

Question 2:
    What Byte refers to?

    1 byte = 8 bit
    
    kibi (Ki) = 1024 byte
    mebi (Mi) = 1024^2 bytes
    gibi (gi) = 1024^3 bytes

    example -> 4 Mi is 4*(1024^2) = 4,194,304 bytes

Question 3:
    What is STATIC allocation?
    
    the static allocation means the memory cells are determined in compiled time.
    so defined variables live over the whole lifetime of the program.
    nowadays, in C# you can define static variables to store data avaialbe globally in program.

