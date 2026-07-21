# Workshop 01 - Proxmox

## Objective

Demonstrate an understanding of virtualization, Proxmox, and the role of a hypervisor.

---

## Part 1 - Concepts

1. Explain the difference between:
   - Hardware  
      Hardware refers to the physical machine all processes are run on. This includes all basic and non basic parts that make up a computer that span across input/output, storage, and other resources.
   - Hypervisor  
      Hypervisor is the software that gives us the ability to create virtual machines. It is the in between layer from our hardware and the virtual environments.
   - Virtual Machine  
      Virtual machines is software that pretends to be a physical machine by borrowing some of those resources from the physical machine.
   - Operating System  
      The operating system is the software that manages all of the computers resources to make sure all of the other software that wants to use those resources can do so in an orderly fashion.

2. Why did we install Proxmox instead of Debian directly onto the Mini PC?  
   I chose to install Proxmox onto my mini pc in order to use its hypervisor abilities to create containers and VMs where I can host all types of processes and applications on a single physical machine

3. What problem does virtualization solve?  
   The problem virtualization solves is the need of multiple physical machines and the limitation of not having infinite resources for multiple machines

4. If your Development VM crashes, why is Proxmox still running?  
   Proxmox is the hypervisor software that allocates resources to the VMs, they are two different processes where VMs is a child process that wont disrupt the parent

5. Why can multiple VMs share one physical CPU?  
   Yes, multiple VMs can use one physical CPU because the hypervisor software manages the physical machines resources.

6. Explain why allocating 8 GB of RAM to four VMs does not necessarily require 32 GB of physical RAM.  
   Hypervisors are responsible for using memory virtualization techniques to pool and share memory based on real time demand

---

## Part 2 - Architecture

Draw your current infrastructure.

![Infrastructure](../diagrams/Architecture%20Diagram.jpg)

Include:

- Mini PC
- Proxmox
- Development VM

Explain what each layer is responsible for.

---

## Part 3 - Scenario

A coworker says:

> "Docker stopped working."

Would you reboot:

- Docker
- Debian
- Proxmox
- The Mini PC

Explain your reasoning.  
   I would restart the docker service instance, that being the VM or container its running in in order to get it back up and running.

---

## Part 4 - Hands-on

Answer these questions using your Proxmox installation.

1. How many virtual disks does your VM have?  
   1 32GB
2. How much RAM is allocated?  
   2GB

3. How many CPU cores?  
   2 CPU Core

4. What virtual network adapter is attached?  
   VirtIO

5. Where are ISO images stored?  
   local

---

## Reflection

What responsibilities belong to Proxmox that should NOT belong to Docker?  
   Proxmox manages the physical host and provides dedicated guest kernels, whereas Docker runs application processes sharing a single host kernel.
