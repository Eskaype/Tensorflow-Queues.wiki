Welcome to the Tensorflow-Queues wiki!
# Introduction to Tensorflow Queue Implementation 

Queues are operated on by threads. Tensorflow allows creation of threadpools using `QueueRunner`. QueueRunner creates threads which remain in idle state like in a threadpool. These threads operate on the same queue. 
 `Queue is locked by a thread when a dequeue operation is called on an empty queue`. Which calls for the need of a `Coordinater` this reports any exception raised in the queue and makes sure all threads stop together.


## Implementation on Tensorflow 


