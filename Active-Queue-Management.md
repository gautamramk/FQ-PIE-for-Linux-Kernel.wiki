# Active Queue Management

Active queue management is an intelligent packet drop technique in side the NIC buffers, before the queue associated with that particular interface is full. It is an alternative to other methods such as using a tail drop queue, which waits until the queue is completely filled, and then the packet dropping starts.

Active queue management solves issues of bufferbloat and TCP global syncronization.

### Bufferbloat

Bufferbloat is high latency caused due to queueing/buffering of packets. As the queue gets full, the buffering time increases, hence it is beneficial to drop packets to prevent the queue from getting full. This will eventually notify the sender to reduce the sending rate.
