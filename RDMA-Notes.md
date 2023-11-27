# What is RDMA

RDMA is a networking protocol that provide high bandwidth and low latency access to peer main memory.

# Memory Zero Copy Transfer:
Two common technics for sending data from one point to other, such as Buffer copy and Zero copy.
Buffer copy:
Sender and Receiver has temporary buffers, when application wants to transfer data, the data copies into buffers and then sender sends each buffer to the corresponding buffers on the receive side, those buffers are eventually copies destination memory in remote memory.

Zero Copy:

Zero Copy as it name suggests, when sender wants to transfer data, sender notifies the receiver of its intent with sending the data, once receiver is ready, it sends response back to the sender, and then sender transfer the data.
One side communication, the sender it knows the where the remote destination memory is, it can transfer the data directly with receiver intervention. Zero copy works both ways, sender to receiver, receiver to sender, depends on who is ready. RDMA uses the zero copy transfer.

# What are RDMA verbs
RDMA verbs are API for RDMA applications, RDMA applications willing to use RDMA needs to use RDMA verbs API and against verbs library. Verbs API divided into two sections 1) Control Path 2) Data path.
##Control path provides 
Create
Modify
Destroy
Query
Work with events, typically involving Operating systems.

Control path verbs governs the allocation, modification and destroying recourses.
## Data path provides
Post Send
Post Receive
Poll CQ
Request for completion event
Data path verbs governs the how to send/receive the data.

Verbs API focuses on performance and being close to HW, this promises us best latency, BW and line rate.
RDMA verbs used in applications such as
1) Client and Server 
2) Parallel computing
3) HPC computing
4) Artificial Intelligence (AI)












 