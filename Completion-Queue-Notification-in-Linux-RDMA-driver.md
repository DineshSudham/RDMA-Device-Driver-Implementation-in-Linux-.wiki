An Event Queue is ring(circular queue) buffer, it is created by host driver and DMA accessible memory, which is responsible of reporting completion events to the driver, during RDMA driver load, EQs are allocated and configures the affinity's set to CPU.

Each completion queue has completion vector, which determines the CPU cores to deliver interrupts, Event Queue(EQ) for interrupt notification.A completion vector corresponds to an EQ in kernel-mode host memory, EQ entries contain the CQ numbers to notify.

## Advantages of vector affinity:
Assign each CEQ vector to different CPU when possible, then when creating a CQ use the vector for the CEQ id. this allows completion work to be distributed over multiple cores, A device driver could use irq_set_affinity_hint to inform irqbalance about a preferred placement policy, irq balance would read this policy from /proc/irq/irq/affinity_hint.




<img width="504" alt="image" src="https://github.com/DineshSudham/RDMA-Device-Driver-Implementation-in-Linux-/assets/10152495/ba02a08a-9fc8-462d-bf97-7839ebec2c30">


RNIC generates INTR to the host, DMA's Event Queue Event, it contains the info about which event is processing the INTR.
host driver ISR processing retrieves the INTR event by manipulating the Event Queue Element.

## Linux kernel upstreams patches:

https://patchwork.kernel.org/project/linux-rdma/patch/20211003105605.29222-1-galpress@amazon.com/
https://patchwork.kernel.org/project/linux-rdma/patch/20211003105605.29222-1-galpress@amazon.com/

