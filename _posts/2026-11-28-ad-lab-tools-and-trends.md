---
title: "[IAM] Purple Knight와 PingCastle을 함께 써 보고 정리한 활용법과 최근 AD 보안 이슈"
date: 2026-11-28 02:40:00 +0900
categories: [iam]
phase: AD 보안 실습
seq: 3
tags: [IAM, Active Directory, AD 보안, Purple Knight, PingCastle, Kerberos, AD CS]
excerpt: "같은 랩을 두 도구로 점검해 보니 짚는 항목과 점수 방식이 달랐다. 어디에 어떤 도구를 쓸지 정리하고, 최근 AD 보안 이슈 3건을 랩 결과와 앞 글의 운영 기준에 대입해 봤다"
toc: true
---

같은 랩 AD를 Purple Knight와 PingCastle로 차례로 점검해 보니, 두 도구는 짚는 항목도 점수를 매기는 방식도 달랐습니다. 두 도구를 어디에 쓰면 좋은지 정리하고, 최근 나온 AD 보안 이슈 3건을 이 랩 결과와 앞 글의 운영 기준에 대입해 봤습니다.

## 요약

- 두 도구는 서로를 대신하지 못함. 한 도구 결과만 보고 고치면 조치 범위가 좁아질 수 있음
- 처음 상태를 보고 조치 순서를 정할 때는 Purple Knight, 같은 조건으로 다시 돌려 남은 위험을 줄일 때는 PingCastle이 편했음
- 최근 이슈 3건(RC4 단계적 비활성화, BadSuccessor, Certighost)은 랩 결과에 있던 RC4 항목과 도메인 가입 허용 값에 그대로 연결됨
- 점검 도구에서 Low였던 도메인 가입 허용 값(MachineAccountQuota 10)이 Certighost의 전제 조건이었음. 심각도만 보고 미루면 안 되는 이유
- AI로 취약점을 찾는 속도가 빨라지면서 운영 쪽 부담은 패치 검증과 적용 속도로 옮겨 옴. AI는 공개 자료 정리에만 쓰고 운영 데이터는 넣지 않음

> 근거 표기: 조회 = 이 랩에서 직접 읽은 값(앞 두 글의 결과) · 문서 = Microsoft 공식 문서·공지, 그리고 취약점을 발표·분석한 기관의 공개 자료와 보안 매체 보도(근거 자료에 출처를 적음) · 추정 = 근거를 바탕으로 한 판단. 이 글에는 새 캡처가 없고, 랩 수치는 앞 두 글에서 가져왔습니다.

---

## 전체 기록

### 1. 두 도구를 써 보고 느낀 차이

같은 랩(ad.lab.test, DC 1대, Windows Server 2022)을 Purple Knight Community 5.1로 먼저 진단하고 고친 뒤, PingCastle 3.5.1.33으로 다시 점검했습니다(조회). PingCastle은 Purple Knight 조치를 마친 상태에서 돌렸기 때문에, 아래 표의 PingCastle 항목은 Purple Knight 조치 뒤에도 남아 있던 것들입니다.

| 항목 | Purple Knight | PingCastle |
|---|---|---|
| 결과 표시 | 백분율 점수와 등급(79% C- → 86% C+), 항목별 심각도 | 위험도 0~100(45 → 25). 네 지표 중 가장 높은 값이 전체 위험도 |
| 점검 범위 | 6개 분야 152개 항목(AD 위임, 계정, AD 인프라, 그룹 정책, Kerberos, 하이브리드) | 4개 지표(Stale Object, Privileged Accounts, Trusts, Anomalies) |
| 실행 방식 | GUI 마법사(대상 선택 → 항목 선택 → 실행) | 명령 한 줄(`--healthcheck`), 결과는 HTML 보고서 |
| 이 랩에서 고친 항목 | Print Spooler, 특권 계정 비밀번호 정책, 관리자 위임 차단, Schema Admins, 도메인 가입 허용 값 | LAN Manager 인증 수준, DC 고급 감사 정책, 도메인 최소 암호 길이, AD 휴지통 |
| 막힌 곳 | 꺼 둔 서비스는 원격으로 확인하지 못해 "Indicators failed to run"으로 표시됨 | 4.1.2.0은 이 서버에서 CET 오류로 실행되지 않아 3.5.1.33을 씀 |

두 도구가 같은 문제를 다른 쪽에서 짚은 경우도 있었습니다(조회).

| 문제 | Purple Knight | PingCastle |
|---|---|---|
| RC4 | DC가 RC4·DES 암호화를 허용함 (High) | AES를 지원하지 않는 서비스 계정 14개 (+10) |
| 비밀번호 길이 | 특권 계정에 약한 비밀번호 정책 적용 (Critical) | 최소 길이 8자 미만 정책이 있음 (+10) |

비밀번호는 Purple Knight 결과를 보고 특권 계정에만 세분화된 암호 정책(최소 15자)을 걸었습니다. 그런데 PingCastle은 일반 계정에 적용되는 도메인 기본 정책이 7자 그대로라는 점을 짚었습니다. 한 도구 결과만 보고 고쳤다면 일반 계정 정책은 그대로 남았을 것입니다.

#### Purple Knight

- **좋았던 점:** 항목마다 심각도와 조치 안내가 같이 나와서 처음 우선순위를 잡기 쉬웠습니다. SPN·UPN 쓰기 권한 항목을 열면 탐지된 ACE 430개의 목록이 나와서, 대부분이 Exchange 그룹 권한이라는 것까지 확인했습니다.
- **아쉬웠던 점:** 꺼 둔 서비스는 "통과"가 아니라 "실행 실패"로 나와서, 실제 상태는 서비스 조회로 따로 확인해야 했습니다. 이번에는 GUI로만 실행해서, 다시 돌릴 때마다 같은 선택을 반복했습니다.

#### PingCastle

- **좋았던 점:** 위험도가 네 지표 중 가장 높은 값이라, 남은 점수가 어디서 오는지 바로 보였습니다. 남은 25점이 LAPS 15, Hardened Paths 5, DC 1대 5에서 나온다는 것을 보고 다음 순서를 정했습니다. 명령 한 줄로 실행되어 같은 조건으로 다시 점검하기도 쉬웠습니다.
- **아쉬웠던 점:** 가장 높은 지표가 그대로면 다른 지표를 고쳐도 전체 위험도가 움직이지 않습니다. AES 미지원 계정을 정리해 Stale Object를 낮춰도, Anomalies가 25라 전체 위험도는 그대로입니다. 감사 정책은 PingCastle이 요구한 13개 하위 범주를 기준으로 넣었다가, Microsoft 권고표와 비교해 실패 감사 등 8곳을 고쳐 다시 적용했습니다.

### 2. 어디에 어떻게 쓰면 좋은가

| 상황 | 먼저 쓸 도구 | 이유 |
|---|---|---|
| 처음 맡은 도메인의 상태를 볼 때 | Purple Knight | 심각도와 조치 안내로 첫 조치 목록을 만들기 쉬움 |
| 권한·위임 구조를 볼 때 | Purple Knight | ACL, 위임, Kerberos 항목을 자세히 열어 볼 수 있음 |
| 조치 후 남은 위험을 줄일 때 | PingCastle | 남은 점수의 구성이 바로 보여 다음 순서를 정하기 쉬움 |
| 같은 조건으로 다시 점검할 때 | PingCastle | 명령 한 줄로 실행됨 |

두 도구를 함께 쓸 때는 다음 순서가 정리하기 편했습니다.

1. 두 도구를 같은 시점에 실행하고 보고서를 보관합니다.
2. 같은 원인에서 나온 항목은 하나로 묶습니다(위 RC4처럼 DC 설정과 계정 설정에서 따로 나온 경우).
3. 묶은 항목을 [앞 글의 운영 기준]({{ "/iam/ad-lab-purple-knight/" | relative_url }}#7-운영-관점에서-정한-조치-기준)으로 나눕니다(① 바로 조치 / ② 확인 후 단계 적용 / ③ 구성 과제 / ④ 별도 승인).
4. ①은 되돌리는 방법을 정한 뒤 적용하고, ②는 이벤트 로그로 사용 현황부터 확인합니다.
5. 두 도구로 다시 진단합니다. "실행 실패"로 나온 항목은 직접 조회로 상태를 확인합니다.
6. 남긴 항목에는 사유, 보완 통제, 다음 확인 시점을 적어 둡니다.

주의할 점도 있습니다.

- 점수는 목표가 아니라 남은 위험이 어디 있는지 보는 지표입니다. 점수가 잘 줄어드는 항목부터 고르면 정작 위험한 항목이 뒤로 밀립니다.
- 도구가 요구하는 값과 Microsoft 권고가 다를 수 있습니다. 감사 정책처럼 기준표가 있는 항목은 둘을 대조합니다.
- 운영 환경에서는 도구를 반입하고 실행하는 것 자체도 승인을 받아야 하는 작업으로 다루는 것이 맞다고 봅니다(추정).

### 3. 최근 AD 보안 이슈를 랩 결과에 대입해 보기

이 글을 쓰면서 확인한 이슈 가운데, 앞 두 글의 결과와 직접 닿는 3건을 골랐습니다.

#### 3-1. Kerberos RC4 단계적 비활성화 (CVE-2026-20833)

Microsoft는 Kerberos에서 RC4를 단계적으로 끄고 있습니다(문서).

| 시기 | 내용 |
|---|---|
| 2026년 1월 | 감사 단계: 동작 변화 없음, DC에 Kerberos 감사 이벤트 추가 |
| 2026년 4월 | 기본 적용: DefaultDomainSupportedEncTypes 기본값 AES만(0x18), 값이 비어 있는 계정은 AES 티켓만 받음, 레지스트리로 임시 복귀 가능 |
| 2026년 7월 | 임시 복귀 설정 제거: msDS-SupportedEncryptionTypes로 RC4를 명시한 계정만 RC4 티켓을 받음 |

- **확인 방법:** DC 시스템 로그의 Kerberos 이벤트 201·202·205·206·207(1단계부터), 203·204·208·209(2단계부터)로 RC4에 기대는 계정과 클라이언트를 찾습니다(문서). 앞 글에 적은 보안 로그 이벤트 4768·4769의 암호화 형식 확인도 같은 목적입니다.
- **랩 대입:** Purple Knight의 "DC가 RC4·DES 허용"과 PingCastle의 "AES 미지원 서비스 계정 14개"가 바로 이 변경이 닿는 대상입니다(조회). 앞 글에서는 둘 다 ② 확인 후 단계 적용으로 분류했습니다.
- **운영 판단:** 이 항목은 고칠지 말지를 고르는 항목이 아니라 날짜가 정해진 변경입니다. 미리 정리하지 않으면 업데이트를 적용하는 순간 인증 장애가 됩니다(추정).

#### 3-2. BadSuccessor (dMSA, CVE-2025-53779)

- **내용:** Windows Server 2025에서 새로 나온 위임된 관리 서비스 계정(dMSA)을 악용하는 기법입니다. OU 하나에 대한 권한만 있으면 그 안에 dMSA를 만들고 다른 계정의 후계로 연결해, 대상 계정(DC나 Domain Admins 포함)의 권한과 Kerberos 키를 얻을 수 있었습니다(문서).
- **패치:** 2025년 DEF CON 발표 뒤 일주일이 안 되어 패치가 나왔습니다. 패치 후에는 한쪽에서만 건 연결로는 티켓을 얻지 못하지만, 대상 개체까지 이미 장악했다면 여전히 쓸 수 있다고 분석됐습니다(문서).
- **권고:** Windows Server 2025 DC 패치, OU·컨테이너·dMSA 개체의 권한 검토, dMSA 생성과 연결 변경을 Tier 0 관리자로 제한, SACL로 변경 감사(문서).
- **랩 대입:** 이 랩의 DC는 Windows Server 2022 한 대라 dMSA가 없어서 직접 해당하지는 않습니다(조회: 실습 환경).
- **운영 판단:** 앞 글에서 Exchange 관련 ACE 430개를 바로 지우지 못하고 남겨 뒀습니다. 지금 당장 악용 경로가 아닌 넓은 위임 권한도, 새 기능이 들어오면 새 공격 경로가 될 수 있습니다. 위임 권한을 업무에 필요한 범위로 줄여 두는 일은 새 이슈가 나오기 전에 해 둘수록 좋다고 봅니다(추정).

#### 3-3. Certighost (AD CS, CVE-2026-54121)

- **내용:** Enterprise CA가 인증서 등록을 처리하면서 요청자가 지정한 호스트로 되묻는 동작(chase)이 있는데, 그 호스트가 진짜 DC인지 확인하지 않았습니다. 그래서 일반 도메인 계정으로 DC 인증서를 받아 DC로 인증하고, DCSync로 krbtgt 비밀까지 가져갈 수 있었습니다(문서).
- **시기와 범위:** 2026년 7월 14일 보안 업데이트로 패치됐고 7월 24일에 공개됐습니다. Windows Server 2012부터 2025까지 영향을 받고, CVSS는 8.8입니다(문서).
- **전제 조건:** 일반 도메인 계정과 네트워크 접근, MachineAccountQuota 기본값 10으로 만든 컴퓨터 계정(또는 이미 제어하는 컴퓨터 계정), 기본 Machine 템플릿, CA에서 공격자 쪽 SMB·LDAP으로 연결되는 경로가 필요합니다(문서).
- **운영 환경에서 확인할 항목:**
    - 모든 CA에 7월 업데이트가 적용됐는지 확인합니다.
    - CA 감사를 켜고 이벤트 4886·4887과 DC 계정이 관련된 과거 발급 기록을 확인합니다.
    - MachineAccountQuota 값을 확인합니다.
    - CA가 DC가 아닌 호스트로 인증을 시도하는지 확인합니다.
    - 패치를 바로 못 하면 chase 플래그를 끄는 임시 조치가 있지만, 정상 등록이 깨질 수 있어 먼저 검증해야 합니다(문서).
- **랩 대입:** 앞 글에서 MachineAccountQuota를 0으로 바꿨으므로(조회), 일반 사용자가 컴퓨터 계정을 새로 만드는 단계는 막혀 있습니다. 다만 이미 제어하는 컴퓨터 계정이 있으면 이 단계를 건너뛸 수 있으므로, 본 조치는 패치입니다(문서).
- **운영 판단:** Purple Knight에서 도메인 가입 허용 항목은 Low였습니다. 앞 글에서는 영향이 거의 없어 다른 조치와 함께 처리했는데, 이번 이슈에서는 이 기본값이 높은 위험 공격의 전제 조건이었습니다. 심각도는 항목 하나만 봤을 때의 값이라, 다른 취약점과 엮이는 경우까지 담지는 못합니다(추정).

### 4. 오래된 기능에서 왜 이제야 문제가 나오나

세 이슈를 놓고 보면 이유를 네 가지로 나눌 수 있었습니다(추정).

- **호환성 때문에 남겨 둔 기본값:** RC4와 MachineAccountQuota 10은 바로 바꾸면 끊기는 시스템이 있어 오래 유지됐습니다. 그 사이 공격 경로의 재료가 됐습니다.
- **새 기능이 기존 권한 위에 올라감:** dMSA는 새 계정 유형이지만 기존 OU 위임 권한을 그대로 씁니다. 예전에는 문제가 아니던 권한이 새 경로가 됐습니다.
- **오래 있던 동작이 뒤늦게 확인됨:** Certighost는 Windows Server 2012부터 2025까지 영향을 받습니다. 오래 쓰던 등록 동작에서 나온 문제입니다.
- **찾는 쪽의 도구가 바뀜:** AI를 쓴 취약점 연구로 Windows 취약점이 한꺼번에 보고되고 있습니다(아래 5장).

### 5. AI는 어떻게 쓸 수 있나

#### 방어 쪽에서는 이미 쓰고 있음

- Microsoft는 2026년 5월, AI 에이전트 기반 취약점 탐색 시스템(MDASH)으로 Windows 네트워크·인증 스택에서 새 취약점 16건을 찾았다고 발표했습니다. 이 중 4건은 원격 코드 실행이 가능한 Critical이었습니다(문서).
- 2026년 10월 Microsoft 보안 블로그에는 AI 기반 연구로 2026년 5월부터 9월까지 Windows CVE 140건을 보고했고, 9월 보안 업데이트에만 52건이 들어갔다는 내용이 나옵니다. 같은 글은 발견보다 검증과 수정 속도가 병목이 된다고 정리했습니다(문서).

운영 쪽으로 옮기면, 패치가 더 자주 많이 나온다는 뜻입니다. 패치를 받아 테스트 환경에서 확인하고, 영향 범위를 정해 적용하는 절차가 얼마나 빨리 돌아가는지가 더 중요해진다고 봅니다(추정).

#### 운영자로서 쓰는 곳과 쓰지 않는 곳

| 쓰는 곳 | 쓰는 방식 |
|---|---|
| 긴 공지·연구 글 | 요점과 전제 조건을 먼저 정리하고, 원문과 공식 문서로 다시 확인 |
| 이벤트 ID·설정 이름 정리 | RC4 이벤트 201~209처럼 흩어진 값을 표로 정리 |
| 조회용 PowerShell 초안 | 랩에서 실행해 결과를 확인한 뒤에만 사용 |
| 점검 결과 분류 초안 | 운영 기준(①~④)으로 나눈 초안을 받고, 최종 분류는 영향도를 보고 직접 결정 |

- 운영 환경의 로그, 계정 이름, 구성 정보는 외부 AI 서비스에 넣지 않습니다.
- AI가 제안한 변경 명령은 확인 없이 운영에 적용하지 않습니다.
- 출처를 확인하지 못한 날짜와 수치는 쓰지 않습니다. 이 글의 날짜, CVE 번호, 수치는 근거 자료의 원문에서 확인했습니다.

### 6. 정리

두 도구는 서로 다른 쪽을 비춰서, 하나만 썼다면 고친 범위가 좁아졌을 것입니다. 최근 이슈를 대입해 보니 랩 결과에 이미 있던 RC4 항목과 도메인 가입 허용 값이 그대로 연결됐고, 심각도가 낮던 기본값이 다른 취약점의 전제 조건이 되기도 했습니다.

점검 도구는 무엇이 위험한지를 알려 주고, 새 이슈는 그 위험이 언제 커지는지를 알려 줍니다. 무엇을 언제 바꿀지는 앞 글에서 정한 운영 기준으로 정합니다.

관련 글: [Purple Knight로 랩 AD를 진단하고 직접 고쳐 보기]({{ "/iam/ad-lab-purple-knight/" | relative_url }}) · [PingCastle로 같은 랩 AD를 다시 점검하고 남은 위험 줄이기]({{ "/iam/ad-lab-pingcastle/" | relative_url }})

### 근거 자료

<details markdown="1">
<summary>근거 자료 펼쳐 보기 (8건)</summary>

- **조회**: 두 도구의 점수, 항목, 조치 결과(79% → 86%, 위험도 45 → 25, AES 미지원 서비스 계정 14개, Exchange 관련 ACE 430개, MachineAccountQuota 0), 실습 환경(Windows Server 2022 DC 1대)
    - 출처: 앞 두 글([Purple Knight]({{ "/iam/ad-lab-purple-knight/" | relative_url }}), [PingCastle]({{ "/iam/ad-lab-pingcastle/" | relative_url }}))
- **문서**: RC4 단계별 일정(2026년 1월·4월·7월), DefaultDomainSupportedEncTypes 기본값, Kerberos 감사 이벤트 201~209, CVE-2026-20833
    - 출처: [What changed in RC4 with the January 2026 Windows update and why (Microsoft Tech Community)](https://techcommunity.microsoft.com/t5/core-infrastructure-and-security/what-changed-in-rc4-with-the-january-2026-windows-update-and-why/ba-p/4504732)
- **문서**: RC4 사용 확인(이벤트 4768·4769)과 AES 키가 없는 계정 처리
    - 출처: [Detect and remediate RC4 usage in Kerberos](https://learn.microsoft.com/en-us/windows-server/security/kerberos/detect-remediate-rc4-kerberos)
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
