## Hyper-V CPU  
Get-VMProcessor -VMName

**Enable virtualization/nested support for the VM CPU**  
Set-VMProcessor -VMNane <vmname> -ExposeVirtualizationExtensions





## Hyper-V Networking
Get-NetAdapter

**Create new Internal Network Switch**  
New-VMSwitch -Name <switch-name> -SwitchType <switch-type>