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

Question 4:
    What is Activation Frame in stack?

    when a subroutine is executed, an specific area is reserved in memory to hold some data.
    the data includes arguments, local variables and return address.
    the more nested subroutines calls, the more activation frame on the stack will be.

<img src="images/dotnetMemoryManagement/stack-activation-frame.jpg" width="400" height="200" />


Question 5:
    What is the Pointer?

    a pointer is a variable in stack holding an address of place in memory.


<img src="images/dotnetMemoryManagement/pointer.JPG" width="300" height="150" />


Question 6:
    What is Heap?

    the Heap is a mechanism able to provide a continious block of memory with specified size.
    this operaion is called dynamic memory allocation because both the size and actual location of the memory block do
    not need to be known at compilation time.

<img src="images/dotnetMemoryManagement/heap.JPG" width="300" height="150" />
    
Question 7:
    What is heap Fragmentation?

    it is a situation where there is no enough continous free space for a given object. 
    although, in total there is enough space in heap.

<img src="images/dotnetMemoryManagement/heap-fragmentation.JPG" width="300" height="150" />


Question 8:
    What are Allocator, Mutator and Collector in automatic memory management?

    the Mutator ...

    the Allocator ...
 
    the Collector ... it finds the true reachability of an object's lifetime and can make a better decision
    about whether it is a good time to delete an object. it does its job by starting from the Mutator's roots and 
    recursivly tracking the whole object's graph of a program.

Question 9:
    How a collector knows liveness of an object?

    reachability ...    

    reference counter ...


## Chapter 2: Low-Level Memory Management 


Question 1:
    What is Double Data Rate (DDR)?

    there are some tricks used to overcome memory low internal clock frequency limitations.
    most of them rely on multiplying the READ of data:
        . sending data twice from the interanl memory cell within a single clock cycle.
        . using internal buffering to make a few reads at once (burst mode) in one memory clock cycle.

<img src="images/dotnetMemoryManagement/ddr.JPG" width="400" height="250" />

Question 2:
    What is Data Locality?

    cach is based on a concept named Data Locality. you can distinguish two kinds of locality:
        . Temporal locality: if you access some memory region, you will probably access it again in the near future.
                             this make using a cache perfectly valid.

        . Spatial locality: if you aceess some memory region, you will most probably access data from the close 
                            neighborhood. this type of locality can become your ally if you cache a little more 
                            surronding data than you currently need.

Question 3:
    What is Cache Line?

    data between RAM and the cache is transferred via blocks called cache line.
    you can not read or write data less than data from memory than the cache line size.
    even if you want to read one single bit from memory, a whole 64-byte cache line will be populated.
    Because of cache lines, data stored in memory is aligned on a 64-byte boundary. So, to read two
    successive bytes, in the worst-case scenario two cache lines have to be consumed with a total size of 128 bytes.

<img src="images/dotnetMemoryManagement/cache-line.JPG" width="400" height="250" />

Question 4:
    How much data fits in 65,536 bytes?

    1 Kib = 1024 bytes
    65,536 bytes = 64 KiB
    fore example, for text data each character in a typical ASCII text file takes 1 byte.
                  so, 65,536 bytes can store 65,536 characters.

Question 5:
    How much data fits into the cache?

    L1 cache has 64 KiB of data (split into 32 KiB for code and 32 KiB for data), while the L2 has 256 KiB and the 
    L3 cache much bigger, is 8 MiB.

Question 6:
    What is Cache Coherency?

    due to simultaneous multithreading mechanism (SMT), each thread can run on a seprate processor and/or core, there
    is a consitency problem of cached data. each core has its own version of the first- and second-level caches, and 
    only the third level is shared. cache coherency is a mechanism describes how consistency of stored data is maintained,
    and it is being applied by cachecoherency protocol – a way of informing about data changes between cores.


Question 7:
    What FALSE SHARING in cache coherency?


<img src="images/dotnetMemoryManagement/false-sharing1.JPG" width="300" height="150" />

<img src="images/dotnetMemoryManagement/false-sharing2.JPG" width="300" height="150" />

<img src="images/dotnetMemoryManagement/false-sharing3.JPG" width="300" height="150" />


Question 8:
    What is Virtual Memory?

    it is an abstraction which moves memory management logic into the operation system, whcih provides a so-called 
    Virtual Address Space to any program. 

Question 9:
    What is Memory Page?

    it would be so expensive to map virtual-to-physical space byte by byte, so it's instead done by continuous blocks 
    of memory called PAGES. 

<img src="images/dotnetMemoryManagement/page-mapping.png" width="300" height="150" />
    
