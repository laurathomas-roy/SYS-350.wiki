# [Module 3: Windows VMs with KVM & Terraform](https://research.cyfidant.com/sys350//terraform-wtih-kvm.html)

> Within this module, we will use pre-built qcow2 images with the Terraform libvirt provider to deploy Windows and Ubuntu VMs on KVM. Infrastructure will be separated from configuration!

## KVM VMs with Terraform

In module 1, I created manual VMs with `virt-install`. I run it once with a bunch of flags and it creates the VM. If another VM is needed of the sort, I need to type the same command out all over again. However, with [Terraform](https://github.com/laurathomas-roy/SYS-350/wiki/Terraform), the VM only has to be declared once with HCL, and can be applied as many times as needed!

Instead of downloading ISOs and running installers, I will be using pre-built qcow2 images (a complete VM disk image). The images are hosted at `http://192.168.3.205:3000/`:

| **Image File**    | **OS**              | **Default User** | Use Case            |
| ----------------- | ------------------- | ---------------- | ------------------- |
| win2k25.qcow2     | Windows Server 2025 | Administrator    | Domain Controller   |
| win11.qcow2       | Windows 11          | champuser        | Client Workstation  |
| ubuntu22.04.qcow2 | Ubuntu 22.04        | champuser        | Linux server/client |

> When Terraform applies a `libvirt_volume` with a `create` block, it downloads the qcow2 image into the local libvirt storage pool!

## From virt-install to Terraform

In module 1, I used `virt-install` to create each VM. Now, I am going to translate each flag used to Terraform. Below is an example of the `virt-install` command I ran initially to manually deploy Windows Server 2025 from a pre-built qcow2 image:

```
# Module 1: Deploy a VM with virt-install
# Download the qcow2 image first
wget http://192.168.3.205:3000/win2k25.qcow2 -O /var/lib/libvirt/images/win2k25.qcow2

virt-install \
  --name dc1 \
  --memory 8192 \
  --vcpus 4 \
  --disk path=/var/lib/libvirt/images/win2k25.qcow2,format=qcow2 \
  --network network=default \
  --graphics vnc,listen=0.0.0.0 \
  --import \
  --noautoconsole \
  --autostart
```

Using this as a starting point, I am going to translate each flag into a Terraform equivalent.

#### The Provider Block

To begin, I need to list a provider. `virt-install` does not need to do this, as it communicates directly to libvirt. Terraform does not do this, so I need to clarify which plugin to use.

```
# No virt-install equivalent — Terraform needs this to load the provider
terraform {
  required_providers {
    libvirt = {
      source  = "dmacvicar/libvirt"
      version = ">= 0.9.0"
    }
  }
}

provider "libvirt" {
  uri = "qemu:///system"
}
```

#### The Volume (Disk Image)

In libvirt, the `--disk` flag tells `virt-install` where to find the disk image. In Terraform, I will use a `libvirt-volume` resource to tell the provider where to download the qcow2 file:

```
resource "libvirt_volume" "vm_disk" {
  name     = "${var.student_name}-dc1.qcow2"
  pool     = "images"
  capacity = 42949672960

  target = {
    format = {
      type = "qcow2"
    }
  }

  create = {
    content = {
      url = "http://192.168.3.205:3000/win2k25.qcow2"
    }
  }
}
```

The image is downloaded into the storage pool, which has a copy-on-write clone created from it. This means I can deploy the same base image for multiple VMs without compromising disk space!

#### Step 3: The Domain (VM)

The libvirt `--name`, `--memory`, and `--vcpus` flags become the top-level arguments of a `libvirt_domain` resource:

```
resource "libvirt_domain" "vm" {
  name   = "${var.student_name}-dc1"
  memory = 8388608
  vcpu   = 4

  cpu = {
    mode = "host-passthrough"
  }

  os = {
    type         = "hvm"
    type_machine = "q35"
  }
}
```

#### Step 4: Disk Attachment

While `virt-install` defines and attaches the disk through `--disk`, Terraform separates these two actions. Disk attachment is done through a separate `disk` block inside of `libvirt-volume`:

```
# Terraform separates definition (volume) from attachment (disk)
devices = {
  disks = [
    {
      source = {
        file = {
          file = "/var/lib/libvirt/images/${var.student_name}-dc1.qcow2"
        }
      }
      target = {
        dev = "sda"
        bus = "sata"
      }
      driver = {
        name = "qemu"
        type = "qcow2"
      }
    }
  ]
}
```

#### Step 5: Networking

The `--network` flag from `virt-install` becomes a `network-interface` block, attaching the VM to the same default NAT network:

```
devices = {
  interfaces = [
    {
      source = {
        network = {
          network = "default"
        }
      }
      model = {
        type = "e1000"
      }
    }
  ]
}
```

#### Step 6: Graphics

The `--graphics` flag from `libvirt-install` becomes a `graphics` block in Terraform. If the config is set to `port = "-1"` with `autoport = true`, libvirt will pick an available VNC port automatically:

```
devices = {
  graphics = [
    {
      vnc = {
        auto_port = true
        listen    = "0.0.0.0"
      }
    }
  ]
}
```

#### Step 7: Autostart

The `--autostart` flag becomes a boolean:

```
autostart = true
```

### Conversion Cheat Sheet

| virt-install Flag    | Terraform Argument                            | Notes                                               |
| -------------------- | --------------------------------------------- | --------------------------------------------------- |
| `--name`             | `name`                                        | Direct mapping                                      |
| `--memory`           | `memory`                                      | Value in KiB (8388608 = 8 GB)                       |
| `--vcpus`            | `vcpu`                                        | Direct mapping                                      |
| `--disk` / `--cdrom` | `libvirt_volume` + `create` + `devices.disks` | Volume downloads image; domain attaches via devices |
| `--network`          | `devices.interfaces`                          | Use default or custom network                       |
| `--graphics vnc`     | `devices.graphics` with `vnc`                 | VNC with auto_port                                  |
| `--autostart`        | `autostart = true`                            | VM starts with host                                 |

## Windows Server 2025 Setup

To begin, I created a directory called `windows-server`. From here, I created `main.tf` and added the following provider block:

```
# main.tf - Windows Server 2025 via libvirt provider

terraform {
  required_providers {
    libvirt = {
      source  = "dmacvicar/libvirt"
      version = ">= 0.9.0"
    }
  }
}

provider "libvirt" {
  uri = "qemu:///system"
}
```

After it is implemented, I ran `terraform init` to download the provider. This gives my directory a working Terraform project without resources!

<img width="718" height="313" alt="image" src="https://github.com/user-attachments/assets/52805a76-be7a-43b2-87d1-877c558de1a6" />

#### Adding Variables

Now, I will add variables. These will allow me to customize the VM without editing the resource blocks:

<img width="608" height="601" alt="image" src="https://github.com/user-attachments/assets/1ec425ce-d98b-4533-ba18-46d93b1b002e" />

#### Adding the Volume

I next added the `libvirt-volume` resource block to `main.tf`. This will download the base image into the images storage pool:

<img width="525" height="763" alt="image" src="https://github.com/user-attachments/assets/836c7fd9-5a8e-41be-b4f4-c874d9e96de9" />

#### Adding the Domain

Now, I added the VM definition, the largest block. It references the volume for its disk, connects to the default network, and enables VNC graphics:

<img width="781" height="620" alt="image" src="https://github.com/user-attachments/assets/ac322d9d-68de-46ea-9904-3f08c8234689" />

<img width="360" height="458" alt="image" src="https://github.com/user-attachments/assets/36f47d0b-96d2-407a-bed5-767e4714598c" />


#### Adding Outputs

Lastly, I added output blocks so Terraform tells me how to connect following deployment:

<img width="974" height="205" alt="image" src="https://github.com/user-attachments/assets/d2518fc2-2307-446d-bd5f-79943671f2b1" />

### Completed File

With this, my `main.tf` file should be completed! The blocks are in order as such: provider, variables, volume, domain, outputs.

### Deploying

Time to test! I ran the following commands:

> Initialize (downloads the libvirt provider)

<img width="728" height="318" alt="image" src="https://github.com/user-attachments/assets/3d1b0b72-5b90-43ab-8d45-e5a587b987e4" />

> Preview what will be created

<img width="852" height="442" alt="image" src="https://github.com/user-attachments/assets/bbd00365-0f22-40f7-8b91-a30f6ddd264a" />

> Create the VM (type "yes" when prompted)

<img width="752" height="331" alt="image" src="https://github.com/user-attachments/assets/d9673eeb-9b55-4f0e-8c93-03cc372fb352" />


> Find the VNC port

virsh vncdisplay lthomasroy-dc1

>  Find the VM's IP address

virsh domifaddr lautathomasroy-dc1

# HELPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPP

### Accessing the VM

To access my new Windows VM, I have two choices:
- **VNC** — Run `virsh vncdisplay lthomasroy-dc1` to get the display number, then connect a VNC client to `localhost:N` where N is the port number (5900 + display). This gives you the full desktop for initial setup.
- **RDP** — Once the VM is running, connect with any Remote Desktop client to the VM's IP on port 3389. Find the IP with `virsh domifaddr lthomasroy-dc1`. The default credentials are `Administrator` / `redacted`.

## Switching VM Images

While before with `virt-install` I had to create a whole new command with a new image to create a new VM with a different image, now I can just change one variable: `image-path`! I can just pass a different value when it's time to apply:

```
# Windows Server 2025 (default in our config)
terraform apply -var "image_path=http://192.168.3.205:3000/win2k25.qcow2"

# Windows 11
terraform apply -var "image_path=http://192.168.3.205:3000/win11.qcow2"

# Ubuntu 22.04
terraform apply -var "image_path=http://192.168.3.205:3000/ubuntu22.04.qcow2"
```

> If the VM already exists, I need to destroy first! This will cause the old disk data to be lost.

#### Copy-on-Write in Practice

When `terraform apply` is ran with a `create` block in `libvirt-volume` (what my config has currently), libvirt downloads the image and makes a new qcow2 file, using the original as a backing store. This new file starts very small at only a few MB and grows larger as the VM writes data. This allows for:
- Deploying multiple VMs without using the same amount of disk space every time
- Each VM has its own independent disk, changes stay only in the one VM, does not translate to others
- The images via HTTP stay read-only and unchanged
To verify this, I can run `qemu-img info`:

```
# Check the backing file of a deployed VM disk
qemu-img info /var/lib/libvirt/images/lthomasroy-dc1.qcow2

# Output shows:
image: lthomasroy-dc1.qcow2
file format: qcow2
backing file: /var/lib/libvirt/images/win2k25.qcow2
cluster size: 65536
```

To apply multiple variables at once, the syntax would be as such:

```
# Deploy a Windows 11 client VM
terraform apply \
    -var "student_name=jsmith" \
    -var "image_path=http://192.168.3.205:3000/win11.qcow2" \
    -var "vm_name=client1" \
    -var "cpu_cores=2" \
    -var "ram_size=4194304"
```

#### Windows 11: Extra Requirements

The `libvirt_domain` resource from the `dmacvicar/libvirt` provider (v0.9.9) cannot express the XML elements that Windows VMs need. This is a known restraint, and just requires configuration of UEFI boot (OVMF), ACPI, APIC, and Hyper-V paravirtualization features.

While I deploy Windows 11, I need to use `null-resource` with `virsh` to define the VM from XML that includes these elements. Below is the working pattern that has been tested on the course KVM host:

```
# Download the image
resource "null_resource" "download_image" {
  provisioner "local-exec" {
    command = "sudo bash -c 'wget -q -O /var/lib/libvirt/images/${var.student_name}-client1.qcow2 http://192.168.3.205:3000/win11.qcow2; chown libvirt-qemu:kvm /var/lib/libvirt/images/${var.student_name}-client1.qcow2; chmod 660 /var/lib/libvirt/images/${var.student_name}-client1.qcow2'"
  }
}

# Define and start with virsh (includes UEFI and Hyper-V features)
resource "null_resource" "create_vm" {
  depends_on = [null_resource.download_image]

  provisioner "local-exec" {
    command = "sudo virsh destroy ${var.student_name}-client1 2>/dev/null; sudo virsh undefine ${var.student_name}-client1 2>/dev/null; sudo tee /tmp/${var.student_name}-client1.xml > /dev/null << 'XMLEOF'\n<domain type=\"kvm\">\n  <name>${var.student_name}-client1</name>\n  <memory unit=\"KiB\">4194304</memory>\n  <vcpu placement=\"static\">2</vcpu>\n  <os>\n    <type arch=\"x86_64\" machine=\"q35\">hvm</type>\n    <loader readonly=\"yes\" type=\"pflash\">/usr/share/OVMF/OVMF_CODE_4M.fd</loader>\n    <nvram>/var/lib/libvirt/qemu/nvram/${var.student_name}-client1_VARS.fd</nvram>\n    <boot dev=\"hd\"/>\n  </os>\n  <features>\n    <acpi/>\n    <apic/>\n    <hyperv mode=\"custom\">\n      <relaxed state=\"on\"/>\n      <vapic state=\"on\"/>\n      <spinlocks state=\"on\" retries=\"8191\"/>\n    </hyperv>\n    <vmport state=\"off\"/>\n  </features>\n  <cpu mode=\"host-passthrough\" check=\"none\" migratable=\"on\"/>\n  <clock offset=\"localtime\">\n    <timer name=\"hypervclock\" present=\"yes\"/>\n  </clock>\n  <devices>\n    <disk type=\"file\" device=\"disk\">\n      <driver name=\"qemu\" type=\"qcow2\"/>\n      <source file=\"/var/lib/libvirt/images/${var.student_name}-client1.qcow2\"/>\n      <target dev=\"sda\" bus=\"sata\"/>\n    </disk>\n    <interface type=\"network\">\n      <source network=\"default\"/>\n      <model type=\"e1000e\"/>\n    </interface>\n    <graphics type=\"vnc\" port=\"-1\" autoport=\"yes\" listen=\"0.0.0.0\"/>\n  </devices>\n</domain>\nXMLEOF\nsudo mkdir -p /var/lib/libvirt/qemu/nvram && sudo cp /usr/share/OVMF/OVMF_VARS_4M.fd /var/lib/libvirt/qemu/nvram/${var.student_name}-client1_VARS.fd 2>/dev/null; sudo virsh define /tmp/${var.student_name}-client1.xml && sudo virsh start ${var.student_name}-client1"
  }
}
```

> wow that's a lot

Key differences from the Windows Server 2025 XML:

- `<loader>` and `<nvram>` — UEFI firmware. Windows 11 requires UEFI; Windows Server 2025 can use BIOS.
- `<features>` block — ACPI, APIC, and Hyper-V paravirtualization. Required for Windows to boot properly under KVM.
- `<vmport state="off"/>` — Disables the QEMU guest agent channel, which can interfere with Windows.
- `<hypervclock>` — Hyper-V clock for accurate timekeeping, important for Kerberos authentication.

Module 3 uses `win2k25` for the DC, but Module 4 will use `win11.qcow2` and `ubuntu22.04.qcow2` for domain join testing. This will just mean for the same Terraform config, but different variable values.

## Directory Structure for Multiple VMs

#### One Directory Per VM

Terraform will manage all resources in the current working directory. If I put two `libvirt-domain` resources in the same directory, `terraform apply` will create both and `terraform destroy` will destroy both. For separately managed VMs, it will be important to use one directory per VM. Below is an example tree:

```
# Recommended directory structure
sys350-infra/
├── windows-server/          # Windows Server 2025 (domain controller)
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tfvars
├── windows-client/          # Windows 11 client
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tfvars
├── ubuntu-server/           # Ubuntu server
│   └── main.tf
└── .gitignore
```

#### Splitting main.tf into Multiple Files

Terraform will read all `.tf` files in the current directory. I can split my config across files for readability. For example, I can split my blocks as such:

```
# Split by concern, not by resource count
windows-server/
├── main.tf           # Provider and resource blocks
├── variables.tf      # All variable definitions
├── outputs.tf        # All output definitions
└── terraform.tfvars  # Default variable values
```

#### Managing Multiple VMs

With separate directories, I can manage each VM independently of one another:

```
# Start the domain controller
cd windows-server
terraform init
terraform apply -var "student_name=lthomasroy"

# In another terminal, start the client
cd windows-client
terraform init
terraform apply -var "student_name=lthomasroy"

# Destroy only the client (server stays running)
cd windows-client
terraform destroy -var "student_name=lthomasroy"

# Destroy everything
cd windows-server
terraform destroy -var "student_name=lthomasroy"
cd ../windows-client
terraform destroy -var "student_name=lthomasroy"
```

#### Shared Networking

As of now, I have it set that all VMs are using `network_name = default`. They will all be attached to the same libvirt NAT network, meaning they can all interact with one another and access the internet. If I need to create isolated networks, I need to define a `libvirt_network` resource in one directory and reference it from the others:

```
# Optional: create a custom network
resource "libvirt_network" "lab_net" {
  name   = "lab-network"
  mode   = "nat"
  domain = "lab.local"

  addresses = ["192.168.100.0/24"]

  dhcp {
    enabled = true
  }
}

# Then attach VMs to it:
devices = {
  interfaces = [
    {
      source = {
        network = {
          network = libvirt_network.lab_net.name
        }
      }
      model = {
        type = "e1000"
      }
    }
  ]
}
```

#### My .gitignore File

Lastly, I committed my `.tf` and `.tfvars` files to Git, making sure that my state file and `.terraform` directory is not included:

```
# .gitignore for Terraform projects
.terraform/
terraform.tfstate
terraform.tfstate.backup
terraform.tfstate.*.backup
crash.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
```

**this concludes my work for this lab!:)**