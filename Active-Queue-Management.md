# Active Queue Management

Active queue management is an intelligent packet drop technique in side the NIC buffers, before the queue associated with that particular interface is full. It is an alternative to other methods such as using a tail drop queue, which waits until the queue is completely filled, and then the packet dropping starts.

Active queue management solves issues of bufferbloat and TCP global syncronization.

### Bufferbloat

Bufferbloat is high latency caused due to queueing/buffering of packets. As the queue gets full, the buffering time increases, hence it is beneficial to drop packets to prevent the queue from getting full. This will eventually notify the sender to reduce the sending rate.

### TCP Global Syncronization

When a packet burst in a single flow causes packets from all flows to be dropped is called TCP Global Syncronization. A flow refers to a flow of packets from a particular source to destination. The issue here is that even packets from perfectly steady flows may be dropped due to a burst in packets from another flow.
An example is as follows, consider flows A, B and C. The queue is currently full, and all flows transmit packets at steady rates. But, say that now flow B experiences a sudden burst in packets. As a result, the queue overflows and packets from flows A, B and C have to be dropped. A and C are penalized due to B.

Another problem which might arise is when the sender reduces its sending rate for a certain amount of time, and then tries to find out if the network is no longer congested by increasing the rate again subject to a ramp-up.
Almost all the senders will use the same time delay before increasing their rates. When these delays expire, at the same time, all the senders will send additional packets, the router queue will again overflow, more packets will be dropped, the senders will all back off for a fixed delay. This situation will occur repeatedly and leads to inefficient use of bandwith.
