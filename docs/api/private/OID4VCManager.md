---
puppeteer:
    pdf:
        format: A4
        displayHeaderFooter: true
        landscape: false
        scale: 0.8
        margin:
            top: 1.2cm
            right: 1cm
            bottom: 1cm
            left: 1cm
    image:
        quality: 100
        fullPage: false
---

Android OID4VCManager API
==

- Topic: OID4VCManager
- Author: Eunjeong Kim
- Date: 2026-10-30
- Version: v3.0.0

| Version | Date       | Changes                   |
| ------- | ---------- | ------------------------- |
| v3.0.0  | 2026-10-30 | Add OID4VCManager |


<div style="page-break-after: always;"></div>

# Table of Contents
- [APIs](#apis)
    - [1. constructor](#1-constructor)
    - [2. isAnyCredentialsSaved](#2-isanycredentialssaved)
    - [3. addCredential](#3-addcredential)
    - [4. getCredentials](#4-getcredentials)
    - [5. getAllCredentials](#5-getallcredentials)
    - [6. deleteCredentials](#6-deletecredentials)
    - [7. deleteAllCredentials](#7-deleteallcredentials)
- [Value Object](#value-object)
    - [1. OID4VCICredential](#1-oid4vcicredential)

# APIs

`OID4VCManager` stores credentials issued through OpenID4VCI (such as SD-JWT and mdoc) in the form returned by the issuer. It is the OID4VCI counterpart of `VCManager`, which stores OpenDID VCs as `VerifiableCredential` objects. The wallet file is encrypted, and each item's `id` and `format` are stored as plaintext metadata so that items can be distinguished without decryption.

## 1. Constructor

### Description
```
Creates an instance of OID4VCManager to manage the issued-credential wallet.
```

### Declaration

```java
OID4VCManager(String fileName, Context context);
```

### Parameters

| Parameter | Type | Description | **M/O** | **Remarks** |
|-----------|------|-------------|---------|-------------|
| fileName | String | File name | M | The file name to save the wallet in OID4VCManager |
| context | Context | Context | M | |

### Returns

| Type | Description | **M/O** | **Remarks** |
|------|-------------|---------|-------------|
| OID4VCManager | OID4VCManager object | M | |

### Usage
```java
OID4VCManager oid4vcManager = new OID4VCManager("MyWallet", this);
```

<br>

## 2. isAnyCredentialsSaved

### Description
```
Check if there is at least one saved credential. (Verify the existence of the wallet file)
```

### Declaration

```java
boolean isAnyCredentialsSaved()
```

### Parameters

n/a

### Returns

| Type | Description | **M/O** | **Remarks** |
|------|-------------|---------|-------------|
| boolean | Presence of saved OID4VC | M |  |

### Usage
```java
OID4VCManager oid4vcManager = new OID4VCManager("MyWallet", this);
if(oid4vcManager.isAnyCredentialsSaved()) {
    oid4vcManager.deleteAllCredentials();
}
```

<br>

## 3. addCredential

### Description
```
Store an issued credential in the wallet.
```

### Declaration

```java
void addCredential(OID4VCICredential credential) throws WalletCoreException, UtilityException
```

### Parameters

| Parameter | Type | Description | **M/O** | **Remarks** |
|-----------|------|-------------|---------|-------------|
| credential | OID4VCICredential | Issued OID4VC credential | M | [OID4VCICredential](#1-oid4vcicredential) |

### Returns

void

### Usage
```java
OID4VCManager oid4vcManager = new OID4VCManager("MyWallet", this);
oid4vcManager.addCredential(credential);
```

<br>

## 4. getCredentials

### Description
```
Returns all issued credentials from the wallet that match the identifiers.
```

### Declaration

```java
List<OID4VCICredential> getCredentials(List<String> identifiers) throws WalletCoreException, UtilityException
```

### Parameters

| Parameter | Type | Description | **M/O** | **Remarks** |
|-----------|------|-------------|---------|-------------|
| identifiers | List&lt;String&gt; | List of OID4VC IDs to retrieve. Must be non-empty without duplicates | M |  |

### Returns

| Type | Description | **M/O** | **Remarks** |
|------|-------------|---------|-------------|
| List&lt;OID4VCICredential&gt; | List of OID4VCs that match the IDs | M | [OID4VCICredential](#1-oid4vcicredential) |

### Usage
```java
OID4VCManager oid4vcManager = new OID4VCManager("MyWallet", this);
List<OID4VCICredential> credentials = oid4vcManager.getCredentials(List.of("credentialId"));
```

<br>

## 5. getAllCredentials

### Description
```
Returns all issued credentials stored in the wallet.
```

### Declaration

```java
List<OID4VCICredential> getAllCredentials() throws WalletCoreException, UtilityException
```

### Parameters

n/a

### Returns

| Type | Description | **M/O** | **Remarks** |
|------|-------------|---------|-------------|
| List&lt;OID4VCICredential&gt; | List of stored OID4VCs | M | [OID4VCICredential](#1-oid4vcicredential) |

### Usage
```java
OID4VCManager oid4vcManager = new OID4VCManager("MyWallet", this);
List<OID4VCICredential> credentials = oid4vcManager.getAllCredentials();
```

<br>

## 6. deleteCredentials

### Description
```
Deletes all issued credentials in the wallet that match the identifiers.
```

### Declaration

```java
void deleteCredentials(List<String> identifiers) throws WalletCoreException, UtilityException
```

### Parameters

| Parameter | Type | Description | **M/O** | **Remarks** |
|-----------|------|-------------|---------|-------------|
| identifiers | List&lt;String&gt; | List of OID4VC IDs to delete. Must be non-empty without duplicates | M |  |

### Returns

void

### Usage
```java
OID4VCManager oid4vcManager = new OID4VCManager("MyWallet", this);
oid4vcManager.deleteCredentials(List.of("credentialId"));
```

<br>

## 7. deleteAllCredentials

### Description
```
Deletes the wallet where the issued credentials are stored.
```

### Declaration

```java
void deleteAllCredentials() throws WalletCoreException
```

### Parameters

n/a

### Returns

void

### Usage
```java
OID4VCManager oid4vcManager = new OID4VCManager("MyWallet", this);
oid4vcManager.deleteAllCredentials();
```

<br>

# Value Object

## 1. OID4VCICredential

### Description
```
A credential issued through OpenID4VCI, stored as-is with the metadata needed to identify and re-match it.
```

### Declaration

```java
public class OID4VCICredential extends BaseObject {
    String id;
    String format;
    String credentialConfigurationId;
    String credentialIdentifier;
    String credential;
    String kid;
}
```

### Property

| Name | Type | Description | **M/O** | **Remarks** |
|------|------|-------------|---------|-------------|
| id | String | ID of the stored credential | M | |
| format | String | Credential format value | M | |
| credentialConfigurationId | String | Credential configuration identifier in the issuer metadata | M | |
| credentialIdentifier | String | Credential identifier | O | |
| credential | String | Issued credential string | M | |
| kid | String | Holder key ID used for the proof | M | |
