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

After shutting down my **Virtual Lab** VM (Windows 10), I proceeded to edit its `.vmx` file, located at:

`V:\Virtual\VMware\Virtual Lab\Virtual Lab.vmx`

I then navigated to the following lines:

```text
nvme0:1.fileName = "Virtual Lab-Data.vmdk"
nvme0:1.present = "TRUE"
```

...and updated them to:

```text
nvme0:1.fileName = "Virtual Lab-Data.vmdk"
nvme0:1.present = "TRUE"
nvme0:1.mode = "independent-persistent"
nvme0:1.sharing = "multi-writer"
```

With the **Linux VM** shut down, I edited its configuration as well. I added the **Virtual Lab-Data.vmdk** as another NVMe drive. The VM configuration for **Virtual Lab - Linux VM** is located at:

`V:\Virtual\VMware\Virtual Lab (Pop!_OS)\Virtual Lab (Pop!_OS).vmx`

I made the same changes to this VM’s configuration file.

```text
nvme0:1.fileName = "V:\Virtual\VMware\Virtual Lab\Virtual Lab-Data.vmdk"
nvme0:1.present = "TRUE"
nvme0:1.mode = "independent-persistent"
nvme0:1.sharing = "multi-writer"
```

---

### Explanation of Settings

For those who might be newer to virtual machine configurations, here's a breakdown of what these settings mean:

- **`nvme0:1.fileName = "Virtual Lab-Data.vmdk"`**  
  This line specifies the file that the virtual disk (like a hard drive for the VM) will use. In this case, it’s pointing to the file **Virtual Lab-Data.vmdk**, which contains the data for the VM.

- **`nvme0:1.present = "TRUE"`**  
  This ensures that the virtual disk is actually available to the VM when it starts. If this were set to `"FALSE"`, the disk wouldn’t show up for the VM to use.

- **`nvme0:1.mode = "independent-persistent"`**  
  This setting tells VMware that the disk should act independently of the VM’s snapshots. This means that changes to this disk are permanent and won’t be affected by taking snapshots of the VM. It's useful for disks that store data you don’t want to be reversed, like shared databases.

- **`nvme0:1.sharing = "multi-writer"`**  
  This option allows multiple VMs to access and write to the same disk. This can be useful for shared data between VMs, but you need to be careful because if not managed correctly, it can lead to data corruption.

---

### Risks of Configuring Shared Disks

While setting up shared disks between VMs can be powerful, it also carries some risks:

1. **Data Corruption**  
   Since multiple VMs can write to the same disk, there’s a risk of data corruption if they’re not carefully coordinated.

2. **Performance Issues**  
   Sharing disks between multiple VMs can create performance bottlenecks if the disk becomes a point of contention.

3. **Complexity in Management**  
   Configurations like these can become complex to manage over time, especially when dealing with snapshots or changes to the disk. It’s important to understand the implications of these settings thoroughly to avoid issues down the line.

Always proceed cautiously and be prepared for the additional complexity these configurations introduce.





