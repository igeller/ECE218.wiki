# INSTRUCTIONS
* Implement both selection sort and bubble sort, so that they sort an array of strings into ascending order
* Accept a number from the command line
* Create two identical copies of an array of random ten character strings of the length accepted from the command line
* Measure how long selection sort takes to sort one array.
* Measure how long bubble sort takes to sort the other copy.
_Timing Function_
```cpp
#include <time.h>
#include <sys/resource.h>

double get_cpu_time()
{ 
  struct rusage ruse;
    getrusage(RUSAGE_SELF, &ruse);
    return ruse.ru_utime.tv_sec+ruse.ru_utime.tv_usec/1000000.0 + 
         ruse.ru_stime.tv_sec+ruse.ru_stime.tv_usec/1000000.0; 
}
```
* Repeat the experiment for a number of different array sizes, and provide some meaningful conclusions about the algorithms' relative speeds.


# ERROR-CHECKING: 
_Make sure your program never crashes_
* Make sure timings come out as expected



# EXAMPLE: 
The code written for the example is not correct for bubble sort and selection sort. This is merely what output should resemble in command line.
```
a.out 10000

It took 3.179 seconds for selection sort to sort 10000 strings
It took 3.330 seconds for bubble sort to sort the same strings.
```

