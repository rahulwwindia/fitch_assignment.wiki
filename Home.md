                                                      **Messaging Service**
**Introduction**
Messaging service is restful webservice that use to add and retrieve messages in queue,project uses PriorityQueue to manage the order of retrieval based on message priority.
**Retrieve message:**
Requested send message type and the instance should return the highest priority message of that type in FIFO order.  So, in order of evaluation, the returned message order as below.
	1.  message type
	2.  message priority
	3.  message order
After retrival the selected message get deleted from the store and the message string and completion callback return.

Add Message : 
User consume restful webservice to add the message in the queue, requested input in JSON format please refer the Testing guidling for more details.
Valid request messages that consist of:
	1.  a message string
	2.  a completion callback 
	3.  a message type (valid values: ['red', 'yellow', 'blue'])
	4.  a message priority (valid values: [1, 2, 3])

 