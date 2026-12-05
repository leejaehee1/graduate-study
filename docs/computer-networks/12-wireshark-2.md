# Computer Network - Chapter 12. Wireshark 2

> 한양대학교 공학대학원 컴퓨터공학 · 한영진 교수님  
> 이전 장: [11장. Checksum & Server-Client](./11-checksum-server-client.md) · 다음 장: [13장. Cyber Security](./13-cyber-security.md)

---

## 📌 목차

1. [Wireshark 로컬 루프백 실습 환경 설정](#_1-wireshark-로컬-루프백-실습-환경-설정)
2. [TCP 연결 설정: 3-Way Handshake 패킷 분석](#_2-tcp-연결-설정-3-way-handshake-패킷-분석)
3. [TCP 데이터 전송 4단계 및 PSH 플래그 분석](#_3-tcp-데이터-전송-4단계-및-psh-플래그-분석)
4. [클라이언트 DNS 조회 실패와 UnknownHostException](#_4-클라이언트-dns-조회-실패와-unknownhostexception)
5. [비정상 강제 종료(RST) vs 정상 종료(4-Way Handshake)](#_5-비정상-강제-종료-rst-vs-정상-종료-4-way-handshake)
6. [핵심 요약](#핵심-요약)
7. [셀프 체크 퀴즈](#셀프-체크-퀴즈)

---

## 1. Wireshark 로컬 루프백 실습 환경 설정

Java로 구현한 Echo 서버(`9999` 포트)와 클라이언트 간 통신을 **Wireshark** 로 실시간 캡처하여 TCP 연결 수립, 데이터 송수신, 예외 처리, 연결 종료 과정을 패킷 단위로 확인하는 실습이다.

### 실습 3단계 절차

| 단계 | 수행 작업 | 세부 설정 및 확인 포인트 |
| :---: | :--- | :--- |
| **Step 1** | 와이어샤크 실행 및 인터페이스 선택 | 로컬 PC 내부 통신을 캡처하기 위해 **`Adapter for loopback traffic capture`** 선택 |
| **Step 2** | 필터 설정 | 상단 표시 필터(Display Filter) 입력창에 `tcp.port==9999` 입력 (적용 시 초록색 배경) |
| **Step 3** | 패킷 캡처 시작 및 프로그램 실행 | **Step 3-1**: 서버 프로그램 실행(아직 패킷 없음) → **Step 3-2**: 클라이언트 프로그램 실행(연결 패킷 즉시 발생) |

> 💡 **필터 구분 참고**: 강의 슬라이드에는 "Step 2: 캡처 필터 설정"으로 표기되어 있으나, 실제 Wireshark 화면에서는 캡처 시작 후 상단 **표시 필터(Display Filter)** 영역에 `tcp.port==9999` 를 입력해 9999번 포트 관련 TCP 트래픽만 필터링한다. (캡처 필터 문법은 `tcp port 9999`, 표시 필터 문법은 `tcp.port==9999` 이다.)

---

## 2. TCP 연결 설정: 3-Way Handshake 패킷 분석

서버(`9999` 포트)를 먼저 실행한 뒤 클라이언트(임시 포트 `52169`)를 실행하여 소켓 연결(`new Socket(host, 9999)`)을 시도하면, TCP 연결 수립을 위한 **3-Way Handshake** 패킷 3개가 캡처된다.

### 캡처된 패킷 목록

| No. | Source → Destination | Port 방향 | Flags | 주요 헤더 정보 | Length |
| :---: | :---: | :---: | :---: | :--- | :---: |
| **20** | `172.16.4.47` → `172.16.4.47` | `52169 → 9999` | `[SYN]` | `Seq=0 Win=65535 Len=0 MSS=65495 WS=256 SACK_PERM` | 56 |
| **21** | `172.16.4.47` → `172.16.4.47` | `9999 → 52169` | `[SYN, ACK]` | `Seq=0 Ack=1 Win=65535 Len=0 MSS=65495 WS=256 SACK_PERM` | 56 |
| **22** | `172.16.4.47` → `172.16.4.47` | `52169 → 9999` | `[ACK]` | `Seq=1 Ack=1 Win=65280 Len=0` | 44 |

### 3-Way Handshake 흐름도

```text
클라이언트 (Port: 52169)                        서버 (Port: 9999)
        |                                               |
        |  1. [SYN] Seq=0, Len=0 (연결 요청)             |
        | --------------------------------------------> |  (Packet 20)
        |                                               |
        |  2. [SYN, ACK] Seq=0, Ack=1, Len=0 (요청 수락) |
        | <-------------------------------------------- |  (Packet 21)
        |                                               |
        |  3. [ACK] Seq=1, Ack=1, Len=0 (연결 확립)      |
        | --------------------------------------------> |  (Packet 22)
        |                                               |
        |============== TCP 연결 수립 완료 ==============|
```

- **SYN (Synchronize)**: 초기 시퀀스 번호(ISN, Wireshark에서는 보기 쉽게 상대 시퀀스 번호 `Seq=0` 으로 표시)를 동기화하며 연결을 요청한다.
- **MSS (Maximum Segment Size)**: 한 번에 전송할 수 있는 TCP 페이로드 최대 크기(`65495` 바이트, 루프백 환경이므로 매우 큼).
- **ACK 번호 증가 규칙**: `SYN` 플래그 자체가 1바이트의 시퀀스 번호를 소비하므로, 응답 패킷의 `Ack` 는 `0 + 1 = 1` 이 된다.

---

## 3. TCP 데이터 전송 4단계 및 PSH 플래그 분석

연결 수립 후 클라이언트 콘솔에서 `"Hello Network"` 를 입력하면, 서버가 이를 수신하고 `"Echo: Hello Network"` 를 되돌려준다. 이 1회의 요청-응답(Request-Response) 과정에서 **총 4개의 TCP 패킷** 이 교환된다.

> 📝 **수업 메모**: 슬라이드 7페이지의 **`데이터 전송 4단계`** 제목에 노란색 형광펜 강조가 되어 있다. 각 단계의 패킷 방향, 플래그(`[PSH, ACK]` vs `[ACK]`), `Len` 크기, 그리고 `Seq` / `Ack` 번호 계산 원리를 정확히 이해해 두어야 한다.

### 캡처된 데이터 전송 패킷 상세

| 단계 | No. | 방향 (Port) | Flags | Seq / Ack / Len | 의미 및 계산 원리 |
| :---: | :---: | :---: | :---: | :--- | :--- |
| **1단계** | **74** | `52169 → 9999` (클라이언트 → 서버) | `[PSH, ACK]` | `Seq=1`, `Ack=1`, `Len=15` | **메시지 전송**: `"Hello Network"` (13B) + 개행 문자 `\r\n` (2B) = **15바이트** 전송 |
| **2단계** | **75** | `9999 → 52169` (서버 → 클라이언트) | `[ACK]` | `Seq=1`, `Ack=16`, `Len=0` | **메시지 수신 확인**: 이전 패킷의 `Seq(1) + Len(15) = 16` → 다음 16번 바이트를 요청 |
| **3단계** | **76** | `9999 → 52169` (서버 → 클라이언트) | `[PSH, ACK]` | `Seq=1`, `Ack=16`, `Len=21` | **Echo 응답 전송**: `"Echo: "` (6B) + 기존 메시지(15B) = **21바이트** 전송 |
| **4단계** | **77** | `52169 → 9999` (클라이언트 → 서버) | `[ACK]` | `Seq=16`, `Ack=22`, `Len=0` | **응답 수신 확인**: 서버의 `Seq(1) + Len(21) = 22` 수신 확인, 대화 마무리 |

### 데이터 전송 4단계 시퀀스 도식

```text
클라이언트 (52169)                                서버 (9999)
       |                                               |
       |  1) [PSH, ACK] Seq=1, Ack=1, Len=15           |
       |     Payload: "Hello Network\r\n"              |
       | --------------------------------------------> |  (Packet 74)
       |                                               |
       |  2) [ACK] Seq=1, Ack=16, Len=0                |
       |     (1 + 15 = 16, 수신 확인)                  |
       | <-------------------------------------------- |  (Packet 75)
       |                                               |
       |  3) [PSH, ACK] Seq=1, Ack=16, Len=21          |
       |     Payload: "Echo: Hello Network\r\n"        |
       | <-------------------------------------------- |  (Packet 76)
       |                                               |
       |  4) [ACK] Seq=16, Ack=22, Len=0               |
       |     (1 + 21 = 22, 최종 응답 수신 확인)         |
       | --------------------------------------------> |  (Packet 77)
```

### PSH (Push) 플래그의 역할

- **정의**: 수신 측 TCP 계층에게 **"이 데이터를 버퍼에 쌓아 두지 말고 즉시 상위 응용 프로그램(Java 소켓 스트림 등)에 전달하라"** 는 신호이다.
- **이유**: 대화형(Interactive) Echo 프로그램처럼 짧은 메시지를 주고받을 때, 버퍼가 찰 때까지 기다리면 응답 지연이 발생하므로 `PSH` 플래그를 세워 즉시 처리하도록 한다.

---

## 4. 클라이언트 DNS 조회 실패와 UnknownHostException

클라이언트 코드에서 접속 대상 호스트를 IP 주소(`"172.16.4.47"`) 대신 등록되지 않은 호스트 이름(`"SkyServer"`)으로 변경하면, 소켓 생성 시 OS가 **DNS(Domain Name System)** 조회를 시도하지만 IP 주소를 찾지 못해 `UnknownHostException` 이 발생한다.

### Java 클라이언트 수정 코드 (`EchoClient.java`)

```java
package network;

import java.io.*;
import java.net.*;

public class EchoClient {
    public static void main(String[] args) {
        // String host = "172.16.4.47"; // 로컬 테스트
        String host = "SkyServer";
        int port = 9999;

        try (Socket socket = new Socket(host, port);
             PrintWriter out = new PrintWriter(socket.getOutputStream(), true);
             BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
             BufferedReader stdIn = new BufferedReader(new InputStreamReader(System.in))) {

            System.out.println("클라이언트: [Connect] 서버(" + host + ")에 연결되었습니다.");

            String userInput;
            System.out.print("메시지 입력: ");
            while ((userInput = stdIn.readLine()) != null) {
                out.println(userInput);
                System.out.println("서버 응답: " + in.readLine());
                System.out.print("메시지 입력: ");
            }
        } catch (UnknownHostException e) {
            System.err.println("에러: '" + host + "'의 IP 주소를 찾을 수 없습니다.");
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

### 실행 결과 및 동작 원리

- **출력 결과**: `에러: 'SkyServer'의 IP 주소를 찾을 수 없습니다.`
- **동작 원리**:
  1. `new Socket("SkyServer", 9999)` 호출 시 DNS 서버(또는 로컬 `hosts` 파일)에 `"SkyServer"` 의 IP 주소를 질의한다.
  2. 매핑된 IP가 존재하지 않으면 TCP 3-Way Handshake를 시작조차 하지 못하고 `UnknownHostException` 이 발생한다.
  3. 예외를 별도로 `catch` 하여 사용자에게 명확한 에러 메시지를 출력하도록 처리한다.

---

## 5. 비정상 강제 종료(RST) vs 정상 종료(4-Way Handshake)

클라이언트 프로그램을 어떻게 종료하느냐에 따라 Wireshark에 캡처되는 TCP 종료 패킷이 완전히 달라진다.

### 5.1 비정상 강제 종료: Stop 버튼 (`RST, ACK`)

- **상황**: Eclipse 콘솔의 빨간색 **Stop 버튼** 을 눌러 클라이언트 프로세스를 강제 종료한다.
- **캡처 패킷 (No. 2264)**:
  - `52169 → 9999 [RST, ACK] Seq=16 Ack=22 Win=0 Len=0` (Wireshark에서 **빨간 배경** 으로 경고 표시됨)
- **의미**: 프로세스가 소켓을 정상적으로 닫지 못하고 강제 종료되었기 때문에 OS 커널이 상대방에게 **RST (Reset)** 패킷을 보내 연결을 즉시 강제 끊기 한다.

### 5.2 정상 종료: 종료 프로토콜 도입 (`4-Way Handshake`)

정상적인 TCP 연결 해제를 위해서는 응용 계층에 **종료 프로토콜** 을 도입하여 양측이 안전하게 `socket.close()` 를 호출하도록 구현해야 한다.

- **수정 포인트 (종료 프로토콜)**:
  - **클라이언트**: `"exit"` 입력 → 서버에 전송 → `while` 루프 탈출 → `socket.close()` 호출
  - **서버**: 수신 메시지가 `"exit"` 인지 확인 → 해당 클라이언트 소켓 닫음

```text
클라이언트 (Active Close)                         서버 (Passive Close)
       |                                               |
       |  Step 1. [FIN, ACK] (socket.close() 호출)     |
       | --------------------------------------------> |
       |                                               |
       |  Step 2. [ACK] (종료 요청 확인, 남은 데이터 송신) |
       | <-------------------------------------------- |
       |                                               |
       |  Step 3. [FIN, ACK] (서버 데이터 송신 완료/종료) |
       | <-------------------------------------------- |
       |                                               |
       |  Step 4. [ACK] (최종 확인, 연결 완전 종료)     |
       | --------------------------------------------> |
```

### 강제 종료 vs 정상 종료 비교

| 구분 | 비정상 강제 종료 (Stop 버튼) | 정상 종료 (`"exit"` + `socket.close()`) |
| :---: | :--- | :--- |
| **주요 플래그** | `[RST, ACK]` | `[FIN, ACK]` → `[ACK]` → `[FIN, ACK]` → `[ACK]` |
| **종료 절차** | 단방향 즉시 중단 (1패킷) | **4-Way Handshake** (4패킷) |
| **데이터 안전성** | 전송 중이던 버퍼 데이터 유실 위험 | 남은 데이터를 모두 전송한 뒤 안전하게 종료 |
| **Wireshark 표시** | 빨간색 배경 (오류/비정상 경고) | 일반 TCP 색상 (정상 흐름) |

---

## 핵심 요약

1. **로컬 캡처 환경**: PC 내부 서버-클라이언트 통신 분석 시 Wireshark에서 `Adapter for loopback traffic capture` 를 선택하고 `tcp.port==9999` 필터를 적용한다.
2. **3-Way Handshake**: 클라이언트 실행 시 `[SYN]` → `[SYN, ACK]` → `[ACK]` 3개 패킷으로 TCP 연결이 수립되며, `SYN` 은 시퀀스 번호 1을 소비한다.
3. **데이터 전송 4단계**: 클라이언트 요청(`[PSH, ACK]`) → 서버 수신 확인(`[ACK]`) → 서버 Echo 응답(`[PSH, ACK]`) → 클라이언트 수신 확인(`[ACK]`) 순으로 진행되며, `Ack = 이전 Seq + 이전 Len` 공식으로 계산된다.
4. **PSH 플래그**: 데이터를 TCP 버퍼에 모아두지 않고 즉시 상위 응용 프로그램(Java)으로 전달하도록 지시하는 플래그이다.
5. **DNS 예외 처리**: IP 대신 해석 불가능한 호스트명을 지정하면 TCP 연결 전에 `UnknownHostException` 이 발생한다.
6. **연결 종료 비교**: 프로세스 강제 종료 시 `[RST, ACK]` 패킷이 발생하며, `"exit"` 등 종료 프로토콜을 통해 `socket.close()` 를 호출해야 정상적인 **4-Way Handshake (`FIN`/`ACK`)** 로 연결이 안전하게 해제된다.

---

## 셀프 체크 퀴즈

**Q1. 클라이언트가 `Seq=1`, `Len=15` 인 `[PSH, ACK]` 패킷을 서버로 전송했을 때, 서버가 보내는 수신 확인(`[ACK]`) 패킷의 `Ack` 번호는 얼마이며 그 이유는 무엇인가?**

<details>
<summary>정답 확인</summary>

**`Ack=16`** 이다. TCP의 `Ack` 번호는 상대방에게 **"다음에 받을 것으로 기대하는 바이트 번호"** 를 의미하므로, 직전 패킷의 시작 번호(`Seq=1`)에 전송된 데이터 길이(`Len=15`)를 더한 `1 + 15 = 16` 이 된다.

</details>

**Q2. Wireshark 데이터 전송 패킷에서 `[PSH, ACK]` 의 `PSH` 플래그는 어떤 역할을 하는가?**

<details>
<summary>정답 확인</summary>

**Push** 플래그로, 수신 측 TCP 계층이 받은 데이터를 수신 버퍼에 쌓아 두고 기다리지 말고 **즉시 상위 응용 프로그램(예: Java 서버/클라이언트)** 으로 전달하라는 신호이다.

</details>

**Q3. 클라이언트 콘솔에서 Eclipse의 Stop 버튼으로 강제 종료했을 때와 `"exit"` 명령으로 `socket.close()` 를 호출해 정상 종료했을 때, Wireshark에 나타나는 TCP 플래그의 차이를 설명하라.**

<details>
<summary>정답 확인</summary>

- **강제 종료**: 정상적인 종료 절차를 거치지 못해 **`[RST, ACK]`** 패킷이 전송되며 연결이 즉시 강제 중단된다(Wireshark에서 빨간색으로 강조).
- **정상 종료**: 양측이 소켓을 순차적으로 닫으며 **`[FIN, ACK]` → `[ACK]` → `[FIN, ACK]` → `[ACK]`** 의 **4-Way Handshake** 를 거쳐 안전하게 연결을 종료한다.

</details>

**Q4. Java 소켓 클라이언트에서 `String host = "SkyServer";` 와 같이 존재하지 않는 도메인 이름으로 연결을 시도하면 어떤 예외가 발생하는가?**

<details>
<summary>정답 확인</summary>

DNS 조회를 통해 해당 호스트의 IP 주소를 찾을 수 없으므로 **`UnknownHostException`** 이 발생한다.

</details>
