Welcome to the Tensorflow-Queues wiki!
# Introduction to Tensorflow Queue Implementation 

Queues are operated on by threads. Tensorflow allows creation of threadpools using `QueueRunner`. QueueRunner creates threads which remain in idle state like in a threadpool. These threads operate on the same queue. 
 `Queue is locked by a thread when a dequeue operation is called on an empty queue`. Which calls for the need of a `Coordinater` this reports any exception raised in the queue and makes sure all threads stop together.


## Implementation on Tensorflow 

i) To create a queue initialize the queuerunner to perfrom specific operations using threads. as in 
    `Qurun = tf.train.QueueRunner(queue,[enqueue_operation]*2)`. This holds the list of operations that the threads have to perform. One could set up 2 queues to read from multiple files and to write processed data back in parallel. A similar implementation in python would be as below , 
    
    def worker(working_queue, output_queue):
       print mp.current_process().name
       while True:
          if working_queue.empty() == True:
              break #this is the so-called 'poison pill'
          else:
              //do something
       return` 
    processes = [mp.Process(target=worker,args=(working_q, output_q)) for i in range(mp.cpu_count())]

ii) 
QueueRunner create threads() API creates threads that perform the enqueue operations on the queue.  `Coordinator` checks for condition on each thread   

    def createqueue(job_index):
    queue = tf.FIFOQueue(50,tf.float32)
    return queue
    ###create a random vector of 50 samples to enqueue into the shared queue
    
    randi = tf.random_normal(shape=[50,1],mean=0)
    queue = createqueue(3)
    enqueue_operation = queue.enqueue_many(randi)
    queues = queue.dequeue()
    Qurun = tf.train.QueueRunner(queue,[enqueue_operation]*2)