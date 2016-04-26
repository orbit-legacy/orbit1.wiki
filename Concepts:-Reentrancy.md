# Overview
One of the strong guarantees that the orbit scheduler delivers by default is that only one message can be processed at once, further messages are queued and will not be processed until all proceeding messages in the queue have finished processing. Additionally, Orbit will not process messages while any task in the messages execution chain is still executing.

