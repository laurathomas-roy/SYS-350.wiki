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

