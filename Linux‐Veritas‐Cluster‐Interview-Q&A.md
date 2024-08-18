Linux with HA Veritas Cluster Management Interview Questions and Answers:

1) Could you tell me about yourself?

   **Ans:** Prepare well based on job description which have core experience on Linux with Veritas Cluster and Storage Management.

2) What is the LINUX version you have used?

   **Ans:** In 2024, Currently in Enterprise version using RHEL8.10 and in past started working on RHEL4

3) On your day to day job, what is your scope of work and how do you perform them? 

   **Ans:** Well as Sr. Engineer my day to day job focused both BAU and Project tasks such as Monitoring health check, User's requests, 
        Patch/Vulnerability management, Troubleshooting and fixes.

4) How do you perform the OS patching?

   **Ans:** As standard process of OS patching will confirm downtime/mainteance window and follow by below steps:
      a) Initially review Qualys/Nessus report and for mannal patch update downlod necessary packages from Redhat Public Repository through 
         "https://access.redhat.com"
        Another method through Offline Repo patch --> Sync packages to Repo server and make sure all client server connected to base repo 
        server.
        Reference: https://github.com/skramki/linux-patching-playbook/blob/master/RHEL8-create-offline-repo

    b) Ensure prior backup are in place. VM will goes with Snapshot and Physcial Server Veritas Netbackup disk level will be in place with 
       incremental module.
    c) During maintenance window trigger command "yum update -y or dnf update -y", then reboot the servers and make sure back to operational.

    If work on ansible playbook earlier, explain the steps with below reference
    Reference for Ansible patch playbook: https://github.com/skramki/linux-patching-playbook/blob/master/main.yml

5) Have you done OS upgrade for RedHat? How do you perform it? Have you done it through command line interface? Done CLI? 

   **Ans:** Yes I've done OS upgrade and in recently RHEL 7 to 8 in-place Leapp upgrade has performed through CLI.
        As part of in-place upgrade plan initial steps, perform pre-upgrade tasks, then initial upgrade procedure and post-upgrade steps for 
        cleanup action.

   **Reference:** https://github.com/skramki/linux-patching-playbook/blob/master/RHEL7to8-upgrade-Example

6) What is the worst scenario you have encounter and how do you solve it for Network and OS part

   **Ans:** Well during my experience worst scenario is Kernel panic error and End user complaints application inaccessible.
    
   **a) Kernel panic issue:**
      If the initramfs file gets corrupted, resolution involve booting into "Rescue mode" starting RHEL7 and until RHEL6 required to mount 
      Boot image.
      Once booted in Rescue mode --> # cd /boot #dracut -f <initrd-image> <kernal-version>
      There might be a situation that occurs when you boot your system with a rescue image with creating a new initramfs file where you 
      couldn't make a new file because it was already present.
      Run the mkinitrd command with the --force option  #mkinitrd --force <initrd-Image> <Kernel-Version>
      
      Your initramfs file is regenerated and you can now start your OS without any errors.

      Reference --> https://www.redhat.com/sysadmin/linux-kernel-panic

    **b) End user complaints application inaccessible:**
      There could be multiple reason cause of application layer outage like
      1. Recent application Code change
      2. System Performance issue like services, CPU, Memory, Disk and Network traffic using top, htop, vmstat, iostat, sar commands.
      3. Application network latency, check each hop using ping, traceroute and nslookup command between DB --> App --> Web layer.
      4. More analysis tcpdump for network  analysis and sosreport for OS analysis will be triggered.
      

7) For Day to day activity, are you focusing on BAU or project tasks? 

   **Ans:** Well my day to day job focused both BAU and Project tasks such as Monitoring health check, User's requests, Patch/Vulnerability 
        management, Troubleshooting and fixes and Project tasks to deliver server build, hardening, binary config based on business 
        requirements and handover to BAU ( operations ) team. 

* If there is user issue activity, how do you solve this? How do you check if the account is expire or not?
* How do you set up the key based authentication
* Have you created any service account?
* How do you create the user without login?
* Have you created any file system for cluster purpose? 
* Which File system are you using? Latest file system RHEL 7&8
* How do you check the network connectivity? In detail? If it is not connected, what do you do? 
* Have you done any hardening?
* For file system level, what hardening do you do? 
* Have you set up any cluster before?
* Do you have managed any Cloud servers?
* How do you rate yourself on technical skills out of 10? Leadership? Soft skills? 
* 8 cpu system checking uptime, in what situation when the load average is high? 
* What is the top 5 command you use to check for 
* In the troubleshooting is there any incident tht happened in Vertias before? 

Serves on premise, moving some app on cloud. Do BAU and project.
Handle SG and Malaysia servers, and OCBC entities. 
Most servers in VMware infrastructure, handle A-Z on Linux related matters
Cluster in bank:  pacemaker, SWIFT, Veritas