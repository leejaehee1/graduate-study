# Computer Network - Chapter 10. Wireshark 1

> **강의**: 한양대학교 공학대학원 컴퓨터공학 (한영진 교수님)  
> **원본 자료**: `chap10. Wireshark_1.pdf`  
> **이전 장**: [9장. Hands-on Application Protocols](./09-hands-on-application-protocols.md) · **다음 장**: [11장. Checksum & Server-Client](./11-checksum-server-client.md)

---

## 📌 목차

- [1. Wireshark 설치 및 화면 구성](#1-wireshark-설치-및-화면-구성)
  - [1.1 다운로드 및 설치 절차](#11-다운로드-및-설치-절차)
  - [1.2 Home PC vs Class PC 마무리 설정](#12-home-pc-vs-class-pc-마무리-설정)
  - [1.3 Wireshark 3단 화면 구성](#13-wireshark-3단-화면-구성)
- [2. Wireshark 표시 필터(Display Filter) 문법](#2-wireshark-표시-필터display-filter-문법)
- [3. Wireshark Checksum 분석 (UDP-Lite)](#3-wireshark-checksum-분석-udp-lite)
  - [3.1 비정상 체크섬 커버리지 (`udp_lite_illegal_1-7.pcap`)](#31-비정상-체크섬-커버리지-udp_lite_illegal_1-7pcap)
  - [3.2 정상 체크섬 커버리지 (`udp_lite_normal_coverage_8-20.pcap`)](#32-정상-체크섬-커버리지-udp_lite_normal_coverage_8-20pcap)
  - [3.3 UDP-Lite 체크섬 계산 원리 (1의 보수 합)](#33-udp-lite-체크섬-계산-원리-1의-보수-합)
  - [3.4 Checksum Status 해석 및 검증 활성화](#34-checksum-status-해석-및-검증-활성화)
- [4. Wireshark ARP / RARP 분석](#4-wireshark-arp--rarp-분석)
  - [4.1 RARP 패킷 흐름 (`rarp_req_reply.pcapng`)](#41-rarp-패킷-흐름-rarp_req_replypcapng)
  - [4.2 ARP / RARP 작업 코드(Operation Code)](#42-arp--rarp-작업-코드operation-code)
- [핵심 요약](#핵심-요약)
- [셀프 체크 퀴즈](#셀프-체크-퀴즈)

---

## 1. Wireshark 설치 및 화면 구성

**Wireshark** 는 네트워크 인터페이스를 오가는 패킷을 실시간으로 캡처하고 프로토콜 계층별로 디코딩하여 분석할 수 있는 대표적인 오픈소스 패킷 분석기(Packet Analyzer)이다.

### 1.1 다운로드 및 설치 절차

1. **다운로드**: 공식 사이트([https://www.wireshark.org](https://www.wireshark.org))에서 운영체제에 맞는 Stable Release 설치 파일(예: `Wireshark-4.6.2-x64.exe`)을 내려받는다.
2. **라이선스 동의**: Wireshark는 **GNU General Public License (GPL) v2** 하에 배포된다.
3. **패킷 캡처 드라이버 선택 (핵심)**:
   - **Npcap (`Install Npcap 1.83`)**: Windows 환경에서 실시간 네트워크 패킷을 캡처하기 위해 **반드시 체크** 해야 하는 커널 드라이버 및 라이브러리이다.
   - **USBPcap (`Install USBPcap 1.5.4.0`)**: USB 트래픽 캡처용 실험적 드라이버로, 일반 네트워크 실습에서는 체크하지 않고 진행한다.
   - 만약 이전 설치 중 시스템 크래시가 발생했다면, 업그레이드 전에 관리자 권한 터미널에서 `net stop npcap` 명령을 먼저 실행해야 한다.
4. **Npcap 라이선스 동의 및 설치 완료**: `dumpcap.exe`, `vc_redist.x64.exe` 등과 함께 Npcap 설치를 마무리한다.

### 1.2 Home PC vs Class PC 마무리 설정

설치 마지막 단계에서 재부팅 여부는 실습 환경에 따라 다르게 선택한다.

| 환경 | 선택 옵션 | 추가 조치 |
| :--- | :--- | :--- |
| **Home PC (개인 PC)** | `Reboot now` 선택 후 `Finish` | 재부팅 시 Npcap 드라이버가 자동 로드됨 |
| **Class PC (실습실 PC)** | `I want to manually reboot later` 선택 후 `Finish` | 명령 프롬프트에서 `net start npcap` 실행하여 드라이버 수동 시작 |

```bash
# 재부팅이 어려운 실습실 PC에서 Npcap 서비스 수동 시작
net start npcap
```

### 1.3 Wireshark 3단 화면 구성

Wireshark를 실행하고 캡처 파일(`.pcap` / `.pcapng`)을 열면 화면은 크게 **3개의 영역(Pane)** 으로 구성된다.

| 영역 | 한글 명칭 | 표시 정보 |
| :--- | :--- | :--- |
| **Packet List** (상단) | 패킷 목록 | 캡처된 각 패킷의 요약 정보 (`No.`, `Time`, `Source`, `Destination`, `Protocol`, `Length`, `Info`) |
| **Packet Details** (좌측 하단) | 세부정보 | 선택한 패킷의 계층별 프로토콜 트리 구조 (`Frame` → `Ethernet II` → `IPv4` → `TCP/UDP` → `Application`) |
| **Packet Bytes** (우측 하단) | 패킷 데이터(바이트) | 선택한 패킷의 실제 원시 데이터를 **16진수(Hex Dump)** 와 **ASCII 문자** 로 표현 |

- `Packet Details` 에서 특정 필드를 클릭하면 `Packet Bytes` 에서 해당 필드가 차지하는 바이트 영역이 자동으로 하이라이트된다.

---

## 2. Wireshark 표시 필터(Display Filter) 문법

Wireshark 상단의 **표시 필터(Display Filter)** 입력창(`Ctrl + /`)을 사용하면 수많은 패킷 중 원하는 프로토콜, 주소, 필드 값만 즉시 골라낼 수 있다.

### 기본 연산자

| 구분 | 연산자 | 대체 표기 | 의미 |
| :--- | :--- | :--- | :--- |
| **비교 연산자** | `==` | `eq` | 같음 |
| | `!=` | `ne` | 같지 않음 |
| | `>` / `<` | `gt` / `lt` | 초과 / 미만 |
| | `>=` / `<=` | `ge` / `le` | 이상 / 이하 |
| **논리 연산자** | `&&` | `and` | 논리곱 (모두 참) |
| | `\|\|` | `or` | 논리합 (하나라도 참) |
| | `!` | `not` | 논리 부정 |
| **포함 연산자** | `contains` | - | 문자열 또는 바이트 시퀀스 포함 여부 |
| | `in` | - | 집합 포함 여부 (예: `arp.opcode in {3 4}`) |

### 주요 프로토콜별 필터 예시

| 분석 목적 | Wireshark 표시 필터 예시 | 설명 |
| :--- | :--- | :--- |
| **프로토콜 지정** | `arp`, `udplite`, `udp`, `tcp`, `http` | 해당 프로토콜 패킷만 표시 |
| **IP 주소 필터** | `ip.addr == 139.133.204.176` | 출발지 또는 목적지 IP가 일치하는 패킷 |
| | `ip.src == 172.16.132.183 && ip.dst == 151.101.110.172` | 출발지와 목적지 IP를 모두 지정 |
| **포트 번호 필터** | `udp.port == 1234` 또는 `tcp.port == 80` | 출발지 또는 목적지 포트 일치 |
| | `udp.srcport == 32768 && udp.dstport == 1234` | 출발지·목적지 포트를 각각 지정 |
| **체크섬 필터** | `udp.checksum == 0xca15` | 특정 체크섬 값을 가진 패킷 조회 |
| | `udplite.checksum.status == "Bad"` | 체크섬 검증 실패 패킷만 필터링 |
| | `udplite.checksum_coverage < 8` | 비정상 UDP-Lite 커버리지 패킷 필터링 |
| **ARP / RARP 필터** | `eth.type == 0x8035` | Ethernet II Type이 RARP(`0x8035`)인 패킷 |
| | `arp.opcode == 1` | ARP Request 패킷만 필터링 |
| | `arp.opcode == 3 \|\| arp.opcode == 4` | RARP Request(3) 및 RARP Reply(4)만 필터링 |

---

## 3. Wireshark Checksum 분석 (UDP-Lite)

**UDP-Lite (Lightweight User Datagram Protocol, RFC 3828, IP Protocol 번호 136)** 는 일반 UDP와 달리 패킷 전체가 아니라 **앞부분의 일부 바이트(Checksum Coverage)** 만 체크섬으로 보호할 수 있는 프로토콜이다. 실시간 음성·영상 스트리밍처럼 헤더는 반드시 보호하되 페이로드의 사소한 비트 오류는 허용할 수 있는 환경에서 사용된다.

### 3.1 비정상 체크섬 커버리지 (`udp_lite_illegal_1-7.pcap`)

`udp_lite_illegal_1-7.pcap` 파일에는 UDP-Lite 패킷 7개가 들어 있으며, 각 패킷의 `Checksum coverage` 값이 `1` 부터 `7` 까지 비정상적으로 설정되어 있다.

- **전체 패킷 구조**:
  - Ethernet II 헤더: 14바이트 (Wire 길이 60바이트 = 패딩 포함)
  - IPv4 헤더: 20바이트
  - UDP-Lite 헤더: 8바이트 (Source Port 2B + Destination Port 2B + Checksum Coverage 2B + Checksum 2B)
  - Payload (`hello world\n`): 12바이트
  - 따라서 UDP-Lite 전체 길이는 `8 + 12 = 20바이트` 이다.
- **오류 메시지 (Packet Details)**:
  - `Checksum coverage: 1 (bogus, must be >= 8 and <= 20)`
  - UDP-Lite 표준상 Checksum Coverage는 **최소 8바이트(헤더 전체)** 이상이고 **전체 패킷 길이(20바이트)** 이하이거나, 전체 커버를 뜻하는 `0` 이어야 한다. `1 ~ 7` 은 헤더조차 다 포함하지 못하므로 **비정상(bogus)** 으로 판정된다.
- **Packet Bytes (Hex Dump) 분석 (1번 패킷 기준)**:
  - `80 00` → Source Port = `32768`
  - `04 d2` → Destination Port = `1234`
  - `00 01` → Checksum Coverage = 16진수 `0x0001` (10진수 `1`, 유효 범위 `8 ~ 20` 을 벗어남)
    (참고: 슬라이드 12페이지 우측 요약 박스에는 `00 01 : 10진수 4` 로 표기되어 있으나, 실제 16진수 `00 01` 은 10진수 `1` 이며 4번 패킷의 `00 04` 가 10진수 `4` 에 해당한다. 핵심은 8 미만이므로 유효 범위를 벗어난다는 점이다.)
  - `ce ef` → Checksum 결과값 (`0xceef`)
  - `68 65 6c 6c 6f 20 77 6f 72 6c 64 0a` → ASCII 문자열 `hello world\n`

> 📝 **수업 메모**: (슬라이드 p.12 파란색 필기)
>
> ```text
> checksum : 원래 값을 리버스해서 보내고 더한다.
> 1100 (12)
> 0011 (3)
> 1111 (ok)
> ```
>
> 송신 측이 원래 데이터 합(`1100`, 10진수 12)의 비트를 반전(리버스, 1의 보수)한 값(`0011`, 10진수 3)을 체크섬으로 보내면, 수신 측에서 두 값을 더했을 때 모든 비트가 `1`(`1111`)이 되어 정상(`ok`)으로 판정한다.

### 3.2 정상 체크섬 커버리지 (`udp_lite_normal_coverage_8-20.pcap`)

`udp_lite_normal_coverage_8-20.pcap` 파일에는 `Checksum coverage` 값이 `8` 부터 `20` 까지 정상 범위로 설정된 13개의 패킷이 들어 있다.

- **1번 패킷 Packet Bytes (Hex Dump) 필드 분해**:

| 바이트 위치 (UDP-Lite 헤더 기준) | Hex 값 | 10진수 변환 | 의미 |
| :--- | :--- | :--- | :--- |
| `0 ~ 1` | `80 00` | `32768` | Source Port ($8 \times 16^3 = 32768$) |
| `2 ~ 3` | `04 d2` | `1234` | Destination Port ($4 \times 256 + 13 \times 16 + 2 = 1234$) |
| `4 ~ 5` | `00 08` | `8` | Checksum Coverage (정상 범위 `8 <= 8 <= 20`) |
| `6 ~ 7` | `ca 15` | `0xca15` | Checksum 결과값 |

### 3.3 UDP-Lite 체크섬 계산 원리 (1의 보수 합)

UDP-Lite 체크섬 역시 인터넷 체크섬(Internet Checksum) 표준인 **16비트 1의 보수 합(One's Complement Sum)** 방식을 사용한다.

1. **검증을 위한 합산("SUM")**:
   - 가상 헤더(Pseudo-header: 출발지/목적지 IP, 프로토콜 번호 `136`, UDP-Lite 길이) + UDP-Lite 헤더(`80 00`, `04 d2`, `00 08`) + 커버리지 범위 내 페이로드 + 패킷에 실려 온 체크섬 값(`ca 15`)을 모두 16비트 단위로 더한다.
2. **결과 판정("RESULT")**:
   - 덧셈 과정에서 16비트를 초과하는 **캐리(Carry)** 가 발생하면 최하위 비트로 넘겨 `1` 을 다시 더한다(**End-around carry**, 1의 보수 합).
   - 오류가 전혀 없다면 최종 합계는 반드시 16진수 **`ffff`** (2진수 **`1111 1111 1111 1111`**)가 된다.
3. **시뮬레이션 예시**:
   - 송신 측이 데이터를 모두 더한 값이 `0x35ea` 였다면, 각 비트를 반전(1의 보수)한 `0xca15` 를 체크섬 필드에 기록해 전송한다.
   - 수신 측에서 원본 데이터 합(`0x35ea`)과 체크섬(`0xca15`)을 더하면 `0x35ea + 0xca15 = 0xffff` 가 된다.
   - 모든 비트가 `1` 이므로 송신 데이터와 100% 일치한다는 증거이며, **하나라도 `0` 인 비트가 있다면 전송 중 데이터가 오염(파손)된 것** 이다.

### 3.4 Checksum Status 해석 및 검증 활성화

Wireshark에서 UDP-Lite 패킷을 처음 열면 `Checksum: 0xca15 [unverified]` 로 표시된다.

| 상태 (Status) | 의미 | 설명 |
| :--- | :--- | :--- |
| **`Good`** | 계산 결과가 패킷에 적힌 값과 일치함 | 깨끗한 데이터 (무결성 정상) |
| **`Bad / Incorrect`** | 계산 결과가 일치하지 않음 | 데이터 파손 (전송 오류 발생) |
| **`Unverified`** | 아직 계산을 수행하지 않음 | 아직 검사하지 않음 (기본 비활성화 상태) |

- **체크섬 검증 활성화 방법**:
  1. `Packet Details` 창에서 `Lightweight User Datagram Protocol` 항목을 우클릭한다.
  2. **`프로토콜 설정 (Protocol Preferences)` >> `Validate the UDP-Lite checksum if possible`** 옵션을 체크한다.
  3. 설정 후 `Checksum: 0xca15 [correct]`, `[Checksum Status: Good]` 으로 즉시 변경되는 것을 확인할 수 있다.

---

## 4. Wireshark ARP / RARP 분석

**ARP (Address Resolution Protocol)** 는 알고 있는 **IP 주소** 로부터 상대방의 **MAC 주소** 를 알아내는 프로토콜이며, **RARP (Reverse ARP)** 는 반대로 자신의 **MAC 주소** 만 알고 있는 장치(예: 디스크 없는 워크스테이션)가 RARP 서버로부터 자신의 **IP 주소** 를 얻기 위해 사용하는 프로토콜이다.

### 4.1 RARP 패킷 흐름 (`rarp_req_reply.pcapng`)

`rarp_req_reply.pcapng` 파일에는 RARP 요청(Request)과 응답(Reply) 2개의 패킷이 담겨 있다.

1. **Packet 1 — RARP Request (`Opcode: 3`)**:
   - **Ethernet II**: Source `00:0c:29:34:0b:de` → Destination `Broadcast (ff:ff:ff:ff:ff:ff)`, Type `RARP (0x8035)`
   - **Info**: `Who is 00:0c:29:34:0b:de? Tell 00:0c:29:34:0b:de`
   - **ARP/RARP 헤더**:
     - Hardware type: `Ethernet (1)` / Hardware size: `6` (MAC 주소 6바이트)
     - Protocol type: `IPv4 (0x0800)` / Protocol size: `4` (IPv4 주소 4바이트)
     - **Opcode**: **`reverse request (3)`** (Hex Dump: `00 03`, 2바이트, 필드명 `arp.opcode`)
     - Sender MAC: `00:0c:29:34:0b:de`, Sender IP: `0.0.0.0`
     - Target MAC: `00:0c:29:34:0b:de`, Target IP: `0.0.0.0` (자신의 IP를 모르므로 `0.0.0.0` 으로 브로드캐스트 질의)

2. **Packet 2 — RARP Reply (`Opcode: 4`)**:
   - **Ethernet II**: Source `00:0c:29:c5:f6:9b` (RARP 서버) → Destination `00:0c:29:34:0b:de` (유니캐스트 응답), Type `RARP (0x8035)`
   - **Info**: `00:0c:29:34:0b:de is at 10.1.1.100`
   - **ARP/RARP 헤더**:
     - **Opcode**: **`reverse reply (4)`** (Hex Dump: `00 04`, 2바이트)
     - Sender MAC: `00:0c:29:c5:f6:9b`, Sender IP: `10.1.1.10` (RARP 서버 주소)
     - Target MAC: `00:0c:29:34:0b:de`, Target IP: **`10.1.1.100`** (클라이언트에게 알려 준 IP 주소)

### 4.2 ARP / RARP 작업 코드(Operation Code)

> 📝 **수업 메모**: (슬라이드 p.22 우측 빨간색 큰 괄호로 **표 전체 강조**)  
> ARP / RARP의 **작업 코드(Opcode) 1 ~ 4번의 번호, 의미, 역할** 은 시험 출제 가능성이 매우 높으므로 반드시 정확히 암기해야 한다!

| 숫자 (Opcode) | Hex 값 (2B) | 의미 (Operation) | 역할 설명 |
| :---: | :---: | :--- | :--- |
| **1** | `00 01` | **ARP Request** | "이 IP 주소 가진 사람, MAC 주소 좀 알려줘!" (Broadcast) |
| **2** | `00 02` | **ARP Reply** | "그 IP 주소 내 거야. 내 MAC 주소는 이거야." (Unicast) |
| **3** | `00 03` | **RARP Request** | "내 MAC 주소는 이건데, 내 IP 주소 좀 알려줘!" (Broadcast) |
| **4** | `00 04` | **RARP Reply** | "네 MAC 주소 확인했어. 네 IP 주소는 이거야." (Unicast) |

---

## 핵심 요약

1. **Wireshark 설치**: Windows 실시간 캡처를 위해 **Npcap** 설치가 필수이며, 재부팅이 불가능한 실습실(Class PC)에서는 설치 후 `net start npcap` 명령으로 서비스를 수동 시작한다.
2. **화면 3단 구성**: **Packet List**(패킷 요약 목록), **Packet Details**(계층별 프로토콜 트리), **Packet Bytes**(Hex Dump / ASCII)로 구성된다.
3. **UDP-Lite Checksum**: 헤더 최소 길이인 **8바이트 이상, 전체 패킷 길이 이하** 의 `Checksum coverage` 를 가져야 정상이며, 16비트 1의 보수 합(End-around carry) 결과 수신 측 총합이 `0xffff` (모든 비트 `1`)이면 무결성이 검증된다.
4. **Checksum 검증 설정**: 기본 상태인 `[unverified]` 를 검증하려면 프로토콜 설정에서 `Validate the UDP-Lite checksum if possible` 을 활성화한다.
5. **ARP / RARP Opcode**: `1`(ARP Request), `2`(ARP Reply), `3`(RARP Request), `4`(RARP Reply) 4가지 작업 코드와 Ethernet Type(`ARP: 0x0806`, `RARP: 0x8035`)을 구분하여 기억한다.

---

## 셀프 체크 퀴즈

<details>
<summary>Q1. 실습실 PC(Class PC)에 Wireshark와 Npcap을 설치한 뒤 재부팅을 하지 않고 바로 패킷을 캡처하려면 어떤 명령을 실행해야 하는가?</summary>

**정답**: `net start npcap`  
설치 완료 화면에서 `I want to manually reboot later` 를 선택한 뒤, 명령 프롬프트에서 `net start npcap` 을 실행하여 Npcap 드라이버 서비스를 수동으로 시작한다.
</details>

<details>
<summary>Q2. UDP-Lite 패킷의 전체 길이가 20바이트(헤더 8바이트 + 페이로드 12바이트)일 때, Checksum coverage 값이 1 ~ 7이면 왜 비정상(bogus)으로 표시되는가?</summary>

**정답**: UDP-Lite 헤더 자체가 최소 8바이트이기 때문이다.  
표준상 Checksum coverage는 최소 `8` 이상, 전체 패킷 길이(`20`) 이하(또는 전체를 의미하는 `0`)여야 유효하다.
</details>

<details>
<summary>Q3. 송신 측에서 계산한 16비트 데이터 합이 <code>0x35ea</code> 일 때 체크섬 필드에 들어가는 값과, 수신 측에서 원본 데이터 합과 체크섬을 더한 최종 결과값은 무엇인가?</summary>

**정답**: 체크섬 값은 `0xca15`, 수신 측 최종 합산 결과는 `0xffff` (2진수 `1111 1111 1111 1111`)이다.  
모든 비트가 `1` 이면 전송 중 데이터 오염이 없음을 의미한다.
</details>

<details>
<summary>Q4. Wireshark에서 RARP Request와 RARP Reply 패킷만 골라내어 보고 싶을 때 사용할 수 있는 표시 필터(Display Filter)와 각 패킷의 Opcode 번호는?</summary>

**정답**: RARP Request는 Opcode **`3`**, RARP Reply는 Opcode **`4`** 이다.  
표시 필터로는 `arp.opcode == 3 || arp.opcode == 4` (또는 `arp.opcode in {3 4}`, 혹은 `eth.type == 0x8035`)를 사용할 수 있다.
</details>
