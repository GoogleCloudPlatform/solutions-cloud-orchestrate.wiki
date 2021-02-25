# The Cloud Orchestrate workflow

With core infrastructure in place, we can now create the components necessary to deploy workstations with Cloud Orchestrate. The components are hierarchical and have creation dependencies:  

<img src="images/workflow-diagram.png" width=500>

## Defining a default workstation

When a user logs into their workstation, they need role-specific software, libraries, and other utilities pre-installed and configured for immediate use. This software may, in turn, need connections to license services or access to shared file systems.  

To do this you create a prototypical or _sandbox_ instance. On this instance you install drivers, software, libraries and other applications necessary for end users to do their job. Then you create a [custom image](https://cloud.google.com/compute/docs/images/create-delete-deprecate-private-images) from the boot disk of this sandbox instance. Cloud Orchestrate can use this custom image to create workstations.  

You can create as many custom images as you like, installing different software on each for different user roles. Different roles require different software, as well as common software that's installed on all images:

| Common Software     |
| --------------------|
| NVIDIA GRID driver  |
| Teradici Cloud Access Software (CAS) |
| Google Chrome |
| Media Asset Management software (Shotgun, Vizrt, NIM, etc) |

| Editor/Broadcaster   | Game Designer      | VFX Artist       |
| ---------------------|--------------------|------------------|
| Adobe Creative Suite | Unreal Editor      | Autodesk Maya    |
| Maxon Cinema4D       | Unity Editor       | Houdini          |
| OBS                  | Autodesk 3DSMax    | ChaosGroup V-Ray |
| vMix                 | Perforce Helix     | OTOY Octane      |
|                      | Blender            | Foundry Nuke     |

## Creating a sandbox instance

1.  SSH onto your **orchestrate-cmd** instance.
1.  Create a new VM to serve as your sandbox instance:  
  
    ```
    gcloud compute instances create win19-sandbox \  
    --zone=$ZONE \  
    --machine-type=n1-standard-8 \  
    --maintenance-policy=TERMINATE \  
    --accelerator=type=nvidia-tesla-p4-vws,count=1 \  
    --image-family=windows-2019 \  
    --image-project=windows-cloud \  
    --boot-disk-size=500GB \  
    --no-boot-disk-auto-delete \  
    --boot-disk-type=pd-ssd
    ```
  
    Where `$ZONE` is a zone that has your chosen GPU type available. 

    > **Tip:** Run `gcloud compute accelerator-types list` to determine which zone to use.  

1.  Once instance creation is complete, create a temporary Windows password for your local user:  
  
    ```
    gcloud compute reset-windows-password win19-sandbox --zone=$ZONE
    ```

1.  RDP into the sandbox instance using the username and password provided in the output of the previous command.
1.  Open a PowerShell with Administrator privileges.
1.  Set the Administrator password:
  
    ```
    net user Administrator *  
    ```

1.  Enable the Administrator account:  
  
    ```
    net user "Administrator" /active:yes  
    ```

1.  Log out, and RDP back into the sandbox instance as `Administrator`, using the password defined in the previous step.

    Note: For security purposes, this default image should not contain any local users. A local user was created when you requested a temporary password in the previous step. Delete this local user. 

1.  In PowerShell, run the command:  
  
    ```
    Remove-LocalUser -Name "[USERNAME]"  
    ```

1.  Delete the local user's directory:  
  
    ```
    rmdir C:\Users\[USERNAME]
    ```

### Configuring IE Enhanced Security

The default Windows Server image has default security settings that prevent you from downloading files from the internet. To install Google Chrome and download the NVIDIA driver, you need to disable these security features.

1.  Open Server Manager.
1.  On the left-hand side of Server Manager, click **Local Server**.
1.  Next to **IE Enhanced Security Configuration**, click **On**.
1.  In the dialog, turn off **Enhanced Security** for both Administrators and Users:  
  
    <img src="images/ie.1.png" width=250>

1.  Close both the **IE Enhanced Security Configuration** and **Server Manager** windows.
1.  Launch Internet Explorer. If prompted, turn off **Use recommended security, privacy, and compatibility settings**:  
  
    <img src="images/ie.2.png" width=400>

You can now use Internet Explorer to install Google Chrome.

### Installing an NVIDIA GRID driver

Install an NVIDIA graphics driver on your sandbox instance. A graphics driver allows the Windows desktop and applications to use the GPU attached to the instance.  

Follow the documentation for [installing GRID® drivers for virtual workstations](https://cloud.google.com/solutions/creating-a-virtual-gpu-accelerated-windows-workstation?hl=en#installing_the_nvidia_driver).

> **Tip:** You can get a full list of GRID drivers available for download from [this page](https://cloud.google.com/compute/docs/gpus/grid-drivers-table).

### Installing other software

When installing any software, pay particular attention to the licensing model of each software application. You may need to deploy a license server VM in your project, or have software reach out to a cloud-based license server.   

Other software such as Adobe Creative Suite will require you to log in with existing credentials in order to download and install software. In this case, log your own user out of the Adobe Desktop App prior to preparing the disk for replication. This will ensure your login credentials are not passed on to the custom image.  

> **Note:** Installing and licensing third party software is beyond the scope of this document.

### Preparing the disk

Prep the disk for image creation. On your sandbox instance, in PowerShell run:  
  
    GCESysPrep

When complete, you will be logged off and the VM will be stopped. The disk is ready for image creation. [Learn more about GCESysprep](https://cloud.google.com/compute/docs/instances/windows/creating-windows-os-image#create_server_image).  

> **Note:** There are programmatic ways to build a disk image such as [Packer](https://www.packer.io/). You may want to explore more efficient ways to build custom disk images in order to keep them current.

## Creating an image

Create a custom image from the boot disk of your sandbox instance. Define the image _family_ on creation to allow Cloud Orchestrate to always use the latest image. Use the same image family when you perform updates to the default image.

1.  On your **orchestrate-cmd** instance, define a unique name for the image:  
  
    ```
    IMAGE_NAME=win2019-$(date +%Y%M%dt%H%M)  
    ```

1.  Create the image:  
  
    ```
    gcloud compute images create $IMAGE_NAME \  
    --description="First publish." \  
    --family=orchestrate-win19 \  
    --source-disk=win19-sandbox \  
    --source-disk-zone=$ZONE \  
    --labels=orchestrate_os=windows \  
    --storage-location=us  
    ```

Where `[ZONE]` is the zone where your sandbox instance was created.

Disk creation may take a few minutes, depending on the size of the boot disk.

## Creating an instance template

Cloud Orchestrate does not create workstations directly from the custom disk image. It instead uses machine templates created with the `orchestrate templates` command. This template contains information that Cloud Orchestrate uses to configure the workstation.

    orchestrate templates create [TEMPLATE] \
      --image-family=[IMAGE-FAMILY] \
      --sizes=\
    name=[NAME],cpus=[CPUS],memory=[MEMORY],disk_size=[DISK-SIZE],\
    gpu_type=[GPU-TYPE],gpu_count=[GPU-COUNT] \
      --metadata=windows-startup-script-url=\
    gs://[SCRIPTS-BUCKET]/win-gfx-provisioning.ps1 \
      --zone=[ZONE] \
      --network=workstations \
      --subnet=subnet-ws

### Image Family

Each template is based on a disk image, which you provide with the `--image-family` argument.

### Sizes

Cloud Orchestrate templates can contain multiple configurations which can be defined with the `--sizes` flag. At a minimum, you must specify a size called **regular**, as this represents the default configuration should a size not be specified on workstation creation.  

Other than **regular**, you can name sizes anything you like. The variables used to define a workstation size are:

-   **name:** the name of the size configuration
-   **cpus:** the number of vCPUs
-   **memory:** the amount of memory allocated for the VM, in GB
-   **disk_size:** the size of the boot disk, in GB. This size must be at least as large as the disk image.
-   **gpu_type:** the type of GPU to be used for the workstation. You must use a visualization-capable GPU, for example the `nvidia-tesla-p4-vws`.
-   **gpu_count:** the number of GPUs to attach to the workstation. This will typically be 1, as desktop acceleration is only available on a single GPU. In certain cases you may want to add additional GPUs, such as for 3D GPU rendering to be performed on the workstation.

### Metadata

Workstations configure themselves on creation using a startup script. You specify the startup script in the template by adding the `windows-startup-script-url` key/value to the template with the `--metadata` argument:

    --metadata=windows-startup-script-url=gs://[PCOIP-SCRIPTS]/win-gfx-provisioning.ps1

Where `[PCOIP-SCRIPTS]` is the bucket created in your project that contains the workstation provisioning scripts. To learn the name of this bucket, run this command on your **orchestrate-cmd** instance:

    gsutil ls

The bucket containing the workstation provisioning scripts is named `gs://pcoip-scripts-[RANDOM]` where `[RANDOM]` is a six-character hash composed of letters and numbers.

### Running the command

A finished command to create a templated called `vfx` may look like:

    orchestrate templates create vfx \
      --image-family=orchestrate-win19 \
      --sizes=\
    name=regular,cpus=16,memory=64,disk_size=500,\
    gpu_type=nvidia-tesla-p4-vws,gpu_count=1:\
    name=small,cpus=4,memory=16,disk_size=500,\
    gpu_type=nvidia-tesla-p4-vws,gpu_count=1:\
    name=large,cpus=24,memory=128,disk_size=500,\
    gpu_type=nvidia-tesla-p4-vws,gpu_count=2 \
      --metadata=windows-startup-script-url=\
    gs://pcoip-scripts-abc123/win-gfx-provisioning.ps1 \
      --zone=us-west2-b \
      --network=workstations \
      --subnet=subnet-ws

Where `[ZONE]` is a zone where your chosen GPUs type exists. The zone is important to get right as Cloud Orchestrate performs a resource check prior to executing the command. This unfortunately means that Cloud Orchestrate templates are regional; you will need to create one template per GPU type if they don't exist in the same zone.  

> **Note:** pay particular attention to how the line breaks are indicated in the above example. The value of `--sizes` must be all one value, with each size separated by a colon (:).

## Creating a workstation

Create a workstation by specifying a template. Ensure your chosen zone supports the GPU used in the template. On your orchestrate-cmd instance:

    orchestrate instances create [TEMPLATE] \
    --name=[NAME] \
    --size=[SIZE] \
    --zone=[ZONE]

Where:

+   `[TEMPLATE]` is the name of your Cloud Orchestrate template.
+   `[NAME]` is a custom name for your workstation. The workstation name must be 15 characters or less, due to [limitations](https://docs.microsoft.com/en-us/troubleshoot/windows-server/identity/naming-conventions-for-computer-domain-site-ou#computer-names) in Active Directory. This flag is optional. If not specified, the instance will be named based on a default pattern: [`TYPE]-[ZONE]-[GPU_COUNT]x[GPU_NAME]-[USER]`. This pattern can be overridden when defining the instance template. See `orchestrate templates create --help` for more information.
+   `[SIZE]` is one of the configurations defined in the template. This flag is optional. If not specified, the size regular will be created.
+   `[ZONE]` is the zone where you want to deploy your workstation.

For example:

    orchestrate instances create vfx \
      --name=workstation01 \
      --zone=us-west2-b

The above command will create a workstation called **workstation01**, based on the **vfx** template using the **regular** configuration in **us-west2-b** (Los Angeles).  

The command is asynchronous and the command will complete in a few seconds. The workstation itself will take a few minutes to provision. You can view the progress with the command:

    gcloud compute instances tail-serial-port-output [NAME] --zone=us-west2-b

## Assigning a workstation to a user

You can assign a workstation to any user in the Active Directory server. You can assign a workstation to multiple users, or a single user to multiple workstations.  

To assign a workstation to a user, run the following from the orchestrate-cmd instance:

    orchestrate broker machines assign [MACHINE-NAME] "[USER-NAME]" --zone=[ZONE]

Where:

+   `[MACHINE-NAME]` is the name of the workstation instance in ALL CAPS. The name must be in all caps due to a Windows [limitation](https://docs.microsoft.com/en-us/windows/win32/sysinfo/computer-names#computer-names:~:text=NetBIOS%20names%2C%20by%20convention%2C%20are%20represented,uppercase%20is%20OEM%20character%20set%20dependent.).
+   `[USER-NAME]` is the _**full name**_ of the user (first and last name) in quotes (in order to escape the space).
+   `[ZONE]` is the zone where the workstation is located.

For example:

    orchestrate broker machines assign WORKSTATION01 "John Smith" --zone=us-west2-b

You can assign a workstation to any user, including the Administrator user you specified when you did the initial deployment. To add more users to your environment, see [Provisioning users](#Provisioning-users).

## Logging in to a workstation

### Downloading the PCoIP Client software

On your local computer, go to the [PCoIP Clients section](https://docs.teradici.com/find/product/software-and-mobile-clients) on the Teradici support page, and then download, install, and launch the PCoIP Client application for your operating system.  

Once launched, the application should look like this:

<img src="images/pcoip-client-login.png" width=350>

### Logging in

Users can log into the virtual studio environment in a few different ways. Unless you're troubleshooting, the most secure way to log in is through the Global Load Balancer (GLB).   
To can determine the IP address of your environment's GLB:

1.  In the [Console](https://console.cloud.google.com/), select **Network Services > Load Balancing**. 
1.  Select the item **urlmap-cac**. 
1.  Make a note of the IP address in the **Frontend** section.
1.  In the **Host Address or Code** field of the PCoIP Client, enter the IP address of the GLB.

> **Tip:** Consider forwarding a subdomain that you own to the IP address of your GLB. It's easier for users to remember `studio.mydomain.com` than an IP address.  

> **Note:** When connecting to the deployment, you will get a certificate warning. This is expected, as Teradici Cloud Access Software uses a self-signed certificate that's issued by Teradici. This triggers the following warning when you connect:

> <img src="images/pcoip-insecure-prompt.png" width=350>

> Click **Connect Insecurely** to continue. The connection is still secure as all traffic is encrypted with AES256 encoding and you're using MFA to authenticate.  

You will be prompted for your credentials:

<img src="images/pcoip-client-auth.png" width=350>

Enter your Active Directory username and password. Once Authenticated, you should be connected to your workstation.  

If you have multiple workstations assigned to your user, you may be shown a list of _desktops_ (which is Teradici parlance for workstations):

<img src="images/pcoip-client-desktops.png" width=350>

If you have multiple desktops available, select a desktop and click **CONNECT**.  

> **Note:** If you see an orange dot after authenticating, your workstation is in the process of being booted. By default, machines are auto-stopped if idle for 4 hours. When a user logs into a stopped workstation, it will be started, and the user will be connected once the machine becomes available (~1-2 minutes).  

Once authenticated, you are connected to your workstation:

<img src="images/windows-desktop.png" width=350>

## Provisioning users

Users must be added to Active Directory in order to log in to their assigned workstation. If you have more than just a few users to add, you can upload a CSV file containing information for all users at once.  

> **Note:** Only users with Admin privileges in Active Directory can perform these tasks. Admin users must be a member of the groups **Domain Admins** and **Domain Users.**

### Adding users manually

1.  Using RDP, log into the Domain Controller instance (typically named **vm-dc**) using its external IP address. This is the Active Directory server.
1.  Open **Server Manager**.
1.  Open **Tools,** then **Active Directory Users and Computers**.
1.  Right-click the **Users** folder and select **New > User.**
1.  You _must_ fill in at least **First name, Last name,** and **User logon name** fields. The user logon name must be 20 characters or less due to [Windows limitations](https://docs.microsoft.com/en-us/windows/win32/adschema/a-samaccountname). If longer than 20 characters, the name will be truncated.
1.  Click **Next.**
1.  Enter a default password for this user.
1.  Select **User must change password at next logon.** This will force the user to choose a stronger password the first time they log in.
1.  Click **Finish.** The user is created.

### Adding users with a spreadsheet

You can add users in bulk with a CSV file populated with user information. There are many [resources available](https://activedirectorypro.com/create-bulk-users-active-directory/) online that provide this information. An example of this workflow might look like:

1.  On your local workstation, create a CSV populated with user data. Do this with a spreadsheet application such as [Google Sheets](https://sheets.google.com).
1.  Copy the contents of the CSV to your clipboard.
1.  RDP on to your Active Directory server.
1.  Save the contents of the clipboard to a file on your computer, naming the file with the extension `.csv`.
1.  Download and save the PowerShell script ([example here](https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/blob/bootstrap/scripts/add_users.ps1)) to perform bulk user creation on your Active Directory server. 

### Running the bulk user creation script

1.  On your Active Directory server, open **Windows PowerShell ISE**.
1.  Find and open the PowerShell script downloaded earlier.
1.  On [line 19](https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/blob/bootstrap/scripts/add_users.ps1#L19) of the script, change the value of **$Domain** to the name you chose in [Defining your deployment](#heading=h.5hzuw7dijg9r).
1.  On [line 22](https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/blob/bootstrap/scripts/add_users.ps1#L22) of the script, change the path to point at the CSV file you created earlier.
1.  Save the file and select **File > Run.**
1.  Open **Active Directory Users and Computers **to confirm the new users were added.

---

### Next step: [Next steps][next]

[home]: https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/wiki/
[env]: https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/wiki/Deploying-the-environment
[core]: https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/wiki/Deploying-core-infrastructure
[orch]: https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/wiki/The-Cloud-Orchestrate-workflow
[next]: https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/wiki/Next-steps
