# Implementation of Smooth Start in ns-3

## Project overview

**Project** : Enabling support for Smooth Start in ns-3  
**Students**: Asavari Limaye, Shrinidhi Shridhar Talpankar, Snigdh Manasvi  
**Mentor**  : Mohit P. Tahiliani  
**Abstract**: Smooth start is a variant of Slow Start which provides a smooth transition between the exponential and linear growth phases of TCP congestion window. It attempts to reduce the number of dropped packets and reduce burst flows. It makes the transition between Slow start and Congestion Avoidance phases less abrupt. In this work, we plan to implement Smooth Start mechanism in ns-3.  
**Reference**: A Simple Refinement of Slow-start of TCP Congestion Control
http://ieeexplore.ieee.org/abstract/document/860615/ 

## Weekly Progress  
  
**Week1 (February 28 - March 6)**  
  
In the first week, we read through the paper titled "A Simple Refinement of Slow-start of TCP Congestion Control", where this algorithm has been described. We also made a list of all the important features of this protocol, and listed out the similarities and differences between Smooth-start and Slow-start. We plan to discuss this with Prof. Mohit P Tahiliani in the following week.

The algortihm, similarities and differences are described here:
https://drive.google.com/open?id=1hEQAUmFZDJ3ylyEC8S2OrFNIUVAi2HrbkL3zLKg7HYQ

A GitHub repository was created and we went through the code to locate where and how Slow-Start has been implemented. We also read through the coding guidelines of ns-3.

**Week 2 (March 7 - March 14)**

Went through the directory structure of ns3 and installed ns3. Tried to locate where slow-start has been implemented.