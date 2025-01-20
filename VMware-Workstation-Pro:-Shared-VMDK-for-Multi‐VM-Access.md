# Shared Disk for Virtual Lab

The task before the task can be quite exciting as it gives me an opportunity to go even deeper into a topic, and in a way, get lost in it. Of course, this means the actual task itself doesn’t get done right away, which can lead to fatigue as all the effort goes into the solution before the solution.

In this case, my main system, **R5**, has been happily running Windows 10 with several VMs nested underneath it. It’s my Virtual Lab system and has performed wonderfully. However, I also have a need for a Virtual Lab host based on Linux that can access the Data Drive storing all the VMs simultaneously.

## The Problem

By hosting my Virtual Lab Host VMs in VMware Workstation Pro, I’ve encountered several showstoppers or compromises. While these approaches *could* work, they don’t deliver the enjoyable experience I’m aiming for.

### iSCSI to a Raspberry Pi (or Similar Low-Power Hardware)
This was a promising idea. I already run an Intel Compute Stick for remote SSH access and HomeKit administration, so the added power usage wouldn’t be too bad. My power bill would remain reasonable, and it’d be fun to set up.

- **Showstopper**: Bandwidth. Running VMs over a 1Gb/s Ethernet connection would be painful—fun to build but terrible to use.

### iSCSI Virtual Machine
This idea had tons of potential. I could experiment with Windows Server, FreeBSD, OpenBSD, and Linux variants of iSCSI platforms. The iSCSI VM would run when the Virtual Lab Host VMs needed Data Disk access for working with nested VMs.

- **Showstopper**: VMware Workstation Pro doesn’t support VMXNET3 adapters, so I’m limited to 1Gb/s. This bottleneck diminishes the usability of this solution.

### SMB/NFS
Simple and reliable. One VM could host the Data Drive, and the other could access it over SMB or NFS.

- **Showstopper**: Same 1Gb/s limitation as above. It’s also a boring solution—functional but uninspiring.

## The Solution

The best approach for now is to use **Shared VMDK disks** in VMware Workstation Pro. While there are some drawbacks (e.g., potential issues with simultaneous access or host VMs stepping on each other’s toes when using nested VMs), these are manageable since I’m the sole user. Performance-wise, this solution avoids the network bottleneck altogether.

### Summary of Shared VMDK Issues
ChatGPT, provide a short summary of the potential downsides of Shared VMDK disks in VMware Workstation Pro, such as:

- Risks of file corruption with concurrent writes.
- Limited compatibility or scalability compared to other storage options.
- Potential performance degradation under heavy I/O loads.

## Setup

*Section intentionally left blank for now—to be added later.*
