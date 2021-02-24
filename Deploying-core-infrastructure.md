# Deploying the core infrastructure

The first orchestrate command you issue builds the core infrastructure to support the virtual studio environment. By default, this step creates a multi-regional deployment including the Active Directory Server, Cloud Connectors, Global Load Balancer, and a number of other products and services to support Cloud Orchestrate and Teradici CAM.

## Defining a core set of users

You need to define a list of users that will be added to the Active Directory server on creation. This does not need to be an exhaustive list of all users, you only need a single user to act as an Administrator.  

You supply this list of users to the orchestrate command in CSV format. The format is:

    firstname, lastname, username, password, isadmin

The [template file](https://github.com/teradici/cloud_deployment_scripts/blob/master/deployments/gcp/multi-region/domain_users_list.csv.sample) provides an example with two users, with one (`demouser`) designated Administrator with the `isadmin` flag:

    firstname,lastname,username,password,isadmin
    Demo,User,demouser,securepassword,true
    Demo,User2,demouser2,securepassword

On your **orchestrate-cmd** instance, create a file containing your user CSV information. Note the full path to this file, and define an environment variable:

    export USERS=/full/path/to/domain_users_list.csv

## Defining your deployment

Define a few more environment variables prior to deploying:

    export PCOIP_REGISTRATION_CODE=[PCOIP_REGISTRATION_CODE]
    export ZONE=[ZONE]
    export DOMAIN=[DOMAIN]

Where:

+   `[PCOIP_REGISTRATION_CODE]` is the CAS registration code you received from Teradici.
+   `[ZONE]` is the zone where you want to deploy the Active Directory server.
+   `[DOMAIN]` is the name of your chosen domain. This can be anything, but it should be at least two parts, separated by a period. For example, `cloud.demo`. Do **_NOT_** use a domain ending in `.local` as it won't function properly.

## Testing your deploy command

On your **orchestrate-cmd** instance, run the command with the `--help-system` argument, which shows the value of all configurations without actually executing the command.

    orchestrate systems deploy teradici \
        --project=$PROJECT \
        --zone=$ZONE \
        --teradici=\
    domain=$DOMAIN,\
    registration-code=$PCOIP_REGISTRATION_CODE,\
    users-file=$USERS \
        --help-system

The information returned from the command shows all the parameters that will be used to create the multi-regional deployment.

## Overriding the default deployment parameters

There are a small number of parameters you can add to the `orchestrate systems deploy` command to override the default values. The parameters you may want to change are:  

`deployment-name`  

This defines the name of the CAM deployment you created at cam.teradici.com. The default value for this parameter is simply the name of your project. If you created a deployment that does not match your project name, you can override it here by adding this to your command:

    deployment-name=[NAME],\

`connectors`  

This parameter defines the regions where CAM Cloud Connectors will be deployed, how many of them in each region, and their IP range (in CIDR format). By default, one Connector will be deployed in `us-west2-b` and one in `us-east4-b`.  

To override this default value, use the pattern:

    [ZONE]:[NO-OF-CONNECTORS]:[CIDR]

You can define multiple regions by adding a pipe ( | ) between each region:

    [ZONE1]:[NO-OF-CONNECTORS]:[CIDR]|[ZONE2]:[NO-OF-CONNECTORS]:[CIDR]

For example, to override the defaults and create 2 Connectors in both `us-west2-b` and `europe-west2-a`, add this to your command:

    connectors="us-west2-b:2:10.0.232.0/24|europe-west2-a:2:10.0.224.0/24",\

Make sure to add double-quotes around the string as the | characters will cause an error.

## Deploying the Teradici system

As a final check, you may want to replace `--help-system` with `--dry-run` argument to your command to see what will be executed without deploying anything.  

When you are sure your parameters are correct, run the command without the `--help-system` or `--dry-run` arguments. 

## Monitoring deployment creation

It can take upwards of 20 minutes for all components to become fully deployed and functional. You may want to watch the serial port output of the Domain Controller (by default called `vm-dc`) to track progress:

    gcloud compute instances tail-serial-port-output vm-dc --zone=$ZONE

The Active Directory service needs to finish its own configuration before the Cloud Connectors can complete their deployment.  

Once the deployment is complete, you can check your CAM Connectors status in the [CAM dashboard](https://cam.teradici.com/app/connectors). It may take a few minutes for the Connector Status Breakdown to show as all green:

![The CAM dashboard](images/cam-dashboard.png)

Congratulations! Your virtual studio core infrastructure is now in place.

---

### Next step: [The Cloud Orchestrate worfklow][orch]

[home]: https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/wiki/
[env]: https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/wiki/Deploying-the-environment
[core]: https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/wiki/Deploying-core-infrastructure
[orch]: https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/wiki/The-Cloud-Orchestrate-workflow
[next]: https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/wiki/Next-steps
