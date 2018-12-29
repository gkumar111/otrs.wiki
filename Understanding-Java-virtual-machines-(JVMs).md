Understanding Java virtual machines (JVMs)

![image](https://user-images.githubusercontent.com/25560217/50540397-145bec00-0bb7-11e9-9f8d-2e86789d3228.png)

- As we continue learning about the Hadoop ecosystem another concept that we need to consider is a Java Virtual Machine. In the Hadoop world, Hadoop processes, or execution activities, run in separate JVMs. The concept of a JVM may be unfamiliar to you so let me give a brief explanation. It’s basically a process for executing Java bytecode in an executable program. It's a little section of the program that runs. In the world of Hadoop it's really important because JVMs don't share state.
Traditionally in database processing systems state is shared. This is a different programming paradigm that when we get into the internals of the processing around Hadoop, which is MapReduce, will be really critically important to understand. JVMs do not share state and the different Hadoop processes run in separate JVMs. Another consideration that we'll be covering in this course is that JVM process for Hadoop changes from Hadoop version 1.0 MapReduce which we're going to start by covering, because it's kind of the basics, to Hadoop 2.0.
There are substantial changes in the JVM implementation for Hadoop from versions of 2.0 and forward. As of this recording Hadoop current release is 2.5.
