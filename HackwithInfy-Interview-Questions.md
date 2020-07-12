# #Technical Question (Focus Mode)
## Software Lifecycle
> 1. Planning
>  2. Analysis
>  3. Designing
>  4. Implementation
>  5. Testing
>  6. Deployment
>  7. Maintenance

## BlackBox - Whitebox - Grey-box Testing
> * Blackbox - A guy who knows nothing about the project, more like brute force.
>  * Whitebox - A guy who knows, and testing the specific components, functions, and working correctly or not.
>  * GrayBox - 50% white + 50% black
 
## Pascals Triangle (n = n * (row - col)/(col + 1))
> C++ Code 

> `// Pascal's Triangle
#include <iostream>
using namespace std ;
int main() {
  int no;
  cout << "enter row:\t" ;
  cin >> no ;
  for(int row = 0 ; row <= no; row++) {
    for(int space = 0; space < (no - row); space++){
      cout << " " ;
    }
    int n = 1 ;
    for(int col = 0; col <= row; col++) {
      cout << n << " " ;
      n = n * (row - col) / (col + 1) ;
    }
    cout << "\n" ;
  }
}`
## Thread Life-cycle
> A thread is a lightweight sub-process, the smallest unit of processing. Multiprocessing and multithreading, both are used to achieve multitasking.
> ### Type of Thread to create Java
      Threads can be created by using two mechanisms :
          1. Extending the Thread class
          2. Implementing the Runnable Interface
      Stages of Threading
          1. New
          2. Runnable
          3. Blocked
          4. Waiting
          5. Terminated
           
5. JDBC?
## What Is Software Engineering? SDLC Model
> Software engineering is the systematic application of engineering approaches to the development of software. are a detailed study of engineering to the design, development, maintenance of software. Introduced to address the issue of low-quality software projects.

7. overloading - overridden
8. abstract class vs interface
9. JSP vs servlet
10. DBMS
11. the foreign key, type of key, normalization, BCNF
12. types of JOINS, SQL quires + subqueries
13. when use group by and having
14. DBMS ACID properties
15. why BCNF is more than enough, normalization after BCNF.
16. reversing of a string different ways.
17. string vs StringBuffer vs StringBuilder
18. friend functions, C++, virtual, 
19. oops in realtime example
20. cloud computing

# # DSA BASIS
1. LinkedList reverse ~> (single + doubly)
2. LinkedList union + sort
3. BFS, DFS, connected graphs.
4. binary tree, binary search tree + their differences

# # HR (Common Question)
1. why to join Infosys
## CEO + Founder + When
> 	N.R Nagavara Ramarao Narayana Murthy + [ N.R. Narayana Murthy, Nandan Nilekani, S. Gopalakrishnan ] + 7 July 1981, 40 years ago
3. what about our questions