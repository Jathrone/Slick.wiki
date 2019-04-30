* Root
  * App
    * Nav Bar
    * Channel Details
    * Side Content Details

The following will render content in Channel Details

* `/` redirects to `/channels/:channelId` where channelId is the first channel id available.
  * Renders Nav Bar

* `/channels/:channelId` or `/direct_messages/:dmId`
  * Channel of Direct Message details, including:
    * messages (pagination)
    * post message field
    * view memberList

The following will render content in Side Content Details
* `/*/messages/:messageId`
  * thread-nested messages
* `/*/details`
  * renders channel members list