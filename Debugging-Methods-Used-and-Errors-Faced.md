# Debugging Methods Used and Errors Faced

The major error faced in our project was a segmentation fault error. This was caused due to poor initialization of the skb pointer in the dequeue function. The skb pointer had a garbage value and when the 'qdisc_pkt_len' function when invoked on that pointer caused the system to hang.

The initialization segment of the dequeue function is as follows.
```
struct fq_pie_sched_data *q = qdisc_priv(sch);
struct sk_buff *skb = NULL;
struct fq_pie_flow *flow;
struct list_head *head;
u32 uninitialized_var(pkt_len);
```

It was initially
```
struct fq_pie_sched_data *q = qdisc_priv(sch);
struct sk_buff *skb;
struct fq_pie_flow *flow;
struct list_head *head;
u32 uninitialized_var(pkt_len);
```
