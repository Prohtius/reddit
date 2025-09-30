DFS does not require the swapping of disks between servers in the event of a failure. Should one of the DFS servers fail, there is minimal disruption to the users.

> A) In case of data HDD failure of our primary server ( let us call it PC-1) due to the Hard disk (HDD) such as HDD not detecting, disk corruption etc. , we would like to pause/stop the DFS replication, and physically pull out the HDD from the secondary server ( say PC-2) so as to replace the existing HDD in the first server (PC-1) to connect to the applications and retaining the NTFS file permissions. Is this doable in DFS-R setup ?

## The following services should be installed on PC-1 and PC-2:
```File and Storage Services
└── [ ] File and iSCSI Services
    ├── [ ] Data Deduplication
    ├── [ ] DFS Namespaces
    └── [ ] DFS Replication
```
## Given the folder structure below
```
D:/
└── Public-Shares
    ├── Jedi
    └── Senate
```

1. There should be a namespace that was created in DFS such as "public-shares".
    full namespace name would be \\<domain_name>\public-shares (i.e \\lan.galactic-republic.org).
2. Within the namespace, for any folders you want to use in DFS. (i.e. Jedi and Senate)
    path = \\lan.galactic-republic.org\public-shares\jedi -or- \\lan.galactic-republic.org\public-shares\senate
3. Once setup with multiple servers, DFS picks the "closest" server based on sites in Active Directory, if only one site, then it will pick a server based on other criteria. Users will not always map to the same server if only one site. There is no way I am aware to set that outside of using sites in AD.
Not complete step-by-step
3. Create DFS replication group.
4. Add servers and folders to replicate.
5. DFS replicates between PC-1 and PC-2
6. Users are mapped to \\lan.glaactic-republic.org\public-shares\jedi -or- \\lan.galactic-republic.org\public-shares\senate through group policies, logon scripts, or manual mappings ONLY. No user should be connecting to shares using the UNC method of \\<server_name>\<share_name> (i.e \\fs-01\public-shares).

> B) In case of failure of the primary server (PC-1) due to any reasons other than the HDD, such as OS not booting etc., we would like to pull out the data HDD from this primary server and connect to the secondary server (PC-2), rename this secondary as PC-1 and start using it to connect to the applications and retaining the NTFS file permissions.

## PC-1 or PC-2 "breaks"
8. Users never know that a server is "offline" as DFS automatically connects users to the share that is online. There should be no interruption that the user notice.

>Notes:
>Storage Replica is not suitable for our use case in Windows Server 2019 Standard, due to the limitation of only 1 replica partnership ( i.e Volume) with size of max 2TB. We have multiple volumes in the server, and upgrading to Datacenter is expensive for us.<br/>
Storage Replica is not used in DFS.

>We understand DFS replica would take care of the "fail-over’ part as the DFS cluster would switch replication to either of PC-1 or PC-2 upon failure, but we need to give the virtual cluster a totally different name, such as PC-3 (correct me if I am wrong?). This would not be possible for us so we would like to retain the application connectivity to “PC-1” as the server and not through any other name. The reason to go for a replication route, rather than a ‘manual backup and restore’ is to reduce operations downtime.
There is no "cluster" in the traditional sense... DFS can replicate data between servers in just a few minutes, depending the schedule that had been setup.

>For us, the file data is more important than OS drive or OS data. The secondary server in our case would be having the same OS, processor, memory as that of the primary and we are considering DFS-R for the filesystem recovery
Outside of Microsoft Server and the DFS Namespace and DFS Replication roles installed, so long as there is enough disk space, processor and memory do not matter in DFS.

>The server and our client PCs are all hosted on premises. We do not have any Azure VM or any cloud PCs involved.
>(P.S: We are aware of DFS replication limitations, such as limitations in replicating locked files, not being able to replicate VSS copies, ‘Shared’ file permissions as it works on file level and not volume level etc.)
OnPrem is fine for DFS

Let me know if you have any further questions. 😃
