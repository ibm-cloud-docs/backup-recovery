---

copyright:
  years: 2024, 2026

lastupdated: "2026-12-11"


keywords: updates, releases, news, backup and recovery

subcollection: backup-recovery

content-type: release-note

---

{{site.data.keyword.attribute-definition-list}}

# Release notes for Backup and Recovery
{: #updates}

News on the latest releases from IBM's Backup and Recovery provide the updates that you need on all things that are related to Backup and Recovery.
{: shortdesc}



## 5 October 2026
{: #baas-Oct0526}
{: release-note}

Release update
:  {{site.data.keyword.baas_full_notm}} includes the following improvements for Kubernetes and OpenShift workloads on IKS/ROKS, database workloads, and storage targets:

:  **Granular cluster-scoped resource recovery**: You can now back up and recover specific cluster-scoped Kubernetes resource types (for example, ClusterRoles, StorageClasses) independently from namespace-scoped resources.

:  **Restore hooks**: Pre-recovery and post-recovery hooks are now supported for namespace recoveries, aligned with Velero/OADP-Velero hook semantics.

:  **Automatic component image upgrades**: Velero, DataMover, and the DataProtect plug-in can now be upgraded automatically by the service. Configure the upgrade mode (`kAlwaysAllow`, `kAlwaysAsk`, or `kManual`) when registering or updating a Kubernetes source.

:  **Restore resource filter plugin**: A new ConfigMap-driven plugin lets you exclude specific resource types (for example, LoadBalancer Services) from a namespace restore without modifying the source configuration.

:  **Restoring over existing namespaces — important behavior change**: When recovering a namespace that already exists in the target cluster, {{site.data.keyword.baas_full_notm}} can now write backed-up volume data into PersistentVolumeClaims (PVCs) that are already present. Files with matching names are **overwritten** with backed-up content; files not in the backup are left in place. **If live applications are actively using these PVCs, the running workload can be corrupted.** Stop or scale down all workloads that own the affected PVCs before initiating recovery, or recover to a renamed namespace instead. For more information, see [Restoring data into existing PersistentVolumeClaims](/docs/backup-recovery?topic=backup-recovery-recovering-restoring-backup#recovering-existing-pvc-data).





:  **Red Hat OpenShift Virtualization enhancements**: Recovery validation, File Level Recovery (browse and download) for RHOV VMs on ROKS with ODF, retry behavior correction, and more space-efficient ODF restore behavior.


## 24 July 2026
{: #baas-July2426}
{: release-note}

Support availability update
:  The Connector Agent is now available for use in all regions.

## 26 June 2026
{: #baas-June2626}
{: release-note}

Release update
:  OpenShift Virtualization VM protection and recovery

:  {{site.data.keyword.baas_full_notm}} now supports protecting and recovering Red Hat OpenShift Virtualization virtual machines (VMs) that run on Red Hat OpenShift on IBM Cloud (ROKS). You can protect all VMs in a namespace or select specific VMs by name or label. Backed-up VMs can be restored to the original ROKS cluster or to a different registered ROKS cluster. When a VM is selected for restore, its associated DataVolumes and PVCs are restored together with the VM. For more information, see [Protecting OpenShift Virtualization VMs and scheduling a backup](/docs/backup-recovery?topic=backup-recovery-protecting-namespace-ocpvirt-vm) and [Recover OpenShift Virtualization VMs](/docs/backup-recovery?topic=backup-recovery-recover-restore-ocpvirt-vm).


## 26 June 2026
{: #baas-June2626}
{: release-note}

Release update
:  The Connector Agent enables direct connectivity between your data sources and the backup cluster, which provides an alternative to the Data Source Connector for certain workloads.

: The Connector Agent is a lightweight software component that runs on your source host and establishes a direct connection to the IBM Cloud Backup and Recovery cluster. This architecture is particularly useful for Oracle RAC environments and other scenarios where direct agent-to-cluster communication is preferred. For more information, see the tutorials on [Set up and register a Connector Agent](/docs/backup-recovery?topic=backup-recovery-connector-agent-setup-tutorial).




## 17 April 2026
{: #baas-April1726}
{: release-note}

Release update
:  {{site.data.keyword.cloud_notm}} Backup and Recovery is now generally available in multiple regions for [Kubernetes/OpenShift](/docs/backup-recovery?group=kubernetesopenshift) customers. For more information, see [Workload Availability](/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery#baas-compare-workload-availability) and [Regions](/docs/backup-recovery?topic=backup-recovery-service-availability&interface=cli#service-availability-region).

## 06 April 2026
{: #baas-April0626}
{: release-note}

Release update
:  {{site.data.keyword.cloud_notm}} Backup and Recovery supports Db2 {{site.data.keyword.cloud_notm}} VSI adapter with Entity Hierarchy (EH). In this release, the {{site.data.keyword.baas_full_notm}} service can protect Db2 workloads that use the {{site.data.keyword.cloud_notm}} VSI adapter. This enhancement enables backup and restore of either the entire Db2 instance, or selected individual databases through integration with {{site.data.keyword.cloud_notm}} VSI.  To complete the protection workflow, users need an {{site.data.keyword.cloud_notm}} VSI cluster, an active Rigel connection, and the respective Db2 virtual machines.  See [Requirements for registering your Db2 database on an {{site.data.keyword.cloud_notm}} VSI cluster](/docs/backup-recovery?topic=backup-recovery-db2_requirements) for more information.


## 12 December 2025
{: #baas-Dec1225}
{: release-note}

Release update
:  {{site.data.keyword.cloud_notm}} Backup and Recovery supports [Context-based restrictions](/docs/backup-recovery?topic=backup-recovery-cbr) and provides a [Backup and Recovery Manager](/docs/backup-recovery?group=backup-and-recovery-manager) for centralized monitoring, reporting, and alerts, enabling you to manage all your backup and recovery instances through a single, intuitive user interface.

## 30 September 2025
{: #baas-Sep3025}
{: release-note}

Release update
:  {{site.data.keyword.cloud_notm}} Backup and Recovery is now generally available in multiple regions and workloads for customers. For more information, see [Workload Availability](/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery#baas-compare-workload-availability) and [Regions](/docs/backup-recovery?topic=backup-recovery-service-availability&interface=cli#service-availability-region).


## 26 September 2025
{: #baas-Sep2625}
{: release-note}

Release update
:  {{site.data.keyword.cloud_notm}} Backup and Recovery allows you to register your Oracle servers and protect your databases.

## 15 September 2025
{: #baas-Sep1525}
{: release-note}

Support availability update
:  {{site.data.keyword.cloud_notm}} Backup and Recovery is now available in Toronto (ca-tor), São Paulo (br-sao), Osako (jp-osa) and Sydney (au-syd) regions for customers. For more information, see [Regions](/docs/backup-recovery?topic=backup-recovery-service-availability&interface=cli#service-availability-region).

## 20 August 2025
{: #baas-Aug2025}
{: release-note}

Support availability update
:  {{site.data.keyword.cloud_notm}} Backup and Recovery is now available in the Madrid (eu-es) region for customers. For more information, see [Regions](/docs/backup-recovery?topic=backup-recovery-service-availability&interface=cli#service-availability-region).

## 09 July 2025
{: #baas-July0925}
{: release-note}

Support availability update
:  {{site.data.keyword.cloud_notm}} Backup and Recovery is now available in Washington DC (us-east), Dallas (us-south), Frankfurt (eu-de), London (eu-gb), and Tokyo (jp-tok) regions for allow-listed customers. For more information, see [Regions](/docs/backup-recovery?topic=backup-recovery-service-availability&interface=cli#service-availability-region).

## 24 June 2025
{: #baas-Jun2425}
{: release-note}

Release update
:  {{site.data.keyword.cloud_notm}} Backup and Recovery provides a simple workflow to back up your SAP HANA databases.

## 26 March 2025
{: #baas-Mar2625}
{: release-note}

Release update
:  Protect VMware and VPC VSI Files, Folders and MSSQL DB using {{site.data.keyword.baas_full_notm}}.
This managed Backup and Recovery solution for VMware and VPC VSI assists in protection against data loss, corruption, accidental deletions and ransomware attacks.

## 23 October 2024
{: #baas-Oct0124}
{: release-note}

Introducing {{site.data.keyword.baas_full}}
:  Backup, monitor, and restore your resources using an IBM-managed backup service. The Backup and Recovery landing page helps you get started with various back up solutions. You can choose to back up either application-consistent workloads or specific infrastructure services. When you select an option on the landing page, you’ll see the relevant backup service appear for those services.
