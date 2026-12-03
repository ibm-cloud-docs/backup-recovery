---

copyright:
  years: 2025, 2026
lastupdated: "2026-12-01"

keywords: data source connector, iks, roks, cluster

subcollection: backup-recovery


---

{{site.data.keyword.attribute-definition-list}}

# Register Kubernetes or OpenShift as a data source
{: #data-source-connector-iks-roks}



Located to the right of this page is a summary of key topics that are found on this page.
{: note}

## Quick reference to key sections for new users
{: #iks-roks-tutorial-quick-reference}

A. [Before you begin](#baas-getting-started-iks-roks)

B. Prerequisites for backup and restore:
   - You must have a [{{site.data.keyword.baas_full_notm}} instance that is created or create a new one](#data-source-connector-iks-roks-access-instance)
   - [Create or use existing data source connector](#data-source-connector-iks-roks-create-configure)
   - [Kubernetes or OpenShift cluster must be registered](#data-source-connector-iks-roks-register)

C. Take a backup of the Kubernetes or OpenShift cluster:
   - [Access {{site.data.keyword.baas_full_notm}} instance](#data-source-connector-iks-roks-access-instance)
   - [Create and configure data source connector](#data-source-connector-iks-roks-create-configure)
   - [Register source Kubernetes or OpenShift cluster](#data-source-connector-iks-roks-register)
   - [Create or schedule a backup](/docs/backup-recovery?topic=backup-recovery-protecting-namespace-iks-roks)
   - [Protect OpenShift Virtualization VMs and schedule a backup](/docs/backup-recovery?topic=backup-recovery-protecting-namespace-ocpvirt-vm)

D. Restore backup to Kubernetes or OpenShift cluster:
   - [Access {{site.data.keyword.baas_full_notm}} instance](#data-source-connector-iks-roks-access-instance)
   - [Create and configure data source connector](#data-source-connector-iks-roks-create-configure)
   - [Register source Kubernetes or OpenShift cluster](#data-source-connector-iks-roks-register)
   - [Restore backup](/docs/backup-recovery?topic=backup-recovery-recovering-restoring-backup)
   - [Recover OpenShift Virtualization VMs](/docs/backup-recovery?topic=backup-recovery-recover-restore-ocpvirt-vm)

E. [Troubleshooting](/docs/backup-recovery?topic=backup-recovery-data-source-connector-iks-roks-troubleshooting)

## Before you begin
{: #baas-getting-started-iks-roks}

You need the following to get started with {{site.data.keyword.baas_full_notm}} with Kubernetes or OpenShift:
- An [{{site.data.keyword.cloud}} Platform account](https://cloud.ibm.com)
- A {{site.data.keyword.baas_full_notm}} service instance. If you haven't created one yet, see [Creating a Backup and Recovery service instance](/docs/backup-recovery?topic=backup-recovery-instance-creation).
- A Kubernetes or OpenShift cluster that is deployed in IBM Cloud

Alternatively, you can use the pre-built, open source, and enterprise-ready [Terraform IBM modules](/docs/ibm-cloud-provider-for-terraform?topic=ibm-cloud-provider-for-terraform-about-tim) with {{site.data.keyword.baas_full_notm}} service. These modules provide best practices for provisioning {{site.data.keyword.cloud_notm}} resources and can be referenced directly in your Terraform configurations.

## Accessing your {{site.data.keyword.baas_full_notm}} instance
{: #data-source-connector-iks-roks-access-instance}

If you haven't created a {{site.data.keyword.baas_full_notm}} instance yet, see [Creating a Backup and Recovery service instance](/docs/backup-recovery?topic=backup-recovery-instance-creation).
{: tip}

To access your existing {{site.data.keyword.baas_full_notm}} instance:

1. Log in to your [IBM Cloud Platform account](https://cloud.ibm.com/){: external}.
2. Go to `Navigation Menu` \> `Backup and Recovery`.
3. On the **Backup service instances** page, use the search bar to find your instance by name.
4. Identify the instance with **Active** status and click its name.
5. On the instance details page, click `Launch dashboard`.


## Backup requirements for Kubernetes or OpenShift clusters
{: #data-source-connector-iks-roks-backup-requirements}

Your Kubernetes or OpenShift cluster must be registered with the {{site.data.keyword.baas_full_notm}} instance to:

- Take backups
- Restore backups

## Backup and Restore compatibility
{: #data-source-connector-iks-roks-brs-comp}

You can back up and restore data on:

- The same Kubernetes or OpenShift cluster
- A different Kubernetes or OpenShift cluster within the same region
- Kubernetes or OpenShift cluster scoped resources, namespaces, and the resources within namespaces.

Clusters must be compatible, especially in terms of storage and network configuration.
{: note}

## Custom resource definitions (CRDs) and operators
{: #data-source-connector-iks-roks-crds}

Custom Resource Definitions (CRDs) are cluster-scoped resources. {{site.data.keyword.baas_full_notm}} backs up and recovers CRDs as cluster-scoped resources, so workloads that depend on CRDs, such as CloudNativePG, require the cluster-scoped resources setting to be turned on.

* **Backup**: Custom resources are backed up with the namespace that contains them. The CRDs that define them are backed up only when you turn on **Cluster scoped resources** in the protection group. For more information, see [Protecting a namespace or cluster](/docs/backup-recovery?topic=backup-recovery-protecting-namespace-iks-roks#protect-crd-workloads).
* **Recovery to a different cluster**: To recover the CRDs along with the namespace, turn on **Recover cluster scoped resources** in the recovery options. If you do not recover cluster-scoped resources, the required CRDs must already exist on the target cluster. Otherwise, the recovery fails with an error such as `Resource clusters.postgresql.cnpg.io not found on the target cluster.` For more information, see [Troubleshooting](/docs/backup-recovery?topic=backup-recovery-data-source-connector-iks-roks-troubleshooting#recovery-missing-crd).
{: important}

## Kubernetes and OpenShift Architecture Overview
{: #data-source-connector-iks-roks-architecture}

The {{site.data.keyword.baas_full_notm}} service for Kubernetes and OpenShift uses a distributed architecture with the following key components:

- **Data Source Connector**: Deployed in your cluster as a Helm chart, it establishes secure communication between your cluster and the {{site.data.keyword.baas_full_notm}} service. The connector acts as a bridge, enabling the service to discover and manage backup operations.

- **Backup Agent Components**: After source registration, additional components are automatically deployed:
  - **Datamover**: Deployed as a DaemonSet on all worker nodes, it handles data transfer operations during backup and restore. The Datamover reads data from persistent volumes and streams it to the backup storage.
  - **Velero**: An open-source Kubernetes backup tool that manages the backup and restore of Kubernetes resources (deployments, services, config maps, and so on) and coordinates with the Datamover for persistent volume data.

- **CSI Snapshots**: When available, the service leverages Container Storage Interface (CSI) snapshots for efficient, storage-level backups. If CSI snapshots are not supported by your storage provider, the system automatically falls back to filesystem-based backups that use the Datamover.

This architecture helps ensure that both Kubernetes metadata and persistent volume data are protected, enabling complete cluster recovery when needed.

## Create or configure a data source connector
{: #data-source-connector-iks-roks-create-configure}

To back up and restore Kubernetes or OpenShift clusters, you must set up a data source connector. This process involves two main steps:

1. **Create a data source connection** in the {{site.data.keyword.baas_full_notm}} dashboard (or use an existing connection if available)
2. **Install the Data Source Connector** on your Kubernetes or OpenShift cluster by using Helm

The data source connection establishes the communication channel between your {{site.data.keyword.baas_full_notm}} instance and your cluster. You can reuse an existing connection for multiple clusters if they are on the same deployment platform, or create a new connection for different platforms.

### Resource requirements for backup components
{: #data-source-connector-iks-roks-resource-reqs}

Help ensure that the node has sufficient CPU and memory to run the {{site.data.keyword.baas_full_notm}} components. The Data Source Connector is installed first to establish connectivity. During source registration, additional backup agent components (Datamover and Velero) are deployed to the cluster. The following table lists their resource requirements.

The Datamover is installed by default on all worker nodes as a DaemonSet (not on control plane nodes) after the source registration is complete.
{: note}

| Pod Name                                   | CPU Requests | Memory Requests |
|--------------------------------------------|--------------|-----------------|
| Data Source Connector (per replica, default `replicaCount` is 2) | 2*2=4            | 5*2=10Gi             |
| Datamover (DaemonSet, deployed during registration) | 500m*N         | 128Mi*N           |
| Velero (deployed during registration)                                     | 500m         | 128Mi           |


### Create a data source connection
{: #data-source-connector-iks-roks-create-data-source-connection}

You can either create a new data source connection or use an existing one. If you already have a connection for the same deployment platform, you can skip to [Install and configure the data source connector](#data-source-connector-iks-roks-install-configure).

Data source connections for Kubernetes and OpenShift clusters must be created from the {{site.data.keyword.baas_full_notm}} instance dashboard. The Deployment Platform options (**ROKS VPC**, **IKS VPC**, **ROKS classic**, **IKS classic**) are not available when creating data source connections from the Backup Recovery Manager. Also, the current release of the `ibmcloud backup-recovery data-source-connection create` CLI command does not support the `--connection-env-type` parameter, which is required for creating connections that can be used to protect IBM Kubernetes Service and Red Hat OpenShift clusters.
{: important}

#### Choosing the deployment platform
{: #data-source-connector-iks-roks-deployment-platform}

Select the deployment platform that matches your cluster type and infrastructure:

- **ROKS VPC**: Red Hat OpenShift Kubernetes Service clusters on VPC infrastructure
- **IKS VPC**: IBM Kubernetes Service clusters on VPC infrastructure
- **ROKS classic**: Red Hat OpenShift Kubernetes Service clusters on classic infrastructure
- **IKS classic**: IBM Kubernetes Service clusters on classic infrastructure

The deployment platform must match your cluster's actual infrastructure type. You can verify your cluster type in the IBM Cloud Console under `Navigation Menu` > `Containers` > `Clusters`.
{: important}

#### Steps to create a new connection
{: #data-source-connector-iks-roks-create-new-connection}

1. Access the [{{site.data.keyword.baas_full_notm}} instance dashboard](#data-source-connector-iks-roks-access-instance).
2. Go to `Dashboard` > `System` > `Data Source Connections`.
3. Check whether an existing connection is available for your deployment platform. If yes, you can use it and skip to [Install and configure the data source connector](#data-source-connector-iks-roks-install-configure).
4. To create a new connection, click `New Connection`.
5. In the **Create data source connection** wizard:
   - **Step 1: Create data source connection**:
     - Select the **Deployment Platform** that matches your cluster (for example, **ROKS VPC**, **IKS VPC**, **ROKS classic**, **IKS classic**).
     - Click `Create`.
   - **Step 2: Install Data Source Connectors**:
     - Copy the provided `helm install` command. Save it securely, as you need it in the next step.
     - Click `Done`.
6. (Optional) Manage the data source connection by using the **Actions** menu (three vertical dots):
   - **Rename Connection**: Change the connection name for easier identification.
   - **Add Connector**: Retrieve the `helm install` command again if needed to deploy connectors on additional clusters.

    ![Data source connection](Images_datasource_connection/create43crop.png){: caption="Data source connections"}

   

### Install and configure the data source connector
{: #data-source-connector-iks-roks-install-configure}

After you create a data source connection, you must install and configure the Data Source Connector on your Kubernetes or OpenShift cluster. For detailed instructions, including resource requirements, Helm install commands, and customization options, see [Install Data Source Connector for Kubernetes or OpenShift](/docs/backup-recovery?topic=backup-recovery-deploy_data_source_connector#install_data_source_connector_iks_roks).

## How to get the Kubernetes or OpenShift cluster endpoint
{: #how-to-get-iks-roks-endpoint}

1. Log in to the [IBM Cloud Console](https://cloud.ibm.com/){: external}.
2. Go to `Navigation Menu` \> `Containers` \> `Clusters`.
3. Select your cluster. You might need to filter by location (for example, _Washington DC_).
4. On the **Overview** page, scroll to the **Networking** section to find the **Private** and **Public** service endpoints.

**Example endpoint format:**
- Private: `https://c102.private.eu-es.containers.cloud.ibm.com:30339`
- Public: `https://c102.eu-es.containers.cloud.ibm.com:30339`

## How to register a Kubernetes or OpenShift cluster with {{site.data.keyword.baas_full_notm}}
{: #data-source-connector-iks-roks-register}

If you are registering a cluster that was previously registered as a source, you must help ensure that any remnant `brs-backup-agent-<uuid>` namespaces are deleted from the cluster before proceeding. The presence of these namespaces causes the new source registration to fail.
{: important}

1. Access the [{{site.data.keyword.baas_full_notm}} instance dashboard](#data-source-connector-iks-roks-access-instance).
2. Go to: `Dashboard` \> `Data Protection` \> `Sources` \> click `Register Source`.
3. In the **Select Source** page, select the `Kubernetes Cluster` tile and click `Start Registration`.
4. In the **Register Kubernetes Source** wizard:

    **Step 1: Data Source Connection**

    *   Select the previously created [Data Source Connection](#data-source-connector-iks-roks-create-data-source-connection), or create a new connection.
    *   Click `Continue`.

    **Step 2: Source Details**

    *   Enter the following details in the **Basic Information** section:

        |  Cluster Endpoint  |  Password-Bearer Token |  Kubernetes Distribution  |
        |----|----|----|
        | [Private (Recommended) or Public](#how-to-get-iks-roks-endpoint) | [See How to create a Bearer Token](#data-source-connector-iks-roks-create-bearer-token-cluster) | IBM Kubernetes Service / IBM Red Hat OpenShift Kubernetes Service |

        Make sure that **Kubernetes Distribution** matches the **Deployment Platform** of the selected Data Source Connection.

    *   (Optional) Configure **Component Upgrade Mode** by expanding the **Optional** section. This controls how {{site.data.keyword.baas_full_notm}} manages future upgrades of Velero, DataMover, and the DataProtect plug-in for this source:
        - The **UI defaults to `kAlwaysAllow`** (fully automatic upgrades).
        - The **API defaults to `kManual`** when `kubernetesParams.upgradeMode` is omitted — set it explicitly in API requests if you want automatic upgrades.
        - See [Automatic component upgrades](#auto-upgrade-modes) for a description of each mode.

    *   (Optional) Configure other Optional settings (for example, Service Type, Images) by expanding the **Optional** section.

         HostPort is the default and recommended communication method for the backup and recovery agent. Users can optionally specify a custom port; if not specified, the default port (33769) is used.

         | **Source**             | **Destination** | **Port** | **Protocol** | **Purpose**                               |
         |------------------------|-----------------|----------|--------------|--------------------------------------------|
         | Data Source Connector  | HOST            | 33769    | TCP          | Communication with backup and recovery agent             |

        ![HostPort](Images_datasource_connection/HostPort43crop.png){: caption="Register Kubernetes source"}

5. Click `Complete` to finish the source registration.

    The source registration process can take approximately 5 minutes to complete.
    {: note}

6. You are redirected to the **Sources** page, where you can view the status of your registered source.

## How to create a bearer token for a Kubernetes or OpenShift cluster
{: #data-source-connector-iks-roks-create-bearer-token-cluster}

**For clusters with private endpoints only:** You must run `ibmcloud`, `kubectl`, and `helm` commands from [IBM Cloud Shell](https://cloud.ibm.com/shell).

**For clusters with public endpoints:** You can run `ibmcloud`, `kubectl`, and `helm` commands from either [IBM Cloud Shell](https://cloud.ibm.com/shell) or your local workspace.
{: note}

1. Open [IBM Cloud Shell](https://cloud.ibm.com/shell) (or use your local workspace if your cluster has a public endpoint) and configure `kubectl` or `helm` CLI by getting the kube config:

    ```sh
    ibmcloud ks cluster config --cluster <cluster> --admin
    ```
    {: codeblock}

2. Create the service account and cluster role binding:

    ```sh
    kubectl create serviceaccount brs-sa -n default
    kubectl create clusterrolebinding brs-cl-role --clusterrole=cluster-admin --serviceaccount=default:brs-sa
    ```
    {: codeblock}

3. Create the secret and retrieve the bearer token:

    ```sh
    cat <<EOF > brs-sa-token.yaml
    apiVersion: v1
    kind: Secret
    metadata:
      name: brs-sa-token
      namespace: default
      annotations:
        kubernetes.io/service-account.name: brs-sa
    type: kubernetes.io/service-account-token
    EOF
    kubectl apply -f brs-sa-token.yaml
    ```
    {: codeblock}

    Wait a moment for the token to populate, then retrieve and decode it:

    ```sh
    kubectl get secret brs-sa-token -n default -o jsonpath='{.data.token}' | base64 --decode && echo ""
    ```
    {: codeblock}

## Upgrading the Backup Agent Components
{: #upgrade-brs-backup-agent}

When new releases of the {{site.data.keyword.baas_full_notm}} service become available, new Backup Agent Component versions (Velero, DataMover, and the DataProtect plug-in) may also be available. Keeping these components current ensures you have the latest features, security patches, and bug fixes.

To check for new service releases, see the [{{site.data.keyword.baas_full_notm}} release notes](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-updates){: external}.

### Automatic component upgrades
{: #auto-upgrade-modes}

{{site.data.keyword.baas_full_notm}} can manage Velero, DataMover, and DataProtect plug-in upgrades automatically. You control this behavior by setting an **upgrade mode** when you register or update a Kubernetes or OpenShift source.

| Upgrade mode | Behavior |
|---|---|
| `kAlwaysAllow` | **Fully automatic.** {{site.data.keyword.baas_full_notm}} discovers and installs compatible upgrades without requiring approval. Use this mode to keep components current with no manual steps. This is the **UI default** for new source registrations. |
| `kAlwaysAsk` | **Discovery automatic, rollout requires approval.** {{site.data.keyword.baas_full_notm}} reports available upgrades, but installation begins only after you approve all pending upgrades. Use this mode when an administrator must review target versions or choose the rollout time. |
| `kManual` | **Fully manual.** {{site.data.keyword.baas_full_notm}} does not discover or install upgrades automatically. Use this mode when upgrades must be planned outside this feature. This is the **API default** when `upgradeMode` is omitted. |
{: caption="Kubernetes component upgrade modes" caption-side="bottom"}

In both automatic modes, a transient Kubernetes Job that is called the **update indexer** is deployed during each source refresh to discover available versions. Its Job, pod, and ConfigMap are cleaned up automatically after discovery completes — seeing the update-indexer pod during a source refresh is expected and does not mean that a rollout has started. The update indexer is not deployed for sources in `kManual` mode.

Component upgrades do not interrupt running backups or recoveries. If a backup or recovery is active when an upgrade is ready, the rollout waits for it to finish.

Do not set `kubernetesParams.registryBaseUrl` or custom image paths for DataMover, Velero, or the DataProtect plug-in when using `kAlwaysAllow` or `kAlwaysAsk`. {{site.data.keyword.baas_full_notm}} selects compatible image sets automatically and rejects requests that combine an automatic mode with custom image locations.
{: important}

#### Approving upgrades (kAlwaysAsk mode only)
{: #approve-component-upgrades}

When the source's upgrade mode is `kAlwaysAsk` and a newer component stream is available, the source status shows `kUpgradeAvailable`. To approve the upgrade, use the following API call:

```sh
POST /v2/data-protect/sources/kubernetes/{sourceId}/component-upgrades/actions
Content-Type: application/json

{ "action": "Approve" }
```
{: codeblock}

This approves all components that are currently awaiting approval. Individual component approval is not supported. Installation starts during the next source refresh — poll the source status until each component shows `kUpToDate`.

Before approving, verify that source configuration is not in progress by checking `registrationInfo.userMessages[]` in the GET response for a `Source configuration is in progress` message. Wait for the message to clear before submitting the approval.
{: note}

### Manual upgrade procedure (kManual mode)
{: #manual-upgrade-procedure}

If your source is configured with `kManual` mode, or was registered before automatic upgrade modes were available (those sources are treated as `kManual` by default), use the following procedure to upgrade components:

1. Get the exact namespace name with the `brs-backup-agent` prefix:

   ```sh
   kubectl get namespaces | grep brs-backup-agent
   ```
   {: codeblock}

   Note the full namespace name (for example, `brs-backup-agent-<GUID>`).

2. Delete the existing backup agent components from your cluster:

   ```sh
   kubectl delete daemonset -n brs-backup-agent-<GUID> --all
   kubectl delete deployment -n brs-backup-agent-<GUID> velero
   ```
   {: codeblock}

   Replace `<GUID>` with your actual namespace GUID from step 1.

3. Trigger a refresh on the source registration:
   - Go to: `Dashboard` \> `Data Protection` \> `Sources`.
   - Locate your Kubernetes or OpenShift source.
   - Click the menu `⋮` and select `Refresh`.

4. The system automatically redeploys the DataMover DaemonSet and Velero Deployment with the latest image versions that are associated with your {{site.data.keyword.baas_full_notm}} version.

The `Edit Registration` option does not update the DataMover and Velero images. You must delete the existing components and trigger a refresh to apply the upgrade.
{: important}

Sources registered before automatic upgrade modes were introduced have no `upgradeMode` configured and are treated as `kManual`. To switch to automatic upgrades, update the source registration and set `kubernetesParams.upgradeMode` to `kAlwaysAllow` or `kAlwaysAsk`.
{: tip}



## Protecting and recovering container workloads
{: #protect-recover-container-workloads-iks-roks}

After registering your cluster as a data source, you can protect and recover Kubernetes or OpenShift container workloads.

1. **Protect a namespace**: See [Protecting a namespace or cluster](/docs/backup-recovery?topic=backup-recovery-protecting-namespace-iks-roks).
2. **Configure policies**: See [Creating and configuring protection policies](/docs/backup-recovery?topic=backup-recovery-create-edit-standard-policy).
3. **Run backups**: You can schedule backups by using policies or trigger a backup immediately by using [Run Now](/docs/backup-recovery?topic=backup-recovery-protection-group-run-now).
4. **Recover container workloads**: To recover data, follow the instructions in [Recovering or restoring backup](/docs/backup-recovery?topic=backup-recovery-recovering-restoring-backup).

## Protecting and recovering virtual machines
{: #protect-recover-vms-iks-roks}

If your ROKS cluster is configured with OpenShift Virtualization, you can also protect and recover virtual machines.

1. **Protect OpenShift Virtualization VMs**: See [Protecting OpenShift Virtualization VMs and scheduling a backup](/docs/backup-recovery?topic=backup-recovery-protecting-namespace-ocpvirt-vm).
2. **Recover OpenShift Virtualization VMs**: See [Recover OpenShift Virtualization VMs](/docs/backup-recovery?topic=backup-recovery-recover-restore-ocpvirt-vm).

## Troubleshooting
{: #troubleshooting}

For issues related to Data Source Connector installation, registration failures, or pod scheduling, refer to the [Troubleshooting Guide](/docs/backup-recovery?topic=backup-recovery-data-source-connector-iks-roks-troubleshooting).

## Next steps
{: #iks-roks-getting-started-next-steps}

Learn how to [Protect and Recover Kubernetes/OpenShift]([/docs/backup-recovery?group=kubernetesopenshift).
