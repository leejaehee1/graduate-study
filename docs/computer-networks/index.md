# 컴퓨터 네트워크

컴퓨터 네트워크 과목 학습 내용을 정리합니다.

> 🔥 **[기말고사 대비 — 예상 문제 19선 완벽 정리](./final-review.md)** (True/False · 단답형 · 서술형 모범 답안 총정리)

## 목차

| 장 | 주제 |
|---|---|
| [1장. Introduction](./01-Introduction.md) | 컴퓨터 네트워크 학습의 큰 그림 |
| [2장. Network Concepts](./02-network-concepts.md) | 네트워크 3요소, OSI 7계층과 TCP/IP, PDU와 캡슐화 |
| [3장. Network Technologies](./03-network-technologies.md) | 인터페이스, 프로토콜, 표준화, 전송 매체, DNS |
| [4장. Network Access Layer](./04-network-access-layer.md) | 토폴로지, IEEE 802, MAC/LLC, CSMA/CD·CA, 토큰, 도메인 |
| [5장. Internet Layer](./05-internet-layer.md) | 네트워크 계층 기능, 연결형/비연결형, 라우팅·라우팅 테이블·실습(`route print`·`ping`·`arp`), 혼잡 제어·트래픽 성형·ECN |
| [6장. IP (Internet Protocol)](./06-ip.md) | 최단 경로·벨만-포드·RIP, IP 4대 특징, IPv4 헤더·단편화 계산, 주소 클래스, **DHCP (DORA)** |
| [7장. Transport Layer](./07-transport-layer.md) | 전송 계층 신뢰성, **TCP 헤더(Data Offset·Checksum)**, 제어 플래그·ECN, Well-known 포트, 3-Way/4-Way Handshake |
| [8장. Upper Layers (Application)](./08-upper-layers.md) | OSI 상위 3계층(Session·Presentation·Application), 동기화·ASN.1·압축(RLE/손실·무손실), **Stateful vs Stateless** |
| [9장. Hands-on Application Protocols](./09-hands-on-application-protocols.md) | Socket(`IP + Port`), OS 소켓 시스템 콜 5종과 Java 클래스 매핑, TCP(스트림) vs UDP(데이터그램) 통신 흐름 |
| [10장. Wireshark 1](./10-wireshark-1.md) | Wireshark 설치·표시 필터 문법, UDP-Lite 체크섬(1의 보수 검증), **ARP/RARP 패킷 및 Opcode(1~4)** |
| [11장. Checksum & Server-Client](./11-checksum-server-client.md) | 16비트 인터넷 체크섬(1의 보수 합·End-around carry), Java TCP `EchoServer` · `EchoClient` · `MultiThreadEchoServer` |
| [12장. Wireshark 2](./12-wireshark-2.md) | Java Echo 루프백 패킷 캡처, TCP 3-Way Handshake, **데이터 전송 4단계(PSH/ACK·Seq/Ack)**, `RST` vs 4-Way 종료 |
| [13장. Cyber Security](./13-cyber-security.md) | 보안 위협(CIA), 치환·전치 암호, 대칭키(DES/3DES/AES) vs 비대칭키(RSA), **하이브리드 대칭키 교환 4단계 · HTTPS 5단계**, 전자서명·방화벽(3·4계층 vs 7계층) |
| [14장. Cloud & Streaming & IoT & Future Tech](./14-cloud-streaming-iot.md) | **IaaS·PaaS·SaaS**, 가상화(Hypervisor vs **Docker**), Streaming·Codec·RTP·**ABS**·CDN, IoT **MQTT(Pub/Sub)**·Edge Computing·6G·Starlink |

---

## 🎯 기말고사 핵심 출제 포인트 (수업 필기 종합)

| 중요도 | 주제 | 핵심 암기 · 서술 포인트 | 복습할 곳 |
|:---:|---|---|---|
| **★★★** | **TCP 헤더 구조** | `Data Offset` 계산 (`0101`=20B ~ `1111`=60B), `Checksum` 은 `header + data` 전체 검증, 제어 플래그 6개 + ECN(`ECE`/`CWR`), Well-known 포트 | [7장](./07-transport-layer.md) |
| **★★** | **DHCP (DORA)** | **DORA 4단계 시퀀스 그림** (`TI`, `YIP`, `CIP`, `SIP`) 직접 작성, UDP 포트 (서버 `67`, 클라이언트 `68`) | [6장](./06-ip.md) |
| **★★** | **IaaS · PaaS · SaaS & 가상화(Docker)** | **"IaaS, PaaS, SaaS 설명하라 시험에 나온다"** (제공 범위·대표 사례 비교), 가상화 질문 시 **Docker(컨테이너)** 중심 서술 | [14장](./14-cloud-streaming-iot.md) |
| **★** | **벨만-포드 · RIP · IP 단편화** | 벨만-포드 최단 거리 계산, RIP 업데이트 3원칙, IP 4대 특징(헤더만 체크섬), MTU 기반 8바이트 단위 Offset 계산 | [6장](./06-ip.md) |
| **★** | **Stateful vs Stateless** | 상태 정보 관리 그림 기반 각각의 **동작 방식 · 장점 · 단점** 비교 서술 | [8장](./08-upper-layers.md) |
| **★** | **소켓 시스템 콜 · ARP Opcode · 데이터 전송 4단계** | OS 소켓 콜↔Java 매핑, 체크섬(1의 보수), ARP/RARP Opcode(1~4), Wireshark 데이터 전송 4단계(`PSH/ACK` · `Seq`/`Ack`) | [9장](./09-hands-on-application-protocols.md) · [10장](./10-wireshark-1.md) · [11장](./11-checksum-server-client.md) · [12장](./12-wireshark-2.md) |
| **★** | **RSA 하이브리드 교환 4단계 · HTTPS 5단계 · 방화벽** | 수신자 공개키(`RP`)로 **세션키(대칭키)** 암호화 → 비공개키(`RS`) 복호화 후 AES 통신(HTTPS 5단계), 방화벽(라우터 3·4계층 vs 프록시 7계층) | [13장](./13-cyber-security.md) |
| **★** | **ABS (Adaptive Bitrate Streaming) · CDN · MQTT · Edge** | 네트워크 대역폭에 따른 **ABS 자동 화질 제어(지하철 터널 사례)**, CDN(넷플릭스 OCA), MQTT(Broker·Pub/Sub), 자율주행 Edge Computing | [14장](./14-cloud-streaming-iot.md) |

> 💡 시험 제외 메모: [7장](./07-transport-layer.md) **슬라이딩 윈도우(Sliding Window)** ("한번 찾아서만 봐라. 시험에 안 나온다.")

---

## 중간고사

> ✅ **2026-10-22(목) 중간고사 완료** (범위: 1장 ~ 5장 p.9 정적·동적 라우팅까지)

<details><summary>📋 지난 중간고사 출제 힌트 및 복습 범위 펼치기</summary>

| 항목 | 내용 |
|---|---|
| **시험일** | **2026-10-22(목)** 완료 |
| **범위** | **1장 ~ 5장 전반부** (5장 p.9 정적·동적 라우팅까지) |
| **문항 구성** | 단답식 + 서술형 혼합 (메모 기준 6~7문제 또는 단답식 10 · 서술형 6 후보) |

**교수님 출제 힌트 핵심 요약**

| 주제 | 형식 | 핵심 답안 포인트 | 복습할 곳 |
|---|---|---|---|
| **네트워크 3요소** | 단답 · 서술 | **Node · Link · Protocol** 및 상호 연동 동작 방식 | [2장](./02-network-concepts.md) |
| **OSI 7계층 vs TCP/IP · PDU** | 단답 · 서술 | 계층화 이점(**표준화 · 단순화 · 상호 독립성**), 전송 계층 PDU = **Segment** | [2장](./02-network-concepts.md) |
| **TCP/IP 설계자 O/X** | 단답 | **Vint Cerf · Bob Kahn** (WWW 창시자 Tim Berners-Lee와 구분) | [2장](./02-network-concepts.md) |
| **토폴로지 6가지 (★★★)** | 서술 | 6가지 구조 및 장단점 (2~3줄 요약) | [4장 3절](./04-network-access-layer.md#_3-network-topologies-★★★-p-4) |
| **IEEE 802 · LLC/MAC · 장비** | 단답 | `802.3` Ethernet / `802.4` Token Bus / `802.5` Token Ring / `802.11` 무선 LAN · 상위 **LLC** / 하위 **MAC** · **Hub(L1)** / **Switch(L2)** · 캐스케이딩 장비(허브·스위치) | [4장 4~6절](./04-network-access-layer.md#_4-network-protocol과-ieee-802-p-5) |
| **CSMA/CD vs 토큰 버스** | 서술 | CSMA/CD 3단계(**Carrier Sensing → Multiple Access → Collision Detection**), Token Bus = Physical Bus + Logical Ring(충돌 원천 차단) | [4장 9·12절](./04-network-access-layer.md#_12-csma-cd-동작-p-18) |
| **CSMA/CA 신호 타이밍** | 단답 | 무선 LAN 충돌 회피 순서: **`RTS → CTS → DATA → ACK`** | [4장 13절](./04-network-access-layer.md#_13-csma-ca-—-무선-lan-p-19) |
| **Review 숙제 (MAC / IPv6)** | 단답 | 새 컴퓨터 MAC 주소(`ARP`/`RARP`), IPv6가 **128 bits** 인 이유 | [4장 14절](./04-network-access-layer.md#_14-review-—-숙제-시험에-나올-수-있음-p-20-p-21) |
| **라우팅 테이블 · HELLO / ECHO** | 단답 · 서술 | 라우팅 테이블 = 최적 경로 이정표(`Destination`, `Next Hop`), **HELLO**(이웃 확인) · **ECHO**(전송 지연 시간 측정) | [5장 5·7절](./05-internet-layer.md#_5-routing-분류와-라우터-초기화-p-8) |
| **흐름 제어 vs 혼잡 제어** | 서술 | **흐름 제어**(송수신 1:1, 수신자 버퍼 보호) vs **혼잡 제어**(네트워크 전체 수용 능력 관리, 재전송 악순환 방지) | [5장 12절](./05-internet-layer.md#_12-congestion-control과-flow-control-비교-p-16-p-17) |

> 💡 중간고사 출제 제외 메모: 토큰 버킷, 계층적인 전달 순서

</details>
