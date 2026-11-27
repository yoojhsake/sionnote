---
title: "[IAM] Purple Knight와 PingCastle을 함께 써 보고 정리한 활용법과 최근 AD 보안 이슈"
date: 2026-11-28 02:40:00 +0900
categories: [iam]
phase: AD 보안 실습
seq: 3
tags: [IAM, Active Directory, AD 보안, Purple Knight, PingCastle, Kerberos, AD CS]
excerpt: "같은 랩을 두 도구로 점검해 보니 짚는 항목과 점수 방식이 달랐다. 어디에 어떤 도구를 쓸지 정리하고, 최근 AD 보안 이슈 3건을 랩에서 직접 테스트해 영향 여부와 운영 활용 방안을 정리했다"
toc: true
---

같은 랩 AD를 Purple Knight와 PingCastle로 차례로 점검해 보니, 두 도구는 짚는 항목도 점수를 매기는 방식도 달랐습니다. 두 도구를 어디에 쓰면 좋은지 정리하고, 최근 나온 AD 보안 이슈 3건이 이 랩에 해당하는지 직접 테스트해서 운영에서 쓸 확인 방법까지 정리했습니다.

## 요약

- 두 도구는 서로를 대신하지 못함. 한 도구 결과만 보고 고치면 조치 범위가 좁아질 수 있음
- 처음 상태를 보고 조치 순서를 정할 때는 Purple Knight, 같은 조건으로 다시 돌려 남은 위험을 줄일 때는 PingCastle이 편했음
- RC4: PingCastle이 표시한 후보 14개와 달리, 실제 서비스 티켓 1,263건은 모두 AES256이었음. 후보와 실제 사용을 맞춰 봐야 정리 순서가 나옴
- BadSuccessor: 랩은 스키마 88이라 해당 없음. 다만 모든 개체를 만들 수 있는 OU 권한 1건을 찾아 2025 DC 도입 전 정리 대상으로 둠
- Certighost: 일반 사용자의 컴퓨터 계정 생성이 할당량 10에서는 성공, 0에서는 거부됨을 확인함. 할당량은 전제 조건 하나를 막을 뿐이고 본 조치는 CA 패치

> 근거 표기: 조회 = 이 랩에서 직접 읽은 값(이번 글의 테스트와 앞 두 글의 결과) · 문서 = Microsoft 공식 문서·공지, 그리고 취약점을 발표·분석한 기관의 공개 자료와 보안 매체 보도(근거 자료에 출처를 적음) · 추정 = 근거를 바탕으로 한 판단. 개인 실습용 도메인(ad.lab.test)의 서버·계정 이름은 그대로 보이고, 이벤트 화면의 클라이언트 IP는 회색 상자로 가렸습니다. 도식은 랩 결과와 근거 자료를 바탕으로 직접 그렸습니다.

---

## 전체 기록

### 1. 두 도구를 써 보고 느낀 차이

같은 랩(ad.lab.test, DC 1대, Windows Server 2022)을 Purple Knight Community 5.1로 먼저 진단하고 고친 뒤, PingCastle 3.5.1.33으로 다시 점검했습니다(조회). PingCastle은 Purple Knight 조치를 마친 상태에서 돌렸기 때문에, PingCastle 항목은 Purple Knight 조치 뒤에도 남아 있던 것들입니다.

<picture><source media="(max-width: 640px)" srcset="{{ "/assets/images/2026/11/adsec-tt-d1-two-tools-m.png" | relative_url }}"><img src="{{ "/assets/images/2026/11/adsec-tt-d1-two-tools.png" | relative_url }}" alt="Purple Knight와 PingCastle로 진단, 조치, 재진단한 흐름" loading="lazy"></picture>

| 항목 | Purple Knight | PingCastle |
|---|---|---|
| 결과 표시 | 백분율 점수와 등급, 항목별 심각도 | 위험도 0~100, 네 지표 중 가장 높은 값이 전체 위험도 |
| 점검 범위 | 6개 분야 152개 항목(AD 위임, 계정, AD 인프라, 그룹 정책, Kerberos, 하이브리드) | 4개 지표(Stale Object, Privileged Accounts, Trusts, Anomalies) |
| 실행 방식 | GUI 마법사(대상 선택 → 항목 선택 → 실행) | 명령 한 줄(`--healthcheck`), 결과는 HTML 보고서 |
| 막힌 곳 | 꺼 둔 서비스는 원격으로 확인하지 못해 "Indicators failed to run"으로 표시됨 | 4.1.2.0은 이 서버에서 CET 오류로 실행되지 않아 3.5.1.33을 씀 |

두 도구가 같은 문제를 다른 쪽에서 짚은 경우도 있었습니다(조회).

| 문제 | Purple Knight | PingCastle |
|---|---|---|
| RC4 | DC가 RC4·DES 암호화를 허용함 (High) | AES를 지원하지 않는 서비스 계정 14개 (+10) |
| 비밀번호 길이 | 특권 계정에 약한 비밀번호 정책 적용 (Critical) | 최소 길이 8자 미만 정책이 있음 (+10) |

[![Purple Knight 첫 진단의 노출 항목]({{ "/assets/images/2026/11/adsec-pk-06-pk-ioe-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-06-pk-ioe-before.jpg" | relative_url }}){:target="_blank"}

[![PingCastle Stale Objects의 AES 항목]({{ "/assets/images/2026/11/adsec-pc-03-pc-stale-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-03-pc-stale-before.jpg" | relative_url }}){:target="_blank"}

비밀번호는 Purple Knight 결과를 보고 특권 계정에만 세분화된 암호 정책(최소 15자)을 걸었습니다. 그런데 PingCastle은 일반 계정에 적용되는 도메인 기본 정책이 7자 그대로라는 점을 짚었습니다. 한 도구 결과만 보고 고쳤다면 일반 계정 정책은 그대로 남았을 것입니다.

#### Purple Knight

- **좋았던 점:** 항목마다 심각도와 조치 안내가 같이 나와서 처음 우선순위를 잡기 쉬웠습니다. SPN·UPN 쓰기 권한 항목을 열면 탐지된 ACE 430개의 목록이 나와서, 대부분이 Exchange 그룹 권한이라는 것까지 확인했습니다.
- **아쉬웠던 점:** 꺼 둔 서비스는 "통과"가 아니라 "실행 실패"로 나와서, 실제 상태는 서비스 조회로 따로 확인해야 했습니다. 이번에는 GUI로만 실행해서, 다시 돌릴 때마다 같은 선택을 반복했습니다.

#### PingCastle

- **좋았던 점:** 위험도가 네 지표 중 가장 높은 값이라, 남은 점수가 어디서 오는지 바로 보였습니다. 규칙마다 대상 계정 목록까지 보고서에 남아서, 아래 3-1처럼 후보를 하나씩 확인할 수 있었습니다.
- **아쉬웠던 점:** 가장 높은 지표가 그대로면 다른 지표를 고쳐도 전체 위험도가 움직이지 않습니다. 감사 정책은 PingCastle이 요구한 13개 하위 범주를 기준으로 넣었다가, Microsoft 권고표와 비교해 실패 감사 등 8곳을 고쳐 다시 적용했습니다.

[![PingCastle 재진단 후 남은 Anomalies]({{ "/assets/images/2026/11/adsec-pc-19-pc-anomalies-after.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-19-pc-anomalies-after.jpg" | relative_url }}){:target="_blank"}

### 2. 어디에 어떻게 쓰면 좋은가

| 상황 | 먼저 쓸 도구 | 이유 |
|---|---|---|
| 처음 맡은 도메인의 상태를 볼 때 | Purple Knight | 심각도와 조치 안내로 첫 조치 목록을 만들기 쉬움 |
| 권한·위임 구조를 볼 때 | Purple Knight | ACL, 위임, Kerberos 항목을 자세히 열어 볼 수 있음 |
| 조치 후 남은 위험을 줄일 때 | PingCastle | 남은 점수의 구성이 바로 보여 다음 순서를 정하기 쉬움 |
| 같은 조건으로 다시 점검할 때 | PingCastle | 명령 한 줄로 실행됨 |

<picture><source media="(max-width: 640px)" srcset="{{ "/assets/images/2026/11/adsec-tt-d2-howto-m.png" | relative_url }}"><img src="{{ "/assets/images/2026/11/adsec-tt-d2-howto.png" | relative_url }}" alt="두 도구를 함께 쓰는 순서와 네 갈래 분류" loading="lazy"></picture>

분류 기준은 [앞 글의 운영 기준]({{ "/iam/ad-lab-purple-knight/" | relative_url }}#7-운영-관점에서-정한-조치-기준)과 같습니다. 주의할 점도 있습니다.

- 점수는 목표가 아니라 남은 위험이 어디 있는지 보는 지표입니다. 점수가 잘 줄어드는 항목부터 고르면 정작 위험한 항목이 뒤로 밀립니다.
- 도구가 요구하는 값과 Microsoft 권고가 다를 수 있습니다. 감사 정책처럼 기준표가 있는 항목은 둘을 대조합니다.
- 도구가 표시한 대상은 후보입니다. 아래 3-1처럼 실제 사용 기록과 맞춰 봐야 정리 순서가 나옵니다.
- 운영 환경에서는 도구를 반입하고 실행하는 것 자체도 승인을 받아야 하는 작업으로 다루는 것이 맞다고 봅니다(추정).

### 3. 최근 AD 보안 이슈를 랩에서 직접 확인하기

이 글을 쓰면서 확인한 이슈 가운데, 앞 두 글의 결과와 직접 닿는 3건을 골라 랩에서 테스트했습니다. 이슈마다 내용, 랩 테스트, 운영 활용 방안 순서로 정리했습니다.

<picture><source media="(max-width: 640px)" srcset="{{ "/assets/images/2026/11/adsec-tt-d3-issue-map-m.png" | relative_url }}"><img src="{{ "/assets/images/2026/11/adsec-tt-d3-issue-map.png" | relative_url }}" alt="이슈 3건의 랩 확인 결과와 운영 판단" loading="lazy"></picture>

| 테스트 | 방법 | 결과 | 근거 |
|---|---|---|---|
| DC 업데이트 수준 | PowerShell(레지스트리, 업데이트 목록) | 빌드 20348.587, 최근 업데이트 2022-03-03 | 조회 |
| RC4 감사 이벤트 201~209 | PowerShell(시스템 로그 집계) | 0건 | 조회 |
| 실제 서비스 티켓 암호화 형식 | 이벤트 뷰어(4769 상세) + PowerShell(집계) | 1,263건 모두 0x12(AES256) | 조회 |
| PingCastle AES 후보 14개 | PingCastle 보고서 화면 | 사용자 11, 컴퓨터 3 | 조회 |
| dMSA 사용 가능 여부 | PowerShell(스키마 버전, 클래스 조회) | 스키마 88, dMSA 클래스 0건 | 조회 |
| OU 하위 개체 생성 권한 | PowerShell(ACL 집계) + ADUC 보안 탭 | 모든 개체 생성 권한 1건 | 조회 |
| Enterprise CA 존재 | PowerShell(Enrollment Services 조회) | 0개 | 조회 |
| 일반 사용자 컴퓨터 계정 생성 | PowerShell(임시 사용자로 시도) | 할당량 10 성공, 0 거부 | 조회 |

집계처럼 GUI로 한 번에 볼 수 없는 것만 PowerShell로 했습니다. 테스트는 모두 조회이거나, 바꾼 값을 테스트 직후 원래대로 돌리는 방식으로 했습니다.

#### 3-1. Kerberos RC4 단계적 비활성화 (CVE-2026-20833)

**내용**

Microsoft는 Kerberos에서 RC4를 단계적으로 끄고 있습니다. 2026년 1월 감사 단계, 4월 기본 적용(값이 없는 계정은 AES만, 0x18), 7월에는 임시 복귀 설정이 없어지고 RC4를 명시한 계정만 RC4 티켓을 받습니다(문서).

<picture><source media="(max-width: 640px)" srcset="{{ "/assets/images/2026/11/adsec-tt-d4-rc4-m.png" | relative_url }}"><img src="{{ "/assets/images/2026/11/adsec-tt-d4-rc4.png" | relative_url }}" alt="RC4 단계적 비활성화 일정과 랩 DC 확인 값" loading="lazy"></picture>

**랩 테스트 1: 이 DC는 어느 단계에 있나**

단계 적용은 업데이트를 받아야 시작되므로, DC의 빌드와 업데이트부터 확인했습니다.

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' | Format-List ProductName,CurrentBuild,UBR
Get-HotFix | Sort-Object InstalledOn | Select-Object -Last 3 HotFixID,Description,InstalledOn | Format-Table -AutoSize
```

[![DC 빌드와 최근 업데이트]({{ "/assets/images/2026/11/adsec-tt-01-os-build.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-01-os-build.jpg" | relative_url }}){:target="_blank"}

빌드는 20348.587이고 최근 업데이트는 2022년 3월입니다(조회). 인터넷이 없는 랩이라 2026년 업데이트가 들어가지 않은 상태입니다. 그래서 감사 이벤트 201~209도 확인했습니다.

```powershell
(Get-WinEvent -FilterHashtable @{LogName='System';Id=201..209} -EA SilentlyContinue | Measure-Object).Count
klist purge | Out-Null; klist get cifs/lab-out-srv.ad.lab.test | Select-String 'Server:|KerbTicket'
```

[![감사 이벤트 0건과 새로 받은 티켓의 암호화 형식]({{ "/assets/images/2026/11/adsec-tt-02-rc4-events-klist.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-02-rc4-events-klist.jpg" | relative_url }}){:target="_blank"}

감사 이벤트는 0건이고, 새로 받은 TGT와 서비스 티켓은 둘 다 AES-256입니다(조회).

**랩 테스트 2: 실제로 RC4 티켓이 나가고 있나**

이벤트 4769의 Ticket Encryption Type이 `0x17`이면 RC4, `0x12`면 AES256입니다(문서). 먼저 이벤트 뷰어에서 보안 로그를 4769로 필터해 한 건을 열어 봤습니다.

[![이벤트 4769 상세의 Ticket Encryption Type]({{ "/assets/images/2026/11/adsec-tt-05-4769-event-gui.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-05-4769-event-gui.jpg" | relative_url }}){:target="_blank"}

이벤트 뷰어는 한 건씩만 볼 수 있어서, 전체 분포는 PowerShell로 집계했습니다. 운영 환경에서도 그대로 쓸 수 있는 조회 스크립트입니다.

```powershell
# 4769(서비스 티켓)를 티켓 암호화 형식별로 집계 (조회만 함)
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4769} -MaxEvents 2000 | ForEach-Object {
    $d = ([xml]$_.ToXml()).Event.EventData.Data
    [pscustomobject]@{
        Enc     = ($d | ? { $_.Name -eq 'TicketEncryptionType' }).'#text'
        Service = ($d | ? { $_.Name -eq 'ServiceName' }).'#text'
    }
} | Group-Object Enc | Select-Object Count,@{n='TicketEncryptionType';e={$_.Name}} | Format-Table -AutoSize

# 집계 대상 기간
$e = Get-WinEvent -FilterHashtable @{LogName='Security';Id=4769} -MaxEvents 2000
'Oldest: ' + $e[-1].TimeCreated + ' / Newest: ' + $e[0].TimeCreated
```

[![4769 티켓 암호화 형식 집계]({{ "/assets/images/2026/11/adsec-tt-04-4769-enc-summary.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-04-4769-enc-summary.jpg" | relative_url }}){:target="_blank"}

[![집계한 4769 이벤트의 기간]({{ "/assets/images/2026/11/adsec-tt-03-4769-range.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-03-4769-range.jpg" | relative_url }}){:target="_blank"}

약 3.5일 동안(VM 시각 기준 11/23 21:22 ~ 11/27 10:20) 나간 서비스 티켓 1,263건이 모두 `0x12`였고, RC4(`0x17`)는 없었습니다(조회).

**랩 테스트 3: PingCastle이 말한 14개는 누구인가**

PingCastle 보고서에서 규칙을 열어 보면, 2026년 RC4 단계 변경을 직접 언급하며 영향받을 수 있는 계정을 찾는 규칙(S-AesNotEnabled)이라고 설명합니다(조회).

[![PingCastle S-AesNotEnabled 규칙 설명]({{ "/assets/images/2026/11/adsec-tt-06-pc-aes-rule.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-06-pc-aes-rule.jpg" | relative_url }}){:target="_blank"}

대상 목록은 보고서의 User information과 Computer information에 있습니다. 사용자 11개(Administrator, Exchange 모니터링 사서함 HealthMailbox 9개, popuser)와 컴퓨터 3개(DC, Exchange, 클라이언트)였습니다(조회).

[![PingCastle이 표시한 사용자 목록]({{ "/assets/images/2026/11/adsec-tt-07-pc-aes-users.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-07-pc-aes-users.jpg" | relative_url }}){:target="_blank"}

Administrator는 비밀번호 마지막 변경 시각이 계정 생성 시각보다 앞섭니다(조회). AES 키는 비밀번호를 설정하거나 바꿀 때 만들어지므로(문서), 도메인을 만들기 전 로컬 계정의 비밀번호를 그대로 쓰고 있어 AES 키가 없을 수 있다고 봅니다(추정). 반면 SPN이 있는 개체를 조회하면 컴퓨터 3개는 `msDS-SupportedEncryptionTypes`가 28(RC4+AES128+AES256)입니다.

```powershell
Get-ADObject -LDAPFilter '(servicePrincipalName=*)' -Properties 'msDS-SupportedEncryptionTypes' |
  Select-Object Name,ObjectClass,@{n='EncTypes';e={$_.'msDS-SupportedEncryptionTypes'}} |
  Sort-Object ObjectClass,Name | Format-Table -AutoSize
```

[![SPN이 있는 개체와 암호화 형식 값]({{ "/assets/images/2026/11/adsec-tt-08-spn-enctypes.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-08-spn-enctypes.jpg" | relative_url }}){:target="_blank"}

**운영 활용 방안**

- 도구가 표시한 14개는 "확인할 후보"이고, 4769 집계는 "지금 실제로 쓰이는 방식"입니다. 이 랩처럼 후보는 있지만 RC4 사용이 0건이면, 업데이트 전에 장애가 날 대상은 없다는 근거가 됩니다(추정).
- 운영 환경에서는 업데이트 적용 전에 위 집계 스크립트를 DC마다 돌리고, `0x17`이 나온 서비스부터 정리합니다. 기간은 월말 배치처럼 드물게 도는 작업이 잡히도록 길게 잡습니다(추정).
- AES 키가 없을 수 있는 계정(이 랩의 Administrator처럼 도메인 생성 전부터 쓰던 계정)은 비밀번호를 다시 설정하면 AES 키가 만들어집니다(문서). 랩에서는 비밀번호를 바꾸지 않았고, 운영에서는 계정 담당자와 일정을 잡아 진행할 항목입니다.
- 업데이트 후에는 시스템 로그의 201~209를 같은 방식으로 집계해 남은 RC4 의존을 확인합니다(문서).

#### 3-2. BadSuccessor (dMSA, CVE-2025-53779)

**내용**

Windows Server 2025에서 새로 나온 위임된 관리 서비스 계정(dMSA)을 악용하는 기법입니다. OU 하나에 대한 권한만 있으면 그 안에 dMSA를 만들고 다른 계정의 후계로 연결해, 대상 계정(DC나 Domain Admins 포함)의 권한과 Kerberos 키를 얻을 수 있었습니다. 2025년 8월 패치 뒤에는 한쪽에서만 건 연결로는 티켓을 얻지 못하지만, 대상 개체까지 이미 장악했다면 여전히 쓸 수 있다고 분석됐습니다(문서).

<picture><source media="(max-width: 640px)" srcset="{{ "/assets/images/2026/11/adsec-tt-d5-badsuccessor-m.png" | relative_url }}"><img src="{{ "/assets/images/2026/11/adsec-tt-d5-badsuccessor.png" | relative_url }}" alt="BadSuccessor 경로와 랩에서 찾은 권한" loading="lazy"></picture>

**랩 테스트 1: 이 도메인에서 dMSA를 쓸 수 있나**

dMSA는 Windows Server 2025 DC가 있어야 쓸 수 있고, 스키마 버전은 2019·2022가 88, 2025가 91입니다(문서).

```powershell
(Get-ADObject (Get-ADRootDSE).schemaNamingContext -Properties objectVersion).objectVersion
(Get-ADObject -SearchBase (Get-ADRootDSE).schemaNamingContext -LDAPFilter '(lDAPDisplayName=msDS-DelegatedManagedServiceAccount)' | Measure-Object).Count
(Get-ADDomain).DomainMode
```

[![스키마 버전과 dMSA 클래스 조회]({{ "/assets/images/2026/11/adsec-tt-09-schema-dmsa.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-09-schema-dmsa.jpg" | relative_url }}){:target="_blank"}

스키마 88, dMSA 클래스 0건, 도메인 기능 수준 2016이라 이 랩에는 직접 해당하지 않습니다(조회).

**랩 테스트 2: OU에 개체를 만들 수 있는 계정은 누구인가**

해당하지 않더라도, 공격의 출발점인 "OU 하위 개체 생성 권한"은 지금도 확인할 수 있습니다. 기본 관리자 그룹을 뺀 나머지를 집계했습니다.

```powershell
# OU마다 하위 개체 생성(CreateChild) 또는 모든 권한(GenericAll)을 가진 주체 집계 (조회만 함)
Get-ADOrganizationalUnit -Filter * | ForEach-Object {
    $ou = $_
    (Get-Acl "AD:$($ou.DistinguishedName)").Access | Where-Object {
        $_.AccessControlType -eq 'Allow' -and
        $_.ActiveDirectoryRights -match 'CreateChild|GenericAll' -and
        $_.IdentityReference -notmatch 'Domain Admins|Enterprise Admins|SYSTEM|BUILTIN\\Administrators'
    } | ForEach-Object { [pscustomobject]@{ Who = $_.IdentityReference.Value; OU = $ou.Name } }
} | Group-Object Who |
  Select-Object @{n='OUs';e={($_.Group.OU | Sort-Object -Unique).Count}},@{n='ACEs';e={$_.Count}},@{n='Principal';e={$_.Name}} |
  Sort-Object OUs -Descending | Format-Table -AutoSize
```

[![OU 하위 개체 생성 권한 집계]({{ "/assets/images/2026/11/adsec-tt-10-ou-createchild.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-10-ou-createchild.jpg" | relative_url }}){:target="_blank"}

OU 3개 모두에 Exchange 그룹 3개(Organization Management, Exchange Windows Permissions, Exchange Servers)의 생성 권한이 있었고, Account Operators와 Print Operators는 2개 OU에 있었습니다(조회). 생성 권한은 특정 개체 유형으로 제한할 수 있어서, "어떤 개체든 만들 수 있는" 권한(ObjectType이 비어 있는 ACE)만 다시 골랐습니다.

```powershell
Get-ADOrganizationalUnit -Filter * | ForEach-Object {
    $ou = $_
    (Get-Acl "AD:$($ou.DistinguishedName)").Access | Where-Object {
        $_.AccessControlType -eq 'Allow' -and
        $_.ActiveDirectoryRights -match 'CreateChild|GenericAll' -and
        $_.ObjectType -eq [guid]::Empty -and
        $_.IdentityReference -notmatch 'Domain Admins|Enterprise Admins|SYSTEM|BUILTIN\\Administrators'
    } | ForEach-Object { [pscustomobject]@{ OU = $ou.Name; Principal = $_.IdentityReference.Value; Rights = $_.ActiveDirectoryRights; Inherit = $_.InheritanceType } }
} | Format-Table -AutoSize
```

[![모든 개체를 만들 수 있는 OU 권한]({{ "/assets/images/2026/11/adsec-tt-11-ou-anyclass.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-11-ou-anyclass.jpg" | relative_url }}){:target="_blank"}

결과는 1건으로, Organization Management 그룹이 Microsoft Exchange Security Groups OU에 모든 권한(GenericAll)을 갖고 있었습니다. 나머지 생성 권한은 모두 개체 유형이 지정된 ACE였습니다(조회). Active Directory 사용자 및 컴퓨터에서 보기 > 고급 기능을 켜고, OU 속성 > 보안 탭에서도 같은 권한이 보입니다.

[![ADUC 보안 탭의 Organization Management 권한]({{ "/assets/images/2026/11/adsec-tt-12-ou-security-gui.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-12-ou-security-gui.jpg" | relative_url }}){:target="_blank"}

**운영 활용 방안**

- Windows Server 2025 DC를 들이기 전에 위 두 스크립트로 OU 생성 권한 보유자를 목록으로 만들고, 업무에 필요한 범위인지 확인합니다(추정).
- 이 랩의 Organization Management처럼 넓은 권한을 가진 애플리케이션 관리 그룹은 구성원을 최소로 두고 Tier 0 계정처럼 관리합니다(추정).
- 2025 DC가 있다면 패치를 먼저 적용하고, dMSA 생성과 연결 속성 변경을 Tier 0 관리자로 제한하고 SACL로 감사합니다(문서).
- 앞 글에서 Exchange 관련 ACE 430개를 바로 지우지 않고 남겨 둔 것도 같은 맥락입니다. 지금 당장 악용 경로가 아닌 넓은 권한도 새 기능이 들어오면 경로가 될 수 있어서, 보류 항목은 이번처럼 새 이슈가 나올 때마다 다시 봅니다.

#### 3-3. Certighost (AD CS, CVE-2026-54121)

**내용**

Enterprise CA가 인증서 등록을 처리하면서 요청자가 지정한 호스트로 되묻는 동작(chase)이 있는데, 그 호스트가 진짜 DC인지 확인하지 않았습니다. 그래서 일반 도메인 계정으로 DC 인증서를 받아 DC로 인증하고, DCSync로 krbtgt 비밀까지 가져갈 수 있었습니다. 2026년 7월 14일 보안 업데이트로 패치됐고, Windows Server 2012부터 2025까지 영향을 받습니다(문서).

<picture><source media="(max-width: 640px)" srcset="{{ "/assets/images/2026/11/adsec-tt-d6-certighost-m.png" | relative_url }}"><img src="{{ "/assets/images/2026/11/adsec-tt-d6-certighost.png" | relative_url }}" alt="Certighost 전제 조건과 랩에서 막힌 지점" loading="lazy"></picture>

**랩 테스트 1: CA가 있고, 할당량은 얼마인가**

```powershell
(Get-ADObject (Get-ADDomain).DistinguishedName -Properties 'ms-DS-MachineAccountQuota').'ms-DS-MachineAccountQuota'
$pks = "CN=Public Key Services,CN=Services,$((Get-ADRootDSE).configurationNamingContext)"
Get-ADObject -SearchBase $pks -SearchScope OneLevel -Filter * | Select-Object Name | Format-Table -AutoSize
(Get-ADObject -SearchBase "CN=Enrollment Services,$pks" -Filter "objectClass -eq 'pKIEnrollmentService'" | Measure-Object).Count
```

[![MachineAccountQuota와 Enterprise CA 조회]({{ "/assets/images/2026/11/adsec-tt-13-maq-ca.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-13-maq-ca.jpg" | relative_url }}){:target="_blank"}

할당량은 앞 글에서 바꾼 0 그대로이고, 공개 키 서비스 컨테이너는 있지만 등록된 Enterprise CA는 0개입니다(조회). CA 쪽 단계는 이 랩에서 해당하지 않습니다.

**랩 테스트 2: 할당량이 정말 막아 주나**

값만 보고 끝내지 않고, 일반 사용자로 컴퓨터 계정 생성을 직접 시도했습니다. 비밀번호를 무작위로 만든 임시 사용자(Domain Users만 소속)를 만들고, 할당량을 10으로 잠시 올렸다가 0으로 되돌려 같은 명령을 두 번 실행했습니다.

```powershell
# 1) 임시 일반 사용자 (비밀번호는 무작위 생성, 화면에 표시하지 않음)
Add-Type -AssemblyName System.Web
$pw   = ConvertTo-SecureString ([System.Web.Security.Membership]::GeneratePassword(24,4)) -AsPlainText -Force
New-ADUser -Name 'maq-test' -SamAccountName 'maq-test' -AccountPassword $pw -Enabled $true
$cred = New-Object System.Management.Automation.PSCredential("$((Get-ADDomain).NetBIOSName)\maq-test", $pw)

# 2) 그 사용자 권한으로 컴퓨터 계정 생성 시도
function MAQ { 'MAQ = ' + (Get-ADObject (Get-ADDomain).DistinguishedName -Properties 'ms-DS-MachineAccountQuota').'ms-DS-MachineAccountQuota' }
function Try-Create {
    try {
        New-ADComputer -Name 'MAQTEST01' -SamAccountName 'MAQTEST01$' -DNSHostName 'MAQTEST01.ad.lab.test' `
          -ServicePrincipalNames 'HOST/MAQTEST01','HOST/MAQTEST01.ad.lab.test' `
          -AccountPassword $pw -Enabled $true -Credential $cred -ErrorAction Stop
        'Result: created (by ' + $cred.UserName + ')'
    } catch { 'Result: ' + $_.Exception.Message }
}

# 3) 할당량 10에서 시도 → 만든 주체 확인
Set-ADDomain (Get-ADDomain) -Replace @{'ms-DS-MachineAccountQuota'=10}; MAQ; Try-Create
Get-ADComputer MAQTEST01 -Properties 'mS-DS-CreatorSID' |
  Select-Object Name,@{n='CreatedBy (mS-DS-CreatorSID)';e={$_.'mS-DS-CreatorSID'.Translate([System.Security.Principal.NTAccount]).Value}}

# 4) 지우고 할당량 0으로 되돌린 뒤 같은 명령
Remove-ADComputer MAQTEST01 -Confirm:$false
Set-ADDomain (Get-ADDomain) -Replace @{'ms-DS-MachineAccountQuota'=0}; MAQ; Try-Create

# 5) 정리
Remove-ADUser maq-test -Confirm:$false; Remove-Variable pw,cred
```

[![할당량 10에서 일반 사용자가 컴퓨터 계정을 만든 결과]({{ "/assets/images/2026/11/adsec-tt-14-maq10-created.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-14-maq10-created.jpg" | relative_url }}){:target="_blank"}

[![만든 주체 확인과 할당량 0에서 거부된 결과]({{ "/assets/images/2026/11/adsec-tt-15-maq0-blocked.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-15-maq0-blocked.jpg" | relative_url }}){:target="_blank"}

할당량 10에서는 일반 사용자가 컴퓨터 계정을 만들었고, AD에 남은 만든 주체(`mS-DS-CreatorSID`)도 그 사용자였습니다. 같은 명령이 할당량 0에서는 "허용된 컴퓨터 계정 수를 초과했다"는 오류로 거부됐습니다(조회).

[![테스트 후 정리 확인]({{ "/assets/images/2026/11/adsec-tt-16-cleanup.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-16-cleanup.jpg" | relative_url }}){:target="_blank"}

테스트 사용자와 컴퓨터는 남아 있지 않고, 할당량은 0으로 돌아갔습니다(조회).

<details markdown="1">
<summary>처음 시도에서 막힌 점</summary>

처음에는 `-DNSHostName`과 `-ServicePrincipalNames` 없이 실행했는데, 할당량 0과 10 모두 "A required attribute is missing" 오류가 났습니다. 이 오류로는 할당량 때문인지 알 수 없어서, 두 속성을 넣어 할당량 10에서 먼저 성공하는 명령을 만든 뒤 같은 명령을 0에서 다시 실행했습니다. 그래서 위 결과의 차이는 할당량 값 하나에서 나온 것입니다(조회).

</details>

**운영 활용 방안**

- MachineAccountQuota를 0으로 두면 일반 사용자가 컴퓨터 계정을 새로 만드는 경로는 막힙니다. 도메인 가입은 권한을 위임받은 계정이 맡도록 절차를 먼저 정해 두고 바꿉니다(앞 글 ① 바로 조치).
- 다만 이미 제어하는 컴퓨터 계정이 있으면 이 단계를 건너뛸 수 있으므로, 본 조치는 모든 CA의 7월 업데이트 적용입니다(문서).
- 운영 환경에서는 위 Enrollment Services 조회로 CA 목록을 만들고, CA마다 업데이트 적용 여부와 CA 감사(이벤트 4886·4887)가 켜져 있는지 확인합니다. DC 계정 이름으로 발급된 과거 기록도 함께 봅니다(문서).
- 패치를 바로 못 하면 chase 플래그를 끄는 임시 조치가 있지만, 정상 등록이 깨질 수 있어 테스트 CA에서 먼저 검증합니다(문서).

### 4. 오래된 기능에서 왜 이제야 문제가 나오나

세 이슈와 이번 테스트를 놓고 보면 이유를 네 가지로 나눌 수 있었습니다(추정).

- **호환성 때문에 남겨 둔 기본값:** RC4와 MachineAccountQuota 10은 바로 바꾸면 끊기는 시스템이 있어 오래 유지됐습니다. 이번 테스트처럼 기본값 10이면 일반 사용자가 실제로 컴퓨터 계정을 만들 수 있고, 그게 다른 공격의 재료가 됩니다.
- **새 기능이 기존 권한 위에 올라감:** dMSA는 새 계정 유형이지만 기존 OU 위임 권한을 그대로 씁니다. 이 랩의 Organization Management 권한도 2022 도메인에서는 문제가 아니지만, 2025 DC가 들어오면 경로가 될 수 있습니다.
- **오래 있던 동작이 뒤늦게 확인됨:** Certighost는 Windows Server 2012부터 2025까지 영향을 받습니다. 오래 쓰던 등록 동작에서 나온 문제입니다.
- **찾는 쪽의 도구가 바뀜:** AI를 쓴 취약점 연구로 Windows 취약점이 한꺼번에 보고되고 있습니다(아래 5장).

### 5. AI는 어떻게 쓸 수 있나

<picture><source media="(max-width: 640px)" srcset="{{ "/assets/images/2026/11/adsec-tt-d7-ai-m.png" | relative_url }}"><img src="{{ "/assets/images/2026/11/adsec-tt-d7-ai.png" | relative_url }}" alt="AI로 늘어난 발견과 운영 병목, 쓰는 곳과 쓰지 않는 곳" loading="lazy"></picture>

#### 방어 쪽에서는 이미 쓰고 있음

- Microsoft는 2026년 5월, AI 에이전트 기반 취약점 탐색 시스템(MDASH)으로 Windows 네트워크·인증 스택에서 새 취약점 16건을 찾았다고 발표했습니다. 이 중 4건은 원격 코드 실행이 가능한 Critical이었습니다(문서).
- 2026년 10월 Microsoft 보안 블로그에는 AI 기반 연구로 2026년 5월부터 9월까지 Windows CVE 140건을 보고했고, 9월 보안 업데이트에만 52건이 들어갔다는 내용이 나옵니다. 같은 글은 발견보다 검증과 수정 속도가 병목이 된다고 정리했습니다(문서).

운영 쪽으로 옮기면, 패치가 더 자주 많이 나온다는 뜻입니다. 이 랩 DC처럼 업데이트가 몇 년 밀려 있으면 이번 3건 같은 변경과 패치를 한꺼번에 따라잡아야 합니다. 테스트 환경에서 확인하고 영향 범위를 정해 적용하는 절차가 얼마나 빨리 돌아가는지가 더 중요해진다고 봅니다(추정).

#### 운영자로서 쓰는 곳과 쓰지 않는 곳

| 쓰는 곳 | 쓰는 방식 |
|---|---|
| 긴 공지·연구 글 | 요점과 전제 조건을 먼저 정리하고, 원문과 공식 문서로 다시 확인 |
| 이벤트 ID·설정 이름 정리 | RC4 이벤트 201~209처럼 흩어진 값을 표로 정리 |
| 조회용 PowerShell 초안 | 랩에서 실행해 결과를 확인한 뒤에만 사용(이번 글의 집계 스크립트처럼 조회만 하는 것부터) |
| 점검 결과 분류 초안 | 운영 기준(①~④)으로 나눈 초안을 받고, 최종 분류는 영향도를 보고 직접 결정 |

- 운영 환경의 로그, 계정 이름, 구성 정보는 외부 AI 서비스에 넣지 않습니다.
- AI가 제안한 변경 명령은 확인 없이 운영에 적용하지 않습니다.
- 출처를 확인하지 못한 날짜와 수치는 쓰지 않습니다. 이 글의 날짜, CVE 번호, 수치는 근거 자료의 원문과 랩 조회 결과로 확인했습니다.

### 6. 정리

두 도구는 서로 다른 쪽을 비춰서, 하나만 썼다면 고친 범위가 좁아졌을 것입니다. 최근 이슈 3건을 랩에서 직접 확인해 보니, 도구가 표시한 RC4 후보는 실제 사용(4769)과 맞춰 봐야 의미가 있었고, Low였던 할당량 값은 실제로 일반 사용자의 계정 생성을 가르는 조건이었습니다.

점검 도구는 무엇이 위험한지를 알려 주고, 새 이슈는 그 위험이 언제 커지는지를 알려 줍니다. 그 사이를 메우는 것은 이번처럼 "우리 환경에 해당하는가"를 직접 확인하는 일이고, 무엇을 언제 바꿀지는 앞 글에서 정한 운영 기준으로 정합니다.

관련 글: [Purple Knight로 랩 AD를 진단하고 직접 고쳐 보기]({{ "/iam/ad-lab-purple-knight/" | relative_url }}) · [PingCastle로 같은 랩 AD를 다시 점검하고 남은 위험 줄이기]({{ "/iam/ad-lab-pingcastle/" | relative_url }})

### 근거 자료

<details markdown="1">
<summary>근거 자료 펼쳐 보기 (14건)</summary>

- **조회**: 두 도구의 점수와 항목, 앞 글 조치 결과(79% → 86%, 위험도 45 → 25, Exchange 관련 ACE 430개)
    - 출처: 앞 두 글([Purple Knight]({{ "/iam/ad-lab-purple-knight/" | relative_url }}), [PingCastle]({{ "/iam/ad-lab-pingcastle/" | relative_url }}))
- **조회**: DC 빌드 20348.587, 최근 업데이트 2022-03-03, 감사 이벤트 201~209 0건, 새 티켓 AES-256, 4769 1,263건 모두 0x12
    - 출처: lab-out-srv (PowerShell, 이벤트 뷰어)
- **조회**: PingCastle S-AesNotEnabled 규칙 설명과 대상 14개(사용자 11, 컴퓨터 3), SPN 개체의 msDS-SupportedEncryptionTypes 값
    - 출처: lab-out-srv (PingCastle 3.5.1.33 보고서, PowerShell)
- **조회**: 스키마 버전 88, dMSA 클래스 0건, 도메인 기능 수준 2016, OU 생성 권한 집계와 GenericAll 1건
    - 출처: lab-out-srv (PowerShell, Active Directory 사용자 및 컴퓨터)
- **조회**: MachineAccountQuota 0, Enterprise CA 0개, 할당량 10 생성 성공·0 거부, 테스트 후 정리
    - 출처: lab-out-srv (PowerShell)
- **문서**: RC4 단계별 일정(2026년 1월·4월·7월), DefaultDomainSupportedEncTypes 기본값, Kerberos 감사 이벤트 201~209, CVE-2026-20833
    - 출처: [What changed in RC4 with the January 2026 Windows update and why (Microsoft Tech Community)](https://techcommunity.microsoft.com/t5/core-infrastructure-and-security/what-changed-in-rc4-with-the-january-2026-windows-update-and-why/ba-p/4504732)
- **문서**: 4768·4769로 RC4 사용 확인, AES 키가 없는 계정은 비밀번호 재설정
    - 출처: [Detect and remediate RC4 usage in Kerberos](https://learn.microsoft.com/en-us/windows-server/security/kerberos/detect-remediate-rc4-kerberos)
- **문서**: 티켓 암호화 형식 0x12는 AES256-CTS-HMAC-SHA1-96, 0x17은 RC4-HMAC, AES 키는 비밀번호 설정·변경 때 생성
    - 출처: [4769(S, F): A Kerberos service ticket was requested](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4769)
- **문서**: 스키마 버전(2019·2022 = 88, 2025 = 91), dMSA는 Windows Server 2025 DC 필요
    - 출처: [Find the current Active Directory schema version](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/find-active-directory-schema)
    - 출처: [Delegated Managed Service Accounts FAQ](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/delegated-managed-service-accounts/delegated-managed-service-accounts-faq)
- **문서**: BadSuccessor 동작, CVE-2025-53779 패치 내용, 패치 후 남는 경로, 권고 사항
    - 출처: [BadSuccessor Is Dead: Analyzing the BadSuccessor Patch (Akamai)](https://www.akamai.com/blog/security-research/2025/aug/badsuccessor-is-dead-analyzing-badsuccessor-patch)
- **문서**: Certighost(CVE-2026-54121) 동작, 패치·공개 일자, 영향 버전, 전제 조건, 탐지 이벤트, 임시 조치
    - 출처: [CSA Research Note: Certighost](https://labs.cloudsecurityalliance.org/research/csa-research-note-certighost-adcs-domain-controller-imperson/)
    - 출처: [Certighost exploit lets low-privileged users impersonate domain controllers (The Hacker News)](https://thehackernews.com/2026/07/certighost-exploit-lets-low-privileged.html)
- **문서**: MachineAccountQuota 기본값 10
    - 출처: [Default limit to number of workstations a user can join to the domain](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/default-workstation-numbers-join-domain)
- **문서**: MDASH 발표와 Windows 취약점 16건
    - 출처: [Microsoft's agentic security system found four critical Windows RCE flaws (Help Net Security)](https://www.helpnetsecurity.com/2026/05/13/microsoft-mdash-agentic-ai-security-system/)
- **문서**: AI 기반 연구로 보고한 Windows CVE 140건(9월 52건), 검증·수정 속도가 병목이라는 정리
    - 출처: [3 lessons from frontier AI vulnerability research (Microsoft Security Blog)](https://www.microsoft.com/en-us/security/blog/2026/10/07/3-lessons-from-frontier-ai-vulnerability-research/)

</details>
