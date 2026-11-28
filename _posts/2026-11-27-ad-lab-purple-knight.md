---
title: "[IAM] Purple Knight로 랩 AD를 진단하고 직접 고쳐 보기"
date: 2026-11-27 23:30:00 +0900
categories: [iam]
phase: AD 보안 실습
seq: 1
tags: [IAM, Active Directory, AD 보안, Purple Knight, 하드닝, FGPP]
excerpt: "내 랩 도메인을 Purple Knight로 진단하고 5개 항목을 고쳐 79%(C-)를 86%(C+)로 올렸다. Exchange 권한과 RC4·LDAP 서명은 사용 현황 확인이 먼저라 남기고, 조치 순서를 정하는 기준을 세웠다"
toc: true
---

제 랩 도메인을 Purple Knight로 진단하고 5개 항목을 직접 고쳐 79%(C-)를 86%(C+)로 올렸습니다. 바로 고치지 않은 항목도 있어서, 무엇을 먼저 어떤 방식으로 고칠지 기준을 함께 정리했습니다.

## 요약

- 첫 진단은 79%(C-), 노출 항목 20개였습니다.
- 서비스·그룹·비밀번호 정책·위임 설정 5개를 고쳐 86%(C+), 노출 항목 15개, Critical 0개가 됐습니다.
- Exchange 권한(ACL)과 RC4·LDAP 서명은 사용 현황을 먼저 확인해야 해서 남겼습니다.
- 조치 순서는 심각도만으로 정하지 않았습니다. Tier 0 영향, 변경 영향 범위, 되돌릴 수 있는지, 사용 현황 확인 수단을 보고 네 갈래로 나눴습니다.

| 단계 | 점수 | 노출 항목 |
|---|---|---|
| 첫 진단 | 79% (C-) | 20 |
| 1차 조치 후 | 82% (C) | 17 |
| 2차 조치 후 | 86% (C+) | 15 |

> 근거 표기: 조회 = 제 랩에서 직접 확인 · 문서 = Microsoft Learn. 실습 도메인(ad.lab.test)의 서버·계정 이름은 그대로 두고, IP는 회색 상자로 가렸습니다.

---

## 전체 기록

### 1. 실습 환경과 실행

제 랩은 DC 1대(lab-out-srv, Windows Server 2022)로 된 ad.lab.test 도메인이고, 같은 망에 Exchange·프록시·클라이언트 VM이 있습니다. 서버에 인터넷이 없어서 Purple Knight Community 5.1은 호스트 PC에서 받아 옮겼습니다. 인터넷에서 받은 파일이라 차단 표시를 먼저 풀어야 실행됩니다.

```powershell
Get-ChildItem 'C:\Tools' -Recurse | Unblock-File
Start-Process 'C:\Tools\PurpleKnight-Community\PK Community 5.1\PurpleKnight.exe' -WorkingDirectory 'C:\Tools\PurpleKnight-Community\PK Community 5.1'
```

<details markdown="1">
<summary>실습 환경과 실행 화면 (캡처 4장)</summary>

[![실습 환경 확인]({{ "/assets/images/2026/11/adsec-pk-01-lab-env.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-01-lab-env.jpg" | relative_url }}){:target="_blank"}

진단 대상(Environment)에서 ad.lab.test를 골랐습니다.

[![Environment 단계]({{ "/assets/images/2026/11/adsec-pk-02-pk-environment.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-02-pk-environment.jpg" | relative_url }}){:target="_blank"}

Indicators 단계에는 6개 분야(AD Delegation, Account Security, AD Infrastructure Security, Group Policy Security, Kerberos Security, Hybrid) 152개 점검 항목이 기본으로 선택되어 있습니다.

[![Indicators 단계]({{ "/assets/images/2026/11/adsec-pk-03-pk-indicators.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-03-pk-indicators.jpg" | relative_url }}){:target="_blank"}

RUN TESTS를 누르고 1분이 채 안 걸렸습니다.

[![Progress 단계]({{ "/assets/images/2026/11/adsec-pk-04-pk-progress.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-04-pk-progress.jpg" | relative_url }}){:target="_blank"}

</details>

### 2. 첫 진단: 79%, 노출 항목 20개

실제 평가된 145개 중 125개가 통과했고, 20개가 노출 항목(IOE)으로 나왔습니다(조회).

**점수 읽는 법**: Purple Knight 점수는 높을수록 좋습니다.
- 통과한 항목은 점수에 들어가지 않고, 실패한 항목만 반영됩니다. 심각도와 걸린 개체 수에 따라 무게가 달라서, Low 항목은 점수를 거의 움직이지 않습니다(문서).
- 분야별 점수는 같은 방식으로 따로 매기고, 전체 점수에 더하지 않습니다(문서).
- 정확한 계산식과 등급 기준표는 공개 자료에서 찾지 못했습니다. 제 랩에서는 79%가 C-, 82%가 C, 86%가 C+로 표시됐습니다(조회).

[![노출 항목 20개]({{ "/assets/images/2026/11/adsec-pk-06-pk-ioe-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-06-pk-ioe-before.jpg" | relative_url }}){:target="_blank"}

눈여겨본 항목은 다음과 같습니다.

- Critical: DC의 인쇄 스풀러를 원격에서 접근할 수 있음
- Critical: 관리자 계정에 약한 비밀번호 정책(최소 7자) 적용
- High: RC4·DES 허용, LDAP 서명 미강제
- High: 일반 주체에 SPN·UPN 쓰기 권한 (대부분 Exchange 권한)
- High: Schema Admins 상시 구성원, 관리자 계정 위임 차단 미설정
- Low: 일반 사용자의 도메인 가입 허용

이 밖에 Medium·Low·Info 항목(gMSA·Protected Users 미사용 등)이 더 있었습니다.

<details markdown="1">
<summary>보고서 개요 화면</summary>

[![보고서 개요]({{ "/assets/images/2026/11/adsec-pk-05-pk-overview-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-05-pk-overview-before.jpg" | relative_url }}){:target="_blank"}

</details>

### 3. 1차 조치: 서비스·그룹·도메인 설정

- DC의 인쇄 스풀러를 중지하고 사용 안 함으로 바꿨습니다.
- Schema Admins에서 Administrator를 뺐습니다. 스키마를 바꿀 때만 잠시 넣고, 끝나면 다시 뺍니다(문서).
- 도메인 가입 허용 개수(MachineAccountQuota)를 10에서 0으로 바꿨습니다. 기본값 10이면 인증된 사용자 누구나 PC 10대까지 가입시킬 수 있습니다(문서). 가입 업무는 권한을 위임받은 계정이 맡게 했습니다.
- SMBv1은 Windows Server 2022 기본값으로 이미 꺼져 있었습니다(조회).

<details markdown="1">
<summary>1차 조치 스크립트와 GUI 경로 (캡처 2장)</summary>

조치 전 상태:

```powershell
'1) Print Spooler      : ' + (Get-Service Spooler).Status + ' / ' + (Get-Service Spooler).StartType
'2) SMBv1 서버        : ' + (Get-SmbServerConfiguration).EnableSMB1Protocol
'3) Schema Admins 구성원 : ' + ((Get-ADGroupMember 'Schema Admins').SamAccountName -join ', ')
'4) MachineAccountQuota : ' + (Get-ADObject (Get-ADDomain).DistinguishedName -Properties 'ms-DS-MachineAccountQuota').'ms-DS-MachineAccountQuota'
```

[![조치 전 상태]({{ "/assets/images/2026/11/adsec-pk-07-fix1-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-07-fix1-before.jpg" | relative_url }}){:target="_blank"}

조치:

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

GUI 경로:

- Print Spooler: 서비스(services.msc). DC가 여러 대면 Domain Controllers OU에 연결한 GPO의 컴퓨터 구성 > 정책 > Windows 설정 > 보안 설정 > 시스템 서비스에서 설정합니다.
- Schema Admins: Active Directory 사용자 및 컴퓨터 > 그룹 속성 > 구성원 탭
- MachineAccountQuota: ADSI 편집 > 도메인 개체 속성 > ms-DS-MachineAccountQuota

DC에서 스풀러를 끄면 오래된 인쇄 대기열 개체를 정리하는 기능(print pruning)도 함께 멈춥니다. Microsoft 문서도 이 점을 보안과 맞바꾸는 부분으로 설명하고, 오래된 대기열 개체는 따로 정리하라고 안내합니다(문서).

</details>

### 4. 2차 조치: 특권 계정 비밀번호 정책과 위임 차단

Critical 항목을 열어 보니 Administrator가 도메인 기본 정책(최소 7자)만 적용받고 있었습니다(조회).

- 특권 계정 전용 세분화된 암호 정책(FGPP, 최소 15자)을 만들어 Domain Admins 그룹과 Administrator에 걸었습니다. FGPP는 전역 보안 그룹과 사용자에게만 적용됩니다(문서).
- Administrator를 "중요한 계정이므로 위임할 수 없음"으로 바꿨습니다. 로그온과 권한에는 영향이 없고 Kerberos 위임만 막습니다(문서).
- 정책을 바꿔도 기존 비밀번호는 그대로라, 대상 계정은 새 정책에 맞게 비밀번호를 다시 설정해야 합니다.

<details markdown="1">
<summary>2차 조치 스크립트와 GUI 경로 (캡처 2장)</summary>

[![약한 비밀번호 정책 상세]({{ "/assets/images/2026/11/adsec-pk-09-pk-weak-password-detail.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-09-pk-weak-password-detail.jpg" | relative_url }}){:target="_blank"}

GUI에서는 Active Directory 관리 센터(dsac.exe) > System > Password Settings Container > 새로 만들기에서 같은 정책을 만들 수 있습니다. 위임 차단은 사용자 속성 > 계정 탭에 있습니다.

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

</details>

### 5. 재진단: 86%(C+), Critical 0

같은 조건으로 다시 진단했습니다. 노출 항목은 15개로 줄었습니다(조회).

[![조치 후 점수]({{ "/assets/images/2026/11/adsec-pk-12-score-after.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-12-score-after.jpg" | relative_url }}){:target="_blank"}

- Critical 2건(Print Spooler, 특권 계정 비밀번호 정책), High 2건(위임 차단, Schema Admins), Low 1건(도메인 가입 제한)이 해소됐습니다.
- Print Spooler는 "통과"가 아니라 "실행 실패"로 바뀌었습니다. 도구가 원격으로 스풀러에 접속해 보는 방식이라, 서비스를 꺼 두면 확인 자체를 못 하기 때문입니다. 실제 상태(Stopped / Disabled)는 서비스 조회로 따로 확인했습니다.

<details markdown="1">
<summary>조치 전 점수와 재진단 노출 항목 (캡처 2장)</summary>

[![조치 전 점수]({{ "/assets/images/2026/11/adsec-pk-11-score-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-11-score-before.jpg" | relative_url }}){:target="_blank"}

[![재진단 노출 항목]({{ "/assets/images/2026/11/adsec-pk-13-pk-ioe-after.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-13-pk-ioe-after.jpg" | relative_url }}){:target="_blank"}

</details>

### 6. 바로 고치지 않은 것

- Exchange 권한(ACL): SPN·UPN 쓰기 항목을 열어 보니 ACE 430개가 나왔고, 대부분 Exchange Trusted Subsystem·Exchange Windows Permissions 그룹의 권한이었습니다(조회). 그대로 지우면 Exchange 동작에 영향이 갈 수 있어, Exchange 공식 권한 가이드를 확인한 뒤 단계적으로 줄이는 후속 과제로 남겼습니다.
- RC4·DES와 LDAP 서명: 바로 강제하면 오래된 클라이언트나 애플리케이션의 인증이 끊길 수 있습니다. 사용처를 먼저 확인하고 적용하는 순서로 계획했습니다. RC4는 이후 [3편]({{ "/iam/ad-lab-tools-and-trends/" | relative_url }})에서 서비스 티켓을 집계해 RC4 사용 0건을 확인했습니다.

<details markdown="1">
<summary>Exchange 권한 화면과 사용 현황 확인 방법</summary>

[![Exchange 권한 상세]({{ "/assets/images/2026/11/adsec-pk-14-pk-exchange-acl.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-14-pk-exchange-acl.jpg" | relative_url }}){:target="_blank"}

- RC4: DC 보안 로그의 Kerberos 이벤트 4768(TGT)·4769(서비스 티켓)에서 암호화 형식을 보고, RC4를 쓰는 계정과 장치를 찾습니다(문서).
- LDAP 서명: Directory Service 로그의 이벤트 2887(24시간 요약)로 서명 없는 바인딩이 있는지 봅니다. 진단 로깅(16 LDAP Interface Events = 2)을 켜면 이벤트 2889에 클라이언트 IP와 계정이 남습니다(문서).

</details>

### 7. 운영 관점에서 정한 조치 기준

도구는 위험한 설정을 찾아 주지만, 무엇부터 어떤 방식으로 바꿀지는 운영하는 쪽에서 정해야 합니다. 심각도(Critical·High)는 악용되면 얼마나 위험한지를 말할 뿐이라, 저는 네 가지를 더 따졌습니다.

- Tier 0에 닿는가: DC, AD CS, AD FS, 특권 계정·그룹은 하나만 뚫려도 도메인 전체가 위험합니다(문서).
- 바꾸면 누가 영향을 받는가: 계정 몇 개만 바뀌는지, 전체 클라이언트의 인증 방식이 바뀌는지에 따라 준비가 다릅니다.
- 되돌릴 수 있는가: 그룹 구성원처럼 바로 원복되는 설정과, AD 휴지통처럼 켜면 끌 수 없는 설정은 승인 수준이 달라야 합니다.
- 사용 현황을 미리 볼 수 있는가: RC4·LDAP 서명·NTLMv1은 이벤트 로그로 사용처를 먼저 확인할 수 있습니다.

이 기준으로 조치를 네 갈래로 나눴습니다.

- ① 바로 조치: 영향 범위가 좁고 바로 되돌릴 수 있음. Print Spooler, Schema Admins, 특권 계정 FGPP, 위임 차단, 도메인 가입 제한
- ② 확인 후 단계 적용: 인증 방식이 바뀌어 어디가 끊길지 먼저 봐야 함. RC4·DES, LDAP 서명, Exchange 권한
- ③ 구성 과제: 새 구성·배포가 필요함. LAPS, DC 이중화(다음 글)
- ④ 별도 승인: 되돌릴 수 없음. AD 휴지통(다음 글)

①은 되돌리는 방법을 먼저 정하고 적용했습니다. ②는 감사 설정 → 사용처 확인 → 대상 정리 → 일부 적용 → 실패 이벤트 확인 → 전체 적용 → 재진단 순서로 진행하겠습니다. RC4, LDAP 서명, NTLMv1에 대한 Microsoft 문서도 모두 사용 현황을 먼저 감사하고 정리한 뒤 강제하라고 안내합니다(문서).

Critical이라고 무조건 바로 고치지는 않습니다.

- 이번 Critical 2건은 둘 다 ①이라 바로 고쳤습니다.
- 바로 바꾸면 서비스가 끊기는 Critical이라면, 접근 범위 제한이나 모니터링 강화 같은 보완 통제를 먼저 걸고 본 조치 일정을 잡겠습니다.
- 반대로 Low라도 영향이 거의 없으면(도메인 가입 제한) 같은 작업 때 함께 처리했습니다.
- 보류한 항목은 사유, 보완 통제, 다음 확인 시점을 함께 기록합니다. 기록 없이 미룬 항목은 방치한 것과 구분되지 않습니다.

<details markdown="1">
<summary>① 항목별 되돌리는 방법</summary>

- Print Spooler 중지: 시작 유형을 자동으로 바꾸고 서비스 시작
- Schema Admins 비우기: 스키마 변경 작업 때만 구성원을 넣고, 끝나면 다시 제거
- 특권 계정 FGPP: PSO 적용 대상에서 빼거나 PSO 삭제
- 관리자 위임 차단: 계정 옵션 해제
- 도메인 가입 제한: ms-DS-MachineAccountQuota를 이전 값으로 복원

</details>

### 8. 정리

점수를 올리는 것보다 무엇을 먼저, 어떤 방식으로 고칠지 정하는 일이 더 중요했습니다. Tier 0에 닿고 바로 되돌릴 수 있는 항목은 바로 고쳤고, 다른 서비스와 얽힌 권한이나 인증 설정은 사용 현황을 확인한 뒤 적용하는 단계로 나눴습니다.

같은 랩을 PingCastle로 다시 점검하고 이 기준을 남은 항목에 적용한 결과는 [PingCastle로 같은 랩 AD를 다시 점검하고 남은 위험 줄이기]({{ "/iam/ad-lab-pingcastle/" | relative_url }})에 정리했습니다.

### 근거 자료

<details markdown="1">
<summary>근거 자료 펼쳐 보기 (11건)</summary>

- **문서**: 점수는 실패 항목만 반영, 심각도와 걸린 개체 수로 가중, 분야별 점수는 전체 점수에 더하지 않음
    - 출처: [PK scoring improves understanding of identity system security vulnerabilities (Semperis)](https://www.semperis.com/blog/pk-scoring-improves-understanding-of-identity-system-security-vulnerabilities/)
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
