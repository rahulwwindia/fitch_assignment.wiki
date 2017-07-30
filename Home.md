  # Messaging Service

**What is Messaging Service**

Messaging service is restful webservice that use to add and retrieve messages in queue,project uses PriorityQueue to manage the order of retrieval based on message priority.

**Retrieve message:**

Requester send message type, the webservice check the queue and return back with the highest priority message in FIFO order.So, in order of evaluation, the returned message order as below.
	1.  message type
	2.  message priority
	3.  message order

Example : If there are two messages in queue for type red as below
* Messsage : "I love Red color", type : red , priority=1
* Messsage : ""Red is the ultimate cure for sadness."", type : red , priority=2

Requester send the message type in this case "red", as the first message has highest priority, so it get served first and the response for the request as below

* Messsage : "I love Red color"

And if the priority of the both the message are same, then messaging service send  the response in FIFO order.
After retrieval the selected message get deleted from the store and the message string and completion callback return.

**Add Messages :**

User consume restful webservice to add the messages in the queue, requested input in JSON format, please refer the Testing guideline for more details.

Valid request messages that consist of:

	1.  a message string
	2.  a completion callback 
	3.  a message type (valid values: ['red', 'yellow', 'blue'])
	4.  a message priority (valid values: [1, 2, 3])

**Valid Message**
* a message type (valid values: ['red', 'yellow', 'blue'])
* a message priority (valid values: [1, 2, 3])

 