# [Module 1: Enterprise Virtualization](https://research.cyfidant.com/sys350//module1-lecture.html)

> 192.168.3.201 \ cncs-sysadmin

## Installing KVM

### Hardware Prerequisites

> Before installing KVM, I ensured that my processor could support hardware virtualization. Supporting CPUs will have Intel VT-x or AMD-V extensions, and need to be enabled in the BIOS/UEFI firmware.

The below command will check for virtualization support in CPU flags:

![pic1](https://github.com/user-attachments/assets/9d737691-3fe9-4846-9995-ea785c0498a3)

I know that virtualization is supported since more than 0 is returned, signifying one per CPU core/thread.

### Ubuntu Server Installation

The following commands update and install the proper KVM packages:

`sudo apt update`

`sudo apt install -y qemu-system-x86 libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager cockpit cockpit-machines`

Next, I added my user to the libvirt group:

![pic2](https://github.com/user-attachments/assets/467fa018-e0db-4a8e-be59-d65c39a9a315)

Lastly, I started/enabled the libvirtd service and verified its installation:

![pic3](https://github.com/user-attachments/assets/34b301d3-a489-413f-a712-bce485d8a233)

### Verification Commands

To check that KVM is functioning properly, I ran the following commands:

![pic4](https://github.com/user-attachments/assets/b025f470-9fda-4cca-9b10-66f6c83e744e)

### Nested Virtualization

Nested virtualization allows you to run KVM inside a VM. This course uses nested virtualization so each we can run our own hypervisor environments within a single physical host or cloud instance.

I used the following commands to enable nested virtualization on a KVM host:

![alt](https://github.com/user-attachments/assets/5f3df67d-9b3d-4c21-ae29-a30556ef1802)

> checks current nested virtualization status (currently enabled)

![alt](https://github.com/user-attachments/assets/3e6519de-178a-48f7-a2ca-5ad620e61776)

> enables nested virtualization temporarily (not sure if necessary since it is already enabled for me)

![alt](https://github.com/user-attachments/assets/c85494d9-4187-4a54-9c35-d103fb529ee3)

> make change persistent

## Managing VMs with virsh

`virsh` is the command-line tool used for managing VMs through libvirt. It communicates with the `libvirtd` daemon, controlling VM lifecycles, configuration modifications, and virtual resource management. Utilization of virsh requires libvirt to be running with proper user access (libvirt group).

### VM Lifecycle Commands

`virsh list --all`

     Id   Name           State
    ------------------------------
     1    ubuntu-server  running
     2    win-server     shut off

> list all VMs (running and stopped)

`virsh start ubuntu-server`
> start a VM

`virsh shutdown ubuntu-server`
> graceful shutdown (sends ACPI signal, waits for guest OS to shut down)

`virsh destroy ubuntu-server`
> force stop (equivalent to pulling the power cord)

`virsh suspend ubuntu-server`
> suspend (pause, state saved to memory)

`virsh resume ubuntu-server`
> resume from suspend

### VM Definitions with dumpxml and define

In libvirt, every VM is described by XML definitions. It defines the VM's name, CPU count, disk devices, network interfaces, graphics settings, etc. `dumpxml` exports the definitions, and `define` imports it.

`virsh dumpxml ubuntu-server > ubuntu-server.xml`
> Export VM definition to XML file

`virsh define ubuntu-server.xml`
> Define a VM from XML (creates the VM without starting it)

`virsh undefine ubuntu-server`
> Undefine a VM (removes definition, does not affect disk images)

`virsh edit ubuntu-server`
> Edit VM definition in place

### Console Access 
To connect to a VMs serial console, the command `virsh console` can be used.

![alt](https://github.com/user-attachments/assets/f2ed4520-674b-4fce-aad9-8f775f41c83b)

### Autostart Configuration
Below are commands for autostarting, disabling autostart, and checking the autostart status for a VM:

`virsh autostart ubuntu-server`
> Enable autostart for a VM

`virsh autostart --disable ubuntu-server`
> Disable autostart

`virsh list --all --autostart`
> Check autostart status for all VMs

## Creating VMs with virt-install
`virt-install` is the command-line tool for creating new virtual machines. It generates the appropriate libvirt XML definition and launches the installation process.

![alt](https://github.com/user-attachments/assets/d8a2756b-62c8-452f-8c2b-13e5e193a515)

### Creating a Linux VM
First, I downloaded the Ubuntu Server 22.04 ISO:

![alt](https://github.com/user-attachments/assets/5ac79574-aa12-4a1a-9967-ca9e09879505)

Then, I created the Ubuntu VM:

![alt](https://github.com/user-attachments/assets/99b41f2b-b95a-40df-8852-959b626493dc)

After it was created, I needed to continue installation from Cockpit. I did this by navigating to `https://myServerIP:9090` and logged in with my cncs-sysadmin credentials. I followed default installation of Ubuntu, and then my VM was ready!

![alt](https://github.com/user-attachments/assets/9ed27d23-afad-4231-901d-1c0216e3f475)

### Graphics and Console Options
There are several graphics backends that are supported by `virt-install`.

- **VNC**: Default, connects on port 5900+, allows for remove access via VNC clients
- **SPICE**: Better performance for graphical desktops w/ audio support, USB redirection, encryption
- **Serial console**: Text-only, good for headless servers. Configured w/ `--graphics none --serial pty --console pty`

### Common Pitfalls
- Forgetting to specify `format=qcow2` in the `--disk` option defaults to raw format, which cannot use snapshots.
- Not including the VirtIO driver ISO when creating Windows VMs results in missing disk and network during installation.
- Using `--network default` creates a NAT network, which may not be suitable for production-like environments.
- Insufficient RAM or disk space causes the installation to fail or the VM to perform poorly.
- Not checking `os-variant` values with `osinfo-query os` may result in suboptimal default configurations.

## Virtual Hardware
### VirtIO: Paravirtualized Devices

VirtIO is a standardized interface for virtual devices that enables paravirtualization. Instead of emulating real hardware (which requires the guest to use generic drivers and introduces translation overhead), VirtIO provides a simplified, shared-memory communication mechanism between the guest and the hypervisor. The guest uses VirtIO-aware drivers that know they are running in a virtual environment and can communicate efficiently with the host.

### VirtIO Device Types

![alt](https://github.com/user-attachments/assets/8df7588f-4ef6-4c17-8b33-3aca757f8dbf)

### Disk Formats: qcow2 vs raw
The different disk formats determine how the VMs virtual disk is stored on the host file system:

![alt](https://github.com/user-attachments/assets/6c61ca67-bf31-4e58-bad6-5cd19ccccedf)

### Copy-on-Write and Snapshots
As mentioned above, qcow2 uses copy-on-write, or COW, to allocate disk blocks when the guest first writes to them, meaning a 40GB vdisk could initially only occupy a few hundred MB on the host!

Snapshots capture the state of a qcow2 disk at a certain place in time, creating a new file that stores only changes that occur after the snapshot is taken.

Lets take a snapshot of a running VMs disk (SHUT DOWN VM!):

![alt](https://github.com/user-attachments/assets/0a971807-c033-440d-93e9-e4bf44f25ded)

![alt](https://github.com/user-attachments/assets/26f10cb6-d855-455a-a9bb-bb190775386f)

### Disk Resizing
To resize the virtual disk, I can use the following commands:

![alt](https://github.com/user-attachments/assets/e7c4fad9-0ad7-4527-9572-591aafa71642)

## Linux Network Bridging
A network bridge operates at Layer 2 and functions like a software switch. It learns MAC addresses from devices connected to its ports and forwards frames to the appropriate ports. With KVM, bridges allow VMs to connect directly to the physical network, allowing them to have their own IP addresses on the same subnet as my host!

### Security Considerations
With bridged networking, VMs are directly accessible from the physical network:
- VMs recieve IP addresses from the same DHCP server as physical machines
- VMs can communicate with one another without passing through the host firewall
- The host firewall doesn't automatically filter through bridge traffic. This can be accomplished via `bridge-nf-call-iptables`.

## libvirt Virtual Networks
### Network Types Overview

**NAT Network**:
- Guests get private IPs (e.g., 192.168.122.x)
- Outbound traffic via masquerade/SNAT
- External hosts cannot initiate connections to guests
- Default libvirt network type
- Good for isolated lab environments

**Routed Network**:
- Host acts as router between guest/physical network
- Guest IP are visible to external hosts
- Requires routing config on the physical network
- Good for multi-subnet lab topologies

**Isolated Network**:
- No NAT/routing, no forwarding
- Guests can only communicate with one another
- No connectivity to host/external networks
- Useful for testing network services in isolation

**Bridge Mode (macvtap)**:
- Direct connection to physical network via macvtap
- No bridge interface required
- Guest appears as separate MAC on physical network
- Limitation: host and guest cannot communicate directly

### Network XML Definitions
Each libvirt network is defined by an XML config file:

![alt](https://github.com/user-attachments/assets/b317b287-8193-4458-81b6-88302ddef90d)

## Docker Fundamentals
### Essential Docker Commands
To utilize docker, I first installed it: `sudo apt install docker.io`. Next, I pulled an nginx image from a registry and ran the container:

![alt](https://github.com/user-attachments/assets/9a4688b9-2102-4101-86a5-78fc79b57eb0)

Next, I listed running containers, as well as listed all containers:

![alt](https://github.com/user-attachments/assets/72772b40-3cea-4946-98ae-d9f165607cab)

I viewed container logs: 

![alt](https://github.com/user-attachments/assets/78a9d71c-834e-4efc-a85b-64449df8ec8b)

Next, I executed in my running container:

![alt](https://github.com/user-attachments/assets/8ccf4dfe-7bcd-40f7-896d-b8a519d06e6d)

Lastly, I stopped and removed my container, and removed the image:

![alt](https://github.com/user-attachments/assets/da0351d9-7bcd-4ec8-be14-1eca95230430)

### Docker Compose
Docker Compose defines and runs multi-container applications using a YAML file. It manages the lifecycle of all containers as a single unit, handling networking, volumes, and dependencies.

To test out docker compose, I redownloaded the nginx image and created my docker-compose yml file as such:

![alt](https://github.com/user-attachments/assets/f96cd1cc-33f3-444c-a222-6292e6ec182a)

I then started the services defined in docker-compose.yml:

![alt](https://github.com/user-attachments/assets/59036bc4-dae1-41f0-85e0-ef1a12c5d757)

> note: I had to install the docker-compose package prior to using docker-compose!

I was able to view the running services and view logs for all services:

![alt](https://github.com/user-attachments/assets/ee558236-32c0-4d3e-90ca-1e840f999a6b)

Lastly, I stopped and removed all services, including volumes:

![alt](https://github.com/user-attachments/assets/d062a86b-5bec-441a-a0f8-aa882df8d905)

**this concludes my work for the module!**

## Notes/Reflection
- I liked the format of this module! I thought it was incredibly helpful to incorporate information about the topics I was going to apply intertwined with the lab. However, this made it a bit difficult at times for me to distinguish what work I should be doing vs. what I should just be reading.
- I learned a LOT from this module, which makes sense since it was very introductory. I want to try and learn more about some of the hardware terminology that didn't stick in my brain right away, like VNC/QCOW2/KVM.