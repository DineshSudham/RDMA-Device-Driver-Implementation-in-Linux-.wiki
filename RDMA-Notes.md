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
# Data path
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

# RDMA Data path
Requester post a work queue element(WQE) into a send Queue(SQ), NIC fetches the WQE to WQE cache. NIC gets the virtual address of the data buffer, NIC translates virtual address into physical address through memory translation Table(MTT) and then retrieves the data from the host buffer, NIC appends the ethernet header and sends out the packet to the responder.

Responder receives the packet and queued in the received buffer and then verified the out of order sequence packets, NIC fetches the WQE from receive queue, queries the host buffer physical address using MTT and DMAs the data. Replies an ACK packet to the requester and notifies the user with a CQE to indicate receive WQE is processed.

# RDMA Memory Management
RDMA requires special kind of memory allocation called as "Memory Registration", Properties of Memory registration are
Protection, access permission for READ/WRITE and Remotely/Locally.
Memory Pinning, means physical memory is locked, it has advantages such as memory pages are always in present in RAM, low latency, pages are never swapped out.
Translation Handle, access the memory from HW

Memory registration happens inside IB device driver, it involves the Operating system(OS).Memory registration typically happens once at the start of the RDMA Process.










 