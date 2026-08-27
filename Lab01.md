192.168.3.201
cncs-sysadmin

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