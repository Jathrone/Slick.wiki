* Root
  * App
    * Nav Bar
    * Channel Details
    * Thread Details

The following will render content in Channel Details

* `/` 
  * All Threads
* `/channels/:id` or `/direct_messages/:id`
  * Channel of Direct Message details, including:
    * messages (pagination)
    * stars on messages/starring hover effect
    * reacts on messages/react hover effect
    * post message field
    * view memberList

The following will render content in Thread Details
* `/*/messages/:id`
  * thread-nested messages