---

copyright:
  years: 2025, 2026
lastupdated: "2026-12-01"

keywords: data source connector, iks, roks, cluster, troubleshooting

subcollection: backup-recovery


---

{{site.data.keyword.attribute-definition-list}}

# Troubleshooting
{: #data-source-connector-iks-roks-troubleshooting}

## Data Source Connector related issues
{: #dsc-troubleshooting}

### Data Source Connector Pod Scheduling and Zonal Constraints
{: #dsc-pod-scheduling}

**Overview**

Data Services (Data Source Connector) is deployed as a StatefulSet, which relies on the VPC Block CSI driver. Because VPC Block storage is a zonal resource, a Persistent Volume (PV) created in "Zone A" cannot be attached to a pod running in "Zone B."
If you modify your cluster's zones or experience a zonal outage, your Data Source Connector pods might enter a `Pending` state or fail to attach storage.

**Common Symptoms**

- Data Source Connector Pods remain in `Pending` status indefinitely.
- Describe pod errors such as: `node(s) had volume node affinity conflict`.
- Errors indicating: `FailedAttachVolume` or `Volume is already in use by another pod`.

**Root Cause Analysis**

This issue typically occurs under three scenarios:
- **Zone Removal**: A zone was removed from the worker pool, but Data Source Connector volumes still reside in that zone.
- **Configuration Change**: The cluster's zonal layout was modified after the initial Data Source Connector installation.
- **Zonal Outage**: A specific zone is experiencing a service disruption, preventing the CSI driver from mounting the volume.

**Resolution Steps**

**Option 1: Restore the Original Zonal Configuration (Recommended)**

The fastest way to restore service is to bring the cluster back to the state it was in when Data Source Connector was first deployed.
- **Step**: Readd the removed zones to your worker pool.
- **Result**: The scheduler recognizes the nodes in those zones and successfully binds the existing VPC Block volumes to the Data Source Connector pods.

**Option 2: Reinstall Data Source Connector**

If you must move to a new zonal configuration and do not need to persist the existing data, a fresh installation is required.
1. Completely uninstall the Data Source Connector deployment.
2. Help ensure that the Persistent Volume Claims (PVCs) and PVs associated with the old zones are deleted.
3. Reinstall Data Source Connector. This allows the CSI driver to provision new volumes in the currently active zones.

### Admission Controllers or Network Policies Blocking Data Source Connector Installation
{: #dsc-admission-network-policies}

In restricted Kubernetes or OpenShift environments, Admission Controllers (such as OPA Gatekeeper, Kyverno, or Pod Security Standards) and Kubernetes Network Policies can block the deployment or interpod communication of Data Source Connector components.

**1. Verify Pod Deployment After Helm Installation**

After completing the Helm installation of the Data Source Connector, verify that the connector pods are running in the `ibm-brs-data-source-connector` namespace:

```bash
kubectl get pods -n ibm-brs-data-source-connector
```
{: codeblock}

If pods are not created or fail to reach the `Running` state:
- Check for Admission Controller rejections or webhook denials by inspecting namespace events:
  ```bash
  kubectl get events -n ibm-brs-data-source-connector --sort-by='.metadata.creationTimestamp'
  ```
  {: codeblock}
- Describe the StatefulSet or failing pods to inspect blocking admission webhook errors or pod security constraint violations:
  ```bash
  kubectl describe statefulset brs-ds-connector -n ibm-brs-data-source-connector
  kubectl describe pod <dsc-pod-name> -n ibm-brs-data-source-connector
  ```
  {: codeblock}
- Verify that your cluster admission controllers allow the required service account privileges, volume mounts, and security contexts configured by the connector Helm chart.

### Data Source Connector Not Appearing After Installation
{: #dsc-not-appearing}

If the Data Source Connector does not show up in the {{site.data.keyword.baas_full_notm}} service (or related interface) even after completing the installation, follow these steps to identify and resolve the issue.

1. **Verify VPE Gateway Settings**: Check your VPC configuration to help ensure that no VPE (Virtual Private Endpoint) gateway is enabled for the {{site.data.keyword.baas_full_notm}} instance.

2. **Confirm the Correct Connection Type**: Double-check that the connection type that is selected during setup matches your actual cluster:
   - IKS classic
   - IKS VPC
   - ROKS classic
   - ROKS VPC

   Using the wrong type prevents the connector from registering correctly and appearing in the console.

3. **Use a Fresh, Valid Connection Token**: Connection tokens can expire quickly.
   - Always generate a new token right before starting the installation.
   - Do not reuse an old or previously generated token, as it might already be invalid.

4. **Install the Latest Version of the Connector**: Make sure that you are deploying the most recent version available:
   - Older versions might have compatibility issues or bugs that prevent proper registration.

5. **Check the Data Source Connector Pod for Issues**: Inspect the connector pod in your Kubernetes or OpenShift cluster for problems during startup:
   - Run `kubectl describe pod <pod-name>` (or equivalent oc command) and review the Events section.
   - Look specifically for:
      - Readiness probe failures
      - Volume attachment errors
      - IAM-related authentication issues during volume mounting or attachment

   If you see IAM/permission errors that are attached to the volume attachment, reset the infrastructure API key by running:

   ```sh
   ibmcloud ks api-key reset --region <your-region>
   ```
   {: codeblock}

   Then, restart or redeploy the affected pod or pods as needed. This refreshes the credentials that are used for storage and infrastructure operations.

   Next Steps if the issue persists:
   - Review pod logs (`kubectl exec -it brs-ds-connector-0 -n ibm-brs-data-source-connector -- cat /cohesity_logs/iris_exec.ERROR`) for more detailed error messages.
   - Confirm that the connector is successfully authenticated with the Backup and Recovery service (this might take a few extra minutes after deployment).
   - Open a support case with logs and the output of the preceding commands.

## Source registration-related issues
{: #registration-troubleshooting}

### Data Source Connector & Cluster Alignment
{: #dsc-alignment}

To help ensure successful source registration and maintain data integrity, follow these deployment requirements:
1. **Single Installation Policy**: Each Kubernetes or OpenShift cluster must have only one release of the Data Source Connector installed.
2. **Dedicated Cluster Pairing**: Every cluster must be paired with its own unique Data Source Connection.
3. **Connection Integrity**: While it is technically possible to share a single Data Source Connection across multiple clusters, we strongly recommend a **dedicated connection per cluster**. This alignment prevents data inconsistencies and helps to ensure a successful handshake between the Data connector and the source cluster.

### Incorrect brs-backup-agent image
{: #incorrect-backup-agent}

If there is a registration failure, verify whether the {{site.data.keyword.baas_full_notm}} backup agent is running on the Kubernetes or OpenShift cluster.

Check whether the backup agent is running:
```bash
kubectl get pods -n `kubectl get ns | grep brs-backup-agent | awk '{print $1}'`
```
{: codeblock}

If the backup agent is not running and showing an `ImagePullBackOff` error, you need to describe the Velero or DM pods from the previous step and check the images that are used at the time of registration.
```bash
kubectl describe pod velero-* -n `kubectl get ns | grep brs-backup-agent | awk '{print $1}'`
kubectl describe pod cohesity-dm-* -n `kubectl get ns | grep brs-backup-agent | awk '{print $1}'`
```
{: codeblock}

### Check the Health of the Connector
{: #connector-health}

To verify the status of your connection and help ensure that the connector is operating correctly, follow these steps in the console:
1. **Navigate to the Health Status**: Go to **System** \> **Data Source Connection**.
2. **Verify Connectivity**: Locate your specific Data Source Connection and confirm that both the `Connection` and the `Connector` are showing a `Healthy` status.

### Admission Controllers, Network Policies, and Interpod Connectivity During Source Registration
{: #admission-network-policies-registration}

During source registration, {{site.data.keyword.baas_full_notm}} deploys backup agent components (Velero deployment and Datamover daemonset) into the cluster. In hardened environments, Kubernetes Admission Controllers and Network Policies can block the deployment of these pods or prevent interpod communication between the Data Source Connector (DSC) and the Datamover daemonset.

**1. Verify Velero and Datamover Pod Status**

Check if the Velero and Datamover pods are running in the `brs-backup-agent-<uuid>` namespace:

```bash
kubectl get pods -n `kubectl get ns | grep brs-backup-agent | awk '{print $1}'` -o wide
```
{: codeblock}

If pods fail to deploy or stay in `Pending` / `CrashLoopBackOff` state:
- Check for Admission Controller denials (for example, Gatekeeper, Kyverno, or Pod Security Admission) by inspecting namespace events:
  ```bash
  kubectl get events -n `kubectl get ns | grep brs-backup-agent | awk '{print $1}'` --sort-by='.metadata.creationTimestamp'
  ```
  {: codeblock}
- Describe the Velero deployment and Datamover daemonset to identify why pods are not being scheduled or created:
  ```bash
  kubectl describe deployment velero -n `kubectl get ns | grep brs-backup-agent | awk '{print $1}'`
  kubectl describe daemonset cohesity-dm -n `kubectl get ns | grep brs-backup-agent | awk '{print $1}'`
  ```
  {: codeblock}
- Verify that your cluster admission policies allow:
  - HostPort binding for the Datamover daemonset (default port `33769` or your configured custom port).
  - Privileged/root security contexts and host path mounts required by the backup agent components.

**2. Verify Interpod Connectivity Between Data Source Connector and Datamover**

The Datamover is deployed as a DaemonSet exposed on a `hostPort` (default port `33769`). The Data Source Connector pod must be able to communicate with the Datamover on this host port across worker nodes. If Kubernetes Network Policies or node firewalls block ingress/egress between namespaces or on the host port, source registration and backup jobs will fail.

To validate connectivity from the Data Source Connector pod to the Datamover:

1. Retrieve the node IP addresses where the Datamover pods are running:
   ```bash
   kubectl get pods -n `kubectl get ns | grep brs-backup-agent | awk '{print $1}'` -o wide
   ```
   {: codeblock}
   Note the `NODE` and `IP` (node IP) associated with each `cohesity-dm-*` pod.

2. Test TCP connectivity to the Datamover host port from inside the Data Source Connector pod:
   ```bash
   kubectl exec -it brs-ds-connector-0 -n ibm-brs-data-source-connector -- curl -vvv <node-ip>:<datamover-port>
   ```
   {: codeblock}

   - Replace `<node-ip>` with the worker node IP running the Datamover pod.
   - Replace `<datamover-port>` with `33769` (the default host port) or the custom host port that is specified during source registration.

3. **Resolution if connectivity fails (`Connection refused`, `Connection timed out`, or packet drop):**
   - **Network Policies**: Check if any Kubernetes Network Policy in `ibm-brs-data-source-connector`, `brs-backup-agent-<uuid>`, or cluster-wide is restricting egress from DSC pods or ingress to host ports/Datamover pods. Configure Network Policy rules to allow traffic on port `33769` (or the configured custom port).
   - **Node Firewalls / Security Groups**: Verify that worker node security groups and firewall rules allow intra-cluster communication on host port `33769` (or the configured custom port).
   - **Custom Port Alignment**: If a custom port was configured during source registration, confirm that the port used in the connectivity check and firewall/network policies matches the registered port.

### HTTP Connection Errors
{: #http-connection-error}

If you encounter an HTTP connection error on the **Data Protection** > **Sources** page during registration, follow these verification steps to identify and resolve the issue:

1. **Verify Cluster and Resource Integrity**: Confirm that your Kubernetes or OpenShift cluster is active and has not been deleted or scaled down. Help ensure that all core resources that are associated with the integration are intact and fully functional.
2. **Check the Health of Velero and Datamover Pods**: Verify that the Velero and datamover pods are in a `Running` state within the `brs-backup-agent-<uuid>` namespace. If these pods are offline or experiencing frequent restarts, the connector is unable to process data requests successfully. Make sure that the right images are being used for Velero and data mover pods. See [Incorrect brs-backup-agent image](#incorrect-backup-agent).
3. **Verify Data Source Connector Status**:
   1. Verify that the Data source connector is healthy. See [Check the Health of the Connector](#connector-health).
   2. Verify that the Data Source Connector (DSC) pods are running correctly within the `ibm-brs-data-source-connector` namespace. Check for any deployment failures, such as restart loops or `ImagePullBackOff` errors, to help ensure that the connector is in a healthy state.
4. **Review Network Security Rules**: Inspect your VPC and cluster-level security groups or Network ACLs to help ensure that no recent firewall rules or security policies are blocking the connector's traffic. While the required communication on ports **443** (communication to Cloud Object Storage) and **29991** (communication to backup recovery service cluster) is typically enabled by default and does not require manual configuration, you must verify that no custom outbound or inbound restrictions have been implemented that might inadvertently disrupt connectivity on these specific ports.

## Troubleshooting alerts
{: #alert-troubleshooting}

### Monitoring Alerts and Debugging Failed Jobs
{: #monitor-alert}

If you see an alert in the **System** \> **Health** dashboard, follow these steps to identify and resolve the underlying issue.

**Pre-check: Verify Environment Integrity**

Before diving into detailed logs, do a quick high-level check to help ensure that the foundational integration is still valid:
- **Source Registration**: Navigate to the **Data Protection** > **Sources** page to confirm the source registration is still intact and has not been accidentally removed.
- **Resource Availability**: Verify that the underlying Kubernetes or OpenShift cluster resources are active and have not been deleted or scaled down, as this will cause all associated jobs to fail.

**Identifying the Alert**

When a job fails, a health alert is generated with a description that helps pinpoint the source of the error.
1. **Locate the Details**: The alert description specifies the **Protection Group** name and the **type of job** that failed.
2. **Example Alert**: `Backup run of protection group [Group-Name] of type kKubernetes failed`.
3. **Check the Cause**: The alert will often include a summary of the failure cause to give you an immediate starting point for troubleshooting.


## Protection Job Failure (Pod Timeout)
{: #protection-job-failure}

When a protection job fails with a "Timed out while waiting for temporary pod to start" error, it typically indicates that the Kubernetes scheduler cannot find a suitable place to run the required backup or restore pod.
Follow the steps after this to diagnose and resolve this resource constraint.

**Step 1: Identify the Failing Job**

First, pinpoint which job is stalling within the namespace you are protecting. Run the following command:

```bash
kubectl get jobs -n <your-protected-namespace>
```
{: codeblock}

Look for jobs that have a 0/1 completion status or have been stuck in a "Pending" state for several minutes.

**Step 2: Inspect the Pod Events**

Once you identify the failing job, check the events of the associated pod to see why it isn't starting:

```bash
kubectl describe pod <temporary-pod-name> -n <your-protected-namespace>
```
{: codeblock}

**Step 3: Analyze the Error Message**

If you see a `Warning FailedScheduling` message similar to the one below, you are facing a Volume Limit or Affinity issue:
`0/3 nodes are available: 1 node(s) exceed max volume count, 2 node(s) had volume node affinity conflict.`

**What this means:**

- **Exceed Max Volume Count**: Each worker node has a hard limit on the number of volumes that it can attach (12 volumes per node). This error means that the node is "full."
- **Volume Node Affinity Conflict**: The pod needs to access a specific volume that is physically located on a different node, but that node is already at its capacity or otherwise unavailable.

### Recommended Solutions
{: #protection-job-failure-solutions}

If your environment has reached its volume capacity, use one of the following methods to resolve the bottleneck:

| Strategy | Action | Recommended For |
| :--- | :--- | :--- |
| **Clean Up Resources** | Delete unused Persistent Volume Claims (PVCs) or orphan volumes that are still occupying slots on your worker nodes. | Quick fixes; environments with high churn. |
| **Scale Out Cluster** | Add a new worker node to the cluster. This provides a fresh set of volume "slots" for the scheduler to use. | Long-term growth; high-density workloads. |
| **Optimize Density** | Evaluate if multiple applications can share volumes or if smaller volumes can be consolidated. | Advanced users optimizing for cost. |
{: caption="Table 1. Recommended solutions for volume limit issues" caption-side="bottom"}


## Deleting and Unregistering Resources
{: #deleting-unregistering-resources}

To maintain data integrity and security, specific dependencies must be cleared before you can delete core resources like Connections, Connectors, or Unregistered Sources.
If your resources are currently associated with a Protection Group, the following structured workflow can help to ensure a smooth deletion process.

### Understanding Data Lock Constraints
{: #data-lock-constraints}

Before attempting to delete a Protection Group, check if your assigned policy has Data Lock enabled.

- **The Restriction**: If Data Lock is active, the Protection Group and its associated resources cannot be deleted until the lock period expires.
- **How to Check**: Navigate to the **Run Details** page for your job. Look for the **Expiry Date**; this is the earliest date that the resource becomes available for deletion.
- **Proactive Tip**: To avoid long waiting times in the future, consider creating a Custom Policy with a shorter Data Lock duration or with Data Lock disabled entirely, rather than using the default settings.

### Recommended Deletion Order
{: #recommended-deletion-order}

Once any applicable Data Locks have expired, resources must be removed in this specific sequence to avoid dependency errors:

1. **Protection Group**: Delete the group first to stop all scheduled tasks.
2. **Unregister Source**: Once the group is gone, you can safely unregister the data source.
3. **Connectors**: Remove the bridge between your source and the connection.
4. **Connection**: Finally, delete the underlying connection credentials or configuration.

## Using the Kubernetes Info Fetcher Script
{: #info-fetcher-script}

The `k8s-info-fetcher.sh` script collects detailed information about your Kubernetes cluster and the BRS Backup Agent (datamover) components. It can also optionally collect information from a specific user namespace.

### Usage
{: #script-usage}

```bash
./k8s-info-fetcher.sh [-u|--user_ns <ns-name>] [-p|--prefix <prefix>]
```

*   `-u, --user_ns`: (Optional) Specify an extra user namespace to fetch information from.
*   `-p, --prefix`: (Optional) Prefix for the backup namespace (default: `brs-backup-agent-`).

### What the Script Collects
{: #what-script-collects}

The script gathers the following data and bundles it into a `.tar` archive:

**1. Cluster‑level information**
*   Nodes
*   Namespaces
*   StorageClasses
*   PersistentVolumes
*   CRDs
*   ClusterRoles
*   ClusterRoleBindings
*   VolumeSnapshotClasses

**2. Backup Agent Namespace Information**
From the namespace matching the prefix (default: `brs-backup-agent-*`), it captures:
*   Pods
*   PVCs
*   Services
*   Deployments
*   DaemonSets
*   Resource Limits
*   Secrets
*   Service Accounts
*   VolumeSnapshots
*   VolumeSnapshotContents
*   **Velero Logs**: Fetched from the Velero deployment.
*   **Datamover Logs**: Copied from `/opt/cohesityagent/data/logs/` inside pods matching `cohesity-dm-`.

**3. User Namespace Information (Optional)**
If a user namespace is specified with `-u`, it captures:
*   Pods
*   Jobs
*   Services
*   Deployments
*   DaemonSets
*   Resource Limits
*   PVCs
*   VolumeSnapshots
*   VolumeSnapshotContents

### How to Run the Script
{: #run-script}

**Step 1: Download the script**

[Download the script](https://support-tools.s3.us-south.cloud-object-storage.appdomain.cloud/k8s_info_fetcher.sh).

**Step 2: Download and configure the cluster**

```bash
ibmcloud ks cluster config --cluster <cluster-id> --admin
```
{: codeblock}

**Step 3: Verify your context**

```bash
kubectl config current-context
```
{: codeblock}

**Step 4: Give script execute permissions**

```bash
chmod +x k8s-info-fetcher.sh
```
{: codeblock}

**Step 5: Run the script**

*   **Standard collection** (Cluster information + Backup Agent information):
    ```bash
    ./k8s-info-fetcher.sh
    ```
    {: codeblock}

*   **Collection with User Namespace** (Cluster + Backup Agent + Your App Namespace):
    ```bash
    ./k8s_info_fetcher.sh -u <your_namespace> -d <data_source_connector_namespace>
    ```

## PartiallyFailed Recovery Errors
{: #partially-failed-recovery}

During recovery operations, you might encounter a "PartiallyFailed" status. This occurs when certain resources fail to recover, but the recovery task continues and completes with a partial failure message.

### Understanding PartiallyFailed Errors
{: #understanding-partially-failed}

A PartiallyFailed error indicates that:
- The recovery operation completed, but some resources might not be restored
- The recovery shows a failure status with the message "PartiallyFailed"
- Most of the namespace resources were successfully recovered

### Common Causes
{: #partially-failed-causes}

PartiallyFailed errors typically occur due to:
- **Resource conflicts**: Resources that exist in the target namespace
- **Permission issues**: Insufficient permissions to create certain resource types
- **API version mismatches**: Resources that use deprecated or unavailable API versions in the target cluster
- **Custom Resource Definitions (CRDs)**: Missing CRDs in the target cluster that are required by certain resources. See [Recovery fails because a CRD is missing on the target cluster](#recovery-missing-crd).

### Impact and Resolution
{: #partially-failed-resolution}

In most cases, PartiallyFailed errors are benign and do not affect the correctness of the restored namespace. The critical resources (such as PVCs, Deployments, Services) are typically restored successfully.

**To verify the recovery:**
1. Check the recovery task details to identify which specific resources failed
2. Verify that the essential application resources (Deployments, StatefulSets, Services, PVCs) were restored successfully
3. Manually inspect the target namespace to confirm the application is functioning correctly

**If action is needed:**
- Review the failed resources in the recovery logs
- Manually create any critical resources that failed to restore
- Help ensure all required CRDs are installed in the target cluster before attempting recovery
- Check for resource naming conflicts in the target namespace
    {: codeblock}

## Recovery fails because a CRD is missing on the target cluster
{: #recovery-missing-crd}

**Symptom**: A `kRecoverNamespaces` recovery task fails with an error similar to the following message. The resource name depends on the workload. This example uses CloudNativePG.

```text
Resource clusters.postgresql.cnpg.io not found on the target cluster.
```
{: screen}

**Cause**: The namespace contains custom resources, but the Custom Resource Definition (CRD) that defines them does not exist on the target cluster. CRDs are cluster-scoped resources, so they are backed up and recovered only when cluster-scoped resources are turned on.

**Resolution**: Use one of the following methods.

- **Install the CRDs on the target cluster** (for example, by applying the operator manifest for CloudNativePG), and then run the recovery again.
- **Recover cluster-scoped resources along with the namespace**:
    1. Edit the protection group and turn on **Cluster scoped resources**. Then run a backup so that a snapshot with cluster resources is available.
    2. Start a new recovery. Under **Recovery Options** \> **Cluster Resources**, turn on **Recover cluster scoped resources** and select the snapshot that contains the cluster resources.

Recovering cluster-scoped resources across multiple namespace snapshots can create conflicts. Review the warning in the recovery options before you proceed.
{: note}

## Known Issues
{: #known-issues}

The following are known issues with {{site.data.keyword.baas_full_notm}} for IKS and ROKS clusters:

### Warning Inconsistency During Recovery
{: #warning-inconsistency}

Warning messages displayed during recovery to the original location and recovery to a new location are inconsistent. The warnings may differ in content or format depending on the recovery destination.

### OpenShift RoleBindings Recovery Issue
{: #openshift-rolebindings}

When recovering from a ROKS cluster to an IKS cluster, Velero attempts to recover OpenShift-specific rolebindings (`rolebinding.authorization.openshift.io/system:deployers`, `rolebinding.authorization.openshift.io/system:image-builders`, `rolebinding.authorization.openshift.io/system:image-pullers`). This causes the recovery to partially fail. However, the resources and data are still successfully recovered to the destination cluster.

**Resolution**: To exclude OpenShift rolebindings from the backup and prevent this issue, run the following command:

```bash
kubectl label rolebindings.authorization.openshift.io \
  -n <namespace> \
  --all \
  velero.io/exclude-from-backup=true
```
{: codeblock}

Replace `<namespace>` with your target namespace. This command labels all OpenShift rolebindings in the specified namespace to be excluded from Velero backups.

### Source Registration from Protection and Recovery Page
{: #source-registration-issue}

Source registration from the Protection and Recovery page is currently not working. We can register the cluster from Data Prtection > Sources > Register Source.

### Data Source Connection 404 Error
{: #data-source-connection-error}

You may encounter a 404 error with the message "data source connection does not exist" when accessing data source connections or attempting source registration. This issue occurs when a cluster connection is deleted from the {{site.data.keyword.baas_full_notm}} instance before removing its associated connectors.

**Resolution**: To avoid this issue, always delete the connectors first before deleting the cluster connection.

### Backend Service Restart
{: #backend-service-restart}

A backend service is restarting intermittently, which may cause issues in the backup and recovery performance. If you experience unexpected delays, this service restart might be the cause.

### Auto-upgrade state cleared when source enters maintenance mode
{: #auto-upgrade-maintenance-mode}

When a Kubernetes source is registered with an automatic upgrade mode (`kAlwaysAllow` or `kAlwaysAsk`), placing that source into maintenance mode can inadvertently clear all component version information. No deployed components are deleted, but the recorded upgrade state (installed versions, available upgrades, and approval status) is lost.

**Symptoms**: After maintenance mode is turned off, the source shows no upgrade state, and automatic upgrade discovery does not resume on its own.

**Resolution**: After turning maintenance mode off, recover the source to a healthy state by completing the following steps:

1. Delete the `brs-backup-agent` namespace from the source cluster:

   ```sh
   kubectl delete ns $(kubectl get ns | grep brs-backup-agent | awk '{print $1}')
   ```
   {: codeblock}

2. Trigger a source refresh in the {{site.data.keyword.baas_full_notm}} dashboard:
   - Go to `Data Protection` \> `Sources`.
   - Locate your Kubernetes or OpenShift source.
   - Click the menu `⋮` and select `Refresh`.

After the refresh completes, automatic upgrade discovery re-initializes and the source returns to steady state.

### Edit source — Data Source Connection not pre-populated
{: #edit-source-dsc-not-shown}

When you edit an existing Kubernetes or OpenShift source registration, the **Data Source Connection** field may appear empty or not pre-populated in the registration wizard. This is a known UI issue.

**Workaround**: Manually reselect your Data Source Connection from the dropdown before saving the updated registration. The connection itself is still valid — only the UI display is affected.

### Secondary cluster: restore points not visible after Az failover
{: #az-failover-restore-points}

After an Azure availability zone failover, the restore points API on the secondary cluster does not show restore points from snapshots taken on the primary cluster. This is a known issue.

**Workaround**: Use the primary cluster to access restore points until this issue is resolved in a future release.

### IBM Tenant Activation not working with secondary copy
{: #tenant-activation-secondary-copy}

IBM Tenant Activation is not working when using a secondary copy. This is a known issue.

**Workaround**: Perform tenant activation against the primary copy. Contact IBM Support if you require secondary-copy activation.
