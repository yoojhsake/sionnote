---
title: "[IAM] PingCastle로 같은 랩 AD를 다시 점검하고 남은 위험 줄이기"
date: 2026-11-27 23:50:00 +0900
categories: [iam]
phase: AD 보안 실습
seq: 2
tags: [IAM, Active Directory, AD 보안, PingCastle, GPO, 감사 정책, NTLM]
excerpt: "Purple Knight 조치를 마친 랩을 PingCastle로 다시 점검했다. LAN Manager 인증 수준, DC 고급 감사 정책, 최소 암호 길이, AD 휴지통을 고쳐 위험도를 45에서 25로 낮췄다"
toc: true
---

[Purple Knight로 진단하고 고친 랩 AD]({{ "/iam/ad-lab-purple-knight/" | relative_url }})를 PingCastle로 한 번 더 점검했습니다. 다른 도구로 보니 Purple Knight 결과와는 다른 항목에 점수가 붙었고, GPO 화면에서 4개를 고쳐 위험도를 45에서 25로 낮췄습니다.

> 근거 표기: 조회 = 이 랩에서 직접 읽은 값 · 문서 = Microsoft Learn. 개인 실습용 도메인(ad.lab.test)과 서버 이름(lab-out-srv)은 그대로 보이고, 가상 머신 연결 창에 보이는 호스트 PC 이름은 회색 상자로 가렸습니다.

## 요약

- Purple Knight 조치를 마친 랩 AD를 PingCastle 3.5.1.33으로 진단함: 위험도 45/100
- 4가지를 조치함: LAN Manager 인증 수준, DC 고급 감사 정책, 도메인 최소 암호 길이, AD 휴지통
- 재진단 위험도 25/100 (Stale Object 30 → 15, Privileged Accounts 10 → 0, Anomalies 45 → 25)
- LAPS, AES 미지원 서비스 계정, Hardened Paths, DC 1대·서브넷 항목은 남김

| 지표 | 조치 전 | 조치 후 | 근거 |
|---|---|---|---|
| Domain Risk Level | 45 | 25 | 조회 |
| Stale Object | 30 | 15 | 조회 |
| Privileged Accounts | 10 | 0 | 조회 |
| Trusts | 0 | 0 | 조회 |
| Anomalies | 45 | 25 | 조회 |

---

## 전체 기록

### 1. 실습 환경과 실행

앞 글과 같은 랩(ad.lab.test, DC 1대, Windows Server 2022)입니다. Purple Knight로 찾은 항목을 고친 상태에서 시작했습니다.

PingCastle은 4.1.2.0을 먼저 받았지만, 이 서버에서는 실행하자마자 "Your Windows doesn't fully support CET" 오류로 멈췄습니다. 그래서 3.5.1.33을 받아 썼습니다(조회). 인터넷에서 받은 파일이라 차단 표시를 먼저 풀고 실행합니다.

```powershell
Get-ChildItem 'C:\Tools\PingCastle_3.5.1.33' -Recurse | Unblock-File
cd 'C:\Tools\PingCastle_3.5.1.33'
.\PingCastle.exe --healthcheck --server ad.lab.test
```

실행이 끝나면 같은 폴더에 보고서 `ad_hc_ad.lab.test.html`이 생깁니다. 이 랩에서는 1분이 채 안 걸렸습니다.

[![PingCastle 실행]({{ "/assets/images/2026/11/adsec-pc-01-pc-run.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-01-pc-run.jpg" | relative_url }}){:target="_blank"}

### 2. 첫 진단 결과

PingCastle의 위험도는 네 지표(Stale Object, Privileged Accounts, Trusts, Anomalies) 중 가장 높은 값입니다. 첫 진단은 Anomalies가 45라서 전체 위험도도 45였습니다.

[![조치 전 지표]({{ "/assets/images/2026/11/adsec-pc-02-pc-indicators-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-02-pc-indicators-before.jpg" | relative_url }}){:target="_blank"}

점수가 붙은 항목은 다음과 같습니다(조회).

| 지표 | 항목 | 점수 |
|---|---|---|
| Stale Object | LAN Manager 인증 수준이 NTLMv1·LM을 허용함 | +15 |
| Stale Object | AES를 지원하지 않는 서비스 계정 14개 | +10 |
| Stale Object | DC IP가 등록된 서브넷에 없음 | +5 |
| Privileged Accounts | AD 휴지통(Recycle Bin)이 꺼져 있음 | +10 |
| Anomalies | LAPS가 설치되어 있지 않음 | +15 |
| Anomalies | DC 감사 정책이 핵심 이벤트를 수집하지 않음 | +10 |
| Anomalies | 암호 최소 길이가 8자 미만인 정책이 있음 | +10 |
| Anomalies | Hardened Paths 설정이 보안 수준을 낮추도록 바뀌어 있음 | +5 |
| Anomalies | DC가 1대뿐이라 이중화가 안 됨 | +5 |

[![Stale Object 항목]({{ "/assets/images/2026/11/adsec-pc-03-pc-stale-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-03-pc-stale-before.jpg" | relative_url }}){:target="_blank"}

[![Privileged Accounts 항목]({{ "/assets/images/2026/11/adsec-pc-04-pc-privileged-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-04-pc-privileged-before.jpg" | relative_url }}){:target="_blank"}

[![Anomalies 항목]({{ "/assets/images/2026/11/adsec-pc-05-pc-anomalies-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-05-pc-anomalies-before.jpg" | relative_url }}){:target="_blank"}

감사 정책 항목을 열어 보면 DC에 GPO로 설정되지 않은 감사 하위 범주가 13개 나옵니다. 모두 "성공" 감사가 빠져 있다는 내용입니다.

[![감사 정책 누락 1]({{ "/assets/images/2026/11/adsec-pc-06-pc-audit-missing-1.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-06-pc-audit-missing-1.jpg" | relative_url }}){:target="_blank"}

[![감사 정책 누락 2]({{ "/assets/images/2026/11/adsec-pc-07-pc-audit-missing-2.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-07-pc-audit-missing-2.jpg" | relative_url }}){:target="_blank"}

암호 길이 항목은 Default Domain Policy가 원인이라고 나옵니다. 앞 글에서 특권 계정에는 세분화된 암호 정책(최소 15자)을 걸었지만, 일반 계정에 적용되는 도메인 기본 정책은 7자 그대로였습니다.

### 3. 조치

GPO 설정은 모두 그룹 정책 관리(gpmc.msc) 화면에서 바꿨습니다.

#### 3-1. LAN Manager 인증 수준

- 위치: Domain Controllers OU > Default Domain Controllers Policy > 편집 > 컴퓨터 구성 > 정책 > Windows 설정 > 보안 설정 > 로컬 정책 > 보안 옵션
- 설정: **Network security: LAN Manager authentication level** = **Send NTLMv2 response only. Refuse LM & NTLM**
- 이 값이면 DC가 LM과 NTLMv1 인증을 거부하고 NTLMv2만 받습니다(문서).

[![LAN Manager 인증 수준]({{ "/assets/images/2026/11/adsec-pc-08-fix-lmauth.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-08-fix-lmauth.jpg" | relative_url }}){:target="_blank"}

이 랩에는 오래된 클라이언트나 NTLMv1만 쓰는 장비가 없어서 바로 적용했습니다. 운영 환경이라면 먼저 NTLM 사용 현황을 감사해서 NTLMv1을 쓰는 대상을 찾고, 정리한 뒤에 적용하는 순서가 맞습니다.

#### 3-2. DC 고급 감사 정책

- 위치: Default Domain Controllers Policy > 컴퓨터 구성 > 정책 > Windows 설정 > 보안 설정 > 고급 감사 정책 구성 > 감사 정책
- 하위 범주를 하나씩 열어 "다음 감사 이벤트 구성"을 체크하고 성공·실패를 고릅니다.

[![감사 하위 범주 설정 창]({{ "/assets/images/2026/11/adsec-pc-09-fix-audit-dialog.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-09-fix-audit-dialog.jpg" | relative_url }}){:target="_blank"}

값은 Microsoft 감사 정책 권고표(Windows Server, 기준·강화 권고)와 PingCastle이 요구한 13개 하위 범주를 함께 보고 정했습니다. 처음에는 PingCastle 목록을 기준으로 넣었다가, 권고표와 다시 비교해서 실패 감사가 빠진 6개, DS Access 1개, 계정 잠금 1개를 고쳐 다시 적용했습니다.

| 범주 | 하위 범주 | 설정 | 근거 |
|---|---|---|---|
| Account Logon | Credential Validation | 성공·실패 | 문서(기준 권고) |
| Account Logon | Kerberos Authentication Service | 성공·실패 | 문서(강화 권고), PingCastle |
| Account Logon | Kerberos Service Ticket Operations | 성공·실패 | 문서(강화 권고), PingCastle |
| Account Management | Computer Account Management | 성공·실패 | 문서(기준 권고: DC는 실패도), PingCastle |
| Account Management | Other Account Management Events | 성공·실패 | 문서(기준 권고) |
| Account Management | Security Group Management | 성공·실패 | 문서(기준 권고), PingCastle |
| Account Management | User Account Management | 성공·실패 | 문서(기준 권고), PingCastle |
| Detailed Tracking | DPAPI Activity | 성공·실패 | 문서(강화 권고), PingCastle |
| Detailed Tracking | Process Creation | 성공 | 문서(기준 권고), PingCastle |
| DS Access | Directory Service Access | 성공·실패 | 문서(DC 기준 권고) |
| DS Access | Directory Service Changes | 성공·실패 | 문서(DC 기준 권고) |
| Logon/Logoff | Account Lockout | 성공 | 문서(강화 권고) |
| Logon/Logoff | Logoff | 성공 | 문서(기준 권고), PingCastle |
| Logon/Logoff | Logon | 성공·실패 | 문서(기준 권고), PingCastle |
| Logon/Logoff | Special Logon | 성공 | 문서(기준 권고), PingCastle |
| Policy Change | Audit Policy Change | 성공·실패 | 문서(기준 권고) |
| Policy Change | Authentication Policy Change | 성공 | 문서(기준 권고), PingCastle |
| Privilege Use | Sensitive Privilege Use | 성공·실패 | PingCastle (권고표에는 권고 없음) |
| System | Security State Change | 성공·실패 | 문서(기준 권고) |
| System | Security System Extension | 성공·실패 | 문서(기준 권고), PingCastle |
| System | System Integrity | 성공·실패 | 문서(기준 권고) |

[![감사 범주별 설정 결과]({{ "/assets/images/2026/11/adsec-pc-10-fix-audit-categories.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-10-fix-audit-categories.jpg" | relative_url }}){:target="_blank"}

고급 감사 정책을 쓰면 예전 방식의 "감사 정책"(로컬 정책 > 감사 정책)과 섞이지 않게 해야 합니다. 보안 옵션의 "Audit: Force audit policy subcategory settings ... to override audit policy category settings"는 기본값이 사용(Enabled)이라 따로 바꾸지 않았습니다(문서).

#### 3-3. 도메인 최소 암호 길이

- 위치: Default Domain Policy > 편집 > 컴퓨터 구성 > 정책 > Windows 설정 > 보안 설정 > 계정 정책 > 암호 정책
- 설정: **Minimum password length** 7 → 14

[![조치 전 암호 정책]({{ "/assets/images/2026/11/adsec-pc-11-fix-pwpolicy-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-11-fix-pwpolicy-before.jpg" | relative_url }}){:target="_blank"}

[![최소 암호 길이 14]({{ "/assets/images/2026/11/adsec-pc-12-fix-minpw14.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-12-fix-minpw14.jpg" | relative_url }}){:target="_blank"}

정책을 바꿔도 지금 쓰는 비밀번호는 그대로 유지되고, 다음에 비밀번호를 바꿀 때부터 14자 이상을 요구합니다. 운영 환경이라면 사용자 안내와 헬프데스크 준비를 먼저 해 두어야 하는 변경입니다.

#### 3-4. AD 휴지통 켜기

AD 휴지통은 한 번 켜면 끌 수 없습니다(문서). 랩 포리스트 기능 수준이 Windows Server 2016이라 조건은 충족했고, 상태를 확인한 뒤 켰습니다. 실행할 때도 되돌릴 수 없다는 경고가 나옵니다.

```powershell
'Recycle Bin (before): ' + [bool](Get-ADOptionalFeature 'Recycle Bin Feature').EnabledScopes
Enable-ADOptionalFeature 'Recycle Bin Feature' -Scope ForestOrConfigurationSet -Target ad.lab.test -Confirm:$false
'Recycle Bin (after) : ' + [bool](Get-ADOptionalFeature 'Recycle Bin Feature').EnabledScopes
```

[![AD 휴지통 켜기]({{ "/assets/images/2026/11/adsec-pc-13-fix-recyclebin.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-13-fix-recyclebin.jpg" | relative_url }}){:target="_blank"}

GUI로 하려면 Active Directory 관리 센터(dsac.exe)에서 도메인을 고르고 작업 창의 **Enable Recycle Bin**을 누르면 됩니다(문서). 이번에는 전후 상태를 한 화면에 남기려고 PowerShell로 실행했습니다.

#### 3-5. 정책 적용과 확인

```powershell
gpupdate /force
auditpol /get /category:*
```

[![gpupdate]({{ "/assets/images/2026/11/adsec-pc-14-gpupdate.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-14-gpupdate.jpg" | relative_url }}){:target="_blank"}

`auditpol`로 DC에 실제로 적용된 감사 설정이 위 표와 같은지 확인했습니다(조회).

[![auditpol 결과 1]({{ "/assets/images/2026/11/adsec-pc-15-auditpol-1.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-15-auditpol-1.jpg" | relative_url }}){:target="_blank"}

[![auditpol 결과 2]({{ "/assets/images/2026/11/adsec-pc-16-auditpol-2.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-16-auditpol-2.jpg" | relative_url }}){:target="_blank"}

### 4. 재진단

같은 명령으로 다시 진단했습니다. 위험도는 25입니다. 감사 값을 보정한 뒤 한 번 더 돌린 결과도 25로 같았습니다(조회).

[![조치 후 지표]({{ "/assets/images/2026/11/adsec-pc-17-pc-indicators-after.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-17-pc-indicators-after.jpg" | relative_url }}){:target="_blank"}

| 조치 | 해소된 항목 | 근거 |
|---|---|---|
| LAN Manager 인증 수준 | NTLMv1·LM 허용 (-15) | 조회 |
| DC 고급 감사 정책 | 핵심 이벤트 미수집 (-10) | 조회 |
| 최소 암호 길이 14 | 8자 미만 정책 (-10) | 조회 |
| AD 휴지통 | 휴지통 미사용 (-10) | 조회 |

[![조치 후 Stale Object]({{ "/assets/images/2026/11/adsec-pc-18-pc-stale-after.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-18-pc-stale-after.jpg" | relative_url }}){:target="_blank"}

[![조치 후 Anomalies]({{ "/assets/images/2026/11/adsec-pc-19-pc-anomalies-after.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-19-pc-anomalies-after.jpg" | relative_url }}){:target="_blank"}

### 5. 남겨 둔 항목

| 항목 | 점수 | 남긴 이유 |
|---|---|---|
| AES 미지원 서비스 계정 14개 | +10 | 계정마다 쓰는 서비스를 확인해야 합니다. 앞 글의 RC4·DES 항목과 같이 Kerberos 암호화 사용 현황을 먼저 보고 바꿀 계획입니다. |
| LAPS 미설치 | +15 | 로컬 관리자 비밀번호를 관리할 클라이언트 구성과 함께 적용할 과제로 남겼습니다. |
| Hardened Paths 변경 | +5 | 어떤 설정이 바뀌었는지 아직 원인을 확인하지 않았습니다. 확인한 뒤 따로 정리하겠습니다. |
| DC 1대, 서브넷 미등록 | +5, +5 | 랩을 최소 구성으로 만든 데서 온 항목이라 점수와 별개로 기록만 했습니다. |

### 6. 정리

Purple Knight와 PingCastle은 같은 AD를 봐도 짚는 항목이 달랐습니다. Purple Knight 결과로는 특권 계정 정책을 고쳤고, 이번 PingCastle 결과에서는 일반 계정에 적용되는 도메인 정책, DC 감사 정책, NTLM 설정에 점수가 붙었습니다.

이번 조치 중 NTLM 제한과 암호 길이는 랩에서는 바로 적용할 수 있었지만, 운영 환경에서는 사용자와 오래된 시스템에 영향이 큰 변경입니다. 점검 도구가 알려 주는 것은 "무엇이 위험한가"까지이고, "언제 어떤 순서로 바꿀 수 있는가"는 사용 현황을 보고 정해야 한다는 점을 다시 확인했습니다.

## 참고 문서

- [System audit policy recommendations](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/audit-policy-recommendations)
- [Network security: LAN Manager authentication level (Policy CSP)](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-localpoliciessecurityoptions#networksecurity_lanmanagerauthenticationlevel)
- [Audit: Force audit policy subcategory settings (Policy CSP)](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-localpoliciessecurityoptions#audit_forceauditpolicysubcategorysettingstooverrideauditpolicycategorysettings)
- [Enable and use Active Directory Recycle Bin](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/adac/active-directory-recycle-bin)
