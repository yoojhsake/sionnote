---
title: "[IAM] Purple Knight·PingCastle 활용법과 최근 AD 보안 이슈 3건 랩 검증"
date: 2026-11-28 02:40:00 +0900
categories: [iam]
phase: AD 보안 실습
seq: 3
tags: [IAM, Active Directory, AD 보안, Purple Knight, PingCastle, Kerberos, AD CS]
excerpt: "내 랩에 점검 도구 두 개를 돌려 보니 짚는 곳이 달라 함께 쓰기로 했다. 최근 AD 보안 이슈 3건(RC4 비활성화, BadSuccessor, Certighost)은 랩에서 직접 테스트해 해당 여부와 운영 적용 방법을 정리했다"
toc: true
---

제 랩에 점검 도구 두 개를 돌려 보니 짚는 곳이 달랐습니다. 최근 나온 AD 보안 이슈 3건도 문서만 읽고 넘기지 않고, 제 랩에 해당하는지 직접 테스트했습니다.

## 요약

- 두 도구는 함께 씁니다. 처음 상태는 Purple Knight로, 조치 후 남은 위험은 PingCastle로 봅니다.
- RC4 비활성화: 도구가 꼽은 후보는 14개였지만, 서비스 티켓 1,263건을 직접 집계해 보니 전부 AES였습니다. 업데이트 전에는 후보 목록보다 실제 사용 기록(4769)을 먼저 봅니다.
- BadSuccessor: 제 랩은 해당이 없었습니다(스키마 88). 대신 공격 출발점이 될 수 있는 넓은 OU 권한 1건을 찾았습니다.
- Certighost: 제 랩엔 CA가 없습니다. 컴퓨터 계정 할당량을 0으로 바꾸니 일반 사용자의 생성 시도는 막혔지만, 원인이 CA에 있어 본 조치는 CA 패치입니다.

> 근거 표기: 조회 = 제 랩에서 직접 확인 · 문서 = Microsoft 문서와 취약점 발표·분석 자료 · 추정 = 근거를 바탕으로 한 제 판단. 실습 도메인(ad.lab.test) 이름은 그대로 두고, 클라이언트 IP는 가렸습니다.

---

## 전체 기록

### 1. 두 도구는 나눠서 씁니다

제 랩을 Purple Knight로 진단·조치한 뒤 PingCastle로 다시 점검했습니다(앞 두 글). 두 결과를 놓고 보니 쓰임새가 달랐습니다.

- 처음 맡은 도메인은 Purple Knight로 봅니다. 항목마다 심각도와 조치 안내가 있고, 권한·위임(ACL)을 자세히 열어 볼 수 있습니다.
- 조치한 뒤에는 PingCastle로 다시 봅니다. 남은 점수가 어디서 오는지 바로 보이고, 명령 한 줄로 다시 돌릴 수 있습니다.

점수 방향도 반대입니다. Purple Knight는 높을수록, PingCastle은 낮을수록 좋습니다. 계산 방식은 앞 두 글의 "점수 읽는 법"에 정리했습니다.

한 도구만 믿으면 놓치는 게 생깁니다. 저는 Purple Knight 결과를 보고 특권 계정 비밀번호 정책만 고쳤는데, PingCastle이 일반 계정 정책(7자)을 다시 짚었습니다(조회).

<picture><source media="(max-width: 640px)" srcset="{{ "/assets/images/2026/11/adsec-tt-d2-howto-m.png" | relative_url }}"><img src="{{ "/assets/images/2026/11/adsec-tt-d2-howto.png" | relative_url }}" alt="두 도구를 함께 쓰는 순서: 같은 시점 실행, 같은 원인 묶기, 네 갈래 분류, 재진단, 보류 기록" loading="lazy"></picture>

<details markdown="1">
<summary>두 도구 결과 화면 (앞 글 캡처)</summary>

[![Purple Knight 첫 진단의 노출 항목]({{ "/assets/images/2026/11/adsec-pk-06-pk-ioe-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pk-06-pk-ioe-before.jpg" | relative_url }}){:target="_blank"}

[![PingCastle Stale Objects의 AES 항목]({{ "/assets/images/2026/11/adsec-pc-03-pc-stale-before.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-03-pc-stale-before.jpg" | relative_url }}){:target="_blank"}

[![PingCastle 재진단 후 남은 Anomalies]({{ "/assets/images/2026/11/adsec-pc-19-pc-anomalies-after.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-pc-19-pc-anomalies-after.jpg" | relative_url }}){:target="_blank"}

- Purple Knight는 꺼 둔 서비스를 "통과"가 아니라 "실행 실패"로 표시해서, 실제 상태는 따로 조회했습니다.
- PingCastle이 요구한 감사 정책 13개는 Microsoft 권고와 달라서, 둘을 비교해 8곳을 고쳐 다시 적용했습니다.
- 분류 기준(① 바로 조치 ~ ④ 별도 승인)은 [앞 글]({{ "/iam/ad-lab-purple-knight/" | relative_url }}#7-운영-관점에서-정한-조치-기준)에 정리했습니다.

</details>

### 2. RC4 비활성화: 후보 14개, 실제 RC4 사용 0건

2026년 4월부터 암호화 형식을 따로 지정하지 않은 계정은 AES 티켓만 받고, 7월부터는 되돌릴 수도 없습니다(문서). RC4에 기대는 서비스가 남아 있으면 업데이트한 날 인증이 끊깁니다.

<picture><source media="(max-width: 640px)" srcset="{{ "/assets/images/2026/11/adsec-tt-d4-rc4-m.png" | relative_url }}"><img src="{{ "/assets/images/2026/11/adsec-tt-d4-rc4.png" | relative_url }}" alt="RC4 단계적 비활성화 일정과 랩 DC 확인 값" loading="lazy"></picture>

**제 랩에서 확인한 것(조회)**
- 제 DC는 2022년 3월 업데이트 상태라 이 변경이 아직 적용되지 않았습니다. 감사 이벤트(201~209)도 0건이었습니다.
- PingCastle은 AES 문제 후보로 사용자 11개, 컴퓨터 3개를 꼽았습니다.
- 3.5일 치 서비스 티켓(4769) 1,263건을 집계해 보니 전부 AES256(0x12)이었습니다.

[![4769 티켓 암호화 형식 집계: 1,263건 모두 0x12]({{ "/assets/images/2026/11/adsec-tt-04-4769-enc-summary.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-04-4769-enc-summary.jpg" | relative_url }}){:target="_blank"}

**운영에서는 이렇게 하겠습니다**
- 업데이트 전에 DC마다 4769를 집계해, 0x17(RC4)이 나온 서비스부터 정리하겠습니다. 도구가 준 후보 목록은 그다음입니다.
- 도메인을 만들기 전부터 쓰던 계정(제 랩의 Administrator 등)은 AES 키가 없을 수 있어 비밀번호를 다시 설정하겠습니다(문서).

<details markdown="1">
<summary>집계 스크립트</summary>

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

`0x12`는 AES256, `0x17`은 RC4입니다(문서).

</details>

<details markdown="1">
<summary>확인 과정 전체 (캡처 7장)</summary>

DC 빌드와 최근 업데이트:

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' | Format-List ProductName,CurrentBuild,UBR
Get-HotFix | Sort-Object InstalledOn | Select-Object -Last 3 HotFixID,Description,InstalledOn | Format-Table -AutoSize
```

[![DC 빌드와 최근 업데이트]({{ "/assets/images/2026/11/adsec-tt-01-os-build.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-01-os-build.jpg" | relative_url }}){:target="_blank"}

감사 이벤트 수와 새로 받은 티켓의 암호화 형식:

```powershell
(Get-WinEvent -FilterHashtable @{LogName='System';Id=201..209} -EA SilentlyContinue | Measure-Object).Count
klist purge | Out-Null; klist get cifs/lab-out-srv.ad.lab.test | Select-String 'Server:|KerbTicket'
```

[![감사 이벤트 0건과 AES-256 티켓]({{ "/assets/images/2026/11/adsec-tt-02-rc4-events-klist.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-02-rc4-events-klist.jpg" | relative_url }}){:target="_blank"}

이벤트 뷰어 > 보안 로그 > 현재 로그 필터링(4769) > 이벤트 하나 열기:

[![이벤트 4769 상세의 Ticket Encryption Type]({{ "/assets/images/2026/11/adsec-tt-05-4769-event-gui.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-05-4769-event-gui.jpg" | relative_url }}){:target="_blank"}

[![집계한 4769 이벤트의 기간]({{ "/assets/images/2026/11/adsec-tt-03-4769-range.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-03-4769-range.jpg" | relative_url }}){:target="_blank"}

PingCastle 보고서의 규칙 설명(2026년 RC4 변경을 직접 언급)과 대상 목록:

[![PingCastle S-AesNotEnabled 규칙 설명]({{ "/assets/images/2026/11/adsec-tt-06-pc-aes-rule.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-06-pc-aes-rule.jpg" | relative_url }}){:target="_blank"}

[![PingCastle이 표시한 사용자 목록]({{ "/assets/images/2026/11/adsec-tt-07-pc-aes-users.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-07-pc-aes-users.jpg" | relative_url }}){:target="_blank"}

사용자 11개는 Administrator, Exchange 모니터링 사서함(HealthMailbox) 9개, popuser입니다. Administrator는 비밀번호 변경 시각이 계정 생성 시각보다 앞섭니다(조회). 도메인을 만들 때 서버의 로컬 관리자 비밀번호를 그대로 이어받았고, 그 뒤로 바꾸지 않았기 때문입니다. AES 키는 비밀번호를 설정할 때 만들어지므로(문서), 이 계정은 비밀번호를 한 번 다시 설정해야 합니다.

SPN이 있는 개체의 암호화 형식 값(컴퓨터 3개는 28 = RC4+AES):

```powershell
Get-ADObject -LDAPFilter '(servicePrincipalName=*)' -Properties 'msDS-SupportedEncryptionTypes' |
  Select-Object Name,ObjectClass,@{n='EncTypes';e={$_.'msDS-SupportedEncryptionTypes'}} |
  Sort-Object ObjectClass,Name | Format-Table -AutoSize
```

[![SPN이 있는 개체와 암호화 형식 값]({{ "/assets/images/2026/11/adsec-tt-08-spn-enctypes.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-08-spn-enctypes.jpg" | relative_url }}){:target="_blank"}

</details>

### 3. BadSuccessor: 해당 없음, 대신 넓은 OU 권한 1건

Windows Server 2025의 새 계정 유형(dMSA)을 이용해, OU 하나에 개체를 만들 수 있는 권한만으로 Domain Admins 같은 계정의 권한을 가져가는 기법입니다. 2025년 8월 패치됐지만, 공격자가 대상 개체를 이미 장악한 경우는 패치 뒤에도 막히지 않습니다(문서).

<picture><source media="(max-width: 640px)" srcset="{{ "/assets/images/2026/11/adsec-tt-d5-badsuccessor-m.png" | relative_url }}"><img src="{{ "/assets/images/2026/11/adsec-tt-d5-badsuccessor.png" | relative_url }}" alt="BadSuccessor 경로와 랩에서 찾은 권한" loading="lazy"></picture>

**제 랩에서 확인한 것(조회)**
- 제 랩은 스키마 버전 88이고 dMSA 클래스가 0건이었습니다. dMSA는 2025 DC(스키마 91)가 있어야 쓸 수 있어 해당이 없습니다(문서).
- 공격 출발점인 OU 생성 권한도 찾아봤습니다. 어떤 개체든 만들 수 있는 권한이 1건 있었고, Exchange의 Organization Management 그룹이었습니다.

[![ADUC 보안 탭: Organization Management의 모든 권한]({{ "/assets/images/2026/11/adsec-tt-12-ou-security-gui.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-12-ou-security-gui.jpg" | relative_url }}){:target="_blank"}

**운영에서는 이렇게 하겠습니다**
- 2025 DC를 들이기 전에 OU 생성 권한을 가진 주체를 뽑아, 업무에 필요한 범위인지 확인하겠습니다.
- Exchange 관리 그룹처럼 권한이 넓은 그룹은 Tier 0에 준해 관리하겠습니다.

<details markdown="1">
<summary>권한 점검 스크립트</summary>

```powershell
# 모든 개체 유형을 만들 수 있는 OU 권한 (기본 관리자 그룹 제외, 조회만 함)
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

</details>

<details markdown="1">
<summary>확인 과정 전체 (캡처 3장)</summary>

스키마 버전과 dMSA 클래스:

```powershell
(Get-ADObject (Get-ADRootDSE).schemaNamingContext -Properties objectVersion).objectVersion
(Get-ADObject -SearchBase (Get-ADRootDSE).schemaNamingContext -LDAPFilter '(lDAPDisplayName=msDS-DelegatedManagedServiceAccount)' | Measure-Object).Count
(Get-ADDomain).DomainMode
```

[![스키마 버전과 dMSA 클래스 조회]({{ "/assets/images/2026/11/adsec-tt-09-schema-dmsa.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-09-schema-dmsa.jpg" | relative_url }}){:target="_blank"}

OU 생성 권한을 주체별로 먼저 집계했습니다. 3개 OU 모두에 Exchange 그룹 3개의 권한이 있었고, 대부분은 개체 유형이 지정된 권한이었습니다(조회).

```powershell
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

그중 개체 유형 제한이 없는 권한만 고른 결과(위 점검 스크립트)입니다. ADUC에서 보기 > 고급 기능을 켜고 OU 속성 > 보안 탭을 열면 같은 권한을 볼 수 있습니다.

[![모든 개체를 만들 수 있는 OU 권한]({{ "/assets/images/2026/11/adsec-tt-11-ou-anyclass.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-11-ou-anyclass.jpg" | relative_url }}){:target="_blank"}

</details>

### 4. Certighost: 할당량 0으로 막아 봤지만, 답은 CA 패치

인증서를 발급하는 CA가, 요청에 적힌 서버가 진짜 DC인지 확인하지 않아서 생긴 문제입니다. 일반 계정으로 DC 이름이 든 인증서를 받아 DC로 인증하고, DCSync로 krbtgt 비밀까지 가져갈 수 있습니다. 2026년 7월 14일 패치됐고, Windows Server 2012~2025의 Enterprise CA가 대상입니다(문서). 공격에는 컴퓨터 계정이 하나 필요한데, 보통 할당량(MachineAccountQuota, 기본 10)으로 만듭니다.

<picture><source media="(max-width: 640px)" srcset="{{ "/assets/images/2026/11/adsec-tt-d6-certighost-m.png" | relative_url }}"><img src="{{ "/assets/images/2026/11/adsec-tt-d6-certighost.png" | relative_url }}" alt="Certighost 공격 흐름, 제 랩에서 막아 본 곳, 패치가 고치는 곳" loading="lazy"></picture>

**제 랩에서 확인한 것(조회)**
- 제 랩엔 Enterprise CA가 없어 직접 해당하지는 않습니다.
- 대신 공격에 필요한 컴퓨터 계정을 할당량으로 막을 수 있는지 시험했습니다. 임시 일반 사용자로 만들어 보니 할당량 10에서는 만들어졌고, 0에서는 거부됐습니다.

[![만든 주체 확인과 할당량 0에서 거부된 결과]({{ "/assets/images/2026/11/adsec-tt-15-maq0-blocked.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-15-maq0-blocked.jpg" | relative_url }}){:target="_blank"}

**할당량 0만으로 부족한 이유**
- 할당량은 공격 재료 하나를 줄일 뿐, CA가 확인을 건너뛰는 원인은 그대로입니다.
- 이미 장악한 PC의 컴퓨터 계정을 쓰면 할당량을 거치지 않습니다(문서).
- 컴퓨터 개체를 만들 권한을 위임받은 계정에도 할당량이 적용되지 않습니다(문서). 제 랩에도 3절의 Organization Management처럼 OU에 어떤 개체든 만들 수 있는 그룹이 있었습니다(조회).

**패치가 고치는 것**
- 패치 뒤 CA는 요청에 적힌 서버를 따라가기 전에, 그 서버가 AD에 등록된 실제 DC 컴퓨터 개체인지(DNS 이름, 서버 트러스트 계정 플래그, SID) 확인합니다(문서).
- 원인이 CA 쪽에서 막히므로, 컴퓨터 계정을 어떤 방법으로 구했든 이 경로는 닫힙니다(추정). 그래서 본 조치는 패치입니다.

**운영에서는 이렇게 하겠습니다**
- 모든 Enterprise CA 서버에 7월 패치를 적용하겠습니다. 고친 곳이 CA 동작이라 CA 서버가 핵심입니다(문서).
- 바로 패치할 수 없으면 CA의 chase 동작을 끄는 임시 조치가 있습니다(`certutil -setreg policy\EditFlags -EDITF_ENABLECHASECLIENTDC` 후 서비스 재시작). 정상 발급에 영향이 있을 수 있어 테스트 CA에서 먼저 확인하겠습니다(문서).
- 할당량은 0으로 두고, 도메인 가입은 권한을 위임받은 계정이 맡게 하겠습니다. 패치와 별개로 공격 재료를 줄이는 보조 조치입니다.
- CA 감사를 켜고 4886·4887로, Machine 템플릿에서 DC 이름이 든 인증서가 발급된 적이 있는지 확인하겠습니다(문서).

<details markdown="1">
<summary>테스트 스크립트와 과정 (캡처 3장)</summary>

할당량과 CA 존재 여부:

```powershell
(Get-ADObject (Get-ADDomain).DistinguishedName -Properties 'ms-DS-MachineAccountQuota').'ms-DS-MachineAccountQuota'
$pks = "CN=Public Key Services,CN=Services,$((Get-ADRootDSE).configurationNamingContext)"
Get-ADObject -SearchBase $pks -SearchScope OneLevel -Filter * | Select-Object Name | Format-Table -AutoSize
(Get-ADObject -SearchBase "CN=Enrollment Services,$pks" -Filter "objectClass -eq 'pKIEnrollmentService'" | Measure-Object).Count
```

[![MachineAccountQuota와 Enterprise CA 조회]({{ "/assets/images/2026/11/adsec-tt-13-maq-ca.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-13-maq-ca.jpg" | relative_url }}){:target="_blank"}

임시 일반 사용자(Domain Users만 소속, 비밀번호 무작위 생성)를 만들어 같은 명령을 할당량 10과 0에서 실행했고, 끝난 뒤 모두 지웠습니다.

```powershell
# 1) 임시 일반 사용자
Add-Type -AssemblyName System.Web
$pw   = ConvertTo-SecureString ([System.Web.Security.Membership]::GeneratePassword(24,4)) -AsPlainText -Force
New-ADUser -Name 'maq-test' -SamAccountName 'maq-test' -AccountPassword $pw -Enabled $true
$cred = New-Object System.Management.Automation.PSCredential("$((Get-ADDomain).NetBIOSName)\maq-test", $pw)

# 2) 그 사용자로 컴퓨터 계정 생성 시도
function MAQ { 'MAQ = ' + (Get-ADObject (Get-ADDomain).DistinguishedName -Properties 'ms-DS-MachineAccountQuota').'ms-DS-MachineAccountQuota' }
function Try-Create {
    try {
        New-ADComputer -Name 'MAQTEST01' -SamAccountName 'MAQTEST01$' -DNSHostName 'MAQTEST01.ad.lab.test' `
          -ServicePrincipalNames 'HOST/MAQTEST01','HOST/MAQTEST01.ad.lab.test' `
          -AccountPassword $pw -Enabled $true -Credential $cred -ErrorAction Stop
        'Result: created (by ' + $cred.UserName + ')'
    } catch { 'Result: ' + $_.Exception.Message }
}

# 3) 할당량 10 → 만든 주체 확인
Set-ADDomain (Get-ADDomain) -Replace @{'ms-DS-MachineAccountQuota'=10}; MAQ; Try-Create
Get-ADComputer MAQTEST01 -Properties 'mS-DS-CreatorSID' |
  Select-Object Name,@{n='CreatedBy (mS-DS-CreatorSID)';e={$_.'mS-DS-CreatorSID'.Translate([System.Security.Principal.NTAccount]).Value}}

# 4) 지우고 할당량 0 → 같은 명령
Remove-ADComputer MAQTEST01 -Confirm:$false
Set-ADDomain (Get-ADDomain) -Replace @{'ms-DS-MachineAccountQuota'=0}; MAQ; Try-Create

# 5) 정리
Remove-ADUser maq-test -Confirm:$false; Remove-Variable pw,cred
```

[![할당량 10에서 일반 사용자가 컴퓨터 계정을 만든 결과]({{ "/assets/images/2026/11/adsec-tt-14-maq10-created.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-14-maq10-created.jpg" | relative_url }}){:target="_blank"}

[![테스트 후 정리 확인]({{ "/assets/images/2026/11/adsec-tt-16-cleanup.jpg" | relative_url }})]({{ "/assets/images/2026/11/adsec-tt-16-cleanup.jpg" | relative_url }}){:target="_blank"}

처음엔 `-DNSHostName`, `-ServicePrincipalNames` 없이 실행해서 할당량과 관계없이 "A required attribute is missing" 오류가 났습니다. 그래서 두 속성을 넣어 할당량 10에서 성공하는 명령을 먼저 만들고, 같은 명령을 0에서 다시 돌렸습니다(조회).

</details>

### 5. 왜 이제 와서 나오나, 그리고 AI

세 이슈를 테스트하면서 공통점을 정리했습니다(추정).

- 호환성 때문에 그대로 둔 기본값 (RC4, 할당량 10)
- 기존 권한 위에 얹힌 새 기능 (dMSA)
- 오래 써 온 동작의 뒤늦은 결함 (Certighost, 2012~2025)
- 빨라진 발견 속도 (AI)

Microsoft는 AI를 활용해 2026년 5~9월에만 Windows 취약점 140건을 보고했습니다(문서).

<picture><source media="(max-width: 640px)" srcset="{{ "/assets/images/2026/11/adsec-tt-d7-ai-m.png" | relative_url }}"><img src="{{ "/assets/images/2026/11/adsec-tt-d7-ai.png" | relative_url }}" alt="AI로 늘어난 발견과 운영 병목, 쓰는 곳과 쓰지 않는 곳" loading="lazy"></picture>

발견이 빨라질수록 운영하는 입장에서는 패치를 검증하고 적용하는 속도가 숙제가 됩니다. 저는 AI를 공지·연구 글 정리와 조회용 스크립트 초안까지만 쓰고, 운영 로그나 계정 정보는 넣지 않습니다. 결과는 원문과 랩에서 다시 확인합니다.

### 6. 정리

도구는 위험 목록을 주고, 새 이슈는 그 목록의 우선순위를 바꿉니다. 그래서 저는 이슈가 나오면 문서만 읽지 않고, 랩에서 "우리 환경에 해당하나"부터 확인합니다.

관련 글: [Purple Knight로 랩 AD 진단·조치]({{ "/iam/ad-lab-purple-knight/" | relative_url }}) · [PingCastle로 재점검]({{ "/iam/ad-lab-pingcastle/" | relative_url }})

### 근거 자료

<details markdown="1">
<summary>근거 자료 펼쳐 보기 (14건)</summary>

- **조회**: 두 도구의 점수와 항목, 앞 글 조치 결과
    - 출처: 앞 두 글([Purple Knight]({{ "/iam/ad-lab-purple-knight/" | relative_url }}), [PingCastle]({{ "/iam/ad-lab-pingcastle/" | relative_url }}))
- **조회**: DC 빌드 20348.587, 최근 업데이트 2022-03-03, 감사 이벤트 201~209 0건, 새 티켓 AES-256, 4769 1,263건 모두 0x12
    - 출처: lab-out-srv (PowerShell, 이벤트 뷰어)
- **조회**: PingCastle S-AesNotEnabled 규칙 설명과 대상 14개(사용자 11, 컴퓨터 3), SPN 개체의 암호화 형식 값
    - 출처: lab-out-srv (PingCastle 3.5.1.33 보고서, PowerShell)
- **조회**: 스키마 버전 88, dMSA 클래스 0건, 도메인 기능 수준 2016, OU 생성 권한 집계와 모든 권한 1건
    - 출처: lab-out-srv (PowerShell, Active Directory 사용자 및 컴퓨터)
- **조회**: MachineAccountQuota 0, Enterprise CA 0개, 할당량 10 생성·0 거부, 테스트 후 정리
    - 출처: lab-out-srv (PowerShell)
- **문서**: RC4 단계별 일정(2026년 1월·4월·7월), 감사 이벤트 201~209, CVE-2026-20833
    - 출처: [What changed in RC4 with the January 2026 Windows update and why (Microsoft Tech Community)](https://techcommunity.microsoft.com/t5/core-infrastructure-and-security/what-changed-in-rc4-with-the-january-2026-windows-update-and-why/ba-p/4504732)
- **문서**: 4768·4769로 RC4 사용 확인, AES 키가 없는 계정은 비밀번호 재설정
    - 출처: [Detect and remediate RC4 usage in Kerberos](https://learn.microsoft.com/en-us/windows-server/security/kerberos/detect-remediate-rc4-kerberos)
- **문서**: 0x12 = AES256, 0x17 = RC4, AES 키는 비밀번호 설정·변경 때 생성
    - 출처: [4769(S, F): A Kerberos service ticket was requested](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4769)
- **문서**: 스키마 버전(2019·2022 = 88, 2025 = 91), dMSA는 2025 DC 필요
    - 출처: [Find the current Active Directory schema version](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/find-active-directory-schema)
    - 출처: [Delegated Managed Service Accounts FAQ](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/delegated-managed-service-accounts/delegated-managed-service-accounts-faq)
- **문서**: BadSuccessor 동작, CVE-2025-53779 패치, 패치 후 남는 경로와 권고
    - 출처: [BadSuccessor Is Dead: Analyzing the BadSuccessor Patch (Akamai)](https://www.akamai.com/blog/security-research/2025/aug/badsuccessor-is-dead-analyzing-badsuccessor-patch)
- **문서**: Certighost(CVE-2026-54121) 동작, 패치 일자, 영향 버전, 전제 조건, 패치가 추가한 DC 확인, 임시 조치(EDITF_ENABLECHASECLIENTDC), 탐지 이벤트
    - 출처: [CSA Research Note: Certighost](https://labs.cloudsecurityalliance.org/research/csa-research-note-certighost-adcs-domain-controller-imperson/)
    - 출처: [Certighost exploit lets low-privileged users impersonate domain controllers (The Hacker News)](https://thehackernews.com/2026/07/certighost-exploit-lets-low-privileged.html)
- **문서**: MachineAccountQuota 기본값 10, 생성 권한을 위임받은 사용자는 이 제한을 받지 않음
    - 출처: [Default limit to number of workstations a user can join to the domain](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/default-workstation-numbers-join-domain)
- **문서**: MDASH 발표와 Windows 취약점 16건
    - 출처: [Microsoft's agentic security system found four critical Windows RCE flaws (Help Net Security)](https://www.helpnetsecurity.com/2026/05/13/microsoft-mdash-agentic-ai-security-system/)
- **문서**: AI 기반 연구로 보고한 Windows CVE 140건, 검증·수정 속도가 병목
    - 출처: [3 lessons from frontier AI vulnerability research (Microsoft Security Blog)](https://www.microsoft.com/en-us/security/blog/2026/10/07/3-lessons-from-frontier-ai-vulnerability-research/)

</details>
