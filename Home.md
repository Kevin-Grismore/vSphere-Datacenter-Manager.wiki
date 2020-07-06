This project automates the clone-deploy-boot process that was previously conducted manually in vCenter by the client. Clone, deploy, and boot are the steps undertaken on the datacenter to prepare VMs for use. In this case, VMs were used as labs for VMware certification classes.

# How it works

### The Kit Info file
This application's execution depends on a Kit Info file, an XML document that contains key-value pairs defining a kit, shorthand for a vApp and all its contents and properties. vApp is VMware's name for a collection of VMs with shared resources. A kit contains a name, a list of VMs and their respective names, as well as networks that each VM must connect to. At startup, the kit info is read in and a list of kits is displayed. Existing kits can be edited and new kits can be added. Most of this work is done is 27vApp/AddKit.cs. The classes that are written to and read from the Kit Info file are KitInfo and VM, which can be found in 27vApp/KitInfo.cs and 27vApp/VM.cs.

For file writing and reading, this application uses a modified form of C#'s Dictionary class that is serializable. This can be found in 27vApp/SerializableDictionary.cs.

### Scanning
From 27vApp/Form1.cs:

`private void ScanCloneTargets_Click(object sender, EventArgs e)`

After logging in, users can select a kit and scan the datacenter for vApps with names matching the kit name. A base copy of a kit must exist on at least one server before it can be cloned or deployed. Servers containing the selected base vApps are displayed to the user.

## Clone-deploy-boot

### Clone
From 27vApp/Form1.cs:

`private void CloneToTargets_Click(object sender, EventArgs e)`

The clone step is used to ensure efficiency during the deploy step. _Cloning_ refers to the process of copying an entire base vApp from one server to another. It's important to have a base vApp on each server intended for deployment because each server has its own storage unit. Deploying a vApp from storage on a different server is possible, but the files used for deployment would need to be copied to each target server for every deployment.

Example:
> Deploying without cloning:
> >      Deploy n vApps to Server 1 from base vApp on Server 1: fast copy * n
> >      Deploy n vApps to Server 2 from base vApp on Server 1: slow copy * n
> Deploying with cloning:
> > Clone vApp from Server 1 to Server 2: slow copy * 1
> > >      Deploy n vApps to Server 1 from base vApp on Server 1: fast copy * n
> > >      Deploy n vApps to Server 2 from base vApp on Server 1: fast copy * n

The entire clone-deploy-boot process can take several hours when dozens of kits are needed, so saved time is valuable. The more servers that are targets for deployment, and the more deployments there are, the more time cloning first saves.

The final part of the clone step is to create linked clone snapshots of each VM in the base vApp on the server it's been cloned to. A VM created from a linked clone snapshot is defined only by the difference in files between it and the VM it has been cloned from. This makes the cloning process faster and more storage-efficient, but depends on the base vApp persisting in a pristine state.

### Deploy

From 27vApp/Form1.cs:

`private List<VirtualApp> Deploy()`

The deploy step begins with the cloning of each VM from its snapshot in the base vApp to however many deployed vApps are needed. As each VM is cloned, it needs to be plugged into a network that is shared across the vApp so the VMs may communicate with each other. The VM that is directly accessed by the eventual user of the VMs is also connected to a separate network that provides an internet connection for remote access. Finally, each VM in the vApp is assigned a boot order and a few other custom properties.

### Boot

From 27vApp/Form1.cs:

`private void Boot(List<VirtualApp> vAppsToBoot)`

The boot step instructs each vApp to boot, and the vApp in turn boots its VMs based on the assigned boot order. Once the VMs are fully powered on, a vSphere Guest Operations Manager is created to execute PowerShell scripts on target VMs. This is used to assign an IP address to the VM that is connected to the internet and used for remote access.

Since boot times can be unpredictable and a VM being completely booted is required before running scripts on the guest OS, boot tasks are created asynchronously and scripts are not executed until all boot tasks report in as successful. These boot tasks are checked at one minute intervals.

## Additional Features
### Shut Down and Delete
When all the vApps and VMs are done being used, it can be cumbersome to shut down and delete them all from their respective servers. This application provides the ability to select a list of vApps to either shut down or shut down and delete. The shut down and delete tasks are managed using the same asynchronous method as the boot task.