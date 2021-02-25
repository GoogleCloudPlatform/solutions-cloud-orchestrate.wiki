# Next steps

## Limitations

+ This tutorial only covers the basic, initial deployment of the Cloud Orchestrate infrastructure. 
+ If you need to add CACs or workstations in more regions, refer to the [Teradici CAM documentation](https://github.com/luisartolag/cloud_deployment_scripts/blob/master/docs/README-gcp.md)
+ Deploying additional storage, databases, or more complicated infrastructure such as a render farm require knowledge beyond the scope of this project. There are numerous examples in the `/cli/src/orchestrate/systems` tree that you may find useful as starting points.

## Automating the process

Most of the tasks in this guide (provisioning users, instance creation and assignment) can be automated, whether with simple Bash scripts run from your **orchestrate-cmd** instance or through cloud-native functions such as [Cloud Functions](https://cloud.google.com/functions), [Pub/Sub](https://cloud.google.com/pubsub), [Workflows](https://cloud.google.com/workflows), or a combination thereof.

## Monitoring the deployment

Some of the functionality in Cloud Orchestrate is available in the Cloud Access Manager portal at [cam.teradici.com](cam.teradici.com), where you can assign or unassign workstations to users, check on the status of your connectors, manage workstations power state or even delete them.

## Further reading

+   [Teradici Cloud Access Manager key concepts](https://www.teradici.com/web-help/review/cam_cac_v2/overview/key_concepts/)
+   [Installing and Configuring Cloud Access Manager Idle Shutdown](https://www.teradici.com/web-help/pcoip_cloud_access_manager/CACv2/reference/install_configure_cam_idle_shutdown/#configuring-on-windows) 

---
