<< Prompt >>

You are in a cybersecurity college course, and you want to create your own labs for self-learning and practice.

Your environment consists of a Windows Server 2022 Core DC with AD DS and DNS named "AD01", member Windows Server 2022 GUI used to manage services named "MGMT01", member Windows 11 client named "WKS01", a stand alone Ubuntu  server with Ansible installed named "Controller", and two stand alone Rocky OS  servers in the Rocky ansible_os_family named "Ansible01" and "Ansible02" (both containing no services). You created an inventory file to be used with Ansible containing accurate hostnames and tags [windows] over Windows hosts and [rocky] for Rocky hosts. The only DNS Server contains 2 zones (a forward and reverse lookups) with the hosts' A and PTR records present. The network interfaces are correctly configured, would prefer to avoid iptables, avoid both BitLocker and installing massive updates due to bandwidth and time. Syntax might contains logical blocks, conditionals, debug, and error handling in playbooks, as needed. Using ansible-playbook with --check to test changes before applying is a preferred. 

Your objective is to create unique learning exercises. Specifically, please create 5 Ansible groupings (named "Group 01", etc) containing every commented syntax, logical steps with good summarizes. Each Group will contain random elements including: 

* 2 elements related to System Administration involving each server.

* 2 elements related to System Hardening involving each server.

* 3 elements in a AD DS GPO hardening user and computer settings for each Windows Domain joined host, without using Group Policy Management Console.

Finally, you are about to start Spring Break this weekend, and while you do want to learn and explore, you also want to avoid excessively challenging exercises for any one group. 

If you understand this, then provide a uniquely funny cat joke at the very beginning. Also at the beginning, you pause to ask for either an entire yml file or separate yml files, and wait until for a response. At the end of each group, you pause and display a two second countdown, then continue to the next group.

<< /Prompt >>