# What is RDMA

RDMA is a networking protocol that provide high bandwidth and low latency access to peer main memory.

# Memory Zero Copy Transfer:
Two common technics for sending data from one point to other, such as Buffer copy and Zero copy.
Buffer copy:
Sender and Receiver has temporary buffers, when application wants to transfer data, the data copies into buffers and then sender sends each buffer to the corresponding buffers on the receive side, those buffers are eventually copies destination memory in remote memory.

Zero Copy:

Zero Copy as it name suggests, when sender wants to transfer data, sender notifies the receiver of its intent with sending the data, once receiver is ready, it sends response back to the sender, and then sender transfer the data.
One side communication, the sender it knows the where the remote destination memory is, it can transfer the data directly with receiver intervention. Zero copy works both ways, sender to receiver, receiver to sender, depends on who is ready. RDMA uses the zero copy transfer.





 