# Testing Guideline

**Deploy**

Deploy the application on server and restart the server.

**Add Request:**

Messaging service has Junit test cases to add the message in queue, run the "MessageRequestTest" testcase "addMessage" test
There are multiple test cases to validate the result by adding multiple messages to test thread safe.

**Poll Message:**

Messaging service has Junit test cases to add the message in queue, run the "MessageRequestTest" testcase "getMessage" test
There are multiple test cases to validate the result by adding multiple messages to test thread safe.

**Chrome advanced rest client**

You can also use chrome advanced rest client to test the webservice, request information as below:
* Add Message:

  Request URL : http://localhost:8080/messagingservice/rest/message/addMessage

  Content-Type: application/json

  Method : POST

  Raw Header:
    {
      "messageDescription":"Red is the ultimate cure for sadness.",
       "messageType":"red",
       "messagePriority":1
    }

* Get Message:

Request URL : http://http://localhost:8080/messagingservice/rest/message/getMessage/red
Method : GET


