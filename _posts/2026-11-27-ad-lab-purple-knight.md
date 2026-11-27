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

랩 도메인을 Purple Knight로 진단하고 5개 항목을 직접 고쳐서, 79%(C-)였던 점수를 86%(C+)로 올렸습니다. 고치지 않고 남겨 둔 항목도 있어서, 무엇을 먼저 어떤 방식으로 고칠지 정한 운영 관점의 기준을 따로 정리했습니다.

## 요약

- 랩 AD(ad.lab.test, DC 1대)를 Purple Knight Community 5.1로 진단함: 79%(C-), 노출 항목 20개
- 서비스·그룹·비밀번호 정책·위임 설정 5개를 조치하고, SMBv1이 꺼져 있는지 확인함
- 재진단 결과 86%(C+), 노출 항목 15개, Critical 0개
- Exchange 권한(ACL)과 RC4·LDAP 서명은 사용 현황 확인이 먼저라 보류함
- 조치 순서는 심각도만으로 정하지 않음. Tier 0 영향, 변경 영향 범위, 되돌릴 수 있는지, 사용 현황을 미리 볼 수 있는지를 보고 네 갈래(바로 조치 / 확인 후 단계 적용 / 구성 과제 / 별도 승인)로 나눔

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

- **Print Spooler:** DC에서 스풀러를 끄면 오래된 인쇄 대기열 개체를 정리하는 기능(print pruning)이 함께 멈춥니다. Microsoft 문서도 이 점을 보안과 맞바꾸는 부분으로 설명하고, 오래된 대기열 개체는 주기적으로 따로 정리하라고 안내합니다(문서).
- **Schema Admins:** 스키마를 바꿔야 할 때만 잠시 넣고, 작업이 끝나면 다시 뺍니다(문서).
- **MachineAccountQuota:** 기본값은 10이라 인증된 사용자 누구나 PC 10대까지 도메인에 가입시킬 수 있습니다(문서). 0으로 바꾸면 일반 사용자는 가입시킬 수 없으므로, 가입 업무는 권한을 위임받은 계정이 맡도록 정해 둬야 합니다.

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

- FGPP는 전역 보안 그룹이나 사용자에게만 적용됩니다(문서). 그래서 Domain Admins 그룹과 Administrator 계정에 직접 걸었습니다.
- 정책을 바꿔도 기존 비밀번호가 자동으로 바뀌지는 않습니다. 보고서 안내대로 대상 계정은 새 정책에 맞게 비밀번호를 다시 설정해야 합니다.
- 위임 차단은 GUI에서 사용자 속성 > 계정 탭 > "중요한 계정이므로 위임할 수 없음"과 같은 설정입니다. 로그온이나 권한에는 영향이 없고 Kerberos 위임에만 적용되므로, 위임이 필요한 계정이 아닌지만 확인하면 됩니다(문서).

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
- "일반 주체가 SPN·UPN을 쓸 수 있음" 항목을 열어 보니 ACE 430개가 탐지됐고, 대부분 Exchange Trusted Subsystem·Exchange Windows Permissions 그룹에 부여된 권한이었습니다(조회).
- 랩에 Exchange 서버가 있어서, 그대로 지우면 Exchange 동작에 영향이 갈 수 있습니다.
- 그래서 보류하고, Exchange 공식 권한 가이드를 확인한 뒤 단계적으로 줄이는 후속 과제로 남겼습니다.

[![Exchange 권한 상세]({{ "/assets/images/2026/11/adsec-pk-14-pk-exchange-acl.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-14-pk-exchange-acl.jpg" | relative_url }}){:target="_blank"}

**RC4·DES 암호화, LDAP 서명**
- 바로 강제하면 오래된 클라이언트나 애플리케이션의 인증이 끊길 수 있습니다.
- 그래서 어떤 대상이 아직 RC4나 서명 없는 LDAP 바인딩을 쓰는지 먼저 확인하고, 그다음 적용하는 순서로 계획했습니다. 확인 방법은 다음과 같습니다(문서).

| 항목 | 확인 방법 |
|---|---|
| RC4 | DC 보안 로그의 Kerberos 이벤트 4768(TGT)·4769(서비스 티켓)에서 티켓·세션 암호화 형식을 보고 RC4를 쓰는 계정과 장치를 찾음 |
| LDAP 서명 | Directory Service 로그의 이벤트 2887(24시간 요약)로 서명 없는 바인딩이 있는지 확인. 진단 로깅(16 LDAP Interface Events = 2)을 켜면 이벤트 2889에 클라이언트 IP와 계정이 남음 |

이 랩에서는 아직 확인 기간을 두지 않았기 때문에 강제 설정은 하지 않았습니다.

### 7. 운영 관점에서 정한 조치 기준

진단 도구는 위험한 설정을 찾아 주지만, 무엇부터 어떤 방식으로 바꿀지는 운영하는 쪽이 정해야 합니다. 이번 실습에서 조치 순서를 정할 때 쓴 기준을 정리했습니다.

#### 심각도와 조치 순서는 다르다

Critical·High 같은 심각도는 "악용되면 얼마나 위험한가"를 나타냅니다. 실제 조치 순서는 여기에 네 가지를 더 보고 정했습니다.

| 질문 | 보는 이유 |
|---|---|
| Tier 0에 닿는가 | DC, AD CS, AD FS, 특권 계정·그룹은 하나만 뚫려도 도메인 전체가 위험합니다. Microsoft 티어 모델도 이 자산들을 Tier 0으로 묶고, 가능한 한 작게 유지하라고 안내합니다(문서). |
| 바꾸면 누가 영향을 받는가 | 계정 몇 개만 바뀌는 변경과, 전체 클라이언트·애플리케이션의 인증 방식이 바뀌는 변경은 준비가 다릅니다. |
| 되돌릴 수 있는가 | 서비스 시작 유형이나 그룹 구성원처럼 바로 원복되는 설정과, AD 휴지통처럼 켜면 끌 수 없는 설정은 승인 수준이 달라야 합니다. |
| 사용 현황을 미리 볼 수 있는가 | RC4, LDAP 서명, NTLMv1은 이벤트 로그로 사용처를 먼저 확인할 수 있습니다. 확인할 수단이 있으면 확인부터 합니다. |

#### 네 갈래로 나눈 조치 방식

| 분류 | 기준 | 해당 항목 |
|---|---|---|
| ① 바로 조치 | Tier 0 위험을 직접 줄이고, 영향 범위가 좁고, 바로 되돌릴 수 있음 | Print Spooler, Schema Admins, 특권 계정 FGPP, 관리자 위임 차단, 도메인 가입 제한 / 다음 글의 DC 고급 감사 정책 |
| ② 확인 후 단계 적용 | 위험은 크지만 인증 방식이나 사용자 동작이 바뀌어, 어디가 끊길지 미리 확인해야 함 | RC4·DES, LDAP 서명, Exchange 권한(ACL) / 다음 글의 NTLMv1, 최소 암호 길이, AES 미지원 서비스 계정 |
| ③ 구성 과제 | 설정 하나로 끝나지 않고 새 구성·배포가 필요함 | 다음 글의 LAPS, DC 이중화 |
| ④ 별도 승인 | 위험도와 관계없이 되돌릴 수 없음 | 다음 글의 AD 휴지통 |

① 항목은 되돌리는 방법을 먼저 정해 두고 적용했습니다.

| 조치 | 되돌리는 방법 |
|---|---|
| Print Spooler 중지 | 시작 유형을 자동으로 바꾸고 서비스 시작 |
| Schema Admins 비우기 | 스키마 변경 작업 때만 구성원을 넣고, 끝나면 다시 제거 |
| 특권 계정 FGPP | PSO 적용 대상에서 빼거나 PSO 삭제 |
| 관리자 위임 차단 | 계정 옵션 해제 |
| 도메인 가입 제한 | ms-DS-MachineAccountQuota를 이전 값으로 복원 |

② 항목은 감사 설정 → 사용처 확인 → 대상 시스템 설정 변경이나 예외 정리 → 일부 대상에 먼저 적용 → 실패 이벤트 확인 → 전체 적용 → 재진단 순서로 진행합니다. RC4, LDAP 서명, NTLMv1에 대한 Microsoft 문서도 모두 사용 현황을 먼저 감사하고, 대상을 정리한 뒤 강제하라고 안내합니다(문서).

#### Critical이면 무조건 바로 고치나

이번 실습의 Critical 2개(Print Spooler, 특권 계정 비밀번호 정책)는 둘 다 ①에 해당해 바로 고쳤습니다. 다만 Critical을 "지금 당장 적용하라"는 뜻으로 보지는 않았습니다.

- Critical은 가장 먼저 검토하고 처리 기한을 짧게 잡는 대상입니다.
- 바로 바꾸면 서비스가 끊길 수 있는 항목이라면, 위험을 줄이는 보완 통제(접근 범위 제한, 모니터링 강화 등)를 먼저 걸고 본 조치 일정을 잡습니다.
- 반대로 Low라도 영향이 거의 없는 항목(도메인 가입 제한)은 같은 작업 때 함께 처리했습니다.
- 보류한 항목은 사유, 보완 통제, 다음 확인 시점을 함께 기록합니다. 기록 없이 미뤄 둔 항목은 방치한 것과 구분되지 않기 때문입니다.

### 8. 정리

점수를 올리는 것보다 어떤 항목을 먼저, 어떤 방식으로 고칠지 정하는 일이 더 중요했습니다. Tier 0에 직접 닿고 바로 되돌릴 수 있는 항목은 바로 고쳤고, 다른 서비스와 얽힌 권한이나 인증 프로토콜 설정은 사용 현황을 확인한 뒤 적용하는 단계로 나눴습니다.

같은 랩을 PingCastle로 다시 점검하고 이 기준을 남은 항목에 적용한 결과는 [PingCastle로 같은 랩 AD를 다시 점검하고 남은 위험 줄이기]({{ "/iam/ad-lab-pingcastle/" | relative_url }})에 정리했습니다.

### 근거 자료

<details markdown="1">
<summary>근거 자료 펼쳐 보기 (10건)</summary>

- **조회**: 진단 점수와 노출 항목 수(79%·20개 → 82%·17개 → 86%·15개), Critical 0개, Exchange 관련 ACE 430개
    - 출처: lab-out-srv (Purple Knight Community 5.1 보고서)
- **조회**: 조치 전후 Print Spooler 상태, SMBv1, Schema Admins 구성원, MachineAccountQuota, FGPP 적용, 위임 차단
    - 출처: lab-out-srv (PowerShell)
- **문서**: Tier 0 자산 범위와 Tier 0을 작게 유지하라는 원칙
    - 출처: [Tier model for Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/tier-model)
- **문서**: DC Print Spooler 비활성화 권고와 print pruning 맞바꿈
    - 출처: [Identity infrastructure security assessments](https://learn.microsoft.com/en-us/defender-for-identity/security-posture-assessments/identity-infrastructure#disable-print-spooler-service-on-domain-controllers)
- **문서**: Schema Admins는 스키마 변경 때만 구성원을 둠
    - 출처: [Remove all the members from the Schema Admins group](https://learn.microsoft.com/en-us/services-hub/microsoft-engage-center/health/remediation-steps-ad/remove-all-members-from-the-schema-admins-group-unless-you-are-actively-changing-the-schema)
- **문서**: FGPP는 전역 보안 그룹과 사용자에게만 적용
    - 출처: [Configure fine grained password policies for AD DS](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/adac/fine-grained-password-policies)
- **문서**: 위임 차단은 로그온·권한에 영향 없이 Kerberos 위임에만 적용
    - 출처: [Account security posture assessments](https://learn.microsoft.com/en-us/defender-for-identity/security-posture-assessments/accounts#ensure-privileged-accounts-are-not-delegated)
- **문서**: MachineAccountQuota 기본값 10
    - 출처: [Default limit to number of workstations a user can join to the domain](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/default-workstation-numbers-join-domain)
- **문서**: RC4 사용 현황 확인(이벤트 4768·4769)과 감사 → 정리 → 비활성화 순서
    - 출처: [Detect and remediate RC4 usage in Kerberos](https://learn.microsoft.com/en-us/windows-server/security/kerberos/detect-remediate-rc4-kerberos)
- **문서**: 서명 없는 LDAP 바인딩 확인(이벤트 2887·2889)과 클라이언트 정리 후 강제
    - 출처: [Configure LDAP signing by using Group Policy for AD DS](https://learn.microsoft.com/en-us/windows-server/identity/manage-ldap-signing-group-policy)

</details>
