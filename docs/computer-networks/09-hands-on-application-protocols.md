# Computer Network - Chapter 09. Hands-on Application Protocols

> 한양대학교 공학대학원 컴퓨터공학 · 컴퓨터 네트워크 (한영진 교수님)  
> 이전 장: [8장. Upper Layers (Application)](./08-upper-layers.md) · 다음 장: [10장. Wireshark 1](./10-wireshark-1.md)

---

## 📌 목차

1. [Socket 개요 및 Address Family](#_1-socket-개요-및-address-family)
2. [Socket System Calls와 Java 매핑](#_2-socket-system-calls와-java-매핑)
3. [연결형(TCP) 클라이언트·서버 실습](#_3-연결형tcp-클라이언트서버-실습)
4. [비연결형(UDP) 클라이언트·서버 실습](#_4-비연결형udp-클라이언트서버-실습)
5. [TCP 소켓 vs UDP 소켓 비교 및 응용 프로토콜 연계](#_5-tcp-소켓-vs-udp-소켓-비교-및-응용-프로토콜-연계)
6. [핵심 요약](#핵심-요약)
7. [셀프 체크 퀴즈](#셀프-체크-퀴즈)

---

## 1. Socket 개요 및 Address Family

응용 계층 프로토콜(`HTTP`, `FTP`, `SMTP`, `DNS` 등)을 직접 구현하고 OS 커널의 전송 계층(TCP/UDP) 서비스를 호출하기 위해 사용하는 핵심 인터페이스가 **소켓(Socket)** 이다. (본 장에서는 Socket 프로그래밍 기초를 다루며, Wireshark 패킷 분석 실습은 다음 장인 [10장. Wireshark 1](./10-wireshark-1.md)에서 이어진다.)

### 1.1 Socket의 정의

- **Socket**: 네트워크상에서 데이터를 주고받는 **통로의 끝점(Endpoint)** 을 의미한다.

> 📝 **수업 메모**: Socket은 핵심적으로 **`IP + Port`** 의 조합으로 이해하면 된다.

### 1.2 Address 체계 (Address Family)

- 어떤 프로토콜을 사용하여 통신할지 결정하는 주소 체계이다.
- **`AF_INET` (IPv4)**: **IP 주소** 와 **Port 번호** 를 조합하여 사용한다.

```text
+----------------------------------------------------+
|                   Socket 핵심 요소                  |
|  • IP 주소   : 목적지 호스트(컴퓨터) 식별           |
|  • Port 번호 : 호스트 내의 특정 프로세스(프로그램) 식별 |
+----------------------------------------------------+
                          │
                          ▼
             [ Java: InetSocketAddress 클래스 ]
                          │
                          ▼
                      [ SOCKET ]
```

- **IP 주소**: 네트워크상에서 목적지 호스트(컴퓨터)를 식별한다.
- **Port 번호**: 해당 호스트 내에서 실행 중인 특정 프로세스(프로그램)를 식별한다.
- **Java 구현**: `java.net.InetSocketAddress` 클래스를 통해 IP 주소와 Port 번호를 결합하여 소켓에 전달한다.

---

## 2. Socket System Calls와 Java 매핑

OS 커널 수준에서 제공하는 기본 소켓 시스템 콜(System Call) 5가지와, 이를 추상화한 Java 네트워크 클래스/메서드의 대응 관계는 다음과 같다.

### 2.1 핵심 Socket System Calls 5가지

1. **`socket()`**: 통신에 필요한 엔드 포인트(소켓)를 생성하고 자원을 할당받는다.
2. **`bind()`**: 생성된 소켓에 특정 IP 주소와 Port 번호를 결합(Binding)한다.
3. **`listen()`**: 클라이언트의 연결 요청을 받을 수 있는 **'대기 상태'** 로 전환한다.
4. **`accept()`**: 대기 큐(Queue)에 있는 클라이언트의 요청을 **승인** 하여 실제 통신을 위한 **새로운 소켓을 생성** 한다.
5. **`connect()`**: 클라이언트가 서버의 IP/Port로 연결을 시도한다. (**TCP 3-Way Handshaking 시작**)

> 📝 **수업 메모**:
> - `accept()`는 기존 대기 소켓을 그대로 쓰는 것이 아니라, 요청을 **승인** 하고 **실제 통신을 위한 새로운 소켓을 생성** 한다는 점이 매우 중요하다.
> - `connect()` 호출 시점에 **TCP 3-Way Handshaking** 이 시작된다.

### 2.2 OS 시스템 콜 vs Java 클래스/메서드 대응표

> 📝 **수업 메모**: 슬라이드에서 아래 **OS 시스템 콜 ↔ Java 클래스/메서드 매핑 표 전체** 가 빨간 괄호로 강조되어 있으므로, 각 시스템 콜이 Java에서 어떤 클래스/메서드로 대응되는지 정확히 숙지해야 한다.

| OS 시스템 콜 | Java 클래스 / 메서드 | 역할 |
| :--- | :--- | :--- |
| `socket()` | `new Socket()` / `new ServerSocket()` | 소켓 객체 생성 |
| `bind()` | `new ServerSocket(port)` | 특정 포트 번호 점유 |
| `listen()` | `(내부 처리)` | 클라이언트 접속 대기 상태 |
| `accept()` | `serverSocket.accept()` | 클라이언트 연결 승인 (**새 소켓 생성**) |
| `connect()` | `socket.connect()` | 서버에 연결 요청 (TCP 3-Way Handshaking 시작) |

---

## 3. 연결형(TCP) 클라이언트·서버 실습

### 3.1 특징 및 주요 클래스

- **특징**:
  - 신뢰성 있는 연결 지향 통신
  - 데이터 순서 보장 (**3-Way Handshaking 사용**)
- **주요 Java 클래스**: `ServerSocket`, `Socket`

### 3.2 TCP 통신 흐름

```text
   [TCP Server]                                    [TCP Client]
   1. new ServerSocket(port)  (socket + bind + listen)
   2. serverSocket.accept()   (대기 상태 블로킹)
           ▲
           │  ◀────── SYN ───────────────────────  1. new Socket() & connect()
           │  ─────── SYN + ACK ────────────────▶     (TCP 3-Way Handshaking)
           │  ◀────── ACK ───────────────────────
           ▼
   3. 통신용 새 Socket 반환
   4. 스트림(I/O) 열기  ◀═════ 데이터 송수신 ═════▶  2. 스트림(I/O) 열기
   5. close()                                      3. close()
```

- **Server 흐름**: `ServerSocket` 생성 → `accept()` 대기 → **스트림(I/O)** 열기 → 통신
- **Client 흐름**: `Socket` 생성 및 `connect()` → 스트림(I/O) 열기 → 통신

> 📝 **수업 메모**: TCP 통신은 연결 수립 시 **3-Way Handshaking** 을 사용하며, 연결 후에는 바이트/문자 기반의 **스트림(I/O)** (`InputStream` / `OutputStream`)을 열어 데이터를 주고받는다.

### 3.3 Java TCP 실습 코드 예시

#### TCP Server 예시

```java
import java.io.*;
import java.net.*;

public class TcpServer {
    public static void main(String[] args) throws IOException {
        // 1. socket() + bind() + listen()
        try (ServerSocket serverSocket = new ServerSocket(8080)) {
            System.out.println("TCP 서버 대기 중 (Port: 8080)...");

            // 2. accept(): 클라이언트 연결 승인 및 통신용 새 Socket 생성
            try (Socket clientSocket = serverSocket.accept();
                 BufferedReader in = new BufferedReader(new InputStreamReader(clientSocket.getInputStream()));
                 PrintWriter out = new PrintWriter(clientSocket.getOutputStream(), true)) {

                // 3. 스트림(I/O)을 통한 통신
                String msg = in.readLine();
                System.out.println("수신 메시지: " + msg);
                out.println("ECHO: " + msg);
            }
        }
    }
}
```

#### TCP Client 예시

```java
import java.io.*;
import java.net.*;

public class TcpClient {
    public static void main(String[] args) throws IOException {
        // 1. socket() + connect() (TCP 3-Way Handshaking 시작)
        try (Socket socket = new Socket()) {
            socket.connect(new InetSocketAddress("127.0.0.1", 8080));

            // 2. 스트림(I/O) 열기 및 통신
            try (PrintWriter out = new PrintWriter(socket.getOutputStream(), true);
                 BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()))) {

                out.println("Hello TCP Server!");
                System.out.println("서버 응답: " + in.readLine());
            }
        }
    }
}
```

---

## 4. 비연결형(UDP) 클라이언트·서버 실습

### 4.1 특징 및 주요 클래스

- **특징**:
  - 사전 연결 절차(`connect`, 3-Way Handshaking) 없음
  - 빠른 전송 속도
  - **데이터 경계 유지** (메시지/패킷 단위로 송수신)
- **주요 Java 클래스**: `DatagramSocket`, `DatagramPacket`

### 4.2 UDP 통신 흐름

```text
   [UDP Server]                                    [UDP Client]
   1. new DatagramSocket(port)                     1. new DatagramSocket()
   2. receive(packet) 대기                         2. DatagramPacket 생성
           ▲                                          (데이터 + 목적지 IP/Port 포함)
           │  ◀══════ DatagramPacket 전송 ═══════  3. send(packet) (connect 과정 없음)
           ▼
   3. 패킷을 열어 송신자 IP/Port 및 데이터 확인
      (packet.getAddress(), packet.getPort())
   4. 필요 시 응답 패킷 send()
```

- 연결(`connect`) 과정 없이 바로 데이터를 담은 **패킷(Packet)** 을 보낸다.
- **받는 쪽은 누가 던졌는지 패킷을 열어봐야 알 수 있다.**

> 📝 **수업 메모**: UDP는 사전 연결이 없기 때문에 **"받는 쪽은 누가 던졌는지 패킷을 열어봐야 알 수 있음"** 이라는 특성이 매우 중요하게 강조되었다. (Java에서는 수신한 `DatagramPacket`의 `getAddress()`, `getPort()`로 송신자를 확인한다.)

### 4.3 Java UDP 실습 코드 예시

#### UDP Server 예시

```java
import java.net.*;

public class UdpServer {
    public static void main(String[] args) throws Exception {
        // 1. 포트에 바인딩된 DatagramSocket 생성
        try (DatagramSocket socket = new DatagramSocket(9090)) {
            byte[] buf = new byte[1024];
            DatagramPacket packet = new DatagramPacket(buf, buf.length);

            System.out.println("UDP 서버 패킷 대기 중 (Port: 9090)...");
            // 2. 패킷 수신 (연결 절차 없이 바로 수신)
            socket.receive(packet);

            // 3. 패킷을 열어 송신자 정보와 데이터 확인
            String msg = new String(packet.getData(), 0, packet.getLength());
            InetAddress senderIp = packet.getAddress();
            int senderPort = packet.getPort();
            System.out.printf("수신 [%s:%d]: %s%n", senderIp.getHostAddress(), senderPort, msg);
        }
    }
}
```

#### UDP Client 예시

```java
import java.net.*;

public class UdpClient {
    public static void main(String[] args) throws Exception {
        try (DatagramSocket socket = new DatagramSocket()) {
            byte[] data = "Hello UDP Server!".getBytes();
            InetAddress serverAddr = InetAddress.getByName("127.0.0.1");

            // connect 과정 없이 목적지 IP/Port를 패킷에 담아 바로 전송
            DatagramPacket packet = new DatagramPacket(data, data.length, serverAddr, 9090);
            socket.send(packet);
        }
    }
}
```

---

## 5. TCP 소켓 vs UDP 소켓 비교 및 응용 프로토콜 연계

### 5.1 TCP vs UDP 소켓 프로그래밍 비교

| 비교 항목 | 연결형 (TCP) | 비연결형 (UDP) |
| :--- | :--- | :--- |
| **연결 절차** | `connect()` / `accept()` (3-Way Handshaking) | 없음 (즉시 패킷 전송) |
| **신뢰성 / 순서** | 신뢰성 보장, 데이터 순서 보장 | 비신뢰성, 순서 바뀜/손실 가능 |
| **전송 단위** | 바이트 **스트림(Stream)** (경계 없음) | **데이터그램(Datagram / Packet)** (데이터 경계 유지) |
| **송신자 식별** | 연결 수립 시 소켓에 고정됨 | 수신 측이 **패킷을 열어봐야** 송신자 확인 가능 |
| **Java 주요 클래스** | `ServerSocket`, `Socket`, `InputStream`/`OutputStream` | `DatagramSocket`, `DatagramPacket` |
| **대표 응용 프로토콜** | `HTTP` (80), `HTTPS` (443), `FTP` (20/21), `SMTP` (25) | `DNS` (53), 실시간 스트리밍, VoIP, 온라인 게임 |

### 5.2 응용 프로토콜 동작 확인 명령어 (Hands-on 참고)

실습 환경에서 서버 소켓의 대기 상태(`LISTEN`)나 대표 응용 프로토콜의 동작을 터미널에서 간단히 확인할 수 있다.

```bash
# 열려 있는 TCP/UDP 리스닝 포트 확인 (macOS / Linux)
lsof -i -P -n | grep LISTEN

# HTTP(TCP) 요청 테스트
curl -v http://example.com

# DNS(UDP) 질의 테스트
dig example.com
```

---

## 핵심 요약

1. **Socket & Address Family**: 소켓은 네트워크 통신 통로의 끝점(Endpoint)으로 **`IP 주소 + Port 번호`** (`AF_INET`)로 구성되며, Java에서는 `InetSocketAddress`로 표현한다.
2. **Socket System Calls**: `socket()` → `bind()` → `listen()` → `accept()`(새 통신 소켓 생성) / `connect()`(TCP 3-Way Handshaking 시작)의 5단계 흐름과 Java 매핑(`ServerSocket`, `Socket`)을 이해해야 한다.
3. **TCP 소켓 실습**: `ServerSocket`과 `Socket`을 사용해 3-Way Handshaking으로 연결을 맺은 뒤 **스트림(I/O)** 을 열어 신뢰성 있고 순서가 보장되는 통신을 수행한다.
4. **UDP 소켓 실습**: `DatagramSocket`과 `DatagramPacket`을 사용해 사전 연결 없이 패킷을 즉시 전송하며, 데이터 경계가 유지되고 **수신 측은 패킷을 열어봐야 송신자를 알 수 있다**.

---

## 셀프 체크 퀴즈

### Q1. Socket을 구성하는 두 가지 핵심 요소와 각각의 역할을 설명하세요.
<details>
<summary>정답 및 해설 보기</summary>

- **IP 주소**: 네트워크상에서 목적지 **호스트(컴퓨터)** 를 식별한다.
- **Port 번호**: 해당 호스트 내에서 실행 중인 특정 **프로세스(프로그램)** 를 식별한다.
- 이 두 요소를 조합한 것이 `AF_INET`(IPv4) 기반의 소켓 주소이며, Java에서는 `InetSocketAddress` 클래스로 표현한다.

</details>

### Q2. OS 소켓 시스템 콜 중 `accept()`와 `connect()`의 핵심 역할을 각각 설명하세요.
<details>
<summary>정답 및 해설 보기</summary>

- **`accept()`**: 서버 측에서 대기 큐에 있는 클라이언트의 연결 요청을 승인하고, **실제 데이터 통신을 위한 새로운 소켓을 생성** 한다. (Java: `serverSocket.accept()`)
- **`connect()`**: 클라이언트 측에서 서버의 IP/Port로 연결을 시도하며, 이때 **TCP 3-Way Handshaking이 시작** 된다. (Java: `socket.connect()`)

</details>

### Q3. Java에서 TCP 서버와 UDP 서버 구현에 사용하는 핵심 클래스는 각각 무엇인가요?
<details>
<summary>정답 및 해설 보기</summary>

- **TCP**: `ServerSocket` (연결 대기/승인), `Socket` (실제 통신 및 스트림 I/O)
- **UDP**: `DatagramSocket` (패킷 송수신 창구), `DatagramPacket` (전송할 데이터와 주소 정보를 담는 패킷)

</details>

### Q4. UDP 소켓 통신에서 수신 측이 송신자를 알아내는 방식은 TCP와 어떻게 다른가요?
<details>
<summary>정답 및 해설 보기</summary>

- TCP는 사전 연결(3-Way Handshaking)을 통해 특정 클라이언트와 1:1 연결된 전용 소켓이 생성되므로 연결 시점에 상대방이 확정된다.
- 반면 UDP는 사전 연결 절차 없이 바로 패킷을 전송하므로, **받는 쪽은 패킷을 수신한 뒤 패킷을 열어봐야(`getAddress()`, `getPort()`) 누가 보냈는지 알 수 있다.**

</details>
