## Host
| Name  | OS             | CPU       | RAM   | Notes                           |
| ----- | -------------- | --------- | ----- | ------------------------------- |
| TRASH | Windows 11 Pro | i7-10700K | 32 GB | Hyper-V host, VMs on E:\Hyper-V |

## Virtual machines
| Name          | OS                      | IP address                           | CPU | RAM  | Disk  | Purpose               |
| ------------- | ----------------------- | ------------------------------------ | --- | ---- | ----- | --------------------- |
| ubuntu-srv-01 | Ubuntu Server 26.04 LTS | DHCP – use: ubuntu-srv-01.mshome.net | 2   | 4 GB | 25 GB | First practice server |

## Networks
| Name | Type | Notes |
|---|---|---|
| Default Switch | NAT (Hyper-V) | Gives VMs internet; addresses can change after reboot |
