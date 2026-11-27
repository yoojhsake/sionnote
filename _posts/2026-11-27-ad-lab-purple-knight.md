---
title: "[IAM] Purple Knight로 랩 AD를 진단하고 직접 고쳐 보기"
date: 2026-11-27 23:30:00 +0900
categories: [iam]
phase: AD 보안 실습
seq: 1
tags: [IAM, Active Directory, AD 보안, Purple Knight, 하드닝, FGPP]
excerpt: "랩 도메인을 Purple Knight로 진단하고 서비스, 그룹, 비밀번호 정책, 위임 설정을 고쳐 79%(C-)를 86%(C+)로 올렸다. Exchange 권한과 RC4·LDAP 서명은 영향 확인이 먼저라 남겼다"
toc: true
---

랩 도메인을 Purple Knight로 진단하고 5개 항목을 직접 고쳐서, 79%(C-)였던 점수를 86%(C+)로 올렸습니다. 고치지 않고 남겨 둔 항목도 있는데, 그 판단 기준까지 함께 적었습니다.

## 요약

- 랩 AD(ad.lab.test, DC 1대)를 Purple Knight Community 5.1로 진단함: 79%(C-), 노출 항목 20개
- 서비스·그룹·비밀번호 정책·위임 설정 5개를 조치하고, SMBv1이 꺼져 있는지 확인함
- 재진단 결과 86%(C+), 노출 항목 15개, Critical 0개
- Exchange 권한(ACL)과 RC4·LDAP 서명은 서비스 영향 확인이 먼저라 보류함

| 단계 | 점수 | 노출 항목 |
|---|---|---|
| 첫 진단 | 79% (C-) | 20 |
| 1차 조치 후 | 82% (C) | 17 |
| 2차 조치 후 | 86% (C+) | 15 |


> 근거 표기: 조회 = 이 랩에서 직접 읽은 값 · 문서 = Microsoft Learn. 개인 실습용 도메인(ad.lab.test)의 서버·계정 이름은 그대로 보이고, IP는 회색 상자로 가렸습니다.

---

## 전체 기록

### 1. 실습 환경

| 항목 | 값 |
|---|---|
| DC | lab-out-srv, Windows Server 2022 Standard Evaluation |
| 도메인 | ad.lab.test (DC 1대) |
| 같은 망의 다른 서버 | Exchange, 프록시, 클라이언트 VM |
| 인터넷 | 연결 안 됨 (게이트웨이 없음) |
| 점검 도구 | Purple Knight Community 5.1 |

[![실습 환경 확인]({{ "/assets/images/2026/11/adsec-pk-01-lab-env.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-01-lab-env.jpg" | relative_url }}){:target="_blank"}

서버에 인터넷이 없어서 Purple Knight는 호스트 PC에서 받아 서버 C:\Tools로 옮겼습니다. 인터넷에서 받은 파일이라 실행하면 "Blocked files were detected" 오류가 납니다. Purple Knight 안내대로 차단 표시를 먼저 풀어야 합니다.

```powershell
Get-ChildItem 'C:\Tools' -Recurse | Unblock-File
Start-Process 'C:\Tools\PurpleKnight-Community\PK Community 5.1\PurpleKnight.exe' -WorkingDirectory 'C:\Tools\PurpleKnight-Community\PK Community 5.1'
```

### 2. 진단 실행

라이선스 동의 후 진단 대상(Environment)에서 ad.lab.test를 고릅니다.

[![Environment 단계]({{ "/assets/images/2026/11/adsec-pk-02-pk-environment.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-02-pk-environment.jpg" | relative_url }}){:target="_blank"}

Indicators 단계에서는 6개 분야 152개 점검 항목이 기본으로 선택되어 있습니다. 분야는 AD Delegation, Account Security, AD Infrastructure Security, Group Policy Security, Kerberos Security, Hybrid입니다.

[![Indicators 단계]({{ "/assets/images/2026/11/adsec-pk-03-pk-indicators.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-03-pk-indicators.jpg" | relative_url }}){:target="_blank"}

RUN TESTS를 누르면 분야별 진행률이 표시됩니다. 이 랩에서는 1분이 채 안 걸렸습니다.

[![Progress 단계]({{ "/assets/images/2026/11/adsec-pk-04-pk-progress.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-04-pk-progress.jpg" | relative_url }}){:target="_blank"}

### 3. 첫 진단 결과

점수는 79%(C-)였습니다. 실제 평가된 항목 145개 중 125개가 통과했고, 20개가 노출 항목(IOE)으로 나왔습니다.

[![보고서 개요]({{ "/assets/images/2026/11/adsec-pk-05-pk-overview-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-05-pk-overview-before.jpg" | relative_url }}){:target="_blank"}

[![노출 항목 20개]({{ "/assets/images/2026/11/adsec-pk-06-pk-ioe-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-06-pk-ioe-before.jpg" | relative_url }}){:target="_blank"}

| 심각도 | 항목 | 의미 |
|---|---|---|
| Critical | Domain controller with Print Spooler service remotely accessible | DC의 인쇄 스풀러가 원격에서 접근 가능 |
| Critical | Privileged user with weak password policy | 관리자 계정에 약한 비밀번호 정책 적용 |
| High | Domain Controller supporting RC4 or DES encryption | 약한 Kerberos 암호화 허용 |
| High | LDAP signing not required on DCs | LDAP 서명 미강제 |
| High | Non-privileged principal able to set a service/user principal name | 일반 주체에 SPN·UPN 쓰기 권한 |
| High | Schema Admins not empty | Schema Admins에 상시 구성원 존재 |
| High | Unprotected privileged account can be delegated | 관리자 계정 위임 차단 미설정 |
| Low | Non-privileged user can add computer accounts to the domain | 일반 사용자의 도메인 가입 허용 |

이 밖에 Medium·Low·Info 항목(gMSA 미사용, Protected Users 미사용, 최근 정책·그룹 변경 등)이 더 있습니다.

### 4. 조치

#### 1차 조치: 서비스·그룹·도메인 설정

조치 전 상태부터 확인했습니다.

```powershell
'1) Print Spooler      : ' + (Get-Service Spooler).Status + ' / ' + (Get-Service Spooler).StartType
'2) SMBv1 서버        : ' + (Get-SmbServerConfiguration).EnableSMB1Protocol
'3) Schema Admins 구성원 : ' + ((Get-ADGroupMember 'Schema Admins').SamAccountName -join ', ')
'4) MachineAccountQuota : ' + (Get-ADObject (Get-ADDomain).DistinguishedName -Properties 'ms-DS-MachineAccountQuota').'ms-DS-MachineAccountQuota'
```

[![조치 전 상태]({{ "/assets/images/2026/11/adsec-pk-07-fix1-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-07-fix1-before.jpg" | relative_url }}){:target="_blank"}

```powershell
# DC 인쇄 스풀러 중지 및 사용 안 함
Stop-Service Spooler -Force
Set-Service Spooler -StartupType Disabled

# SMBv1 서버 비활성화 (이 서버는 기본값으로 이미 꺼져 있었음)
Set-SmbServerConfiguration -EnableSMB1Protocol $false -Force

# Schema Admins 상시 구성원 제거
Remove-ADGroupMember 'Schema Admins' -Members Administrator -Confirm:$false

# 일반 사용자의 도메인 가입 허용 개수 0으로
Set-ADDomain ad.lab.test -Replace @{'ms-DS-MachineAccountQuota'=0}
```

[![1차 조치 후 상태]({{ "/assets/images/2026/11/adsec-pk-08-fix1-after.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-08-fix1-after.jpg" | relative_url }}){:target="_blank"}

GUI로 하려면 다음 화면을 쓰면 됩니다.

- **Print Spooler:** 서비스(services.msc). 여러 DC에 적용할 때는 Domain Controllers OU에 연결한 GPO의 컴퓨터 구성 > 정책 > Windows 설정 > 보안 설정 > 시스템 서비스에서 설정합니다.
- **Schema Admins:** Active Directory 사용자 및 컴퓨터 > 그룹 속성 > 구성원 탭
- **MachineAccountQuota:** ADSI 편집 > 도메인 개체 속성 > ms-DS-MachineAccountQuota

조치할 때 확인해 둘 점도 있습니다.

- **Print Spooler:** DC에서 스풀러를 끄면 오래된 인쇄 대기열 개체를 정리하는 기능이 함께 멈춥니다. Microsoft 문서도 이 점을 보안과 맞바꾸는 부분으로 설명합니다.
- **Schema Admins:** 스키마를 바꿔야 할 때만 잠시 넣고, 작업이 끝나면 다시 뺍니다.
- **MachineAccountQuota:** 0으로 바꾸면 일반 사용자는 PC를 도메인에 가입시킬 수 없습니다. 가입 업무는 권한을 위임받은 계정이 맡도록 정해 둬야 합니다.

#### 2차 조치: 특권 계정 비밀번호 정책과 위임 차단

보고서에서 Critical 항목을 열어 보면, Administrator 계정이 도메인 기본 정책(최소 7자)만 적용받고 있다고 나옵니다.

[![약한 비밀번호 정책 상세]({{ "/assets/images/2026/11/adsec-pk-09-pk-weak-password-detail.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-09-pk-weak-password-detail.jpg" | relative_url }}){:target="_blank"}

보고서의 조치 안내대로 세분화된 암호 정책(FGPP)을 만들어 특권 계정에만 강한 정책을 적용했습니다. GUI에서는 Active Directory 관리 센터(dsac.exe) > System > Password Settings Container > 새로 만들기에서 같은 설정을 할 수 있습니다.

```powershell
New-ADFineGrainedPasswordPolicy -Name 'PSO-Privileged' -Precedence 10 `
  -MinPasswordLength 15 -ComplexityEnabled $true -PasswordHistoryCount 24 `
  -MaxPasswordAge '90.00:00:00' -MinPasswordAge '1.00:00:00' `
  -LockoutThreshold 10 -LockoutDuration '00:15:00' -LockoutObservationWindow '00:15:00' `
  -ReversibleEncryptionEnabled $false
Add-ADFineGrainedPasswordPolicySubject 'PSO-Privileged' -Subjects 'Domain Admins','Administrator'

# 관리자 계정이 다른 서비스로 위임되지 않도록 차단
Set-ADUser Administrator -AccountNotDelegated $true
```

[![2차 조치 후 상태]({{ "/assets/images/2026/11/adsec-pk-10-fix2-after.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-10-fix2-after.jpg" | relative_url }}){:target="_blank"}

- FGPP는 전역 보안 그룹이나 사용자에게만 적용됩니다. 그래서 Domain Admins 그룹과 Administrator 계정에 직접 걸었습니다.
- 정책을 바꿔도 기존 비밀번호가 자동으로 바뀌지는 않습니다. 보고서 안내대로 대상 계정은 새 정책에 맞게 비밀번호를 다시 설정해야 합니다.
- 위임 차단은 GUI에서 사용자 속성 > 계정 탭 > "중요한 계정이므로 위임할 수 없음"과 같은 설정입니다.

### 5. 재진단

같은 조건으로 다시 진단했습니다. 점수는 86%(C+), 노출 항목은 15개, Critical은 0개입니다.

[![조치 전 점수]({{ "/assets/images/2026/11/adsec-pk-11-score-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-11-score-before.jpg" | relative_url }}){:target="_blank"}

[![조치 후 점수]({{ "/assets/images/2026/11/adsec-pk-12-score-after.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-12-score-after.jpg" | relative_url }}){:target="_blank"}

[![재진단 노출 항목]({{ "/assets/images/2026/11/adsec-pk-13-pk-ioe-after.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-13-pk-ioe-after.jpg" | relative_url }}){:target="_blank"}

| 조치 | 재진단 결과 |
|---|---|
| Print Spooler 중지·사용 안 함 | Critical 해소. 서비스가 꺼져 있어 원격 확인 항목은 "Indicators failed to run"으로 분류됨 |
| 특권 계정 비밀번호 정책(FGPP) | Critical 해소 |
| 관리자 계정 위임 차단 | High 해소 |
| Schema Admins 비우기 | High 해소 |
| 일반 사용자 도메인 가입 제한 | Low 해소 |
| SMBv1 | 원래 탐지되지 않음 (Windows Server 2022 기본값으로 꺼져 있음) |

Print Spooler 항목은 "통과"가 아니라 "실행 실패"로 바뀌었습니다. 점검 도구가 원격으로 스풀러에 접속해 보는 방식이라, 서비스가 꺼져 있으면 확인 자체를 못 하기 때문입니다. 실제 상태는 서비스 조회(Stopped / Disabled)로 따로 확인했습니다.

### 6. 바로 고치지 않은 것

**Exchange 권한(ACL)**
- "일반 주체가 SPN·UPN을 쓸 수 있음" 항목을 열어 보니 ACE 430개가 탐지됐고, 대부분 Exchange Trusted Subsystem·Exchange Windows Permissions 그룹에 부여된 권한이었습니다.
- 랩에 Exchange 서버가 있어서, 그대로 지우면 Exchange 동작에 영향이 갈 수 있습니다.
- 그래서 보류하고, Exchange 공식 권한 가이드를 확인한 뒤 단계적으로 줄이는 후속 과제로 남겼습니다.

[![Exchange 권한 상세]({{ "/assets/images/2026/11/adsec-pk-14-pk-exchange-acl.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-14-pk-exchange-acl.jpg" | relative_url }}){:target="_blank"}

**RC4·DES 암호화, LDAP 서명**
- 바로 강제하면 오래된 클라이언트나 애플리케이션의 인증이 끊길 수 있습니다.
- 먼저 어떤 대상이 아직 RC4나 서명 없는 LDAP 바인딩을 쓰는지 감사 로그로 확인하고, 그다음 적용하는 순서로 계획했습니다.

### 7. 정리

점수를 올리는 것보다 어떤 항목을 먼저, 어떤 순서로 고칠지 정하는 일이 더 중요했습니다. 계정·그룹·정책처럼 영향 범위를 바로 확인할 수 있는 항목부터 고쳤고, 다른 서비스와 얽힌 권한이나 프로토콜 설정은 영향을 확인한 뒤 적용하는 단계로 나눴습니다.

같은 랩을 PingCastle로 다시 점검한 결과는 [PingCastle로 같은 랩 AD를 다시 점검하고 남은 위험 줄이기]({{ "/iam/ad-lab-pingcastle/" | relative_url }})에 정리했습니다.
