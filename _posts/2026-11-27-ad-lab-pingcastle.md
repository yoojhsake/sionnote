---
title: "[IAM] PingCastle로 같은 랩 AD를 다시 점검하고 남은 위험 줄이기"
date: 2026-11-27 23:50:00 +0900
categories: [iam]
phase: AD 보안 실습
seq: 2
tags: [IAM, Active Directory, AD 보안, PingCastle, GPO, 감사 정책, NTLM]
excerpt: "Purple Knight 조치를 마친 내 랩을 PingCastle로 다시 점검했다. LAN Manager 인증 수준, DC 고급 감사 정책, 최소 암호 길이, AD 휴지통을 고쳐 위험도를 45에서 25로 낮췄다"
toc: true
---

[Purple Knight로 진단하고 고친 제 랩 AD]({{ "/iam/ad-lab-purple-knight/" | relative_url }})를 PingCastle로 한 번 더 점검했습니다. 다른 도구로 보니 다른 항목이 걸렸고, GPO에서 4개를 고쳐 위험도를 45에서 25로 낮췄습니다.

## 요약

- Purple Knight 조치를 마친 제 랩을 PingCastle 3.5.1.33으로 진단하니 위험도가 45/100이었습니다. PingCastle 점수는 낮을수록 좋습니다.
- LAN Manager 인증 수준, DC 고급 감사 정책, 도메인 최소 암호 길이, AD 휴지통 4가지를 고쳐 25/100으로 낮췄습니다.
- 남은 25점은 LAPS 15, Hardened Paths 5, DC 1대 5입니다. 더 낮추려면 LAPS 구성이 필요해서, 다음 순서는 점수가 아니라 1편의 운영 기준으로 정했습니다.

| 지표 | 조치 전 | 조치 후 |
|---|---|---|
| 전체 위험도 | 45 | 25 |
| Stale Object | 30 | 15 |
| Privileged Accounts | 10 | 0 |
| Trusts | 0 | 0 |
| Anomalies | 45 | 25 |

> 근거 표기: 조회 = 제 랩에서 직접 확인 · 문서 = Microsoft Learn·PingCastle 문서. 실습 도메인(ad.lab.test)과 서버 이름(lab-out-srv)은 그대로 두고, 가상 머신 연결 창에 보이는 호스트 PC 이름은 회색 상자로 가렸습니다.

---

## 전체 기록

### 1. 실행

1편과 같은 랩(ad.lab.test, DC 1대, Windows Server 2022)입니다. PingCastle 4.1.2.0은 이 서버에서 "Your Windows doesn't fully support CET" 오류로 바로 멈춰서, 3.5.1.33을 썼습니다(조회). 받은 파일은 차단 표시를 먼저 풀고 실행했습니다.

```powershell
Get-ChildItem 'C:\Tools\PingCastle_3.5.1.33' -Recurse | Unblock-File
cd 'C:\Tools\PingCastle_3.5.1.33'
.\PingCastle.exe --healthcheck --server ad.lab.test
```

1분이 채 안 걸렸고, 같은 폴더에 보고서 `ad_hc_ad.lab.test.html`이 생겼습니다.

<details markdown="1">
<summary>실행 화면</summary>

[![PingCastle 실행]({{ "/assets/images/2026/11/adsec-pc-01-pc-run.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-01-pc-run.jpg" | relative_url }}){:target="_blank"}

</details>

### 2. 첫 진단: 위험도 45

[![조치 전 지표]({{ "/assets/images/2026/11/adsec-pc-02-pc-indicators-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-02-pc-indicators-before.jpg" | relative_url }}){:target="_blank"}

**점수 읽는 법**: PingCastle 점수는 낮을수록 좋습니다.
- 지표는 4개(Stale Objects, Privileged Accounts, Trusts, Anomalies)이고, 지표마다 최대 100점입니다(문서).
- 제 랩 값을 맞춰 보면 지표 점수는 걸린 규칙 점수를 더한 값이었습니다. Stale Object 30은 15+10+5, Anomalies 45는 15+10+10+5+5입니다(조회).
- 전체 위험도는 네 지표 중 가장 높은 값입니다(문서). 그래서 첫 진단 위험도는 Anomalies 값인 45였습니다.

걸린 항목은 다음과 같습니다(조회).

- Stale Object 30: NTLMv1·LM 허용(15), AES 미지원 서비스 계정 14개(10), DC IP가 등록된 서브넷에 없음(5)
- Privileged Accounts 10: AD 휴지통 꺼짐(10)
- Anomalies 45: LAPS 없음(15), DC 감사 정책 미흡(10), 최소 암호 길이 8자 미만 정책(10), Hardened Paths 변경(5), DC 1대(5)

암호 길이 항목의 원인은 Default Domain Policy였습니다. 1편에서 특권 계정에는 FGPP(최소 15자)를 걸었지만, 일반 계정에 적용되는 도메인 기본 정책은 7자 그대로였습니다.

<details markdown="1">
<summary>지표별 항목 화면 (캡처 5장)</summary>

[![Stale Object 항목]({{ "/assets/images/2026/11/adsec-pc-03-pc-stale-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-03-pc-stale-before.jpg" | relative_url }}){:target="_blank"}

[![Privileged Accounts 항목]({{ "/assets/images/2026/11/adsec-pc-04-pc-privileged-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-04-pc-privileged-before.jpg" | relative_url }}){:target="_blank"}

[![Anomalies 항목]({{ "/assets/images/2026/11/adsec-pc-05-pc-anomalies-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-05-pc-anomalies-before.jpg" | relative_url }}){:target="_blank"}

감사 정책 항목을 열면 DC에 GPO로 설정되지 않은 감사 하위 범주가 13개 나옵니다. 모두 "성공" 감사가 빠졌다는 내용입니다.

[![감사 정책 누락 1]({{ "/assets/images/2026/11/adsec-pc-06-pc-audit-missing-1.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-06-pc-audit-missing-1.jpg" | relative_url }}){:target="_blank"}

[![감사 정책 누락 2]({{ "/assets/images/2026/11/adsec-pc-07-pc-audit-missing-2.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-07-pc-audit-missing-2.jpg" | relative_url }}){:target="_blank"}

</details>

### 3. 조치 4건

모두 그룹 정책 관리(gpmc.msc) 화면에서 바꿨습니다.

#### 3-1. LAN Manager 인증 수준

Default Domain Controllers Policy에서 **Network security: LAN Manager authentication level**을 **Send NTLMv2 response only. Refuse LM & NTLM**으로 바꿨습니다. DC가 LM과 NTLMv1을 거부하고 NTLMv2만 받습니다(문서). 제 랩엔 NTLMv1만 쓰는 장비가 없어 바로 적용했습니다.

<details markdown="1">
<summary>GUI 경로와 설정 화면</summary>

Domain Controllers OU > Default Domain Controllers Policy > 편집 > 컴퓨터 구성 > 정책 > Windows 설정 > 보안 설정 > 로컬 정책 > 보안 옵션

[![LAN Manager 인증 수준]({{ "/assets/images/2026/11/adsec-pc-08-fix-lmauth.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-08-fix-lmauth.jpg" | relative_url }}){:target="_blank"}

</details>

#### 3-2. DC 고급 감사 정책

같은 GPO의 고급 감사 정책에서 하위 범주 21개를 설정했습니다. 처음엔 PingCastle이 요구한 13개 위주로 넣었다가, Microsoft 권고표(기준·강화)와 다시 비교해서 실패 감사 6개, DS Access 1개, 계정 잠금 1개를 고쳐 다시 적용했습니다. 적용 뒤 `auditpol`로 DC에 실제로 들어간 값을 확인했습니다(조회).

<details markdown="1">
<summary>설정값 21개와 화면 (캡처 4장)</summary>

위치: Default Domain Controllers Policy > 컴퓨터 구성 > 정책 > Windows 설정 > 보안 설정 > 고급 감사 정책 구성 > 감사 정책. 하위 범주를 하나씩 열어 "다음 감사 이벤트 구성"을 체크하고 성공·실패를 고릅니다.

[![감사 하위 범주 설정 창]({{ "/assets/images/2026/11/adsec-pc-09-fix-audit-dialog.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-09-fix-audit-dialog.jpg" | relative_url }}){:target="_blank"}

- Account Logon: Credential Validation, Kerberos Authentication Service, Kerberos Service Ticket Operations (성공·실패)
- Account Management: Computer Account Management, Other Account Management Events, Security Group Management, User Account Management (성공·실패)
- Detailed Tracking: DPAPI Activity (성공·실패), Process Creation (성공)
- DS Access: Directory Service Access, Directory Service Changes (성공·실패)
- Logon/Logoff: Logon (성공·실패), Account Lockout·Logoff·Special Logon (성공)
- Policy Change: Audit Policy Change (성공·실패), Authentication Policy Change (성공)
- Privilege Use: Sensitive Privilege Use (성공·실패)
- System: Security State Change, Security System Extension, System Integrity (성공·실패)

근거는 Microsoft 권고표이고, Sensitive Privilege Use만 권고표에 없어 PingCastle 요구대로 넣었습니다(문서). 예전 방식 감사 정책과 섞이지 않게 하는 "Audit: Force audit policy subcategory settings ..." 옵션은 기본값이 사용(Enabled)이라 그대로 뒀습니다(문서).

[![감사 범주별 설정 결과]({{ "/assets/images/2026/11/adsec-pc-10-fix-audit-categories.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-10-fix-audit-categories.jpg" | relative_url }}){:target="_blank"}

```powershell
gpupdate /force
auditpol /get /category:*
```

[![auditpol 결과 1]({{ "/assets/images/2026/11/adsec-pc-15-auditpol-1.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-15-auditpol-1.jpg" | relative_url }}){:target="_blank"}

[![auditpol 결과 2]({{ "/assets/images/2026/11/adsec-pc-16-auditpol-2.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-16-auditpol-2.jpg" | relative_url }}){:target="_blank"}

</details>

#### 3-3. 도메인 최소 암호 길이 7 → 14

Default Domain Policy의 **Minimum password length**를 7에서 14로 바꿨습니다. 지금 쓰는 비밀번호는 그대로이고, 다음에 바꿀 때부터 14자 이상을 요구합니다.

<details markdown="1">
<summary>GUI 경로와 설정 화면 (캡처 2장)</summary>

Default Domain Policy > 편집 > 컴퓨터 구성 > 정책 > Windows 설정 > 보안 설정 > 계정 정책 > 암호 정책

[![조치 전 암호 정책]({{ "/assets/images/2026/11/adsec-pc-11-fix-pwpolicy-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-11-fix-pwpolicy-before.jpg" | relative_url }}){:target="_blank"}

[![최소 암호 길이 14]({{ "/assets/images/2026/11/adsec-pc-12-fix-minpw14.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-12-fix-minpw14.jpg" | relative_url }}){:target="_blank"}

</details>

#### 3-4. AD 휴지통 켜기

AD 휴지통은 한 번 켜면 끌 수 없습니다(문서). 포리스트 기능 수준(Windows Server 2016) 조건을 확인하고 켰습니다.

<details markdown="1">
<summary>스크립트와 실행 화면</summary>

```powershell
'Recycle Bin (before): ' + [bool](Get-ADOptionalFeature 'Recycle Bin Feature').EnabledScopes
Enable-ADOptionalFeature 'Recycle Bin Feature' -Scope ForestOrConfigurationSet -Target ad.lab.test -Confirm:$false
'Recycle Bin (after) : ' + [bool](Get-ADOptionalFeature 'Recycle Bin Feature').EnabledScopes
```

[![AD 휴지통 켜기]({{ "/assets/images/2026/11/adsec-pc-13-fix-recyclebin.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-13-fix-recyclebin.jpg" | relative_url }}){:target="_blank"}

GUI로는 Active Directory 관리 센터(dsac.exe)에서 도메인을 고르고 **Enable Recycle Bin**을 누르면 됩니다(문서). 저는 전후 상태를 한 화면에 남기려고 PowerShell로 실행했습니다.

[![gpupdate]({{ "/assets/images/2026/11/adsec-pc-14-gpupdate.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-14-gpupdate.jpg" | relative_url }}){:target="_blank"}

</details>

### 4. 재진단: 위험도 25

같은 명령으로 다시 진단했습니다. 감사 값을 보정한 뒤 한 번 더 돌린 결과도 25였습니다(조회).

[![조치 후 지표]({{ "/assets/images/2026/11/adsec-pc-17-pc-indicators-after.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-17-pc-indicators-after.jpg" | relative_url }}){:target="_blank"}

- NTLMv1·LM 허용(15), 감사 정책 미흡(10), 8자 미만 정책(10), 휴지통 꺼짐(10)이 해소됐습니다.
- 지표별로 Stale Object 30 → 15, Privileged Accounts 10 → 0, Anomalies 45 → 25입니다.

<details markdown="1">
<summary>조치 후 지표별 항목 (캡처 2장)</summary>

[![조치 후 Stale Object]({{ "/assets/images/2026/11/adsec-pc-18-pc-stale-after.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-18-pc-stale-after.jpg" | relative_url }}){:target="_blank"}

[![조치 후 Anomalies]({{ "/assets/images/2026/11/adsec-pc-19-pc-anomalies-after.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-19-pc-anomalies-after.jpg" | relative_url }}){:target="_blank"}

</details>

### 5. 남겨 둔 항목

분류는 [1편의 운영 기준]({{ "/iam/ad-lab-purple-knight/" | relative_url }}#7-운영-관점에서-정한-조치-기준)을 따랐습니다(① 바로 조치 / ② 확인 후 단계 적용 / ③ 구성 과제 / ④ 별도 승인).

- AES 미지원 서비스 계정 14개(10점), ②: 계정마다 쓰는 서비스를 확인해야 합니다. 이벤트 4769의 티켓 암호화 형식과 계정의 msDS-SupportedEncryptionTypes 값을 보고 바꿉니다(문서). 이후 [3편]({{ "/iam/ad-lab-tools-and-trends/" | relative_url }})에서 서비스 티켓을 집계해 RC4 사용 0건을 확인했습니다.
- LAPS 미설치(15점), ③: 로컬 관리자 비밀번호를 장치마다 다르게 만들어 AD에 백업하고 주기적으로 바꾸는 기능입니다. AD 준비, 비밀번호 조회 권한 설계, 클라이언트 정책 배포가 함께 필요합니다(문서).
- Hardened Paths 변경(5점), 분류 보류: 어떤 설정이 바뀌었는지 원인을 아직 확인하지 않았습니다. 원인을 확인한 뒤 분류하겠습니다.
- DC 1대·서브넷 미등록(5점·5점), 랩 구성: 랩을 최소 구성으로 만든 데서 온 항목이라 기록만 했습니다. 운영이라면 ③으로 다룹니다.

### 6. 점수가 아니라 기준으로 정한 다음 순서

남은 점수는 Anomalies 25(LAPS 15 + Hardened Paths 5 + DC 1대 5)와 Stale Object 15(AES 10 + 서브넷 5)입니다(조회). 전체 위험도는 가장 높은 지표 값이라, AES 계정을 정리해도 전체는 25 그대로입니다. 더 낮추려면 LAPS를 넣어야 하는데, 설정 하나로 끝나는 작업이 아닙니다.

점수만 보고 순서를 정하면 점수가 잘 줄어드는 쉬운 항목부터 고르게 됩니다. 그래서 다음 순서는 1편의 기준(Tier 0 영향, 변경 영향 범위, 되돌릴 수 있는지, 사용 현황 확인 수단)으로 정했습니다.

이번 4건은 제 랩에 영향받을 대상이 없어 바로 적용했습니다. 운영이라면 이렇게 하겠습니다.

- LAN Manager 인증 수준, ②: DC에서 로그온 성공 감사를 켜고 이벤트 4624로 NTLMv1을 쓰는 대상을 찾아 정리한 뒤 적용하겠습니다(문서).
- DC 고급 감사 정책, ①: 서비스 동작은 바뀌지 않아 바로 적용하되, 늘어나는 이벤트 양과 로그 보관 용량을 먼저 확인하겠습니다.
- 최소 암호 길이 14, ②: 다음 비밀번호 변경부터 적용되므로 사용자 공지와 헬프데스크 준비 뒤 적용하겠습니다.
- AD 휴지통, ④: 켜면 끌 수 없어 위험도와 관계없이 별도 승인을 받겠습니다.

### 7. 정리

같은 AD라도 두 도구가 짚는 항목이 달랐습니다. Purple Knight 결과로는 특권 계정 정책을 고쳤고, PingCastle 결과로는 일반 계정에 적용되는 도메인 정책, DC 감사 정책, NTLM 설정을 고쳤습니다.

점검 도구는 무엇이 위험한지까지 알려 주고, 언제 어떤 순서로 바꿀지는 운영하는 쪽에서 정해야 합니다. 두 도구를 거치고 남은 항목은 원인을 확인 중인 Hardened Paths와 랩 구성 항목을 빼면 모두 ②·③입니다. 바로 고칠 수 있는 설정은 거의 정리됐고, 이제부터는 사용 현황 확인과 구성 설계가 필요한 단계입니다.

두 도구를 어디에 쓰면 좋은지, 그리고 최근 AD 보안 이슈를 제 랩 결과에 대입해 본 내용은 [Purple Knight·PingCastle 활용법과 최근 AD 보안 이슈 3건 랩 검증]({{ "/iam/ad-lab-tools-and-trends/" | relative_url }})에 정리했습니다.

### 근거 자료

<details markdown="1">
<summary>근거 자료 펼쳐 보기 (12건)</summary>

- **조회**: 위험도와 지표별 점수(45 → 25, Stale Object 30 → 15, Privileged Accounts 10 → 0, Anomalies 45 → 25), 항목별 점수
    - 출처: lab-out-srv (PingCastle 3.5.1.33 보고서 ad_hc_ad.lab.test.html)
- **문서**: 지표별 최대 100점, 전체 점수는 네 지표 중 최댓값
    - 출처: [PingCastle Standard and Basic User Guide (Netwrix)](https://docs-dev.netwrix.com/docs/pingcastle/4_0)
- **조회**: PingCastle 4.1.2.0 실행 시 CET 오류
    - 출처: lab-out-srv (실행 화면)
- **조회**: DC에 실제 적용된 감사 하위 범주 설정
    - 출처: lab-out-srv (auditpol /get /category:*)
- **문서**: DC 감사 하위 범주 기준·강화 권고
    - 출처: [System audit policy recommendations](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/audit-policy-recommendations)
- **문서**: LAN Manager 인증 수준 값의 의미
    - 출처: [Network security: LAN Manager authentication level](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-localpoliciessecurityoptions#networksecurity_lanmanagerauthenticationlevel)
- **문서**: 하위 범주 감사 설정 우선 적용 옵션 기본값
    - 출처: [Audit: Force audit policy subcategory settings](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-localpoliciessecurityoptions#audit_forceauditpolicysubcategorysettingstooverrideauditpolicycategorysettings)
- **문서**: AD 휴지통은 켜면 끌 수 없음, 관리 센터에서 켜는 방법
    - 출처: [Enable and use Active Directory Recycle Bin](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/adac/active-directory-recycle-bin)
- **문서**: DC에서 NTLMv1 사용 대상 찾기(로그온 성공 감사, 이벤트 4624)
    - 출처: [Audit use of NTLMv1 on a Windows Server-based domain controller](https://learn.microsoft.com/en-us/troubleshoot/windows-server/windows-security/audit-domain-controller-ntlmv1)
- **문서**: RC4 사용 확인과 AES 키가 없는 계정 처리
    - 출처: [Detect and remediate RC4 usage in Kerberos](https://learn.microsoft.com/en-us/windows-server/security/kerberos/detect-remediate-rc4-kerberos)
- **문서**: Windows LAPS의 역할
    - 출처: [What is Windows LAPS?](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview)
- **문서**: Windows LAPS의 AD 준비·권한·장치 정책
    - 출처: [Get started with Windows LAPS and Windows Server Active Directory](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-scenarios-windows-server-active-directory)

</details>
