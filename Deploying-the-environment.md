# Deploying the environment

## Setting up project variables

In a shell with Cloud SDK access (either Cloud Shell or a local terminal) set some project variables:

    gcloud config set project [PROJECT-ID]
    export PROJECT=[PROJECT-ID]
    export ZONE=[ZONE]

Where `[PROJECT-ID]` is the Project ID of your Google Cloud project, and `[ZONE]` is a region and zone with the lowest latency to your location.  

> **Tip:** Go to [gcping.com](http://gcping.com) to determine the Google Cloud region closest to you. You can see all Google Cloud regions on our [Global Locations](https://cloud.google.com/about/locations/) page.

## Creating a default network

For this part of the tutorial, you will use the **default** VPC in your project. Most new projects are created with a **default** network already in place that contains subnetworks for each region.  
If your project _**does not**_ have a default VPC network, create one:

1.  Create an empty VPC network called **default**:

    ```
    gcloud compute networks create default \
    --subnet-mode=custom \
    --bgp-routing-mode=regional
    ```

1.  Create a subnet also called **default**:

    ```
    gcloud compute networks subnets create default \
    --range=10.128.0.0/20 \
    --network=default \
    --region=[REGION]
    ```

Where `[REGION]` is your chosen region (do not include the zone). 

1.  Create a firewall rule so you can SSH into instances on this network:

    ```
    gcloud compute firewall-rules create orchestrate-cmd-allow-ssh \
    --network default \
    --allow tcp:22,icmp
    ```

## Creating an Orchestrate Command instance

Create a Linux VM to use as a stateful interface to the Orchestrate environment. This small VM will run a startup script on creation to install libraries, update the operating system, and install the repository.

1.  Create an instance called **orchestrate-cmd**:

    ```
    gcloud compute instances create orchestrate-cmd \
      --project=$PROJECT \
      --zone=$ZONE \
      --deletion-protection \
      --machine-type=e2-medium \
      --scopes=https://www.googleapis.com/auth/pubsub,\
    https://www.googleapis.com/auth/source.read_write,\
    https://www.googleapis.com/auth/compute,\
    https://www.googleapis.com/auth/servicecontrol,\
    https://www.googleapis.com/auth/service.management,\
    https://www.googleapis.com/auth/logging.write,\
    https://www.googleapis.com/auth/monitoring.write,\
    https://www.googleapis.com/auth/trace.append,\
    https://www.googleapis.com/auth/devstorage.read_write,\
    https://www.googleapis.com/auth/taskqueue,\
    https://www.googleapis.com/auth/cloud-platform,\
    https://www.googleapis.com/auth/userinfo.email \
      --image-family=debian-10 \
      --image-project=debian-cloud \
      --boot-disk-size=50GB \
      --boot-disk-type=pd-standard \
      --metadata bootstrapped=FALSE,startup-script-url=gs://cloud-media-solutions/bootstrap.sh
    ```

1.  Monitor the instance to ensure the startup script completes:  
  
    ```
    gcloud compute instances tail-serial-port-output orchestrate-cmd \
    --zone=$ZONE
    ```
  
    The startup script may take a few minutes to complete. When the startup script has finished running, you will see something like:  
  
    `*** END /tmp/metadata-scripts196896736/startup-script-url Tue Nov 24 17:38:49 UTC 2020 ***`

## Setting up your instance

Complete the deployment by running a number of commands:

1.  SSH onto the instance:  
  
    ```
    gcloud compute ssh orchestrate-cmd --zone=$ZONE
    ```

1.  Authenticate as the project administrator with Project Owner access:  
  
    ```
    gcloud auth login [USER]
    ```

1.  Install Python libraries:  
  
    ```
    pip3 install --upgrade pip  
    pip3 install google google-cloud google-cloud-pubsub \  
    google-cloud-error-reporting google-api-python-client \  
    grpcio grpcio-tools requests oauth2client setuptools_scm  
    ```

1.  Your environment should already have a number of custom environment variables present (set by the file `/etc/profile.d/orchestrate.sh`). Set up the orchestrate environment by running each of these commands one at a time:  
  
    ```
    $ORCHESTRATE_HOME/scripts/set_project.py $PROJECT  
    $ORCHESTRATE_HOME/project/enable_apis.sh  
    $ORCHESTRATE_HOME/project/create_buckets.sh  
    $ORCHESTRATE_HOME/scripts/deploy.sh
    $ORCHESTRATE_HOME/project/create_roles.sh  
    $ORCHESTRATE_HOME/project/create_service_accounts.sh  
    $ORCHESTRATE_HOME/project/create_topics.sh  
    ```

1.  Create the GKE cluster:  
  
    ```
    $ORCHESTRATE_HOME/api/bin/create_cluster.sh  
    ```
  
    > **Note:** The cluster can take 5-10 minutes to deploy. Ensure both the Cluster and Workload are fully deployed before proceeding to the next step (the Workload will take time to complete even after the command is finished running).  
  
    A completed [Cluster](https://console.cloud.google.com/kubernetes/list) deployment will look like this:  

    ![Clusters listed on Console](images/clusters.png)

    A completed [Workload](https://console.cloud.google.com/kubernetes/workload) deployment will look like this:  

    ![Workloads listed on Console](images/workloads.png)

1.  Deploy Cloud Functions to manage instance creation (this can take a few minutes to complete):  
  
    ```
    $ORCHESTRATE_HOME/services/deploy.sh \  
    $ORCHESTRATE_HOME/services/image_provisioning_start  
    $ORCHESTRATE_HOME/services/deploy.sh \  
    $ORCHESTRATE_HOME/services/image_provisioning_end
    ```

## Creating an API key

Create and download an API key for the Orchestrate API. 

1.  In the Console, navigate to the [Credentials](https://console.cloud.google.com/apis/credentials) panel.
1.  Select **CREATE CREDENTIALS**.
1.  Select **API key**.
1.  An API key is generated. Copy this key to your clipboard for use in the next step.
1.  Click **RESTRICT KEY**.
1.  Give your key a name, such as **Orchestrate API**.
1.  Click the **Restrict key** radio button, then select **Orchestrate API** from the pulldown list of APIs.
1.  Click **SAVE**.

## Creating the Orchestrate config file

Define two variables to use in the Orchestrate configuration file:

1.  SSH onto your instance (if not already):  
  
    ```
    gcloud compute ssh orchestrate-cmd  
    ```

1.  Define variables to capture configuration information:

    ```
    export API_KEY=[API-KEY]
    export LB_IP=$($ORCHESTRATE_HOME/api/bin/get_api_url.sh)
    ```

    Where `[API-KEY]` is the key generated in the previous step.

    Create and edit a file in your home directory to act as the configuration file for Orchestrate:

    ```
    mkdir -p $HOME/.config/orchestrate
    cat << EOF > $HOME/.config/orchestrate/config_default
    [api]
    project = $PROJECT
    host = $LB_IP
    key = $API_KEY
    EOF
    ```

    Copy this config directory so other users who log in will have access:

    ```
    sudo mkdir -p /etc/skel/.config/orchestrate
    sudo cp -r $HOME/.config/orchestrate /etc/skel/.config/orchestrate
    ```

## Activating Python commands

Run the following to set up Orchestrate to work with the installed version of Python:

    cd $ORCHESTRATE_HOME/cli
    ./bin/compile_protos.sh
    python setup.py develop

## Registering your project

Your project is now ready to be registered with the Orchestrate API. Run the following and accept all the prompts:

    orchestrate projects register

Verify the project has been registered by simply typing orchestrate in your shell:

    $ orchestrate 
    ERROR: (orchestrate.main) Invalid choice: 
    Maybe you meant:
      broker
      images
      instances
      projects
      systems
      templates

## Downloading a Service Account key

In the [Service Accounts](https://console.cloud.google.com/iam-admin/serviceaccounts) section of the Google Cloud Console, create and download a **JSON** key for the `orchestrate@[PROJECT-ID].iam.gserviceaccount.com` Service Account:

![image](images/service-account-key.png)

The key will be downloaded to your local workstation.

> **Note:** Refresh the page if you don't see the service account.

## Creating a CAM deployment

1.  Log into [cam.teradici.com](cam.teradici.com).
1.  In the CAM dashboard, create a new deployment:  

    <img src="images/create-deployment.1.png" width=200>
  
    **Important:** Name your deployment the **_exact same name**_ as your project name in Google Cloud. You will also need your CAS registration code from Teradici.  
  
    ![Create deployment in CAM part 2](images/create-deployment.2.png)

## Uploading your Service Account credentials to CAM

Create a Teradici CAM Service Account to allow Cloud Orchestrate access to the CAM API:

1.  In the CAM dashboard, with your new deployment active, select **CLOUD SERVICE ACCOUNTS** and click on **GCP**.
1.  Click Select File and upload the key generated in the previous step.
1.  Click **SUBMIT** to validate the key. If key validation was not successful, follow the prompts provided to update the Service Account credentials of your Google Cloud project.

## Creating a CAM Service Account

Create a CAM Service Account and download credentials to use in your Cloud Orchestrate environment.

1.  In the CAM dashboard, click **DEPLOYMENT SERVICE ACCOUNTS**.
1.  Click the + button to generate a Service Account.
1.  Once created, click **DOWNLOAD JSON FILE** to save the credentials to your local workstation.

## Creating the Teradici config file

Save the credentials you just generated to a configuration file.

1.  On your **orchestrate-cmd** instance, create a directory to hold the configuration file:  
  
    ```
    mkdir -p $HOME/.config/teradici  
    ```

1.  Use your editor of choice to create the configuration file:  
  
    ```
    touch $HOME/.config/teradici/$PROJECT-deploymentcam.json
    ```

1.  Using the editor if your choice, **paste** the contents of the `CAM Service Account JSON` file into this file. Ensure the contents are identical to the JSON file, with no extra line breaks or spaces.

---

### Next step: [Deploying the core infrastructure][core]

[home]: https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/wiki/
[env]: https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/wiki/Deploying-the-environment
[core]: https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/wiki/Deploying-core-infrastructure
[orch]: https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/wiki/The-Cloud-Orchestrate-workflow
[next]: https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/wiki/Next-steps
