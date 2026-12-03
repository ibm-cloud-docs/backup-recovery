---

copyright:
  years: 2024, 2026
lastupdated: "2026-12-03"

keywords: encryption, security, sse-c, key protect, {{site.data.keyword.hscrypto}}

subcollection: backup-recovery

---

{{site.data.keyword.attribute-definition-list}}

# Encrypting your data
{: #encrypting_your_data}

{{site.data.keyword.cos_full}} provides several options to encrypt your data.
{: shortdesc}

By default, all objects that are stored in {{site.data.keyword.baas_full_notm}} are encrypted by using randomly generated keys and an all-or-nothing-transform (AONT). AONT is an internal data protection technique that prevents partial data reconstruction. While this default encryption model provides at-rest security, some workloads need full control over the data encryption keys used. You can manage your keys manually on a per-object basis by providing your own encryption keys - referred to as [Server-Side Encryption with Customer-Provided Keys (SSE-C)](/docs/cloud-object-storage?topic=cloud-object-storage-sse-c).

With {{site.data.keyword.cos_short}}, you can also use the integration with {{site.data.keyword.keymanagementservicelong}} to encrypt your {{site.data.keyword.cos_full}} buckets with your own root keys.

{{site.data.keyword.hscrypto}} is reaching end of life. Do not use {{site.data.keyword.hscrypto}} to encrypt your {{site.data.keyword.baas_full_notm}} data. Use {{site.data.keyword.keymanagementservicelong}} instead. If you specify an {{site.data.keyword.hscrypto}} root key when you create an instance, provisioning might fail with an error.
{: important}

## Choosing the Right Encryption Model
{: #choose-right-encryption}

[{{site.data.keyword.keymanagementservicefull}}](/docs/key-protect?topic=key-protect-about) helps you provision encrypted keys for apps across {{site.data.keyword.cloud}} services. As you manage the lifecycle of your keys, you can benefit from knowing that your keys are secured by FIPS 140-2 Level 3 certified cloud-based hardware security modules (HSMs) that protect against the theft of information.

To use {{site.data.keyword.keymanagementservicelong}}, see [Server-Side Encryption with IBM Key Protect (SSE-KP)](/docs/backup-recovery?topic=backup-recovery-kp).
