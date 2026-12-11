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

- 주제: OID4VCManager
- 작성: 김은정
- 일자: 2026-10-30
- 버전: v3.0.0

| 버전   | 일자       | 변경 내용                 |
| ------ | ---------- | -------------------------|
| v3.0.0 | 2026-10-30 | OID4VCManager 추가 |


<div style="page-break-after: always;"></div>

# 목차
- [APIs](#api-목록)
    - [1. constructor](#1-constructor)
    - [2. isAnyCredentialsSaved](#2-isanycredentialssaved)
    - [3. addCredential](#3-addcredential)
    - [4. getCredentials](#4-getcredentials)
    - [5. getAllCredentials](#5-getallcredentials)
    - [6. deleteCredentials](#6-deletecredentials)
    - [7. deleteAllCredentials](#7-deleteallcredentials)
- [Value Object](#value-object)
    - [1. OID4VCICredential](#1-oid4vcicredential)

# API 목록

`OID4VCManager`는 OpenID4VCI로 발급받은 크리덴셜(SD-JWT, mdoc 등)을 발급자가 준 형태 그대로 저장한다. OpenDID VC `VerifiableCredential`을 저장하는 `VCManager`의 OID4VCI 대응이다. 지갑 파일은 암호화되며, 각 항목의 `id`와 `format`은 복호화 없이 구분할 수 있도록 평문 메타에 둔다.

## 1. Constructor

### Description
```
발급 크리덴셜 지갑을 관리하는 OID4VCManager 인스턴스를 생성한다.
```

### Declaration

```java
OID4VCManager(String fileName, Context context);
```

### Parameters

| Parameter | Type | Description | **M/O** | **비고** |
|-----------|------|-------------|---------|-------------|
| fileName | String | 파일명 | M | OID4VCManager에서 저장할 월렛의 파일명 |
| context | Context | Context | M | |

### Returns

| Type | Description | **M/O** | **비고** |
|------|-------------|---------|-------------|
| OID4VCManager | OID4VCManager 객체 | M | |

### Usage
```java
OID4VCManager oid4vcManager = new OID4VCManager("MyWallet", this);
```

<br>

## 2. isAnyCredentialsSaved

### Description
```
저장된 크리덴셜이 하나 이상 있는지 확인한다. (지갑 파일 존재 여부 확인)
```

### Declaration

```java
boolean isAnyCredentialsSaved()
```

### Parameters

n/a

### Returns

| Type | Description | **M/O** | **비고** |
|------|-------------|---------|-------------|
| boolean | 저장된 OID4VC 존재 여부 | M |  |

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
발급받은 크리덴셜을 지갑에 저장한다.
```

### Declaration

```java
void addCredential(OID4VCICredential credential) throws WalletCoreException, UtilityException
```

### Parameters

| Parameter | Type | Description | **M/O** | **비고** |
|-----------|------|-------------|---------|-------------|
| credential | OID4VCICredential | 발급받은 OID4VC credential | M | [OID4VCICredential](#1-oid4vcicredential) |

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
식별자와 일치하는 발급 크리덴셜을 지갑에서 모두 반환한다.
```

### Declaration

```java
List<OID4VCICredential> getCredentials(List<String> identifiers) throws WalletCoreException, UtilityException
```

### Parameters

| Parameter | Type | Description | **M/O** | **비고** |
|-----------|------|-------------|---------|-------------|
| identifiers | List&lt;String&gt; | 조회할 OID4VC ID 목록. 비어 있지 않고 중복이 없어야 한다 | M |  |

### Returns

| Type | Description | **M/O** | **비고** |
|------|-------------|---------|-------------|
| List&lt;OID4VCICredential&gt; | ID에 해당하는 OID4VC 목록 | M | [OID4VCICredential](#1-oid4vcicredential) |

### Usage
```java
OID4VCManager oid4vcManager = new OID4VCManager("MyWallet", this);
List<OID4VCICredential> credentials = oid4vcManager.getCredentials(List.of("credentialId"));
```

<br>

## 5. getAllCredentials

### Description
```
지갑에 저장된 발급 크리덴셜을 모두 반환한다.
```

### Declaration

```java
List<OID4VCICredential> getAllCredentials() throws WalletCoreException, UtilityException
```

### Parameters

n/a

### Returns

| Type | Description | **M/O** | **비고** |
|------|-------------|---------|-------------|
| List&lt;OID4VCICredential&gt; | 저장된 OID4VC 목록 | M | [OID4VCICredential](#1-oid4vcicredential) |

### Usage
```java
OID4VCManager oid4vcManager = new OID4VCManager("MyWallet", this);
List<OID4VCICredential> credentials = oid4vcManager.getAllCredentials();
```

<br>

## 6. deleteCredentials

### Description
```
식별자와 일치하는 발급 크리덴셜을 지갑에서 모두 삭제한다.
```

### Declaration

```java
void deleteCredentials(List<String> identifiers) throws WalletCoreException, UtilityException
```

### Parameters

| Parameter | Type | Description | **M/O** | **비고** |
|-----------|------|-------------|---------|-------------|
| identifiers | List&lt;String&gt; | 삭제할 OID4VC ID 목록. 비어 있지 않고 중복이 없어야 한다 | M |  |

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
발급 크리덴셜이 저장된 지갑을 삭제한다.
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
OpenID4VCI로 발급받은 크리덴셜. 식별과 재매칭에 필요한 메타데이터와 함께 원본 그대로 저장한다.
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

| Name | Type | Description | **M/O** | **비고** |
|------|------|-------------|---------|-------------|
| id | String | 저장된 credential 의 ID | M | |
| format | String | credential 형식 값 | M | |
| credentialConfigurationId | String | 발급자 메타데이터의 credential configuration 식별자 | M | |
| credentialIdentifier | String | credential 식별자 | O | |
| credential | String | 발급받은 credential 문자열 | M | |
| kid | String | proof 서명에 사용한 holder 키 ID | M | |
